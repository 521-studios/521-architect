# Sharing an Encounter Builder Module

Status: **ACCEPTED** (Devon, 2026-12-31, §9). Steps 1 and 2, read, copy and write, are live in production since 2027-01-01. Comments (step 3) aren't built yet: `bd_521Studios-e6o8o`. Bead: `bd_521Studios-65f2k`. Built by encounter-builder, in encounter-builder-api and encounter-builder-web only.

Devon, 2026-12-31:
- "we should make a sharing feature where I can give him collaborative access to a module. we should be able to invite people with read/write/comment, which implies a comment feature"
- "someone shared with can also make their own copy that they can then edit. in fact, let's just say that if you want to run it, you have to do it from the copy"

## 1. In short

- **The owner invites a person to one module,** to read, comment or write. Each level includes the ones before it.
- **Anyone invited can make their own copy.** It's an ordinary module that they own: they edit it, run it and link the run to a game they GM, with what exists today.
- **Only a module's owner can run it.** So runs don't change at all: a run's GM is always its module's owner, as now.
- **Examples open to everyone** are §11, and examples adapted from someone else's adventure are §12 (CC BY-SA) and §13 (OGL). Licences by section, and how they print, are §14. A PDF of a whole module is §15.
- **Three steps, each useful alone:** read and copy, then write, then comments (§7).

## 2. Who can do what

| | Read | Comment | Write | Owner |
|---|---|---|---|---|
| Open the module, its maps and pictures | yes | yes | yes | yes |
| Make their own copy | yes | yes | yes | yes |
| Leave (end their own access) | yes | yes | yes | |
| See and write comments | | yes | yes | yes |
| Change, add and delete chapters and rooms, upload pictures, change settings | | | yes | yes |
| Change the text and pictures on the module itself and on a chapter (`bd_521Studios-qkv8e`) | | | yes | yes |
| Change the module's name, its book, or what it's adapted from (§12) | | | | yes |
| Run it | | | | yes |
| Invite, change someone's level, remove someone | | | | yes |
| Delete the module | | | | yes |

- **No access is a 404,** as today, so an id says nothing. Someone who has access but not enough gets a 403 that says what they can do.
- **A personal access token has its person's access,** and still needs `eb.read` or `eb.write`.
- **Access is checked on every request,** with a consistent read, so removing someone works at once.
- **One check, with a level named on each route.** `loadModule` answers the module and the caller's level, and each route group in `mountModules` says which level it needs. A route that names none is owner only. One test walks every module route at every level.

## 3. Inviting someone

**With a link that works once.** Encounter Builder has no list of people to pick from, and looking people up by email would tell anyone who has an account. The owner sends the link themselves, so we never ask for an address, store one or show one.

1. The owner opens Share, types who it's for ("Sam"), picks a level and gets a link. The first time, they also type the name that people they invite will see. It's stored on the module.
2. The guest opens the link and signs in, or makes an account. They see the module's name, the owner's name and the level. They check the name the owner typed for them, change it if they like, and accept.
   - **Making an account can lose the link.** Sign-up goes through a mailed link, which may open in another browser and leads to the app's home page, without the token. The invite isn't used up, so the join page says: "New here? Make your account, then open this link again."
3. The module appears in their list under "Shared with you", with the owner's name.

- **The link** is `/#join=<token>`, as in Party Treasure: 32 random bytes, stored only as a sha256, sent only in request bodies and never logged. It lasts 14 days and is shown once. The owner can cancel it.
- **Whoever opens the link first gets the access.** The Share box shows who accepted and when, and the owner can remove them.
- **Accepting is one transaction:** the invite is deleted, the member is added, and the module still exists. So a link can't be used twice. The owner, or someone who already has access, is told so, and the link isn't used up.
- **At most 20 people and open invites for each module.**
- **Names are typed, never looked up.** auth-service has no names, and membership-service has usernames only for people in a Let's Roll game. No answer carries another person's `sub` or email. The owner's list names each member by an id made for that module.

Sharing has no public link. A module can hold text from a published adventure, so it goes only to people the owner chose. Example modules open to everyone are a separate thing, for admins only: §11. The Share box says: "Only share what you have the right to share. People you invite can make their own copy, and share that."

## 4. Making a copy

`POST /api/app/modules/{id}/copy` answers with the new module. It has the same name, and the guest can rename it.

**What it takes along:** everything the author wrote.
- The module's name, book and settings.
- Chapters, with their maps and where each room sits on them.
- Rooms whole: text, GM notes, exits, clues, conditions, variants, tables, creatures, hazards, treasure, rewards and room pictures.
- Homebrew creatures, and Monster Lab creatures with their record, licence notice and author's credit. The row already holds its own copy of the creature, so nothing is fetched from Monster Lab, and it still works if the author withdraws the creature.

**What it leaves out:** runs and everything in them (status, kills, releases, notes on how it went), comments, the people it's shared with, open invites, and the names of the owner and guests.

**How:**
- **Rooms are copied as stored JSON,** not through the model, so a field the model doesn't know isn't lost. Two things in it change: the module's own id, which each room and chapter stores as `campaign_id`, and the picture keys.
- **Chapter and room ids stay the same,** so exits, clues and conditions still point to the right rooms with nothing rewritten. Two runs of one module share room ids today, and Let's Roll and Party Treasure already tell those apart by the run.
- **Pictures are copied too,** to `maps/<new module id>/…`, and the copy's keys changed to match. Otherwise deleting the original would delete them. Only pictures in use are copied, found through the known picture fields: a chapter's map, a room's picture, an image item, and a creature's picture (one on a random table too, if it has one). An old module's keys can start with a game's id (`maps/<game id>/`), and those move to the new prefix as well.
- **Read everything first, then write.** The new owner's `OWNER#` pointer goes first and the module's `META` last. A copy that fails half way is never listed, and `forget` still finds what it left. The handler also cleans up after itself.
- **The last write checks that the caller still has access.**
- **The module keeps `copied_from`,** the original's id. It names nobody. It lets the guest's list say "you have a copy", and taking in later changes (§9) would need it.
- **Time it with the biggest module** (over 300 rooms and 10 maps) against the Lambda's 30 seconds, before building anything cleverer.

**Afterwards the two are separate.** Later changes to the original don't reach the copy. The copy stays when access is withdrawn, and when the original or its owner's account is deleted. The guest can share it, as they can any module of theirs.

## 5. Two people writing

A save replaces the whole room today, so the last one wins and the other's change is lost without a word. Write access waits for this fix.

- **Every room, chapter, settings and module answer carries `rev`,** a hash of what is stored. A save sends back the `rev` it started from. If the stored one differs, the answer is a 409 with the version there now. The write itself is conditional on the stored payload, as `store/edit.go` does already, so two saves at once can't both win. Nothing stored changes, so old rows need no migration.
- **In a run,** `rev` is of the module's room, not of the play state. Play state has one writer, the run's GM.
- **The web then merges.** Changes to different rows or fields are put together and saved again. `mergeLate.js` does most of this today, but not for rows added or removed on both sides. If both changed the same field, the page keeps the saved one, shows the person what they had typed, and lets them put it back. Text is never dropped silently.
- **A save with no `rev` still works as today,** for scripts. The web always sends it.
- **Opening a room in a module that others can write to fetches it again.** The web's cache would otherwise show an old one.
- **No live cursors, and nobody sees another's typing.** A change shows when the room is opened again.
- **A writer can't delete a room that the owner's run has started.** Today that also deletes the run's play state for the room, which is fine only when it's your own run.

## 6. Comments

