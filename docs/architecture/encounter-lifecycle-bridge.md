# Encounter Lifecycle and the lets-roll Combat Bridge

Status: ACCEPTED (Devon, 2026-11-10), including the conflict rule.
Beads: epic `bd_521Studios-we5k.2` (under M3). lets-roll prerequisite: `lets-roll-jlm`.

This note answers how Encounter Builder's progress state stays consistent with lets-roll's live combat state.

## Standalone first

Every link in this doc is opt-in (Devon, 2026-12-16: "these apps are useful on their own ... all complexity is opt in"; see [system-overview.md](system-overview.md)).
- EB alone runs the whole lifecycle. The GM marks kills and completes the encounter in EB, with no lets-roll combat.
- lets-roll alone runs combat on encounters it creates itself, and they never touch EB.
- Release appears only when the party uses party-treasure. party-treasure also takes manual GM entry without EB.
- The pull, push and kill sync show up only for a game that uses both EB and lets-roll. A GM who uses one app never sees them.

## Roles

lets-roll is a dice roller plus initiative tracker.
It pulls in an encounter, fills initiative with the encounter's monsters, and records damage.

Encounter Builder (EB) is the record of the encounter.
It owns the encounter's lifecycle, which creatures were killed, and the treasure package.

| Owner | Owns | Flows to the other side |
|---|---|---|
| EB | Lifecycle, kill state, the treasure package, close-out notes | The encounter and its monsters (ContentRefs) |
| lets-roll | Live combat: initiative, damage and HP, conditions (`content_ref` and `initiative` on `encounter_monsters`; `combat_mods` on the initiative row, content-ref.md) | Only kills and the outcome |

HP, damage and conditions never flow back to EB.

## Lifecycle

`prepared` → `executing` → `complete`, then the treasure package is released to party-treasure.

1. **Prepared.** The GM has built the encounter in EB.
2. **Executing.** The encounter enters combat either way: lets-roll pulls it (`we5k.2.2`), or EB pushes it to lets-roll (`we5k.2.3`). The GM can drive from either side. An encounter with no combat can skip lets-roll entirely and go straight to complete.
3. **Kills.** After combat, the creatures killed in lets-roll are recorded on the EB encounter. The GM can also mark creatures killed directly in EB. Kill state syncs both ways (`we5k.2.4`); see Kill sync below.
4. **Complete.** The GM marks the encounter complete in EB and can add close-out notes (`we5k.2.1`).
5. **Package and release.** The package is the encounter's treasure plus the gear of every killed creature (`77l2`). The GM marks anything that doesn't carry over, such as a quaffed potion or a shattered sword, and can add a note to each item as it's closed out. The GM then releases the package to party-treasure (`we5k.2.5`). The release is the last step of this flow, not a standalone button.

### Creature gear in the package (Devon, 2026-12-17: "monster equipment must make it into the outbound treasure")

- **Where gear lives: the effective items** (Devon, 2026-12-17: "monsters can have items in their stat blocks, or the monster entry in the module can override the items field of the monster"). A monster entry's `loadout` (`0o77`) is the effective list of what its creatures carry, after any override. Gear lines come only from the loadout, never from the base stat block.
  - **The stat block's own items.** When a monster is added with an empty loadout, EB fills the loadout from the pfsrd2 stat block's Items line.
  - **The module's override.** Where the module prints its own Items line for that creature (a reprinted or adjusted stat block), that list replaces the stat block's. Where the module adds or removes gear ("wields a kukri", "unarmed"), the loadout is edited to match. The builder (GM or agent) writes the result as the loadout.
  - **No re-seeding.** EB fills the loadout once, when the monster is added, and never again. Later pfsrd2 changes and a deliberately emptied loadout are never overwritten.
  - **Prose gear stays a treasure line.** An item the text says a creature carries (Treasure: "Faldinor carries a tin of silversheen") can stay a treasure line with `from_creature` set; it doesn't have to go on the loadout.
