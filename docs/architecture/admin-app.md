# Admin App, App Visibility and Groups

Status: **ACCEPTED** by Devon, 2027-01-01 (§10). Being built (2027-01-02): the token claim, `/apps.json` and the groups are in production. `/admin`, `/apps/for` and most apps' closed pages are merged and not deployed. Features (step 2) are in review. Epic `bd_521Studios-04mpl` (P1). Owner: 521-architect. 521-auth builds auth-service's part and reviews the security side; 521-design does the admin pages and the "isn't open yet" page; each app takes its own part. **It has to be live before any app goes public.**

Devon, 2027-01-01: "per app I want to be able to select what shows up in the menu, and have a place to manage this. [...] then I want to be able to put users in groups that can see more. Idea is I don't want to test all of these things publically all at once. I want to be able to take the apps out one by one for getting feedback."

## In short

- **auth-service holds the settings and the groups,** and works out one list per person: the apps and features they can see.
- **Signed in, the list travels in the token** every app already checks. Nothing new has to be asked, so there's nothing new that can be down.
- **Signed out, it's one small public file** that says what's open to everyone.
- **A closed app shows "isn't open yet", and its API refuses its own page's requests.** Other apps can still read what they need from it, so a game in progress doesn't break.
- **Closed means "not ready for you", not "secret".** The apps' code is public already. Who owns what is checked as it is today, and no group gives anyone rights over other people's things.
- **The admin app is a set of pages on auth-service, at `/admin`,** for holders of the `admin` role.
- **On the first day, the rules reference and Monster Lab are open.** Let's Roll, Encounter Builder and Party Treasure are closed to anyone who isn't in a group.
- **An invite opens one app.** Whoever accepts one gets into that app and no other, with one exception: a player in a Let's Roll game gets Party Treasure too when its GM uses it for that game (§3.3). The admin page shows who let them in. Nobody is ever shut out of a Let's Roll game they're in.
- **Order:** whole apps first, which is enough to go public. Then features, then moving admin tokens and acting-as into the admin app, then acting-as in the apps that lack it.

## 1. Settings and groups

**They live in auth-service,** because it already knows every account, signs the tokens, and has the sign-in session the admin pages need. Another service would be one more thing every app depends on.

**Groups aren't roles.** A role gives power (`admin`, `impersonator`, `admin_tokens`) and is granted from the command line, in production by Devon only. A group only shows more. They're stored apart, so that nothing done on a web page can make someone an admin.

| Item | Holds |
|---|---|
| `ACCESS` (one item) | For each app and feature: open to everyone or not, and which groups see it. Written only if nobody else changed it meanwhile |
| `GROUP#<id>` | The group's name and a line on what it's for |
| `GROUP#<id>` / `MEMBER#<sub>` | One member, with `sub` as its own field, so that deleting a person finds it. How they came in: added by an admin, the Early access command, or an invite, and then by whom. Someone an admin removed keeps a row that says so (§3.1), and repairing `groups` skips it |
| A count for each inviter and app | How many people they have let in (§3.1) |
| `groups` on the principal | The same membership, read when a token is made. Changed with the member row in one transaction, by adding or removing one value, as roles are |
| `ACCESSLOG` | Who changed what and when, invites included, by account id, for a year. Its fields are `admin` and `target`, never `sub`, or deleting a person would delete the log |

- **Groups and the log have listing keys,** as admin tokens do, because auth-service's Lambda can't scan its table.
- **Password resets change first.** A reset writes the whole account back today (`FinishReset`), so a change to it at the same instant could be lost, and a version that doesn't know `groups` would drop them. 521-auth limits that write to the password fields, on condition, in a release of its own that is **in production before the first group exists**. Member rows are the truth; the Early access command can also repair `groups` from them.
- **The first group is "Early access".** A one-time command puts every account that exists on the day this goes live into it, and prints the count. It takes a cut-off time, so a later run can't let in people who signed up since: old accounts have all-digit ids, and newer ids carry the time they were made. It never brings back someone an admin removed. New accounts are in no group.
- **Each app that can be closed has its own "Invited" group,** made by code. It opens that app and can never be given another.
- Adding someone takes the exact email address of an existing account. Someone new signs up first, then gets added.

**The list of what can be switched is code:** one file in auth-service, with each app, its features and a line on each (§5). Anything missing from the file is closed, and **anything added to it starts closed to everyone but Early access.** So a new feature is never public by accident.

