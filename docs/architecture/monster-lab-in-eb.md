# Monster Lab as Encounter Builder's monster editor (`6rxs`)

Status: **ACCEPTED** (2026-12-28). Devon decided the open question: a change made during a run goes to the module (§5). Work starts after the 2026-12-28 game.

Devon (2026-12-28): "another thing we don't have is a way to do things like add templates and such. I'm thinking we should also just have monsterlab be the interface for encounter builder even for published monsters." And: "elite/weak at very least, but like, if we can apply a template, why not any template".

## 1. What's already there

Read from the code on `main`, not tried in production. The editor went into Encounter Builder's production web app with `94yz` (2026-12-25).

- **A published monster's row in a module opens Monster Lab's editor:** open the stat block, then *Edit creature*. It has Elite, Weak and a search over the other templates, and every other Lab edit.
- **It saves back to the row.** The row keeps `lab_record` (the steps, so it reopens) and `ref` (what every reader uses).
- **The encounter's XP uses the new level,** and Let's Roll shows the changed stat block, name and HP, because the push and the pull both send `ref` with its `json`.
- **The picker offers about 105 templates per edition** (104 remastered, 107 legacy, live on 2026-12-28): every monster template, and the monster families that change a creature. The data has 695 records, 55 templates and 640 families. Most families have no change to apply, so they aren't offered. That's right, and "any template" means these. Families whose optional abilities are only prose are `55ei` and `rrtv`.

So this is mostly a matter of finding it, plus the cases below.

## 2. What's missing

| | Case | Today | Plan |
|---|---|---|---|
| A | Finding it | behind two clicks, and nothing says "template" | §3 |
| B | A monster the GM wrote, or one made from scratch in the Lab | no editor and no templates | §4 |
| C | In a run | the stat block is read-only | §5 |
| D | A monster on a random table | the older picker, same templates, but no choices inside a template | §5a |

## 3. Finding it (A)

- **The closed creature card gets one visible button** that opens the editor with its template search already open. Elite and Weak are listed first there, so they need no buttons of their own. *Edit creature* stays on the open stat block. 521-Design's spec (`6rxs.1`) has the screens for this section and the next two; the button says *Add a template*.
- **`<Lab>` gets one optional prop,** `start="template"`, read once when it opens (labs.md §4).
- **The card shows what's applied,** as it does now: the templates in front of the name, and the new level.
- **`adjustment` (elite/weak) is only for reading old rows.** Nothing new writes it. The API keeps accepting it.

## 4. Homebrew (B)

A homebrew monster is a fully custom ref, `{json}` (content-ref.md). It has no catalog entry, so the Lab has no base to start from.

- **`base` in the Lab's record may be `{json}`:** a whole creature to start from, in place of a catalog ref. `POST /api/ml/replay` takes the same. Steps apply on top, as on a published one.
- **`ref` stays `{json}`, now the finished creature.** Don't write `{base: {json}, modifications, json}`: that stores the creature twice, and Let's Roll expects a base to have an id. Let's Roll needs no change.
- **The original is kept in `lab_record.base.json`,** so switching a template off gives it back. Taking every change off gives back exactly what the GM entered, without the `edition` or `schema_version` that Encounter Builder filled in.
- **Size limits** (measured 2026-12-29 on the 4,789 published monsters and NPCs: median 34 KB, 99th percentile 109 KB, largest 150 KB). The 96 KB cap on `lab_record` stays, so a row over 90 KB says it's too big instead of offering the editor. The creature is held twice once it's changed, so the 1 MiB cap on a save is reached at about 15 changed creatures of median size, or about 5 just under 90 KB. A change that goes over it is refused with a message, and the row goes back to its last saved version. If a GM hits this for real, raise the request cap first: 1.3 MB of these is about 207 KB gzipped, and the DynamoDB limit is 400 KB.
- **The finished name includes the templates** ("Elite Marsh Hag"), written by replay into `json.name`, because a custom ref has no `modifications` for a reader to build the name from. If the record's `name` equals `base.json.name`, the GM hasn't renamed it and the templates go in front, in Encounter Builder's order (Elite or Weak first). Any other name is used as it is.
- **What replay needs in `{json}`** (agreed with monster-lab and 521-Design, 2026-12-28): a name, `edition`, `schema_version`, and 13 numbers: level, AC, HP, Perception, the three saves and the six attribute modifiers. Zero and negatives are fine. Less is a 400 that says what's missing. Every published creature has all 13, and with fewer, Elite would have nothing to raise. An older `schema_version` is accepted, a newer one than the Lab knows isn't. When the creature has no `edition`, Encounter Builder fills it in: legacy if the block has an alignment, else the module's, else remastered.
- **It needs a whole stat block.** Until then a row keeps today's simple fields, has no template button, and says what's missing.
- **"Whole" means those 13 numbers, in both places.** Monster Lab has one check that names what's missing, and both the route and Encounter Builder use it, so a row that offers the editor never gets a 400 for a missing part. Encounter Builder fills in `edition` and `schema_version`, so the GM is never told those are missing.
- **The simple fields hide while the editor is open, and go away after the first Lab change.** Otherwise a typed change would drop the record, and the templates could no longer be taken off. When the record has no steps left, Encounter Builder stores no `lab_record` and the fields come back. A step that's only switched off still counts as one, because dropping the record would lose it.
- **Later: a row with only a name and a level can start in the Lab** (`6rxs.6`), as a creature built from scratch: `base` null, and a road map at that level as the first step. Until then the GM pastes a whole block, or builds the creature in Monster Lab and picks it.
- **A creature from a Lab library:** one built from scratch works the same, with the row's copy as the base. One altered from a published monster keeps its catalog base and opens as it does today. Either way, changes stay in the encounter, and the library copy isn't touched.
- **Safety:** the replay route needs no sign-in and will now take a creature from anyone. Keep its size and rate limits, check the shape of `json` before replaying, fetch nothing that it names, store nothing, and keep it out of replay's memory cache.
- **Licence:** replay keeps a licence the creature already carries and adds the published content the steps bring. Both count for `mixed`. A creature with no licence gets only what the steps bring.

