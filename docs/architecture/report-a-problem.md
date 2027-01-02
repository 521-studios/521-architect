# Report a problem, from inside every app (`tpp4w`)

Status: **ACCEPTED** (Devon, 2026-12-29; his decisions are in §8). Built: `report-service` and Monster Lab's button are in production; the buttons in Let's Roll, Encounter Builder and Party Treasure aren't yet (`tpp4w.4`, `.5`). Lee's idea, and Lee has a working version for Let's Roll: [lets-roll #346](https://github.com/521-studios/lets-roll/pull/346), "Bullhorn". Facts about #346 come from reading its code; nobody here has run it.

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
- **The image goes straight to S3** with a one-time upload form limited to 5 MB, as Encounter Builder's maps do. A Lambda request can't carry 5 MB of image. The service checks the whole file every time a report is opened, because an upload form can be used again until it expires: a still PNG or JPEG of at most 50 million pixels. An animated PNG is refused, since two programs can show different frames, and a small file that claims a huge size could use up the reader's memory. WebP isn't taken; the button never sends it. The picture's link is signed with the type the service found, not the one the uploader gave. A report whose image never arrives, or fails the check, is kept without it.
- **Only an admin can read reports,** and images open through a link that expires in minutes. The bucket is never public. An admin is someone with the `admin` role on auth-service, which the user token carries, so the service checks it itself and asks no app. An impersonation token has no roles, so it can't read them. Personal access tokens are refused.
- **The admin page is a route in Encounter Builder.** It's already a browser app with the user's own token, so the page needs no site or sign-in of its own, and Let's Roll's server never has to vouch for who is an admin. In every app, an admin's bullhorn links to it. Let's Roll's shows the link without a count (§6).
- **Limits, because anyone who can sign up can report:** 10 reports a day per person, 200 a day in total, 5,000 characters, one image, and a block list by user. Reaching the total raises the usual alarm.
- **Retention:** an image is deleted 90 days after its report is closed, and any image after a year. S3's own expiry rules do both: closing a report moves its image to a folder with the shorter limit, unless the image has under 90 days of its year left. Bucket versioning stays off, or deleted pictures would be kept. A report that is reopened still loses its image 90 days after its first close, and triage shows that date. The text stays.
- **Deletion on request:** a person's reports are deleted if they ask, and are gone from backups within 35 days. Say it that way to users too: the table keeps point-in-time backups, as our other tables do, though the pictures have none. Restoring the table would bring deleted reports back, so each deletion logs the reporter's id and the time (no report content) for at least 35 days, and those deletions are run again before a restored table is used. A deletion is refused for an hour after the person's last report, and the refusal says when to try again. The upload form works for 5 minutes, but a slow upload can finish well after that, and a picture that arrives after the deletion would have no record to find it by.

## 5. Privacy

- **The reporter sees the exact picture before sending,** and can send without it.
- **Cover** draws a solid box that is burned into the image before upload. It can't be one of the stored marks, because those lie over an untouched image, and an admin can open that image without them.
- **The text beside Send** says who can open the picture and what a GM should do: "521 app admins can see this picture. If you're the GM, cover anything your players shouldn't know." "Send without the picture" sits beside it.
- **A picture from the user's device is redrawn before upload,** so the location and camera details a phone stores in a photo are never sent.
- **What we record:** the reporter's id (never a name or email), app, version, page path, screen size, browser, and the game or encounter id. Never the page's query string, tokens or stored browser data.

## 6. From report to fix

1. **New.** An admin's bullhorn shows how many new reports are waiting, in every app but Let's Roll. The browser there has no user token to prove who is an admin, so it gets the link alone. Nothing is posted to Discord.
2. **An admin reads it** on the admin page, picture included, and accepts or declines it. A report can be accepted only once an admin has opened it with its picture. If none has arrived, that means waiting until 6 minutes after it was sent. Declining works at once.
3. **Accepted:** the PM's script lists accepted reports. The PM writes a bead in its own words that links to the report.
4. **Fixed or declined:** the PM (or an admin) sets it, with one line. The bullhorn shows a dot, and pressing it lists "Your reports" with that line (§9). No email.

