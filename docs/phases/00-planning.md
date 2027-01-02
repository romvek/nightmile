# Phase 0: Planning

This document defines what Nightmile is, what each release includes, and how the project will be built and managed. It is the starting point for every later phase, and it gets revisited at the end of each milestone.

## 1. Problem statement

This project started as a personal problem. I plan marathon and base-training cycles in a spreadsheet, with one tab for the plan and another for actual runs, copied and re-linked for every new training cycle. I don't know how other runners plan, and this document does not assume they share my setup. The spreadsheet works, but it has recurring costs:

- Every new cycle means duplicating tabs and re-linking formulas.
- Planned and actual numbers are entered or synced by hand.
- Workout details live in free-text cells, so they cannot be summed or compared.
- Summary statistics are easy to get subtly wrong, for example averaging daily paces instead of weighting by distance.
- History across cycles is hard to compare.

Meanwhile, run data already flows automatically from a watch to Garmin Connect and Strava. The gap is a planning-aware, self-hosted place to bring plans and actual runs together, and later to add the recovery data that only the watch maker holds.

## 2. Goals and non-goals

### Goals for v0.1

1. Import historical and ongoing runs from Strava.
2. Show weekly and monthly mileage and long-run trends.
3. Let the user define a race and a training plan made of weeks with planned mileage.
4. Compare planned vs. actual mileage per week.
5. Provide a web interface for creating and editing races and plans, with in-app charts for the above, so no day-to-day use requires editing files or running code.
6. Be easy to self-host and safe to publish: no personal data or secrets in the public repository.

### Planned for later releases

- **v0.2:** daily wellness data from Garmin (sleep, HRV, stress, body battery)
- **v0.3:** per-activity Garmin training load and training effect (best effort, pending verification), optional Nightmile-computed readiness and load estimates, and shoe/gear mileage

### Non-goals for now

- Structured interval workouts, including sending them to a watch
- Strength training logs
- Race time prediction and automatic plan generation
- Multi-user support and hosted deployment (the Garmin Personal API is also intended for individuals only)

## 3. Users

The primary user is a single runner who self-hosts the app on a home server or similar, runs their own plans, and is comfortable with basic command-line setup. Multi-user and hosted use are not design targets.

## 4. Data sources and roles

Each source is optional and has one clear job.

| Source | Role | How data is fetched |
|---|---|---|
| **Strava** | Activities, laps, and gear | Light polling by default; webhooks as an optional upgrade |
| **Garmin (Personal API)** | Data only Garmin has: wellness and device training metrics | Pull-only, driven by triggers and a safety-net schedule |
| **File import** (later) | Activities without any API | Manual upload of FIT or similar files |

### Strava notes

- Limits apply per application. Defaults at the time of writing are 100 requests per 15 minutes and 1,000 per day; verify current limits and the API Agreement before building ingestion.
- For one athlete, polling every 15 minutes uses far fewer requests than the daily limit. Webhooks improve timeliness but require a publicly reachable endpoint, so they are optional.

### Garmin notes

- The Personal API is for an individual's own data. Each user generates their own key in Garmin Connect.
- Keys expire after a period the user chooses (30 days to one year). Access tokens last 24 hours and are re-issued from the key; there are no refresh tokens.
- The API is pull-only, so Nightmile must decide when to pull.
- Metric coverage is documented below from Garmin's published material, the official Python client, and community reports. It is **not yet verified against real responses**; see the spike in M6. (A spike is a short, time-boxed investigation that answers a technical question before building on it.)

#### Coverage found so far

| Metric | Finding | Confidence |
|---|---|---|
| Sleep | Single-day and date-range endpoints; completion signaled by `sleepWindowConfirmationType` (the `_final` values) | High (schema read) |
| HRV | Single-day and range endpoints | High (official client) |
| Stress | Daily range endpoint; average sleep stress is also in the sleep record | High |
| Body battery | Daily range endpoint | High |
| Resting heart rate | Likely via daily heart rate or daily summaries | Medium; confirm |
| VO2 max | Daily "max MET" range endpoint; reportedly missing from API-delivered FIT files | Medium; confirm |
| Training effect and activity training load | Reported present in activity JSON (`aerobicTrainingEffect`, `anaerobicTrainingEffect`, `activityTrainingLoad`, `trainingEffectLabel`) | Medium; one developer's report, confirm |
| Training status and training load focus | Not available; a developer reported 404 responses on the Personal API | Medium; single report, no reply from Garmin |
| Training readiness and race predictor | No endpoint found | Medium-low; absence of evidence |
| Recovery time and performance condition | Reportedly removed from API-delivered files; no endpoint found | Medium |
| History depth | Conflicting reports, from current activities only to up to ten years per request | Unresolved; test directly |

