# Phase 2: Feature Specifications for the Service Booking Platform

> Status: Draft v0.1. Specifications only: no code.
> Based on: `README.md` (Stage 1 basic version). Business background: `README-phase-1.md`.
> This draft was written with AI help. Anything marked **ASSUMPTION** must be confirmed by the business owner.

## 1. What this document is

`README.md` says **what we build**. This document says **exactly how each feature must behave**: who can do it, which fields are valid, which rules apply, which messages appear, and how we know it works.

**Rule for every spec:** two developers reading it must build the same behavior. Every acceptance criterion (AC) becomes one test later.

**Contents**

1. What this document is
2. Specs at a glance
3. Common rules (apply to every spec)
4. Booking status rules
5. Spec decisions (with reasons)
6. SPEC-001 Register and log in
7. SPEC-002 Create a booking request
8. SPEC-003 Approve a booking request
9. SPEC-004 Assign a worker
10. SPEC-005 Worker jobs and status updates
11. SPEC-006 View bookings
12. SPEC-007 Cancel a booking
13. SPEC-008 Admin manages workers and services
14. Gaps found in README.md
15. Open questions
16. Spec review checklist
17. Next step: Phase 3

---

## 2. Specs at a glance

| Spec | Feature | README feature | Phase 1 requirements |
|---|---|---|---|
| SPEC-001 | Register and log in | Must 1 | FR-21, NFR-1 |
| SPEC-002 | Create a booking request | Must 2 | FR-1 |
| SPEC-003 | Approve a booking request | Must 3 | FR-19 |
| SPEC-004 | Assign a worker | Must 3, 4 | FR-3, FR-4, FR-5 |
| SPEC-005 | Worker jobs and status updates | Must 5 | FR-6, FR-7 |
| SPEC-006 | View bookings (customer and admin) | Must 6 | FR-8, FR-9 |
| SPEC-007 | Cancel a booking | Role table (customer cancels) | FR-13, FR-20 |
| SPEC-008 | Admin manages workers and services | Role table (admin manages) | FR-11, FR-23 |

Validation and clear messages (README Must 7) are written inside every spec and in Section 3.

---

## 3. Common rules (apply to every spec)

| ID | Rule |
|---|---|
| CR-1 | Every feature needs login, except registering and logging in. If the user is not logged in or the login has expired, the system answers **401** with the message "Please log in". |
| CR-2 | If the user's role is not allowed to do the action, the system answers **403** with the message "You do not have permission to do this". |
| CR-3 | A customer can see only their own bookings. A worker can see only jobs assigned to them. If they ask for someone else's record, the system answers **404** with the message "Not found" (it does not reveal that the record exists). |
| CR-4 | If any input field is invalid, the system answers **400** and returns **all** field errors together, each with the field name and its message, so the screen can show every error next to its field at once. |
| CR-5 | If the action is not allowed in the booking's current status, or two actions clash, the system answers **409**. If the action breaks a business rule, the system answers **422**. |
| CR-6 | Text fields are trimmed (spaces removed at both ends). A field that is empty after trimming counts as missing. |
| CR-7 | Lists are paged. Default page size is 20, maximum is 50. A page size outside 1 to 50, or a page number below 1, gives **400** with the message "Page size must be between 1 and 50" or "Page number must be 1 or higher". |
| CR-8 | Messages use plain words. They never show technical terms or error traces. An unexpected server problem answers **500** with the message "Something went wrong. Please try again." and the real error is only written to the server log. |
| CR-9 | All dates and times are in the business's local time zone (India Standard Time). *(ASSUMPTION, A4)* |
| CR-10 | Passwords are stored only in hashed form and are never sent back in any response. |

---

## 4. Booking status rules

Statuses (from `README.md`): `REQUESTED`, `CONFIRMED`, `ASSIGNED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`.

| From | To | Who can do it | Spec |
|---|---|---|---|
| REQUESTED | CONFIRMED | Admin | SPEC-003 |
| REQUESTED | CANCELLED | Customer (own), Admin | SPEC-007 |
| CONFIRMED | ASSIGNED | Admin | SPEC-004 |
| CONFIRMED | CANCELLED | Customer (own), Admin | SPEC-007 |
| ASSIGNED | ASSIGNED (another worker) | Admin | SPEC-004 |
| ASSIGNED | IN_PROGRESS | The assigned worker | SPEC-005 |
| ASSIGNED | CANCELLED | Customer (own), Admin | SPEC-007 |
| IN_PROGRESS | COMPLETED | The assigned worker | SPEC-005 |

- COMPLETED and CANCELLED are **final**. A final booking cannot change again.
- Any change not in this table is refused with **409**.
- If two users change the same booking at the same moment, the first change wins and the second gets **409** with the message "This booking was just changed by someone else. Please refresh."

**Other rules used by many specs**

