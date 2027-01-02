# Account avatar on the auth service (`4v96`)

Status: **ACCEPTED** (Devon, 2026-12-22: "Approve, build it"; Gravatar default). auth-service's part (upload, and the picture in the sign-in's claim) is live. Showing it in every app's top bar is `bd_521Studios-j52f2`. Extends [auth-service.md](auth-service.md) and [sso.md](sso.md).

## Why

Devon, 2026-12-22: "I want the icon to move to the auth service so it can be consistent everywhere." The icon is the account avatar, the picture beside the email in each app's brand band. Character portraits (lets-roll's `avatars` table and `characters.avatar_url`) are game content and stay in Let's Roll. Devon: "right now we have no shared place for the character icon, so leave it as let's roll owned". They move when a campaign service is pulled out (`6gju`).

## What existed before this (2026-12-22)

- **Let's Roll** shows `current_user.gravatar_url` in its navigation bar (`app/views/shared/_navigation_bar.html.erb`). That's `https://gravatar.com/avatar/<md5(email)>.png`, computed on every render. No image is stored anywhere.
- **Encounter Builder and Party Treasure** show no avatar.

So there's nothing to copy. A user's current avatar is whatever Gravatar has for their email.

## Decisions

### 1. Storage: an upload, re-encoded, in S3

- **The user uploads a file.** There's no "paste a URL" option. A URL would make every app load an arbitrary third-party host, which is a tracking pixel and mixed content waiting to happen, and the image could change or vanish under us.
- **Limits:** at most 2 MB in, and PNG, JPEG or WebP only. The type is checked by magic bytes, not by `Content-Type`.
- **Re-encode on the server.**
  - Decode the image (Go `image/png`, `image/jpeg`, and `golang.org/x/image/webp`, which is BSD-3 and maintained by the Go team).
  - Centre-crop it to a square and scale it to 256×256.
  - Encode it as PNG.
  - Re-encoding strips EXIF (GPS included), and it means a polyglot or malformed file is never served as uploaded.
  - Refuse images over 4096×4096 px *before* decoding, using `image.DecodeConfig`. This guards against decompression bombs.
- **The object** goes in a private S3 bucket at `avatars/<random id>.png`. The id is 128-bit random, not the `sub`, so a picture URL doesn't reveal who it belongs to and can't be enumerated. A new upload gets a new id. The steps run in this order: put the new object; write the principal (if that fails, delete the new object); then delete the old object. A crash between steps leaves an orphan object. That's accepted: its id is unguessable and nothing references it, so there's no sweep.
- **The principal** gains `picture` (the object id). Per auth-service's rule, the write is conditional on the `pw_version` it read, so it can't clobber a racing reset. That's `Backend.Set` matching `pw_version`, the same pattern as `bump`. A racing reset wins, and the upload fails with "try again". Remove works the same way.

### 2. Serving: a public, immutable URL on the auth host

- `https://auth.<env domain>/avatars/<id>.png` is a CloudFront behaviour on the auth distribution with an S3 origin through OAC. It isn't served through the Lambda.
- `Cache-Control: public, max-age=31536000, immutable`. A changed picture has a new id, so a cache never shows an old picture for a new one. But a removed picture would still open from CloudFront for that year, so **CloudFront keeps one for an hour at most** (`oh8o9.3.13`, live since 2026-12-31). The header for browsers stays.
- No bearer is needed, so a plain `<img>` works. The response sends `Content-Type: image/png`, `X-Content-Type-Options: nosniff` and `Cross-Origin-Resource-Policy: cross-origin`.

### 3. How apps get it: the `picture` claim

- **ID tokens and `/userinfo`** carry `picture`, the absolute URL. It's the standard `UserInfoProfile.Picture`, set in `SetUserinfoFromScopes` and `SetUserinfoFromToken`, so no new hook is needed. Like `email`, it's sent whatever the scope, because every registered client is first-party. PAT tokens still get no userinfo.
- **With no upload,** `picture` is the user's Gravatar: `https://gravatar.com/avatar/<sha256(lowercased, trimmed email)>?d=mp&s=256`.
  - That's what Let's Roll shows today. Gravatar accepts SHA-256 hashes, and that's better than md5.
  - `d=mp` gives the plain silhouette, not Gravatar's logo, when there's no Gravatar either.
  - Every app shows the same picture, which is what makes it consistent everywhere.
