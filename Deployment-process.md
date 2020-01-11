## Review
Heroku creates and seed a review app for every pull request
- Config is set in `app.json`
- **Any new environment variable should be referenced in `app.json`**
- Apps are always migrated in release phase (see `release` process)
- Apps are seeded in first release phase (see `release` process)
  - You can set back `SEEDED` env to `false` if you want the next release to seed again
- `HOST` is automatically defined in a post deploy script configured in `app.json`

## Staging
Heroku deploys every change to `master` on staging
- Staging is always migrated in release phase (see `release` process)
- Staging is not seeded, you should do it yourself if needed

## Production
Use `scripts/to_production.sh` to promote staging to production
- Production is always migrated in release phase (see `release` process)