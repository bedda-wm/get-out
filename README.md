<div align="center">

# GET OUT

**A multiplayer activity-discovery app for groups who spend longer deciding what to do than actually doing it.**

A group creates a room, answers a few quick preference rounds, and gets activity
recommendations scored for *that group* — then suggests alternatives, votes together,
resolves ties, and leaves with a plan everyone agreed to.

### [→ Live development demo](https://get-out-dev.vercel.app)

</div>

---

> GET OUT is a private-source project. This repository contains the public project
> case study, screenshots, architecture overview, and live demo.

---

## From indecision to a plan

Six people in a group chat, nine hours of "idk, what do you want to do". GET OUT turns
that into a decision in about two minutes.

```
Create a room → Invite friends → Pick your preferences
    → GET OUT scores real activities for the group
    → Top Picks → Suggest alternatives → Final Vote
    → Tie / Sudden Death if needed → Lock the plan → IT'S ON
```

**This is genuinely multiplayer.** Everyone is in the room at once, on their own phone,
and the server — not any one client — decides when a round closes, what the group
matched with, whether there is a tie, and how it resolves.

|  |  |  |
|:--:|:--:|:--:|
| <img src="assets/home.png" width="240" alt="Home screen with a room in progress"> | <img src="assets/discover.png" width="240" alt="Discover screen"> | <img src="assets/search.png" width="240" alt="Search, by mood"> |
| **Home** | **Discover** | **Search** |
| <img src="assets/lobby.png" width="240" alt="Room lobby with participants"> | <img src="assets/preference-round.png" width="240" alt="A preference round"> | <img src="assets/match-reveal.png" width="240" alt="Match reveal with Why It Fits breakdown"> |
| **The room fills up** | **Three quick rounds** | **The match, and why** |
| <img src="assets/top-picks.png" width="240" alt="Top Picks ranked for the group"> | <img src="assets/final-vote.png" width="240" alt="Final Vote ballot"> | <img src="assets/winner.png" width="240" alt="Winner screen"> |
| **Top Picks** | **Final Vote** | **A winner** |
| <img src="assets/its-on.png" width="240" alt="Locked plan"> | <img src="assets/rooms.png" width="240" alt="Rooms, with a room still going"> | <img src="assets/activity-details.png" width="240" alt="Activity details"> |
| **IT'S ON** | **Still going** | **Activity details** |

## What it does

- **Real-time multiplayer rooms** — everyone sees the same state, live
- **Guest-first** — a display name and you're in; no consumer accounts anywhere
- **Three group-preference rounds** — vibe, budget, effort
- **Server-authoritative voting** — clients submit intent, the server decides outcomes
- **Group recommendation scoring** over a real Postgres catalogue
- **Per-room match percentages** — contextual to one group, never stored on an activity
- **Diversity and a wildcard pick**, so Top Picks aren't three versions of the same night
- **Group suggestions** — anyone can put something else on the table
- **Final Vote**, with tie handling, **Sudden Death**, and deterministic resolution of a
  second tie
- **Shareable locked plans**
- **Activity discovery and search** across the catalogue
- **Offline and reconnect handling** — a dropped phone rejoins where it left off
- **Installable PWA**
- **A secure internal catalogue tool** for the people who maintain the data

## Stack

**Next.js** (App Router) · **React** · **TypeScript** · **Tailwind CSS** ·
**Supabase** (PostgreSQL, Realtime, Storage, Auth) · **Vercel** ·
**Serwist** for the service worker · **Motion** · **Zod** · **React Hook Form** ·
**Vitest** · **Playwright**

## How it works

The interesting part of GET OUT is not the screens — it's that several phones have to
agree, in real time, without trusting each other.

```mermaid
flowchart LR
    P1["Phone"] -->|submits intent| S["Next.js server actions"]
    P2["Phone"] -->|submits intent| S
    P3["Phone"] -->|submits intent| S
    S -->|validated mutations| DB[("PostgreSQL<br/>room state · catalogue")]
    DB -->|authoritative snapshot| S
    S --> RE["Recommendation engine<br/>(server-side)"]
    RE --> DB
    DB -.->|"change notification<br/>(no payload)"| RT["Realtime channel<br/>private per room"]
    RT -.->|"refetch"| P1
    RT -.->|"refetch"| P2
    RT -.->|"refetch"| P3
```

The principles that shape it:

- **Clients submit intent; they never decide outcomes.** A phone can say "I pick this".
  It cannot say "the round is over" or "we matched with that".
- **Room state is persisted server-side** and read back as one authoritative snapshot.
- **Voting closure is authoritative.** No client timer ends a round.
- **Recommendation generation is server-side**, so no scoring logic ships to a browser.
- **Match scores are contextual to a room**, never hard-coded onto an activity — the
  same activity scores differently for different groups.
- **Tie detection and resolution happen on the server**, including the deterministic
  ladder that settles a second tie.
- **Realtime messages are notifications, not data.** A broadcast says "something
  changed"; each client then refetches the authoritative state. Nobody's vote travels
  over a channel while a round is open.
