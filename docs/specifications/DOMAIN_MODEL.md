# Domain Model Specification

Status: Baseline domain contract.

## Identity conventions

Use UUID primary keys for persisted entities. Human-readable codes such as SC-001 and SH-001 are labels scoped to their parent, never primary keys. Store timestamps in UTC using timestamptz. Lifecycle values are controlled by migrations and Studio Core. Financial, approval, job and audit history is retained; corrections use compensating records.

## Core entity groups

Project hierarchy: Project, Season (optional), Episode (optional), Act (optional), Sequence (optional), Scene, Shot, Take, Timeline/Edit and Timeline Segment.

Creative content: Creative Document and Document Version; Character and Character Version; Location and Location Version; Prop and Prop Version; Costume and Costume Version; Style Guide and Style Guide Version; Prompt and Prompt Version.

Assets: Asset (logical identity), Asset Version (immutable file/document revision), Asset Dependency (directed exact-version edge), Reference Attachment (ordered references used by one job), Take Selection (chosen version for an edit context).

Governance: Project Membership, Approval Request, Approval Decision, Budget, Budget Reservation, Usage Ledger Entry, Generation Job, Generation Attempt, Agent Task, Capability Snapshot, Audit Event and Idempotency Record.

## Relationships

Project owns members, hierarchy, creative entities, assets, approvals, budgets, jobs and tasks. A Season contains Episodes. An Episode contains optional Acts, Sequences and Scenes. A Scene contains Shots; a Shot contains Takes. An Asset has immutable Versions. A Generation Job has one or more Attempts; attempts may produce multiple verified Asset Versions. Approval requests target an exact typed entity and version or immutable scope snapshot. A reservation is tied to one approved batch. Audit events record actor, action, entity, before/after summary and correlation ID.

## Lifecycle states

Project: draft -> active <-> paused -> completed or archived.

Creative document/version: draft -> in_review -> approved_locked -> superseded.

Scene/Shot: planned -> ready -> in_production -> review -> approved, needs_revision or blocked.

Take: registered -> in_review -> selected, rejected or superseded.

Asset Version: pending_verification -> verified -> approved_locked, rejected or superseded.

Approval: pending -> approved, rejected, withdrawn or expired.

Generation Job: draft -> awaiting_approval -> queued -> running -> succeeded, failed, cancelled, timed_out or needs_reconciliation.

Studio Core validates every transition. Clients cannot write arbitrary states.

## Versioning and dependency graph

Creative documents, prompts, assets, capability snapshots and production plans are versioned. Version numbers increase monotonically; existing versions are immutable. A material upstream change produces a dependency impact report. Dependencies reference exact asset versions and must be acyclic. Impact is classified informational, review-required or blocked. Descendants are never silently regenerated or invalidated.

## Deletion and retention

Deletion is not a lifecycle state. Audit, approval, usage ledger and attempt history are not hard-deleted through ordinary product operations. Asset bytes may be removed only through an authorised retention/legal workflow after dependency and backup checks.
