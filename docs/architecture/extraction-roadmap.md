# Service Extraction Roadmap

## Philosophy

lets-roll started as a monolith: a collaborative dice roller built during COVID. As the product scope has grown (monsters, encounters, character management), pieces are being extracted into independent services.

The extraction principle: **a service earns its independence when it serves more than one consumer.** We don't extract for the sake of microservices. We extract when a capability is needed by multiple applications or when the bounded context is clear enough that independent development and deployment provide real value.

Each extracted service should be useful standalone. The dice roller isn't just "the thing lets-roll uses to roll dice" — it's a quantum entropy dice service that any application could consume.

## Completed Extractions

### pfsrd2-data-api

**Extracted from:** Previously, lets-roll stored monster data. Now it's a standalone Go Lambda API.

**Status:** Production, serving lets-roll's frontend.

**Consumers:** lets-roll, encounter-builder-web, Monster Lab, and the Rules Reference.

**Boundary:** Owns all Pathfinder 2e structured game data. Read-only. Stateless (SQLite from S3). No user data, no game state.

### pfsrd2-display

**Extracted from:** lets-roll's monster stat block rendering components.

**Status:** Extracted and packaged as `@521studios/pfsrd2-display`. lets-roll uses it.

**Consumers:** encounter-builder-web, party-treasure-web, lets-roll, monster-lab, and the Rules Reference site.

**Boundary:** Pure presentation. Takes creature JSON + optional patches, renders stat blocks. No data fetching, no state management. Callbacks (`onRoll`, `onLoadMonster`) let consumers handle interactions.

### Party Treasure (was "Equipment Tracker")

**Built as:** `party-treasure-api` + `party-treasure-web`, running in production.

**Consumers:** encounter-builder-api (release push), and players and GMs via the SPA.

**Boundary:** The party's held loot: items, masking, identify, trades, the coin ledger and sales. It stores ContentRefs opaquely and never calls pfsrd2-data-api. It doesn't know about combat, dice or sessions. See [encounter-treasure-cluster.md](encounter-treasure-cluster.md).

### Monster Lab, sign-in, membership, dice and reports

Each is its own service in production: `monster-lab`, `auth-service`, `membership-service` (stage 1), `dice-service` and `report-service`. [system-overview.md](system-overview.md) says what each does.

## In Progress

### Live play

What is left in Rails and Postgres moves to `play-service`, game by game, and the portraits to membership-service. Order and state: [auth-service.md](auth-service.md), "Rails retirement order". Design: [live-play-service.md](live-play-service.md). Epic `bd_521Studios-lwkro`.

### 521-engine Integration

**Currently:** Built, in pure JavaScript. Steps 1, 2 and 4 below are done.

**Integration path:**
1. Core engine ships as standalone JS package
2. Embedded in pfsrd2-data-api (Go + JS runtime) for server-side stat resolution
3. Embedded in lets-roll frontend for client-side dynamic state (conditions, spells, buffs)
4. Powers Monster Lab's customization UI
5. Eventually powers a character creator

**Not a service extraction** — this is a shared library, not a standalone service. It runs wherever game state needs to be resolved (browser, Lambda, CLI).

## Extraction Checklist

When evaluating whether to extract a capability:

1. **Does it serve more than one consumer?** If only lets-roll needs it, keep it in the monolith.
2. **Is the bounded context clear?** Can you draw a clean line around what it owns and what it doesn't?
3. **Can it be useful standalone?** Would someone use this without lets-roll?
4. **Does independent deployment provide value?** Can it ship on a different cadence than lets-roll?
5. **Is the API contract stable enough?** Extracting something that's still changing shape creates coupling pain.

## Anti-Patterns to Avoid

- **Extracting too early.** If the interface is still being discovered, keep it in the monolith until it stabilizes. pfsrd2-display was extracted after the rendering was mature.
- **Distributed monolith.** If two services can't be deployed independently, they're not really separate services. Shared databases, synchronous call chains, and lock-step deploys are red flags.
- **Extracting for technology reasons.** "This should be in Go" is not a reason to extract. "This serves three consumers and needs independent scaling" is.
- **Breaking the opt-in principle.** An extracted service should not force complexity on consumers that don't need it. The dice service should work with `POST /roll {"formula": "1d20+5"}` — you shouldn't need to understand quantum entropy to roll dice.