- **Booking time:** the end time is the start time plus the service duration (in minutes).
- **Overlap:** two bookings of the same worker overlap if their time ranges intersect. A booking that ends at 11:00 and another that starts at 11:00 do **not** overlap. Only bookings with status ASSIGNED or IN_PROGRESS count.
- **Business hours:** 08:00 to 20:00. *(ASSUMPTION, Q14)*

---

## 5. Spec decisions (with reasons)

| ID | Decision | Reason |
|---|---|---|
| SD-1 | Asking for another person's booking gives **404**, not 403 | A 403 tells a stranger the booking exists. 404 reveals nothing (privacy, NFR-2) |
| SD-2 | "Rejecting" a request is done by an Admin cancelling it with a required reason | `README.md` has no REJECTED status. We keep six statuses. The customer sees the reason |
| SD-3 | Creating a request does **not** check worker availability | The Admin approves and assigns later. Showing only free times is a Stage 3 improvement |
| SD-4 | Self-registration always creates a CUSTOMER | Workers and Admins are created by an Admin (SPEC-008). A customer can never choose a role |
| SD-5 | A customer sees the worker's name, not the worker's phone | Keeps phone numbers private. Customers call the business if needed |
| SD-6 | Login uses email and password only | Simple for Stage 1. Phone login can come later |

All decisions are **ASSUMPTIONs** until the owner confirms them.

---

## 6. SPEC-001: Register and log in

**Covers:** README Must 1, FR-21, NFR-1.
**Actors:** Anyone (register, log in).

### Main flow
1. A new customer opens "Register" and enters name, phone, email, and password.
2. The system creates a CUSTOMER account and shows "Your account is ready. Please log in."
3. The user enters email and password on "Log in".
4. The system shows the screen for the user's role: customer, worker, or admin.

### Business rules
- BR-1: Self-registration always creates the role CUSTOMER. The request has no role field, and the system never reads a role from it. (SD-4)
- BR-2: Email must be unique, ignoring upper and lower case. Phone must be unique.
- BR-3: A user whose account is disabled cannot log in.
- BR-4: After 5 wrong passwords for the same email within 15 minutes, login for that email is blocked for 15 minutes. *(ASSUMPTION)*
- BR-5: A login stays valid for 8 hours. After that the user must log in again. *(ASSUMPTION)*
- BR-6: The wrong-login message must not say whether the email or the password was wrong.

### Inputs: register
| Field | Required | Rule | Error message |
|---|---|---|---|
| name | Yes | 2 to 100 characters | "Please enter your name (2 to 100 characters)" |
| phone | Yes | 10 digits, starts with 6, 7, 8, or 9 | "Please enter a valid 10-digit mobile number" |
| email | Yes | Valid email format, up to 120 characters | "Please enter a valid email address" |
| password | Yes | 8 to 64 characters, at least 1 letter and 1 digit | "Password must be 8 to 64 characters with at least 1 letter and 1 digit" |

### Inputs: log in
| Field | Required | Rule | Error message |
|---|---|---|---|
| email | Yes | Not empty | "Please enter your email" |
| password | Yes | Not empty | "Please enter your password" |

### Errors
| Situation | Result | Message |
|---|---|---|
| Email already registered | 409 | "This email is already registered" |
| Phone already registered | 409 | "This phone number is already registered" |
| Wrong email or password | 401 | "Email or password is wrong" |
| Account disabled | 403 | "Your account is disabled. Please contact the business" |
| Login blocked after 5 wrong tries | 429 | "Too many wrong attempts. Please try again after 15 minutes" |

### Acceptance criteria
- **AC-1 (success):** *Given* a visitor enters valid details, *when* they register, *then* a CUSTOMER account is created (201) and no password appears in the response.
- **AC-2 (validation):** *Given* a visitor enters a 9-digit phone and a password with no digit, *when* they register, *then* the system returns 400 with both field errors together.
- **AC-3 (duplicate):** *Given* "ravi@example.com" is registered, *when* a visitor registers with "RAVI@example.com", *then* the system returns 409 "This email is already registered".
- **AC-4 (role safety):** *Given* a visitor adds `"role": "ADMIN"` to the register request, *when* they register, *then* the account is created as CUSTOMER (the extra field is ignored).
- **AC-5 (login success):** *Given* a registered customer, *when* they log in with the correct email and password, *then* the system returns a login token valid for 8 hours and the user's role.
- **AC-6 (wrong login):** *Given* a registered email, *when* the user enters a wrong password, *then* the system returns 401 "Email or password is wrong", the same message as for an unknown email.
- **AC-7 (block):** *Given* 5 wrong passwords in 15 minutes for one email, *when* the user tries a 6th time (even with the right password), *then* the system returns 429.
- **AC-8 (disabled):** *Given* an Admin disabled a worker's account, *when* the worker logs in with the correct password, *then* the system returns 403 "Your account is disabled. Please contact the business".

### Edge cases
- Email with spaces around it ("  ravi@example.com "): the spaces are removed first (CR-6).
- Two people register the same email at the same moment: exactly one succeeds, the other gets 409.

