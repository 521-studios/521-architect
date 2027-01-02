# Dice Service

Status: ACCEPTED (Devon, 2026-12-16; decisions below). Epic `bd_521Studios-ej33`. Owner: 521-architect. The service is live in production; Let's Roll's own rolls use it in staging only (`ej33.9`, `8kz7m`).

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

It follows [public-api.md](public-api.md). Go Lambda, base path `/api/dice`, `openapi.yaml` at `service/internal/api/openapi.yaml` and served at `/api/dice/openapi.yaml`.

| Route | Auth | Purpose |
|---|---|---|
| `POST /api/dice/roll` | none, user, PAT or service | Roll one expression or a structured formula |
| `GET /api/dice/rolls` | user or PAT (`dice.read`) | The caller's own recent direct rolls |
| `GET /api/dice/luck` | user or PAT (`dice.read`) | How lucky the caller's own digital dice have been (see Luck) |
| `GET /api/dice/fairness`, `/fairness/{die}`, `/fairness/history` | none | Public fairness statistics (see below) |
| `POST/GET/PATCH/DELETE /api/dice/devices` | user or PAT (`dice.write`) | Register and manage your Pixels |
| `PUT/DELETE /api/dice/devices/{pixel_id}/binding` | user or PAT (`dice.write`) | Bind a Pixel to a table, or unbind it |
| `GET /api/dice/devices/{pixel_id}/fairness` | user or PAT (`dice.write`) | One Pixel's counts, for its owner |
| `POST/GET/DELETE /api/dice/hook` | user or PAT (`dice.write`) | Make, check or revoke your webhook token |
| `POST /api/dice/pixels/webhook/:hook_token` | hook token | The Pixels phone app's webhook |
| `GET /api/dice/fairness/export/{date}/{file}` | none | Redirect to a raw export |
| `GET /api/dice/healthz` | none | Health check |

**Who can call.** The service holds no group data. A token only attributes a roll to a `sub`, so a broad audience allowlist is safe:
- **Anonymous.** No token. The roll isn't stored, apart from the fairness counters. Throttled per IP.
- **Any 521 SPA token** (lets-roll, EB, PT, all `aud`s in the allowlist). Browsers roll directly, for example stat-block rolls in EB's run view or PT's identify checks.
- **PAT:** `aud = dice-<env>-api`, with scopes `dice.write` (roll) and `dice.read` (history).
- **Service token:** `aud = dice-<env>-svc`, scope `dice:roll`. A backend rolling on a user's behalf passes `on_behalf_of: <sub>`, and `acted_by` and `acted_sid` when someone is acting as that user ([impersonation.md](impersonation.md), "A service that rolls for someone"; not merged yet). lets-roll vouches for its own users, as it does today.
- **Edge (ruled 2026-12-16): no OAC, the same pattern as auth-service** ([auth-service.md](auth-service.md), Edge).
  - Why: OAC makes every POST carry `x-amz-content-sha256`. The dice service's main callers are anonymous browsers, third-party native clients and the Pixels phone-app webhook, and the webhook can't add headers at all.
  - The Function URL uses `authorization_type = NONE`. CloudFront adds `X-Origin-Verify` from Secrets Manager. The app rejects any request without it, with a constant-time compare, before doing anything else. Both `AWSCURRENT` and `AWSPREVIOUS` are accepted, so rotation causes no 403s.
  - A CloudFront Function sets `X-Viewer-Ip` for the per-IP throttles. That's the same trust rule as auth-service.
  - Reserved concurrency caps what a flood can cost.
- **Headers.** Without OAC, `Authorization: Bearer` survives. The service accepts it, or `X-Access-Token` (user and PAT tokens) and `X-Service-Token` (service tokens), so standard HTTP clients just work.
- **Canonical host.** `/api/dice/*` and `/dice/fairness` are mounted on the lets-roll, EB and PT distributions, like `/api/pfsrd2/*`. The documented base URL for third-party clients is the **lets-roll host** (`https://<lets-roll domain>/api/dice`), one per environment.

**Request:**
- `{"expr": "2d6+3", "label": "Damage"}`, or
- `{"structured": {...}}`. The structured shape is lets-roll's `structured_formula`, unchanged: `name`, `roll_mode`, and `formulas[]` with `formula`, `label`, `note`, `critical_range` and `fumble_range`.
- Optional `physical: [{"die": 20, "face": 17, "device_id": "..."}]`. Faces read from a physical die, such as a Pixel. They're used in place of the first matching die, validated (see Pixels), marked `source: "pixels"`, and never counted in the public fairness stats.

