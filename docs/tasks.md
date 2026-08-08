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

- Review scope: the results below apply to design commit `e99f528`, subsequently merged in workspace commit `c4af763`; the 2026-08-01 revisions are reviewed under `TASK-2026-08-01-lbh-backend-contract-reconciliation` and do not retroactively change this record.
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

### TASK-2026-08-01-lbh-backend-contract-reconciliation

Status: `Done`

Owner: `lbh`

Direction: Backend architecture, database, and cross-service contracts

Due: `2026-08-01`

Completed: `2026-08-01`

Source: Review of all current Free-BBS organization repositories after the 2026-07-11 design delivery

Depends on: None (design-only repository review)

Blocks: All 2026-08-01 backend/database implementation tasks below

External owner: Repository owners must approve the contracts that affect their services; this task does not grant that approval

Scope:

- Reconcile the target backend data contract with Web migrations 016–018 and the live course-map prototype.
- Record the next migration baseline, legacy-map backfill rules, and a separate revisioned map-layout model.
- Decide service/database ownership across Web, Development, Agent, Info Sub-Agent, and Sandbox.
- Draft the trusted Web-to-Agent gateway and published-resource RAG manifest contracts.
- Define implementation order, cross-team ownership, review gates, and follow-up tasks without changing product code.

Expected deliverables:

- [Backend Contract Reconciliation and Roadmap](backend-contract-reconciliation-2026-08-01.md).
- [ADR-0001: Service Data Ownership](adr/0001-service-data-ownership.md).
- [Agent Gateway V1](contracts/agent-gateway-v1.md).
- [RAG Document Manifest V1](contracts/rag-document-manifest-v1.md).
- Updated [Backend Data Contract](backend-data-contract.md) with current repository facts and migration guidance.
- Follow-up implementation queue in this task register.

Notes:

- This task is design-only. It does not run SQL, access production data, modify service code, merge Agent branches, or configure secrets.
- Repository facts are pinned to the refs listed in the reconciliation document.
- Production `SHOW CREATE TABLE` evidence remains a mandatory gate for the first migration implementation task.

Review and verification:

- Independent schema/migration review: `PASS` after resolving migration-ledger bootstrap, staged FKs, per-course cutover, legacy DTO compatibility, assessment ownership, and grant-import provenance.
- Independent Agent Gateway/RAG security review: `PASS` after resolving pairwise identity, request binding/replay, object authorization, pre-model RAG leases, Info second-hop/cancellation, index-control authentication, evidence, streaming, and secret boundaries.
- Independent GitHub/task-ledger review: `PASS` after pinning refs/rulesets, separating Agent convergence from Gateway implementation, and recording dependencies, blockers, external owners, contract approvers, and follow-up tasks.
- Markdown H1/fence checks, 30 table structures, all 17 JSON examples, 37 local links, 13 TASK headings (12 concrete dated IDs plus the template), docs-only scope guard, sensitive-value scan, and `git diff --check`: passed across 7 Markdown files after the final contract corrections.
- `npm run workspace:check`: attempted multiple times from this fresh `freebbs-workspace` clone, including after the final contract corrections; every run was unavailable (`ENOENT`, exit 254) because upstream commit `c4af763` contains no root `package.json`. This result is not reported as a pass and no check harness was invented in this design task.
- Final contract, schema, API, security, RAG, and task-ledger validation completed with no unresolved P0/P1. Physical projection schema remains an explicit 024/025 implementation gate, while opaque authenticated seek cursors remain defined by §6.2.

### TASK-2026-08-01-lbh-schema-migration-foundation

Status: `Blocked`

Owner: `lbh`

Direction: Backend database reliability

Due: `TBD (first implementation task)`

Source: `TASK-2026-08-01-lbh-backend-contract-reconciliation`

Depends on: A database/deployment operator providing read-only engine, version, `sql_mode`, collation, table/index/FK, and migration-ledger evidence from the target environment

Blocks: `TASK-2026-08-01-lbh-identity-capability-foundation` and every later business migration

External owner: Database/deployment operator for baseline evidence and the production migration window (assignee TBD)

Scope:

- Capture a read-only real-schema baseline and reconcile migrations 001–018, `schema.sql`, and runtime `ensure*` behavior.
- Reserve the verified next migration number, expected 019, for a backward-compatible migration-ledger V2 bootstrap executed by one legacy runner in a controlled window; add checksum provenance/adoption, advisory locking for Runner V2, readiness verification, and production-version-matched MySQL fresh/upgrade/retry tests.
- Replace runtime DDL/seed with migration-owned schema and startup readiness in bounded steps.

Expected deliverables:

- Versioned baseline/difference report with no sensitive production rows.
- Safe legacy migration-ledger upgrade that distinguishes adopted historical hashes from checksums verified at execution time.
- CI coverage for fresh install, upgrade, checksum drift, concurrent execution, and partial-DDL retry.
- Explicit rollback/cutover steps before the production application account loses DDL permission.

Notes:

- High-risk migration work; requires a dedicated Web branch and backend/security review.
- Must not edit migrations 001–018 or assume MySQL DDL is transactionally rolled back.

### TASK-2026-08-01-lbh-identity-capability-foundation

Status: `Inbox`

Owner: `lbh`

Direction: Authentication, authorization, and audit

Due: `TBD (after schema-migration foundation)`

Source: `TASK-2026-08-01-lbh-backend-contract-reconciliation`

Depends on: `TASK-2026-08-01-lbh-schema-migration-foundation`

Blocks: Agent Gateway production enablement, course revisions, discussion governance, and learning-record implementation

External owner: Web authentication owner and the current platform administrator for identity/grant baseline approval (assignees TBD)

Scope:

- Make `users.uid` complete and stable: audit null/empty/duplicates, idempotently backfill, enforce `NOT NULL UNIQUE`, forbid application-level mutation, and add cross-service identity fixtures.
- Implement account status, token version, recent re-authentication, request IDs, append-only audit, scoped course duties, platform duties, and service principals.
- Persist Web-only Agent/Info pairwise subjects and short-lived, only-decreasing object-authorization contexts in expected migration 020; base UID never leaves Web, and rotation follows the audited zero-overlap/cancel-old-job contract.
- Migrate `course_material_managers` to contributor grants without silently granting reviewer or course-admin capability. Each imported grant records the current approving platform administrator, execution-time `granted_at`, an explicit migration reason, and the legacy source reference; it must not invent a historical actor or timestamp.
- Make migration 021 the only writer for imported manager grants; later course backfill may reconcile and consume the mapping but must not insert or regrant it.
- Stop legacy user-update routes from bypassing explicit grant, reason, last-admin, and audit controls.

Expected deliverables:

- Forward-only business migrations after the ledger bootstrap, expected 020/021.
- Capability middleware and deny-path tests for suspended, expired, cross-scope, self-review, stale-token, and last-admin cases.
- Service credentials stored outside the database, with version and rotation metadata only.

### TASK-2026-08-01-agent-branch-convergence

Status: `Inbox`

Owner: Agent group (external owner confirmation required)

Direction: Agent repository integration hygiene

Due: `TBD (before Agent-side Gateway or RAG production integration)`

Source: [Backend Contract Reconciliation and Roadmap](backend-contract-reconciliation-2026-08-01.md)

Depends on: Agent repository owner confirming the current `main` baseline and the scope of each replacement PR

Blocks: Agent-side Gateway implementation and production RAG/Navigation/Info integration; it does not block Web/Agent contract-fixture drafting

External owner: `freebbs-agent` repository owner; Info changes additionally require the `subagent-eeinfo` owner

Scope:

- Start every replacement branch from current `freebbs-agent/main`; do not merge `rag_dev` or reuse its full history as the integration base.
- Produce a branch/commit-to-replacement-task inventory that keeps Gateway/auth, Navigation, RAG evaluation/algorithm, and Info integration in separately reviewable PRs; this convergence task does not implement any of those product changes.
- Treat Navigation commit `a3315cf` as a source for selective adaptation, not a whole cherry-pick; exclude smart-chunking code/artifacts outside Navigation scope and static configuration/API-key patterns.
- Treat `159c0a4` as selective hybrid/evaluation input and `464a22f` as a separate evaluation candidate; do not ship arbitrary `--repo-url` ingestion.
- Reimplement the Info bridge only after the second-hop delegation and deployment contract are approved; do not merely rebase the current Draft.

