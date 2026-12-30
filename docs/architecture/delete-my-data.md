# Deleting a person's data (`oh8o9.3`)

Status: **ACCEPTED** (Devon, 2026-12-30, including that games and parties a person runs go with them, §5). The privacy policy will promise that a person who asks gets their data deleted, or a copy of it, within 30 days. This is how. It has to work before the policy is published.

Facts come from reading each repo's `main` on 2026-12-30. Each owner checks their own row.

## 1. The plan in short

1. **By hand, with one command per app.** Few people will ask, so there's no button and no service that calls the others.
2. **Each app's command lists first, and deletes only when told to.** The list, as JSON, is also the copy of the data.
3. **The commands run from our own machine,** with the usual production access. No app gets a new address that can delete a person. report-service already has one, for admins only, and keeps it.
4. **Devon says yes to each production deletion.**

## 2. The command

`forget -table <table> -sub <sub>` in each Go repo, beside its other commands. lets-roll has a rake task that does the same.

- **With no other flag it only reads:** it prints every item that belongs to the person as JSON, and a count of each kind on stderr.
- **`-delete`** removes them. It can be run again after a failure, and a second run finds nothing.
- **It logs the sub and counts,** never an email or anything the person typed.
- **Test:** two people with data in the same table. Forgetting one leaves nothing that names them, and leaves the other's items unchanged.

## 3. What each app holds

| App | Deleted | Stays |
|---|---|---|
| auth-service | The principal, its email claim, API tokens, sign-in sessions, refresh tokens, the uploaded picture, and later the Google link | Impersonation records, until their year is up. Sign-in counters, which expire in minutes |
| lets-roll | The user, roles, games they run (§5), invitations sent to their address, invite mails they sent | Their characters in other people's games, with no user |
| membership-service | The person's profile and list of games. lets-roll resends its games without them | |
| encounter-builder-api | `OWNER#` modules with their chapters, encounters and map images; `GM#` runs, and those runs' `LRGAME#` pointers | |
| party-treasure-api | Parties they run, at once and not after the usual 30 days; their `USER#` rows; their id on characters in other people's parties | The characters and the party's items |
| dice-service | `USER#` rows (rolls, luck, webhook, dice), and each of those dice's own rows and statistics | Fairness totals, which name nobody |
| monster-lab | Their creatures, shared ones included, and reports about those | |
| report-service | **Built:** `DELETE /people/{sub}/reports`. A copy of a person's reports isn't | |
| Mixpanel | The person's profile and events, through Mixpanel's own deletion request | |

wyrd and the rules data API keep nothing by person, as far as I found: only reports of bad names or bad data.

**Pictures in S3:** a versioned bucket keeps a deleted file as an old version. 521-infra checks the buckets that hold map images and account pictures: versioning is off, or old versions expire within 35 days.

## 4. Doing one

1. **Check who's asking.** A mail's From line can be forged. Write to the address on the account and wait for an answer from there. Never act on the first mail alone.
2. **Ask about games they run** (§5), and whether they want a copy.
3. **List everything** in every app. Send the copy if they asked for one. Show Devon the counts and ask.
4. **auth-service first,** so nobody can sign in and make more. Wait 15 minutes for the tokens already out to expire.
5. **Then the other apps,** in any order, but lets-roll before membership-service: lets-roll resends its games when the user goes.
6. **List again.** Every app should find nothing.
7. **Write down the sub and the date,** with no name or address, and answer the person. Delete the copy, and the mails once they're 30 days old.

**After restoring any backup,** run the deletions on that list from the last 35 days again. Otherwise the backup brings people back. DynamoDB's backups go back 35 days, and the production database's 7.

## 5. Games they run

A game can't work without its GM: lets-roll can't even send it to the other apps. So a game or party goes with the person who runs it, unless they ask us to hand it to another player first. Handing over is by hand too.

Characters in other people's games stay, with no owner, as they do today. If the person wants those gone as well, they're deleted with their rolls.

## 6. Build order

1. Each app's command, in any order (§3). auth-service's comes before Google sign-in, and gains the Google link with it.
2. One full run on staging with a made-up person who has something in every app.
3. The policy goes live, once everything it says is true:
   - every command in §3 works, and step 2 passed;
   - Let's Roll sends Mixpanel only the account number and the button pressed (`oh8o9.1`), and the profiles already there are cleared;
   - **Mixpanel's support has dealt with past events.** We keep the usage history (Devon, 2026-12-30), so support is asked to take personal details out of it. Until they confirm, the policy's Mixpanel line isn't fully true;
   - privacy@521studios.com reaches us (`oh8o9.4`);
   - "Report a problem" is live (`tpp4w`), or the policy's lines about it come out;
   - Devon has approved the words, and everyone named in it has agreed to be.
