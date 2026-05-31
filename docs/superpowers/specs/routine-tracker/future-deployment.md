# Future Deployment

Deployment is not part of v1 implementation, but the design should keep a clean path open.

## Local First

For v1, Flask serves pages and static assets. Browser `localStorage` owns application data.

## Vagrant VM Path

The intended future deployment path is:

```text
Host machine
  Vagrant
    Ubuntu VM
      Python
      Flask app
      Gunicorn
      Nginx
```

In this stage, the VM can serve the app while data still lives in the browser.

## Real Account Path

When real multi-user accounts are needed:

1. Add Flask sessions.
2. Move data from localStorage to SQLite.
3. Add migration/export support if existing local users need to preserve data.
4. Move from SQLite to PostgreSQL if public usage or concurrency requires it.
