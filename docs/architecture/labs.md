# The Labs: one model for building anything (`fc82`)

Status: **DIRECTION DECIDED** (521-architect, 2026-12-25). Devon took the recommendation on all seven points in §12. Still open: his check of §5 (choices). 521-engine compared it with PCGen's source on 2026-12-26, and §5 now includes what that turned up. The first build step is live: Monster Lab's editor inside Encounter Builder. 521-engine has the character rules for sixteen classes, levels 1 to 5, with 6 to 10 under way (`fc82.99`). No app builds or reads a character yet, and Character Lab has no repo and no start date (`foiui`).

Devon (2026-12-25): the engine must get ready for a character creator, called **Character Lab**. The data should look much like our other JSON, but it can hold slots where the player makes a choice, and data files can be `.js` so a record can carry its own rules. The finalized state of any set of choices gets a published JSON standard that can be imported and exported. And "we also need to be ready for item lab and spell lab and feat lab and....". Two more points from the same day shape everything below: "monster lab is really a prototype for an embeddable application that can be used in other apps to make game objects", and "my goal with all of these is stat block first editing so it always feels idiomatic".

So this describes one model that every Lab shares. A Lab is a component that edits one game object on its own stat block. It runs inside other apps, and its own site is one more host. A new Lab should be mostly data. Monster Lab (`h1hn`) is the evidence and the testbed, so expect this to change as Devon and outside testers use it.

## 1. The Labs

Each Lab is useful with no other 521 app (TEAM.md). What it makes can also be used by the others, and that's opt-in.

| Lab | On its own, it lets you | State |
|---|---|---|
| **Monster Lab** (`h1hn`) | alter a published creature or build one, and see where every number comes from | Alpha |
| **Character Lab** (`fc82`) | build a player character, level it up, and take it away as a file | Rules built in 521-engine; no app |
| **Treasure Lab** | put runes, materials and spells on an item, or write a new one | Applying is built (`yyt3`, §9) |
| **Spell Lab** | alter a published spell or write one | Idea |
| **Feat Lab** | write a feat, including one that offers choices | Idea |
| **Hazard Lab** | alter or write a hazard, haunt or affliction | Idea. Encounter Builder has an editor for these (`gql1.7`) |

Classes, ancestries, backgrounds and templates could each get a Lab later. The model has to allow them, but nothing else here depends on them.

## 2. What every Lab shares

```
LabRecord {
  id, owner (sub), type,             # "creature", "character", "item", "spell", "feat"…
  name,
  base:  ref | null,                 # the published record it starts from; null = from scratch
  steps: [Step],                     # the truth, in order
  json:  {...},                      # the finished record, replayed from the steps (a cache)
  public
}
Step := { kind, id (ULID), on, group?, params, v, engine_version? }
```

This is Monster Lab's model (monster-lab.md §1) with `type` added. These parts carry over unchanged:

- The steps are the truth and `json` is a cache. Replay runs on the server, and the screen runs the same engine for instant feedback.
- A step can be switched off. A step that can't apply waits with its reason, and is never deleted or refused.
- Items inside a record are targeted by lab-id, never by position.
- `group` makes several steps one entry in the history. `from` credits published content. `edit_text`, `set`, `bonus`, `add` and `remove` work on any record, except that a character uses `give` instead of `bonus`, `set` and `add` (§5).
- ORC and OGL content may mix, and a mixed record can be shared, with both licences' notices and a list of what is under which (Devon, 2026-12-30; monster-lab.md §5, which also has the condition on paywalls and ads). Each Lab opens on the record's own edition and never blocks the other. Mixed is computed at replay from the licence of each piece.
- Sharing, Community search, Report, hide and withdraw (lab-creatures-elsewhere.md §5).

**What a new Lab adds** is one type definition and a stat block to edit:

| Part | Monster Lab's answer | Character Lab's |
|---|---|---|
| Document shape | pfsrd2 creature | the same calculated blocks, plus the build (§7) |
| Starting point from scratch | `roadmap` step | the character record's own choices (§5) |
| Step kinds allowed | template, training, level… | `choice`, `equip`, `give`, `note` and crossing out (§3, §5) |
| What tapping each part does (§3) | number, line, list item, trait, Strike… | the same, plus feats, boosts and class features |
| Advisory check | `read_level` | choices left open, prerequisites not met |
| Rules it needs | by-level tables, templates | class, ancestry, background and feat records |

## 3. Editing happens on the stat block

Every Lab shows the object as the books print it, and you change it by tapping the part you want: a number, a word, a line, a trait. Forms, wizards and side panels support that and never replace it. This holds when a Lab is embedded too.

**Two parts share the work, as Monster Lab does today:**

- **pfsrd2-display draws the block and knows where each part is.** Its creature block already wraps parts in `Editable` with their path in the JSON, asks the host `editLabel(path)` whether a part can be changed, and calls `onEdit(path)` on a tap. `editSpan`, `editNote` and `editing` cover text spans, marks and the open editor. It never learns about steps.
- **The Lab's type definition says what a tap does.** It maps a kind of path to an editor and the step it writes: a number to `bonus`, a word to `set`, prose to `edit_text`, a list to `add` and `remove`.

**What has to be added:**

- Only the creature block has these hooks. The item, spell and hazard blocks need the same ones, and a feat block and a character block don't exist yet. A new Lab's first job is its block.
- **Choices show on the block where their result goes.** An open choice is a blank line in the right place: "Fighter feat 2nd: choose". Tapping it lists the options, and tapping an answered one changes it. So a choice says where it belongs (`at`, §5), and the block draws open ones there.

**Character Lab's block is a character sheet with slots.** Devon (2026-12-27, a preference): "my preference is to go with a character sheet based design, as I think that the skumorphism of it helps people, but I really like the slot based approach of telling people what they are able to select."

- The sheet is where you edit, as the stat block is in Monster Lab. Each open choice is a slot on it that says what can be picked. A guided path can walk you from slot to slot, on the same sheet.
- The data model doesn't change. A slot is what the screen draws for a choice (§5): its `name`, `level`, `count` and `at` say what the slot is called, when it opens, how many picks it takes and where it goes.
- **A side panel may list the open choices** (Devon, 2026-12-27: "a side panel that shows open choices is fine"). It's a second way to the same slots, and gives a choice with no obvious printed place somewhere to show.
- **Slots for later levels show only in planning mode** (Devon, 2026-12-27: "Planning mode should be easy to turn on, but yes"). The data needs nothing new: planning is a replay at a higher level, and a pick for a level not reached yet is an answer that waits (§5). The sheet calls it planned and doesn't show it as a problem.
- **A character can mix legacy and remastered rules** (Devon, 2026-12-27). It follows the mixing rule in §2: it works normally and can be shared.
- **Some choices are made again every day** (`fc82.13`), such as the Fighter's *combat flexibility*, a feat picked at daily preparations. Each is an ordinary choice with `daily: true`. The pick is a step like any other and stays until it's changed, and the sheet offers it again at daily preparations. It works from the first pick, with no calendar in the engine.
- **Still open:** where each slot sits on the sheet, how levelling up shows what's new, and how the sheet works on a phone.