Expected deliverables:

- A reviewed convergence/supersession record naming the main-based replacement task, owner, base, and disposition of each existing branch/PR.
- Separate task/PR boundaries for Gateway, Navigation, RAG evaluation, and Info integration, without carrying product code in the convergence change.
- CI guard that rejects model binaries, generated indexes, spreadsheets, temporary plans, secrets, and unapproved large files.

Notes:

- Backend/database ownership does not authorize merging or rewriting Agent-owned branches; Agent owner approval remains mandatory.

### TASK-2026-08-01-cross-agent-gateway-v1

Status: `Inbox`

Owner: `lbh` + Agent group (Agent owner confirmation required)

Direction: Web/Agent security integration

Due: `TBD (fixtures can start now; production enablement follows identity and Agent hardening)`

Source: [Agent Gateway V1](contracts/agent-gateway-v1.md)

Depends on: Fixture drafting may begin against the `Proposed` contract; implementation begins only after required owner approval. Production enablement additionally depends on `TASK-2026-08-01-lbh-identity-capability-foundation` and `TASK-2026-08-01-agent-branch-convergence`

Blocks: Production RAG/Navigation routing, the separate Info job-proxy task, and any release of restricted Agent output

External owner: Agent owner and security reviewer

Scope:

- Implement distinct service authentication, short-lived user delegation, payload allowlisting, object-authorization contexts, and safe response envelopes for the Gateway foundation.
- Remove username, full name, unverified student number, browser-supplied permissions, and arbitrary context from trusted Agent input.

Expected deliverables:

- Shared JSON Schema/OpenAPI examples consumed by Node and Python tests.
- Web and Agent contract tests for token, scope, UID ownership, timeout, pending, partial, and error-redaction cases.
- Pairwise-subject and object-authorization-context persistence/rotation tests, with no downstream exposure of the base Web UID.
- A main-based Agent Gateway/auth implementation PR owned by the Agent group; this deliverable does not belong to the branch-convergence task.
- A machine-validated route/tool/service-principal catalog, with CI proving production builds expose no demo/debug/auth-bypass route or arbitrary URL configuration.

Notes:

- Web-to-Agent, Agent-to-Web settings/authz, Agent-to-Info, Sandbox, RAG control/result credentials, and all signed token families remain distinct; Info second-hop tokens are additionally encrypted to Info so Agent cannot read `ips_` inner claims.
- Info route and auto-authentication stay disabled in this task; owner-bound execute/status/lease/cancel is implemented only by `TASK-2026-08-01-cross-info-job-proxy-v1` after 025 job/outbox persistence, deployment topology, and verified campus identity are approved.

### TASK-2026-08-01-lbh-course-content-revisions

Status: `Inbox`

Owner: `lbh`

Direction: Course, chapter, knowledge graph, and layout data

Due: `TBD (after migration and capability foundations)`

Source: [Backend Contract Reconciliation and Roadmap](backend-contract-reconciliation-2026-08-01.md)

Depends on: `TASK-2026-08-01-lbh-schema-migration-foundation` and `TASK-2026-08-01-lbh-identity-capability-foundation`

Blocks: Course-bound resource/RAG implementation, assessment content, discussion-to-knowledge-point links, and learning-record implementation

External owner: Course-content owner for initial publication decisions; current platform administrator for imported contributor-grant approval (assignees TBD)

Scope:

- Implement course/chapter/global-KP/course-context canonical and immutable revisions, independent review/publication, relations, and revisioned map layouts.
- Backfill `courses / course_map_*` with stable public IDs, aliases, checksums, and a compatibility read adapter.
- Consume and reconcile the contributor-grant mapping written by migration 021; do not repeat the import or grant new privilege from this task.

Expected deliverables:

- Forward-only content and backfill migrations, expected 022/023 after baseline confirmation.
- Dry-run and reconciliation output for every course, node title/summary/Markdown, symmetric-edge dedupe/collision, directed edge, position, and background.
- Public course-list, map, and node-detail reads that never expose working revisions and remain legacy-compatible during per-course cutover, including `legacy_node_key` and `sequence → ordered` projection.