- **On the module, a chapter, a room, or one item in a room.** A comment on an item that's gone shows on its room, marked "on something that was removed".
- **A plain list, oldest first,** with no threads: replies are the next comment. Each can be marked done, and done ones are folded away.
- **Plain text,** up to 2,000 characters, and at most 500 for each module.
- **Shown with the author's name and the time.** The author can change or delete their own, and the owner can delete any. Anyone who can comment can mark one done.
- **Rooms and chapters show how many are open.** No emails or notices in the first version.
- **They go with what they're on:** deleting a room deletes its comments. They stay when their author's access ends, until the author's account is deleted.
- The owner sees them in their runs too, since the run's page shows the module's room.

## 7. Steps

| Step | What ships | Needs first |
|---|---|---|
| **1. Read and copy** | Share box, invites, "Shared with you", read-only pages, "Make my own copy", remove and leave, `forget` (§8) | The check of what's drawn (below) |
| **2. Write** | The Write level, `rev`, merging | Step 1 |
| **3. Comments** | The Comment level and comments | Step 1. It doesn't need step 2 |

Each step offers only the levels that work. The API goes out before the web in each.

- **The read-only page** is mostly there: every editor takes `disabled` for a released room. It also needs no autosave, no Add or Delete buttons and no moving rooms on the map.
- **Before step 1, check everything that draws a module's text.** Until now a module showed only its own author's writing. From step 1 it shows one person's writing in another person's signed-in page. Homebrew creatures, custom blocks, markdown, links and picture addresses must be drawn as text or cleaned, never as raw HTML, and links may be only `http` or `https`. One test puts a script into every text field and opens the module as a guest.
- **Pictures are served by an address nobody can guess,** with no sign-in, as today. Someone whose access has ended can still open one they saved the address of.

## 8. Where it's kept, and deleting an account

**In encounter-builder-api's own table, not in membership-service.** membership-service says who is in a game, and Encounter Builder's modules work without one ([membership-service.md](membership-service.md)). Its only writer today is Let's Roll, and it takes no calls from a person. Keeping the list there would put a second service on every request, and would split deleting a module across two stores. Look again when a second app wants to share something with named people.