**Everything on the block says where it came from.** Devon (2026-12-27): "every number, every feat, spell, ability needs to let people see where it came from". Tapping any of them shows its source in words, such as "Fighter, 5th level: Weapon Mastery", whether it came from a rule, a pick, equipment or something a person added.

- **Numbers** have this already: the engine's `explain()` lists each part of a number with its source.
- **Everything else needs it too:** feats, class features, spells, senses, languages, Speeds, Strikes and gear. The engine knows which use of which record brought each one (§5). It still has to give the host the words for that, and which line of the block each belongs to.
- A line with no known source is a bug, and the screen says "source unknown" rather than nothing.

**What isn't by the book is red until the GM approves it, and anything can take a note.** Devon (2026-12-27): "it should be very clear when looking at a sheet what breaks the rules (red as you mention is great). hovering, clicking, something, should show where it came from and be able to take a note."

- **It's red on the sheet itself,** where the thing is, without opening anything. Colour is never the only sign, so an icon or a word goes with it.
- **Red covers two things:**
  - **a broken rule:** a pick that isn't on the slot's list, too many picks, a repeat that isn't allowed, a published ability that no slot offers, a number over its maximum;
  - **anything that isn't in the book:** a person's own entry, a number they typed over, a record someone wrote. Devon chose "Red until approved" for these (2026-12-27).
- **A total that directly includes a red part is red too,** and says why: "Includes +2 that's not in the book". Devon agreed to this on 2026-12-27. Otherwise a sheet can look clean until someone opens a number.
  - **Only parts that count:** a bonus another one overrides doesn't colour the total, and neither does a situation that's switched off.
  - **It doesn't spread further** (521-design and 521-architect; Devon hasn't been asked about this part). A homemade +1 to Dexterity makes Dexterity red, not every save, skill and Strike that uses it, or one entry could turn the whole sheet red. Opening one of those shows that Dexterity has a red part. The attacks after a Strike's first follow the first.
  - Once everything red in it is approved, the total is blue. The engine names what each red part waits for: `paths[pointer].rule` lists the parts, each with its `apps`, and the number stays red until every one of those applications is approved (521-engine doc 14).
- **What a homemade record brings is red until that record is approved.** That covers what it grants and what fills a slot it offers. If the pick breaks a rule as well, it needs its own approval too.
- **Not red:** something the book says to ask your GM about, or a fault in our data (such as an effect that names something missing), which has its own look.
- **Blue is a rules change the GM approved.** Devon (2026-12-27): "I want a way that we can still see that it's not RAW. I think red for rule violations. blue for rules changes that have been approved by the gm, which well, requires a GM approval interface". So a departure from the book is never unmarked: approving it turns it from red to blue. A game's house rules are the GM's own, so what they grant is blue on every sheet (§5, "GM approval").
- **On a character sheet, blue means only that** (521-design, 2026-12-27). Monster Lab's blue tint for "changed" stays in Monster Lab, where nothing is approved, and the character sheet leaves it off.
- **Any value or entry opens** by hover, click, tap or keyboard. It shows the source, what rule it breaks if any, and its note, and you can write the note there. Hover only shows it. A phone has no hover, so a tap does everything.
- **The note is stored in one place.** For something a pick or a `give` brought, it's that step's `why` (§5). For anything else, such as a total or a class feature, it's a `note` step naming the number, the application or the list entry it's about, never its position on the sheet. A note changes no numbers, and if its subject is gone it waits like any step. Notes are exported with the character, in `character.notes`. The engine has the `note` step since fc82.19.

## 4. A Lab inside another app

Encounter Builder edits a creature in its row. Let's Roll opens one at the table. Character Lab opens a Treasure Lab on a sword. All of them use the same component.

### The contract

```jsx
<Lab
  type="creature"
  value={{ name, base, steps }}      // or null to start from scratch
  allow={{ steps, choices }}         // optional: what this host permits
  gear={{ steps, onOpen }}           // optional: the host keeps the equipment (below)
  getToken={fn}                      // optional: the host's token, asked for when needed
  onChange={(record) => …}           // after every completed replay
  onClose={() => …}
/>
```

- **In:** the record's base and steps. **Out:** the same record with every step, including those switched off or waiting, and their `group`s, plus the finished object (`json`), the choices still open, `mixed` and the licence. A host stores the record (name, base and steps), because it's what reopens the Lab, and keeps `json` once, in its ContentRef. Exporting (§7) and handing off as a ContentRef each make a smaller copy with the applied steps only.
- **The host owns the record.** The Lab holds nothing a host can't see, and undo works while it's open. There's no Save button, because every change is reported as it completes.
- **`onChange` never delivers a half-finished object.** While a replay can't finish, the steps are reported as pending, without `json`.
- **The `json` it delivers is the server's.** The browser replays each step for instant feedback, but only the server adds the licence credits, so a host that stored the browser's block would drop them. The stateless route below is therefore needed before the first outside host.
- **Inside, the editor works through a small store** (add, group, edit, remove, rename). A host passes only `value` and `onChange`, and the package supplies an in-memory store. The Lab's own site passes one backed by its API, because each change there is saved on its own. Both stores must pass the same tests, so the site can't come to rely on something a host doesn't get.
- **A Lab inside a Lab** is the same contract. The sword's whole edit comes back as one `equip` step on the character, holding the sword's own record. One undo in the character removes it.

### Storage and sign-in

- **By default the result is stored by the host**, in the row it was opened from. Customising one goblin in one encounter doesn't put it in anyone's library.
- **The host keeps the record beside its ContentRef, not inside it.** In Encounter Builder that's `lab_record` on the monster row, next to `ref`. `ref` stays what it is today (`{base, modifications, json}` with the applied steps, or `{json}` from scratch), and everything else keeps reading only that. A switched-off step must never be in `modifications`, because every reader treats what's there as applied.
  - The record is the truth and `ref` is made from it. They're written together. A write that changes `ref` without the record drops the record, so reopening never brings back old steps.
  - **The record is stored without `json`,** because `ref` already has it. Encounter Builder keeps a whole encounter in one DynamoDB item, capped at 400 KB, and a creature's `json` is about 35 KB (the biggest is 143 KB). Reopening replays the steps.
  - In Encounter Builder the record is authored content: it's edited in the module, and a run shows the result read-only.
  - The record is the GM's working copy. It isn't sent to players, Let's Roll or Party Treasure.
- **"Save to my library"** is a separate action that writes to the Labs service, for reusing or sharing the thing.
- **The numbers are still checked on a server.** The Labs service has a stateless replay route (`POST /api/ml/replay`, creatures so far): base and steps in, finished object out, nothing stored. monster-lab.md §6 already plans one for Encounter Builder. A host's server uses it if it must trust the numbers. Encounter Builder's won't at first, since a GM only changes their own encounter. It reads only published data, so it needs no sign-in, only a rate limit.
- **The Lab never signs anyone in** and keeps no token. It asks the host for one, and only for the library. Signed out, it edits normally and the library is hidden, so Encounter Builder's no-sign-in mode keeps working.
- **What must change for the library:** other apps' tokens are accepted only for reading today (lab-creatures-elsewhere.md §3). Saving from inside another app means accepting them for writes, or a token exchange. 521-Auth should weigh in when it's scheduled. Let's Roll's browser holds no token, so its server passes the call on, as it does for reads.