### Out of scope
Password reset, changing a password, login by phone, social login, email verification.

---

## 7. SPEC-002: Create a booking request

**Covers:** README Must 2, FR-1.
**Actors:** Customer (creates). Admin and Worker cannot use this feature.

### Preconditions
The user is logged in as a CUSTOMER. At least one active service exists.

### Main flow
1. The customer chooses a service.
2. The customer chooses a date and time.
3. The customer enters address and details, then confirms.
4. The system creates the booking with status REQUESTED and shows **"Your request is received. We will confirm it soon."**

### Business rules
- BR-1: The new booking always starts with status REQUESTED and belongs to the logged-in customer. The customer cannot choose the status or the worker.
- BR-2: The start time must be at least 2 hours from now and at most 30 days from now. *(ASSUMPTION)*
- BR-3: The start time must be on a quarter hour: minutes 00, 15, 30, or 45.
- BR-4: The booking must start at or after 08:00 and must end at or before 20:00 (end = start + service duration).
- BR-5: A customer cannot have two active bookings (REQUESTED, CONFIRMED, ASSIGNED, IN_PROGRESS) for the same service with overlapping times. This also stops double clicks from creating two bookings.
- BR-6: A customer can have at most 5 bookings in REQUESTED status at the same time. *(ASSUMPTION)*
- BR-7: Only an active service can be booked.
- BR-8: Worker availability is not checked here (SD-3).

### Inputs
| Field | Required | Rule | Error message |
|---|---|---|---|
| serviceId | Yes | Must match an existing service | "Please choose a service from the list" |
| startDateTime | Yes | Valid date and time | "Please choose a valid date and time" |
| startDateTime | | At least 2 hours from now | "Please choose a time at least 2 hours from now" |
| startDateTime | | At most 30 days from now | "Bookings can be made up to 30 days ahead" |
| startDateTime | | Minutes are 00, 15, 30, or 45 | "Please choose a time on the quarter hour (for example 10:15)" |
| startDateTime | | Within business hours (BR-4) | "Our working hours are 8:00 AM to 8:00 PM. Please choose a time within these hours" |
| address | Yes | 10 to 250 characters | "Please enter your full address (10 to 250 characters)" |
| details | No | Up to 500 characters | "Details are too long (maximum 500 characters)" |

### Outputs
- 201 Created, with: booking id, service name, start time, end time, address, details, status REQUESTED.

### Errors
| Situation | Result | Message |
|---|---|---|
| Any field invalid (see Inputs) | 400 | The field messages above, all together |
| Service is inactive | 422 | "This service is not available right now" |
| Overlapping active booking for the same service | 409 | "You already have a booking for this service at this time" |
| 5 requests already waiting | 422 | "You already have 5 pending requests. Please wait for confirmation" |
| Not a customer | 403 | "You do not have permission to do this" |

### Acceptance criteria
- **AC-1 (success):** *Given* a logged-in Customer and an active service of 60 minutes, *when* the Customer requests tomorrow at 10:00 with a valid address, *then* a booking is created with status REQUESTED, end time 11:00, and the screen shows "Your request is received. We will confirm it soon."
- **AC-2 (time in the past or too soon):** *Given* it is 09:00, *when* the Customer requests a start at 10:00 today (1 hour away), *then* the system returns 400 "Please choose a time at least 2 hours from now" and creates nothing.
- **AC-3 (business hours edge):** *Given* a service of 120 minutes, *when* the Customer requests a start at 19:00 (end 21:00), *then* the system returns 400 with the working-hours message.
- **AC-4 (end exactly at closing):** *Given* a service of 60 minutes, *when* the Customer requests a start at 19:00 (end 20:00), *then* the booking is created.
- **AC-5 (all errors together):** *Given* an empty address and a start time with minutes 10, *when* the Customer submits, *then* the system returns 400 listing both field errors at once.
- **AC-6 (double click):** *Given* the Customer submits the same request twice within one second, *when* the second request arrives, *then* it returns 409 "You already have a booking for this service at this time" and only one booking exists.
- **AC-7 (too many pending):** *Given* a Customer has 5 bookings in REQUESTED status, *when* they create a 6th, *then* the system returns 422 with the pending-requests message.
- **AC-8 (inactive service):** *Given* an Admin deactivated "Tap repair" after the customer opened the form, *when* the Customer submits, *then* the system returns 422 "This service is not available right now".
- **AC-9 (status safety):** *Given* the Customer adds `"status": "ASSIGNED"` or a `workerId` to the request, *when* they submit, *then* the booking is still created as REQUESTED with no worker.
- **AC-10 (authorization):** *Given* a Worker is logged in, *when* they try to create a booking request, *then* the system returns 403.

### Edge cases
- Customer picks a time when no worker is free: the request is still accepted. The Admin decides later (SD-3).
- Address contains only spaces: counts as missing after trimming.
- Service duration is longer than the time left before closing (for example 180 minutes at 18:00): refused with the working-hours message.