## 2. The answer every app reads

One format everywhere: a list of names, `app` or `app/feature`.

```json
{"apps": ["lets-roll", "encounter-builder", "encounter-builder/share"]}
```

**The app names:** `lets-roll`, `encounter-builder`, `party-treasure`, `monster-lab`, `rules-reference`, and `account` and `admin`, which are special (below).

A feature is in the list only if its app is too. An `admin` holder also gets `admin`, which puts the admin app in their menu and opens nothing by itself. It's in sign-in and refresh tokens and in what `/apps/for` answers, because Let's Roll builds its menu from that. It's never in a personal token, an admin token's trade or `/apps.json`. `account` stands for the account pages: always open, in every list but a personal token's, and there so that `account/api-tokens` has an app.

| Who asks | Where the answer is |
|---|---|
| A page with someone signed in, and its API | The claim `apps` in the access token |
| A page with nobody signed in | `GET <issuer>/apps.json`: what's open to everyone. No cookies, any origin, cached for a minute |
| Let's Roll's server, whose browser holds no token | `GET <issuer>/apps/for?sub=<sub>` with a service token, kept for 5 minutes by Let's Roll and by nothing in between |

One function in auth-service makes all three, so they can't disagree.

- **`/apps.json`** answers any origin with a fixed `*`, and has its own one-minute CloudFront policy.
- **`/apps/for`** needs the scope `apps:read` for the audience `auth-<env>-svc`, held by Let's Roll's server only. An account it doesn't know gets the public list. auth-service has never accepted its own service tokens, so checking them (signature, issuer, audience, expiry, scope, and no user token) is new code.
- **If auth-service can't read the settings, it fails.** No token is made, and the two addresses answer 503. It never answers with an empty list, which would close every app for 15 minutes, or stay in a cache.

- **Which tokens carry it:** sign-in and refresh tokens; personal tokens (PATs), with only their own app's names, its features included (dice isn't an app, so a dice token's list is empty and dice-service doesn't check it); tokens for acting as someone, with *that person's* list, since the point is to see what they see. An admin token's trade always gets the app it asked for and all of its features, so a closed app or feature never stops a repair.
- **Not ID tokens.** Let's Roll keeps its ID token in a cookie that holds 4 KB.
- A page reads the claim only to decide what to draw. The API checks the signature, as today.

**How fast a change takes effect**

| Change | Signed in | Signed out |
|---|---|---|
| Opened, or someone added to a group | On the next page load: before a page says "isn't open yet", it refreshes the token once. In other apps' menus, within 15 minutes | About a minute |
| Closed, or someone removed | Within 15 minutes, when the token runs out | About a minute |
| In Let's Roll | Within 5 minutes | About a minute |
| Let in by an invite | At once: the page refreshes its token after the person accepts | |

Nothing ends a session, and nobody's data is touched. Someone removed from a group finds everything as it was when they're let back in.

**When auth-service can't be reached**

- **Signed in:** the token keeps working until it runs out, as it does today. Visibility adds no new way to be locked out.
- **Signed out:** the page uses the last answer this browser got, if it's under a day old. CloudFront also keeps serving its copy of the file. With neither, it says "Couldn't check whether <app> is open. Try again", never "isn't open yet", and doesn't open.
- **Signed in, but the one refresh before "isn't open to your account yet" fails:** the page says "Couldn't check whether <app> is open. Try again" too. It says an app is closed only when it knows.
- **Let's Roll:** the last answer for that person; failing that, the public file; failing that, "Couldn't check", only for someone who is in no game. Games, their dice and their characters never wait for any of these (§3.2). A feature already on in a game stays on (§5).
- A missing claim counts as an empty list. auth-service therefore ships first, and the apps follow at least 15 minutes later. **Going back is the other way round: the apps first, then auth-service.** An older auth-service under apps that check the list would lock everyone out within 15 minutes.

## 3. What "closed" means

**The page.** Every address of the app shows the same short page, deep links and shared links included: the app's name, "isn't open yet", the app menu and a Sign in button. Signed out, it doesn't suggest that signing up gets you in, because a new account is in no group: "Already have access? Sign in." Signed in without access, it says "isn't open to your account yet", names the account, and offers "Use a different account", which asks for a sign-in even though this browser has one (`prompt=login`). Without that, the silent sign-in would bring the same account straight back. A page finds out who you are first (the silent sign-in the apps have), so someone with access never sees it flash by. The rules reference has no silent sign-in: there, someone signed in to another app presses Sign in once, with no password. Two things come before the closed page: an invite (§3.1), and the ticket for acting as someone (§6). 521-design writes it.

