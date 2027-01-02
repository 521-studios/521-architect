# The architect lane

For someone with no session and no history here. Until 2027-01-02 a standing session, `521-architect`, did this work. Since then it's done one ticket at a time.

**Checked on 2027-01-02,** this repo at `e269548` plus the change that added this file, against each repo's `main`:

| Repo | Commit | Repo | Commit |
|---|---|---|---|
| auth-service | `df28232a` | pfsrd2-data-api | `b375edd9` |
| encounter-builder-api | `66612002` | pfsrd2-display | `7510209e` |
| encounter-builder-web | `01b302e9` | pfsrd2-automation | `5d2f36fa` |
| party-treasure-api | `01396af6` | 521-engine | `09a99551` |
| party-treasure-web | `afae7acf` | monster-lab | `89c77c68` |
| lets-roll | `66738695` | dice-service | `51e0a7c6` |
| membership-service | `0d14cffa` | report-service | `94a3c15d` |
| play-service | `c6d2d372` | infra, infra-frontend | `df107198`, `acabd227` |

The check covered what each document says is built or not built, plus the overviews. It didn't go through every rule in every document, and nothing was run. "In production" means the commit is in that repo's newest production deploy on that day. **Before you build on a design, read the code it names.**

Ticket ids without a prefix are `bd_521Studios-…`, in a private store. Some facts are only there, because this repo is public.

## What the lane owns

- **Design that touches more than one repo:** data shapes, who owns which data, which service calls which, sign-in between services, the order things are built in.
- **This repo:** the documents, and keeping them true. [ROADMAP.md](../ROADMAP.md) is kept by the PM, `pm-521-studios`.
- **The public API's design** (Devon, 2026-12-16: "hand design responsibilites for the API to Architect") and **the shared model for Labs** ([labs.md](architecture/labs.md)).
- **Names in shared data:** a new kind in a ContentRef, a new key in a gear line's `choices`, a new mark on a template option. They're agreed here first and added to [content-ref.md](architecture/content-ref.md) or [monster-lab.md](architecture/monster-lab.md).

It doesn't own:

- **Code.** There's none here, and each repo's own worker builds and tests.
- **Merges, releases and questions to Devon:** the PM.
- **How things look:** 521-design, which checks every visual change.
- **Sign-in security review:** 521-auth. **AWS:** 521-infra. **The parser and pfsrd2-data:** `pm-masterwork-tools`.

There's nothing to build, test, release or roll back. A change here is a docs-only PR, which needs no review loop: the PM reads it and merges it (Devon, 2026-12-27: "that architect, docs only pr is the kind of thing that you didn't need to ask to merge"). One that carries a decision for Devon waits for the answer.

## How a design comes about

1. **Devon asks for something,** usually through the PM, who files a ticket with Devon's words in it.
2. **Read the code on `main`** of every repo it touches, and search the tickets for an earlier ruling.
3. **Write a short document** in `docs/architecture/`, status PROPOSED: what Devon asked for, in their words, what exists today, the design, the build order, and the questions. Say what was read and what wasn't run.
4. **Each repo that builds it checks it,** 521-auth for anything about access, 521-design for anything seen. They find real mistakes every time, so don't skip this.
5. **Devon gets a few numbered questions,** each with a recommendation and what happens without an answer. Ask only what Devon alone can decide: what people see and may do, money, law, the order of big things. Data shapes are ours. Devon often picks differently from the recommendation.
6. **Write the answers in** with date and words, set the status to ACCEPTED, and file one ticket per repo in build order, each naming the section it builds.
7. **Nothing is built before step 6.** As each part ships, its "not built" line goes.

**Texts Devon accepted word for word can't change without asking again:** the licence notices and the texts an owner ticks, in [module-sharing.md](architecture/module-sharing.md) §11 to §14.

## The designs

Live = in production. "Built by" names the repos.

### Accounts and services