| Item | Key | Holds |
|---|---|---|
| A guest | `MODULE#<id>` / `MEMBER#<sub>` | member id, name, level, when they accepted |
| Modules shared with me | `MEMBER#<sub>` / `MODULE#<id>` | nothing else |
| An invite | `INVITE#<sha256>` / `INVITE`, and `MODULE#<id>` / `INVITE#<sha256>` | name typed, level, expiry. Expired ones go by themselves (DynamoDB TTL, which this table doesn't have on yet) |
| A comment | `MODULE#<id>` / `COMMENT#<id>` | author's `sub` and name, what it's on, text, done, times |
| My comments | `MEMBER#<sub>` / `COMMENT#<module>#<id>` | nothing else |

`GET /modules` gives both the person's own and the shared ones, each with `access` and, for a shared one, `owner_name`. It leaves out `owner_sub` for a guest.

**Deleting a module** also removes its guests, invites and comments, with their pointers. The Share box and the delete box say that copies stay.

**Deleting an account** (`forget`, [delete-my-data.md](delete-my-data.md)):

| Whose account | Deleted | Stays |
|---|---|---|
| The owner's | The module for everyone, with its guest list, invites and comments | Copies other people made |
| A guest's | Their name and access on other people's modules, their comments, and their own copies | What they wrote into someone else's module. Nothing records who wrote it |

- The person's copy of their data leaves out other people's names, `sub`s and comments.
- `forget` refuses today if a module has a run by someone else. That can't happen here either, so the check stays.

**The privacy policy** needs no lines of its own for this. Devon's short one (2027-01-01, infra-frontend #69) already says that other people can see what you share with them, and that things you've shared may stay after your account is deleted. The longer lines in infra-frontend #57 and #62 were for the page it replaced.

## 9. Decisions (Devon, 2026-12-31)

1. **The first version:** invite links that work once and last 14 days, read access, "Make my own copy", no public link, and two lines in the privacy policy (no longer needed, §8). Devon was told that a copy can be shared on, and stays if the original is deleted.
2. **Taking in later changes: not in the first version.** Someone who wants the new rooms makes a new copy. If that's not enough, add only chapters and rooms that are new in the original, picked by the person, and never change what they have.
3. **Write access:** change, add and delete chapters and rooms. Only the owner invites people, removes them or deletes the module.
4. **Comments:** on the module, a chapter, a room, or one item in a room. The owner and people who can comment or write see them. Readers don't. They're deleted with their author's account.

## 10. Not planned

- Anyone but an admin opening a module to everyone (§11), or a link that anyone can use.
- Running someone else's module without a copy.
- Handing a module to a new owner: they make a copy.
- Picking a guest from the people in your Let's Roll games. membership-service could answer that later, if links turn out to be a nuisance.

## 11. Example modules, open to everyone (`r8kxw`)

Status: **ACCEPTED** (Devon, 2026-12-31, decisions at the end). Both steps, signed in and signed out, are live in production since 2027-01-01.

Devon, 2026-12-31: "I want to be able to mark a module as shareable to anyone, so it's there as something people can copy as an example adventure."

**In short:** an admin opens one of their own modules to everyone. It appears under "Example adventures" in Encounter Builder. Anyone can read it, and anyone signed in can make their own copy, which they edit and run. It's built after sharing's steps 1 and 2 (§7), in two steps of its own (below).

### Who can open one

**Only an admin, and only their own module.** An open module is published by our site, so one of us must have looked at it. An admin is someone with the `admin` role on auth-service, which the sign-in token carries. Encounter Builder checks it as Monster Lab does. A personal token or an admin token carries no roles, so a script can't open one.

Opening it to every owner needs a report button, a way for an admin to take one down, and rules on what may be published. That's not planned until someone asks.

### Open a copy, not the one you play

Everything in an open module can be read: GM notes, secrets, what's behind each door. **The owner's own players can find it too.** Changes also show at once. So the Open box suggests making a copy first ("Make a copy to open"), and tidying that. A copy also gets new picture addresses: in a module that began as a Let's Roll game, they can contain that game's id. It's a suggestion; opening the module itself works.

Runs, comments and the guest list never show, as for any guest (§2).

### Two licences, side by side

**The story is CC BY 4.0 and the game rules are ORC.** They can't both be CC BY:

- **Rules built on ORC rules must go out under the ORC License, with no other terms on them** (its section II.b). Its official answers say ORC material can't be put under CC BY. So a creature, hazard, item or rule the owner made or changed for Pathfinder is ORC. So are checks, DCs and effects typed into a room's text.
- **What the ORC calls Reserved Material stays the author's,** to offer under other terms (sections I.h and V.a): story, characters, places, names, read-aloud text, maps and pictures. That's the part under CC BY.
- **Where the line is unclear, the ORC's own definition decides** (section III.c). Nobody has to mark each sentence.
- **OGL content stays under the OGL.** Its section 2 allows no other terms on it, section 8 wants it clearly marked, and section 10 wants the whole licence text included. **Our example should have none, but today it would:** NPC Core's Noble, the base of its villain, and three of its creatures carry older text, mostly the size trait Medium (below). Until the data is fixed, don't call it "remastered only" or free of OGL content. The Open box warns about each such piece.

Sources: [the ORC License and its answers document](https://azoralaw.com/orclicense/), read 2026-12-31. This is our reading, not a lawyer's.

### What the owner confirms

The box won't open the module until these are filled in or ticked:

- **Who holds the copyright,** and **who publishes it:** two fields, typed for this. Strangers see them, so they start empty and don't take the name typed for guests. The holder is required, and the publisher may be left out. The page builds one **credit line** from them, with the year the module was opened, and the box shows it as they type. For our example: "© 2027 Devon Jones. Published by 521 Studios."
- **The names that are the owner's own:** the main characters, places and groups in the story. The ORC notice has to name them (below).
- **Other people's work.** The box shows the licences page (below), which finds the books and Monster Lab creatures by itself. The owner adds by hand what it can't find: each with a name, its licence and its credit line.
- **The licences, with this text to tick:**

> The story, characters, places, descriptions, maps and pictures in this module are published under Creative Commons Attribution 4.0 (CC BY 4.0). Anyone may copy them, change them, share them and sell them, as long as they credit me.
>
> The game rules, including creatures and hazards I made or changed, are under the ORC License (or the OGL where listed). Anyone may use those too, and sell what they make with them, under that licence's terms.
>
> **I can't take this back.** If I close or delete the module, people can keep using what was published, under these licences.
>
> Everything here is mine to publish this way, except the work of others listed on the licences page. That stays under its own licence, and I've checked that the list is complete.
>
> This also covers what's added while the module is open, by me or by anyone I let write in it. I have their agreement.

**What can't be in it at all:** text, maps or art from a published adventure, and anything whose terms don't let us publish it. Check maps and pictures made with bought art or a map-making tool: their terms often allow using the finished map but not letting others reuse and sell it. Such a picture is listed with its own terms if they allow publishing it here, or left out.

The module stores when the text was ticked and which version of it. If the text changes later, modules already open keep the version they were opened with.

While a module is open, its Share box says so when the owner gives someone the Write level: "This module is open to everyone. What they write is published too, for anyone to use and sell. Ask them first."

A module with legacy content, or any OGL content (below), shows a warning that names each such piece. It doesn't stop the owner. (Devon's rule for the first example is Pathfinder 2e, remastered.)

### Licences and credits

Encounter Builder shows no licence for the content in a module today. A published one needs it, so an open module, and any copy of one, gets a page **"Licences and credits"**, linked from the module's front page:

1. **Story and pictures.** "The story, characters, places, descriptions, maps and pictures are CC BY 4.0. The game rules, including creatures and hazards the author made or changed, are under the ORC License (or the OGL where listed)." Then the module's name and its credit line, "*<module>*. © <year> <holder>. Published by <publisher>.", with a link to https://creativecommons.org/licenses/by/4.0/.
2. **Game rules: the ORC notice,** with the four parts the ORC License requires (section III):
   - **ORC Notice,** word for word: "This product is licensed under the ORC License located at the Library of Congress at TX 9-307-067 and available online at various locations. All warranties are disclaimed as set forth therein." With a link to https://azoralaw.com/orclicense/.
   - **Attribution:** "This product is based on the following Licensed Material:", then the full credit line of every book and Monster Lab creature under the ORC. An entry's own "Attributing us" line counts as one of them, so Pathfinder Open Reference is credited too. Then "If you use our Licensed Material in your own published works, please credit us as follows: *<module>*. <credit line>"
   - **Reserved Material:** "Reserved Material elements in this product include, but may not be limited to: <the names the owner typed>, and all elements designated as Reserved Material under the ORC License. The author also offers their own Reserved Material under CC BY 4.0. This doesn't change the licence of the game rules."
   - **Expressly Designated Licensed Material:** "None."
3. **Other people's work:** what the owner listed by hand, each with its licence and credit. If anything is under the OGL, it's named here piece by piece, with its books' credit lines and the whole licence text, once. A legacy entry carries that text in its `license`; a remastered one with older text in it doesn't (below).
4. **What it was copied from,** on a copy only (below).

**Where the lines come from.** Every published entry carries its `license`, and so does a Monster Lab creature. The page gathers them when it's opened, so it follows the module as it stands. Monster Lab's `licence.js` reads this shape, but its `booksIn` gives only the books' names and skips "Attributing us". This page needs the full lines.

- It reuses the entries the module's front page has already fetched, and fetches the rest: items made from a base, creatures' gear, templates, and creatures on random tables. An entry that can't be fetched is named on the page, never left out quietly.
- **"Remastered" doesn't mean free of OGL content.** On 2027-01-01 about 2,400 remastered entries had text from an older book embedded in them, and about 1,600 of those didn't list every such book in their `license` (Ghost Commoner lists none, but carries the old text of Medium). About 940 more have the OGL as their own licence. Rage of Elements really came out under it. The remastered Guns & Gears is ORC, and its entries have the 2021 book's licence by mistake (PFSRD2-Parser-yvvc); the page shows what the data says until that's fixed. So the page never goes by `edition` or the licence list alone. An entry, or a record a room keeps whole, has OGL content if **any** of these is true:
  1. its `license` is the OGL;
  2. its `license` is, or holds inside it, the ORC notice with a book as an extra part beside the usual four;
  3. anywhere inside it, outside `license`, is an object with its own `sources` and words of its own, which either has `edition: "legacy"` or has **only books under the OGL** in its `sources`. Its words may be in `text`, or only in `effect`, `trigger`, `requirement`, `description`, `disable`, `routine` or `craft_requirements`. A book is under the OGL if its own record (type `sources`, found by name) has the OGL as its `license`.
- **Why the third looks at the book too:** Reactive Strike and Grab are marked `remastered`, but come from Rage of Elements. Looking only for `legacy` and `text` misses them, and misses 324 ORC entries in all (counted 2027-01-01). A piece that lists an ORC book beside an older one is the newer printing, so it doesn't count.
- **The third also says which piece it is,** which the OGL wants marked: "Ghost Commoner: Medium (Core Rulebook)". Where only the second is true, the page names the entry and the book. These go in part 3 under "These entries also contain text from older books, under the OGL:". Their older books never go under "based on the following Licensed Material".
- **Marks in the data, once they ship** (PFSRD2-Parser-t4hn; [content-ref.md](content-ref.md), "Licences on a changed record"). A piece can carry `licensed_under`, `"OGL"` or `"ORC"`. Where it does, the mark decides and the third sign isn't tried on that piece. A missing mark means "not stated", so the third sign stays for those. The page also reads `other_licenses`, a list beside `license`.
- **A licence in `other_licenses` covers only some pieces, never the whole entry.** So it doesn't make the entry OGL, or ORC. Its credits always count, and a credit line found there isn't looked up again.
  - **The OGL, beside another licence:** the entry goes under "These entries also contain text from older books, under the OGL:", with the pieces named, or the book if no piece says. It isn't listed as Open Game Content itself, and the Open box doesn't say that it's under the OGL instead of the ORC License.
  - **The ORC, beside the OGL** (a legacy creature with a remastered template): the entry stays in the Open Game Content list, and its line adds "except what is under the ORC License: <pieces>", or the book if no piece says. The same goes for a piece marked `licensed_under: "ORC"` in any entry under the OGL. Otherwise the page would call ORC text Open Game Content. The ORC book's credit goes into the notice's Attribution.
  - A licence nested inside `license` is Monster Lab's shape. It's read as before, because that record says itself what is under which licence.
- **Credit lines for those books:** from the entry's `license` if it lists the book, otherwise from the book's own record in the data (type `sources`, found by name), whose `license` holds the line, with HTML tags to strip. A book whose line can't be found is named on the page, never left out quietly. The lines come once, after the list of entries, because nearly every creature has the same one or two books.
- **The page never edits a credit line.** About 1,000 ORC entries credit an older book inside the Attribution part itself, most of them through the remastered Treasure Vault's line, which begins with Core Rulebook's (counted 2027-01-01). Those are for the data to fix; the page prints them as they are.
- **The OGL's text** isn't in an ORC entry. So Encounter Builder keeps its own copy, and shows it once whenever anything on the page is under the OGL.
- No list of affected entries is needed: the mark is in the entry itself, so it's right for the version the page reads, and goes away when the data is fixed (PFSRD2-Parser-t4hn). If nothing in a module is under the OGL, the page has no OGL part.
- **Rules text typed into a room, and creatures made in Encounter Builder, aren't linked to a book.** The owner adds those books by hand in the Open box. A book listed under the ORC goes into the notice's Attribution, any other into part 3. The Open box names the things made in a room that carry no licence, so the owner can check them. The public page doesn't.

**Copies.** A copy keeps the author's line, with both licences, their links and the names typed, in a new field, `credits`, which its owner can't remove, as in Monster Lab ([monster-lab.md §5.2](monster-lab.md)). It goes along when the copy is copied or shared. Along a chain each author appears once, oldest first: an exact repeat is dropped. What was listed by hand is copied too.

- The copy's page says "Based on *<module>*. <credit line> Story and pictures CC BY 4.0, game rules ORC (or the OGL where listed). This copy may have been changed." CC BY asks for changes to be marked. The same line goes into the copy's ORC Attribution.
- **What the copy's owner adds:** their story and pictures are theirs, and the page claims no licence for them. Game rules they add are under the ORC License when they share the copy, because they're built on ORC rules, and the page says so. The credit line for the copy is "*<copy>*, by the owner of this copy.": the ORC allows an anonymous credit.
- **The copy's Reserved Material** lists the earlier authors' names, and says that they also offer theirs under CC BY 4.0.

Paizo's own setting, names and art aren't covered by the ORC. Keep them out of everything we write or draw (§12, "The short notice").

### Where people find it

- **Signed in:** "Example adventures", below the person's own modules and "Shared with you". With no modules yet, it comes first, in place of "No modules yet" alone: that's when an example helps most.
- **Signed out:** the same list on the first screen, and the module opens to read. "Make my own copy" asks them to sign in, and carries on afterwards. A copy kept only in the browser isn't planned: the pictures belong to an account.
- The page has an address that can be sent to someone.
- Reporting a problem with one uses the "Report a problem" button. An admin reads those already.

### How it's built

- **Two steps, after sharing's steps 1 and 2:**
  1. **Signed in:** opening and closing, what the owner confirms, "Licences and credits", the list for signed-in people, copying with `credits`.
  2. **Signed out:** the routes with no token and the web's third state (both below).
- **On the module:** `open: { at, holder, publisher, licence, reserved, terms }`, where `holder` and `publisher` are the names typed for the credit line, `licence` is `CC-BY-4.0` (the story and pictures), `reserved` is the owner's own names from the story and `terms` is the version of the text ticked; `others_work`, the list made by hand (`name`, `licence`, `credit`); and `credits` on copies. The rules' licence isn't stored: it follows from the content. **A list row:** `OPEN` / `MODULE#<id>`, written and removed in the same transaction. It's read to make the list, so nothing is scanned.
- **Access:** `ModuleAccess` answers `read` for everyone, signed in or not, when `open` is set. Someone's own higher level wins. It also says how they got it: owner, guest, or only because it's open. Three places need that:
  - **Invites** treat only an owner or a guest as already having the module. Otherwise nobody could accept an invite to an open one, and they'd lose it when it closes.
  - **The name shown:** someone who is there only because it's open gets `open.holder`, never `owner_name`, which was typed for guests.
  - **The copy's last check** (§4) looks for the guest's row, or for the `OPEN` row. It can't look inside the module's own row, which is stored as one block.
- **Signed out:** the routes that take a request with no token are named one by one: `GET /api/app/examples`, the module, its rooms, one room, its chapters and its settings. "Read" alone isn't enough, because copying and leaving are marked that too. A token that's refused is still refused. One test walks every route with no token: only these answer, and only for an open module.
- **No answer carries the owner's `sub`,** and nobody appears on the guest list, so the owner doesn't learn who read or copied it.
- **Two saves at once:** opening, closing and renaming each write the whole module row, so each writes only if the row is still the one it read. Otherwise a rename could undo a closing.
- **Deleting:** `DeleteModule` removes the `OPEN` row early, with the guests, so that a copy in progress can't finish without its pictures. `forget` removes it too.
- **In the web, signed out,** Encounter Builder needs a third state, between the sign-in screen and signed in: it opens a module's address, skips calls that need an account, carries on with a copy after sign-in, and drops an expired sign-in to read as signed out. It's one pull request of its own (encounter-builder, 2026-12-31).
- **Large modules** could need hundreds of calls for the licences page. If one is opened, ask pfsrd2-data-api for a call that takes many ids and answers with their licences only.

### Turning it off

The owner closes it, even if they're no longer an admin, and it's gone at once for everyone who hasn't copied it. Copies stay, with their credit, and neither licence can be withdrawn. Deleting the module or the owner's account does the same. A picture someone saved the address of can last up to an hour in the cache after it's deleted, and as long as the module exists if it's only closed.

### Cost

Each copy has its own pictures (§4), so deleting the original can't break it. A copy costs some S3 storage and a few hundred writes. An example should be small: a few chapters, not 300 rooms. Copies made while signed in are no more than someone can store today by making modules, so there's no limit in the first version. Log each copy of an open module with its id, so we can see how often it happens.

Reading while signed out costs one Lambda call for each list. If someone abuses it, CloudFront can cache those answers for a minute, since they're the same for everyone.

### Privacy policy

The policy needs no change while only admins can open one: it's our own name on our own module. A person who copies one has an ordinary module.

### Decisions (Devon, 2026-12-31)

1. **Who can open a module to everyone:** only the two admins.
2. **Reading without signing in:** yes, as a second step after signed-in reading. Copying needs an account.
3. **The licence for the example's own text and maps:** CC BY 4.0, which also lets others sell it. Devon chose it over BY-NC 4.0. It covers the story, descriptions, maps and pictures. The game rules are ORC, because the ORC License requires it. Devon accepted the text the owner ticks, word for word.
4. **The credit:** "© 2027 Devon Jones. Published by 521 Studios." The copyright is in Devon's own name. This replaces the first answer, "By Devon Jones, 521 Studios".

## 12. Examples adapted from someone else's adventure (`x7072`)

Status: **ACCEPTED** for CC BY-SA originals (Devon, 2027-01-01, decisions at the end), not in use yet: drafts are encounter-builder-api #145 and a web branch (`x7072`). OGL originals are §13. Until an adaptation can be opened, it's built as a private module.

Devon, 2027-01-01: example adventures will be adapted from CC BY-SA or OGL adventures, crediting their authors and licences. §11 can't publish those: it says the story is the owner's own, under CC BY 4.0.

**In short:** an adaptation of a BY-SA adventure can be opened, with its story under CC BY-SA 4.0. The Pathfinder rules stay in pieces of their own, under the ORC License. OGL adventures are §13.

### Can BY-SA story and ORC rules sit in one module?

**Not mixed in one text. Side by side, yes, on our reading** (Devon's decision A). It isn't certain.

- **BY-SA:** whatever we share that is *adapted from* the original must go out under BY-SA, with no terms that restrict it (4.0, section 3.b). ORC isn't on Creative Commons' list of licences that may be used instead.
- **ORC:** rules built on ORC rules must go out under the ORC License, with no terms that restrict it (section II.b). So no single sentence can meet both.
- **A collection is different.** Creative Commons says a licensed work may sit in a collection beside works under other licences, and each keeps its own. BY-SA 3.0 says what makes it one: "separate and independent works in themselves". It speaks of the original, unchanged; we rely on the same idea for our adaptation of it.
- **The other way to read it:** the ORC's official answers treat share-alike as reaching a whole product. They allow CC BY in an ORC product partly *because* CC BY doesn't ask for that, "such as CC-SA and the OGL requires". A published adventure with its monsters might be seen as one work.

Encounter Builder already keeps the two apart: a room's text is one thing, and a creature is an entry of its own with its own licence. So:

| Piece | Licence | Rule |
|---|---|---|
| Descriptions, read-aloud text, notes, names, maps, pictures | CC BY-SA 4.0 | No rules wording copied in. A plain number and name is fine: "DC 18 Perception", "two goblin warriors". Conditions, actions and spells are named, not explained |
| Creatures, hazards, items | ORC (or the OGL where an entry says so), each with its own notice | Published ones, or ones we made. No sentences from the original in them: a monster's story and looks go in the room's text, and a creature we make keeps its own description field empty. This is where the two blend most easily. Its name may be used, with the original's credit |
| The original's own game rules ("save vs. poison") | Left out | Replaced by Pathfinder's, written fresh |

The story and the stat blocks are written separately, never in one pass that could carry sentences across.

This is our reading, not a lawyer's. An author's yes would make it certain, but isn't required, and **nobody contacts an author unless Devon asks for it.** If one objects later, the module is closed; copies people already made stay.

### Which originals can be used

| Original's licence | Use it? |
|---|---|
| CC BY-SA 4.0 | Yes |
| CC BY-SA 2.0, 2.5 or 3.0 | Yes. The adaptation goes out under 4.0, which they allow as a later version |
| CC BY-SA 1.0 | No: it allows no later version |
| CC BY, CC0, public domain | Yes, and simplest. The adaptation can stay under CC BY 4.0, as in §11, with the original credited |
| Any with NC | No. Our text tells people they may sell it |
| Any with ND | No. It can't be adapted |
| OGL | Yes, by §13 |
| Nothing stated | No |

- **The licence is read on the file itself,** not on the website that lists it. One adventure can hold a map or art by someone else, on other terms: leave that piece out, or draw our own, unless its terms are in the table too. A licence's address printed without its name is enough. **A contest's rule that every entry is CC BY-SA isn't enough by itself** when the entry doesn't say so: take another entry.
- **The author's licence doesn't cover what the author borrowed.** Check each original for names and ideas from films, comics, books and other games, and replace them: a demon named after one in a comic gets a new name, and a monster that belongs to another game becomes a published Pathfinder one or our own.
- **Maps are redrawn** when the file doesn't say who made them.
- **Basic Fantasy's current releases are mostly CC BY-SA 4.0:** 25 modules, Morgansfort among them. Only the three Adventure Anthologies AA1 to AA3 are still OGL (read in each PDF by the "modules" session, 2027-01-01). Older releases of the same modules are OGL, so take the current one and check its own licence page.
  - **Text, maps, floorplans, diagrams, charts and forms are licensed; most other artwork isn't,** and has to come out before anything is published. So their maps may be used or adapted, with credit.
  - The statement doesn't license the name "Basic Fantasy", and CC BY-SA never covers trademarks. It may stand in the credit ("Adapted from ..."), not in our module's own name.
- **One Page Dungeon Contest** entries were mostly asked to be CC BY-SA 3.0, and some years asked for no game statistics, which suits us. That comes from a web search on 2027-01-01, not from the files: the "modules" session reads each one's exact words. The first, a 2016 contest entry, prints "By <author> • April 2016 • " and the address of BY-SA 3.0, which fits `adapted_from` as it is.

### What changes in §11

- **The story's licence is chosen:** `open.licence` is `CC-BY-4.0` or `CC-BY-SA-4.0`. If the module, or anything it was copied from, is under BY-SA, only BY-SA is accepted, and the API checks that, not only the page.
- **"Adapted from",** a list on the module, filled in by the owner:

```
adapted_from: [{ title, authors, source_url, licence, licence_url, notice, changes, locked }]
```

  - `authors` is as they ask to be named, with map, art and editing credits if the original gives them. `notice` is the original's own copyright and licence lines, word for word. `changes` says what we did, such as "Rewritten for Pathfinder, second edition. New map of the cellar." `licence` is one from the table above.
  - **It shows wherever the module is read,** open or not, a guest's reading included. A module that is neither open nor a copy gets a "Licences and credits" page too: the "adapted from" lines and the original's `notice`, and no licence claimed for the adaptation. A run doesn't repeat it: only its GM sees a run, and the module has the page.
  - **In print,** each sheet ends with one line: "*<module>*, adapted from *<title>* by <authors> (<source>), <licence>. Changed." with the licence's link. For an open module, or a copy of one, also its own credit, its licence, and the address of the open module's page, which has the notices: BY-SA lets a link do that (4.0, section 3.a.2). What tells the story from the stat blocks on the sheet is §14.
  - **Copies carry it.** In a copy someone else made, the rows are `locked`: that copy's owner can add their own rows, and can't change or remove these. Once locked, a row stays locked in every later copy, a person's copy of their own copy included. A row that isn't locked stays so in the owner's own copy, because §11 suggests making one to open.
  - **While the module is open,** rows can be added and corrected, but not removed, and a row's licence can't be changed: close it first. Adding a BY-SA row to a module that's open under CC BY is refused: "This module is open under CC BY 4.0, and this source needs CC BY-SA. Close it, then open it again." The box also says that closing doesn't take back what was the owner's own and already published, and that CC BY never covered the other author's work.
  - **Limits:** 20 rows; 200 characters for a title, 2,000 each for authors and changes, 5,000 for the notice; and 50,000 for the whole list, because a module is one database row of at most 400 KB. Lists of modules leave `notice` out.
- **The Open box asks "Is this adapted from someone else's adventure?"** and needs an answer. Yes needs at least one row. The API can only check what's declared.
- **A picture on other terms** is listed under "Other people's work", as now, and marked as that work (§14). Beside a BY-SA story, it must be CC BY, BY-SA, CC0 or public domain, and used whole. If we redraw or edit it, it's an adaptation and goes in the list above.
- **Names that are the owner's own** may be empty when there's an "Adapted from", because they may all be the original's.
- **"Licences and credits", part 1,** for an adaptation: "*<module>* is adapted from *<title>* by <authors> (<source>), under <licence>. <changes>. The adaptation is © <year> <holder>, published by <publisher>. The story, characters, places, descriptions, maps and pictures are CC BY-SA 4.0." Then the original's `notice`. Nothing may suggest that the author approves of ours.
- **Part 2, the ORC notice,** begins "These creatures, hazards, items and rules, and not the story, are under the ORC License (or the OGL where listed):". In Reserved Material, "under CC BY 4.0" follows the story's licence.
- **A copy's own line** names the story's licence, and a copy of a BY-SA module also says: "What you add to the story is under CC BY-SA 4.0 too, if you share this copy." For CC BY, §11's rule stays.
- **Text on the module or a chapter** (`qkv8e`) is part of the story, under its licence. Credits typed there are welcome, and don't replace this page.

Everything else in §11 stays: only the two admins, only their own module, and it can't be taken back.

### The short notice

**Accepted by Devon word for word, 2027-01-01.** It's the first thing on "Licences and credits", and stands on the module's front page with a link to the rest. Devon's first version: "Game mechanics are licensed under the ORC License. Original art and setting text by [original author] are Reserved Material under the ORC License and are separately licensed under CC BY-SA 4.0. Paizo material is used under the Community Use Policy and is not covered by either license."

For a typical module:

> Game mechanics are licensed under the ORC License. The art and setting text, adapted from *<title>* by <authors> with additions by <holder>, are Reserved Material under the ORC License and are separately licensed under CC BY-SA 4.0. Paizo material is used under the Community Use Policy and is not covered by either license.

- **"Adapted from ... with additions by"** covers what we wrote and drew. It also stays true when the original is under BY-SA 2.0, 2.5 or 3.0: the adaptation is what goes out under 4.0, and the page below it names the original's own licence.
- **The ORC notice's Reserved Material line** says the same: "Reserved Material elements in this product include, but may not be limited to: the story, setting text, maps and pictures, <names>, and all elements designated as Reserved Material under the ORC License. The story, setting text, maps and pictures are separately licensed under CC BY-SA 4.0. This doesn't change the licence of the game rules."
- **With creatures or items under the OGL,** the first sentence becomes "Game mechanics are licensed under the ORC License, except those listed below as Open Game Content, which are under the Open Game License 1.0a.", and the last ends "not covered by any of these licenses."
- **The Paizo sentence shows when the module holds any published creature, hazard or item:** those come with Paizo's names and descriptions. (Our apps don't show its pictures.) Without one, it's left out. With it, the page also carries the policy's own notice, as the policy requires: "*<module>* uses trademarks and/or copyrights owned by Paizo Inc., used under Paizo's Community Use Policy (paizo.com/licenses/communityuse). We are expressly prohibited from charging you to use or access this content. *<module>* is not published, endorsed, or specifically approved by Paizo. For more information about Paizo Inc. and Paizo products, visit paizo.com."
- **What to keep out:** the policy allows free projects only, and its permission can't be passed on. Our licences let anyone sell what we publish. So nothing of Paizo's goes into what we write or draw: no gods, places, people or organizations of its setting, and no Paizo art or maps. It stays inside the published entries, and whoever sells a version takes it out or has their own permission. The Open box warns when the text holds a well-known name from Paizo's setting, from a short fixed list. It doesn't stop the owner.
- **Contact details,** which the policy also asks for: the page links to our site's licences page, which has them.

### The text to tick, for an adaptation

A new version beside §11's, used when the story is under BY-SA. **Devon accepted it word for word (decision C),** so it can't change without asking again. It's for BY-SA originals only.

> This module is adapted from the work listed under "Adapted from". Its story, characters, places, descriptions, maps and pictures are published under Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0), as the original's licence requires. Anyone may copy them, change them, share them and sell them, as long as they credit the original's authors and me, say what they changed, and share their version under the same licence.
>
> The game rules, including creatures and hazards I made or changed, are separate pieces under the ORC License (or the OGL where listed). Anyone may use those too, and sell what they make with them, under that licence's terms. I haven't copied rules text into the story, or the original's text into the rules.
>
> **I can't take this back.** If I close or delete the module, people can keep using what was published, under these licences.
>
> I read the original's licence on the original itself, and it allows this. What I changed and added is mine to publish this way. Any other work by others is on the licences page, stays under its own licence, and I've checked that the list is complete.
>
> This also covers what's added while the module is open, by me or by anyone I let write in it. I have their agreement.

