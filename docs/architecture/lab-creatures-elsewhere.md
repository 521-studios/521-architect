# Monster Lab creatures in other apps (`h1hn.20`)

Status: **PROPOSED** (521-architect, 2026-12-23). Builders: encounter-builder (pfsrd2-display and EB), lets-roll (its side), monster-lab (the read routes). Visual PRs go to 521-design.

Devon (2026-12-23): "the display app should be able to display the stat blocks of creatures you made in monster lab, or community ones. We may want to add a discrete search for that", "just as lets roll should be able to display", "and we should be able to add them to an encounter in encounter builder".

Three apps show Lab creatures: the rules reference (pfsrd2-display's site), Let's Roll and Encounter Builder. They all use one search component, one set of Lab routes and one sign-in rule.

## 1. What they read: the Lab's `/ref`

- **The stat block is `/ref`'s `json`** (monster-lab.md §6). It's pfsrd2-shaped, so pfsrd2-display's stat block renders it unchanged. Lab-ids are already stripped. Nothing re-runs the Lab's steps outside the Lab.
- **New Lab read routes** (monster-lab builds them; same OpenAPI spec):
  - `GET /search?q=&scope=mine|community&level_min=&level_max=` returns summaries: `{id, name, level, traits, size, author_name, updated}`, paged. `mine` needs a token. `community` is held back until Devon decides §4.
  - `GET /creatures/{id}/ref`, already planned. It's readable by the owner, and by anyone once the creature is community-visible (§4).
  - A pending creature returns 503 (monster-lab.md §2). Callers show "being rebuilt, try again", not an error page. A creature with no finished block returns 409 with a reason, and isn't offered in search.
- **Read only.** No other app writes to the Lab. "Edit in Monster Lab" is a link to the Lab app (`lab:{id}`), not an API call.

## 2. One separate search

- **pfsrd2-display gets a `LabCreatureSearch` component** beside `CreatureSearch`, with two tabs, *My creatures* and *Community*. It isn't mixed into the published-rules search. Community stays hidden until §4 is decided. encounter-builder builds it because it owns pfsrd2-display, and all three apps use the same component.
- Each app shows it as its own entry, separate from the published monster search:
  - **Rules reference:** a *Monster Lab* search page. Picking a result opens the stat block.
  - **Let's Roll:** a *Monster Lab* tab in MonsterSearch. A pick adds the creature to the encounter.
  - **Encounter Builder:** a *Monster Lab* tab in the creature picker. A pick adds a monster row.
- **Signed out**, *My creatures* shows "Sign in to see your Monster Lab creatures", and nothing else changes.

## 3. Signing in, and which token the Lab accepts

- **The rules reference stays public.** It gets an optional *Sign in* (the account menu from TEAM.md's common patterns) and its own public PKCE client in auth-service. Per sso.md, a visitor is never sent to the auth host just to check whether they're signed in. With an SSO session, clicking *Sign in* returns without a form.
- **The Lab API accepts the other apps' SPA tokens on its read routes.** On `GET /search` and `GET /creatures/{id}/ref` only, its audience allowlist adds the SPA client ids of the rules reference, Let's Roll and EB. The owner check still uses `sub`, and writes still need the Lab's own client or `ml.write`. This follows public-api.md's decision 3 (SPA tokens aren't scope-checked) without adding a token exchange. A third-party client uses a PAT with `ml.read`, as before.
- **Let's Roll** can call the Lab only with a token from auth-service. Until Let's Roll signs in through auth-service (the M4 cut-over), its tab stays off in that environment.

## 4. Adding one to an encounter

- **The placed creature is a copy of `/ref` at the time it was picked**, as with every ContentRef. An altered creature is a derived ref (base + Mods + `json`), and a scratch-built one is fully custom `{json}` with a `lab:{id}` link.
- **Encounter Builder** stores it as the monster row's ref and budgets with the block's level (monster-lab.md §3). This is h1hn.7's hand-off, started from EB's side.
- **Let's Roll** stores it in `content_ref` on the encounter monster. Name and max HP come from `json`, because the Mods aren't all templates. That's the giow rule, and the same path EB's push uses (monster-lab.md §6, h1hn.7's lets-roll part).
- **Later Lab edits don't reach a placed copy.** An app may offer "update from Monster Lab" on a row with a `lab` link: it fetches `/ref` again and replaces the copy. The GM chooses; nothing updates silently.

## 5. Community visibility: Devon's decisions (h1hn.8, h1hn.9)

Until these are decided, only *My creatures* ships, and the `public` flag stays unexposed (monster-lab.md §5).

1. **Licensing (h1hn.8): which creatures may be shared?**
   - **(a) Any creature, carrying its base's licence and credits in `json`.** Recommended: the rules reference already publishes that base content under the same licence.
   - (b) Only creatures built from scratch.
   - (c) None yet: Lab creatures stay private in the alpha.
2. **Who sees a shared creature (h1hn.9)?**
   - **(a) Listed in the Community search, readable by anyone, signed in or not.** Recommended.
   - (b) Listed, but only signed-in users can see it.
   - (c) Not listed: shared by link only.
3. **Reporting and removal (h1hn.9)?**
   - **(a) A Report button. Devon (admin) can hide a creature, and its author can withdraw it at any time.** Recommended.
   - (b) No reporting in the alpha. Authors withdraw, and Devon removes by hand.
4. **When the author edits or withdraws a shared creature, what happens to copies already placed in encounters (h1hn.9)?**
   - **(a) Copies stay as placed.** Edits show up only through "update from Monster Lab", and a withdrawn creature leaves existing copies alone. Recommended, because it's the ContentRef snapshot rule.
   - (b) Withdrawing also removes the creature from encounters that use it.

## Beads

- monster-lab: `GET /search`, and `/ref` readable by other apps' SPA clients.
- auth-service: a public PKCE client for the rules reference.
- encounter-builder: pfsrd2-display's `LabCreatureSearch`, the rules reference's sign-in and Monster Lab page, and EB's picker tab.
- lets-roll: a MonsterSearch tab and storing `content_ref` from `/ref`, after its auth-service cut-over.
