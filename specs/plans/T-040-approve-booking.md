# T-040: Approve a booking request

Spec: SPEC-003 (BR-1 to BR-4, AC-1 to AC-6), common rules CR-1, CR-2, CR-5
Design: Phase 3 sections 5.2 (endpoint), 5.5 (admin response type), 6.4 (optimistic locking)
Status table: Phase 2 section 4 (REQUESTED to CONFIRMED, Admin only)
Depends on: T-004 (error handling), T-012 (security), T-030 (booking entity and status rules), T-031 (create booking)

## Goal
An Admin can approve a REQUESTED booking, which changes its status to CONFIRMED.
Approving does not assign a worker. Assigning is a separate step (T-042).

## Files to create or change
- booking/BookingController: `PUT /api/bookings/{id}/approve`, Admin only
- booking/BookingService.approve(bookingId): all rules, in one transaction
- booking/BookingStatusRules: use the existing REQUESTED to CONFIRMED transition (from T-030)
- common/Messages: add the SPEC-003 messages
- booking/dto/AdminBookingResponse: reuse the one from T-030
- specs/openapi.yaml: the endpoint is already defined. Check that the code matches it
- test: BookingApproveIT (integration test with a real PostgreSQL)

## Steps
1. Controller: allow only the role ADMIN. A missing login gives 401 and a wrong role gives 403
   (both handled by the security setup from T-012, with the standard error format).
2. `BookingService.approve`, in one transaction, in this order:
   a. booking not found: 404 "Booking not found"
   b. status is not REQUESTED: 409 "Only requested bookings can be approved"
   c. start time has already passed (using the business clock): 422
   "This booking's start time has passed. Please cancel it"
   d. set the status to CONFIRMED. Do not touch the worker (BR-3). Save.
3. If an optimistic-lock failure happens, the handler returns 409
   "This booking was just changed by someone else. Please refresh."
4. Return the booking as the admin response type, with status CONFIRMED.

## Tests (one per AC)
| AC | Test name | How it is tested |
|----|-----------|------------------|
| AC-1 | Spec003_AC1_approveSuccess | REQUESTED booking starting tomorrow, Admin token: 200, status CONFIRMED, worker still empty. The customer's view shows "Booking confirmed. We are finding a worker for you." |
| AC-2 | Spec003_AC2_alreadyConfirmed | Approve the same booking twice: the second call gives 409 and nothing changes |
| AC-3 | Spec003_AC3_startPassedRefused | Booking with a start time one hour in the past (created directly through the repository, because the API refuses past times): 422 with the message |
| AC-4 | Spec003_AC4_cancelledBookingRefused | CANCELLED booking (created directly through the repository): 409 |
| AC-5 | Spec003_AC5_nonAdminForbidden | Customer token and Worker token: 403 and the status is unchanged. No token: 401 |
| AC-6 | Spec003_AC6_simultaneousChange | Two simultaneous approvals of the same booking: exactly one 200 and one 409. (The exact "customer cancels while Admin approves" case is added in T-052, when cancelling exists.) |

## Out of scope
- Rejecting a request. This is done by cancelling with a reason (T-052, decision SD-2)
- Assigning a worker (T-042)
- Notifying the customer


## Definition of done
- All six tests pass
- Messages and status codes match SPEC-003 exactly
- No endpoint, field, or library was added that no spec asked for
- The code matches `specs/openapi.yaml`