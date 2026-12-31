# Admin Tokens: Acting as Any Account from a Script

Status: PROPOSED. Bead `bd_521Studios-0l88p` (P2). Owner: 521-architect. 521-auth builds auth-service's part, then each app takes its own. **Nothing is built until Devon has approved the short version, and production needs his yes.**

Devon, 2026-12-31: "so as admins, we should be able to mint universal api tokens so we can fix bugs". Asked how far one reaches, he chose "Everyone, for one hour", over one person at a time and over a long-lived token.

[impersonation.md](impersonation.md) covers an admin acting as someone in the browser. This is the same thing for a script, through the public API ([public-api.md](public-api.md)).

## In short

- An admin makes an **admin token** on their account page, with their password. It ends within an hour.
- **No app accepts it.** It does one thing: auth-service trades it for a 5-minute token for one named person, in one app, with a reason. Each trade is recorded for a year.
- The 5-minute token is an ordinary API token for that person, plus the admin's id. Apps check it as they check any personal token (PAT).
- **It only reads, unless its maker chose "read and change".**
- **A leaked admin token opens every account until it ends.** The trade makes each use visible. It doesn't make a leak harmless. Devon was told this when he chose.

## 1. Making one

On `/account`, a section only holders of the new role see. It doesn't need to be opened from an app, since nothing goes back to one.

- **Role: `admin_tokens`,** on the principal, set with `bin/set-role`. In production only Devon grants it, to the two admins. `admin` and `impersonator` don't include it: neither was given with this in mind.
- **It asks whether the token may only read (the default) or read and change.** The choice is stored on the token and checked at each trade, so a leaked read-only token changes nothing.
- It asks for what it's for (required, up to 500 characters) and the password, under sign-in's throttle, as for making a PAT. An admin who only signs in with Google sets a password first, as today.
- The token is shown once: `521_adm_<id>_<secret>`, where the id is `adm` and a ULID, with its own prefix, so secret scanners and people can tell it from a PAT. Only the secret's hash is stored.
- It ends after 1 hour. There's no choice of length and no renewal.
- `adm` keeps the id apart from PAT ids and registered client ids. auth-service refuses it everywhere but the trade, as it does PATs, so it can't authenticate for introspect, revoke, code or refresh.
- **It ends early** by a button in the same section, by the maker's password change or "sign out everywhere", or when the role is taken away. The section lists every live admin token, whoever made it, and either admin can end any of them: the one who notices a leak may not be the one who made it. A 5-minute token already traded keeps working until it runs out.
- **Every one made raises an alarm** on the shared topic, which posts to Discord. It has its own log line (`ADMIN_TOKEN_CREATED`) and alarm, so it can't be mistaken for a browser session. Two made within about a minute may give one post; the page lists both.

## 2. Trading it for one person

The PAT grant with two more fields. `POST <issuer>/oauth/token`:

| Field | Value |
|---|---|
| `grant_type` | `client_credentials` |
| `client_id`, `client_secret` | the token's id, and the whole token |
| `scope` | one app's scopes, such as `eb.read`. Required |
| `act_as` | the person's email address or account id |
| `reason` | required, up to 500 characters |

auth-service checks the secret under the PAT throttle, that the token is live, that its maker still holds the role on the same `pw_version`, that the scopes fit what the token may do, that the app is turned on (§4), and that the person exists and isn't the maker. Then it writes the record, and only then answers with the token. If the record can't be written, there's no token.

The token:

- `sub` = the person, `act: {sub: <admin>}`, `aud` = `["<app>-<env>-api"]`, `scope`
- `amr: ["pat", "impersonate"]`. `pat` keeps every refusal that personal tokens already get: Let's Roll never creates a user from one, and report-service refuses it. `impersonate` says what it is.
- `sid` = the record's id, `exp` = 5 minutes or the admin token's end, whichever is first
- no roles, no refresh token, and a `jti` that /userinfo refuses

A longer job trades again, which writes another record.

