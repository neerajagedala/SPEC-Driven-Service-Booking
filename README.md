# Service Booking Platform

> **Stage 1: basic version.** This README is the starting point. We keep it simple now and go deep later, one stage at a time.

## 1. What is this project?

A web application for a small home-services business (plumbers, electricians, cleaners).

- **Customers** book a service online.
- **The owner** approves the booking and gives it to a worker.
- **Workers** see their jobs and update the status.

**The problem today:** bookings live in a paper diary and phone calls. This causes double bookings, forgotten jobs, and many "where is my worker?" calls.

## 2. Our main goals

These are the requirements that matter most to us.

| Goal | What it means in simple words | Basic way to achieve it (Stage 1) |
|---|---|---|
| **Fast** | Pages open quickly and actions respond quickly | Small pages, lists split into pages (pagination), database indexes, no heavy work during a click |
| **User-friendly** | Anyone can use it without training | Few steps, big buttons, simple words, works well on a phone |
| **Customers never confused** | The customer always knows what is happening | Clear status words, a confirmation screen, clear error messages |
| **No bottlenecks** | The system keeps working smoothly when many people use it | No double booking, simple stateless backend, slow tasks moved out of the click later |
| **Works reliably** | Data is correct and nothing is lost | Validation on every input, database rules, basic tests |

## 3. Users and roles (basic)

| Role | What they do |
|---|---|
| **Customer** | Books a service, checks the status, cancels a booking |
| **Admin** (owner or dispatcher) | Approves bookings, assigns workers, sees everything, manages services and workers |
| **Worker** | Sees own jobs, updates job status |

*(The detailed list of actors and roles is in `README-phase-1.md`. We start with three roles and add more later if needed.)*

## 4. Basic features for Stage 1

**Included now (Must):**

1. Register and log in (JWT login, role-based access)
2. Customer creates a booking request (service, address, date and time, problem details)
3. Admin approves a request and assigns a worker with the right skill
4. The system **never gives one worker two overlapping bookings**
5. Worker sees own jobs and updates status
6. Customer sees the status of their own bookings
7. Validation and clear error messages on every form

**Later (not in Stage 1):** reminders by SMS or WhatsApp, payment tracking, reports, change history, offline support, customer reschedule rules, deployment automation.

## 5. Simple user flows

**Customer booking (3 steps only):**

1. Choose the service
2. Choose the date and time
3. Enter address and details, then confirm

After confirming, the customer sees: **"Your request is received. We will confirm it soon."**

**Booking status words** (plain and short):

`REQUESTED` → `CONFIRMED` → `ASSIGNED` → `IN_PROGRESS` → `COMPLETED`
(a booking can also end as `CANCELLED`)

Every screen shows the status in these words, so the customer is never confused.

## 6. Basic implementation plan

### 6.1 Architecture

```
React (frontend)  →  Spring Boot REST API (backend)  →  PostgreSQL (database)
```

- One backend application (no microservices for now)
- Frontend and backend talk through REST APIs (JSON)
- Spring Security with JWT for login and roles

### 6.2 How we make it FAST

- Show lists in pages (for example, 20 bookings at a time)
- Add database indexes on the columns we search often (worker, date, status)
- Send only the data a screen needs
- Keep each API call short: do the work, answer, and move on

### 6.3 How we make it USER-FRIENDLY

- Mobile-first screens (workers and customers use phones)
- One main action per screen
- Simple words, no technical terms
- Show an error next to the field that has the problem, for example "Please choose a time in the future"

### 6.4 How we avoid CONFUSION

- Same words everywhere: *booking* (the record), *job* (a booking given to a worker)
- Always show the current status and the next step
- Confirmation screen after every important action
- Clear messages, for example "This worker is already booked from 10:00 to 11:00"

### 6.5 How we avoid BOTTLENECKS

- **No double booking:** check for overlap inside a database transaction and lock the worker record while checking, so two people cannot grab the same worker at the same time. *(Later we study a stronger database-level rule.)*
- Backend keeps no user data in memory between requests (stateless), so it can run in more copies later
- Slow tasks (messages, reports) will run in the background later, not while the user waits

### 6.6 Basic data model (tables)

| Table | Main columns |
|---|---|
| `users` | id, name, phone, email, password (hashed), role |
| `services` | id, name, duration in minutes, active |
| `worker_skills` | worker id, service id |
| `bookings` | id, customer id, service id, worker id (empty at first), start time, end time, address, details, status, created at |

### 6.7 Basic APIs

| Method and path | Who can use it |
|---|---|
| `POST /api/auth/register`, `POST /api/auth/login` | Everyone |
| `GET /api/services` | Everyone logged in |
| `POST /api/bookings` | Customer |
| `GET /api/bookings/my` | Customer |
| `GET /api/bookings` (with filters and pages) | Admin |
| `PUT /api/bookings/{id}/approve` | Admin |
| `PUT /api/bookings/{id}/assign` | Admin |
| `GET /api/jobs/my` | Worker |
| `PUT /api/jobs/{id}/status` | Worker |
| `PUT /api/bookings/{id}/cancel` | Customer, Admin |

### 6.8 Basic folder structure

```
service-booking/
├── README.md
├── specs/            (requirements and specifications live here)
├── backend/          (Spring Boot, Maven)
└── frontend/         (React)
```

## 7. Starting targets

These are simple starting numbers. We will measure and refine them later.

- Pages open in **under 3 seconds** on a normal phone
- Booking form responds in **under 2 seconds**
- **0 double bookings**
- A new worker learns the job screen in **under 15 minutes**

## 8. Basic testing

- **Manual:** open two browser tabs and try to assign the same worker to two bookings at the same time. Only one must succeed.
- **Backend:** a few JUnit tests for the overlap rule and the status rules
- **API:** a small Postman collection for the main flows
- **Frontend:** check the booking form on a phone-size screen

## 9. Roadmap

| Stage | Focus |
|---|---|
| **1 (now)** | This README, basic features, basic design |
| **2** | Write proper specifications for each feature, with acceptance criteria |
| **3** | Go deep: double-booking protection, performance numbers, security, roles, edge cases |
| **4** | Full testing, Docker, CI/CD, deployment |

## 10. Go deeper later

We will study these in detail after Stage 1:

- Strong double-booking protection under heavy use
- Measuring speed and finding slow parts
- Notifications without slowing the user
- Offline support for workers with weak internet
- Security, roles, and data privacy
- Deployment and monitoring