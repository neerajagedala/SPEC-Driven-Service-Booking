# Phase 4: Implementation Planning

> Status: Draft v0.1. Planning only: no application code.
> Input documents: `specs/00-requirements.md`, `specs/01-feature-specs.md`, `specs/02-technical-design.md`, `specs/openapi.yaml`.
> Technical decisions TD-1 to TD-10 are accepted. The plan decisions in Section 3 are **PROPOSED**.

## 1. What this document is

Phases 1 to 3 told us **what** to build and **how it is designed**. Phase 4 answers: **in what order, in what small pieces, and how do we make sure the code follows the specs?**

**Contents**

1. What this document is
2. Planning principles
3. Plan decisions
4. Milestones and build order
5. Task list
6. Task plan template and a worked example
7. From acceptance criteria to tests
8. Definition of done
9. Working with AI coding tools
10. Git workflow for each task
11. Next step: Phase 5

---

## 2. Planning principles

1. **Vertical slices.** Build one feature from the database to the screen, instead of "all the database, then all the APIs, then all the screens." After each slice, something works and can be shown.
2. **Small tasks.** A task should take about half a day. If it needs more than a day, split it.
3. **Every task traces to the specs.** A task names its spec rules (BR) and acceptance criteria (AC). If a task has none, ask why it exists.
4. **Tests come from acceptance criteria.** Every AC becomes a test. A task is not done while an AC has no passing test.
5. **One task, one branch, one pull request.**
6. **Specs change first.** If the plan shows a spec is unclear or wrong, fix the spec in its own commit, then continue.

---

## 3. Plan decisions

