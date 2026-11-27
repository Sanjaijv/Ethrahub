# EnthraHub / CodeTrack
## Application Review Guide

**A presenter’s field guide to the student competitive-programming participation and analytics portal**

Prepared from the repository implementation on 26 November 2026.

> **Naming note:** The interface and backend logs call the portal **EnthraHub**. The README and some older code describe it as **CodeTrack** or a LeetCode attendance system. In a presentation, introduce it as “EnthraHub, the competitive-programming participation and analytics portal.”

---

## 1. The application in one minute

EnthraHub gives a college team one place to maintain a student roster, connect students’ coding-platform handles, track contest participation, and review performance at student, department, batch, and section levels. It combines a React portal, an Express API, a MySQL-compatible database (including TiDB configuration), and provider adapters for competitive-programming platforms.

The main value is the workflow around the data—not merely a leaderboard:

1. Import or maintain student identities and platform handles.
2. Discover or manage contests and collect participation evidence.
3. Match platform usernames to the institutional roster.
4. Preserve uncertainty when upstream standings are incomplete instead of blindly recording absences.
5. Present trends, reports, profile summaries, placement-oriented indicators, and operational status.

### A short pitch

> “EnthraHub turns scattered coding-platform activity into an institution-level participation and progress view. It links student records to platform identities, synchronizes contest evidence, and gives staff filtered attendance and performance views—while distinguishing verified results from partial or unavailable data.”

### Be precise about the product boundary

This is a **college participation, attendance, and analytics portal**. It is not a coding judge, a learning-management system, or a hiring decision system. Upstream coding platforms remain the source of contest and profile evidence; this application organizes and interprets that evidence.

---

## 2. Who uses it and what they do

The account schema defines these roles:

| Role | Intended use in the portal | Examples of guarded operations in the API |
|---|---|---|
| Super Admin | Overall administration and data operations | Account registration, full sync, data-health diagnostics, destructive student operations |
| HOD | Department oversight | Student/contest administration and department-level workflows |
| Faculty | Student and contest coordination | Roster maintenance, contest attendance operations, imports |
| Placement Coordinator | Placement-oriented review | Placement-oriented views and export workflows |
| Student | Individual progress view | Own-account experience is intended; verify self-only behavior before presenting it as an enforced system-wide guarantee |

Authentication is implemented with username/password login, bcrypt password hashes, and a signed JWT returned by the API. The frontend keeps the token in browser `localStorage` and calls `/api/auth/me` to restore the current account. The token lifetime configured by the backend is 24 hours.

**Important distinction:** Several write operations have explicit role checks, but authorization is not uniformly applied to every read route. Describe the roles as the application’s intended operating model, not as proof that every endpoint enforces a complete permissions matrix.

---

## 3. What the reviewer sees

The primary navigation is built from a shared sidebar and lazy-loaded React pages. The route and sidebar lists are not identical, so some pages are reachable by direct URL but are not prominent in normal navigation.

| Screen / area | What it is for | Useful demo moment |
|---|---|---|
| Dashboard | Student selector and platform progress cards | Select a student and explain how their platform summaries are grouped |
| Student Directory | Search and filter the roster; add/edit records; verify handles; import spreadsheets; archive or delete records | Show the roster filters and the import workflow, not real student data |
| Contest Master | Contest list, contest metadata, attendance summaries, and contest operations | Open a contest and explain how contest identity anchors attendance |
| Sync & Attendance | Attendance sheet, filtering, CSV/file upload workflows, sync/backfill jobs, and status polling | Explain the difference between Present, Absent, Unknown, and an unverified sync |
| Contest Participation Timeline | A selected student’s contest and platform history, with refresh/sync controls | Show how profile history complements a single attendance result |
| Performance Analytics | Department/batch/section filters, leaderboards, top performers/improvers, consistency and coverage summaries | Change a filter and explain that results depend on the imported/synced data |
| Graduation Archive | Archived students and archived cohort summaries | Explain how inactive/graduated records can be kept out of the active roster |
| Department Manager | Department list and maintenance | Show institutional grouping/filter context |
| Actionable Alerts | Notifications, unread counts, mark-read and archive actions | Show how operational or student alerts are reviewed |
| Data Diagnostics | Super Admin-only diagnostics and export/sync tools | Use only if the demo environment has representative diagnostic data |
| Live Monitor | Live contest, participants, progress, event stream, and health panel | Treat displayed health indicators cautiously; see caveats below |
| Placement Dashboard | Student/company-preparation and staff overview indicators, with CSV export | Describe as readiness guidance, not a hiring verdict |
| AI Insights | Weak-topic indicators, recommendations, milestones, rating trend estimates | Explicitly call these rule-based coaching heuristics, not an LLM prediction |

