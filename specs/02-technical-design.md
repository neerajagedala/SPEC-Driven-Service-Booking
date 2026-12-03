# Phase 3: Architecture and Technical Design

> Status: Draft v0.1. Design only: no application code.
> Input documents: `specs/00-requirements.md` (Phase 1), `specs/01-feature-specs.md` (Phase 2), `README.md` (Stage 1 overview).
> All technical decisions in Section 11 are **PROPOSED** until the project author accepts them.

## 1. What this document is

Phase 2 said **what each feature must do**. This document says **how the system is built to do it**: the architecture, the database, the API contract, the backend layers, the security design, and the frontend structure.

**Rule:** every design choice must trace back to a spec rule. If a design element answers no spec, ask why it exists.

**Contents**

1. What this document is
2. Architecture overview
3. Who is responsible for what
4. Database design
5. API contract
6. Backend design (Spring Boot)
7. Security design
8. Frontend design (React)
9. Using AI in this phase
10. Gaps and inconsistencies found
11. Technical decisions (with reasons)
12. Next step: Phase 4

---

## 2. Architecture overview

```
 Browser (React app)
        │  HTTPS, JSON
        ▼
 Spring Boot REST API  ──────►  PostgreSQL
 (one application)               (one database)
```

- **One backend application** (modular monolith), organized by feature. No microservices: 10 to 50 jobs a day does not need them, and they would add deployment work without helping us learn SDD.
- **Stateless backend:** no user data is kept in server memory between requests (README goal "no bottlenecks"). Login information travels in a token.
- **One database,** and the database itself enforces the most important rule: **no overlapping bookings for a worker**.

**Technology (from your preferred stack)**

| Part | Choice |
|---|---|
| Backend | Java 21, Spring Boot 3, Spring Security, Spring Data JPA (Hibernate), Maven |
| Database | PostgreSQL 16, with Flyway for versioned SQL migrations |
| Frontend | React with TypeScript, Vite, Material UI (MUI), React Router |
| API documentation | OpenAPI 3 contract in `specs/openapi.yaml`, shown with Swagger UI (springdoc-openapi) |
| Testing | JUnit 5, Mockito, Spring Boot Test with Testcontainers (a real PostgreSQL in tests), React Testing Library, Postman |
| Delivery | Git and GitHub, Docker, GitHub Actions |

---

## 3. Who is responsible for what

| Concern | Frontend | Backend | Database |
|---|---|---|---|
| Field validation | Early hints only (comfort) | **The real validation** (SPEC rules and exact messages) | Final safety net (CHECK constraints, types, lengths) |
| Permissions | Hides buttons the role cannot use | **Decides** who can do what (CR-1, CR-2, CR-3) | Not involved |
| Status changes | Shows allowed buttons | **Enforces** the status table (Phase 2, Section 4) | CHECK on allowed values |
| No overlapping bookings | Not involved | Turns a clash into a clear message (409) | **Enforces it** (exclusion constraint) |
| Messages | Shows them | Creates them | Not involved |

**Principle:** never trust the frontend. A user can call the API without the screen. The backend must re-check everything, and the database must protect the data even if the backend has a bug.

---

## 4. Database design

