# Public API, User API Tokens and the Account UI

Status: PROPOSED (2026-12-16). Epic `bd_521Studios-8l2c`. Owner: 521-architect. 521-auth consulted on the auth details and builds its parts after this merges.

Devon, 2026-12-16: "we should be moving towards having an api for all of this, and a user should be able to mint api tokens". And: "auth probably needs an account UI that any app can redirect a user towards as well".

## Principle

Everything a user can do in an app, they can do through that app's API. API tokens and the account UI are opt-in, in line with [system-overview.md](system-overview.md):
- A user who never mints a token never sees one, apart from one entry on the account page.
- The apps keep working exactly as they do for SPA users.
- Nothing here changes how a SPA signs in.

## Today (survey, 2026-12-16)

| App | Path prefix | User auth | Version | Spec |
|---|---|---|---|---|
| lets-roll | `/api/v1` (me, games, members) | `Authorization: Bearer` only. Doorkeeper or auth-service tokens, with `aud` in `AUTH_SERVICE_USER_AUDIENCES` | `v1` in path | none |
| encounter-builder-api | `/api/app/*` (encounters, chapters, settings, me) | `X-Access-Token` or Bearer. `aud` must equal one `OIDC_AUDIENCE` (the SPA client id). GM check forwards the token to lets-roll | none | none |
| party-treasure-api | `/api/party/*` (treasure, trades, items, ledger, settings, me) | Same as EB | none | README list |
| pfsrd2-data-api | `/api/pfsrd2/*` (search, entries, templates, images) | **None.** Every route is public through CloudFront | none | `openapi.yaml` (0.1.0, incomplete) |

- No app checks scopes on user tokens.
- auth-service issues user tokens with `aud` = the SPA's client id and scopes `openid email offline_access` only. It has no PATs, no device grant and no account page.
- pfsrd2-data-api's `POST /db/refresh` and `POST /defects` are unauthenticated and reachable from the internet. That's filed as `bd_521Studios-v28e` (P1) and is outside this design.

## 1. API surface

**Each app's API is the routes its SPA already uses.** No separate "public" layer. The SPA is just one client.
- New features ship API-first: the route exists and is in the spec before (or with) the UI.
- Server-to-server routes are not public API. They are never in the public spec and never accept a user token:
  - EB `kill-reports`
  - PT `releases` service path
  - lets-roll `eb_encounters` and `sessions/end`

| App | Public base | User scopes | Notes |
|---|---|---|---|
| lets-roll | `/api/v1` | `lr.read`, `lr.write` | Small today (me, games, members). It grows as M5 extracts pieces, and each extracted service ships with its own API and spec. Rolling dice through the API is the obvious first `lr.write` feature ("a dice roller first"), but it isn't designed here. |
| Encounter Builder | `/api/app` | `eb.read`, `eb.write` | The M2 agent's surface. |
| party-treasure | `/api/party` | `pt.read`, `pt.write` | Trades are `pt.write`. A separate trade scope can come later if someone asks. |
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
- `pk PAT#<pat_id>`, `sk PAT` → `secret_sha256`, `sub` (owner), `name`, `scopes`, `app`, `created`, `expires`, `last_used`.
- `pk PATS#<sub>`, `sk PAT#<pat_id>` → the listing copy. It's written in the same transaction, and revoke deletes both conditionally.
- `last_used` is written at most once an hour.

**Minting a JWT from a PAT.** A PAT is a client-credentials pair. That reuses auth-service's existing grant, because zitadel/oidc's token exchange rejects custom subject token types.
- The client sends `POST <issuer>/oauth/token` with `grant_type=client_credentials`, `client_id=<pat_id>`, `client_secret=<secret>` and `scope=eb.write`. auth-service also accepts the whole token string as the secret.
- The access JWT has:
  - `sub` = **the owner's principal sub**, not the PAT id.
  - `aud` = `["<app>-<env>-api"]`, for example `encounter-builder-staging-api`.
  - `scope` = the requested scopes ∩ the PAT's scopes. One app per token.
  - `client_id` = `pat_id`, `amr: ["pat"]` and `pat_id`.
  - `exp` = `iat` + 5 minutes, like service tokens.
