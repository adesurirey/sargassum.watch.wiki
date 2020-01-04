## Review
Heroku creates and seed a review app for every pull request
- Config is set in `app.json`
- **Any new environment variable should be referenced in `app.json`**
- `HOST` is automatically defined in a post deploy script configured in `app.json`
- Apps are migrated and seeded in release phase (see `release` process)

## Staging
Heroku deploys every change to `master` on staging
- Staging is migrated and seeded in release phase (see `release` process)

## Production
Use `scripts/to_production.sh` to promote staging to production
- Production is migrated in release phase (see `release` process)