The app also contains `Reports.jsx` and `ContestActivity.jsx`, but they are not registered as routes in the current `App.jsx`. Do not promise them as normal, navigable screens without checking the deployed build.

---

## 4. The end-to-end workflows

### A. From roster to usable student profile

1. Staff create a student record or import a spreadsheet.
2. The record carries institutional identity and grouping information (name, roll number, department, section, batch, and academic dates) plus one or more coding-platform handles.
3. The application can validate handles using platform-specific adapters and a verification registry.
4. Verified handles and synchronized profile data feed platform cards, contest views, analytics, and coaching indicators.

The student import path uses spreadsheet parsing and has separate result/report handling for successful and invalid rows. The API accepts a file in memory and applies a size limit at the route. The UI supports progress/result feedback and optional update-existing behavior.

### B. From contest to attendance record

1. A contest is discovered, seeded, manually managed, or imported.
2. A sync worker resolves the contest and selects a platform adapter.
3. It retrieves standings/participant evidence, normalizes usernames, and matches those handles to active student records.
4. Evidence is associated with both contest and student records; rank, score, solved count, and related timing/rating details can be retained.
5. The attendance sheet and analytics read the resulting records.

**The key correctness rule:** absence is only concluded when the standings are known to be complete. When a provider is unavailable or the leaderboard is partial, the sync path reports an unverified/unknown result and preserves existing attendance rather than creating false absences. This is the most important design point to explain in a review.

### C. From synchronization to live monitoring

The backend has background scheduling for contest discovery and live-state checks. A live contest is periodically synchronized; after it ends, the scheduler uses staged follow-up passes to allow standings and ratings to settle. Jobs publish progress and are exposed through job-status APIs. The live UI can also receive server-sent events (SSE) for student changes, synchronization progress, snapshots, and completion.

### D. From records to insights

Analytics and dashboard services aggregate student/profile/attendance data. The UI applies filters such as department, section, batch, and search text. The placement and AI pages transform profile metrics into interpretable indicators and next-step suggestions; they should be presented as decision support, not as authoritative assessment.

---

## 5. How the system is put together

```text
Browser (React 18 + Vite)
  ├─ React Router pages, shared navigation, progress cards and charts
  ├─ Axios calls, JWT authorization header, spreadsheet/CSV export
  └─ Polling / SSE for job and live-contest updates
            │  /api/*
            ▼
Express API (Node.js)
  ├─ Routes → controllers → services
  ├─ JWT authentication and selected role guards
  ├─ Platform adapters, attendance/verification logic, analytics
  ├─ In-process job queue, cron/background schedulers, EventBus
  └─ mysql2 connection pool with retry/reconnect behavior
            │
            ▼
MySQL-compatible database (configured for TiDB Cloud)
  ├─ Users, Accounts, departments
  ├─ Contests, registrations, participation and attendance
  ├─ Platform profiles, snapshots, sync/verification/audit records
  └─ Notifications, imports, and supporting operational records

External evidence providers
  ├─ LeetCode
  ├─ Codeforces
  ├─ CodeChef
  ├─ HackerRank
  └─ CLIST API (optional, credential-dependent)
```

### Frontend

The frontend is a React single-page application. `App.jsx` defines routes and lazy-loads page components; shared auth and theme contexts wrap the app. Vite builds the production assets. Axios uses `VITE_API_URL` when supplied and otherwise expects `/api`, with a development proxy configuration.

### Backend

The Express server mounts domain routes under `/api` and also mounts aliases under `/api/v1`. Controllers handle HTTP concerns; services implement data retrieval, verification, sync, analytics, and export behavior. The backend uses `mysql2/promise` and a connection pool.

### Data layer