- PAT secret checks use the client-secret throttle: per `pat_id` and per IP, before any hash compare.

**Expiry and revocation.**
- Default expiry is 90 days and the maximum is 1 year (Devon to confirm).
- Revoking deletes the item. No new JWT can be minted, and JWTs already issued die within 5 minutes. Apps never call introspection.

**A PAT can't:**
- reach the account UI, or mint or revoke PATs
- change the password
- mint a `-svc` audience or a colon scope
- outlive its owner. A disabled principal fails every mint.

A password reset revokes all of the user's PATs (recommended; Devon to confirm).

**How apps verify** (the only change on the resource servers):
- **Audience allowlist.** Each app accepts its SPA client id **and** its `-api` audience, instead of one `OIDC_AUDIENCE`.
- **Scope check.** When `aud` is the `-api` audience, require `<app>.read` for GET and `<app>.write` otherwise. SPA tokens keep full user rights with no scope check, as today. Whether sign-ins should also carry app scopes is a later decision (see Decisions).
- **Header.** `X-Access-Token`, because CloudFront OAC overwrites `Authorization` on EB and PT. lets-roll (ALB) adds `X-Access-Token` too, so one header works everywhere. Bearer stays accepted where it already is.
- **JWKS, issuer, clock skew and GM checks are unchanged.** `sub` is the user.
- **Forwarded GM checks.** EB and PT forward the user's token to lets-roll `GET /api/v1/games/:id` and `/members`.
  - lets-roll adds `encounter-builder-<env>-api` and `party-treasure-<env>-api` to `AUTH_SERVICE_USER_AUDIENCES`, for those two read routes only.
  - This goes away when membership leaves lets-roll (`gonf`).

**A PAT only works where its app trusts auth-service as issuer.** lets-roll already verifies auth-service tokens. EB and PT trust whatever `OIDC_ISSUER` points at, which becomes auth-service at the cut-over (`cy73`). In staging, that can happen before prod.

**M2 agent auth.**
- The user mints an `eb.write` PAT on the account page and puts it in the agent's config. That replaces the device grant as M2's mechanism.
- The device grant (zitadel supports it) stays deferred until an interactive CLI wants it. PATs don't make it obsolete.
- auth-service.md's "device grant for M2" line is superseded by this.

## 3. Account UI (hosted on auth-service)

One account page for every app, at `https://auth.<env domain>/account`. It's served by the auth-service Lambda, sharing its templates, origin gate, throttle and store.

**Entry.**
- Every app's signed-in user name links to `/account?return_to=<url>`. That follows Devon's rule that clicking a name opens its detail view, and adds no Settings link.
- `return_to` is honoured only if its origin matches a registered client's redirect origin. Otherwise it is dropped.
- Apps build no account pages of their own.

**Session.** This is the one exception to auth-service's "no server-side sessions" rule.
- After a normal sign-in, it sets a cookie scoped to `/account`: HttpOnly, Secure, SameSite=Lax, 30 minutes.
- The cookie is stored as `SESSION#<sha256>` and bound to `pw_version`, so a reset or "sign out everywhere" ends it.
- Every POST carries a CSRF token.
- Minting a PAT or changing sign-in methods asks for the password again.
- New principal writes are conditional or ADD, so they never clobber `pw_version`.

**First version:**
- Email (shown).
- Change password, reusing the reset path.
- Sign out everywhere, which bumps `pw_version`.
- **API tokens:** list (name, app, scopes, created, last used, expires), create (name, app, read or write, expiry), and revoke. The new token is shown once with a copy button.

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

## Decisions for Devon

1. PAT expiry: default 90 days and maximum 1 year? (recommended)
2. Does a password reset revoke every PAT? (recommended: yes)
3. Should interactive sign-ins also carry per-app scopes, so apps check scope on every token? Recommended: not now. SPA tokens keep full user rights, and only `-api` tokens are scope-checked.
4. PAT mint rate limit: per PAT and per IP, like client secrets? (recommended)
