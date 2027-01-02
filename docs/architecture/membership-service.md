# Membership Service: Who Is in a Game, for Every App

Status: ACCEPTED (Devon, 2026-12-27). Stage 1 is live in production; stage 2 (portraits, `lwkro.2`) and stage 3 (writing, `lwkro.15`) aren't built. Built by 521-membership in its own repo, `membership-service`; lets-roll advises on the existing tables. Beads: `bd_521Studios-6gju` (campaign service), `gonf` (games and members out of lets-roll), `ljpd` (Postgres retirement).

## Direction

- Devon, 2026-12-22: "right now we have no shared place for the character icon, so leave it as let's roll owned, and we'll eventually have to pull a campaign service out of this for everyone to share".
- Devon, 2026-12-27, choosing separate services with membership first: "we need the membership service for other apps like encounters and party treasure, so that's why we are breaking this out".

These are one service. It answers three questions for any 521 app: **who is the GM of this game, who plays which character, and which games am I in?** Live play (rolls, initiative, combat, sheets) stays in Let's Roll and moves later to a service of its own.

## What it owns

| It owns | It doesn't own |
|---|---|
| Games: name, GM, archived, game system | What a GM may do in each app. Each app still decides that ([auth-service.md](auth-service.md)) |
| Characters: name, owner, position | Sheets, initiative and hit points (live play) |
| Portraits (stage 2) | Account pictures, which are auth-service's ([account-avatar.md](account-avatar.md)) |
| Usernames and the old integer user ids, because auth-service has neither | Email and passwords (auth-service) |
| Later: game roles, invitations, characters held for a player | Let's Roll's settings and viewer link (live play) |

An app that needs no group never calls it. Encounter Builder's modules and runs, a dice roll and a Lab creature all work without a game ([modules-and-parties.md](modules-and-parties.md)).

## Shape

Go Lambda, DynamoDB, and tofu in its own repo, like the other services.

| Item | Key | Holds |
|---|---|---|
| A game, whole | `GAME#<id>` / `META` | `name`, `gm_sub`, `archived_at`, `game_system`, `version`, `characters: [{id, name, owner_sub, position}]` |
| My games | `USER#<sub>` / `GAME#<id>` | nothing else, so a name is never out of date |
| A person | `USER#<sub>` / `PROFILE` | `username`, `user_id` (the lets-roll integer, if any) |

- **One item per game.** A roster is a few KB, so every check is one read and every change is one write.
- **The "my games" items change in the same transaction** as the game. They cover the GM and every character's owner.
- **Ids are opaque strings.** Let's Roll games keep their integers, as text, and stay all digits: Party Treasure tells them from its own party ids by that. Nothing that stores a `lets_roll_game_id` changes.

## Stage 1: other apps read, Let's Roll writes

Until live play leaves Rails, **Let's Roll stays the only writer of its own games**. Everyone else reads the service. The reasons, and what Rails has to change, are in lets-roll `docs/postgres-retirement.md` (step 1).

**Every caller is a 521 backend with a service token.** There are no browser or personal-access-token routes yet, so there's no CORS and no user token to check. The scope prefix is `mem`, so auth-service adds `mem` → `membership` to its list. Tokens travel in `X-Service-Token`. The routes sit on lets-roll's CloudFront behind an origin-verify header, as dice-service's do, with caching off (`CachingDisabled`, plus `Cache-Control: no-store`), because a cached 404 could reach another person.

| Route | Scope | Caller | Answer |
|---|---|---|---|
| `GET /api/membership/games?on_behalf_of=` | `mem:read` | EB, PT, lets-roll (to verify) | The person's unarchived games: `[{id, name, am_gm, game_system}]` |
| `GET /api/membership/games/{id}?on_behalf_of=` | `mem:read` | EB, PT, lets-roll (to verify); play-service, not yet | `{id, name, am_gm, game_system, gm_sub, archived_at, version, characters: [{id, name, owner_sub, username, position}], people: [{sub, username, user_id}]}`. 404 if the person isn't in the game, the same as for a game that doesn't exist |
| `PUT /api/membership/games/{id}` | `mem:write` | lets-roll | Replaces the game with the one sent, and the GM's and owners' profiles |
| `GET /api/membership/game-versions` | `mem:write` | lets-roll (after a restore) | Every stored game: `{games: [{id, version}]}` (`6gju.17`) |
| `DELETE /api/membership/games/{id}?version=` | `mem:write` | lets-roll (after a restore) | Removes the game if its stored version is exactly the one given (`6gju.17`) |

