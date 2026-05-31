# Architecture

## Application Routes

- `/`: public landing page with app name, short intro, preview, Get Started, and Sign In actions.
- `/login`: local/mock login screen.
- `/signup`: local/mock account creation screen.
- `/app`: logged-in dashboard for today's habits.
- `/history`: logged-in calendar history and selected-date details.

The landing page is public. Login and signup create or restore a local browser session. Logged-in users should land on `/app`.

## Template Structure

Templates should be organized for growth:

```text
templates/
  base.html
  partials/
    nav.html
    flash.html
    habit_form.html
    habit_list.html
    calendar.html
  pages/
    landing.html
    login.html
    signup.html
    dashboard.html
    history.html
```

Shared layout and repeated UI belong in partials. Page-specific content belongs in page templates. Future features such as settings, reports, or profile pages should add new routes, templates, and small JavaScript modules instead of expanding one large template.

## Frontend Structure

```text
static/
  css/styles.css
  js/storage.js
  js/auth.js
  js/habits.js
  js/calendar.js
  js/app.js
```

Responsibilities:

- `storage.js`: localStorage read/write, schema defaults, corruption recovery.
- `auth.js`: local signup, login, logout, session handling.
- `habits.js`: habit CRUD, completion updates, detail/progression handling.
- `calendar.js`: date formatting, month rendering, selected-date history data.
- `app.js`: page initialization and event binding.

## User Flow

```text
Landing -> Signup -> Dashboard
Landing -> Login -> Dashboard
Dashboard -> History
Dashboard/History -> Logout -> Login
```

The dashboard focuses on today's routine. History is used for review and correction of previous dates.
