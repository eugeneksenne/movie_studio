# Testing and Acceptance Specification

Status: Required quality contract.

## Test layers

Unit tests for domain rules, state machines, validation and cost arithmetic. Database tests for constraints, transactions, migrations and concurrency. Contract tests for MCP/provider/tool schemas. Integration tests for Studio Core, PostgreSQL and storage. End-to-end tests from human approval to verified output. Recovery tests for restart, ambiguous provider state, interrupted transfer and backup restore. Security tests for access scope, injection, file handling, secret redaction and approval spoofing. UX/accessibility tests for navigation, keyboard, review, approval and error states.

## Critical invariants

1. No chargeable submission without valid approval and reservation.
2. Approval scope mismatch blocks submission.
3. Concurrent reservations cannot overspend.
4. Same idempotency key/payload returns same result; changed payload conflicts.
5. Unknown provider status never triggers duplicate submission.
6. Pending/running attempts are polled, not resubmitted.
7. Retry creates a new attempt within approved count/spend.
8. Provider success without verified file does not complete job.
9. Locked versions cannot be overwritten.
10. Dependency cycles are rejected.
11. Cross-project reads/writes are denied.
12. Agent identity cannot create human approval.
13. Take selection is scoped and auditable.
14. Final release requires QC and rights checks.
15. Publishing operations are not exposed.

## Database acceptance

Migrations apply from empty and previous supported schema. Foreign keys, uniqueness, checks and project scoping work. Concurrent reservations cannot exceed ceiling. Transaction failure leaves no partial approval/job/ledger state. Audit and ledger are immutable through application commands.

## Provider acceptance

Each adapter proves exact model discovery, capability snapshot, request validation, unsupported-capability errors, estimate provenance/unknown state, submission and provider ID persistence, ambiguous submission recovery, polling, supported cancellation only, output download/checksum/probe/registration, cost reconciliation and safe error redaction. Automated tests use mocks/sandbox; real credits require separate approval.

## Phase 1 Studio Core acceptance

An authorised client can create project/member; create episode/scene/shot hierarchy; version and lock approved screenplay; register asset version/checksum; request and record human approval; create budget/reserve/reconcile usage; create approved generation batch/job; record attempt/status; append audit; export/reconcile manifest and task log. All critical invariants pass.

## Pilot acceptance

Complete one short live-action-style and one animated project; review continuity across shots; pass audio/captions/sync/technical delivery; demonstrate provider-interruption and workstation-restart recovery; restore a backup; measure cost and production time; verify human final-cut and manual publishing boundary.

Do not mark roadmap phases complete based on documentation alone. Require code, automated tests and demonstrated exit evidence.
