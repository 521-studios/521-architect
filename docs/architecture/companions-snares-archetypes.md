# Snares, animal companions and class archetypes (`fc82.65`, `fc82.56`, `fc82.66`)

Status: **partly built** (designed 2026-12-31). 521-engine has snares, animal companions and ten class archetypes; no app shows them yet. Devon, 2026-12-31, on what the Ranger and Druid leave out: "and we do need to solve for companions and snares and so on". All three are needed before Character Lab is released.

This says what the engine builds and what the sheet shows. The model it builds on (records, choices, switches, marks) is [labs.md](labs.md) and 521-engine's doc 14. Page numbers are Player Core unless another book is named.

**In short:**

| | How it works | Waits for data? |
|---|---|---|
| Snares | a formula list, a daily choice for each feat that prepares them, and a snares section on the sheet | only for feats that change a DC or damage |
| Animal companion | a creature of its own, with its own stat block, built from the owner's answers | yes: companion records |
| Class archetype | a choice at 1st level whose record adds to the class, drops parts of it and fixes some of its choices | yes: archetype records |

No printed option is left out by design. What a first version can't do yet is a line on the sheet and a ticket.

## 1. Snares

The rules are in Player Core 2 p. 297 (legacy: Core Rulebook p. 589). All 104 published snares are equipment records.

**Formulas.** A new list node, `formulas`. An entry is an item's ref, with `variant` for an item sold in grades (Smoke Screen Snare). It isn't only for snares: alchemists, inventors and the Witch's Cauldron need the same list later.

- *Snare Crafting* has a choice of 4: common, 1st-level snares. The legacy feat has no level limit.
- *Snare Specialist* (legacy) has a choice of common or uncommon snares, counted by Crafting rank: 3, 6 or 9. These are totals. It prints no level limit, so all levels are offered.
- *Snarecrafter Dedication* adds three each time Crafting becomes expert, master or legendary, of your level or lower.
- An optional choice with no limit, `learned`, holds formulas bought or found. It works as Learn a Spell does.

**Prepared snares.** Each feat that prepares snares has its own `daily` choice, from the snares on `formulas`. The same snare may be picked more than once.

| Feat | Trained or expert | Master | Legendary |
|---|---|---|---|
| Snare Specialist, Snarecrafter Dedication | 4 | 6 | 8 |
| Snare Genius | 3 | 4 | 5 |

*Ubiquitous Snares* doubles Snare Specialist's number and no other feat's. Someone with two of these feats has both choices, since each feat gives what it prints.

A snare above your level is offered but marked, because Craft needs an item of your level or lower.

**On the sheet,** `character.snares` has:

- each prepared snare: its ref, how many, its save DC and damage where it has them, and how long it takes to set;
- the DC to find or disable your snares, which is your Crafting DC;
- who can find or disable them. Remastered: from expert, only creatures actively searching find them. Legacy also sets the Thievery rank needed to disable them.

**Two root nodes** hold what feats change:

- `snares.dc_min`: your class DC, from *Powerful Snares* and *Snarecrafter Dedication*. A snare's DC is the higher of this and its own.
- `snares.damage`: *Vicious Snares*' 1d6 or 2d6 precision, added only to a snare that deals damage.

These need `saving_throw` and `damage` on the record (PFSRD2-Parser-lit9). The data has both.

***Snare Hopping* needs nothing new.** It's a warden focus spell that moves one snare you built, 10 feet, plus 10 for each rank above 1st. The sheet lists the spell and its range. Where snares sit on the ground, and which are used up, is play state: the host keeps it, and the engine doesn't.

## 2. Animal companions

### Its own creature

A companion has its own attributes, ranks, Hit Points, Strikes and level, and it "calculates its modifiers and DCs just as you do" (p. 206). So it's **a second build with the same engine code**, not more nodes on the owner. Both would otherwise need nodes called `ac` and `skills.stealth`.

- **The answers stay with the owner.** The companion's type, size, name, advancement and barding are ordinary choices on the owner's records, saved in the owner's steps. There's one file, one undo history and one export.
- **A record can carry rules for the companion,** in a block named `companion` with its own `nodes` and `effects`. The owner's build collects them. When it's done, the engine builds the companion from a companion root record plus those blocks, each under its owner application's path.
  - **A choice can have a `companion` block too,** with `{pick}` filled in. `size` needs it, because its effect is on the companion.
  - **Marks come from the owner.** The second build must not mark these blocks as "given". A part is red on the companion when the owner's application that brought it is red, and blue once that is approved.
  - A homemade record may have the block. The checks on homemade records cover it, and their size limits count both builds together.
- **Values go one way:** the owner's level and shared switches go to the companion. Nothing the companion works out comes back, so there can be no loop. The companion's stage is a node on the owner, one for each companion, because the support benefit on the owner's sheet reads it.
- **Every part still has a source.** The companion's `explain()` names the owner's application that brought each part, so tapping a number, crossing out, red and blue all work as on the owner. A step that crosses out a companion's line, or puts barding on it, has one status: that of the build it applied to.

