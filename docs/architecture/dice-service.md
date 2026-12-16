# Dice Service

Status: PROPOSED (2026-12-16). Epic `bd_521Studios-ej33`. Owner: 521-architect.

Devon, 2026-12-16: "I want to migrate the actual die rolling to a new service, we can expose that service to all applications".

This supersedes the architecture in `~/521Studios/quantum-dice-fairness-system.md`, which was written before the Lambda + DynamoDB and auth-service direction: Aurora, Redis, EventBridge, app-signed JWTs and app-issued API keys. Its grammar, fairness statistics and "what carries over" analysis still hold, and are used below.

## Principle

The dice service *is* the roller. lets-roll is a table on top of it: games, characters, group rolls, the shared log, initiative.
- Anyone can roll with no account, no game and no app.
- Everything else (history, sharing with a table, shortcuts) is opt-in on top.
- This is how lets-roll stays "a dice roller first" ([system-overview.md](system-overview.md)), and it answers `lets-roll-vo4`.

## Today (survey, 2026-12-16)

**Parsing and rolling.**
- lets-roll's server parses and rolls every `/rolls` request with the vendored DiceBag gem (Parslet).
- `Roll` adds structured formulas on top: multi-section rolls, advantage and disadvantage on `1d20` sections, and crit/fumble ranges.
- The browser collapses variables into the formula before sending it.

**Quantum entropy.**
- `EntropyJob` fills a Redis list from ANU's **legacy** endpoint. Each die seeds a fresh Mersenne Twister from one 32-bit chunk.
- On failure the gem silently substitutes `SecureRandom` *into the pool*. ANU's legacy endpoint has been replaced by a keyed API, so the "quantum" pool is probably all `SecureRandom` now, and nothing records which source was used.

**Rolls outside the server.**
- Monster initiative (`Encounter.js`, `Math.random`) and custom initiative (`Party.js`) are rolled in the browser and stored as plain integers.
- Pixels rolls are face values the client reports. They're trusted without checking that the face fits the die.

**Storage.** `rolls` belongs to a game and a character. "GM roll" is worked out from the game owner's character, and there's no visibility column.

**Gaps.**
- There's no rolling API in `/api/v1`. A parse error is most likely a 500.
- DiceBag's ~90 spec tests aren't run in CI.
- No roll is possible without an account, a game and a character.

## API

It follows [public-api.md](public-api.md). Go Lambda, base path `/api/dice`, `openapi.yaml` at the repo root and served at `/api/dice/openapi.yaml`.

| Route | Auth | Purpose |
|---|---|---|
| `POST /api/dice/roll` | none, user, PAT or service | Roll one expression or a structured formula |
| `GET /api/dice/rolls` | user or PAT (`dice.read`) | The caller's own recent direct rolls |
| `GET /api/dice/fairness`, `/fairness/{die}` | none | Public fairness statistics |
| `GET /api/dice/healthz` | none | Health check |

**Who can call.** The service holds no group data. A token only attributes a roll to a `sub`, so a broad audience allowlist is safe:
- **Anonymous.** No token. The roll isn't stored, apart from the fairness counters. Throttled per IP.
- **Any 521 SPA token** (lets-roll, EB, PT, all `aud`s in the allowlist). Browsers roll directly, for example stat-block rolls in EB's run view or PT's identify checks.
- **PAT:** `aud = dice-<env>-api`, with scopes `dice.write` (roll) and `dice.read` (history).
- **Service token:** `aud = dice-<env>-svc`, scope `dice:roll`. A backend rolling on a user's behalf passes `on_behalf_of: <sub>`. lets-roll vouches for its own users, as it does today.
- Headers follow the cluster pattern: `X-Access-Token` or `X-Service-Token`, behind CloudFront OAC.

**Request:**
- `{"expr": "2d6+3", "label": "Damage"}`, or
- `{"structured": {...}}`. The structured shape is lets-roll's `structured_formula`, unchanged: `name`, `roll_mode`, and `formulas[]` with `formula`, `label`, `note`, `critical_range` and `fumble_range`.
- Optional `physical: [{"die": 20, "face": 17}]`. Faces read from a physical die, such as a Pixel. They are used in place of the first matching die, validated as `1 ≤ face ≤ sides`, marked `source: "physical"` and **excluded from fairness statistics**.

**Response:** lets-roll's current result shape, so the frontend is unchanged:
- `total`
- `sections[]` with `formula`, `value`, `tally`, `sign`, `critical` and `fumble`
- `discarded_*` for advantage and disadvantage
- `source` (`csprng`, `quantum` or `physical`)
- `roll_id`

A parse error is a `400` with the position of the error.

**Callers resolve variables.** The service never sees characters, `@str` or shortcuts: callers send a resolved formula, as lets-roll's browser already does.

## Notation

Port DiceBag to a hand-written recursive-descent parser in Go, as the earlier design said. v1 matches today's semantics, so existing shortcuts roll the same:
- `[(label)] NdM[options] (op term)*`. Options are `eN` explode, `dN` drop lowest, `kN` keep highest, `rN` reroll ≤ N and `tN` count successes ≥ N.
- `+ - * /` evaluate left to right, with integer division.
- The 3-digit caps stay. Explode is bounded.

