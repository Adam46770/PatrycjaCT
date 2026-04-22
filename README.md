# Meeting Cost App

A minimal, mobile-first web application that calculates the real-time cost of a meeting — running entirely in the browser, no backend required.

## Overview

Open the app, select how many people are in each role, tap **Start**, and watch the meeting cost grow in real time.

No names. No individual entries. No complexity.

Hosted on **GitHub Pages** — works offline after first load.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Structure | HTML |
| Styling | CSS (mobile-first) |
| Logic | Vanilla JavaScript |
| Persistence | localStorage |
| Hosting | GitHub Pages |

**Primary target:** Safari on iPhone  
**Secondary target:** Desktop browsers

---

## UX Flow

```
1. Open app
2. Set role counts  →  [ Manager - 2 + ] [ Senior - 3 + ] …
3. Tap Start
4. Watch live cost  →  BIG number on screen
5. Pause / Resume / Reset
```

### Step-by-step

**Step 1 – Open app**  
User lands directly on the main screen. No login, no onboarding.

**Step 2 – Select team composition**  
Role tiles with +/− controls:

```
[ Manager   -  2  + ]
[ Senior    -  3  + ]
[ Mid       -  5  + ]
[ Junior    -  1  + ]
```

**Step 3 – Start meeting**  
Single prominent **Start** button (sticky at the bottom on mobile).

**Step 4 – Live view**  
- Large live cost (primary focus)
- Elapsed time
- Total hourly rate
- Number of participants

**Step 5 – Stop / Reset**  
Pause → Resume → Reset controls available during the meeting.

---

## Data Model

Roles instead of individuals:

```js
roles = [
  { name: "Manager", rate: 120, count: 2 },
  { name: "Senior",  rate: 100, count: 3 },
  { name: "Mid",     rate: 70,  count: 5 },
  { name: "Junior",  rate: 50,  count: 1 }
]
```

Derived values:

```
totalParticipants = sum(count)
totalHourlyRate   = sum(rate × count)
```

---

## Cost Calculation

```
meetingCost = totalHourlyRate × elapsedTimeInHours

elapsedTimeInHours = (Date.now() − startTime − totalPausedMs) / 3_600_000
```

Time is always based on `Date.now()` timestamps — never on incremental counters.

---

## Timer Logic

| State variable | Type | Description |
|---|---|---|
| `startTime` | timestamp | When the meeting started |
| `pausedAt` | timestamp \| null | When the current pause began |
| `totalPausedMs` | number | Accumulated paused milliseconds |
| `isRunning` | boolean | Whether the timer is active |

| Action | Effect |
|---|---|
| Start | Set `startTime` |
| Pause | Store `pausedAt` |
| Resume | Add `Date.now() − pausedAt` to `totalPausedMs` |
| Reset | Clear all state |

UI renders every **250–500 ms**.

---

## UI Structure

### View 1 — Main (default)
- Role tiles (increment / decrement counts)
- Total hourly cost preview
- **Start** button

### View 2 — Active meeting
- Large live cost (primary focus)
- Elapsed timer (secondary)
- Small stats: participants, hourly rate
- **Pause** / **Reset** controls

### View 3 — Settings (optional)
- Edit role names
- Edit hourly rates
- Select currency

---

## Storage

Data persists in `localStorage` — no backend, no sync.

| Key | Contents |
|---|---|
| `meetingCost:roles` | Role definitions (name + rate) and last-used counts |
| `meetingCost:settings` | Selected currency and other preferences |

---

## Currency

Formatted with the native `Intl.NumberFormat` API:

```js
new Intl.NumberFormat('pl-PL', { style: 'currency', currency: 'PLN' })
```

Supported currencies: **PLN**, **EUR**, **USD**

---

## Mobile Design Principles

- Large, thumb-friendly buttons
- Single-column layout
- No hover-only interactions
- Minimum font size **16 px** (prevents iOS auto-zoom)
- Sticky **Start** button at bottom
- High-contrast UI

---

## Performance

- Zero frameworks → instant load
- Minimal JS bundle
- UI updates ~4× per second
- No heavy animations

---

## MVP Scope

**Must have**

- [x] Role-based counting (no individuals)
- [x] Hourly rate per role
- [x] Start / Pause / Reset
- [x] Live cost calculation
- [x] localStorage persistence
- [x] Mobile-friendly UI

---

## Future Extensions

- Presets (e.g. "Weekly Standup", "Planning Session")
- Cost-per-minute view
- Dark mode
- PWA / Add to Home Screen
- Threshold alerts (e.g. cost > 500 PLN)

---

## Summary

Meeting Cost App is a lightweight, stateless frontend tool that:

- models a meeting as **counts of roles**,
- calculates cost **in real time**,
- runs **entirely in the browser**,
- requires **zero backend**.

**Focus: Speed · Simplicity · Mobile UX**
