# Account avatar on the auth service (`4v96`)

Status: **PROPOSED** (521-architect, 2026-12-22). Devon approves; 521-auth builds. Extends [auth-service.md](auth-service.md) and [sso.md](sso.md).

## Why

Devon, 2026-12-22: "I want the icon to move to the auth service so it can be consistent everywhere." The icon is the account avatar, the picture beside the email in each app's brand band. Character portraits (lets-roll's `avatars` table and `characters.avatar_url`) are game content and stay in Let's Roll.

## What exists today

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
- **The object** goes in a private S3 bucket at `avatars/<random id>.png`. The id is 128-bit random, not the `sub`, so a picture URL doesn't reveal who it belongs to and can't be enumerated. A new upload gets a new id, and the old object is deleted.
- **The principal** gains `picture` (the object id). Per auth-service's rule, the write is conditional on the `pw_version` it read, so it can't clobber a racing reset.

### 2. Serving: a public, immutable URL on the auth host

- `https://auth.<env domain>/avatars/<id>.png` is a CloudFront behaviour on the auth distribution with an S3 origin through OAC. It isn't served through the Lambda.
- `Cache-Control: public, max-age=31536000, immutable`. A changed picture has a new id, so caches never need busting.
- No bearer is needed, so a plain `<img>` works. The response sends `Content-Type: image/png`, `X-Content-Type-Options: nosniff` and `Cross-Origin-Resource-Policy: cross-origin`.

### 3. How apps get it: the `picture` claim

- **ID tokens and `/userinfo`** carry `picture`, the absolute URL. Like `email`, it's sent whatever the scope, because every registered client is first-party. PAT tokens still get no userinfo.
- **With no upload,** `picture` is the user's Gravatar: `https://gravatar.com/avatar/<sha256(lowercased, trimmed email)>?d=mp&s=256`.
  - That's what Let's Roll shows today. Gravatar accepts SHA-256 hashes, and that's better than md5.
  - `d=mp` gives the plain silhouette, not Gravatar's logo, when there's no Gravatar either.
  - Every app shows the same picture, which is what makes it consistent everywhere.
- **Freshness.** Apps read `picture` from the ID token they already get. After a change, an app shows the new picture at its next token refresh, within 15 minutes, or at once after a reload that refreshes. No push or webhook is needed.
- **Impersonation.** An exchanged token carries the target's `picture`, so the brand band shows who you're acting as, next to the impersonation banner.

### 4. Setting it on /account

- **A "Picture" row** shows the current image, with an upload control and Remove. Remove clears `picture`, so the Gravatar fallback shows again, and deletes the object.
- **It's a multipart POST** on the account page. It carries the session's CSRF token and passes `sameOriginForm` ([sso.md](sso.md) §3). It doesn't ask for the password again, because it doesn't grant access.
- **CSP:** `img-src 'self' https://gravatar.com`.
- **Throttle:** 10 uploads per principal per hour, using the existing `THROTTLE#` counters.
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

## Decisions for Devon

1. **Default picture: Gravatar or none.** Recommended: Gravatar. It keeps what Let's Roll shows today, and every app shows the same picture. The alternative is a blank silhouette unless the user uploads one. That sends nothing to Gravatar, but everyone's current Let's Roll avatar disappears.

If Devon does nothing, nothing changes: Let's Roll keeps its Gravatar, and the other apps show no picture.