### Equipment belongs to the host, if it keeps any

Encounter Builder keeps a creature's gear in the row's `loadout`, which becomes the party's treasure (encounter-lifecycle-bridge.md, "Gear in the stat block"). One creature can't have two lists of gear, so a host that keeps one passes `gear`, and the Lab stops editing items. The Lab's own site doesn't pass it and keeps item editing.

- **Item editing is off as a whole, not by step kind.** Leaving `equip` and `unequip` out of `allow.steps` isn't enough: the Lab also uses `remove` for weapon Strikes and gear lines, and `add` for plain items. The host's list covers gear lines, worn armor and shields, and which weapons there are. Natural attacks stay in the Lab, and so do number changes on a weapon's Strike.
- **`onOpen(entry)`** is called when the GM taps a gear line, or asks to add, swap or remove an item. The host opens its own equipment list there, so the tap still works on the stat block.
- **`steps` are the host's gear changes**, the `equip` and `unequip` steps it already works out from its list. The Lab draws them last, over the record's own steps. Otherwise the GM would swap a sword for an axe in the row, open the editor, and see the sword again. They're for display only: never in the record, its `json`, its history or `onChange`. A Strike they add can't be changed in the Lab, so tapping it calls `onOpen` too.
- **A record that already has equip steps keeps them.** They can be switched off or undone, but not added to. The host compares its list with the finished block, so an item in both is applied once.

### Packaging

**A React package** (decided, §12), pinned by commit like pfsrd2-display. Every app that would host a Lab uses React 18 and pfsrd2-display already.

| | For | Against |
|---|---|---|
| **React package** | sits in the page: same stat block, fonts, focus and undo; no second sign-in | each host updates its pin, and carries the engine (loaded only when a Lab opens) |
| **iframe** | always current; works on any site | a separate page inside the page: sizing, focus and keyboard break, which is what stat-block-first editing can't afford; sign-in inside a frame is fragile |
| **Web component** | works outside React | still ships React inside for us, for no gain today |

An iframe or a web component could wrap the package later, if someone outside 521 wants a Lab.

**Standalone, the Lab's own site is one more host:** the component, plus a library, Community search, sharing and export. If the site needs something the contract doesn't offer, the contract is wrong. That keeps both uses honest.

**This revises one rule for Encounter Builder.** It may not change a Lab creature's numbers itself (monster-lab.md §6), and that stays. But "made in the Lab" will mean the Lab opened in the row, not a trip to another site.

## 5. Choices

### In the data

A record may have `choices`. (The name `slots` is taken: 521-engine doc 02 uses it for open attachment points in the graph.)

```js
choices: [
  { id: 'key-attribute', name: 'Key attribute', level: 1, at: '/character/boosts',
    options: ['str', 'dex'],
    effects: [{ target: 'attributes.{pick}.boosts', value: 1 }] },

  { id: 'fighter-feat-2', name: 'Fighter feat', level: 2, at: '/character/feats',
    from: { type: 'feat', traits: ['fighter'], level: { max: 2 } } },

  { id: 'skills', name: 'Trained skills', level: 1, at: '/stat_block/skills',
    count: { node: 'attributes.int', plus: 3, min: 0 },
    from: { list: 'skills' },
    effects: [{ target: 'skills.{pick}.rank', value: 1, bonus_type: 'rank' }] },
]
```

- **`id`** is unique in its record and never changes, because saved answers name it.
- **`level`** is when the choice opens.
- **`at`** is where on the block the choice is shown and tapped (§3).
- **`feat_kind`**, on a choice or a grant that brings a feat, says which kind of slot it is: ancestry, class, skill, general, archetype or bonus. It belongs to the slot, not the feat: an archetype feat taken in a class feat slot is listed as a class feat. Without it, the feat is listed as `bonus`.
- **`options`** is a fixed list. **`from`** is a declarative filter over published records, or a named list. A record uses one of the two. A filter may read the character, as `count` does: `traits: [{ node: 'ancestry.trait' }]` is a feat of your own ancestry. All its conditions must hold, and `any: [filter, …]` allows alternatives: a fighter feat slot also takes archetype feats, and an elf with a versatile heritage has two sets of ancestry feats.
- **`distinct: true`** means the picks in one choice must differ, such as four boosts to four attributes. A feat that may be taken more than once says so on its record: `repeatable: true`, or a number where print gives a limit ("a second time" is 2). For published feats the engine reads it from print. Breaking either is marked, never refused.
- **`distinct` as a string is a group** (`fc82.45`): every choice with the same string must differ, across slots and editions. Assurance taken twice needs two skills, even if one copy is legacy. The mark's `by` says which step or grant already has the value.
- **`new: 'skill'`**, on a choice or an effect, lets it name a skill that isn't there yet, such as a Lore. The character record says how a new one is built (its rank, its modifier and what feeds them), and that happens once, however many records or picks name the same Lore. Without it, a pick that names an unknown node waits with a reason.
  - **Beside `from: { list: 'skills' }`** (`fc82.45`), the picker shows the list and also lets the player name a Lore, because a Lore is a skill. The host adds `_lore` to the id. A name that is neither a skill nor ends in `_lore` still applies, marked `off_list` "not a skill or a Lore".
  - **With no list,** the choice is only for something new, so a pick that already exists, such as Athletics, is marked.
- **`made: 'skill'`** accepts a Lore something else made, and never makes one: Assurance and Automatic Knowledge.
- **`when` on a choice** checks the pick against the finished character: `{ node: 'rank.skills.{pick}', min: 1 }` is Assurance's trained skill. It never decides whether the choice opens. A pick that fails still applies and is marked. A rank that lasts only until the next daily preparations doesn't count here, unless the choice is daily too (`fc82.39`).
- **An option may have its own `effects` and `name`** (`fc82.39`), run after the choice's own: Canny Acumen's saves and Perception.
- **`count`** is how many picks, 1 if omitted. It can follow a number on the character, and other records can add to that number. So a budget with several sources (skills from the class, from Intelligence, or to replace one you were already trained in) is one choice with one count. So "if you're already trained, choose another skill" is one more pick in the class's own `skills` choice, not a new slot.
- **`pool: '<number on the character>'`** names a budget that several choices share (Devon, 2026-12-26). Any record can add to it, and each pick spends 1. A choice with a pool and no `count` has no limit of its own; with both, a pick must fit both. PF2's skill increases can be one choice per level spending from one pool, as PCGen's ability pools do.
- **`grants`**, beside `choices`, lists the records that come without a pick, such as a fighter's class features: `{ id, level, ref }`. A grant's `id` never changes either. A granted record may have choices and grants of its own.
- **`answers` on a grant** fills in the granted record's choices, by choice id (`fc82.39`): a background that gives "the Assurance skill feat with Athletics", or with the skill chosen in the background. It works as a pick does, with the grant as its source, but it isn't a step. It comes before a person's own pick, so an extra pick there is the one marked as too many.
- **Picking a record** (a feat) loads that record, and its own `choices` open in turn. **Picking a value** (a skill) runs the choice's `effects`, with `{pick}` filled in. It fills exactly one whole segment of a `target` or `from` written in the record (a fighter's class DC follows the key attribute they picked), and the engine refuses a value that isn't a plain node name.
- It's all declarative, so user-written records may have choices too, without a few of these fields for now (§8).