| ID | Decision | Reason |
|---|---|---|
| PD-1 | The first Admin is created **by the application at startup**, from the environment variables `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and `ADMIN_NAME`, but only when no Admin exists yet | Customers register by themselves, and only an Admin can create Workers and other Admins (SPEC-001 BR-1, SPEC-008). Without a first Admin, nobody could log in as one. No password is stored in Git |
| PD-2 | Build in the milestone order of Section 4 | Each milestone depends only on earlier ones and ends with something you can demonstrate |
| PD-3 | Each task includes its own tests. There is no separate "testing phase" for code written in Phase 5 | Bugs are found within hours, not weeks |
| PD-4 | Task plans are stored in `specs/plans/T-xxx-name.md` | Plans are versioned in Git together with the specs and the code |
| PD-5 | Backend slice first, then the matching frontend task | The API contract in `specs/openapi.yaml` is already defined, so the frontend can follow it |

---

## 4. Milestones and build order

| Milestone | Goal | Specs | You can demonstrate |
|---|---|---|---|
| **M0 Skeleton** | Empty but working project: backend, database, frontend, CI | Phase 3 | The backend starts, the database migrates, CI turns green |
| **M1 Accounts** | Register, log in, roles | SPEC-001 | Register as a customer, log in, see a role-based screen |
| **M2 Catalog** | Services and workers managed by the Admin | SPEC-008 (part) | Admin adds services and workers |
| **M3 Bookings** | Customers create and view bookings | SPEC-002, SPEC-006 | Customer requests a booking and sees "Request received" |
| **M4 Approve and assign** | Admin approves and assigns a worker without clashes | SPEC-003, SPEC-004 | Admin approves and assigns. Two admins clash and one is refused |
| **M5 Jobs and cancel** | Worker does the job, cancellations, worker disable rules | SPEC-005, SPEC-007, SPEC-008 (rest) | Worker starts and completes a job. Customer cancels |
| **M6 Hardening** | End-to-end test, security review, Docker | NFRs | The whole flow runs from one `docker compose up` |

**Why this order**
- Accounts come first because everything else needs a logged-in user.
- Services and workers come before bookings, because a booking needs a service, and assigning needs workers with skills.
- Approve comes before assign, because the status table allows only CONFIRMED to ASSIGNED.
- Disabling workers and removing skills (SPEC-008 BR-4 and BR-6) comes late, because those rules check existing bookings, which only exist after M4.

---

## 5. Task list

Sizes: **S** is about 2 hours, **M** is about half a day, **L** is about one day.

### M0 Skeleton

| ID | Task | Spec or design | Depends on | Size |
|---|---|---|---|---|
| T-001 | Create the Spring Boot project (Java 21, Maven) with the packages from Phase 3 Section 6.1 and a health endpoint | Phase 3 §2, §6.1 | none | S |
| T-002 | Docker Compose with PostgreSQL 16, and configuration from environment variables | Phase 3 §7 | T-001 | S |
| T-003 | Flyway migration `V1__init.sql` (tables, constraints, exclusion constraints, indexes) and a test that the overlap rule rejects overlapping rows | Phase 3 §4 | T-001, T-002 | M |
| T-004 | Error handling: `ApiError`, `GlobalExceptionHandler`, exception classes, one `Messages` class | Phase 3 §5.1, §6.6; CR-4, CR-5, CR-8 | T-001 | M |
| T-005 | React, TypeScript, Vite, and MUI skeleton with routes by role and a shared API client | Phase 3 §8 | none | M |
| T-006 | GitHub Actions: build and test the backend (with Testcontainers) and build the frontend | Phase 3 §2 | T-001, T-005 | M |
| T-007 | Business time zone and clock, and the paging helper with its validation | CR-7, CR-9 | T-001 | S |

### M1 Accounts

| ID | Task | Spec | Depends on | Size |
|---|---|---|---|---|
| T-010 | Register a customer (validation, unique email and phone, BCrypt) | SPEC-001 BR-1, BR-2; AC-1 to AC-4 | T-003, T-004 | M |
| T-011 | Log in and issue the JWT (8 hours), generic wrong-login message, disabled account | SPEC-001 BR-3, BR-5, BR-6; AC-5, AC-6, AC-8 | T-010 | M |
| T-012 | JWT filter, security configuration, `@PreAuthorize`, 401 and 403 in the standard error format | CR-1, CR-2 | T-011 | M |
| T-013 | Login lockout: 5 wrong tries in 15 minutes gives 429 | SPEC-001 BR-4; AC-7 | T-011 | S |
| T-014 | Frontend: Register and Log in screens, token in `sessionStorage`, route guards | SPEC-001 | T-005, T-011 | M |
| T-015 | Create the first Admin at startup (PD-1) | PD-1 | T-010 | S |

### M2 Catalog

| ID | Task | Spec | Depends on | Size |
|---|---|---|---|---|
| T-020 | Services: entity and `GET /api/services` | SPEC-002 BR-7, SPEC-008 | T-003, T-012 | S |
| T-021 | Admin creates, updates, and deactivates services | SPEC-008 BR-7 to BR-9; AC-5 to AC-8 | T-020 | M |
| T-022 | Admin creates workers with skills, lists workers, and updates skills (the "skill in use" check comes in T-023) | SPEC-008 BR-1 to BR-3; AC-1, AC-2 | T-012, T-021 | M |
| T-024 | Frontend: Admin screens for services and workers | SPEC-008 | T-021, T-022 | M |

### M3 Bookings

| ID | Task | Spec | Depends on | Size |
|---|---|---|---|---|
| T-030 | Booking entity and repository, `BookingStatusRules` (the status table), and the three response types | Phase 2 §4; Phase 3 §5.5 | T-003, T-004 | M |
| T-031 | Create a booking request, including the duplicate rule (database constraint, 409) and the 5-pending limit | SPEC-002; AC-1 to AC-10 | T-030, T-020, T-007, T-012 | L |
| T-032 | Customer views: `GET /api/bookings/my` and `GET /api/bookings/{id}`, with the 404 rule and status messages | SPEC-006 BR-1 to BR-3; AC-1 to AC-3, AC-9 | T-031 | M |
| T-033 | Admin list with filters and paging | SPEC-006 BR-4 to BR-6; AC-4 to AC-8 | T-031 | M |
| T-034 | Frontend: New booking (3 steps) | SPEC-002 | T-031, T-014 | M |
| T-035 | Frontend: My bookings and booking details | SPEC-006 | T-032 | M |

### M4 Approve and assign

| ID | Task | Spec | Depends on | Size |
|---|---|---|---|---|
| T-040 | Approve a booking request | SPEC-003; AC-1 to AC-6 | T-031 | S |
| T-041 | Available workers for a booking (active, trained, free) | SPEC-004 BR-2 to BR-4 | T-022, T-040 | M |
| T-042 | Assign a worker, with the overlap protection and optimistic locking, and the two-admins concurrency test | SPEC-004; AC-1 to AC-10 | T-041 | L |
| T-043 | Frontend: Admin requests list, approve, assign, and all bookings | SPEC-003, SPEC-004, SPEC-006 | T-033, T-042 | L |

### M5 Jobs and cancel

| ID | Task | Spec | Depends on | Size |
|---|---|---|---|---|
| T-050 | Worker's job list | SPEC-005 BR-1 to BR-3; AC-1, AC-2, AC-8, AC-9 | T-042 | M |
| T-051 | Worker starts and completes a job | SPEC-005 BR-4 to BR-7; AC-3 to AC-7 | T-050 | M |
| T-052 | Cancel a booking (customer and Admin rules) | SPEC-007; AC-1 to AC-9 | T-042 | M |
| T-023 | Disable a worker and remove a skill, with the active-booking checks | SPEC-008 BR-4 to BR-6; AC-3, AC-4 | T-042 | M |
| T-053 | Frontend: Worker screens and the cancel button | SPEC-005, SPEC-007 | T-051, T-052 | M |

### M6 Hardening

| ID | Task | Spec or design | Depends on | Size |
|---|---|---|---|---|
| T-060 | End-to-end test of the whole flow: register, book, approve, assign, start, complete | All specs | M5 | M |
| T-061 | Security review against Phase 3 Section 7 (CORS, secrets from environment, token expiry, role checks on every endpoint) | Phase 3 §7 | M5 | M |
| T-062 | Dockerfiles and a full-stack Compose file, with run instructions in `README.md` | Phase 3 §2 | M5 | M |
| T-063 | Performance check: look at the query plans of the list queries and verify the indexes and paging limits | NFR-4; Phase 3 §4.4 | M5 | S |

---

## 6. Task plan template and a worked example

Before any code, each task gets a **plan file** in `specs/plans/`. The plan is short, and you review it before the AI or you write code.

### 6.1 Template

```markdown
# T-xxx: <task name>

