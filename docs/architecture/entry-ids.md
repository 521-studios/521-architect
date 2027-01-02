# Entry ids: a stable UUID for every pfsrd2 entry (`quck`)

Status: **ACCEPTED** (Devon, 2026-12-18, #51). Owner: 521-architect. Devon confirmed it on 2026-12-25 as the fix for every shared game_id (`PFSRD2-Parser-0fa0`, `quck`, `q1s4`). No game_id changes for the colliding pairs. Step 1 is `PFSRD2-Parser-vm96`, and it now goes before `PFSRD2-Parser-9ouk` (2026-12-25, see §9). Devon set the timing on 2026-12-25: the API and the index (`quck.2`, `quck.3`) start once the id map is merged (vm96 step 2), both with pfsrd2-data-api. Both are in production, and Devon started `quck.4`–`.6` the same day; those are done in production too (checked 2026-12-31). Still to do: step 6a (`PFSRD2-Parser-9ouk`), 7 (`quck.7`) and 8 (`quck.8`), all deferred.
Devon (2026-12-18): move every pfsrd2 entry to a stable UUID as its primary id, and keep the old content-addressed game_id resolving as an alias for now.

## Why

Today `game_id` = md5(`"{source}: {page}: {name}"`) is the primary key everywhere: the parser output, the SQLite index, the API, and the refs that other apps store. The citation has no type in it, so two different things printed on one page under one name get one id. Measured on pfsrd2-data main 56be930 (2026-12-25; the first count, on 2026-12-18, found 19 cross-type collisions):

- 25,311 distinct game_ids. 467 appear in more than one file.
  - 437 are byte-identical reprints of the same type, which is correct: one thing, one id.
  - 1 is the same type with slightly different copies (`undead_master_dedication`, bb9308e5).
  - 29 are **cross-type collisions** with different content:

    | Pair | Count | Entries |
    |---|---|---|
    | feat + spell | 14 | such as a feat and the focus spell it grants |
    | ancestry + language | 8 | Kashrishi, Shoony, Surki, Tanuki, Tripkee, Vishkanya, Wayang, Yaksha |
    | equipment + weapon | 4 | Griffon Cane, Probing Cane, Wheel Blades, Wheel Spikes (all Grand Bazaar; each looks like one item with two AoN records) |
    | creature + spell | 2 | Unseen Servant, Phantasmal Minion |
    | creature + language | 1 | Elder Thing |
- The count grows as new types are parsed, so nothing below may depend on a fixed list.
- The index is `UNIQUE(game_id)` and keeps the type whose directory sorts last. So one record of each pair can't be fetched, searched or listed: the feats, ancestries, equipment records, the two creatures that share an id with a spell, and the Elder Thing language.
- `entry_versions` mixes the types under one id. A schema-1.3 fetch of Unseen Servant (lets-roll's pin) returns monster JSON for a row typed spell.

The game_id was built for cross-source reconciliation: any parser of the same book produces the same hash. That job stays. It stops being the identity.

## Decisions

### 1. The id

- **`entry_id`: a random UUID (v4), minted once and never derived.** It never changes when a name, page, AoN id, schema version or source changes. In the data documents the field is `entry-id`, matching `game-id`. In the index, API and refs it's `entry_id`.
- **The natural key** that finds an entry's id is `(type, game_id)`. `type` is the top-level directory (`monsters`, `npcs`, `curses`).
- **`blog_images` and `license` get no entry_id.** They have no game_id, and the indexer's fallback key for them is the file path, which isn't stable. The API doesn't serve blog images. The one licence record leaves the index too (`UNSERVED_TYPES`), so every indexed entry has an entry_id. If blog images are ever served (`ntq8`), they need a stable key first.
- Identical reprints of the same type share one key, so they share one entry_id. That's correct.

### 2. Where ids are minted and kept: a committed id map in pfsrd2-data

- **`pfsrd2-data/entry_ids.json`** sits next to `game_id_aliases.json`. It's a JSON list sorted by `entry-id` so diffs stay small. Each row is `{entry-id, type, game-id, name, book}`, plus `retired: true` or `merged_into: <entry-id>` where they apply.
- **Minting is one step over the finished pfsrd2-data tree** (`PFSRD2-Parser-vm96`, script `pf2_entry_ids`), run when a data set is ready to publish. Parsers and the source layers (`pfsrd2-data-aon`, `pfsrd2-data-corpus`) never hold an entry id. So there's one map for all layers, and the same entry from two sources gets one id.
  - `--mint` adds rows and stamps the documents. `--stamp` only looks ids up, and does nothing where there's no map. `--check` writes nothing, and runs on every data PR before it merges.
  - Throwaway and partial runs can't mint. A record with no row is written without an id and listed, and `--check` fails until someone mints it.
- **The pfsrd2 lane owns the map** (pm-masterwork-tools). For each document, the step looks up `(type, game-id)`. If found, it writes that `entry-id` into the document. If not, `--mint` makes a UUID and adds a row. The map wins over any id already in a document.
- **A re-parse keeps ids** because the lookup is by natural key, not by file.
- **A citation change keeps the id.** When an entry's game_id moves (the existing `game_id_aliases.json` reasons: `aon_id_changed`, `reprint_override`, `aon_typo`), the row takes the new `game-id` and keeps its `entry-id`. The old game_id is then an alias (§4). The move is read from `game_id_aliases.json`, so a changed id with no alias row stops the mint and isn't mistaken for a new entry.
- **Rows are never deleted.** An entry that disappears from the data is marked `retired`, so its id is never reused and a stored ref to it gets a clear "gone" (410, §4), not some other entry.
- **A `merged_into` row may point to a retired row**, when two entries became one and that one later disappeared. Its id then answers "gone" too. A merged row never points to another merged row, so following the pointer once is always enough.
- **Schema versions.** Only `main` documents carry `entry-id`. Adding the field is additive, so there's no schema bump. The `schema1.x` branches are frozen and are not rewritten. The indexer gives their files ids by looking up `(type, game-id)` in main's map (§5). One entity therefore has one entry_id across every schema version.
- **The map comes before `PFSRD2-Parser-9ouk`**, which corrects 1,728 game_ids (§9). To the map that's a citation change like any other: 1,728 rows move, and no entry_id changes. The frozen `schema1.x` files keep the old ids, so the indexer's map join for them (§5) also looks up through the aliases.
- **Devon reviews it** like any pfsrd2-data change. The backfill is 25,340 rows, then `entry-id` added to every main document, checked by a script that strips the ids and compares each file with main byte for byte.

**Why not mint in the indexer:** the ids would then live in a rebuilt SQLite file, and a rebuild from scratch could change them. **Why not keep the map in the parser repo:** the data repo is where the documents and the existing alias list already live, and it's what Devon reviews.

### 3. How the colliding pairs split

- **25 of the 29 pairs are different things** (feat + spell, ancestry + language, creature + spell, creature + language). Their natural keys differ by type, so they get two entry_ids and both become reachable. No game_id formula change is needed. The `(Feat)`/`(Creature)` qualifier on `pre_id` proposed in quck's notes is dropped: it would change citation hashes, and those hashes stop mattering for identity.
- **The 4 equipment + weapon pairs** also get two entry_ids at first, so both become reachable. Whether each is one item is a data-lane decision, for a later phase. If the lane merges them, the dropped row gets `merged_into` the kept one, and its id resolves as an alias (§4), as `reprint_override` does today.
- **undead_master_dedication** is one key, so it gets one id. Which copy is canonical is already the indexer's `pick_canonical` rule; nothing changes.
- **Links inside documents.** Traits, abilities, spells, monster families and `equivalent_link`s embed the target's `game-id` today. The mint step adds the target's `entry-id` beside it, looked up by the target's type and game-id. Readers follow `entry-id`. The map is complete before any link is written, so a link to a new entry resolves. The gear fields from `PFSRD2-Parser-ow0r` (`game_id` on a gear entry, and on its runes, ammunition, spell and material) are links too. They take their type from the entry's AoN link or from their role, and whichever of ow0r and vm96 ships second covers them.

### 4. Aliases: index, API, and deprecation

- **Index table `entry_aliases(alias TEXT, type TEXT, entry_id TEXT, kind TEXT, PRIMARY KEY(alias, type, entry_id))`.** `type` is the type the entry had under that id, which is what the frozen-branch join and `?type=` need. `kind` is one of:
  - `game_id`: every current game_id, pointing at its entry (or entries)
  - `moved`: each old id from `game_id_aliases.json`
  - `merged`: each `merged_into` row, pointing at the row it names, even if that row is retired
  - `retired`: each retired row's entry_id and last game_id, pointing at its own entry_id, which has no row in `entries`
- **Rows in `game_id_aliases.json` gain `type`** (the target's) and `old_type` (only when the entry moved between types). With them, a row names one entry even when its new game_id is shared.
  - The checks for duplicates, chains and shadowing a live id work on `(type, id)`, not on the id alone.
  - An entry that changes type but keeps its citation keeps its game_id. Its row has `alias` equal to `game-id` and a different `old_type`, which must be allowed, or the entry would get a second entry_id.
  - `hash_input_fixed` joins the indexer's allowed reasons, for 9ouk.
- **A colliding game_id has several alias rows**, one per entry. That's the point: the old id stops silently picking one.
- **The API accepts either id on every route that takes one** (`/entries/{id}`, `/full`, `/eligible`, `/apply`, `/templates/.../apply/...`, `/creatures/{id}/resolved`). A UUID is looked up directly, then in `entry_aliases` if it has no entry (merged and retired ids). Any other id (a 32-hex game_id, or an old fallback such as `Monsters:2477`) goes through `entry_aliases`:
  - One match: the entry is served as usual, plus `Deprecation: true` and `Link: </api/pfsrd2/entries/{entry_id}>; rel="canonical"`.
  - Several matches (the 29 collisions): an optional `?type=` picks one. Without it:
    - **Until every app has backfilled (step 6), the API serves the record it serves today**, the type that sorts last by name. Apps look entries up by game_id without a type, so a 409 any earlier would break saved spells and items that work now.
    - **After step 6 it returns 409** with the candidates `[{entry_id, type, name}]`.
  - A match whose entry_id has no row in `entries`: 410, the entry is gone. If the same id also matches a live entry, the live one is served.
  - No match: 404.
- **Every response carries both `entry_id` and `game_id`.** Search results and listings do too.
- **`POST /api/pfsrd2/resolve`** takes `{refs: [{game_id, type?}]}` and returns `[{game_id, type?, entry_id | candidates | null}]`. The consumers' backfills use it (§7). It's limited to 500 refs per call.
- **Deprecation.** The API logs alias lookups as a metric, by caller where it can tell. Alias lookups are removed only after every consumer has backfilled (§7) and the metric has stayed at zero for 30 days. Removal is Devon's call, and it's a separate step. Until then, aliases cost one indexed table.

### 5. Index, S3 paths and entry_versions

- **`entries`**: a new `entry_id TEXT UNIQUE NOT NULL`. `game_id` loses `UNIQUE` and keeps a plain index, so one game_id can have several rows. `pick_canonical` groups by `entry_id`, not by game_id.
- **`entry_versions`** becomes `UNIQUE(entry_id, schema_version)`, with `entry_id REFERENCES entries(entry_id)`.
  - The S3 reconciliation scan derives each key's entry_id from its path type and the file's game-id, through main's map. That's how frozen schema branches get ids without being rewritten.
  - Unseen Servant's spell and monster versions then land under two entry_ids, which fixes the mixed-type 1.3 fetch.
- **`alternates`** and **`equivalents`** are keyed by entry_id.
- **S3 paths are unchanged:** `json/{type}/{schema_version}/{book}/{file}.json` has no id in it. Nothing moves in the bucket.
- **The collision guard** (521-dice, held on `indexer/cross-type-collision-warn`) stays useful until step 3 of the rollout. After that it becomes a check that no natural key maps to two entry_ids.

### 6. Cross-source reconciliation

- **`game_id` stays in every document, every index row and every API response** as the citation hash: a secondary key, not unique.
- **Reconciling** a non-AoN source (corpus-sourced creatures, poisons and hazards: pfsrd2-7ar, -lhw, -2cm) matches on `(type, game_id)`.
  - A match is the same entity: the new source's document reuses that entry_id, and the two documents are reconciled as versions or sources of one entry.
  - No match means a new entry with a new entry_id.
- **Until 9ouk ships, five types can't be matched by game_id:** conditions, traits, skills, monster families and monster templates. Match those on type, source, page and name.
- **The hash formula doesn't change.** Changing it would break the property it exists for. Type disambiguates collisions, and it's already in the natural key.

### 7. Stored refs in lets-roll, EB and party-treasure

- **ContentRef gains a wrapper field `entry_id`:** `{entry_id, game_id, version}` for a dataset entry, and the same inside `base`. `game_id` stays during the deprecation, so an old reader still works.
- **The wrapper is closed** ([content-ref.md](content-ref.md)): EB and PT drop unknown wrapper fields. So encounter-builder-api and party-treasure-api each add the field first, and no client sends it until both have landed.
- **Writers** (EB-web's pickers, agents through `/api/app`, lets-roll's EB pull) write both ids. **Readers** resolve by `entry_id`, and fall back to `game_id` while it exists.
- **Backfill, once per app** (the EB and PT DynamoDB items, and lets-roll's `encounter_monsters.content_ref` plus any other pfsrd2 game_id it stores; lets-roll inventories those). Each app runs a script that:
  1. collects its distinct `game_id`s, with a type hint from the ref's role: a monster row means creature types, and a treasure line means item types;
  2. resolves them through `POST /resolve`;
  3. writes `entry_id` into each ref.
  - A ref that resolves to several candidates and has no usable hint is listed for the GM, not guessed. Only refs to a colliding id can hit that case.
  - The 4 equipment + weapon pairs would always hit it, since both are item types. For those, take the weapon: it's the record the API has always served for that id.
- **pfsrd2-display and 521-engine** build links and lookups from the `entry_id` in API responses.
- **Ids inside `modifications` and Monster Lab steps** follow the same rule, with the key names in [content-ref.md](content-ref.md) ("Entry ids").
- **Order between the backfills:** Encounter Builder first, then party-treasure and lets-roll, because both receive its refs. Monster Lab's is independent.
- **Fidelity keys and the corpus** keep citing book, page and name. Scoring matches on the citation and the game_id, which is what they're for.

### 8. CLAUDE.md game_id section

Once the API serves entry_ids (rollout step 3), pm-521-studios replaces the "Game IDs" section of `~/521Studios/CLAUDE.md` with:

> ## Entry IDs and game IDs
>
> Every pfsrd2 entry has an `entry_id`: a random UUID minted once and kept in `pfsrd2-data/entry_ids.json`, keyed by `(type, game_id)`. It is the primary key in the SQLite index, the API and every stored ref (ContentRef `entry_id`). It never changes on a re-parse, a rename or a schema version.
>
> `game_id` is the citation hash, MD5 of `"{source_name}: {page}: {name}"` (`pfsrd2-parser/universal/universal.py:game_id_pass()`). It is content-addressed, so any parser of the same book produces it, and it is kept as a secondary, non-unique key for cross-source reconciliation, matched on `(type, game_id)`. It is not unique: a feat and the spell it grants can share one. The API still resolves a game_id as a deprecated alias until the alias metric reaches zero, so pass its type. Don't store new game_id-only refs.
>
> Design: `521-architect/docs/architecture/entry-ids.md`.

### 9. 9ouk's corrections come last

`PFSRD2-Parser-9ouk` corrects 1,728 game_ids: 885 traits, 640 monster families, 98 conditions, 55 monster templates and 50 skills. They were hashed while the name still held its AoN link. The link made them unique by accident. With the documented hash, the ids shared across types go from 29 to 131.

**No game_id changes until step 6 is done.** The index (step 3) is needed first, or 102 more records would be hidden. It isn't enough on its own. In 87 of the 102 new clashes, a creature or hazard that keeps its game_id starts sharing it: 85 creatures and 2 hazards, mostly with the monster family of the same name. The apps save those ids without a type, so a saved Trilobite would get a 409, or for 5 of them the wrong record. Once the apps read by entry_id and have backfilled, nothing breaks.

Waiting costs little: matching five types by name (§6) for longer.

## Rollout order

Each step ships on its own and leaves the system working.

| Step | Lane | What | Gate |
|---|---|---|---|
| 0 | 521-dice (now) | Indexer collision guard: warn and list collisions | Already held as a branch; independent of this doc |
| 1 | pfsrd2 (`PFSRD2-Parser-vm96`) | Mint `entry_ids.json`, backfill every main entry, write `entry-id` into documents and links | Not after 9ouk (§9); Devon reviews the pfsrd2-data commits |
| 2 | pfsrd2-api | API reads both index shapes: the new columns when present, today's otherwise. It serves `entry_id`, aliases, `?type=` and `/resolve`, keeps today's answer for a shared id with no type (§4), and logs the alias metric | Deployed before step 3's DB is published |
| 3 | pfsrd2-api (in pfsrd2-automation) | Index: `entry_id` primary, `entry_aliases`, entry_versions by entry_id (map join for frozen branches), alternates and equivalents. Publish to staging, then prod | Staging check: all 29 collisions fetch as both types, a shared id with no type still gives today's record, and Unseen Servant at 1.3 returns the spell |
| 4 | encounter-builder, party-treasure | ContentRef wrapper accepts `entry_id` | Both landed before step 5 |
| 5 | encounter-builder, party-treasure, lets-roll, monster-lab, pfsrd2-display, 521-engine, pfsrd2-api | Writers send both ids, readers prefer `entry_id`, display links use it | |
| 6 | encounter-builder, party-treasure, lets-roll, monster-lab | Backfill stored refs through `/resolve`. Then pfsrd2-api turns on the 409 | Ambiguous refs listed, not guessed |
| 6a | pfsrd2 (`PFSRD2-Parser-9ouk`) | Ship the 1,728 corrected game_ids, with their aliases | Step 6 done in production (§9) |
| 7 | pm-521-studios | CLAUDE.md section (§8) | After step 3 is live |
| 8 | pfsrd2-api, Devon | Remove alias lookups | Alias metric at zero for 30 days; Devon decides |

Lets-roll's pin on schema 1.3 keeps working throughout. Its refs resolve by game_id until step 6, and the 1.3 versions are reachable by entry_id from step 3.

## Not in scope

- Changing the citation hash formula.
- Rewriting frozen `schema1.x` branches.
- Putting ids in S3 paths.
- Merging the four equipment + weapon pairs: that's the data lane's call, which this design supports.