The database has a mixture of current and legacy naming conventions, reflecting an evolving schema. The migration program is the important source for the operational schema; the standalone `schema.sql` is an older bootstrap schema and should not be mistaken for the complete current model.

### Background work

The job queue is **in-process and memory-backed**. It tracks pending/running/completed/failed status and progress for the life of that server process. It is not a durable external queue: restart or multi-instance behavior must be considered before making availability guarantees.

---

## 6. The important data concepts

| Concept | Meaning |
|---|---|
| User / student | Institutional person and their roll number, department, section, batch, active/archive status, and platform handles |
| Account | Login identity, password hash, role, and optional link to a student |
| Platform profile | Platform-specific handle and profile statistics (ratings, rankings, problem counts, history, topic/submission data where available) |
| Contest | Platform contest identity, slug, name, schedule, type, status, and sync metadata |
| Registration / participation | Supporting records describing contest registration and participation evidence |
| Attendance record | A student-contest result/status, source, verification details, and optionally rank/score/solved values |
| Live contest / snapshot | Live lifecycle state and periodic aggregate snapshots for monitoring/trends |
| Handle verification | Normalized username, platform, verification state/source, expiry, and error details |
| Audit / sync / job data | Operational trace of imports, account activity, syncs, health, and background tasks |

The migration code creates the richer current entities, including `Users`, `Accounts`, `Contests`, `Registrations`, `ParticipationLogs`, `AttendanceRecords`, platform profile tables, `LiveContests`, snapshots, and `HandleVerifications`. By contrast, the checked-in base `schema.sql` describes an earlier student/attendance model.

---

## 7. Platform integration and evidence quality

The backend has adapters for LeetCode, Codeforces, CodeChef, HackerRank, and CLIST. A registry records username format/case handling and verification behavior. Platform configuration includes concurrency, timeouts, caching, retries, and rate-limit backoff. Exact capabilities vary by provider; do not imply that every platform provides the same fields or equally reliable contest history.

CLIST is an optional aggregator/fallback path. Its API key and, optionally, username are backend configuration; they must never be exposed in the browser. The repository documentation describes provider caching, retry/backoff, and explicit source tagging. Without the required configuration, CLIST-dependent paths may be unavailable.

One separate standings-provider path explicitly falls back to local JSON mock participants and mock upcoming contests when CLIST data is unavailable. Before presenting any contest or participant as live/real, confirm its source in the deployed environment.

When presenting a result, distinguish:

- **Evidence source:** native platform, CLIST, local cache, CSV import, or manual override.
- **Sync completeness:** complete leaderboard, verified roster matches, partial data, or unavailable data.
- **Attendance conclusion:** Present, Absent, or Unknown/unverified.

This distinction explains why a blank or Unknown entry is not necessarily a failure: it may be the deliberate safe response to insufficient evidence.

---

## 8. Analytics, placement, and “AI”

### Performance analytics

The analytics API exposes leaderboard, portal summary, rating distribution, dashboard metrics, rating history, contest history, and attendance-matrix data. The UI lets staff filter and sort results. The exact value of each chart depends on how recently each student and contest has synchronized.

### Placement indicators

The placement area combines platform/profile and practice metrics into readiness levels and company-preparation indicators. It provides staff overview filters and CSV export. Treat these as internal coaching/triage signals—not a guarantee of placement outcomes or a substitute for human review.

### AI Insights: what it actually means in this code

The service is explicitly a **heuristic-based engine**, not a connection to a generative AI model. It:

- Compares LeetCode topic counts with fixed targets for selected DSA topics.
- Groups recommendations into total-problem-solved bands.
- Uses the last few contest rating changes to produce a coarse trend/rank estimate.
- Assigns confidence based on the amount of contest history.
- Produces explanatory strings and suggested milestones.

So the accurate demo wording is **“rule-based coaching insights”** or **“heuristic recommendations.”** Do not describe the current output as an LLM-generated diagnosis or a statistically validated forecast.

---

## 9. Security, reliability, and operations—what to say accurately

### Implemented mechanisms visible in the code

- Password comparison uses bcrypt; API sessions use signed bearer tokens.
- Several write routes require an authenticated user plus an allowed role.
- Database calls commonly use parameterized values.
- Contest sync distinguishes partial/unavailable data from a complete result.
- Platform logic has retries, caching, concurrency/rate controls, and source tagging.
- Audit and sync logging services exist.