- **`act_as` or `reason` with a PAT or a service client is refused.** The library ignores unknown fields, so without this check a PAT would get an ordinary token for its owner.
- **Both are read from the POST body only** and refused in the URL, which gets logged.
- **The scopes an admin token can get are a list of their own:** `eb`, `pt` and `ml` read and write, `lr.read` and `dice.read`. `lr.write` is left out: today it only creates a game, and it includes rolling. A scope added for PATs later isn't in it until someone decides so.

**Rejected:**
- **A token every app accepts directly,** with the person in a header. Each app would need new code to trust it, and an app that forgot to record a use would leave no trace.
- **The browser's token exchange** (RFC 8693). It needs an app's sign-in token as the second half, which a script doesn't have. Its result also carries a person's full rights, with no scopes.
- **A limit on how many people one token reaches.** Devon chose everyone. The record shows the number afterwards.

## 3. What it can't do

| Never | What stops it |
|---|---|
| Change a password, email or sign-in method, make or revoke a PAT, sign someone out | Only `/account` does these, and it takes a browser session, never a token |
| Delete an account, change a role | Only our own commands do these; no app has a route |
| Use the person's own admin rights | The token carries no roles, so Monster Lab's moderation and the problem reports stay shut |
| Make another admin token, or trade itself on | auth-service takes only `521_adm_` tokens for this |
| Roll dice as someone | `dice.write`, `lr.roll` and `lr.write` aren't on the list. A roll can't be taken back, and the table sees it |
| Share, join or trade in someone's name, or change a live game | Each app refuses it: §4 |
| Read the person's email address | /userinfo refuses the token, and Let's Roll's `/me` leaves it out: §4 |

**Changing something that's already shared is allowed,** such as a module with guests or a creature everyone can see. Others see the change, and that may be the fix.

**Deleting is allowed.** A wrong copy of a module may have to go. The job reads and keeps what it is about to change or delete first, and removes that copy when the fix is confirmed.

**In Let's Roll it does little for now.** An admin token can list a person's games and their members, and that's all. Characters, monsters and rolls aren't in the API yet, so a fault there still needs the browser, or the database with Devon's yes.

## 4. What each app does

A token with `act` already works in the apps' PAT checks. What's missing:

1. **Refuse what other people would take as the person's own act,** when the token has `act`: 403, `error: "not_while_acting"`. This covers the browser's impersonation too, which has the same gap today.
   - Encounter Builder: making a module invite and accepting one ([module-sharing.md](module-sharing.md), being built). Sending an encounter to combat, marking a kill, and releasing treasure, retry included.
   - Party Treasure: making the party's invite link and claiming one. Creating, accepting, declining or cancelling a trade. Making a Let's Roll game from a party.
   - Monster Lab: sharing a creature with everyone, or changing its credit.
   - Taking sharing away stays allowed, and so does unclaiming a character: undoing a wrong one may be the fix.

   Combat, kills and the new game also matter for another reason: the two apps pass the caller's token on to Let's Roll, which accepts it. Without the refusal, turning on Encounter Builder would open writes in a live Let's Roll game before Let's Roll had done its part.
2. **Log each write** with `act`, `sub`, method and path, and add `sid`, which ties the line to its record. Encounter Builder, Party Treasure and Monster Lab log all but `sid` today. Let's Roll and dice-service have nothing to log, since they only get reads.
3. **Let's Roll leaves the email address out of `/me`** when the token has `act`.
4. **A test for each:** a token with `act` is refused on those routes, and a write logs `act`, `sub` and `sid`. In Monster Lab, also: a token for an admin's account gets a 403 on the admin routes.

An app's scopes stay off for admin tokens until that app has shipped this. auth-service holds the list, so an app can't be opened by accident.

## 5. Records

- `pk ADMINTOKEN#<id>`: who made it, what for, when, its end, an early end and by whom, the secret's hash, `pw_version`.
- `pk ADMINTOKENS`, `sk ADMINTOKEN#<id>`: the listing copy for the page, with no hash.
- **Each trade is an `IMPERSONATION#` record,** the browser's kind, with the admin token's id as its client, plus the scopes. It has no listing copy, so the browser's list of live sessions doesn't show it: there would be nothing to end but the admin token. One place answers "who has acted as this account". Its log line is `ADMIN_TOKEN_USED`, with ids only: never an address or the reason.
- `bin/admin-token-uses <env> <id>` lists one token's trades, read-only.
- **Deleting a person leaves these records,** as it leaves the browser's. They name people as admin and target, not as `sub`, so `forget` neither lists nor deletes them, and a reason can name someone. delete-my-data.md §3 gets this when it's built.
- All of it is kept a year after it ends, then expires. The live checks read the end times, never the expiry.

