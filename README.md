# Daily Routine Tracker

A local-first daily routine tracker web app planned around Flask, plain HTML/CSS/JavaScript, and browser `localStorage`.

Version 1 focuses on:

- Local/mock accounts.
- Daily habit checkboxes.
- Add, edit, and soft-delete habits.
- Optional habit details and progression notes.
- Calendar history with selected-date details.
- Dark cyberpunk productivity UI.
- Unit tests and quality checks where practical.

## Current Status

The project is in the Superpowers design/spec phase. Implementation has not started yet.

## Design Docs

The v1 design is split into focused docs:

- [Architecture](docs/superpowers/specs/routine-tracker/architecture.md)
- [Data And Storage](docs/superpowers/specs/routine-tracker/data-and-storage.md)
- [Behavior](docs/superpowers/specs/routine-tracker/behavior.md)
- [UI Direction](docs/superpowers/specs/routine-tracker/ui-direction.md)
- [Testing And Quality](docs/superpowers/specs/routine-tracker/testing-and-quality.md)
- [Future Deployment](docs/superpowers/specs/routine-tracker/future-deployment.md)

## Planned Stack

- Python Flask
- Jinja templates
- Plain CSS
- Plain JavaScript
- Browser `localStorage` for v1 persistence

Future deployment target: Linux VM using Vagrant, Gunicorn, and Nginx.
