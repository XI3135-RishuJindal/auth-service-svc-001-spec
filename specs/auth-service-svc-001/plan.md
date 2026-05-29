```markdown
# Plan — Auth Service (SVC-001)
**Feature slug**: `auth-service-svc-001`
**Version**: 1.0.0

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Kong API Gateway                         │
│          (TLS termination, rate-limiting, JWT validation)       │
└───────────────────────────┬─────────────────────────────────────┘
                            │ REST (HTTP/1.1)
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Auth Service (Node.js / Express)              │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Auth Router │  │ User Router  │  │  Admin Router        │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                      │              │
│  ┌──────▼─────────────────▼──────────────────────▼───────────┐  │
│  │                    Service Layer                           │  │
│  │  AuthService  │  UserService  │  TokenService             │  │
│  └──────┬────────────────────────────────────────────────────┘  │
│         │                                                        │
│  ┌──────▼──────────────────────────────────────────────────┐    │
│  │              Repository Layer (Sequelize ORM)           │    │
│  └──────┬──────────────────────────────────────────────────┘    │
│         │                                                        │
└─────────┼────────────────────────────────────────────────────────┘
          │
    ┌─────▼──────┐     ┌──────────────┐     ┌──────────────────┐
    │ PostgreSQL │     │ Kafka Broker │     │ External OAuth2  │
    │ (AWS RDS)  │     │ user-events  │     │ Provider         │
    └────────────┘     └──────────────┘     └──────────────────┘
```

---

## 2. Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Runtime | Node.js | 20 LTS |
| Framework | Express | 4.x |
| ORM | Sequelize | 6.x |
| Database | PostgreSQL | 15 (AWS RDS) |
| Auth | `jsonwebtoken`, `passport`, `passport-oauth2` | latest stable |
| Password hashing | `bcrypt` | 5.x |
| Kafka client | `kafkajs` | 2.x |
| Validation | `joi` or `zod` | latest stable |
| Testing | Jest + Supertest + Testcontainers | latest stable |
| Containerisation | Docker | 24.x |
| Orchestration | Kubernetes | 1.28+ |
| Observability | `prom-client`, Winston (JSON), OpenTelemetry SDK | latest stable |

---

## 3. Data Model

### 3.1 `users` table (PostgreSQL)

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK, default `gen_random_uuid()` |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL, encrypted |
| `password_hash` | VARCHAR(255) | nullable (null for social-only accounts) |
| `first_name` | VARCHAR(100) | NOT NULL |
| `last_name` | VARCHAR(100) | NOT NULL |
| `phone` | VARCHAR(20) | nullable, encrypted |
| `role` | ENUM(`customer`,`admin`,`support`) | NOT NULL, default `customer` |
| `status` | ENUM(`pending`,`active`,`locked`,`deleted`) | NOT NULL, default `pending` |
| `email_verified` | BOOLEAN | NOT NULL, default `false` |
| `failed_login_count` | SMALLINT | NOT NULL, default `0` |
| `lockout_until` | TIMESTAMPTZ | nullable |
| `deleted_at` | TIMESTAMPTZ | nullable (soft-delete) |
| `created_at` | TIMESTAMPTZ | NOT NULL, default `now()` |
| `updated_at` | TIMESTAMPTZ | NOT NULL, default `now()` |

### 3.2 `refresh_tokens` table

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `user_id` | UUID | FK → `users.id`, ON DELETE CASCADE |
| `token_hash` | VARCHAR(255) | UNIQUE, NOT NULL |
| `expires_at` | TIMESTAMPTZ | NOT NULL |
| `revoked` | BOOLEAN | NOT NULL, default `false` |
| `created_at` | TIMESTAMPTZ | NOT NULL |

### 3.3 `oauth_accounts` table

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `user_id` | UUID | FK → `users.id` |
| `provider` | VARCHAR(50) | NOT NULL (e.g., `google`, `facebook`) |
| `provider_user_id` | VARCHAR(255) | NOT NULL |
| `access_token` | TEXT | encrypted |
| `created_at` | TIMESTAMPTZ | NOT NULL |

### 3.4 `audit_logs` table

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `user_id` | UUID | nullable FK |
| `action` | VARCHAR(100) | NOT NULL (e.g., `LOGIN_SUCCESS`, `PASSWORD_CHANGED`) |
| `ip_address` | INET | nullable |
| `metadata` | JSONB | nullable |
| `created_at` | TIMESTAMPTZ | NOT NULL |

---

## 4. API Endpoints

### 4.1 Authentication

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| POST | `/api/v1/auth/register` | Register new user | No |
| POST | `/api/v1/auth/login` | Login, returns JWT + refresh token | No |
| POST | `/api/v1/auth/logout` | Revoke refresh token | Bearer JWT |
| POST | `/api/v1/auth/refresh` | Exchange refresh token for new access token | No (refresh token in body) |
| POST | `/api/v1/auth/verify-email` | Verify email with token | No |
| POST | `/api/v1/auth/forgot-password` | Send password-reset email | No |
| POST | `/api/v1/auth/reset-password` | Reset password with token | No |
| GET | `/.well-known/jwks.json` | Public key set for JWT verification | No |

