# Frontend

The Nightmile web app, built with React and TypeScript.

**Status: not started.** This folder is a placeholder until the app shell is added (milestone M1).

## What will live here

- A Vite, React, and TypeScript project
- Pages for the dashboard, plan editor, races, activities, and settings
- In-app charts for mileage and planned vs. actual
- Front-end tests

## Notes

- The app talks to the Django API in `backend/`. In production both are served from the same origin, so login uses session cookies and no tokens live in browser storage.
- The component library and chart library have not been chosen yet. They are tracked as open items in the decision log in `docs/phases/00-planning.md`.

Setup and run instructions will be added when the project is scaffolded.
