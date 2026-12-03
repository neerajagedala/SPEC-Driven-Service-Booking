# Service Booking Platform

## What this is
A home-services booking app. The specs are the source of truth.

## Read before coding
- specs/00-requirements.md      (what and why)
- specs/01-feature-specs.md     (exact behavior, messages, acceptance criteria)
- specs/02-technical-design.md  (database, API, layers, security)
- specs/03-implementation-plan.md (milestones and tasks)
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