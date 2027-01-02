# Active effects and battle forms (`fc82.102`, `fc82.62`)

Status: **partly built** (designed 2027-01-01). 521-engine has §8's steps 1 to 3, except effects that add a sense, other books' mutagens and the remaining potions (`fc82.102`). Later battle forms are `fc82.120`. No app uses any of it yet. Devon wants battle forms before Character Lab is released (2026-12-31).

A potion, a mutagen, *Heroism* and *Animal Form* all change a character's numbers for a while and then stop. This says how the sheet shows that. It builds on "Switches for play" in [labs.md](labs.md) §5 and on 521-engine's `play()` (its doc 14). The printed rules are from pfsrd2-data unless another source is named.

**In short:**

- The host passes `play()` a list of the effects active now, as it passes conditions. Nothing of it is saved in the character.
- The character doesn't have to own the item or know the spell. The potion is used up when its bonus starts, and the *Heroism* is often someone else's.
- A battle form is an active effect that also replaces some numbers, the Speeds and the Strikes.
- The engine gives numbers. The host counts time, Hit Points and used-up items.

## 1. Switch or active effect?

| | Example | How |
|---|---|---|
| Something the character has, which applies only sometimes | a stance, a parry, a *vitalizing* rune | a switch, as today |
| Something that starts, lasts and ends, from a used-up item or a spell | Antidote, Quicksilver Mutagen, *Heroism*, *Untamed Form* | an active effect |

A feat's own bonus stays a switch, and so do the companion's switches for *Magic Hide* and *Enlarge Companion*. Nothing already built moves.

An active effect can bring switches. An Antidote's bonus is only against poisons, so while it's active the sheet offers "against poisons", and that switch works as any other.

## 2. Passing them

```js
play(result, {
  on: [], off: [], conditions: [],
  active: [
    { id: 'a1', ref: { /* Quicksilver Mutagen */ }, variant: 'Quicksilver Mutagen (Moderate)' },
    { id: 'a2', ref: { /* Heroism */ }, rank: 6 },
    { id: 'a3', ref: { /* Potion of Resistance */ }, variant: 'Potion of Resistance (Lesser)', picks: { type: 'fire' } },
  ],
  recordFor,   // the same function build() takes
})
```

- **`id`** is the host's own, unique in the list. The engine uses it to say which effect changed a number.
- **`variant`** is the grade, as on an `equip` step. Without one, an item that is sold in grades changes nothing and is in `unused`.
- **`rank`** is the rank a spell was cast at. It defaults to the spell's own rank.
- **`picks`** answers what print asks when the effect starts: the damage type, the animal. The questions are choices on the record, in the usual format, and an open one is listed. The effect's other lines still count.
- **The list's order is the order they started in.** It matters only for polymorph effects (§4).
- **Each companion has its own `active`** in `companions[i]`, as it has its own `conditions`.

It's play state. It never enters steps, `build()`, `json`, an export or marks. It isn't red, because drinking a potion breaks no rule. The host keeps the list with its switches and conditions.

**What comes back:**

- `paths[pointer].play.parts` names the effect on each part it changes: `active: 'a1'`, beside `condition` and the switches.
- `switches.active` has one entry for each effect passed that is on the sheet:
  - `id`, `name`, and `duration` in print's words;
  - `open`: choices not answered yet;
  - `once`: what happens when it starts (below);
  - `text`: what it does that isn't a number on this sheet, in print's words.
- `switches.unused` has the rest as `{ active: id, reason }`: `'no rules yet'`, `'grade needed'`, `'polymorph'` (§4), `'weaker'` (§4).

**`once` is for the host to apply, one time, when the effect starts:** `{ temp_hp: 10 }`, `{ damage: 8 }` (Quicksilver's twice your level), `{ healing: '3d6+6' }`. The engine works out the amount and doesn't touch current Hit Points.

**What can be started.** A helper lists the records that have active rules, with their choices, so a host can search them. The character's own (gear, the day's alchemical items, its spells) come first. Anything else on the list can be started too. Using up the item, the slot or the Focus Point is the host's job.

## 3. The rules on a record

An item's or spell's overlay has an `active` block, apart from its `effects`. The split matters: `effects` count while the item is worn or the record is held, and `active` counts only while it's in the list. The Oracle's `cursebound` lines are kept apart in the same way.

```js
{ entry_id: '…quicksilver mutagen…',
  active: {
    grades: { '(Lesser)': { roll: 1, speed: 5 }, '(Moderate)': { roll: 2, speed: 10 }, /* … */ },
    effects: [
      { target: 'saves.reflex', grade: 'roll', bonus_type: 'item' },
      { target: 'speed', grade: 'speed', bonus_type: 'status' },
      { target: 'saves.fortitude', value: -2, drawback: true },
    ],
    once: [{ damage: { times_level: 2 }, drawback: true }],
  } }
```

This shows the idea; 521-Engine picks the final field names.