### Caveats that affect a live review or deployment

1. **Student-role casing mismatch:** the backend/database uses the role spelling `Student`, while the shared progress context compares against lowercase `student`. The automatic “select my own student profile” path may not activate as intended. Verify the actual student account view before demoing it.
2. **Live-health panel is not all measured telemetry:** `contestmaster/SyncService` currently returns fixed health values and names `MockGraphQL` as its current datasource. Treat those fields as placeholder/status scaffolding, not proof of production provider health.
3. **Mock fallback can affect contest evidence:** a standings-provider path falls back to local JSON participant/contest data when CLIST is unavailable. Check source/provenance before describing displayed results as live platform data.
4. **Schema bootstrap is hazardous to existing data:** `schema.sql` begins by disabling foreign-key checks and dropping legacy tables. `initializeDatabase()` can execute this file if it does not find the `Users` table (unless `SKIP_SCHEMA_INIT=true`). Do not run first-boot/migration flows against an existing database without a verified backup and an explicit schema plan.
5. **Jobs are not durable:** the job queue is in memory. A process restart clears its visible job history; multi-instance deployments do not share queue state.
6. **Navigation and routes diverge:** Live Monitor, Placement, and AI Insights have app routes but are absent from the standard sidebar. Reports and Contest Activity source files are not currently routed.
7. **Endpoint protection varies:** role checks exist on many mutations, but some read routes do not show the same authentication middleware. Verify the intended access policy before making broad claims about role isolation.
8. **Configuration can drift:** Vercel rewrite targets and example environment URLs contain different historical deployment hostnames. Confirm the actual deployment environment variables and backend URL before the review.
9. **Names and schema are evolving:** EnthraHub, CodeTrack, and LeetCode-attendance terminology coexist. Explain the current product plainly and avoid relying on the older README as a complete architecture spec.

These are not all the same kind of issue: some are UI wiring or naming mismatches; others are operational risks. For tomorrow’s presentation, the key is to demonstrate only what the deployed environment actually supports and to avoid representing placeholder telemetry or heuristic scores as validated facts.

---

## 10. Run and deployment orientation

The repository is split into independent `frontend/` and `backend/` packages. A separate cron workflow also runs a daily sync/alert/retention cycle; live-contest checks run on a shorter cadence.

| Goal | Command / setting |
|---|---|
| Start backend | From `backend/`: `npm start` (runs `node server.js`) |
| Start frontend locally | From `frontend/`: `npm run dev` |
| Build frontend | From `frontend/`: `npm run build` |
| Run backend migrations | From `backend/`: `npm run migrate`—review migration behavior and take a backup first |
| Frontend API target | `VITE_API_URL`, or `/api` when omitted |
| Backend database | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, and SSL/CA settings |
| Authentication | Set a strong deployment-specific `JWT_SECRET`; do not rely on source defaults |
| Optional CLIST provider | Configure `CLIST_API_KEY` and, if required by the account, `CLIST_USERNAME` on the backend only |

Vercel configuration builds the frontend and rewrites `/api/*` to a Render-hosted backend. The checked-in rewrite hostname is only a repository default; verify it against the deployed environment. The backend needs a reachable MySQL-compatible database and external platform connectivity.

**Safe demo checklist**

- Confirm the deployed frontend and API are pointing at the expected environment.
- Confirm login works and the account role is what you expect.
- Confirm there is a known student and contest with synced data; do not depend on live scraping during the presentation.
- If showing Live Monitor, verify that its displayed contest and stream are real; do not rely on the fixed health score/datasource panel.
- If showing AI Insights, say “heuristic coaching indicators.”
- Avoid importing, deleting, resetting, or manually overriding real records during the demo.
- Do not show credentials, API keys, real student personal information, or production connection details on screen.

---

## 11. Likely review questions

### “How do you prevent a partial leaderboard from marking everyone else absent?”

The sync path tracks whether the participant data is complete or whether the registered student set was independently verified. If evidence is insufficient, it returns an unverified result and preserves existing attendance. Only a complete leaderboard supports an absence conclusion.