### Out of scope
Admin creating a booking for a phone customer (see Gaps, Section 14), recurring bookings, price.

---

## 8. SPEC-003: Approve a booking request

**Covers:** README Must 3 (first half), FR-19.
**Actors:** Admin.

### Main flow
1. The Admin opens the list of REQUESTED bookings.
2. The Admin opens a booking and chooses "Approve".
3. The system changes the status to CONFIRMED and shows "Booking confirmed".

### Business rules
- BR-1: Only a booking with status REQUESTED can be approved.
- BR-2: A booking whose start time has already passed cannot be approved.
- BR-3: Approving does not assign a worker. Assigning is a separate step (SPEC-004).
- BR-4: To reject a request, the Admin cancels it with a reason (SPEC-007, SD-2).
- BR-5: When several checks fail at the same time, the system reports the first failure in this order:
    login and role, booking not found, booking status, start time passed.

### Errors
| Situation | Result | Message |
|---|---|---|
| Booking not found | 404 | "Booking not found" |
| Status is not REQUESTED | 409 | "Only requested bookings can be approved" |
| Start time has passed | 422 | "This booking's start time has passed. Please cancel it" |
| Not an Admin | 403 | "You do not have permission to do this" |

### Acceptance criteria
- **AC-1 (success):** *Given* a booking is REQUESTED and starts tomorrow, *when* an Admin approves it, *then* the status becomes CONFIRMED and the customer sees "Booking confirmed. We are finding a worker for you."
- **AC-2 (already approved):** *Given* a booking is CONFIRMED, *when* an Admin approves it again, *then* the system returns 409 and nothing changes.
- **AC-3 (past start):** *Given* a REQUESTED booking whose start time passed an hour ago, *when* an Admin approves it, *then* the system returns 422 with the start-time-passed message.
- **AC-4 (cancelled):** *Given* a booking is CANCELLED, *when* an Admin approves it, *then* the system returns 409.
- **AC-5 (authorization):** *Given* a Customer or Worker is logged in, *when* they try to approve a booking, *then* the system returns 403 and nothing changes.
- **AC-6 (clash):** *Given* a customer cancels a booking at the same moment an Admin approves it, *when* both arrive, *then* the first change wins and the other gets 409 "This booking was just changed by someone else. Please refresh."

---

## 9. SPEC-004: Assign a worker

**Covers:** README Must 3 (second half) and 4, FR-3, FR-4, FR-5.
**Actors:** Admin.

### Preconditions
The booking is CONFIRMED (first assignment) or ASSIGNED (change of worker).

### Main flow
1. The Admin opens a CONFIRMED booking and sees the workers who are allowed for it.
2. The Admin chooses a worker.
3. The system assigns the worker, sets the status to ASSIGNED, and shows "Worker assigned".

### Business rules
- BR-1: Only a booking with status CONFIRMED or ASSIGNED can get a worker.
- BR-2: The chosen person must be an active user with the role WORKER.
- BR-3: The worker must have the skill for the booking's service.
- BR-4: **No overlap:** the worker must not have another booking with status ASSIGNED or IN_PROGRESS that overlaps this booking's time (Section 4).
- BR-5: The overlap check and the assignment happen as one step. If two Admins assign the same worker to two overlapping bookings at the same moment, **exactly one succeeds**.
- BR-6: Choosing the worker who is already assigned to this booking is refused.
- BR-7: A booking that has started (status IN_PROGRESS) cannot change worker.
- BR-8: A booking whose start time has passed cannot be assigned.
- BR-9: When the worker is changed, the old worker no longer sees the job and the new worker sees it.
- BR-10: When several checks fail at the same time, the system reports the first failure in this order:
    login and role, missing worker id, booking not found, booking status, start time passed,
    worker invalid, worker skill, worker already assigned, overlap.

### Inputs
| Field | Required | Rule | Error message |
|---|---|---|---|
| bookingId | Yes | Must match an existing booking | "Booking not found" |
| workerId | Yes | Must match an existing worker | "Please choose a worker from the list" |

### Errors
| Situation | Result | Message |
|---|---|---|
| Booking not found | 404 | "Booking not found" |
| Worker not found, inactive, or not a worker | 400 | "Please choose a worker from the list" |
| Worker lacks the skill | 422 | "This worker is not trained for this service" |
| Worker already booked at that time | 409 | "This worker is already booked from {start} to {end}" |
| Same worker already assigned | 409 | "This worker is already assigned to this booking" |
| Status is not CONFIRMED or ASSIGNED | 409 | "This booking cannot be assigned in its current status" |
| Start time has passed | 422 | "This booking's start time has passed" |
| Not an Admin | 403 | "You do not have permission to do this" |

