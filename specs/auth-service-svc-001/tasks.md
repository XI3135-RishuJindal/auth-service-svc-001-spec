```markdown
# Tasks — Auth Service (SVC-001)
**Feature slug**: `auth-service-svc-001`
**Executor**: AI Coding Agent / Developer
**Version**: 1.0.0

---

## Phase 0 — Project Scaffold

- [ ] **T-001** Initialise Node.js project: `npm init`, set `"type": "module"`, configure `package.json` scripts (`start`, `dev`, `test`, `lint`).
- [ ] **T-002** Install core dependencies: `express`, `sequelize`, `pg`, `pg-hstore`, `jsonwebtoken`, `bcrypt`, `passport`, `passport-oauth2`, `kafkajs`, `joi`, `winston`, `prom-client`, `@opentelemetry/sdk-node`, `@sentry/node`.
- [ ] **T-003** Install dev dependencies: `jest`, `supertest`, `testcontainers`, `eslint`, `prettier`, `nodemon`.
- [ ] **T-004** Configure ESLint (Airbnb base) and Prettier; add `.eslintrc.json` and `.prettierrc`.
- [ ] **T-005** Create project directory structure:
  ```
  src/
    config/
    controllers/
    middleware/
    models/
    repositories/
    routes/
    services/
    utils/
    app.js
    server.js
  tests/
    unit/
    integration/
  k8s/
  Dockerfile
  .env.example
  ```
- [ ] **T-006** Create `.env.example` with all required environment variables (see plan.md §8.2). Never commit `.env`.

---

## Phase 1 — Database & Models

- [ ] **T-007** Configure Sequelize connection in `src/config/database.js`; read `DATABASE_URL` from env; enable SSL for RDS.
- [ ] **T-008** Create Sequelize migration: `users` table with all columns defined in plan.md §3.1.
- [ ] **T-009** Create Sequelize migration: `refresh_tokens` table (plan.md §3.2).
- [ ] **T-010** Create Sequelize migration: `oauth_accounts` table (plan.md §3.3).
- [ ] **T-011** Create Sequelize migration: `audit_logs` table (plan.md §3.4).
- [ ] **T-012** Create Sequelize model `User` with instance methods: `validatePassword(plain)`, `incrementFailedLogin()`, `resetFailedLogin()`, `isLocked()`.
- [ ] **T-013** Create Sequelize model `RefreshToken` with class method `findValidToken(hash)`.
- [ ] **T-014** Create Sequelize model `OAuthAccount`.
- [ ] **T-015** Create Sequelize model `AuditLog` with class method `record(userId, action, ip, metadata)`.
- [ ] **T-016** Add database indexes: `users.email` (unique), `refresh_tokens.token_hash` (unique), `audit_logs.user_id + created_at` (composite).
- [ ] **T-017** Write unit tests for `User` model methods (mock DB); assert bcrypt hashing and lockout logic.

---

## Phase 2 — Core Services

- [ ] **T-018** Implement `TokenService` (`src/services/tokenService.js`):
  - `generateAccessToken(user)` → RS256 JWT, TTL 15 min.
  - `generateRefreshToken(userId)` → random 256-bit token, store hash in DB.
  - `verifyAccessToken(token)` → decoded payload or throw.
  - `rotateRefreshToken(oldToken)` → revoke old, issue new.
  - `revokeRefreshToken(token)` → mark revoked in DB.
  - Expose `getJwks()` → JWKS JSON object.
- [ ] **T-019** Implement `AuthService` (`src/services/authService.js`):
  - `register(dto)` → validate uniqueness, hash password, create user, emit `user.registered` event.
  - `login(email, password)` → verify credentials, check lockout, issue tokens, reset failed count, emit audit log.
  - `logout(refreshToken)` → revoke token.
  - `refreshTokens(refreshToken)` → rotate tokens.
  - `verifyEmail(token)` → mark `email_verified = true`, emit `user.verified`.
  - `forgotPassword(email)` → generate reset token, send email.
  - `resetPassword(token, newPassword)` → validate token, update hash, emit `user.password_changed`.
- [ ] **T-020** Implement `UserService` (`src/services/userService.js`):
  - `getProfile(userId)` → fetch user, exclude sensitive fields.
  - `updateProfile(userId, dto)` → update allowed fields, emit `user.updated`.
  - `changePassword(userId, currentPassword, newPassword)` → verify current, update hash.
  - `exportData(userId)` → return all PII fields as JSON.
  - `requestDeletion(userId)` → soft-delete, schedule purge, emit `user.deleted`.
- [ ] **T-021** Implement `AdminService` (`src/services/adminService.js`):
  - `listUsers(filters, pagination)` → paginated query with search/filter.
  - `getUserById(id)` → fetch by ID.
  - `updateStatus(id, status)` → activate/deactivate, emit `user.updated`.
  - `updateRole(id, role)` → assign role, emit `user.updated`.
- [ ] **T-022** Write unit tests for `TokenService` (mock `jsonwebtoken`, assert claims and TTL).
- [ ] **T-023** Write unit tests for `AuthService` (mock repository, assert event emissions and error cases).
- [ ] **T-024** Write unit tests for `UserService` (mock repository, assert GDPR export completeness).

---

## Phase 3 — Kafka Integration

- [ ] **T-025** Create `src/config/kafka.js`: initialise `kafkajs` producer with retry and idempotent settings; read `KAFKA_BROKERS` from env.
- [ ] **T-026** Create `src/utils/eventPublisher.js`: `publish(topic, eventType, payload)` → serialise to JSON, include `eventType`, `timestamp`, `correlationId`.
- [ ] **T-027** Integrate `eventPublisher` into `AuthService` and `UserService` for all events listed in plan.md §5.
- [ ] **T-028** Add Kafka producer health check to `/health/ready` endpoint.
- [ ] **T-029** Write integration test: register a user → assert `user.registered` event is received on the test Kafka topic (use Testcontainers Kafka).

---

## Phase 4 — Middleware & Security

- [ ] **T-030** Implement `authenticate` middleware (`src/middleware/authenticate.js`): extract Bearer token, verify RS256 JWT, attach `req.user`.
- [ ] **T-031** Implement `requireRole(...roles)` middleware: check `req.user.role` against allowed roles; return 403 if unauthorised.
- [ ] **T-032** Implement `rateLimitLogin` middleware: track failed attempts per IP in memory (or Redis if available); lock after 5 failures in 15 min; return 429 with `Retry-After` header.
- [ ] **T-033** Implement request validation middleware using `joi`/`zod` schemas for all request bodies.
- [ ] **T-034** Implement global error handler middleware: map domain errors to HTTP status codes; return `{ "error": { "code": "...", "message": "..." } }`.
- [ ] **T-035** Add `helmet` middleware for security headers.
- [ ] **T-036** Add `cors` middleware; allow origins from env `ALLOWED_ORIGINS`.
- [ ] **T-037** Write unit tests for `authenticate` middleware (valid token, expired token, missing token).
- [ ] **T-038** Write unit tests for `requireRole` middleware (correct role, wrong role, no user).

---

## Phase 5 — Routes & Controllers

- [ ] **T-039** Implement `AuthController` and wire routes in `src/routes/auth.js` for all endpoints in plan.md §4.1.
- [ ] **T-040** Implement `UserController` and wire routes in `src/routes/users.js` for all endpoints in plan.md §4.2.
- [ ] **T-041** Implement `AdminController` and wire routes in `src/routes/admin.js` for all endpoints in plan.md §4.3.
- [ ] **T-042** Implement `InternalController` and wire route `GET /api/v1/users/:id` for service-to-service calls (plan.md §4.4).
- [ ] **T-043** Implement `HealthController` and wire routes `/health/live`, `/health/ready`, `/metrics` (plan.md §4.5).
- [ ] **T-044** Implement `JwksController`: `GET /.well-known/jwks.json` returns public key set.
- [ ] **T-045** Register all routers in `src/app.js`; apply global middleware stack.

---

## Phase 6 — OAuth2 Social Login

- [ ] **T-046** Configure `passport-oauth2` strategy for Google in `src/config/passport.js`; read client ID/secret from env.
- [ ] **T-047** Implement OAuth2 callback handler: find or create user in `users` + `oauth_accounts` tables; issue JWT on success.
- [ ] **T-048** Add routes `GET /api/v1/auth/oauth/google` and `GET /api/v1/auth/oauth/google/callback`.
- [ ] **T-049** Write integration test for OAuth2 flow using a mocked provider.

---

## Phase 7 — Observability

- [ ] **T-050** Configure Winston logger in `src/config/logger.js`: JSON format, log level from env, include `requestId` via `cls-hooked` or `AsyncLocalStorage`.
- [ ] **T-051** Add request-logging middleware: log method, path, status, duration on response finish.
- [ ] **T-052** Register Prometheus metrics in `src/config/metrics.js`: `http_request_duration_seconds` (histogram), `auth_login_total` (counter), `auth_failure_total` (counter).
- [ ] **T-053** Initialise OpenTelemetry SDK in `src/server.js` before app startup; configure OTLP exporter.
- [ ] **T-054** Initialise Sentry SDK; scrub PII fields (`email`, `password`) from captured events.
- [ ] **T-055** Verify all audit events are written to `audit_logs` table in integration tests.

---

## Phase 8 — Integration Tests

- [ ] **T-056** Write integration tests for `POST /api/v1/auth/register`: happy path, duplicate email, invalid payload.
- [ ] **T-057** Write integration tests for `POST /api/v1/auth/login`: valid credentials, wrong password, locked account.
- [ ] **T-058** Write integration tests for `POST /api/v1/auth/refresh`: valid token, expired token, revoked token.
- [ ] **T-059** Write integration tests for `GET /api/v1/users/me`: authenticated, unauthenticated.
- [ ] **T-060** Write integration tests for `PATCH /api/v1/users/me`: valid update, validation failure.
- [ ] **T-061** Write integration tests for `GET /api/v1/users/me/export`: returns all PII fields.
- [ ] **T-062** Write integration tests for `DELETE /api/v1/users/me`: soft-delete, subsequent login returns 403.
- [ ] **T-063** Write integration tests for admin endpoints: list users, update status, update role (with and without admin role).
- [ ] **T-064** Write integration tests for `GET /.well-known/jwks.json`: valid JWKS structure.
- [ ] **T-065** Write integration tests for `/health/ready`: healthy DB → 200, DB down → 503.

---

## Phase 9 — Containerisation & Kubernetes

- [ ] **T-066** Write `Dockerfile`: multi-stage build (builder → production); non-root user; expose port 3000.
- [ ] **T-067** Write `.dockerignore`: exclude `node_modules`, `.env`, `tests/`, `*.md`.
- [ ] **T-068** Write `k8s/deployment.yaml`: 2 replicas, `RollingUpdate`, resource requests/limits, liveness/readiness probes.
- [ ] **T-069** Write `k8s/service.yaml`: ClusterIP, port 3000.
- [ ] **T-070** Write `k8s/hpa.yaml`: min 2, max 10 replicas, CPU target 70 %.
- [ ] **T-071** Write `k8s/configmap.yaml`: non-secret env vars.
- [ ] **T-072** Write `k8s/secret.yaml` (template only, values from External Secrets Operator): DB password, JWT keys, Kafka credentials.
- [ ] **T-073** Write `k8s/pdb.yaml`: `minAvailable: 1`.
- [ ] **T-074** Validate all Kubernetes manifests with `kubectl --dry-run=client`.

---

## Phase 10 — CI/CD & Final Validation

- [ ] **T-075** Write GitHub Actions workflow `.github/workflows/ci.yml`: lint → unit tests → integration tests (Testcontainers) → SAST (`npm audit` + Semgrep) → Docker build → push to ECR.
- [ ] **T-076** Add code coverage gate: fail CI if coverage < 80 %.
- [ ] **T-077** Add `CODEOWNERS` file assigning auth-service directory to the platform-security team.
- [ ] **T-078** Register `user-events` Kafka topic schema in the schema registry (Avro or JSON Schema).
- [ ] **T-079** Deploy to Staging environment; run smoke tests against all health and auth endpoints.
- [ ] **T-080** Conduct security review: verify OWASP Top-10 checklist, confirm no secrets in logs, confirm PII scrubbing in Sentry.
- [ ] **T-081** Update runbook (`docs/runbooks/auth-service.md`) with: startup procedure, common failure modes, on-call escalation path.
- [ ] **T-082** Obtain sign-off from security team and product owner before Production deployment.
```

---

### Summary

Here are the four Spec Kit files generated for **Auth Service (SVC-001)**:

| File | Purpose |
|------|---------|
| `.specify/memory/constitution.md` | Guardrails: tech stack, quality standards, security mandates, DoD |
| `specs/auth-service-svc-001/spec.md` | Functional spec: 15 user stories, 14 FRs, 8 NFRs, 10 acceptance criteria |
| `specs/auth-service-svc-001/plan.md` | Technical plan: data model (4 tables), 20 API endpoints, Kafka events, security design, K8s deployment |
| `specs/auth-service-svc-001/tasks.md` | 82 actionable tasks across 10 phases, ready for an AI coding agent |

The specs are grounded in the HLD's confirmed stack: **Node.js + Express, PostgreSQL on AWS RDS, Kafka, Kong API Gateway, OAuth2/JWT (RS256), Kubernetes**. Would you like to push these to GitHub or refine any section?