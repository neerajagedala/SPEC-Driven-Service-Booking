# Phase 1 README: Requirements for the Service Booking Platform

> Status: Phase 1 complete on paper, v0.5 (requirements only: no code, no solution design)
> Anything marked **DECIDED** was an assumption that the project author accepted on 2026-12-02. It has **not yet been confirmed by a real business owner**.
> ID rule: IDs (FR, NFR, A, C, Q, R, D) are never renumbered or reused. A retired item stays in the file and is marked RETIRED. New items get new numbers.

**About this file.** This is the final Phase 1 output of our Spec-Driven Development (SDD) project. It goes from the problem statement to the conclusion. The business owner's real answers are still missing, so everything marked DECIDED was accepted by the project author and should still be confirmed in an owner interview.

**Contents**

0. Change log
1. Problem statement
2. Goal and success measures
3. Glossary
4. Actors
5. Assumptions
6. Constraints
7. Out of scope for version 1
8. Risks
9. Booking status lifecycle
10. Functional requirements
11. Non-functional requirements
12. User stories and acceptance criteria
13. Decisions needed
14. Open questions
15. AI-assisted analysis
16. Phase 1 conclusion
17. Next step: Phase 2

## 0. Change log (v0.1 to v0.5)

| # | What changed | Why |
|---|---|---|
| 1 | Added FR-19, FR-20 and Section 9 (status lifecycle) | Assumption A5 said the owner approves bookings, but no requirement existed for approving or rejecting. Statuses before ASSIGNED were missing |
| 2 | Added FR-21 to FR-24, revised NFR-1, added D1 and Q21 | Customer identity (guest or registered) was never decided. Login, password reset, and role assignment had no requirements |
| 3 | Added Section 3 (Glossary) and aligned wording in FR-1, FR-2, FR-6, FR-8, FR-9 | "Booking", "job", and "booking request" were used as if they meant the same thing |
| 4 | Made FR-10, NFR-2, NFR-4, NFR-6 measurable | Vague words: "on time", "need them", and a person's speed mixed with system speed |
| 5 | FR-15 raised from Should to Must. NFR-3 now points to FR-3 instead of repeating it | FR-15 conflicted with NFR-11. A rule written twice can drift apart |
| 6 | A10 moved to Risks (R1). Added Section 7 (Out of scope) and Section 8 (Risks). FR-3 and FR-4 actor changed to System | Misplaced items. Scope was not written down in one place |
| 7 | Added Q20 and NFR priorities (NFR-8 marked pending) | Offline updates are an expensive requirement that shapes the architecture |
| 8 | v0.3: Wrote stories and acceptance criteria for FR-3 and FR-5 (Section 12). Filled decisions D1 to D4 with reasons (Section 13). NFR-8 set to Should | Turn open placeholders into testable text and recorded decisions |
| 9 | v0.4: Fixed three inconsistencies. FR-16 (emergency jobs) could create an overlap, which FR-3 forbids. NFR-1 said only owner and admin see all bookings, but the dispatcher must see all bookings to assign workers (FR-9 updated too). NFR-4 and NFR-6 now carry the tested wording for "fast" and "user-friendly" | A spec must not contradict itself |
| 10 | v0.4: Added Q23 and Q24 and two out-of-scope items from the AI-assisted analysis. Added Sections 15, 16, and 17 | Record what we learned and close Phase 1 |
| 11 | v0.5: Every ASSUMPTION accepted by the project author on 2026-12-02 and relabeled DECIDED. IDs (A1 to A11, D1 to D4) unchanged | Assumptions became project decisions. A real owner has still not confirmed them |

## 1. Problem statement

A local home-services business (plumbers, electricians, cleaners) takes bookings by phone. The owner writes each booking in a paper diary and then calls workers by phone to assign the job.

This causes three main problems:

1. **Double bookings:** the same worker, or the same time slot, is given to two jobs.
2. **Forgotten jobs:** a booking is written in the diary but the worker is never told, or the job is missed.
3. **Too many status calls:** customers call the owner to ask "Is someone coming?", and the owner calls workers to ask "Did you finish?"

All information lives in one person's diary and memory, so the business depends on the owner's time and attention.

