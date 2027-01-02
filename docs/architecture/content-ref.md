# ContentRef and `modifications[]` — cross-service contract

Status: **ACCEPTED** (2026-11-10, Devon). Owner: 521-architect. Agreed with
521-engine, encounter-builder-api, party-treasure-api, lets-roll. Supersedes the informal
shape in [encounter-treasure-cluster.md §4](encounter-treasure-cluster.md).

ContentRef is how every service in the encounter/treasure cluster holds "a
monster" or "an item". It is stored by encounter-builder-api, copied verbatim
to party-treasure-api on release, and resolved by clients against
pfsrd2-data-api (and later 521-engine). Because three services touch it, its
shape is a contract, not an app detail.

## Shape

```
ContentRef :=
  { entry_id, game_id, version }             # pristine dataset entry
| { base: ContentRef, modifications: [Mod],  # derived
    json: {...} }
| { json: {...} }                            # fully custom
  (+ price_cp, optional, on any variant)

Mod := { kind, id, params, v, engine_version? }
```

**Variants are exclusive.** `modifications` without `base` is invalid, and
so is `base` without `json`. Writers must not produce either. An API may reject them with a structural check on the wrapper. That is
optional, not required: today's APIs reject only an empty ref.

### The wrapper is closed

The wrapper fields are exactly `entry_id` (accepted from `quck.4`), `game_id`,
`version`, `base`, `modifications`, `json` and `price_cp`. Both encounter-builder-api and party-treasure-api decode
it into a typed Go struct, so **any new wrapper-level field is refused
with a 400, or dropped**. Adding one means a one-line change in both repos, landed before any
client sends it. New information goes inside `Mod` elements instead.

### `Mod` elements are open

Both APIs hold each element as `json.RawMessage` and never read it. The only
check is that a derived ref has a non-empty list. Unknown keys inside an
element survive every round trip.

| Field | Meaning |
|---|---|
| `kind` | Discriminator. Decides how `params` is read. |
| `id` | Unique per application (ULID). Two "+2 AC (GM)" overrides must not collide. |
| `params` | Kind-specific. Every game object it references carries a pinned version. |
| `v` | Schema version of this element's `params`. Not the same as `version` inside `params`, which is the pfsrd2 schema version of a referenced object. |
| `engine_version` | On kinds that 521-engine resolves: the engine semantics the snapshot was computed under, so a stored snapshot can be recomputed when stacking rules change. |

## Entry ids (`quck`, 2026-12-25)

`entry_id` is an entry's permanent id ([entry-ids.md](entry-ids.md)). A `game_id` can be shared by two entries, so it doesn't identify one alone.

- **The entry id goes beside every stored pfsrd2 `game_id`, under the same key with `entry_id` in place of `game_id`:** `template_entry_id`, `effect_entry_id`, `replacement_entry_id`. This covers `base`, legacy and `kind` elements of `modifications`, Monster Lab steps and lets-roll's `combat_mods`.
- **Writers write both.** A ref with only a `game_id` stays valid until aliases are removed (`quck.8`). Services also accept a ref with only an `entry_id`, because it names one entry, but a reader not yet updated (`quck.5`) can't open it.
- **Readers use the entry id first,** then the `game_id`.
- **Two refs name the same entry** if their entry ids match or, when either has none, their `game_id`s match. Don't compare whole refs as JSON: an old and a new copy of one ref differ only by the added ids.
- **`json` is never rewritten** to add ids.

## Truth, cache and replay

- **`modifications` is the source of truth; `json` is a cache.** `json` is the
  full resolution, GM overrides included. Otherwise overrides never reach a
  released item.
- **Release freezes `json`.** party-treasure-api stores what it was sent.
- **Replay is exact only if inputs are pinned.** A pristine ref or `base`
  carries `version` (the pfsrd2 schema version). Every object referenced from
  `params` (templates, runes, spells) carries its own version. An unpinned
  reference replays against whatever the data says today, which is a silent
  change after errata or a schema bump.
