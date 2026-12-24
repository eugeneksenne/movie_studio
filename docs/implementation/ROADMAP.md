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
- [x] Define creative-tool adapter requirements; native C++ engine audit and integration remain a new implementation priority.
- [x] Define WorkBuddy delegation, specialist roles, task envelopes and permissions.
- [x] Define workspace UX, review and approval experience.
- [x] Define security, privacy, operational deployment, backup, observability and acceptance testing.

**Specification exit:** The implementation contracts are documented in docs/specifications/README.md. This does not mean the software has been built or validated.

## Phase 0 — Native engine discovery and reproducible baseline

- [ ] Locate the exact C++ source/workspace and runtime used by WorkBuddy to produce the successful short 3D animation.
- [ ] Capture the source commit, build configuration, compiler/toolchain, graphics API, dependencies, runtime environment and invocation command.
- [ ] Locate the produced video, source assets, scene/animation inputs, logs and render settings; record checksums and provenance.
- [ ] Reproduce the existing short video from a clean, documented environment before changing engine code.
- [ ] Inventory implemented engine capabilities and known limitations; distinguish verified features from assumptions.
- [ ] Review selected C++ 3D Styles recipes as technique references; record source commit, recipe IDs, relevant source paths, transferable principles and licence/provenance constraints. Do not bulk-import the catalogue.
- [ ] Confirm implementation language/runtime and WorkBuddy execution conventions.
- [ ] Add contribution, environment and local-development guidance.
- [ ] Select local PostgreSQL development deployment.
- [ ] Define initial asset storage path and backup policy.
- [ ] Confirm workstation and remote/cloud execution boundaries.

**Exit criteria:** The existing C++ animation workflow is located, its build/run path is documented, the short video is reproducible, and a capability/performance baseline is recorded. No engine rewrite is authorised by this phase.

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

## Phase 4 — Asset creation and registration

- [ ] Define asset-generation job schemas for still images, textures and source geometry only; explicitly exclude AI video generation.
- [ ] Implement capability discovery and versioned tool/model snapshots for approved asset tools.
- [ ] Implement asset brief/prompt versioning, batch approvals, budget reservations, asynchronous status and cost reconciliation.
- [ ] Implement secure asset retrieval, validation, cleanup/import and provenance registration.
- [ ] Implement geometry, topology, scale, UV/material and rig-readiness checks appropriate to each asset type.
- [ ] Evaluate Just Add Z on one approved character as an optional source-mesh/rig preparation tool; record exact upstream commit, selected component licences, GPU/resource profile and native C++ import results. No adoption before the Phase 5 round-trip pilot passes.
- [ ] Register immutable character, prop, environment, texture and material versions with reference lineage.
- [ ] Add asset comparison, approval and dependency-impact reporting.
- [ ] Evaluate Code Frames Anime Scenes on one approved stylised landscape shot; pin the upstream commit and Remotion toolchain, assess visual fit, deterministic repeatability, output/compositing requirements and render cost. Keep it optional and isolated from the C++ runtime.

**Exit criteria:** Approved source assets are retrieved, validated, prepared, registered and reusable by the native C++ engine; optional DCC handoffs are separately tested. No generated video is accepted into the production pipeline.

## Phase 5 — Animation, rendering, voice and post-production

- [ ] Implement a capability-checked adapter for the existing C++ animation engine.
- [ ] Add an optional Blender/DCC adapter only for validated complementary workflows.
- [ ] Implement character rigging, deformation validation and reusable animation-action workflows.
- [ ] If the Just Add Z pilot passes, implement a staged, file-oriented character/animation import adapter with Studio Core provenance, checksums, licence manifest and native-engine round-trip validation.
- [ ] Implement keyframe, procedural animation, constraints, simulation and approved motion-retargeting workflows.
- [ ] Implement camera, lighting, scene staging and shot rendering.
- [ ] If the Code Frames pilot passes, decide per shot whether to use an isolated 2D/2.5D Remotion adapter or port only its wind/parallax/environment techniques into native C++; do not introduce an assumed alpha/depth interchange contract.
- [ ] Evaluate and port selected C++ 3D Styles techniques into native engine modules; require matched A/B renders, motion review, performance measurements and licence/provenance records before acceptance.
- [ ] Render verified image sequences and encode footage through FFmpeg or an approved equivalent.
- [ ] Implement voice and audio adapters, dialogue sync, ambience, effects and music mix workflows.
- [ ] Integrate optional Rhubarb Lip Sync only after installation, version, rig-control mapping and output quality are verified.
- [ ] Implement shot-to-scene and scene-to-sequence assembly, captions/subtitles and review masters.
- [ ] Validate frame integrity, frame rate, resolution, colour and audio synchronisation.