## 2. Goal and success measures

**Goal:** Give the business one trusted place for all bookings, so jobs are never double-booked or forgotten, and people can see job status without making phone calls.

**Measures (numbers):**

| Measure | Today (baseline) | Target after 3 months |
|---|---|---|
| Double bookings per month | TBD (ask owner, Q2) | 0 |
| Forgotten or missed jobs per month | TBD (ask owner) | 0 |
| Status calls per day (customer to owner, owner to worker) | TBD (ask owner) | 70% fewer *(DECIDED)* |
| Share of bookings recorded in the system | 0% | 95% or more *(DECIDED)* |
| Time for staff to enter one phone booking | TBD | Under 3 minutes *(DECIDED)* |

**DECIDED:** No baseline numbers exist yet. The owner must count them for 2 weeks before launch, otherwise we cannot prove the project worked.

## 3. Glossary

Use these words exactly as defined. Do not use other words for the same thing.

| Term | Meaning |
|---|---|
| Service | A type of work the business offers (for example, "tap repair", "fan installation", "home cleaning") |
| Booking | The single record for one requested service visit, from the first request until it is completed, rejected, or cancelled. It always has one status (see Section 9) |
| Booking request | A booking whose status is REQUESTED (not yet approved or rejected) |
| Job | A booking that has a worker assigned. "Job" is the word used from the worker's point of view |
| Worker | A person who performs jobs (plumber, electrician, cleaner) |
| Skill | A kind of work a worker is qualified to do. A worker can have more than one skill (A2) |
| Scheduled time | The start date and time chosen for a booking, plus its estimated duration (duration per service type: Q10) |
| Overlap | Two bookings for the same worker whose scheduled times intersect. Travel time between jobs may count as part of the time (Q10) |
| Guest customer | A customer with no account, identified by booking reference and phone number (see D1) |

## 4. Actors

| Actor | Description | Main needs |
|-------|-------------|------------|
| Customer | Person who needs a home service. Can be a guest customer or a registered customer (D1) | Book easily, know the arrival time, get reminders, know the price, cancel or reschedule, trust that the booking is confirmed |
| Business Owner | Runs the business and today does all coordination | Stop double bookings, see all jobs in one place, assign the right worker, stop status calls, see workload and money |
| Worker | Plumber, electrician, or cleaner who does the job | See today's and upcoming jobs, get address, customer phone, and job details, update job status, not be sent to a job outside their skill |
| Dispatcher / Office Staff | Person who takes phone bookings and assigns workers. *(DECIDED: may be the owner or a family member.)* | Create bookings for phone customers, approve requests, assign and reassign workers |
| Accounts / Payment Person | Person who tracks payments. *(DECIDED: this is the owner today.)* | Know which jobs are paid or pending, issue receipts |
| System Administrator | Person who manages users, services, and settings. *(DECIDED: this is the owner at first.)* | Add or remove workers, manage services, prices, areas, roles, and access |
| System | Not a person. The software itself, when it enforces a rule or sends an alert automatically | Applies rules the same way every time |

## 5. Assumptions

- **A1:** Many customers are not tech-savvy, so booking by phone must still work, with staff entering the booking into the system.
- **A2:** Some workers have more than one skill (for example, plumbing and electrical basics).
- **A3:** Workers have smartphones, but mobile data can be weak at job sites.
- **A4:** The business works in one time zone and one city or region.
- **A5:** The owner (or dispatcher) approves or confirms bookings; customers do not get instant confirmation in version 1. *(Covered by FR-19.)*
- **A6:** Customers pay cash or UPI after the job; online payment is not needed in version 1.
- **A7:** Price is fixed per service type, or quoted by the owner. No complex pricing rules.
- **A8:** No existing software needs to be connected (no accounting, no CRM).
- **A9:** Version 1 supports one business only (not many businesses on one platform).
- **A10:** RETIRED. Moved to Risks as R1, because it is a risk, not an assumption.
- **A11:** The business has 5 to 20 workers and about 10 to 50 jobs per day.

## 6. Constraints