- **Participant sessions are HttpOnly cookies.** The room code is an invite identifier,
  not an authorization credential.
- **Catalogue management is a separate surface** from the guest experience, with its own
  authentication and its own authorization rules.

More detail: [docs/architecture.md](docs/architecture.md).

## How the recommendations work

Once the group has answered its rounds, GET OUT builds a preference profile for *that
room* and scores the catalogue against it across:

- **vibe** — what the group said it was in the mood for
- **budget** and **effort** — matched to the group's answers, not an average of ratings
- **group size** — what the activity can physically take
- **distance** — straight-line, and labelled as such
- **time and availability** — real opening hours and scheduled sessions, in Cairo time

The order matters:

1. **Objective viability first.** Anything that physically cannot happen for this group
   — too many people for the venue, nothing running — is excluded before scoring. A
   poor *preference* match is never excluded; preferences are weights, not filters.
2. **Scores are computed for the specific room**, from its own profile.
3. **Picks are deliberately diversified**, so the group gets a real choice rather than
   three variations of one idea.
4. **One wildcard** creates room for exploration, bounded so a weak match can never
   displace a strong one.
5. **The score breakdown powers the "Why It Fits" bars** — the app shows its reasoning
   instead of asking to be trusted.

## What makes the multiplayer part substantial

- **Authoritative server snapshots** — one source of truth, refetched rather than patched
- **Private realtime channels per room**, authorized server-side
- **Reconnect reconciliation** — a phone that drops out rejoins the real current phase
- **Vote privacy** — a live tally is never sent to a client mid-round, because it is
  simply not in the payload
- **Host transfer** when the host disappears, and a grace window before anyone is treated
  as gone
- **No simulated friends.** Every participant is a real session; nothing is faked to make
  a demo look busy
- **Version and race guards** on every state transition, so two phones tapping at once
  cannot advance a room twice

## Security

- **HttpOnly participant sessions**; the token is never readable from JavaScript
- **Room codes are invitations, not credentials** — knowing one grants nothing
- **Private room data is default-deny** at the database level
- **Every mutation is authorized server-side** before it reaches the database
- **Participant photos live in private storage**, served through short-lived signed URLs
- **Admin authorization is enforced twice** — in the application and again by row-level
  security, using the administrator's own session rather than a service key
- **No secrets in browser bundles**, verified by an automated check over the built output

## Built-in catalogue management

GET OUT ships with the internal tool that keeps its catalogue true — not a spreadsheet
and a hope.

<img src="assets/admin.png" width="100%" alt="Admin catalogue health dashboard">

Activities and venues, Africa/Cairo opening hours, scheduled occurrences, image uploads,
the recommendation metadata that drives matching, featured ordering, a
draft → published → archived lifecycle, a preview that renders the **real consumer
screen** from draft data, editor and admin roles, and immediate catalogue cache
invalidation so a change is live the moment it is saved.

The dashboard reports only facts about the data — what is missing an image, what has
never been verified, what still uses development photography. No invented analytics.

## Testing

**690 automated checks**, all passing locally and against the deployed environment:

| Suite | Count | Covers |
|---|--:|---|
| Unit (Vitest) | 244 | Scoring, validation, time handling, formatting |
| Database / RLS / integration | 206 | Real Postgres: room transitions, authorization, constraints |
| End-to-end (Playwright) | 240 | Multi-client multiplayer, admin, accessibility, responsive |

They cover multiplayer flows with several real browser contexts at once, recommendation
behaviour, realtime delivery, reconnect and offline, security properties, admin
authorization, automated accessibility, and responsive layout from 320px to 1280px.

Accessibility scores **100** on every audited public route, and production dependencies
report **zero known vulnerabilities**.

## Performance

The admin tool was profiled rather than guessed at. Every page was making five or six
*sequential* database round trips, and the deployment ran in a different continent from
the database — so each one crossed the Atlantic.

| | Before | After |
|---|--:|--:|
| Open an activity | ~1000ms | ~275ms |
| Navigate to Activities | ~1360ms | ~330ms |
| Save an activity | ~2400ms | ~860ms |

What changed: colocating execution with the database region, removing the query
waterfalls, verifying JWT signatures locally against published JWKS instead of a network
call per request, and dropping a redundant route refresh after every mutation. No
authorization was weakened or cached to get there.

## Project status

**Core product engineering is complete.** Current work is production content and final
visual assets:

- production photography (the demo uses development imagery)
- the final preference-round illustrations
- a catalogue verification pass
- physical iPhone verification

## Source

The production source code for GET OUT is maintained in a private repository. This
public repository contains the project case study, screenshots and technical overview.

## Links

- **Live development demo:** https://get-out-dev.vercel.app
- Portfolio case study: _coming soon_
- Production site: _coming soon_

<div align="center">
<sub>Built by <a href="https://github.com/bedda-wm">bedda-wm</a> · Cairo</sub>
</div>
