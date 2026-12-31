# Admin Tokens: Acting as Any Account from a Script

Status: PROPOSED. Bead `bd_521Studios-0l88p` (P2). Owner: 521-architect. 521-auth builds auth-service's part, then each app takes its own. **Nothing is built until Devon has approved the short version, and production needs his yes.**

Devon, 2026-12-31: "so as admins, we should be able to mint universal api tokens so we can fix bugs". Asked how far one reaches, he chose "Everyone, for one hour", over one person at a time and over a long-lived token.

[impersonation.md](impersonation.md) covers an admin acting as someone in the browser. This is the same thing for a script, through the public API ([public-api.md](public-api.md)).

## In short

- An admin makes an **admin token** on their account page, with their password. It ends within an hour.
- **No app accepts it.** It does one thing: auth-service trades it for a 5-minute token for one named person, in one app, with a reason. Each trade is recorded for a year.
- The 5-minute token is an ordinary API token for that person, plus the admin's id. Apps check it as they check any personal token (PAT).
- **A leaked admin token opens every account until it ends.** The trade makes each use visible. It doesn't make a leak harmless. Devon was told this when he chose.

## 1. Making one

On `/account`, a section only holders of the new role see. It doesn't need to be opened from an app, since nothing goes back to one.

- **Role: `admin_tokens`,** on the principal, set with `bin/set-role`. In production only Devon grants it, to the two admins. `admin` and `impersonator` don't include it: neither was given with this in mind.
- It asks for what it's for (required, up to 500 characters) and the password, under sign-in's throttle, as for making a PAT. An admin who only signs in with Google sets a password first, as today.
- The token is shown once: `521_adm_<id>_<secret>`, with its own prefix, so secret scanners and people can tell it from a PAT. Only the secret's hash is stored.
- It ends after 1 hour. There's no choice of length and no renewal.
- **It ends early** by a button in the same section, by the maker's password change or "sign out everywhere", or when the role is taken away. The section lists every live admin token, whoever made it, and either admin can end any of them: the one who notices a leak may not be the one who made it.
- **Every one made raises an alarm** on the shared topic, which posts to Discord. It has its own log line (`ADMIN_TOKEN_CREATED`) and alarm, so it can't be mistaken for a browser session.

## 2. Trading it for one person

The PAT grant with two more fields. `POST <issuer>/oauth/token`:

| Field | Value |
|---|---|
| `grant_type` | `client_credentials` |
| `client_id`, `client_secret` | the token's id, and the whole token |
| `scope` | one app's scopes, such as `eb.read`. Required |
| `act_as` | the person's email address or account id |
| `reason` | required, up to 500 characters |

auth-service checks the secret under the PAT throttle, that the token is live, that its maker still holds the role on the same `pw_version`, and that the person exists and isn't the maker. Then it writes the record, and only then answers with the token. If the record can't be written, there's no token.

The token:

- `sub` = the person, `act: {sub: <admin>}`, `aud` = `["<app>-<env>-api"]`, `scope`
- `amr: ["pat", "impersonate"]`. `pat` keeps every refusal that personal tokens already get: Let's Roll never creates a user from one, and report-service refuses it. `impersonate` says what it is.
- `sid` = the record's id, `exp` = 5 minutes or the admin token's end, whichever is first
- no roles, no refresh token, and a `jti` that /userinfo refuses

A longer job trades again, which writes another record. `act_as` or `reason` with a PAT or a service client is refused, never ignored.

**Read unless it must write.** A job asks for `<app>.read` until it has something to change. That's a rule for people and Claudes; auth-service gives either.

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
| Roll dice as someone | auth-service gives no `dice.write` or `lr.roll`: a roll can't be taken back and the table sees it. Let's Roll refuses `act` on any future roll route, because `lr.write` includes rolling |
| Share something, or join something, in someone's name | Each app refuses it: §4 |

**Deleting is allowed.** A wrong copy of a module may have to go. The job reads and keeps what it is about to change or delete first, and removes that copy when the fix is confirmed.

**In Let's Roll it does little for now.** `/api/v1` lists games and members and can create a game. Characters, monsters and rolls aren't in the API yet, so a fault there still needs the browser, or the database with Devon's yes.

## 4. What each app does

A token with `act` already works in the apps' PAT checks. What's missing:

1. **Refuse sharing and joining** when the token has `act`: 403, `error: "not_while_acting"`. This covers the browser's impersonation too, which has the same gap today.
   - Encounter Builder: making a module invite, and accepting one ([module-sharing.md](module-sharing.md), being built).
   - Party Treasure: making the party's invite link, and claiming one.
   - Monster Lab: sharing a creature with everyone, or changing its credit.
   - Taking sharing away stays allowed, since that may be the fix.