**Response:** lets-roll's current result shape, so the frontend is unchanged:
- `total`
- `sections[]` with `formula`, `value`, `tally`, `sign`, `critical` and `fumble`
- `discarded_*` for advantage and disadvantage
- `source` (`quantum`, `csprng`, `mixed` or `pixels`)
- `roll_id`

A parse error is a `400` with the position of the error.

**Callers resolve variables.** The service never sees characters, `@str` or shortcuts: callers send a resolved formula, as lets-roll's browser already does.

## Notation

Port DiceBag to a hand-written recursive-descent parser in Go, as the earlier design said. v1 matches today's semantics, so existing shortcuts roll the same:
- `[(label)] NdM[options] (op term)*`. Options are `eN` explode, `dN` drop lowest, `kN` keep highest, `rN` reroll ≤ N and `tN` count successes ≥ N.
- `+ - * /` evaluate left to right, with integer division.
- **Every number is capped at 1000** (count, sides, constants and option values), instead of DiceBag's 3-digit cap of 999. Devon, 2026-12-16: "support up to d1000 … I know of gaming things that use d1000". A number over 1000 is a 400 at that position. Explode is bounded.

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

Revised 2026-12-16 (Devon, relayed by 521-dice): "Store it in dynamo, and use locks to pop a chunk of entropy. no one else has access to it anyway"; "I have an api key now"; "so it's 100 requests in a month, which is why we need to preserve entropy for now".

- **Source.** ANU's keyed API (`api.quantumnumbers.anu.edu.au`). The key is in Secrets Manager at `dice-service/<env>/anu-api-key`. Devon sets the value, and Terraform reads it with a data source.
  - The legacy endpoint (`qrng.anu.edu.au`) timed out from ares on 2026-12-16, while the keyed API answered. Devon's "legacy API for now" is served by the keyed endpoint, with no change to the design.
  - **The quota is 100 calls a month.** Entropy is scarce, so it's preserved.
- **Pool: DynamoDB, popped in chunks.** Devon accepts entropy at rest: nothing outside the service can read the table.
  - Each ANU response is split into chunks (`pk = ENTROPY`, `sk = <ulid>`, `bytes` of about 256 bytes each), written in a batch.
  - **Pop.** An instance queries the oldest chunks and deletes one on condition `attribute_exists(pk)`. Whoever wins the delete owns the chunk; a loser retries with the next one. That's the "lock": one conditional write per *chunk*, never per die.
  - The instance keeps the chunk in memory and uses each byte once, front to back, through the rejection sampler. When the chunk runs out, it pops another.
  - A recycled instance loses at most one partly used chunk.
- **Refill only adds** (Devon: "make sure that the refill just adds entropy, doesn't wipe away unused entropy").
  - A refill writes new chunk items (`sk = <ulid>`). It never deletes, overwrites or reorders existing chunks. Only a pop removes a chunk.
  - Because ULIDs sort by time and pops take the oldest chunk, older entropy is always used before newer.
- **Refill when low** (Devon: "what if we used event bridge to detect if it's low and just refill when it is below 10%?").
  - **Level.** An `ENTROPY_LEVEL` counter item holds the chunk count. A pop is one `TransactWriteItems`: the conditional delete of the chunk, plus `ADD level -1`. A refill writes its chunks, then recounts them and sets the level. The check never scans the pool.
  - **Trigger on pop** (Devon: "a trigger with every pop is probably even better").
    - DynamoDB Streams (`NEW_IMAGE`) are on, with an event-source mapping to the refill Lambda.
    - A filter makes Lambda invoke it only when it matters: `eventName` is `MODIFY` or `INSERT`, `keys.pk = ENTROPY_LEVEL`, and `dynamodb.NewImage.level.N` is below the **10%-of-capacity** threshold. The filter lists those levels, because it can't compare the number. Ordinary pops and every other write never invoke it.
    - Capacity is the high-water mark, about one maximum ANU response. A refill makes one ANU call for the largest response allowed.
  - **Refill lease.** The level stays below the threshold until a refill lands, so later pops fire again. Before anything else, the refill takes `ENTROPY_REFILL` with a conditional write on `until < now`, setting `until` about 2 minutes ahead. A losing invocation exits. Before calling ANU it holds the lease for an hour, so a failed call isn't retried sooner.
  - **Daily safety net.** When the pool hits empty, rolls stop popping (they fall back to `crypto/rand`), so no stream event fires. A refill that failed near zero would then never be retried. So a daily run, apart from the fairness job, does the same lease, recount and budget refill.
  - **Budget guard, the hard ceiling.** Before calling, the refill atomically adds 1 to `ENTROPY_BUDGET#<yyyy-mm>` with the condition `calls < cap`. The cap is per environment: 15 on staging and 80 in production. They share one ANU key, so 5 calls a month stay in reserve. Heavy traffic can drain the pool faster, but it can never spend more than the monthly budget.
  - **Drift.** A refill that crashes between its chunk writes and setting the level leaves the counter low. Every refill run recounts the pool (a `Query` with `Select = COUNT`) and corrects the counter.
  - Requests never call ANU. That means no ANU latency on any roll, and traffic can't burn the quota.
  - Each refill run logs the pool level. An alarm fires if the daily run finds the pool empty. That alarm is also what would catch a broken stream mapping.
  - **Rejected trigger.** An hourly level check: refills could run up to an hour late, and it runs even when nothing is rolling.