Not available regardless of metric coverage: the Personal API is read-only, so workouts cannot be sent to a watch.

### Garmin pull triggers

Triggers add jobs to a queue instead of calling Garmin directly.

| Trigger | Fires when | Behavior |
|---|---|---|
| **Morning sleep check** | A configurable window opens (proposed default 06:00 to 09:00 local) | Checks for today's sleep record every 15 to 20 minutes; stops once it is available and finalized, or at the end of the window |
| **New Strava activity** | A new activity is detected | Queues a Garmin pull for that day after a short delay, with retries |
| **Manual sync** | The user requests it | Runs the same pull immediately |
| **Safety net** | Once daily, off-peak | Re-fetches the last two or three days to catch anything missed |

Proposed configuration (names are provisional):

| Setting | Default |
|---|---|
| `GARMIN_SLEEP_CHECK_START` | `06:00` |
| `GARMIN_SLEEP_CHECK_END` | `09:00` |
| `GARMIN_SLEEP_CHECK_INTERVAL_MINUTES` | `20` |
| `TZ` | the user's local time zone |

All times are interpreted in the configured local time zone, including across daylight saving changes.

Design rules:

- **Idempotent upserts** keyed by date, so repeated or overlapping jobs are harmless.
- **One worker** processes the queue, which debounces duplicate jobs, applies retries with backoff, and is the single place for rate limiting.
- **Completion check:** after the first sleep record appears, do one confirming re-pull shortly afterward to capture final scoring, then stop for the day. What counts as "final" is a spike question.

## 5. Requirements

Written as user stories and grouped by the milestone that delivers them.

**M1: Data foundation**
- As a runner, I can connect my Strava account so my runs are imported.
- As a runner, I can backfill my history so past cycles are available.
- As a runner, new runs appear automatically after I finish them.

**M2: Mile tracking**
- As a runner, I can see my mileage by week and by month.
- As a runner, I can see my long-run progression over a period.

**M3: Race and plan model**
- As a runner, I can create a race with a name, date, and distance.
- As a runner, I can create a plan for that race made of weeks, each with planned mileage.
- As a runner, I can edit my plan in a web interface without touching files or code.

**M4: Planned vs. actual**
- As a runner, I can see planned vs. actual mileage for each week of a plan.
- As a runner, I can see how far through a plan I am and how I am tracking.

**M5: Release**
- As a new user, I can follow the docs to run Nightmile from scratch using sample data.

**M7 to M8 (v0.2)**
- As a runner, I can see my sleep, HRV, stress, and body battery by day.
- As a runner, my morning data appears soon after it becomes available, without me triggering it.
- As a runner, I am warned before my Garmin key expires.

## 6. Architecture sketch

```mermaid
flowchart LR
  S[Strava] -->|poll or webhook| Q[Job queue]
  T[Morning window / safety-net schedule] --> Q
  Q --> W[Sync worker]
  W -->|activities| DB[(PostgreSQL)]
  W -->|v0.2: wellness| DB
  G[Garmin Personal API] --> W
  S --> W
  UI[React + TypeScript app] <-->|JSON, same-origin session| API[Django API]
  API <--> DB
  DB -.->|optional| D[Grafana]
```

| Layer | Responsibility |
|---|---|
| Triggers and queue | Decide when to sync and record what needs doing |
| Sync worker | Call Strava and Garmin, throttle, retry, and write results |
| Storage | Persist activities, wellness data, races, plans, plan weeks, and sync history |
| API | Django serves races, plans, activities, and wellness data as JSON, with session login |
| Web app | React + TypeScript interface for editing plans and viewing charts; Grafana is an optional extra for deeper trends |

All technology choices in this document are **proposed** and are listed in the decision log below. Nothing is final until it appears there as accepted.

## 7. Draft data model

Distances are stored in meters and durations in seconds. Miles or kilometers are a display setting, so the data is not tied to one unit.

| Entity | Key fields |
|---|---|
| `activity` | id, source, source_id, start_time, activity_type, distance_m, moving_time_s, elapsed_time_s, elevation_gain_m |
| `race` | id, name, race_date, distance_m, goal_time_s (optional) |
| `plan` | id, name, race_id, start_date, week_count |
| `plan_week` | id, plan_id, week_number, start_date, planned_distance_m, notes |
| `sync_job` | id, source, kind, target_date, status, attempts, run_after |
| `sync_run` | id, source, started_at, finished_at, result, rows_changed |
| `wellness_daily` (v0.2) | date, sleep fields, HRV, stress, body battery; exact fields depend on the spike |