`character.companions` is a list. An entry has the companion's name, type, stage and a `stat_block` in the creature shape, so pfsrd2-display draws it with no new block, and Encounter Builder and Let's Roll can read it.

### What gives one

A feat that gives a companion grants the base record `pf2e:companion`. Its choices are `type`, `size` (where the type prints more than one) and `name`.

- You can have only one (p. 206), so a second is marked. *Beastmaster Dedication* says otherwise, so it raises the limit. That's why it's a list.
- An uncommon type or one with an access line is an `ask`. A type with a level is offered from that level.

### How it grows

The numbers are pp. 206 and 211. They come from the engine, not the data:

| Stage | What changes |
|---|---|
| Young | level is yours; Hit Points are the type's, plus 6 + Constitution for each level; trained in unarmed attacks, unarmored defense, barding, saves, Perception, Acrobatics, Athletics and the type's skill |
| Mature | one size larger if Medium or smaller; +1 Str, Dex, Con, Wis; Perception and saves expert; Intimidation, Stealth and Survival trained, or expert if the type gave it; two damage dice |
| Nimble | +2 Dex; +1 Str, Con, Wis; Acrobatics expert; +2 damage |
| Savage | one size larger if Medium or smaller; +2 Str; +1 Dex, Con, Wis; Athletics expert; +3 damage |
| Specialized | unarmed attacks expert; saves and Perception master; +1 Dex, +2 Int; three damage dice; the added damage doubles; then the specialization's own text |