- **`on_behalf_of` is the user's `sub`**, named as in dice-service and Monster Lab. In a service token, `sub` is the client. A read needs exactly one non-empty value, or it's a 400; it never falls back to the token's own `sub`. Every read logs the client and the user.
- **The calling app is trusted to name the user.** It takes the value from the user token it has just verified, never from anything the browser sent. It finishes its own checks first: the audience, and the scope of a personal access token, which the service can't see.
  - **The cost:** today EB and PT can read a game only with a live user token. With `mem:read`, a leaked client secret could read any person's games, rosters and usernames. 521-auth and 521-architect accept that for this data. The same goes for lets-roll's secret, which already carries the greater risk: with `mem:write` it can change any game. Sending the user's token as well would make the service accept every app's audience, and would fail for a call with no user present.
- **The service checks** the audience `membership-<env>-svc`, and the scope on each route. `mem:write` doesn't include `mem:read`, so lets-roll holds both. It reads only to check that the service matches Rails: after the first copy, and after a snapshot restore. Its own pages keep using its own database. Whoever holds `mem:write` can make anyone a GM, so only lets-roll has it.
- **The read of one game returns `gm_sub`** ([admin-app.md](admin-app.md) §3.3), so that Party Treasure can say who invited a player. It also returns `archived_at`, `version` and `people`: the GM, then each owner once, with `user_id` null if they have none. play-service will copy the roster from `people`, `gm_sub` and `version` ([live-play-service.md](live-play-service.md)). These four are for the calling server and never go on to a page.
- **`gm_sub` and `owner_sub` are lets-roll's `principal_id`**, never `users.id`. The two match for migrated users, but someone who signed up on auth-service has a ULID and a different integer id.
- **An impersonated token works unchanged**, because the `sub` in it is the target.
- **A character held for a player is owned by the GM until it's claimed**, as `/members` says today, so that player isn't in the game yet.
- **An archived game still answers by id**, so links to it keep working, as today.
- **`PUT` is conditional on `version`,** which Rails takes from a Postgres sequence after it has locked the game's row.
  - A sequence value isn't given back when a transaction is undone, so every send is higher than the one before it, a resend included. A slow first send can't overwrite a newer roster.
  - Higher replaces. Equal is the same request repeated, and answers 200 without writing. Lower is refused with a 409 that carries the stored version, for the log.
  - Values have gaps and are shared by all games, so the service never expects the next number.
  - After restoring Rails' database from a snapshot, move the sequence past the highest stored version, or every send is refused. The resend task reports that number, from the 409s it gets.
- **Removing games a restore lost** (`6gju.17`, decided 2026-12-29, in production since 2026-12-30). Let's Roll never deletes a game, but restoring its database from a snapshot loses the games made since. The service still holds them, and nothing sends them again. A rake task (`membership:prune`), run by hand from lets-roll's restore runbook (`docs/membership-snapshot-restore.md`), lists the stored games, checks which ones Rails lacks, and deletes those.
  - **`DELETE` takes the version from the list, not a new one from Rails' sequence.** It deletes only if the stored version is still equal. Otherwise it's a 409 with `stored_version`, and the task leaves that game alone. A new sequence value could be too low: the runbook moves the sequence past the versions of games Rails still has, and a lost game's can be higher.
  - **The order is list, then Rails, then delete.** Rails commits a new game before it sends it, so any game in the list that Rails really has is visible to the check. A send after the list changes the version, and the delete is refused.
  - The game and its "my games" items go in one transaction. Profiles stay. A game that's already gone answers 200 with `{"deleted": false}`.
  - The list is a consistent Scan, and answers with every game or an error, never part of the list. It isn't paged; the table is small. It needs `mem:write`, so EB and PT can't list every game.
  - The task only prints unless it's given the exact number of games to delete, and refuses if Rails has no games at all.
