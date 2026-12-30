# Nightmile

**Self-hosted mile tracking and race planning for runners.**

> **Status: Phase 0 (planning).** Nothing runs yet. This README describes what Nightmile is meant to become. See [`docs/phases/00-planning.md`](docs/phases/00-planning.md) for the full plan.

## Why Nightmile?

Nightmile started as a personal problem: planning a race build in a spreadsheet while logging actual runs somewhere else. Copying a plan for every training cycle, keeping planned and actual miles in sync, and getting a clear picture of how a build is going all take manual work.

Existing tools tend to do one half of the job. Some give you analytics on what you already ran, and some are hosted services that hold your data. Nightmile aims to cover both halves in one self-hosted app: **track the miles you run, and plan the races you are building toward.**

## Roadmap at a glance

| Release | Focus |
|---|---|
| **v0.1** | Mile tracking and race planning, with activities from Strava |
| **v0.2** | Daily wellness data from Garmin: sleep, HRV, stress, body battery |
| **v0.3** | Per-activity Garmin training load and training effect (best effort), and shoe/gear mileage |

### What v0.1 will do

- **Import your run history** from Strava
- **Track mileage:** weekly and monthly totals, long-run trends
- **Plan races:** define a race and a plan of training weeks with planned mileage
- **Compare planned vs. actual** mileage for each week of a plan
- **Edit plans and see results** in a web interface with in-app charts

### What it will not do (yet)

- Structured interval workouts and sending workouts to a watch
- Strength training logs
- Race time predictions and automatic plan generation
- Multi-user or hosted deployments (see [Garmin](#garmin) below)

## Data sources

Each source is optional and does one job. Neither is required to use the other.

### Strava

The source of activities: runs, laps, and gear. Nightmile checks for new activities by polling Strava lightly by default. Strava webhooks are planned as an optional upgrade for people who can expose a public endpoint.

### Garmin

The source of data only Garmin has, planned for v0.2 and later: sleep, HRV, stress, body battery, and where available, per-activity training load and training effect. Nightmile uses Garmin's official **Personal API**, which means:

- You create **your own API key** in Garmin Connect. Nightmile never sees your Garmin password.
- The Personal API is intended for individuals accessing their own data. **Hosting Nightmile as a service for other people is not a supported use.**
- Keys expire (you choose 30 days to one year), so Nightmile will warn you before yours does.
- The API is pull-only, so Nightmile fetches data in two ways: a morning check that looks for the night's sleep data within a configurable window, and pulls triggered when a new Strava activity arrives.

Some Garmin metrics are not exposed by the Personal API, including training status, training readiness, recovery time, and race predictions. Nightmile will not promise them. Where it offers its own estimates (for example a readiness score built from HRV, sleep, and stress), they will be clearly labeled as Nightmile's calculation, not Garmin's. Coverage is based on Garmin's documentation and community reports and is still being verified against real responses. See the planning document.

## Repository layout

| Folder | Purpose |
|---|---|
| [`backend/`](backend/README.md) | Django API and sync worker |
| [`frontend/`](frontend/README.md) | React and TypeScript web app |
| [`deploy/`](deploy/README.md) | Docker Compose and deployment notes |
| [`docs/`](docs/phases/00-planning.md) | Planning documents and phase write-ups |

These folders are placeholders for now. They fill in as the milestones are completed.

## Planned architecture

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

Planned stack: Python and Django for the API and sync worker, PostgreSQL, and a React + TypeScript web app. Grafana is an optional extra for deeper trends. Details may still change.

## Privacy

Nightmile is self-hosted, so your training data stays on your own hardware. This repository will never contain real activity data, GPS tracks, or credentials:

- Secrets (Strava credentials, your Garmin API key) belong in a local `.env` file, which is git-ignored. `.env.example` shows the shape.
- Sample data in this repo is synthetic.
- GPS tracks can reveal where you live. A privacy-zone option for trimming points near a home location is on the roadmap.

## Getting started

Not available yet. Installation and setup instructions will appear here once the first milestone ships.

## How this project is built

I'm building Nightmile with help from Claude, Anthropic's AI assistant. I use it to brainstorm, to research third-party APIs, and to draft documentation, including the planning documents in this repository, which I review and edit. Any code written with AI assistance goes through the same review and testing as everything else, and I'm responsible for what gets merged.

AI can be wrong, so claims about Strava, Garmin, and other services are checked against official documentation and real responses before the project relies on them.

## Contributing

Contributions and ideas are welcome once the foundations are in place. Until then, feel free to open an issue with feedback on the plan. A `CONTRIBUTING.md` will follow in a later milestone.

To report a security problem, see [`SECURITY.md`](SECURITY.md).

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

## Disclaimer

Nightmile is an independent project. It is not affiliated with, endorsed by, or sponsored by Strava or Garmin. All product names and trademarks belong to their respective owners.
