# 521-architect — CLAUDE.md

This session is `521-architect`, the 521 Studios system architect: it owns
cross-system design and keeps the record of how the services connect.

## What This Is

521-architect is the system architecture repository for 521 Studios. It contains:
- **Architecture documentation** — system overview, service dependencies, extraction roadmap
- **Pipeline documentation** — the pfsrd2 data pipeline from HTML to production API
- **Infrastructure documentation** — AWS infrastructure, Terraform layers, deployment order
- **Engineering standards** — cross-repo conventions, per-repo tooling, security standards

This repo does not contain application code. It contains the architectural record — the map of how all 521 Studios services relate to each other.

## Repository Structure

```
521-architect/
├── CLAUDE.md
├── README.md
├── ROADMAP.md                             # Why, milestones, order (pm-521-studios keeps it current)
└── docs/
    ├── LANE.md                            # Start here: what this lane owns, every design and its state, decisions, traps
    ├── architecture/
    │   ├── system-overview.md             # Product suite, service catalog
    │   ├── service-dependencies.md        # Runtime + build-time dependency map
    │   ├── content-ref.md                 # ContentRef / modifications[] contract (ACCEPTED)
    │   ├── encounter-treasure-cluster.md  # Encounter Builder + Party Treasure plan
    │   ├── encounter-lifecycle-bridge.md  # EB lifecycle + lets-roll combat bridge (we5k.2)
    │   ├── auth-service.md                # Auth service + Rails retirement (qxlz)
    │   ├── public-api.md                  # Public API, user API tokens, account UI (8l2c)
    │   ├── membership-service.md          # Shared games, members and portraits for every app (6gju)
    │   ├── modules-and-parties.md         # Who owns a campaign: module/run/party options (32oq, oxgu)
    │   ├── module-sharing.md              # Sharing an EB module: invites, own copies, write access, comments, open examples (65f2k, r8kxw)
    │   ├── live-play-service.md           # Sheets, rolls, combat and realtime out of Rails, game by game (lwkro)
    │   ├── dice-service.md                # Dice service: rolling out of lets-roll (ej33)
    │   ├── impersonation.md               # Impersonation across apps via token exchange (cy73.10)
    │   ├── admin-app.md                   # Admin app: which apps and features each person sees, user groups, acting-as (04mpl)
    │   ├── admin-tokens.md                # One-hour admin token for acting as any account from a script (0l88p)
    │   ├── sso.md                         # Single sign-on: auth-host session, prompt=none, logout (jqg8)
    │   ├── google-sign-in.md              # Sign in with Google: linking, no-password accounts, resets (oh8o9)
    │   ├── delete-my-data.md              # Deleting or copying one person's data in every app (oh8o9.3)
    │   ├── account-avatar.md              # Account avatar on auth-service: upload, picture claim (4v96)
    │   ├── light-dark.md                  # One light/dark choice for every app: cookie, claim, shared header (vdsu5)
    │   ├── monster-lab.md                 # Monster Lab: step stack, server replay, level, EB hand-off (h1hn)
    │   ├── monster-lab-abilities.md       # Reskinned/authored abilities, design-time conditions, impact scale (h1hn.45/.46)
    │   ├── labs.md                        # Shared Lab model: choices, .js records, embedding, export standard, Character Lab (fc82)
    │   ├── companions-snares-archetypes.md  # Character Lab: snares, animal companions, class archetypes (fc82.65/.56/.66)
    │   ├── active-effects.md              # Character play: potions, mutagens, spells and battle forms (fc82.102/.62)
    │   ├── entry-ids.md                   # pfsrd2 entry UUIDs; game_id becomes a secondary key (quck)
    │   ├── rules-search.md                # One rules search for every app: pairs, counts, shared component (rkqgy)
    │   ├── lab-creatures-elsewhere.md     # Lab creatures in the rules reference, Let's Roll, EB (h1hn.20)
    │   ├── monster-lab-in-eb.md           # Monster Lab as EB's monster editor: templates, homebrew, runs (6rxs)
    │   ├── discord-reports.md             # Bug reports from Discord, sorted by a Claude with no tools (uc9hg)
    │   ├── report-a-problem.md           # In-app bullhorn: marked-up screenshot, shared package, feedback service (tpp4w)
    │   ├── extraction-roadmap.md          # Monolith decomposition plan and principles
    │   └── external-docs-index.md         # Architecture docs in other repos
    ├── design/encounter-builder-v2.md     # Encounter Builder v2 design of record
    ├── goals/encounter-builder-usable.md  # Goal doc
    ├── goals/encounter-builder-fidelity.md  # EB module-fidelity acceptance: module set + what faithful means
    ├── pipeline/data-pipeline.md          # pfsrd2 pipeline: web → parser → data → S3 → API
    ├── infrastructure/aws-infrastructure.md  # Three-layer Terraform stack (run with tofu), accounts, CI/CD
    └── standards/engineering-standards.md    # Cross-repo and per-repo conventions
```

