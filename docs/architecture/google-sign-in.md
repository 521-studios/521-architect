# Sign in with Google (`oh8o9`)

Status: **ACCEPTED** (Devon, 2026-12-30, all three recommendations in §11). Built by 521-auth, and live in staging and production. What's left is on `bd_521Studios-oh8o9`. Extends [auth-service.md](auth-service.md) and [sso.md](sso.md).

Devon (2026-12-30): "once this feature is shipped, I think we should allow people to use google for authentication to the app."

Facts about Google come from its own docs, read on 2026-12-30 and linked in §9. Facts about our code come from reading auth-service and lets-roll on `main`. 521-auth checked the design against the code and zitadel's.

## 1. The plan in short

1. **"Continue with Google" appears on the sign-in and sign-up pages.** The password form stays.
2. **Apps don't change.** Google is one more way to prove who you are to auth-service. The user id, tokens and session are the ones we have today.
3. **If you already have an account, you type its password once.** After that, Google alone signs you in.
4. **If you're new, there's no password to make up.** You press Google, confirm, and you're in. That's for Gmail and Google Workspace addresses. Anyone else signs up by mail with a password, as today (§4).
5. **An API token or an impersonation still needs a 521 password.** Google has no way to make someone prove who they are again (§5).
6. **We ask Google for your email address and nothing else,** and keep none of Google's tokens.

## 2. What we store

- **`GOOGLE#<Google's user id>`** holds our `sub`, the Google email at the time of linking, and the date. Google says to key on its `sub`, which is never reused, and not on the email, which can change.
- **`google_sub` on the principal** names the same link from our side. One Google account per 521 account.
- **A link counts only if both sides agree.** The principal is the authority. A `GOOGLE#` item whose principal doesn't name it signs nobody in. So a write that stops halfway, or races a password reset, can't leave a hidden way in. `/account` uses the same test, both to show a link and to allow a new one. Otherwise an account could show "linked", not sign in with it, and not be able to link again.
  - **To link,** write `GOOGLE#` first. Then set `google_sub` only if `pw_version` is still the one read with the password check. Never read it again before the write: that's what makes a racing reset safe.
  - **A leftover `GOOGLE#` item** (its principal doesn't name it) may be replaced, but only if it still holds the `sub` that was read (`Backend.Set` with `match`; `Put` can't do this). Two accounts racing for one Google account then can't both win.
  - **To create an account,** remove a leftover item first, under the same condition. The create is one transaction that fails if any of its items exists, so a leftover would stop that person signing up.
  - **Unlinking and a reset that removes the link** write the principal first, then delete `GOOGLE#`. If the delete fails, what's left is only a leftover.
- **An account may have no password.** Three places assume one today:
  - `CreatePrincipal` refuses a principal without a hash. It must accept one that has a `google_sub`.
  - `throttledCheck` must compare against `dummyHash` when the account has no hash. Comparing with an empty hash fails at once, and the quick answer would show that the account exists and uses Google.
  - `DeletePrincipal` must delete the `GOOGLE#` item too.
- **The migrate tool is safe as it is:** it sets only the email and the hash. `FinishReset` rewrites the whole principal from the struct, so `google_sub` must be a field on it, and §6 says when a reset removes it.
- **The account's email never follows Google's.** If your Google address changes, the link still works and your 521 email stays the same.

## 3. The trip to Google

The server-side code flow, with PKCE, `state` and `nonce`. zitadel/oidc, which we already use, has the client side of this too (`pkg/client/rp`), so there's no new library and no hand-written token check. We use its parts (`AuthURL`, `CodeExchange` and the ID token check), not its two handlers, which keep their state in cookies. Three traps:

- **Make the client on first use, and don't remember a failure.** Making it fetches Google's discovery document. At cold start, Google being down would stop password sign-in too.
- **Give its HTTP client about 5 seconds.** The default is 30, and our Lambda stops at 15.
- **Pass the nonce check our nonce** (`WithNonce`). Without it, the check expects an empty one, and every real sign-in fails. Set the auth style too: guessing it can send the single-use code twice.

