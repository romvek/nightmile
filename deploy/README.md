# Deploy

Docker Compose files and deployment notes for running Nightmile.

**Status: not started.** This folder is a placeholder until the Compose setup is added (milestone M1).

## What will live here

- A `docker-compose.yml` that runs the database, the backend, and the worker
- Generic, documented defaults that anyone can reuse

## What does not live here

Anything specific to one person's server stays out of this public repo:

- Real settings and credentials. These belong in a local `.env` file, which git ignores.
- Machine-specific overrides. A local `compose.override.yml` is also ignored by git.
- Provisioning for a particular home server.

The configuration variables are documented in `.env.example` at the repo root.
