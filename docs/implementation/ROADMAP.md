# Implementation Roadmap

**Status:** Approved plan; work not yet implemented unless explicitly marked complete in repository history.

## Phase 0 — Repository and architecture foundation
- [x] Create repository and establish initial architecture documentation.
- [ ] Confirm project language/runtime and WorkBuddy execution conventions.
- [ ] Add contribution, environment, and local-development guidance.
- [ ] Select database deployment for development.
- [ ] Define initial asset storage layout and backup policy.

**Exit criteria:** A reproducible development environment and reviewed technical decisions.

## Phase 1 — Studio Core
- [ ] Implement project configuration and domain models.
- [ ] Implement PostgreSQL migrations.
- [ ] Implement project, episode, scene, and shot lifecycle.
- [ ] Implement asset registry and version metadata.
- [ ] Implement approvals and audit log.
- [ ] Implement budget reservations and usage ledger.
- [ ] Expose Studio Core MCP with read/write permissions.

**Exit criteria:** Create a project, screenplay scene, shot, approval, and asset record through MCP; validate permissions and state transitions.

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
- [ ] Implement Character and Art Director workflows.
- [ ] Add screenplay and bible templates.
- [ ] Add human approval gates.

**Exit criteria:** Approved concept to locked screenplay, character bible, and shot list.

## Phase 4 — Generation pipeline
- [ ] Define provider-neutral image/video job schemas.
- [ ] Implement one image provider adapter.
- [ ] Implement one video provider adapter.
- [ ] Add asynchronous status, retry, cancellation, and cost tracking.
- [ ] Implement take registration and comparison.
- [ ] Add reference-asset retrieval and continuity review.

**Exit criteria:** A single approved shot can produce multiple traceable takes, with one selected take and no overwritten history.

## Phase 5 — Animation, voice, and post-production
- [ ] Implement Blender capability assessment and adapter.
- [ ] Implement voice and audio adapters.
- [ ] Implement FFmpeg media inspection and assembly.
- [ ] Implement timeline and scene assembly.
- [ ] Implement captions/subtitles.
- [ ] Implement review render and master validation.

**Exit criteria:** A complete scene can be assembled from approved shots and audio into a verified review export.

## Phase 6 — Quality and distribution
- [ ] Implement automated technical QC.
- [ ] Implement continuity review reports.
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

- Work in small, reviewable commits.
- Do not add CI workflows or deploy services without an explicit implementation decision.
- Do not commit generated media, credentials, or provider model files.
- Do not mark a phase complete until its exit criteria are demonstrated.
- Preserve the main branch as the working branch unless the repository owner requests otherwise.
