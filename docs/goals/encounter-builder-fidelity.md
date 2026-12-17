# Encounter Builder Fidelity: Published Modules

Status: PROPOSED. Owner: 521-architect. Epic `bd_521Studios-gql1` holds the gaps; this doc is its acceptance test.

Devon, 2026-12-17 (relayed by pm-521-studios): Encounter Builder must faithfully represent published modules, tested on modules chosen from the corpus to give wide coverage.

## The test

For each module in the set:
1. **Answer key.** List every encounter, hazard, haunt, affliction, treasure line, map and gate the module has, with book and page, from the pfsrd2-corpus markdown. The corpus is private, so the key lives beside it, never in this repo.
2. **Build.** Enter the module into EB through its API (`/api/app`), the way the M2 agent will, with UI touch-ups allowed. Where the M2 agent exists, it does the build, which tests both at once.
3. **Compare.** Check each element against the key, using the rules in "What faithful means". A miss is a bead under `gql1`, citing the module, page and element.

A module **passes** when every element in its key is represented to that standard, with no gap left open. Encounter Builder passes when every module in the set passes. Each new gap kind found goes onto the M2 fidelity list in [ROADMAP.md](../../ROADMAP.md).

EB stores structure, numbers and references, not book prose. Read-aloud text, descriptions and tactics stay in the book, cited by page. Nothing here puts book text in a public repo.

## The module set

All ten are owned and in the corpus's wave 1, so each can be tested as soon as wave 1 converts it. The "Covers" column is what each was picked for; the first pass checks it against the book, and swaps in another module if a claimed element isn't there.

| # | Module | Code | Format, era | Structure | Covers |
|---|---|---|---|---|---|
| 1 | Abomination Vaults #163, *Ruins of Gauntlight* | PZO90163 | AP volume, legacy | Megadungeon | Baseline (Devon's own campaign, `gql1` started here). Room-keyed floors, hazards and haunts, wandering monsters, repeat visits, the chapter-map crop (`muz0`) |
| 2 | *Kingmaker* hardcover, chapters 1–2 only | PZO2020 | AP hardcover, legacy | Hex crawl | Hex map and per-hex encounters, random encounter tables, camping and exploration activities, the kingdom subsystem (out of EB scope; recorded as a link) |
| 3 | *The Fall of Plaguestone* | PZO9555 | Standalone adventure, legacy | Town plus wilderness sites | Afflictions as a plot driver (poison, disease), the first PF2 adventure |
| 4 | Extinction Curse #151, *The Show Must Go On* | PZO90151 | AP volume, legacy | Town base, events | A performance subsystem (victory-point style), downtime between events |
| 5 | Agents of Edgewatch #157, *Devil at the Dreaming Palace* | PZO90157 | AP volume, legacy | Urban investigation | Event and clue-driven encounters, non-lethal arrests, ordering set by the players |
| 6 | PFS Scenario #1-01, *The Absalom Initiation* | PZOPFS0101 | Society scenario, legacy | Episodic missions | Level-range scaling (subtiers, adjustments for party strength), chronicle rewards, missions in any order |
| 7 | Bounty #1, *The Whitefang Wyrm* | PZOPFB0001 | Bounty, legacy | Short, single site | The smallest format: one session, one boss, a fixed reward |
| 8 | One-Shot #2, *Dinner at Lionlodge* | PZOPF1002 | One-shot, legacy | Social event | Social and event structure, resolution without combat, pregenerated characters |
| 9 | Season of Ghosts #196, *The Summer That Never Was* | PZO90196 | AP volume, transitional (remaster-compatible) | Village plus exploration | Haunts, the side-tab layout (`pfsrd2-1lh`), the legacy→remaster changeover in one book |
| 10 | *Seven Dooms for Sandpoint* (#200) | PZO90200 | Single-volume AP, remastered | Town plus several dungeons | Remastered rules and statistics, mixed structures in one book, a high level range |

Not picked: Society Quests (one-shot #2 already covers the short social format), Free RPG Day (no new structure), and the Fists of the Ruby Phoenix tournament (wave 1 has it converted later; add it if the tournament bracket turns out to be its own structure).

Order: 1 first (it is the baseline and Devon's campaign), then 3, 6 and 7 (short and quick), then the rest in any order.

## What faithful means

| Element | Faithful when |
|---|---|
| **Encounter** | Same creatures, counts, levels and elite/weak adjustments as the book. The threat level and XP that EB computes match what the book states for the party size it assumes. Its place (room, hex or event) is set. |
| **Creature** | Resolves to the same pfsrd2 entry (`game_id`), or to a module-specific creature with its full stat block. Template or customised creatures match the book's numbers (`kdv8`). |
| **Creature gear** | Equipment that drops as treasure is listed on the creature and counts in the treasure total (`77l2`, `0o77`). |
| **Hazard, haunt** | A stat entity with level, Stealth or detection, disable, AC/HP/Hardness if any, routine or reset, and XP (`ef41`). It is not a note. |
| **Affliction** | A stat entity with its type, save, onset and stages (`agle`), reachable from the creature, hazard or item that carries it. |
| **Treasure** | Each item is in the encounter or room where the book places it, with its quantity and any hidden or identify DC. Coin amounts match. The module's total stays within the book's per-level budget, and EB reports any difference. |
| **Treasure table or random loot** | The table is stored as a table, and rolled results can be released. |
| **Map** | The chapter map with keyed areas. Each encounter's crop shows its area (`muz0`). Exits follow the book's connections, including secret, locked and one-way ones (`vwum`). A hex map has one node per keyed hex. |
| **Gates and repeats** | Preconditions ("only after X"), state gates ("if the alarm was raised") and repeatable or wandering encounters are modelled as such, not split into copies (`d886`). |
| **Alternative resolution** | Fight or social branches, surrender and morale outcomes are each recorded, with their XP (`n4ol`). |
| **Subsystems** | Victory points, influence, chases, research and similar are recorded with their thresholds and awards. Running them is out of scope; EB gives a page reference and the XP. |
| **Scaling** | PFS level-range and party-strength adjustments are stored as variants of one encounter, not as separate encounters. |
| **XP and awards** | Story and accomplishment awards are recorded where the book grants them, so a run's XP total matches the book's. |
| **Objects** | Destructible objects with AC, Hardness and HP are entities (`28se`). |
| **Citation** | Every element carries its book and page, so the GM can open the source. |

## Where this sits

- It is the acceptance for M2's `gql1` fidelity list, run on staging.
- Modules 1, 3, 6 and 7 gate M2. The rest can trail into M3, but each new structure found is a bead before M4.
- The corpus is owned by pm-masterwork-tools' `corpus` session. A module that isn't converted yet waits for wave 1, and doesn't get a one-off conversion.