**Only building without an account is closed** (`no-account`, §5). The app is open then, so the page says so: "Encounter Builder needs an account now", with Sign in, Create account and the download below.

**The menu.** Each app's menu leaves out what you can't see, auth-service's own pages included, and so does the list of apps on the form that makes personal tokens. Until the answer is known, it shows only what is certainly open. Links from one app into another go by the same list: no "Run in Let's Roll" or Monster Lab button for an app you can't see.

**The API.** It answers 403 `{"error": "not_open", "app": "<app>"}` to a request made with its *own* page's token or a personal token, when the list lacks the app. Four kinds of request aren't checked:

- **Another service's calls.** Let's Roll reading an encounter, or Encounter Builder releasing treasure, goes on as today. The app a person is *in* decides what they're offered.
- **Another app's page reading Monster Lab.** Encounter Builder may be open while Monster Lab is closed, and a module can hold Lab creatures. They have to keep showing.
- **Looking at an invite and accepting it** (§3.1).
- **Requests with no token:** health checks, the API descriptions, Monster Lab's shared creatures and its replay, and the rules data. They already give only what anyone may have.

So closing the rules reference closes its page, not the rules data that every other app reads. Dice, membership and reports aren't apps and have no switch of their own.

**Someone working when their app closes** gets the refusal at their next save. The app says it has been closed for now, and:

- a page that's already open is never replaced by the closed page while it holds unsaved text, whatever request was refused,
- refused saves aren't sent again on their own,
- there's a way to copy the unsaved text out. A reload does lose it, so the notice says so.

**Case by case**

| Case | What happens |
|---|---|
| A shared module or party link, opened by someone without access | If it's an invite: the join page, and accepting lets them in (§3.1). Any other link: the "isn't open yet" page |
| Access already given (a module's members, a party's players) before the app closed | Kept. Every account from before is in Early access, so they don't notice |
| Work kept in the browser without signing in to Encounter Builder (its quick builder) | Not touched, but out of reach until the app opens or they sign in to an account with access. So the page says it's still saved in this browser, and has **"Download your work"**: everything the app keeps there, as one file. There's no download today, and nothing can load the file back yet, so it's a safety copy |
| The same in Monster Lab | It's open, so nothing changes. It needs the same button before it's ever closed |
| A script with a personal token | The same 403, for that app |

### 3.1 Invites into a closed app

Devon, 2027-01-01: an invite lets a new person in, for that app only.

**What counts as an invite**

| App | Invite | Accepted when |
|---|---|---|
| Let's Roll | To one email address, from a game's GM. Or a character the GM holds for an account | They make or take their character |
| Encounter Builder | A link to one module. Works once, lasts 14 days | They press Accept |
| Party Treasure | A party's link, for a party with no Let's Roll game. **Many people can use it,** and it may have no end date | They pick or make their character |

**How it opens the app.** The app's own server tells auth-service, in one call:

```
POST <issuer>/apps/invited      service token, scope apps:invite, audience auth-<env>-svc
{"sub": "<who accepted>", "invited_by": "<who invited them>"}
```

