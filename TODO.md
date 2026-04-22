# TODO — Meeting Cost App

Ordered list of tasks to build the MVP. Work top-to-bottom; each task assumes the previous ones are done.

---

## 1. Project scaffold

- [ ] Create `index.html` with correct `<meta>` tags (viewport, charset, theme-color)
- [ ] Create empty `style.css` and link it in `<head>`
- [ ] Create empty `app.js` and link it before `</body>`
- [ ] Verify the page loads without console errors

---

## 2. Data layer (localStorage)

- [ ] Define default roles array in `app.js`:
  ```js
  [
    { name: "Manager", rate: 120, count: 0 },
    { name: "Senior",  rate: 100, count: 0 },
    { name: "Mid",     rate: 70,  count: 0 },
    { name: "Junior",  rate: 50,  count: 0 }
  ]
  ```
- [ ] Write `loadRoles()` — reads from `meetingCost:roles`, falls back to defaults
- [ ] Write `saveRoles()` — serializes roles to `meetingCost:roles`
- [ ] Write `loadSettings()` — reads from `meetingCost:settings`, defaults to `{ currency: "PLN" }`
- [ ] Write `saveSettings()` — serializes settings to `meetingCost:settings`
- [ ] Wrap all localStorage calls in try/catch (silent fallback for private browsing)

---

## 3. Derived value helpers

- [ ] `getTotalParticipants(roles)` — returns `sum(count)`
- [ ] `getTotalHourlyRate(roles)` — returns `sum(rate × count)`
- [ ] `formatCurrency(amount, currency)` — returns string via `Intl.NumberFormat`
- [ ] `formatTime(ms)` — returns `HH:MM:SS` string from milliseconds

---

## 4. Timer logic

- [ ] Declare timer state variables: `startTime`, `pausedAt`, `totalPausedMs`, `isRunning`
- [ ] Write `startMeeting()` — sets `startTime = Date.now()`, `isRunning = true`
- [ ] Write `pauseMeeting()` — sets `pausedAt = Date.now()`, `isRunning = false`
- [ ] Write `resumeMeeting()` — adds `Date.now() - pausedAt` to `totalPausedMs`, clears `pausedAt`, `isRunning = true`
- [ ] Write `resetMeeting()` — clears all timer state, returns to View 1
- [ ] Write `getElapsedMs()` — derives elapsed time from timestamps (never from counters)
- [ ] Write `getMeetingCost()` — `totalHourlyRate × (getElapsedMs() / 3_600_000)`

---

## 5. View 1 — Main screen (HTML + CSS)

- [ ] Role tiles section: one tile per role, showing name, count, − and + buttons
- [ ] Hourly cost preview line: "Total: X PLN/h, Y participants"
- [ ] Start button — sticky at the bottom of the viewport on mobile
- [ ] Style: single-column, 16 px minimum font, 44×44 px tap targets, high contrast

---

## 6. View 1 — Interactivity

- [ ] `+` button increments role count (min 0), saves to localStorage, updates preview
- [ ] `−` button decrements role count (min 0), saves to localStorage, updates preview
- [ ] Start button disabled (or visually muted) when `totalParticipants === 0`
- [ ] Start button calls `startMeeting()` and switches to View 2

---

## 7. View 2 — Active meeting (HTML + CSS)

- [ ] Large cost display (primary, dominant font size)
- [ ] Elapsed time display (secondary, below cost)
- [ ] Stats row: participants count, hourly rate
- [ ] Pause button and Reset button
- [ ] Style: same mobile-first constraints as View 1

---

## 8. View 2 — Render loop

- [ ] `setInterval` every 250 ms calls `renderActiveMeeting()`
- [ ] `renderActiveMeeting()` updates cost display, timer display, stats
- [ ] Pause button → `pauseMeeting()`, button label changes to "Resume"
- [ ] Resume button → `resumeMeeting()`, button label changes back to "Pause"
- [ ] Reset button → `resetMeeting()`, clear interval, switch to View 1

---

## 9. View switching

- [ ] Implement `showView(name)` — toggles `display` on view containers (no page navigation)
- [ ] On app init: show View 1
- [ ] Start → show View 2, start render loop
- [ ] Reset → stop render loop, show View 1

---

## 10. View 3 — Settings (HTML + CSS)

- [ ] Settings link/button accessible from View 1
- [ ] For each role: editable name field, editable rate field
- [ ] Currency selector: PLN / EUR / USD
- [ ] Save button — persists to localStorage, returns to View 1
- [ ] Cancel button — discards changes, returns to View 1

---

## 11. View 3 — Interactivity

- [ ] Pre-populate fields from current roles and settings on open
- [ ] Validate rate: must be a positive number; show inline error if not
- [ ] Save writes updated roles via `saveRoles()` and settings via `saveSettings()`
- [ ] Currency change takes effect immediately on the cost preview in View 1

---

## 12. Polish & mobile QA

- [ ] Test on 375 px viewport: all tap targets reachable, Start button visible without scrolling
- [ ] Test on desktop: layout remains usable, no broken alignment
- [ ] Verify no iOS auto-zoom: all inputs and buttons have `font-size >= 16px`
- [ ] Verify localStorage persistence: set counts, refresh page, counts are restored
- [ ] Verify pause/resume accuracy: pause for 10 s, resume, cost must not include paused time
- [ ] Verify reset: all state cleared, View 1 shown, counts preserved from localStorage

---

## 13. GitHub Pages deployment

- [ ] Confirm `index.html` is at the repository root
- [ ] Enable GitHub Pages in repository settings (branch: `main`, folder: `/`)
- [ ] Verify the live URL loads correctly on iPhone Safari
- [ ] Verify no mixed-content or CORS errors in console

---

## Out of scope (do not add)

- Individual participant names
- Meeting history
- Charts / export
- PWA / service worker
- Dark mode
- Threshold alerts
- Presets
