```markdown
# Spec — Auth Service (SVC-001)
**Feature slug**: `auth-service-svc-001`
**Service**: User Management Service (Auth Service)
**Version**: 1.0.0
**Status**: Draft

---

## 1. Overview

The Auth Service is the single source of truth for user identity on the E-Commerce Platform.
It handles user registration, credential management, OAuth2-based authentication, JWT issuance,
profile management, and account lifecycle events. All other platform services rely on tokens
issued by this service to authorise requests.

---

## 2. Business Objectives

| Objective | Metric |
|-----------|--------|
| Increase user registrations | +30 % in Q1 post-launch |
| Secure all platform access | 100 % of API calls authenticated via JWT |
| GDPR & SOC 2 compliance | Zero compliance violations at audit |
| High availability | 99.9 % uptime SLA |

---

## 3. Actors

| Actor | Description |
|-------|-------------|
| **End User** | Registers, logs in, manages their own profile via Web or Mobile app |
| **Admin User** | Manages user accounts, roles, and access rights via Admin Dashboard |
| **API Gateway (Kong)** | Upstream proxy; forwards authenticated requests after TLS termination |
| **Order Management Service** | Downstream consumer; reads user profile data |
| **Message Broker (Kafka)** | Receives `user-events` published by this service |
| **Authentication Provider** | External OAuth2 IdP (e.g., Google, Facebook) for social login |

---

## 4. User Stories

### 4.1 Registration
- **US-01** As an End User, I want to register with my email and password so that I can access the platform.
- **US-02** As an End User, I want to register via a social OAuth2 provider (Google/Facebook) so that I don't need to manage a separate password.
- **US-03** As an End User, I want to receive an email verification link after registration so that my account is confirmed.

### 4.2 Authentication
- **US-04** As an End User, I want to log in with my email and password and receive a JWT access token and refresh token.
- **US-05** As an End User, I want my access token to expire after 15 minutes and be renewable via a refresh token (valid 7 days).
- **US-06** As an End User, I want to log out and have my refresh token invalidated immediately.
- **US-07** As an End User, I want to be locked out after 5 consecutive failed login attempts within 15 minutes.

### 4.3 Profile Management
- **US-08** As an End User, I want to view and update my profile (name, phone, address) so that my information stays current.
- **US-09** As an End User, I want to change my password by providing my current password and a new one.
- **US-10** As an End User, I want to request a password-reset email if I forget my password.

### 4.4 Admin Operations
- **US-11** As an Admin User, I want to list, search, and filter all users so that I can manage the user base.
- **US-12** As an Admin User, I want to deactivate or reactivate a user account.
- **US-13** As an Admin User, I want to assign or revoke roles (customer, admin, support) for a user.

### 4.5 Compliance
- **US-14** As an End User (GDPR), I want to export all my personal data as a JSON file.
- **US-15** As an End User (GDPR), I want to request account deletion; data must be purged within 30 days.

---

## 5. Functional Requirements

| ID | Requirement |
|----|-------------|
| FR-01 | Service MUST expose a `POST /api/v1/auth/register` endpoint accepting `email`, `password`, `firstName`, `lastName`. |
| FR-02 | Service MUST validate email uniqueness before persisting a new user. |
| FR-03 | Service MUST hash passwords with bcrypt (cost ≥ 12) before storage. |
| FR-04 | Service MUST issue a signed JWT (RS256) access token (TTL 15 min) and a refresh token (TTL 7 days) on successful login. |
| FR-05 | Service MUST expose `GET /.well-known/jwks.json` for public key distribution. |
| FR-06 | Service MUST publish a `user.registered` Kafka event on successful registration. |
| FR-07 | Service MUST publish a `user.updated` Kafka event on profile or role changes. |
| FR-08 | Service MUST publish a `user.deleted` Kafka event on account deletion. |
| FR-09 | Service MUST enforce account lockout after 5 failed logins within 15 minutes. |
| FR-10 | Service MUST support OAuth2 authorization-code flow for social login providers. |
| FR-11 | Service MUST provide `GET /api/v1/users/{id}` for downstream services to fetch user profiles. |
| FR-12 | Service MUST provide `GET /api/v1/users/me/export` for GDPR data export. |
| FR-13 | Service MUST soft-delete users and schedule hard-delete after 30 days. |
| FR-14 | Service MUST expose `/health/ready` and `/health/live` probes. |

---

## 6. Non-Functional Requirements

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-01 | Performance | P99 `/auth/token` latency ≤ 200 ms at 500 RPS |
| NFR-02 | Performance | P99 `/users/{id}` latency ≤ 100 ms |
| NFR-03 | Availability | 99.9 % uptime; zero-downtime rolling deployments |
| NFR-04 | Security | All tokens RS256-signed; no HS256 permitted |
| NFR-05 | Security | PII encrypted at rest (RDS encryption enabled) |
| NFR-06 | Scalability | HPA triggers at 70 % CPU; min 2 replicas, max 10 |
| NFR-07 | Observability | Structured JSON logs; Prometheus `/metrics` endpoint |
| NFR-08 | Compliance | GDPR data export & deletion; SOC 2 audit log |

---

## 7. Constraints

- Must run as a Docker container on Kubernetes (existing cluster).
- Must use PostgreSQL on AWS RDS — no schema changes to other services' databases.
- Must integrate with Kong API Gateway for upstream TLS and rate-limiting.
- Must publish events to the existing Kafka cluster (`user-events` topic).
- No direct synchronous calls to other microservices (use events or read-only REST).

---

## 8. Acceptance Criteria

| ID | Criterion |
|----|-----------|
| AC-01 | A new user can register, receive a verification email, verify, and log in successfully. |
| AC-02 | A valid JWT is returned on login; the token is verifiable using the JWKS endpoint. |
| AC-03 | After 5 failed logins, the account is locked and returns HTTP 429 with a retry-after header. |
| AC-04 | A `user.registered` Kafka event is emitted within 500 ms of successful registration. |
| AC-05 | An admin can deactivate a user; subsequent login attempts return HTTP 403. |
| AC-06 | GDPR export returns all PII fields for the requesting user in JSON format. |
| AC-07 | Soft-deleted users are excluded from all queries; hard-delete job runs after 30 days. |
| AC-08 | `/health/ready` returns HTTP 200 only when DB connection is healthy. |
| AC-09 | All endpoints return structured error responses (`{ "error": { "code": "...", "message": "..." } }`). |
| AC-10 | CI pipeline passes: lint, unit tests (≥ 80 % coverage), integration tests, SAST scan. |
```

---