## 5. In a run (C)

A run holds play state, and the module holds the monsters (modules-and-parties.md). So a run only shows a creature.

**Decided (Devon, 2026-12-28): the change goes to the module, so every run gets it, and the screen says so.** The same button on a run's row opens the editor on the **module's** row, if the GM owns the module, and says that it changes the module, before anything is pressed and again in the editor. *Edit creature* on the open stat block follows the same rule. Let's Roll gets the change the next time the encounter is pushed or pulled, which *Add to combat* does. A monster that's already hurt keeps the damage it has taken, and its HP maximum moves. It needs no new storage.

**Not chosen:** a change for this run only. The run would store its own `{ref, lab_record}` for a content row, and every reader of a run would have to prefer it: the card, XP, equipment, the push, the pull and the release. It's right for a GM who runs one module for two groups. It could be added later without undoing this.

A released encounter stays read-only either way.

A creature rolled from a random table stays read-only in a run too: the button finds the module's row by its id, and a table's rows have none. Change it on the table, in the module (§5a).

## 5a. On a random table (D)

**Decided (521-Architect, 2026-12-31, `i8je`): a table's creature keeps `lab_record`, and opens in the same editor as any other row.** The older picker and its stat tweaks go away. Only what reads old rows stays. Homebrew follows §4.

- **The API checks a table row's record as it does a creature row's:** an object, at most 96 KB. The error names the table row.
- **A stale record is found by content,** because a table's rows have no ids. A record that a save left alone is dropped when no old row of the same table had that record with that creature. A change to only the pronouns, alignment or initiative note keeps it.
- **A rolled copy keeps the record.** Row names are built from it ("Elite Goblin Warrior"), in the pull and on the web. The copies are made on read and never stored.
- **A late change finds its row by a key that only the web has.** Encounter Builder gives each table row one when the encounter loads or the row is added, and never saves it. After a reload the row is found by its content, and must still hold the same creature. If the row is gone, the change is dropped and the GM is told.
- **Size:** as in §4. The 1 MiB cap on a save counts table creatures too.

## 6. Who owns what

- **Encounter Builder owns the row.** It stores `lab_record` and `ref`, always written together.
- **Monster Lab owns the editor, the steps and the replay.** Its library isn't involved: customising one goblin puts nothing in anyone's library (labs.md §4).
- **The data API owns what a template does.** It needs no change.
- **Let's Roll shows what `ref` says,** and needs no change.

## 7. Work and order

1. **521-Design:** the screens. Done 2026-12-28 (`6rxs.1`); each PR still goes past 521-Design.
2. **monster-lab:** the `start` prop, then `{json}` as a base, in the editor and in `/api/ml/replay`, with the finished name.
3. **encounter-builder:** the button (after the `start` prop), the run's button, then homebrew rows. The API's checks on `lab_record` don't change.
   Then random tables (D, `i8je`): the API first, which keeps the record on a table's creatures, then the web.
4. **Together on staging,** for a published monster, a homebrew one and one in a run: add Elite and one template that asks for a choice, reload, check the XP, add it to combat in Let's Roll, and check the name, HP and stat block there. Then take the template off and check that the original is back.

For D, do the same with a creature on a table, and roll it in a run before adding it to combat.

A and C don't wait for B.
