# Modules, Runs and Parties: Who Owns a Campaign

Status: ACCEPTED (Devon, 2026-12-16; options merged #20, decisions below). Beads: `bd_521Studios-32oq` (Party Treasure, P1), `bd_521Studios-oxgu` (signed-in Encounter Builder). Related: `gonf`, `8l2c` ([public-api.md](public-api.md)), `ej33` (dice service).

## The problem

521-design's first-time-user pass found:
- Party Treasure is unusable without a Let's Roll game.
- Signed-in Encounter Builder can't build anything without one.

Both break the standalone principle ([system-overview.md](system-overview.md)).

Devon's steer (2026-12-16): "encounter builder was supposed to be able to write a module, and lets-roll can use said module". Party Treasure needs the same independence.

## Today

- **EB.** A campaign *is* a lets-roll game.
  - Every item lives under `pk = CAMPAIGN#<lets-roll game_id>`: chapters, encounters and settings.
  - Every request checks `am_gm` by forwarding the user's token to lets-roll `GET /api/v1/games/:id`.
  - Authored content (encounters, maps, treasure) and play state share the same encounter item. Play state is status, kills, release receipts and close-out notes (`we5k.1`).
- **PT.** A party *is* a lets-roll game. Items are keyed by `game_id`. The roster (characters and their owners) and GM status come from lets-roll `/games/:id` and `/members` on every request.
- **lets-roll.** `games` (name, owner `user_id`, `private_token`) and `characters` (name, `user_id`, `game_id`). That's the only group model in the system.

So **a module, a play-through and a play group are all one thing, owned by lets-roll.**
- That's why neither app can start alone.
- It's also why two groups can't run the same module: the progress would collide on one encounter item.

## Three things, not one

Whichever option Devon picks, split the concept:

| Thing | What it is | Owner | Who sees it |
|---|---|---|---|
| **Module** | Authored content: chapters, encounters, maps, treasure, exits, preconditions. Reusable. | EB, keyed `MODULE#<ulid>`, owned by the author's principal `sub` | Its author (sharing it: [module-sharing.md](module-sharing.md)) |
| **Run** | One group's play-through of a module. Holds progress: encounter status, kills, releases, GM notes. | EB, keyed `RUN#<ulid>` → `module_id`, `gm_sub` | Its GM |
| **Party** | PT's view of a campaign: the people and characters at a table. | A lets-roll game when one exists. Otherwise a PT stub (below) | GM and players |

**A module needs no group at all.**
- An agent with an `eb.write` PAT (8l2c) creates and fills a module as its owner. That is the M2 north star, with no lets-roll anywhere.
- A GM who runs the module, alone or with lets-roll, clicks "Run this module" in EB, which creates a run.
- Several groups can each run the same module.

**EB never needs a roster.** It's a GM tool and players never see it, so a run only needs its GM.
- That removes lets-roll from EB's request path entirely. Today every EB request forwards the user's token to lets-roll. After the split, EB checks `sub` against the module's owner or the run's GM.

**The links are opt-in.** Each is set once, and verified when it's set:

| Link | Stored on | Set when | Verified at link time by |
|---|---|---|---|
| Run → lets-roll game | the run (`lets_roll_game_id`), plus lets-roll's back-link on `encounters` | The GM chooses "Play in Let's Roll" | lets-roll `am_gm` (one call) |
| Run → party | the run (`party_id`) | The GM picks where released treasure goes | PT: the caller is the party's GM |
| Party → lets-roll game | the party (`lets_roll_game_id`) | The GM imports a roster from lets-roll | lets-roll `am_gm` |

- The pull, push and kill sync (`we5k.2`) keep matching on `eb_encounter_id`. They also carry `run_id`, so two runs of one module don't collide.
- The release targets a `party_id`, not a `game_id`.

## Where the party lives (decided)

Devon, 2026-12-16: "let's roll owns an instance of a game that has actual players. party treasure should be able to work with the campaign, but it should be able to stub one."

- **A lets-roll game is the live group: the real players.** When one exists, it is the authority for who plays which character.
- **PT works against that campaign.** A PT party linked to a lets-roll game reads its roster from lets-roll, as today.
- **With no lets-roll game, PT stubs the campaign itself.**

Options B (a shared service now), C (a lets-roll create API) and D (groups in auth-service) are not taken. `gonf` (M5) still moves games and membership out of lets-roll later. On 2026-12-27 Devon chose to build that shared service next: [membership-service.md](membership-service.md). PT's stubs stay in PT.

### The stub

**Party ids are opaque strings** (decided 2026-12-17 with party-treasure, `32oq.1`). Clients never parse them. There are two shapes, and they can't collide:
- A party that existed before stubs keeps its lets-roll game id (an integer) as its id: `PARTY#<game_id>`. It has no `META` item, and lets-roll stays its roster authority. The published v1 paths, the web's links and EB's release target don't change.
- A new stub gets a ULID, which **the server generates**. A client never chooses a party id: otherwise it could create a stub whose id is another group's game id, before that game has PT data, and become its GM. The client's `client_ulid` is only an idempotency key (`USER#<sub>` / `CREATE#<client_ulid>` → the party). The stub's `META` item (`name`, `gm_sub`, `lets_roll_game_id`) is authoritative. A party with no `META` is a legacy link to the game with the same id.
- **One party per game.** A game id resolves to at most one party. Adoption writes a `GAME#<game_id>` → party pointer with a conditional put. It refuses (`409`) when the game already has a pointer or a legacy `PARTY#<game_id>` with data. Lookups by game check the pointer first, then the legacy id.
- "My parties" for stubs are reverse rows, `USER#<sub>` / `PARTY#<id>`. They're written when a GM creates a party or a player claims a character, and removed when the GM or player leaves. Linked parties still come from lets-roll's `/games`.

A stub is a PT party with no `lets_roll_game_id`:
- `PARTY#<ulid>` with its `META`: `name`, `gm_sub`, and `lets_roll_game_id` (empty for a stub).
- A local roster: `CHAR#<ulid>`, each with a `name` and an optional `owner_sub`.
  - Characters without an owner are NPCs or placeholders the GM adds.
  - Players claim or create their character by opening the GM's **invite link**: `INVITE#<sha256>`, revocable, with an optional expiry.
- Everything else in PT works the same on a stub: items, the coin ledger, trades, sales and identify. An EB run can release to it (`run → party_id`).

**Adoption: linking a stub to a lets-roll game.** The GM of both picks the game. This is one-way, and lets-roll becomes the roster authority.
1. **Map characters.** Each stub character is matched to a lets-roll character. A match is automatic when `owner_sub` matches and the names agree. The GM confirms or picks the rest.
2. **Rewrite holders.** Items and ledger entries move from the stub character's id to the lets-roll character id. PT's history is append-only, so each move is written as a `relinked` history event, never as an edit of old rows.
3. **Unmatched stub characters stay as party-local NPCs.** They may hold items (Devon, 2026-12-16).
4. **The invite link stops working.** Players now join through lets-roll.

Unlinking isn't supported in v1.

### Create a Let's Roll game from a party

PT offers "Create a Let's Roll game from this party" (Devon, 2026-12-16). It's adoption, but the game is created to match the party, so every character maps one to one.

**lets-roll: `POST /api/v1/games`** (new public API, in lets-roll's spec)
- Body: `{name, characters: [{name, owner_sub?}], source_party_id?}`. Returns `201` with the game and its characters' ids.
- The game's GM is the caller's user (the token's `sub`, mapped through `users.principal_id`).
- `owner_sub` sets a character's owner only if that principal already has a lets-roll user. Otherwise the character is created without an owner, and the player claims it in lets-roll.
- **Idempotent on `source_party_id`.** It's unique per GM, and a retry returns the same game with `200`.
- **Who can call it:**
  - **A user directly:** an SPA token, or a PAT with `lr.write` (as in [public-api.md](public-api.md)).
  - **PT, on behalf of the GM:** the same two-proof pattern as EB's push, `X-Service-Token` (PT's client, scope `lr:create-game`, aud `lets-roll-<env>-svc`) plus the GM's user token in `X-Access-Token` (an SPA token, or a PAT's with `pt.write`; see "Forwarded writes" in [public-api.md](public-api.md)). lets-roll verifies both. The GM is the user, and no `acting_sub` is sent.

**PT flow:**
1. The GM clicks Create.
2. PT calls `POST /api/v1/games` with the party's name, roster and `source_party_id`.
3. PT links the party to the returned game and maps each character to its new id. That's adoption steps 2 and 4, with no manual matching.
4. NPCs (characters with no owner) come across as lets-roll characters with no owner.

## Migration (staging data only; prod isn't cut over until M4)

Each `CAMPAIGN#<game_id>`:
- becomes a module (its authored fields, owner = the game's GM `sub`)
- plus one run linked to that game (`lets_roll_game_id`), holding the progress fields
- encounter ids are kept, so lets-roll's `eb_encounter_id` back-links still match.

Each PT game-keyed party stays where it is: `PARTY#<game_id>`, a legacy link with no `META`. Its roster keeps coming from lets-roll. Nothing is re-keyed, so EB needs no game_id → party_id map. A run's `party_id` already holds the game id, which is a valid party id.

## Effect on other work

- **8l2c (public API).**
  - EB's paths become `/api/app/modules/{id}/...` and `/api/app/runs/{id}/...`. Do this **before** EB's OpenAPI spec (`8l2c.5`), so v1 is published once, in its final shape.
  - The EB and PT GM checks no longer forward tokens to lets-roll. That shrinks `8l2c.4` to linking calls only.
- **ej33 (dice).** The dice service stays agnostic about groups. A roll can be shared with an opaque table reference owned by the calling app: a lets-roll game today, a party later. The roll log design doesn't depend on which option is picked.
- **we5k.2 (bridge).** The push and pull carry `run_id`, and the release goes to a `party_id`.

## Decisions (Devon, 2026-12-16)

1. Split EB into module (authored) and run (play-through): **yes**.
2. Parties: a lets-roll game is the live group with the real players. PT works against it, and stubs a campaign when there's none (above).
3. Invite links, and characters with no owner, for stub parties: **yes**.
4. On adoption, unmatched stub characters stay as party-local NPCs: **yes**.
5. PT offers "Create a Let's Roll game from this party", through a new lets-roll create-game API: **yes** (above).