Actual weekly mileage is **derived** by summing activities within each plan week, not stored separately. That keeps one source of truth and makes planned vs. actual a query rather than a sync job.

Garmin training metrics (v0.3) will attach to the matching Strava activity by start time and distance tolerance. The matching rule is a design question for that milestone.

### Design questions to settle in M3

- Should planned weekly mileage include warm-up and cool-down miles, or only the workout itself?
- Does a plan week start on a fixed weekday (for example Monday), configurable per plan?
- How are non-running activities handled in totals?

## 8. Milestones

| Milestone | Outcome | Exit criteria |
|---|---|---|
| M0: Foundations | Repos, license, docs, board | Repos created with security settings; this doc and README committed; project board and milestones created |
| M1: Skeleton and data foundation | App skeleton, schema, and Strava ingestion | Django API, React shell, login, Docker Compose, and CI run; schema migrates cleanly; Strava OAuth works; history backfilled; a new activity arrives automatically |
| M2: Mile tracking | Mileage views | Weekly and monthly mileage and long-run views render from real data |
| M3: Race and plan model | Plans stored and editable | A race and a multi-week plan can be created and edited in the web interface |
| M4: Planned vs. actual | Comparison view | A plan shows planned vs. actual per week and overall progress |
| M5: Release | Public v0.1.0 | Docs and sample data allow a clean install; tagged release published |
| M6: Garmin spike | Questions answered | Findings in section 4 are confirmed against real responses from a live account: activity JSON fields, VO2 max content, resting heart rate source, history depth, any update filters, and rate limit behavior |
| M7: Garmin wellness sync | Daily wellness stored | Sleep, HRV, stress, and body battery stored by date from a manual run |
| M8: Event-driven pulls | Triggers working | Morning window, Strava-activity trigger, safety net, and key-expiry warning all run through the queue |
| M9: Training load and effect (v0.3) | Per-activity metrics stored; optional own estimates | Verified Garmin activity metrics stored and linked to activities; any Nightmile-computed readiness or load score is documented and labeled as an estimate |
| M10: Gear mileage (v0.3) | Shoe mileage views | Mileage per pair of shoes from Strava gear data |

The spike (M6) can start at any point after M1 and should finish before M7 begins.

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Strava API limits or terms change | Review the current API agreement and rate limits before building ingestion; make backfill resumable and rate-aware |
| Garmin Personal API does not return the wanted metrics | Time-boxed spike (M6) before committing to v0.2 scope; treat every Garmin metric as optional so a missing one shows as empty instead of breaking a view |
| Training status, readiness, recovery time, and race predictions are not exposed | Do not promise them; offer clearly labeled Nightmile-computed estimates from HRV, sleep, stress, and heart rate where useful |
| Undocumented Garmin web endpoints change or disappear | Use only documented Personal API endpoints; do not depend on web-session endpoints |
| Garmin data arrives late or the watch has not synced | Retries, a safety-net re-fetch of recent days, and a manual sync |
| Garmin key expires unnoticed | Track expiry; warn ahead of time on the dashboard or by notification |
| Misuse as a hosted multi-user service | State the personal-use limitation in the README and docs |
| Webhook endpoint exposes the home network | Make webhooks optional; document hardening (validation, minimal exposure, tunnel or reverse proxy) |
| Personal data or secrets leak into the public repo | Keep real data and config in a separate private repo; `.gitignore` and `.env.example` from the first commit; secret scanning and push protection; gitleaks pre-commit |
| GPS tracks reveal home location | Use synthetic sample data only; add a privacy-zone option on the roadmap |
| Scope creep | Hold the non-goals list; add new ideas to the "later" list, not the milestone |
| Two codebases and a front end learning curve slow progress | Build the API first with the Django admin as scaffolding; work in vertical slices (database, API, and screen for one feature at a time); keep v0.1 to a handful of screens |

## 10. Security and privacy principles

- Secrets (Strava credentials, the Garmin API key) live only in a local `.env` file or secret store and are never committed.
- The Garmin key is treated like a password: shown once by Garmin, stored securely, rotated before expiry.
- The public repository contains code, schema, docs, and synthetic sample data only.
- A separate private repository holds personal plans, imports, and deployment configuration.
- Secret scanning and push protection are enabled before the first real commit.
- `main` is protected and changes go through pull requests, even for a solo maintainer.
- The web app requires login. The front end and API are served from the same origin using session cookies with CSRF protection, so no login tokens live in browser storage.

