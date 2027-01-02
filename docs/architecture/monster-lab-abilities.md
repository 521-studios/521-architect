# Monster Lab: reskinned, authored and condition abilities (`h1hn.45`, `h1hn.46`)

**Status: ACCEPTED (Devon, 2026-12-24). Partly built:** grouped steps, copying a published ability, writing your own, and changing DCs and damage are live. `edit_text`, conditions and the impact scale aren't built or scheduled (`h1hn.45`, `h1hn.46`). Devon, 2026-12-24: abilities should be reskinnable (a troglodyte's Stench becomes a Nano Swarm Field with the same mechanics), their values adjustable (DC, range, damage, duration, penalty), and GMs should be able to author new ones. Level impact can't be computed exactly, so the GM gets a scale from strongly negative to strongly positive, with published examples at each step.

Devon added (h1hn.46): a creature can carry conditions as part of its design ("sickened from the smoke"), with their effect on level. Conditions are just very structured abilities, so both share one model and one impact scale. This is design time only, separate from in-play conditions, which belong to Let's Roll (content-ref.md, monster-lab.md §7).

This builds on [monster-lab.md](monster-lab.md): the step stack (§1), lab-ids and `applyStep` (§2), level and `read_level` (§3), and editions and licences (§5).

## 1. The data shape: the pfsrd2 ability, unchanged

An ability is the object pfsrd2 already prints, such as `stat_block.interaction_abilities[n]`, with `name`, `text`, `traits`, `links`, and structured parts where the parser found them: `range`, `saving_throw[].dc`, `damage`, `frequency`, and the action cost. The Lab adds no new ability format. Every app that shows a block (pfsrd2-display, EB, Let's Roll) keeps reading it as it does today.

Two fields are added, both kept inside the ability, so the ContentRef wrapper is untouched (content-ref.md):
- **`from`:** `{game_id, version, name}`, the published ability an ability came from. It's either a standalone monster ability (`monster_abilities/`, e.g. Aura) or a named ability on a published creature. It has the same shape as h1hn.43's `add … from`.
- **`impact`:** the GM's rating, from −3 to +3 (§4), with the calibrated rating kept beside it when there is one.

## 2. Steps: mostly existing kinds

| GM action | Steps | New? |
|---|---|---|
| **Reskin** (rename, re-flavour, swap flavour traits) | `set …/@<id>/name`, `edit_text` on the flavour, `add`/`remove` on `traits`, all sharing a `group` | `edit_text` and `group` |
| **Change a structured value** (DC, range, damage dice) | `bonus` or `set` on the field. The printed text follows (h1hn.21, proseSpan) | no |
| **Change a number that's only in the prose** (Stench's −2 circumstance, "1 minute") | `edit_text` | yes |
| **Copy a published ability** from another creature or `monster_abilities/` | `add` with `from` (hfw3, h1hn.43). From a creature, its numbers move to the open creature's level (monster-lab.md §1, h1hn.11) | no |
| **Author a new ability** | `add` with a hand-written ability. The editor offers the structured fields, so later steps can target them | no |
| **Give the creature a condition** (Sickened 1, Fatigued) | `condition {key, value?}`. 521-engine's Phase 4 `condition()` changes the numbers, and the step adds an ability entry naming it (below) | yes |

New in 521-engine's `applyStep`:
- **`edit_text {target, was, value}`** replaces one span of an item's `text`. It finds the span by its old wording (`was`), not by offset, so earlier steps that change other numbers don't move it. If `was` is no longer in the text, the step waits, like a missing item (§2). It's declarative: plain strings, nothing evaluated.
- **`group`** is an optional id on any step. The editor switches, reorders and undoes a group's steps together, so a reskin is one action in the stack, and you can't switch off half of one. Replay ignores `group`.

- **`condition {key, value?, note?}`** applies the Phase 4 condition (5n1z, sfc6) to the creature's numbers, so explain() names it on each changed number. It also adds an ability entry to the block: `name` "Sickened 1", `text` from the condition entry plus the GM's `note` ("from long exposure to the smoke"), and `from` naming the condition's pfsrd2 entry. That entry is the "structured ability": it's displayed, credited and rated like any other. Removing or switching off the step takes the numbers and the entry away together.

A reskin doesn't rename mentions of the old name in other abilities' text. The editor lists those mentions and offers an `edit_text` for each, in the same group.

The engine still resolves only numbers. An aura's effect on other creatures is prose for the GM to run, as it is today.

## 3. Licence and mixing