### 4.1 Entity relationships

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : "customer of"
    USERS ||--o{ BOOKINGS : "worker on"
    SERVICES ||--o{ BOOKINGS : "booked as"
    USERS ||--o{ WORKER_SKILLS : "has"
    SERVICES ||--o{ WORKER_SKILLS : "needed for"
```

One user table holds customers, workers, and admins, separated by the `role` column.

### 4.2 Tables

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE users (
  id               BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name             VARCHAR(100) NOT NULL,
  phone            VARCHAR(10)  NOT NULL UNIQUE,
  email            VARCHAR(120) NOT NULL,
  password_hash    VARCHAR(100) NOT NULL,
  role             VARCHAR(20)  NOT NULL CHECK (role IN ('CUSTOMER','WORKER','ADMIN')),
  active           BOOLEAN      NOT NULL DEFAULT TRUE,
  failed_attempts  INT          NOT NULL DEFAULT 0,
  first_failed_at  TIMESTAMPTZ,
  locked_until     TIMESTAMPTZ,
  created_at       TIMESTAMPTZ  NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ux_users_email ON users (lower(email));

CREATE TABLE services (
  id                BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name              VARCHAR(80) NOT NULL,
  duration_minutes  INT NOT NULL
      CHECK (duration_minutes BETWEEN 15 AND 480 AND duration_minutes % 15 = 0),
  active            BOOLEAN NOT NULL DEFAULT TRUE
);
CREATE UNIQUE INDEX ux_services_name ON services (lower(name));

CREATE TABLE worker_skills (
  worker_id   BIGINT NOT NULL REFERENCES users(id),
  service_id  BIGINT NOT NULL REFERENCES services(id),
  PRIMARY KEY (worker_id, service_id)
);

CREATE TABLE bookings (
  id             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id    BIGINT NOT NULL REFERENCES users(id),
  service_id     BIGINT NOT NULL REFERENCES services(id),
  worker_id      BIGINT REFERENCES users(id),
  start_time     TIMESTAMPTZ NOT NULL,
  end_time       TIMESTAMPTZ NOT NULL,
  address        VARCHAR(250) NOT NULL,
  details        VARCHAR(500),
  status         VARCHAR(20) NOT NULL CHECK (status IN
                   ('REQUESTED','CONFIRMED','ASSIGNED','IN_PROGRESS','COMPLETED','CANCELLED')),
  cancel_reason  VARCHAR(200),
  cancelled_by   BIGINT REFERENCES users(id),
  version        BIGINT NOT NULL DEFAULT 0,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (end_time > start_time),
  CHECK (status IN ('REQUESTED','CONFIRMED','CANCELLED') OR worker_id IS NOT NULL)
);
```

**Notes**
- `end_time` is stored when the booking is created (start plus the service duration at that moment). That is why changing a service's duration affects only new bookings (SPEC-008 BR-8).
- `version` supports "the first change wins" when two users change a booking at the same time (Section 6.4).
- `failed_attempts`, `first_failed_at`, and `locked_until` implement the login block (SPEC-001 BR-4).
- A cancelled booking keeps its `worker_id` for history. The overlap rule ignores it (below).

### 4.3 The overlap rule inside the database

```sql
-- A worker cannot have two overlapping ASSIGNED or IN_PROGRESS bookings
ALTER TABLE bookings ADD CONSTRAINT no_worker_overlap
  EXCLUDE USING gist (
    worker_id WITH =,
    tstzrange(start_time, end_time, '[)') WITH &&
  )
  WHERE (worker_id IS NOT NULL AND status IN ('ASSIGNED','IN_PROGRESS'));

-- A customer cannot have two active bookings for the same service at overlapping times
ALTER TABLE bookings ADD CONSTRAINT no_customer_duplicate
  EXCLUDE USING gist (
    customer_id WITH =,
    service_id  WITH =,
    tstzrange(start_time, end_time, '[)') WITH &&
  )
  WHERE (status IN ('REQUESTED','CONFIRMED','ASSIGNED','IN_PROGRESS'));
```

**How to read it:** "no two rows with the same worker and overlapping time ranges, counting only ASSIGNED and IN_PROGRESS rows." The range `[)` includes the start and excludes the end, so a booking ending at 11:00 and another starting at 11:00 do **not** clash. That matches the Phase 2 overlap rule exactly.

**Why this answers the Phase 2 checkpoint question (SPEC-004, why the check and the assignment must be one step):** if the application first checked "is the worker free?" and then, as a second step, saved the assignment, two Admins could both pass the check at the same moment and both save. The database rule makes the check and the save **one atomic step**. When two requests clash, PostgreSQL accepts one and rejects the other with error code `23P01`, and the backend turns that into the 409 message.

**Consequence for the double-click case (SPEC-002 AC-6):** the second identical request breaks `no_customer_duplicate` and returns 409, with no extra code.

**Not in the database (checked in the backend):** the limit of 5 REQUESTED bookings per customer (SPEC-002 BR-6). Two requests at the same moment could exceed it by one. We accept this small risk for Stage 1 because the harm is low.

### 4.4 Indexes (each matches a screen or query)

```sql
CREATE INDEX ix_bookings_customer     ON bookings (customer_id, start_time DESC);          -- "My bookings"
CREATE INDEX ix_bookings_status_start ON bookings (status, start_time);                    -- Admin list and filters
CREATE INDEX ix_bookings_worker_start ON bookings (worker_id, start_time)
  WHERE worker_id IS NOT NULL;                                                             -- "My jobs"
```

The two exclusion constraints already create indexes that help overlap searches.

### 4.5 Time handling

- All times are stored as `TIMESTAMPTZ` (an exact moment in time).
- The business time zone is India Standard Time (CR-9). Business hours (08:00 to 20:00) and "2 hours ahead" are calculated in that zone.
- The API sends and receives ISO-8601 date-times with an offset, for example `2026-12-10T10:00:00+05:30`.

### 4.6 Migrations

SQL files in `backend/src/main/resources/db/migration/` named `V1__init.sql`, `V2__...sql`. Flyway runs them in order. The database schema is therefore versioned in Git, like the specs.

---

## 5. API contract

### 5.1 Standard error format (every error)

```json
{
  "timestamp": "2026-12-10T09:15:30+05:30",
  "status": 400,
  "code": "VALIDATION_FAILED",
  "message": "Please correct the highlighted fields",
  "fieldErrors": [
    { "field": "address", "message": "Please enter your full address (10 to 250 characters)" },
    { "field": "startDateTime", "message": "Please choose a time on the quarter hour (for example 10:15)" }
  ]
}
```

`fieldErrors` appears only for 400. The `message` text always comes from the Phase 2 specs.

| code | HTTP | When |
|---|---|---|
| VALIDATION_FAILED | 400 | Any invalid field (CR-4) |
| UNAUTHENTICATED | 401 | Not logged in, expired login, wrong password (CR-1) |
| FORBIDDEN | 403 | Role not allowed, disabled account (CR-2) |
| NOT_FOUND | 404 | Missing record, or someone else's record (CR-3) |
| CONFLICT | 409 | Status or clash conflicts, duplicates (CR-5) |
| BUSINESS_RULE | 422 | A business rule refuses the action (CR-5) |
| TOO_MANY_ATTEMPTS | 429 | Login blocked (SPEC-001 BR-4) |
| INTERNAL_ERROR | 500 | Unexpected problem (CR-8) |

### 5.2 Endpoints

Base path: `/api`. All endpoints except register and login need the login token in the header `Authorization: Bearer <token>`.

| Method and path | Role | Spec | Success | Main errors |
|---|---|---|---|---|
| `POST /api/auth/register` | Anyone | 001 | 201 | 400, 409 |
| `POST /api/auth/login` | Anyone | 001 | 200 + token | 400, 401, 403, 429 |
| `GET /api/services` | Any logged-in | 002, 008 | 200 | 401 |
| `POST /api/bookings` | Customer | 002 | 201 | 400, 409, 422 |
| `GET /api/bookings/my` | Customer | 006 | 200 (paged) | 400 |
| `GET /api/bookings/{id}` | Customer (own), Admin | 006 | 200 | 404 |
| `GET /api/bookings` | Admin | 006 | 200 (paged) | 400 |
| `PUT /api/bookings/{id}/approve` | Admin | 003 | 200 | 404, 409, 422 |
| `GET /api/bookings/{id}/available-workers` | Admin | 004 | 200 | 404, 409 |
| `PUT /api/bookings/{id}/assign` | Admin | 004 | 200 | 400, 404, 409, 422 |
| `PUT /api/bookings/{id}/cancel` | Customer (own), Admin | 007 | 200 | 400, 404, 409, 422 |
| `GET /api/jobs/my` | Worker | 005 | 200 (paged) | 400 |
| `PUT /api/jobs/{id}/status` | Worker | 005 | 200 | 400, 404, 409, 422 |
| `POST /api/admin/workers` | Admin | 008 | 201 | 400, 409 |
| `GET /api/admin/workers` | Admin | 008 | 200 (paged) | 400 |
| `PUT /api/admin/workers/{id}/skills` | Admin | 008 | 200 | 400, 404, 409 |
| `PUT /api/admin/workers/{id}/disable` | Admin | 008 | 200 | 404, 409 |
| `POST /api/admin/services` | Admin | 008 | 201 | 400, 409 |
| `PUT /api/admin/services/{id}` | Admin | 008 | 200 | 400, 404, 409 |
| `PUT /api/admin/services/{id}/deactivate` | Admin | 008 | 200 | 404 |

The rows for `GET /api/bookings/{id}`, `available-workers`, and the admin worker and service endpoints are new. They close the gaps found in Phase 2, Section 14.

### 5.3 Worked contract: create a booking request (SPEC-002)

**Request** `POST /api/bookings`

```json
{
  "serviceId": 3,
  "startDateTime": "2026-12-10T10:00:00+05:30",
  "address": "Flat 4B, Rose Street, Sample Town",
  "details": "Kitchen tap is leaking"
}
```

**Response** `201 Created`

```json
{
  "id": 101,
  "serviceName": "Tap repair",
  "startTime": "2026-12-10T10:00:00+05:30",
  "endTime": "2026-12-10T11:00:00+05:30",
  "address": "Flat 4B, Rose Street, Sample Town",
  "details": "Kitchen tap is leaking",
  "status": "REQUESTED",
  "statusMessage": "Request received. We will confirm it soon."
}
```

The request has **no** `status`, `workerId`, or `customerId` fields. Extra fields are ignored (SPEC-002 AC-9).

**Worker already booked** `409 Conflict` (SPEC-004)

```json
{
  "timestamp": "2026-12-09T15:20:10+05:30",
  "status": 409,
  "code": "CONFLICT",
  "message": "This worker is already booked from 10:00 to 11:00"
}
```

### 5.4 The same contract as OpenAPI (template)

Save as `specs/openapi.yaml` and extend it endpoint by endpoint. Write the contract **before** the code.

```yaml
openapi: 3.0.3
info:
  title: Service Booking Platform API
  version: 0.1.0
paths:
  /api/bookings:
    post:
      summary: Create a booking request
      tags: [Bookings]
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateBookingRequest'
      responses:
        '201':
          description: Booking request created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookingResponse'
        '400': { $ref: '#/components/responses/ValidationError' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
        '409': { $ref: '#/components/responses/Conflict' }
        '422': { $ref: '#/components/responses/BusinessRule' }
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    CreateBookingRequest:
      type: object
      required: [serviceId, startDateTime, address]
      properties:
        serviceId:     { type: integer, format: int64 }
        startDateTime: { type: string, format: date-time }
        address:       { type: string, minLength: 10, maxLength: 250 }
        details:       { type: string, maxLength: 500 }
    BookingResponse:
      type: object
      properties:
        id:            { type: integer, format: int64 }
        serviceName:   { type: string }
        startTime:     { type: string, format: date-time }
        endTime:       { type: string, format: date-time }
        address:       { type: string }
        details:       { type: string }
        status:        { type: string, enum: [REQUESTED, CONFIRMED, ASSIGNED, IN_PROGRESS, COMPLETED, CANCELLED] }
        statusMessage: { type: string }
    ErrorResponse:
      type: object
      properties:
        timestamp:   { type: string, format: date-time }
        status:      { type: integer }
        code:        { type: string }
        message:     { type: string }
        fieldErrors:
          type: array
          items:
            type: object
            properties:
              field:   { type: string }
              message: { type: string }
  responses:
    ValidationError: { description: Invalid fields, content: { application/json: { schema: { $ref: '#/components/schemas/ErrorResponse' } } } }
    Unauthenticated: { description: Not logged in, content: { application/json: { schema: { $ref: '#/components/schemas/ErrorResponse' } } } }
    Forbidden:       { description: Not allowed, content: { application/json: { schema: { $ref: '#/components/schemas/ErrorResponse' } } } }
    Conflict:        { description: Status or clash conflict, content: { application/json: { schema: { $ref: '#/components/schemas/ErrorResponse' } } } }
    BusinessRule:    { description: Business rule refused the action, content: { application/json: { schema: { $ref: '#/components/schemas/ErrorResponse' } } } }
```

### 5.5 Different response shapes for different roles

To protect privacy (NFR-2, SD-5), each role gets its **own response type**, so a field cannot leak by mistake.

| Response type | Used by | Customer phone | Customer address | Worker name | Worker phone |
|---|---|---|---|---|---|
| `CustomerBookingResponse` | Customer | (own) | (own) | Yes | **No** |
| `WorkerJobResponse` | Worker | Yes | Yes | (self) | (self) |
| `AdminBookingResponse` | Admin | Yes | Yes | Yes | Yes |

---

## 6. Backend design (Spring Boot)

### 6.1 Package structure (by feature)

```
com.servicebooking
├── auth          AuthController, AuthService, JwtService, LoginAttemptService
├── user          User, UserRepository, AdminWorkerController, WorkerService
├── catalog       Service (entity), ServiceRepository, ServiceController, AdminServiceController
├── booking       Booking, BookingRepository, BookingController, BookingService,
│                 BookingStatusRules, BookingMapper, dto/...
├── job           JobController, JobService   (worker view of bookings)
├── security      SecurityConfig, JwtAuthenticationFilter
└── common        ApiError, GlobalExceptionHandler, BusinessException classes, TimeConfig
```

### 6.2 Layers and what each one does

| Layer | Responsibility | Must not |
|---|---|---|
| Controller | Receives HTTP, checks the input shape, calls one service method, returns the DTO | Contain business rules |
| Service | Business rules, status changes, transactions | Know about HTTP |
| Repository | Database access (Spring Data JPA) | Contain business rules |
| Entity | The table rows | Be returned directly in an API |
| DTO | The request and response shapes in Section 5 | Contain logic |

### 6.3 Where each Phase 2 rule lives

| Rule | Where |
|---|---|
| Field lengths, formats, required fields | Bean Validation on request DTOs, with the exact messages from the specs |
| 2-hour lead time, 30-day limit, business hours, quarter-hour start | `BookingService` (uses the clock and the business time zone) |
| Allowed status changes (Phase 2, Section 4) | `BookingStatusRules` (one class holding the whole table) |
| Skill check, worker active, start time not passed | `BookingService.assign` |
| No overlap for a worker | **Database** exclusion constraint, then caught in the service |
| No duplicate booking by one customer | **Database** exclusion constraint, then caught in the service |
| Max 5 REQUESTED bookings per customer | `BookingService.create` (count query) |
| Customer sees only own bookings (404 rule) | Repository methods filtered by owner: `findByIdAndCustomerId`, `findByIdAndWorkerId` |
| Role permissions | `@PreAuthorize` on controller methods |
| Login block after 5 wrong tries | `LoginAttemptService` |
| Message text | Constants in one `Messages` class, so a spec change edits one place |

### 6.4 Concurrency design

- **Overlaps:** the database exclusion constraints (Section 4.3). `BookingService.assign` saves in one transaction. If PostgreSQL reports error `23P01`, the service finds the conflicting booking and throws a conflict error carrying its start and end times, which become the message "This worker is already booked from 10:00 to 11:00".
- **Two people changing the same booking:** the `version` column with JPA optimistic locking (`@Version`). The first save wins. The second gets an optimistic-lock failure, which the exception handler turns into 409 "This booking was just changed by someone else. Please refresh."

```mermaid
sequenceDiagram
    participant A1 as Admin 1
    participant A2 as Admin 2
    participant API as Booking API
    participant DB as PostgreSQL
    A1->>API: Assign Ravi to booking B1 (10:00 to 11:00)
    A2->>API: Assign Ravi to booking B2 (10:00 to 11:00)
    API->>DB: Save B1 as ASSIGNED to Ravi
    API->>DB: Save B2 as ASSIGNED to Ravi
    DB-->>API: B1 accepted
    DB-->>API: B2 rejected (overlap rule)
    API-->>A1: 200 Worker assigned
    API-->>A2: 409 This worker is already booked from 10:00 to 11:00
```

### 6.5 Transactions

Each state-changing service method is one transaction (`@Transactional`). If anything fails, nothing is saved. Read-only methods use `@Transactional(readOnly = true)`.

### 6.6 Error handling

One `GlobalExceptionHandler` (`@RestControllerAdvice`) converts every exception into the error format in Section 5.1. It is the **only** place that decides HTTP status codes. Unexpected exceptions are logged with details and returned as the safe 500 message (CR-8).

### 6.7 Paging

Controllers accept `page` and `size` and validate them against CR-7 (size 1 to 50, default 20) before calling the service. Responses contain the items, the page number, the page size, the total count, and the total pages.

---

## 7. Security design

| Topic | Design |
|---|---|
| Login | `POST /api/auth/login` checks email and password. The password check uses BCrypt |
| Token | JWT, signed with a secret key kept in an environment variable (never in Git). Contains the user id, the role, and an expiry of 8 hours (SPEC-001 BR-5). No refresh token in Stage 1 |
| Each request | A filter reads the `Authorization` header, checks the token, and sets the logged-in user. No server session (stateless) |
| Role checks | `@PreAuthorize("hasRole('ADMIN')")` and similar on controller methods |
| Object-level checks | The service always queries with the owner id (the 404 rule). A customer asking for another customer's booking simply gets "Not found" |
| Login block | After 5 wrong passwords within 15 minutes, `locked_until` is set 15 minutes ahead. The blocked user gets 429 even with the right password (SPEC-001 AC-7) |
| Same message for wrong email and wrong password | Login always answers "Email or password is wrong" (SPEC-001 BR-6) |
| Passwords | BCrypt hashes only. Never logged, never in a response (CR-10) |
| Registration | The role is never read from the request (SPEC-001 BR-1) |
| CORS | Only the frontend's own address is allowed |
| Transport | HTTPS in production |
| Secrets | Database password and JWT key come from environment variables |
| Logs | No passwords, no tokens, no full personal data |

**Frontend token storage:** Stage 1 keeps the token in `sessionStorage`, so users stay logged in while the tab is open but not forever. A safer option (an httpOnly cookie) comes in a later hardening stage.

---

## 8. Frontend design (React)

### 8.1 Structure

```
frontend/src
├── api/          one small function per endpoint, one shared HTTP client (adds the token, reads the error format)
├── auth/         login state, route guards by role
├── features/
│   ├── customer/ NewBooking (3 steps), MyBookings, BookingDetails
│   ├── worker/   MyJobs, JobDetails
│   └── admin/    Requests, BookingDetails (approve, assign, cancel), AllBookings, Workers, Services
├── components/   shared pieces (StatusChip, ConfirmDialog, Pager)
└── routes        /customer/*, /worker/*, /admin/*
```

### 8.2 Screens linked to specs

| Screen | Role | Spec | API |
|---|---|---|---|
| Register, Log in | Anyone | 001 | auth endpoints |
| New booking (3 steps) | Customer | 002 | `GET /api/services`, `POST /api/bookings` |
| My bookings, booking details, cancel | Customer | 006, 007 | `GET /api/bookings/my`, `GET /api/bookings/{id}`, cancel |
| Requests list, approve | Admin | 003, 006 | `GET /api/bookings?status=REQUESTED`, approve |
| Assign worker | Admin | 004 | `available-workers`, assign |
| All bookings with filters | Admin | 006 | `GET /api/bookings` |
| Workers, services | Admin | 008 | admin endpoints |
| My jobs, start, complete | Worker | 005 | `GET /api/jobs/my`, status |

### 8.3 Rules for the frontend

- **Mobile first:** layouts built for a phone screen, then widened.
- **Errors next to fields:** the API's `fieldErrors` are shown beside the matching input, all at once.
- **One status component:** `StatusChip` shows the plain status words and the customer message table from SPEC-006.
- **Server data** (lists, details) is fetched and cached with React Query, which also refreshes after an action. **Forms** use React Hook Form.
- **Buttons** appear only when the status table allows the action, but the backend still re-checks (Section 3).

---

## 9. Using AI in this phase

**Database design prompt**

```
You are a senior database designer for PostgreSQL.
Input: the feature specs below (paste SPEC-001 to SPEC-008).
Task: design the tables, columns, types, constraints, and indexes.
Rules:
- Every column must trace to a spec rule. Say which one.
- Enforce important rules in the database (CHECK, UNIQUE, exclusion
  constraints), not only in application code.
- Do NOT invent features. Mark unclear points as QUESTION.
- Output SQL migrations only.
```

**API contract prompt**

```
You are an API designer. Input: the specs and the database design.
Task: write an OpenAPI 3 contract. Use the standard error format below.
Every error response must use the exact messages from the specs.
Do NOT write any code. List any spec rule that cannot be expressed in
the contract as a note.
```

**Review checklist for AI-written design**
1. Does every table, column, and endpoint trace to a spec rule?
2. Are the exact messages and status codes identical to the specs?
3. Are the dangerous rules (overlap, permissions) enforced at a strong layer, not only in the screen?
4. Did the AI add features, tables, or endpoints no spec asked for?
5. Do the contract and the database agree on field names, lengths, and statuses?

---

## 10. Gaps and inconsistencies found

| # | Finding | Resolution |
|---|---|---|
| 1 | Phase 2 gaps 1 to 3 (available workers, admin worker and service APIs, single booking view) | Closed in Section 5.2 |
| 2 | Phase 2 gaps 5 and 6 (cancel reason, cancelled by, user active flag) | Closed in Section 4.2 |
| 3 | **SPEC-008 has no way to enable a disabled worker again** | Add `PUT /api/admin/workers/{id}/enable` and a matching rule to SPEC-008 |
| 4 | **Phase 1 decision D1 allowed guest customers. Phase 2 and `README.md` assume customers have accounts** | For Stage 1, customers must register. Mark D1 as "deferred" in the Phase 1 document |
| 5 | **SPEC-009 (Admin creates a booking for a phone customer) is still undecided.** `bookings.customer_id` is `NOT NULL`, so every booking belongs to an account | Option A: the Admin creates a customer account for the caller (no schema change). Option B: allow `customer_id` to be empty and store the contact name and phone on the booking (schema change). Decide before Phase 4 |
| 6 | The 5-pending-requests limit can be exceeded by one under simultaneous requests | Accepted for Stage 1 (Section 4.3) |

---

## 11. Technical decisions (with reasons)

All **PROPOSED**. Accept or change each one.

| ID | Decision | Reason |
|---|---|---|
| TD-1 | PostgreSQL, not MySQL | Exclusion constraints give a database-level guarantee against overlapping bookings. MySQL cannot do this directly |
| TD-2 | Modular monolith, packages by feature | Simple to build, test, and deploy. Packages can become services later if needed |
| TD-3 | Flyway SQL migrations in Git | The schema is versioned together with the specs and the code |
| TD-4 | Store `TIMESTAMPTZ`, convert to India Standard Time at the edges | Avoids wrong times when servers or users are in other time zones |
| TD-5 | A separate response type for each role | A private field cannot leak because it does not exist in the other role's type |
| TD-6 | Optimistic locking (`version` column) for status clashes | Simple, and gives the "first change wins" rule without locking rows for long |
| TD-7 | Stateless JWT, 8-hour expiry, no refresh token, key from an environment variable | Matches "stateless backend" and SPEC-001. Refresh tokens add complexity we do not need yet |
| TD-8 | One `GlobalExceptionHandler` and one error format | Every error looks the same, and the messages stay identical to the specs |
| TD-9 | React with TypeScript, Vite, MUI, React Query, React Hook Form | TypeScript catches mistakes early. MUI gives mobile-friendly components quickly |
| TD-10 | Write `specs/openapi.yaml` first, then compare it with the API Spring generates | A spec-first contract: if the code and the contract disagree, we notice |

---

## 12. Next step: Phase 4 (Implementation Planning)

After you accept or change the decisions above, Phase 4:

1. Breaks the eight specs into **small tasks** with a build order (for example, auth first, then services and workers, then bookings, then assignment).
2. Writes an **implementation plan** for each feature that an AI coding tool can follow.
3. Shows how to give a spec and a plan to Claude Code, and how to **review the plan before any code is written**.
4. Sets up the **project skeleton** (Maven project, database migration, React app, GitHub Actions) as the first task.