| Document | State | Built by | Open tickets |
|---|---|---|---|
| [auth-service](architecture/auth-service.md) | live; also holds the order for retiring Rails | auth-service, every app | `cy73`, `qxlz` (can close), `lwkro` |
| [sso](architecture/sso.md) | live | auth-service | none |
| [google-sign-in](architecture/google-sign-in.md) | live | auth-service | `oh8o9` |
| [account-avatar](architecture/account-avatar.md) | auth-service's part live; most apps don't show it yet | auth-service, apps | `j52f2` |
| [impersonation](architecture/impersonation.md) | on staging in Encounter Builder and Party Treasure; off in production for every app (no client has the flag). Let's Roll has its own, older one. Rolling for someone waits for dice-service #41 | auth-service, encounter-builder-web, party-treasure-web, dice-service | `ej33.23`, `yt585` |
| [admin-tokens](architecture/admin-tokens.md) | auth-service's part live with every app off | auth-service, then each app | `0l88p` |
| [admin-app](architecture/admin-app.md) | partly live; most apps merged, not released; features in review | auth-service, access, every app | `04mpl` and children |
| [delete-my-data](architecture/delete-my-data.md) | live | every service | `oh8o9.3` (can close) |
| [public-api](architecture/public-api.md) | live for auth-service, Encounter Builder, Party Treasure and the rules API | those, lets-roll | `8l2c.9`, `ej33.10` |
| [membership-service](architecture/membership-service.md) | stage 1 live; portraits and writing not built | membership-service, lets-roll | `lwkro.2`, `lwkro.15`, `6gju.16` |
| [live-play-service](architecture/live-play-service.md) | started, on staging only | play-service, lets-roll, membership-service | `lwkro` and children |
| [dice-service](architecture/dice-service.md) | live; Let's Roll's own rolls use it on staging only | dice-service, lets-roll | `ej33`, `8kz7m` |
| [report-a-problem](architecture/report-a-problem.md) | service and Monster Lab's button live; three buttons wait | report-service, apps | `tpp4w.4`, `.5` |
| [discord-reports](architecture/discord-reports.md) | not started, waits for Devon's answers (its §8) | no repo | `uc9hg` |
| [light-dark](architecture/light-dark.md) | designed, colors chosen; the setting isn't built | access, auth-service, apps | `vdsu5` |

### Encounter Builder and Party Treasure

| Document | State | Built by | Open tickets |
|---|---|---|---|
| [encounter-treasure-cluster](architecture/encounter-treasure-cluster.md) | live; partly replaced by later documents | the four app repos | none |
| [modules-and-parties](architecture/modules-and-parties.md) | live | same, lets-roll | none |
| [encounter-lifecycle-bridge](architecture/encounter-lifecycle-bridge.md) | live | encounter-builder-api, lets-roll | `we5k.2` |
| [module-sharing](architecture/module-sharing.md) §1–10 | live, except comments | encounter-builder-api, -web | `e6o8o` |
| §11, open example modules | live signed in; signed out is being built | same | `r8kxw` |
| §12, adapted from CC BY-SA | accepted, in drafts | same | `x7072` |
| §13, adapted from the OGL | accepted, parked until someone picks an OGL-only adventure | same | `gmt0s` |
| §14, a licence per section | accepted, not started | same | `x7072.1` |
| §15, a PDF of a module | designed, after §14 | encounter-builder-web | `x7072.2` |
| [encounter-builder-v2](design/encounter-builder-v2.md), [usable](goals/encounter-builder-usable.md) | live; history | | `4zx0` |
| [fidelity](goals/encounter-builder-fidelity.md) | the test for published modules; not passed yet | | `gql1`, `gql1.13` |

### Labs, rules and data

| Document | State | Built by | Open tickets |
|---|---|---|---|
| [content-ref](architecture/content-ref.md) | live; marked data, `printed` and runes on handwraps not yet | every app | `4qayb`, `n9qji`, `4b67t`, `fc82.104` |
| [entry-ids](architecture/entry-ids.md) | live to step 6; the last steps are deferred | parser, pfsrd2-automation, pfsrd2-data-api, apps | `quck.7`, `quck.8` |
| [rules-search](architecture/rules-search.md) | live in the Rules Reference and Monster Lab; the other apps haven't moved | pfsrd2-data-api, pfsrd2-display | `rkqgy` |
| [monster-lab](architecture/monster-lab.md) | live; ghosts' stepped resistance needs data, and three families need a design | monster-lab, 521-engine, pfsrd2-data-api | `a2s8d`, `w6dve`, `w6dve.10`, `4vhqj` |
| [monster-lab-in-eb](architecture/monster-lab-in-eb.md) | live | encounter-builder-web, monster-lab | none |
| [lab-creatures-elsewhere](architecture/lab-creatures-elsewhere.md) | live | pfsrd2-display, lets-roll, encounter-builder-web | `h1hn.20` (check if it can close) |
| [monster-lab-abilities](architecture/monster-lab-abilities.md) | partly live; rewording, conditions and the impact scale not scheduled | monster-lab, 521-engine | `h1hn.45`, `.46`, `.47` |
| [labs](architecture/labs.md) | the shared model; Monster Lab follows it, and Character Lab has no app | 521-engine | `fc82`, `fc82.121`, `fc82.122`, `foiui` |
| [companions-snares-archetypes](architecture/companions-snares-archetypes.md) | in 521-engine, except three archetypes; no app | 521-engine | `fc82.66`, `fc82.123`, `fc82.88` |
| [active-effects](architecture/active-effects.md) | mostly in 521-engine; no app | 521-engine | `fc82.102`, `.117`, `.120` |