### TASK-2026-08-01-cross-rag-published-content-pipeline

Status: `Inbox`

Owner: `lbh` + Agent group

Direction: Learning resources and RAG

Due: `TBD (after course revisions and Agent Gateway V1)`

Source: [RAG Document Manifest V1](contracts/rag-document-manifest-v1.md)

Depends on: `TASK-2026-08-01-lbh-course-content-revisions`, `TASK-2026-08-01-cross-agent-gateway-v1`, and `TASK-2026-08-01-agent-branch-convergence`

Blocks: Production use of course RAG and `TASK-2026-08-01-cross-info-job-proxy-v1`, because both intentionally consume the shared 025 durable job/outbox/cancellation projection; no other backend task

External owner: Agent/RAG owner and security reviewer

Scope:

- Implement private uploads, scanning, resource revisions/bindings, immutable RAG snapshots, approved index profiles/results, idempotent index jobs, citations, and invalidation.
- Keep academic, development-organization, campus-live, and private-user sources in separate namespaces and authorization domains.

Expected deliverables:

- Resource and Agent job migrations, expected 024/025 after baseline confirmation.
- Before writing 024/025, a jointly approved physical schema/index matrix for invocation, tool execution, job, index result/chunk ledger, citation, recommendation, read-lease and cancellation projections: field types, internal/public IDs, FK/unique/index constraints, state machine, retention, and exact writer capability.
- Deterministic manifest/checksum fixtures shared by Web and Agent.
- Independent index-control/result credentials and signed job/profile fixtures, plus a Web-owned exact-result chunk ledger and snapshot/result epoch/read-lease flow.
- Contract tests for build/attempt idempotency, moving `CURRENT`, cancel/result/activate races, late results, one-time epoch CAS, and exact model-input chunk checksum verification before lease/model invocation.
- End-to-end tests for unpublished content, access filtering, retry, partial failure, withdrawal, and citation revocation.

### TASK-2026-08-01-cross-info-job-proxy-v1

Status: `Inbox`

Owner: `lbh` + Agent group + Info owner

Direction: Owner-bound Info integration and revocation-safe async jobs

Due: `TBD (after Gateway foundation and migration 025)`

Source: [Agent Gateway V1](contracts/agent-gateway-v1.md)

Depends on: `TASK-2026-08-01-cross-agent-gateway-v1`, `TASK-2026-08-01-cross-rag-published-content-pipeline`, and `TASK-2026-08-01-agent-branch-convergence`

Blocks: Production enablement of `agentHint=info`; no unrelated backend task

External owner: Agent owner, Info owner, Web security reviewer, and deployment/privacy owner

Scope:

- Implement owner-bound Info execute/status/lease/cancel only after the 025 job/outbox/read-lease/system-cancellation projections exist.
- Keep normal user actions on short-lived delegation intersection semantics; allow system cancellation after suspension, revocation, object invalidation, or deletion only through an exact job-bound, request-bound, cancel-only assertion and persisted revocation event.
- Keep `auto_authenticate=false` until deployment topology, campus identity verification, encrypted Cookie lifecycle, retention, and user-visible interaction are approved.

Expected deliverables:

- Shared Web/Agent/Info schemas for the four endpoint capabilities and their distinct sign-then-encrypt second-hop tokens; Agent fixtures must prove the `ips_` inner subject is opaque and never logged/reflected.
- Durable owner/job/pairwise-subject mapping, idempotent outbox delivery, `cancellation_pending → cancelling → cancelled`, and restart recovery.
- Tests proving suspended/revoked users cannot execute/status/lease/read results while legitimate system cancellation still succeeds; cross-subject/job, replay, late-result and unreachable-downstream cases fail closed.
- Info owner and security reviewer approval before the route feature flag can be enabled.

### TASK-2026-08-01-lbh-discussion-governance

Status: `Inbox`

Owner: `lbh`

Direction: Discussion integrity, moderation, and course linkage

Due: `TBD (after identity/capability foundation; course links after course revisions)`

Source: [Backend Data Contract](backend-data-contract.md)

Depends on: `TASK-2026-08-01-lbh-identity-capability-foundation`; course/knowledge-point linkage additionally depends on `TASK-2026-08-01-lbh-course-content-revisions`

