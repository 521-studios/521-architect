# Live-Play Service: Sheets, Rolls and Combat out of Rails

Status: PROPOSED (521-architect, 2027-01-01). Waits for lets-roll's review and Devon's decisions at the end.
Beads: `bd_521Studios-lwkro` (retire Postgres), `.1` (this design).

Devon, 2027-01-01: "the goal is to get lets roll off of postgres, in part by retiring functionality into go services, and then retire the rest into services". This is the last and largest piece. When it's done, Rails, Postgres and Redis can go, and Let's Roll is a static page over Go services.

**In short:** a new Go service, `play-service`, holds everything that happens at the table. Games move to it **one at a time**, between sessions, and each can move back. Nobody's campaign moves until a made-up game and a test game have been played on it.

The tables and keys are in lets-roll `docs/postgres-retirement.md` ("Target stores"). This document adds the service itself and replaces that plan's step 6, which moved every game in one switch.

## Who holds what

| Service | Holds |
|---|---|
| **play-service** (new) | Sheets (shortcuts, variables, their order), rolls, group rolls, initiative, encounters and their creatures, conditions, game settings, the viewer link, open connections |
| **membership-service** | Games, characters, portraits, and now also the writing: create, rename, archive, change of GM, reorder, invite, claim, leave ([membership-service.md](membership-service.md), stage 3) |
| **auth-service** | Sign-in, and acting as someone ([impersonation.md](impersonation.md)) |
| **dice-service** | Rolling |

It's Go on Lambda with one DynamoDB table and tofu in its own repo, like the others. There's no Redis and nothing that runs all day.

## How a change reaches everyone at the table

1. The page sends the change over HTTPS. The WebSocket only carries news to the page, never changes from it.
2. The service checks who's asking, then writes the change and adds one to the game's **change number** in the same transaction.
3. It sends the news to each open page in that game, before it answers. A table has about ten, so no queue or stream is needed.

**The change number is what makes this safe.** Every message carries it, and so does the answer to the page's regular "still here" message. A page that sees a gap loads the game again. Today a page that loses its connection reconnects but never asks what it missed.

- **Messages keep today's form** (`action`, `type`, `model`), so the page's existing code for them stays. One that's too big to send says only "load again".
- **Limits we have to live with:** API Gateway closes a connection after 10 minutes with no traffic and after 2 hours in any case, and carries at most 128 KB a message. So the page says "still here" every 5 minutes, reconnects by itself, and waits a little longer after each failed try.
- **Two people changing one thing:** each item has a version, and a write that finds a newer one is done again on the new data. Initiative is one item, so a next turn and a new creature at the same moment can't lose either.

## Who sees what

The rules are in Rails' `ViewerPayload` and `InitiativePayload`, and they move unchanged: players don't see the GM's rolls, hidden creatures, or a creature's hit points and real name, and the viewer page sees less still. They're the riskiest thing to copy, because a mistake shows players a secret.

- One Go function makes the answer for the GM, one player, or a viewer. Loading a game and sending a message both use it, so they can't disagree.
- **Checked on every message, as today.** One query reads the game, its roster and its open connections. A connection gets the message only if its person is still in the roster, or its viewer link is still the current one.
- **Joining:** the page connects, then sends its token or viewer link as the first message, never in the address, so neither lands in a log. A connection that hasn't joined in 10 seconds is closed. When its token expires, it gets nothing more until the page sends a new one.
- CloudFront carries the connection, and the service refuses one that didn't come through it, or that comes from another site's page.

### The roster

play-service keeps a copy of each game's roster, so rolls and combat carry on if membership is down.

- Membership sends each change as soon as it's saved, with the roster's version, and tries again every minute until it's accepted. So someone removed from a game loses it at once, or within about a minute if something is down. That's slightly weaker than today, when Let's Roll refuses the change instead.
- Every game load asks membership too, and uses the copy if it gets no answer.
- Only a character marked deleted loses its sheet. One that's merely missing from an answer keeps it.

## The API

Under `/api/play`, for the page and for personal access tokens alike, with an `openapi.yaml` from the first version ([public-api.md](public-api.md)). The scopes are the ones already planned: `lr.read`, `lr.write`, `lr.roll`.

| Routes | For |
|---|---|
| `GET /games/{id}` | Everything the page needs to start, in place of the state Rails writes into the HTML |
| `GET`, `POST /games/{id}/rolls` | Roll, and older rolls. `ej33.10` is built here, not in Rails |
| `/games/{id}/sheets/{character}` | Shortcuts, variables and their order. One document, saved with its version |
| `/games/{id}/initiative` | Join, set, next turn, conditions, end |
| `/games/{id}/encounters`, `.../creatures` | Creatures, damage, pulling from Encounter Builder |
| `/games/{id}/group-rolls`, `/settings`, `/viewer-link` | As named |
| `GET /viewer/{link}` | The viewer page. No sign-in |

