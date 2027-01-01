# Admin App, App Visibility and Groups

Status: **PROPOSED**, nothing built. Epic `bd_521Studios-04mpl` (P1). Owner: 521-architect. 521-auth builds auth-service's part and reviews the security side; 521-design does the admin pages and the "isn't open yet" page; each app takes its own part. **It has to be live before any app goes public.**

Devon, 2027-01-01: "per app I want to be able to select what shows up in the menu, and have a place to manage this. [...] then I want to be able to put users in groups that can see more. Idea is I don't want to test all of these things publically all at once. I want to be able to take the apps out one by one for getting feedback."

## In short

- **auth-service holds the settings and the groups,** and works out one list per person: the apps and features they can see.
- **Signed in, the list travels in the token** every app already checks. Nothing new has to be asked, so there's nothing new that can be down.
- **Signed out, it's one small public file** that says what's open to everyone.
- **A closed app shows "isn't open yet", and its API refuses its own page's requests.** Other apps can still read what they need from it, so a game in progress doesn't break.
- **Closed means "not ready for you", not "secret".** The apps' code is public already. Who owns what is checked as it is today, and no group gives anyone rights over other people's things.
- **The admin app is a set of pages on auth-service, at `/admin`,** for holders of the `admin` role.
- **Order:** whole apps first, which is enough to go public. Then features, then moving admin tokens and acting-as into the admin app, then acting-as in the apps that lack it.

## 1. Settings and groups

**They live in auth-service,** because it already knows every account, signs the tokens, and has the sign-in session the admin pages need. Another service would be one more thing every app depends on.

**Groups aren't roles.** A role gives power (`admin`, `impersonator`, `admin_tokens`) and is granted from the command line, in production by Devon only. A group only shows more. They're stored apart, so that nothing done on a web page can make someone an admin.

| Item | Holds |
|---|---|
| `ACCESS` (one item) | For each app and feature: open to everyone or not, and which groups see it. Written only if nobody else changed it meanwhile |
| `GROUP#<id>` | The group's name and a line on what it's for |
| `GROUP#<id>` / `MEMBER#<sub>` | One member, with `sub` as its own field, so that deleting a person finds it |
| `groups` on the principal | The same membership, read when a token is made. Changed with the member row in one transaction, by adding or removing one value, as roles are |
| `ACCESSLOG` | Who changed what and when, by account id. Kept a year |

- A password reset rewrites the whole principal (`FinishReset`), so a group change at the same instant could be lost. 521-auth makes that write conditional, or leaves `groups` out of it.
- **The first group is "Early access".** A one-time command puts every account that exists on the day this goes live into it, and prints the count. New accounts are in no group.
- Adding someone takes the exact email address of an existing account. Someone new signs up first, then gets added.

**The list of what can be switched is code:** one file in auth-service, with each app, its features and a line on each (§5). Anything missing from the file is closed, and **anything added to it starts closed to everyone but Early access.** So a new feature is never public by accident.

## 2. The answer every app reads

One format everywhere: a list of names, `app` or `app/feature`.

```json
{"apps": ["lets-roll", "encounter-builder", "encounter-builder/share"]}
```

A feature is in the list only if its app is too. An `admin` holder also gets `admin`, which puts the admin app in their menu and opens nothing by itself.

| Who asks | Where the answer is |
|---|---|
| A page with someone signed in, and its API | The claim `apps` in the access token |
| A page with nobody signed in | `GET <issuer>/apps.json`: what's open to everyone. No cookies, any origin, cached for a minute |
| Let's Roll's server, whose browser holds no token | `GET <issuer>/apps/for?sub=<sub>` with a service token, kept for 5 minutes |

One function in auth-service makes all three, so they can't disagree.

- **Which tokens carry it:** sign-in and refresh tokens; personal tokens (PATs), with only their own app's names; tokens for acting as someone, with *that person's* list, since the point is to see what they see. An admin token's trade always gets the app it asked for, so a closed app never stops a repair.
- **Not ID tokens.** Let's Roll keeps its ID token in a cookie that holds 4 KB.
- A page reads the claim only to decide what to draw. The API checks the signature, as today.

**How fast a change takes effect**

| Change | Signed in | Signed out |
|---|---|---|
| Opened, or someone added to a group | On the next page load: before a page says "isn't open yet", it refreshes the token once. In other apps' menus, within 15 minutes | About a minute |
| Closed, or someone removed | Within 15 minutes, when the token runs out | About a minute |
| In Let's Roll | Within 5 minutes | About a minute |