- **C1:** Budget is small. Hosting, SMS, and WhatsApp message costs must be affordable for a small business *(amount TBD)*.
- **C2:** Owner and workers have low technical skill; training time is short.
- **C3:** The business cannot stop working during the change; the diary and phone must keep working until the team trusts the system.
- **C4:** Project team is small and build time is limited *(timeline TBD)*.
- **C5:** Customer data (name, phone, address) must be handled under applicable Indian data-protection law *(exact rules to be confirmed)*.
- **C6:** If invoices are needed, GST rules apply *(to confirm with owner, Q13)*.

## 7. Out of scope for version 1

All items below are DECIDED by the project author. A real owner should still confirm them.

- Online payment (card, UPI gateway). Payment is only recorded after the job (A6, FR-14).
- More than one business on the same platform (A9).
- Connection to accounting software or a CRM (A8).
- Automatic or optimized worker assignment. Assignment is manual in v1 (Q12 will confirm).
- Customer ratings and reviews.
- Complex pricing rules, discounts, or coupons (A7).
- Route and travel-time planning between jobs. The owner plans routes by hand in v1 (Section 15).
- Customers choosing a preferred worker, and loyalty features (Section 15).

## 8. Risks

| ID | Risk | Effect | Planned response |
|----|------|--------|------------------|
| R1 | Workers take jobs privately and bypass the business (was A10) | Lost income, system data incomplete | Ask owner what is acceptable (Q17). Do not try to solve with software alone |
| R2 | Owner and staff keep using the diary as well as the system | Two sources of truth, double bookings return | Keep diary and system side by side only for a short, fixed period (C3) |
| R3 | Offline status updates conflict with changes made while the worker was offline | Wrong status shown to owner and customer | Decide rules in Q20 before design |
| R4 | No baseline numbers collected before launch | We cannot prove the project worked | Owner counts for 2 weeks (Section 2) |

## 9. Booking status lifecycle

Statuses: **REQUESTED, CONFIRMED, REJECTED, ASSIGNED, ON_THE_WAY, STARTED, COMPLETED, CANCELLED, NO_SHOW** *(NO_SHOW is DECIDED, see Q16 and FR-18)*.

| From | To | Who can do it |
|---|---|---|
| REQUESTED | CONFIRMED | Owner, Dispatcher |
| REQUESTED | REJECTED (reason required) | Owner, Dispatcher |
| REQUESTED | CANCELLED | Customer, Owner, Dispatcher |
| CONFIRMED | ASSIGNED | Owner, Dispatcher |
| CONFIRMED | CANCELLED | Customer (within cancellation rules, Q7), Owner, Dispatcher |
| ASSIGNED | ASSIGNED (a different worker) | Owner, Dispatcher |
| ASSIGNED | ON_THE_WAY | Assigned worker |
| ASSIGNED | CANCELLED | Customer (within cancellation rules, Q7), Owner, Dispatcher |
| ON_THE_WAY | STARTED | Assigned worker |
| ON_THE_WAY | NO_SHOW | Assigned worker |
| STARTED | COMPLETED | Assigned worker |

- COMPLETED, REJECTED, CANCELLED, and NO_SHOW are **final**: no further changes.
- Any change not in this table is not allowed.
- Open: what happens to a job that is STARTED but cannot be finished (Q11).

## 10. Functional requirements