- **A reskinned ability is still the publisher's mechanics.** It keeps its credit: the base's credit for a base ability, or its `from` entry's credit for a copied one. The GM's new name and flavour are the owner's work, and they're covered by the owner's copyright line (monster-lab #30).
- **A copied ability (`add … from`) credits its book,** and its `license` counts towards mixed (monster-lab.md §5, h1hn.44). A legacy ability copied onto a remastered creature makes the creature mixed, so it carries both licences' credits.
- **A condition** credits its entry's book. It uses the creature's edition's version of the condition: Player Core's for remastered, the Core Rulebook's for legacy, so adding Off-Guard to a legacy creature doesn't make it mixed. The version is found through `alternate_link`, as for other content (h1hn.47). 84 of pfsrd2-data's 98 conditions carry `alternate_link` (2027-01-02).
- **An authored ability** has no published source and adds no credit. It never makes a creature mixed.

## 4. Level impact: the GM's scale, calibrated from the data

`level` stays the GM's accepted value (monster-lab.md §3). The scale feeds only the advisory `read_level` and the editor's hint.

- **The scale has seven steps** (Devon, 2026-12-24: finer than five): −3 to +3, from strongly negative through neutral to strongly positive. It drops to five only if the fit can't separate seven; the engine's PR says which, with the counts per step. It's set per added, changed or authored ability, and it's neutral until the GM picks.
- **The GM may override a calibrated rating** (Devon). The calibrated rating stays visible beside the GM's choice ("calibrated: negative; you: strongly negative"), and the GM's choice is the one used.
- **Where the examples come from:** a fit over the corpus, in the same 521-engine tool that fitted `LEVEL_WEIGHTS`. For every creature, the residual is printed level − `calculatedLevel` (what its numbers read as). Regress the residuals on which named abilities a creature has (abilities with ≥ N occurrences, standalone `monster_abilities/` by game_id, others by normalised name). Ridge regression is used because abilities co-occur. An ability's coefficient is the level its presence is worth beyond the numbers.
  - The coefficients are cut into the steps, with thresholds from their distribution (the engine picks them and reports them in its PR). Each step's examples are its most common abilities, so a GM sees familiar ones (Grab, Frightful Presence, Regeneration…).
  - The template abilities with a known level change (the 22 templates in §3) are a check on the fit, not an input to it.
  - The output is a checked-in table, like `LEVEL_WEIGHTS`, re-fitted when the data changes. Nobody picks the examples by hand.
- **Conditions are calibrated from published modules, not from the regression.** Scenarios scale encounters by applying conditions where they'd otherwise apply the weak adjustment or remove a creature. For example, "To accommodate a group of four PCs, the agents have the sickened condition", and Challenge Points sidebars do the same. A first grep of the committed corpus finds about 56 such scaling lines that name a condition or the weak adjustment.
  - Each case gives an XP difference (the scaling's budget step, from the scenario's own rules) spread over the creatures it affects. That converts, through the XP-by-level table, to a level change per condition and value. Cases that use the weak adjustment instead (−1 level, known) check the conversion.
  - **Who mines it:** the corpus is private and the `corpus` lane owns it. That lane drafts the case list beside the corpus (fidelity-key rules: names and numbers only, never book prose), and 521-architect checks it. 521-engine fits the per-condition values and checks in only the numbers and citations (book code and page).
  - The engine already sees part of a condition's effect in `calculatedLevel`, because the numbers changed. A condition's scale step is the calibrated total minus that part, so it isn't counted twice.
  - A condition with too few cases borrows from the conditions it's built from (sfc6's carried effects). The editor says when a value is borrowed.
- **Effect on `read_level`** (Devon: impact feeds the advisory `read_level`; it adjusts the level Monster Lab shows and never restricts): each rated ability adds its step's median coefficient. The editor shows "+0.4 level from Nano Swarm Field (you rated it positive)", and the usual `level` step is offered when `read_level` drifts. It never blocks.
- **A changed value on a published ability** (Stench DC 30 → 32) is rated the same way. The DC's own effect is already in `calculatedLevel` when it's a structured field, so the scale covers only what the numbers can't see.

## 5. Decisions (Devon, 2026-12-24)

1. Impact feeds the advisory `read_level`. It adjusts the level Monster Lab shows and never restricts.
2. The GM may override a calibrated rating, and the calibrated one stays visible.
3. Authored abilities may be shared once community sharing is open, under the same licence and mixing rules (§3, monster-lab.md §5).
4. The scale is finer than five steps: seven, if the data supports it (§4).

## 6. Build order (when scheduled)

1. 521-engine: `edit_text`, `group` and `condition` in `applyStep`.
2. The `corpus` lane drafts the module condition cases, and 521-architect checks them. 521-engine builds the ability-impact fit and the condition calibration, both as tables in tools/, like `LEVEL_WEIGHTS`.
3. monster-lab: the Reskin action, the ability editor (author, copy, or condition), the impact picker with examples, and `read_level` including impact.
