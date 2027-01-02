# Impersonation Across Apps (Token Exchange)

Status: BUILT, and on in staging only (checked 2027-01-02): auth-service's token exchange, and the banner in Encounter Builder and Party Treasure (`bd_521Studios-cy73.10`, closed). In production no client has the impersonation flag, so it's off for every app; turning one on needs Devon's yes. Owner: 521-architect.

Devon, 2026-11-13: after the cut-over, support should be able to impersonate in the apps besides lets-roll (EB, PT), using RFC 8693 token exchange with an `act` claim.

## What it is for

Support, which today means Devon, sees an app exactly as a user does, to reproduce a bug. This is lets-roll's "developer impersonation" (lets-roll `docs/impersonation.spec.md`) carried to every app. That spec's rules still hold: impersonators get the user's full access (its FR6), and every action is marked as impersonated (FR4).

**Accepted 2027-01-01, not built:** it starts from an admin app instead of `/account`, and comes to every app ([admin-app.md §6](admin-app.md#6-acting-as-someone-in-every-app)).

This covers the browser. For a script, see [admin-tokens.md](admin-tokens.md) (auth-service's part is live, with every app off).

It is not a GM or player feature. Nobody without the role ever sees any of it, in line with [system-overview.md](system-overview.md)'s opt-in rule.

## Why a real subject swap, not lets-roll's "act as"

lets-roll's impersonation is app-level. `current_user` stays the impersonator, and an `Impersonation` row tells the app to act as a character. Copying that into EB and PT would mean:
- an impersonation table and role in each app, and
- a way for each app's forwarded GM check (`GET /api/v1/games/:id` on lets-roll) to answer as the target and not as the impersonator.

A token whose `sub` is the target does all of that with no app logic. EB, PT and lets-roll's forwarded checks already key everything on `sub`, so they see the target. The work sits in one place, auth-service. Each app adds only a banner and a log field.

**lets-roll keeps its own impersonation.** Its version is character-scoped and runs through the GameChannel. Moving it onto token exchange waits for M5, when its pieces leave Rails.

## Who may impersonate

- **One global role on the principal: `impersonator`.** Principals already carry global roles in `roles`, and the role goes into user tokens, so apps can show the entry. A role per app was rejected because "support" is one job, and it would add a second place to grant from.
- **It is set by a CLI, not in any UI.** It sits beside the existing client-registration tooling: `set-role --sub <sub> --add impersonator`, run against a given environment.
  - Workers may grant it in staging and in local seeds.
  - In prod, only Devon grants it.
- **Nothing is migrated from lets-roll's `impersonator` user role.** The holders are re-granted by hand, and today that's Devon.
- **lets-roll's admins get `admin` on auth-service** (`bd_521Studios-z5gz`). The target rule below checks only auth-service roles, and migrate doesn't copy lets-roll's `user_roles`. lets-roll has a single system role, `impersonator`, and its `admin?` is the same thing (`User#admin?` returns `can_impersonate?`). So:
  - Every principal whose lets-roll user holds `impersonator` gets `admin` on auth-service (`bin/set-role <env> --sub <id> --add admin`): once now, and whenever that role is granted in lets-roll later. `admin` only protects the principal as a target; it doesn't let them impersonate.
  - **That ends for new people** ([admin-app.md](admin-app.md) §4, 2027-01-01): `admin` will also open the admin app. Anyone given the lets-roll role from now on gets a role that only protects, and the target rule below then refuses that one too. It's made when someone first needs it.
  - The list for prod comes from lets-roll's prod database, so it's Devon's to run or approve.
  - Asking lets-roll at start time was rejected. It would make auth-service depend on lets-roll, for a role that leaves lets-roll at M5.

## The flow

The decision to impersonate (role check, target rules, reason, password re-entry) is made on the account page. Session, CSRF and re-auth already exist there ([public-api.md §3](public-api.md#3-account-ui-hosted-on-auth-service)). The apps only exchange the result.

1. **Start, on `/account`.** An impersonator who opens the account page from an app (`/account?client_id=<spa>&return_to=<url>`) sees one more section: "Impersonate a user". It asks for:
   - the target's email,
   - a reason (required, free text, kept in the audit record),
   - the impersonator's password, under the same per-email throttle as minting a PAT.

   The section shows only with a valid `client_id`/`return_to` pair, because the ticket has to go back to an app.
2. **auth-service checks the request:**
   - the actor holds `impersonator`,
   - the target exists, isn't the actor, and holds neither `impersonator` nor `admin`.

   It then writes the audit item (see below) and mints a **ticket**. The ticket is a JWT signed with the normal key, with:
   - `typ: imp+jwt`, `sub` = the target, `act: {sub: <actor>}`,
   - `aud` = `[<issuer>]`, `azp` = the SPA client id, `sid` = the impersonation id, `exp` = the session end,
   - no hex `jti`, so /userinfo refuses it.

   **The ticket's `aud` is never an app.** EB and PT accept a bearer token on its signature, issuer, `aud` and `exp`, and none of them check `typ`. A ticket with the SPA's `aud` would therefore be a 1-hour impersonated access token on its own. No app accepts the issuer as an audience, so a ticket presented as a bearer token fails.
3. **Back to the app.** auth-service redirects to `return_to#impersonation_ticket=<ticket>`. A fragment never reaches a server or an access log.
4. **The exchange.** The SPA strips the fragment and calls `POST <issuer>/oauth/token` with:
   - `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`
   - `client_id=<spa client id>`, with no secret. The SPA is a public client, as for sign-in, and there's no dedicated support client. zitadel always runs client-secret auth first, so auth-service lets a public client with an empty secret through, on this grant only. The actor token is the proof.
   - `audience=<spa client id>`. zitadel copies it into the minted `aud` as sent, so auth-service refuses any other value, empty included.
   - `requested_token_type` is `access_token` or left out. auth-service refuses `refresh_token` and `id_token`.
   - `subject_token=<ticket>`, `subject_token_type=urn:ietf:params:oauth:token-type:jwt`
   - `actor_token=<the impersonator's own access token for this SPA>`, `actor_token_type=urn:ietf:params:oauth:token-type:access_token`

   zitadel/oidc resolves the actor token itself, because `access_token` is a built-in type. The `jwt` subject type falls through to the store's `VerifyExchangeSubjectToken` (`TokenExchangeTokensVerifierStorage`). That function verifies the ticket's signature and `typ`, checks that the `IMPERSONATION#` item is live, and returns the target as subject.
5. **`ValidateTokenExchangeRequest` checks the binding:**
   - the actor token's `sub` equals the ticket's `act.sub`,
   - the actor token's `aud`, the ticket's `azp` and the `audience` parameter all equal the calling client,
   - the actor token carries no `act` itself (no chains) and its `amr` isn't `pat`,
   - the client has the impersonation flag (see below),
   - the actor still holds `impersonator`, and the actor's and the target's `pw_version` still equal the values stored on the item. Access tokens don't carry `pw_version`, so the item records both at start, right after the password re-entry.

   A ticket that leaks alone is useless: it only works with that actor's own live token, in that app.
6. **Re-exchange.** The ticket is reusable until the session ends, so the SPA re-exchanges when the impersonated token expires. It uses its own refreshed actor token and the same ticket.

The custom `requested_subject` parameter, and custom subject token types such as zitadel's own `user_id`, were both rejected. zitadel/oidc refuses any type outside the four RFC types, and the account page is where the checks belong anyway.

## Token shape

The impersonated access token:
- `sub` = the target, `act: {"sub": "<actor>"}` (RFC 8693 §4.1),
- `aud` = `["<spa client id>"]`, the one app that asked,
- `amr: ["impersonate"]`, `sid` = the impersonation id,
- `exp` = min(`iat` + 15 minutes, the session end),
- **no refresh token**, **no `roles`** (the target's roles are never handed to the actor), and the same scopes as a SPA token (none, so full user rights, as FR6 requires).

The session lasts 1 hour (see Decisions). To keep going, start again on the account page.

**Where impersonated tokens can't go:**
- No `-api` audience, so no PAT or agent path, and no `-svc` audience.
- Token exchange is enabled per SPA client, and only for clients whose app has shipped the banner below. zitadel only checks a global flag, so the flag lives on the client item (`register-client … --impersonation`), and the exchange refuses a client without it.
- They can't reach the account page, which uses its own cookie session. Password change, PAT minting and "sign out everywhere" are therefore out of reach already.
- They can't be used as an actor token, or to start another impersonation.
- The target can't be an impersonator or an admin.

**/userinfo** answers an impersonated token with the target's email, as it does for the target's own tokens, because the app has to act as the target.

**lets-roll's forwarded reads** (`/api/v1/games/:id`, `/members`) accept impersonated tokens with the EB or PT SPA audience unchanged. They answer as the target, which is the point.

## Ending it

- The session ends at its `exp`.
- The actor can end it early on `/account`, which lists their live sessions and has an "End" button that sets `ended` on the `IMPERSONATION#` item (the item stays, for the audit). From then on, no exchange succeeds, and tokens already issued die within 15 minutes.
- A password reset or "sign out everywhere" on either side ends the session. The exchange checks the actor's and the target's `pw_version` against the values stored at start.
- Ending a session in any of these ways stops new exchanges only. Tokens already issued run out within 15 minutes, as after a password reset.
- The banner's "Stop" in an app drops the impersonated token locally and goes back to the actor's own token. The session stays live until its end, which is harmless because it is bound to that actor.

## Audit

In auth-service's table:
- `pk IMPERSONATION#<ulid>`, `sk IMPERSONATION` → `actor`, `target`, `client_id`, `reason`, `started`, `ends`, `ended` (set by an early end), `actor_pw_version`, `target_pw_version`.
- `pk IMPERSONATIONS#<actor>`, `sk IMPERSONATION#<ulid>` → the listing copy, written in the same transaction (the PAT pattern).
- A Dynamo `ttl` 1 year after `ends`. The live check compares `ends` and `ended` and never relies on TTL deletion.

Log lines:
- `IMPERSONATION_STARTED actor= target= client= sid=` at start, and `IMPERSONATION_EXCHANGED sid= jti=` on each exchange (zitadel's `Create` hook).
- In prod, a metric filter on `IMPERSONATION_STARTED` with an alarm that publishes to the account's one shared alarm topic, `521studios-<env>-alarms` (Devon, 2026-12-27; auth-service #42). This uses the same pattern as `END_SESSIONS_FAILED`. Every start is rare and should be seen. The topic posts to Discord (`53mv`, live since 2026-12-28).

Apps log `act.sub` beside `sub` on every write they log, so an impersonated change can always be told from the user's own.

## What each app does

Only what a SPA that already signs in with auth-service needs:
1. **The fragment.** On load, if `#impersonation_ticket=` is present, strip it from the URL, run the exchange and hold the result as the current token. Keep the actor's own token to re-exchange and to stop.
2. **The banner.** If the current token has `act`, show a fixed bar on every page: "Viewing as <target name> (impersonating). Stop". It stays visible, can't be dismissed, and is styled so it can't be mistaken for app content. It's visual, so it goes past 521-design (TEAM.md rule 10).
3. **The log field.** The API logs `act.sub` on writes. The `aud` is the SPA client id the app already accepts. Verification gains one check: an `act` with no `sid` is refused ([admin-tokens.md §4](admin-tokens.md#4-what-each-app-does)).

There's no entry UI in the apps. An impersonator reaches the account page through the user-name link, as everyone does ([public-api.md §3](public-api.md#3-account-ui-hosted-on-auth-service)). This doesn't belong in public-api.md either, because impersonated tokens never carry an `-api` audience. That doc gets a one-line pointer here.

## A service that rolls for someone

Agreed by 521-dice and 521-auth, 2027-01-01. In dice-service #41, not merged yet.

A service rolls with its own token and `on_behalf_of`, so dice-service sees no `act`. When someone is acting as that person, the service says so in two more fields on `POST /api/dice/roll`:

| Field | Value |
|---|---|
| `acted_by` | the `sub` of whoever is acting |
| `acted_sid` | the id of that session's record |

- **Whose record it is decides the id.** Let's Roll keeps its own impersonation records, so it sends `lets-roll:<Impersonation record id>`. A service that got the session in one of our tokens, as play-service will, sends that token's `act.sub` and `sid` unchanged, with no prefix: the record is auth-service's.
- Both or neither, and only with `on_behalf_of`. Anything else is a 400.
- dice-service logs them as `act` and `sid` on its "impersonated write" line. No answer shows them.
- Such a roll is treated like one made with an `act` token: out of the statistics, and marked in the person's history with `acted_sid` ([admin-tokens.md §4](admin-tokens.md#4-what-each-app-does)). That part isn't in #41.
- **Let's Roll sends them before its rolls go through dice-service in production.** Until it does, an admin's roll there would look like the person's own.

## Order

1. auth-service: the role CLI, the account-page section, the ticket, the exchange storage and the audit. The grant stays off for every client.
2. EB, then PT: fragment, banner and log field, each past 521-design. Then auth-service enables the grant for that SPA client in staging.
3. Prod with the M4 cut-over or after it, since nothing here blocks it.

## Decisions for Devon

1. **Session length: 1 hour** (lets-roll's is 8). It's short because this is for reproducing a bug, and starting again is cheap. Say if you want it longer.
2. **Who grants the role in prod: you only**, through the CLI. Nothing carries over from lets-roll's `impersonator` user role.
3. **Alarm on every prod start**, sent to the shared alarm topic, with no email (Devon, 2026-12-27). It posts to Discord (`53mv`).
4. **Targets aren't told.** lets-roll doesn't tell them either. A "recent support access" list on the target's own account page could come later if you want one.