A creature or item with OGL text in it stands beside the story as an ORC one does, so §11's rule stays: the box warns, names each such piece, and doesn't stop the owner. Better to choose creatures without any. **A creature we make for an example uses only ORC or only OGL content,** never both: Monster Lab allows a mixed one (Devon, 2026-12-24), but Paizo says neither licence's rules can be released under the other, so an example shouldn't rest on it.

### Order

1. `qkv8e`, text and pictures on a module and a chapter. It waits for nothing here.
2. `adapted_from` and the short notice, kept by copies and shown to every reader.
3. The BY-SA choice, its text to tick and the page's wording. The API goes live first, because it refuses fields it doesn't know.
4. One real adaptation, taken through all of it, before the other nine are written.

### Decisions (Devon, 2027-01-01)

- **A. BY-SA stories with Pathfinder creatures beside them: go ahead on our reading.** "ORC lets you have product identity stuff, right? (I know that's the ogl term). we are just declaring that the non orc stuff is available under BY-SA". The rules stay in separate pieces under the ORC License, and everything else is under BY-SA.
- **B. OGL adventures:** "Use some", after a second design (§13). Where the same adventure has a CC BY-SA release, that one is used. That leaves only Basic Fantasy's AA1 to AA3 from what we've looked at.
- **C. The text to tick, for a BY-SA adaptation:** "Accept it as written".

