```markdown
# Constitution — E-Commerce Platform · Auth Service (SVC-001)

## 1. Purpose
This constitution governs all specification, design, and implementation decisions for the
**Auth Service (User Management Service, SVC-001)** within the E-Commerce Platform. It is
the authoritative source of guardrails for any AI coding agent or human contributor working
on this service.

---

## 2. Architectural Principles

| Principle | Mandate |
|-----------|---------|
| **Security-First** | Every endpoint must enforce OAuth2 bearer-token validation. No unauthenticated surface area is permitted. |
| **Microservice Boundary** | Auth Service owns *only* user identity, credentials, profiles, and session tokens. It must not embed business logic belonging to other services. |
| **Polyglot Persistence** | PostgreSQL (AWS RDS) is the canonical store for user data. No other persistent store may be introduced without an ADR. |
| **Async by Default** | State-change events (user created, password changed, account locked) MUST be published to the Kafka `user-events` topic. Synchronous side-effects to other services are forbidden. |
| **Stateless Service** | The service process itself is stateless. Session state lives in JWT claims or Redis (if refresh-token rotation is added). |
| **API-First** | All capabilities are exposed via versioned RESTful endpoints (`/api/v1/…`). No internal RPC shortcuts. |

---

## 3. Technology Guardrails

| Concern | Mandated Choice |
|---------|----------------|
| Runtime | Node.js (LTS) + Express |
| Auth Protocol | OAuth2 / OpenID Connect; JWT (RS256) |
| Database | PostgreSQL 15+ on AWS RDS |
| Container | Docker image, deployed on Kubernetes |
| Message Bus | Apache Kafka (`user-events` topic) |
| API Gateway | Kong (handles TLS termination & rate-limiting upstream) |
| Observability | Prometheus metrics, ELK structured logs, OpenTelemetry traces, Sentry errors |
| Secrets | AWS Secrets Manager or Kubernetes Secrets — never hard-coded |

---

## 4. Quality Standards

### 4.1 Testing
- **Unit tests**: ≥ 80 % line coverage for all service-layer modules.
- **Integration tests**: Every API endpoint must have at least one happy-path and one error-path test against a real PostgreSQL test container.
- **Security tests**: OWASP Top-10 checks must pass in CI (use `npm audit` + SAST scan).
- **Contract tests**: Pact consumer-driven contracts for downstream services that call Auth Service.

### 4.2 Performance
- P99 latency for `/auth/token` ≤ 200 ms under 500 RPS.
- P99 latency for `/users/{id}` ≤ 100 ms.
- Horizontal pod autoscaling triggers at 70 % CPU.

### 4.3 Availability
- SLA: 99.9 % uptime (≤ 8.7 h downtime/year).
- Zero-downtime rolling deployments via Kubernetes `RollingUpdate` strategy.
- Readiness and liveness probes required on `/health/ready` and `/health/live`.

### 4.4 Security
- All tokens signed with RS256; public key exposed at `/.well-known/jwks.json`.
- Passwords hashed with bcrypt (cost factor ≥ 12).
- Rate-limit login attempts: max 5 failures per 15 min per IP (enforced at Kong + service layer).
- PII fields (email, phone) encrypted at rest using AWS RDS encryption.
- GDPR: soft-delete with 30-day purge window; data-export endpoint required.

### 4.5 Compliance
- GDPR — user data export & deletion endpoints mandatory.
- SOC 2 Type II — audit log for every authentication event.

---

## 5. Definition of Done
A feature is done when:
1. All acceptance criteria in `spec.md` are met and verified by tests.
2. Code reviewed and approved by ≥ 1 peer.
3. CI pipeline (lint → test → SAST → build → push) is green.
4. Kubernetes manifests updated and deployed to Staging without errors.
5. Runbook updated if operational behaviour changes.
6. Kafka event schema registered in the schema registry (if new event type).
```

---