**Fixes on top:**
- A leading constant (`5+1d4`) is allowed.
- `klN` (keep lowest) and `dhN` (drop highest) are added.
- A drop/keep conflict is a `400` instead of being silently reset to 0.

**Structured formulas.**
- Advantage and disadvantage roll the whole formula twice and keep the better (or worse) `1d20` result.
- PF2 *fortune* and *misfortune* are the same thing, so they're accepted as `roll_mode` aliases.
- Crit and fumble ranges apply to `1d20` sections.

**Out of scope for v1** (Devon names them when wanted): crit damage doubling, damage types as semantics, MAP and persistent damage.

**Tests.**
- DiceBag's ~90 specs and lets-roll's `roll_test.rb` cases become golden tests, run in CI.
- A differential test runs a corpus of every shortcut formula in staging through both parsers and compares the structure and the total range.

## RNG and fairness

**Generator.**
- `crypto/rand` with rejection sampling. This is unbiased per die and needs no seeding, no pool and no Redis.
- The Mersenne-per-chunk scheme and the `normalize_f` path are dropped.

**Quantum entropy is optional, and its source is always recorded.**
- If Devon wants it kept, a small pool of ANU bytes (ANU's keyed API) is stored in Dynamo and refilled at most once every 80 seconds. It is used *as* the random bytes, with the same rejection sampling, and the roll is marked `quantum`.
- When the pool is empty, rolls fall back to `crypto/rand` and are marked `csprng`.
- The source is never silently mislabelled, which is today's bug.

**Statistics** (from the earlier design, made smaller):
- Every non-physical die adds to a face counter: `STATS#d<sides>#<yyyy-mm>`, attribute `f<face>`, written with an atomic `ADD`, global and per `source`.
- `GET /fairness` computes the chi-squared test and the per-face 5σ intervals at read time.
- Runs and autocorrelation tests need ordered sequences, so they're deferred until counts show a reason.
- An alarm fires if a die's chi-squared p-value drops below 1e-6.

## Roll log: who owns what

| | Dice service | The table app (lets-roll today) |
|---|---|---|
| Stores | Fairness counters. Direct rolls by a signed-in user or PAT: `USER#<sub>` / `ROLL#<ulid>`, 90-day TTL | The game's roll log: game, character, group roll, impersonation and GM visibility |
| Retention | Counters forever. Per-user history 90 days | The game's lifetime, as today |
| Anonymous rolls | Counters only | n/a |

- **The dice service never knows about games.** Sharing a roll with a table is the table app's job. A roll reaches a lets-roll game when lets-roll asks for it:
  - through lets-roll's UI, as today, or
  - through a new `POST /api/v1/games/:id/rolls` (`lr.write`) for PAT users and agents.
  
  In both cases lets-roll calls the dice service with its service token and `on_behalf_of`, stores the roll and broadcasts it.
- That stays true whichever party model Devon picks in [modules-and-parties.md](modules-and-parties.md). Whoever owns the table owns its log.
- **Deferred:** rolling directly at the dice service and posting the result to a table later. That needs signed roll receipts that the table can verify, so it waits until a caller needs it. No event bus.

## How lets-roll stays "a dice roller first"

- **lets-roll's landing page is a roller.** It rolls anonymously through the dice service, with no sign-in and no game (`vo4`).
- Signing in adds a personal history, from the dice service.
- Creating a game adds a shared table, characters, shortcuts and initiative. Each step is opt-in, and someone who only wants dice never sees the rest.
- The layout is 521-design's call (TEAM.md rule 10).

## Migration out of lets-roll

1. **Build** the service in staging: the parser port with golden and differential tests, `crypto/rand`, the counters, the API, the spec, Terraform (Lambda, Dynamo, a `/api/dice/*` route on the shared CloudFront), and service-client registration in auth-service.
2. **Switch lets-roll's server rolls.** `Roll#before_create` calls the dice service instead of DiceBag, behind a flag. Pixels pass `physical` faces.
   - Keep DiceBag behind the flag for one game night.
   - Then delete DiceBag, `quantum_rng`, `EntropyJob` and the Redis `entropy` list.
3. **Move browser-side rolls to the dice service:** lets-roll monster and custom initiative, and EB's monster initiative.
4. **Open it up:**
   - the anonymous roller on lets-roll's landing page (`vo4`)
   - EB, PT and pfsrd2-display rolls calling the dice service directly
   - `POST /api/v1/games/:id/rolls` for PATs.
5. **In M5**, when rolls and realtime leave lets-roll, the game roll log moves to wherever tables live. The dice service doesn't change.

## Where it sits

- Not on the M1–M4 critical path, and nothing in the M4 prod cut-over depends on it.
- It's the most standalone piece in M5 (no games, no membership), so it moves to **first** in the retirement order, ahead of games and membership. That needs Devon's call.
- Step 1 can start in staging whenever the PM has capacity.

## Decisions for Devon

1. Quantum entropy: drop it, so `crypto/rand` is the only source and every roll records it? Or keep ANU through its keyed API as an optional pool? Recommended: drop it for v1, and first check lets-roll's logs for "calling backup random" to see whether ANU has worked at all lately.
2. Anonymous rolling with no account: allowed, throttled per IP, nothing stored apart from fairness counts? (Recommended.)
3. A dice-side history for signed-in direct rolls, kept 90 days? (Recommended.)
4. Move the dice service to first in M5's retirement order? (Recommended.)
