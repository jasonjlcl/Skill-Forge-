# API reference

## API Routes

Primary routes:
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/logout` (CSRF)
- `POST /auth/sessions/revoke` (CSRF)
- `GET /auth/me`
- `POST /chat/session` (CSRF)
- `POST /chat/stream/start` (CSRF)
- `GET /chat/stream?stream_id=...` (SSE)
- `POST /chat/explain` (CSRF)
- `POST /quiz/start` (CSRF)
- `POST /quiz/answer` (CSRF)
- `GET /me/analytics`
- `GET /privacy/export`
- `POST /privacy/retention/run` (CSRF)
- `DELETE /privacy` (CSRF)
- `POST /internal/retention/run` (bearer token or OIDC, for scheduler/automation)
- `GET /health`
- `GET /api/health` (dependency-aware health snapshot)

The auth, chat, quiz, me, privacy and internal routes are mounted with and without an `/api` prefix. Browser clients commonly use `/api`. For the deployed edge, use `/api/internal/retention/run`. See [app wiring](../server/src/app.ts) for exact mounts.

## Session and chat behavior

The session uses an HTTP-only cookie. For authenticated state-changing routes marked CSRF, use the browser client's double-submit token behavior. See the [client API wrapper](../client/src/lib/api.ts) for cookie and header names.

Start chat with `POST /api/chat/stream/start`, then connect by GET with the returned stream ID. Pending requests are user-scoped, have a time to live and are consumed once. The server sends `meta` with source and risk information, `token` with incrementally screened output, and `done` with the final moderated answer and its policy decision. See [chat routes](../server/src/routes/chat.ts) for request schemas and error behavior.

The [architecture notes](../Architecture.md) describe the streaming and storage flow. The [original API notes](../API) record an earlier contract.
