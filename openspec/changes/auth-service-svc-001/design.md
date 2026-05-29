```markdown
# Design: Auth Service (SVC-001)

## Architecture Overview

The Auth Service is a Node.js/Express microservice deployed as a Docker container
on Kubernetes (AWS EKS). It follows a layered architecture:

```
HTTP Layer (Express Router)
    ↓
Controller Layer (AuthController, UserController)
    ↓
Domain Service Layer (AuthService, UserService)
    ↓
Repository Layer (UserRepository, TokenRepository)
    ↓
Infrastructure Layer (PostgreSQL, Kafka, External Auth Provider)
```

---

## Key Architecture Decisions

### ADR-01: JWT with RS256 for Access Tokens
**Decision**: Use asymmetric RS256-signed JWTs for access tokens.
**Rationale**: Allows other services (API Gateway, Order Management, etc.) to
validate tokens locally using the public key without calling the Auth Service on
every request, reducing latency and coupling.
**Consequence**: Private key must be securely managed (AWS Secrets Manager or
Kubernetes Secret).

### ADR-02: Opaque Refresh Tokens Stored in DB
**Decision**: Refresh tokens are random UUIDs stored as hashed values in PostgreSQL.
**Rationale**: Enables server-side revocation (logout, security events) which is
not possible with self-contained JWTs.
**Consequence**: Refresh token validation requires a DB lookup.

### ADR-03: Kafka for User Lifecycle Events (Async, Non-Blocking)
**Decision**: Publish user events to Kafka asynchronously; do not block the HTTP
response on Kafka acknowledgment.
**Rationale**: Decouples the Auth Service from downstream consumers (email service,
analytics, order service). Auth operations remain fast even if Kafka is slow.
**Consequence**: At-least-once delivery; consumers must be idempotent.

### ADR-04: bcrypt for Password Hashing
**Decision**: Use bcrypt with cost factor ≥ 12.
**Rationale**: Industry standard; resistant to GPU-based brute-force attacks.
**Consequence**: Login latency includes bcrypt comparison time (~100–300 ms);
acceptable given p99 < 200 ms target requires careful benchmarking.

### ADR-05: Rate Limiting at Two Layers
**Decision**: Rate limiting applied at both the API Gateway (Kong) and within the
Auth Service middleware for auth-specific endpoints.
**Rationale**: Defense in depth; Kong handles global rate limits, service-level
middleware handles per-IP brute-force protection on `/auth/login` and
`/auth/password/reset-request`.

---

## Data Flow

### Registration Flow
```
Client → HTTPS → Kong API Gateway → POST /users/register
  → RequestValidationMiddleware
  → UserController.register()
  → UserService.register()
    → UserRepository.findByEmail() [PostgreSQL]
    → bcrypt.hash(password)
    → UserRepository.create() [PostgreSQL]
    → UserEventPublisher.publish('user.registered') [Kafka, async]
  ← 201 { userId, email, ... }
```

### Login Flow
```
Client → HTTPS → Kong → POST /auth/login
  → RateLimitMiddleware
  → RequestValidationMiddleware
  → AuthController.login()
  → AuthService.login()
    → UserRepository.findByEmail() [PostgreSQL]
    → bcrypt.compare(password, hash)
    → jwt.sign(payload, privateKey, { algorithm: 'RS256', expiresIn: '15m' })
    → TokenRepository.createRefreshToken() [PostgreSQL]
  ← 200 { accessToken, refreshToken, expiresIn }
```

### Token Validation by Downstream Services
```
Downstream Service receives Bearer token
  → jwt.verify(token, publicKey) [local, no network call]
  → Extract userId, roles from claims