### Acceptance criteria
- **AC-1 (success):** *Given* a booking for "Tap repair" is CONFIRMED and worker Ravi has the plumbing skill and no booking at that time, *when* an Admin assigns Ravi, *then* the status becomes ASSIGNED and Ravi sees the job in his list.
- **AC-2 (overlap):** *Given* Ravi has an ASSIGNED booking from 10:00 to 11:00, *when* an Admin assigns Ravi to a booking from 10:30 to 11:30, *then* the system returns 409 "This worker is already booked from 10:00 to 11:00" and nothing changes.
- **AC-3 (back to back):** *Given* Ravi has a booking from 10:00 to 11:00, *when* an Admin assigns Ravi to a booking from 11:00 to 12:00, *then* the assignment succeeds.
- **AC-4 (simultaneous):** *Given* Ravi is free from 10:00 to 11:00 and two CONFIRMED bookings both start at 10:00, *when* two Admins assign Ravi to each at the same moment, *then* exactly one succeeds and the other gets 409; the losing booking stays CONFIRMED with no worker.
- **AC-5 (skill):** *Given* worker Meena has no plumbing skill, *when* an Admin assigns Meena to a "Tap repair" booking, *then* the system returns 422 "This worker is not trained for this service".
- **AC-6 (change worker):** *Given* a booking is ASSIGNED to Ravi, and Suresh is free and trained, *when* an Admin assigns Suresh, *then* the booking stays ASSIGNED to Suresh and it disappears from Ravi's list.
- **AC-7 (too late):** *Given* a booking is IN_PROGRESS, *when* an Admin tries to change the worker, *then* the system returns 409 and nothing changes.
- **AC-8 (cancelled frees time):** *Given* Ravi's 10:00 to 11:00 booking was CANCELLED, *when* an Admin assigns Ravi to another booking at 10:00, *then* the assignment succeeds.
- **AC-9 (inactive worker):** *Given* a worker's account is disabled, *when* an Admin assigns that worker, *then* the system returns 400 "Please choose a worker from the list".
- **AC-10 (authorization):** *Given* a Worker or Customer is logged in, *when* they try to assign a worker, *then* the system returns 403 and nothing changes.

### Edge cases
- Admin assigns the same worker twice by double click: the second request returns 409 "This worker is already assigned to this booking".
- A worker is disabled after being assigned (see SPEC-008 BR-4: disabling is refused while the worker has active bookings).

---

## 10. SPEC-005: Worker jobs and status updates

**Covers:** README Must 5, FR-6, FR-7.
**Actors:** Worker (own jobs only).

### Main flow
1. The worker opens "My jobs" and sees upcoming jobs.
2. The worker opens a job and sees the details.
3. When the worker arrives and starts, they tap "Start job". When finished, they tap "Complete job".

### Business rules: viewing
- BR-1: By default the list shows only the logged-in worker's jobs with status ASSIGNED or IN_PROGRESS, sorted by start time, earliest first.
- BR-2: The worker can filter by status and by date. Lists are paged (CR-7).
- BR-3: Each job shows: booking id, service name, start and end time, status, customer name, customer phone, address, and details. The customer's phone and address are shown **only** for the worker's own jobs.

### Business rules: status updates
- BR-4: The worker can change a job only along these steps: ASSIGNED to IN_PROGRESS, and IN_PROGRESS to COMPLETED.
- BR-5: A worker can start a job no earlier than 30 minutes before its start time. *(ASSUMPTION)*
- BR-6: A worker can change only jobs assigned to them.
- BR-7: A worker cannot cancel a job. If a worker cannot do a job, they tell the Admin outside the system in Stage 1.

### Inputs: status update
| Field | Required | Rule | Error message |
|---|---|---|---|
| jobId | Yes | Must be a job assigned to this worker | "Job not found" |
| status | Yes | Must be IN_PROGRESS or COMPLETED | "Status must be IN_PROGRESS or COMPLETED" |

### Errors
| Situation | Result | Message |
|---|---|---|
| Job belongs to another worker, or does not exist | 404 | "Job not found" |
| Status step not allowed (for example ASSIGNED to COMPLETED) | 409 | "This job cannot be changed to that status" |
| Starting more than 30 minutes early | 422 | "You can start this job only 30 minutes before its start time" |
| Job is already COMPLETED or CANCELLED | 409 | "This job can no longer be changed" |
| Not a worker | 403 | "You do not have permission to do this" |