| ID | Requirement | Actor | Priority (Must/Should/Could) |
|----|-------------|-------|------------------------------|
| FR-1 | A customer can submit a booking request by giving service type, address, problem description, and preferred date and time. The booking starts with status REQUESTED | Customer | Must |
| FR-2 | Staff or owner can create a booking on behalf of a customer who phones | Owner, Dispatcher | Must |
| FR-3 | The system must not allow one worker to have two overlapping bookings (see Glossary), even if two requests arrive at the same time | System | Must |
| FR-4 | The system only offers workers who have the right skill for the requested service | System | Must |
| FR-5 | Owner or dispatcher can assign, change, or remove the worker on a job | Owner, Dispatcher | Must |
| FR-6 | A worker can see their own jobs (today and upcoming) with address, customer phone, and job details | Worker | Must |
| FR-7 | A worker can update the status of their own jobs: ON_THE_WAY, STARTED, COMPLETED, NO_SHOW (transitions as in Section 9) | Worker | Must |
| FR-8 | A customer can check the status of their own booking without phoning the owner | Customer | Must |
| FR-9 | Owner and dispatcher see all bookings in one view, filtered by day, status, and worker | Owner, Dispatcher | Must |
| FR-10 | The system warns the owner about confirmed bookings with no worker assigned, and about jobs not STARTED within 15 minutes after the scheduled start time *(15 minutes is DECIDED, Q22)* | System, Owner | Must |
| FR-11 | Admin can manage workers, skills, services, working hours, holidays, and service areas | Admin | Must |
| FR-12 | A customer receives a confirmation and a reminder before the job *(channel TBD: SMS, WhatsApp, or call)* | Customer | Should |
| FR-13 | A customer can cancel or reschedule following the business rules (cut-off time, fee) | Customer, Owner | Should |
| FR-14 | The system records payment status for each job and can produce a receipt | Accounts, Owner | Should |
| FR-15 | The system keeps a history of changes to each booking (who changed what, and when). *(Raised from Should to Must to match NFR-11.)* | Owner | Must |
| FR-16 | Owner can handle an emergency job by moving or reassigning other bookings to make room. An emergency never creates an overlap (FR-3) | Owner | Could |
| FR-17 | A follow-up visit can be linked to the original job (for extra parts or a second visit) | Owner, Worker | Could |
| FR-18 | Basic reports: jobs per week, cancellations, no-shows, jobs per worker | Owner | Could |
| FR-19 | Owner or dispatcher can approve (CONFIRMED) or reject (REJECTED) a booking request. A rejection needs a reason, and the customer can see it | Owner, Dispatcher | Must |
| FR-20 | The system allows only the status changes listed in Section 9 and rejects any other change | System | Must |
| FR-21 | Staff users (owner, dispatcher, worker, accounts, admin) must log in with their own account before using the system | Owner, Dispatcher, Worker, Accounts, Admin | Must |
| FR-22 | A staff user can reset a forgotten password | Owner, Dispatcher, Worker, Accounts, Admin | Should |
| FR-23 | Admin can create staff accounts and give each one a role (owner, dispatcher, worker, accounts, admin). What each role may see and do is limited by NFR-1 | Admin | Must |
| FR-24 | A guest customer can see the status of their booking by entering the booking reference and the phone number used for the booking *(DECIDED, decision D1)* | Customer | Must |

## 11. Non-functional requirements

All numbers and priorities below are DECIDED by the project author. A real owner should still confirm them.

| ID | Category | Requirement (measurable) | Priority |
|----|----------|--------------------------|----------|
| NFR-1 | Security | Staff users must log in (FR-21). Customers log in or use booking reference plus phone (D1, FR-24). Workers can see only their own jobs. Customers can see only their own bookings. Only owner, dispatcher, and admin can see all bookings. Accounts sees only payment-related fields (NFR-2) | Must |
| NFR-2 | Privacy | A worker sees a customer's phone and address only for jobs assigned to that worker. Accounts sees customer name and payment details only. A customer can ask for their data to be deleted. *(Exact rules: confirm with owner, C5)* | Must |
| NFR-3 | Concurrency | The rule in FR-3 must still hold when two requests for the same worker and overlapping times arrive within the same second. (The rule itself is defined only in FR-3.) | Must |
| NFR-4 | Performance | Main pages open in under 3 seconds on a normal 4G phone. At least 95% of booking-form submissions get a response within 2 seconds on a normal 4G phone, measured with 50 test submissions | Should |
| NFR-5 | Availability | System is available 99% of the time between 7 AM and 9 PM. A plan exists for how the business works if the system is down | Should |
| NFR-6 | Usability | After training, staff can enter a phone booking in under 3 minutes. A new worker can learn to view and update jobs in under 15 minutes. In a test with 5 workers who have had no training, at least 4 can mark a job COMPLETED within 2 minutes on their first try, without asking for help. The owner can learn the daily workflow in under 1 hour | Should |
| NFR-7 | Compatibility | Works on low-cost Android phones and current versions of common browsers | Must |
| NFR-8 | Reliability (offline) | Job status updates are not lost when a worker has weak internet; they are saved and sent when the connection returns. *(See D3, Q20, and R3)* | Should |
| NFR-9 | Backup and recovery | Data is backed up every day. After a failure, data is restored within 4 hours, with at most 24 hours of data lost | Must |
| NFR-10 | Language | Screens and messages are in English, and a local language if the owner needs it *(to confirm)* | Should |
| NFR-11 | Auditability | Every change to a booking is recorded with user and time, and kept for at least 1 year (see FR-15) | Must |
| NFR-12 | Cost | Monthly running cost stays within the owner's budget *(amount TBD)* | Must |