- **Gear is treasure lines.** Each loadout item is in the encounter's treasure as one line per creature that carries it. The line has `from_creature` set to that creature's `eb_monster_key`. Killing 2 of 3 creatures releases two sets.
- **EB adds the lines itself.** When a loadout item is added or a monster's count grows, EB adds the matching gear lines. This happens on save in the API, so an agent building through `/api/app` gets them too. After that the lines belong to the GM: deleting one sticks. **A PUT returns the treasure EB added, and the client must send it back.** A client that PUTs the whole encounter and ignores the response deletes the new lines on its next save. The diff won't re-add them, because the loadout hasn't changed. EB adds lines only on the module scope, where loadout and treasure are authored (`gql1.8`).
- **No double counting.** One physical item is one line. If the book's treasure list names a creature's gear, the gear line is that entry: never add a second line for it. When EB adds lines, it skips any loadout item that already has a line with the same `from_creature`, `ref` and `variant`. A line with the same `ref` but no `from_creature`, such as the book's printed treasure, gets a hint: "may already be in the printed treasure: link it?". Linking sets `from_creature` on that line. EB never merges or deletes lines on its own. Gear lines count once in the treasure total.
- **The GM can always drop gear; EB never restricts.** The GM can:
  - remove it from the loadout;
  - delete the line;
  - set `qty_moving`;
  - mark it at close-out (quaffed, shattered, left behind).
  Gear of a creature that wasn't killed stays behind by default (`Encounter.Moving`), and the GM can override that too.
- **party-treasure needs no change.** Gear arrives in the release as ordinary items, and intake never merges or rejects lines that share a ref. Pricing and sale class work as for any other item. A release holds at most 99 item lines (party-treasure's `MaxReleaseItems`, which keeps one DynamoDB transaction), and past that the whole release is a 400. So EB merges lines that are identical apart from quantity before it sends: same `ref`, `variant`, `name`, masking, identify DC and `sale_class`, sent as one line with the quantities summed. Three goblins' shortswords go as one line of 3. Provenance ("looted from Goblin 2") is not sent.

### Gear in the stat block (`o3q0`, 521-engine)

The loadout also changes the stat block: a swapped weapon changes its Strike, and removed armor changes AC, Dex cap, check penalty and speed.

- **The loadout stays the source of truth.** EB doesn't store the cascade. At render time it diffs the printed gear against the loadout, turns the difference into `equip`/`unequip` steps, and runs them through 521-engine's `applyStep` after the templates. Steps carry item refs. The caller resolves them and passes the item documents in, so `applyStep` stays pure (no I/O). Nothing goes into the ref's `modifications`, and `json` stays the templated block, so lets-roll's push (name and HP) is unaffected.
- **Order: equips first, then unequips.** A new weapon's Strike takes its bonus from the creature's best printed Strike of the same kind, so a swap made as "remove X, add Y" still bases Y on X. That way a loadout needs no `replaces` field. Monster Lab's explicit `equip … replaces` stays for the Lab.
- **Linking.** A stat block's gear entries link to the catalog through their AoN links (`game-obj`, `aonid`), which the data API resolves (CLAUDE.md, 2026-12-18), so names aren't matched for that. A gear entry pairs with its Strike by normalised name and the Strike's `weapon` field. Anything that doesn't pair stays as printed and is flagged "not linked to the catalog". Never guess.
- **An empty loadout isn't "no gear".** Unequips run only once the loadout has been seeded from the printed gear, marked by `loadout_seeded: true` on the MonsterEntry. Encounter Builder sets it when it fills the loadout from the printed gear, or when the GM presses "Add printed gear" on a creature whose loadout they had already changed. It writes the rows and the flag together, and only if every printed item that has a `game_id` is in the list. A different creature in the row clears it (`xilm`). Before that, the cascade runs equips only: loadout items that match no printed entry.
- **Gear that never becomes treasure** (agreed 2026-12-29, not built). A loadout row has an optional `temporary: true`, set when the gear data says `temporary` (infused bombs, for example). The row stays on the creature, so its abilities can be shown, but the API makes no treasure line from it. The API must accept the field before the web app sends it (`ambyr`). Items printed under another name or in another state are in [content-ref.md](content-ref.md), kind `printed`.
- **One treasure line per loadout row** (`ambyr`, not built). A creature that prints two separate daggers has two rows and gives two lines, even if the rows are identical.
- **Matching across editions.** Resolve the printed entry's Weapons, Armor or Shields link with `GET /entries/by-aonid/{game-obj}/{aonid}` and compare game_ids with the loadout item (`ref.game_id`, or `base.game_id` for a composed item). A legacy and a remastered entry joined by `alternate_link` count as the same item, so a Bestiary club (legacy aonid 2) matches the remastered club. Rune links on an entry belong to that entry's base link. An entry with rune links only, or whose link resolves to nothing, is flagged "not linked to the catalog" and left alone.
- **Steps the engine can't apply.** Gear that isn't a weapon, armor or shield (potions, wands) is skipped silently, since it isn't stat-block gear. Any other `failed` step is flagged.
- **Approximate, shown, never blocking.** The printed AC and attack can't be split into parts (521-engine doc 08), so the cascade adjusts by differences (old item's bonus and potency out, new in, Dex re-capped). explain() says what moved and marks approximations, and EB highlights changes (show-don't-block).
- **Where it runs: encounter-builder-web first**, with a vendored 521-engine bundle like the Lab SPA's (scripts/bundle-engine.sh → a checked-in file with its pin). Two vendored copies are fine. Publish one shared bundle from 521-engine when a third consumer (Let's Roll) needs it, not through pfsrd2-display, which renders and carries no rules. The cascade is display only, and an agent (M2) writes the loadout, not the stat block, so the API needs no copy yet. Add it under goja, as the Lab API does, only if an API reader needs the cascaded numbers.
- The steps are general, not creature-only, so a PC's equipment uses the same steps later (521-engine doc 10, point 8).