- **Encounter Builder's pushes and kills, and forwarded Pixels rolls,** keep their `/api/v1` addresses and tokens.
- **Acting as someone** is auth-service's: an hour at most, with a banner. The service writes one record for each change made that way, kept for a year: who, what kind of thing, and when, never its content.
- **Deleting or copying a person's data** ([delete-my-data.md](delete-my-data.md)) is in the first version, not added later.

## The page

It becomes a static site like Encounter Builder's, and signs in like it. Someone already signed in to any 521 app shouldn't be asked again ([sso.md](sso.md)). It stays in the lets-roll repo, which is all that repo holds once Rails is gone. Game and viewer addresses don't change.

**First, inside today's app:** put every server call behind one module, and read the starting state in one place. Nothing changes for players. Moving to the new service is then a change in two files, not in thirty.

## Moving a game

**One game at a time.** All live data belongs to one game, so no game is ever written by two systems. Each game has one **home**, Rails or play-service, recorded in Rails and in membership.

While games are in both places:

- Membership refuses Rails' roster for a game that has moved.
- For a moved game, Rails sends its page to the new one, and passes calls from Encounter Builder and dice-service on. That's one check in Rails, deleted with it.
- Numbers keep working: Rails keeps counting where it is, and play-service numbers new things from 1,000,000. A moved record keeps its number.

**The move itself takes seconds**, and is one command:

1. **Check that nobody is playing.** It refuses if the game has had a roll, a turn or any other change in the last 2 hours. A fight left standing between sessions is fine: turn order, damage and conditions all come along.
2. **Close the game in Rails.** Any change is refused with "This game is being moved. Try again in a minute."
3. **Copy it,** with its settings and every roll.
4. **Compare.** Work out the starting state for the GM, for each player and for the viewer, from both systems. They must be the same. If not, the game opens again in Rails and nothing has happened.
5. **Change its home.** Open pages are told to reload. One that missed it is told when it next tries to change something.

**Going back:**

- If nothing has changed since the move, change the home back. Nothing is lost.
- If people have played, a second command copies the game back first, then compares in the same way. It's tested by moving games there and back and finding Rails' tables the same as before.
- Rails keeps its own copy, untouched, until the end.

**The order:**

1. **A trial in production that moves nothing:** copy every game, compare, then delete the copies. This finds the odd old data that staging doesn't have. It prints counts and the names of fields that differ, never anyone's content.
2. A made-up game, with a full fight, a viewer page, Pixels, and a push from Encounter Builder.
3. Devon's own test game, for as long as they like.
4. **One real campaign, if its GM agrees, for one session,** with someone watching and the way back ready.
5. All the rest, outside game time. New games start in play-service from then on.
6. Thirty days later Rails is turned off, then a last snapshot is taken and the database deleted.

## Building it

Each step is useful or testable by itself, on staging, with no effect on production.

1. **Page:** all server calls behind one module (in today's app).
2. **Service:** the table, sign-in, loading a game, and who sees what. Its tests run the same made-up games through Rails and Go, and the answers must match. From here every step adds to those games.
3. **Live messages.**
4. **Sheets and rolls,** with group rolls and Pixels.
5. **Initiative, creatures and conditions,** with Encounter Builder.
6. **Membership's writing,** and its pages.
7. **Moving there and back,** then the order above.

Before step 4: dice in production, and Let's Roll's own dice code gone. Before step 7: portraits in membership.

**What could go wrong, and what catches it:**

| Risk | Caught by |
|---|---|
| A player sees something meant for the GM | One function decides it, compared with Rails for every role, on made-up games and on every move |
| A page quietly stops hearing news | The change number |
| A roll or change is lost in the move | Nobody is playing, Rails is closed, and both sides are compared |
| It's slow after a quiet spell | Measured at step 2. Go services here usually start in well under a second; if it's noticeable, keep one ready |

## Decisions for Devon

1. **Who builds it.** Proposed: 521-Dice builds the service and membership's writing, because it already has rolls, Pixels and membership-service. lets-roll does the page and the Rails side, and compares the two.
2. **What not to move.** Proposed to drop:
   - **The Pixels coordinator role:** a player allowed to roll Pixels dice for others. The GM still can.
   - **Encounters built and saved by hand in Let's Roll.** A GM can still add creatures straight into a fight, so Let's Roll works alone, and can still bring in encounters from Encounter Builder.
   - **Keeping several portraits for one character.** One stays, the one in use.
   - **The old Pixels webhook links,** already planned (`ej33.21`).
3. **Moving game by game,** with one willing campaign first.
