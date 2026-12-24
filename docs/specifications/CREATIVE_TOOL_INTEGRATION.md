# ArtCraft, Blender and Asset-Based Animation Integration Specification

Status: Assessment-first. No native capability is assumed until verified against a pinned installation.

## ArtCraft role

ArtCraft is the primary visual-crafting environment. Studio Core remains authoritative for project state, assets, approvals and versions. ArtCraft is accessed through an adapter exposing only verified capabilities.

## Required assessment

Record repository URL and exact commit/tag; installation/runtime requirements; operating systems and hardware; project formats and import/export; documented APIs, CLI, automation hooks and extensions; authentication/network boundaries; provider integrations and terms; third-party licences; export fidelity/metadata/reproducibility; limitations and manual-only steps.

Do not infer features from screenshots, marketing material or similarly named projects.

## ArtCraft adapter

Potential operations, only when verified: inspect installation/version; report capabilities; open/create project; import approved references; create/edit composition; export asset; verify export. Unsupported operations return CAPABILITY_UNAVAILABLE with safe manual alternative. UI automation is last resort, version-tested, and never described as a stable API.

## Blender integration

Blender is the primary animation and rendering engine. It is responsible for assembling approved assets into scenes, rigging characters, creating keyframed/procedural/simulated animation, directing cameras and lights, and rendering the final footage. Inspect exact version/add-ons; validate project and dependencies; execute bounded scripts in an isolated project workspace; record script/version/inputs/settings/logs/outputs; enforce resource/time limits; verify exports. Do not execute arbitrary agent-generated scripts on the host without review and sandboxing.

## Handoff and exit criteria

Each import/export is a Studio Core job with IDs, source/destination versions, tool version, settings, checksum and verification. ArtCraft integration is complete only when a pinned installation can be inspected, approved references imported, a usable asset exported and registered with provenance. Blender requires equivalent script and export verification.

## AURORA directing integration

AURORA directs asset-based cinematic animation. It plans the story, scenes, shots, characters, performance, camera, lighting, rigging, animation and editorial continuity. It does not own project state, assets, approvals, budgets, job state or credentials; these remain in Studio Core and adapters.

**Finished footage must be rendered from approved animated production assets. AI video generators are explicitly excluded.** AI-assisted tools may optionally create source images, textures or geometry, but these are asset inputs only. They must be inspected, prepared, rigged/textured as appropriate, versioned and registered before use. Blender is the primary environment for animation and final rendering. Python is the preferred orchestration language; C++20 is optional only for measured performance bottlenecks.

AURORA must validate rendered image sequences and encoded video, including frame count, frame rate, resolution, colour, missing/duplicate frames and audio synchronisation. See [AURORA Directing System](../architecture/AURORA_DIRECTING_SYSTEM.md) and [Codex skill](../../agents/aurora/SKILL.md).
