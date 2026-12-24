# Native C++ Animation Engine, Optional DCC and Asset Integration Specification

Status: Assessment-first. No native capability is assumed until verified against a pinned installation.

## Native C++ animation engine role

The existing C++-based 3D animation/rendering workflow is the primary production engine to preserve and evolve. WorkBuddy has reportedly used it to create a short 3D animation. The exact source tree, executable, build instructions, runtime dependencies, graphics API, renderer, animation systems, invocation contract and generated output must be located and verified before implementation claims are made. Studio Core remains authoritative for project state, assets, approvals and versions.

## Required native-engine audit

Record source repository/path and commit; language standard and compiler; build system and reproducible build command; runtime libraries and graphics API; scene graph/entity model; geometry and material support; camera and lighting systems; animation/rigging/skinning/facial capabilities; physics/simulation; renderer and output formats; frame determinism and performance; threading/resource lifecycle; logging/error handling; security boundaries; test coverage; and exact steps/artifacts from the successful two-minute render. Separate observed capabilities from planned or inferred ones.

## Required assessment

Record repository URL and exact commit/tag; installation/runtime requirements; operating systems and hardware; project formats and import/export; documented APIs, CLI, automation hooks and extensions; authentication/network boundaries; provider integrations and terms; third-party licences; export fidelity/metadata/reproducibility; limitations and manual-only steps.

Do not infer features from screenshots, marketing material or similarly named projects.

## ArtCraft adapter

Potential operations, only when verified: inspect installation/version; report capabilities; open/create project; import approved references; create/edit composition; export asset; verify export. Unsupported operations return CAPABILITY_UNAVAILABLE with safe manual alternative. UI automation is last resort, version-tested, and never described as a stable API.

## Native engine adapter

The native adapter is the primary animation/rendering integration. It must wrap the actual engine interface discovered in Phase 0 (CLI, library API, IPC, MCP or another verified interface; do not assume one exists). It must support capability discovery, bounded scene/animation/render jobs, cancellation where supported, structured status/logging, explicit input/output manifests, version/build identity, deterministic job IDs and output verification. Do not add a second renderer or rewrite engine internals until a measurable gap is established.

## Optional Blender / DCC integration

Blender is an optional specialist environment. It may be used for a task only after its version, scripts, dependencies and export path are verified and its contribution is justified. Execute scripts in an isolated project workspace; record script/version/inputs/settings/logs/outputs; enforce resource/time limits; verify exports. Do not execute arbitrary agent-generated scripts on the host without review and sandboxing.

## Handoff and exit criteria

Each import/export is a Studio Core job with IDs, source/destination versions, tool version, settings, checksum and verification. ArtCraft integration is complete only when a pinned installation can be inspected, approved references imported, a usable asset exported and registered with provenance. Native-engine adapter requires a reproducible end-to-end scene-to-video test. Optional Blender/DCC integrations require equivalent script and export verification.

## AURORA directing integration

AURORA directs asset-based cinematic animation. It plans the story, scenes, shots, characters, performance, camera, lighting, rigging, animation and editorial continuity. It does not own project state, assets, approvals, budgets, job state or credentials; these remain in Studio Core and adapters.

**Finished footage must be rendered from approved animated production assets. AI video generators are explicitly excluded.** AI-assisted tools may optionally create source images, textures or geometry, but these are asset inputs only. They must be inspected, prepared, rigged/textured as appropriate, versioned and registered before use. The existing C++ engine is the primary environment for animation and final rendering. Python is the preferred orchestration language around it; Blender is optional. Do not treat C++ as an optional optimization because it is the existing production engine.

AURORA must validate rendered image sequences and encoded video, including frame count, frame rate, resolution, colour, missing/duplicate frames and audio synchronisation. See [AURORA Directing System](../architecture/AURORA_DIRECTING_SYSTEM.md) and [Codex skill](../../agents/aurora/SKILL.md).