- **"Refresh to latest" is an explicit user action.** It rewrites the pins and
  `json`. Replay never does it implicitly.
- **Pinned versions are never pruned.** The data-api serves old schema
  versions through the reconciled `entry_versions` table
  ([data-pipeline.md](../pipeline/data-pipeline.md)), so pinned JSON must stay
  in S3. Do not publish a DB built with `--skip-reconcile`.

## Licences on a changed record (agreed 2027-01-01)

**State, 2027-01-02:** Monster Lab and pfsrd2-data-api have their parts in production. Encounter Builder's is encounter-builder-web #388, not merged (`4qayb`). No data is marked yet (PFSRD2-Parser-1j4ph), and none may be until Encounter Builder's part is live.

A published record carries `license`. Once the data is marked it can also carry:

- **`licensed_under`** (`"OGL"` or `"ORC"`) on a piece inside it. **A missing mark means "not stated",** never "same as the record".
- **`other_licenses`**, a list beside `license`, in the same shape: the other licence whole, with the credits of the books those pieces come from.

Putting a template or a rune on a record brings in a second record, with a licence of its own. pfsrd2-data-api and Monster Lab credit it since 2027-01-02. A creature or item saved before then carries only its base's licence.

**pfsrd2-data-api adds the credit,** in its apply routes: `/templates/apply`, `/templates/{monster}/apply/{template}`, and `/entries/{item}/apply/{effect}` (GET and POST). It's the one place that holds both records every time: Encounter Builder and Monster Lab both send templates, runes and materials there.

- **No app applies a template or rune without it** (checked in the code, 2027-01-01). Monster Lab runs its own copy of 521-engine, in the browser and in its service, for the other steps: equip, add, set, level. That copy has no template code.
- **Not 521-engine.** The service's Go code puts on materials and writes a rune's record; the engine gets at most a rune's effects (`qn7m4`), never its page or its licence. Crediting after the template engine has run also leaves both engines' answers, and their comparison (`qn7m4`), as they are.

**The rule,** one function, `credit(doc, from)`, run once per record applied:

1. Take each whole licence `from` has: its `license`, and each of its `other_licenses`.
2. If `doc` has a whole licence of that kind, add the credits it lacks, matched by name at each level. Look in `license`, then in whole licences nested in `license.sections` (Monster Lab's shape), then in `other_licenses`.
3. Otherwise add it whole to `other_licenses`. This includes a homemade `doc` with no licence: what was added is credited, and the record still says nothing about itself.

So `other_licenses` never holds a licence that the record already has elsewhere, or the same one twice. Applying it twice changes nothing, and a template under the same licence still gets its book credited.

**A record is credited when its rules or its words are copied,** not when only names, numbers and links are. This is our working rule (the PM, 2027-01-01), not legal advice. Which kinds are credited is decided in one place in the code, so it's easy to change. A rune counts because its effects are rules:

| Applied | Credited |
|---|---|
| Template, family, rune | its record: the one actually served, which can be the other edition's or another version than the caller named |
| Spell, on a creature or in a scroll or wand | no |
| Material | no: trait names, level, price and its own name |
| Deity picked in a template | no: names, links, and words such as its font. The text comes from the template |
| A template sent whole by the caller | the licence it carries, if any. Encounter Builder's stat tweaks and Monster Lab's printed options carry none |

Monster Lab credits a deity and a material too. That may stay: an extra credit does no harm.

- **Marks travel with the piece.** 521-engine copies a template's pieces whole, `licensed_under` included, and keeps top-level fields it doesn't know (521-Engine ran every published template and family, 5,273 applies, 2027-01-01; pfsrd2-data-api compared Go and JS over 4,420, and they agree). Nobody guesses a mark for a piece that has none, moved or not.
  - **The mark says where a piece came from, not who last changed it.** A template that changes a creature's own piece, or raises a resistance it already has, leaves that piece's mark alone. Two effects in the data replace an ability's whole `text` this way. The template's book is still credited, because the whole record is.
  - An ability among the offensive actions has its mark on the inner `ability`, not on the wrapper around it.
  - What the engine builds from plain names or its own tables has no mark: Recall Knowledge lines, traits given as a bare word, swapped spells, a picked deity's spells.
- **The patch document doesn't list credits.** It says what changed in the stat block, for highlighting. The returned record has them.
- **A credit is never silently missing.** If the applied record's own licence can't be read, that's a fault in our data, and the apply fails with a 500. A caller's record with a `license` we can't read keeps it untouched, and the credit goes into `other_licenses`, so what works today goes on working. Only an `other_licenses` that isn't a list is refused, with a 400.
- **Taking off or replacing a rune leaves its credit behind,** because the item doesn't say which rune a credit came from. Accepted: one too many, never one too few.

**What an app still does itself:** credit what it puts in without these routes. That's Monster Lab's equipped items, its `add` steps with a `from`, its creature-building rules and the owner's own line. Encounter Builder's gear on a stat block is only drawn, never stored, so it needs nothing.

**Monster Lab keeps one shape,** the second licence nested in `license.sections`. It folds `other_licenses` into that wherever it first reads a record: an entry, `base.json`, and each answer from these routes. Folding matches by name too, so its own crediting adds nothing twice, and the part for templates and runes can be deleted later.

- **No step may edit** `other_licenses`, or a piece's `licensed_under`: the mark says what the book says.
- **"What is under which licence"** ([monster-lab.md §5](monster-lab.md)) names a marked piece under its own licence. About unmarked pieces it says nothing: their record is listed by its licences, as today.
- **The browser** reads entries straight from the rules API, so it drops `other_licenses` itself when it copies an entry's rules.

**Encounter Builder** saves what the route returns, so new ones carry the credit. Its "Licences and credits" page reads `other_licenses` beside `license`, and goes on looking up each base, template and rune by id, which covers creatures saved earlier.

**Size:** the OGL's text adds about 7 KB to a mixed record, and up to 17 KB with the longest list of credits. The limits it meets first are Encounter Builder's 1 MiB for saving a room, roughly 16 such creatures in one room, and the 90 KB above which it doesn't open a homebrew creature in Monster Lab's editor (encounter-builder, 2027-01-01). Neither needs a change now.

**Order:**

1. Monster Lab folds, in production.
2. Encounter Builder's page reads `other_licenses`.
3. pfsrd2-data-api credits.
4. Only then may marked records reach pfsrd2-data's main.

## Fully custom blocks (`gql1.7`, agreed 2026-12-22)

A GM-written stat block is the `{ json }` variant. Its `json` is a pfsrd2-shaped document, so the display library and the budget read it the same way as catalog data.
- **`game-obj` and `type` as the catalog uses them:** `Monsters`/`creature`, `Hazards`/`hazard`, and `Afflictions` (or `Curses`, `Diseases`)/`affliction`.
- **`schema_version`** is the pfsrd2 schema the editor writes, so a later migration knows the shape. `edition` is set only when the GM picks one.
- **No `game-id`, no `entry-id`, no `aonid`,** and `sources: []`. game_id is a published citation, and a hand-made block has none.
- **No `custom` marker.** "Fully custom" is the wrapper having `json` with neither `game_id` nor `base`. A second flag could disagree with that.
- Fields the editor doesn't know survive every save.
- **Consumers:**
  - lets-roll imports a fully custom creature (`giow`, lets-roll #288), with `data_source` `custom`. Server-authoritative name and HP guard catalog entries. A custom block has no server source, so the GM's text is the source.
    - The name comes from `json.name`, and max HP from `json.stat_block.defense.hitpoints[0].hp`, an integer from 1 to 2^31−1.
    - lets-roll refuses the whole push if either is missing or invalid. So EB's push and the pull (getCombat) send complete custom creatures, leave out incomplete ones, and name the left-out ones to the GM (encounter-builder-api #93). EB's editor writes HP at that path.
  - Hazards and afflictions aren't pushed.
  - party-treasure receives treasure lines only, so it's unaffected.

## Ordering

Elements apply in array order, and the order is semantic. Numeric bonus
stacking does not depend on order (stacking rules are data per bonus type).
Order matters for list/set operations and last-wins strings.

## Security

(Devon, 2026-11-10.)

- **GM-authored kinds are declarative only:** target, value, bonus_type,
  simple ops. No string in a `Mod` is ever evaluated as code.
- **Rule logic is referenced, never embedded.** Vetted registry compute is
  compiled to ES modules at build time and referenced by a **content-hashed
  id**, the same convention as `game_id`. A changed body gets a new id, so a
  stored element cannot pick up new behaviour. Registry build output is
  append-only, and old hashes stay loadable.
- **Compiled compute must be pure:** no `Date`, `Math.random` or I/O, and the same output for the same inputs. Client and server must agree for replay to be exact.
- There is no runtime `eval` or `new Function` in the browser path, so the
  SPAs can run under a CSP without `unsafe-eval`. Client (browser) and server
  (goja) load the same built modules.

## What is not a ContentRef

**Play-time state is not a ContentRef.** HP, conditions and initiative belong
to live combat, which **lets-roll** owns (Devon, 2026-11-10). Encounter
Builder covers prep plus progress (status, defeated monsters, treasure, GM
notes), but not live combat state.
Conditions never enter `modifications`, so released snapshots never carry
stale temporary state.

lets-roll keeps a combatant's live state in its own `combat_mods jsonb` list,
on its row in the initiative queue (`initiative_queue_items`, `lrb7v`, decided
2026-12-29, shipped in lets-roll #356), so monsters, PCs and custom entries all have one. The
column of that name on `encounter_monsters` (lets-roll-jlm) has no writer and
is to be dropped. The list reuses the `Mod` element shape
(`{kind:"condition", id, v:1, params:{entry_id, game_id, version, name, value?, note?, gm_only?}}`, and later
`override`), so the engine resolves both lists the same way. It is never
copied into a ContentRef and never released. Templates applied at the table,
such as elite/weak, are ContentRef `template` Mods in lets-roll's
`content_ref` column, not live state. Initiative is a plain column in
lets-roll's turn order, not a Mod.

Who sees a condition (Devon, 2026-12-30): players and the viewer page see the
conditions on PCs and on monsters they can already see. The GM can keep one
back with `gm_only: true`, left out when false. What non-GMs receive is built
from a list of allowed fields (`id`, and `entry_id`, `game_id`, `version`,
`name` and `value` in `params`), so `note` and any later field stay private
until they are added to it. A `gm_only` condition is dropped whole, and a
hidden combatant sends none. A PC's conditions stay after combat until the GM
clears them; a monster's go with it.

## Validation

encounter-builder-api and party-treasure-api keep elements opaque. Validating
`kind`, `params` and pins is the resolver's job (pfsrd2-data-api today,
521-engine later). If an API ever needs to validate, it is scoped as API work
in that repo.

## Kinds

| `kind` | Status | Notes |
|---|---|---|
| `template` | **Shipped, pre-spec shape** | Legacy elements are `{template_game_id, template_name}`, with no `kind`, `id`, `v` or pin (`encounter-builder-web/src/monsterRef.js`). Writers move to `{kind:"template", id, params:{game_id, version, name?, selections?}, v:1}`. Readers (lets-roll `ResolvedCreature`, EB, the Lab) must read both forms before any writer emits the new one. |
| `item_effect` | **Shipped, pre-spec shape** | Legacy elements are `{effect_game_id, effect_name, grade, price_mode:'add'\|'set'}`, where a missing `price_mode` means `'add'` (`encounter-builder-web/src/itemRef.js`). Writers move to `{kind:"item_effect", id, params:{game_id, version, grade, price_cp, price_mode, choices?}, v:1}`. `choices`: see below. |
| `printed` | Agreed 2026-12-29, not built (`xilm`) | An item a book prints under its own name that isn't exactly the published one, or with a choice of its own. `{kind:"printed", id, params:{name, differs?, choices?}, v:1}`: see below. |
| GM override | Shipped another way (`hzg8`) | Per-creature tweaks are an `{instance_overrides}` element that Encounter Builder applies as the last template layer. Monster Lab's steps cover bigger changes. |
| Item construction (runes, spell in scroll) | Shipped, as `item_effect` | Owned by pfsrd2-data-api itemapply. |
| Engine game objects | Planned | 521-engine Phase 5. (Conditions are a Phase 4 consumer in lets-roll's `combat_mods`, not a ContentRef.) |

**What was chosen when a rune was made** (`fc82.28`, decided 2026-12-28; item apply built, `3lz7g`). Some runes print a choice: energy-resistant and energy-absorbing take a damage type, and bane takes a kind of creature. It goes in `params.choices`, a map from what's chosen to the answer:

```
choices: { damage_type: "fire" }
choices: { creature_trait: ["fungus", "plant"] }
```

- **The answer is the printed word, in lower case,** or a list of them where one choice covers several. Not a position in a list, as a template's `selections` are: these runes print their options as prose, so there's no list to count in.
- **The keys in use are listed here,** and each item has a fixed one: `damage_type` (energy-resistant, energy-absorbing, items of resistance, energy mutagen), `creature_trait` (bane), `additive` (fury cocktail). Item apply accepts any key, so add a new one to this list before writing it.
- **It's optional, and `v` stays 1.** A reader that doesn't know it keeps it. Without it, the choice is unanswered: the rune is still etched and priced, and whoever does the numbers says what's missing instead of guessing.
- **Item apply copies it onto the rune's entry in `stat_block.runes`,** as `choices`. So the finished item says which damage type it is, and a reader of `json` needs nothing else. Item apply checks its shape and size, not whether the book allows the answer.
- **An answer the book doesn't list is kept,** and a Lab marks it (labs.md §3). It never blocks.
- **Two copies of one rune with different answers are different runes.** Anything that compares or caches composed items includes `choices`.
- Legacy elements don't carry it. A writer that offers the choice writes the `item_effect` form.
- **A creature's gear line carries it too** (decided 2026-12-31; in the data and read by 521-engine), in the same shape: `choices` on an entry in the line's `runes`, or on the line itself or an attached piece when the item has its own choice ("ring of fire resistance": `{ damage_type: "fire" }`). The answer is the word the item's rules use, so "lightning-resistant" is `electricity`. With no choice printed or made, it's left out, and the line isn't `pending`.
- **An item's own choice goes in the `printed` element's `params.choices`,** since there's no rune to hold it. A line with `choices` and no `differs` still gets that element, without `differs`.

**Runes on handwraps of mighty blows** (`fc82.104`, decided 2027-01-01, not built). Print: "Treat the handwraps as melee weapons of the brawling group with light Bulk for these purposes. Property runes apply only when they would be applicable to the unarmed attack you're using." They're an equipment entry with no weapon mode, so item apply refuses every rune on them today.

- **Which items:** *handwraps of mighty blows* in both editions, and *amphisbaena handwraps* ("can have weapon runes etched onto them, similar to *handwraps of mighty blows*"), known by entry id. Named handwraps with runes of their own (*dragon handwraps*, *bloodknuckles*) aren't included yet.
- **They take weapon runes, never a precious material.** Print treats them as a weapon for runes and talismans only. So they aren't simply a `weapon` host, which would offer silver handwraps.
- **When a rune is etched, only these requirements count:** melee is met, and a rune for a named weapon (clan dagger) is refused. A damage type or a trait (thrown, monk) is never a reason to refuse, because it's a question about each attack.
- **The rune's entry in `stat_block.runes` carries `requires`,** copied whole from the rune's own record (`stat_block.rune.requires`), when it has any. It's written only on these items, and it means "check this on each attack". A weapon's runes were checked when they were etched, so they don't get it.
- **Every rune is its own `item_effect`, the fundamental ones too.** The printed versions are only "the most typical combinations of fundamental runes", and their prices and levels are exactly the runes' own: +1 striking is 35 + 65 = 100 gp, level 4. So a composed pair never names a version. To etch a rune onto a "+1 striking" pair, the host starts from the plain entry and writes +1 potency and striking first.
- **Potency and striking are read from `stat_block.runes`,** by `slot` and grade. Their effects change a weapon's mode, and there's none here. Item apply doesn't invent one: readers would show the handwraps as a weapon with a Strike.

**How the engine counts them.** For each unarmed Strike, a rune counts when every one of its `requires` fits that Strike: melee or ranged, its damage type, its traits. A requirement the engine can't read means the rune isn't counted, and `not_encoded` says so. Where only a versatile type fits, the rune is behind a switch for dealing that type. A Strike takes its property runes from one source: two sources never add up, and the one with the higher potency counts (our ruling; print doesn't say).

**Eldritch Nails** (Witch) etches nails "with the same cost and restrictions", for nails attacks only. It uses the same composed item, with the handwraps as `base`, saved as the feat's own answer instead of as an `equip`. So there's no gear line, and its runes reach only the nails Strike.

**An item that isn't quite the published one** (`printed`, decided 2026-12-29, not built). Creature gear data marks these with `differs`, a list of `stand_in`, `broken`, `shoddy`, `large` and `temporary` (PFSRD2-Parser-ow0r): a jambiya that works as a dagger, a broken shortsword. `base` is the nearest published item, and one `printed` element holds the book's name and the list.

- **It's an element, not only a key in `json`.** `json` is rebuilt whenever a rune is added or removed, so a marker kept only there is lost. It also gives a plain broken shortsword, which has no runes, the element a derived ref must have.
- **Its `id` is always `"printed"`,** not a new ULID. There is at most one, so it's still unique in the list, and encounter-builder-api compares whole refs to tell whether a creature's gear is new: a fresh id would add a second treasure line.
- **There is at most one, and it comes first.** Runes and materials follow as `item_effect`. A composer keeps it when the last rune is removed, and never sends it to item apply.
- **`json` is the whole resolved item with `params.name` as its `name`,** never a bare name: readers use `json` as the item itself. A name the GM types later replaces it in `json`; `params.name` stays as printed.
- **Price.** With no `differs`, or only `stand_in` or `temporary`, `price_cp` is worked out as usual. With `broken`, `shoddy`, `large` or a value the writer doesn't know, the writer leaves out `price_cp` and also takes the price out of `json` (`stat_block.price`, and each variant's `price`), every time it writes `json`. Otherwise Party Treasure falls back to the price in `json` and sells a broken shortsword at full price. The line then counts as unpriced and the GM decides. `base` still leads to the published price.
- **Comparing two items** includes `differs`, as a set, and `choices`. The element's name doesn't count.

**Reading legacy elements.** An element without `kind` is classified by its
keys: `template_game_id` means a legacy `template`, and `effect_game_id`
means a legacy `item_effect`. Anything else is an error.

**`MonsterEntry.adjustment`** (`none|elite|weak`) is a field on
encounter-builder's monster line, outside the ContentRef. Readers honour it
only on pristine refs, and a derived ref's template Mods take precedence (as
`encounter-builder-web/src/budget.js` already does). It stays a supported API
input, because writing a template Mod otherwise means calling
`/templates/apply` yourself. EB's push to lets-roll turns it into a `template`
Mod on the ref (the Elite or Weak template's game_id, legacy shape until
lets-roll reads the spec form), and lets-roll resolves name and HP from that,
so no `json` is needed. The web may still upgrade it to a template Mod when a
GM opens the row, for the stat block (syys, 2026-12-23).

## Open

- Template stacking (`4zx0`) waits for 521-engine Phase 5 (templates as
  engine game objects). pfsrd2-data-api's Go engine (`internal/template/engine.go`)
  was the regression oracle (Devon, 2026-11-10). It's being retired (Devon,
  2026-12-31, `qn7m4`), and stays the oracle until 521-engine has the checks
  that replace it: recorded results, and the comparison with printed
  creatures. Deleting it comes last.
- Migrating stored legacy template elements: read-compatible forever, or a
  one-time rewrite.
