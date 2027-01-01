# Deleting a person's data (`oh8o9.3`)

Status: **ACCEPTED** (Devon, 2026-12-30, including that games and parties a person runs go with them, §5). The privacy policy will promise that a person who asks gets their data deleted, or a copy of it, within 30 days. This is how. It has to work before the policy is published.

Facts come from reading each repo's `main` on 2026-12-30. Each owner checks their own row.

## 1. The plan in short

1. **By hand, with one command per app.** Few people will ask, so there's no button and no service that calls the others.
2. **Each app's command lists first, and deletes only when told to.** The list, as JSON, is also the copy of the data. So the copy holds what would be deleted, plus the person's own characters in other people's games, but not what those characters carry: that belongs to the party.
3. **The commands run from our own machine,** with the usual production access. No app gets a new address that can delete a person. report-service already has one, for admins only, and keeps it.
4. **Devon says yes to each production deletion.**

## 2. The command

`forget -table <table> -sub <sub>` in each Go repo, beside its other commands. lets-roll has a rake task that does the same: `person:forget[sub]`, with `DELETE=yes` to delete. It runs as an ECS task, so whatever it prints goes to the service's log.

- **With no other flag it only reads:** it prints every item that belongs to the person as JSON, and a count of each kind on stderr.
- **`-delete`** removes them. It can be run again after a failure, and a second run finds nothing.
- **It logs the sub and counts,** never an email or anything the person typed.
- **lets-roll's copy must not go through its log** (`oh8o9.3.12`, live in production since 2026-12-31). The first staging run put the whole copy in CloudWatch, where production keeps it for 90 days. So the copy goes through a private S3 bucket, and the task prints only the sub, counts and game ids.
  - **Get it with `scripts/person_copy staging|production <sub> [<sha256 of an address>]`** in the lets-roll repo, or `-` in place of the sub for someone who was only invited. It saves a private file in the home folder of whoever runs it, then deletes the bucket's copy. Tested in full on staging with made-up people; not yet run in production.
  - The rake task run by hand on staging or production prints only counts, never the copy.
  - A copy left behind in the bucket goes by itself after about a week. Never put a name or an email in the file's name: more roles can list the files than read them.
- **Test:** two people with data in the same table. Forgetting one leaves nothing that names them, and leaves the other's items unchanged.

## 3. What each app holds

