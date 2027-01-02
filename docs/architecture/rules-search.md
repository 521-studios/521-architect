# One rules search for every app

Status: **contract settled, 2026-12-31** (bd_521Studios-rkqgy). In production: the API, the shared component, the rules reference's
search page and Monster Lab's creature search. Encounter Builder, Let's Roll and
Party Treasure haven't moved to it yet.

Every app searches rules with the same code. The API pairs a legacy entry with its remaster and returns the pair as one
result. The shared component in pfsrd2-display shows it. The app fixes which types it wants, which edition leads, which
filters show, and what a pick does.

## 1. The rules

1. **One result per pair.** Either name finds it: "magic missile" finds Force Barrage.
2. **The edition never filters.** It only decides which half is on top. An entry in one edition always shows, labelled.
   So changing it changes no total, no page and no order, and needs no new request.
3. **Pairs come from links in the data, never from matching names.** Two entries can share a name and be different rules
   (Troop Defenses). A missing pair is fixed in the data.
4. **A total counts results, not entries.**

## 2. API: `GET /search?pairs=true`

Without `pairs`, `/search` stays as it is (but for the limit on `q`, section 2), both editions as separate rows. Let's Roll's condition picker needs
that. `/search/suggest/unified` also stays until no app calls it.

| Parameter | |
|---|---|
| `pairs=true` | One result per pair, as below |
| `counts=<types>` | Adds a count for one button. Repeat it for each button: `counts=monsters,npcs&counts=feats`. Works only with `pairs` |
| `level_min`, `level_max` | New on `/search`, both inclusive, same meaning as on suggest. `level=1-5` can't express a range that starts at -1 |
| `limit` | At most 100 with `pairs` |
| `edition`, `applicable_to` | 400 with `pairs`: they contradict rule 2 |
| All others | As today |

```json
{ "total": 34,
  "counts": { "spells,rituals": 3, "feats": 2 },
  "results": [
    { "entry_id": "…", "name": "Force Barrage", "edition": "remastered", "type": "spells", "…": "…",
      "alternates": [ { "entry_id": "…", "name": "Magic Missile", "edition": "legacy", "…": "…" } ] } ] }
```

- **A result** is a remastered entry with its legacy counterparts in `alternates`, or an entry with no counterpart.
  Each alternate is a full row, with the same fields as the result (source, schema version, `attrs`), not the short form
  `/search` gives today.
- **A link counts in both directions**, whichever half carries it. A link between two entries of the *same* edition isn't
  a pair: each is its own result.
- **Several counterparts.** 45 remastered entries replace two or more legacy ones: all are in `alternates`. Order: the
  ones that matched the query, then the one with the same name, then by name. 11 legacy entries became two or more
  remastered ones: each of those is a result, and the legacy entry is under each.
- **Type comes first.** With `type` set, pairs are made only among entries of those types, so a type that was filtered
  out never appears, not even as an alternate. With `type=spells`, "wish" gives Manifestation, not the ritual.
- **The query and the filters** may be met by different halves. All the filters must be met by the same half. When
  filters are set, a half that doesn't meet them has `"fits": false`; otherwise `fits` is
  left out. (87 pairs have different levels.)
- **Order:** the exact name; then names that start with the query; then names with a word that starts with it; then
  names that contain every word (3 letters or more match anywhere in a name, shorter ones must start a word); then
  matches in the text. Take the best half's place. Within each, by relevance, then
  name, then id. An item's variant names count as names and set `matched_variant` on the half that has them. `sort=price`
  uses the result's own price.
- **`counts`** has one number per group of types asked for, under the group as it was sent: the total you would get with
  only those types and the same query and filters. It ignores `type`, so the buttons that aren't pressed have numbers
  too. A pair inside a group counts once (Orc Brute is a monster, its remaster an NPC). Never add groups up: a pair can
  cross two of them. A type can be in one group only, otherwise it's a 400.
- **No query and no filter** lists everything by name.
- **400** for `counts` without `pairs`, a `limit` over 100 with `pairs`, or a level bound that isn't a whole number.
  `level` and the bounds together both apply. `total` is right on every page, also past the end. `pairs` on an index
  without entry ids is a 503.
- **400 for a `q` over 200 characters**, on every search route, with or without `pairs`. It counts characters, not words,
  because the index and the handler split words differently. The longest name has 83. Search boxes should set
  `maxlength="200"`.

Tried on an index of data `9c6c4249`: most queries take under 20 ms, and the widest ("a", or everything) about 140 ms,
and the same again for `counts`. Counts equal the totals of the same types alone, and pages don't overlap. The method: find the matching rows
once, map each to its result through `alternates`, then rank. Joining `alternates` with an OR takes minutes.

## 3. The shared component (pfsrd2-display)

Two parts, so that a page with cards and a dropdown share the hard part:

- **The state**, exported as a hook: the wait after typing, dropping late answers, the filters, the next page, and the
  edition. It returns the results in the order to show them, the total, the counts, and whether it is loading or failed.
- **The dropdown** on top of it, today's `TypeAhead`. `CreatureSearch` and `ItemSearch` become presets, or go.

| The app gives | |
|---|---|
| `search(query, filters, { limit, offset, counts })` | Returns `{ results, total, counts? }`. A plain array still works, as one page. The app owns the URL and the types |
| `edition` | Which edition leads |
| `onEditionChange` | With it, the toggle shows. With `edition` alone, rows are led by that edition and there is no toggle. With neither, rows stay as the API sent them |
| which counts to ask for | One group of types per button |
| which filters show | Type buttons, level, traits, and an app's own, such as tradition or item category. Everything else is fixed by the app and not shown |
| `onSelect(row)` | The half that was pressed, carrying the others. What happens next is the app's business |

- **`leadWith(row, edition)`** is exported and pure. It puts the first half of that edition on top and the rest under it.
  It takes `alternates` (this route) and `alternate` (suggest). `matched_variant` and `fits` stay with their half.
- **A half with `fits: false` doesn't lead** if another half fits, whatever the toggle says.
- A row's key is the id of the result as the API sent it, not of the half on top: one legacy entry can lead two results.

## 4. What each app sets

| App | Types | Edition that leads | A pick |
|---|---|---|---|
| Rules reference | all | remastered, with a toggle | opens the entry |
| Monster Lab, find a creature | monsters, npcs | remastered, with a toggle | starts from it |
| Monster Lab, add a spell, item, trait, ability or rune | that type | **the creature's own**, the other still selectable | adds the half that was pressed |
| Encounter Builder | creatures, hazards, items | the module's own | adds it |
| Let's Roll | monsters | later, its own PR | |
| Party Treasure | items | later, its own PR | |

An app changes only when it passes the new props or asks for `pairs`. Creatures made in Monster Lab aren't in this
route: they stay a separate search and never mix with published rules.

## 5. Order of work

1. pfsrd2-display: the toggle, on today's suggest route (bd_521Studios-nj4bp).
2. pfsrd2-automation #64: the index follows links for every type. It adds 569 pairs.
3. pfsrd2-data-api: `pairs`, `counts`, `level_min`, `level_max`.
4. pfsrd2-display: the hook and paging. Then the rules reference and Monster Lab.
5. The other apps, one PR each.

Until 3 is live, Monster Lab's "add a spell" can use the suggest route: it pairs too, up to 15 rows. Conditions (41),
monster abilities (35), vehicles (17) and 8 others share a name across editions with no link in the data, so they show
as two results until pfsrd2-data has the links.