1. **`POST /login/google`** starts it, behind the same `Origin` check as our other forms. It stores `GOOGLEREQ#<sha256(state)>` for 10 minutes: the PKCE verifier, the nonce, the purpose (sign in or link), our auth request if there is one, and the sha256 of the browser's cookie.
2. **The browser goes to Google** with scopes `openid email` and `prompt=select_account`.
3. **`GET /login/google/callback`** takes the item, so it works once. It refuses unless this browser started it. Then it exchanges the code and checks the ID token: signature, issuer, audience, expiry and nonce.

- **The browser binding** uses the `__Host-authreq` cookie. Only `/authorize` sets it today, so `/login/google` must set it when it's missing, as when someone starts from `/account`.
- **Linking from `/account` is also bound to the session.** The password is checked before the trip, and the stored item holds the session's `sid` and `pw_version`. The callback refuses unless the same signed-in session started it. Otherwise someone could get their own Google account linked to yours.
- **The auth request keeps its rule:** a finished one never moves to another person. The callback checks again that it's still live and belongs to this browser. If it has expired, we sign the person in and send them to the app's home (`appHome`), as a mailed link does.
- **`/account` has its own sign-in form,** so it gets the button too, and the trip carries its `client_id` and `return_to`.
- **Errors come back to our page** with the password form still there: Google was cancelled, is down, or took too long.
- **`amr` says `google`** in the tokens for these sessions, where it's a fixed `pwd` today. The session stores which one it was, and refresh tokens carry it when they rotate (`AuthRequest` and `RefreshToken` each have the fixed value). The apps look only for `pat` and `impersonate`, so nothing breaks.
- **With no client id configured, the button is hidden** and the routes are off. That's how it ships before Google is set up, and how to turn it off.

## 4. What happens when Google sends you back

| Google says | We do |
|---|---|
| A Google account that's linked | Sign you in |
| An email Google hasn't verified | Refuse, and offer the password form |
| An email that has a 521 account, not linked | Ask for that account's password once, then link and sign in |
| The same, but that account is linked to another Google account | Say so, and offer the password form. Changing the link is on `/account` |
| A new email that Google runs (below) | Show "Create a 521 account for x@gmail.com?" with **Create account**, and **I already have one**, which takes any 521 email and password and links it |
| A new email Google doesn't run | Send our usual sign-up mail. After that, the first Google sign-in asks for the password once |

- **Google runs an address** if it ends in `@gmail.com`, or if it's verified and the token has `hd` (Google Workspace). Google says it isn't the authority for any other address: someone may have proved it once and lost it since.
- **That sign-up mail must not remember the Google account.** Someone who proved the address to Google years ago, and has lost it since, could start this. If the mail carried the link, the address's owner would click it and give the stranger a way into their new account.
- **Why not link by matching email alone.** Let's Roll never checked that people owned the email they signed up with (Devise's `:confirmable` was never on), and those accounts were migrated. So anyone could have registered your address there and still know the password. If Google then opened that account for you, you'd be sharing it with them.
- **If you don't know the password,** the page offers the usual reset mail. That proves the mailbox is yours and signs out anyone else.
- **The confirm page stops accidental second accounts.** Someone who signed up with one address and has a Google account on another would otherwise land in an empty new account. So would someone whose Gmail address is the same but for the dots, which we keep.
- **What the page reveals is fine.** It says an account exists only to someone Google has just confirmed has that address.
- The password prompt and "I already have one" use sign-in's throttle. The page's state is a stored item, bound to the browser, for 10 minutes. It's kept until the password is right, so a typo doesn't send anyone back to Google.

## 5. Things that need more than a session

Today `/account` asks for the password again before it creates an API token, starts an impersonation or changes the password. **Google can't replace that.** Its docs say "Google does not support Google Account reauth requests". Going to Google and back proves only that this browser is still signed in to Google, which on a shared computer it probably is.