### Encounter variants (`gql1.4`, agreed 2026-12-17)

Scaling (PFS subtiers, party size, printed conditions such as "travel 8h") filters one content list. Variants are not copies of the encounter.
- **Authored.** The encounter has `variants: [{id, name, kind, default}]`, where `kind` is `subtier`, `party` or `condition`, and exactly one variant is the default. A content item has `only_in: [variant ids]`, and an empty list means it is in every variant. Two axes (subtier × party strength) are a flat list with one variant per printed combination, because the books print it that way. An encounter with no variants works as it did before.
- **Naming.** The item tag is `only_in`, not `variants`, because a treasure line's `variant` already names an item variant (Recording Rod (Reusable)).
- **Gear follows its creature.** A line with `from_creature` is in a variant exactly when its creature is. It carries no `only_in` of its own.
- **Play state.** A run's Progress holds the chosen `variant` per encounter, and the default applies when it's unset. The choice is per run, so two tables can run one module at different subtiers.
- **Readers see the chosen variant only.** XP and threat, the lets-roll push, `GET /combat`, the pull, the kills that the package and run view read, and the release to party-treasure all use only the chosen variant's items.
- **Switching never blocks.** The GM can switch variants while the encounter is executing. Kills stay keyed by `eb_monster_key` and stay stored. A re-push then follows the re-push rules above: an old-variant monster that is damaged, has mods or is killed is kept in lets-roll and reported, and the others are deleted. The push carries no variant name.
- **PFS treasure bundles.** `treasure_bundles` is an integer on the encounter. A conditional count waits for alternatives (`n4ol`).

### Alternative resolutions (`n4ol`, agreed 2026-12-17)

