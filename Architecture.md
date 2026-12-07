# System Architecture

See the [portfolio case study](README.md) for the overview and the [deployment guide](docs/DEPLOYMENT.md) for dated hosting status.

## Overview

Skill Forge is a React SPA and Express platform for GenAI onboarding, combining personalized learning chat, quizzes, progress analytics, and secure cloud operations.

```mermaid
flowchart LR
  User --> Browser
  Browser --> WEB["NGINX Web Edge"]
  WEB --> SPA["React SPA (Vite)"]
  WEB -->|/api| API["Express API"]
  WEB -->|/api/chat/stream| SSE["SSE endpoint"]
  API --> OBS["Observability Layer (OTel API + JSON summaries)"]

  API --> DB[("PostgreSQL via Drizzle")]
  API --> VS[("ChromaDB / InMemory Vector Store")]
  API --> LLM["Configured model providers or local fallback"]
```

## Chat Safety and Retrieval Flow

```mermaid
sequenceDiagram
  participant SPA as React SPA
  participant API as Express API
  participant VS as Vector Store
  participant SAFE as Safety Layer
  participant LLM as LLM
  participant OBS as Observability

  SPA->>API: POST /api/chat/stream/start
  API-->>SPA: streamId
  API->>OBS: mark stream_started + correlation IDs
  SPA->>API: GET /api/chat/stream?stream_id=...
  API->>VS: query(topK, minScore, module)
  API->>OBS: span(vector.query) + latency/error metric
  VS-->>API: retrieved chunks
  API->>SAFE: sanitize retrieved context
  SAFE-->>API: trust/risk-tagged context
  API->>LLM: prompt(question + sanitized context)
  API->>OBS: span(llm.generate) + token usage metric
  API-->>SPA: SSE meta with source details
  LLM-->>API: incremental output or completed answer
  API->>SAFE: screen stream previews and moderate final answer
  SAFE-->>API: allow/reframe/block + final answer
  API-->>SPA: SSE token and done
  API->>OBS: mark stream_completed or stream_aborted
```

## Runtime Components

- Frontend: `client/src` React SPA, auth/chat/quiz/analytics UI.
- Backend: `server/src` routes, middleware, app wiring.
- Deployment runtime: Docker Compose on a remote Linux host (for example VPS or GCP Compute Engine VM) via SSH-based CI promotion.
- Data: PostgreSQL for transactional data, ChromaDB (or in-memory fallback) for retrieval.
  - Pending stream requests are persisted with TTL/expiry semantics for restart and replica safety.
- AI:
  - `services/gemini.ts` provider orchestration (Gemini and OpenAI according to provider configuration, with deterministic fallback).
  - `services/vectorStore.ts` retrieval and context budgeting.
  - `services/embeddings.ts` semantic embedding provider (OpenAI) with a configurable hash mode and fallback behavior.
  - `services/safety.ts` context sanitization and output moderation.
- Observability:
  - `services/observability.ts` central tracing/metrics helpers and periodic summary logs.
  - `services/otel.ts` exporter bootstrap/shutdown with explicit mode strategy (`none`, `console`, `otlp`).
  - `middleware/logging.ts` request metrics + correlation-enriched request logs.
  - `routes/chat.ts` stream lifecycle metrics and session/stream correlation propagation.

## Production Topology (GCP, March 2, 2026)

```mermaid
flowchart LR
  U[Users] --> DNS[skillforge.it.com DNS]
  DNS --> LB[GCP External HTTPS LB]
  LB --> ARMOR[Cloud Armor Policy - WAF SQLi and XSS preview mode]
  ARMOR --> WEB[NGINX Web Container]
  WEB --> API[Express API Container]
  API --> PG[(PostgreSQL)]
  API --> CHROMA[(ChromaDB)]
  SCH[Cloud Scheduler] -->|OIDC POST /api/internal/retention/run| LB
  MON[Cloud Monitoring Uptime/Alerts] --> LB
  OPS[Ops Agent] --> VM[Compute Engine VM]
  VM --> WEB
```

## Guardrails

- Reliability:
  - Async handler wrapper forwards async exceptions to centralized JSON 5xx handling.
- Cost:
  - `RAG_MAX_CONTEXT_CHARS`
  - `LLM_MAX_OUTPUT_TOKENS`
  - `LLM_TIMEOUT_MS`
- Safety:
  - Retrieved context injection sanitization + risk tagging.
  - Output moderation policy with allow/reframe/block decisions.
- Observability:
  - OTel span wrappers for provider and vector dependencies.
  - Metrics for `latency_ms`, request/error counts, `token_usage_total`, and `stream_completion_rate`.
  - Correlated request logs include `sessionId` and `streamId` where available.
- CI/CD and Edge:
  - `scripts/auth-smoke.mjs` retries transient warmup responses (`502/503/504`) with configurable backoff and max attempts.
  - Cloud Armor baseline WAF rules are true upserts with `WAF_MODE=enforce|preview` control in `setup-https-lb-cloud-armor.sh`.

## Current API Shape (Chat)

- `POST /api/chat/stream/start`
- `GET /api/chat/stream?stream_id=...`
- SSE `meta` includes context source metadata plus trust/risk tags.
- SSE `done` includes moderated answer + moderation decision metadata.

## Current API Shape (Privacy)

- `GET /api/privacy/export`
- `POST /api/privacy/retention/run`
- `DELETE /api/privacy`
- `POST /api/internal/retention/run` (scheduler automation endpoint with bearer/OIDC auth, optional edge shared-key header)
  - Production scheduler target uses HTTPS + OIDC (`https://skillforge.it.com/api/internal/retention/run`)

## Database Hot-Path Indexes

- `messages(session_id, created_at)`
- `sessions(user_id, last_active_at)`
- `quiz_attempts(user_id, started_at)`
- `quiz_questions(attempt_id, position)`
- `quiz_answers(attempt_id, answered_at)`
- `pending_stream_requests(user_id, expires_at)`
- `pending_stream_requests(expires_at)`

Versioned migration:
- `server/drizzle/0001_hot_path_indexes.sql`
- `server/drizzle/0002_pending_stream_requests.sql`

Migration apply flow:
- Versioned SQL migrations are applied by `server/scripts/migrate.ts`.
- Applied migration state is tracked in `schema_migrations`.

## Deployment Topology Notes

- CI promotion uses an SSH-based remote deploy script (`scripts/prod/deploy-remote.sh`), so the host provider is interchangeable.
- GCP Compute Engine is supported as a VM target when Docker, Docker Compose, and required ports/secrets are configured.
- The March 2026 production edge used GCP global HTTPS load balancing with Google-managed TLS and Cloud Armor.
- As of March 2, 2026, Cloud Armor SQLi (`1000`) and XSS (`1100`) baseline WAF rules were recorded as set to `preview=true` while false positives are tuned.
- Cloud Armor retention protection is a precise rule pair: strict allow (`POST` + retention path + scheduler marker header + optional shared key/CIDR allowlist) followed by explicit deny for all other retention-path traffic.
- Retention automation was configured in Cloud Scheduler with OIDC authentication to the internal retention endpoint.
- Monitoring setup script operationalizes logs-based API metrics, SLO burn-rate alerts, and an API dashboard for on-call triage.
- In [GitHub Actions run 22578711484](https://github.com/jasonjlcl/Skill-Forge-/actions/runs/22578711484) on March 2, 2026, both deploy jobs passed.