- **Those actions keep asking for the 521 password.** Most people never use them, so most Google users never need one.
- **An account with no password sees "Set a password first".** The button sends the usual reset mail to the account's address.
- **`auth_time`** is when our session began. For `prompt=login` or `max_age`, the page is shown again and Google is still offered. No 521 app uses either today. None should treat it as proof of a fresh password.

## 6. Linking, unlinking and resets

- **Linking** needs the password, on the sign-in page or on `/account`. It doesn't bump `pw_version`: it adds a way in and gives no reason to distrust the sessions and API tokens that exist. We mail the account's address to say it happened.
- **Unlinking** is on `/account` and needs the password too. So nobody can remove their only way in, and no extra rule is needed. It bumps `pw_version`, because people unlink when they no longer trust that Google account. Like a password change, that signs out everywhere and ends API tokens. The page says so before you confirm.
- **A password reset removes the Google link, if the account already had a password.** Otherwise someone who got into your account and linked their own Google account would still be in after your reset. The reset page and the mail say that it was removed. Linking again takes one Google sign-in and the new password.
- **Setting a first password keeps the link.** A link on an account with no password was there when the account was made, because adding or changing one needs a password.
- **"Forgot your password?"** works for an account with none, and sets the first one. The mailbox was proved when the account was made. The page and the mail need their own words here, because no password is being changed.
- **Changing the password on `/account` keeps the link.** Someone who knew the old password could have linked their own Google account, so the "password changed" message names the linked address, with **Unlink** beside it. "Sign out everywhere" does the same.

## 7. Signing out

Signing out ends our session, not Google's. We always send `prompt=select_account`, so the next "Continue with Google" shows Google's list of accounts and never signs the last person straight back in. With our 30-day session, that's about one extra click a month. The signed-out page adds one line for people who used Google: you may still be signed in to Google on this computer.

## 8. What Devon must do

Only Devon can do these, and they can start before the build. Use one Google account for all of it: Google wants the account that proves the domain to be an owner or editor of the project. Mail about the project goes there, so it should be one Devon reads.

**A. Staging project (nothing to wait for).** Staging can run in Google's Testing mode for as long as we like. Its test-user list and 7-day limit don't apply to an app that asks only for `openid` and `email`.

