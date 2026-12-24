# Implementation Roadmap

**Status:** Specification baseline completed; implementation not yet completed unless explicitly marked otherwise.

## Specification baseline — completed

- [x] Define product scope, supported production formats, users and functional requirements.
- [x] Define domain entities, relationships, lifecycle states, immutable versioning and dependency graph.
- [x] Define PostgreSQL logical schema, integrity rules, indexes and migration requirements.
- [x] Define Studio Core services, commands, state transitions, idempotency and reconciliation.
- [x] Define human approval gates, batch approval scope, budget reservations and usage ledger.
- [x] Define asset registration, storage, verification, lineage, retention and portability.
- [x] Define provider capability discovery, async generation lifecycle, retries and adapter conformance.
- [x] Define ArtCraft assessment and Blender integration requirements.
- [x] Define WorkBuddy delegation, specialist roles, task envelopes and permissions.
- [x] Define workspace UX, review and approval experience.
- [x] Define security, privacy, operational deployment, backup, observability and acceptance testing.

**Specification exit:** The implementation contracts are documented in docs/specifications/README.md. This does not mean the software has been built or validated.

## Phase 0 — Environment and implementation decisions

- [ ] Confirm implementation language/runtime and WorkBuddy execution conventions.
- [ ] Add contribution, environment and local-development guidance.
- [ ] Select local PostgreSQL development deployment.
- [ ] Define initial asset storage path and backup policy.
- [ ] Confirm workstation and remote/cloud execution boundaries.

**Exit criteria:** Reproducible development environment and reviewed technical decisions.

## Phase 1 — Studio Core

- [ ] Implement project configuration and domain models.
- [ ] Implement PostgreSQL migrations.
- [ ] Implement project, season, episode, act, scene and shot lifecycle.
- [ ] Implement creative document/version lifecycle.
- [ ] Implement asset registry, immutable versions and dependency graph.
- [ ] Implement approvals, hard-gate transitions and audit log.
- [ ] Implement budget reservations, generation batch approvals and usage ledger.
- [ ] Implement project manifest and task-log reconciliation.
- [ ] Implement pause/resume and recovery state.
- [ ] Expose Studio Core MCP with scoped read/write permissions.

**Exit criteria:** Through MCP, create a project, screenplay scene, shot, locked asset version, approval, budget reservation, job record and audit event; validate permissions, hard gates, idempotency and state transitions.

## Phase 2 — ArtCraft assessment and adapter

- [ ] Pin the ArtCraft repository version/commit to evaluate.
- [ ] Review component licences and third-party model/provider terms.
- [ ] Install and run ArtCraft in the target environment.
- [ ] Inventory supported APIs, commands, project formats and export paths.
- [ ] Implement capability discovery.
- [ ] Implement only verified adapter operations.
- [ ] Verify exported assets and register them in Studio Core.

**Exit criteria:** Reproducible visual asset handoff with documented capability coverage and no assumed unsupported APIs.

## Phase 3 — Creative agents

- [ ] Implement Writer and Story Editor role instructions.
- [ ] Implement Director orchestration and screenplay breakdown.
- [ ] Implement Character and Production Designer workflows.
- [ ] Implement Cinematographer, Animation Director, Sound Director and Editor role instructions.
- [ ] Add screenplay, beat-sheet, design-sheet, scene and shot templates.
- [ ] Enforce human approval gates through Studio Core.

**Exit criteria:** Approved concept to locked screenplay, visual bible and shot-level production plan.

## Phase 4 — Generation pipeline

- [ ] Define provider-neutral image/video/voice/audio job schemas.
- [ ] Implement capability and model discovery with versioned snapshots.
- [ ] Implement one image provider adapter.
- [ ] Implement one video provider adapter.
- [ ] Add batch approvals, budget reservations, asynchronous status, retry, cancellation and cost reconciliation.
- [ ] Implement prompt versioning, task logging and verified downloads.
- [ ] Implement take registration, comparison and active-take selection.
- [ ] Add reference-asset mapping and continuity review.

**Exit criteria:** An approved shot produces traceable takes with exact reference lineage, verified media, one selected take per cut, and no duplicated active jobs.

## Phase 5 — Animation, voice and post-production

- [ ] Implement Blender capability assessment and adapter.
- [ ] Implement voice and audio adapters.
- [ ] Implement FFmpeg media inspection and assembly.
- [ ] Implement shot-to-scene and scene-to-sequence assembly.
- [ ] Implement dialogue, ambience, effects and music mix workflows.
- [ ] Implement captions/subtitles.
- [ ] Implement review render and master validation.

**Exit criteria:** A complete scene can be assembled from approved shots and audio into a verified review export.

## Phase 6 — Quality and distribution

- [ ] Implement automated technical QC.
- [ ] Implement continuity and dependency-impact reports.
- [ ] Implement rights/provenance release checks.
- [ ] Generate trailer, thumbnail, captions and metadata package.
- [ ] Implement final human approval and manual release checklist.

**Exit criteria:** Release-ready package is produced, but publishing remains a human action.

## Phase 7 — Pilot and scale

- [ ] Produce a 3–5 minute live-action-style pilot.
- [ ] Produce a 3–5 minute animated pilot.
- [ ] Validate repeatable character continuity.
- [ ] Validate provider failure recovery and backup restoration.
- [ ] Add series and feature-film scale profiles.
- [ ] Measure generation cost, production time and quality.

**Exit criteria:** Both pilot workflows pass production and technical acceptance tests.

## Working rules

- Work in small, reviewable commits on the existing main branch.
- Do not add CI workflows or deploy services without an explicit implementation decision.
- Do not commit generated media, credentials or provider model files.
- Do not mark a phase complete until its exit criteria are demonstrated.
- Preserve prior versions and takes; never overwrite production history.

## AURORA implementation overlay

AURORA is an integrated capability, not a separate application. Its design and reusable Codex skill are documented, but runtime implementation remains pending.

- **Phase 0:** validate Python/Blender compatibility, WorkBuddy invocation, workstation/cloud boundaries and pinned tool/provider capabilities. C++ is optional and requires profiling evidence.
- **Phase 2:** implement verified Blender and AI-provider adapter paths with isolated execution, capability discovery and registered output verification.
- **Phase 3:** implement AURORA skill execution, structured shot-plan schema, directing roles, method allocation and continuity/dependency analysis.
- **Phase 4:** connect approved AI generation batches, prompt/reference versioning, asynchronous reconciliation and take registration.
- **Phase 5:** demonstrate deterministic 3D, AI-generated and hybrid sequence assembly with sound and editorial handoff.
- **Phase 7:** complete separate 3D and AI/hybrid pilots and validate cross-method character continuity.

No AURORA milestone is complete until the corresponding acceptance evidence exists. See docs/architecture/AURORA_DIRECTING_SYSTEM.md.
