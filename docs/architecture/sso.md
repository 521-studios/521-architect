# Single sign-on across 521 apps (`jqg8`)

Status: **ACCEPTED** (Devon, 2026-12-22, #59) with all three recommendations: logout signs out of every app in the browser, the session lasts 30 days absolute, and the account page shares the session with a password step-up. 521-auth builds. Extends [auth-service.md](auth-service.md).

## Why

During the Party Treasure prod smoke test (2026-12-22), Devon was signed in to Let's Roll, and PT asked for his password again. That matches today's design: auth-service keeps no session, so every `/authorize` shows the sign-in form (auth-service CLAUDE.md, "No server-side sessions"), and `prompt=none` is parsed but ignored. This doc adds one session on the auth host. While it's valid, sign-in to any 521 app skips the password.

## Decisions

### 1. One session cookie on the auth host

- **Cookie** `__Host-sso`: host-only on `auth.<env domain>`, `Path=/`, `HttpOnly`, `Secure`, `SameSite=Lax`.
  - The `__Host-` prefix means the browser refuses a `Domain` attribute, and refuses the cookie unless it came from the auth host itself over https. So a sibling subdomain (for example `lets-roll.521studios.com`) can't plant or overwrite it. That closes session fixation from subdomains.
  - `Lax` is enough: `/authorize` is a top-level GET navigation, so the cookie is sent on it, and it isn't sent on cross-site POSTs.
- **Value and item.** The cookie value is `<sid>.<secret>`. `sid` is a ULID, and `secret` is 256-bit random. The item `SSO#<sid>` holds `{sub, pw_version, auth_time, secret_sha256, csrf, ended?, ttl}`. The secret is compared in constant time, as PATs are. Keying the item by `sid` lets refresh and logout reach a session with one GetItem from the `sid` alone.
- **Lifetime:** 30 days absolute from sign-in, with no sliding. That matches the refresh token's 30-day idle TTL, so a user who's active somewhere signs in with a password at most once a month on that browser.
- **It replaces the account page's session.** The account page's own sign-in becomes this sign-in. The `account` cookie and the 30-minute `SESSION#` item are retired, so there's one session to reason about, not two.
  - **The account page keeps its step-up.** Anything that creates a credential or changes who you are asks for the password again, under sign-in's throttle: minting a PAT, starting impersonation, changing the password, changing the email. Revoking a PAT and "sign out everywhere" don't, because they only take access away.
  - The account page keeps its CSRF token, which is now stored on the `SSO#` item.
  - **A password change mints a new session.** The change bumps `pw_version`, which kills the current session, so the change issues a fresh `sid`, secret and cookie. Today it re-issues the account cookie, which is the same idea.
  - The account page goes from a fixed 30 minutes to the 30-day session. On a shared computer, the PAT list, Revoke, End impersonation and Sign out everywhere stay reachable for those 30 days. That's the reason behind decision 1's recommendation.
  - Live `SESSION#` sessions just end at deploy, at most 30 minutes later. No migration is needed.

### 2. How sign-in uses it

auth-service's `/login` GET (where `/authorize` lands) does this:

| Session | `prompt` | Result |
|---|---|---|
| valid | absent or `none` | Complete the auth request with the session's principal, then redirect to the callback. No page. |
| valid | `login` | Show the form. A successful sign-in replaces the session. |
| none or invalid | absent or `login` | Show the form. A successful sign-in creates the session. |
| none or invalid | `none` | Redirect to `redirect_uri` with `error=login_required&state=…`. No page. |

- **A session is valid** when the item exists, isn't `ended`, hasn't passed its ttl, and its `pw_version` equals the principal's current one. One principal read per use. An invalid session's cookie is cleared.
- **The auth request** copies the session's `sub` and `pw_version`, as sign-in does today, so refresh's pw_version check is unchanged. A done auth request still never binds another principal: if the session's `sub` differs from the one the request is already bound to, `/login` shows the form.
- **Tokens:**
  - `auth_time` is already in ID tokens. Only its source changes: it becomes the session's sign-in time, not the time of the redirect.
  - `sid` is new in ID tokens. zitadel doesn't set it, so the store adds it through `op.CanSetUserinfoFromRequest`.
  - `sid` is stored on `AUTHREQ` and `REFRESH`, and carried on rotation like `pw_version`.
- **Fixation:** every successful password sign-in mints a new `sid` and secret and overwrites the cookie. A session id is never accepted from anywhere but the cookie, and never reused.
- **Auth requests are bound to the browser that started them** (found in auth-service #26 review). Without this, an attacker could start an `/authorize` request, get a signed-in victim to open its `/login?authRequestID=` link, which completes silently with the victim's session, and then collect the code from zitadel's `/authorize/callback?id=`, which issues a code for any completed request.
  - `/authorize` sets a `__Host-authreq` cookie: browser-session lifetime, `Lax`. `AUTHREQ` stores its sha256.
  - `/login` and the callback refuse a request this browser didn't start.
  - Set the cookie only when it's absent, and reuse its value for every request. Two apps signing in at once in two tabs then don't overwrite each other's binding.
  - Apps don't change, because `/authorize` is still a top-level navigation.
- **`max_age` is honoured** (OIDC Core requires it). A session older than `max_age` shows the form, and `max_age=0` behaves like `prompt=login`. With `prompt=none`, a session that's too old gets `login_required`.
- **`prompt=none`:** `store.CreateAuthRequest` keeps `prompt` on `AUTHREQ`. With no valid session, `/login` calls `op.AuthRequestError` with `oidc.ErrLoginRequired()`, which redirects to the stored, already-validated `redirect_uri` with the error and `state`. `/login` is our handler, so a GET completes the request the same way the POST does today and redirects to `op.AuthCallbackURL`.

### 3. CSRF and framing

- **Login CSRF matters now.** Today a forged sign-in POST only yields a code for an auth request the victim's app didn't start, and the app's `state` check rejects it. With a session, a forged POST would leave the victim's browser signed in as the attacker in every app.
- **Fix:** our HTML form POSTs check `Origin`: `/login`, `/reset`, `/reset/confirm`, `/signup`, `/signup/confirm`, `/account` and the logout confirm. A POST whose `Origin` isn't the issuer's origin is a 403. A POST with no `Origin` is a 403 too, because every browser we support sends it on a form POST. It's one wrapper on those mux entries (`sameOriginForm`; `requireOrigin` is already the X-Origin-Verify gate).
- **Not on zitadel's endpoints.** `/oauth/token`, `/revoke`, `/oauth/introspect`, `/userinfo` and `end_session` are excluded. The SPAs call token and revoke from their own origin, servers send no `Origin`, and those endpoints don't use the cookie.
- The existing `X-Frame-Options: DENY` and `frame-ancestors 'none'` stay on every page. There's no `check_session_iframe` and no silent iframe auth: browsers block the third-party cookie, and the frame headers forbid it anyway. Silent sign-in is always a top-level redirect.

### 4. Logout

**Recommendation: signing out of any app signs you out of every 521 app in this browser.** The other choice is in Decisions for Devon.

- **Apps.** An app's sign-out clears its own tokens, then redirects to `end_session_endpoint` with `client_id`, `id_token_hint` and `post_logout_redirect_uri`. The URI must be registered: `PostLogoutRedirectURIs` returns nil today, so `register-client` gains `--post-logout`.
- **auth-service on logout:**
  - marks the `SSO#<sid>` item `ended` and sets its ttl to now + 30 days, so the marker outlives every refresh token issued under it;
  - clears the cookie;
  - redirects at once. It doesn't wait on lets-roll: the `sessions/end` call runs with a short timeout, and a failure logs `END_SESSIONS_FAILED`, which raises the existing alarm.
- **Refresh tokens carrying a `sid`** check that their session isn't `ended`. A missing `SSO#<sid>` passes, because that's natural expiry. Only `ended` rejects. That's one more GetItem per refresh, about every 15 minutes per app. So the other SPAs in this browser drop out at their next refresh, within 15 minutes, with no back-channel calls.
  - Refresh tokens from before this change have no `sid` and are unaffected.
  - Session *expiry* doesn't end refresh tokens. Only an explicit logout does. An app the user is active in stays signed in past day 30. It just can't silently sign in a *new* app after that.
- **lets-roll** keeps its own Rails session, so a refresh check can't end it. The existing `/api/v1/sessions/end` (cy73.15) gains an optional `sid`. With `sid`, lets-roll ends only its sessions created from that sid, so it stores the sid from the ID token at callback. Without one, it ends every session for the user, as today. auth-service calls it on logout with the sid, using the same retries and alarm as reset.
- **The confirm page.** Logout skips the confirm when the `id_token_hint` verifies and its `sid` equals the cookie session's `sid`. An expired hint is fine: ID tokens last 15 minutes, so most real sign-outs carry one, and zitadel still checks its signature. With a session cookie but no hint, or a hint from another session, it shows a one-button confirm page, a POST checked by Origin. The protection is the sid match. zitadel accepts any validly signed ID token as the hint, including an attacker's own, but no third party holds a token whose `sid` is this browser's session. It fits through `TerminateSessionFromRequest`, which may return a different redirect.
- **With no session cookie** (it expired, or this browser never had one):
  - **A verified hint:** logout ends the hint's `sid`, with no confirm. Without this, the other apps' refresh tokens under that session would keep working after the cookie expired. Only the user holds their own ID token.
  - **No hint:** logout redirects straight to the target. There's nothing to end.
- **If the end can't be stored,** the page says sign-out didn't finish. It doesn't clear the cookie and redirect as if it had.
- **With no registered `post_logout_redirect_uri`,** zitadel uses `DefaultLogoutRedirectURI`. Set it to a signed-out page on the issuer.
- **Sign out everywhere** (the account page) is unchanged: it bumps `pw_version`, which now also invalidates every `SSO#` session for that user on its next use.

### 5. Let's Roll's hosts

Let's Roll answers on several hosts. lets-roll.org is a working address, and each host's callback is registered (Devon, `eye9`, 2026-12-12). Each host keeps its own Rails session and its own host-only PKCE cookie. The SSO cookie lives on the auth host, not on any app host, so it's the same for all of them: the first visit to a second Let's Roll host signs in with one redirect and no password. Nothing about the hosts changes. Never give the SSO cookie a `Domain`. The `__Host-` prefix enforces that, and lets-roll.org isn't under 521studios.com anyway.

### 6. Apps stay usable on their own

Per Devon's standalone rule, an app never bounces an anonymous visitor through the auth host just to check whether they're signed in. Sign-in starts when the user clicks Sign in, and with a session that click returns them signed in without a form. An app may run a `prompt=none` check on first load if it wants. If it does, it caches `login_required` for the tab (sessionStorage) so it never loops.

### 7. Impersonation

It's unaffected. The SSO session is the impersonator's own, and impersonation still runs on its ticket and token exchange, with no SSO session for the target.

## What changes where

| Repo | Change |
|---|---|
| auth-service | `SSO#<sid>` item and the `__Host-sso` cookie (`<sid>.<secret>`). Session check in `/login` GET, honouring `prompt`. `sid` and `auth_time` in ID tokens, and `sid` on refresh tokens. The refresh check rejects an ended sid. `sameOriginForm` on the HTML form paths. `TerminateSessionFromRequest` with the sid-matched confirm, a signed-out page, and the sessions/end call. `--post-logout` in register-client. The account page moves to the SSO session, and the `account` cookie and `SESSION#` are retired. CLAUDE.md "No server-side sessions" is rewritten. |
| lets-roll | Store `sid` at callback. `sessions/end` accepts an optional `sid`. Sign-out redirects to end_session. |
| encounter-builder-web, party-treasure-web | Sign-out redirects to end_session. Register `post_logout_redirect_uri`. |

Order: auth-service first, since it's backward compatible because apps that don't send `prompt` see no change. Then each app's sign-out, in any order. Until an app ships its sign-out change, signing out of that app is local only.

## Decisions for Devon

1. **Logout scope.** Recommended: signing out of any app signs you out of all 521 apps in this browser. Alternative: sign-out stays per app, and the auth session lives on. That's simpler, but clicking Sign in right after signing out lets you straight back in with no password, which reads as broken on a shared computer.
2. **Session length.** Recommended: 30 days absolute, matching refresh tokens. Shorter means more password prompts. Longer means a forgotten shared-computer session lives longer. "Sign out everywhere" covers both cases.
3. **One session for the account page too.** Recommended: yes, with password step-up on credential changes, as in §1.

If Devon does nothing, nothing changes: every app keeps asking for the password.