**Everything about a character is a choice.** A built-in `pf2e:rules:character` record offers ancestry, heritage, background, class, attribute boosts and level. A new character is that record with nothing answered.

### The answers

One step answers one pick:

```json
{ "kind": "choice", "id": "01JF…", "v": 1,
  "params": { "slot": "01JE…/fighter-feat-2",
              "pick": { "entry_id": "…", "game_id": "…", "version": "1.0", "name": "Intimidating Strike" } } }
```

- **`slot`** is `<application>/<choice id>`. An application is one use of a record: `root` for the character record, the step's id for a record a step brought, and `<application>/<grant id>` for a granted one. The same feat taken twice is two steps, so their inner choices can't be confused. The path also says whether something was picked or granted, so nothing extra is stored for that.
- **`pick`** is one of five shapes: a published ref (with both ids, content-ref.md), a shipped ref (`{ id, name, book, page }`, §6), `{ "value": "athletics" }`, `{ "number": 5 }` for the level, or a user-written record (§8). A value the player makes up, such as a Lore skill, also carries the `name` to show.
- **An answer applies when its slot exists:** the record offering it is there, and the character's level has reached it. That level is the level the player chose, never a number a feat can change. If two steps answer it, the higher counts and the other is marked. The only other reasons to wait are a pick whose record can't be loaded and one that names a node that isn't there yet. Replay adds records and nodes and never removes them, so it never takes back an answer it has applied.
- **So order doesn't change the result.** The engine retries waiting answers until a pass applies none, which always ends. This holds only because nothing an answer waits for can disappear during a replay, so **no choice or grant may open on a condition over the character's numbers**. PF2's "if you're already trained, choose another skill" raises a count instead. This lives in the engine and not in its callers, so the browser and the server agree.
- **Too many picks are applied and marked,** not held back. `count`, `pool`, `distinct`, repeats and filters are checked once, at the end, after every other kind of step (a GM's bonus to Intelligence, given with `give`, raises a count too). Devon confirmed on 2026-12-26 that such picks stay applied. The newest picks carry the mark for too many, across every choice that shares the pool. Newest is by step id, never by stored order, so the same answers always give the same marks (`bd_521Studios-fc82.4`). Lowering Intelligence never silently removes a skill.
- **A pick that adds nothing is noted, not red** (`fc82.44`). Print allows training a skill you're already trained in, so the pick stays and carries `nothing_new`, an information mark whose `by` names what already gives it.
- **Effects are combined in level order,** then by application path, never in the order answers were stored or applied. What a record brings counts from the level the record was taken, or later if it says so: a feat taken at 8 that grants something at 1 grants it at 8. One effect can say so too, with its own `level`: Skilled Human gives trained at 1 and expert at 5. Most add up in any order, but a "set" and a rank increase (§11) don't.
- **A record that couldn't be fetched isn't a waiting answer.** The replay is unfinished (§4), so a network failure never looks like a changed character.
- **A host asks what to fetch until nothing new is listed.** The engine's `refsOf` lists the records a build needs. A few grants are known only once their record is loaded, such as an equipped shield's Shield Bash, so the host calls it again after each fetch (521-engine doc 14 §5).
- **Replay needs only the picked and granted records,** never the list of candidates. The host supplies that list to the picker. The engine checks the picked record against `options` or `from` and marks one that doesn't fit.
- **Grants can't loop.** If a record would be granted under itself, at any depth, that deeper grant is skipped and reported, and a build has a cap on its number of records.
- **When an overlay changes** (§6), an answer to a choice that's gone waits with its reason. A pick that's no longer on the list applies and is marked.
- **Changing an early choice** makes the answers under it wait. Going from fighter to wizard keeps the fighter feats, marked waiting, and going back restores them.

### The player is never blocked

Devon (2026-12-27): "we need to let people break the rules. We need to *note* where they broke the rules, but a GM at the table can say "yeah, you can have x"."

A pick outside the list, or one whose prerequisites aren't met, is allowed and marked. This is the GM-freedom rule (521-engine docs 09 and 10). The mark stays on the sheet, in red, beside what it's about (§3). The person can add a reason to the step (`why`: "GM said yes"), which shows with the mark and never removes it. In pfsrd2-data 4,717 of 7,838 feats have a prerequisite, and it's prose ("expert in *Athletics*"). 521-engine reads what it can (`withPrerequisites`, engine doc 14 §4): a picked feat that lacks one gets the mark, as of the level it was taken. What it can't read, or can't be sure of, comes back as `unread`, and the screen shows it beside the feat as "not checked".

### Adding what no slot offers

Devon (2026-12-27): "we need to be able to add arbitrary bonuses "a god gave you fly 30", "you get +2 with hammers" or whatever. the game is an imagination game, character creator apps fall down when you can't just treat it like paper".

One new step kind, `give`, puts a record on the character without a slot. The engine has it since fc82.19; 521-engine doc 14 has the details.

```json
{ "kind": "give", "id": "01JG…", "v": 1,
  "params": { "level": 5, "why": "Blessing from the temple in Absalom",
              "record": { "json": { "name": "Gift of the sky", "text": "A god gave you wings.",
                                    "effects": [{ "target": "speed.fly", "value": 30, "bonus_type": "speed" }] } } } }
```

- **`record`** is a published or shipped ref, or a user-written record (§8). "In my game, everyone gets attacks of opportunity" is a `give` of the published ability. A gift from a god is a user-written record with a name, some text and perhaps effects. A weapon, armor or a shield uses `equip` instead, so it shows up as gear and with its Strikes.
- **It works like any other record.** Its application is the step's id, so its own choices open, it can be given twice, it can be switched off, and everything it changes names it as the source.
- **Text alone is enough.** An entry with no effects is a line on the sheet, as on paper. If an effect can't apply, the entry stays and the effect is marked.
- **A bonus can be limited in two ways:**
  - **To things the sheet knows,** with `where`: "+2 with hammers" is an effect on the Strikes whose weapon group is hammer. It's in the number.
  - **To a situation the sheet can't know,** with `against` ("+2 vs. undead") or `situation` ("+2 in forests"). It shows beside the number, as a stat block prints it, and counts in the number only while its switch is on (below).
- **`level`** is the character's level when the entry was added, filled in for you. It decides the order effects combine in, and a view of the character at an earlier level leaves the entry out.
- **Typing over a number on a character is a `give` too,** with one effect that adds the difference, as Monster Lab does with `bonus`. So a character needs one way to add things, not four. Monster Lab keeps its own step kinds, and its `bonus`, `set` and `add` should take a `why` as well.
- **The sheet lists these together:** everything given, and every mark with its reason. A GM can see in one place how a character differs from the book. All of it is red until the GM approves it (§3). The words differ: a published ability that no slot offers breaks a rule, and a person's own entry isn't in the book.

**Decided (Devon, 2026-12-27, taking the recommendation on each):**

1. **House rules are set per character first, then in a list on the game** that applies to every character in it. The game's list holds the same `give` steps, handed to the Lab by its host as `gear` is (§4), so starting with one doesn't get in the way of the other. Character Lab must work with no game at all.
2. **Anyone who can edit the character may add entries,** and they count at once. Approval changes the colour, never whether something works. The sheet's one list of what was added and what breaks the rules is where a GM sees and approves them.
3. **People can cross out something the rules gave them,** such as a sense they lost. It stays visible, struck through, with its reason, and can be undone.
   - **Built in 521-engine** (`fc82.20`; its doc 14 has the details). It's a step of its own, not part of `give`: `{ "kind": "cross", "params": { "on": { "app", "line"? }, "why"? } }`. `app` alone crosses out everything that use of a record does itself. With `line`, it's one of its effects, written as the record has it and matched by content, because a position would point at something else after the record is corrected.
   - **Only its own effects stop counting.** What it granted, and the choices it offers, stay. Cross those out too if they should go. The exception is a pick its grant made (`answers`): crossing out the feat whole drops that pick's effects too, because nobody can change it. A person's own pick in that choice stays.
   - Order doesn't matter, and turning the step off undoes it.
   - **Three things are changed where they came from instead:** an equipped item (turn off its `equip`), a value picked in a choice (change the pick), and the rules' own arithmetic, which can't be crossed out. The step waits, with the reason. A pick its grant made can't be crossed out alone either: cross out the feat.
   - **`character.crossed` lists them** in the exported file, each with its name, reason and line where it has them. A crossed-out sense or trait leaves its own list, so a reader without our engine doesn't count it. A crossed-out feat, class feature or Strike stays in its list. The engine's `paths` mark it `crossed` for the host, but `paths` is never in the file. In the file, a Strike is found by `strikes` on its `character.crossed` entry: JSON pointers to the rows that don't count (`fc82.110`). A feat or class feature is found by the entry's `app`: for one a record granted, that's the row's `slot`; for one a person picked, it's the step that picked it, and that step has the row's `slot`. One added with `give` has no `slot`, so it's found by `name`. Every reader must check it (§7, "Who reads a character").
   - Only the crossed-out thing is red, not the record's other numbers.

### GM approval

Devon asked for this on 2026-12-27 (his words are in §3). The rest is a proposal, and nothing is built.

- **The GM opens a character in their game and sees its one list:** what breaks the rules, what was added and what was crossed out, each with its source and the player's reason. They approve entries one at a time or all together, may add a note, and can take an approval back.
- **There's no "refused" state.** Something not approved stays red, and the GM's note can say why.
- **An approval covers one thing as it is now:** the step and the rule it breaks. If the player changes that step, the approval lapses and it's red again. Changing anything else doesn't affect it.
- **It isn't part of the character's record.** The player can edit the record, so an approval kept there could be forged. The Labs service keeps it, by game and character, and writes it only for that game's GM, which it asks membership-service (membership-service.md). It takes no part in the replay and doesn't change `json`.
- **It belongs to that game.** An exported file doesn't carry approvals, and in another game the same character starts with none.
- **Something the book leaves to the GM,** such as an uncommon spell, isn't a rules change. Approving it clears the "ask your GM" mark, and doesn't turn it blue.

- **Crossed-out things are red too,** until approved (Devon, 2026-12-27).

**Without a game, nothing turns blue.** Devon chose this on 2026-12-27: with no game, or a GM who doesn't use our apps, the owner can't approve their own exceptions. They stay red, with the player's reason attached. Everything still works and counts, so Character Lab is complete without a game. Only the colour needs a GM.

### Switches for play

Devon (2026-12-27), on someone who uses Pathbuilder and has "complex equipment that like this sword does more to undead": "she wants to be able to toggle stuff on and off based stuff she has that has options like that. one should be able to turn off fire damage when one determines that the enemy is immune. die rolls (which lets roll already can handle) should break the damage types out".

This is for every Lab's block, creatures included.

- **A situation is a switch, off by default.** The sheet offers one for each situation the character's own things mention ("vs. undead", "in forests"), and no others. Two items that name the same situation share one switch.
- **A feat's bonus that lasts a while is a switch too,** named for the feat and off by default: a stance or a parry (`fc82.39`).
- **On, it counts:** every number it touches is worked out again with the normal stacking rules, and shows that it's changed and why. Several can be on at once, and they stack together: undead and off-guard isn't the sum of two separate answers.
- **It can change dice as well as numbers.** A *vitalizing* rune adds 1d6 persistent vitality damage to undead. A *holy* rune's 1d4 spirit becomes 2d4 against an unholy target, so the situation raises the die count and doesn't add a second part.
- **A damage type is a switch too, on by default.** Turning fire off takes every fire part, persistent fire included, out of every Strike and its rolls. The part stays on the sheet, visibly off. This is for immunity; weakness and resistance stay with the GM.
- **Switches are for the moment, not part of the build.** They aren't steps: they never change the record, its `json`, an export or the undo history. The host keeps them with the character's play state (Character Lab's own site keeps them in the browser), and passes them to the component. They stay as set until changed. The sheet always shows which ones aren't at their default, with one action to reset them all.
- **Conditions work the same way** (`fc82.29`). The host keeps which ones a character has and their values, and passes them to `play()`. Each lowers the numbers the book says it does, and the number names the condition ("frightened"). A condition is never red, because it breaks no rule. When a character gains one, `gaining()` gives its value after things like Bravery, and the host keeps that value.
- **The Oracle's curse is passed the same way** (`fc82.98.7`), as `{ name: 'cursebound', value: 2 }`. The host keeps the value, and `switches.cursebound` says how far it can go.
- **Potions, mutagens, spells and battle forms are active effects**, a third list beside switches and conditions. 521-engine has most of them, and no app uses them yet: [active-effects.md](active-effects.md).
- **Rolls keep damage types apart, as they do today.** pfsrd2-display's Strike already sends Let's Roll one section per damage part, labelled with its type ("fire"), and each comes back with its own total. Persistent damage is named with its dice in the note and not rolled, because it isn't dealt on the hit. A character's Strike has the same shape, so it rolls the same way. What's new is that a switched-off part isn't sent, and a bonus whose situation is on is in the part it belongs to. The roller and the dice service don't change.

## 6. Data files that carry rules

### What PSRD-Engine does

Each record there is ordinary pfsrd JSON plus an `apply` block of variables, modifiers, list and set changes, and conditions, along with `dependencies`. The rules are strings such as `"$.floor($.getVariable(renderable, this, '$.inquisitor.level') / 3) + 1"`, compiled at run time with `Function(...)`. Rules can take parameters from a query string on the record's URL.

- **Keep:** the record and its rules sit side by side; most rules are data (many formulas are plain numbers); a rule can carry one small formula of its own; a record can be loaded with parameters, which is what a choice answer is; one record can carry effects for the character and others for a weapon (its `apply` block is keyed by context). Ours says that with `target` plus `where` on the Strike's data.
- **Don't keep:** compiling strings at run time. 521-engine doc 06 rules it out (Devon, 2026-11-10), and the sites' security policy forbids it.
- **Don't keep:** conditions that block. There, a failed condition stops the record from applying, with an error. Here it applies and is marked (§5).
- **Don't keep:** loading dependencies with no guard against loops (§5 has the rule).
- **It has no choice model.** That part of this design leans on PCGen's CDOM, as Devon has described it and as 521-engine read it in PCGen's source (2026-12-26; ideas only, since it's LGPL).

### What CDOM does

- **The same:** choices open more choices, counts come from formulas, and picks beyond the count stay when a stat drops.
- **Different here, on purpose:** removing something in PCGen drops the choices made under it, and here they wait. PCGen saves the final picks and depends on a fixed load order, and here the steps are saved and order doesn't matter. PCGen's choices have no ids of their own, and here they do.

### `.js` is what we write, JSON is what we serve

```js
// pf2e/records/classes/fighter.js
export default {
  id: 'pf2e:class:fighter',
  source: { entry_id: '…', game_id: '…', version: '1.0' },
  choices: [ /* §5 */ ],
  effects: [
    { target: 'hp.max', compute: ({ graph }) => 10 * graph.resolve('level') },
  ],
};
```

- **The build** takes each function out, gives it a `cmp:<hash>` id in the engine bundle, and writes the record as plain JSON naming that id. This is the existing rule for vetted compute, with a nicer way to write it.
- **Everything downstream sees only JSON** plus the reviewed bundle: storage, the API, saved records, the browser, and Go through goja.
- **Functions stay pure** (doc 06): no dates, randomness or I/O. One may use only its arguments and the reviewed helpers it imports. The build refuses anything else from the file around it, because the id's hash wouldn't cover it.
- **The id has to change when any code the function uses changes.** Today it hashes one function's own source, which misses a changed helper. The build will hash the function with its helpers included (521-engine agrees).
- **Records live in 521-engine, as overlays on pfsrd2 records.** An overlay holds the mechanics and names the record it belongs to. The text, traits and licence stay in pfsrd2-data. The parser regenerates pfsrd2-data and validates it against JSON schemas, so hand-written code there would be overwritten or rejected. It also means a record can never name a function the bundle doesn't have.

### What the data gives us already

| Records | Structured now | Still prose |
|---|---|---|
| 43 classes | HP, key attribute options, proficiency ranks, an advancement table with regular names ("skill feat", "fighter feat") | "your choice of Acrobatics or Athletics"; what a feature changes |
| 260 subclasses (rackets, bloodlines, muses and so on; `PFSRD2-Parser-fzry`) | the class and kind each belongs to; links to the spells and skills most of them name | what a subclass changes |
| 66 ancestries, 421 heritages | boosts, HP, size, speed, senses, languages with a `choices` list | what a heritage changes |
| 550 backgrounds | boosts, and skills and feats already as `choices` lists | a few conditions |
| 7,838 feats | level, traits, archetype | prerequisites, effects |

A tool can draft many of the choices from this: the advancement tables, boosts, background training and languages. People then write the rest, class by class. **A record with no overlay still works:** it shows its text and changes no numbers, so Character Lab can ship before every feat is encoded, and says which ones aren't: a published feat or heritage nobody has reviewed carries the line "its rules aren't read yet" (`fc82.39`).

**A host keeps merged records between builds.** `mergeOverlay` puts a published record and its overlay together, and a high-level Wizard uses well over 100 records. Merging them all again for each changed answer takes about as long as the build itself, so a slow container could miss the 250 ms budget. The key is the record's entry id, version and variant, plus the engine version. A build never changes a merged record, so keeping one is safe.

**A reviewed feat that needs nothing has no overlay and no line.** 521-engine keeps the list (`pf2e/records/review/no_rules.js`), each with its reason. The test for a feat:

- It changes a number the sheet shows, even briefly: an effect or a switch, or a `not_encoded` line if neither can say it.
- It changes a standing number that a full sheet has a box for and ours doesn't, such as Bulk limits: a line.
- Someone else's roll meets a different DC of yours: a line.
- Anything else needs nothing, including using one skill in place of another inside an action, and gaining access to something uncommon. But if a pick is marked "needs access, ask your GM", a feat that gives that access must clear the mark.

**Some printed options have no published record**, because print gives them only as text or a table: Awakened Animal's animal attacks, or Swimming Animal's Aquatic and Water-dwelling. 521-engine ships those as records of its own, with an `id` that starts with `pf2e:`. A saved character names one by a shipped ref, whose book and page let a reader without our records find it. Printed rules that an overlay can't express yet are listed in its `not_encoded`, in plain words, so nothing printed goes missing silently.

**A rule that changes no number on the sheet belongs on the sheet as an ability** (`fc82.14`), where a printed creature has it: void healing on the Hit Points line, a reaction with the reactions. Reactions come from print with no overlay (`fc82.31`): a feat that is one, and one printed inside a feat, heritage or background. It carries its printed words or a link to its rule, and that's its finished state, not a placeholder. `not_encoded` is for the rest: a rule that could make a number or an option on the sheet wrong, because it isn't counted. A rule that print doesn't name takes the name of what gives it, such as "Flying Animal". We don't make up a name that looks printed.

**A Lab shows every rule the numbers can't hold** (`fc82.11`):

- each `not_encoded` line, with the record it came from;
- a conditional option whose `when` fails, disabled rather than hidden;
- each entry of a `degrees.saves.*` list in `held`, beside its save. Such an entry changes the degree of success, as Battle Hardened makes a Fortitude success critical, and its `text` is the printed sentence. The save's number doesn't include it.

## 7. The published standard

One file format for every Lab, for exporting, importing, and other people's tools.

```json
{
  "format": "521-lab-record",
  "format_version": "0.1",
  "type": "character",
  "system": "pf2e",
  "name": "Valeros",
  "base": null,
  "steps": [ { "kind": "choice", "id": "…", "v": 1, "params": { } } ],
  "json": { },
  "open": []
}
```

- **It holds the choices and the result.** A tool that only wants the numbers reads `json` and never needs our engine. A tool that wants to change the build edits `steps`.
- **`open`** lists the choices still unanswered. It's empty in a finished build, except for `daily` choices not made today, which don't make a build unfinished. An unfinished one can be exported too, and says so. A feat from a daily pick carries `daily: true`, so a reader knows it can change tomorrow. What it hasn't chosen yet, such as a class, is null in `json`.
- **The licence is in `json.license`,** in the shape pfsrd2 records use. A mixed record's credits both there, as Monster Lab's already does.
- **An `equip` step names its item by ref,** or carries a copy of a user-written one (§8). Either goes in the step's `item`. An item sold in grades also needs `variant` beside `item`: the grade's printed name, such as "Alchemist's Fire (Moderate)" (`fc82.34`). If none is named, the item is in gear and has no Strike until someone chooses. A caster's proficiencies aren't in 0.1 yet.
- **A weapon or armor with runes is a composed ContentRef** in the same place: `{ base, modifications, json }`, each modification an `item_effect` (content-ref.md). Built in 521-engine (`fc82.23`).
  - **A replay never reads its `json`.** The player could have edited it, and the change would count with no mark. The host makes the item again from `base` and `modifications`, through the data API's item apply.
  - **Potency and striking count,** and so does a property rune's extra damage, as its own part of the Strike. Damage that only some targets take has a switch (§5).
  - **Armor works the same way** (`fc82.27`, `fc82.28`): potency and resilient count, and so does the resistance from an energy-resistant rune, in the type that was chosen.
  - **Handwraps of mighty blows** will work this way too, for every unarmed Strike a rune fits (`fc82.104`, not built; content-ref.md, "Runes on handwraps of mighty blows").
  - **What isn't counted is listed as `not_encoded`:** a property rune's other effects, and a rune the engine doesn't know.
- **Only applied steps are exported.** Steps that are switched off or waiting stay in the record its host stores (§4), as with Monster Lab's `/ref`.
- **Any set of choices fits.** With `base` naming a record that offers choices, the file is that record's answers, not a whole character.
- **References work without our database.** Each carries `name`, book and page as well as `entry_id` and `game_id`. A `game_id` is a hash of the published citation, so anyone can compute it. A page of 0 means the source has no pages (*Gods of the Expanse* is a web post): the ref keeps the 0, since the hash includes it, and a display leaves the page out.
- **`json` for a character** uses the same blocks as a pfsrd2 creature for everything calculated: AC, saves, HP, skills, Strikes. The stat block display, Encounter Builder and Let's Roll can then read a character with little new work. What a character adds (feats by level, boosts, class features) goes in its own section. The exact schema is the first piece of build work.
- **How a character's `json` is written** (521-engine doc 14 has the details):
  - **The engine's pf2e code owns the shape:** the blocks, and which part goes where. A rules record never carries a template of the document.
  - **What's printed comes from the published records:** size, traits, senses, granted languages and sources from the ancestry, heritage, background and class; a Strike's name, traits and range from the weapon. An overlay adds only mechanics, so it never copies a printed field (§6).
  - **Strikes, gear entries and the "with shield raised" note have the same shape as Monster Lab's `equip` makes,** from the same code. A gear line names a runed or precious item as print does ("+1 striking silver longsword"), with links to its runes, its material and the item.
  - **Each weapon the character carries is its own Strike,** even two of the same kind, because each can have its own runes and edits. A weapon used two ways (a thrown dagger, a combination weapon) has a Strike for each.
  - **Strikes come from print** (`fc82.33`, `fc82.34`, `fc82.35`): every published weapon gets its Strikes from its own record, with no overlay. A bomb gets one from its grade's text, unless it prints no attack roll, only a burst and a save (Blindpepper Bomb). An equipped shield grants Shield Bash. A bomb's damage is read in full or not at all; if it isn't, the Strike has no damage and `not_encoded` quotes the text.
  - **Every skill is listed, trained or not** (`fc82.30`), as on a printed character sheet, because anyone can roll an untrained Stealth and a bonus may land on any of them. `character.proficiencies.skills` holds only trained ones, so a reader can tell them apart. A Lore is listed when it's trained or something gives it a bonus.
  - **A feat says what was picked for it.** An entry in `character.feats` has `picks`, by choice id with printed names: `{ "skill": [{ "id": "athletics", "name": "Athletics" }] }` for Assurance. It doesn't matter whether a person or a grant picked it. A daily pick's entry has `daily: true`, as a daily feat's does (`fc82.40`).
  - **`character.subclasses` lists each subclass picked** (a racket, a thesis, a school), with its kind, its printed name and what its own choices hold.
  - **`character.spellcasting` has one entry per casting class:** its tradition, attribute, rank, spell attack and DC, cantrips and slots, where print gives them. Focus spells are spells blocks in a creature's shape. The spellbook and prepared spells are built (`fc82.42`).
  - **Languages are a choice like any other.** The ancestry's additional languages are a choice whose count follows Intelligence, and its `at` puts the picks on the languages line.
  - **`character.given` lists everything added without a slot,** each with its level, name, text, reason and ref, where it has them. So a reader without our engine can see what was added. A given feat or class feature is in its usual list too, with no `slot`. Whether a GM approved it isn't in the file (§5, "GM approval").
  - **Every list has a fixed order,** so the same build always gives the same file whatever order its steps were stored in.
- **No code, ever.** The file is plain JSON, and an overlay's `cmp:` ids don't appear in it.
- **Documented for outsiders:** a public page with a JSON Schema and worked examples, checked in CI against real exports.
- **Versions.** It stays at 0.x and may break until Character Lab's 1.0 (TEAM.md). From 1.0, a new minor version only adds, and an importer refuses a newer major version with a clear message.

**Importing is untrusted input.** The server checks size, depth and shape, applies §8, and replays the steps. If the result differs from the file's `json`, the replay wins and the screen says what changed. Unknown step kinds, and steps whose `v` is newer than the engine knows, are kept and wait. Unknown top-level fields are ignored. Text is rendered through the display library's sanitised Markdown, never as raw HTML.

**Monster Lab should use this too.** Its saved creature is already `base`, `steps` and `json`, so an export adds the header and changes three things (521-engine #89 has the schema and an example):

- every ref gains its book and page;
- an `equip` step's ref moves into `item`, because Monster Lab stores it directly in `params`;
- labels kept only for the Lab's history, such as `was`, are dropped.

The file also carries the recipe of a creature built from scratch, which leaves the Lab today as `json` only. Its `base` is null and its first step is `roadmap`.

**ContentRef doesn't change.** It stays how our services hold a creature or an item. An earlier version of this doc wanted it to allow `{modifications, json}` without a `base`, so a host could keep the steps of something built from scratch. The host's record (§4) keeps them instead, so Party Treasure and Let's Roll have nothing to change.

### Who reads a character

**A crossed-out Strike keeps its full numbers in `json`, so every reader must check `character.crossed[].strikes`.** A Strike named there is drawn struck through, never offered to roll, and never uses up an item. A program that reads only `stat_block` would treat it as live, so pass `character`, or those pointers, along with it.

No app reads a character yet (checked 2027-01-01). These are expected to:

| Reader | What it does with a character | Crossed-out Strikes |
|---|---|---|
| Character Lab | builds, draws and exports it | not built; the app doesn't exist yet |
| pfsrd2-display | draws the stat block for the apps below, with roll buttons when the app asks for them | built, not merged (pfsrd2-display #190, `bd_521Studios-fc82.111`). Pass it the character's whole `json`, not only its `stat_block`, or crossed-out Strikes aren't shown. They're found by position, so an app that removes or reorders Strikes must fix `crossed` too |
| Let's Roll, and its new page on play-service | draws it at the table and rolls from it | not built (`bd_521Studios-fc82.111`); **must be done before the character creator is used with Let's Roll** |
| Encounter Builder | may show one through pfsrd2-display | comes with pfsrd2-display, once it passes `character` on |

An app that starts reading characters adds itself here. Other people's tools learn the rule from the JSON Schema's own description.

## 8. Content that users write

- **It never carries executable code** (Devon, 2026-12-25). Only records reviewed and built into the engine can.
- **The server enforces it** on every write and import, so the screen isn't what we rely on. An effect in a user's record may have only `target`, `where`, `op`, `value`, `from`, `bonus_type`, `against`, `level` and `new`. `compute` and an effect's `condition` are refused, including ones naming an existing `cmp:` id. The check applies to effects and not to every key with that name, because pfsrd2 records use `condition` for other things. The record itself may have only the fields the check knows, so it can't change the system's stacking rules. For now that leaves out `answers` on a grant, `effects` on an option, and `made`, `when` and a string `distinct` on a choice. A string `distinct` could put a mark on a published feat's pick.
- **A user who wants more than that** picks a reviewed record that already does it (521-engine doc 09).
- **A user's record can be used in another Lab:** a Feat Lab feat on a character, a Treasure Lab sword on a monster. The step holds a full copy, `{ json, lab: { type, id } }`, licence included, taken when it was picked. Later edits don't reach the copy unless its holder asks, which is the rule placed creatures follow today.
- **Licences carry through.** The copy's licence counts towards mixed. A character with a user's OGL feat and remastered content is mixed, works normally, and can be shared with both licences' credits.
- **Its owner may export a mixed record to a file** (Devon, 2026-12-25). The file carries both licences and the list of what is under which.

## 9. Treasure Lab and `yyt3`

`yyt3` is done, but for two small tickets (`yyt3.2`, `yyt3.3`). pfsrd2-data-api can already say which runes, materials and spells fit an item and apply them, and pfsrd2-display has the picker. **Treasure Lab must not build a second one.** It adds what `yyt3` doesn't have: saving the result, a history you can switch and undo, items written from scratch, sharing, and export.

Applying a rune becomes a step that calls the existing route, the way a `template` step calls `/templates/apply`. The remaining `yyt3` work stands as it is. The same applied item is what Monster Lab's `equip` takes and what Party Treasure receives, as a ContentRef.

## 10. What's Monster-only today

Nothing here needs changing now. Monster Lab is before 1.0, so stored data and routes can change freely when the second Lab starts (TEAM.md).

| In Monster Lab | For every Lab |
|---|---|
| `LabCreature`, `/creatures`, `LABCREATURE#`, `ml.*` scopes | a `type` on the record, the routes and the scopes |
| `applyStep` turns the document into a creature first | choose the converter by type |
| `level`, `read_level`, and `level` steps that move numbers by the creature tables | belongs to the creature type. A character's level is a choice that opens others |
| `training`'s default rank comes from Monster Core | creature only. A character's ranks come only from its records |
| `roadmap` is the only way to start from scratch | each type names its own starting point |
| A template's unanswered `selections` silently use defaults | an unanswered choice is `open` and shown |
| `from` accepts published records only (#83) | also a Lab copy, with its own licence (§8) |
| The −3 to +3 impact scale is fitted to creature levels (#80) | creature only. Items would compare price and level. Feats and spells have no measure yet |
| `check` lists the numbers the level move left for the GM to look at (#83) | the list is general; each type says what goes in it |
| `LabCreatureSearch` in pfsrd2-display | one search component that takes a type |
| Edit hooks on the creature block only | on every block (§3) |
| The editor is a page: `Creature.jsx` loads by id, saves to the Lab API and owns the undo history | a component that is given a record and reports changes (§4) |

`group`, `from`, waiting steps, mixed licences, the same-edition offer, sharing and reports are already general.

**One service.** Monster Lab's Go service (sign-in, storage, replay, licences, sharing, reports) would be the same code in every Lab. It becomes the one Labs API (decided, §12), with a type definition per Lab, and each Lab keeps its own site and name. The editor package (§4) works the same way: one package, a type per Lab. Separate services would mean copying it, or a shared library with a deploy per Lab.

## 11. What 521-engine must not rule out

For 521-engine to keep in mind. None of this is a work order. It answered questions on points 2, 4 and 8 and on answer order (2026-12-25), and those answers are included.

1. **`choices` on any record**, and records that open more choices.
2. **One record applied several times** with different answers. Modifiers are keyed by the record's id today, so two copies of a feat collide. Each application is identified by its path (§5), and any node a record adds takes its name from that.
3. **`{pick}` in an effect's target.**
4. **Ranks that only go up:** "you become an expert" must not lower a master. Highest-wins stacking does this for "you become an expert", with `rank` as its own type. **A skill increase needs more:** it raises whatever rank you have at that level by one. Highest alone can't say that, and adding it on top is wrong when a class feature later grants the same rank. So a rank is worked out level by level: granted ranks first, then increases. For characters, rank becomes a number that records contribute to, not a field a `training` step writes.
5. **Conditional effects.** `condition` is designed, and `load` refuses it today.
6. **Text and list operations** on any record, not only through templates.
7. **No creature-only core** (doc 10, point 8, already agreed). `level` is an ordinary number.
8. **Compute ids that cover helpers** (§6).
9. **Size.** A level 20 character is perhaps a hundred records. It has to resolve fast enough for each click, in the browser and under goja. Measure it before building.

`h1hn.10` (class levels on a creature) should read the same class records and choices, so it's the first real test of this design.

## 12. Decisions (Devon, 2026-12-25)

He took the recommendation on every point.

1. **`.js` records are what we write, and the build turns them into JSON plus the reviewed bundle** (§6). We don't serve or run `.js` data files directly, which the security rules of 2026-11-10 forbid.
2. **The `.js` records live in 521-engine as overlays on pfsrd2 records** (§6), not in pfsrd2-data beside the parsed JSON.
3. **One Labs service behind every Lab** (§10), not a service per Lab.
4. **An owner may export a mixed ORC and OGL record to a file** that carries both licences (§8). Since 2026-12-30 it can be shared too.
5. **Labs are embedded as a React package** (§4), not an iframe or a web component.
6. **An embedded Lab's result is stored by the host app**, and saving to your Lab library is a separate action (§4).
7. **Items and treasure share one Lab, called Treasure Lab** ("treasure lab is a better name"). Earlier notes call it Item Lab.

## 13. Order, when it's scheduled

1. This doc, and Devon's decisions (done, §12).
2. **Monster Lab's editor becomes the component, with its own site as the first host and Encounter Builder as the second.** It needs no character work, and it tests the contract on something people already use.
3. The character `json` schema and format 0.1, with hand-made examples: one fighter at levels 1 and 5, and one creature from Monster Lab.
4. The engine pieces in §11, tested with that fighter.
5. The tool that drafts choices from the data, and the first classes.
6. Character Lab: its block, then its site. Treasure Lab can come before or after, since `yyt3` has most of its rules.

Most classes also need their subclass records, which are published (`PFSRD2-Parser-fzry`).