### Acceptance criteria
- **AC-1 (list):** *Given* worker Ravi has two ASSIGNED jobs and one COMPLETED job, *when* Ravi opens "My jobs", *then* he sees the two ASSIGNED jobs, earliest first, with customer phone and address.
- **AC-2 (privacy):** *Given* a job is assigned to Suresh, *when* Ravi asks for that job, *then* the system returns 404 "Job not found".
- **AC-3 (start):** *Given* Ravi's job starts at 10:00 and it is 09:45, *when* Ravi taps "Start job", *then* the status becomes IN_PROGRESS.
- **AC-4 (too early):** *Given* Ravi's job starts at 10:00 and it is 08:00, *when* Ravi taps "Start job", *then* the system returns 422 with the 30-minute message and the status does not change.
- **AC-5 (complete):** *Given* a job is IN_PROGRESS, *when* Ravi taps "Complete job", *then* the status becomes COMPLETED.
- **AC-6 (skipped step):** *Given* a job is ASSIGNED, *when* Ravi tries to set COMPLETED directly, *then* the system returns 409 "This job cannot be changed to that status".
- **AC-7 (final):** *Given* a job is COMPLETED, *when* Ravi tries to change it, *then* the system returns 409 "This job can no longer be changed".
- **AC-8 (cancelled while assigned):** *Given* the customer cancelled Ravi's job, *when* Ravi refreshes, *then* the job is no longer in his default list.
- **AC-9 (authorization):** *Given* a Customer is logged in, *when* they open "My jobs", *then* the system returns 403.

### Edge cases
- Worker taps "Start job" twice quickly: the second request returns 409 (the job is already IN_PROGRESS).
- Worker has weak internet and the update fails: the screen shows "Not saved. Please try again." The status stays unchanged. (Offline support is a later stage.)

---

## 11. SPEC-006: View bookings

**Covers:** README Must 6, FR-8, FR-9.
**Actors:** Customer (own bookings), Admin (all bookings).

### Business rules: customer
- BR-1: A customer sees only their own bookings.
- BR-2: The list is sorted by start time, latest first, and is paged (CR-7). The customer can filter by status.
- BR-3: Each booking shows: id, service name, start and end time, address, status, the status message (below), and, when a worker is assigned, the worker's **name only** (SD-5). If cancelled, it also shows the cancellation reason when one exists.

**Status messages shown to the customer**

| Status | Message |
|---|---|
| REQUESTED | "Request received. We will confirm it soon." |
| CONFIRMED | "Booking confirmed. We are finding a worker for you." |
| ASSIGNED | "{worker name} will come at {start time}." |
| IN_PROGRESS | "Your worker has started the job." |
| COMPLETED | "Job completed. Thank you!" |
| CANCELLED | "Booking cancelled." (plus the reason, if any) |

### Business rules: admin
- BR-4: An Admin sees all bookings, with customer name and phone and the assigned worker.
- BR-5: The Admin can filter by status, date range, worker, and service. Default sort: start time, earliest first. Lists are paged.
- BR-6: Date range filter: "from" must not be after "to".

### Errors
| Situation | Result | Message |
|---|---|---|
| Page size or page number invalid | 400 | See CR-7 |
| Unknown status in filter | 400 | "Status must be one of REQUESTED, CONFIRMED, ASSIGNED, IN_PROGRESS, COMPLETED, CANCELLED" |
| "From" date after "to" date | 400 | "The start date must not be after the end date" |
| Worker opens the admin list | 403 | "You do not have permission to do this" |

### Acceptance criteria
- **AC-1 (customer list):** *Given* a Customer has 3 bookings and another customer has 2, *when* the Customer opens "My bookings", *then* they see exactly their 3, latest start first.
- **AC-2 (status text):** *Given* a booking is ASSIGNED to Ravi at 10:00 tomorrow, *when* the Customer views it, *then* they see "Ravi will come at 10:00 AM" and no worker phone number.
- **AC-3 (cancelled reason):** *Given* an Admin cancelled a booking with the reason "No worker available", *when* the Customer views it, *then* they see "Booking cancelled." and the reason.
- **AC-4 (paging):** *Given* an Admin has 45 bookings, *when* the Admin asks for page 1 with the default size, *then* they get 20 bookings and know that more pages exist.
- **AC-5 (filter):** *Given* bookings in several statuses, *when* the Admin filters by CONFIRMED, *then* only CONFIRMED bookings appear.
- **AC-6 (bad page size):** *Given* an Admin asks for page size 500, *when* the request arrives, *then* the system returns 400 "Page size must be between 1 and 50".
- **AC-7 (bad dates):** *Given* an Admin sets "from" 20 Dec and "to" 10 Dec, *when* the request arrives, *then* the system returns 400 with the date message.
- **AC-8 (authorization):** *Given* a Worker is logged in, *when* they call the admin list, *then* the system returns 403.
- **AC-9 (empty):** *Given* a new Customer with no bookings, *when* they open "My bookings", *then* they see an empty list and the text "You have no bookings yet", not an error.

---

## 12. SPEC-007: Cancel a booking

**Covers:** README role table (customer cancels), FR-13, FR-20, and the "reject" step from SD-2.
**Actors:** Customer (own bookings), Admin (any booking). Workers cannot cancel.

### Main flow
1. The user opens a booking and chooses "Cancel".
2. The screen asks: "Are you sure you want to cancel this booking?"
3. The user confirms (and gives a reason where required).
4. The status becomes CANCELLED and the screen shows "Booking cancelled".

