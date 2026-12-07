# Configuration and local development

## Run without paid providers or external data stores

From the repository root, with a supported local Node.js release and npm:

```bash
npm ci
npm --prefix server ci --install-strategy=nested
npm --prefix client ci
NODE_ENV=development LLM_PROVIDER=local EMBEDDING_PROVIDER=hash npm run dev
```

Open `http://localhost:5173`. The Vite proxy forwards requests to the API on port 4000.
For this profile, leave `DATABASE_URL`, individual `POSTGRES_*` settings and `CHROMA_URL` unset.
The application uses in-memory storage and deterministic answers and quizzes. Restarting the server clears the demo account and progress. If npm reports missing esbuild lockfile entries for the server, the local review used `npm --prefix server install --no-package-lock` as a workaround. It can resolve dependencies differently from CI, so keep that distinction when reporting test results.

## Run with PostgreSQL and ChromaDB

Use [the development Compose file](../docker-compose.dev.yml) for the backing services. Copy the root [.env.example](../.env.example) to `.env` for root commands. Make the same settings available to the API and migration process, for example by exporting them in the shell before running npm. The server scripts run with `server/` as their working directory, so a root env file alone may not load there. Then apply SQL migrations and start the application.

```bash
docker compose -f docker-compose.dev.yml up -d postgres chroma
npm run migrate
npm run dev
npm run ingest -- --path ./path-to-training-documents --module "Quality Control"
```

Set the same `EMBEDDING_PROVIDER` for ingestion and query. Ingestion into an in-memory store runs in the CLI process and disappears when that process exits. Use ChromaDB when you want indexed content to persist from the ingestion command into the running app.

## Checks

Run `npm test`, `npm run lint` and `npm run build` against the configured local toolchain. See the [evaluation guide](EVALUATION.md) for the deterministic AI regression checks.

## Environment Variables

Use:
- `.env.example` for local development
- `.env.production.example` for Docker/VPS deployment
- `client/.env.production.example` for frontend API base (`VITE_API_BASE=/api`)