The record says who, when, why, which app, and whether it could write. **What was changed is only in the app's log,** which goes within 90 days.

**The person isn't told automatically,** as with the browser. Someone who asks gets an answer by hand: when, why, and what was done if the log still has it ([delete-my-data.md §3](delete-my-data.md)). Reasons are therefore written so that the person could read them.

## 6. Handling the token

- **A small command in auth-service, `bin/act-as`, is the only thing that touches it.** `bin/act-as <env> save` takes the token at a hidden prompt and writes a file only its owner can read, outside every repo. `bin/act-as <env> --as <person> --scope eb.read --out <file>` asks for the reason, or reads it from a file, trades the token and writes the 5-minute one as an `X-Access-Token` header file for `curl -H @<file>`. (CloudFront overwrites `Authorization` in front of Encounter Builder and Party Treasure.) Neither token is ever printed or put on a command line. `bin/act-as <env> end` deletes the files.
- Never in chat, a bead, a pull request, a log or an artifact. The same goes for what a job reads: a person's content stays out of beads and public repos, and people are named there by account id.

**Rules for Claude sessions:**

1. In production, a person makes the token: a Claude never signs in as an admin to make one.
2. **Each production job needs Devon's yes, through the PM.** The request names the people, the apps, read or change, and what will change. A job that only looks gets a read-only token. The yes covers that job and nothing found on the way.
3. One session does the job. It doesn't pass either token to another session or a subagent.
4. It deletes the token's files when the job is done, and says so. The maker then ends the token on the page, or it runs out. The PM checks its trades (`bin/admin-token-uses`) against what was asked.
5. On staging, a lane may use one for test accounts without asking. A real person's account on staging follows rule 2.

**What these rules don't stop:** every Claude on the same machine runs as the same user, so any of them could read the file during that hour. A short life, one job at a time and the record are the protection.

## 7. Acting as the other admin

impersonation.md forbids acting as anyone with `admin` or `impersonator`. Both admins have such a role, so with that rule this couldn't do the job it came from: loading a module into the other admin's account.

**Recommended: allow it here, and keep the browser's rule.** The ban is there so that nobody gains rights by acting as an admin. This token carries no roles, is limited by scope and can't reach `/account`, so there are none to gain. The other admin's private modules and parties do become readable, which is why it's Devon's decision.

## 8. Privacy policy

Three changes, published before or with the first production use. The words go to Devon through the PM.

1. An administrator acts as an account to find **or fix** a fault, and may do it with a script.
2. An administrator may do it to put something in an account that its owner asked for. The policy covers only faults today.
3. If a Claude does the job, Anthropic's tools see what it reads there. The policy says today that they may read a problem report, and nothing more. Email addresses stay out of it (§3), because one that came from Google falls under Google's limits on passing data on: the person running the job turns an address into an account id first.

## 9. Order

1. Devon approves the short version and answers the questions below.
2. auth-service: the role (`bin/set-role` accepts only two today), the page section, the trade, the records, the alarm, `bin/act-as` and `bin/admin-token-uses`, with every app off. 521-design checks the section.
3. Encounter Builder first, then Party Treasure and Monster Lab, then Let's Roll. Each ships §4, and is then turned on in staging. dice-service needs no change.
4. Production: the policy, then auth-service, the role for both admins, and each app, on Devon's yes.

## Decisions for Devon

1. **May one admin act as the other?** Recommended: yes, for these tokens only (§7).
2. **May a Claude use one on real people's accounts?** Recommended: yes, one job at a time on Devon's yes, once the policy says so (§6, §8).
3. **Never share, join, trade, roll dice or change a live game in someone's name?** Recommended: yes, never (§3, §4).
4. **Is the person told?** Recommended: only when they ask, as decided for the browser (§5).
