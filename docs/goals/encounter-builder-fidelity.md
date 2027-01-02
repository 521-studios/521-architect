# Encounter Builder Fidelity: Published Modules

Status: in use, not passed yet (2027-01-02). Six modules have a checked answer key in the corpus data repo. Epic `bd_521Studios-gql1` holds the gaps; this doc is its acceptance test.

Devon, 2026-12-17 (relayed by pm-521-studios): Encounter Builder must faithfully represent published modules, tested on modules chosen from the corpus to give wide coverage.

## The test

For each module in the set:
1. **Answer key.** List every encounter, hazard, haunt, affliction, treasure line, map and gate the module has, with book and page, from the pfsrd2-corpus markdown. The corpus is private, so the key lives beside it, never in this repo.
   - Only **committed** corpus markdown is scored: it has passed the wave gates. Ungated output can misplace stat-block parts.
   - Much of the key can be drafted mechanically. Encounter headings carry the threat and level, the creatures and hazards under each heading are fenced stat blocks, and pages are anchored. Treasure, repeats and gated encounters are prose, so they need reading. The draft is then checked against the print.
   - Who (Devon, 2026-12-17): the `corpus` lane drafts each key, and 521-architect owns the format (below) and checks every key before it's used.
2. **Build.** Enter the module into EB through its API (`/api/app`), the way the M2 agent will, with UI touch-ups allowed. Where the M2 agent exists, it does the build, which tests both at once.
3. **Compare.** Check each element against the key, using the rules in "What faithful means". Misses become beads as set out under Scoring below.

A module **passes** when every element in its key is represented to that standard, with no gap left open. Encounter Builder passes when every module in the set passes. Each new gap kind found goes onto the M2 fidelity list in [ROADMAP.md](../../ROADMAP.md).

EB stores structure, numbers and references, not book prose. Read-aloud text, descriptions and tactics stay in the book, cited by page. Nothing here puts book text in a public repo.

## The module set

Agreed with the `corpus` session (2026-12-17). Status is the corpus state on that date: **committed** means gated and in the corpus data repo. Wave 1 is on hold, and wave 2 (all remastered books) hasn't started. pm-masterwork-tools owns both dates. The "Covers" column is what each was picked for; the first pass checks it against the book, and swaps in another module if a claimed element isn't there.

| # | Module | Code | Format, era | Structure | Covers | Corpus |
|---|---|---|---|---|---|---|
| 1 | Abomination Vaults #163, *Ruins of Gauntlight* | PZO90163 | AP volume, legacy | Megadungeon | Baseline (Devon's own campaign, `gql1` started here). Room-keyed floors, hazards and haunts, wandering monsters, repeat visits, the chapter-map crop (`muz0`) | Ungated |
| 2 | *Kingmaker* hardcover, chapters 1–2 only | PZO2020 | AP hardcover, legacy | Hex crawl | Hex map and per-hex encounters, random encounter tables, camping. The kingdom subsystem is out of EB scope, recorded as a link | Ungated |
| 3 | *The Fall of Plaguestone* | PZO9555 | Standalone adventure, legacy | Town plus wilderness sites | Afflictions as a plot driver, events, trivial social encounters with a threat rating | Committed |
| 4 | Extinction Curse #151, *The Show Must Go On* | PZO90151 | AP volume, legacy | Town base, events | The circus performance subsystem, downtime between events | Committed |
| 5 | Agents of Edgewatch #157, *Devil at the Dreaming Palace* | PZO90157 | AP volume, legacy | Urban investigation | Event and clue-driven encounters, non-lethal arrests, ordering set by the players | Committed |
| 6 | PFS Scenario #1-01, *The Absalom Initiation* | PZOPFS0101 | Society scenario, legacy | Episodic missions | Level-range scaling (subtiers, party-strength adjustments), missions in any order | Committed |
| 7 | Bounty #1, *The Whitefang Wyrm* | PZOPFB0001 | Bounty, legacy | Short, single site | The smallest format: one session, one boss, a fixed reward | Committed |
| 8 | One-Shot #2, *Dinner at Lionlodge* | PZOPF1002 | One-shot, legacy | Social event | Social and event structure, resolution without combat | Committed |
| 9 | *Malevolence* | PZO9559 | Standalone adventure, legacy | Haunted house | The research subsystem, haunts as the main threat | Ungated |
| 10 | One-Shot #4, *Mark of the Mantis* | PZOPF1004 | One-shot, legacy | Infiltration | The infiltration subsystem, in a small book | Ungated |
| 11 | *Season of Ghosts* hardcover | PZO14008 | AP hardcover, **remastered** | Village plus exploration | Remastered rules and statistics, victory points, research, reputation, chase, influence, haunts. The side-tab layout (`pfsrd2-1lh`) | Ungated; wave 2 |