## Architecture Documents in Other Repos

Individual repos maintain their own detailed documentation. This repo references these and does not duplicate them.

### lets-roll
- `docs/impersonation.spec.md` — Impersonation feature specification
- `docs/pixel.spec.md` — Pixels digital dice integration spec
- `docs/impersonation_monitoring.md` — Monitoring infrastructure for impersonation

### pfsrd2-parser
- `docs/architecture.md` — Multi-stage parsing pipeline architecture
- `docs/architecture-critique.md` — Critical assessment of parser design
- `docs/schema-guide.md` — JSON schema guide
- `docs/enrichment-process.md` — Enrichment pipeline documentation
- `docs/ability-enrichment.md` — Ability data enrichment
- `docs/monster-families.md` — Monster family structures
- `docs/monster-templates.md` — Monster template system
- `docs/adding-new-parser.md` — Guide for new parser modules
- `docs/aon-html5-error-patterns.md` — Common AoN HTML issues
- `docs/equipment-bucket-refactoring-plan.md` — Equipment refactoring plan
- `docs/cardinality-audit-process.md` — Data relationship auditing
- `docs/unified-ability-parser-status.md` — Unified ability parser status

### 521-engine
- `docs/design/00-index.md` — Design document index
- `docs/design/01-architecture.md` — Architecture overview
- `docs/design/02-game-objects.md` — Game object format specification
- `docs/design/03-dag-resolver.md` — DAG resolver algorithm
- `docs/design/04-engine-instance.md` — Per-entity runtime API
- `docs/design/05-session.md` — Multi-instance session layer
- `docs/design/06-hydration-serialization.md` — JSON round-trip and standalone export
- `docs/design/07-pf2e-integration.md` — PF2e integration strategy
- `docs/design/08-creature-schema-migration.md` — Flat stat block → DAG migration
- `docs/design/09-transparency-and-gm-authority.md` — explain() UX and GM overrides
- `docs/design/10-design-philosophy.md` — Opt-in complexity philosophy
- `docs/design/11-open-questions.md` — Open architectural questions
- `docs/design/12-roadmap.md` — Implementation roadmap

## The 521 Studios Ecosystem

### Product Philosophy
**Opt-in complexity.** Focused tools that compose, not a monolithic VTT. Start simple, add depth when you want it.

### Service Catalog
See `docs/architecture/system-overview.md` for the full service catalog with ownership.

### Data Pipeline
See `docs/pipeline/data-pipeline.md` for the pfsrd2 HTML → JSON → S3 → API pipeline.

### Infrastructure
See `docs/infrastructure/aws-infrastructure.md` for the three-layer Terraform architecture.

### Deployment Order
```
infra (baseline) → app terraform (lets-roll, pfsrd2-data-api) → infra-frontend (CloudFront/DNS)
```
Each layer reads the previous via `terraform_remote_state`. Deploy in order.

## Agent Fleet

The live roster and team rules are in `~/521Studios/TEAM.md`, maintained by
`pm-521-studios`. Read it at session start. Status and questions go to the PM;
workers may message each other directly. TEAM.md is also the steward table.