- **The app is the one the calling server belongs to,** from a list in auth-service's code, never a field in the request. A client that isn't in the list is refused. Encounter Builder's server can only ever open Encounter Builder. Only the three servers above hold the scope, apart from `apps:read`.
- **It only adds,** and only an account that exists, to that app's Invited group. The write requires the account, in case it's being deleted at that moment. It can't remove, list, or touch another group.
- **If the person already has the app, by any route, it answers yes and writes nothing.** So repeating it changes nothing.
- **Who invited them has to have the app, at that moment.** auth-service checks that itself. The app checks the rest: that the invite is real, still good, and being accepted by the person signed in. So a link alone opens nothing.
- **Only from the app's own page.** A personal token never makes the call, so a script can't let anyone in.
- **Never while acting as someone.** An accept with an `act` token makes no call, and neither does Let's Roll while its own "act as" is on, which has no such token.
- **Encounter Builder and Party Treasure call before they use the invite up.** They check the invite, and that what the person picked is still free, then make the call, then accept it. If someone else takes that character in between, the person has the app and picks another; the second call changes nothing. An accept that may not make the call, from a script or while acting as someone, is refused when the person lacks the app, and goes through as today when they have it. If the call fails, the page says "Couldn't let you in just now. Try again", and the invite is still good. They call only when the person's own list lacks the app.
- **Let's Roll calls after,** because a game doesn't wait for it (§3.2). The call runs as a background job once the join is saved, from both places where someone joins (`characters#create` and `#claim`). If it fails, Let's Roll tries again the next time it asks for that person's list, naming the GM of the newest game they joined, and never the person themselves.
- **What the answers mean,** here and for `/apps/for`:
  - **403** is a refusal only when it's JSON with one of the four reasons below, and only on this call. Any other 403 is a call that failed: auth-service also answers 403, in plain text, to a server that didn't come through CloudFront.
  - **401** is anything wrong with the service token: missing, expired, for another audience, without the scope, or from a client that isn't in the list. It's our fault, not the person's. The app gets a new token and tries once more; after that it counts as a call that failed, and is logged as an error.
  - **404** `{"error": "no_such_account"}`: the person accepting has no account any more. The app treats it as a refusal. An inviter who no longer exists is `inviter_has_no_access`.
- **A refusal isn't a failure.** Only a call that got no answer, or a 5xx, is repeated (and a 401 once, above). After a refusal Let's Roll waits a day. The change log gets a line only when someone is let in.
- Then the page refreshes its token once, and they're in.

**Limits**

- **Each person can let 20 others into an app.** auth-service keeps a count, raised in the same transaction as the member's row and only while it's under 20, so that many people pressing at once can't get past it. Removing someone doesn't lower it. After that an accept is refused, and the admin page shows who reached the limit. An admin can still add people by email. This is what holds Party Treasure's link, if one is posted somewhere public.
- **A switch for each app, "Invites let new people in",** on by default. 20 each doesn't limit the total, because those 20 can each invite 20. Turned off, nobody new gets in, and those already in stay.
- **Someone an admin removed stays out,** whatever invites they have, until an admin adds them back ("Let back in"), which clears the mark in every group that opens the app. The call is refused if they've been removed from *any* group that opens the app, Early access included. Otherwise the same link, or Let's Roll's own call, would let them straight in again.
- **That stops the account, not the person:** the same link and a new email address get in. So next to Remove, the page says to withdraw the link in the app too.
- **Every refusal reads the same to the person:** "<app> can't take new people by invite right now." It doesn't tell them they were removed. The app's server gets the reason: `removed`, `invites_off`, `limit`, or `inviter_has_no_access`.
- **Invited people can invite others,** because they have the app. The admin page shows each Invited group's count, and who let each person in. Removing someone doesn't remove the people they invited.
- **Deleting a person** also blanks their id on the rows of the people they invited, because those rows never expire. A person's copy of their own data leaves out who invited them.

**No account yet.** Signing up is auth-service's, and never closed.

- **Encounter Builder and Party Treasure:** the link opens the join page, not the closed page, signed in or not. Signed out, it offers Sign in and Create account. Making an account goes through a mailed link, which may open in another browser and lose the invite, so the page says: "New here? Make your account, then open this link again." Nothing is used up until they accept.
- **Let's Roll:** the invite waits under their email address, so nothing can be lost. They sign up with that address, sign in, and it's there. It matches the address Let's Roll stored at their first sign-in. Let's Roll's closed page says so, signed out or signed in with another address: "Invited to a game? Use the email address the invitation was sent to", with Sign in and Create account.

**What the person who invites sees,** while the app isn't open to everyone: "<app> isn't open to everyone yet. Whoever accepts this can usually get into it too."

**Features.** Invited people get the features that are open to everyone in the app. An invite to something made with a closed feature can still be accepted (§5).

### 3.2 When Let's Roll is closed

**The rule: nobody is ever shut out of a game they're in.** Let's Roll's server knows from its own database who is in a game, so for this it asks nobody, and auth-service being down can't matter.

