# Auth Service and the Retirement of the lets-roll Backend

Status: ACCEPTED (Devon, 2026-11-13). Only the choice of builder is still open (see Who builds it). Bead: `bd_521Studios-qxlz`.
It grew out of the `we5k.2.6` lets-roll↔EB auth discussion.

## Direction (Devon, 2026-11-13)

- "a microservice that is permissions/JWT for all apps to use, which would mean porting lets-roll to that."
- "eventually, we should move the users and permissions into dynamo, but I'm ok with phasing this."
- "I'm ok with lets roll having users in it's own data store, just we have a principal that would be in dynamo, and if that user uses lets roll, it can create a user record."
- "long term I want to get rid of the rails backend entirely, it's just a matter of migrating piece by piece."
- On the plan: "build the auth service, deploy it, migrate everything, then we can cut over." Then: "fewer steps".
- On timing: "go for the right answer asap. even prod has zero users nearly every day."

Decisions: build on `zitadel/oidc`; no shared Postgres, with principals seeded into Dynamo; the auth service is built now, as the `we5k.2.6` fix; the Rails retirement is M5, after M4.

## Model

**The auth service owns principals.** It is a Lambda with DynamoDB, like EB and PT.
A principal is an identity: its credentials, its email, and service clients (lets-roll↔EB, and the M2 agents).
The auth service issues every token. Apps verify tokens locally against its JWKS.

**Apps own their users.** Each app creates its own user record the first time a principal uses it, keyed by `sub`.
lets-roll keeps its `users` table and its foreign keys, and gains a `principal_id` column. Only sign-in changes: Devise passwords move to the auth service.

**Apps own their permissions.** The app that owns a resource decides who may act on it.
For example, lets-roll decides who is GM of a game, and PT decides who can see a masked item.
Principals carry only global roles, such as `admin`.

**One rule for cross-app checks: ask the owner.** An app that needs another app's permission (for example, "is this user GM of game 12?") calls the owner's API and caches the answer briefly. Today's `GET /api/v1/games/:id` already works this way.
Permissions are not put into token claims. A claim would go stale until the next refresh, and a GM of many games would carry a large token.

**`sub` stays stable.** EB and PT store owners by today's `sub`, the lets-roll user id.
- Principals are seeded with the existing ids as their `sub`.
- New principals get ULIDs.
- Every app treats `sub` as an opaque string.

## Build or adopt

Devon's standing rule: check maintenance and licence before recommending software. Checked 2026-11-13.

