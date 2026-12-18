# Studio Core Specification

Status: Target service contract; implementation pending.

## Responsibility

Studio Core is the sole authoritative writer of production state. It validates transitions, permissions, approvals and budgets, assigns stable IDs, maintains dependencies, and records audit history. WorkBuddy and MCP clients use typed domain services, not direct SQL.

## Service modules

Project/membership; production hierarchy; creative documents/versioning; asset registry/dependencies; approval workflow; budget/usage ledger; generation jobs/attempts; capability registry; agent tasks; workspace reconciliation/export; audit/activity. Initially these may run in one modular application; microservices are not required.

## Commands and queries

Commands mutate and return resulting entity/version plus audit correlation ID. Queries are read-only and paginated. Queries must not create approvals, reservations, jobs or side effects.

Required commands include create/update/pause/resume/archive project; manage membership; create hierarchy nodes; create/version/submit/lock creative documents; register and verify asset versions; add dependencies; create/decide approvals; propose batches; reserve/reconcile budget; create jobs/attempts; update status from provider evidence; register outputs; select takes; pause/resume/reconcile project.

## Transition contract

Every transition declares allowed source state, target state, actor permission, required approval/reservation, evidence, atomic side effects, audit event and idempotency behaviour. Invalid transitions return INVALID_STATE and current state without partial mutation.

## Concurrency and idempotency

Use optimistic concurrency for ordinary edits and row locks for budgets and exclusive take selection. Every mutating operation accepts an idempotency key. Same key and same payload returns the original result; same key with a different payload returns conflict. Remote submission ambiguity must be reconciled against provider job ID/request fingerprint before retry.

## Error envelope

Stable code, safe message, retryable boolean, correlation ID and optional safe details/remediation. Never expose secrets, raw auth headers or unfiltered provider payloads.

## Events

Emit domain events after commit; use an outbox if reliable downstream delivery is required. Initial events: project.created/paused/resumed, document.version_created/locked, approval.requested/decided, budget.reserved/reconciled, generation.submitted/status_changed/output_verified, asset.version_registered/locked, take.selected and timeline.rendered. Consumers tolerate duplicate delivery by event ID.

## Resume/reconciliation

Load database state; compare project manifest and append-only task log; poll known pending jobs; verify files/checksums; detect missing/orphan files, unknown provider jobs, duplicate submissions and state mismatches. Apply only safe deterministic repairs. Ambiguous financial or creative conflicts require human resolution.

Metadata operations never wait for media generation. Media bytes are not returned through ordinary metadata MCP tools.