Spec: <SPEC ids, BR ids, AC ids>
Design: <Phase 3 sections>
Depends on: <task ids>

## Goal
<one or two sentences>

## Files to create or change
- <path>: <what changes>

## Steps
1. ...

## Tests (one per AC)
| AC | Test name | How it is tested |
|----|-----------|------------------|

## Out of scope
- ...

## Open questions
- ...

## Definition of done
- All listed tests pass
- <task-specific checks>
```

### 6.2 Worked example: T-042 Assign a worker

```markdown
# T-042: Assign a worker to a booking

Spec: SPEC-004 (BR-1 to BR-9, AC-1 to AC-10)
Design: Phase 3 sections 4.3 (overlap constraint), 5.2 (endpoint), 6.4 (concurrency)
Depends on: T-003, T-012, T-022, T-030, T-040, T-041

## Goal
An Admin can assign or change the worker on a CONFIRMED or ASSIGNED booking.
A worker never gets two overlapping bookings, even with simultaneous requests.

## Files to create or change
- booking/BookingController: PUT /api/bookings/{id}/assign (ADMIN only)
- booking/dto/AssignWorkerRequest: workerId, with validation message
- booking/BookingService.assign: all rules, in one transaction
- common/WorkerBookedException and its mapping in GlobalExceptionHandler
- common/Messages: new message constants from SPEC-004
- test: BookingAssignIT (integration test with a real PostgreSQL)

## Steps
1. Request DTO: workerId is required. Missing or unknown gives 400
   "Please choose a worker from the list".
2. BookingService.assign, in one transaction, in this order:
   a. booking not found: 404
   b. status not CONFIRMED or ASSIGNED (this includes IN_PROGRESS): 409
   c. start time has passed: 422
   d. worker missing, inactive, or not a WORKER: 400
   e. worker has no skill for the booking's service: 422
   f. same worker already assigned: 409
   g. set worker, set status ASSIGNED, save and flush
3. If the database reports error 23P01 (constraint no_worker_overlap), find the
   conflicting booking and throw WorkerBookedException with its start and end
   times (24-hour format, India Standard Time). Result: 409
   "This worker is already booked from 10:00 to 11:00".
4. If an optimistic-lock failure occurs, result: 409
   "This booking was just changed by someone else. Please refresh."
5. Controller: ADMIN only, returns the admin response type.

## Tests (one per AC)
| AC | Test name | How |
|----|-----------|-----|
| AC-1 | Spec004_AC1_assignSuccess | Free, trained worker, booking CONFIRMED: 200, status ASSIGNED |
| AC-2 | Spec004_AC2_partialOverlapRejected | Existing 10:00-11:00, assign 10:30-11:30: 409 with the message |
| AC-3 | Spec004_AC3_backToBackAllowed | Existing 10:00-11:00, assign 11:00-12:00: 200 |
| AC-4 | Spec004_AC4_simultaneousAssign | Two threads, one worker, two bookings at 10:00: exactly one 200 and one 409 |
| AC-5 | Spec004_AC5_missingSkill | Worker without the skill: 422 |
| AC-6 | Spec004_AC6_changeWorker | ASSIGNED to Ravi, assign Suresh: 200, Ravi's list no longer has it |
| AC-7 | Spec004_AC7_inProgressRefused | IN_PROGRESS booking: 409, nothing changed |
| AC-8 | Spec004_AC8_cancelledFreesTime | Cancelled booking at 10:00, assign another at 10:00: 200 |
| AC-9 | Spec004_AC9_inactiveWorker | Disabled worker: 400 |
| AC-10 | Spec004_AC10_nonAdminForbidden | Customer and Worker tokens: 403, nothing changed |

