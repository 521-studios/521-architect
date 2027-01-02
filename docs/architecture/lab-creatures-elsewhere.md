# Monster Lab creatures in other apps (`h1hn.20`)

Status: **BUILT, and live in production** (designed 2026-12-23). Builders: encounter-builder (pfsrd2-display and EB), lets-roll (its side), monster-lab (the read routes). Visual PRs go to 521-design.

Devon (2026-12-23): "the display app should be able to display the stat blocks of creatures you made in monster lab, or community ones. We may want to add a discrete search for that", "just as lets roll should be able to display", "and we should be able to add them to an encounter in encounter builder".

Three apps show Lab creatures: the rules reference (pfsrd2-display's site), Let's Roll and Encounter Builder. They all use one search component, one set of Lab routes and one sign-in rule.

## 1. What they read: the Lab's `/ref`

- **The stat block is `/ref`'s `json`** (monster-lab.md §6). It's pfsrd2-shaped, so pfsrd2-display's stat block renders it unchanged. Lab-ids are already stripped. Nothing re-runs the Lab's steps outside the Lab.
- **New Lab read routes** (monster-lab builds them; same OpenAPI spec):
  - `GET /search?q=&scope=mine|community&level_min=&level_max=` returns `{creatures: [{id, name, base, level, traits, size, updated, author_name?}], total}`, paged with `limit` (default 50, at most 100) and `offset`. `author_name` appears only in `community` results. `mine` needs a token. `community` needs no token (§5).
  - `GET /creatures/{id}/ref`, already planned. It's readable by the owner, and by anyone when the creature is shared (§5).
  - A pending creature returns 503 (monster-lab.md §2). Callers show "being rebuilt, try again", not an error page. A creature with no finished block returns 409 with a reason, and isn't offered in search.
- **Read only.** No other app writes to the Lab. "Edit in Monster Lab" is a link to the Lab app (`lab:{id}`), not an API call.

## 2. One separate search

- **pfsrd2-display gets a `LabCreatureSearch` component** beside `CreatureSearch`, with two tabs, *My creatures* and *Community*. It isn't mixed into the published-rules search. encounter-builder builds it because it owns pfsrd2-display, and all three apps use the same component.
- Each app shows it as its own entry, separate from the published monster search:
  - **Rules reference:** a *Monster Lab* search page. Picking a result opens the stat block.
  - **Let's Roll:** a *Monster Lab* tab in MonsterSearch. A pick adds the creature to the encounter.
  - **Encounter Builder:** a *Monster Lab* tab in the creature picker. A pick adds a monster row.
- **Signed out**, *My creatures* shows "Sign in to see your Monster Lab creatures", and nothing else changes.

- **The author's name is one the author types when sharing** (the "Credit as" field), stored on the creature. auth-service holds no display name, only email, and an email is never shown publicly. The Lab prefills the field from the author's last share.
- **The other apps reach the Lab on their own origin.** infra-frontend adds an `/api/ml/*` behaviour, pointing at the Lab API, to the CloudFront distributions of the rules reference and Encounter Builder. That's the same pattern as `/api/pfsrd2` on every app. No CORS is needed, and the Lab doesn't change.

## 3. Signing in, and which token the Lab accepts

- **The rules reference stays public.** It gets an optional *Sign in* (the account menu from TEAM.md's common patterns) and its own public PKCE client in auth-service. Per sso.md, a visitor is never sent to the auth host just to check whether they're signed in. With an SSO session, clicking *Sign in* returns without a form.
- **The Lab API accepts the other apps' SPA tokens on its read routes.** On `GET /search` and `GET /creatures/{id}/ref` only, its audience allowlist adds the SPA client ids of the rules reference and EB. The owner check still uses `sub`, and writes still need the Lab's own client or `ml.write`. This follows public-api.md's decision 3 (SPA tokens aren't scope-checked) without adding a token exchange. A third-party client uses a PAT with `ml.read`, as before.
- **Let's Roll goes through its own server.** Its browser holds a Rails session, not a bearer token (it signs in as a confidential client and keeps no access token). Two LR routes proxy `/search` and `/ref`. LR's server calls the Lab with its service token (`aud = monster-lab-<env>-svc`, scope `ml:read`) and `on_behalf_of: <sub>`, the dice service's pattern (dice-service.md). The Lab trusts `on_behalf_of` only with that scope, and only on these two read routes, where it stands in for the token's `sub` in the owner check. auth-service grants `ml:read` to LR's service client. LR needs no `/api/ml/*` route.

## 4. Adding one to an encounter

- **The placed creature is a copy of `/ref` at the time it was picked**, as with every ContentRef. An altered creature is a derived ref (base + Mods + `json`), and a scratch-built one is fully custom `{json}` with a `lab:{id}` link.
- **Encounter Builder** stores it as the monster row's ref and budgets with the block's level (monster-lab.md §3). This is h1hn.7's hand-off, started from EB's side.
- **Let's Roll** stores it in `content_ref` on the encounter monster. Name and max HP come from `json`, as for any Lab creature, on the same path EB's push uses (monster-lab.md §6).
- **Later Lab edits don't reach a placed copy.** An app may offer "update from Monster Lab" on a row with a `lab` link: it fetches `/ref` again and replaces the copy. The GM chooses; nothing updates silently.

## 5. Community visibility (Devon, 2026-12-23; h1hn.8, h1hn.9)

1. **Any creature may be shared, including one that mixes ORC and OGL content** (Devon, 2026-12-30; monster-lab.md §5). A mixed one carries both licences' notices and a list of what is under which. An altered creature carries its base's licence and credits in `json`.
2. **A shared creature is listed in the Community search** and readable by anyone, signed in or not. `/search?scope=community` and a shared creature's `/ref` need no token.
3. **There's a Report button.** Devon (admin) can hide a creature, and its author can withdraw it at any time. Neither a hidden nor a withdrawn creature is listed or readable.
4. **Placed copies stay as they are.** An author's edits reach a copy only when the GM picks "update from Monster Lab", and a withdrawal leaves existing copies alone. That's the ContentRef snapshot rule.
5. **Anyone can make their own copy in Monster Lab** (Devon, 2026-12-31; monster-lab.md §5.2). It keeps the author's credit, and so does a creature that another app changes after placing it.

## Beads

- monster-lab: `GET /search`, `/ref` readable by other apps' SPA clients and anonymously when shared, the share switch, licence and credits in `json`, Report, admin hide, and withdraw.
- auth-service: a public PKCE client for the rules reference.
- 521-infra (infra-frontend): an `/api/ml/*` behaviour on the rules reference and EB distributions, staging then prod.
- monster-lab and 521-auth: the `monster-lab-<env>-svc` audience, `ml:read` granted to lets-roll's service client, and `on_behalf_of` on `/search` and `/ref`.
- encounter-builder: pfsrd2-display's `LabCreatureSearch`, the rules reference's sign-in and Monster Lab page, and EB's picker tab.
- lets-roll: two proxy routes, a MonsterSearch tab, and storing `content_ref` from `/ref`.