| Option | Maintained / licence | Fit |
|---|---|---|
| **Own service on a maintained library** (Go Lambda + DynamoDB, protocol from [`zitadel/oidc`](https://pkg.go.dev/github.com/zitadel/oidc/v3)) | The library is Apache-2.0 and actively released. | We control `sub`, claims and storage, and it matches the Lambda + Dynamo pattern. The cost is a KMS signing key, about $1/mo per env. We own the security-sensitive code, but not the protocol. |
| **Amazon Cognito** | Managed by AWS. | Serverless, and $0 at our size: 10k MAU are free on the Lite and Essentials tiers. Machine-to-machine tokens cost $0.00225 per token request, which is negligible with caching. A user-migration trigger can move bcrypt users lazily. **But `sub` can't be set, added, overridden or suppressed**, so EB and PT would have to rekey their owners or read a custom claim. It is also an AWS lock-in, and only lightly customisable. |
| **Keycloak** | Active (26.8.2, Nov 2026). Apache-2.0. | An always-on JVM server plus Postgres. That cuts against the Lambda + Dynamo direction and the rule against always-on cost. It's far more than a dozen users need. |
| **Ory Kratos + Hydra** | Apache-2.0 open source, but some features, and security patches between open source releases, ship only under the Enterprise License. | Two always-on servers plus Postgres, and patch latency on the open source tier. |

**Decision: build our own service on `zitadel/oidc`.**
- Use the library for OIDC and OAuth2: authorization code with PKCE, client credentials and refresh tokens (and the device grant, if an interactive CLI ever needs it). Don't hand-roll the protocol.
- Sign tokens with a KMS asymmetric key (RS256), so the private key never sits in the Lambda. The builder first confirms that `zitadel/oidc` accepts a KMS-backed `crypto.Signer`. If it doesn't, the key is kept in Secrets Manager instead.

## Plan

**Done:** every app in staging and production uses the auth service as its issuer (checked 2026-12-27). The plan is kept as the record.

Four steps, with one cut-over. There is no interim issuer, no dual-write and no staged rollout.

1. **Build** the auth service: a Go Lambda with DynamoDB and KMS, in its own repo.
   - Authorization code with PKCE and refresh tokens, for the SPAs and lets-roll.
   - Client credentials, for service clients.
   - A sign-in page and password reset (email through SES).
   - Agent auth for M2 uses user API tokens (PATs), not the device grant. See [public-api.md](public-api.md).
   - Impersonation is **not** part of the cut-over (Devon, 2026-11-13). See [Impersonation](#impersonation-after-the-cut-over).
2. **Deploy** it alongside the existing apps. Nothing points at it yet.
   - Its issuer URL is fixed from day one (`https://auth.<env domain>`), because every token carries it.
3. **Migrate** every principal: lets-roll user ids (as `sub`), emails and bcrypt hashes. Register every app and service client.
   - The migration is an idempotent upsert, run once to check it and **again immediately before the cut-over**, so sign-ups or password changes in between aren't lost.
   - With prod nearly idle, no dual-write is needed.
4. **Cut over** once: lets-roll, EB, PT and the SPAs all switch their issuer config to the auth service at the same time.
   - lets-roll becomes a relying party: Devise sign-in is replaced by an OIDC client, and `users` gains `principal_id`.
   - EB deletes `internal/lrident`, and kill sync goes live on service tokens.
   - Everyone signs in again once.

**There is no rollback to lets-roll.** Since 2026-12-27 lets-roll issues no tokens in staging or production: Doorkeeper, its tables and its signing key are gone (`cy73.26`), and its discovery URL answers 404. Never point an app's issuer back at it: every sign-in would fail. If the auth service breaks, fix the auth service:
- **A bad release:** revert it on `main` and deploy again. Production is a manual dispatch, and needs Devon's OK.
- **Lost or damaged data:** the DynamoDB table has point-in-time recovery and deletion protection. A restore makes a new table, so the service then has to be pointed at it, or the items copied back.
- **The signing key** is in KMS and can't be exported or backed up. Terraform refuses to destroy it, and a scheduled deletion can be cancelled for 30 days.
- Until it's fixed, tokens already issued keep working (see [Availability](#availability)).

**No shared Postgres.** The auth service never reads lets-roll's database. Reading it would put the Lambda in the VPC, which needs a NAT gateway or interface endpoints, against the "no new NAT unless earned" rule. It would also share a database across services, which the extraction roadmap lists as an anti-pattern.
Principals are exported once and seeded into Dynamo instead.

### DynamoDB notes

- **Unique email.** Use one `TransactWriteItems`: put `PRINCIPAL#<sub>` and put `EMAIL#<normalised email>`, each with `attribute_not_exists`.
  - An email change deletes the old claim item and puts the new one in the same transaction.
  - Normalise by lowercasing and trimming. Don't strip dots or `+` tags.
- **TTL.** Refresh tokens, revocations and invites carry a TTL.
  - TTL deletion is lazy and can take days, so every read compares the expiry itself and never relies on the item being gone.

## Service tokens (`we5k.2.6`, `lets-roll-f6e`)

The auth service is the `we5k.2.6` fix. Every service call uses a client-credentials JWT that it issues.
This replaces both the X-LR-Identity STS proof and 521-architect's earlier IAM suggestion: one mechanism for every service call.

- **Clients and tokens.**
  - Each service has its own client.
  - Tokens are scoped per route (`eb:kill-report`, `eb:pull`, `lr:eb-push`).
  - `exp` is at most 5 minutes. Verifiers allow 30 s of clock skew.
  - The caller caches its token until close to expiry.
- **Service audiences are distinct from SPA client ids**, for example `encounter-builder-<env>-svc` versus `encounter-builder-web`. A service token's `sub` is a client id, not a user, and GM routes treat `sub` as the user. So GM routes must never accept a service audience, and service routes must never accept a user audience.
- **Headers.** Service tokens always travel in `X-Service-Token` and user tokens in `X-Access-Token`. `Authorization` is never used, because CloudFront OAC overwrites it.
- **Secrets.** Each service's client secret lives in Secrets Manager. EB holding one is new.
- **lets-roll → EB (kill reports, the `.2.2` pull).**
  - EB verifies locally with a second verifier, separate from the GM one. It requires `aud` = `encounter-builder-<env>-svc` and the route's scope.
  - The service issuer is configured as `SVC_OIDC_ISSUER`, which defaults to `OIDC_ISSUER`.
- **EB → lets-roll (the push).** The push carries EB's service token in `X-Service-Token` and the GM's bearer in `X-Access-Token`. lets-roll verifies both locally, then checks GM of the game.
- **What this fixes.** A forged token fails a local signature check, with no outbound call, so the amplification is gone.
  - An unknown `kid` is a plain 401, with no refetch. EB's JWKS cache has a 15-minute minimum refresh.
  - Each forgery still costs one Lambda invocation. Reserved concurrency can cap that if needed.
- **What it gives up.** A bearer token is not bound to the method, path or body, as the `#12` binding was.
  - Per-route scope plus the 5-minute `exp` limits a stolen token to one kind of call for a few minutes.
  - DPoP can add that binding later if ever needed.
- **Effect on lets-roll's chain.**
  - `jlm`, `6ru` and `dur` are unchanged.
  - `f6e` becomes a JWT check instead of an STS proof, which is less code.
  - The lets-roll→EB client becomes "fetch a client-credentials token, send it".
- **Timing.** Kill sync stays dark until the cut-over.

## Edge (ruled 2026-11-13)

The auth service's Function URL uses `authorization_type = NONE` with no OAC, and sits behind CloudFront.
This is a deliberate exception to the cluster's OAC-everywhere pattern.

**Why OAC doesn't fit an IdP.** With OAC in front of a Lambda Function URL, every POST and PUT must carry `x-amz-content-sha256` of its body, because CloudFront doesn't compute it.
- Standard OAuth clients POSTing to `/token` don't send that header.
- A browser's HTML sign-in form can't send it at all.
- OAC also overwrites `Authorization`, which breaks `client_secret_basic` and Bearer on userinfo, but the body-hash rule alone rules it out.

**Conditions:**
1. **CloudFront stays in front.** The issuer is the custom domain `https://auth.<env domain>`, fixed from day one.
   - The raw Function URL host is never the issuer, never appears in discovery, and is never given to clients.
2. **Origin verify.** CloudFront sends a secret `X-Origin-Verify` header. The app rejects any request without it, with a constant-time compare, before doing anything else. The value lives in Secrets Manager, and the prod value is Devon's.
3. **Brute-force protection before prod.**
   - Throttle failed sign-ins and failed client auth per account, client and IP, using DynamoDB counters with a TTL.
   - Client secrets are 256-bit random, but failed client auth is throttled too.
   - Every attempt is counted before it's checked, so a parallel burst can't pass a limit (`bd_521Studios-6sw1`, auth-service #41 and #43). A right password or secret gives its count back, and so do a refused attempt and an error on our side.
   - Right attempts hold a place while they're checked. If more arrive at the same instant than the limit has left, the extra ones are refused, so a service should cache its token and not mint one per call (dice-service does, `bd_521Studios-7uhb`).
   - **No WAF for now** (Devon, 2026-11-13). App throttling plus reserved concurrency is the protection. A WAF rate rule on `/token` and the sign-in page (about $6/mo per env) stays the option if abuse shows up.
4. **Reserved concurrency** on the Lambda caps what a flood can cost. It is set to 50 (auth-service #40; live on staging and production since 2026-12-27). The first value, 10, refused real sign-ins with AWS's raw JSON error (`bd_521Studios-36dx`).
5. **Standards as written.** Support `client_secret_basic` and `client_secret_post`, and accept Bearer in `Authorization` on userinfo.
6. **Resource servers keep OAC.** EB, PT and lets-roll are unchanged, so tokens still travel in `X-Service-Token` and `X-Access-Token` there.

**Status.** auth-service PR1 implements conditions 1, 2, 4 and 5; a missing origin-verify secret is a fatal startup error. Condition 3 lands in PR2 with sign-in, before prod.

## Client contract (521-auth, 2026-11-13)

What clients (EB, PT, lets-roll) build against. 521-auth owns it.

- **Endpoints.** Take `token_endpoint` from discovery (`<issuer>/oauth/token`). JWKS is at `<issuer>/keys`.
- **Client auth.** `client_secret_basic` or `client_secret_post`.
- **Audience comes from scope.** The scope prefix picks the service: `eb:*` → `encounter-builder-<env>-svc`, `lr:*` → `lets-roll-<env>-svc`.
  - One service per token. A client may request only the scopes it is registered for.
  - There is no `resource` or `audience` parameter.
- **Client ids** are `<service>-<env>`, for example `encounter-builder-staging`. Audiences end in `-svc`, so they never collide with SPA client ids.
- **Claims.**
  - `iss`: exact match, no trailing slash.
  - `aud`: a one-element array.
  - `scope`: a space-delimited string (RFC 9068).
  - `sub` and `client_id`: both the client id.
  - `jti`, `iat`, `nbf`, and `exp` = `iat` + 5 minutes.
- **Header.** RS256, `typ: JWT` (zitadel's default, not `at+jwt`), `kid` = the key's RFC 7638 thumbprint.
- **Secrets.** JSON `{client_id, client_secret}` in Secrets Manager at `auth-service/<env>/clients/<client_id>`. 521-auth creates staging's; prod's are Devon's.

## Issuer is not the lets-roll API

**Done.** This is why the apps have both settings. Before the cut-over, EB and PT used `OIDC_ISSUER` as lets-roll's `/api/v1` base URL too.
- EB uses it in `letsroll.New(issuer)` and in the combat push.
- PT uses it in `service/internal/api/config.go`.

The two SPAs do the same with `VITE_OIDC_AUTHORITY`: `encounter-builder-web` and `party-treasure-web` both call `${authority}/api/v1/…` in `src/api/letsroll.js`.

At the cut-over the issuer stops being lets-roll, so after the cut-over these calls would go to the auth service.
- Each API adds `LETS_ROLL_URL`, defaulting to `OIDC_ISSUER`.
- Each SPA adds `VITE_LETS_ROLL_URL`, defaulting to the authority.
- Each app sets the new value explicitly before the cut-over.
- These changes are backwards compatible, so they can merge ahead of the cut-over date.
- lets-roll's CORS must keep allowing the SPA origins (it allows `*.521studios.com` today).
Also at the cut-over, the GM token on the push moves from `Authorization: Bearer` to `X-Access-Token`, so lets-roll's receiving side must accept that header from then on.

## Availability

- An auth outage blocks sign-in and refresh. It does not block verification of tokens already issued.
- Verifiers cache the JWKS and keep serving the cached copy when a fetch fails.
- User access tokens are 15 minutes, so a session lasts at most 15 minutes past the start of an outage.
  - If that's too short for a game night, raise the access TTL.
  - Don't make verification depend on the auth service.
- Key rotation: issuers publish a new key in the JWKS at least 20 minutes before signing with it. EB caches the JWKS for at least 15 minutes, and CloudFront may hold it for another 5 (`3orq`). Keep the old key published until every token it signed has expired.

## Where it sits

- **The auth service is built now.** It's the `we5k.2.6` fix, and it belongs to `qxlz`. Under the freeze it is the heavy line on ares until the cut-over.
- **The auth cut-over is done** in staging and production, so M4 no longer depends on it. lets-roll's own provider is gone.
- **M5, after M4**, is the Rails retirement, in the order below.

## Who builds it

**Recommendation: a new repo, `521-studios/auth-service`, with a new steward session, `auth-service`.**
- It's a long-lived, security-critical service, and it should have its own steward like every other repo in TEAM.md.
- encounter-builder is the alternative. It has the most context on this problem and already runs Go Lambda + DynamoDB + an OIDC verifier. But that would put the issuer and its largest consumer under one session, and pause EB's own line anyway.

**Order under the freeze (one heavy line):**
1. `auth-service` builds and deploys (steps 1–2). encounter-builder and lets-roll take only light work, such as reviewing the client contracts.
2. lets-roll builds its relying-party switch and `f6e` against the deployed service. EB builds its service verifier and drops `lrident`. Both sit behind config, so nothing changes until the cut-over.
3. Migrate (step 3), then cut over (step 4) in one window, with every steward on hand.
4. encounter-builder and lets-roll resume their own lines.

## What Devon must do

- **Approve creating the repo** `521-studios/auth-service`, and the new session.
- **Prod applies**: the auth service's Lambda, DynamoDB, KMS key, and the CloudFront route or domain in infra-frontend. Staging applies are workers'.
- **Prod secrets**: the client secrets for EB, lets-roll and PT, in Secrets Manager.
- **SES**: verify the sending domain and request production access, for password-reset email. Pick the sender address.
- **The prod migration**: exporting lets-roll's users (ids, emails, bcrypt hashes) from the prod database into Dynamo. It handles credentials, so it's Devon's to run or approve.

## Impersonation after the cut-over

**At the cut-over, lets-roll keeps its own app-level impersonation.**
- `current_user` stays the impersonator. The `Impersonation` table (character-scoped, 8-hour expiry) and the `impersonator` user role live in lets-roll's Postgres. They drive both the controllers and the GameChannel.
- So it keeps working once `users.principal_id` maps the token's `sub`.
- EB and PT have no impersonation today.

**Later: token exchange** (`bd_521Studios-cy73.10`, P3, after the cut-over). This lets support impersonate in every app, not just lets-roll, using RFC 8693 with an `act` claim. Design: [impersonation.md](impersonation.md).

## Rails retirement order

Pieces leave in order of how many apps consume them (the extraction rule) and how risky they are.

1. **Auth and principals** (this doc). lets-roll's impersonation stays in lets-roll until token exchange (`cy73.10`) replaces it.
2. **Dice** (`ej33`). It's standalone and goes first (Devon, 2026-12-16). Design: [dice-service.md](dice-service.md).
3. **Membership** (`6gju`, `gonf`): a shared service for every app, and the next piece to build (Devon, 2026-12-27). EB and PT read it first, while lets-roll still writes its own games. Portraits follow. Design: [membership-service.md](membership-service.md).
4. **Live play:** character sheets, rolls, initiative, combat and realtime (ActionCable, Pixels), in a service of its own, with API Gateway WebSockets. It goes last, one game at a time ([live-play-service.md](live-play-service.md)). Membership becomes the writer of each game as it moves.

The order, table by table, and how each step rolls back are in lets-roll `docs/postgres-retirement.md` (`ljpd`).

**Retiring Postgres is the main road** (Devon, 2027-01-01): "the goal is to get lets roll off of postgres, in part by retiring functionality into go services, and then retire the rest into services". So Rails stays on 7.2, kept patched, and gets no new endpoints unless a service can't hold them yet. Where each piece stands on 2027-01-01, and what comes next:

| Order | Piece | State |
|---|---|---|
| – | Auth | Live. |
| – | Membership, read side (`6gju`) | Live in production: Let's Roll sends its rosters, and EB and PT read them. Left: closing the old read routes to EB and PT, after a real game night (`6gju.16`). |
| 1 | Dice in production (`ej33.9`, then Pixels: `ej33.22`, `.13`, `.21`) | Built, and on in staging. Production waits for the public privacy policy (Devon, 2026-12-31). Then turn it on, play one game night, and delete Let's Roll's own dice code. |
| 2 | Portraits to membership | Designed ([membership-service.md](membership-service.md), stage 2), not built. Takes the images out of Postgres. The spare portraits' names and links stay in `avatars` until each game moves. |
| 3 | Drop the unused tables (`conditions` and its join table) | One small migration, any time. |
| 4 | **Live-play service**, with membership's write side | Design: [live-play-service.md](live-play-service.md) (accepted by Devon, 2027-01-01; not built). The long piece: everything left in Postgres goes with it, game by game. |
| 5 | Rails off, 30 days later, then a last snapshot and the cluster deleted | – |

**Let's Roll's impersonation moves with live play, not before it.** Once the page signs in with auth-service tokens, it gets token exchange the way EB and PT have it. Doing it earlier would mean building it into Rails first and throwing that away.

When the last piece leaves, lets-roll becomes a static SPA over these services.

## Decisions for Devon

Decided on 2026-11-13: build on `zitadel/oidc`, no shared Postgres, the auth service now, and M5 after M4.

Still open: who builds it. 521-architect recommends a new repo and a new session.