- **Freshness.** Apps read `picture` from the ID token they already get. After a change, an app shows the new picture at its next token refresh, within 15 minutes, or at once after a reload that refreshes. No push or webhook is needed.
- **Impersonation.** The token exchange issues only an access token, with no ID token and no profile claims, so the target's picture doesn't arrive in a token. The SPA calls `/userinfo` with the exchanged token. That already answers as the target, so it returns the target's email and now their `picture`, and the brand band shows who you're acting as beside the impersonation banner. The exchange itself needs no change.
- **Two different `sid`s.** After SSO, an ID token's `sid` is the SSO session ([sso.md](sso.md)). An impersonation access token's `sid` is the impersonation id. They're different tokens, so nothing collides, but an app that reads both must not treat them as the same thing.

### 4. Setting it on /account

- **A "Picture" row** shows the current image, with an upload control and Remove. Remove clears `picture`, so the Gravatar fallback shows again, and deletes the object.
- **It has its own path, `POST /account/picture`.** Every other page goes through `pages()`, which caps the body at 16 KB and doesn't parse multipart. This path caps the body at 2 MB plus form overhead, calls `ParseMultipartForm`, and takes the session's CSRF token from the multipart form. `sameOriginForm` wraps it, as it does `/account` ([sso.md](sso.md) §3). The transport fits: a Function URL takes up to 6 MB, a 2 MB file arrives base64 at about 2.7 MB, and a 4096² decode is about 64 MB of the Lambda's 512 MB. It doesn't ask for the password again, because it doesn't grant access.
- **CSP:** the account page's CSP is `default-src 'none'` today. This adds `img-src 'self' https://gravatar.com` to it.
- **Throttle:** 3 uploads per principal per 15 minutes, using the existing `THROTTLE#` counters and their fixed 15-minute window.
- **521-design signs off** on the row, because it's visual (TEAM.md rule 10).

### 5. Each app

| App | Change |
|---|---|
| lets-roll | The nav bar shows the `picture` from the session's last ID token: store it at callback, beside `sid`. `gravatar_url` goes. While the auth service is off (`AuthService.enabled?` false), keep `gravatar_url`. |
| encounter-builder-web, party-treasure-web | The brand band shows `picture` from the ID token, beside the email. The image has an empty `alt`, because the email next to it is the accessible name. |

### 6. Alongside SSO (#59)

The two are independent, and either can ship first.
- The upload lives on `/account`. Before SSO, that's behind the account page's own 30-minute session. After SSO, it's behind the shared session (sso.md §1). Both use the same CSRF token and the same `sameOriginForm` check.
- `picture` rides the same ID token as SSO's `sid`, with no new endpoint.
- Build order for 521-auth: SSO first (it's already accepted), then this, so the account page moves to its final session once.

## What changes where

| Repo | Change |
|---|---|
| infra (521-infra) | The private avatars bucket, plus the auth Lambda role's `s3:PutObject` and `s3:DeleteObject` on `avatars/*`. |
| infra-frontend (521-infra) | An `/avatars/*` behaviour on `auth-cf`, with the S3 origin and OAC, the immutable cache policy, and the response headers in §2. |
| auth-service | The upload handler, re-encoding, `picture` on the principal, the claim with its Gravatar fallback, and the /account row. Env gains `AVATAR_BUCKET`. |
| lets-roll, encounter-builder-web, party-treasure-web | §5. |

## Not in scope

- Character portraits (Let's Roll).
- Animated images: the re-encode keeps only the first frame.
- Cropping in the browser. The server's centre crop is enough for an avatar. Add a crop UI if users ask.

## Decided by Devon

1. **Default picture: Gravatar** (Devon, 2026-12-22). A user with no upload shows their Gravatar (§3). That keeps what Let's Roll shows today, and every app shows the same picture.
