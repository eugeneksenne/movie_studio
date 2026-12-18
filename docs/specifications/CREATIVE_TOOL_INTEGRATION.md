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
