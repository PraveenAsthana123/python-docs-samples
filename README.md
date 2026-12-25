# python-docs-samples

> Purpose: NOT DOCUMENTED in package.json. Add a one-line description.

> Generated from the repository code on 2026-12-24. Facts only; items marked NOT DOCUMENTED / NOT RUN were not found or not executed.

## At a glance

| Item | Status |
|---|---|
| Pages found | 0 |
| API routes found | 0 |
| Database | none detected |
| Local AI (Ollama) referenced in code | no |
| Tests present | NO TESTS FOUND |
| CI workflow | no |
| Dockerfile | no |
| Lockfile | NO LOCKFILE |
| Install + build (this audit) | NOT RUN (no package.json) |
| Tailwind in dependencies | no |

## Technology stack


Full table with runtime, CI and schema: [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Architecture

Context and container views: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Role views (solution, enterprise, security, GRC, strategy): [docs/architecture/](docs/architecture/).

### Request flow

```mermaid
flowchart LR
  B[Browser] --> P[Next.js page] --> R[API route]
```

More: [docs/FLOWCHARTS.md](docs/FLOWCHARTS.md) and [docs/SEQUENCE_DIAGRAMS.md](docs/SEQUENCE_DIAGRAMS.md).

## Run it

```bash
npm install
```

Default URL: NOT DOCUMENTED (no -p in scripts)

## Configuration

Environment variable names read by the code (copy `.env.example`, fill values yourself; never commit secrets):

- `API_KEY`
- `APPLICATION_ID`
- `BIGTABLE_CLUSTER`
- `CLOUDSQL_CONNECTION_NAME`
- `CLOUDSQL_PASSWORD`
- `CLOUDSQL_USER`
- `CLOUD_KMS_KEY`
- `CLOUD_SQL_CONNECTION_NAME`
- `CLOUD_SQL_DATABASE_NAME`
- `CLOUD_SQL_INSTANCE_NAME`
- `CLOUD_SQL_PASSWORD`
- `CLOUD_SQL_USERNAME`
- `CLOUD_STORAGE_BUCKET`
- `COMPOSER_ENVIRONMENT`
- `COMPOSER_LOCATION`
- `CURRENT_VERSION_ID`
- `DB_NAME`
- `DB_PASS`
- `DB_USER`
- `FIRESTORE_PROJECT`
- `FOO`
- `GAE_ENV`
- `GAE_INSTANCE`
- `GAE_LONG_APP_ID`
- `GAE_MODULE_INSTANCE`
- `GAE_ROOT`
- `GA_TRACKING_ID`
- `GCLOUD_PROJECT`
- `GCP_PROJECT`
- `GOOGLE_APPLICATION_CREDENTIALS`
- `GOOGLE_CLIENT_SECRETS`
- `GOOGLE_CLOUD_PROJECT`
- `KUBECONFIG`
- `MAILGUN_API_KEY`
- `MAILGUN_DOMAIN_NAME`
- `MAILJET_API_KEY`
- `MAILJET_API_SECRET`
- `MAILJET_SENDER`
- `MEMCACHE_PASSWORD`
- `MEMCACHE_SERVER`
- `MEMCACHE_USERNAME`
- `MY_CONFIG_SETTING`
- `OAUTHLIB_INSECURE_TRANSPORT`
- `PROJECT_ID`
- `PUBSUB_TOPIC`
- `PUBSUB_VERIFICATION_TOKEN`
- `REDISHOST`
- `REDISPORT`
- `REDIS_HOST`
- `REDIS_PASSWORD`
- `REDIS_PORT`
- `REGION_NAME`
- `REQUEST_LOG_ID`
- `SENDGRID_API_KEY`
- `SENDGRID_SENDER`
- `SPANNER_DATABASE`
- `SPANNER_INSTANCE`
- `SQLALCHEMY_DATABASE_URI`
- `TWILIO_ACCOUNT_SID`
- `TWILIO_AUTH_TOKEN`
- `TWILIO_NUMBER`

## Pages


## API routes

None found.

## Known gaps

- No tests found.
- No lockfile: builds are not reproducible.
- No CI workflow.
- Security review, load test and accessibility audit: NOT RUN.

## License

Private repository. No licence granted.