AP coverage: #151 and #157 are both committed, and between them introduce feats, spells, items, hazards and bestiary creatures. That's enough to test article content now, so the set doesn't need another volume. Neither introduces a ritual or an archetype. Abomination Vaults (wave 1) and *Season of Ghosts* (wave 2, remastered) are checked for those when they commit, and a volume that has them is added only if both lack them.

Order: committed modules first (3, 6, 7, then 4, 5, 8). Then 1, 2, 9 and 10 as wave 1 commits them, and 11 with wave 2. Abomination Vaults waits for wave 1 like the rest (Devon, 2026-12-17). The committed modules are scored first.

Swaps on hand, from the `corpus` session's counts: chase, *Punks in a Powder Keg* (PZO90178); the Ruby Phoenix tournament, *Ready? Fight!* (PZO90167); a cheaper second hex crawl, PFS 2-14 (PZOPFS0214); short influence, PFS 5-10 (PZOPFS0510). A smaller remastered pick is *Prey for Death* (PZO14002). Avoid *All or Nothing* (PZO90159) while it's parked.

## Answer key format

One YAML file per module, kept in the corpus data repo beside the module's markdown (`<CODE>/fidelity-key.yaml`), never in a 521 repo. It holds **names and numbers only, never book prose**. Short paraphrased labels are fine.

```yaml
module: PZO9555
title: The Fall of Plaguestone
corpus_commit: <sha of the committed md this key was drafted from>
party_size: 4            # what the book assumes
status: draft            # draft → checked (by 521-architect) → scored
elements:
  - id: A                # stable; the book's key where it has one (A, A1, Event 1, hex D4)
    kind: area           # area | hex | encounter | creature | hazard | haunt | affliction |
                         # treasure | table | map | gate | resolution | subsystem | scaling | award | object | clue
    page: 12
    name: <heading as printed>
    parent: <id>         # where it sits: encounter→area, treasure→encounter or area, and so on
    # kind-specific fields, only those that apply:
    threat: moderate     # encounter: trivial | low | moderate | severe | extreme, as printed
    level: 1             # encounter, hazard, haunt, affliction, item
    xp: 80               # where printed
    creatures:           # encounter
      - {name: boar, level: 2, count: 2, adjust: weak}   # adjust: elite | weak, or a module template's name (e.g. unkillable)
      # items: [{name: kukri, qty: 1}]   only where the module prints its own Items line for this creature or says it carries different gear:
      #   the effective list, replacing the stat block's. Omitted when the module only cites the stat block, which means the pfsrd2 items.
    items:               # treasure
      - {name: minor healing potion, qty: 2, level: 1, hidden_dc: 18, value_gp: 4, subtier: 1-2}
    coin: {pp: 0, gp: 5, sp: 0, cp: 0}
    exits: [{to: A2, kind: locked, secret: true}]   # area or hex. kind as the EB API's Exit (vwum): locked | stuck | one_way | stairs | teleport; omit for an ordinary open way or door. secret: true where hidden (dc where printed)
    gate: {kind: precondition, depends_on: E1}   # precondition | state | repeat | wandering. Not `on`: YAML 1.1 reads a bare `on` as true
    variants:            # scaling: one entry per subtier or party-strength step
      - {when: "subtier 3-4", creatures: [...]}
    bundles: 2           # PFS treasure bundles, where printed
    die: d20             # table
    rows: {"1": ..., "2-3": ...}   # table: one entry per printed row; keys are quoted strings
    thresholds: [{dc: 15, outcome: success, points: 1}]   # subsystem: as printed
    note: <a short label in your own words, only if a field can't say it>
```

