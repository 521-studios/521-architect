# Entry ids: a stable UUID for every pfsrd2 entry (`quck`)

Status: **ACCEPTED** (Devon, 2026-12-18, #51). Owner: 521-architect. Devon confirmed it on 2026-12-25 as the fix for every shared game_id (`PFSRD2-Parser-0fa0`, `quck`, `q1s4`). No game_id changes for the colliding pairs. Step 1 is `PFSRD2-Parser-vm96`, queued after `9ouk`. The 521 steps (`quck.2`–`.7`) stay deferred until Devon sets timing.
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
- **The natural key** that finds an entry's id is `(type, game_id)`. For the types that have no game_id today (blog_images, license, and anything else the indexer gives a fallback id), it's `(type, <the indexer's fallback key>)`.
- Identical reprints of the same type share one key, so they share one entry_id. That's correct.

### 2. Where ids are minted and kept: a committed id map in pfsrd2-data

- **`pfsrd2-data/entry_ids.json`** sits next to `game_id_aliases.json`. It's a JSON list sorted by `entry-id` so diffs stay small. Each row is `{entry-id, type, game-id, name, book}`, plus `retired: true` or `merged_into: <entry-id>` where they apply.
- **Open: where minting happens.** pfsrd2's sources are now split into layers (`pfsrd2-data-aon`, `pfsrd2-data-corpus`, and a reconcile step that writes `pfsrd2-data`), which this design predates. pfsrd2 settles it in `vm96`'s design note. Three things must hold wherever it is: there's one map for all layers, so the same entry from two sources gets one id; throwaway and partial runs never add to the live map; and the parser's rules below still apply.
- **The parser owns it** (pfsrd2 lane, pm-masterwork-tools). When it writes a document, it looks up `(type, game-id)`. If found, it writes that `entry-id` into the document. If not, it mints a UUID and adds a row.
- **A re-parse keeps ids** because the lookup is by natural key, not by file.
- **A citation change keeps the id.** When an entry's game_id moves (the existing `game_id_aliases.json` reasons: `aon_id_changed`, `reprint_override`, `aon_typo`), the parser updates that row's `game-id` and keeps its `entry-id`. The old game_id is then an alias (§4).
- **Rows are never deleted.** An entry that disappears from the data is marked `retired`, so its id is never reused and a stored ref to it gets a clear "gone", not some other entry.
- **Schema versions.** Only `main` documents carry `entry-id`. Adding the field is additive, so there's no schema bump. The `schema1.x` branches are frozen and are not rewritten. The indexer gives their files ids by looking up `(type, game-id)` in main's map (§5). One entity therefore has one entry_id across every schema version.
- **Build it after `PFSRD2-Parser-9ouk`, or absorb its alias list.** About 1,720 game_ids (conditions, skills, monster families and templates, most traits) don't match the md5 citation hash today. 9ouk changes them and ships an old→new alias list, before game_ids go into stat-block links (`5ynx`). The map is keyed on `(type, game-id)`, so minting it first would key those rows on ids that are about to change. Preferred: mint after 9ouk lands. If the map comes first, the 9ouk change is a citation change like any other: the parser updates each row's `game-id` and keeps its `entry-id`, and the old ids become `moved` aliases (§4). Either way, the frozen `schema1.x` files still carry the old ids, so the indexer's map join for them (§5) also looks up through the 9ouk alias list.
- **Devon reviews it** like any pfsrd2-data change. The first commit is the backfill: about 25,300 rows, plus `entry-id` added to every main document.

**Why not mint in the indexer:** the ids would then live in a rebuilt SQLite file, and a rebuild from scratch could change them. **Why not keep the map in the parser repo:** the data repo is where the documents and the existing alias list already live, and it's what Devon reviews.

### 3. How the colliding pairs split

- **25 of the 29 pairs are different things** (feat + spell, ancestry + language, creature + spell, creature + language). Their natural keys differ by type, so they get two entry_ids and both become reachable. No game_id formula change is needed. The `(Feat)`/`(Creature)` qualifier on `pre_id` proposed in quck's notes is dropped: it would change citation hashes, and those hashes stop mattering for identity.
- **The 4 equipment + weapon pairs** also get two entry_ids at first, so both become reachable. Whether each is one item is a data-lane decision, for a later phase. If the lane merges them, the dropped row gets `merged_into` the kept one, and its id resolves as an alias (§4), as `reprint_override` does today.
- **undead_master_dedication** is one key, so it gets one id. Which copy is canonical is already the indexer's `pick_canonical` rule; nothing changes.
- **Links inside documents.** Traits, abilities, spells, monster families and `equivalent_link`s embed the target's `game-id` today. The parser adds the target's `entry-id` beside it, looked up in the map by the target's type and game-id. Readers follow `entry-id`. The map is filled before links are written, so a link to a new entry in the same run resolves.

### 4. Aliases: index, API, and deprecation

- **Index table `entry_aliases(alias TEXT, entry_id TEXT, kind TEXT, PRIMARY KEY(alias, entry_id))`.** `kind` is one of:
  - `game_id`: every current game_id, pointing at its entry (or entries)
  - `moved`: each old id from `game_id_aliases.json`
  - `merged`: each `merged_into` row
- **A colliding game_id has several alias rows**, one per entry. That's the point: the old id stops silently picking one.
- **The API accepts either id on every route that takes one** (`/entries/{id}`, `/full`, `/eligible`, `/apply`, `/templates/.../apply/...`, `/creatures/{id}/resolved`). A UUID is looked up directly. A 32-hex id goes through `entry_aliases`:
  - One match: the entry is served as usual, plus `Deprecation: true` and `Link: </api/pfsrd2/entries/{entry_id}>; rel="canonical"`.
  - Several matches (the 29 collisions): an optional `?type=` picks one. Without it, the API returns **409** with the candidates `[{entry_id, type, name}]`.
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
- **Fidelity keys and the corpus** keep citing book, page and name. Scoring matches on the citation and the game_id, which is what they're for.

### 8. CLAUDE.md game_id section

Once the API serves entry_ids (rollout step 3), pm-521-studios replaces the "Game IDs" section of `~/521Studios/CLAUDE.md` with:

> ## Entry IDs and game IDs
>
> Every pfsrd2 entry has an `entry_id`: a random UUID minted once by the parser and kept in `pfsrd2-data/entry_ids.json`, keyed by `(type, game_id)`. It is the primary key in the SQLite index, the API and every stored ref (ContentRef `entry_id`). It never changes on a re-parse, a rename or a schema version.
>
> `game_id` is the citation hash, MD5 of `"{source_name}: {page}: {name}"` (`pfsrd2-parser/universal/universal.py:game_id_pass()`). It is content-addressed, so any parser of the same book produces it, and it is kept as a secondary, non-unique key for cross-source reconciliation, matched on `(type, game_id)`. It is not unique: a feat and the spell it grants can share one. The API still resolves a game_id as a deprecated alias (409 with candidates when it's ambiguous) until the alias metric reaches zero. Don't store new game_id-only refs.
>
> Design: `521-architect/docs/architecture/entry-ids.md`.

## Rollout order

Each step ships on its own and leaves the system working.

| Step | Lane | What | Gate |
|---|---|---|---|
| 0 | 521-dice (now) | Indexer collision guard: warn and list collisions | Already held as a branch; independent of this doc |
| 1 | pfsrd2 (`PFSRD2-Parser-vm96`) | Mint `entry_ids.json`, backfill every main entry, write `entry-id` into documents and links | After `PFSRD2-Parser-9ouk` lands (§2); Devon reviews the pfsrd2-data commit |
| 2 | pfsrd2-api | API reads both index shapes: the new columns when present, today's otherwise. It serves `entry_id`, aliases, 409 candidates and `/resolve`, and logs the alias metric | Deployed before step 3's DB is published |
| 3 | pfsrd2-automation (no owner yet) | Index: `entry_id` primary, `entry_aliases`, entry_versions by entry_id (map join for frozen branches), alternates and equivalents. Publish to staging, then prod | Staging check: all 29 collisions fetch as both types, and Unseen Servant at 1.3 returns the spell |
| 4 | encounter-builder, party-treasure | ContentRef wrapper accepts `entry_id` | Both landed before step 5 |
| 5 | encounter-builder, lets-roll, pfsrd2-api (display), 521-engine | Writers send both ids, readers prefer `entry_id`, display links use it | |
| 6 | encounter-builder, party-treasure, lets-roll | Backfill stored refs through `/resolve` | Ambiguous refs listed, not guessed |
| 7 | pm-521-studios | CLAUDE.md section (§8) | After step 3 is live |
| 8 | pfsrd2-api, Devon | Remove alias lookups | Alias metric at zero for 30 days; Devon decides |

Lets-roll's pin on schema 1.3 keeps working throughout. Its refs resolve by game_id until step 6, and the 1.3 versions are reachable by entry_id from step 3.

## Not in scope

- Changing the citation hash formula.
- Rewriting frozen `schema1.x` branches.
- Putting ids in S3 paths.
- Merging the four equipment + weapon pairs: that's the data lane's call, which this design supports.
