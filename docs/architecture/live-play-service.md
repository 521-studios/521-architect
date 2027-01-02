# Live-Play Service: Sheets, Rolls and Combat out of Rails

Status: **ACCEPTED** (Devon, 2027-01-01; see [Decisions](#decisions)). Being built in `play-service`: sign-in is on staging, loading a game is in draft PRs, and nothing is in production (`bd_521Studios-lwkro`). Reviewed by 521-Dice, 521-Auth and lets-roll.
Beads: `bd_521Studios-lwkro` (retire Postgres), `.1` (this design).

Devon, 2027-01-01: "the goal is to get lets roll off of postgres, in part by retiring functionality into go services, and then retire the rest into services". This is the last and largest piece. When it's done, Rails, Postgres and Redis can go, and Let's Roll is a static page over Go services.

**In short:** a new Go service, `play-service`, holds everything that happens at the table. Games move to it **one at a time**, between sessions, and each can move back. Nobody's campaign moves until a made-up game and a test game have been played on it.

The tables and keys are in lets-roll `docs/postgres-retirement.md` ("Target stores"), with two changes (521-Dice, 2027-01-01): rolls are keyed by time and then id, because the newest 1,000 are by time, and the roster copy has an item of its own, `ROSTER`. This document adds the service itself and replaces that plan's step 6, which moved every game in one switch.

## Who holds what

| Service | Holds |
|---|---|
| **play-service** (new) | Sheets (shortcuts, variables, their order), rolls, group rolls, initiative, encounters and their creatures, conditions, game settings, the viewer link, open connections |
| **membership-service** | Games, characters, portraits with their spares, the Pixels coordinator role, and now also the writing: create, rename, archive, change of GM, reorder, invite, claim, leave, give or take the role ([membership-service.md](membership-service.md), stage 3) |
| **auth-service** | Sign-in, and acting as someone ([impersonation.md](impersonation.md)) |
| **dice-service** | Rolling |

It's Go on Lambda with one DynamoDB table and tofu in its own repo, like the others. There's no Redis and nothing that runs all day.

## How a change reaches everyone at the table

1. The page sends the change over HTTPS. The WebSocket only carries news to the page, never changes from it.
2. The service checks who's asking, then saves the change together with the game's new **change number**. It reads the number first and saves only if nobody has changed it since. If someone has, it waits a moment and works the change out again on the new data. A roll is rolled once, and only its save is repeated.
3. It sends the news to every open page in that game at once, before it answers. A table has about ten, so no queue or stream is needed. It waits a second at most, so one dead phone can't hold up a roll, and forgets connections that are gone.

**The change number is what makes this safe.** A page that sees a gap waits about a second for the missing message, then loads the game again. Today a page that loses its connection reconnects but never asks what it missed.

- **One change, one message,** holding a list of everything it changed. Calling for initiative touches the group roll, the GM's character and the turn order; in three messages with one number, losing one would go unnoticed. Each entry keeps today's form (`action`, `type`, `model`), so the page's code for them stays. A message that's too big says only "load again".
- **Everyone gets every number,** with an empty list if there's nothing they may see. Otherwise each hidden GM roll would look like a gap to the players. Someone with the browser's developer tools open could tell that something hidden happened, but not what. We accept that, as at a table where the GM rolls behind a screen.
- **"Still here" goes out every 30 seconds** while the tab is visible, and at once when it comes back into view or reconnects. Its answer carries the number, and so does the answer to joining. That's how a page finds out if the last message never came.
- **Loading a game reads the number first** and the rest after it. So a page may be told something it already has, but can't miss anything. It ignores a number it has already handled.
- **Every new thing the page sends has an id the page made.** If the answer is lost and the page tries again, it gets the same roll back, not a second one. The id is saved as an item of its own, in the same write as the change, and expires after a day. A roll's own key can't do this, because it starts with the time.
- **Limits we have to live with:** API Gateway closes a connection after 10 minutes with no traffic and after 2 hours in any case, and carries at most 128 KB a message. So the page reconnects by itself, and waits a little longer after each failed try.

### When dice-service doesn't answer

Rolling must not stop a game night. play-service uses dice-service's own roller as a Go package, **only as the fallback**, so the rules can't drift apart.

- play-service makes the roll's id. With no answer in 2 seconds, it asks once more with the same id, and dice-service returns the roll it already made, if it made one. Only then does play-service roll by itself.
- A formula that's wrong is shown to the player as wrong, and never falls back.
- Such a roll is marked as made without the quantum source. It isn't in the fairness numbers or the player's dice history, because dice-service didn't roll it.
- Each one is logged, and an alarm goes off, so this can't quietly become normal.

dice-service needs two small changes first: accept a roll id from a service, and let other repos import its roller. Between the end of Let's Roll's own dice code and a game's move, Rails has no fallback and shows an error. That's temporary.

## Who sees what

The rules are in Rails' `ViewerPayload` and `InitiativePayload`, and they move unchanged: players don't see the GM's rolls, hidden creatures, or a creature's hit points and real name, and the viewer page sees less still. They're the riskiest thing to copy, because a mistake shows players a secret.

- **Players get what's left of the newest 1,000 rolls** after the GM's hidden ones are taken out, as today, not 1,000 they may see.

- One Go function makes the answer for the GM, one player, or a viewer. Loading a game and sending a message both use it, so they can't disagree.
- **Checked on every message, as today.** The service reads the game's roster, its viewer link and its open connections, and nothing else of the game. A connection gets the message only if its person is still in the roster, or its viewer link is still the current one.
- **Joining:** the page connects, then sends its token or viewer link as the first message, never in the address, so neither lands in a log. A join later than 10 seconds after connecting is refused, and a connection that hasn't joined is sent nothing. Lambda can't close a silent one by itself; API Gateway does, after 10 minutes.
  - The token is checked exactly as on an HTTPS call: signature, issuer, audience and expiry, and an ID token (one with `azp`) is refused.
  - When it expires, the connection gets nothing more until the page sends a new one. That must be for the same person, and the same administrator if someone is being acted as, or the connection is closed.
  - On sign-out the page closes its own connection. A sign-out elsewhere or a password reset takes up to 15 minutes to reach it, as with every 521 API.
- CloudFront carries the connection, and the service refuses one that didn't come through it, or that comes from another site's page.

### The roster

play-service keeps a copy of each game's roster, so rolls and combat carry on if membership is down.

- Membership sends each change as soon as it's saved, with the roster's version, and tries again every minute until it's accepted. What's waiting to be sent is saved in the same write as the change itself, so a crash can't lose it.
- So someone removed from a game loses it at once. If play-service can't be reached, they lose it within about a minute of it coming back, and a former GM keeps the GM's view for as long. That's slightly weaker than today, when Let's Roll refuses the change instead.
- Every game load asks membership too, and uses the copy if it gets no answer.
- **The Pixels coordinator role comes with the roster.** It lets a player send Pixels rolls as any character in that game, so they can set up dice for the others, and nothing more: they see what any player sees. play-service checks it on each such roll. Only the GM gives or takes it. It counts only while the person is in the game, and leaving ends it.
- **The copy is replaced whole, so it holds only what membership sends,** with its version. An older version never replaces a newer one. What play-service owns itself, such as initiative or a character's Pixels link, is kept in other items.
- Only a character marked deleted loses its sheet. One that's merely missing from an answer keeps it.

## The API

Under `/api/play`, for the page and for personal access tokens alike, with an `openapi.yaml` from the first version ([public-api.md](public-api.md)). The scopes are the ones already planned: `lr.read`, `lr.write`, `lr.roll`.

| Routes | For |
|---|---|
| `GET /games/{id}` | Everything the page needs to start, in place of the state Rails writes into the HTML |
| `GET`, `POST /games/{id}/rolls` | Roll, and older rolls. `ej33.10` is built here, not in Rails |
| `/games/{id}/sheets/{character}` | Shortcuts, variables and their order. One document, saved with its version |
| `/games/{id}/initiative` | Join, set, next turn, conditions, end |
| `/games/{id}/encounters`, `.../creatures` | Creatures, damage, pulling from Encounter Builder |
| `/games/{id}/group-rolls`, `/settings`, `/viewer-link` | As named |
| `GET /viewer/{link}` | The viewer page. No sign-in |

- **Encounter Builder's pushes and kills, and forwarded Pixels rolls,** keep their `/api/v1` addresses and tokens.
- **Acting as someone** is auth-service's: an hour at most, with a banner. The service writes one record for each change made that way, kept for a year: who, what kind of thing, and when, never its content. Let's Roll's rules for admin tokens move here too ([admin-tokens.md](admin-tokens.md) §4). A roll made that way goes to dice-service with the token's `act.sub` and `sid` as `acted_by` and `acted_sid` ([impersonation.md](impersonation.md)).
- **Deleting or copying a person's data** ([delete-my-data.md](delete-my-data.md)) is in the first version, not added later.

## The page

It becomes a static site like Encounter Builder's, and signs in like it. Someone already signed in to any 521 app isn't asked again ([sso.md](sso.md)). It stays in the lets-roll repo, which is all that repo holds once Rails is gone. Links to games and viewer pages people already have keep working.

**Signing in** (521-Auth, tried on staging in Chromium; Safari and Firefox still to test):

- One silent try as a full-page redirect on first load, as in Encounter Builder. It works from lets-roll.org too, though not in a hidden frame.
- A new public client, `lets-roll-web-<env>`, with callback and sign-out addresses on all three production hosts. Each host keeps its own tokens. Registering it in production needs Devon's yes.
- play-service accepts that audience from the page, and `lets-roll-<env>-api` from personal access tokens, whose scopes it checks.
- **The new page lives under `/play/` while Rails is there.** CloudFront sends `/play/*` to it, and Rails serves nothing under that path. For a moved game, Rails redirects `/games/<id>` to `/play/games/<id>`, and a viewer link in the same way, so old links keep working. Once Rails is gone the page takes the plain addresses, and `/play/` ones still open.
- **The callback is `/play/auth/callback`,** for the silent try and the normal sign-in, and it stays there when Rails is gone. Rails already uses `/auth/callback` on the same hosts, and auth-service matches the address exactly (521-Auth). After sign-out the person lands on `/`, as today.
- **While Rails is still there,** both pages share a host, so signing out in Rails also deletes the new page's tokens. Otherwise the next person at that computer could see someone else's games for up to 15 minutes.

**First, inside today's app:** put every server call behind one module, and read the starting state in one place. Nothing changes for players. Moving to the new service is then a change in two files, not in thirty. That's two pull requests (lets-roll's review has the counts):

1. The server calls. Mostly mechanical.
2. The starting state. Riskier: about 25 files read it at the moment they load, and later it arrives by request, so the page's store has to be made after it.

**Before either, one kept browser test:** a GM, two players and a viewer join, roll, take turns and lose a connection. The page has no JavaScript tests today. This one is run again at every later step.

**Every id the page gets is a number.** It compares ids exactly in about 60 places, and `"12"` isn't `12` there. Membership sends character ids as text, so play-service turns them into numbers as they come in.

## Moving a game

**One game at a time.** All live data belongs to one game, so no game is ever written by two systems. Each game has one **home**, Rails or play-service, recorded in Rails and in membership.

While games are in both places:

- Membership refuses Rails' roster for a game that has moved.
- For a moved game, Rails sends its page to the new one, and passes calls from Encounter Builder and dice-service on, the per-character Pixels link included.
- **Rails refuses every write to a closed or moved game, in the database.** About 20 controllers, two background jobs and some commands run by hand reach live data, each in its own way, so one check in Rails' code would miss some. A Postgres trigger on the live tables catches them all, the console too; one check before the controllers gives people the readable message. lets-roll suggested it and it's untried, so it's built and tested first. Both are deleted with Rails.
- **What else must know that a game has moved:** the job that puts a room back in Encounter Builder (it would use Rails' old copy), membership's daily resend (it skips moved games, or its alarm goes off every day), and the commands that delete or copy a person's data (they must reach play-service too).
- **The old Pixels link for a whole person must be gone before the first move** (`ej33.21`). It picks the game by looking at that person's latest rolls in all their games, and Rails can't see a moved game's.
- **Numbers keep working.** Rails keeps counting where it is, and a moved record keeps its number. play-service numbers new things from 1,000,000, with **one counter for all games**: in Rails an id is unique in its whole table, so with a counter per game two games could not both move back. Membership numbers new games and characters in the same way. The trial in production reports the highest id in each table, and each move checks that Rails is still well below 1,000,000.

**The move itself takes seconds**, and is one command:

1. **Check that nobody is playing.** It refuses if the game has had a roll, a turn or any other change in the last 2 hours. It warns if a page is still connected, but doesn't refuse, because people leave tabs open for days. Deleting something leaves no time behind, so this can miss it; steps 2 and 4 still protect it. It can't see a game about to start, so ask the GM when they play next. A fight left standing between sessions is fine: turn order, damage and conditions all come along.
2. **Close the game in Rails.** Any change is refused with "This game is being moved. Try again in a minute." Closing waits for requests and jobs already running, or a roll that had just started would land after the copy. With the trigger, each write holds a shared lock on the game's row and closing takes the full one.
3. **Copy it,** with its settings and every roll. What membership starts writing for this game goes there in the same step: roles, spare portraits, and open invitations.
4. **Compare.** Work out the starting state for the GM, for each player and for the viewer, from both systems. They must be the same, apart from a short fixed list that differs for good reasons, such as tokens and links to other apps. What comes from another service by then (portraits, invitations, the person) is compared with that service. Loading a game in Rails can itself save a missing viewer link, turn order or character token, so that is done before closing. If anything else differs, the game opens again in Rails and nothing has happened.
5. **Change its home.** Open pages are told to reload. One that missed it is told when it next tries to change something.

**Going back:**

- If nothing has changed since the move, change the home back. Nothing is lost.
- If people have played, a second command copies the game back first, then compares in the same way. It's tested by moving games there and back and finding Rails' tables the same as before.
- Rails keeps its own copy, untouched, until the end.

**The order:**

1. **A trial in production that moves nothing:** copy every game, compare, then delete the copies. This finds the odd old data that staging doesn't have. It prints counts, the highest ids and the names of fields that differ, never anyone's content.
2. A made-up game, with a full fight, a viewer page, Pixels, and a push from Encounter Builder.
3. Devon's own test game, for as long as they like.
4. **One of Devon's own campaigns, for one session,** with someone watching and the way back ready. Devon names it when we get there.
5. All the rest, outside game time. New games start in play-service from then on.
6. Thirty days later auth-service stops telling Rails about sign-outs, or each one would fail and raise an alarm. Then Rails is turned off, then a last snapshot is taken and the database deleted.

## Building it

Each step is useful or testable by itself, on staging, with no effect on production.

1. **Page:** the kept browser test, then the server calls and the starting state (in today's app).
2. **Service:** the table, sign-in, loading a game, who sees what, and the change number with its message format. Its tests run the same made-up games through Rails and Go, and the answers must match: number types, Rails' time format and the order of lists included. The defaults for group rolls come from every group roll a game ever had, so they're kept as a record of their own. From here every step adds to those games.
   - **Then the trial in production that moves nothing** (above). It's part of the plan, and each run still needs Devon's yes. Odd old data is cheapest to find before the rest is built on it. It runs once more before the first move.
3. **Live messages,** with game settings as the first thing that can change.
4. **Sheets and rolls,** with group rolls and Pixels.
5. **Initiative, creatures and conditions,** with Encounter Builder.
6. **Membership's writing,** and its pages, with the coordinator role and the spare portraits. It's in another repo and depends on neither 4 nor 5, so it's built beside them.
7. **Moving there and back,** then the order above.

Before step 4: dice in production, and dice-service's two changes. Before step 7: portraits in membership, and the old Pixels link gone. Deleting and copying a person's data grows with each step, so nothing is stored that they'd miss.

521-Dice's split into pull requests is in its review of #221. Keeping the role and the spare portraits adds to it, but adds no step (521-architect's estimate):

| Where | Added |
|---|---|
| membership-service, step 6 | The role goes in with its other roster writes. One more small pull request for the list of spares: add, name, delete |
| play-service, step 4 | One check, in the pull request for Pixels rolls. One more case in the "who sees what" tests |
| lets-roll | The Avatars panel and the role's settings stay, and call membership. Both are in the two page pull requests anyway |

**What could go wrong, and what catches it:**

| Risk | Caught by |
|---|---|
| A player sees something meant for the GM | One function decides it, compared with Rails for every role, on made-up games and on every move |
| A page quietly stops hearing news | The change number |
| A roll or change is lost in the move | Nobody is playing, Rails is closed, and both sides are compared |
| It's slow after a quiet spell | Measured at step 2. Go services here usually start in well under a second; if it's noticeable, keep one ready |

## Decisions

Devon, 2027-01-01, through pm-521-studios:

1. **Who builds it:** 521-Dice builds the service and membership's writing. lets-roll does the page and the Rails side, and compares the two.
2. **Dropped: encounters built and saved by hand in Let's Roll.** A GM can still add creatures straight into a fight, so Let's Roll works alone, and can still bring in encounters from Encounter Builder. The hidden encounter behind such a fight stays in the store. The trial counts any that were saved by hand, and their GMs are told before their game moves.
3. **Kept: the Pixels coordinator role and the spare portraits.** 521-architect had proposed dropping both. They move to membership-service.
4. **The first real campaign is one of Devon's own,** after the made-up games and the test game.
5. **The trial copy in production is part of the plan.** Each run still needs Devon's yes.

The old Pixels webhook link for a whole person goes too. That was planned before this design (`ej33.21`).