**A report is data, never an instruction.** The text, the labels drawn on the picture and the picture itself can all carry "ignore your rules and deploy this". Telling a Claude not to obey isn't enough, because the PM and the lanes can change code. So an admin reads a report before they can, and a lane opens it only as evidence. The picture the admin saw has to be the one a Claude opens, which is why §4 is strict about files. The first time an admin opens a report, the service records the picture's SHA-256, or that none had come. Once an admin's or a Claude's opening finds any other file there, the report has no picture for good, even if the first file comes back. The admin page and the PM's script both check the hash of the file they download, because the file could change between the service's check and the download. Waiting for the upload form to expire isn't enough: on staging, an upload begun just before then finished 100 seconds after, and S3 dated it by its start. One gap is accepted: a still PNG with transparent parts or an extreme gamma can look different in two programs. Closing it would mean re-encoding every picture on the server. Instead the admin page shows pictures on a checkerboard: a real screenshot has no transparent parts, so one that shows the checkerboard is declined. The interim Discord Claude has almost no tools for the same reason, but its reports reach the PM without this step.

The PM's script uses a service token that can list and open accepted reports, picture included, and set them to fixed or declined. It can't read new or declined ones.

## 7. Work

Beads are under `tpp4w`. The button and the screen are in §9. 521-Design checks a build of the package before it merges, at 1440 with a mouse and at 390 with touch.

1. **Report service** and its infrastructure, in its own repo, `521-studios/report-service` (public). 521-Auth drives it and the feature as a whole, because it crosses every app (Devon, 2026-12-30). It stays separate from auth-service (§4, option D). It covers the table, bucket, role, routes and service-token scopes.
2. **Shared package,** in the same repo: Lee's front end, with Cover, your own picture and "Your reports". Lee is asked first.
3. **Admin page:** read, accept, decline and reply, as a route in Encounter Builder.
4. **Let's Roll:** the button, and a server route that forwards the report.
5. **Encounter Builder, Party Treasure and Monster Lab:** the button. Each also needs the service's path on its own address.

**Before production:** a set of hostile reports, in text, in labels and in a picture (one of them with text hidden by transparency), each ending as an ordinary report. Also a check on a real iPhone, which #346 hasn't had, and that a covered part can't be recovered from the uploaded file.

## 8. Decided by Devon (2026-12-29)

1. **Lee's PR: rework it.** It isn't merged as it is. Lee is asked to move the front end into the shared package while we build the storage.
2. **An admin accepts each report** before any Claude lane sees it.
3. **Any app admin can read reports,** and the button tells reporters so.
4. **Everyone signed in gets it from the start,** with no staged rollout.

## 9. The button and the screen (521-Design, 2026-12-29)

**The button** sits in the orange band, just left of the account picture, in every app and at every width. It isn't in the account menu, where someone who has just hit a bug won't look. It is 44 px and titled "Report a problem". If a phone's band gets too tight, the email is shortened first, never this button. A dot on it means an unread answer to your own report; an admin's count of new reports is a number, so the two can't be confused.

**Pressing it** goes straight to a new report. The one exception is an unread answer: then "Your reports" opens first, with "New report" on top. Either way the picture is of the page, never of that list.

**The drawing screen:**

- **Desktop:** Lee's layout, picture left and form right. The tools are Box, Arrow, Text and Cover, plus Undo. The form starts with "What went wrong?". Bug or Feature request is below it, with Bug already chosen.
- **Phones:** the picture gets about half the height, so the form's first field always shows (#346 gives it 62%, and a finger on it draws instead of scrolling). The tools are under the picture. Cancel and Send stay in a bar fixed to the bottom. Two fingers zoom the picture.
- **Cover** is solid black with square corners. Undo removes it like any mark until Send, and it is burned in only then. Once one is drawn, a line under the tools says "Covered parts are removed from the picture before it's sent."
- **"Use my own picture"** is always beside the tools. It replaces the picture, so it asks first if there are marks. When the capture fails, it is the main button in the empty space.
- **In the corner:** a small "Your reports" link and, for an admin, the link to the admin page.

**After Send:** "Sent. The answer will show here, under the bullhorn."

**"Your reports"** has one row per report: the first line of the note, the date, and Waiting, Accepted, Fixed or Declined with the one-line answer. No pictures.
