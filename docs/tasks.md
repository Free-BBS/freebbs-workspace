# Task Register

This file tracks FreeBBS work items before implementation. Add new tasks here first, then create branches and implementation plans only when a task is ready to start.

## Status Values

- `Inbox`: recorded but not started.
- `Planned`: scope is understood and ready for a branch.
- `In Progress`: implementation has started.
- `Blocked`: waiting for clarification, dependency, or external decision.
- `Done`: delivered and verified.

## Tasks

### TASK-2026-07-11-lbh-backend-data-contract

Status: `Done`

Owner: `lbh`

Direction: Backend architecture and database

Due: `2026-07-11`

Completed: `2026-07-11`

Source: Work plan from image/user note

Scope:

- Define data structures for courses.
- Define data structures for chapters.
- Define data structures for knowledge points.
- Define data structures for learning materials/resources.
- Define data structures for discussions.
- Define data structures for learning records.
- Define data structures for user permissions.
- Draft API interface proposals.
- Clarify which data can be written by ordinary users.
- Clarify which data can only be written by administrators.

Delivery:

- Created [Backend Data Contract](backend-data-contract.md).
- Covered courses, chapters, global and course-context knowledge points, resources, discussions, learning records, and scoped user permissions.
- Included the API draft, ordinary-user/admin write-permission matrix, explicit assumptions, open questions, recommended defaults, repository compatibility facts, and implementation risks.
- Kept this task design-only; no product code or database migration was implemented.

Review and verification:

- Independent schema review: `PASS`.
- Independent API contract review: `PASS`.
- Independent permission/security review: `PASS`.
- Markdown table/fence checks and `git diff --check`: passed.
- `npm run workspace:check`: passed.
- GLM was not used; three read-only sub-agents performed the independent reviews and the main agent made all final design decisions.

Expected deliverables:

- Create or update a design document under `docs/` covering:
  - Data structures for courses, chapters, knowledge points, learning materials/resources, discussions, learning records, and user permissions.
  - API draft with route, method, purpose, request shape, response shape, auth/permission requirement, and notes.
  - Write-permission matrix separating ordinary-user writable data from admin-only data.
  - Assumptions and open questions, with recommended defaults so work can continue without user intervention.
- Update this task entry with progress/status after the design draft is completed.

Notes:

- This is a backend architecture and database design task, not an implementation task.
- The user does not know further product details; the agent should infer from repository context and standard learning-community/BBS patterns.
- Use multi-agent or GLM-style review if available for schema/API/security review, but the main agent remains responsible for final judgment.
- Treat the target delivery date as `2026-07-11`.

## Intake Template

### TASK-YYYY-MM-DD-short-name

Status: `Inbox`

Owner: ``

Direction: ``

Due: ``

Source: ``

Scope:

-

Expected deliverables:

-

Notes:

-