Blocks: Production moderation-Agent suggestions and course-featured discussion flows

External owner: Community/moderation owner for policy reason codes, SLA, and anonymous-content escalation rules (assignee TBD)

Scope:

- Extend the existing forum tables rather than create a second discussion system: comment soft deletion, report/case/action history, idempotency, scoped moderation, and reviewed course/knowledge-point links.
- Keep anonymous author identity out of public and Agent DTOs; risk suggestions may open a case but never hide, delete, ban, deanonymize, or reward content.

Expected deliverables:

- Forward-only migrations and compatibility tests against existing post/comment/reaction/moderator data.
- Deny-path tests for cross-board moderation, anonymous identity exposure, replayed reports/actions, self-issued privilege, and Agent direct enforcement.
- Audited reason-coded moderation transitions and a separately authorized emergency path.

### TASK-2026-08-01-lbh-assessment-content-revisions

Status: `Inbox`

Owner: `lbh`

Direction: Versioned self-test content and grading policy

Due: `TBD (after course revisions; before authoritative attempts)`

Source: [Backend Data Contract](backend-data-contract.md)

Depends on: `TASK-2026-08-01-lbh-identity-capability-foundation` and `TASK-2026-08-01-lbh-course-content-revisions`

Blocks: `TASK-2026-08-01-lbh-learning-records-projection` and execution-backed assessment integration

External owner: Course-content owner/reviewer for question and rubric publication; Sandbox owner for any execution-backed question type (assignees TBD)

Scope:

- Implement `self_tests`, immutable `self_test_revisions`, versioned questions/options/rubrics, independent review/publication, and exact course-context ownership.
- Add `course_knowledge_point_revisions.primary_self_test_id` only after the self-test tables exist, with composite constraints proving the published self-test belongs to the same course context.
- Separate deterministic/manual/Agent-candidate/execution-backed grading modes; no content author may approve the same exact revision, and an Agent candidate is never an authoritative score by itself.

Expected deliverables:

- A forward-only self-test migration using the next number verified at implementation time, plus review/publication and primary-pointer APIs.
- Deterministic fixtures binding attempt tokens to exact published self-test/question revisions and checksums.
- Deny-path tests for draft/stale/cross-course tests, author self-review, answer-key leakage, untrusted grader results, and post-publication mutation.

### TASK-2026-08-01-lbh-learning-records-projection

Status: `Inbox`

Owner: `lbh`

Direction: Learning sessions, events, assessment facts, and progress projection

Due: `TBD (after course revisions and identity/capability foundation)`

Source: [Backend Data Contract](backend-data-contract.md)

Depends on: `TASK-2026-08-01-lbh-identity-capability-foundation`, `TASK-2026-08-01-lbh-course-content-revisions`, and `TASK-2026-08-01-lbh-assessment-content-revisions`; execution-backed assessment types additionally depend on an approved Sandbox contract

Blocks: Production learning-path recommendations, authoritative assessment scoring, and progress display

External owner: Learning-product owner for calculation thresholds; Agent owner for recommendation DTOs; Sandbox owner for execution-backed assessments (assignees TBD)

Scope:

- Implement immutable learning sessions/events and assessment attempts, plus a versioned, rebuildable progress projection.
- Let users confirm plans and submit evidence, while preventing browsers and Agents from writing authoritative score, pass/fail, completion stars, or effective-review counts.
- Bind attempts and recommendations to exact published content/self-test revisions, owner, idempotency key, and authorization snapshot.

Expected deliverables:

- Forward-only migrations, versioned event/payload schemas, projector service capability, and full-rebuild procedure.
- Tests for duplicate events, cross-user access, stale content revisions, concurrent projection, candidate-versus-authoritative grading, and deterministic recalculation.
- Explicit calculation version, privacy/retention defaults, and reconciliation metrics between facts and projection.

## Intake Template

### TASK-YYYY-MM-DD-short-name

Status: `Inbox`

Owner: ``

Direction: ``

Due: ``

Source: ``

Depends on: ``

Blocks: ``

External owner: ``

Scope:

-

Expected deliverables:

-

Notes:

-