A resolution is how an encounter ended other than by fighting: negotiation, surrender, flight, an attitude shift.
- **Authored.** It's a content row of type `resolution`: `{name, note?, replaces_combat_xp?, source}`. A morale or surrender outcome is just a name and a note.
- **Its XP is an award row.** The resolution row carries no XP of its own. Its XP is an ordinary `xp_award` row tagged `if_resolved`, as the books print it. `replaces_combat_xp` on the resolution says the award replaces the combat XP rather than adding to it.
- **Outcome-gated rewards.** A treasure, coin, XP-award or reward row can carry `if_resolved: [resolution row ids]`, and is then earned only if one of those is picked. Untagged rows are always earned. Creatures can't carry `if_resolved`. It is a separate field from `only_in`, because the two hold different ids.
- **The fight is a built-in outcome** (revised after 521-design's review of EB-web #209). The reserved id `fought` has no content row behind it. A reward earned "if defeated or pacified" is tagged `[fought, <pacified row>]`. A content row may not use the id `fought`. Without this, a GM who fights and moves on would release none of the fight's rewards.
- **Play state.** A run's Progress holds `resolutions: [ids]`, any number, because some outcomes are exclusive and others independent and the GM is never blocked. An empty list means `[fought]`. In the web, ticking a resolution that sets `replaces_combat_xp` unticks Fought, and the GM can tick or untick Fought freely. A stale-pick prune never removes `fought`.
- **Readers.**
  - Earned XP is the combat XP (0 if any picked resolution sets `replaces_combat_xp`) plus the awards earned.
  - Planning XP and the threat band are the fight's and don't change.
  - The package and release take untagged rows plus rows earned under the picks. Rows not yet earned are shown as pending and not counted.
  - `Active()` applies the variant first, then the resolutions. Kills are unaffected.
  - Like the variant, the picks can't change after release (409).
- **lets-roll is unaffected.** Resolutions are EB close-out state.

### Clues (`gql1.10`, agreed 2026-12-17)

These are investigation clues, taken from the 23 in PZO90157's key.
- **Authored.** A clue is a content row of type `clue`: `{name, text, check?, after?: [encounter ids], source}`. It sits in the scene where it's found.
  - `check` reuses SkillCheck for a clue found by a roll.
  - `after` is the key's `depends_on`: a soft reference like Precondition. It's shown, never enforced. The scene the clue sits in is never listed, because that's implied.
  - Every `after` names an encounter. No key has a clue that depends on another clue, so there's no clue-to-clue reference.
  - There's no `leads_to` field: the books put a clue's lead in its text. Add it as an edge on the investigation map when a key records leads as a field.
- **Clues without a room.** A clue that belongs to a chapter or region rather than a room goes in a scene encounter the author makes for it (room type social or knowledge). Chapters get no content list.
- **Play state.** A run's Progress holds `found: [clue row ids]` per encounter, and the GM ticks clues as found. The web shows a run-level rollup of clues found.
- **Readers.** Clues never reach the release or lets-roll. A clue that's also a physical item (a letter or a ledger) is a treasure line as well. A clue row can carry `only_in`, `if_resolved` stays for rewards only, and the release lock applies.

### Rollable tables (`gql1.5`, agreed 2026-12-21)

These cover random-encounter, loot and effects tables (PZO9555 p31 and p33, PZOPFS0101, PZO90151 p48, 61, 66 and 69).
- **Authored.** A table is a content row of type `table`: `{name, die, rows: [{min, max, text, monster?, treasure?}], source}`.
  - `die` is free text as printed (`d4`, `2d6`, `d%`).
  - `min` and `max` are ints, and the web prints them book-style (`01–05`). Backwards (`min > max`) and overlapping rows save, and the web shows a warning. Rejecting them would block every edit to the encounter, because EB saves it in one PUT, and EB helps the GM but never restricts them. Gaps are allowed, because some books print them.
  - `monster` and `treasure` reuse the existing MonsterEntry and TreasureLine shapes. A row places a creature or gives an item, not both (the API rejects both; the editor's picker can't send both). Loot a rolled creature carries comes from its loadout, which becomes gear lines with it (follow-up `o2ec`: AddGearLines reads stored content only today). An effects table is text only.
  - A table can carry `only_in` and `if_resolved` like any row.
- **Tables without a room.** A chapter or region table goes in a scene encounter the author makes for it, the same as clues.
- **Play state.** A run's Progress holds `rolled: {<table row id>: [{id, value}]}` per encounter. `id` is a roll id the client mints. `value` is the number the die showed, and readers map it to the first row whose `min`–`max` contains it. It isn't a row index, because deleting or reordering a row would silently move an index onto a different result. A printed number survives that, and it's what the book's table is keyed by. When the GM marks a row without rolling, the client stores that row's `min`. Where rows overlap, that number can land on an earlier row; the overlap warning covers this.
  - It's a list, not a set: rolling the same row twice gives two results, and both count.
  - The GM rolls in the client or marks a physical roll, and can pick any row. Nothing is enforced.
  - Rolling goes through the client for now. The dice service (`ej33`) is optional and comes later, per the standalone rule.
- **Readers: a rolled result counts.** `Active()` expands each roll whose row has a payload into a synthetic content item with id `<table row id>/<roll id>`. The id uses `/`, because kill keys split on the last `:`.
  - The item inherits the table row's `only_in` and `if_resolved`.
  - The expansion runs before the variant and kill filters, so the lets-roll push, /combat, the pull, kills and the release all see rolled monsters and loot with no reader-specific code.
  - **The totals count it too** (`ieyli`, 2026-12-31): in a run, rolled creatures and loot are in the room's threat, XP and treasure, the chapter's totals and the print sheet, under the same rules as an authored row (the chosen variant, `no_xp`, `replaces_combat_xp`). A module has no rolls, so its totals stay the plan. Known limit: every roll adds up, so a table rolled for several separate fights in one room shows them as one threat. Its XP is still right.
  - Deleting a roll removes its item, and the shared `prune()` drops kills keyed to it. A roll whose value falls in no row (the row was deleted, or the value lands in a gap) is kept and shown as "no row". It expands to nothing, so readers ignore it, and it counts again if a row comes back to cover it. It isn't pruned and it isn't a 400. If the author changes a row's range or payload, the rolls that land in it follow the edit, as any edit to authored content does.
  - Like the other picks, rolls can't change after release (409).
- **Why not record-only first:** run routes reject authored edits, so a GM in a run couldn't add a rolled result by hand. Fidelity acceptance needs the result placed or released.

### Subsystems (`gql1.6`, agreed 2026-12-22)

These cover chases, victory points, influence, research, infiltration and each AP's own (PZO9555 p14, PFS 1-01, the PZO90151 circus). EB records them and doesn't run them (fidelity doc: "Running them is out of scope").
- **Authored.** A subsystem is a content row of type `subsystem`: `{kind, name, text, degrees?, obstacles: [{name, text, checks: [{skill, dc}], points?}], thresholds: [{points, text}], source}`.
  - `kind` is free text, and the web suggests the common ones. Every AP invents its own.
  - `degrees` is the points a check earns by degree, as printed: `{critical_success?, success?, failure?, critical_failure?}`, as ints that can be negative. It's set once per subsystem, since the books print it once. Add a per-obstacle override only when a key needs one.
  - `points` on an obstacle is what clears it (chase points). Thresholds are stored as typed and sorted for display, and duplicates or unsorted ones are never a 400.
  - Influence is one subsystem row per NPC. A row can carry `only_in` and `if_resolved`.
  - Validation is data-only: the checks pass the skill check, and `points` on an obstacle is at least 0.
- **Rewards have one path.** A threshold has no `xp` field. A printed award is an `xp_award` or treasure row with `if_resolved` on a resolution the author adds ("Reached 6 VP"), so it's counted once, like every other reward (`n4ol`). Threshold text can still quote the award.
- **Play state.** A run's Progress holds `points: {<subsystem row id>: n}` per encounter, as any int. It's a tally shown against the thresholds, and it awards nothing by itself, so it's a record, not running the subsystem. The GM ticks the resolution that pays out. A tally for a subsystem row that's gone is pruned, and the tally is locked after release (409).
- **Readers.** Subsystems never reach lets-roll or the release. Only their `if_resolved` rewards do.

## Integration

Both directions are server-to-server, like the existing release push (SigV4; see [service-dependencies.md](service-dependencies.md)).
This adds two server-to-server edges between encounter-builder-api and lets-roll, after the release push.

### EB → lets-roll push (decided, Devon 2026-11-13; revised after lets-roll's review)

**Endpoint.** `POST /api/v1/games/:id/eb_encounters` returns `201` on create and `200` on a replay or sync (`lets-roll-f6e`).
It is an upsert on `(game, eb_encounter_id)` through one shared service, `Encounters::ImportFromEb` (`lets-roll-dur`, after `lets-roll-jlm`).
The pull (`we5k.2.2`) and the push (`we5k.2.3`) both use that service.
The service does its own ActionCable broadcasts, so open tables update.

**Auth: SigV4 plus the GM's bearer.** A push carries two proofs, and lets-roll checks both.
- *Service identity.* lets-roll sits behind an ALB with no IAM authorizer, so EB proves its identity with a presigned STS `GetCallerIdentity` request (the Vault IAM-auth pattern).
  - EB sends the presigned request in an `X-EB-Identity` header.
  - The signed headers include `X-EB-Audience` (`lets-roll-<env>`) and `X-EB-Body-SHA256`, which bind the proof to this audience and this payload.
  - lets-roll checks that the URL is the STS endpoint, then checks the audience and the body hash.
  - lets-roll then forwards the request to STS and requires the returned role ARN to equal `EB_LAMBDA_ROLE_ARN`.
  - Required with `we5k.2.2`: the proof also signs `X-EB-Method` and `X-EB-Path` (see the request binding below).
- *User.* EB also forwards the GM's lets-roll OIDC bearer. lets-roll verifies it and requires `current_user` to be GM of game `:id` (`game.user_id`, or a GM `game_role`). The bearer identifies the user, so no separate `acting_sub` is sent.

**Back-link** (`lets-roll-6ru`). These keys are also what kill sync (`we5k.2.4`) matches on.
- `encounters.eb_encounter_id` is unique per game.
- `encounter_monsters.eb_monster_key` is `"<EB content item id>:<n>"`, with one row per creature.
- Both columns have partial unique indexes, which apply only where the column is set, so encounters created in lets-roll itself are unaffected.

**Matching and names.** lets-roll matches on `eb_encounter_id` first. A new encounter whose name is already taken in the game is named `"Name (EB)"`.

**Re-push syncs (lets-roll's split).** A re-push adds, updates and removes monsters, matched by `eb_monster_key`.
- EB's data overwrites `name`, `content_ref` and `max_health`. Elite/weak travel inside `content_ref` as template Mods; there is no separate adjustment field.
- If `max_health` changes, the damage already taken is kept: `health = max(0, new_max - (old_max - old_health))`.
- Apart from that shift, and a kill (below), a re-push never touches `health`, and it never touches `nickname`, `combat_mods` or `initiative`.
- A monster missing from the payload is kept, and reported in the response, if it is damaged (`health < max_health`), is in the initiative queue (where its conditions are), or is killed (`health <= 0` until `we5k.2.4` adds kill state). Otherwise it is deleted.
- Monsters arrive without initiative; the GM rolls it.
- A push is allowed only while the encounter is `prepared` or `executing`.

### lets-roll → EB auth (decided 2026-11-13)

> **Being replaced.** At the auth cut-over, this section and the `X-EB` proof on the push are replaced by client-credentials JWTs from the auth service (Devon, 2026-11-13; see [auth-service.md](auth-service.md)). Until then, kill sync stays dark.


This mirrors the push: a presigned STS `GetCallerIdentity` request in `X-LR-Identity`.
It covers kill reports and the pull (`we5k.2.2`). For a GET, the body hash is the hash of an empty body.
encounter-builder-api implements it in `internal/lrident`.
- The URL must be the exact regional STS endpoint. The method must be POST, and the body exactly `Action=GetCallerIdentity&Version=2011-06-15`.
- `host`, `x-amz-date`, `x-lr-audience` (`encounter-builder-<env>`) and `x-lr-body-sha256` must all appear in SignedHeaders, not just in the request. The hash is checked against the raw request bytes.
- `X-Amz-Date` must be within ±5 minutes. That date check is the replay window, since the request is header-signed and has no `X-Amz-Expires`.
- STS must return `assumed-role/<name>` for `LETS_ROLL_TASK_ROLE_ARN`, in that role's account.
- The lets-roll identity is accepted only on the lets-roll inbound route group, which sits outside the OIDC group. It is not a credential for anything else under `/api/app/*`.
- No GM bearer is sent, because lets-roll already authorized the GM who changed HP.
- **Request binding (required with `we5k.2.2`).** The proof also signs `X-LR-Method` and `X-LR-Path`, and EB rejects a request whose actual method or path differs.
  - `X-LR-Path` is the path plus the query string, exactly as encounter-builder-api sees it.
  - Without this, an empty-body GET's body hash is a constant, so a proof captured in the 5-minute window would work on any lets-roll identity GET route.
  - The EB→lets-roll push signs `X-EB-Method` and `X-EB-Path` the same way, so a body can't be replayed to another route.
- **Before the role ARN is set in prod:** an unauthenticated caller can force one STS call per request, so EB needs a rate limit or failure cache first (`we5k.2.6`).
- The routes answer 503 until `LETS_ROLL_TASK_ROLE_ARN` is set.
- The EB Lambda has no VPC config, so it has public egress to STS.

The direct Function-URL SigV4 grant was rejected. CloudFront OAC overwrites `Authorization`, so it would have meant calling the Function URL around CloudFront, a second ingress.

## Kill sync (`we5k.2.4`)

**Storage.** EB is the record. `encounter.kills` maps `eb_monster_key` to `{killed, at, source: "eb"|"lets_roll"}`.
It lives outside `content`, so the GM's full-replace PUT never touches it.
Keys whose content item or creature count no longer exists are orphans. They stay stored, but the package (`we5k.2.5`), the run view and the web read kills only for keys still present in content.

**Latest wins.** An update applies only if its `at` is newer than the stored `at`. An equal `at` counts as stale. Timestamps are RFC3339 with fractional seconds.

**Marks in EB.** `POST /api/app/campaigns/{campaign}/encounters/{id}/kills` with `{"eb_monster_key","killed"}`, using normal OIDC GM auth.
The server stamps `at` and sets `source` to `eb`.
The GM can mark kills until the encounter is released (409 after), so kills can still be corrected while it's complete.

**Reports from lets-roll.** `POST /api/app/campaigns/{game_id}/encounters/{eb_encounter_id}/kill-reports` with `{"kills":[{"eb_monster_key","killed","at"}]}`. The campaign id is the lets-roll game id.
- `at` is the time of the change in lets-roll. Killed means `health <= 0`, and un-killed means `health > 0` again. lets-roll sends on each crossing of 0.
- The response is 200, with each key marked `applied`, `stale` or `unknown`. `unknown` means the key isn't a current creature, and nothing is stored for it.
- An unknown encounter returns 404. Any state other than `executing` returns 409, so a late report can't change a package already built.

**EB to lets-roll.** The combat push carries `"killed": true` on creatures EB has marked killed. lets-roll sets their health to 0 and never deletes a killed monster on re-push; it keys on the flag, not only on HP.
- That is the one exception to the rule that a re-push never touches `health`.
- `killed` is omitted when false, and absence means "no instruction". EB never revives a monster in lets-roll; the GM fixes HP there.
- No separate real-time call is made; a kill travels on the next push.

## Conflicts

**Confirmed (Devon, 2026-11-10):** the latest change wins, and EB is the record.
If lets-roll and EB disagree about a kill, the most recent change applies, and EB's stored state is what everything else reads.

## Related

- [content-ref.md](content-ref.md): live state is never a ContentRef and never released.
- [encounter-treasure-cluster.md](encounter-treasure-cluster.md): the EB and party-treasure cluster plan.
- [ROADMAP.md](../../ROADMAP.md): M1 (treasure loop) and M3 (run-time view).