2. **Log each write** with `act`, `sub`, method and path, and add `sid`, which ties the line to its record. Encounter Builder, Party Treasure and Monster Lab log all but `sid` today. Let's Roll's `/api/v1` logs none of it. dice-service needs nothing: it only gets `dice.read`.
3. **A test for each:** a token with `act` is refused on those routes, and a write logs all three ids.

An app's scopes stay off for admin tokens until that app has shipped this. auth-service holds the list, so an app can't be opened by accident.

## 5. Records

- `pk ADMINTOKEN#<id>`: who made it, what for, when, its end, an early end and by whom, the secret's hash, `pw_version`.
- `pk ADMINTOKENS`, `sk ADMINTOKEN#<id>`: the listing copy for the page, with no hash.
- **Each trade is an `IMPERSONATION#` record,** the browser's kind, plus the admin token's id and the scopes. One place answers "who has acted as this account". Its log line is `ADMIN_TOKEN_USED`, with ids only: never an address or the reason.
- All of it is kept a year after it ends, then expires. The live checks read the end times, never the expiry.

The record says who, when, why, which app, and whether it could write. **What was changed is only in the app's log,** which goes within 90 days.

**The person isn't told automatically,** as with the browser. Someone who asks gets an answer by hand: when, and what was done ([delete-my-data.md §3](delete-my-data.md)). Reasons are therefore written so that the person could read them.

## 6. Handling the token

- **A small command in auth-service, `bin/act-as`, is the only thing that touches it.** `bin/act-as <env> save` takes the token at a hidden prompt and writes a file only its owner can read, outside every repo. `bin/act-as <env> --as <person> --scope eb.read --reason "…" --out <file>` trades it and writes the 5-minute token as a header file for `curl -H @<file>`. Neither token is ever printed or put on a command line. `bin/act-as <env> end` deletes the files.
- Never in chat, a bead, a pull request, a log or an artifact. The same goes for what a job reads: a person's content stays out of beads and public repos, and people are named there by account id.

**Rules for Claude sessions:**

1. In production, a person makes the token: a Claude never signs in as an admin to make one.
2. **Each production job needs Devon's yes, through the PM.** The request names the people, the apps, read or write, and what will change. The yes covers that job and nothing found on the way.
3. One session does the job. It doesn't pass either token to another session or a subagent.
4. It ends the token when the job is done, and the PM checks the records against what was asked.
5. On staging, a lane may use one for test accounts without asking. A real person's account on staging follows rule 2.

**What these rules don't stop:** every Claude on the same machine runs as the same user, so any of them could read the file during that hour. A short life, one job at a time and the record are the protection.

## 7. Acting as the other admin

impersonation.md forbids acting as anyone with `admin` or `impersonator`. Both admins have such a role, so with that rule this couldn't do the job it came from: loading a module into the other admin's account.

**Recommended: allow it here, and keep the browser's rule.** The ban is there so that nobody gains rights by acting as an admin. This token carries no roles, is limited by scope and can't reach `/account`, so there are none to gain. The other admin's private modules and parties do become readable, which is why it's Devon's decision.

## 8. Privacy policy

Three changes, published before or with the first production use. The words go to Devon through the PM.

1. An administrator acts as an account to find **or fix** a fault, and may do it with a script.
2. An administrator may do it to put something in an account that its owner asked for. The policy covers only faults today.
3. If a Claude does the job, Anthropic's tools see what it reads there. The policy says today that they may read a problem report, and nothing more.

## 9. Order

1. Devon approves the short version and answers the questions below.
2. auth-service: the role, the page section, the trade, the records, the alarm, and `bin/act-as`, with every app off. 521-design checks the section.
3. Encounter Builder first, then Party Treasure and Monster Lab, then Let's Roll: §4, then that app is turned on in staging.
4. Production: the policy, then auth-service, the role for both admins, and each app, on Devon's yes.

## Decisions for Devon

1. **May one admin act as the other?** Recommended: yes, for these tokens only (§7).
2. **May a Claude use one on real people's accounts?** Recommended: yes, one job at a time on Devon's yes, once the policy says so (§6, §8).
3. **No sharing, joining or rolling dice in someone's name.** Recommended: yes, never (§3).
4. **Is the person told?** Recommended: only when they ask, as decided for the browser (§5).
