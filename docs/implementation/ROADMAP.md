# Implementation Roadmap

**Status:** Approved plan; work not yet implemented unless explicitly marked complete in repository history.

## Phase 0 — Repository and architecture foundation
- [x] Create repository and establish initial architecture documentation.
- [ ] Confirm project language/runtime and WorkBuddy execution conventions.
- [ ] Add contribution, environment, and local-development guidance.
- [ ] Select database deployment for development.
- [ ] Define initial asset storage layout and backup policy.
- [x] Define provider-neutral gated production workflow and workspace standards.

**Exit criteria:** A reproducible development environment and reviewed technical decisions.

## Phase 1 — Studio Core
- [ ] Confirm implementation language/runtime and local WorkBuddy integration conventions.
- [ ] Implement project configuration and domain models.
- [ ] Implement PostgreSQL migrations.
- [ ] Implement project, season, episode, act, scene, and shot lifecycle.
- [ ] Implement asset registry, immutable versions, and dependency graph.
- [ ] Implement approvals, hard-gate transitions, and audit log.
- [ ] Implement budget reservations, generation batch approvals, and usage ledger.
- [ ] Implement project manifest and task-log reconciliation.
- [ ] Implement pause/resume and recovery state.
- [ ] Expose Studio Core MCP with scoped read/write permissions.

**Exit criteria:** Create a project, screenplay scene, shot, locked asset version, approval, budget reservation, job record, and audit event through MCP; validate permissions, hard gates, idempotency, and state transitions.

## Phase 2 — ArtCraft assessment and adapter
- [ ] Pin the ArtCraft repository version/commit to evaluate.
- [ ] Review component licences and third-party model/provider terms.
- [ ] Install and run ArtCraft in the target environment.
- [ ] Inventory supported APIs, commands, project formats, and export paths.
- [ ] Implement capability discovery.
- [ ] Implement only verified adapter operations.
- [ ] Verify exported assets and register them in Studio Core.

**Exit criteria:** A reproducible visual asset handoff with documented capability coverage and no assumed unsupported APIs.

## Phase 3 — Creative agents
- [ ] Implement Writer and Story Editor role instructions.
- [ ] Implement Director orchestration and screenplay breakdown.
- [ ] Implement Character and Production Designer workflows.
- [ ] Implement Cinematographer, Animation Director, Sound Director, and Editor role instructions.
- [ ] Add screenplay, beat-sheet, design-sheet, scene, and shot templates.
- [ ] Enforce human approval gates through Studio Core.

**Exit criteria:** Approved concept to locked screenplay, visual bible, and shot-level production plan.

## Phase 4 — Generation pipeline
- [ ] Define provider-neutral image/video/voice/audio job schemas.
- [ ] Implement capability and model discovery with versioned snapshots.
- [ ] Implement one image provider adapter.
- [ ] Implement one video provider adapter.
- [ ] Add batch approvals, budget reservations, asynchronous status, retry, cancellation, and cost reconciliation.
- [ ] Implement prompt versioning, task logging, and verified downloads.
- [ ] Implement take registration, comparison, and active-take selection.
- [ ] Add reference-asset mapping and continuity review.

**Exit criteria:** An approved shot can produce multiple traceable takes, with exact reference lineage, verified media, one selected take per cut, and no duplicated active jobs.

## Phase 5 — Animation, voice, and post-production
- [ ] Implement Blender capability assessment and adapter.
- [ ] Implement voice and audio adapters.
- [ ] Implement FFmpeg media inspection and assembly.
- [ ] Implement shot-to-scene and scene-to-sequence assembly.
- [ ] Implement dialogue, ambience, effects, and music mix workflows.
- [ ] Implement captions/subtitles.
- [ ] Implement review render and master validation.

**Exit criteria:** A complete scene can be assembled from approved shots and audio into a verified review export.

## Phase 6 — Quality and distribution
- [ ] Implement automated technical QC.
- [ ] Implement continuity and dependency-impact reports.
- [ ] Implement rights/provenance release checks.
- [ ] Generate trailer, thumbnail, captions, and metadata package.
- [ ] Implement final human approval and manual release checklist.

**Exit criteria:** A release-ready package is produced, but publishing remains a human action.

## Phase 7 — Pilot and scale
- [ ] Produce a 3–5 minute live-action-style pilot.
- [ ] Produce a 3–5 minute animated pilot.
- [ ] Validate repeatable character continuity.
- [ ] Validate provider failure recovery and backup restoration.
- [ ] Add series and feature-film scale profiles.
- [ ] Measure generation cost, production time, and quality.

**Exit criteria:** Both pilot workflows pass production and technical acceptance tests.

## Working rules

- Work in small, reviewable commits on the existing `main` branch.
- Do not add CI workflows or deploy services without an explicit implementation decision.
- Do not commit generated media, credentials, or provider model files.
- Do not mark a phase complete until its exit criteria are demonstrated.
- Preserve prior versions and takes; do not overwrite production history.