- **An undone change is sent again.** If Rails fails to commit after the service accepted, or a send times out and Rails undoes the change, the service may hold a roster Rails doesn't. So Rails resends the game as it stands. A daily task resends every game.
- **A new game is the exception: Rails commits it first, then sends it.** Otherwise a failed commit would leave a game in the GM's list that Let's Roll doesn't have. Nobody had access before, so nothing is exposed.
- **`PUT` accepts what Rails has.** `position` may be null, and readers sort nulls last, then by id as a number. Names may be blank or long, because Rails doesn't check them and a refusal would make that game impossible to change. Only the size of the whole request is capped.
- **Profiles are sent for the GM and every owner,** since a GM can have no character. They're written before the game, outside its transaction, because a transaction takes 100 items at most. A roster needing more than that is refused; the biggest in production is 7 characters.
- **A game is readable here before Let's Roll answers `POST /api/v1/games`**, including the 200 on a retry, so a retry sends the game again first. If the send fails, the answer is a 503, and a retry with the same `source_party_id` sends it again. Party Treasure reads the roster straight after creating a game, and would otherwise tell its GM they aren't the GM.
- **Every character is sent with an `owner_sub`.** Let's Roll fails the send, and logs it, if an owner has no `principal_id`. Neither production nor staging has any (2026-12-27).
- **A deleted account leaves its characters behind** in Let's Roll, with an owner that no longer exists. Such a character is sent with the GM as its owner, or that game's roster could never change again. Deleting an account resends that player's games, so the person loses access in the other apps too. A game whose GM is gone can't be sent: it's logged, and the daily task carries on with the rest.
- **Only a 404 with `{"error": "game_not_found"}` means "not in this game".** An unknown path answers 404 too, and a wrong base URL mustn't read as "no access", so EB and PT treat any other 404 as a failure (502). A 401 or 403 here means the calling app's own token or scope is wrong, so EB and PT answer 502 for those, never "no access".
- **Every read in the service is strongly consistent,** so a new game is readable at once and a removed player is gone at once.
- **Callers don't cache answers.** A removed player loses access at the next request. If the service is down, EB and PT answer 502, as they do now when Let's Roll is down. In Let's Roll, a change to an existing game's roster is refused with a message, and rolling and combat carry on (Devon, 2026-12-27, over saving it and sending it later).
- **An auth-service outage reaches further than today.** EB and PT check user tokens without calling auth-service, but service tokens last 5 minutes. So within about 5 minutes, EB can't link a run to a game and PT can't open a party linked to one. PT's own parties and the rest of EB keep working.

**What each app changes:**

- **Encounter Builder:** `checkGM` and `checkParty` call the service. The web's game list comes from its own API, which asks the service, instead of from Let's Roll.
- **Party Treasure:** `resolveParty`, `controls` and `adoptCheck` call the service, and the web's list and members come from its own API. Owners are matched by `owner_sub` only, and the fallback to `user_id` goes. If the games list fails, the web still shows PT's own parties. Creating a Let's Roll game still goes to `POST /api/v1/games` on Let's Roll.
- **auth-service:** the `mem` prefix, then `mem:read` for EB's and PT's clients and both scopes for lets-roll's, beside the scopes they have. It's deployed before the clients are registered. A token covers one service, so each caller fetches and caches a separate one for membership.
- **Afterwards:** lets-roll's `/api/v1/games` no longer needs to accept EB's and PT's audiences ([public-api.md](public-api.md), "Forwarded GM checks").

EB and PT then no longer wait for Rails or its database, which on staging sleeps when idle.

**Order:** the service and the auth-service scopes, then lets-roll sends its games (first copy and changes), then EB and PT switch. Each app's switch is one setting, and turning it back loses nothing.

## Game system

Devon, 2026-12-30: "we'll add game system as an option to membership". Every app assumes Pathfinder 2e today, and 5e is the likely next system. This records which one a game uses, before there's more data to sort out. Nothing else changes yet.

