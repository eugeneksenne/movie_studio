# AI Movie Studio

A hybrid AI-assisted film and animation production system for original short films, episodic series, and feature films.

## Vision

AI Movie Studio is a production workspace in which the human creator remains the executive producer and final creative authority. WorkBuddy coordinates specialist roles and connected tools; ArtCraft is the primary visual-crafting environment; pluggable providers perform image, video, voice, and audio generation; Blender and FFmpeg support 3D and post-production workflows.

The studio supports cinematic live-action-style productions, animation, and hybrid productions through one shared project, scene, shot, asset, approval, and continuity model.

## Approved architecture

- **Central controller:** WorkBuddy.
- **Production state and policy:** Studio Core with PostgreSQL.
- **Visual production environment:** Open-source ArtCraft, accessed through a capability-checked adapter.
- **Integration:** MCP servers with explicit, versioned tool contracts.
- **Generation:** Provider adapters; no single provider is mandatory.
- **3D and animation:** Blender where appropriate.
- **Post-production:** FFmpeg plus a human-review editing workflow.
- **Media:** Local working storage with independent backup and optional cloud object storage.
- **Publishing:** Manual. A human must explicitly approve and publish every release.

## Production formats

1. Short films.
2. Episodic animated and live-action-style series.
3. Feature films.

These formats share the same production engine. Their profiles configure story structure, cast scale, continuity scope, schedule, and delivery requirements.

## Core principles

1. Human creative authority and final-cut approval.
2. Hard approval gates; no chargeable generation without batch approval.
3. Provider independence and verified model capability discovery.
4. Persistent IDs and immutable, versioned production assets.
5. No fabricated generation success: files and provider results must be verified.
6. Shot-level regeneration without rebuilding unrelated work.
7. Budget reservations before generation and recorded actual costs.
8. Traceable source, model, licence, prompt, and reference metadata.
9. Resumable projects with duplicate-safe asynchronous job tracking.
10. Secrets never enter source control, prompts, or ordinary logs.
11. Production media is not committed to Git.
12. Projects remain portable if a provider or creative application is replaced.

## Repository map

- docs/architecture/ — system boundaries, agents, MCP contracts, security, WorkBuddy operating model.
- docs/production/ — gated pipeline, workspace, generation jobs, continuity, workflow, quality standards.
- docs/specifications/ — complete product and technical implementation specification index.
- docs/projects/ — individual film/series development packages, approved creative direction, screenplays and project status.
- docs/implementation/ — phased implementation plan and acceptance criteria.
- agents/, mcp/, core/, database/, templates/, scripts/ — implementation areas to be populated in roadmap order.

## Active creative projects

### The Chaos Crew

An original family fantasy-comedy feature film set in Wonderwild. The approved treatment follows four initially unqualified creature friends — Bobo, Zig, Momo and Luma — who receive a mysterious Heartline Crystal delivery. Bramble joins the crew in Episode 5. The story explores the failing Heartline, the disappearance of the Sky Dragons and Vexor's morally complicated attempt to shut the network down.

- Format: one continuous feature film told through eight connected episodes, later assembled into one feature.
- Target runtime: approximately 90 minutes.
- Tone: family fantasy adventure with character-driven dialogue, slapstick, absurd comedy, teamwork and emotional warmth.
- Current stage: approved story treatment; Episode 1 screenplay first draft started; screenplay not yet locked.
- Project package: [docs/projects/THE_CHAOS_CREW](docs/projects/THE_CHAOS_CREW/README.md).

## Specification baseline

The implementation specification pack is indexed in [docs/specifications](docs/specifications/README.md). It covers product requirements, domain model, PostgreSQL schema, Studio Core, approval/budget controls, asset storage, provider adapters, ArtCraft/Blender, WorkBuddy agents, workspace UX, security, operations, and testing/acceptance.

## Current status

**Specification baseline created; implementation pending.** The repository defines the provider-neutral gated production pipeline and the detailed implementation contracts. No production service, database, MCP server, ArtCraft integration, or generation provider should be considered operational until implemented and tested.

Start with [System Architecture](docs/architecture/SYSTEM_ARCHITECTURE.md), [Specification Index](docs/specifications/README.md), [Master Production Pipeline](docs/production/MASTER_PRODUCTION_PIPELINE.md), [WorkBuddy Operating Model](docs/architecture/WORKBUDDY_OPERATING_MODEL.md), and the [Implementation Roadmap](docs/implementation/ROADMAP.md).

## Development approach

Implement in small, verifiable increments on the existing main branch. Prefer documented interfaces and provider APIs over brittle UI automation. Do not add CI workflows or deploy services without an explicit implementation decision. Never add credentials, generated media, private scripts, or licensed model files to Git.


## AURORA — Cinematic Animation Director

AURORA is the integrated directing intelligence for both deterministic 3D animation and AI-generated cinematic animation. It works through WorkBuddy and Studio Core; it is not a separate studio or source of truth. It directs shot-by-shot across 3D, AI-generated and hybrid methods. See [AURORA Directing System](docs/architecture/AURORA_DIRECTING_SYSTEM.md) and the reusable [Codex skill](agents/aurora/SKILL.md).
