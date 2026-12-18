# PostgreSQL Database Specification

Status: Logical schema contract. Physical migration scripts are a Phase 1 implementation deliverable.

## Principles

PostgreSQL is authoritative for metadata and workflow. Media bytes live in local or object storage. No managed vendor or existing database is selected by this document. All schema changes use versioned migrations.

## Required tables

Identity/access: studio_users, project_memberships, service_identities.

Project hierarchy: projects, seasons, episodes, acts, sequences, scenes, shots, timelines, timeline_segments.

Creative content: creative_documents, creative_document_versions, characters, character_versions, locations, location_versions, props, prop_versions, costumes, costume_versions, style_guides, style_guide_versions.

Assets/prompts: assets, asset_versions, asset_dependencies, asset_references, prompts, prompt_versions, take_selections.

Governance/jobs: approval_requests, approval_decisions, budgets, budget_reservations, usage_ledger_entries, generation_jobs, generation_attempts, agent_tasks, capability_snapshots, audit_events, idempotency_records.

## Column conventions

Mutable entities use UUID id, project_id where scoped, created_at, created_by where applicable, updated_at, updated_by and optimistic version where useful. Immutable versions/events/ledger rows carry creation attribution and have no ordinary update/delete path. Use typed columns for keys, states, amounts and query-critical fields. JSONB is reserved for validated provider-specific settings and snapshots.

## Integrity constraints

Foreign keys enforce parent and project ownership. Parent-scoped codes have composite uniqueness. Durations and frame rates must be positive; monetary/credit amounts non-negative. Idempotency keys are unique within principal and operation scope. Provider job IDs are unique within provider account scope. Dependency cycles are rejected transactionally. Take selection is unique per shot and edit context where the edit model expects one active take. State and version constraints are enforced.

## Indexing

Index foreign keys and common project/status/update queries. Add indexes for audit/job chronology, shot take history, asset version chronology, provider job lookup and active idempotency. Add JSONB indexes only for measured query patterns.

## Atomic transactions

Approval decision plus gated transition; budget reservation plus batch authorisation; job creation plus idempotency and audit; verified output registration; cost capture plus reservation adjustment; take selection plus prior selection deactivation must be atomic. Never hold a database transaction open during a remote call or file transfer.

## Migration rules

Sequential immutable migration files and schema-version tracking. Test from empty database and previous supported version. Destructive changes require review, backup and forward-repair notes. Never auto-run migrations against an unknown production database. Seed only non-secret reference data and synthetic development fixtures.

## Access

All writes pass through Studio Core. MCP clients do not receive unrestricted SQL. Reads and writes are project-scoped. Row-level security, if selected, supplements service-layer authorisation.

## Implementation order

Projects/membership/hierarchy; creative documents/versions; assets/versions/dependencies/prompts; approvals/audit/budgets/ledger; jobs/attempts/idempotency/capabilities; timelines/selections/agent tasks.
