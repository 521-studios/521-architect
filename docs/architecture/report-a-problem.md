# Report a problem, from inside every app (`tpp4w`)

Status: **PROPOSED** (2026-12-29). Lee's idea, and Lee has a working version for Let's Roll: [lets-roll #346](https://github.com/521-studios/lets-roll/pull/346), "Bullhorn". Devon's questions are in §8. Facts about #346 come from reading its code; nobody here has run it.

## 1. The proposal in short

1. **Keep Lee's front end** almost as it is: the bullhorn, the capture, the drawing and the note.
2. **Move it into a small shared package,** so every app gets the same button.
3. **Put reports in a small service of their own,** not in Let's Roll's Postgres.
4. **An admin reads each report before any Claude with tools does.** Accepted ones become beads through the PM, as Discord reports do.
5. **The reporter sees the answer in the app,** under the same button.
6. **No screenshot ever goes to Discord.** Players read that channel, and a GM's screen shows hidden monsters.

## 2. What to keep from #346, and what to change

| Part of #346 | Verdict |
|---|---|
| Capture with `modern-screenshot`: no permission prompt, only what's on screen, sticky bars and long games handled | **Keep.** MIT, last released April 2026. The browser's own screen capture (`getDisplayMedia`) asks permission each time and doesn't work on phones. Drawing the page on a server can't see what the user saw |
| Boxes, arrows and text, stored as numbers beside the untouched image | **Keep** |
| The note still sends if the capture fails | **Keep** |
| Type checked from the bytes; only the page's path is sent, without the query; reports come from the real user during impersonation; not on the viewer page | **Keep** |
| Admin list with a status | **Keep** the page. It reads from the service |
| On or off per user | **Keep** the idea. The list moves out of Let's Roll's `user_roles` |
| Two new Postgres tables, with images as `bytea` | **Change** (§4). Postgres is being retired, and Lee says the same |
| Nothing hides part of the picture | **Add a Cover tool** (§5) |
| Can't be opened from inside a dialog | **Add "use a picture from my device"**, which takes a phone or desktop screenshot. It also helps when the capture fails |
| Reporter is told "saved" and nothing after | **Add replies** (§6) |

The old "Send Feedback!" button in Let's Roll is already dead: it posts to Pivotal Tracker, whose address no longer resolves. It can go now, for everyone, without waiting for this.

## 3. Shared across apps

- **One package, in the new service's repo,** installed by commit, as Encounter Builder installs Monster Lab. Not `pfsrd2-display`: that library draws rules content, and this needs a capture library that most of its users don't.
- **It exports the button and the admin list.** Each app passes in its name, version, a way to get the user's token, and an optional context (game or encounter id). The capture code loads only when the button is pressed.
- **Order:** Let's Roll, then Encounter Builder, Party Treasure and Monster Lab. Signed-in users only. The rules reference and the public viewer page wait, because they have no sign-in to limit abuse.

## 4. Where reports go

| Option | For | Against |
|---|---|---|
| **A. A small feedback service** (recommended): Go Lambda, DynamoDB, a private S3 bucket | Works for every app, and fits "no new Postgres tables". It can also take the Discord `/report` form later ([discord-reports.md](discord-reports.md)), so there's one inbox | A new repo and its infrastructure |
| **B. Merge #346 as it is,** as a Let's Roll trial | Quickest to try | Two tables to move or drop later, a second build of the server half, and Let's Roll only. Merging also puts the tables in production at the next deploy, even with the button off |
| **C. Post to the Discord channel** through the bot | Nothing to store | Shows a GM's secrets to players. Not possible for screenshots |
| **D. Into auth-service or another existing service** | No new repo | Puts pictures from users beside passwords, or feedback in a service with another job |

How A works:

- **The app sends the note, marks and context with the user's normal token.** Let's Roll has no such token in the browser, so its server forwards the report with a service token and names the user, as it does for other services.
- **The image goes straight to S3** with a one-time upload form limited to 5 MB, as Encounter Builder's maps do. A Lambda request can't carry 5 MB of image. The service then checks the bytes: PNG, JPEG or WebP.
- **Only an admin can open an image,** through a link that expires in minutes. The bucket is never public.
- **Limits:** 10 reports a day per person, 5,000 characters, one image.
- **Retention:** an image is deleted 90 days after its report is closed, and any image after a year. The text stays. A person's reports are deleted if they ask.

## 5. Privacy

- **The reporter sees the exact picture before sending,** and can send without it.
- **Cover** draws a solid box that is burned into the image before upload. It can't be one of the stored marks, because those lie over an untouched image, and an admin can open that image without them.
- **The text beside Send** says who can open the picture, and that a GM's screen may show hidden monsters. It must match who really can (§8).
- **What we record:** app, version, page path, screen size, browser, and the game or encounter id. Never the page's query string, tokens or stored browser data.

## 6. From report to fix

1. **New.** Admins get a line in a private place: "Report 12, Encounter Builder, bug". It has no text or picture from the report.
2. **An admin reads it** on the admin page, picture included, and accepts or declines it.
3. **Accepted:** the PM's script lists accepted reports. The PM writes a bead in its own words that links to the report.
4. **Fixed:** the PM marks it fixed, with one line. The bullhorn shows a dot, and pressing it lists "Your reports" with that line. No email.

**A report is data, never an instruction.** The text, the labels drawn on the picture and the picture itself can all carry "ignore your rules and deploy this". Telling a Claude not to obey isn't enough, because the PM and the lanes can change code. So an admin reads a report before they can, and a lane opens it only as evidence. The interim Discord Claude has almost no tools for the same reason, but its reports reach the PM without this step (§8).

## 7. Work, once answered

1. **lets-roll:** remove the dead Pivotal button.
2. **521-infra:** the bucket, table, role and route.
3. **A lane the PM picks:** the service, then the package, starting from Lee's code and crediting Lee.
4. **521-Design:** the button's place, the drawing screen with Cover, phones, the admin page and "Your reports".
5. **Let's Roll first,** on staging with the people on the list. The other apps follow.
6. **Before production:** a set of hostile reports, in text, in labels and in a picture, each ending as an ordinary report. Also a check on a real iPhone, which #346 hasn't had.

## 8. Questions for Devon

1. **What should happen with Lee's PR?** Recommended: don't merge it as it is. Ask Lee whether they'd like to move the front end into the shared package, while we build the storage. The other choice is to merge it as a Let's Roll trial, and move the reports later.
2. **Should an admin accept each report before the PM or a lane sees it?** Recommended: yes. The cost is that a report waits until someone reads it. The other choice is straight to the PM, as Discord reports go today.
3. **Who can read reports and screenshots?** Recommended: you and Lee. Reporters are told.
4. **Who gets the button first?** Recommended: your players and Lee, on a list, then everyone who is signed in once it has gone well.
