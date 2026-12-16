# Dice Service

Status: ACCEPTED (Devon, 2026-12-16; decisions below). Epic `bd_521Studios-ej33`. Owner: 521-architect.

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
| `GET /api/dice/fairness`, `/fairness/{die}`, `/fairness/history` | none | Public fairness statistics (see below) |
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

See [Testing](#testing) for the parser's tests.

## RNG

**Generator.**
- `crypto/rand` with rejection sampling. This is unbiased per die and needs no seeding, no pool and no Redis.
- The Mersenne-per-chunk scheme and the `normalize_f` path are dropped.

**Quantum entropy is kept, with no Redis** (Devon: "if we can kill redis by storing entropy some other way I would really prefer that").
- **Source.** ANU's keyed API. The key lives in Secrets Manager and is Devon's to provide. Check ANU's current quota and pricing for the key tier first.
- **Pool: a buffer inside each Lambda instance, not a shared store.**
  - Each warm instance holds a buffer of ANU bytes in memory, used once, front to back, as the random bytes for rejection sampling.
  - Nothing is stored at rest, so nobody with table access can read upcoming rolls.
- **Refill.** When the buffer drops below a threshold, the request that notices it fetches one block from ANU, inside the request, with a short timeout (about 500 ms).
  - A single DynamoDB lease item (`ENTROPY_LEASE`, a conditional write on `fetched_at < now - 80s`) keeps the whole service to at most one ANU call every 80 seconds, across all instances. That keeps today's rate.
  - An instance that doesn't win the lease, or whose fetch times out, rolls from `crypto/rand`.
- **Cold starts** begin with an empty buffer, so a cold start's first rolls are `csprng` until a refill lands.
- **Source is recorded per die.**
  - A roll is `quantum` when every die came from the buffer, `csprng` when none did, and `mixed` otherwise.
  - The fairness counters are kept separately per source, so quantum and CSPRNG are tested apart.
  - The source is never silently mislabelled, which is today's bug.
- **Rejected alternatives.**
  - A shared DynamoDB pool: one conditional write per die, contention, and entropy at rest.
  - Keeping Redis: an always-on node only for this.

## Fairness tracking and the public stats page

Devon, 2026-12-16: "I want the dice service to track randomness so I can publish cool charts prooving that our randomness is super fucking real random". This is a first-class feature, not a footnote. It's stored without Redis.

**What's recorded.** Every die that isn't `physical`, from every caller (anonymous included), is recorded in two forms. Each is kept **per die size and per entropy source** (`quantum`, `csprng`).
- **Face counts.** `STATS#d<sides>#<source>` / `DAY#<yyyy-mm-dd>`, attribute `f<face>`, updated with one atomic `ADD` per roll (all the roll's dice in one update). These give per-face distributions over time, and cumulative totals.
- **Ordered sequences**, which the runs and autocorrelation tests need.
  - Each Lambda instance appends the faces it rolls, in order, to an in-memory batch for each die and source. It flushes the batch as one item: `SEQ#d<sides>#<source>#<yyyy-mm-dd>` / `<instance id>#<batch n>`, packed bytes.
  - It flushes at 4,096 faces, or when a request ends with more than 60 seconds since the last flush.
  - Order is exact within an instance's stream. Tests run per stream, never across instances.
  - A recycled instance can lose a batch it hadn't flushed yet. So the counts are exact, and the sequences are a large sample. The page says so.
  - The items carry a 35-day TTL; the daily job has already copied them to S3.

**The daily job** runs on an EventBridge schedule and invokes a Lambda. For each die and source it:
- computes the day's and the cumulative results: chi-squared and the G-test (goodness of fit), Kolmogorov–Smirnov on the CDF, the Wald–Wolfowitz runs test, autocorrelation at lags 1–20, and per-face 5σ intervals with the precision that has been reached ("fair within ±x%")
- writes one snapshot item (`SNAP#<date>`) and a public JSON snapshot to S3: `fairness/latest.json` and `fairness/history/<date>.json`
- exports the raw data to S3 for anyone to re-check: `fairness/export/<date>/counts.csv` (die, source, face, count) and `sequences/<die>-<source>.bin.gz` (packed faces, with a documented format)
- raises an alarm if any cumulative p-value drops below 1e-6.

**Public API** (no auth): `GET /api/dice/fairness` (latest), `/fairness/{die}?source=` and `/fairness/history?die=&source=&from=`, plus links to the exports.

**The public stats page.** A static page that reads the snapshot JSON (S3 behind the shared CloudFront, at `/dice/fairness`). It shows:
- per-face bars with 5σ bands, for each die
- the confidence interval tightening as the roll count grows
- p-values over time against the pass band
- quantum against CSPRNG, side by side
- a download link for the raw data and a short "how we test" section.

It's visual, so it goes past 521-design (rule 10).

**Honesty rules.**
- Physical dice are excluded.
- A `mixed` roll counts each die under its own source.
- The page shows the raw counts, and the tests that ran on them, and claims nothing they don't support.

## Testing

Devon: "we need really good unit testing around the dice". Everything below runs in CI, and none of it is optional. Only the stdlib is used: `testing`, `testing/quick` and native fuzzing (`go test -fuzz`).

**A seam for randomness.**
- The evaluator takes a `Source` interface, which is the only thing that produces numbers.
- Tests use two sources:
  - a **scripted** source that returns a given sequence of faces, so explode, reroll, keep/drop, advantage and crit cases are exact
  - a **seeded** source (`math/rand/v2` PCG with a fixed seed), so large runs are reproducible.
- Production sources are `crypto/rand` and the quantum buffer, both behind the same sampler.

**Notation edge cases** (table-driven golden tests):
- DiceBag's ~90 specs and `roll_test.rb`'s cases, ported. The differential corpus runs every staging shortcut through both parsers.
- Caps and limits: `0d6`, `d0`, `1d1`, `999d999`, `1000d6` (rejected) and the maximum expression length.
- Options: explode on `d1` (bounded, so no infinite loop), reroll `rN` where N ≥ sides (a 400), keep/drop conflicts (a 400), repeated options, and `kl`/`dh`.
- Arithmetic: left-to-right order, integer division and its rounding, divide by zero (a 400), negative totals and a leading constant.
- Labels and junk: labels with parentheses or unicode, whitespace, empty input, and other garbage. Each must return a 400 with the error's position, never a panic or a 500.
- Structured formulas: advantage and fortune, disadvantage and misfortune, crit/fumble ranges, multi-section formulas, and `physical` faces (out of range is a 400).

**Properties** (`testing/quick`, over generated expressions):
- The total always lies within the expression's analytic [min, max].
- The tally length equals the dice count plus explosions. `kN` keeps exactly N dice.
- After `rN`, no kept die shows a face ≤ N.
- Printing a parsed expression and parsing it again gives the same AST.

**Fuzzing.** A fuzz target feeds the parser and evaluator arbitrary input. It must never panic, and never run longer than a time bound. Its seed corpus is checked in, and CI runs it briefly on every PR.

**The sampler is proven exactly.** For every die size from 1 to 999, enumerating every possible input word shows that rejection sampling maps a uniform byte stream onto exactly uniform faces. This is the test that the old `normalize_f` path would have failed.

**Distribution tests.**
- **In CI (seeded, deterministic):** 10⁶ rolls each of d4, d6, d8, d10, d12, d20 and d100 through the full evaluator. Tests: chi-squared, Kolmogorov–Smirnov, the runs test, and autocorrelation at lags 1–20. Also P(max of 2d20) and P(min of 2d20) for advantage and disadvantage, and success counts for `tN`. The seed is fixed, so the results are stable rather than flaky.
- **Nightly or on demand (live sources):** the same battery against `crypto/rand` and the quantum buffer, with no seed, reporting p-values. The March 2026 Playwright suite becomes a smoke test on staging.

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
   - The dice service uses no Redis. lets-roll's Redis (Valkey) node stays, because ActionCable runs on it (`config/cable.yml`). It goes when realtime leaves lets-roll (M5's last piece).
3. **Move browser-side rolls to the dice service:** lets-roll monster and custom initiative, and EB's monster initiative.
4. **Open it up:**
   - the anonymous roller on lets-roll's landing page (`vo4`)
   - EB, PT and pfsrd2-display rolls calling the dice service directly
   - the daily fairness job, the exports and the public stats page
   - `POST /api/v1/games/:id/rolls` for PATs.
5. **In M5**, when rolls and realtime leave lets-roll, the game roll log moves to wherever tables live. The dice service doesn't change.

## Where it sits

- Not on the M1–M4 critical path, and nothing in the M4 prod cut-over depends on it.
- It's the most standalone piece in M5 (no games, no membership), so it moves to **first** in the retirement order, after auth and ahead of games and membership (Devon, 2026-12-16).
- Step 1 can start in staging whenever the PM has capacity.

## Decisions (Devon, 2026-12-16)

1. Quantum entropy: **keep ANU** through its keyed API, as an optional pool, with **no Redis**. The design is under RNG.
2. Anonymous rolling: **yes**. Throttled per IP, and only fairness counts are stored.
3. A 90-day dice-side history for signed-in direct rolls: **yes**.
4. Dice moves to **first** in M5's retirement order.
5. "Really good unit testing around the dice": see Testing.
6. Fairness tracking is a first-class feature, with public charts and raw exports: see Fairness tracking.