```

---

## API Design

Base path: `/` (routed by Kong from `/users/*` and `/auth/*`)

| Method | Path                          | Auth Required | Role     |
|--------|-------------------------------|---------------|----------|
| POST   | /users/register               | No            | —        |
| POST   | /auth/login                   | No            | —        |
| POST   | /auth/token/refresh           | No            | —        |
| POST   | /auth/logout                  | Yes (Bearer)  | Any      |
| GET    | /users/{userId}               | Yes (Bearer)  | Own/Admin|
| PUT    | /users/{userId}               | Yes (Bearer)  | Own/Admin|
| POST   | /auth/password/reset-request  | No            | —        |
| POST   | /auth/password/reset          | No            | —        |
| PUT    | /users/{userId}/roles         | Yes (Bearer)  | Admin    |

---

## Database Schema (PostgreSQL)

### Table: `users`
```sql
CREATE TABLE users (
  user_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email       VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name  VARCHAR(100) NOT NULL,
  last_name   VARCHAR(100) NOT NULL,
  roles       TEXT[] NOT NULL DEFAULT '{customer}',
  is_active   BOOLEAN NOT NULL DEFAULT TRUE,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_users_email ON users(email);
```

### Table: `refresh_tokens`
```sql
CREATE TABLE refresh_tokens (
  token_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
  token_hash  VARCHAR(255) NOT NULL,
  expires_at  TIMESTAMPTZ NOT NULL,
  revoked_at  TIMESTAMPTZ,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
```

### Table: `reset_tokens`
```sql
CREATE TABLE reset_tokens (
  token_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
  token_hash  VARCHAR(255) NOT NULL,
  expires_at  TIMESTAMPTZ NOT NULL,
  used_at     TIMESTAMPTZ,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## File / Component Structure

```
auth-service/
├── src/
│   ├── controllers/
│   │   ├── AuthController.js
│   │   └── UserController.js
│   ├── services/
│   │   ├── AuthService.js
│   │   └── UserService.js
│   ├── repositories/
│   │   ├── UserRepository.js
│   │   └── TokenRepository.js
│   ├── clients/
│   │   └── AuthProviderClient.js
│   ├── events/
│   │   └── UserEventPublisher.js
│   ├── middleware/
│   │   ├── jwtValidation.js
│   │   ├── rbac.js
│   │   ├── rateLimit.js
│   │   └── requestValidation.js
│   ├── models/
│   │   ├── User.js
│   │   ├── RefreshToken.js
│   │   └── ResetToken.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── userRoutes.js
│   ├── config/
│   │   ├── db.js
│   │   ├── kafka.js
│   │   └── keys.js          # RS256 key loading from Secrets Manager
│   ├── utils/
│   │   ├── passwordUtils.js  # bcrypt helpers
│   │   └── tokenUtils.js     # JWT sign/verify helpers
│   └── app.js
├── migrations/               # SQL migration files
├── tests/
│   ├── unit/
│   └── integration/
├── Dockerfile
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── hpa.yaml
└── package.json
```

---

## Resiliency Design

| Concern              | Approach                                                    |
|----------------------|-------------------------------------------------------------|
| DB connection failure| Exponential backoff retry (max 3); return 503              |
| Auth Provider timeout| Circuit breaker (5 failures → open for 30 s); return 502  |
| Kafka unavailability | Non-blocking publish; log failure; retry queue (TODO)      |
| Brute-force login    | Rate limit: 5 attempts / 15 min per IP on `/auth/login`    |
| Token replay         | Refresh tokens are single-use (rotated on each refresh)    |

---

## Observability

- **Metrics** (Prometheus): `auth_login_total`, `auth_login_failures_total`,
  `auth_token_refresh_total`, `user_registration_total`, `http_request_duration_ms`
- **Logging** (ELK / Winston): Structured JSON logs; include `userId`, `requestId`,
  `traceId` on every log line; never log passwords or tokens
- **Tracing** (OpenTelemetry): Trace spans for each controller → service →
  repository call; propagate `traceparent` header
- **Error Tracking** (Sentry): Capture unhandled exceptions with user context
  (userId only, no PII beyond that)

---

## Security Design

- All endpoints served over HTTPS (TLS terminated at Kong)
- Passwords hashed with bcrypt (cost ≥ 12); never stored or logged in plaintext
- Access tokens: RS256 JWT, 15-minute TTL
- Refresh tokens: random UUID, hashed in DB, 30-day TTL, single-use rotation
- Reset tokens: random UUID, hashed in DB, 1-hour TTL, single-use
- RBAC enforced at middleware layer for admin routes
- Input validation and sanitization on all endpoints (express-validator)
- Security headers via Helmet.js (HSTS, X-Content-Type-Options, etc.)
- GDPR: `DELETE /users/{userId}` (TODO: add endpoint) must anonymize PII
```

---