# CLAUDE.md — Meeting Cost App

Guidelines for AI agents working on this project.

---

## Project Identity

This is a **frontend-only** meeting cost calculator. It runs entirely in the browser and is hosted on GitHub Pages. There is no backend, no build step, no framework, and no npm. Keep it that way.

---

## Hard Rules

### No backend, ever
Do not introduce a server, API calls, fetch to external endpoints, or any server-side logic. All data lives in `localStorage`.

### No frameworks
No React, Vue, Svelte, Alpine, htmx, or any other library. Plain HTML + CSS + vanilla JavaScript only. If you feel the urge to `npm install` anything, stop.

### No build tools
No webpack, Vite, Parcel, or TypeScript compilation. The files must be servable as-is from GitHub Pages (static file hosting). One `index.html`, one `style.css`, one `app.js` — or fewer.

### No individual participant tracking
The data model is role-based: `{ name, rate, count }`. Never add fields for individual names, emails, or IDs. That complexity is explicitly out of scope.

---

## File Structure

```
index.html   ← single entry point
style.css    ← all styles
app.js       ← all logic
README.md    ← project description
CLAUDE.md    ← this file
```

Do not create additional files unless explicitly asked. Do not split `app.js` into modules — keep it readable as a single file.

---

## Data Model

Roles array shape (stored in `localStorage` under key `meetingCost:roles`):

```js
[
  { name: "Manager", rate: 120, count: 2 },
  { name: "Senior",  rate: 100, count: 3 },
  { name: "Mid",     rate: 70,  count: 5 },
  { name: "Junior",  rate: 50,  count: 1 }
]
```

Derived — never stored:
- `totalParticipants = sum(count)`
- `totalHourlyRate = sum(rate × count)`

Settings stored under `meetingCost:settings`:
- `currency` — one of `"PLN"`, `"EUR"`, `"USD"`

---

## Timer Logic — Do Not Break This

Time is always derived from **timestamps**, never from incremented counters.

```js
// State
startTime      // Date.now() when Start was pressed
pausedAt       // Date.now() when Pause was pressed, or null
totalPausedMs  // accumulated ms spent paused
isRunning      // boolean

// Elapsed (call on every render tick)
const elapsed = isRunning
  ? Date.now() - startTime - totalPausedMs
  : pausedAt - startTime - totalPausedMs;

// Cost
const cost = totalHourlyRate * (elapsed / 3_600_000);
```

If you change the timer logic, the cost calculation must still be derived from this formula. Do not rewrite it to use `setInterval` counters — that causes drift.

---

## Cost Calculation

```
meetingCost = totalHourlyRate × (elapsedMs / 3_600_000)
```

`totalHourlyRate` is recalculated from the roles array on every render tick. It is not cached between ticks.

---

## Rendering

- Update the UI every **250–500 ms** using `setInterval`.
- Only update the DOM nodes that display changing values (cost, timer). Do not re-render role tiles on every tick.
- Do not use `requestAnimationFrame` for the main update loop — 60 fps is wasteful for a cost display.

---

## Currency Formatting

Always use `Intl.NumberFormat`. Never format currency manually.

```js
new Intl.NumberFormat('pl-PL', { style: 'currency', currency: 'PLN' })
```

Supported values for `currency`: `"PLN"`, `"EUR"`, `"USD"`. No others unless explicitly requested.

---

## UI — Three Views

| View | When shown | Key elements |
|---|---|---|
| Main | Default / after Reset | Role tiles, hourly cost preview, Start button |
| Active meeting | After Start | Large live cost, timer, stats, Pause + Reset |
| Settings | User navigates there | Edit role names/rates, select currency |

Switch views by toggling CSS classes or `display` — do not navigate to separate HTML pages.

---

## Mobile-First CSS Rules

- Minimum font size **16 px** everywhere (prevents iOS Safari auto-zoom on input focus).
- Buttons must be at least **44 × 44 px** tap target (Apple HIG minimum).
- Single-column layout — no side-by-side panels on mobile.
- The **Start** button is sticky at the bottom of the viewport on mobile.
- No `hover` as the sole interaction trigger — touch devices have no hover.
- High contrast: text must pass WCAG AA against its background.

---

## localStorage

Read on app init, write on every state change (debounce is fine, delay is not).

```js
// Read
const saved = JSON.parse(localStorage.getItem('meetingCost:roles') ?? 'null');

// Write
localStorage.setItem('meetingCost:roles', JSON.stringify(roles));
```

Handle `localStorage` being unavailable (private browsing) with a silent try/catch — fall back to in-memory state. Do not show an error to the user.

---

## What Is In Scope (MVP)

- Role tiles with +/− count controls
- Hourly rate per role (editable in Settings)
- Start / Pause / Resume / Reset
- Live cost display
- Elapsed time display
- `localStorage` persistence of role definitions and counts
- Currency selector (PLN / EUR / USD)

---

## What Is Out of Scope

Do not implement these unless explicitly instructed:

- Individual participant names or entries
- Meeting history or logs
- Charts or graphs
- Export (PDF, CSV, etc.)
- Authentication of any kind
- Network requests of any kind
- Presets (future extension)
- PWA / service worker (future extension)
- Dark mode (future extension)
- Threshold alerts (future extension)

If asked to add something from this list, confirm with the user before starting.

---

## Code Style

- Vanilla JS — no classes required, plain functions are fine.
- No TypeScript, no JSDoc types.
- No comments explaining *what* the code does — name things clearly instead.
- Short comments only when the *why* is non-obvious (e.g. a workaround for an iOS bug).
- `const` by default, `let` when reassignment is needed, never `var`.
- No unused variables, no dead code.

---

## Testing

There is no test suite. Before marking a task done:

1. Open `index.html` directly in a browser (or via a local static server).
2. Verify the golden path: set counts → Start → watch cost increase → Pause → Resume → Reset.
3. Verify localStorage persistence: refresh the page, counts should be restored.
4. Check on a narrow viewport (375 px) that the layout is usable and the Start button is visible.

Do not claim a UI task is complete without actually loading the page.

---

## Git

- Branch for this feature: `claude/create-readme-meeting-app-r1tiA`
- Commit messages: imperative mood, concise, describe *why* not *what*.
- Do not push to `main` directly.
- Do not create a pull request unless explicitly asked.
