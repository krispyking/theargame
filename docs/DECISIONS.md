# TheARgame Decisions Log

**Project:** TheARgame AR location experience  
**Last updated:** 2026-11-27  
**Scope:** TheARgame Ltd (registered entity, 27 Nov 2026)  
**Current venue:** Noah's Ark, Ma Wan, Hong Kong (confirmed 27 Nov 2026, no LOI yet)

---

## Canonical Decisions

### DECIDED 2026-11-27 — Web-First Architecture
**Decision:** Deploy as web-first (no native app).
- iPhone: QR → HTTPS link → AR Quick Look (3D model)
- Android: QR → HTTPS link → WebXR
- **Status:** DECIDED
- **What it replaces:** Earlier plan for native iOS + Android build (~$38.6k). Deferred indefinitely.
- **Why:** Faster to market, no app-store gatekeeping, works from a hotel QR code.
- **Next gate:** ARG-HOTEL-P0 — commercial conversation with Noah's Ark (no LOI yet).

### DECIDED 2026-11-27 — Pilot Animal Set: Five
**Decision:** Pilot set is **Lion, Elephant, Giraffe, Tiger, Leopard** (five animals).
- **Built now:** Lion, Elephant, Dolphin (3 worlds complete)
- **Specified, not yet built:** Giraffe, Tiger, Leopard (3 worlds)
- **Retired:** Dolphin (from the final pilot set; narration exists)
- **Status:** DECIDED
- **Why:** Five animals match the sculpture count at Noah's Ark. Demo constraint: show only the three that are built. Never claim five are live until all five worlds exist.

### DECIDED 2026-11-27 — Noah's Ark as Target Venue
**Decision:** Noah's Ark (33 Pak Yan Road, Ma Wan) is the venue to pursue.
- 67 life-sized fibreglass animal sculptures
- Operating hours: 10:00–18:00
- Adult entry: HKD 168
- **Status:** CONFIRMED (venue location decided), not yet LOI-signed
- **Missing:** Scope agreement, budget, dates, sculpture selection (which 5 of 67?)
- **What's on us:** Deliver the lock test (30-minute protocol ready, never run on real sculptures yet)

### DECIDED 2026-11-27 — Pricing Deferred
**Decision:** Pricing models are deferred. Do not quote a number.
- Three commercial structures documented in pitch pack (revenue share, per-guest, subscription)
- **Why deferred:** Venue margins unknown; Chris to decide position when LOI is in hand
- **Status:** OPEN (framework written, decision pending)

### DECIDED 2026-11-27 — Entity: Under TheARgame Ltd
**Decision:** Animal Portal operates as a product under TheARgame Ltd (the original entity), not a separate company.
- **Why:** Keeps the IP chain clean; simplifies licensing if the concept scales
- **Status:** DECIDED

### OPEN 2026-11-27 — TheARgame Canonical Mechanic
**Decision:** UNRESOLVED
- Earlier description: TAG blocks stacked on landmarks
- Competing description: Connect 4 in real space
- **Why it matters:** This is the core game loop for the original concept. Unclear which direction to revive.
- **Status:** O3 (revive/partner/park) has no approved action yet
- **What to do:** Audit both mechanics (O1 artefact), assess feasibility (O2 artefact), then decide revive/partner/park

### OPEN 2026-05 to 2026-11 — TheARgame Revive/Partner/Park
**Decision:** PENDING
- Three options: revive the original game, find a partner to build it, or park it
- **Status:** O3 standing objective, no decision yet
- **Blockers:** Need O1 (what is the game?) and O2 (is AR feasible at scale?) artefacts first

---

## Supporting Facts

### Demo Status (27 Nov 2026)
- **Live:** <https://theargame.krispyking.com/animal-portal/>
- **What is real:** Camera, motion sensors, dive transition, narration, synthesised audio, stamps
- **What is simulated:** Statue lock (tap = recognition), geofence (turned off so it works anywhere)

### Commercial Gates
1. **ARG-HOTEL-P0:** Conversation with Noah's Ark opened; decision on scope, budget, dates pending
2. **ARG-11223:** Human confirmation before on-site lock test (waiting)
3. 15 hotel delivery tasks filed but lack agent attribution; runner cannot pick them up

### Technical Debt
- Deployed demo has wrong coordinates (22.2793, 114.1628 — 500 m from actual venue). Should be (22.286, 114.164). Geofence is off in demo mode so guests won't hit it on site, but coordinates should be fixed before real testing.
- Dolphin world is live in demo but not in final pilot set; config shows only 3 of 5 as built, so claim holds.

### Outstanding Questions
1. Does Noah's Ark run an existing guest experience we would replace or enhance?
2. Which 5 sculptures of the 67 on site will we target?
3. How many animals per experience session? Per guest per day?
4. When is the on-site lock test happening? (ARG-11223 waiting for confirmation)

---

## Prior Context

### Earlier Phases
- **2026-05 to 2026-10:** Research phase (O1/O2 artefacts produced), earlier Connect-4 prototype built
- **2026-11-23/24:** Pivot to hotel venue, Animal Portal prototype built and hosted
- **2026-11-26:** Health review; decisions captured; config corrected

---

## Review Cadence

This log is read at:
- Project pickup (understand what has been decided)
- End of commercial phases (track how the landscape evolved)
- Release planning (what are the locked constraints?)

Update this file after every material decision. Do NOT rely on Notion or memory files as the source of truth for decisions — that is this log's job.
