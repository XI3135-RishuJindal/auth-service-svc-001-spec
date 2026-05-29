```markdown
# Spec: Auth Service (SVC-001)

## Purpose

The Auth Service is the authoritative identity and access management service for
the E-commerce Platform. It SHALL manage the full user lifecycle — registration,
authentication, profile management, and authorization — and expose these
capabilities via a secure RESTful API consumed by the API Gateway and peer
microservices.

---

## Technology & Runtime Stack

| Concern            | Technology                              |
|--------------------|-----------------------------------------|
| Language / Runtime | Node.js (LTS)                           |
| Framework          | Express.js                              |
| Deployment         | Docker container, Kubernetes (AWS EKS)  |
| Primary Data Store | PostgreSQL (AWS RDS)                    |
| Token Standard     | OAuth2 / JWT (RS256)                    |
| External Auth      | External Authentication Provider (OAuth2/HTTPS) |
| Messaging          | Apache Kafka (event publishing)         |
| Observability      | Prometheus metrics, ELK logging, OpenTelemetry tracing, Sentry error tracking |
| Security Transport | HTTPS (TLS 1.2+) on all endpoints       |

---

## Components

### 1. Auth Controller (`AuthController`)
Handles HTTP routing for all authentication-related endpoints. Delegates business
logic to `AuthService`.

### 2. User Controller (`UserController`)
Handles HTTP routing for user profile and role management endpoints. Delegates to
`UserService`.

### 3. Auth Domain Service (`AuthService`)
Core authentication logic: token issuance, validation, refresh, revocation, and
password management. Integrates with the External Auth Provider.

### 4. User Domain Service (`UserService`)
Core user management logic: registration, profile CRUD, role assignment.

### 5. User Repository (`UserRepository`)
Data access layer for the PostgreSQL User Database. Executes all SQL queries
related to user records.

### 6. Token Repository (`TokenRepository`)
Manages token lifecycle records (refresh tokens, revocation lists) in PostgreSQL.

### 7. Auth Provider Client (`AuthProviderClient`)
HTTP client for communicating with the External Authentication Provider over
OAuth2/HTTPS.

### 8. Kafka Event Publisher (`UserEventPublisher`)
Publishes user lifecycle events (registered, updated, deleted, role-changed) to
the Kafka Message Broker.

### 9. Middleware
- **JWT Validation Middleware**: Validates Bearer tokens on protected routes.
- **RBAC Middleware**: Enforces role-based access on admin-only routes.
- **Rate Limiting Middleware**: Prevents brute-force attacks on auth endpoints.
- **Request Validation Middleware**: Validates and sanitizes incoming request bodies.

---

## APIs

### POST /users/register
**Purpose**: Register a new user account.

**Inputs**:
| Field       | Type   | Required | Constraints                  |
|-------------|--------|----------|------------------------------|
| email       | string | Yes      | Valid email, unique           |
| password    | string | Yes      | Min 8 chars, complexity rules |
| firstName   | string | Yes      | Non-empty                    |
| lastName    | string | Yes      | Non-empty                    |

**Outputs**:
- `201 Created`: `{ userId, email, firstName, lastName, createdAt }`
- `400 Bad Request`: Validation errors
- `409 Conflict`: Email already registered

**Main Flow**:
1. Validate request body (email format, password strength).
2. Check for duplicate email in `UserRepository`.
3. Hash password (bcrypt).
4. Persist new user record via `UserRepository`.
5. Publish `user.registered` event via `UserEventPublisher`.
6. Return `201` with user summary (no password hash).

---

### POST /auth/login
**Purpose**: Authenticate a user and issue OAuth2 tokens.

**Inputs**:
| Field    | Type   | Required |
|----------|--------|----------|
| email    | string | Yes      |
| password | string | Yes      |

**Outputs**:
- `200 OK`: `{ accessToken, refreshToken, expiresIn, tokenType: "Bearer" }`
- `401 Unauthorized`: Invalid credentials
- `429 Too Many Requests`: Rate limit exceeded

**Main Flow**:
1. Validate request body.
2. Retrieve user by email from `UserRepository`.
3. Compare provided password against stored bcrypt hash.
4. On success, issue JWT access token (RS256, short-lived) and refresh token.
5. Persist refresh token record via `TokenRepository`.
6. Return token response.

---

### POST /auth/token/refresh
**Purpose**: Exchange a valid refresh token for a new access token.

**Inputs**:
| Field        | Type   | Required |
|--------------|--------|----------|
| refreshToken | string | Yes      |

**Outputs**:
- `200 OK`: `{ accessToken, expiresIn, tokenType: "Bearer" }`
- `401 Unauthorized`: Invalid or expired refresh token

**Main Flow**:
1. Validate refresh token signature and expiry.
2. Look up token record in `TokenRepository`; reject if revoked.
3. Issue new JWT access token.
4. Return new access token.

---

### POST /auth/logout
**Purpose**: Revoke the current session's refresh token.

**Inputs** (Authorization: Bearer `<accessToken>`):
| Field        | Type   | Required |
|--------------|--------|----------|
| refreshToken | string | Yes      |

**Outputs**:
- `204 No Content`: Token revoked
- `401 Unauthorized`: Invalid access token

**Main Flow**:
1. Validate Bearer access token via JWT Validation Middleware.
2. Mark refresh token as revoked in `TokenRepository`.
3. Return `204`.

---

### GET /users/{userId}
**Purpose**: Retrieve a user's profile.

**Authorization**: Bearer token required; user may only access their own profile
unless they hold an `admin` role.

**Outputs**:
- `200 OK`: `{ userId, email, firstName, lastName, roles, createdAt, updatedAt }`
- `401 Unauthorized`
- `403 Forbidden`
- `404 Not Found`

---

### PUT /users/{userId}
**Purpose**: Update a user's profile fields.

**Authorization**: Bearer token; own profile or admin.

**Inputs** (partial update):
| Field     | Type   | Required |
|-----------|--------|----------|
| firstName | string | No       |
| lastName  | string | No       |
| email     | string | No       |

**Outputs**:
- `200 OK`: Updated user object
- `400 Bad Request`: Validation errors
- `409 Conflict`: Email already taken

**Main Flow**:
1. Validate token and authorization.
2. Validate input fields.
3. Update record via `UserRepository`.
4. Publish `user.updated` event via `UserEventPublisher`.
5. Return updated user.

---

### POST /auth/password/reset-request
**Purpose**: Initiate a password reset by sending a reset link to the user's email.

**Inputs**:
| Field | Type   | Required |
|-------|--------|----------|
| email | string | Yes      |

**Outputs**:
- `202 Accepted`: Always returns accepted (prevents email enumeration)

**Main Flow**:
1. Look up user by email (silently no-op if not found).
2. Generate a time-limited, single-use reset token.
3. Persist reset token via `TokenRepository`.
4. Publish `user.password_reset_requested` event to Kafka (downstream email
   service consumes this).
5. Return `202`.

---

### POST /auth/password/reset
**Purpose**: Complete a password reset using a valid reset token.

**Inputs**:
| Field       | Type   | Required |
|-------------|--------|----------|
| resetToken  | string | Yes      |
| newPassword | string | Yes      |

**Outputs**:
- `200 OK`: Password updated
- `400 Bad Request`: Weak password or invalid token
- `410 Gone`: Token already used or expired

**Main Flow**:
1. Validate reset token from `TokenRepository`.
2. Hash new password.
3. Update user record via `UserRepository`.
4. Revoke reset token.
5. Publish `user.password_reset` event.
6. Return `200`.

---

### PUT /users/{userId}/roles
**Purpose**: Assign or update roles for a user (admin only).

**Authorization**: Bearer token with `admin` role.

**Inputs**:
| Field | Type     | Required |
|-------|----------|----------|
| roles | string[] | Yes      |

**Outputs**:
- `200 OK`: Updated user with new roles
- `403 Forbidden`: Caller lacks admin role
- `404 Not Found`: User not found

**Main Flow**:
1. Validate admin role via RBAC Middleware.
2. Validate role values against allowed role enum.
3. Update roles in `UserRepository`.
4. Publish `user.roles_changed` event.
5. Return updated user.

---

## Data Models

### User
| Field       | Type      | Constraints                        |
|-------------|-----------|------------------------------------|
| userId      | UUID      | PK, auto-generated                 |
| email       | string    | Unique, not null, valid email      |
| passwordHash| string    | bcrypt hash, not null              |
| firstName   | string    | Not null                           |
| lastName    | string    | Not null                           |
| roles       | string[]  | Default: `["customer"]`            |
| createdAt   | timestamp | Auto-set on insert                 |
| updatedAt   | timestamp | Auto-updated on change             |
| isActive    | boolean   | Default: true                      |

### RefreshToken
| Field      | Type      | Constraints                        |
|------------|-----------|------------------------------------|
| tokenId    | UUID      | PK                                 |
| userId     | UUID      | FK → User.userId                   |
| tokenHash  | string    | Hashed token value                 |
| expiresAt  | timestamp | Not null                           |
| revokedAt  | timestamp | Nullable; set on revocation        |
| createdAt  | timestamp | Auto-set                           |

### ResetToken
| Field      | Type      | Constraints                        |
|------------|-----------|------------------------------------|
| tokenId    | UUID      | PK                                 |
| userId     | UUID      | FK → User.userId                   |
| tokenHash  | string    | Hashed token value                 |
| expiresAt  | timestamp | Not null (short TTL, e.g. 1 hour)  |
| usedAt     | timestamp | Nullable; set on use               |
| createdAt  | timestamp | Auto-set                           |

---

## Interactions with Dependencies

### PostgreSQL (User Database)
- **Protocol**: SQL over TCP (via `pg` Node.js driver or ORM)
- **Operations**: CRUD on `users`, `refresh_tokens`, `reset_tokens` tables
- **Error behavior**: On connection failure, return `503 Service Unavailable`;
  retry with exponential backoff (max 3 attempts)

### External Authentication Provider
- **Protocol**: OAuth2 / HTTPS
- **Operations**: Token federation, identity verification for social login (TODO:
  clarify exact OAuth2 flows — authorization code vs. client credentials)
- **Error behavior**: On provider timeout (>3 s), return `502 Bad Gateway`;
  circuit breaker pattern to prevent cascade failures

### Apache Kafka (Message Broker)
- **Protocol**: Kafka producer (async, fire-and-forget with at-least-once delivery)
- **Topics**:
  - `user.registered`
  - `user.updated`
  - `user.roles_changed`
  - `user.password_reset_requested`
  - `user.password_reset`
- **Error behavior**: On Kafka unavailability, log error and continue (non-blocking);
  implement retry queue for critical events

### API Gateway (Kong)
- **Protocol**: REST / HTTPS (inbound)
- **Behavior**: Kong routes `/users/*` and `/auth/*` paths to this service;
  Kong handles TLS termination and rate limiting at the gateway level

---

## Key Flows

### Flow 1: User Registration
1. Client sends `POST /users/register` with credentials.
2. `AuthController` receives request; `RequestValidationMiddleware` validates body.
3. `UserService.register()` checks for duplicate email via `UserRepository`.
4. Password is hashed with bcrypt (cost factor ≥ 12).
5. New `User` record is persisted via `UserRepository`.
6. `UserEventPublisher` publishes `user.registered` to Kafka.
7. Response `201` with user summary returned to client.

### Flow 2: Login & Token Issuance
1. Client sends `POST /auth/login`.
2. `AuthController` delegates to `AuthService.login()`.
3. `UserRepository` fetches user by email.
4. bcrypt comparison of provided password vs. stored hash.
5. On match: JWT access token (RS256, 15-min TTL) and refresh token (UUID, 30-day TTL) generated.
6. Refresh token persisted via `TokenRepository`.
7. Token pair returned to client.

### Flow 3: Token Refresh
1. Client sends `POST /auth/token/refresh` with refresh token.
2. `AuthService.refreshToken()` validates token signature and expiry.
3. `TokenRepository` checks token is not revoked.
4. New access token issued and returned.

### Flow 4: Password Reset
1. Client sends `POST /auth/password/reset-request`.
2. `AuthService` generates a signed, time-limited reset token.
3. Token persisted; `user.password_reset_requested` event published to Kafka.
4. Downstream email service (Background Worker) consumes event and sends email.
5. User clicks link → `POST /auth/password/reset` with token + new password.
6. Token validated, password updated, token revoked, event published.

---

## Non-Functional Requirements

| Attribute     | Requirement                                                  |
|---------------|--------------------------------------------------------------|
| Availability  | 99.9% uptime (platform SLA)                                  |
| Latency       | p99 < 200 ms for login and token validation                  |
| Security      | All endpoints over HTTPS; tokens signed RS256; bcrypt ≥ 12  |
| Scalability   | Horizontally scalable via Kubernetes HPA                     |
| Compliance    | GDPR (data minimization, right to erasure); SOC 2 Type II    |
| Observability | Prometheus metrics, ELK logs, OpenTelemetry traces, Sentry   |
```

---