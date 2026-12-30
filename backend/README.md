# Backend

The Nightmile API and sync worker, written in Python with Django and PostgreSQL.

**Status: not started.** This folder is a placeholder until the Django scaffold is added (milestone M1).

## What will live here

- The Django project and its settings, read from environment variables (see `.env.example` at the repo root)
- The JSON API used by the web app, with session login
- Models and migrations for activities, races, plans, and sync history
- The sync worker that pulls data from Strava (and, from v0.2, Garmin)
- Backend tests

## Requirements

- Python 3.12 or newer (the official Garmin client needs it)
- PostgreSQL, provided by Docker Compose in `deploy/`

Setup and run instructions will be added when the project is scaffolded.

See `docs/phases/00-planning.md` for the architecture and decisions behind this folder.
