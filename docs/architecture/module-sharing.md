# Sharing an Encounter Builder Module

Status: **ACCEPTED** (Devon, 2026-12-31, §9), not built yet. Bead: `bd_521Studios-65f2k`. Built by encounter-builder, in encounter-builder-api and encounter-builder-web only. Nothing reaches production before the releases planned for after the January 1 game.

Devon, 2026-12-31:
- "we should make a sharing feature where I can give him collaborative access to a module. we should be able to invite people with read/write/comment, which implies a comment feature"
- "someone shared with can also make their own copy that they can then edit. in fact, let's just say that if you want to run it, you have to do it from the copy"

## 1. In short

- **The owner invites a person to one module,** to read, comment or write. Each level includes the ones before it.
- **Anyone invited can make their own copy.** It's an ordinary module that they own: they edit it, run it and link the run to a game they GM, with what exists today.
- **Only a module's owner can run it.** So runs don't change at all: a run's GM is always its module's owner, as now.
- **Three steps, each useful alone:** read and copy, then write, then comments (§7).

## 2. Who can do what

| | Read | Comment | Write | Owner |
|---|---|---|---|---|
| Open the module, its maps and pictures | yes | yes | yes | yes |
| Make their own copy | yes | yes | yes | yes |
| Leave (end their own access) | yes | yes | yes | |
| See and write comments | | yes | yes | yes |
| Change, add and delete chapters and rooms, upload pictures, change settings | | | yes | yes |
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

There is no public link and no page that lists shared modules. A module can hold text from a published adventure, so it goes only to people the owner chose. The Share box says: "Only share what you have the right to share. People you invite can make their own copy, and share that."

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
| **1. Read and copy** | Share box, invites, "Shared with you", read-only pages, "Make my own copy", remove and leave, `forget` (§8) | The policy lines (§8), and the check of what's drawn (below) |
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

**The privacy policy** needs these lines (Devon approved the words, 2026-12-31). They're published before or with step 1, and stay out of the page if it's published before sharing exists. The last sentence, about what you wrote into the module, goes in with step 2, and the parts about comments with step 3. The draft for step 1 is infra-frontend #57:
- Under "What you make": "If you share an Encounter Builder module, the people you invite can see everything in it, and the name you typed for them to see. They can make their own copy, change it and share it. If you're invited, the module's owner sees the name you gave, and people who can comment see it on your comments."
- Under "Seeing, changing and deleting it": "An Encounter Builder module you've shared is deleted for everyone you invited, but copies they've made stay. In modules other people shared with you, we delete your name and your comments. What you wrote into the module itself stays."

## 9. Decisions (Devon, 2026-12-31)

1. **The first version:** invite links that work once and last 14 days, read access, "Make my own copy", no public link, and both policy lines in §8. Devon was told that a copy can be shared on, and stays if the original is deleted.
2. **Taking in later changes: not in the first version.** Someone who wants the new rooms makes a new copy. If that's not enough, add only chapters and rooms that are new in the original, picked by the person, and never change what they have.
3. **Write access:** change, add and delete chapters and rooms. Only the owner invites people, removes them or deletes the module.
4. **Comments:** on the module, a chapter, a room, or one item in a room. The owner and people who can comment or write see them. Readers don't. They're deleted with their author's account.

## 10. Not planned

- Public modules, or a link that anyone can use.
- Running someone else's module without a copy.
- Handing a module to a new owner: they make a copy.
- Picking a guest from the people in your Let's Roll games. membership-service could answer that later, if links turn out to be a nuisance.