### 4.2 User Profile

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/v1/users/me` | Get own profile | Bearer JWT |
| PATCH | `/api/v1/users/me` | Update own profile | Bearer JWT |
| POST | `/api/v1/users/me/change-password` | Change password | Bearer JWT |
| GET | `/api/v1/users/me/export` | GDPR data export | Bearer JWT |
| DELETE | `/api/v1/users/me` | Request account deletion | Bearer JWT |

### 4.3 Admin

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/v1/admin/users` | List users (paginated, filterable) | Bearer JWT (admin role) |
| GET | `/api/v1/admin/users/{id}` | Get user by ID | Bearer JWT (admin role) |
| PATCH | `/api/v1/admin/users/{id}/status` | Activate / deactivate user | Bearer JWT (admin role) |
| PATCH | `/api/v1/admin/users/{id}/role` | Assign role | Bearer JWT (admin role) |

### 4.4 Internal / Service-to-Service

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/api/v1/users/{id}` | Fetch user profile (for downstream services) | Service JWT |

### 4.5 Health

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health/live` | Liveness probe |
| GET | `/health/ready` | Readiness probe (checks DB) |
| GET | `/metrics` | Prometheus metrics |

---

## 5. Kafka Events

All events published to topic: **`user-events`**

| Event Type | Trigger | Key Payload Fields |
|------------|---------|-------------------|
| `user.registered` | Successful registration | `userId`, `email`, `role`, `timestamp` |
| `user.verified` | Email verification complete | `userId`, `timestamp` |
| `user.updated` | Profile or role change | `userId`, `changedFields[]`, `timestamp` |
| `user.password_changed` | Password change / reset | `userId`, `timestamp` |
| `user.locked` | Account locked after failed logins | `userId`, `lockoutUntil`, `timestamp` |
| `user.deleted` | Soft-delete requested | `userId`, `scheduledPurgeAt`, `timestamp` |

---

## 6. Security Design

### 6.1 JWT Strategy
- **Access token**: RS256, TTL 15 min, claims: `{ sub, email, role, iat, exp }`.
- **Refresh token**: opaque random 256-bit token, stored as bcrypt hash in `refresh_tokens` table.
- **JWKS endpoint**: `/.well-known/jwks.json` exposes RSA public key; rotated quarterly.

### 6.2 Password Policy
- Minimum 8 characters, at least 1 uppercase, 1 digit, 1 special character.
- bcrypt cost factor 12.
- Previous 5 passwords cannot be reused (store last 5 hashes).

### 6.3 Rate Limiting
- Kong enforces global rate limit: 100 req/min per IP.
- Service layer enforces login-specific limit: 5 failures / 15 min → lockout.

### 6.4 RBAC
- Roles: `customer`, `support`, `admin`.
- Middleware `requireRole(...roles)` guards admin endpoints.
- Service-to-service calls use a dedicated `service` role JWT issued by a machine account.

---

## 7. Observability

| Signal | Implementation |
|--------|---------------|
| Structured logs | Winston, JSON format, fields: `level`, `message`, `userId`, `requestId`, `duration` |
| Metrics | `prom-client`: `http_request_duration_seconds`, `auth_login_total`, `auth_failure_total` |
| Traces | OpenTelemetry SDK → Jaeger / OTLP collector |
| Errors | Sentry SDK, PII scrubbed before capture |
| Audit log | Written to `audit_logs` table for every auth event |

---

## 8. Deployment

### 8.1 Kubernetes Resources
- **Deployment**: 2 replicas minimum, `RollingUpdate` (maxSurge 1, maxUnavailable 0).
- **HPA**: min 2, max 10 pods; CPU target 70 %.
- **Service**: ClusterIP, port 3000.
- **ConfigMap**: non-secret env vars (DB host, Kafka brokers, log level).
- **Secret**: DB password, JWT private key, Kafka credentials (from AWS Secrets Manager via External Secrets Operator).
- **PodDisruptionBudget**: minAvailable 1.

### 8.2 Environment Variables

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_PRIVATE_KEY` | RS256 private key (PEM) |
| `JWT_PUBLIC_KEY` | RS256 public key (PEM) |
| `KAFKA_BROKERS` | Comma-separated broker list |
| `KAFKA_TOPIC_USER_EVENTS` | Default: `user-events` |
| `OAUTH2_GOOGLE_CLIENT_ID` | Google OAuth2 client ID |
| `OAUTH2_GOOGLE_CLIENT_SECRET` | Google OAuth2 client secret |
| `EMAIL_SERVICE_URL` | Transactional email service endpoint |
| `SENTRY_DSN` | Sentry error tracking DSN |
| `LOG_LEVEL` | `info` (prod), `debug` (dev) |

---

## 9. Integration Points

| System | Direction | Protocol | Purpose |
|--------|-----------|----------|---------|
| Kong API Gateway | Inbound | HTTPS/REST | TLS termination, rate-limiting, JWT pre-validation |
| PostgreSQL (AWS RDS) | Outbound | TCP/5432 | Persistent user data storage |
| Apache Kafka | Outbound | Kafka protocol | Publish `user-events` |
| External OAuth2 Provider | Outbound | HTTPS/OAuth2 | Social login authorization-code flow |
| Email Service | Outbound | HTTPS/REST | Send verification & password-reset emails |
| Order Management Service | Inbound | HTTPS/REST | Fetch user profile (`GET /api/v1/users/{id}`) |
| Prometheus | Inbound scrape | HTTP | Metrics collection |
| OpenTelemetry Collector | Outbound | OTLP/gRPC | Distributed traces |
```

---