| Who | What they get |
|---|---|
| In a game, archived ones included: they're its GM, or have a character in it | The list of their games, and everything in those games: dice, characters, combat, portraits, Pixels, live updates. Whatever their groups say |
| Invited, or with a character held for them | The list with the invite on it, and making or taking the character. Then as above |
| Has the app, by a group | Everything, making a new game included |
| In a game, but without the app | No new game: "You can play in any game you're invited to. Making your own isn't open to your account yet." Otherwise nothing is missing |
| Acting as someone with Let's Roll's own tool, or holding its support role | As today. Let's Roll asks about the person really signed in, never the one they act as |
| Signed in, none of these | The "isn't open to your account yet" page |
| Signed out, on the front page | The "isn't open yet" page, where the free dice roller is today. The silent sign-in check stays, so someone signed in to another app goes straight in. That roller is the only dice outside a game: every character belongs to one |
| Signed out, at any other address | Straight to sign-in, as today. A player with a link to their game is never told it isn't open |
| A game's public viewer page | Nothing changes. Its private link is the key, and it needs no account |
| Another app's server | As today, except that making a game for someone (`POST /api/v1/games`) needs them to have Let's Roll. Otherwise Party Treasure would be a way in. Let's Roll asks `/apps/for`, because a personal token lists only its own app. A retry for a game that exists already isn't checked |

- **The check is in four places:** the front page, the list of games, making a game, and `POST /api/v1/games`. The pages of a game already check the person's place in it.
- **A new game when auth-service can't be reached** and there's no earlier answer: "Couldn't check. Try again", and a 503 from the API. `not_open` only when it's known.
- **No page waits for the list.** Let's Roll's server handles few requests at once, and a slow auth-service would hold them. So the menu asks a small address of Let's Roll's own after the page is drawn, and that one calls `/apps/for`. Only someone in no game, or making one, waits, and not for long.
- **Where it's kept:** in memory on the server, for a day, and asked for again after 5 minutes. A deploy empties it, and then the public file answers.
- **A player in a game who lacks the app is let in by the same call,** with the GM as the one who invited them. That covers a call that failed, and someone who joined while the switch was being made. If it's refused, they still have their game.
- **So removing someone from "Invited: Let's Roll" doesn't take them out of a game.** The GM does that. The admin page says so where you press Remove.
- **All three addresses behave the same:** one server answers lets-roll.org, www.lets-roll.org and lets-roll.521studios.com, and the check is in the server. Sign-in's return address, sign-out and the health check are never closed.
- **When live play leaves Rails** ([live-play-service.md](live-play-service.md)), the new page and its service keep this rule.

### 3.3 A player whose GM uses Party Treasure

Someone invited to a Let's Roll game is let into Let's Roll. If their GM already has something in Party Treasure for that game, they'd otherwise be the one player at the table who can't open it.

**Devon, 2027-01-01: yes, they get in.** Being a player in such a game counts as an invite to Party Treasure. When they open that party, Party Treasure's server checks that they're in the game and that Party Treasure already holds something for it, then makes the same call, with the GM as the one who invited them. No new mechanism, the same limits, and it shows on the admin page.

- **Before Party Treasure shows its closed page to someone signed in, it asks its own server whether they're such a player.** That one request isn't refused with `not_open`. It works at any address of Party Treasure, so a link from the GM is enough.
- **What counts as using it:** a party linked to the game, or anything saved for it: a setting, an item, coins, or treasure released from Encounter Builder, even if the GM never opened Party Treasure. Opening the page saves nothing, so a GM who only looked doesn't count, and a player can't make it true: a trade needs something their character already holds.
- **Who the GM is** comes from membership-service, which stores it and doesn't return it today. Its read of one game adds `gm_sub`, for the apps' servers only. Party Treasure takes the person's games from the list, drops the ones they run, keeps those it holds something for, and reads those one at a time. It never sends `gm_sub` to a page. A party's own record of its GM can be out of date.
- **Which games are tried:** the person's games that aren't archived and that they don't run themselves. If the call is refused for one GM, the next game is tried, except when the person was removed or invites are off. In an archived game only, they don't get in this way.
- **The answer is about the person signed in,** from their token, never about an id in the request. Every no is the same plain no, so it tells nothing about other people's games. If something couldn't be read, it says "Couldn't check. Try again".
- **How they find it:** inside such a game, Let's Roll's menu shows Party Treasure, even to a player who doesn't have it yet. Outside the game, the menu goes by their list as usual.
  - **Let's Roll's server asks Party Treasure's:** `GET /api/party/games/<game>/in-use`, with a service token (scope `pt:game-use`, audience `party-treasure-<env>-svc`). The answer is `{"in_use": true}` or `false`, by the test above, and nothing else about the game.
  - The token goes in `X-Service-Token`. A game Party Treasure holds nothing for is `false`; if its table can't be read, a 500, never `false`.
  - **When it's asked:** only for a player in that game who lacks Party Treasure, by the request that fetches the menu after the page is drawn (§3.2). The page sends the game's id, and Let's Roll's server first checks that the person signed in has a character in it. Never for an archived game, which lets nobody in this way, and never while Let's Roll's own "act as" is on.
  - **It can't slow a game down.** At most 1 second to connect and 2 to read, and one such call at a time on the server, fetching the service token included. Anyone asking meanwhile gets the last answer, or no row. An answer is kept for 5 minutes for each game, and a failure for 1 minute, with the last known answer used in between.
  - **The row opens the game's party:** `/?campaign=<game>` on Party Treasure, which keeps that address through sign-in and through letting the person in. Showing the row gives no access: Party Treasure makes its own check, as above.

