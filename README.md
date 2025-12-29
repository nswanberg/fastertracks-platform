# Fastertracks Platform

Monorepo for Fastertracks services: viewer (www.fastertracks.com) and admin interface (admin.fastertracks.com).

## Structure

- `shared/` — Shared utilities, database schemas, types
- `default/` — Viewer service (Flask, Python)
- `admin/` — Admin service (Node.js, Express)

## Deployment

Each service deploys independently to Google App Engine:

```bash
gcloud app deploy default/app.yaml
gcloud app deploy admin/app.yaml
```

## Local Development

See README in each service directory for setup.
