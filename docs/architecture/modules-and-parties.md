# Modules, Runs and Parties: Who Owns a Campaign

Status: OPTIONS (2026-12-16). Devon decides before anything is built. Beads: `bd_521Studios-32oq` (Party Treasure, P1), `bd_521Studios-oxgu` (signed-in Encounter Builder). Related: `gonf`, `8l2c` ([public-api.md](public-api.md)), `ej33` (dice service).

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
| **Module** | Authored content: chapters, encounters, maps, treasure, exits, preconditions. Reusable. | EB, keyed `MODULE#<ulid>`, owned by the author's principal `sub` | Its author (sharing comes later) |
| **Run** | One group's play-through of a module. Holds progress: encounter status, kills, releases, GM notes. | EB, keyed `RUN#<ulid>` → `module_id`, `gm_sub` | Its GM |
| **Party** | The people and characters at a table. | See the options below | GM and players |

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

## Where the party lives: options

**A. Each app keeps its own group, linked by id.** (Recommended now.)
- PT owns parties: `PARTY#<ulid>`, `gm_sub`, and a roster of characters (name, optional owner `sub`) with an invite link players open to join.
- An unlinked party uses its own roster. A party linked to a lets-roll game reads the roster from lets-roll, as it does today.
- lets-roll keeps games, and EB keeps runs (GM only).
- *Cost:* a GM who uses both PT and lets-roll either links them (one roster, from lets-roll) or keeps two rosters.
- *Effort:* PT party, roster and invite (new); EB module/run split; a migration.

**B. A shared parties service now** (`gonf`, brought forward).
- A Go Lambda and Dynamo service owns parties, members and characters. PT, lets-roll, EB runs and the dice log all reference it.
- *Cost:* a new service and infrastructure now. lets-roll has to read its roster from that service (Rails work on code that's being retired), or stay separate until M5, which puts you back at A anyway.

**C. lets-roll games stay the group, with a create API.**
- PT and EB create lets-roll games behind the scenes through new `/api/v1` endpoints.
- *Cost:* it's the smallest change, but it puts more weight on Rails just as M5 retires it. Every app keeps lets-roll in its request path. It also does nothing for the module/run split.

**D. Groups in auth-service.** Ruled out. It mixes game data into the identity service.

**Recommendation: split module and run in EB, and use A for parties now.**
- Then `gonf` (M5, games and membership out of lets-roll) builds B by promoting PT's party model into the shared service, with lets-roll games migrating in.
- PT already keeps its lets-roll calls in one function (`internal/letsroll`), so swapping the roster source later is small.

## Migration (staging data only; prod isn't cut over until M4)

Each `CAMPAIGN#<game_id>`:
- becomes a module (its authored fields, owner = the game's GM `sub`)
- plus one run linked to that game (`lets_roll_game_id`), holding the progress fields
- encounter ids are kept, so lets-roll's `eb_encounter_id` back-links still match.

Each PT game-keyed party becomes a `PARTY#` linked to its lets-roll game. Its roster keeps coming from lets-roll.

## Effect on other work

- **8l2c (public API).**
  - EB's paths become `/api/app/modules/{id}/...` and `/api/app/runs/{id}/...`. Do this **before** EB's OpenAPI spec (`8l2c.5`), so v1 is published once, in its final shape.
  - The EB and PT GM checks no longer forward tokens to lets-roll. That shrinks `8l2c.4` to linking calls only.
- **ej33 (dice).** The dice service stays agnostic about groups. A roll can be shared with an opaque table reference owned by the calling app: a lets-roll game today, a party later. The roll log design doesn't depend on which option is picked.
- **we5k.2 (bridge).** The push and pull carry `run_id`, and the release goes to a `party_id`.

## Decisions for Devon

1. Split EB into module (authored) and run (play-through), so modules need no game and several groups can run one module? (Recommended.)
2. Where do parties live now: A (each app, linked by id), B (shared service now) or C (lets-roll games with a create API)? (Recommended: A, with B in M5 via `gonf`.)
3. In PT, players join an unlinked party through an invite link the GM shares? (Recommended. A GM can also add NPC or placeholder characters with no owner.)