## 12. User stories and acceptance criteria

Format: Given / When / Then. The actor is named in every criterion. Each story has a success case, edge cases, and an authorization rule. Example names (Ravi, Suresh) are only examples.

Overlap rule used below *(DECIDED, Q10)*: two bookings for the same worker overlap if their time ranges intersect. A booking that ends at 11:00 and another that starts at 11:00 do **not** overlap. Travel time between jobs is not counted in v1.

### FR-3: No overlapping bookings for a worker

- **Story:** As a dispatcher, I want the system to refuse any assignment that would give a worker two overlapping bookings, so that no customer is left waiting because of a double booking.
- **AC-1 (success):** *Given* worker Ravi has no booking between 14:00 and 16:00 on a day, *when* a Dispatcher assigns Ravi to a CONFIRMED booking scheduled 14:00 to 15:00 that day, *then* the booking becomes ASSIGNED to Ravi and appears in Ravi's job list.
- **AC-2 (edge case: simultaneous requests):** *Given* worker Ravi is free from 10:00 to 11:00 and two CONFIRMED bookings B1 and B2 are both scheduled 10:00 to 11:00, *when* two Dispatchers assign Ravi to B1 and to B2 at the same moment, *then* exactly one assignment succeeds. The other is rejected with the message "Worker is already booked from 10:00 to 11:00", and that booking stays CONFIRMED with no worker.
- **AC-3 (edge case: partial overlap and back-to-back):** *Given* Ravi has an ASSIGNED booking from 10:00 to 11:00, *when* a Dispatcher assigns Ravi to a booking from 10:30 to 11:30, *then* the system rejects it with the same message. *When* the Dispatcher assigns Ravi to a booking from 11:00 to 12:00, *then* the system accepts it, because the two bookings only touch and do not overlap.
- **AC-4 (authorization):** *Given* a Worker or a Customer is logged in, *when* they try to assign a worker to a booking, *then* the system refuses and nothing changes. Only an Owner or Dispatcher can assign (FR-5), and no role can bypass the overlap rule.

### FR-5: Owner assigns or changes a worker

- **Story:** As an owner, I want to assign or change the worker on a confirmed booking, so that every confirmed job has a suitable, available worker and the worker knows about it.
- **AC-1 (success):** *Given* a booking for "tap repair" is CONFIRMED, and worker Ravi has the plumbing skill and is free at that time, *when* the Owner assigns Ravi, *then* the booking becomes ASSIGNED, Ravi sees it in his job list, and the change history records who made the change and when (FR-15).
- **AC-2 (edge case: change worker):** *Given* a booking is ASSIGNED to Ravi, and worker Suresh also has the skill and is free, *when* the Owner changes the worker to Suresh, *then* the booking stays ASSIGNED to Suresh, it disappears from Ravi's job list, and it appears in Suresh's job list.
- **AC-3 (edge case: too late to change):** *Given* a booking is ON_THE_WAY, *when* the Owner tries to change the worker, *then* the system rejects it with the message "Job is already in progress; the worker cannot be changed" (Section 9 allows a worker change only while the booking is ASSIGNED).
- **AC-4 (edge case: wrong skill):** *Given* worker Meena has no plumbing skill, *when* the Owner opens the worker list for a "tap repair" booking, *then* Meena is not offered (FR-4).
- **AC-5 (authorization):** *Given* a Worker is logged in, *when* the Worker tries to assign or change a worker on any booking, *then* the system refuses and nothing changes.

## 13. Decisions needed

All decisions below were accepted by the project author (DECIDED). Change them if a real owner answers differently.