Nothing else needs this: only the GM opens Encounter Builder, and Monster Lab and the rules reference are open.

## 4. The admin app

**Pages on auth-service, at `auth.<env>/admin`,** drawn by the Go service like `/account`. It's in the app menu as "Admin", for admins only.

- **Why not a site of its own:** it would need an API that can change who sees what and start acting as anyone, with an admin's token sitting in a browser page. On the auth host, the session cookie, CSRF check, password question and throttles already exist, and no token is involved.
- **Who:** holders of `admin`, read from the account on every request, not from a token. Signed out, it asks for a sign-in, so a bookmark works and an admin whose session ran out can get back in. Anyone signed in who isn't an admin gets a 404, whatever the age of their sign-in. Being an admin doesn't include acting as people or making admin tokens: those keep their own roles, and their sections show only with them.
- **A sign-in from the last 12 hours.** Groups shows people's addresses, and a session lasts 30 days, so `/admin` asks for a fresh sign-in when the last one is older.
- **Before the release, Devon confirms who holds `admin` in production.** 521-auth has the list.
- **New support people don't get `admin` any more.** Until now, anyone given Let's Roll's support role was to get `admin` here too, only so that nobody could act as them (`bd_521Studios-z5gz`). With this app, that would hand them everyone's visibility and addresses. If it comes up again, they get a role that only protects ([impersonation.md](impersonation.md)).
- **No token of any kind opens it,** so neither acting as someone nor an admin token can reach it.

| Section | What it does |
|---|---|
| Apps | Each app with its features: everyone, or chosen groups. One line on top says what someone new sees: "Someone new sees: Rules reference, Monster Lab". A change saves as it's made. An app that can be closed has "Invites let new people in" beside it (§3.1). Opening something to everyone asks once, naming it, and so does closing something that was open to everyone. The last changes are listed below, with who made them |
| People | Type an email address: that account's groups, each app and feature it sees, and which group or setting gives it. Answers "why can't they see it?" |
| Groups | Make, rename, add by email, remove. A count, a search by email address, and the members a page at a time, since Early access starts with every account and each address is a read of its own. Members show with their email address and picture (auth-service has no names), and how they came in: "Invited by <address>, 3 January". A group can be deleted only when it has no members and no app uses it, and an Invited group never |
| Act as someone | Moves from `/account` (§6) |
| Admin tokens | Moves from `/account`, unchanged ([admin-tokens.md](admin-tokens.md)) |

**What the pages have to get right:**

521-design's spec and mock-up are in the 521 workspace, `design/page/admin-app/`.

- **A feature's row shows what its app allows.** "Everyone" on a feature of an Early access app means everyone who can see the app, and a group that can't see the app gets nothing. The row says so.
- **How long a change takes** is on the page: up to 15 minutes for people already signed in.
- **An app's groups are kept while it's open to everyone,** so closing it again restores who had it.
- **Email addresses stay out of web addresses and logs:** looking someone up is a POST, and the result's address uses the account id.
- **Two admins at once.** If the other one changed a setting first, the change is refused, and the page shows the setting as it is now and says why. A change that fails to save flips back.

- **Every change is a POST** with the Origin and CSRF checks `/account` has.

Changing visibility or a group doesn't ask for the password: it can be undone. Acting as someone and making an admin token still do.