1. In the [Google Cloud console](https://console.cloud.google.com/projectcreate), create a project named `521 Studios sign-in staging`.
2. Open [Google Auth Platform](https://console.developers.google.com/auth/overview) with that project selected and press **Get started**. App name `521 Studios (staging)`, your address as the support email, audience **External**, your address as the contact.
3. **Data Access → Add or remove scopes:** tick `openid` and `.../auth/userinfo.email`, nothing else, then **Update**.
4. **Clients → Create client → Web application.** Name `auth-service staging`. Under **Authorized redirect URIs** add exactly `https://auth.staging.521studios.com/login/google/callback`. Leave JavaScript origins empty.
5. **Google shows the client secret once, on that screen.** Don't paste it into a chat. 521-auth gives you the one command that puts it in Secrets Manager; keep the screen open until it's done. If it's lost, **Add secret** on the client makes a new one.
6. Give 521-auth the client id. It isn't secret.

**B. Prove the domain is ours.**

1. In [Search Console](https://search.google.com/search-console), with the same Google account, press **Add property → Domain** and type `521studios.com`. That covers every name under it, staging included.
2. Copy the TXT value it shows and give it to 521-infra. It isn't secret. The domain already has a TXT record (for mail), so 521-infra **adds the value to that record** and doesn't replace it.
3. When 521-infra says it's live, press **Verify**. It can take up to three days. The record has to stay for good.

**C. Production project.** It needs B, and a home page and privacy policy that are live.

1. Repeat A.1 to A.6 with the project `521 Studios sign-in`, app name `521 Studios`, client `auth-service production`, and `https://auth.521studios.com/login/google/callback`.
2. **Branding:** the home page and privacy policy links, `521studios.com` as an authorized domain, and a square 120 × 120 logo under 1 MB.
3. **Audience → Publish app.** With only these two scopes there's no long app review.
4. **Branding → Verify branding.** It usually takes a few minutes. Then **Publish branding** within 7 days. Until that's done, Google's screen shows our domain instead of our name and logo.

**The home page and the policy.** Google wants a home page on the proved domain that isn't only a sign-in form, and that links to the policy at the same address as in C.2. The policy must say how we use, store and share what Google gives us. `521studios.com` is one plain page that lists the apps, with the policy at `/privacy` (live since 2027-01-01). 521-infra hosts it, and every app's footer or account page can link to it. Devon approves the words.

**Google deletes a client that nobody uses for six months,** with a warning mail 30 days before.

## 9. Left out, and sources

- **Google's security alerts** (Cross-Account Protection) tell us when a Google account is hijacked or disabled. Google recommends it. It needs a public endpoint and a service account, and it doesn't cover Workspace accounts. Without it, a session here can outlive the hijack by up to 30 days, or until "Sign out everywhere". Worth a bead of its own after launch.
- **Other providers** (Discord, Apple). Nothing here is built for them in advance.
- **Name and picture from Google.** We'd have to ask for the `profile` scope, and account pictures already work.
- **In-app browsers.** Google refuses to sign people in inside another app's built-in browser, so a link opened in one may fail there. The password form still works.

| Subject | Google's page |
|---|---|
| The flow, `sub`, claims | [OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect) |
| When Google is the authority for an address | [Verify the ID token](https://developers.google.com/identity/gsi/web/guides/verify-google-id-token) |
| No re-authentication | [Security bundle](https://developers.google.com/identity/siwg/security-bundle) |
| Separate projects, home page, brand | [OAuth policies](https://developers.google.com/identity/protocols/oauth2/policies), [requirements](https://support.google.com/cloud/answer/13464321) |
| Testing mode | [Audience](https://support.google.com/cloud/answer/15549945) |
| Secrets, unused clients | [Manage clients](https://support.google.com/cloud/answer/15549257) |
| Button | [Branding](https://developers.google.com/identity/branding-guidelines) |
| Setup, publishing, domain proof | [Get started](https://support.google.com/cloud/answer/15544987), [Branding](https://support.google.com/cloud/answer/15549049), [Search Console](https://support.google.com/webmasters/answer/9008080) |
| Security alerts | [Cross-Account Protection](https://developers.google.com/identity/protocols/risc) |

## 10. Build order

1. **auth-service, switched off:** storage, the trip to Google, the pages in §4, `/account`, and the reset rule. Tests run against a fake Google, an OIDC server inside the test. 521-design passes the pages; the button follows Google's rules.
2. **Staging,** with the staging client.
3. **Production,** after §8 is done. Prod needs Devon's go-ahead as always.

Tests that matter most: each row of §4; a callback in another browser; a callback used twice; linking under another session; a reset that removes a link and one that keeps it; a half-written link, then a sign-up and a new link over it; two accounts racing for one Google account; Google down at cold start, with password sign-in still working; and the same answer time for a wrong password on a Google-only account as on an unknown email.

## 11. Decisions (Devon, 2026-12-30)

He picked the recommended answer to all three, in the PM's tab.

1. **You already have an account with the same email. What happens the first time you use Google?**
   - **Chosen: type the 521 password once,** then never again.
   - Or link straight away. It's one step less, but an account someone else registered with your address years ago would then be shared with them.
2. **May admins and impersonators sign in with Google?**
   - **Chosen: yes.** Impersonation still asks for the 521 password each time. A Google account can have two-step sign-in, which ours don't.
   - Or passwords only for them, so nobody who gets into the Google account gets admin rights.
3. **May someone have an account with no 521 password at all?**
   - **Chosen: yes,** until they want an API token. This is for Gmail and Google Workspace addresses; anyone else still picks a password when they sign up.
   - Or ask everyone to set one when they sign up. That's simpler to build, but it loses most of the point.
