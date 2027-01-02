# 521 Studios — System Overview

## What We Build

521 Studios builds focused, composable tools for tabletop RPG players — primarily Pathfinder 2nd Edition. The core product philosophy is **opt-in complexity**: every tool starts simple and lets users add depth when they want it, rather than forcing a steep learning curve upfront.

**Each app is useful on its own** (Devon, 2026-12-16): "a core fundamental design is that these apps are useful on their own. Let's Roll is a dice roller first and foremost, and all complexity is opt in." And: "every feature we add is supposed to enable a person who wants it and be entirely ignorable for anyone else."
- No app requires another app to be useful. Encounter Builder works without lets-roll or party-treasure. Party-treasure works without Encounter Builder, through manual GM entry. lets-roll works without both.
- Every cross-app link (pull, push, kill sync, release, the run view) is opt-in. A GM who doesn't use it never sees it, and nothing breaks without it.
- A new feature must leave the simple path unchanged for anyone who ignores it.

This is deliberately not a monolithic virtual tabletop (VTT) like Roll20 or Foundry. Instead, it's a suite of sharp, independent tools that compose well together. A user who just wants to roll dice gets a dice roller. A user who wants to run full encounters with stat blocks, conditions, and loot tracking can opt into those features without switching platforms.

## Product Suite

### Shipping

**Let's Roll** — Collaborative dice roller and game session manager
- The flagship product. Rails 7.2 backend, React 18 frontend
- Real-time multiplayer via Action Cable (WebSockets)
- Quantum entropy dice via ANU API (with SecureRandom fallback), moving to dice-service
- Pixels digital dice integration (Bluetooth physical dice)
- Character management, shortcuts, variables
- Encounter management with PF2e monster stat blocks
- Impersonation system for support staff
- Currently a monolith; services being extracted over time
- Repo: `521-studios/lets-roll`

**pfsrd2-data-api** — Pathfinder 2e structured data API
- Go Lambda service behind CloudFront
- Full-text search (FTS5), typeahead suggestions, edition-aware cross-referencing
- Monster template engine (RFC 6902 JSON Patch for Elite/Weak/etc.)
- SQLite DB downloaded from S3 at cold start, refreshed hourly via ETag
- Serves JSON entries, images, and template-applied creatures
- Planned: open-source release
- Repo: `521-studios/pfsrd2-data-api`

Encounter Builder and Party Treasure are in production.

**The auth service is the identity provider.** `auth.<env domain>` is the OIDC
provider for every app ([auth-service.md](auth-service.md)). lets-roll was the
provider at first, and issues no tokens since 2026-12-27. The other apps ask the
[membership service](membership-service.md) who is GM or a member of a game;
Let's Roll sends it every change.

**lets-roll owns live combat.** HP, conditions and initiative belong to
lets-roll. Encounter Builder covers prep plus progress: status, defeated
monsters, treasure released or taken, and GM notes (Devon, 2026-11-10;
`we5k.1`). See [ROADMAP.md](../../ROADMAP.md).

**Encounter Builder** — GM prep: campaigns, chapters, encounters, monsters, treasure
- `encounter-builder-api`: Go Lambda behind `/api/app/*`, DynamoDB
  (`MODULE#…`, `RUN#…`). Owns encounters, chapters, the GM gate, chapter map
  images (muz0) and the release push to party-treasure.
- `encounter-builder-web`: Vite + React GM SPA, a thin consumer of
  pfsrd2-display.
- Design: [encounter-treasure-cluster.md](encounter-treasure-cluster.md),
  [encounter-builder-v2.md](../design/encounter-builder-v2.md)

**Party Treasure** — the party's held loot after release
- `party-treasure-api`: Go Lambda behind `/api/party/*`, DynamoDB
  (`PARTY#<game_id>`). Owns items (held/sold/assigned, masking, identify DC,
  history), the coin ledger, trades and party settings. It enforces masking
  server-side: non-GMs see `mask_label`, and the ref is blanked. It never
  calls pfsrd2-data-api, and stores ContentRefs opaquely.
- `party-treasure-web`: player and GM SPA. It renders items with
  pfsrd2-display's `ItemCard`, masked ones included.

**wyrd** — random generation for TTRPGs
- Generator plugins. The first is `kenning`, which makes British Isles place
  names with etymology. API: `GET /api/manifest`, `GET|POST /api/<generator>`.
  Every response uses the envelope `{result, explanation, components, seed}`.