## 5. Features

**An app declares a feature in two places:** a row in auth-service's file, and a check of `app/feature` where the app draws it and where its API starts it. The row ships first. When a feature has been open to everyone for a while, the check goes, then the row.

**Closing a feature hides it and refuses new uses. What people already made with it keeps working.** A module shared last week stays shared. Otherwise a switch could break someone's game or lose their work.

**The API's refusal** is §3's, with the feature's name: 403 `{"error": "not_open", "app": "monster-lab", "feature": "community"}`. It's for starting something new, and for the same requests as in §3: the app's own page and personal tokens, not other services, other apps' pages or requests with no token.

**Reading what anyone may read isn't refused.** The page hides it. Refusing it to someone signed in would stop nobody, because the same request works without a token.

**Getting out is always allowed,** whichever feature is closed: stop sharing, take a module back from everyone, cancel an invite, remove a member, leave, decline or cancel a trade, take a creature down from the community, revoke a token.

**In a Let's Roll game, features follow the GM,** whoever is looking. Half a table seeing combat and half not is worse than either.

**First list.** Few on purpose: each is large, newer than its app, or brings strangers together. A switch for everything would be a lot of checks nobody uses.

| App | Feature | Why it's worth a switch |
|---|---|---|
| Let's Roll | `encounters`: monsters, encounters and combat | The biggest part that isn't dice. GMs already turn its two tabs on per game; this decides who is offered that |
| | `pixels`: Pixels dice | Needs hardware, and is about to move to the dice service |
| | `report`: Report a problem | Brings strangers' pictures and text to us |
| Encounter Builder | `share`: sharing a module | Access and invites between people |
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
| Account pages (`account`) | `api-tokens`: making personal tokens | For people who write scripts. Closing it stops new tokens only |

**Monster Lab's three, worked out with its lane:**

- **`community` closed:** its service refuses sharing a creature that isn't shared now, including one that was shared before and taken down. Search is hidden by the page only. Still working: reading a shared creature by its link, copying it, reporting it, editing one that's shared, its "Credit as", and taking it down.
- **`scratch` closed:** its service refuses creating a creature with no base, and any other way of ending up with a new one. One that exists can be worked on, an empty one included. Copying someone's shared one, or one from the browser into an account, is allowed: it's already made.
- **`no-account` closed:** only the page can do this, because signed-out work never reaches the service. **Its row isn't in auth-service's file until "Download your work" exists in Monster Lab** (§3), so the admin page can't offer a switch that strands someone's work.

Each lane may propose changes to its rows before it builds them. Character Lab and Let's Roll's new page get rows when they start. `no-account` is for signed-out people, so it's open to everyone or to nobody.

## 6. Acting as someone, in every app

[impersonation.md](impersonation.md) stays the design. Two things change: where it starts, and how many apps have it.

**It starts in the admin app.** You choose the person, the app and the reason, and give your password; you land in that app as them. Today it only works when `/account` was opened from an app, because the ticket has to go back to one. Here the app comes from a list of those that are ready, and the address is the app menu's fixed one, checked against the addresses registered for that app, never one that was typed or passed in. A registration can hold several, so it can't choose by itself. Each app's own switch for acting-as stays.

**A closed app's page takes the ticket before anything else,** and the "isn't open yet" page shows the acting-as banner and Stop. Otherwise someone acting as a person who can't see the app, or who can't see it themselves, would be stuck there.

| App | Today | Needed |
|---|---|---|
| Encounter Builder, Party Treasure | The page's part is built. Off in production, as for every app (2027-01-01) | Switching on in production, which is Devon's. And a test of arriving signed out: by reading, the ticket survives the silent sign-in, but today you always come from the app |
| Monster Lab, rules reference | Nothing | The ticket, the banner and Stop, from the shared package (§7) |
| Let's Roll | Its own "act as", inside a game | Stays until its page moves off Rails, with a link to it from the admin app. The new page gets the same as the others |

**Standing rule (PM, 2027-01-01): in production, acting-as isn't switched on for any page that rolls or changes dice until `ej33.23` is live.** Today that means only Let's Roll: on 2027-01-01, no other app's page or API called the dice service. An app that starts to falls under the rule then.

## 7. What each lane builds

