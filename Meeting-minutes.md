## 2025-07-31 — 10:00–11:00 (≈1h)  
**Attendees:** Iberhim, Kevin, Johnson, Gibson, Aolin, Joshua  
**Agenda:** Project scope & repo layout, initial task assignment, tech choices, check-in cadence.

**Discussion / Decisions**
- Agreed monorepo structure with `frontend/` and `backend/`.  
- Tech choices: React + TypeScript for frontend; Java / Spring Boot for backend; Supabase for DB/auth.  
- Use Gridish starter as the starting grid layout.  
- Tagging scheme: `A1` for MVP tasks, `A2` for future features.  
- Check-ins roughly every 5 days leading up to the demo week.

**Action items**
- Create repo skeleton and push initial commit — **Iberhim, Kevin** (due **2025-08-03**)  
- Draft initial README + docs folder — **Joshua** (due **2025-08-04**)  
- UI/UX rough sketches for dashboard + widgets — **Johnson, Gibson** (due **2025-08-07**)  
- Create GitHub labels & issue templates — **Kevin** (due **2025-08-02**)

---

## 2025-08-05 — 10:30–11:30 (≈1h)  
**Attendees:** Iberhim, Kevin, Johnson, Gibson, Aolin, Joshua  
**Agenda:** Repo status, CI basics, authentication approach, Canvas API initial exploration.

**Discussion / Decisions**
- Repo skeleton pushed; basic CI workflow stubbed (lint + build).  
- Decided to use Supabase Auth for MVP to speed login dev.  
- Aolin reported first success calling Canvas API test endpoints (read-only). Noted rate-limit handling will be required.  
- Prioritise: (1) basic login, (2) persist layout, (3) Canvas-synced TODO widget.

**Action items**
- Implement basic login flow (frontend + Supabase) — **Aolin, Kevin** (due **2025-08-10**)  
- Canvas API test harness (with pagination handling) — **Aolin** (due **2025-08-09**)  
- UI first-pass mockups into repo (Figma/PNG) — **Johnson** (due **2025-08-08**)  
- Add ISSUE_TEMPLATE and PR_TEMPLATE to `.github/` — **Joshua** (due **2025-08-06**)

---

## 2025-08-10 — 09:00–10:00 (≈1h)  
**Attendees:** Iberhim, Kevin, Johnson, Gibson, Aolin, Joshua  
**Agenda:** Integration progress (login, layout persistence), front-end grid scaffolding, Canvas mapping details.

**Discussion / Decisions**
- Login: Supabase auth integrated; minor CORS adjustments needed on frontend.  
- Layout persistence: agreed to store layout JSON in `layouts` table in Supabase. Backend endpoint contract documented (`GET /users/{id}/layout`, `PUT /users/{id}/layout`).  
- Canvas: discovered token expiry edge-case; decided backend proxy for Canvas calls to manage tokens securely.  
- Widget scaffolding: Grid container component created; widget slots/resizable placeholders in progress.

**Action items**
- Backend endpoints for layout fetch/save — **Iberhim** (due **2025-08-14**)  
- Implement Canvas proxy endpoint (server-side token handling) — **Aolin** (due **2025-08-13**)  
- Frontend widget placeholder components (Grid + resizable slots) — **Kevin** (due **2025-08-12**)  
- UI components review (accessibility/spacing) — **Gibson** (due **2025-08-12**)

---

## 2025-08-15 — 11:15–12:15 (≈1h)  
**Attendees:** Iberhim, Kevin, Johnson, Gibson, Aolin, Joshua  
**Agenda:** Todo widget progress, calendar rendering prototype, database table design.

**Discussion / Decisions**
- TODO widget: Kevin demonstrated a prototype that lists Canvas assignments; still needs status mapping and due-date sorting.  
- Calendar: prototype displays Canvas assignment due-dates as events. Decision: Google Calendar import is A2; A1 will rely only on Canvas-sourced events.  
- DB schema: finalized initial tables (`users`, `layouts`, `events`, `bookmarks`, `notes`) and RLS plan. Joshua to add schema docs in `Technical-Docs.md`.

**Action items**
- TODO widget: add status mapping + UI polish — **Kevin** (due **2025-08-18**)  
- Calendar widget: render Canvas events with simple day/week view — **Iberhim** (due **2025-08-19**)  
- Create Supabase schema & seed scripts — **Joshua** (due **2025-08-17**)  
- Add unit/integration test plan for Canvas sync — **Aolin** (due **2025-08-20**)

---

## 2025-08-20 — 14:00–15:00 (≈1h)  
**Attendees:** Iberhim, Kevin, Johnson, Gibson, Aolin, Joshua  
**Agenda:** Pre-demo checklist, open PRs, bug triage.

**Discussion / Decisions**
- Several PRs opened: repo skeleton, auth integration, grid starter. Some minor merge conflicts expected.  
- Google Calendar import is A1 as well now.
- Demo checklist for class check-in reviewed: basic login per user, API endpoints tested, UI screens for home/dashboard.  
- Agreed to freeze A1 scope for the check-in demo and move any uncompleted items to A2 backlog.

**Action items**
- Polish UI for class demo (header, search bar, sample widgets) — **Johnson, Gibson** (due **2025-08-21**)  
- Prepare demo script + screenshots for check-in — **Joshua** (due **2025-08-21**)  
- Fix Canvas mapping bugs reported in PR #14 — **Aolin** (due **2025-08-22**)  
- Resolve merge conflicts & prepare release branch `demo/a1` — **Iberhim** (due **2025-08-21**)

---

## 2025-08-22 — 09:30–10:30 (≈1h) — **Class Check-in / Final A1 Sync**  
**Attendees:** Iberhim, Kevin, Johnson, Gibson, Aolin, Joshua  
**Agenda:** Final check-in for A1 deliverables, demo run-through, next steps for A2.

**Discussion / Decisions**
- Status against check-in requirements:
  - Basic login per user — **Done (Supabase)**.  
  - API tested (Canvas proxy + sample endpoints) — **Mostly done, a few fixes remain**.  
  - UI design for pages — **Screens available; minor polish required**.  
- Decision: freeze A1 features for submission; remaining items (advanced Canvas dedupe, Google Calendar import, GPT integrations) moved to A2 backlog.  
- Agreed to merge `demo/a1` branch after resolving outstanding PRs and to prepare short demo video (2–3 minutes).

**Action items**
- Final demo run & record (2–3 minute video) — **All** (due **2025-08-22**)  
- Merge `demo/a1` after last fixes — **Iberhim** (due **2025-08-22**)  
- Submit check-in notes + link to demo (PR/Issue) — **Joshua** (due **2025-08-22**)  
- Move leftover tasks into `A2` milestones and create issue tickets — **Kevin, Aolin** (due **2025-08-24**)