### “What happens when an external platform is down or rate-limits us?”

The adapters and policies include caching, retries/backoff, timeouts, and concurrency controls. The app should surface sync status rather than silently treating missing upstream data as non-participation. Exact fallback behavior is provider- and workflow-specific; one standings-provider path may use local mock JSON when CLIST is unavailable.

### “Is the AI a large language model?”

No. The current service uses explicit thresholds and recent rating history to generate deterministic coaching prompts and coarse trend estimates. It is better described as a rules/heuristics layer.

### “Can this scale horizontally as-is?”

The frontend and API are separated, and database access is pooled, but the job queue and several caches/event mechanisms are process-local. Durable background jobs and shared coordination would be needed for reliable multi-instance execution.

### “Which platforms are supported?”

Adapters/verification configuration exist for LeetCode, CodeChef, Codeforces, HackerRank, and CLIST. Data richness and operational availability are not identical across providers; CLIST requires backend credentials for CLIST-backed requests.

### “Is the student portal ready to demonstrate?”

Test a Student-role login in the actual deployment first. There is a role-case comparison mismatch in the shared progress-selection context, so staff flow success does not prove the student self-selection path works.

### “What is the next highest-value hardening step?”

First make schema initialization explicitly non-destructive and migration-controlled. Then unify role checks and endpoint access policy, fix role casing and route/navigation gaps, replace placeholder live-health fields with measured provider telemetry, and move jobs to durable shared infrastructure if horizontal scaling is required.

---

## 12. A five-minute presentation path

1. **Problem and audience (30 sec):** Explain that coding activity is spread across platforms while colleges need a consolidated participation view.
2. **Student identity (45 sec):** Show the roster, filters, and platform handles; explain how spreadsheet import brings the cohort in.
3. **Contest evidence (75 sec):** Open a contest and the attendance sheet. Explain matching by normalized platform handle and the complete-vs-partial safety rule.
4. **Progress and analytics (60 sec):** Show a student profile/timeline, then department/batch analytics.
5. **Decision support (45 sec):** Show placement/AI indicators if available; emphasize heuristics and human review.
6. **Architecture and next steps (45 sec):** Summarize React → Express → MySQL/TiDB plus platform adapters, then candidly mention durable jobs, authorization consistency, and bootstrap safety as hardening priorities.

### One sentence to close

> “The core value is a traceable path from institutional student identity to platform evidence to actionable participation analytics, with explicit uncertainty handling instead of false certainty.”

---

## 13. Source map for follow-up

| Area | Source locations |
|---|---|
| App routes and layout | `frontend/src/App.jsx`, `frontend/src/components/Sidebar.jsx` |
| Login and session context | `frontend/src/context/AuthContext.jsx`, `backend/controllers/authController.js`, `backend/middlewares/authMiddleware.js` |
| Student workflows | `frontend/src/pages/Students.jsx`, `backend/routes/students.js`, `backend/controllers/studentController.js` |
| Contest and attendance | `frontend/src/pages/Contests.jsx`, `frontend/src/pages/Attendance.jsx`, `backend/routes/contests.js`, `backend/routes/attendance.js` |
| Attendance evidence/safety | `backend/services/ContestAttendanceSyncService.js`, `backend/services/clist/ClistAdapter.js` |
| Platform verification | `backend/services/PlatformRegistry.js`, `backend/services/PlatformValidator.js`, `backend/services/adapters/AdapterFactory.js` |
| Analytics and heuristics | `frontend/src/pages/Analytics.jsx`, `frontend/src/pages/AiInsights.jsx`, `backend/services/aiService.js`, `backend/services/platformAnalyticsService.js` |
| Live monitor and jobs | `frontend/src/pages/LiveMonitor.jsx`, `backend/services/liveContestScheduler.js`, `backend/services/jobQueueService.js`, `backend/services/contestmaster/SyncService.js` |
| Schema/migrations/deployment | `backend/database/schema.sql`, `backend/database/migrate.js`, `backend/config/db.js`, `vercel.json`, `frontend/vercel.json`, `backend/.env.example` |

---

**This guide is a source-based explanation, not a guarantee about a particular deployed environment.** Confirm current records, external API credentials, host configuration, and role behavior in the environment you will present.
