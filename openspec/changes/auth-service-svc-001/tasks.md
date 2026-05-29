```markdown
# Tasks: Auth Service (SVC-001)

Prioritized implementation checklist for IDE/AI agents.
Each task is scoped to a specific file or module.

---

## 🏗️ Phase 1: Project Scaffolding & Infrastructure

- [ ] Initialize Node.js/Express project with `package.json`, ESLint, Prettier config
- [ ] Set up `src/app.js` with Express app, global middleware registration (Helmet, CORS, JSON body parser)
- [ ] Configure `src/config/db.js` — PostgreSQL connection pool using `pg` library with env-based config
- [ ] Configure `src/config/kafka.js` — Kafka producer client setup (KafkaJS) with env-based broker config
- [ ] Configure `src/config/keys.js` — Load RS256 private/public key pair from AWS Secrets Manager (or env vars for local dev)
- [ ] Write SQL migration files in `migrations/` for `users`, `refresh_tokens`, `reset_tokens` tables (see design.md schema)
- [ ] Create `Dockerfile` for Node.js service (multi-stage build, non-root user)
- [ ] Create `kubernetes/deployment.yaml`, `kubernetes/service.yaml`, `kubernetes/hpa.yaml` for Kubernetes deployment

---

## 📦 Phase 2: Data Models & Repository Layer

- [ ] Implement `src/models/User.js` — define User schema/type with all fields and invariants
- [ ] Implement `src/models/RefreshToken.js` — define RefreshToken schema/type
- [ ] Implement `src/models/ResetToken.js` — define ResetToken schema/type
- [ ] Implement `src/repositories/UserRepository.js`:
  - [ ] `findByEmail(email)` — query `users` by email
  - [ ] `findById(userId)` — query `users` by PK
  - [ ] `create(userData)` — insert new user record
  - [ ] `update(userId, fields)` — partial update user record
  - [ ] `updateRoles(userId, roles)` — update roles array
  - [ ] `delete(userId)` — soft-delete / anonymize (GDPR)
- [ ] Implement `src/repositories/TokenRepository.js`:
  - [ ] `createRefreshToken(userId, tokenHash, expiresAt)`
  - [ ] `findRefreshToken(tokenHash)` — fetch and check revocation
  - [ ] `revokeRefreshToken(tokenId)`
  - [ ] `createResetToken(userId, tokenHash, expiresAt)`
  - [ ] `findResetToken(tokenHash)` — fetch and check used/expired
  - [ ] `markResetTokenUsed(tokenId)`

---

## 🔐 Phase 3: Utilities & Helpers

- [ ] Implement `src/utils/passwordUtils.js`:
  - [ ] `hashPassword(plaintext)` — bcrypt hash with cost factor 12
  - [ ] `comparePassword(plaintext, hash)` — bcrypt compare
- [ ] Implement `src/utils/tokenUtils.js`:
  - [ ] `signAccessToken(payload)` — RS256 JWT, 15-min TTL
  - [ ] `verifyAccessToken(token)` — verify and decode JWT
  - [ ] `generateOpaqueToken()` — crypto-random UUID for refresh/reset tokens
  - [ ] `hashOpaqueToken(token)` — SHA-256 hash for DB storage

---

## ⚙️ Phase 4: Domain Services

- [ ] Implement `src/services/UserService.js`:
  - [ ] `register(email, password, firstName, lastName)` — full registration flow
  - [ ] `getProfile(userId)` — fetch user profile
  - [ ] `updateProfile(userId, fields)` — partial profile update
  - [ ] `assignRoles(targetUserId, roles)` — admin role assignment
- [ ] Implement `src/services/AuthService.js`:
  - [ ] `login(email, password)` — credential validation + token issuance
  - [ ] `refreshToken(rawRefreshToken)` — token rotation
  - [ ] `logout(rawRefreshToken)` — token revocation
  - [ ] `requestPasswordReset(email)` — generate and publish reset token
  - [ ] `resetPassword(rawResetToken, newPassword)` — complete reset flow

---

## 🌐 Phase 5: HTTP Layer

- [ ] Implement `src/middleware/requestValidation.js` — express-validator schemas for each endpoint
- [ ] Implement `src/middleware/jwtValidation.js` — Bearer token extraction and RS256 verification
- [ ] Implement `src/middleware/rbac.js` — role check middleware factory: `requireRole('admin')`
- [ ] Implement `src/middleware/rateLimit.js` — express-rate-limit config for `/auth/login` (5 req/15 min per IP) and `/auth/password/reset-request`
- [ ] Implement `src/controllers/AuthController.js`:
  - [ ] `POST /auth/login` handler
  - [ ] `POST /auth/token/refresh` handler
  - [ ] `POST /auth/logout` handler
  - [ ] `POST /auth/password/reset-request` handler
  - [ ] `POST /auth/password/reset` handler
- [ ] Implement `src/controllers/UserController.js`:
  - [ ] `POST /users/register` handler
  - [ ] `GET /users/:userId` handler
  - [ ] `PUT /users/:userId` handler
  - [ ] `PUT /users/:userId/roles` handler
- [ ] Implement `src/routes/authRoutes.js` — wire auth endpoints with middleware
- [ ] Implement `src/routes/userRoutes.js` — wire user endpoints with middleware
- [ ] Register routes in `src/app.js`

---

## 📡 Phase 6: External Integrations

- [ ] Implement `src/clients/AuthProviderClient.js`:
  - [ ] HTTP client (axios) for External Auth Provider OAuth2 endpoints
  - [ ] Implement circuit breaker (opossum or similar) with 5-failure threshold, 30 s reset
  - [ ] TODO: Clarify exact OAuth2 flows (authorization code / client credentials) with platform team
- [ ] Implement `src/events/UserEventPublisher.js`:
  - [ ] `publish(topic, payload)` — async Kafka producer send
  - [ ] Handle Kafka send errors: log and continue (non-blocking)
  - [ ] Topics: `user.registered`, `user.updated`, `user.roles_changed`, `user.password_reset_requested`, `user.password_reset`

---

## 🔁 Phase 7: Resiliency

- [ ] Add exponential backoff retry (max 3 attempts) to `UserRepository` and `TokenRepository` on DB connection errors
- [ ] Add circuit breaker to `AuthProviderClient` (see Phase 6)
- [ ] Implement graceful shutdown in `src/app.js` — drain in-flight requests, close DB pool and Kafka producer on SIGTERM
- [ ] TODO: Implement Kafka retry queue for failed event publishes (dead-letter topic)

---

## 📊 Phase 8: Observability

- [ ] Add Prometheus metrics middleware (`prom-client`): `http_request_duration_ms`, `auth_login_total`, `auth_login_failures_total`, `user_registration_total`, `auth_token_refresh_total`
- [ ] Configure structured JSON logging (Winston) with `userId`, `requestId`, `traceId` fields; ensure no PII/tokens are logged
- [ ] Integrate OpenTelemetry SDK — instrument Express, `pg`, KafkaJS; propagate `traceparent` header
- [ ] Configure Sentry SDK for unhandled exception capture with userId context

---

## 🧪 Phase 9: Testing

- [ ] Write unit tests for `UserService.register()` — happy path, duplicate email, weak password
- [ ] Write unit tests for `AuthService.login()` — valid credentials, invalid password, user not found
- [ ] Write unit tests for `AuthService.refreshToken()` — valid token, expired token, revoked token
- [ ] Write unit tests for `AuthService.resetPassword()` — valid flow, expired token, already-used token
- [ ] Write unit tests for `passwordUtils` and `tokenUtils`
- [ ] Write integration tests for `UserRepository` and `TokenRepository` against a test PostgreSQL instance
- [ ] Write integration tests for all HTTP endpoints (supertest) covering happy paths and error cases
- [ ] Write integration test for `UserEventPublisher` against a test Kafka instance

---

## 🔒 Phase 10: Security Hardening

- [ ] Add Helmet.js to `src/app.js` for security headers (HSTS, X-Content-Type-Options, CSP)
- [ ] Verify bcrypt cost factor is ≥ 12 in `passwordUtils.js`
- [ ] Ensure reset tokens and refresh tokens are stored as SHA-256 hashes (never plaintext) in DB
- [ ] Add `DELETE /users/{userId}` endpoint for GDPR right-to-erasure (anonymize PII fields)
- [ ] TODO: Conduct penetration test on auth endpoints before production launch
- [ ] TODO: Confirm PCI DSS scope with compliance officer (Auth Service handles credentials but not payment data)

---

## 📋 Clarifications Needed (TODO Tasks)

- [ ] Clarify exact OAuth2 flows with External Auth Provider (authorization code grant vs. social login vs. client credentials)
- [ ] Confirm Feature IDs (F-xx) from the feature registry that map to Auth Service
- [ ] Confirm allowed role values enum (`customer`, `admin`, `vendor`?) with product team
- [ ] Confirm email delivery mechanism — does Background Worker consume `user.password_reset_requested` from Kafka, or is there a dedicated Notification Service?
- [ ] Confirm bcrypt login latency is acceptable under p99 < 200 ms SLA (benchmark required)
```

---

Here's a summary of what was generated for **Auth Service (SVC-001)**:

---

### 📁 OpenSpec Artifacts — `auth-service-svc-001`

| File | Description |
|------|-------------|
| `proposal.md` | Business value, in/out-of-scope, 12 acceptance criteria tied to concrete endpoints and SLAs |
| `specs/spec.md` | Full behavior contract: 9 API endpoints with Given/When/Then flows, 3 data models, dependency interaction contracts, 4 key flows, NFRs |
| `design.md` | 5 ADRs, data flow diagrams, DB schema (3 tables), file structure, resiliency & security design, observability strategy |
| `tasks.md` | 60+ prioritized implementation tasks across 10 phases: scaffolding → models → services → HTTP layer → integrations → resiliency → observability → testing → security |

**Key design highlights:**
- **RS256 JWT** access tokens (15-min TTL) + **opaque refresh tokens** (DB-backed, single-use rotation)
- **bcrypt** (cost ≥ 12) for password hashing
- **Kafka** async event publishing for user lifecycle events
- **Circuit breaker** on External Auth Provider; **retry + 503** on DB failures
- **GDPR** right-to-erasure task included

Would you like me to push these specs to GitHub, drill deeper into any section, or generate specs for another service?