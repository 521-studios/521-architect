# Monster Lab (`h1hn`)

Status: **PROPOSED** (521-architect, 2026-12-22). Devon approves; then the `h1hn` children are built. Product design: monster-lab `docs/design.html` (PR #5, 0e5e592), approved by Devon as the alpha direction with decisions not binding.

Monster Lab is a standalone creature editor. You can alter a catalog creature or build one from scratch, and every number shows its parts. It's useful with no other 521 app. Like EB and PT, it's a Go Lambda API with DynamoDB and a SPA. Sign-in comes from auth-service, and everything the screen does is also in the API (8l2c).

## 1. A creature is a base plus a stack of steps

```
LabCreature {
  id, owner (sub), name,
  base:  ContentRef | null,          # pristine catalog ref, pinned to version; null = built from scratch
  steps: [Step],                     # ordered; the order is the replay order
  level: int,                        # the level the GM accepted (§3)
  json:  {...},                      # the finished block: the replay's result (a cache)
  read_level: number,                # what the numbers read as (§3), computed at replay
  updated, public: false             # `public` stored, not exposed until h1hn.8/.9
}
Step := { kind, id (ULID), on: bool, params, v, engine_version? }
```

- **The steps are the source of truth, and `json` is a cache.** This is the ContentRef rule (content-ref.md). The finished block is the replay of the steps on the base, and `json` is the last replay's result.
- **Each step has an on/off switch.** Turning a step off skips it in replay, so everything after it recalculates.
- **A step can wait.** A step whose target no longer exists is skipped and marked "waiting", with what it needs, for example "Vampiric Touch's DC: the spell is no longer on the creature". It isn't deleted, and it applies again if its target comes back. This matches EB's rule for rolls that no table row covers: keep it, ignore it, never 400.
- **Steps target items by id, never by index,** so deleting or reordering earlier items can't retarget them. On first touch, the Lab gives each list item it edits (a Strike, a spell, an ability) a `lab-id` inside `json`. Catalog items have no stable ids of their own.
- **Built from scratch:** `base` is null, and the first step is `roadmap`, which fills in the starting numbers.

### Step kinds (v1)

| kind | params | Run by |
|---|---|---|
| `template` | `template_game_id`, `template_version`, `selections` | pfsrd2-data-api `POST /templates/apply`, sent the creature as edited so far |
| `set` | `target` (path with lab-ids), `value` | 521-engine |
| `bonus` | `target`, `amount`, `on` = `value` or `roll`, `note?` | 521-engine |
| `add` / `remove` | `section`, `item` (catalog ref or hand-written) | 521-engine |
| `training` | `skill` or `perception`, `rank` | 521-engine |
| `level` | `to`, `mode` = `keep` or `move` (§3) | 521-engine with the by-level tables |
| `roadmap` | `road_map`, `toughness`, `level` | 521-engine with the by-level tables |

- **`template` keeps the shape EB already writes.** `template_game_id` sits at the top level of the Mod, beside `kind`, as `monsterRef.js` and EB-api do today and as lets-roll's `ResolvedCreature.template_ids` reads it. A Lab ref made only of template steps is therefore an ordinary EB derived ref.
- New kinds are new `kind` values, and old steps keep their `v`. Mod elements are open, so EB and PT pass Lab steps through unread (content-ref.md).

## 2. Replay runs on the server, and the state between steps is pfsrd2 JSON

- **The state between steps is a pfsrd2-shaped creature document.**
  - Template steps POST it to the data API's `/templates/apply` and take the result.
  - Engine steps convert it into 521-engine's creature model (3ws6.1's converter), apply the change, and serialize it back.
  - So the converter must round-trip exactly. 3ws6.1 already requires it to reproduce every published number.