| App | Deleted | Stays |
|---|---|---|
| auth-service | The principal, its email claim, API tokens, sign-in sessions, refresh tokens, the uploaded picture, and later the Google link | Impersonation records, until their year is up. Once admin tokens are live ([admin-tokens.md](admin-tokens.md); auth-service #56): the record of each trade, and of each token (who made it, what for, when it ended), for a year after it ends. They hold no `sub`, so the command doesn't list them. A token's purpose and a trade's reason are free text and can name someone, so they stay until they expire too. Sign-in counters. They stop counting within minutes, but one can hold the email address, and DynamoDB may take a few days to remove an expired row |
| lets-roll | The user, roles, games they run (§5), invitations and invite mails sent to their address, invite mails they sent, and the records of them acting as someone else | Their characters in other people's games, with no user, unless `CHARACTERS=delete`. Records of an administrator acting as one of those characters |
| membership-service | The person's profile, their list of games, and the games they run, for everyone in them: lets-roll can't resend a game whose GM is gone. It refuses, deleting nothing, while a game someone else runs still names the person | |
| encounter-builder-api | `OWNER#` modules with their chapters, encounters and map images; `GM#` runs with their play state, and those runs' `LRGAME#` pointers, a migrated game's `DEFAULT` one included. Once modules can be shared ([module-sharing.md §8](module-sharing.md), not built yet): the guest list, invites and comments of their own modules, and their name, access and comments on other people's | Once modules can be shared: copies other people made of their modules, and what they wrote into someone else's module |
| party-treasure-api | Parties they run (§5 says which), at once and not after the usual 30 days; their `USER#` rows; their id on characters in other people's parties | The characters and the party's items |
| dice-service | `USER#` rows (rolls, luck, webhook, dice), and each of those dice's own rows and statistics | Fairness totals, which name nobody, and the statistics of a die they released earlier, which nothing links to them. Rolls expire by themselves after 90 days, and the policy gives that number; luck counts never do |
| monster-lab | Their creatures, shared ones included, and reports about those | Copies of a shared creature in other people's encounters and games, which may carry the author's "Credit as" name (below) |
| report-service | Their reports and pictures, and the block on their sending more, if they have one. Two admin calls: `DELETE /people/{sub}/reports` and `DELETE /blocks/{sub}`. `cmd/person` only reads: it prints the copy, and says whether there is a block | A count of how many reports they sent that day, with their sub. It expires three days after their last report that day, and DynamoDB may take a few more to remove it. The copy leaves it out |
| Mixpanel | The person's profile and events, through Mixpanel's own deletion request | |

wyrd and the rules data API keep nothing by person, as far as I found: only reports of bad names or bad data.

**Credit names on copied creatures.** Someone who shares a creature types a name to be credited as. If they made changes of their own, the name goes into the creature's licence notice; one with only published templates has no such line. An app that adds the creature keeps a copy, notice included. So will a copy someone makes in Monster Lab, in their account or browser, and it can be shared again ([monster-lab.md §5.2](monster-lab.md); Devon, 2026-12-31). The policy and the share form say so before or with that release. Deleting the author takes the creature down but doesn't touch those copies, as when an author withdraws one ([lab-creatures-elsewhere.md §5](lab-creatures-elsewhere.md)). The name may be a real one. **The copies keep it, and the policy and Monster Lab's share form both say so** (Devon, 2026-12-31: "Keep it, say so"). The creature was shared under a licence that credits its author, and it's part of someone else's game by then. Tested on staging on 2026-12-31: a copy in another person's module kept the name after its author was deleted.

**What an administrator did while acting as someone** (Let's Roll; agreed 2026-12-31, not built yet; today only its log has it, `ippp0`). It becomes part of the session record, so that the log can be kept 14 days:

- One row for each thing done: the session, a fixed word for the action, the id of what was changed, which of its database columns changed (their names, never their values), and the time. No names of people, characters or games, no typed text (a variable's or shortcut's own name is typed), and no id of the person acted as: the session already names the character. The rows go with their session, after a year or when the administrator's own account is deleted. The database does that itself, because the yearly clean-up deletes sessions without running any code for each.
- Who ended a session by force is a field on the session. It's blanked if that administrator's account is deleted.
- When the person acted as is deleted, both stay until the year is up, as the policy says. Their character no longer points to an account, so nothing in the record does either.
- **The copy** leaves these records out, like the session records, because it holds what would be deleted. Someone who asks who has looked at their account gets an answer by hand: when, and what was done.

**Logs** can hold a person's account number or internet address. The commands don't touch them; they expire by themselves. Checked in both accounts on 2026-12-31: every service's log is kept 14 days, except Let's Roll's (90 in production) and report-service's (60, on staging so far), and CloudFront and the load balancer keep no request logs. The policy says up to 90 days, so **a service's log retention can't go above 90 days** without changing the policy.

**Mail to privacy@521studios.com** (`oh8o9.4`, `cy5y6`) goes to a Google group, which passes each mail to two people and to an address of ours that only raises a notice. It holds the person's address, name and whatever they wrote, and is kept in these places:
- **The two people's mailboxes,** with our answers, until each of them deletes them: step 8 of §4. Google may put a request in Spam, as it did with one of our tests, so look there when a notice comes. After a mail is gone from the bin, a Google Workspace administrator can still restore it for 25 days.
- **The copy our mail service stores in S3,** from the notice address, goes by itself 30 days after the mail arrives. The bucket isn't versioned, nothing is forwarded from it, and the log holds only the mail's id. Nothing to do by hand.
- **The group's own conversations,** if its conversation history is on. Not confirmed off yet (2027-01-01). Turning it off keeps new mails out but doesn't delete the old ones, so step 8 covers them.
- **The notice in our Discord alerts channel** says only that a mail came. It must never carry the sender, the subject or the text, or Discord would hold them too.

**Pictures in S3:** a versioned bucket keeps a deleted file as an old version. 521-infra checks the buckets that hold map images and account pictures: versioning is off, or old versions expire within 35 days.

**Pictures in CloudFront:** deleting the file isn't enough. CloudFront kept account pictures and Encounter Builder's images for up to a year, and in the first staging run both still opened after the deletion (2026-12-31). Now it keeps them for at most an hour.

- **At most an hour for `/avatars/*` and `/maps/*`** (`oh8o9.3.13`; live on staging and in production since 2026-12-31). Tested on staging: a deleted picture of each kind still opened just after the deletion and answered 403 about an hour later, with nothing cleared by hand. It covers people who remove a picture themselves, and no service needs permission to clear a cache. In production the setting is checked, but nothing was deleted to test it.
- A browser that has already shown a picture can keep its own copy. We can't reach those.

## 4. Doing one

1. **Check who's asking.** A mail's From line can be forged. Write to the address on the account and wait for an answer from there. Never act on the first mail alone.
2. **Ask about games they run** (§5), and whether they want a copy. Any hand-over is finished before the next step.
3. **List everything** in every app, lets-roll first: party-treasure-api's list needs its `games_to_delete`, as `-games`. Without them it misses parties linked to those games. Note the account picture's id and the ids of the Encounter Builder modules, for step 6. Send the copy if they asked for one. Two apps list pictures without including them: download `<issuer>/avatars/<id>.png` for auth-service, and give report-service's command `-pictures <new folder>`. Both have to be done before anything is deleted. Show Devon the counts and ask.
4. **auth-service first,** so nobody can sign in and make more. Wait 15 minutes for the tokens already out to expire.
5. **Then lets-roll,** which resends the games they only play in without them. Keep the `games_deleted` it prints: party-treasure-api needs them, as `-games` (§5). **Then the other apps,** in any order. report-service refuses for an hour after the person's last report (409 `too_recent`): try again at the `retry_at` it gives.
6. **Check that the pictures are gone.** An hour after the deletion, open the account picture, `/avatars/<id>.png`, and one picture from each deleted module, `/maps/<module id>/…`: each should answer 403.
7. **List again,** with the same `-games`. Every app should find nothing. Then run auth-service's `bin/leftover-pictures <env>`: it lists uploaded pictures that no account names, left when replacing one failed to delete the old one. `forget` can't find those, and nothing says whose they were. An upload under way can show up too, so list twice before deleting one.
8. **Write down the sub and the date,** with no name or address, and answer the person. Delete the copy of their data. 30 days after answering, delete the mails about the request from both people's mailboxes: the inbox, Spam, the sent ones and the bin. Ask each person, and note that both have done it. Then look in the privacy@ group's conversations, and delete any about the request there too.

### Someone who was invited but never signed in

They have no sub, so the commands can't find them. lets-roll holds the invitations sent to their address and a record of each invite mail, and finds both by a digest of the address. Check who's asking (step 1), then:

1. **Make the digest.** Run this and type the address when it waits, so that it's never in a command, a shell history or a log:
   `ruby -rdigest -e 'puts Digest::SHA256.hexdigest($stdin.gets.strip.downcase)'`
2. **List:** `EMAIL_SHA256=<digest> bundle exec rails person:forget` gives the counts, and `scripts/person_copy <env> - <digest>` the copy (§2).
3. **Delete:** the same with `DELETE=yes`. In production it needs Devon's yes, like any other.
4. **List again.** It should find nothing.
5. **Write down the digest and the date** in place of the sub, and delete that line after 35 days. A digest can be matched to an address by anyone who guesses the address, so it isn't kept for good.

- **If the address belongs to a Let's Roll user,** the task refuses and names their sub. Do the normal steps.
- **A user who was also invited at a second address:** give both, `EMAIL_SHA256=<digest> bundle exec rails "person:forget[sub]"`. Write to the second address too, and wait for an answer from it: having the account doesn't show that the other address is theirs.
- **Someone with an account who never opened Let's Roll** does have a sub. Do the normal steps, and give lets-roll the digest.
- **The address isn't blocked.** If a GM invites them again, a new invitation is stored.

**After restoring any backup,** run the deletions on that list from the last 35 days again. Otherwise the backup brings people back. DynamoDB's backups go back 35 days, and the production database's 7.

## 5. Games they run

A game can't work without its GM: lets-roll can't even send it to the other apps. So a game or party goes with the person who runs it, unless they ask us to hand it to another player first.

**Handing over:**

- **A Let's Roll game:** the person does it themselves, with "Assign as GM" on the Players panel. If they can't sign in, we do it with `person:hand_over[game_id,sub]`, where `sub` is a player with a character in that game.
- **A party made in Party Treasure without a Let's Roll game:** link it to a Let's Roll game, then "Assign as GM" there. There's no other way.
- **An Encounter Builder run can't be handed over yet.** Its GM is set when it's made, and a Let's Roll hand-over doesn't change it: the old GM keeps the run and the new GM can't open it. So the run and its module are deleted with the person, and the new GM starts without them. We build it when someone first asks; the 30 days leave time. The run then moves to the new GM with **a copy of its module**, because the old GM may use the module elsewhere, and whatever is still theirs is deleted with them.

**A Party Treasure party linked to a Let's Roll game goes with that game,** and stays if the game was handed over. The person's id isn't enough to tell:

- An adopted party keeps the id of whoever ran it when it was linked, even after the game has a new GM. Deleting by that id would take the new GM's party.
- An older linked party has no GM stored at all, so a search by id misses it.

So party-treasure-api's command is also given the ids of the games lets-roll deleted. It deletes the parties of those games, and the person's own parties that have no game. It lists any other linked party that still holds the person's id, removes the id, and keeps the party.

Characters in other people's games stay, with no owner, as they do today. If the person wants those gone as well, they're deleted with their rolls.

## 6. Build order

1. Each app's command, in any order (§3). auth-service's comes before Google sign-in, and gains the Google link with it.
2. One full run on staging with a made-up person who has something in every app.
3. The policy goes live, once everything it says is true:
   - every command in §3 works, and step 2 passed;
   - lets-roll's copy stays out of its log (`oh8o9.3.12`), and a deleted picture stops opening within an hour (`oh8o9.3.13`);
   - Let's Roll sends Mixpanel only the account number and the button pressed (`oh8o9.1`), and the profiles already there are cleared;
   - **Mixpanel's support has dealt with past events.** We keep the usage history (Devon, 2026-12-30), so support is asked to take personal details out of it. Or the policy says what Mixpanel used to get and that it's being removed (proposed 2026-12-31, infra-frontend #59): then the clean-up can come after publishing, but it still has to be done;
   - what the policy says about an administrator acting as someone is true of Let's Roll too. It says a reason is given, it ends within an hour, and the record is kept for a year. That is auth-service. Let's Roll asks for no reason, nothing ends a session on its own, and its records are never deleted (`oh8o9.5`);
   - Monster Lab's share form says that copies may keep the credit name (§3; `oh8o9.3.10`);
   - privacy@521studios.com reaches us (`oh8o9.4`);
   - Monster Lab works without a sign-in (`2kxzn`), or the policy's line about it comes out, and no log quotes a creature: not Monster Lab's, not pfsrd2-data-api's (monster-lab.md §5.1);
   - no server log holds what people type, in searches or forms: pfsrd2-data-api logs only the path (`wyng6`) and Let's Roll logs field names without values (`ippp0`), and production's CloudFront and load balancer access logs are off, as staging's are (521-infra checked production again on 2026-12-31). Lines logged before the fixes don't hold it up, and the policy doesn't mention them (Devon, 2026-12-31: only friends had used the apps);
   - "Report a problem" is live (`tpp4w`), or the policy's lines about it come out. They come out for now (Devon, 2026-12-31), and go back in before the button is live;
   - Devon has approved the words, and everyone named in it has agreed to be. Both done on 2026-12-31, except the new Mixpanel and Anthropic sentences in infra-frontend #59. Publishing needs a separate yes.
