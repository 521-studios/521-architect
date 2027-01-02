# Light or dark, one choice for every app (`vdsu5`)

Status: **PROPOSED** (521-architect, 2027-01-02), not built. 521-Auth checked the auth part and agrees (2027-01-02). 521-Design picks both sets of colours.

Devon, 2027-01-02: "follow computer with a switch at the account level to make them all sticky as dark or light".

**In short:** every app follows the device. The account page has one choice, Device, Dark or Light. auth-service keeps it on the account and puts it in a small cookie that all our sites can read, so an app knows it before it draws anything, with no call.

## The choice and the cookie

- **Kept on the account:** `theme` on the principal, `dark` or `light`. Missing means Device.
- **The cookie:** `theme-production` or `theme-staging`, holding only `dark` or `light`. No cookie means Device. It says nothing about who someone is.
  - `Domain` is `521studios.com` or `staging.521studios.com`; `Path=/`, `Secure`, `SameSite=Lax`, one year, and readable by scripts.
  - The name carries the environment because staging's sites also receive production's cookie. Local development uses `theme-local` with no `Domain`, because browsers refuse one for localhost.
- **auth-service sets or clears it** when the choice is saved, and whenever it completes a sign-in, silent ones included. So a new browser has it as soon as someone signs in. **It clears it** at sign-out.
- **Also a claim:** the ID token carries `theme`, next to `picture`: `device`, `dark` or `light`. It's for two cases the cookie can't cover: another browser that's already signed in, and lets-roll.org.

Any of our sites can write a cookie on the shared domain. That's fine here: the worst it can do is change colours. Pages accept only the two words and never print the value.

## How an app uses it

1. **Before anything is drawn:** a few lines at the top of `<head>`, before any stylesheet, read the cookie and set `data-theme="dark"` or `"light"` on `<html>`. Without a cookie they set nothing. It's written into the page itself, because a separate file would have to be waited for.
2. **The colours are CSS only:** `:root { color-scheme: light dark }`, `[data-theme=dark] { color-scheme: dark }`, `[data-theme=light] { color-scheme: light }`, and each colour as `light-dark(…, …)`. With no attribute, the browser follows the device, and changes with it at once. An `@media (prefers-color-scheme)` block alone won't do, because it can't see the choice. Monster Lab has one to change.
3. **The display library** uses `data-pf-theme="light"` on a parent and is dark otherwise. It gets the same `light-dark()` colours. The attribute stays as a way to force light, because the print sheets use it.
4. **When a new ID token arrives** (sign-in or renewal, every 15 minutes or so), the app compares its `theme` claim with the cookie. Only if they differ does it write the cookie (or remove it, for `device`) and apply the choice. Writing it every time would shorten it: Safari keeps a cookie written by a script for 7 days at most. **Never from a token it had already stored:** that one can be older than the choice. While acting as someone else, nothing changes: that token isn't an ID token.
5. **Print and PDF** stay black on white.

**An app stays dark, whatever the choice, until its light colours have 521-Design's PASS.** Until then it leaves out steps 1 and 2.

## Who gets what

| | |
|---|---|
| Signed out | The device's setting: signing out clears the cookie |
| Sign-in ran out, without signing out | The last choice stays in that browser. Harmless |
| Another tab, after a change | Apps read the cookie again when a tab comes to the front (`visibilitychange` and `focus`). No call and no reload |
| Another browser or computer | At the app's next token renewal, usually within 15 minutes of use, or as soon as the account page is opened there |
| The home page | The same lines in its `<head>`, and the same re-read |
| Account, sign-in and admin pages | auth-service writes `data-theme` into the page. Signed in, it takes the choice from the account, which it has loaded anyway, and corrects the cookie if that differs. Signed out, it reads the cookie. Their script rules stay as they are |
| lets-roll.org and www.lets-roll.org | They can't see the cookie. Let's Roll writes its own there, for that host only, from the claim at sign-in, and clears it at sign-out. **A change made later shows there at the next sign-in,** because Let's Roll doesn't renew its token. On lets-roll.521studios.com it works as everywhere else |
| Cookies blocked | The device's setting |

**Accepted:**

- **lets-roll.org:** making a change immediate there would need a call on each page, or moving everyone to one address, and Devon wants those addresses to stay.
- **Safari, after more than a week away:** where an app wrote the cookie, it may be gone. The first page is then drawn in the device's setting, until the next renewal.
- **A renewal that began just before a change** can arrive after it and put the old choice back. The next renewal corrects it.

## Privacy policy

**The policy stays as it is** (Devon, 2027-01-02). It already names "cookies that keep you signed in and keep our sites working". The choice is deleted with the account, and is in the copy of their data a person can ask for. The cookie can't be cleared then, because deleting isn't done in that person's browser. It stays until the next sign-in or sign-out there, or until it expires, and says nothing about anyone.

Gravatar is a separate question, on `j52f2`.

## One shared header

**Yes, for the account picture (`j52f2`), the signed-in state in the Rules Reference (`1lp8v`) and the header's look (`q0bjn`).** Encounter Builder, Party Treasure, Monster Lab and the Rules Reference each have their own near-copy of the same band, which is why they drifted apart.

- **Where:** a `BrandBand` component and its stylesheet in `@521studios/access`. Party Treasure uses that package today and the others get it with [the admin app's work](admin-app.md). It already knows which apps a person may see, which the app menu needs. party-treasure builds the component; 521-Auth reviews it and keeps owning the package.
- **What it draws:** the app's name and menu, the Report a problem button the app hands it, and the account button with picture, email and menu, or "Sign in". The app passes in who is signed in; the band never signs anyone in or sends them anywhere, so the Rules Reference stays open to everyone.
- **The picture** is the ID token's `picture`, with the first letter if it's missing or doesn't load, and it's marked `data-report-hide`.
- **Let's Roll, the home page and auth-service's own pages** aren't built from these parts. They copy the stylesheet's values and keep their own markup.
- **Light and dark doesn't belong in the component,** because it must run before any component does. The package's stylesheet carries the shared colours, and its README the lines for `<head>`.

## Order

**The header comes first, and doesn't wait for light and dark:**

1. 521-Design's spec for the header, with both sets of colours.
2. party-treasure builds the shared header. Monster Lab and the Rules Reference take it, with the picture and who is signed in, **before they open.** Encounter Builder and Party Treasure follow.

**Light and dark is wanted for the opening, but doesn't hold it up:** Monster Lab already follows the device.

1. 521-Auth: `theme` on the account page, the cookie and the claim. Nothing changes on screen yet.
2. Monster Lab and the Rules Reference, then Encounter Builder, Party Treasure, Let's Roll, the account pages and the home page, each when its light colours pass.

**Each app's check:** with the device set to light and the cookie to `dark`, the first thing drawn is dark, and the other way round; with no cookie it follows the device; a cookie with any other word counts as none.