### Overviews

[system-overview](architecture/system-overview.md), [service-dependencies](architecture/service-dependencies.md), [extraction-roadmap](architecture/extraction-roadmap.md), [aws-infrastructure](infrastructure/aws-infrastructure.md) and [engineering-standards](standards/engineering-standards.md) were corrected on 2027-01-02. [data-pipeline](pipeline/data-pipeline.md) wasn't rechecked. [aws-infrastructure](infrastructure/aws-infrastructure.md) still describes the three base layers and not each newer service's own Terraform.

## Devon's standing decisions

Devon's words are in quotes. The document named has the detail.

**How the apps relate**

- 2026-12-16: "a core fundamental design is that these apps are useful on their own. Let's Roll is a dice roller first and foremost, and all complexity is opt in." ([system-overview](architecture/system-overview.md)). Every link between apps is optional.
- 2026-11-10: Let's Roll owns live combat; Encounter Builder owns preparation and progress. When they disagree, the latest change wins and Encounter Builder is the record.
- 2026-12-16: "let's roll owns an instance of a game that has actual players." Party Treasure and Encounter Builder work with or without one.

**Services**

- 2026-11-13: "server side, unless we have a very good reason, default to go". And 2026-12-31: "honestly I prefer we move to go or rust for anything serverside eventually" (`8g90z`). Our advice, not Devon's words: choose Go, because every service is in Go already and a second language means a second set of tools.
- 2026-12-31: "I don't want infrastructure in js because it's a security dumpster fire." 521-engine inside Go (goja) is allowed.
- 2027-01-01: "the goal is to get lets roll off of postgres, in part by retiring functionality into go services, and then retire the rest into services". So: no new Postgres tables and no new Rails endpoints unless a service can't hold the feature. New data goes to DynamoDB, files to S3.
- 2026-12-16: "we should be moving towards having an api for all of this, and a user should be able to mint api tokens". A new feature ships with its API.
- 2026-12-27, on dice: "pixel rolls should never be included in the dice fairness stats" ([dice-service](architecture/dice-service.md)).
- 2026-12-24: until an app's 1.0, and always on staging, saved data may break without a migration. Say in the PR what changes.

**Rules content**

- 2026-12-27: "a user using this app should be able to go straight from a book and make the thing they want to make". Every printed option is offered and applies as printed. A change that drops or alters one goes to Devon.
- 2026-12-22: where Archives of Nethys and the book differ, the book wins.
- 2026-12-27: "we need to let people break the rules. We need to *note* where they broke the rules". Never block, always mark: red until a GM approves, then blue ([labs](architecture/labs.md) §5).
- 2026-12-30: ORC and OGL content may mix in one creature, and it may be shared, with both notices. The Lab offers the creature's own edition first. Ask again before any paywall, paid tier or ads (`0zatt`, [monster-lab](architecture/monster-lab.md) §5).
- 2026-12-31: a legacy option with no remastered version may be used on a remastered class, marked as legacy.
- 2026-12-17: pfsrd2-data is where every app's rules content comes from. The corpus is only test input.

**Paizo's content: settled, don't ask again**

- 2027-01-01: no app shows a creature's picture from a book. Only art cleared under Paizo's Community Use Policy may be shown (`inm2a`).
- 2027-01-01: a description is published only if Archives of Nethys has it (`inm2a`).
- Our own modules keep Paizo's setting out of what we write and draw ([module-sharing](architecture/module-sharing.md) §12).
- 2027-01-01: pages with legal text hold the licences, notices and credits, and no explanations (`9z7eo`).

**Labs**

- 2026-12-25: every kind of game object gets a Lab on one shared model, and other apps can embed it. You edit on the object's own stat block, as printed.
- 2026-12-27: Character Lab is a character sheet with slots, and every number shows its source ([labs](architecture/labs.md) §3, §5).
- 2026-12-31: snares, animal companions, class archetypes and battle forms come before Character Lab is released.
- 2027-01-01: each app and feature can be shown to some people first ([admin-app](architecture/admin-app.md)). Sign in with Google and this are part of releasing Monster Lab.

**Privacy**

- The public policy is short and names no outside company; keep it that way (`oh8o9.2`). What we hold ourselves to beyond it is in [delete-my-data](architecture/delete-my-data.md) §6: read that before keeping new personal data or longer logs.

## Traps and wrong turns

**About the systems**