Nothing ends a session, and nobody's data is touched. Someone removed from a group finds everything as it was when they're let back in.

**When auth-service can't be reached**

- **Signed in:** the token keeps working until it runs out, as it does today. Visibility adds no new way to be locked out.
- **Signed out:** the page uses the last answer this browser got, if it's under a day old. CloudFront also keeps serving its copy of the file. With neither, it says "Couldn't check whether <app> is open. Try again", never "isn't open yet", and doesn't open.
- **Signed in, but the one refresh before "isn't open to your account yet" fails:** the page says "Couldn't check whether <app> is open. Try again" too. It says an app is closed only when it knows.
- **Let's Roll:** the last answer for that person; failing that, the public file; failing that, only Let's Roll itself. Dice, characters and the game page never wait for any of these. A feature already on in a game stays on (§5).
- A missing claim counts as an empty list. auth-service therefore ships first, and the apps follow at least 15 minutes later.

## 3. What "closed" means

**The page.** Every address of the app shows the same short page, deep links and shared links included: the app's name, "isn't open yet", the app menu and a Sign in button. Signed out, it doesn't suggest that signing up gets you in, because a new account is in no group: "Already have access? Sign in." Signed in without access, it says "isn't open to your account yet", names the account, and offers "Use a different account", which asks for a sign-in even though this browser has one (`prompt=login`). Without that, the silent sign-in would bring the same account straight back. A page finds out who you are first (the silent sign-in the apps have), so someone with access never sees it flash by. The rules reference has no silent sign-in: there, someone signed in to another app presses Sign in once, with no password. 521-design writes it.

**Only building without an account is closed** (`no-account`, §5). The app is open then, so the page says so: "Encounter Builder needs an account now", with Sign in, Create account and the download below.

**The menu.** Each app's menu leaves out what you can't see, auth-service's own pages included, and so does the list of apps on the form that makes personal tokens. Until the answer is known, it shows only what is certainly open. Links from one app into another go by the same list: no "Run in Let's Roll" or Monster Lab button for an app you can't see.

**The API.** It answers 403 `{"error": "not_open", "app": "<app>"}` to a request made with its *own* page's token or a personal token, when the list lacks the app. Three kinds of request aren't checked:

- **Another service's calls.** Let's Roll reading an encounter, or Encounter Builder releasing treasure, goes on as today. The app a person is *in* decides what they're offered.
- **Another app's page reading Monster Lab.** Encounter Builder may be open while Monster Lab is closed, and a module can hold Lab creatures. They have to keep showing.
- **Requests with no token:** health checks, the API descriptions, Monster Lab's shared creatures and its replay, and the rules data. They already give only what anyone may have.

So closing the rules reference closes its page, not the rules data that every other app reads. Dice, membership and reports aren't apps and have no switch of their own.

**Someone working when their app closes** gets the refusal at their next save. The app says it has been closed for now, and:

- a page that's already open is never replaced by the closed page while it holds unsaved text, whatever request was refused,
- refused saves aren't sent again on their own,
- there's a way to copy the unsaved text out. A reload does lose it, so the notice says so.

**Case by case**

