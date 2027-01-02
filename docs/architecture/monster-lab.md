# Monster Lab (`h1hn`)

Status: **BUILT, and live in production** (checked 2027-01-02). What isn't built is marked where it's described. Product design: monster-lab `docs/design.html` (PR #5, a8dc670). Devon set its direction in chat; PR #5 itself isn't approved yet, and Design hasn't reviewed it.

Monster Lab is a standalone creature editor. You can alter a catalog creature or build one from scratch, and every number shows its parts. It's useful with no other 521 app. Like EB and PT, it's a Go Lambda API with DynamoDB and a SPA. Sign-in comes from auth-service, and everything the screen does is also in the API (8l2c).

## 1. A creature is a base plus a stack of steps

```
LabCreature {
  id, owner (sub), name,
  base:  ContentRef | null,          # pristine catalog ref, pinned to version; null = built from scratch
  steps: [Step],                     # ordered; the order is the replay order
  json:  {...},                      # the finished block: the replay's result (a cache)
  level: int,                        # the block's level (§3), computed at replay
  read_level: number,                # what the numbers read as (§3), computed at replay
  updated, public: false             # shared to the community (§5)
}
Step := { kind, id (ULID), on: bool, params, v, engine_version? }
```

- **The steps are the source of truth, and `json` is a cache.** This is the ContentRef rule (content-ref.md). The finished block is the replay of the steps on the base, and `json` is the last replay's result.
- **Each step has an on/off switch.** Turning a step off skips it in replay, so everything after it recalculates.
- **A step can wait.** A step whose target no longer exists is skipped and marked "waiting", with what it needs, for example "Vampiric Touch's DC: the spell is no longer on the creature". It isn't deleted, and it applies again if its target comes back. This matches EB's rule for rolls that no table row covers: keep it, ignore it, never 400.
- **Steps target items by id, never by index,** so deleting or reordering earlier items can't retarget them. Catalog items have no stable ids of their own, so every list item (a Strike, a spell, an ability) gets a `lab-id` inside `json` from where it came from:
  - The base's items are tagged when replay starts. The base is pinned to a version, so their ids are the same on every replay.
  - Items a step adds, including a template's, are tagged with that step's id.
  - So no step depends on another step having touched an item first. A step on an item that a switched-off template added waits until the template is back on.
  - Targets are JSON Pointers, with list items written as `@<lab-id>`, for example `/stat_block/offense/offensive_actions/@<lab-id>/attack`. 521-engine suggested the form.
  - Every array of objects is an item list. Arrays of plain values are addressed by number.
  - An id is `<origin>.<slug>.<nth>`, unique within its own list.
  - Lab-ids are stripped from the stored `json` and from `/ref` (§6). Anything that replays the steps tags the items again the same way. Only `GET /creatures/{id}/replay` keeps them, because its before and after creatures are for editing: the SPA needs an item's id to write a step that targets it.
  - Lab-ids can nest: an item can hold its own items. An extra HP pool, for example, carries its own immunities, weaknesses and Hardness.
- **Notes on a value.** A number or an item can carry notes, such as "+1 vs. magic". A standing note is a `set` on the value's `notes`. A `bonus` with `on: roll` puts its `note` in the value's `modifiers`, where stat blocks already show "+2 vs. …".
- **Several edits in a row to the same number are one step.** The screen PATCHes the last step instead of appending a new one.
- **Undo and redo** cover step edits, switches and deletes. In v1 the SPA keeps that history in memory only; the server stores just the current steps.
- **A creature can switch between its legacy and its remastered version** (`017w7`, Devon, 2026-12-31). The steps stay, and replay on the other base.
  - `PATCH /creatures/{id}` takes `base`, on its own or with `name` and `params`, in one write. The new base must be the counterpart: either entry's `alternate_link` names the other (some link one way only), compared by game-obj and AoN id, and it may cross monsters and NPCs. Anything else is a 400, and so is a creature with no published base. If the rules API can't be reached to check, it's a 503 and nothing is saved.
  - `params` is `{ "<step id>": <new params> }`, checked as a step's PATCH checks them. The screen uses it to move Elite and Weak to the new edition's version (§5). Other templates stay as picked.
  - A step that doesn't fit waits, as always. The screen asks first, naming the steps that apply now and wouldn't after.
  - The name follows only if the GM never changed it. Undo is the same call with the old base, name and params.
  - Copies already placed in an encounter or a game don't change.
- **Built from scratch:** `base` is null, and the first step is `roadmap`, which fills in the starting numbers.

### Step kinds (v1)

| kind | params | Run by |
|---|---|---|
| `template` | `game_id`, `version`, `name`, `selections?` | pfsrd2-data-api `POST /templates/apply`, sent the creature as edited so far |
| `option` | `option` (its id), `name` (a label only), `picks?` (`{<selection id>: [<choice id>]}`) | pfsrd2-data-api `POST /templates/apply`, with the option's `changes` as the inline `template` (below) |
| `bonus` | `target` (JSON Pointer, list items as `@<lab-id>`), `amount`, `on` = `value` or `roll`, `note?` | 521-engine |
| `set` | `target`, `value` | 521-engine |
| `add` / `remove` | `section`, `item` (hand-written) / `target` (`@<lab-id>`, as for `bonus`) | 521-engine (`hfw3`) |
| `equip` / `unequip` | `item` (catalog or composed ref; stored as below), `replaces?` (the lab-id of a Strike, or of armor's or a shield's gear entry) / `target` (a gear entry's lab-id) | 521-engine; cascades to Strikes, AC, speed (`o3q0`, encounter-lifecycle-bridge.md) |
| `training` | `skill` or `perception`, `rank` | 521-engine |
| `level` | `by` (a difference, ±n), `mode` = `keep` or `move` (§3) | 521-engine with the by-level tables |
| `roadmap` | `road_map`, `toughness`, `level` | 521-engine with the by-level tables |

- **A number the GM types is stored as a `bonus`, not a `set`.** Typing Stealth 15 over 10 stores +5, so switching off an earlier step still recalculates it. `set` is for things that aren't sums: wording, actions, dice, damage type, size, name, notes.
- **`add` and `remove`** (hfw3, agreed by monster-lab and 521-engine 2026-12-24). `add` appends a hand-written item to the end of its section's list, and applyStep tags it with the step's id as origin (§2), so replays give it the same lab-ids. A skill is added with `training` instead, which keeps the skill list alphabetical (§4). `remove` takes the item's `@<lab-id>` pointer. A missing item makes either step wait; a target that isn't a list item fails it. Adding a catalog item isn't in this slice: Strikes come through `equip`.
- **Borrowing from another stat block** (h1hn.11, agreed by monster-lab and 521-architect 2026-12-24). The GM copies one part of a published creature (the donor) onto the open creature: a Strike, ability, sense, language, trait, immunity, weakness, resistance, Speed (`offense.speed.movement`) or spell entry. It's an ordinary `add`, with no new step kind:
  - `item` is a copy of the donor's item, without the donor's lab-ids. `from` is the donor's `{game_id, version, name}`, as for a weapon's credit (h1hn.43). Every published creature has a parser game-id and a licence. The Lab service reads `from` for credits and licence. The engine ignores it.
  - The open creature keeps its base, edition and name. The donor never becomes a second base, and its level doesn't count towards the creature's level.
  - **The numbers move once, when the GM picks the item.** Engine's single-item version of the `move` mode (§3) moves the Strike's attack and damage, the spell DC and attack, and an ability's save DC (and that DC in its text when it's unambiguous) from the donor's level to the open creature's. The step stores the moved item, so like any `add` it doesn't follow a later change to an earlier `level` step. The GM sees "+9 → +20" and may keep the printed numbers. If anyone later wants an item to follow the level, a "re-scale from source" action re-fetches the pinned `from` and rewrites the stored item. `add` gets no donor-level parameter.
  - **`check`** is stored in the step's params as a list of words naming the numbers to look at, such as `["1d12 electricity"]` (monster-lab #48). It lists each number that came out high and each one the move left as printed: a DC only in prose or ambiguous in the text, damage dice in the text, a resistance or weakness value (the move doesn't cover those yet), or a level outside −1 to 24. The picker says so before the GM borrows, and the list and stat block mark the item "check its numbers" (its lab-id comes from the step's id). A GM edit to the item, or a "numbers checked" action, clears it. Keeping the printed numbers on purpose doesn't set it. It's Lab-only: replay ignores it, and it isn't in `/ref`'s Mods.
  - Licence and mixing come from `from` (§5). The picker first offers the donor's same-edition counterpart through `alternate_link` (h1hn.47). 1,797 of 4,563 published creatures have one. Without a link, the borrow goes ahead with no warning.
  - Donors are published creatures only: a Lab or community creature has no catalog entry for `from`. Borrowing a duplicate (darkvision onto a creature that has it) appends a second entry, and the picker warns.
  - **The full merge** (several parts, or a whole second creature) is a set of these `add` steps sharing a `group` (monster-lab-abilities.md §2), so it's one entry in the history and switches off whole. Single borrows stored now are groups of one.
- **Runes on armor and shields** (`lnymc`, decided 2026-12-31; live in production since 2027-01-01, monster-lab #151 and #153). An `equip` step may carry `runes` and a `material` beside its item's `game_id`, `version` and `name`. Each is a ref of the same kind plus what a gear line holds: `grade?`, and `choices?` on a rune.
  - **Web and service compose the item the same way:** the published item, then each rune in order, then the material, through pfsrd2-data-api's `/entries/{item}/apply/{effect}`. The engine gets the finished item. One the API refuses makes the step fail, with its reason.
  - **Changing the runes on armor or a shield the creature has is a swap for the same item** (`replaces`), so AC and saves move by the difference. It isn't a name change, as it is for a weapon: taking armor off reads its runes from the line's name, so a suit that was only renamed would take off AC it never gave.
  - **Each rune's and material's book is credited,** and counts towards "mixed" (§5).
  - **Release order: Monster Lab's service and web first, then Encounter Builder's pin of that Lab straight after.** The same goes for any app that embeds the Lab.
    - Not the other way round: a service without #151 accepts `runes` and `material` and ignores them with no error, so runes added in Encounter Builder would be lost.
    - Straight after, because an older editor on the new service keeps the runes but draws the armor plain (tested by monster-lab). Taking that armor off or swapping it there names a `lab_id` that doesn't exist, so the step looks done but is saved as `waiting`. A typed AC is saved too high by the potency rune.
- **`template` uses the ContentRef spec shape** (content-ref.md, Kinds): `{kind:"template", id, on, v:1, params:{game_id, version, name, selections?}}`. EB still writes the legacy `{template_game_id, template_name}`, and lets-roll's `ResolvedCreature` reads only that today. Teaching it the spec form is h1hn.7's lets-roll part, and it must ship before the Lab hands any ref to EB.
- **Elite and Weak are ordinary `template` steps** and run in stack order through `/templates/apply`, like any other template. The design sketch applied them last and allowed only one; stack order is more consistent, and monster-lab agrees. 521-engine to confirm (h1hn.5).
  - **A family or another template goes under Elite and Weak** (5fixa and eo0q9, live). Elite and Weak change a finished creature's numbers, so an ability a family adds after them misses their +2 to its DC and +2 or +4 to its damage. The app puts the new step just before the first Elite or Weak in the list, switched on or off: one that's off may be switched on again later (`eo0q9`). One that came with a printed option stays where it is, and the new step goes at the end. The engines still run steps in the order given, and saved creatures keep theirs.
- **Printed options on a creature** (PFSRD2-Parser-4xjv, 2026-12-27). About 30 creatures print their own options in a sidebar, such as the Manticore's Scorpion Tails. The record carries them in a top-level `options` array, beside `sections`: `{id, name, text, sidebars?, templates?, changes[]}`, where `changes` is a monster template's, except that a choice may also have `templates` (below).
  - **Why top-level:** a template's targets start at `stat_block`, so no template can change an option by accident. A stat block says what the creature is, and `options` says what the record offers.
  - **Applying an option leaves `options` as it was.** Read the list from the published base, never from a finished `json`: Encounter Builder doesn't offer options on a Lab creature (§6). Take the option from the base before it's tagged, so the items it adds get the step's id.
  - **Ids:** every option, every `selection` and every choice has a hand-written slug that never changes and is never reused. The step saves those ids, never positions. Until both engines read ids (z9ek), the Lab turns them into positions when it calls the API.
  - **Options go first in the stack,** because their numbers are printed for the unmodified creature: a stinger printed at +17 becomes +19 under Elite only if it's there before Elite.
  - **`sidebars`** lists the exact names of the sidebars an option comes from. It's written only when `name` doesn't match its one sidebar, such as the horai's "Winter Horai" and "Spring And Autumn Horai", which feed one option (h1hn.67).
    - **Matching a name:** look in `sections`, at any depth, for a section with subtype `sidebar` and that exact name. Only if there is none, take a plain section with that name. The Simurgh's own section shares its sidebar's name, and Greater Jacks (Monsters of Myth) is a plain section.
    - The parse fails unless each name (the option's `name`, or every entry in `sidebars`) finds exactly one. The Lab looks it up the same way, and if it finds none, it still offers the option in its panel.
  - **`templates`** links what print says to apply along with the option (Spring-heeled Jack's Greater Jacks: Elite). The Lab adds the option and then those templates as one `group`. If that template is already on, it isn't added again.
    - **The GM can take off only the template.** The option step then stays alone, with the same id and place and no `group`, so later edits to what it added still find it. A stored creature can therefore have an option without the template its book prints with it, and the screen offers to put it back, right after the option.
    - **A second option goes before the first one's group** when that group has a template, because its numbers are also printed for the unmodified creature.
  - **A choice can have `templates` too** (PFSRD2-Parser-pnrr, 2026-12-27), when print asks for a template with only one of the alternatives. The Juvenile Cave Worm (2705) is the first: one pick of four worms, and only the crimson one uses Elite. The field has the option's form and is optional. An option's own `templates` go with every pick.
    - **The templates follow the pick,** in the same undo step. Picking crimson adds Elite to the option's group, and takes Weak off as turning on Greater Jacks does. Changing to azure, or clearing the choices, takes that Elite off.
    - **A template comes off only if** it's in the option's group and neither the option nor another picked choice needs it. An Elite the GM added themselves isn't in the group, so it stays.
    - **Only a choice that was just picked adds its templates.** Where a `selection` allows several picks, ticking a second one doesn't bring back an Elite the GM took off.
    - **A stored step with the pick but no template** gets nothing silently. The screen offers to add it, as it does for an option's.
    - **The engines ignore the field:** `/templates/apply` only applies the choice's effects, and the template is its own step.
    - **Order of release:** the Lab first, then data that uses the field. An older Lab would give the crimson worm its fire immunity without Elite and say nothing. An app that embeds the Lab needs that version too, before it offers these options.
  - **Two choices that must have the same number of picks** share a `same_count` slug (decided 2026-12-29, live). A Chimera's new heads and the heads they replace are the first; the Lich and Graveknight families swap abilities the same way. It applies to templates, families and a creature's options.
    - **The field:** `selection.same_count`, the same slug on every `selection` that belongs together (`"heads"`), used by at least two in one record. It names no position or id, so it doesn't depend on `z9ek` and doesn't move a saved pick. The descriptions keep saying the limit in words.
    - **The engines ignore it** and list it with the rest of the `selection`, as they do any key. Uneven picks still apply.
    - **The Lab marks uneven picks** as a break from the rules and never blocks them. No pick counts as 0. A choice whose condition isn't met and has no pick is left out.
  - **A choice can carry our `note`** (decided 2026-12-30; the apps show it, and the data carries none yet: `PFSRD2-Parser-avph`, `bd_521Studios-4vhqj`), in templates and families as well as here: `{ name, effects, note? }`. It's plain text about a gap in print for that one choice, such as a number print leaves out.
    - **It's always our words, never print's,** and the app shows it as ours. The ability's printed text is already in the choice's effects (`item.text`), and the app reads it from there, so a GM can read an ability before ticking it. It's never copied into `note`.
    - **`selection.description` keeps print's sentence first,** then only what concerns the whole pick.
    - **Only on a choice that has `effects`.** A choice that is a bare item is added to the creature whole, so its `note` would go with it.
    - **The engines ignore it** and list it with the rest of the `selection`.
    - **Order of release:** Monster Lab and the rules reference show it first, then data moves the notes. The other way round, the notes would disappear.
  - **Alternatives in print are one option.** Versions that exclude each other are choices in one `selection` (the horai's seasons), and there is no "exclusive" field.
    - **One exception, decided by Devon (2026-12-27): the legacy Spring-heeled Jack (1739) has two options.** Its book prints "one or two" abilities with Elite, or one of them on an ordinary Jack. `greater-jacks` picks 1 to 2 and has `templates: [Elite]`. `greater-jack-ability` picks 1 and has no template. A GM can add both.
    - **Taking the same ability from both options adds it once.** Both engines skip an ability whose name is already in the list. A `remove_item` that finds nothing still applies, and reports `missing_removals`. monster-lab tested both with the Jack's draft layout, in either order (2026-12-27). Switch one option off and the other still gives its ability.
    - **The Lab doesn't stop a GM from taking both.** A second pick of the same ability does nothing, and nothing says so yet. 521-design looks at that on the real data before anything is built. The record needs no field for it.
    - **What the parser's review checks** for a creature with more than one option: they apply in either order with the same result. An ability with the same name in two options must have the same text, because only the first is added. Two options must not both change the same number, because that would count twice.
- **A choice can take a deity** (decided 2026-12-31; live for Divine Warden, and not designed yet for 306, 183 and 534: `bd_521Studios-w6dve`, `PFSRD2-Parser-ubpw`). Five families let the GM name any published deity: Divine Warden (279, 581), Devotees (183, 534) and Deathless Acolyte (306). The family points at the deity's record and never copies it: copies would be 141 MB, and would still allow only one pair of domains for each deity.
  - **It's one more option in the select that has print's sample,** added last, so no saved position moves: "Another deity" after Nethys in 279's `c8/e0`, and after Pharasma in 581's `c7/e0`. That select takes one pick, so the sample and a free choice can't both apply, and no "exclusive" field is needed. A page whose sample isn't published yet has both in one select from the start.
  - **The option has `choose_deity`,** a named action the engine knows, in place of `effects`: `{ from, except?, parts }`.
    - `from` is a filter in labs.md §5's form: `{ type: 'deity', edition: 'remastered' }`.
    - `except` lists the entry ids of deities print gives nothing to take from, such as Atheism, in both editions. The Lab leaves them out, and the engine refuses them.
    - `parts` says what this page takes from the deity and where each part goes: the domains, how many, into which spell entry, and from what level the advanced spells come. Anything only this page prints is in `parts`. How to read a deity is the engine's.
    - **A deity's value wins over the page's own select** for the same thing (279's divine font). The part names that select in `replaces`; an answer to it isn't applied, and it's listed with `replaced_by`.
    - The exact shapes are in 521-engine `docs/design/07-pf2e-integration.md`, under `choose_deity`.
    - **Why a named action:** the other way, effects that read the deity, needs a second root for paths, text comparison, loops and words put into text, which is a small programming language. A new kind of page needs an engine change, and that's accepted.
  - **The engine lists the questions,** so no app reads a deity's fields itself. Once a deity is picked, the reply's `patches.selections` entry has `questions: [{ id, description, count, optional?, options }]` for what print leaves open: `domains`, `font`, `weapon`, `divine-skill`, `sanctification`, `cantrip`. A part with one possible value has no question. An answered question stays listed so it can be changed, and `open: true` marks the ones still to answer. An open question never fails: what's known applies, and the Lab shows what's still open.
  - **The saved pick** is in the step's `selections`: `{ id: 'c7/e0', option_indices: [1], record: { entry_id, game_id, version, name }, answers: { domains: [ref, ref], font: 'heal' } }`. An answer that is a record has a full ref; any other is a word.
    - **`version` is used** when the record is read, as for the template.
    - **A corrected deity** acts like a corrected template: the stored creature stays as it is, and the next replay uses the correction.
    - **An answer the deity doesn't offer** (its domains were corrected, or the GM changed deity) is never an error, because an error would take the whole family off the creature. It's left out, the question is open again, and the reply names it in `dropped_answers`.
    - **A deity that can't be found** is a bad selection.
  - **The data API loads the records.** `resolveRecord` takes a ref, or a link's `game-obj` and `aonid`, because links carry no entry id. It returns every match for a link. If two different entries match, or a domain isn't found, the apply fails as a fault in our data. Monster Lab and Encounter Builder send only the pick, and fetch no deity to apply it.
  - **Only the JS engine builds this.** It already serves staging and production. The API doesn't run Go for a request whose answer has a `record`.
  - **Edition is a lean, as everywhere (§5).** The list opens on the page's edition, one press shows the other, and the engine refuses neither. A deity with no alignment leaves the creature's own as it is. Where a page's spell depends on alignment (279), a deity whose record has no alignment field, as every remastered one, is unknown and not neutral, so the GM is asked.
  - **The list comes from `/search`.** Deity rows in the index carry their category and the other edition's record, because pantheons and covenants are offered with their category shown.
  - **Credits:** the deity's record brings its own licence, so replay credits it and counts it for mixed, beside the family's.
  - **Order:** the engine and the index, then the API, then Monster Lab, then Encounter Builder's pin of the Lab, then data for 581 and 279 (after the legacy deities' alignment data). The other three pages also change weapons and spells, and those parts (`swap_weapon`, and a spell swap from the deity's own list) are designed after the two wardens work. Champions are last.
- New kinds are new `kind` values, and old steps keep their `v`. Class levels on a creature (h1hn.10, after the alpha) will be one: a step that raises the level itself and brings the class's training, features and feats. Mod elements are open, so EB and PT pass Lab steps through unread (content-ref.md).

## 2. Replay runs on the server, and the state between steps is pfsrd2 JSON

- **The state between steps is a pfsrd2-shaped creature document.**
  - Template steps POST it to the data API's `/templates/apply` and take the result.
  - Engine steps convert it into 521-engine's creature model (3ws6.1's converter), apply the change, and serialize it back.
  - So the converter must round-trip exactly. 3ws6.1 already requires it to reproduce every published number.
- **The Lab API is authoritative.** It replays on every write and stores `json` and `read_level`. API clients get the same result as the screen, with no client-side maths.
  - The SPA runs the same engine locally for instant feedback, and then shows the server's result.
  - The Go API runs 521-engine through [goja](https://github.com/dop251/goja) (MIT, actively maintained, pure Go), so the service stays in Go (TEAM.md). The engine is zero-dependency JS, so it should run there.
  - The spike that proves it runs under goja is the first task in h1hn.4. It passed: the service runs the engine in goja. A Node Lambda is no longer a fallback (no Node on servers, [engineering standards](../standards/engineering-standards.md#no-node-or-npm-on-servers)).
  - The SPA's CSP rule (no `unsafe-eval`) is unaffected, because goja is server-side.
- **Calling the data API.** The Lab API calls `/templates/apply` on the public route (`https://<lab host>/api/pfsrd2`), as lets-roll does with `PFSRD2_API_URL`. That needs no IAM or runtime-boundary change.
- **One engine step is `applyStep(doc, step)` in 521-engine's `pf2e/` layer.** It takes a creature document and a step and returns the new document, adds lab-ids, finds the target, and tells "waiting" from "failed". The SPA and the Go API (under goja) both call it, so they can't disagree. 521-engine writes it, and monster-lab gives the cases as tests.
- **When replay can't finish:**
  - The rules API answers for itself that a template can't be applied: a 4xx, or a 500 with its own JSON error body (one template can break its engine). That step is marked failed with the reason, the rest still replay, and `json` is the result without it. That's the same as a waiting step: keep it, report it, never refuse the write. A failed step is tried again on each read, in case the problem has passed. A 500 here is a data API bug, so report it to pfsrd2-api.
  - The rules API is down (a timeout, any other 5xx, or a reply that isn't the rules API's): the step is saved anyway (the GM's edit is never lost), and the write returns 200. `json` and `level` stay at the last complete replay, the creature is marked `replay: "pending"`, and each step's status says which one couldn't run and why. The next read or write tries again. `/ref` refuses a pending creature with 503, so EB never receives a block that doesn't match its steps.
- **Cost.** Replaying a template step is one HTTP call, and templates are few per creature. Replay is incremental: the API caches each step's output state keyed by a hash of (base, steps up to it), so a change at step *n* replays from *n*.

## 3. Level

- **The block's level is a sum, computed at replay:** the base's level (printed, or the road map's), plus each template's own level change (Elite +1, Weak −1, and 22 of the other templates), plus the GM's `level` steps. Later, class levels (h1hn.10) add theirs. The screen shows the parts: "2 from the book, +1 Elite".
  - Steps store differences, never a final level. With `to: 4`, switching Elite off would leave the creature at 4 and hide the template's own change; with `by: +1`, the level follows.
  - Templates change the level automatically as they're applied (Devon, 2026-12-22). The engine already does this.
- **`read_level`** is what the numbers read as (the design's formula), and it's advisory. When it drifts from `level`, the Lab offers a `level` step. It never blocks.
- **A `level` step has a mode.**
  - `keep`: the numbers stay and their parts are re-explained, so some bonus becomes level and training can change with it.
  - `move`: each number that exists at that step moves by the by-level table difference. NPC Core p. 228 (AoN 3412) gives the rule, and the tables are GM Core's creature-building tables: find the column (extreme, high, moderate, low…) the number is nearest at the old level, and add that column's difference between the two levels. An item added by a later step already starts at the new level.
- **Each number moves once when the level changes** (6vuhg, live).
  - A number Elite or Weak changes itself (a DC, an attack, damage, Hit Points) moves by their amount only. A family's DC by level isn't looked up again at the new level: that would count the level twice.
  - A number print makes equal to the creature's level, half of it or twice it, and that no adjustment changes, follows the block's level: an Unkillable zombie's resistance, a Bloody skeleton's fast healing. The engines move it by the difference whenever the level changes, as they do the Recall Knowledge DC, so a GM's own bonus on it stays. Both modes of a `level` step do this, and `move` leaves these numbers out of its table.
  - **The mark is `level_value: { times, minimum? }`** on the item the data adds, in place of its `value`. `times` is 0.5, 1 or 2; the result is rounded down, then `minimum` applies (0 if absent). `add_item` works the number out, and the mark stays on the creature beside `value`.
  - **Some numbers go by steps of level** (a2s8d; both engines read it, and neither the creature schema nor the data has `steps` yet): a ghost's resistance is 5, 10 from 9th level and 15 from 16th. They use the same mark with `steps` in place of `times`: `level_value: { steps: [[-1, 5], [9, 10], [16, 15]] }`, each pair a level and the value from there on.
    - Pairs are in rising order of level, with at least one. Below the first, the first value counts. `steps` and `times` together, or neither, is a bad mark. `minimum` works as it does with `times`.
    - Everything else about the mark stays: it moves by the difference, in both modes and for Elite and Weak, and `move` leaves it out of its table. So Noble + Ghost has 5 at level 8 and 10 at level 9, however it got there.
    - It replaces a set of effects that differ only in their level condition. If the set starts above level -1 (a vampire's starts at 3rd), one condition stays, for that lowest level.
    - A published creature's own number has no mark, and `move` still moves it by the table. The Ghost Commoner prints 4, which isn't one of the family's steps.
  - **If the creature already has that item by name,** with the same modifiers, one entry stays. It has the mark and the higher number, and the printed number becomes its `minimum` if that's larger. A printed resistance 7 that meets Unkillable at 6 stays 7, is 8 at level 8, and never drops below 7.
  - **A number that falls to 0 stays on the block,** so it comes back if the level rises again.
  - A bad mark in a template's effect fails the apply. On an item already on a creature it's a warning in the logs. Marks inside `creature_type.family` are left alone, because options nobody picked are there too.
- **Recall Knowledge follows the creature's types** (b7db9, live). The engines do it, not each family's data. In the published data the line always follows from the traits: all 3,660 creatures that have one list exactly their type traits, with the same skills for each type and one DC (checked 2026-12-31).
  - **Which skills:** Aberration, Astral, Dream, Ethereal, Ooze, Spirit and Time: Occultism. Animal, Fey, Fungus and Plant: Nature. Beast and Elemental: Arcana and Nature. Celestial, Fiend, Monitor, Petitioner, Shade and Undead: Religion. Construct: Arcana and Crafting. Dragon: Arcana. Humanoid: Society.
  - **When:** once, at the end of a whole family, template or GM's step, by comparing the types before and after. A type that went takes its entry with it; a type that came gets one, in alphabetical order, unless there's one already. Every other entry stays as it is. Working it out after each change instead would lose the DC when one change removes Humanoid and a later one adds Undead.
  - **The new entry's DC** is the one the other entries have by then, so level and rarity are already in it. The skill links are the creature's edition's.
  - **When the last entry goes, the list stays, empty.** A GM can swap a type by hand in two steps: remove Humanoid, then add Undead. `knowledge: []` means it had a line, so the next type gets an entry, with a DC worked out from level and rarity (uncommon +2, rare +5, unique +10; 3,659 of the 3,660 printed ones are exactly that). A DC the GM had changed by hand is lost in that case only. With no level, or one outside -1 to 25, nothing is added.
  - **A creature with no `knowledge` at all gets none.**
- **HP from Con** uses the level at that point in the replay, so replay can't loop.
- **The encounter budget uses `level`,** the level on the block (Devon, 2026-12-22). The same rule covers catalog creatures, and EB needs no level maths of its own. `read_level` rides along for display.

## 4. Training

Skills and Perception carry a `rank` (untrained, trained, expert, master, legendary). It defaults to what Monster Core p. 7 calls usual for the level, and the GM sets it with a `training` step. The rank is part of the number's parts, so a `level` step with `keep` can change it.

- **A `training` step moves the number.** It stores `rank` on the entry, and the number changes by the proficiency difference between the old rank and the new one. The old rank is the stored one, or else the p. 7 default at the creature's level. The default is computed and never stored.
  - Between trained and above it's 2 a step (trained +2, expert +4, master +6, legendary +8, each plus level). Untrained adds neither level nor proficiency, so untrained to trained moves the number by level + 2, not 2.
- **Naming a skill the creature doesn't list adds it** as attribute modifier + level + proficiency, or the attribute modifier alone when untrained. Lore uses Int. If that attribute isn't there yet, the step waits (§2).
- **On a `level` step with `keep`,** a stored rank stays as it is. Only the default follows the new level, and the number's remainder absorbs any change.

## 5. Library and API

- **DynamoDB, one table:** `LABCREATURE#<id>`, with a listing copy at `pk=LAB#<sub>`. Owner checks use the token's `sub`.
- **Routes:**
  - `GET/POST /creatures`; `GET/PATCH/DELETE /creatures/{id}`;
  - `POST /creatures/{id}/steps` (append, or insert at an optional `index`, which undoing a delete needs); `PATCH /creatures/{id}/steps/{step}` (switch, edit, reorder); `DELETE …/steps/{step}`;
  - `GET /creatures/{id}/replay?until=<step>` (before and after, for the stack view);
  - `GET /creatures/{id}/ref` (the EB hand-off, §6).
  - Every write replays and returns the creature. Saves happen as you change: there's no Save.
  - `POST /creatures` also takes `steps` and `copy_of`, for a creature made in the browser (§5.1).
- **Scopes:** `ml.read` and `ml.write` for user tokens and PATs (public-api.md; added to auth-service's `userScopeApps`, h1hn.3). There's an OpenAPI spec.
- **Public and community:** decided by Devon on 2026-12-23 (h1hn.8, h1hn.9). Any creature can be shared, carrying its base's licence. A shared creature is listed and readable by anyone. There's a Report button, Devon can hide a creature, and its author can withdraw it. Placed copies stay as they are. See lab-creatures-elsewhere.md §5.
- **Editions and licences** (h1hn.31; mixing allowed by Devon on 2026-12-24, h1hn.44, and sharing a mixed creature on 2026-12-30, `0zatt`, live). A creature's edition is its base's, or the road map's `edition` for one built from scratch: Remastered (ORC, crediting GM Core) or Legacy (OGL, crediting the Gamemastery Guide).
  - **Mixing is allowed.** A GM may put ORC and OGL content in one creature, such as a remastered base with a legacy template or weapon. The edition no longer locks while a template or published item is on, and `edition` stays the starting one.
  - **"Mixed" is computed at replay, never stored as a switch.** Each piece of published content brings its own `license` (the base, each applied template, each equipped item, each `add` step's `from` entry (h1hn.43), the road map's edition). If those include both ORC and OGL, the creature is mixed. Only applied steps count. Steps that bring no content (`bonus`, `set`, `level`…) leave mixed as it was. The creature and its summary carry `mixed: true`. It decides what the credits say, and nothing is refused because of it.
  - **A mixed creature can be shared** (Devon, 2026-12-30), like any other: listed in Community, readable by anyone, and placed in other people's games. Sharing no longer looks at mixed, and neither does any step, search, `/shared` or `/ref`. While a replay is pending, others get the last finished block, whose credits match what's in it.
    - **Basis:** Devon's reading of Paizo's guidance, 2026-12-30: "it's ok so long as you aren't 'a business'", meaning not making money from the content. Being an LLC is fine: Masterwork Tools LLC exists for personal liability protection, not to run a business, so its credit stays. No written source is recorded.
    - **Standing condition:** voluntary support, such as a Patreon with no paywall, is fine. Revisit this decision before any paywall, paid tier or ads that touch shared creatures.
  - **Legacy goes with legacy, remastered with remastered, by default** (Devon, 2026-12-30). It's a lean, never a limit: nothing from the other edition is hidden for good, disabled or refused, and nothing warns against it.
    - **Pickers** (templates, gear, spells, traits, creatures to borrow from) open on the creature's own edition. One press shows the other, whose rows say which edition they are.
    - **Borrow** also offers the same creature in this one's edition when there is one. It no longer says that borrowing stops sharing.
    - **Templates the Lab adds itself,** such as the Elite and Weak buttons, are always the creature's own edition's.
    - **It goes by edition, not licence.** A remastered creature from a book that prints the OGL still gets remastered content.
  - **The same thing in the creature's own edition is offered first** (Devon, 2026-12-24, h1hn.47). When a GM picks content from the other edition (a template, item, trait, spell, monster ability or condition), the picker first offers its counterpart in the creature's starting edition, if one exists. Picking the original anyway takes one press.
    - **The mapping is the data's `alternate_link`** (`{game-obj, aonid, alternate_type: legacy|remastered}`), resolved through the data API's by-aonid lookup. It's never a hand list and never a name match: Flat-Footed and Off-Guard are one condition under two names, while same-named entries can differ.
    - **Coverage in pfsrd2-data (2026-12-24):** equipment 3,746/3,883, weapons 502/508, spells 2,310/2,373, traits 604/903, templates 38/55, armor 44/55, shields 8/20, monster abilities 11/85, conditions 0/98. Without a link, nothing is offered. The gaps, conditions and monster abilities first, are a parser request to the pfsrd2 lane, not something the Lab fills in.
    - **Edition and licence don't always go together** (`g6rnh`, 2026-12-29). Rage of Elements has remastered content but prints the OGL, so the remastered Elite, which is ORC, makes one of its creatures mixed, and its Air template makes an ORC creature mixed. That's the right answer: mixed goes by the licence each book prints, never by edition. (pfsrd2-data marks this book ORC until PFSRD2-Parser-vzq2 is live.)
  - **The licence section credits both,** and travels with the creature, because it's all in `json.license`:
    1. **Both notices, each with its books' credits.** `json.license` is the starting edition's licence, with the other included whole as a section (built: replay's `credit()`). Records that carry `other_licenses` are folded into this shape when first read ([content-ref.md](content-ref.md), "Licences on a changed record").
    2. **What is under which licence,** as one more section, only on a mixed creature. It has a part per licence, "Under the ORC License" and "Under the Open Game License", each listing its pieces with their books: the base, and each applied piece that brings a licence. None of it has a `license` key, which marks a whole licence. Replay writes it fresh each time from the same pieces that decide mixed, so switching a step off takes its name out. A creature that arrives already mixed (`base.json`, or a Lab copy) keeps the names in its own section, and new ones join them; if it has none, it's named as a whole under both.
    3. **The owner's copyright line,** in both licences, when it's shared (built: monster-lab #30).
    - The Sharing panel says that both licences apply and which pieces are under which. It's information, not a fault to fix.

### 5.1 Without a sign-in: creatures kept in the browser (`2kxzn`, Devon, 2026-12-31)

Signed out, the Lab's site is one more host (labs.md §4): it runs the editor with `hostStore`, works creatures out with `POST /replay`, and keeps them in `localStorage`. The server stores none of it.

**What is stored.** One key per creature, so two tabs on two creatures never overwrite each other:

```
monsterlab.creature.<ULID> = {
  format: 1,                     # of this record
  id, name, base, steps,         # what the replay takes; steps carry their own v
  updated, rev,                  # rev goes up by 1 on each save
  summary: { level, traits, size, mixed }   # for the list; from the last replay
}
```

- **No finished block.** Opening one replays it, so it always shows current rules. The list needs only `summary`, so it sends nothing.
- **Reading it later.** `format` goes up only when an older reader would get it wrong. A release reads every format up to its own, and writes the lowest one that holds the record (2 only with `credits`, §5.2). A record that is newer, or that can't be read, is listed as such and left alone. The Lab never deletes or overwrites what it can't read.
- **It's saved at the change,** when `hostStore` first reports it (`pending`), before the server answers. So a closed tab, an outage or a 429 loses nothing. If the server refuses the change, the last finished record is saved back.
- **Two tabs on one creature:** a save first reads the stored `rev`. If it has moved, nothing is written: the tab says that the creature changed in another tab, and shows that version.
- **No room, or storage is off:** say at once that the change isn't saved, and offer the PDF. Never fail quietly.
- **Browsers clear storage on their own.** Safari does after about a week without a visit. The notice says that the browser may delete the creatures, not only the GM. The Lab also calls `navigator.storage.persist()`, which some browsers honour.

**Keeping them apart from an account** (521-Auth's rules, on the ticket): only creatures made signed out go in the browser. Where a creature lives is fixed when it's made. Browser ones open at `?local=<id>`, never `?c=`. An account's creatures, list and name never go in browser storage, even when a sign-in runs out.

**Copying them on sign-in.** The site lists them by name, unticked, as made in this browser. For each one ticked, it sends `POST /creatures` with `{ name, base, steps, copy_of: "<browser id>" }`:

- The server checks the steps as `/replay` does, sets the owner, and replays. It trusts nothing else.
- **A retry makes no second copy.** With `copy_of`, the new creature's id is a hash of the owner, `copy_of`, name, base and steps, in ULID form. If the owner already has a creature with that id, the server returns it (200) and writes nothing. If the browser's one was changed since, the hash differs, so it's a new creature and no work is lost.
- The browser's one is removed only after the server has answered for it, and only if the person chose that. It checks `rev` first: one changed since it was sent stays.

**Limits.** `/replay` is open to anyone: 300 per 5 minutes per address, a 128 KB body, 12 seconds each. A change is one replay, so five GMs behind one address can each make a change every 5 seconds. That's enough. At the limit the creature stays saved in the browser, and the page says that the numbers will catch up in a few minutes. Signed-in and signed-out people share the service's 50 requests at once. If its alarm ever shows crowding, `/replay` gets its own function.

**Logs** never hold a creature's name or text, in Monster Lab or in pfsrd2-data-api: only the kind of step, published ids and the status. A test sends a marker word and looks for it in both.

### 5.2 Making your own copy of a shared creature (`t2ubo`)

Status: **ACCEPTED** (Devon, 2026-12-31), live. Anyone may copy any shared creature, the author's changes included. That covers ones shared before the share form said so, and ones built from scratch. The button is 521-design's to review.

The page of a shared creature gets *Make my own copy*. Signed in, the copy goes to the account; signed out, to the browser (§5.1). It's a separate creature from then on: the author's later edits, a withdrawal or a moderator hiding the source don't reach it, as with a placed copy.

**It's made of steps, not of the finished block,** so the GM can change or take off what the author did, and an account still never stores a whole creature.

- **`GET /creatures/{id}/shared` gains `copy: { base, steps, credits, copied }`,** only while the creature is listed, its replay is done and it has a finished block. Never for one that's hidden, whoever asks. It also returns the creature's own `credits`, so its page can say "Based on Boss of the Gate by Ann".
- **`steps` are the applied ones,** with `on: true` and their ids. Steps that are off, waiting, failed or pending are never sent. A `group` left with one step loses its `group`, or `POST /creatures` would refuse the copy.
- **This shows more than before for a creature built from scratch.** `/ref` already gives anyone the applied steps of one with a published base. An applied step can hold text that a later step replaced or removed, so the block doesn't show it. The share form says that others can copy the creature and the changes that made it.
- **The page then uses the paths it has:** `POST /creatures`, or a new browser record. `copy_of` is a new ULID for each press, not the source's id: a retry makes no second copy, and a second press does make one.

**Credits.** `credits: [{ title, author, year }]`, oldest first, is an optional part of a creature. `view()` and `/replay` add each to the licence with `CreditOwner`, shared or not, before the owner's own line.

- **A copy gets** the source's credits, then the source's own line (its name, "Credit as" and year at that moment) if the source has one. An exact repeat is left out. They stay whatever is later switched off.
- **They come from the client** in `POST /creatures`, `/replay` and the browser record, and are checked: title and author by the rules for a creature's name and "Credit as" (no email address), the year a whole number from 2026 to this one. A person can send false ones or leave them out. That's accepted: they could as well type the creature in, "Credit as" is free text already, and there's Report. A `copy_shared: <id>` that the server reads for itself would close nothing, because a browser's copy still comes in through `POST /creatures` on sign-in.
- **No route changes them after that,** and nothing about the source goes with them: no creature id and no owner.
- **At most 10.** A source whose copy would have more can't be copied: `copy` is `{ refused: "<why>" }`, and the page says it. None is ever dropped to make room. A copy too big for the 128 KB that `POST /creatures` takes is refused the same way.
- **They aren't part of the replay key,** so they cost no replay. They are part of `copy_of`'s hash, only when there are any, so that ids made before stay the same.

**Whose line a copy gets.** Today `Original()` says yes to anything from scratch and to any applied step that isn't a template or a printed option. On a copy, that would give someone who changed nothing a copyright line for the author's work.

- **`copied`** is a list of hashes, one for each copied step: its `kind` and its `params` with sorted keys. The server makes it for `/shared`, and it's stored, sent and kept with `credits`. `/replay` takes and checks it too, because the browser sends its whole record.
- **`Original()` leaves out a step whose hash is in `copied`,** and `base: null` alone no longer counts when there is a `copied`. So the copier gets a line once they add or change something of their own. Taking steps off, reordering, renaming and adding published templates don't count.
- **The API returns `original`,** and the Sharing panel reads it instead of working it out again.

**In the browser** (§5.1): the record gains `credits` and `copied`, and is then `format: 2`, because an older release would drop them at the next save. A record with neither is still written as 1, so going back a release doesn't lock people out of their other creatures. `hostStore` keeps only name, base and steps today: it has to carry both through each change, replay and refusal, and the copy on sign-in sends them.

**In other apps** (needed for the same reason): an app that replays an altered library creature from its base and steps has to keep the author's line. Encounter Builder does this when a GM changes one it placed.

- **`/ref`'s `json` carries `lab_credits`,** the same list, with the author's own line in it. It sits beside `lab`, so the ContentRef wrapper stays closed (content-ref.md) and the display ignores it. `/replay` puts it in its `json` too, when it was sent `credits`.
- **Encounter Builder** puts `json.lab_credits` in `lab_record.credits` when it makes the record, and sends it to `/replay`.
- **With a whole creature in `base.json`, `/replay` refuses `credits`:** the lines are in its licence already. `hostStore` leaves them out then, so an app that uses it can put them in every record; one that calls `/replay` itself has to leave them out.

## 6. Hand-off to Encounter Builder

- **An altered creature** goes as a derived ContentRef: `{base, modifications: <applied steps>, json}`. The steps are Mods, as above. Steps that are off, waiting or failed aren't sent. The ContentRef wrapper is closed (content-ref.md), so there's no `level` field: the level is `json.stat_block.creature_type.level`, which the budget already reads.
  - **The GM's name for the creature** isn't a step. When it differs from the base's, `/ref` adds a last Mod, `{kind:"set", id:<creature id>, v:1, params:{target:"/name", value:<name>}}`. That way the Mods reproduce `json`, and the Mod tells lets-roll that the GM chose the name (below).
  - A creature with the base's name and no applied steps goes as the pristine ref `{game_id, version}`.
  - **No finished block** (a scratch creature before its road map applies, or a base no longer published): `/ref` answers 409 with the reason. 503 is kept for a pending replay (§2).
- **A scratch creature** goes as fully custom `{json}` (content-ref.md, "Fully custom blocks"). The Lab keeps the recipe, and the ref carries a `lab` link (`lab:{id}` inside json, which the display library ignores) so EB can offer "open in Lab".
- **EB** places either one with the existing picker and budgets with the block's level (§3).
- **What EB may layer on a Lab creature (h1hn.35, 2026-12-23).** EB draws a Lab creature from its `json` and never rebuilds it from the Mods. The json can't be split back into the Lab's block and EB's layers, so EB adds nothing that changes the numbers.
  - **Identity overrides are allowed:** nickname, pronouns, alignment and the initiative note (hzg8). They go in the usual `instance_overrides` element after the Lab's Mods, and EB overlays them at render time. `json` stays the Lab's block, so the Mods still reproduce it.
  - **Templates and stat tweaks are made in the Lab**, as Lab steps. EB hides its template picker and stat tweaks for a Lab row, and the row's `adjustment` (elite/weak) is refused, because the block's level already includes any template and adding it to the XP would count it twice.
  - **If EB needs stat layers later,** it appends them as Lab-shape Mods marked `"by":"eb"`, and gets `json` from a stateless Lab route that replays `{base, modifications}` (the Lab's own replay, so EB doesn't copy it). Don't add a wrapper field for a second snapshot: the wrapper is closed (content-ref.md).
- **lets-roll's push:**
  - **A Lab creature's name and max HP come from the ref's `json`** whenever it has one, whatever its Mods are (fav1, 2026-12-27). A Lab creature is a derived ref with at least one Mod in the spec shape (it has a `kind`), or a scratch creature, which is fully custom. The checks on `json` are the fully custom ones (content-ref.md, giow).
    - **Why not the data API:** `GET /creatures/{id}/resolved` swaps a template for its counterpart in the creature's edition, and applies default selections. The Lab applies the version and options the GM picked. A Legacy Vampire on an Ogre Warrior has 40 HP in the Lab, and `/resolved` gives the Monster Core Vampire's 30.
  - **Without `json`,** a ref whose Mods are all `template` with no `selections` falls back to `/resolved`. One with any other kind, or with `selections`, is refused, because `/resolved` can't rebuild it.
  - **An unrenamed creature keeps its templates' names in front:** "Vampire Ogre Warrior". `json.name` is only the base's name, so lets-roll puts each `template` Mod's `params.name` before it, in Mod order, as `/resolved` builds `display_name`. It does this whether or not the templates have `selections` or there are Mods of other kinds. When there's a `set` Mod on `/name`, `json.name` is used as it is.
  - Encounter Builder's own template refs (no `kind`) keep using `/resolved`.

## 7. Not in v1

Treasure Lab, hazards and vehicles; troops and mythic creatures; templates other than those the data API encodes (the picker says which are partial); in-play conditions and spells (Let's Roll).

Choices inside a template *are* in v1: the `template` step's `selections` go to `/templates/apply`, which accepts them today and silently uses defaults for any left unanswered. The screen offers them.

**A saved pick whose condition no longer holds still applies, and is marked** (`balnf`, decided 2026-12-29, live). Some choices have a printed limit, such as Air's fly Speed below 8th level, and a step added earlier in the list can take the creature past it.
- **Never drop it silently.** This is Devon's rule for the Labs: let people break the rules, and note it (2026-12-27).
- **The engines list it.** `patches.selections` has the choices whose condition holds, plus any answered one whose condition doesn't, with `unmet: true` and its `conditional`. An unanswered one that isn't met stays off the list and takes no default, as today.
- **The Lab shows it like any other choice**, says the printed limit isn't met, and lets the GM clear it. Once cleared, it's no longer offered.
- **A condition is judged where its template sits in the list.** Making the finished creature Weak afterwards doesn't undo a choice that was allowed when it was made.
- **The data keeps a condition where print puts it.** A limit on the whole choice stays on the choice, not copied onto each effect, or the pick would do nothing and not say why.

## Decisions for Devon

1. **Replay engine runtime.** Settled: Go with goja. Never Node (Devon, 2026-12-31).

Settled: the encounter budget uses the level on the block (Devon, 2026-12-22, §3).

Open and not blocking the alpha: the weights in the level formula.