- **`game_system` on a game: `pf2e`, `pf1e`, `dnd5e`, or null.** Null means nobody has said. It's optional and never asked for: a game works the same without it.
- **Existing games stay null.** Let's Roll has served PF1 and 5e tables as well as PF2, so filling in `pf2e` would be a guess.
- **Let's Roll owns it for now,** like the rest of the game: a nullable `games.game_system` column, checked against that list. The GM picks it in Settings, beside Game Name, or when making a game. It saves when picked, through `MembershipService.change`, and can be set back to "Not set".
- **The service stores what Rails sends and doesn't check the value,** as with names: a refusal would make that game impossible to change. A `PUT` with no `game_system` stores null. Adding a system is then a change to Let's Roll alone.
- **Reading it: null is treated as PF2, as today. A value an app doesn't know is never treated as PF2.** The answers always carry the key.
- **Editions aren't part of it.** Legacy and remastered PF2 can mix in one game, so edition stays on the content. The same would go for the 2014 and 2024 versions of 5e.
- **Not covered yet:** an Encounter Builder module with no game, and a Party Treasure party of its own, have no game system. They get one when an app first does something different for 5e.

**Order:** the service, then Let's Roll. The other order loses nothing for long: the service ignores the unknown key, and the daily resend fills it in. EB and PT change only when they have a use for it.

## Stage 2: portraits

- Let's Roll sends an uploaded portrait to the service, which stores it in S3 and gives back a URL with a hash of the image in it. The character keeps that URL. An image is sent only when it changes, never with a roster change.
- Like today, the URL is the permission: only someone shown the character has it, so the viewer page needs no sign-in. A new upload gets a new URL, so it can be cached forever.
- PNG, JPEG, GIF and WebP only. An SVG served from our own origin could run script.
- `characters` in the answer gains `portrait`, and EB and PT can show it.
- **The picture a character shows is the one stored on the character** (`avatar_url`): an upload or a link. An upload moves to S3, and a link is kept as it is. If it's empty, the character keeps the default face, never a spare.
- **Spare portraits are kept** (Devon, 2027-01-01). Their images move to S3 in the same way, and each row in Let's Roll's `avatars` table keeps its name and gets the URL in place of the image. So the gallery works as before, and the table stays until the game moves (stage 3).
- **The image's key is `portraits/<character id>/<hash>`.** One picture can be both a spare and the one in use, so a file is deleted only when that character uses it for neither. With the character in the key, no other character has to be checked.
- **When a character is deleted, its image files go too,** spares included. The copy of a person's data includes them. A character that stays in someone else's game after its player's account is deleted keeps its pictures ([delete-my-data.md](delete-my-data.md)).

## Stage 3: the service takes writes

It happens when live play moves.

- The service gains the rules Rails has now: create, rename, archive, change of GM, reorder, add, claim and remove a character, invitations and roles. It also gains user-token and personal-access-token routes, with an `openapi.yaml` ([public-api.md](public-api.md)).
- **Roles sit in the game's item,** as `roles: [{sub, role}]`. The only one today is `pixel_coordinator`. The GM gives and takes it, only to someone in the game, and leaving the game removes it. play-service gets it with the roster.
- **Spare portraits are one item per character,** `GAME#<id>` / `PORTRAITS#<character id>`, a list of `{id, name, url}`. They're not in the roster, which would grow and be resent for each one. Only the character's owner and the GM can change them, and other apps never see them.
- A change that also touches live play goes to membership first. Live play's half is safe to repeat.
- Membership tells live play when a roster changes, because live play checks it on every message.

## Not planned: moving Party Treasure's own parties here

A party with no Let's Roll game stays inside Party Treasure, with its own roster and invite links (Devon, 2026-12-16: "party treasure should be able to work with the campaign, but it should be able to stub one"). Moving those parties here would give one roster and one way to invite, but party-treasure's review (2026-12-27) found the price too high for now:

- Such a party needs only Party Treasure's own table today. It would then need this service and auth-service on every request, which works against each app being useful on its own.
- Linking a party to a Let's Roll game that already exists would still mean matching two rosters and moving items and coins, so adoption wouldn't go away.
- Deleting and restoring a party would span two stores.

Look at it again at stage 3, when the service has write rules. It would be Devon's call, because it changes how the 2026-12-16 decision is built.
