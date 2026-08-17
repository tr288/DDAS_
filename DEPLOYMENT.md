# DevOps handoff

## Required services

| Component | Requirement |
|---|---|
| API | Render web service or any Python host; run `uvicorn app.main:app --host 0.0.0.0 --port $PORT` and route `/healthz`. |
| Database | PostgreSQL 15+ (Supabase supported). Use an SSL-enabled `postgresql+asyncpg://` URL. |
| File storage | Persistent volume mounted at `STORAGE_ROOT`. Render's ephemeral filesystem is not acceptable for production; use an S3-compatible storage adapter before multi-instance production. |
| Frontend | Vercel/React. Set its API base URL and WebSocket URL from the deployed API domain. |

## Environment variables

`DATABASE_URL`, `STORAGE_ROOT`, `MAX_UPLOAD_BYTES`, `CHECK_TTL_SECONDS`, `NEAR_DUPLICATE_THRESHOLD`, and `CORS_ORIGINS` are required. Start from `.env.example`. `CORS_ORIGINS` is a comma-separated allow-list; never use `*` with credentials.

For Supabase, use its direct Postgres connection string translated to SQLAlchemy's `postgresql+asyncpg://` scheme. Store it only in the host's encrypted environment configuration.

## Deployment sequence

1. Provision PostgreSQL and a persistent storage volume. Create a restricted database user.
2. Set environment variables, install `requirements.txt`, and deploy with the Uvicorn start command above.
3. Call `GET /healthz` and `GET /docs`; run one unique check/upload and one duplicate check from the deployed frontend origin.
4. Verify a WebSocket client receives `duplicate_detected` at `/api/v1/ws/alerts`.
5. Back up Postgres and file storage together. A database record without its object, or vice versa, must be alerted on and repaired.

## Scaling and operations

- The current `AlertHub` is in-process. For multiple API instances, replace it with Redis Pub/Sub or a managed WebSocket broker so alerts reach clients regardless of instance.
- The local filesystem adapter is intentionally single-instance. Use S3/Supabase Storage plus durable object keys before horizontal scaling.
- Run actual database migrations in CI/CD; `create_all()` is a local/demo bootstrap only. Add Alembic before the first shared deployment.
- Cap reverse-proxy request size to `MAX_UPLOAD_BYTES`, enforce TLS, and restrict database access by network policy.
- Monitor 5xx rate, upload duration, database pool exhaustion, storage free space, and orphaned storage objects.
