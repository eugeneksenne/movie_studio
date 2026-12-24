# ArtCraft and Blender Integration Specification

Status: Assessment-first. No native capability is assumed until verified against a pinned installation.

## ArtCraft role

ArtCraft is the primary visual-crafting environment. Studio Core remains authoritative for project state, assets, approvals and versions. ArtCraft is accessed through an adapter exposing only verified capabilities.

## Required assessment

Record repository URL and exact commit/tag; installation/runtime requirements; operating systems and hardware; project formats and import/export; documented APIs, CLI, automation hooks and extensions; authentication/network boundaries; provider integrations and terms; third-party licences; export fidelity/metadata/reproducibility; limitations and manual-only steps.

Do not infer features from screenshots, marketing material or similarly named projects.

## ArtCraft adapter

Potential operations, only when verified: inspect installation/version; report capabilities; open/create project; import approved references; create/edit composition; export asset; verify export. Unsupported operations return CAPABILITY_UNAVAILABLE with safe manual alternative. UI automation is last resort, version-tested, and never described as a stable API.

## Blender integration

Blender is optional for 3D assets, sets, rigging, animation, simulation and rendering. Inspect exact version/add-ons; validate project and dependencies; execute bounded scripts in an isolated project workspace; record script/version/inputs/settings/logs/outputs; enforce resource/time limits; verify exports. Do not execute arbitrary agent-generated scripts on the host without review and sandboxing.

## Handoff and exit criteria

Each import/export is a Studio Core job with IDs, source/destination versions, tool version, settings, checksum and verification. ArtCraft integration is complete only when a pinned installation can be inspected, approved references imported, a usable asset exported and registered with provenance. Blender requires equivalent script and export verification.

## AURORA directing integration

AURORA is the directing intelligence across deterministic 3D and AI-generated cinematic animation. It prepares creative direction, scene/shot plans, performance and camera briefs, continuity constraints and review notes. It does not own project state, assets, approvals, budgets, job state or provider credentials; these remain in Studio Core and adapters.

Each shot declares its primary production method (3D, AI-generated or hybrid) and supporting methods. Blender is the primary deterministic 3D environment where appropriate; AI generation is accessed only through capability-verified provider adapters. AURORA may prepare tool instructions but cannot assume an API, CLI, MCP server or automation hook exists. Python is the preferred orchestration language; C++20 is optional only for measured performance bottlenecks.

See [AURORA Directing System](../architecture/AURORA_DIRECTING_SYSTEM.md) and [Codex skill](../../agents/aurora/SKILL.md). The AURORA workflow must retain the human approval gates, asset verification, security controls and handoff requirements defined above.