- **The Lab API is authoritative.** It replays on every write and stores `json` and `read_level`. API clients get the same result as the screen, with no client-side maths.
  - The SPA runs the same engine locally for instant feedback, and then shows the server's result.
  - The Go API runs 521-engine through [goja](https://github.com/dop251/goja) (MIT, actively maintained, pure Go), so the service stays in Go (TEAM.md). The engine is zero-dependency JS, so it should run there.
  - The spike that proves it runs under goja is the first task in h1hn.4. If it fails, the fallback is a Node Lambda for replay only, which needs Devon's OK under the Go default.
  - The SPA's CSP rule (no `unsafe-eval`) is unaffected, because goja is server-side.
- **Cost.** Replaying a template step is one HTTP call, and templates are few per creature. Replay is incremental: the API caches each step's output state keyed by a hash of (base, steps up to it), so a change at step *n* replays from *n*.

## 3. Level

- **Two levels:**
  - `level` is the level the GM accepts and the one on the stat block. A catalog creature starts at its printed level, and a scratch creature at its road map's level.
  - `read_level` is what the numbers read as (the design's formula), and it's advisory.
  - When they drift apart, the Lab offers to change `level`. It never blocks.
- **Changing level is a `level` step with a mode.**
  - `keep`: the numbers stay and their parts are re-explained, so some bonus becomes level and training can change with it.
  - `move`: each number moves by the by-level table difference (NPC Core p. 228).
- **HP from Con** uses `level` at the point of that step plus elite's increase, so replay can't loop.
- **The encounter budget uses `level`.** Recommended; it's a decision for Devon, and the design marks it still to settle. That's the level the GM accepted and the one printed on the block. The same rule covers catalog creatures (printed level ± elite/weak), and EB needs no level maths of its own. `read_level` rides along for display.

## 4. Training

Skills and Perception carry a `rank` (untrained, trained, expert, master, legendary). It defaults to what Monster Core p. 7 calls usual for the level, and the GM sets it with a `training` step. The rank is part of the number's parts, so a `level` step with `keep` can change it.

## 5. Library and API

- **DynamoDB, one table:** `LABCREATURE#<id>`, with a listing copy at `pk=LAB#<sub>`. Owner checks use the token's `sub`.
- **Routes:**
  - `GET/POST /creatures`; `GET/PATCH/DELETE /creatures/{id}`;
  - `POST /creatures/{id}/steps` (append); `PATCH /creatures/{id}/steps/{step}` (switch, edit, reorder); `DELETE …/steps/{step}`;
  - `GET /creatures/{id}/replay?until=<step>` (before and after, for the stack view);
  - `GET /creatures/{id}/ref` (the EB hand-off, §6).
  - Every write replays and returns the creature. Saves happen as you change: there's no Save.
- **Scopes:** `ml.read` and `ml.write` for user tokens and PATs (public-api.md; added to auth-service's `userScopeApps`, h1hn.3). There's an OpenAPI spec.
- **Public and community:** the flag is stored but not exposed until h1hn.8 (licensing) and h1hn.9 (community rules) are decided.

## 6. Hand-off to Encounter Builder

- **An altered creature** goes as a derived ContentRef: `{base, modifications: <steps that are on>, json, level}`. The steps are Mods, as above. Steps that are off aren't sent.
- **A scratch creature** goes as fully custom `{json}` (content-ref.md, "Fully custom blocks"). The Lab keeps the recipe, and the ref carries a `lab` link (`lab:{id}` inside json, which the display library ignores) so EB can offer "open in Lab".
- **EB** places either one with the existing picker and budgets with the block's level (§3).
- **lets-roll's push:**
  - A derived ref whose Mods are all `template` keeps today's path: the data API applies the templates and is authoritative for name and HP.
  - A derived ref with any other kind takes name and max HP from `json`, the same as fully custom refs (giow). Today ResolvedCreature would apply only the template Mods and push the wrong HP for, say, a Con change.
  - That's h1hn.7's lets-roll part.

## 7. Not in v1

Treasure Lab, hazards and vehicles; troops and mythic creatures; templates other than those the data API encodes (the picker says which are partial); in-play conditions and spells (Let's Roll); choices inside a template are shown, not offered (the engine already accepts them).

## Decisions for Devon

1. **Encounter budget level.** Recommended: the GM's accepted level, the one on the block. Alternative: the level the numbers read as. That's more automatic, but the budget then changes as you type, and it can disagree with the printed level on the block.
2. **Replay engine runtime.** Recommended: Go with goja (one language, per TEAM.md). Only if the spike fails: a Node Lambda for replay. This is asked only if the spike fails.

Open and not blocking the alpha: licensing (h1hn.8), community-library rules (h1hn.9), and the weights in the level formula.
