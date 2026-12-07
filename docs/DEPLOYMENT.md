# Deployment and operations

The [March 2, 2026 workflow run](https://github.com/jasonjlcl/Skill-Forge-/actions/runs/22578711484) records passing staging and production deploy jobs. On December 7, 2026, HTTPS requests to the previously documented hostname failed certificate hostname validation. Treat the topology and workflow as deployment history and supported configurations. GitHub environment approvals depend on repository settings.

## Delivery pipeline

```mermaid
flowchart LR
  DEV[Main Branch] --> CI[GitHub Actions CI/CD]
  CI --> SEC[TruffleHog + CodeQL + Trivy]
  SEC --> BUILD[Docker Build + GHCR]
  BUILD --> STAGE[Staging Environment]
  STAGE --> DEPLOY_S[Remote Deploy + Smoke Test]
  DEPLOY_S --> PROD[Production Environment]
  PROD --> DEPLOY_P[Remote Deploy + Smoke Test]
  DEPLOY_P --> ROLLBACK[Auto Rollback on Smoke Failure]
```

## Deployment Notes

### VPS (Recommended)

This repo includes `docker-compose.prod.yml` plus TLS overlay `docker-compose.https.yml`.
The remote deployment workflow is SSH-based and host-agnostic, so it works with common Linux VM targets including GCP Compute Engine.

If Docker BuildKit has issues on OneDrive/Windows reparse-point paths, use legacy build mode:

```powershell
$env:DOCKER_BUILDKIT='0'
$env:COMPOSE_DOCKER_CLI_BUILD='0'
npm run docker:prod:up
```

### GCP Compute Engine (VM)

This project can be deployed to a GCP Compute Engine VM using the same workflow:
- Provision a Linux VM with Docker + Docker Compose and clone this repo on the VM.
- Set GitHub environment secrets (`SSH_HOST`, `SSH_USER`, `SSH_KEY`, `DEPLOY_PATH`, `SMOKE_BASE_URL`) to target that VM.
- Ensure firewall rules allow `80/443` (and SSH `22` from your admin/runner paths).
- Use the existing `workflow_dispatch` promotion flow (`staging` -> `production`).
- Keep production secrets in GitHub environments or a secret manager; avoid long-lived local `.env.production` storage.

Operational hardening helpers (optional; skip for minimum fixed cloud cost):
- Ops/Monitoring: install and configure Ops Agent, then create uptime + CPU/memory alert policies via `scripts/prod/gcp/install-ops-agent.sh` and `scripts/prod/gcp/setup-monitoring.sh`.
- Scheduled retention automation: expose `/api/internal/retention/run` with OIDC audience config and create a Cloud Scheduler job using `scripts/prod/gcp/setup-retention-scheduler.sh` against the HTTPS domain URL.
- Edge security and TLS: provision global external HTTPS LB, Google-managed certificate, and Cloud Armor baseline policy via `scripts/prod/gcp/setup-https-lb-cloud-armor.sh`.
  - Use `WAF_MODE=preview` while tuning false positives, then return to `WAF_MODE=enforce` once rules are validated.
Retention endpoint edge hardening knobs:
- `RETENTION_JOB_EDGE_HEADER_NAME` / `RETENTION_JOB_EDGE_HEADER_VALUE` (scheduler marker header, defaults to `X-Skillforge-Internal-Job=retention`)
- `RETENTION_JOB_EDGE_SHARED_KEY_HEADER_NAME` / `RETENTION_JOB_EDGE_SHARED_KEY` (optional shared-key header for stricter edge filtering)
- `RETENTION_JOB_ALLOWED_SOURCE_RANGES` (optional comma-separated CIDR allowlist included in Cloud Armor allow expression)
Observability tuning knobs (for `setup-monitoring.sh`):
- `API_SLO_TARGET`
- `API_SLO_FAST_BURN_ERROR_RATIO`, `API_SLO_FAST_BURN_WINDOW`
- `API_SLO_SLOW_BURN_ERROR_RATIO`, `API_SLO_SLOW_BURN_WINDOW`
- `API_SLO_LATENCY_P95_MS`, `API_SLO_LATENCY_WINDOW`
- `VM_CPU_ALERT_THRESHOLD`, `VM_CPU_ALERT_DURATION`
- `VM_MEMORY_ALERT_THRESHOLD`, `VM_MEMORY_ALERT_DURATION`

### Recommended Resilience Overrides (Production)

Use this minimal baseline first, then tune from `resilience_summary` and `resilience_circuit_opened` logs:

```env
RETRY_JITTER_RATIO=0.20
LLM_RETRY_MAX_ATTEMPTS=3
LLM_RETRY_BASE_DELAY_MS=300
LLM_RETRY_MAX_DELAY_MS=2500
LLM_CIRCUIT_FAILURE_THRESHOLD=6
LLM_CIRCUIT_OPEN_MS=45000
VECTOR_RETRY_MAX_ATTEMPTS=3
VECTOR_RETRY_BASE_DELAY_MS=200
VECTOR_RETRY_MAX_DELAY_MS=1500
VECTOR_CIRCUIT_FAILURE_THRESHOLD=6
VECTOR_CIRCUIT_OPEN_MS=30000
```

Tuning guidance:
- If `shortCircuits` is high but upstream errors are brief, increase `*_CIRCUIT_FAILURE_THRESHOLD` or reduce `*_CIRCUIT_OPEN_MS`.
- If `failures` and `retries` are both high with low recovery, reduce retry aggressiveness and investigate upstream saturation.

### Shared Hosting (cPanel/CloudLinux)

Shared hosting usually cannot run Docker/Postgres/Chroma locally. The app can still run, but production persistence/retrieval requires managed external services.

## Controlled Promotion Workflow

The CI workflow supports manual promotion via `workflow_dispatch`:

1. Choose `promote_to=staging` or `promote_to=production`.
2. Set `deploy_ref` (branch/tag/SHA) to deploy.
3. `staging` deploy runs first for any production promotion.
4. `production` deploy runs only after staging passes.
5. Production smoke failure triggers automatic rollback to the previously deployed commit.

The same flow applies whether the target host is a generic VPS or a GCP Compute Engine VM, as long as SSH access and Docker prerequisites are satisfied.

Required GitHub environment secrets (set for both `staging` and `production`):
- `SSH_HOST`
- `SSH_USER`
- `SSH_KEY`
- `DEPLOY_PATH`
- `SMOKE_BASE_URL`

Optional GitHub environment variables:
- `DEPLOY_ENV_FILE` (default `.env.production`)
- `ENABLE_HTTPS` (`true` to include `docker-compose.https.yml`)

Rollback runbook:
- [`docs/ROLLBACK_PLAYBOOK.md`](ROLLBACK_PLAYBOOK.md)

Observability runbook:
- [`docs/OBSERVABILITY_RUNBOOK.md`](OBSERVABILITY_RUNBOOK.md)