| ID | Decision needed | Decision | Reason | Effect on the project |
|----|-----------------|----------|--------|-----------------------|
| D1 | Do customers need an account, or can they book as guests? | Guests allowed. No customer accounts in v1 | Many customers are not tech-savvy (A1) and most book by phone (FR-2). Forcing sign-up would lose bookings | A guest sees status with booking reference plus phone (FR-24). The screen shows limited details only. Customer login and booking history can be added later |
| D2 | Is change history (FR-15, NFR-11) a Must? | Yes, Must | The business argues about "who changed what" today. History solves disputes and helps find the cause of a double booking | Every booking change is stored with user and time. This affects the data design from the start |
| D3 | Is offline status update (NFR-8) needed in v1? | Should, not Must. If it is built: updates wait on the phone and are sent when the connection returns. If the booking was changed in the meantime, the owner's latest change is kept and the owner is alerted | Weak data at job sites is real (A3), but offline support is expensive and adds conflict rules (R3, Q20). Core scheduling matters more | The first version needs a connection. Workers see a clear "not saved" message if an update fails. Offline support can come in a later version |
| D4 | Do we keep NO_SHOW as a status? | Yes | FR-18 reports no-shows. The owner needs to separate "customer not home" from "job cancelled" | Section 9 keeps NO_SHOW. Rules about a fee for no-shows wait for Q16 |

## 14. Open questions

**Business Owner**
- Q1: How many bookings do you handle on a normal day and on your busiest day?
- Q2: Describe the last double booking. What went wrong, and what did it cost?
- Q3: Should customers book directly, or only send a request that you approve?
- Q4: How is price decided: fixed, per hour, or quoted after inspection?

**Customer**
- Q5: How do customers contact you now, and would they use an app or website?
- Q6: What details do you need from a customer to accept a job?
- Q7: What are the cancellation and rescheduling rules, and is there a fee?

**Worker**
- Q8: How many workers, and does each have one skill or several?
- Q9: Do workers have smartphones and mobile data, and are they comfortable using an app?
- Q10: How long does each job type take, and how much travel time is needed between jobs?
- Q11: What happens when a worker is sick, late, or leaves a job unfinished?

**Dispatcher / Office Staff**
- Q12: Who assigns workers today, and should assignment be manual, automatic, or both?

**Accounts / Payment**
- Q13: How do customers pay, and when? Do you need receipts or GST invoices?

**Admin / System**
- Q14: Which areas do you serve, and what are your working hours, holidays, and rules for after-hours emergency jobs?

**Cross-cutting**
- Q15: If the system fixes only ONE problem first, which one is it, and what does success look like in 3 months?

**Still to find out (from edge-case review)**
- Q16: What should happen when a customer is not at home or cannot be reached?
- Q17: What should happen if a worker takes a job privately instead of through the business?
- Q18: Who is responsible for damage to a customer's property, and is there insurance?
- Q19: How will old diary bookings be handled when the system starts?

**New in v0.2**
- Q20: If a worker marks a job COMPLETED while offline, after the owner has already reassigned or cancelled it, which change wins?
- Q21: Should customers who book online have accounts (login, history), or is booking reference plus phone enough? *(Decision D1)*
- Q22: How many minutes after the scheduled start should a not-started job trigger a warning to the owner? *(FR-10 uses 15, decided by the project author)*

**Added in v0.4 (from the AI-assisted analysis, Section 15)**
- Q23: Can one booking need more than one worker, or last more than one day (for example, a large cleaning job)? *(If yes, FR-3 and the Glossary definition of overlap must change.)*
- Q24: What happens to a worker's next booking when a job runs longer than planned? *(Links to Q10.)*

## 15. AI-assisted analysis

An AI tool was given the requirement-analysis prompt below. The AI only suggests. A human decides what to accept, using one test: *does this help solve the three main problems in Section 1?*

**Prompt used (short form):** "You are a senior business analyst. Context: a home-services business takes bookings by phone and diary. Problems: double bookings, forgotten jobs, many status calls. List the actors and needs, 15 questions grouped by actor, and edge cases or risks. Do NOT design the solution. Mark assumptions."