Sources, read 2027-01-01: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/legalcode), [Creative Commons' compatible licences](https://creativecommons.org/share-your-work/licensing-considerations/compatible-licenses/), [its FAQ](https://creativecommons.org/faq/), [Paizo's Community Use Policy](https://paizo.com/licenses/communityuse) (last updated 2024-08-22), and [the ORC License and its answers document](https://azoralaw.com/orclicense/).

## 13. Examples adapted from an OGL adventure (`gmt0s`)

Status: **ACCEPTED** (Devon, 2027-01-01), not built yet. Devon wants some OGL adventures among the ten (§12, decision B), and accepted the short notice and the text to tick below word for word, so neither changes without asking again.

**In short:** the story is Open Game Content under the OGL, and nothing else. Remastered Pathfinder creatures stand beside it as separate pieces, as in §12. Maps and pictures are our own. The original's title and its game's name appear nowhere but in the licence's Section 15, which carries the credits.

### What Basic Fantasy's OGL releases say

**Only AA1 to AA3 still need this section.** The other six read here have since come out under CC BY-SA 4.0 (§12). So nothing in this section is built until an OGL-only adventure is chosen.

Read from text taken out of the PDFs by the "modules" session; check each PDF before quoting it.

- **The whole text is Open Game Content,** except the licence.
- **Kept back as Product Identity:** product and product line names, "including Basic Fantasy Role-Playing Game", all artwork and graphic design, logos and trademarks. Names of people and places in the story aren't on the list.
- **Maps:** none says whether they count as artwork. We treat them as kept back.

### What the licence asks, and what we do

| OGL section | What we do |
|---|---|
| 2: no other terms on Open Game Content | The story is under the OGL alone, not also CC |
| 6: copy the original's copyright notices exactly, and add our own | The original's whole Section 15, word for word, then our line: "*<module>* © <year> <holder>." |
| 7: no Product Identity, and no claim of working with someone's trademark without their permission | No title, product name, game name, logo or picture of the original, in the module's name, its "book" field, its text or its credits. If a place in the story has the same name as the product (Morgansfort), it gets a new name. Naming Pathfinder is allowed: Paizo's FAQ says its Community Use Policy counts as the permission this section asks for, and the module is free. Someone who sells a version needs their own, such as Paizo's Compatibility License |
| 8: say which parts are Open Game Content | "All the text of this module is Open Game Content, except the entries listed under the ORC License. The maps and pictures are not." |
| 10: the whole licence goes with every copy | On "Licences and credits", which every copy has |
| 11: no advertising with a contributor's name | Authors are credited in Section 15 only, not in the list of examples or the short notice |

**Which Pathfinder rules:** the remastered ones are fine, under §12's reading. The OGL covers the Open Game Content in a work, and a work may hold other things if they're marked. The room's text must hold no ORC rules wording, and the creature no sentence of the story, exactly as in §12's table. The original's own rules are left out. Older Pathfinder creatures, under the OGL themselves, are fine too.

**Maps and pictures are drawn new, from the written descriptions,** without tracing or copying the original's. They're the owner's, under CC BY 4.0, and aren't Open Game Content.

### What changes from §11 and §12

- **§12's table of usable originals:** OGL becomes usable, by this section.
- **`open.licence`** takes a third value, `OGL-1.0a`: the story is under the OGL, and the maps and pictures under CC BY 4.0. If any row of `adapted_from` is under the OGL, or the module was copied from one under it, only this is accepted. **A story can't come from both an OGL and a BY-SA original:** neither licence allows the other. The API refuses it.
- **`adapted_from`, for an OGL original:** `notice` holds its whole Section 15 (the longest of the seven is about 1,700 characters, and the limit is 5,000). `title`, `authors` and `source_url` are kept for that module's owner and shown to nobody else, because they're what Section 7 and 11 are about. Someone else's copy is made without them, so its owner doesn't see them either: the row is there, locked, with its `licence`, `notice` and `changes`. Everyone sees: "Adapted from Open Game Content. Its authors are credited in Section 15 of the Open Game License, below." then `changes`.
- **"Licences and credits", part 1:** the short notice, then the line for section 8 above. **Part 2, the ORC notice:** its Reserved Material line names only the maps and pictures. **Part 3:** one copy of the OGL with one Section 15: our own lines, every original's, and those of any creature under the OGL, each once.
- **Copies** keep all of it, locked. What a copy's owner adds to the text is Open Game Content too, if they share the copy.
- **In print,** the line at the foot is "*<module>*. Text is Open Game Content under the Open Game License 1.0a.", with the address of the open module's page if there is one. The rest is §14.
- **§11's warning about OGL pieces** stays for creatures and items, and isn't shown for the story.
- **§12's text to tick** doesn't change. This one has its own.

### The short notice

> Setting text is Open Game Content under the Open Game License 1.0a; its authors are credited in Section 15 of that license. Game mechanics in the creatures, hazards and items are licensed under the ORC License, except those listed below as Open Game Content. Art and maps by <holder> are licensed under CC BY 4.0. Paizo material is used under the Community Use Policy and is not covered by any of these licenses.

### The text to tick

> This module's story, characters, places and descriptions are adapted from Open Game Content, and are published as Open Game Content under the Open Game License 1.0a, as the original's licence requires. Anyone may copy them, change them, share them and sell them, under that licence's terms.
>
> The maps and pictures are my own, made from the written descriptions without copying the original's maps or art. They're published under Creative Commons Attribution 4.0 (CC BY 4.0): anyone may copy them, change them, share them and sell them, as long as they credit me.
>
> The game rules, including creatures and hazards I made or changed, are separate pieces under the ORC License (or the OGL where listed). Anyone may use those too, and sell what they make with them, under that licence's terms. I haven't copied ORC rules text into the story, or the original's text into the ORC rules.
>
> **I can't take this back.** If I close or delete the module, people can keep using what was published, under these licences.
>
> I read the original's licence on the original itself, and copied its Section 15 exactly. The module doesn't use the original's title, its product names, its art or the name of the game it was written for. What I changed and added is mine to publish this way. Any other work by others is on the licences page, stays under its own licence, and I've checked that the list is complete.
>
> This also covers what's added while the module is open, by me or by anyone I let write in it. I have their agreement.

### Order

After §12 is built and one BY-SA adaptation is open: the third licence and its page, then the first OGL adaptation. Where the same adventure has a release under CC BY-SA, use that one, by §12: it's simpler, and its authors can be named.

Sources, read 2027-01-01: the OGL 1.0a as it stands in our rules data, [Paizo's licences](https://paizo.com/licenses) and [its Community Use FAQ](https://paizo.com/paizo/faq/v5748nruor1fw) (last updated 2019).

## 14. Licences by section, and in print

Status: **ACCEPTED** (Devon, 2027-01-01), not built yet. Devon, the same day: "make it so that we can assign license by section when there's a mixed license, and then in the pdf export, give different licenses different backgrounds and note that in the appendix".

And: "then we can let authors declare their license for their prose vs we know the license already for the rules".

**In short:** the author declares one licence for their prose. The rules' licences are known from the entries. So every section of an adventure has one licence, mostly without anyone choosing. Where a printed sheet holds more than one, each has its own background and a short label, and an appendix says what they mean.

### The author declares the prose

Any owner can, on any module of theirs, open or not: **"Licence for your own writing and pictures"**, in the module's settings.

| Choice | What it means |
|---|---|
| Not stated (the default) | We claim nothing, and the module prints as it does today |
| All rights reserved | The prose is theirs. In ORC terms it's Reserved Material, with nothing more offered |
| CC BY 4.0 | §11 |
| CC BY-SA 4.0 | §12 |
| OGL 1.0a, pictures CC BY 4.0 | §13 |

- **Any choice but "Not stated" needs the copyright holder's name,** typed for this, as in §11. It shows wherever the licence does.
- **Under the three open ones, the box says:** "Anyone you give this to may share it under this licence, and you can't take that back for copies they already have."
- **Declaring doesn't open anything.** Only an admin can open a module to everyone (§11), and that still needs its own text ticked. A module that's "Not stated" or "All rights reserved" can't be opened: the Open box starts from what was declared, and asks for one of the open three.
- **What the module comes from limits the choice:** with a BY-SA source, or as a copy of a BY-SA module, only CC BY-SA 4.0 or "Not stated"; with an OGL one, only the OGL or "Not stated". In a copy of a CC BY module, a declaration covers what the copy's owner adds, and the original's credit stays.
- **Stored** as `prose: {licence, holder}` on the module, with `all-rights-reserved` as the one value `open.licence` doesn't take. While the module is open, `open.licence` counts and `prose` can't be changed.

**Sections, backgrounds and the appendix apply to** a module with a declared licence, an open one, a copy of an open one, or one with an "Adapted from" row. If nothing is declared there, the appendix says "No licence is stated for the prose."

### Which licence a section has

A section is one entry in the list a room, a chapter or the module's own page is made of: a text, a read-aloud box, a picture, a creature, a hazard, an item, a check, a table.

| Section | Licence | Who sets it |
|---|---|---|
| Creature, hazard, affliction, item | Its own entry's: ORC, OGL, or both | Nobody: it's read from the entry, as on "Licences and credits" |
| Everything else, and a room's name, notes and exits | The prose's | The author, once for the module |
| Maps and pictures in a module whose story is under the OGL | CC BY 4.0 (§13) | Nobody |
| A text that is really game rules: a house rule, a rule explained in full | ORC or OGL | Chosen on the section |
| Someone else's work used whole, such as a picture under CC BY-SA 3.0 | That work's | Chosen on the section, from "Other people's work" |

- **The choice** is a "Licence" menu on a section that isn't an entry: "Same as my prose", "Game rules: ORC", "Game rules: OGL", then each row of "Other people's work". Anyone who can write the section can set it.
- **The story itself has one licence.** There's no choice of CC BY for one of our rooms and BY-SA for the next, and an OGL story and a BY-SA story still can't share a module (§13). So the texts to tick stay true as written.
- **One section, one licence.** Text that mixes story and rules wording is split in two.
- **Stored** on the section as `licence` (`ORC` or `OGL-1.0a`) or `work` (the id of an "Other people's work" row, which gets an `id` for this). Neither means the default. The API refuses both together, either on an entry, and a `work` that isn't in the list. A row in use can't be removed.
- **A copy keeps the marks,** and its owner can change them, as they can the text itself. What can't be changed is the credit to the authors it was copied from and its locked "Adapted from" rows (§11, §12). A copy already gets the module's "Other people's work" rows too; they keep their `id`, so the marks still point at them.
- **"Other people's work" gets its own place to edit,** for any owner. Today the list is saved only by opening a module, which only an admin can do.
- **"Licences and credits"** lists the marked sections by room, so the page is complete without the print.

### In print

- **The story stays on white:** it's most of the page. Each other licence on the sheet has its own pale background: ORC, OGL, and other people's work. A picture gets it as a frame and behind its caption.
- **A short label goes with every background:** "ORC", "OGL", "CC BY-SA 3.0". Colour alone fails on a black-and-white printer and for a colour-blind reader.
  - **One label for each section, naming every licence of what's printed inside it.** A creature under the ORC whose gear has an item with OGL text says "ORC and OGL". The appendix names the pieces.
  - **"ORC and OGL" is for both kinds of entry:** one that says it's under both, and an ORC one that holds text from older OGL books. It takes the ORC background.
  - **A table is prose.** A row that only names a creature or an item doesn't change that; a stat block printed in full has its own label.
- **A sheet with one licence has no backgrounds or labels.** The appendix still says what it is.
- **The colours are 521-Design's.** All text in a stat block, its red and gold headings included, keeps a contrast of at least 4.5 to 1. The stat block's parchment today can be the ORC's. The print sheet already makes the browser keep its colours, and a background carries on over a page break.
- **The appendix, "Licences and credits",** starts on a new page after the room:
  1. The key: each background and label on this sheet, with the licence's name, address and what it covers here. White is in it too.
  2. The short notice (§12 or §13), with Paizo's own notice where §12 asks for it.
  3. "Adapted from", then the credits and notices from the "Licences and credits" page, **for what's on this sheet only.** With any OGL content, the whole OGL and its Section 15, because that licence wants it with every copy.
- **Beside any OGL content, the appendix and the page say what isn't Open Game Content,** because section 8 of the OGL wants the line drawn. This goes in the OGL part, under the list of pieces:

  | The prose | The line |
  |---|---|
  | Adapted from someone's work (§12) | "The story, descriptions, maps and pictures are CC BY-SA 4.0 content by <authors>, with additions by <holder>. They are neither Open Game Content nor Product Identity." We can't declare another author's text our Product Identity, and calling it Open Game Content would put it under the OGL. With a CC BY source, its own licence is named |
  | The owner's own, CC BY or CC BY-SA | "The story, descriptions, maps and pictures are Product Identity of <holder>, and are not Open Game Content. They are separately licensed under <licence>." Section 7 lets an owner license their Product Identity by a separate agreement |
  | The owner's own, all rights reserved | The same, without the last sentence |
  | Not stated | "Nothing else here is declared as Open Game Content." |
  | Under the OGL (§13) | §13's line for section 8 |

  Then, if there are any: "Entries under the ORC License and other people's work are not Open Game Content either."
- **If a licence on the sheet can't be read,** the appendix names the piece, as the page does, and the print button says so first. **The same goes for the module itself:** a sheet printed from a run takes the licence from its module, which opening the run already fetches. If that failed, the appendix says "We couldn't read this module's licence", never "No licence is stated".
- **The line at the foot** (§12, §13) stays. It's what remains if someone prints only the first page.

Encounter Builder prints one encounter at a time today. A PDF of a whole module uses the same backgrounds, with one appendix at the end (§15).

### Order

With §12's step 2: first the labels, backgrounds and appendix. They need no new field, but working out a licence for each section is new code: today's page makes one list for the whole module. Then the declared licence for the prose. The "Licence" menu on a section comes last, before the first adaptation that needs it is opened.

## 15. A PDF of a whole module (`x7072.2`)

Status: **DESIGNED** (521-architect, 2027-01-01), not built yet. Devon wants it, as a separate job after §14's labels, backgrounds and appendix (`x7072.1`). It adds no licence wording, so the texts Devon accepted stay as they are. 521-Design decides how it looks.

**In short:** "Print / PDF" on the module's own page opens one long sheet: a front page, then every chapter with its map and rooms, then one "Licences and credits" appendix. The browser saves it as a PDF, as it does for a room today. It's built in encounter-builder-web only: no server work, and nothing new is stored.

### What's in it, in order

1. **Front page:** the module's name, its book, the credit line and the short notice (§12, §13) where the module has them, then the module's own text and pictures (`qkv8e`).
2. **Contents:** chapters and rooms, each a link to its place.
3. **Each chapter, on a new page:** its name, its text and pictures, its map, then its rooms in the sidebar's order. "Unsorted" comes last, if it has any.
   - **The map** is the chapter's picture at the width of the page, with each room's marker as on screen. It's a plain drawing, as the Room tab's map is, not the interactive one. A chapter with no picture has no map: each room lists its exits.
4. **Each room, as its own sheet prints today,** with these differences:
   - Rooms follow one another on the page, as in a book. Only chapters start a new page.
   - The treasure chart is left out. The line under the room's name already gives its threat, treasure and XP.
   - Exits and links to other rooms go to that room in the PDF.
   - A room's own uploaded picture is printed. A room shown as a crop of the chapter's map isn't, because the whole map is there.
5. **The appendix** (§14), once, at the end.

- **A creature that's in several rooms has its stat block in each.** Every room can then be run from its own pages, as from a room's sheet today. The cost is a longer PDF.
- **It's the GM's copy:** notes, secrets and hidden doors are all in it. The sheet's toolbar says so.
- **From a run,** it prints what a room's sheet prints from a run, with the variant chosen and what was rolled.
- **Anyone who can open the module can print it,** as they can each room now, signed out included.

### Licences

§14 holds, with the whole module as one sheet:

- **Which backgrounds and labels are used is decided once, for the whole PDF,** never room by room, so a colour means the same on every page.
- **The appendix covers the whole module.** It's the "Licences and credits" page with §14's key on top, and the OGL's text at most once. That page already reads every room, so nothing needs sorting by sheet.
- **A module that §14 doesn't cover has no appendix,** because nothing is claimed for its prose. But a whole PDF is easy to pass on. So its owner sees in the toolbar, not on paper: "This PDF has no licences page. To share it, first state a licence for your writing in the module's settings." This needs §14's declared licence. Until that ships, the line leaves out its second sentence.

### Waiting for everything to load

Today's sheet says "Wait for stat blocks to load, then print." With a hundred blocks nobody can check that by eye, and a block that failed would go unnoticed.

- **The print button waits** until every stat block, its gear, every picture and the appendix has loaded or failed. Until then the toolbar counts: "Preparing room 12 of 60".
- **What failed is named, with "Try again".** The owner can still print: the PDF then says at that place what couldn't be loaded, as a room's sheet will (`on0km`).
- **So each block tells the sheet when it's done:** loaded, or failed and why. Gear has to count too. Today it loads after the block, and a failure there says nothing. The room's sheet gets the same button, and its "Wait" line goes.
- **Rooms are added to the sheet a few at a time,** the next when an earlier one is done. The shared queue (`039w7`, 16 entries at a time) isn't enough: stat blocks, templates and gear are fetched outside it, so a whole module at once would send hundreds of requests to the rules API together.
- **Saves come first:** anything still waiting to be saved is saved before the sheet reads the module. If that fails, the sheet says so.

### What the browser can do

Tried in Chrome 158 with 120 made-up rooms, 226 pages (2027-01-01):

- **Links inside the PDF work,** from the contents and from exits.
- **Page numbers at the foot work,** from the page's own CSS (`@page` with `counter(page)`). Not tried in Firefox or Safari.
- **The contents can't give page numbers:** Chrome doesn't fill them in (`target-counter`). On paper, a reader finds a room by its name and the order of the contents.
- **Not tried:** real stat blocks and maps in that number. Before it ships, print the largest module we have on staging, and write down the time, the size of the file and whether a phone manages it.
- The page's title becomes the module's name while the sheet is open, because browsers suggest it as the file's name.

**Why not make the PDF on a server:** that needs a browser running there, with its own updates, memory and cost, for a file the GM's own browser already makes. If the largest module turns out too slow, printing one chapter at a time is the next step, not a server.

### Order

1. After `x7072.1`'s labels, backgrounds and appendix, and `qkv8e`.
2. First the "done" signal and the waiting print button, on the room's sheet. They're useful there alone.
3. Then the module's sheet, which uses the room's sheet for each room.

**One check that must exist:** a module with a declared licence, two chapters, a creature that fails to load and an ORC and an OGL entry. The button waits, the failure is named, both rooms use the same backgrounds, and there's one appendix.

### Not planned

A players' version without secrets, a choice of what to leave out, one chapter alone, and a treasure summary. Each is small to add if someone asks.