- Flask on Lambda (Function URL), reading a bundled SQLite runtime DB, plus a
  Svelte SPA. Its Terraform lives in `wyrd/terraform`. It keeps its own beads tracker (intentional).
- Offline authoring: a lexicon mined from place-name dictionaries and
  wiktextract. A language model on our own server is used at
  authoring time only, never on the request path.
- No other 521 service consumes it yet. encounter-builder-web may later use
  it for names.

**pfsrd2-display** — React library for stat blocks, item cards and search
- THE library for displaying and selecting PF2 objects (library-first rule,
  [encounter-builder-v2.md](../design/encounter-builder-v2.md))
- Schema-version-aware (V1.2, V1.3/1.4)
- Change highlighting via JSON Pointer paths
- Consumers: encounter-builder-web, party-treasure-web. Its own harness is
  deployed at `display.pfsrd2.staging.521studios.com`. lets-roll and
  monster-lab use it too, and the repo also builds the Rules Reference site.
- Repo: `521-studios/pfsrd2-display`

### Engine

**521-engine** — DAG-based tabletop RPG game engine
- Built and in use: pfsrd2-data-api and Monster Lab run it inside Go (goja).
  Its character rules are built ahead of Character Lab, which has no app yet
  ([labs.md](labs.md)).
- Decided (Devon, 2026-11-10): stacking rules are data. GM-authored content is
  declarative only. Vetted compute is compiled at build time and referenced
  by content-hashed id, with no runtime eval. Template stacking
  (pfsrd2-data-api `4zx0`) waits for engine Phase 5. See
  [content-ref.md](content-ref.md).
- Pure JavaScript, zero dependencies
- Resolves game state via directed acyclic graph with topological sort
- `explain()` provides full audit trail for every computed value
- Opt-in complexity: flat numbers → partial decomposition → full DAG
- System-agnostic — PF2e rules loaded as game objects, not hardcoded
- Target: character creation, Monster Lab, dynamic condition/spell tracking
- Repo: `521-studios/521-engine`

### Shared services

| Service | What it does | Design | State, 2027-01-02 |
|---|---|---|---|
| `auth-service` | Accounts, sign-in for every app, personal tokens, the account page, who sees which app | [auth-service.md](auth-service.md), [admin-app.md](admin-app.md) | production |
| `membership-service` | Who is in each Let's Roll game, for the other apps | [membership-service.md](membership-service.md) | production, stage 1 |
| `dice-service` | Dice rolls with tracked randomness, fairness charts, Pixels | [dice-service.md](dice-service.md) | production; Let's Roll's own rolls move to it next |
| `report-service` | Stores "Report a problem" reports and screenshots | [report-a-problem.md](report-a-problem.md) | production |
| `play-service` | Live play: sheets, rolls, combat and live updates, moving out of Rails | [live-play-service.md](live-play-service.md) | staging, just started |
| `access` | A package, not a service: the "isn't open yet" page, the shared header and the shared colors | [admin-app.md](admin-app.md), [light-dark.md](light-dark.md) | used by the apps |

**Monster Lab** (`monster-lab`): create and change creatures, as its own app and as the
editor inside Encounter Builder. In production: [monster-lab.md](monster-lab.md).

The Equipment Tracker that was planned here shipped as **Party Treasure** (above).
For ordering, see [ROADMAP.md](../../ROADMAP.md).

## Data Pipeline

The structured game data that powers the API and display components comes from a dedicated pipeline. This is Devon's domain — the data repos predate 521 Studios and feed into the product ecosystem.

See: [Data Pipeline Architecture](../pipeline/data-pipeline.md)

## People

**Devon Jones** — Owns every 521 repo. Data pipeline, game engine, infrastructure, pfsrd2-* ecosystem. Long history with Pathfinder reference tools (Pathfinder Open Reference, 500k+ installs on Android).

## Service Ownership

Devon owns every repo. The steward session for each repo, and which repos have
none yet, is in `~/521Studios/TEAM.md`, maintained by `pm-521-studios`. It is
not duplicated here, so the two can't drift apart.

Coordinate on the pfsrd2-parser/data/web/corpus repos through
`pm-masterwork-tools`, a separate PM.

## Agent Fleet

`pm-521-studios` is the project manager. It relays to and from Devon and owns
the `bd_521Studios` beads store. Each worker session stewards the repo TEAM.md
lists for it. Questions and status go to the PM, and workers may talk to each other
directly.