### Business rules
- BR-1: Only bookings with status REQUESTED, CONFIRMED, or ASSIGNED can be cancelled.
- BR-2: A **customer** can cancel only their own booking, and only if the start time is **more than 2 hours** away. *(ASSUMPTION, Q7)*
- BR-3: An **Admin** can cancel any booking that is not IN_PROGRESS, COMPLETED, or CANCELLED, at any time before the start of the job.
- BR-4: The reason is **optional** for a customer (up to 200 characters). The reason is **required** for an Admin (5 to 200 characters), and the customer can see it.
- BR-5: After cancelling, the booking no longer counts for the worker's overlap check, so that time is free again.
- BR-6: CANCELLED is final.

### Inputs
| Field | Required | Rule | Error message |
|---|---|---|---|
| bookingId | Yes | Must match a booking the user may see | "Booking not found" |
| reason | Customer: No. Admin: Yes | Admin: 5 to 200 characters. Customer: up to 200 | "Please give a reason (5 to 200 characters)" / "Reason is too long (maximum 200 characters)" |

### Errors
| Situation | Result | Message |
|---|---|---|
| Booking not found, or belongs to another customer | 404 | "Booking not found" |
| Status is IN_PROGRESS, COMPLETED, or CANCELLED | 409 | "This booking can no longer be cancelled" |
| Customer cancels with 2 hours or less left | 422 | "Cancellation is not allowed within 2 hours of the start time. Please call the business" |
| Worker tries to cancel | 403 | "You do not have permission to do this" |