## 11. How the work is managed

- **Tracking:** GitHub issues grouped by milestone, with a GitHub Project board.
- **Issue shape:** an action-style title, a short goal, and acceptance criteria as a checklist. Aim for issues that fit in one or two working sessions.
- **Labels:** `type: feature | chore | docs | bug | spike` and `area: ingestion | schema | api | frontend | planner | infra`.
- **Board fields:** Status, Priority, Size, and Iteration.
- **Cadence:** a short weekly planning pass and a written retrospective at the end of each milestone, saved in `docs/phases/`.
- **AI assistance:** Claude is used for brainstorming, research, and drafting. Claims about third-party services are verified against official documentation or real responses, and AI-assisted code goes through the same review and tests as any other change.

## 12. Decision log

| Decision | Status | Notes |
|---|---|---|
| Project name: Nightmile | Accepted | Other unrelated projects share the name; a descriptive tagline and repo topics keep this one distinct |
| License: Apache-2.0 | Accepted | Permissive, with an explicit patent grant |
| Public app repo plus private instance repo | Accepted | Code is public; personal data and deployment config stay private |
| v0.1 scope: mile tracking and race planning | Accepted | Everything else is deferred |
| Planning with GitHub Projects | Accepted | Also an exercise in project planning |
| Strava for activities; Garmin only for Garmin-exclusive metrics | Accepted | Each source optional, one clear job each |
| Garmin pulls: morning sleep check window plus Strava-triggered pulls | Accepted | Window default 06:00 to 09:00 local; configurable |
| Strava detection by light polling by default, webhooks optional | Proposed | Avoids requiring a public endpoint |
| Job queue and single sync worker | Proposed | Debounce, retries, central rate limiting |
| Store distances in meters and durations in seconds | Proposed | Units are a display setting |
| PostgreSQL for storage | Proposed | |
| In-app charts in the React app; Grafana optional for deeper trends | Proposed | Replaces the earlier Grafana-first plan |
| Python and Django backend | Accepted | Garmin publishes an official Apache-2.0 Python client (Python 3.12 or newer) that can be a dependency or reference |
| Web interface for editing plans, no developer-mode workflow | Accepted | Plans are not defined by files |
| Django API with a React + TypeScript front end | Accepted | Chosen over server-rendered HTMX for richer interaction such as a drag-and-drop week board |
| Front end and API served from the same origin with session auth and CSRF | Proposed | Avoids CORS and browser-stored tokens |
| Monorepo with `backend/` and `frontend/` folders | Proposed | One Docker Compose setup and one CI pipeline |
| Vite and TypeScript for front end tooling | Proposed | |
| Do not promise training status, readiness, recovery time, or race predictions from Garmin | Proposed | Not exposed by the Personal API |
| Optional Nightmile-computed readiness and load, clearly labeled as estimates | Proposed | Built from inputs the API does expose |
| API layer: Django Ninja | Accepted | Chosen after a spike comparing it with Django REST Framework. Both met the needs (session login, CSRF, validation, typed schema). Ninja has a built-in OpenAPI schema, separate input and output types, and fewer dependencies. Trade-off: Ninja needs an explicit function per endpoint, where DRF ViewSets generate standard CRUD from a serializer and queryset. Findings are in my private notes |
| Front end component and chart libraries | Open | Decide in M1 |

## 13. Open questions

1. Which of the medium-confidence rows in the coverage table hold up against real responses, and how far back does history go?
2. Does the API offer an "updated since" filter or any documented rate limits? (Sleep completion is covered by `sleepWindowConfirmationType`; its terminal values still need confirming on a live account.)
3. Should history before Strava be imported from a spreadsheet, or is Strava history enough?
4. Which component library and chart library should the React app use?
5. How should plan weeks handle different start days?

## 14. Phase 0 exit checklist

- [ ] Public and private repos created
- [ ] Secret scanning, push protection, and branch protection enabled
- [ ] `.gitignore`, `.env.example`, `SECURITY.md`, and `LICENSE` committed
- [ ] README and this document committed via pull request
- [ ] GitHub Project board created and linked to the repo
- [ ] Labels and milestones M0 to M10 created
- [ ] M0 and M1 issues written with acceptance criteria
- [ ] Short Phase 0 retrospective written