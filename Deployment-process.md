## Review
Heroku creates and seed a review app for every pull request.
- Config is set in `app.json`
- **Any new environment variable should be referenced in `app.json`**

## Staging
Heroku deploys every change to `master` on staging

## Production
Use `scripts/to_production.sh` to promote staging to production