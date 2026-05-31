# Daily Routine Tracker Design

This folder contains the v1 design for the daily routine tracker web app.

## Goal

Build a local-first daily routine tracker. Version 1 focuses on one user or a small number of local profiles, stores all data in browser `localStorage`, and uses a web-app structure that can later evolve into real authentication, a backend database, and deployment on a Linux VM.

## Documents

- [Architecture](architecture.md)
- [Data And Storage](data-and-storage.md)
- [Behavior](behavior.md)
- [UI Direction](ui-direction.md)
- [Testing And Quality](testing-and-quality.md)
- [Future Deployment](future-deployment.md)

## Selected Stack

- Python Flask for routing and page delivery.
- Jinja templates for HTML.
- Plain CSS for styling.
- Plain JavaScript for client-side state, localStorage persistence, habit interactions, and calendar behavior.
- Browser `localStorage` for all v1 data.

No backend database is used in v1. Future migration target is SQLite first for a simple VM deployment, then PostgreSQL if the app becomes public and needs stronger multi-user support.

## Out Of Scope For V1

- Real backend authentication.
- Backend database.
- Sync across devices.
- Password recovery.
- Public multi-user deployment.
- Analytics or charts beyond basic completion history.
- Export/import backup, unless added as a later enhancement.
