# Public API, User API Tokens and the Account UI

Status: ACCEPTED (Devon, 2026-12-16; merged #18, decisions below). Epic `bd_521Studios-8l2c`. Owner: 521-architect. Built, and live in production: personal tokens, the account page, and the apps' OpenAPI specs.

Devon, 2026-12-16: "we should be moving towards having an api for all of this, and a user should be able to mint api tokens". And: "auth probably needs an account UI that any app can redirect a user towards as well".

## Principle

Everything a user can do in an app, they can do through that app's API. API tokens and the account UI are opt-in, in line with [system-overview.md](system-overview.md):
- A user who never mints a token never sees one, apart from one entry on the account page.
- The apps keep working exactly as they do for SPA users.
- Nothing here changes how a SPA signs in.

## Today (survey, 2026-12-16)

| App | Path prefix | User auth | Version | Spec |
|---|---|---|---|---|
| lets-roll | `/api/v1` (me, games, members) | `Authorization: Bearer` only. auth-service tokens, with `aud` in `AUTH_SERVICE_USER_AUDIENCES` | `v1` in path | none |
| encounter-builder-api | `/api/app/*` (encounters, chapters, settings, me) | `X-Access-Token` or Bearer. `aud` must equal one `OIDC_AUDIENCE` (the SPA client id). GM check forwards the token to lets-roll | none | none |
| party-treasure-api | `/api/party/*` (treasure, trades, items, ledger, settings, me) | Same as EB | none | README list |
| pfsrd2-data-api | `/api/pfsrd2/*` (search, entries, templates, images) | **None.** Every route is public through CloudFront | none | `openapi.yaml` (0.1.0, incomplete) |

- No app checks scopes on user tokens.
- auth-service issues user tokens with `aud` = the SPA's client id and scopes `openid email offline_access` only. It has no PATs, no device grant and no account page.
- pfsrd2-data-api's `POST /db/refresh` and `POST /defects` are unauthenticated and reachable from the internet. That's filed as `bd_521Studios-v28e` (P1) and is outside this design.

## 1. API surface

**Each app's API is the routes its SPA already uses.** No separate "public" layer. The SPA is just one client.
- New features ship API-first: the route exists and is in the spec before (or with) the UI.
- Server-to-server routes are not public API. They are never in the public spec and never accept a user token on its own. `eb_encounters` takes one beside EB's service token (see "Forwarded writes"):
  - EB `kill-reports`
  - lets-roll `eb_encounters` and `sessions/end`
- **One route, two callers.** PT's `POST /parties/{id}/releases` is public for its user use: a GM adds treasure to a party (`pt.write`, GM only, idempotent on an opaque `client_ulid`). That is how PT works without EB. EB's SigV4 service call to the same route is the private part, and isn't documented.
- **Compatibility routes are internal.** A route kept only during a migration, such as EB's `/campaigns/{game_id}/…` until `oxgu.2`, is left out of the spec. Publishing it would freeze it under the additive-only rule.

| App | Public base | User scopes | Notes |
|---|---|---|---|
| lets-roll | `/api/v1` | `lr.read`, `lr.write` | Small today (me, games, members, and creating a game). It grows as M5 extracts pieces, and each extracted service ships with its own API and spec. Rolling dice through the API is the obvious first `lr.write` feature ("a dice roller first"), but it isn't designed here. |
| Encounter Builder | `/api/app` | `eb.read`, `eb.write` | The M2 agent's surface. |
| party-treasure | `/api/party` | `pt.read`, `pt.write` | Trades are `pt.write`. A separate trade scope can come later if someone asks. |
| dice | `/api/dice` | `dice.read`, `dice.write` | See [dice-service.md](dice-service.md). lets-roll also gains `lr.roll` (rolling into a game only; `lr.write` implies it). |
| pfsrd2-data-api | `/api/pfsrd2` | none | Reads stay public with no token. Mutating routes are service-only (`v28e`). |

**Scopes.**
- `<app>.read` covers GET. `<app>.write` covers everything else and implies read.
- Role checks (GM of the game, member of the party) are unchanged. A scope never grants more than the user has.
- User scopes use a **dot**. Service scopes keep the colon (`eb:kill-report`, `lr:eb-push`). auth-service routes a colon prefix to the `-svc` audience, so the two sets can never overlap. The registry rejects any scope that is in both.

**Versioning.**
- The current unversioned paths are v1. lets-roll's `/api/v1` already is.
- Within a version, changes are additive only: new routes, new optional fields, new enum values that clients must tolerate.
- A breaking change gets a new prefix (`/api/app/v2/...`) beside the old one. The old one stays until no known client uses it. With this audience, that means asking.
- No version headers.

**Large answers need gzip.** Lambda caps a response at 6 MB, so Encounter Builder gzips its JSON for any client that sends `Accept-Encoding: gzip` (`hm8b`). Measured on staging, 2026-12-25: a module list of 8.7 MB came back as 1.4 MB, and the same request with `Accept-Encoding: identity` got a 502.
- API clients, agents and scripts included, should send `Accept-Encoding: gzip`. Browsers already do; `curl` needs `--compressed`.
- Encounter Builder's `openapi.yaml` says so on its list routes. Another app whose lists can near 6 MB does the same.

**Docs.**
- Each API repo keeps `openapi.yaml` at its root as the contract (OpenAPI 3.1). CI fails if a route in the router is missing from the spec.
- Each app serves its spec at `<base>/openapi.yaml`, so the API documents itself.
- A combined docs page is deferred until there are outside users.
- pfsrd2-data-api's spec exists but lacks five routes. EB and PT need one each, and lets-roll needs one for `/api/v1`.

## 2. User API tokens (PATs)

**Format.** `521_pat_<pat_id>_<secret>`. `pat_id` is a ULID, and the secret is 32 random bytes in base62.
- The token is shown once, at mint.
- The fixed prefix lets secret scanners (GitHub custom patterns) catch leaks.
- It's opaque: never a JWT.

**Storage** (auth-service's table, no GSI; the same pattern as `CLIENT`):
- `pk PAT#<pat_id>`, `sk PAT` → `secret_sha256`, `sub` (owner), `pw_version` (the owner's, at mint), `name`, `scopes` (may span several apps), `created`, `expires`, `last_used`.
- `pk PATS#<sub>`, `sk PAT#<pat_id>` → the listing copy. It's written in the same transaction, and revoke deletes both conditionally.
- `last_used` is written at most once an hour, as a conditional write (`last_used < now - 1h`) so busy tokens don't contend.
- Both items carry a Dynamo `ttl` equal to `expires`. Every read still checks expiry itself, because TTL deletion is lazy.
- **Client namespace.** PATs and registered clients share the client lookup and the `client:<id>` throttle key. They're routed by shape: a 26-character Crockford ULID goes to `PAT#`, anything else to `CLIENT#`. Registered client ids are lowercase and hyphenated, so the sets can't overlap. The registry rejects a ULID-shaped client id.

**Minting a JWT from a PAT.** A PAT is a client-credentials pair. That reuses auth-service's existing grant, because zitadel/oidc's token exchange rejects custom subject token types.
- The client sends `POST <issuer>/oauth/token` with `grant_type=client_credentials`, `client_id=<pat_id>`, `client_secret=<secret>` and `scope=eb.write`. auth-service also accepts the whole token string as the secret; its embedded `pat_id` must equal `client_id`, or the request fails. If `scope` is omitted and the PAT covers one app, the token gets all of its scopes. A PAT that spans apps must name the scopes it wants, all from one app.
- The access JWT has:
  - `sub` = **the owner's principal sub**, not the PAT id.
  - `aud` = `["<app>-<env>-api"]`, for example `encounter-builder-staging-api`.
  - `scope` = the requested scopes ∩ the PAT's scopes. One app per *access token*. One PAT may hold scopes for several apps (for example `lr.roll` and `dice.write` for a third-party dice client), and the client mints a separate access token for each app.
  - `client_id` = `pat_id`, `amr: ["pat"]` and `pat_id`.
  - `exp` = `iat` + 5 minutes, like service tokens.
- PAT secret checks use the client-secret throttle: per `pat_id` and per IP, before any hash compare.
- The mint fails if the owner's principal no longer exists, or if its `pw_version` differs from the one stored on the PAT. That's how refresh tokens work today: atomic, with no fan-out delete to race a concurrent mint.

**Expiry and revocation.**
- Default expiry is 90 days and the maximum is 1 year (Devon, 2026-12-16).
- Revoking deletes the item. No new JWT can be minted, and JWTs already issued die within 5 minutes. Apps never call introspection.

**A PAT can't:**
- reach the account UI, or mint or revoke PATs
- change the password
- mint a `-svc` audience or a colon scope
- outlive its owner's password. A password reset or "sign out everywhere" bumps `pw_version`, so every PAT stops minting. The list shows those as "revoked by password change". (Devon, 2026-12-16: yes, both revoke every PAT. No separate `pat_epoch`.)

Impersonated tokens never get an `-api` audience, so impersonation is outside the public API. See [impersonation.md](impersonation.md). A script acting as someone uses an admin token instead (auth-service's part is live, with every app off): [admin-tokens.md](admin-tokens.md).

auth-service has no "disabled principal" state. Adding one is out of scope.

**How apps verify** (the only change on the resource servers):
- **Audience allowlist.** Each app accepts its SPA client id **and** its `-api` audience, instead of one `OIDC_AUDIENCE`.
- **Scope check.** When `aud` is the `-api` audience, require `<app>.read` for GET and `<app>.write` otherwise. SPA tokens keep full user rights with no scope check, as today. Whether sign-ins should also carry app scopes is a later decision (see Decisions).
- **Header.** `X-Access-Token`, because CloudFront OAC overwrites `Authorization` on EB and PT. lets-roll (ALB) adds `X-Access-Token` too, so one header works everywhere. Bearer stays accepted where it already is.
- **JWKS, issuer, clock skew and GM checks are unchanged.** `sub` is the user.
- **Auth errors: the body is the contract** (Devon, 2026-12-17, `bd_521Studios-zf78`).
  - 401 and 403 return JSON `{"error", "error_description", "scope"}`, where `error` uses RFC 6750 §3.1's codes (`invalid_token`, `insufficient_scope`), and `scope` names what's needed, on `insufficient_scope`.
  - Apps still send `WWW-Authenticate: Bearer ...`, but behind a Lambda Function URL it arrives as `x-amzn-remapped-www-authenticate`. CloudFront skips viewer-response functions on 4xx, so it can't be renamed back cheaply (Lambda@Edge was rejected on cost). Clients read the body and must not rely on the header.
  - Each app's `openapi.yaml` defines this error schema for its 401 and 403 responses.
- **Forwarded GM checks.** EB and PT forward the user's token to lets-roll `GET /api/v1/games/:id` and `/members`.
  - lets-roll adds `encounter-builder-<env>-api` and `party-treasure-<env>-api` to `AUTH_SERVICE_USER_AUDIENCES`, for those two read routes only.
  - This goes away when EB and PT ask the membership service instead ([membership-service.md](membership-service.md)).
- **Forwarded writes** (`bd_521Studios-5tzrc`, built in lets-roll #341, live in production since 2026-12-29). EB's combat push and PT's create-game send lets-roll the app's service token plus the user's token. If the user called EB or PT with a PAT, that token has the app's `-api` audience, and lets-roll accepts it:

  | lets-roll route | Service token (required) | Forwarded PAT token |
  |---|---|---|
  | `POST /games/:id/eb_encounters` | `lr:eb-push` | aud `encounter-builder-<env>-api`, scope `eb.write` |
  | `POST /games` | `lr:create-game` | aud `party-treasure-<env>-api`, scope `pt.write` |

  - The app's own write scope is enough. The user asked EB or PT to do it, and needs no `lr.write`.
  - Without a valid service token, these audiences can't write to lets-roll. Each route accepts only its own app's audience.
  - The GM check is unchanged: `sub` must be the game's GM.
- **lets-roll's own audience** (same PR). lets-roll accepts `lets-roll-<env>-api` on its public routes: `lr.read` or `lr.write` on GET `/me`, `/games`, `/games/:id` and `/games/:id/members`, and `lr.write` on `POST /games`. `lr.roll` alone opens nothing until the roll routes exist ([dice-service.md](dice-service.md)). The service routes (`eb_encounters`, `pixel_rolls`, `sessions/end`) never accept this audience.
- **A PAT never creates a lets-roll user** (same PR). PAT tokens carry no email, and `/userinfo` refuses them on purpose. If the token is good but its owner has no lets-roll account, lets-roll answers 403 with `error: "account_required"` and a description that says to sign in to Let's Roll once first. It isn't a 401, because a client would read that as an expired token and mint another. This code is an addition to RFC 6750's.

**A PAT only works where its app trusts auth-service as issuer.** Every app does now, in staging and production (`cy73`).

**M2 agent auth.**
- The user mints an `eb.write` PAT on the account page and puts it in the agent's config. That replaces the device grant as M2's mechanism.
- The device grant (zitadel supports it) stays deferred until an interactive CLI wants it. PATs don't make it obsolete.
- auth-service.md's "device grant for M2" line is superseded by this.

## 3. Account UI (hosted on auth-service)

One account page for every app, at `https://auth.<env domain>/account`. It's served by the auth-service Lambda, sharing its templates, origin gate, throttle and store.

**Entry.**
- Every app's signed-in user name links to `/account?client_id=<its SPA client id>&return_to=<url>`. That follows Devon's rule that clicking a name opens its detail view, and adds no Settings link.
- `return_to` is honoured only if its origin matches one of **that client's** registered redirect origins: one lookup by id, the same check as the app-home link on `/login`. With no valid pair, `return_to` is dropped and the page shows no "back to app" link. A client-id index or an environment list of origins were rejected, because each adds a second source of truth.
- Apps build no account pages of their own.

**Sign-in.** `/login` only works inside an app's OIDC request, so `/account` has its own sign-in form. It uses the same bcrypt check and the same per-email, per-client and per-IP throttle, then sets the session cookie.

**Session.** This is the one exception to auth-service's "no server-side sessions" rule.
- The cookie is host-only (no `Domain`, so it never reaches the apps' hosts), `Path=/account`, HttpOnly, Secure, SameSite=Lax, and lasts 30 minutes.
- auth-cf already forwards cookies uncached (AllViewerExceptHostHeader, caching disabled), so CloudFront needs no change.
- The cookie is stored as `SESSION#<sha256>` and bound to `pw_version`, so a reset or "sign out everywhere" ends it.
- Every POST carries a CSRF token.
- Minting a PAT or changing sign-in methods asks for the password again, under the per-email throttle.
- New principal writes are conditional or ADD, so they never clobber `pw_version`.

**First version:**
- Email (shown).
- Change password: the current one plus the new one. It reuses the reset's write (bump `pw_version`, end lets-roll sessions) but not its email flow. The bump ends the current session too, so the same response re-issues the cookie.
- Sign out everywhere, which bumps `pw_version`.
- **API tokens:** list (name, app, scopes, created, last used, expires), create (name, apps and scopes, expiry), and revoke. The new token is shown once with a copy button.

Profile, email change and other sign-in methods come later.

**Design review.** The page is visual, so the build PR goes past 521-design (TEAM.md rule 10). It follows Devon's UI rules: create, then open, and no Save buttons where a change can save as it happens. A password change and a token mint are deliberate actions, so they keep their submit buttons.

## 4. Where it sits

- **With M2 (agent authoring), staging first.** This is phase 1, the minimum for an agent to drive EB:
  - In auth-service: PATs, the account page v1, and the `-api` audiences with dot scopes.
  - In EB: the audience allowlist, the scope check and `openapi.yaml`.
  - In lets-roll: the forwarded-check audiences.
  - This needs EB in staging to trust auth-service as issuer.
- **With M1 or M3, as each app is touched.** PT's allowlist, scope check and spec. lets-roll's `X-Access-Token` and spec.
- **M4 (prod cut-over)** carries PATs to prod with the issuer cut-over. Nothing extra.
- **M5 (Rails retirement).** Each extracted service is born with its API, spec and `<svc>.read`/`<svc>.write` scopes. That's where "an API for all of this" completes for lets-roll.
- **Standing rule from now:** new features ship API-first, in the spec.

## Decisions (Devon, 2026-12-16)

1. PAT expiry: 90-day default, 1-year maximum.
2. A password reset or "sign out everywhere" revokes all of the user's PATs, through `pw_version`.
3. Only `-api` tokens are scope-checked. Interactive sign-ins stay unscoped for now, and SPA tokens keep full user rights.
4. PAT minting and use are throttled per PAT and per IP, like client secrets.