- **Lines are ordinary effects:** the same targets, `where`, types, `situation` and stacking. An item bonus from a mutagen and one from a worn item don't add up, with no new rule.
- **By grade or by rank.** A line's number comes from the grade named, or from the highest printed rank at or below the one cast.
- **`drawback: true`** marks a mutagen's drawbacks, which can stay when its benefit is lost (§4).
- **A condition it gives** is our own condition at that value, as the curse does it (`as: 'clumsy'`). *Enlarge* makes you clumsy 1, and that counts once beside a clumsy the host passes.
- **A Strike it gives** (Bestial Mutagen's claw and jaws) is built by the same code as any other Strike, with print's limits: "Striking runes don't modify the damage caused by these attacks."
- **A Speed it gives** has `bonus_type: 'speed'`. *Fly* gives "a fly Speed equal to its Speed or 20 feet, whichever is greater", so it copies the land Speed with `includes` (`7kjay`).
- **One weapon or suit of armor.** *Runic Weapon* and the oils change one item, so they have a choice of the character's own weapons. The bonus then counts for that weapon's Strikes only.
- **A test checks every number against the record's text,** as for other overlays. pfsrd2-data has these numbers only as text, so nothing waits for the parser.

**A record with no `active` block** is listed by nobody, and passing it gives `'no rules yet'`. So a sheet never looks as if it counted something it didn't.

**No rebuild.** Starting or ending an effect doesn't replay the steps. The lines are loaded into a copy of the graph, as conditions are, before the view is taken.

## 4. More than one at a time

Most effects just stack by type. Polymorph effects don't: "A target can't be under the effect of more than one polymorph effect at a time." Every mutagen is one (Archives of Nethys' mutagen trait, Player Core 2 p. 289), and so is every battle form. The second one tries to counteract the first.

- **The last polymorph effect in the list counts.** Earlier ones are in `unused` with `'polymorph'`, and the sheet can say why. If the counteract check failed, the person ends the new one, and the old one counts again.
- **The Mutagenist's greater field discovery** lets two mutagens count at once. A third takes away the benefit of one of the first two, and the person chooses which. The drawbacks of all three stay. Another kind of polymorph effect takes away the benefits of both and leaves their drawbacks.
- **`benefit: false`** on an entry is how the host passes that choice. Only the `drawback` lines then count. If a third mutagen starts and nothing is chosen, the oldest loses its benefit, and the entry says so.
- **`together: true`** on an entry makes it count beside the others, because a GM can allow it. We never block a choice.
- **The same effect twice** counts once: the higher grade or rank. The other is in `unused` with `'weaker'`.

Morph effects can be active together. Print leaves clashes to the GM, so the engine doesn't judge them.

## 5. Battle forms

A battle form is an active effect whose `active` block also has a `form`. About a dozen published spells work this way: *Pest*, *Animal*, *Insect*, *Aerial*, *Dinosaur*, *Elemental*, *Plant*, *Dragon*, *Monstrosity* and *Sacred Form*, *Nature Incarnate* and *Avatar*.

Not every polymorph spell is one. *Enlarge*, *Humanoid Form*, *Fiery Body* and *Qi Form* keep your own numbers and add to them, so they have ordinary lines and no `form`.

### What a form replaces

| On the sheet | In the form |
|---|---|
| AC | the form's: 16 + your level for *Animal Form* |
| Strikes | only the form's. *Pest Form* has none |
| Speeds | only the form's |
| Skills it names | the form's number, or your own if that's higher, where print says so |
| Size, reach, traits | the form's size and reach; its traits are added to yours |
| Senses, resistances, weaknesses | added to yours. The higher resistance counts |
| Everything else: Hit Points, saves, Perception, other skills, class DC | yours, unchanged |
| Your armor's check penalty and Speed reduction | ignored |

Losing your own Speeds is in the polymorph trait.

**What still counts on a form's number.** "The special statistics can be adjusted only by circumstance bonuses, status bonuses, and penalties." So on AC, the form's Strikes, its Speeds and its named skills:

- status and circumstance bonuses count: *Heroism* does;
- every penalty counts: frightened, off-guard, clumsy, a later attack in the turn;
- item bonuses, untyped bonuses, proficiency and your attributes don't. A negative attribute modifier isn't a penalty, so it doesn't count either;
- extra damage of your own doesn't: weapon specialization, sneak attack, Rage. A feat that says otherwise (*Dragon Transformation*) has its own lines.

**These attacks are Strength based,** so enfeebled lowers their attack and damage.

**"If your unarmed attack bonus is higher, you can use it instead."** The form's attack is the higher of two totals:

1. the form's attack modifier, with what still counts;
2. your own best unarmed attack modifier, worked out as on your own sheet, its item bonus included.

On a tie the form's is used. *Untamed Form* adds a +2 status bonus to the second one. That bonus doesn't help decide: print lets you use your own only if it's higher, and the +2 comes from using it. Damage is the form's either way.

Named skills compare in the same way. Both use the DAG's alternatives, which pick the higher finished total (`#best`, from `7kjay` and the Chirurgeon in `fc82.113`).

### Casting, gear and your own Strikes

Nothing is removed from the sheet.

- **Your own Strikes stay in the list, switched off.** `paths[pointer].off` is `{ active: id }`, as a damage type switched off has `{ type }`. A host draws them off and never rolls them.
- **The form's Strikes come after them,** so the pointers in `character.crossed[].strikes` still point at the right ones. A host may show the form's first.
- **`drawn.character.form`** says what the form allows: `{ active: id, name, cast: false, speak: false, hands: false, activate: false }`. *Dragon* and *Elemental Form* have hands. A host greys out the spells and the items to activate.
- **Worn items keep working,** because "the constant abilities of your gear still function". An item bonus to Perception or saves still counts.
- **A raised shield doesn't count.** It's absorbed with the rest.

### The form's numbers

```js
form: {
  at: {                                     // by spell rank: each replaces what it names
    2: { ac: 16, temp_hp: 5, attack: 9, damage: 1, skills: { athletics: 9 }, size: 'Medium', reach: 5 },
    3: { ac: 17, temp_hp: 10, attack: 14, damage: 5, skills: { athletics: 14 } },
    4: { ac: 18, temp_hp: 15, attack: 16, damage: 9, skills: { athletics: 16 }, size: 'Large', reach: 10 },
    5: { ac: 18, temp_hp: 20, attack: 18, damage: 7, skills: { athletics: 20 }, size: 'Huge', reach: 15, dice: 2 },
  },
  senses: ['low-light vision', 'scent (imprecise) 30 feet'], traits: ['animal'],
  own: ['attack', 'athletics'],             // yours if higher
  shapes: {
    bear: { speeds: { land: 30 }, strikes: [{ name: 'jaws', damage: '2d8 piercing' }, { name: 'claw', traits: ['agile'], damage: '1d8 slashing' }] },
    shark: { speeds: { swim: 35 }, strikes: [{ name: 'jaws', damage: '2d8 piercing' }], text: 'breathe underwater but not in air' },
  },
}
```

- **`shapes`** is the choice print asks for, and it's the pick `shape`. All of them are offered, those from other books included, each with its book.
- **`dice: 2`** doubles the damage dice, and persistent damage too where print says so.
- A form with no land Speed (the shark) shows none.

## 6. *Untamed Form*

*Untamed Form* borrows other spells' shapes. Its choice lists them from a list node, `untamed.shapes`:

- The spell itself adds *Pest Form*, and *Animal Form* from 2nd rank.
- Each feat adds its own: *Insect Shape* the shapes of *Insect Form*, *Soaring Shape* the bat and bird of *Aerial Form*, and the wasp if you have *Insect Shape*.
- A shape's numbers are those of its own spell at *Untamed Form*'s rank. A shape whose spell starts at a higher rank isn't offered yet.
- **Its rank is half your level, rounded up.** *Form Control* makes it 2 lower, at least 1st, and longer. That's a switch the host passes in `picks` (`control: true`), and the engine works out the rank.
- **What a feat adds to other shapes** is a line on the character that counts only in an *Untamed Form* shape: *Elemental Shape*'s resistance 5 to fire, *Ferocious Shape*'s +1 status to Athletics where the shape gives an Athletics number.

The legacy *Wild Shape* works the same way with its own spells' numbers.

## 7. Who does what

| | Does |
|---|---|
| 521-Engine | the `active` blocks, `play()`, the forms |
| The host (Character Lab; later Let's Roll) | keeps the list, starts and ends effects, counts time, applies `once`, uses up items and slots |
| pfsrd2-display | shows which effect changed a number, draws Strikes that are off, and shows the form |
| 521-Design | a spec before Character Lab shows any of it: where active effects sit, how one is started, and how the sheet looks in a battle form |

Nothing here is only for characters. A creature that drinks a potion can use the same list once creatures have a `play()`.

## 8. Order

1. **The list and plain lines:** the item bonuses, Speeds and resistances of elixirs and potions, and the few spells people use most (*Heroism*, *Bless*, *Courageous Anthem*, *Mystic Armor*). `fc82.102`.
2. **Mutagens:** grades, drawbacks, given Strikes, the polymorph rule, the Mutagenist. `fc82.102`.
3. **Battle forms:** *Pest* and *Animal Form*, then *Untamed Form* with them. `fc82.62`.
4. **Other forms,** each with the Druid feat that adds it, in the PR for that feat's levels.
5. **One chosen weapon or armor:** *Runic Weapon* and the oils.

About 87 spells in Player Core and Player Core 2 print a bonus. Steps 1 to 5 don't cover them all. Until a spell has its block it isn't offered, and it can be added one record at a time.

## 9. Accepted limits

- The engine keeps no time. A duration is print's words.
- A bonus to one roll (*Guidance*) is an active effect that counts on every number it could apply to. The person ends it after the roll.
- Areas aren't checked. *Bless* counts while it's in the list.
- Extra damage of your own in a battle form is left out, as print says. A GM who allows it has no switch for that yet.
- A homemade effect that lasts a while is still a given entry with a situation. It can use `active` later.