| Case | What happens |
|---|---|
| A shared module, party or creature link, opened by someone without access | The "isn't open yet" page. The invite is kept in the tab, so it works after they sign in with an account that has access. Being invited doesn't let them in (question 2). Whoever makes the invite is told so at that moment: "<app> isn't open to everyone yet. Someone new can't open this until we've added them." |
| Access already given (a module's members, a party's players) | Kept, and back when they can see the app |
| Work kept in the browser without signing in (Encounter Builder's quick builder, Monster Lab) | Not touched, but out of reach until the app opens or they sign in to an account with access. So the page says it's still saved in this browser, and has **"Download your work"**: everything the app keeps there, as one file. Neither app has a download today, and neither can load the file back yet, so it's a safety copy. Monster Lab also offers to copy the work into an account once they have access; Encounter Builder doesn't |
| Someone invited to a Let's Roll game | Nothing changes: Let's Roll is always open (question 1). Their account is new, so they see only what's open to everyone |
| A game's public viewer page | Nothing changes, and no feature switch affects it |
| A script with a personal token | The same 403, for that app |

## 4. The admin app

**Pages on auth-service, at `auth.<env>/admin`,** drawn by the Go service like `/account`. It's in the app menu as "Admin", for admins only.

- **Why not a site of its own:** it would need an API that can change who sees what and start acting as anyone, with an admin's token sitting in a browser page. On the auth host, the session cookie, CSRF check, password question and throttles already exist, and no token is involved.
- **Who:** holders of `admin`, read from the account on every request, not from a token. Signed out, it asks for a sign-in, as `/account` does, so a bookmark works. Anyone signed in who isn't an admin gets a 404. Being an admin doesn't include acting as people or making admin tokens: those keep their own roles, and their sections show only with them. Before production, 521-auth checks that only Devon and Morgan hold `admin` there. Let's Roll's support role brought it along (`bd_521Studios-z5gz`).
- **No token of any kind opens it,** so neither acting as someone nor an admin token can reach it.

| Section | What it does |
|---|---|
| Apps | Each app with its features: everyone, or chosen groups. One line on top says what someone new sees: "Someone new sees: Let's Roll". A change saves as it's made. Opening something to everyone asks once, naming it, and so does closing something that was open to everyone. The last changes are listed below, with who made them |
| People | Type an email address: that account's groups, each app and feature it sees, and which group or setting gives it. Answers "why can't they see it?" |
| Groups | Make, rename, add by email, remove. Members show with their email address and picture (auth-service has no names), a count and a search, since Early access starts with every account. A group can be deleted only when it has no members and no app uses it |
| Act as someone | Moves from `/account` (§6) |
| Admin tokens | Moves from `/account`, unchanged ([admin-tokens.md](admin-tokens.md)) |

**What the pages have to get right:**

- **A feature's row shows what its app allows.** "Everyone" on a feature of an Early access app means everyone who can see the app, and a group that can't see the app gets nothing. The row says so.
- **How long a change takes** is on the page: up to 15 minutes for people already signed in.
- **Two admins at once.** If the other one changed a setting first, the change is refused, and the page shows the setting as it is now and says why. A change that fails to save flips back.

Changing visibility or a group doesn't ask for the password: it can be undone, and it reveals nobody's data. Acting as someone and making an admin token still do.

## 5. Features

**An app declares a feature in two places:** a row in auth-service's file, and a check of `app/feature` where the app draws it and where its API starts it. The row ships first. When a feature has been open to everyone for a while, the check goes, then the row.

**Closing a feature hides it and refuses new uses. What people already made with it keeps working.** A module shared last week stays shared. Otherwise a switch could break someone's game or lose their work.

**Getting out is always allowed,** whatever is closed: stop sharing, take a module back from everyone, cancel an invite, remove a member, leave, decline or cancel a trade, take a creature down from the community, revoke a token.

**In a Let's Roll game, features follow the GM,** whoever is looking. Half a table seeing combat and half not is worse than either.

**First list.** Few on purpose: each is large, newer than its app, or brings strangers together. A switch for everything would be a lot of checks nobody uses.

| App | Feature | Why it's worth a switch |
|---|---|---|
| Let's Roll | `encounters`: monsters, encounters and combat | The biggest part that isn't dice. GMs already turn its two tabs on per game; this decides who is offered that |
| | `pixels`: Pixels dice | Needs hardware, and is about to move to the dice service |
| | `report`: Report a problem | Brings strangers' pictures and text to us |
| Encounter Builder | `share`: sharing a module | Access and invites between people. Not in production yet |
| | `examples`: modules open to everyone | Public content under a licence |
| | `no-account`: building without signing in | We can't tell who these people are, or reach them |
| | `report` | As above |
| Party Treasure | `own-party`: a party with no Let's Roll game | Another way in, with its own invites |
| | `trades`: players trading | Only useful once a table has several people in it |
| | `report` | As above |
| Monster Lab | `community`: sharing creatures, and finding other people's | Needs someone to moderate it |
| | `scratch`: building from nothing | Newer than changing an existing creature |
| | `no-account` | As above |
| | `report` | As above |
| Rules reference | none yet | |
| Account pages | `api-tokens`: making personal tokens | For people who write scripts |

Each lane may propose changes to its rows before it builds them. Character Lab and Let's Roll's new page get rows when they start. `no-account` is for signed-out people, so it's open to everyone or to nobody.

## 6. Acting as someone, in every app

[impersonation.md](impersonation.md) stays the design. Two things change: where it starts, and how many apps have it.

**It starts in the admin app.** You choose the person, the app and the reason, and give your password; you land in that app as them. Today it only works when `/account` was opened from an app, because the ticket has to go back to one. Here the app comes from a list of those that are ready, and the address is the one registered for it, never one that was typed or passed in.

| App | Today | Needed |
|---|---|---|
| Encounter Builder, Party Treasure | The page's part is built. Whether it's switched on in production wasn't checked | Nothing new |
| Monster Lab, rules reference | Nothing | The ticket, the banner and Stop, from the shared package (§7) |
| Let's Roll | Its own "act as", inside a game | Question 3 |

**Standing rule (PM, 2027-01-01): in production, acting-as isn't switched on for any page that rolls or changes dice until `ej33.23` is live.** Today that means only Let's Roll: on 2027-01-01, no other app's page or API called the dice service. An app that starts to falls under the rule then.

## 7. What each lane builds

**One shared package for the pages,** `@521studios/access`, kept in auth-service and pinned by commit as `report-a-problem` is. It holds the list reader with its fallbacks, the "isn't open yet" page, and later the acting-as code that Encounter Builder and Party Treasure each have a copy of. Four copies of a check like this would drift apart. The menus stay where they are and ask the package what to leave out.

| Lane | Step 1: whole apps |
|---|---|
| 521-auth | Settings, groups, the claim, `/apps.json`, `/apps/for`, the Early access command, `/admin` with Apps and Groups, its own menu, the package |
| 521-design | The admin pages and the "isn't open yet" page |
| encounter-builder | The page, menu, 403 and download in Encounter Builder; page and menu in the rules reference |
| party-treasure, monster-lab | The page, menu and 403; the download in Monster Lab |
| lets-roll | Its menu and its links into other apps, from `/apps/for` |
| 521-infra | `/apps.json` cached on the auth distribution. When the home page lists apps again, it lists only what the file says is open |

**The rules reference has no sign-in in production.** Its closed page needs a Sign in button, so a production client has to be registered first (Devon's yes), unless it's open from the first day.

On staging everything is open, and a test closes what it needs to. A local auth-service opens everything.

## 8. Order

**Step 1, whole apps. Enough to go public.**

1. 521-design's two designs, and auth-service's part. Nobody sees a difference yet.
2. The package, then each app in any order. Page and menu ship no later than the API's 403, or people see an error and not the page.
3. Staging: a new account, an old one, signed out, auth-service unreachable, and a Let's Roll game with a new player in it.
4. Production, each on Devon's yes:
   1. auth-service and the cached file, with every setting as Devon chose (question 1).
   2. The Early access command. Check its count against the number of accounts, and that both admins see everything.
   3. At least 15 minutes later, the apps. **This is when strangers stop seeing the closed ones:** all five are reachable by anyone today.
   4. The command once more, for accounts made in between.

**Step 2, features.** The file's rows and the admin page's switches, then each app's checks. An app can go public before its own features have switches, but then it opens whole.

**Step 3, the admin app takes over.** Acting-as and admin tokens move from `/account` to `/admin`, with a link left for a while. It can run beside step 2.

**Step 4, acting-as everywhere.** Monster Lab, then the rules reference. Let's Roll as Devon answers.

## 9. What was ruled out

- **Each API asking auth-service on every request.** One slow service would stop every app.
- **Only the groups in the token,** with each app working out the rest. Every API would need the settings too, and something to do without them.
- **Closing an app at CloudFront.** It can't tell who is signed in, and the files aren't secret.
- **A feature-flag product.** It would be another company holding our accounts' ids, for a list of about 20 names.
- **Percentages and timed openings.** Devon opens things by hand.

## 10. Questions for Devon

1. **Which apps are open to everyone on the first day?** Today a stranger can open all five. *Recommended: Let's Roll only, and with no switch to close it,* because people join its games by invite and a closed Let's Roll would stop games in progress. The other four would close to anyone without an account in Early access, including people who use the rules reference now, and people who work in Encounter Builder or Monster Lab without an account. Those last can download their work but not go on with it, and nothing can load that file back yet. *Or* also keep the rules reference open: it only shows published rules and stores nothing.
2. **Someone with access invites a new person to something in a closed app, such as a party in Party Treasure. Does the invite let them in?** *Recommended: no.* You or Morgan add them to a group, and the link then works. You always know who is testing, but a GM's new player waits for one of you. *Or* yes: an invite opens that app for them. Nobody waits, but anyone with access can then bring in anyone.
3. **Acting as someone in Let's Roll: now, or with the new page?** Let's Roll has its own version, inside a game. *Recommended: keep it until Let's Roll's page moves off Rails,* and link to it from the admin app. The new page then gets the same acting-as as the other apps. *Or* build it into Rails now and throw it away at the move. Either way it stays off in production until the dice service records who was acting.

The privacy policy needs no new words: groups hold an account id and a group's name.
