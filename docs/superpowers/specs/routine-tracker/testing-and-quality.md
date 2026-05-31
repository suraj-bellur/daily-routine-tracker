# Testing And Quality

Include unit tests where practical.

## Python Tests

- Flask routes render successfully.
- Auth pages and app pages are reachable.
- Protected pages redirect when no session is present if server-side guard logic exists.

## JavaScript Tests

- localStorage schema initialization.
- user create/read/login/logout helpers.
- habit add/edit/soft-delete helpers.
- completion save/read by date.
- label snapshots survive habit/detail rename or delete.
- date formatting utilities.

## Manual Browser Verification

- Signup, login, logout.
- Dashboard check/uncheck today habits.
- Add, edit, delete habits.
- Optional detail/progression entry.
- History calendar date selection.
- Past-date correction.
- Mobile responsive layout.
- localStorage reset/recovery behavior.

## Code Quality Checks

Quality gates before calling v1 complete:

- Flask app starts locally without errors.
- Python tests pass with `pytest`.
- Python linting passes with `ruff check .`.
- JavaScript storage, date, habit, and completion helpers have focused tests where practical.
- Main browser flows run without console errors.
- Dashboard and history work after page refresh.
- localStorage data survives refresh.
- localStorage reset/recovery path works.
- Desktop and mobile layouts are manually verified.
- Files stay small and focused: routes, templates, storage helpers, auth helpers, habit helpers, and calendar helpers should not collapse into one large script.

Formatting should use project commands once configured. If both Ruff formatting and Black are available, use one consistently rather than mixing formatters.