| Decision | Idea from the AI | Reason |
|---|---|---|
| **Accepted** | A booking that needs more than one worker or lasts several days | It breaks FR-3, which assumes one worker per booking. Added as Q23 |
| **Accepted** | A job that runs long and delays the worker's next job | A real daily problem. Added as Q24 and linked to Q10 |
| **Rejected** | Route and travel-time optimization | Too expensive for v1 (C1). With 10 to 50 jobs a day, the owner can plan routes by hand. Added to Out of scope |
| **Rejected** | Preferred-worker choice and loyalty features | They add scope and do not solve the three main problems. Added to Out of scope |

**Ideas parked for Phase 2 edge-case work (not decided yet):**
- A customer's address is outside the service area
- A customer changes the address or time after confirmation (FR-13 covers rescheduling, but not an address change)
- A worker's phone is lost or stolen while logged in
- Two customers share one phone number (for example, a family)
- A wrong phone number means reminders never arrive
- Whether workers should see the price
- What happens to bookings when a worker leaves the business

## 16. Phase 1 conclusion

### 16.1 What we decided

- **The problem:** the business runs on one person's diary and phone, which causes double bookings, forgotten jobs, and too many status calls.
- **The goal:** one trusted place for all bookings, with zero double bookings and 70% fewer status calls (baselines still to be measured).
- **The model:** a dispatch model. A customer or staff member creates a booking request, the owner or dispatcher approves it and assigns a worker, and the worker updates the status until the job is finished.
- **Scope:** 24 functional requirements (17 Must, 4 Should, 3 Could) and 12 non-functional requirements (7 Must, 5 Should), with 4 recorded decisions.

### 16.2 How the requirements trace back to the problems

| Problem from Section 1 | Requirements that answer it |
|---|---|
| Double bookings | FR-3, FR-4, FR-5, NFR-3 |
| Forgotten jobs | FR-6, FR-7, FR-10, FR-19, FR-20 |
| Too many status calls | FR-8, FR-9, FR-12, FR-24 |
| Trust and safety of data | FR-15, FR-21, FR-23, NFR-1, NFR-2, NFR-11 |

If a requirement cannot be traced to a problem, ask why it exists.

### 16.3 Phase 1 exit checklist

| Item | Status |
|---|---|
| Problem statement and goal with numeric measures | Done. Baselines are TBD |
| Actors, glossary, assumptions, constraints, out of scope, risks | Done |
| Functional and non-functional requirements with priorities | Done |
| Booking status lifecycle | Done. Q11 and Q16 still open |
| Stories and acceptance criteria for the two most important Must requirements (FR-3, FR-5) | Done. The other 15 Must requirements come in Phase 2 |
| Decisions D1 to D4 with reasons | Done, accepted by the project author |
| AI-assisted analysis with accepted and rejected ideas | Done |
| Owner interview to answer Q1 to Q24 | **Not done. This is the biggest gap** |

### 16.4 What we learned

1. Separate the **problem** from the **solution**. "I want an app" is not the problem.
2. Every requirement needs an **actor**, a **number**, and a way to **check** it.
3. Use **one word for one thing** (Glossary), and never renumber IDs.
4. An assumption that describes behavior needs a **requirement** behind it (A5 needed FR-19).
5. **Record decisions with reasons**, so nobody has to guess or repeat the discussion later.
6. AI suggests, and a human accepts or rejects with a reason.

### 16.5 Known limits

- The file was drafted with AI help, and no real owner has confirmed it yet.
- Every number and priority marked DECIDED may change after the owner interview.
- Only two stories have acceptance criteria so far.

## 17. Next step: Phase 2 (Specification Creation)

In Phase 2 we will:

1. Turn this requirements file into a proper **specification**: one small spec file per feature, stored in the repository.
2. Write stories and acceptance criteria for the remaining Must requirements.
3. Define **validation rules**, **error messages**, and **edge cases** exactly.
4. Check the spec for ambiguity and contradictions, as we just did for v0.3.
5. Introduce a spec framework (GitHub Spec Kit) and decide whether it suits this project.

**Before Phase 2:** confirm or change decisions D1 to D4, and, if you can, ask a real person (the owner of a small service business, or someone who has run one) a few of Q1 to Q24.