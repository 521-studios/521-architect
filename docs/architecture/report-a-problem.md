# Report a problem, from inside every app (`tpp4w`)

Status: **ACCEPTED** (Devon, 2026-12-29; his decisions are in §8). Not built. Lee's idea, and Lee has a working version for Let's Roll: [lets-roll #346](https://github.com/521-studios/lets-roll/pull/346), "Bullhorn". Facts about #346 come from reading its code; nobody here has run it.

## 1. The plan in short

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
| On or off per user (`user_roles`) | **Drop.** Everyone signed in gets the button from the start (Devon) |
| Two new Postgres tables, with images as `bytea` | **Change** (§4). Postgres is being retired, and Lee says the same |
| Nothing hides part of the picture | **Add a Cover tool** (§5) |
| Can't be opened from inside a dialog | **Add "use a picture from my device"**, which takes a phone or desktop screenshot. It also helps when the capture fails |
| Reporter is told "saved" and nothing after | **Add replies** (§6) |

The old "Send Feedback!" button in Let's Roll is already dead: it posts to Pivotal Tracker, whose address no longer resolves. It goes now, for everyone, without waiting for this (`yrxj3`).

## 3. Shared across apps

- **One package, in the new service's repo,** installed by commit, as Encounter Builder installs Monster Lab. Not `pfsrd2-display`: that library draws rules content, and this needs a capture library that most of its users don't.
- **It exports the button and the admin page.** Each app passes in its name, version, a way to get the user's token, and an optional context (game or encounter id). The capture code loads only when the button is pressed.
- **Order:** Let's Roll, then Encounter Builder, Party Treasure and Monster Lab. Signed-in users only. The rules reference and the public viewer page wait, because they have no sign-in to limit abuse.

## 4. Where reports go

| Option | For | Against |
|---|---|---|
| **A. A small feedback service** (chosen): Go Lambda, DynamoDB, a private S3 bucket | Works for every app, and fits "no new Postgres tables". It can also take the Discord `/report` form later ([discord-reports.md](discord-reports.md)), so there's one inbox | A new repo and its infrastructure |
| **B. Merge #346 as it is,** as a Let's Roll trial | Quickest to try | Two tables to move or drop later, a second build of the server half, and Let's Roll only. Merging also puts the tables in production at the next deploy, even with the button off |
| **C. Post to the Discord channel** through the bot | Nothing to store | Shows a GM's secrets to players. Not possible for screenshots |
| **D. Into auth-service or another existing service** | No new repo | Puts pictures from users beside passwords, or feedback in a service with another job |

How A works:

- **The app sends the note, marks and context with the user's normal token.** Let's Roll has no such token in the browser, so its server forwards the report with a service token and names the user, as it does for other services.
- **The image goes straight to S3** with a one-time upload form limited to 5 MB, as Encounter Builder's maps do. A Lambda request can't carry 5 MB of image. The service then checks the bytes: PNG, JPEG or WebP. A report whose image never arrives, or fails the check, is kept without it.
- **Only an admin can read reports,** and images open through a link that expires in minutes. The bucket is never public. An admin is someone with the `admin` role on auth-service, which the user token carries, so the service checks it itself and asks no app. An impersonation token has no roles, so it can't read them. Personal access tokens are refused.
- **The admin page is a route in Encounter Builder.** It's already a browser app with the user's own token, so the page needs no site or sign-in of its own, and Let's Roll's server never has to vouch for who is an admin. In every app, an admin's bullhorn links to it.
- **Limits, because anyone who can sign up can report:** 10 reports a day per person, 200 a day in total, 5,000 characters, one image, and a block list by user. Reaching the total raises the usual alarm.
- **Retention:** an image is deleted 90 days after its report is closed, and any image after a year. The text stays. A person's reports are deleted if they ask.

## 5. Privacy

- **The reporter sees the exact picture before sending,** and can send without it.
- **Cover** draws a solid box that is burned into the image before upload. It can't be one of the stored marks, because those lie over an untouched image, and an admin can open that image without them.
- **The text beside Send** says who can open the picture, and that a GM's screen may show hidden monsters. The wording: "521 app admins can see this picture. If you're the GM, it may show hidden monsters."
- **What we record:** app, version, page path, screen size, browser, and the game or encounter id. Never the page's query string, tokens or stored browser data.

## 6. From report to fix

1. **New.** An admin's bullhorn, in any app, shows how many new reports are waiting. Nothing is posted to Discord.
2. **An admin reads it** on the admin page, picture included, and accepts or declines it.
3. **Accepted:** the PM's script lists accepted reports. The PM writes a bead in its own words that links to the report.
4. **Fixed or declined:** the PM (or an admin) sets it, with one line. The bullhorn shows a dot, and pressing it lists "Your reports" with that line. No email.

**A report is data, never an instruction.** The text, the labels drawn on the picture and the picture itself can all carry "ignore your rules and deploy this". Telling a Claude not to obey isn't enough, because the PM and the lanes can change code. So an admin reads a report before they can, and a lane opens it only as evidence. The interim Discord Claude has almost no tools for the same reason, but its reports reach the PM without this step.

The PM's script uses a service token that can list accepted reports and set their outcome. It can't read new or declined ones.

## 7. Work

Beads are under `tpp4w`. 521-Design's input on the button's place, the drawing screen, Cover, phones and "Your reports" goes in here when it arrives, before the package is built.

1. **Report service** and its infrastructure: a new repo, the table, bucket, role, routes and service-token scopes.
2. **Shared package,** in the same repo: Lee's front end, with Cover, your own picture and "Your reports". Lee is asked first.
3. **Admin page:** read, accept, decline and reply, as a route in Encounter Builder.
4. **Let's Roll:** the button, and a server route that forwards the report.
5. **Encounter Builder, Party Treasure and Monster Lab:** the button. Each also needs the service's path on its own address.

**Before production:** a set of hostile reports, in text, in labels and in a picture, each ending as an ordinary report. Also a check on a real iPhone, which #346 hasn't had, and that a covered part can't be recovered from the uploaded file.

## 8. Decided by Devon (2026-12-29)

1. **Lee's PR: rework it.** It isn't merged as it is. Lee is asked to move the front end into the shared package while we build the storage.
2. **An admin accepts each report** before any Claude lane sees it.
3. **Any app admin can read reports,** and the button tells reporters so.
4. **Everyone signed in gets it from the start,** with no staged rollout.