- Nimble and savage also give the type's advanced maneuver, and their attacks count as magical.
- *Mature Animal Companion* grants the mature record. *Incredible Companion* is a choice of nimble or savage, and *Specialized Companion* a choice of specialization. The Druid's and the Ranger's feats grant the same records at their own levels.
- A stage taken without the one before it is marked, never blocked.
- **Dice in the type's text follow the stage.** A support benefit or advanced maneuver that prints two values shows the one that applies, with the full text one tap away.
- **Item bonuses count only for AC and Speed,** and at most +3 to AC. Any other is dropped, and `explain()` says why. The companion root holds this as data, in `limits`; an effect with `specific: true` is exempt.
- **Barding is an `equip` step with `for`** (`fc82.75`), the path of the companion's base application, as a cross names it. The engine reads it (`fc82.75`); no host saves it yet.
  - Its kind is `variant`, the printed name ("Barding (Light; Small or Medium)"), as on any graded item (labs.md §7). With none named it's gear with no numbers. If its size isn't the companion's, a line in the companion's `notes` says so and the numbers stay.
  - With no `for`, it's in the owner's gear with no numbers. With a `for` that leads nowhere, the step waits. Worn, it's in the companion's gear only.
  - Its rank is its own, `rank.armor.barding`: Ambusher and Daredevil raise only unarmored defense.
  - Magic barding uses light barding's numbers, or heavy's for an unfolded *Barding Saddle*. Folded or unfolded is a saved choice on the saddle, folded by default, because it changes which armor is worn. The sheet shows it as a toggle on the companion's gear line, since people unfold it in a fight. *Anti-Dragon Barding*'s bonus to DCs counts despite the limit above, because the item gives it to the companion by name.
  - Two bardings on one companion, or more than two invested items (the Companion trait's limit), are marked on the owner's step, never blocked.

### Hunt Prey and the hunter's edge

*Animal Companion* gives a Ranger's companion Hunt Prey's benefits and your edge's (p. 127, under "Ranger"). The edge isn't written twice: the feat applies **the same edge record** to the companion.

- **The 17th-level part stays off** until *Masterful Companion*. In the edge record, each line that Masterful Hunter gives is tagged `part: 'masterful_hunter'`. A level check isn't enough: Precision's own 19th-level die belongs to the edge, but its third hit belongs to Masterful Hunter.
- **A switch belongs to one creature or to both.** "Your hunted prey" is shared, because it's the same prey: turning it on changes both blocks. "First hit in a round" is separate for each. "Your hunted prey" is the only shared one, so `play()` checks for it by name; a second one makes it a list.
  - `play()` takes the companion's own switches, damage types and conditions beside the owner's. A shared switch is offered if either creature reads it.
- A Druid's companion gets none of this, because the feat prints it for Rangers only.

### What the companion does for you

- **The support benefit is a switch on the owner's sheet,** "your companion supports you", where it changes a number or a Strike (the scorpion's persistent poison, the horse's damage bonus). A benefit that only affects the foe stays text. These lines are written by hand for each type, linked by entry-id.
- **Spells on it** (*Magic Hide*'s +1 AC, *Enlarge Companion*) are switches on the companion. *Heal Companion* shows its dice and changes nothing.
- *Side by Side* and *Companion's Cry* are text.

### Familiars and companions: one way in, two ways of counting

**They share how a creature is attached:** a feat or feature grants a base record, that record's choices live in the owner's steps, two sources of one familiar are one creature, and the result is a section of the character file.

**They don't share how the numbers are made.** A familiar "doesn't have or use its own attribute modifiers" (Pet, p. 259), its AC and saves are yours, and its abilities change *your* numbers. Its few nodes belong in your build, where they are now. So `character.familiar` stays as it is, and nothing already built is redone.

| Later creature | Follows |
|---|---|
| Specific familiars, the Pet feat | the familiar |
| Construct companions, undead companions | the companion |
| Eidolons | the companion, plus Hit Points shared with the summoner, which needs its own design |

## 3. Class archetypes

A class archetype changes the class itself. You take it at 1st level, and must then take its dedication as your 2nd-level class feat. You can never have more than one.

### The record

Type `archetype` (PFSRD2-Parser-2dxo), as printed: description, prerequisite with the class linked, the dedication feat's link, the adjustments as text, and class features by level. As with companions, the numbers stay in the text and the engine's overlay is written by hand and linked by entry-id. An archetype with no overlay yet can still be picked, and the sheet says its rules aren't read.

### What the engine does with it

Every class gets one optional choice at 1st level, `class-archetype`, offering those whose prerequisite fits the class. Its record can do three things:

1. **Add,** as any record does: training, choices (a deity), grants, effects on nodes.
2. **Drop,** which is new. `drops` lists parts of the class by name: a feature (`shield-block`) or a printed proficiency (`skills.nature`).
   - A dropped part isn't applied. The sheet says what replaced it, for example "Nature: replaced by Vindicator".
   - It's a rule, not a person's cross-out, so it's never red.
   - A name that matches nothing in the class fails the engine's tests, so a class change can't quietly undo a drop.
3. **Fix a choice,** which is also new. `fixes` names one of the class's choices and its answer: the Vindication edge, or the dedication at 2nd level.
   - The answer is filled in. A person can still change it, and then it's marked, like any broken rule.

A changed spell table needs nothing new, because slots are nodes that effects can already change.

**The Vindicator** (War of Immortals p. 64), as the first case:

| Printed | How |
|---|---|
| Choose a deity; gain its sanctification | adds the Cleric's deity choice, which already does sanctification |
| Trained in Religion instead of Nature | drops `skills.nature`, adds Religion |
| Trained in the deity's favored weapon; an advanced one counts as martial | adds, on `rank.weapons.favored` |
| Deadly Simplicity for a simple or unarmed favored weapon with a die smaller than d6 | a grant with a condition |
| Must choose the Vindication edge | fixes the edge |
| Warden spells are divine; domain spells count as warden spells | adds; the tradition moves here from the edge |
| Trackless Journey (5th): urban or natural terrain | drops the class's version, adds one with a choice |
| Must take Vindicator Dedication at 2nd level | fixes the class feat |

The Vindication edge is an `ask` today until the dedication is taken. With the archetype built, it's on the list for a Vindicator and off it for any other Ranger.

### The ones in print

14 archetypes on 16 AoN pages. Counted from the site copy, not from the books.

| Archetype | Class | Book | Beyond adding, dropping and fixing |
|---|---|---|---|
| Vindicator | Ranger | War of Immortals | |
| Avenger | Rogue | War of Immortals | |
| Warrior of Legend | Fighter | War of Immortals | a weakness you choose |
| Seneschal | Witch | War of Immortals | |
| Battle Harbinger | Cleric | Divine Mysteries | its own spell table; a font of battle auras |
| War Mage | Wizard | Battlecry! | |
| Runelord (remastered and legacy) | Wizard | Rival Academies; Secrets of Magic | the bonded weapon is a staff; barred schools in legacy |
| Elementalist (remastered and legacy) | arcane or primal casters | Rage of Elements; Secrets of Magic | replaces the spell list |
| Flexible Spellcaster (legacy) | prepared casters | Secrets of Magic | a daily collection in place of prepared slots |
| Wellspring Mage (legacy) | spontaneous casters | Secrets of Magic | surges are play state |
| Bloodrager | Barbarian | War of Immortals | not built; the class is |
| Palatine Detective | Investigator | Divine Mysteries | not built; the class is |
| Spellshot | Gunslinger | Guns & Gears | class not built yet |
| Munitions Master | Inventor | Battlecry! | class not built yet; the mortar is a siege weapon with its own block |

## 4. Order

1. **Snares** (`fc82.65`), as soon as the Ranger is done. *Snare Hopping*'s spell can go in with the Ranger's own feats. DCs and damage follow the data.
2. **Animal companions** (`fc82.56`), in three merge requests:
   1. the second build, the 16 Player Core types and the young stage;
   2. mature, nimble, savage and the specializations, with barding;
   3. Hunt Prey and the edges, support switches and the companion spells.

   The first can start on the two example records before the data ships. It also measures the time a second build adds in the browser and under goja.
3. **Class archetypes** (`fc82.66`): the choice, `drops` and `fixes` with the Vindicator; then the ones whose class is built; then the rest with their classes.

521-Design sees the companion block, the snares section and "replaced by" before Character Lab shows them.