The repository templates reference retired Gemini model names. Before provider-backed use, set `GEMINI_MODEL` to a supported model and verify it with your provider account. See the [Gemini API changelog](https://aistudio.google.com/docs/changelog#09-29-2025) and [model deprecations](https://aistudio.google.com/docs/deprecations).

Important variables:
- `JWT_SECRET` (production requires strong secret, minimum 32 chars)
- `CORS_ORIGIN`, `CLIENT_URL`
- `GEMINI_API_KEY` and/or `OPENAI_API_KEY`
- `LLM_PROVIDER` (`gemini` for minimum paid-provider spend, `local` to disable paid LLM calls, `auto` to allow provider fallback)
- `GEMINI_MODEL`, `OPENAI_CHAT_MODEL`, `LLM_TEMPERATURE`
- `DATABASE_URL` (required in production)
- `DATABASE_POOL_MAX`, `DATABASE_IDLE_TIMEOUT_MS`, `DATABASE_CONNECTION_TIMEOUT_MS`
- `CHROMA_URL` (required in production)
- `EMBEDDING_PROVIDER` (`hash` for minimum cost, `openai` for stronger semantic retrieval, `auto` to use OpenAI when a key is present)
- `OPENAI_EMBEDDING_MODEL` (default `text-embedding-3-small`)
- `EMBEDDING_BATCH_SIZE`, `EMBEDDING_CACHE_MAX_ENTRIES`
- `RAG_TOP_K`, `RAG_MAX_TOP_K`, `RAG_MIN_SCORE`
- `RAG_MAX_CONTEXT_CHARS`
- `RAG_REQUIRE_CONTEXT` (when true, skips model calls if retrieval has no context)
- `LLM_MAX_OUTPUT_TOKENS`
- `LLM_TIMEOUT_MS`
- `RETRY_JITTER_RATIO`
- `LLM_RETRY_MAX_ATTEMPTS`, `LLM_RETRY_BASE_DELAY_MS`, `LLM_RETRY_MAX_DELAY_MS`
- `LLM_CIRCUIT_FAILURE_THRESHOLD`, `LLM_CIRCUIT_OPEN_MS`
- `VECTOR_RETRY_MAX_ATTEMPTS`, `VECTOR_RETRY_BASE_DELAY_MS`, `VECTOR_RETRY_MAX_DELAY_MS`
- `VECTOR_CIRCUIT_FAILURE_THRESHOLD`, `VECTOR_CIRCUIT_OPEN_MS`
- `DATA_RETENTION_DAYS`
- `OTEL_EXPORTER_MODE` (`none`, `console`, `otlp`)
- `OTEL_SERVICE_NAME`, `OTEL_SERVICE_VERSION`
- `OTEL_EXPORTER_OTLP_ENDPOINT` (shared endpoint; `/v1/traces` and `/v1/metrics` inferred)
- `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` (optional per-signal override)
- `OTEL_EXPORTER_OTLP_HEADERS` (comma-separated `key=value` pairs)
- `OTEL_METRIC_EXPORT_INTERVAL_MS`, `OTEL_METRIC_EXPORT_TIMEOUT_MS`
- `LOG_HTTP_REQUESTS`, `OBSERVABILITY_SUMMARY_LOGS`
- `RETENTION_JOB_AUTH_TOKEN` (optional shared-token auth for `/api/internal/retention/run`)
- `RETENTION_JOB_OIDC_AUDIENCE` (recommended for Cloud Scheduler OIDC auth; should be the HTTPS endpoint URL)
- `RETENTION_JOB_ALLOWED_SERVICE_ACCOUNTS` (comma-separated allowlist for scheduler caller identities)
- `RETENTION_JOB_EDGE_SHARED_KEY` (optional additional shared-key header check for `/api/internal/retention/run`)
- `AUTH_SMOKE_RETRY_BASE_MS`, `AUTH_SMOKE_RETRY_MAX_MS`, `AUTH_SMOKE_MAX_ATTEMPTS` (auth smoke retry tuning for transient warmup failures in CI deploy checks)

For the lowest-cost production posture, use the defaults in `.env.production.example` and see `docs/COST_MINIMIZATION.md`.

## Scripts

- `npm run dev` run server + client
- `npm run build` build server + client
- `npm run test` run server tests
- `npm run lint` lint server + client
- `npm run migrate` apply versioned SQL migrations from `server/drizzle`
- `npm --prefix server run migrate:status` show applied vs pending migrations
- `npm run ingest` ingest training docs
- `npm run eval:rag` run RAG eval script
- `npm run eval:rag:ci` CI wrapper for the RAG eval baseline
- `npm run retention` run retention purge workflow
- `bash scripts/prod/gcp/install-ops-agent.sh <instance> <zone>` install/configure Ops Agent on a GCE VM
- `bash scripts/prod/gcp/setup-monitoring.sh <host> <instance> <zone> [notification-channel-ids]` create uptime, VM alerts, logs-based API request metrics, SLO-burn alerts, and an API overview dashboard
- `bash scripts/prod/gcp/setup-retention-scheduler.sh <job-name> <service-url> [location] [schedule] [time-zone] [days] [service-account]` create/update scheduler retention job (OIDC requires `https://` target; injects edge marker header and optional shared-key header)
- `WAF_MODE=enforce|preview bash scripts/prod/gcp/setup-https-lb-cloud-armor.sh <instance> <zone> <domain> [prefix] [target-tag]` provision HTTPS LB + managed cert + Cloud Armor (includes precise retention endpoint allow/deny rules and baseline WAF mode upsert)

Docker/VPS:
- `npm run docker:prod:up`
- `npm run docker:prod:up:tls`
- `npm run docker:prod:up:https`
- `npm run docker:prod:down`
- `npm run docker:prod:logs`
- `npm run smoke:auth -- https://your-domain`

For Docker and manual promotion, see [Deployment](DEPLOYMENT.md).
