# CI/CD

Two GitHub Actions workflows handle continuous integration and continuous deployment. Workflows live in `.github/workflows/`.

---

## CI (`ci.yml`)

Triggers on every push and pull request to `main` or `development`.

Runs two parallel jobs:

### Frontend Checks

1. Install dependencies (`npm ci`)
2. Run tests (`npm run test`)
3. Lint (`npm run lint`)
4. Build (`npm run build`)

### Backend Checks

1. Install dependencies (`npm ci`)
2. Run tests (`npm run test`)
3. Build (`npm run build`)

The CI job has no database access — tests use mocked Prisma clients. **Never add migration steps to CI.**

Concurrent runs for the same ref are cancelled (`cancel-in-progress: true`) to avoid wasting runner minutes on stale pushes.

---

## CD (`cd.yml`)

Triggers on every push to `main` or `development`, and supports manual dispatch (`workflow_dispatch`).

### Build and package job

Runs first regardless of branch:

1. Install and build frontend
2. Install and build backend
3. Run frontend tests
4. Run backend tests
5. Upload `backend/dist` as a build artifact

If tests or builds fail here, no deploy jobs run.

### Deploy development job

Runs only on pushes to `development`. Requires the `build-and-package` job to succeed.

1. `curl -X POST $FRONTEND_DEPLOY_HOOK_URL_DEV` — triggers Vercel frontend deploy
2. `curl -X POST $BACKEND_DEPLOY_HOOK_URL_DEV` — triggers Vercel backend deploy
3. Health-check `$FRONTEND_HEALTHCHECK_URL_DEV`
4. Health-check `$BACKEND_HEALTHCHECK_URL_DEV`

### Deploy production job

Runs only on pushes to `main`. Same structure as development but uses `*_PROD` secrets.

---

## GitHub Secrets

| Secret | Used by |
|---|---|
| `FRONTEND_DEPLOY_HOOK_URL_DEV` | CD: trigger frontend dev deploy |
| `BACKEND_DEPLOY_HOOK_URL_DEV` | CD: trigger backend dev deploy |
| `FRONTEND_HEALTHCHECK_URL_DEV` | CD: verify frontend dev deployment |
| `BACKEND_HEALTHCHECK_URL_DEV` | CD: verify backend dev deployment |
| `FRONTEND_DEPLOY_HOOK_URL_PROD` | CD: trigger frontend prod deploy |
| `BACKEND_DEPLOY_HOOK_URL_PROD` | CD: trigger backend prod deploy |
| `FRONTEND_HEALTHCHECK_URL_PROD` | CD: verify frontend prod deployment |
| `BACKEND_HEALTHCHECK_URL_PROD` | CD: verify backend prod deployment |

Deploy hook URLs and health-check URLs come from the Vercel project settings. All steps that use these secrets are guarded: if the secret is empty, the step is skipped rather than failing the workflow.

---

## Database migrations

Migrations are **not** run in CI or CD. Run them manually from your local machine before deploying schema changes:

```bash
cd backend
npx prisma migrate deploy
```

Reasons:
- GitHub Actions runners cannot reach the Neon database (port 5432 is blocked)
- Vercel build containers cannot reach port 5432 either (only runtime serverless functions can)
- Running migrations in deploy hooks risks partial deploys if the migration fails mid-flight

After a schema change:
1. Run `npx prisma migrate dev --name describe_your_change` locally
2. Run `npx prisma generate` locally
3. Push the generated migration files with your code change
4. Deploy — then run `npx prisma migrate deploy` against production

---

## Delivery service

The delivery service is deployed separately and is not included in the current CD workflow. Deploy it manually via the Vercel CLI or its own deploy hook if needed.