- **Merged isn't live.** Encounter Builder, Party Treasure, Monster Lab and the services deploy to staging on merge and to production by hand. Look at the newest production deploy's commit, not at `main` or a ticket.
- **POST and PUT through CloudFront to a Lambda** need an `x-amz-content-sha256` header, or the answer is a 403 before the app runs. The person's token travels in `X-Access-Token`, because CloudFront uses `Authorization` itself.
- **A production apply of infra-frontend publishes everything on its `main`,** not only your change.
- **The privacy policy's text** is in infra-frontend, `terraform/modules/home-cf/pages/privacy.html`. Read it there before you quote it: an old copy was quoted once, wrongly.
- **Don't say an app shows something** because the data has it. Look at the running app.
- **Don't say a service lacks something** without reading it. report-service could already delete a person's reports when a ticket said it couldn't.

**About the rules data**

- **`remastered` doesn't mean ORC.** Rage of Elements is OGL. The book's own licence page decides, so check it before you build on the mark in the data (PFSRD2-Parser-vzq2).
- **`other_licenses` covers some pieces of a record, never all of it.** A missing mark means "not stated".
- **Elite and Weak go on last.** A family added after them misses the change to its DC and damage, so the Lab puts it under them.
- **An answer key from an old printing** can look like a data bug. Check the errata first.
- **A saved rune, template or spell is applied with today's data,** so a saved item can change after a correction (`rjix`).
- **Match by content or id, never by position or name.** Saved template picks are still by position (`z9ek`), and crossed-out Strikes too.
- **Paizo's site and its errata page refuse automated reading.** A person has to open them and copy the text.
- **`game_id` isn't unique between types.** Use `entry_id` ([entry-ids](architecture/entry-ids.md)).

**About working**

- **A relayed commit can be wrong.** Check it, name the exact commit you approve, and read from a copy (`git archive`), not in someone's checkout.
- **After a rebase, compare with `git range-diff`.** GitHub closes a stacked PR when its base branch is deleted, so point it at `main` first.
- **A speed test must touch real parts.** One added effects to things the character didn't have, and measured almost nothing.
- **`bd create --deps "blocks:X"` makes the new ticket block X.** Use `bd dep add <waiting> <needed>`, and `--append-notes`, never `--notes`.
- **In some Claude sessions `grep` skips nested repos.** Use `/usr/bin/grep` across repos, and doubt a zero.
- **"Not built" lines go stale fast.** More than twenty were wrong on 2027-01-02. Correct them in the PR that ships the part.

## Before a docs PR merges

```bash
cd 521-architect
git diff --stat origin/main                       # docs only
/usr/bin/grep -rn -i 'not built\|not live\|not merged\|proposed' docs   # is each one still true?
# every link to a local file exists:
python3 - <<'PY'
import re, pathlib
for f in [*pathlib.Path('docs').rglob('*.md'), pathlib.Path('README.md'), pathlib.Path('CLAUDE.md')]:
    for l in re.findall(r'\]\(([^)#\s]+)', f.read_text()):
        if not l.startswith(('http', 'mailto')) and not (f.parent / l).exists():
            print(f, l)
PY
```

Then read the diff once as a stranger. **This repo is public:** no account numbers, no secrets or where they're kept, no costs, no personal data, no names of people who haven't agreed, and no security fault that isn't fixed. Such a fact goes on a ticket, and the document names the ticket.

A new document also gets a line in the tree in [CLAUDE.md](../CLAUDE.md) and a row above.

## Waiting for something

- **When encounter-builder-web #388 and the marked data are live** (`4qayb`, PFSRD2-Parser-1j4ph): correct the state line in content-ref.md, "Licences on a changed record".
- **When dice-service #41 is live** (`ej33.23`): correct impersonation.md, dice-service.md and admin-tokens.md §4.
- **When pfsrd2-display #190 merges** (`fc82.111`): correct "Who reads a character" in labs.md §7.
- **When the Go template engine is gone** (`qn7m4`): correct content-ref.md, which still describes two engines.
- **When the admin app is released** (`04mpl.11`): add its groups and log to delete-my-data.md §3, and drop the "not built" lines in impersonation.md and admin-tokens.md.
- **When the creature schema has `steps`** (`a2s8d`): the data can be marked, and only then is the ghost's resistance right.
- **`pe6u7` holds back filling a creature's equipment** (`xilm`). Its three conditions are on the ticket.

## Open questions

- Should there be an architect role after this, as a reviewer of designs, or is this document enough? (Devon, `zca2f`)
- Devon wanted to check [labs.md](architecture/labs.md) §5, on choices, against the character builder Devon designed earlier. 521-engine has compared them; Devon hasn't.
- The others are on their tickets: `uc9hg`, `foiui`, `epc9t`.