- **Fallback.** When the pool is empty, or a pop fails, rolls use `crypto/rand` and are labelled `csprng`. The roll is never blocked or slowed.
- **Source is recorded per die.**
  - A roll is `quantum` when every die came from the pool, `csprng` when none did, and `mixed` otherwise.
  - The fairness counters are kept separately per source, so quantum and CSPRNG are tested apart.
  - The source is never silently mislabelled, which is today's bug.
- **Rejected alternatives.**
  - A per-instance memory buffer refilled by requests: each warm instance would need its own ANU call, which the 100-a-month quota can't support. A recycled instance would also lose a whole block.
  - A pool item per die: one conditional write per die, and contention.
  - Keeping Redis: an always-on node only for this.

## Fairness tracking and the public stats page

Devon, 2026-12-16: "I want the dice service to track randomness so I can publish cool charts prooving that our randomness is super fucking real random". This is a first-class feature, not a footnote. It's stored without Redis.

**What's recorded.** Every die the service rolls, for every caller (anonymous included), is recorded in two forms. Each is kept **per die size and per source** (`quantum` or `csprng`). Physical dice are never included (Devon, 2026-12-27: "pixel rolls should never be included in the dice fairness stats"; dice-service #33). A registered Pixel has its own separate counts (see Pixels).
- **Face counts.** `STATS#d<sides>#<source>` / `DAY#<yyyy-mm-dd>`, attribute `f<face>`, updated with one atomic `ADD` per roll (all the roll's dice in one update). These give per-face distributions over time, and cumulative totals.
- **Ordered sequences**, which the runs and autocorrelation tests need.
  - Each Lambda instance appends the faces it rolls, in order, to an in-memory batch for each die and source. It flushes the batch as one item: `SEQ#d<sides>#<source>#<yyyy-mm-dd>` / `<instance id>#<batch n>`, packed bytes.
  - It flushes at 4,096 faces, or when a request ends with more than 60 seconds since the last flush.
  - Order is exact within an instance's stream. Tests run per stream, never across instances.
  - A recycled instance can lose a batch it hadn't flushed yet. So the counts are exact, and the sequences are a large sample. The page says so.
  - The items carry a 35-day TTL; the daily job has already copied them to S3.

**The daily job** runs on an EventBridge schedule and invokes a Lambda. For each die and source it:
- computes the day's and the cumulative results: chi-squared and the G-test (goodness of fit), Kolmogorov–Smirnov on the CDF, the Wald–Wolfowitz runs test, autocorrelation at lags 1–20, and per-face 5σ intervals with the precision that has been reached ("fair within ±x%")
- writes a public JSON snapshot to S3 (`fairness/latest.json` and `fairness/history/<date>.json`) and the daily series, `fairness/history.json`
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
- Physical dice are never in the counts, the roll-order batches, the daily job, the exports, the API or the page.
- A `mixed` roll counts each RNG die under its own source.
- The page shows the raw counts, and the tests that ran on them, and claims nothing they don't support.

## Luck

Devon, 2026-12-27, chose "Pixels + how lucky am I" (`br3p`, dice-service #34). `GET /api/dice/luck` tells a player how their own digital dice have come up.

- **It's always called luck, never fairness.** Every player's digital dice come from the same generator, so one player's results say nothing about whether the dice are fair.
- **What counts:** every digital die in a signed-in user's rolls, whether they rolled directly, with a PAT, or through an app rolling for them. Physical dice and anonymous rolls don't count. Counting starts when this ships, because the history doesn't keep every die.
- **What it returns**, for each die size: the face counts, the average and the expected average. Once there are 5 times as many rolls as sides, it adds `luckier_than_pct` and how unusual the spread is.
- **Storage:** `USER#<sub>` / `LUCK#d<sides>`, with no TTL. Only that user can read it. The daily fairness job, the exports and the public stats never do.

## Testing

Devon: "we need really good unit testing around the dice". Everything below runs in CI, and none of it is optional. Only the stdlib is used: `testing`, `testing/quick` and native fuzzing (`go test -fuzz`).

**A seam for randomness.**
- The evaluator takes a `Source` interface, which is the only thing that produces numbers.
- Tests use two sources:
  - a **scripted** source that returns a given sequence of faces, so explode, reroll, keep/drop, advantage and crit cases are exact
  - a **seeded** source (`math/rand/v2` PCG with a fixed seed), so large runs are reproducible.
- Production sources are `crypto/rand` and the quantum pool, both behind the same sampler.

**Notation edge cases** (table-driven golden tests):
- DiceBag's ~90 specs and `roll_test.rb`'s cases, ported. The differential corpus runs every staging shortcut through both parsers.
- Caps and limits: `0d6`, `d0`, `1d1`, `1d1000`, `1000d1000`, `1001d6` and `1d1001` (both rejected), and the maximum expression length.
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

**The sampler is proven exactly.** For every die size from 1 to 1000, enumerating every possible 16-bit input word shows that rejection sampling maps a uniform byte stream onto exactly uniform faces. This is the test that the old `normalize_f` path would have failed. 16-bit words are enough: a d1000 rejects 0.8% of words, and the worst die from 1 to 1000 rejects 1.5%.

**Distribution tests.**
- **In CI (seeded, deterministic):** 10⁶ rolls each of d4, d6, d8, d10, d12, d20 and d100 through the full evaluator. Tests: chi-squared, Kolmogorov–Smirnov, the runs test, and autocorrelation at lags 1–20. Also P(max of 2d20) and P(min of 2d20) for advantage and disadvantage, and success counts for `tN`. The seed is fixed, so the results are stable rather than flaky.
- **Nightly or on demand (live sources):** the same battery against `crypto/rand` and the quantum pool, with no seed, reporting p-values. The March 2026 Playwright suite becomes a smoke test on staging.

## Roll log: who owns what

| | Dice service | The table app (lets-roll today) |
|---|---|---|
| Stores | Fairness counters. Direct rolls by a signed-in user or PAT: `USER#<sub>` / `ROLL#<ulid>`, 90-day TTL. Luck counts: `USER#<sub>` / `LUCK#d<sides>` | The game's roll log: game, character, group roll, impersonation and GM visibility |
| Retention | Fairness and luck counters forever. Per-user history 90 days | The game's lifetime, as today |
| Anonymous rolls | Counters only | n/a |

- **The dice service never knows about games.** Sharing a roll with a table is the table app's job. A roll reaches a lets-roll game when lets-roll asks for it:
  - through lets-roll's UI, as today, or
  - through `POST /api/play/games/:id/rolls` for PAT users and agents (below; not built yet).
  
  In both cases the table app calls the dice service with its service token and `on_behalf_of`, stores the roll and broadcasts it.
- Whoever owns the table owns its log. Today that's the lets-roll game, the live group ([modules-and-parties.md](modules-and-parties.md)).
- **Deferred:** rolling directly at the dice service and posting the result to a table later. That needs signed roll receipts that the table can verify, so it waits until a caller needs it. No event bus.

## Rolling into a lets-roll game through the API

Devon, 2026-12-16: "for the api, a person should be able to roll a die directly *for* a let's roll game". A roll made through the API lands in the game exactly as a UI roll does. It's attributed to the player's character, appears in the roll log, broadcasts live, and counts for initiative and roll requests.

It isn't built yet. play-service builds it, not Rails ([live-play-service.md](live-play-service.md)).

**Scope: `lr.roll`** (new). It covers rolling only, so a dice bot or macro token can't edit games. `lr.write` implies `lr.roll`. It's added to the scope registry in [public-api.md](public-api.md).

**Routes** (play-service, under `/api/play`, in its spec; `members` exists today on lets-roll's `/api/v1`):

| Route | Scope | Purpose |
|---|---|---|
| `GET /games/:id/members` | `lr.read` | Exists today. The characters, with their owners. Shows which `character_id`s the caller can roll as. |
| `GET /games/:id/group-rolls?active=true` | `lr.read` | Open roll requests, including initiative: `id`, `label`, `roll_mode`, and which characters have answered. |
| `POST /games/:id/rolls` | `lr.roll` | Make a roll in the game. |
| `GET /games/:id/rolls?since=` | `lr.read` | The game's roll log, filtered exactly as the caller's UI would see it. |

**`POST /games/:id/rolls` body:**
- `character_id`. Optional only when the caller has exactly one character in the game.
- `expr`, or `structured` (the structured-formula shape), with an optional `label` and `roll_mode` (`normal`, `advantage`, `disadvantage`; `fortune` and `misfortune` are aliases).
- `group_roll_id`, to answer a roll request. When the group roll is initiative, the character's initiative is set and the queue reorders, as it does from the UI.
- `encounter_monster_id` (GM only), for a monster's roll or initiative. Today that's rolled in the browser with `Math.random`. The roll is attributed to the GM, and its result is written to that monster's initiative when the group roll is initiative.
- `physical: [{die, face, device_id?}]` for physical dice (see Pixels).

**Checks** (403 or 404, in this order):
1. The token's `sub` maps to a lets-roll user who is in the game: its GM, or a player with a character in it. Any other game is a 404, never a leaked 403.
2. `character_id` belongs to the caller, **or** the caller is the GM. The GM may roll for any character, NPC or monster in the game.
3. `group_roll_id` is active in this game.
4. `encounter_monster_id` belongs to an encounter in this game, and the caller is the GM.
5. The scope is `lr.roll` or `lr.write`. SPA tokens pass, because they're unscoped.

**Visibility is unchanged.** A roll by the GM's character is a GM roll, hidden from players and viewers by `ViewerPayload`. The API's response and log apply the same filter. Impersonation isn't available through the API; that waits for token exchange (`cy73.10`).

**Response: `201`**, with the same JSON the UI receives over the channel:
- `id`, `total`, `structured_results` (sections, tallies, crit and fumble, `discarded_*`), `label`, `character_id`, `group_roll_id`, `roll_mode`, `created_at`
- `source` (`quantum`, `csprng`, `mixed` or `pixels`), `reporter` for physical dice, `dice_roll_id` (the dice service's id), and `visibility` (`table` or `gm`)
- for an initiative group roll, the character's or monster's new `initiative`.

**Behind it**, play-service calls the dice service with its service token and `on_behalf_of`, stores the roll and broadcasts it: the same code path as the UI.

**Shortcuts.** v1 API callers send the formula. Variables are resolved in the browser today (`dice.js`), so accepting a `shortcut_id` means first moving variable resolution to the server. That's a follow-up, filed when someone asks.

## Pixels (smart dice)

Devon: "the die roller should manage the what it can of the pixel integration".

**The dice service owns these:**
- **Devices.** `DEVICE#<pixel_id>`, owned by a `sub`: `name`, `sides`, `registered_at`, `last_seen` and `battery`. Listed under `USER#<sub>` / `DEVICE#<pixel_id>`.
  - Routes: `POST /api/dice/devices` (register), `GET` (list), `PATCH` (rename) and `DELETE` (unregister). Scope `dice.write`, or a signed-in user.
  - A Pixel id can belong to only one user at a time. Re-registering one already owned is a 409 until the owner releases it.
- **Validating faces.** Every physical face is checked: `device_id` must be owned by the roller, `die` must equal the device's `sides`, and `1 ≤ face ≤ sides`. That closes the gap the survey found.
- **Recording physical rolls.** They go in the per-user history with `source: "pixels"`. If the roll names a registered Pixel, its face is also added to that die's own counts, `DEVSTATS#<pixel_id>#d<sides>`. If it names none, it isn't counted anywhere.
  - Only the owner can read a Pixel's counts, at `GET /api/dice/devices/{pixel_id}/fairness` (dice-service #32). That lets a player check whether *their* d20 is fair.
- **The Pixels app webhook.** It moves from lets-roll's `/pixels/roll/u/:token` and `/c/:token` to `POST /api/dice/pixels/webhook/:hook_token`.
  - The hook token is per user: random, stored hashed, and revocable with `DELETE /api/dice/hook`. It replaces `users.private_token` and `characters.private_token` for Pixels.
  - The webhook validates the face and records it. If the device has a table binding, it forwards it instead (below).
  - An unregistered Pixel is claimed by the hook token's owner on its first webhook roll, registered as `POST /api/dice/devices` would (`sides` from the app's `dieType`, `name` from `pixelName`). A Pixel that someone else owns is a 409, as for registration (dice-service #20).

**Getting a physical roll into a game.** The dice service still knows nothing about games.
- **Browser** (a die paired in a lets-roll tab): the shared module (below) emits the face. lets-roll's page sends it as `physical` on the normal roll request. lets-roll passes the face, with its `device_id`, to the dice service, which validates and records it.
- **Phone app webhook** (no browser): the user binds a device to a table. In lets-roll that's "use this die in this game", which stores on the device `binding: {app: "lets-roll", game_id, character_id?}`. On a webhook roll, the dice service forwards the validated face to lets-roll's `POST /api/v1/games/:id/pixel_rolls` with a service token (scope `lr:pixel-roll`, aud `lets-roll-<env>-svc`) and `on_behalf_of` the device's owner. lets-roll trusts `on_behalf_of` only on that scope. **This is the dice service's only outbound call.** Without a binding, the roll lands only in the user's own history.
  - **The forward carries the face, not a result** (ej33.7 part 3). Dice-service validates a bound die's roll (token, owner, size, face range) but doesn't record it. It forwards `{on_behalf_of, character_id?, pixel: {dieType, faceValue, pixelName, batteryLevel, device_id}}`, and lets-roll runs its normal Pixels path: the pending group roll (such as initiative) or the character's pixel shortcut. lets-roll's one dice-service call then carries the face as `physical`, so the die is checked against the device and counted once. That call passes `reported_by: "pixels-app"`, which dice-service accepts only from a service token. Since dice-service #33 it no longer changes anything.
  - **Fallback.** If the forward definitely failed (no connection, or a 4xx), dice-service records the roll as for an unbound die. If the outcome is unknown (a timeout or a 5xx), it records nothing, because lets-roll may already have counted it. The app never gets a 5xx.

**The shared client module: `@521studios/dice-pixels`**, a small JS package any app can embed.
- It wraps `@systemic-games/pixels-web-connect` (MIT, as lets-roll uses now). Checked 2026-12-18: the library is unmaintained. Its source repo (GameWithPixels/pixels-js) is gone, and the npm packages have been frozen since 2024-11-22. So it's pinned exactly (pixels-web-connect 1.3.1, pixels-core-connect 1.3.0, no `^`) and used only inside this module, behind the event interface below. If npm ever pulls it, vendor the published MIT dist into the module. lets-roll moves to this module rather than keeping its own `^1.3.1` (ej33.8).
- It does three things only: pair (Web Bluetooth), keep the connection alive and report its state, and emit `{pixel_id, sides, face, battery}` events.
- It holds no formulas, no game logic and no network calls. The host app decides where a face goes. A standalone page posts it straight to `/api/dice/roll` with `physical`.
- Pairing UI stays in each app, because it's visual (rule 10).

**Third-party clients are first-class.** For example, a native Mac app that pairs its own Pixels and rolls into a lets-roll game through the API. The shared module is a convenience, not the only path. Such a client:
1. **Gets one PAT** with `lr.roll` and `dice.write`, and mints one access token per app ([public-api.md](public-api.md)).
2. **Registers each die** with `POST /api/dice/devices` (`pixel_id`, `sides` and `name`).
3. **Rolls into the game** with `POST /api/play/games/:id/rolls` (not built yet), passing `character_id` and `physical: [{die, face, device_id}]`, optionally with a formula around them. play-service calls the dice service, which checks that the device is registered to that user, that `die` equals its `sides`, and that the face is in range.
   - It's logged to the game, broadcast, and counted in the stats exactly like a roll from our own module.
   - A roll outside any game posts to `POST /api/dice/roll` with `physical`.

**Trust and labelling.** We can't verify any physical result, from our module or anyone else's: Pixels don't sign their rolls, and a browser can be scripted too. So:
- Every physical die is `source: "pixels"`, and the roll also records its **reporter**: the access token's `client_id`. That's one of our SPA client ids, or the PAT id, which leads to the client the user named.
- Physical dice stay out of the public fairness stats: nobody can verify them, and they say nothing about our own dice.
- In the game log, a physical roll shows a die icon and, for a third-party client, the client's name. The GM can see where a roll came from.

**Docs for builders.** The dice service and lets-roll each publish `openapi.yaml`. The dice-service repo carries `docs/build-your-own-client.md`, a one-page walkthrough: mint a PAT, mint access tokens, register dice, roll into a game, handle 400/403/409, and the rate limits.

**What stays in lets-roll, and why:**
- **Choosing the formula for a Pixel face:** the active group roll's matching shortcut, the `pixel_config` d20 shortcut, or a raw "Pixel Roll". Those are game and character concepts.
- **Choosing the character for a phone-app roll:** an explicit binding replaces today's guesswork ("most recently updated character").
- **The pixel-coordinator role and the pairing screen:** game permissions and UI.
- **Storing and broadcasting the game roll.**

Combining a physical face with the rest of a formula moves to the dice service, as the `physical` parameter.

## How lets-roll stays "a dice roller first"

- **lets-roll's landing page is a roller.** It rolls anonymously through the dice service, with no sign-in and no game (`vo4`).
- Signing in adds a personal history, from the dice service.
- Creating a game adds a shared table, characters, shortcuts and initiative. Each step is opt-in, and someone who only wants dice never sees the rest.
- The layout is 521-design's call (TEAM.md rule 10).

## Migration out of lets-roll

1. **Build** the service in staging: the parser port with golden and differential tests, `crypto/rand`, the counters, the API, the spec, Terraform (Lambda with a NONE-auth Function URL, Dynamo, `/api/dice/*` routes with the origin-verify header and the viewer-IP function), and service-client registration in auth-service.
2. **Switch lets-roll's server rolls.** `Roll#before_create` calls the dice service instead of DiceBag, behind a flag. Pixels pass `physical` faces.
   - Keep DiceBag behind the flag for one game night.
   - Then delete DiceBag, `quantum_rng`, `EntropyJob` and the Redis `entropy` list.
   - The dice service uses no Redis. lets-roll's Redis (Valkey) node stays, because ActionCable runs on it (`config/cable.yml`). It goes when realtime leaves lets-roll (M5's last piece).
3. **Move browser-side rolls to the dice service:** lets-roll monster and custom initiative, and EB's monster initiative.
   - Pixels: the device registry, the webhook and table bindings move to the dice service. lets-roll swaps `PixelManager` for `@521studios/dice-pixels`. Retire the `private_token` webhooks once users have re-pointed the Pixels app (a re-pointing notice, with a grace period).
   - API rolling into a game, in play-service: `/api/play/games/:id/rolls`, `group-rolls` and the `lr.roll` scope.
4. **Open it up:**
   - the anonymous roller on lets-roll's landing page (`vo4`)
   - EB, PT and pfsrd2-display rolls calling the dice service directly
   - the daily fairness job, the exports and the public stats page
5. **In M5**, when rolls and realtime leave lets-roll, the game roll log moves to wherever tables live. The dice service doesn't change.

## Where it sits

- Not on the M1–M4 critical path, and nothing in the M4 prod cut-over depends on it.
- It's the most standalone piece in M5 (no games, no membership), so it moves to **first** in the retirement order, after auth and ahead of games and membership (Devon, 2026-12-16).
- Step 1 can start in staging whenever the PM has capacity.

## Decisions (Devon, 2026-12-16)

1. Quantum entropy: **keep ANU** through its keyed API (100 calls a month), with a DynamoDB chunk pool and **no Redis**. The design is under RNG.
2. Anonymous rolling: **yes**. Throttled per IP, and only fairness counts are stored.
3. A 90-day dice-side history for signed-in direct rolls: **yes**.
4. Dice moves to **first** in M5's retirement order.
5. "Really good unit testing around the dice": see Testing.
6. Fairness tracking is a first-class feature, with public charts and raw exports: see Fairness tracking.
7. A user can roll for a lets-roll game through the API, exactly as in the UI: see Rolling into a lets-roll game through the API.
8. The dice service manages as much of the Pixels integration as it can: see Pixels.
9. Third-party clients (their own pairing, their own UI) are first-class, and their physical rolls are labelled with the client that reported them: see Pixels.