**Exit criteria:** A complete scene is animated from registered assets in the native C++ engine, rendered to verified frames and assembled into a review export. At least one selected reference technique is tested against a baseline or explicitly rejected with evidence. Optional DCC tools may be used for approved specialist tasks. No AI video generation is used.

## Phase 6 — Quality and distribution

- [ ] Implement automated technical QC.
- [ ] Implement continuity and dependency-impact reports.
- [ ] Implement rights/provenance release checks.
- [ ] Generate trailer, thumbnail, captions and metadata package.
- [ ] Implement final human approval and manual release checklist.

**Exit criteria:** Release-ready package is produced, but publishing remains a human action.

## Phase 7 — Pilot and scale

- [ ] Produce a 3–5 minute asset-based animated pilot using the native C++ engine.
- [ ] Validate reusable character rigs, animation actions and repeatable character continuity across scenes.
- [ ] Review every pilot sequence in motion with sound; contact sheets alone do not satisfy acceptance.
- [ ] Apply the 1–5 story, acting, composition, continuity, lighting, motion and technical rubric; resolve every score below 4 or record a human-approved exception.
- [ ] Validate render interruption recovery, asset version recovery and backup restoration.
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

- **Phase 0:** validate the existing C++ engine source/build/runtime, WorkBuddy invocation, workstation/cloud boundaries and pinned asset-tool capabilities. Review selected C++ 3D Styles examples as external references only; Python is the orchestration layer and Blender remains optional.
- **Phase 2:** implement verified native C++ engine adapter paths with isolated execution, capability discovery and registered asset/render verification; add optional Blender/DCC adapter only where justified.
- **Phase 3:** implement AURORA skill execution, structured shot-plan schema, directing roles, asset planning and continuity/dependency analysis.
- **Phase 4:** connect approved source-asset creation/import, cleanup, rig-readiness, versioning and registration. Do not integrate AI video generators.
- **Phase 5:** demonstrate complete native C++ asset-to-animation-to-render workflows with sound and editorial handoff; adapt selected C++ 3D Styles techniques only through matched native-engine tests and provenance tracking; use Just Add Z only as an optional character preparation/motion intake tool after a successful native-engine interchange pilot; use Code Frames only as an optional painterly environment path or technique reference after a reproducible shot pilot.
- **Phase 7:** complete an asset-based animated pilot and validate reusable character rigs and continuity across scenes.

No AURORA milestone is complete until the corresponding acceptance evidence exists. See docs/architecture/AURORA_DIRECTING_SYSTEM.md and docs/architecture/CPP_3D_STYLES_INTEGRATION.md.


## Production direction and continuity implementation overlay

This overlay adds Diko-inspired workflow discipline without importing its external platform-specific generation paths. It is additive to the phases above; it does not imply implementation completion.

- [ ] Define and version schemas for specialist task envelopes, shot production records, asset manifests, continuity constraints/impact reports, review findings, approval decisions and checkpoints.
- [ ] Extend the existing Studio Core domain model (do not duplicate entities) with stable production hierarchy IDs and dependency edges from screenplay/asset versions through shots, takes, sequences and edits.
- [ ] Implement bounded AURORA department routing with source-version pinning, explicit scope/exclusions, conflict surfacing and role-specific output contracts.
- [ ] Implement asset identity / appearance-variant / immutable-version separation and provenance validation for characters, props, environments, rigs, materials, textures, animation actions and audio.
- [ ] Implement shot-plan lifecycle and validated native C++ execution subset; reject missing required fields and unsupported capabilities before execution.
- [ ] Implement independent review records with frame/timecode evidence, severity, confidence, smallest practical correction and retest criteria. Enforce human approval and prohibit author self-approval.
- [ ] Implement dependency-impact traversal and bounded rebuild planning; preserve prior versions, takes and editorial history.
- [ ] Implement durable production checkpoints and resume reconciliation with job idempotency keys and output checksums.
- [ ] Add acceptance tests for routing, version identity, shot-schema validation, dependency impact, approval authority, interruption recovery and end-to-end C++ shot execution.

**Exit criteria:** A real pilot can be resumed after interruption without duplicate jobs; a changed source asset produces a correct impact report; a shot can be independently reviewed and human-approved by exact version; and the native C++ engine executes a validated shot contract with registered output provenance. Documentation alone does not satisfy these criteria.

See [Production Direction and Continuity specification](../architecture/PRODUCTION_DIRECTION_AND_CONTINUITY.md) and [AURORA playbook](../../agents/aurora/references/PRODUCTION_DIRECTION_AND_CONTINUITY.md).