- **YAML 1.1 traps.** Never use a bare `on`, `off`, `yes`, `no` or a bare number as a key; quote it or rename it. Inside a `{...}` flow map, quote any value that contains a comma, colon or brace (in practice, every `note`). Unquoted, YAML splits the note at the commas into stray keys with null values. Before every commit, the drafter loads each key with PyYAML and asserts two things: every key is a string, and no value anywhere is null.
- **Clues** in an investigation are `kind: clue`, with `parent` set to the scene and `depends_on` set to whatever reveals them.
- **Extra fields** are fine when their name says what they hold (`dc`, `skill_dc`, `missions`, `rounds`). Use the fields above wherever they apply. A hazard's or haunt's DCs can sit in `note`, because the full stat block is matched through pfsrd2.
- **Scope.** The key covers what the GM runs: areas, encounters, creatures, hazards, treasure, gates, clues, awards, and each subsystem's thresholds and awards. It leaves out reader prose: gazetteer articles, campaign timelines, and a subsystem's play options such as roles and tricks.
- **AP support articles** (Devon, 2026-12-17: "we should add something from an adventure path because those normally have items and feats and spells"; they're "generally in articles not in the adventure though, but in many cases referred to"). For an AP volume, the key also lists:
  - **Article elements.** Every rules element the volume's articles introduce: creatures (its bestiary section), hazards, items, feats, spells, rituals, archetypes. Each is an element with `kind` (creature | hazard | item | feat | spell | ritual | archetype), `name`, `page`, `level` where printed, and a place below the key's one **articles root**: an `Articles` area, or the volume's existing toolbox element. An article element is any element of these kinds below that root. Creatures already keyed from a bestiary section keep their ids.
  - **References.** Wherever the adventure refers to an article element, the referring row carries `ref: <article element id>`. That covers a treasure item, an NPC's gear, spells or feats, and an encounter's creature.
  - **Scoring, part 1:** each article element must exist in pfsrd2-data, matched on the book and page in its `sources`. A missing one is a pfsrd2 gap, routed like `gql1.2`.
  - **Scoring, part 2:** each reference must resolve in EB to that pfsrd2 entry. A treasure line, loadout item or encounter creature resolves to its `game_id`. An NPC's spell or feat resolves through the NPC's pfsrd2 stat block, which must link it. An element no adventure refers to only needs to be in pfsrd2.
- **Creatures.** An encounter's `creatures` list is enough for a bestiary creature. A separate `kind: creature` element is only for a module-specific or customised one.
- **Item level and price** go on the item wherever the book prints them, because scoring checks treasure against the per-level budget.
- **Drafting.** Mechanical where the markdown allows it: encounter headings give the threat and level, fenced stat blocks give creatures and hazards, and anchors give pages. Treasure, gates, repeats and subsystems are read by hand.
- **Checking.** 521-architect checks every element of each draft against the committed markdown, page by page, and sets `status: checked`. Where the markdown is doubtful, the print decides, and the `corpus` lane fixes the markdown.
- **Scoring.** 521-design scores the EB build against the checked keys, element by element, M2 gate modules first (Devon, 2026-12-17, relayed by pm-521-studios). A capability miss (EB can't hold or compute the element) is a `gql1` bead. A display miss (EB holds it, but the GM can't find or use it) is a design bead. Each bead is one **gap kind**, shared across modules. Each module appends its element ids and pages to it, and a gap that already has an open capability bead goes on that bead. Key and format questions go to 521-architect.
- **Scoring rules** (521-architect, 2026-12-17):
  - The build goes through the API. A module stat block posted as a custom ref counts if the GM can read it in full. That the UI can't author one is a single `gql1` bead, not a fidelity miss.
  - A page typed into a name or text block is not a citation.
  - Maps are scored on capability, using a placeholder image of the right proportions. Corpus art never goes on staging.
  - A gate counts when it's one encounter. A precondition or state gate needs a `Precondition` on the `depends_on` encounter with the condition in its note. A repeat or wandering encounter uses `Repeats`.
- **Content, not layout.** Devon, 2026-12-17: we aren't making a PDF publishing tool. Faithful means the module's content is in EB and usable at the table, not that EB looks like the PDF. Layout, typography and page design are never scored.

## What faithful means

| Element | Faithful when |
|---|---|
| **Encounter** | Same creatures, counts, levels and elite/weak adjustments as the book. The XP that EB computes matches the book for the party size it assumes. Its threat band is the highest band whose budget the XP reaches (floor), which is what the books print (PZO90151: 13 encounters). Where a book prints a different band (PZO9555 I19, PZO90151 D2), the encounter's `printed_threat` records it and EB shows it; that counts as a match. Its place (room, hex or event) is set. |
| **Creature** | Resolves to the same pfsrd2 entry (`game_id`), or to a module-specific creature with its full stat block. Template or customised creatures match the book's numbers (`kdv8`). |
| **Creature gear** | Equipment that drops as treasure is on the creature's loadout and is in the released treasure. The loadout holds the effective items: the key's `items` on the creature row where the module overrides them, otherwise the pfsrd2 stat block's. That means one gear line per carrying creature, linked by `from_creature`. When the book's treasure list also names it, it appears once, not twice. It counts once in the treasure total. Gear the book doesn't drop (for example, an unkilled guard's) isn't a miss when it stays behind (`77l2`, `0o77`; contract in [encounter-lifecycle-bridge.md](../architecture/encounter-lifecycle-bridge.md)). |
| **Hazard, haunt** | A stat entity with level, Stealth or detection, disable, AC/HP/Hardness if any, routine or reset, and XP (`ef41`). It is not a note. |
| **Affliction** | A stat entity with its type, save, onset and stages (`agle`), reachable from the creature, hazard or item that carries it. |
| **Treasure** | Each item is in the encounter or room where the book places it, with its quantity and any hidden or identify DC. Coin amounts match. The module's total stays within the book's per-level budget, and EB reports any difference. |
| **Treasure table or random loot** | A table the GM rolls on (a d% or d20 loot table, a random-encounter table) is stored as a table, and a rolled result can be placed or released. |
| **Map** | The chapter map with keyed areas. Each encounter's crop shows its area (`muz0`). Exits follow the book's connections, including secret, locked and one-way ones, carried in the Exit's `kind` and `secret` fields, not only its label (`vwum`, encounter-builder-api #102). A hex map has one node per keyed hex. |
| **Gates and repeats** | Preconditions ("only after X"), state gates ("if the alarm was raised") and repeatable or wandering encounters are modelled as such, not split into copies (`d886`). |
| **Alternative resolution** | Fight or social branches, surrender and morale outcomes are each recorded, with their XP (`n4ol`). |
| **Subsystems** | Victory points, influence, chases, research and similar are recorded with their thresholds and awards. Running them is out of scope; EB gives a page reference and the XP. |
| **Scaling** | PFS level-range and party-strength adjustments are stored as variants of one encounter, not as separate encounters. |
| **XP and awards** | Story and accomplishment awards are recorded where the book grants them, so a run's XP total matches the book's. |
| **Objects** | Destructible objects with AC, Hardness and HP are entities (`28se`). |
| **Citation** | Every element carries its book and page, so the GM can open the source. |

## Where this sits

- It is the acceptance for M2's `gql1` fidelity list, run on staging.
- Modules 1, 3, 6 and 7 gate M2. Module 1 waits for its corpus commit. The rest can trail into M3, but each new structure found is a bead before M4. Module 11 can't run before wave 2.
- The corpus is owned by pm-masterwork-tools' `corpus` session. A module that isn't committed waits for its wave, and doesn't get a one-off conversion.