### Acceptance criteria
- **AC-1 (success):** *Given* a Customer owns an ASSIGNED booking starting in 5 hours, *when* the Customer cancels it, *then* the status becomes CANCELLED and the worker's time is free.
- **AC-2 (too late for customer):** *Given* the booking starts in 1 hour, *when* the Customer cancels, *then* the system returns 422 with the 2-hour message and the status does not change.
- **AC-3 (admin can):** *Given* the booking starts in 1 hour and is ASSIGNED, *when* an Admin cancels it with the reason "Worker is sick", *then* the status becomes CANCELLED.
- **AC-4 (admin reason required):** *Given* an Admin cancels without a reason, *when* the request arrives, *then* the system returns 400 "Please give a reason (5 to 200 characters)".
- **AC-5 (reject a request):** *Given* a booking is REQUESTED, *when* an Admin cancels it with the reason "We do not serve this area", *then* the status becomes CANCELLED and the customer sees that reason.
- **AC-6 (other customer's booking):** *Given* Customer A is logged in, *when* A cancels Customer B's booking, *then* the system returns 404 and nothing changes.
- **AC-7 (already cancelled):** *Given* a booking is CANCELLED, *when* anyone cancels it again, *then* the system returns 409.
- **AC-8 (job started):** *Given* a job is IN_PROGRESS, *when* a Customer or Admin cancels it, *then* the system returns 409 "This booking can no longer be cancelled".
- **AC-9 (authorization):** *Given* a Worker is logged in, *when* they try to cancel a booking, *then* the system returns 403.

### Edge cases
- Double click on "Confirm": the second request returns 409 (the first one already cancelled it).
- The worker taps "Start job" at the same moment as the customer cancels: the first change wins and the other gets 409 (Section 4).

### Out of scope
Refunds and cancellation fees (no online payment in Stage 1), rescheduling, cancelling an IN_PROGRESS job (Q11).

---

## 13. SPEC-008: Admin manages workers and services

**Covers:** README role table (admin manages services and workers), FR-11, FR-23.
**Actors:** Admin.

### Business rules: workers
- BR-1: An Admin creates a worker account with name, phone, email, an initial password, and at least one skill (a service).
- BR-2: The same validation as registration applies to name, phone, email, and password (SPEC-001). Email and phone must be unique.
- BR-3: An Admin can add or remove skills for a worker.
- BR-4: An Admin cannot disable a worker who has bookings in ASSIGNED or IN_PROGRESS status. The Admin must reassign or cancel them first.
- BR-5: A disabled worker cannot log in and is not offered for assignment.
- BR-6: Removing a skill is refused if the worker has an ASSIGNED or IN_PROGRESS booking for that service.

### Business rules: services
- BR-7: An Admin creates a service with a name (unique, 2 to 80 characters) and a duration in minutes (15 to 480, a multiple of 15).
- BR-8: An Admin can change the name or duration. A change of duration applies only to **new** bookings; existing bookings keep their times.
- BR-9: An Admin can deactivate a service. Existing bookings stay as they are. New requests for it are refused (SPEC-002 BR-7).

### Errors
| Situation | Result | Message |
|---|---|---|
| Worker has no skill selected | 400 | "Please choose at least one skill" |
| Duplicate service name | 409 | "A service with this name already exists" |
| Duration not in 15 to 480 or not a multiple of 15 | 400 | "Duration must be 15 to 480 minutes, in steps of 15" |
| Disable a worker with active bookings | 409 | "This worker has active bookings. Please reassign or cancel them first" |
| Remove a skill still in use | 409 | "This worker has an active booking for this service" |
| Not an Admin | 403 | "You do not have permission to do this" |

### Acceptance criteria
- **AC-1 (create worker):** *Given* an Admin enters valid details and one skill, *when* they create the worker, *then* a WORKER account exists and can log in.
- **AC-2 (no skill):** *Given* an Admin creates a worker with no skill, *when* they submit, *then* the system returns 400 "Please choose at least one skill".
- **AC-3 (disable blocked):** *Given* worker Ravi has an ASSIGNED booking tomorrow, *when* an Admin disables Ravi, *then* the system returns 409 and Ravi stays active.
- **AC-4 (disable allowed):** *Given* Ravi has no ASSIGNED or IN_PROGRESS booking, *when* an Admin disables Ravi, *then* Ravi cannot log in and is not offered for assignment.
- **AC-5 (service):** *Given* an Admin creates "Fan installation" with 45 minutes, *when* a customer books it at 10:00, *then* the end time is 10:45.
- **AC-6 (bad duration):** *Given* an Admin enters 50 minutes, *when* they submit, *then* the system returns 400 with the duration message.
- **AC-7 (duration change):** *Given* a booking exists for a 60-minute service, *when* an Admin changes the service to 90 minutes, *then* the existing booking keeps its 60-minute time and new bookings use 90.
- **AC-8 (deactivate service):** *Given* an Admin deactivated "Tap repair", *when* a customer submits a new request for it, *then* the system returns 422 "This service is not available right now".
- **AC-9 (authorization):** *Given* a Customer is logged in, *when* they try to create a worker, *then* the system returns 403.

### Out of scope
Deleting users or services (only disabling), resetting passwords, worker working hours and holidays (Stage 3).

---

## 14. Gaps found in README.md

Writing specs showed that `README.md` is missing some things. Finding gaps like this is the reason we write specs before code.

| # | Gap | What to do |
|---|---|---|
| 1 | **No API to list workers available for a booking.** SPEC-004 needs it so the Admin sees only workers who are trained and free | Add `GET /api/bookings/{id}/available-workers` in Phase 3 |
| 2 | **No APIs for managing workers and services** (SPEC-008) | Add worker and service APIs in Phase 3 |
| 3 | **No API to view one booking** (the customer and admin detail screens) | Add `GET /api/bookings/{id}` |
| 4 | **Admin cannot create a booking for a customer who phones.** Many customers book by phone (A1, FR-2 in Phase 1). Without this, the main problem (the diary) is not solved | Recommended: write **SPEC-009: Admin creates a booking on behalf of a customer**, and move it into Stage 1 |
| 5 | **`bookings` table has no cancellation reason and no "cancelled by" column** (SPEC-006 and SPEC-007 need both) | Add columns in Phase 3 (data design) |
| 6 | **`users` table has no "active" flag** (needed for disabling accounts) | Add in Phase 3 |
| 7 | **`README-phase-1.md` has 9 statuses and 7 actors; `README.md` has 6 statuses and 3 roles** | Stage 1 uses the simple version. Add ON_THE_WAY, NO_SHOW, and the Dispatcher and Accounts roles in a later stage |

---

## 15. Open questions

Questions from Phase 1 that these specs still depend on: **Q7** (cancellation rules), **Q10** (job duration and travel time), **Q11** (unfinished job), **Q14** (business hours).

New questions:

- **Q25:** Can customers see the worker's phone number, or only the name? (SD-5)
- **Q26:** Is 2 hours the right minimum time before a booking starts, and 30 days the right maximum? (SPEC-002 BR-2)
- **Q27:** Should the owner be able to cancel a job that is already IN_PROGRESS? (SPEC-007)
- **Q28:** Should a worker be allowed to start a job earlier than 30 minutes before the start time, for example when the previous job ended early? (SPEC-005 BR-5)
- **Q29:** How long should a login last, and do workers need to stay logged in all day? (SPEC-001 BR-5)

---

## 16. Spec review checklist

Use this when you review any spec (yours or AI-written):

1. Is every invented rule marked **ASSUMPTION**?
2. Does every rule use a number or an exact message (no "fast", "easy", "properly", "etc.")?
3. Does every acceptance criterion name the **actor**?
4. Does every spec have a success case, **edge cases**, and an **authorization** case?
5. Does anything contradict `README.md`, `README-phase-1.md`, or another spec?
6. Is it clear what is **out of scope**?

---

## 17. Next step: Phase 3 (Architecture and Technical Design)

After you review this document, Phase 3 turns these specs into design:

1. The full **database design** (tables, columns, relationships, indexes, and the overlap protection).
2. The **API contract** (exact URLs, request and response JSON, error format) written in OpenAPI.
3. The **backend layers** in Spring Boot (controller, service, repository) and where each rule from these specs lives.
4. The **security design** (JWT, roles, and the 404 rule from CR-3).
5. Fixes for the gaps in Section 14.