## Out of scope
- The list of available workers (T-041)
- Notifying the worker

## Open questions
- SPEC-004 does not say in which order checks run when several fail at once
  (for example an inactive worker AND a past start time). This plan uses the
  order in step 2. Confirm it, then add it to SPEC-004.

## Definition of done
- All ten tests pass, including the concurrency test
- No message or status code differs from SPEC-004
- No endpoint, field, or library was added that no spec asked for
```

**What the example teaches:**
- The plan lists **files** and **steps**, so you can see how big the change is before it starts.
- The tests table covers **every** AC. A missing row means a missing test.
- Writing the plan exposed a **spec gap** (the order of checks). Finding it now costs a minute. Finding it in code costs a debate.

---

## 7. From acceptance criteria to tests

| Layer | What is tested | Tools |
|---|---|---|
| Unit | One class's rules, with fakes (for example `BookingStatusRules`, date and business-hours rules) | JUnit 5, Mockito |
| Integration | The service, the API, and a real database together. This is where most ACs live | Spring Boot Test, Testcontainers (real PostgreSQL), MockMvc |
| Contract | The running API matches `specs/openapi.yaml` | Compare the API Spring generates with the contract |
| Frontend | A screen shows the right messages next to the right fields | React Testing Library |
| API by hand | Quick manual checks and demos | Postman, Swagger UI |

**Naming rule:** test names start with the spec and AC, for example `Spec004_AC2_partialOverlapRejected`. Searching for `Spec004` then shows every test for that spec.

**Traceability check (do this per milestone):** list every AC in the spec and mark the test that covers it. An AC with no test is a gap.

**Why integration tests with a real PostgreSQL:** the most important rule (no overlapping bookings) lives in the database. A test with a fake database would pass even if the rule were missing.

---

## 8. Definition of done

A task is done only when **all** of these are true:

1. The code does what the spec says, with the **exact** messages and status codes.
2. Every AC of the task has a passing test, named by spec and AC.
3. All earlier tests still pass.
4. Nothing was added that no spec asked for (endpoints, fields, libraries).
5. If the work showed that a spec was wrong or unclear, the spec was fixed in its own commit.
6. If an endpoint changed, `specs/openapi.yaml` was updated in the same pull request.
7. You read your own diff in the pull request before merging.

---

## 9. Working with AI coding tools

You can use Claude Code, Cursor, or Copilot. The process is the same. The examples below use Claude Code.

### 9.1 Give the tool the rules once: `CLAUDE.md`

Claude Code reads a file named `CLAUDE.md` in the repository root at the start of every session. Create it (Claude Code can also draft one with the `/init` command, and you then edit it):

```markdown
# Service Booking Platform

## What this is
A home-services booking app. The specs are the source of truth.

## Read before coding
- specs/00-requirements.md      (what and why)
- specs/01-feature-specs.md     (exact behavior, messages, acceptance criteria)
- specs/02-technical-design.md  (database, API, layers, security)
- specs/openapi.yaml            (API contract)
- specs/plans/                  (one plan per task)

## Rules
1. Never invent behavior. If a spec is unclear or two specs disagree, STOP and ask me.
2. Use the exact messages and status codes from the specs. Messages live in one Messages class.
3. Work on ONE task at a time: the plan file I name. Do not touch other features.
4. Write tests from the acceptance criteria. Name them like Spec004_AC2_partialOverlapRejected.
5. Do not change files under specs/ unless I ask. If code and spec disagree, tell me.
6. Business rules live in the service layer, not in controllers. Never return entities from the API.
7. Do not add libraries or endpoints without asking.

## Stack
Java 21, Spring Boot 3, Maven, PostgreSQL 16 with Flyway, React with TypeScript, Vite, and MUI.

