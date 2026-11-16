# GET OUT — architecture overview

A high-level description of how GET OUT is put together, written for someone deciding
whether the engineering is interesting. Implementation details, schema definitions and
server logic live in the private repository.

---

## The shape of the problem

Most "recommendation app" projects are single-user: one person, one set of filters, one
list. GET OUT's hard part is that **five people on five phones have to reach one decision
together, in real time, and none of them can be trusted to arbitrate.**

That constraint drives nearly every architectural choice below.

## Layers

```mermaid
flowchart TB
    subgraph Client["Browser — React, no business logic"]
        UI["Screens · party flow · admin UI"]
        RTC["Realtime subscriber<br/>(notifications only)"]
    end

    subgraph Server["Next.js App Router — server-side"]
        SA["Server actions<br/>validated at the boundary"]
        SNAP["Room snapshot assembly"]
        REC["Recommendation engine<br/>scoring · diversity · wildcard"]
        TIE["Tie resolution ladder"]
        CAT["Catalogue readers<br/>tag-cached"]
    end

    subgraph Data["Supabase"]
        PG[("PostgreSQL<br/>rooms · votes · catalogue<br/>row-level security")]
        RPC["SECURITY DEFINER functions<br/>state transitions"]
        RT["Realtime<br/>private channels"]
        ST["Storage<br/>public catalogue · private photos"]
    end

    UI --> SA
    SA --> SNAP & REC & TIE & CAT
    SNAP & REC & TIE --> RPC --> PG
    CAT --> PG
    PG --> RT -.->|"change notice"| RTC
    RTC -.->|"triggers refetch"| UI
    ST --> UI
```

**The browser holds no business logic.** It renders state and submits intent. Scoring,
tie-breaking, round closure, viability and authorization all happen on the server, and
an automated check over the built bundles confirms none of that code ships to a client.

## Room state

A room is a state machine held in Postgres. Transitions happen inside database functions
rather than application code, so two phones acting at the same moment cannot produce two
different outcomes.

```
LOBBY → PREFERENCE_1 → PREFERENCE_2 → PREFERENCE_3
      → MATCHING → TOP_PICKS → FINAL_VOTE
      → (TIE → SUDDEN_DEATH → deterministic resolution)
      → WINNER → LOCK_DETAILS → LOCKED
```

Every transition carries an expected phase and version. A stale client's request is
refused rather than applied, which is what keeps a double-tap or a reconnecting phone
from advancing a room twice.

Clients never receive a live tally while a round is open. The field is absent from the
payload — not hidden by the UI — so there is nothing to leak.

## Realtime

Each room has a private channel. A client is admitted only after the server has bound its
verified participant session to that channel; the room code alone grants nothing.

Messages are **notifications, not data**: "something changed in this room". Each client
then refetches the authoritative snapshot. That means a forged or replayed broadcast
cannot inject a result — the worst it can do is cause a refetch that returns the truth.

Connection handling assumes things go wrong:

- a watchdog rebuilds a channel that never finishes subscribing
- a polling fallback keeps the room correct when realtime is unavailable entirely
- a slower safety read catches the case a socket cannot detect: a channel that reports
  itself as joined but has stopped delivering
- presence has a grace window, so a phone in a lift is not thrown out of the room
- the host can be transferred if the host disappears mid-decision

## Recommendations

Given a room's completed preference profile:

1. **Viability gates** run first and exclude only what objectively cannot happen —
   capacity, and activities with no availability at all. Preference mismatch never
   excludes anything; preferences are weights.
2. **Scoring** compares the activity against the room's profile across vibe, budget,
   effort, group size, distance and time, producing both a total and a per-dimension
   breakdown.
3. **Selection** picks a diverse set rather than the top N, so the group sees genuinely
   different options, plus one bounded wildcard for exploration.
4. **Persistence** stores the candidates and their breakdowns per room. Every percentage
   the app displays comes from that stored row, never from a calculation in a browser.

The breakdown is what the "Why It Fits" bars read from, so the app can explain a
recommendation instead of asserting it.

A manual suggestion from a participant skips the scoring thresholds — the room asked for
it — but still runs the same objective viability gates, and is refused with a reason if
it cannot happen.

## Catalogue and caching

The published catalogue is read through a tagged cache. Every administrative mutation
invalidates that tag immediately, so an edit is visible to consumers on the next request
rather than after a timeout. A unit test parses the mutation modules and fails the build
if one forgets to invalidate.

Room-private data is never cached by the service worker. Party routes and the admin are
network-only, so no room snapshot is ever written to disk where a later visitor could
find it.

## Authorization

Two independent models, because the two surfaces have different identities:

**Consumers are guests.** There is no account. A participant is identified by an HttpOnly
session cookie, resolved server-side on every request. Private room tables are
default-deny: the browser's key cannot read them at all, so authorization lives in server
code that scopes every query to the resolved participant.

**Administrators are real users.** Email and password, created deliberately — there is no
signup anywhere in the product. Admin writes run through the administrator's own database
session rather than a service key, so row-level security re-checks their membership on
every row touched. The application check is the first lock; the database is the second. A
deactivated profile loses access on its very next request.

## Testing strategy

| Layer | Approach |
|---|---|
| Unit | Pure logic — scoring, validation, time, formatting — no network |
| Database | Real Postgres: transitions, constraints, row-level security, authorization |
| End-to-end | Real browsers, several at once, against a real deployment |

The multiplayer tests drive three independent browser contexts through a complete game
and assert that all three agree. The authorization tests exercise four identities —
anonymous, a consumer's anonymous realtime identity, an editor and an admin — against
every catalogue surface. Accessibility is checked automatically on every reachable
screen, and the responsive sweep captures fourteen states at nine widths.

## Deliberately not built

Booking, payments, consumer accounts, maps and routing, and cross-session personalisation
are all out of scope for V1. GET OUT helps a group decide; it does not take their money
or pretend to know how long the drive is. Distance is straight-line kilometres and is
labelled as such.