**One shared package for the pages,** `@521studios/access`, in a small public repo of its own (521-studios/access, owned by 521-auth), pinned by commit as `report-a-problem` is. Not in auth-service: that repo is private, and the public apps' builds couldn't fetch it. It holds the list reader with its fallbacks, the "isn't open yet" page with its invite wording, and later the acting-as code that Encounter Builder and Party Treasure each have a copy of. Four copies of a check like this would drift apart. The menus stay where they are and ask the package what to leave out.

| Lane | Step 1: whole apps |
|---|---|
| 521-auth | The password reset change first. Settings, groups, the claim, `/apps.json`, `/apps/for`, `/apps/invited`, the Early access command, `/admin` with Apps and Groups, its own menu, the package |
| 521-design | The admin pages and the "isn't open yet" page |
| encounter-builder | The page, menu, 403, invite call and download in Encounter Builder; the menu in the rules reference |
| 521-membership | `gm_sub` in its read of one game (§3.3) |
| party-treasure | The page, menu, 403 and invite call, for players of a Let's Roll game too, and the answer to Let's Roll's question (§3.3) |
| monster-lab | The page, menu and 403 |
| lets-roll | §3.2, the invite call, its menu (with Party Treasure inside a game that uses it, §3.3) and its links into other apps |
| 521-infra | `/apps.json` cached on the auth distribution. When the home page lists apps again, it lists only what the file says is open |

**The rules reference and Monster Lab are open on the first day, and can still be closed.** The rules reference has no sign-in in production, so before it's ever closed it needs a production client (Devon's yes) and its closed page. Until then its menu shows only what's open to everyone, whoever is looking.

On staging everything is open, and a test closes what it needs to. A local auth-service opens everything.

## 8. Order

**Step 1, whole apps. Enough to go public.**

1. 521-design's two designs, and auth-service's part. Nobody sees a difference yet.
2. The package, then each app in any order. Page and menu ship no later than the API's 403, or people see an error and not the page.
3. Staging: a new account, an old one, signed out, auth-service unreachable, and each kind of invite, taken by someone who had no account. In Let's Roll: a game in progress with auth-service off, and a player who is in no group.
4. Production, each on Devon's yes:
   0. The password reset change, earlier and by itself.
   1. auth-service and the cached file, with every setting as Devon chose (§10).
   2. The Early access command. Check its count against the number of accounts, and that both admins see everything.
   3. At least 15 minutes later, the apps. Each app's invite call ships with its closed page. **This is when strangers stop seeing the closed ones:** all five are reachable by anyone today.
   4. The command once more, with the moment the apps closed as its cut-off, for accounts made in between.

**Step 2, features.** The file's rows and the admin page's switches, then each app's checks. An app can go public before its own features have switches, but then it opens whole. This can be built beside step 1, and ship before an app is announced.

**Step 3, the admin app takes over.** Acting-as and admin tokens move from `/account` to `/admin`, with a link left for a while. It can run beside step 2.

**Step 4, acting-as everywhere.** Monster Lab, then the rules reference once it has a sign-in. Let's Roll with its new page.

## 9. What was ruled out

- **Each API asking auth-service on every request.** One slow service would stop every app.
- **Only the groups in the token,** with each app working out the rest. Every API would need the settings too, and something to do without them.
- **Closing an app at CloudFront.** It can't tell who is signed in, and the files aren't secret.
- **A feature-flag product.** It would be another company holding our accounts' ids, for a list of about 20 names.
- **An invite that works by being in the link,** checked by each page alone. The app's API would still refuse, and nobody could see who came in.
- **Percentages and timed openings.** Devon opens things by hand.

## 10. Devon's decisions

2027-01-01:

1. **Open on the first day:** "Rules Reference and Monster Lab. make lets roll add people to the group that has access if they are invited." So Let's Roll, Encounter Builder and Party Treasure start closed, and Let's Roll has a switch like the rest.
2. **Does an invite let a new person into a closed app?** "Yes, for that app." That app only, not Early access. What follows from it: anyone who can see an app can bring in others, and those can bring in more, up to 20 each (§3.1).
3. **Acting as someone in Let's Roll** comes with its new page, not before.
4. **When a GM uses Party Treasure for a Let's Roll game, a player invited to the game gets into Party Treasure too:** yes (§3.3). So a Let's Roll invite can open a second app, but only when the GM already uses it.

The privacy policy needs no new words: groups hold account ids, a group's name, and who invited whom.