## Commands
- Backend tests: mvn test
- Start the database: docker compose up -d db
- Frontend: npm run dev, npm test
```

For the exact install steps on Windows and the current commands, check Anthropic's Claude Code documentation: https://docs.claude.com/en/docs/claude-code/overview

### 9.2 The loop for every task

1. **Pick the task** from Section 5 and write its plan file (Section 6).
2. **Ask the tool for an implementation plan, without code.** In Claude Code, use plan mode (press Shift+Tab to cycle to it, or type `/plan`). Plan mode is read-only: the tool explores and proposes, but changes nothing.
3. **Review the plan** with the checklist in 9.4. Fix the spec or the plan first if anything is wrong.
4. **Approve and implement** on a branch. Tests come from the AC table.
5. **Run the tests** and check that each AC has a passing test.
6. **Review the diff** against the spec (prompt 9.3.3).
7. **Open a pull request**, read it yourself, and merge.
8. **Start the next task in a fresh session** (in Claude Code, `/clear`), so old context does not confuse the new task.

### 9.3 Prompt templates

**9.3.1 Implementation plan (plan mode, no changes)**

```
Read SPEC-004 in specs/01-feature-specs.md, sections 4.3, 5.2 and 6.4 of
specs/02-technical-design.md, and specs/plans/T-042-assign-worker.md.

Propose an implementation plan only. Do not create or change any file.
List: the files you will create or change, the order of steps, how each
business rule (BR) and each acceptance criterion (AC) will be implemented
and tested, and anything unclear or contradictory in the specs.
Do not invent rules.
```

**9.3.2 Implementation (after you approved the plan)**

```
The plan is approved, with these changes: <your changes>.
Implement task T-042 on this branch. Write the tests from the acceptance
criteria, named Spec004_ACn_... Run mvn test and fix failures.
Stop when all tests pass. Then report which test covers which AC, and
list anything you added that SPEC-004 did not ask for.
```

**9.3.3 Review against the spec**

```
Review the current diff against SPEC-004 only.
For each BR and AC: is it implemented, and which test covers it?
List every message or status code that differs from the spec.
List every behavior in the code that no spec asked for.
Do not change any file.
```

**9.3.4 Test names from acceptance criteria (before coding)**

```
From the acceptance criteria of SPEC-004, write one test method name per AC
(Spec004_ACn_description) with Given/When/Then comments.
Do not write the implementation.
```

### 9.4 Checklist: reviewing an AI-written plan before any code

1. Does the plan cover **every** BR and AC of the spec? (Tick them off.)
2. Does it use the **exact** messages and status codes?
3. Does each rule sit in the right layer (Phase 3 Section 6.3)?
4. Does it add anything **no spec asked for** (endpoints, fields, tables, libraries)?
5. Does it list the files it will touch? Is the change small enough to review in one sitting?
6. Does it say how **each AC is tested**?
7. Did it raise unclear points? If yes, **answer them in the spec first**, commit that change, then continue.

### 9.5 About Spec Kit

GitHub Spec Kit is a framework that follows the same flow: principles, specify, plan, tasks, implement. We are doing each step by hand first, so you understand what the framework automates. After M1 you can try it on a small feature and compare its output with ours. Check its current documentation for the exact command names.

---

## 10. Git workflow for each task

```powershell
git checkout main
git pull
git checkout -b feature/T-042-assign-worker
# plan file committed first:
git add specs/plans/T-042-assign-worker.md
git commit -m "docs: add plan for T-042 assign worker"
# then the code and tests:
git add .
git commit -m "feat(booking): assign worker with overlap protection (SPEC-004, T-042)"
git push -u origin feature/T-042-assign-worker
```

Then open a pull request. Create `.github/pull_request_template.md` so every pull request asks the right questions:

```markdown
## Task and spec
- Task: T-xxx
- Spec: SPEC-xxx (BR and AC covered)

## Acceptance criteria covered
| AC | Test |
|----|------|

## Checks
- [ ] Messages and status codes match the spec exactly
- [ ] Nothing added that no spec asked for
- [ ] openapi.yaml updated if an endpoint changed
- [ ] All tests pass

## Deviations from the spec
None (or explain, and link the spec change)
```

**Milestone tags:** when a milestone is done, for example `m1-accounts`, tag the commit: `git tag -a m1-accounts -m "M1 complete"`.

---

## 11. Next step: Phase 5 (Development)

In Phase 5 we build the milestones in order, starting with **M0: Skeleton**. For every task you will: read the plan, run the planning prompt, review the AI's plan with the checklist, implement, test against the ACs, and open a pull request. I will review your plans, your prompts, your code, and your tests at each step.