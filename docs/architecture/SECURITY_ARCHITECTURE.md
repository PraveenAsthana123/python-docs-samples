# Security architecture

> Derived from this repository by static inspection on 2026-12-24. Heuristic, needs human triage. Nothing here is a certification, audit result or measured value; unknowns say NOT DOCUMENTED / NOT ASSESSED.

## Static findings

| Control | Finding |
|---|---|
| Authentication/session code present | True |
| Route guard middleware | False |
| Role/permission terms in code | True |
| Parameterised SQL seen ($1) | False |
| SQL built from template strings | False |
| Input validation library | True |
| Security headers configured | False |
| eval/dangerouslySetInnerHTML | False |
| Possible hardcoded secret | True |
| Personal-data columns in migrations | none seen |

## OWASP Top 10 (2021) coverage

All ten categories: NOT TESTED (no DAST/pen test run). Rows above are code heuristics only.

## Secrets

Environment variable names: API_KEY, APPLICATION_ID, BIGTABLE_CLUSTER, CLOUDSQL_CONNECTION_NAME, CLOUDSQL_PASSWORD, CLOUDSQL_USER, CLOUD_KMS_KEY, CLOUD_SQL_CONNECTION_NAME, CLOUD_SQL_DATABASE_NAME, CLOUD_SQL_INSTANCE_NAME, CLOUD_SQL_PASSWORD, CLOUD_SQL_USERNAME, CLOUD_STORAGE_BUCKET, COMPOSER_ENVIRONMENT, COMPOSER_LOCATION, CURRENT_VERSION_ID, DB_NAME, DB_PASS, DB_USER, FIRESTORE_PROJECT, FOO, GAE_ENV, GAE_INSTANCE, GAE_LONG_APP_ID, GAE_MODULE_INSTANCE, GAE_ROOT, GA_TRACKING_ID, GCLOUD_PROJECT, GCP_PROJECT, GOOGLE_APPLICATION_CREDENTIALS, GOOGLE_CLIENT_SECRETS, GOOGLE_CLOUD_PROJECT, KUBECONFIG, MAILGUN_API_KEY, MAILGUN_DOMAIN_NAME, MAILJET_API_KEY, MAILJET_API_SECRET, MAILJET_SENDER, MEMCACHE_PASSWORD, MEMCACHE_SERVER, MEMCACHE_USERNAME, MY_CONFIG_SETTING, OAUTHLIB_INSECURE_TRANSPORT, PROJECT_ID, PUBSUB_TOPIC, PUBSUB_VERIFICATION_TOKEN, REDISHOST, REDISPORT, REDIS_HOST, REDIS_PASSWORD, REDIS_PORT, REGION_NAME, REQUEST_LOG_ID, SENDGRID_API_KEY, SENDGRID_SENDER, SPANNER_DATABASE, SPANNER_INSTANCE, SQLALCHEMY_DATABASE_URI, TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_NUMBER. Values must never be committed.

## Open security work

- No security headers in next.config
- No middleware route guard found
- Possible hardcoded secret (triage)
