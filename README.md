# AI Movie Studio

A hybrid AI-assisted film and animation production system for original short films, episodic series, and feature films.

## Vision

AI Movie Studio is a production workspace in which the human creator remains the executive producer and final creative authority. WorkBuddy coordinates specialist roles and connected tools. The studio's primary animation direction is to evolve the existing C++-based 3D animation/rendering workflow that has already produced a short video. The engine implementation and its reproducible build/artifact are not yet present in this repository, so its exact capabilities must be audited before they are declared operational. Blender is optional, not a mandatory dependency. ArtCraft and other verified tools may assist with source assets; voice/audio tools and FFmpeg may support post-production.

The studio supports cinematic live-action-style productions, animation, and hybrid productions through one shared project, scene, shot, asset, approval, and continuity model.

## Approved architecture

- **Central controller:** WorkBuddy.
- **Production state and policy:** Studio Core with PostgreSQL.
- **Visual production environment:** Capability-verified visual tools; ArtCraft is optional and must not be assumed operational.
- **Integration:** MCP servers with explicit, versioned tool contracts.
- **Source assets:** Optional, capability-verified asset-creation tools; no AI video-generation providers.
- **Animation and footage:** Existing C++-based animation/rendering workflow is the primary engine to audit and evolve; Blender or other DCC tools are optional adapters when they add measurable value.
- **3D and animation:** Native C++ engine first; optional external tools only by validated capability.
- **Style and cinematography references:** [C++ 3D Styles](https://github.com/petergpt/cpp-3d-styles) — a curated library of C++ visual-style studies, cinematic examples and Code-to-Video workflows. Use selected recipes as reference material and adapt proven techniques to Movie Studio's native engine; do not replace the engine or import the full catalogue/media package.
- **Character preparation and motion intake:** [Just Add Z](https://github.com/lurkar/just-add-z) — an optional evaluation candidate for image-to-3D character assets, humanoid rigging, Mixamo/BVH motion retargeting, diagnostic motion checks and GLB/FBX handoff. The native C++ engine remains the production renderer. No AI video features; Blender is not mandatory; model/dependency licences and local-server security must be reviewed before use. See [Just Add Z Integration](docs/architecture/JUST_ADD_Z_INTEGRATION.md).
- **Stylised environment art:** [Code Frames Anime Scenes](https://github.com/code-frames/codeframes-anime-scenes) — an optional TypeScript/React/Remotion Canvas 2D reference and candidate renderer for painterly anime landscapes, procedural trees, grass, clouds and coherent wind. Use selectively for approved 2D/2.5D shots or port techniques into native C++; it is not a 3D engine. See [Code Frames integration](docs/architecture/CODE_FRAMES_ANIME_SCENES_INTEGRATION.md).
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
2. Hard approval gates; no chargeable asset creation or render spend without approval.
3. Tool independence and verified asset-tool capability discovery.
4. Persistent IDs and immutable, versioned production assets.
5. No fabricated production success: source assets, animation renders and encoded footage must be verified.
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

The implementation specification pack is indexed in [docs/specifications](docs/specifications/README.md). It covers product requirements, domain model, PostgreSQL schema, Studio Core, approval/budget controls, asset storage, provider adapters, native C++ animation-engine integration, optional creative-tool adapters, WorkBuddy agents, workspace UX, security, operations, and testing/acceptance.

## Current status

**Repository status: documentation and production-planning baseline; engine integration not yet verified here.** The user reports that WorkBuddy has already produced a short 3D animation using a C++-based workflow. The current Git tree contains no C/C++ source, build files, executable, engine adapter or generated video artifact, so the implementation that produced it must be located and audited before the repository can claim it is reproducible or production-ready. Do not describe the C++ engine as absent from the user's wider environment; only its implementation is absent from this repository snapshot. The native engine is the primary evolution target; Blender is optional.

Start with the [Engine Evolution Decision](docs/architecture/ENGINE_EVOLUTION_DECISION.md), [C++ 3D Styles Integration](docs/architecture/CPP_3D_STYLES_INTEGRATION.md), [System Architecture](docs/architecture/SYSTEM_ARCHITECTURE.md), [Specification Index](docs/specifications/README.md), [Master Production Pipeline](docs/production/MASTER_PRODUCTION_PIPELINE.md), [WorkBuddy Operating Model](docs/architecture/WORKBUDDY_OPERATING_MODEL.md), and the [Implementation Roadmap](docs/implementation/ROADMAP.md).

## Development approach

Implement in small, verifiable increments on the existing main branch. Prefer documented interfaces and provider APIs over brittle UI automation. Do not add CI workflows or deploy services without an explicit implementation decision. Never add credentials, generated media, private scripts, or licensed model files to Git.

## AURORA — Cinematic Animation Director

AURORA is the integrated directing intelligence for asset-based animation. AI-assisted tools may create source assets such as concept images, textures or geometry, but finished footage is animated and rendered from registered production assets through the evolving native C++ engine; Blender is optional. AI video generators are explicitly excluded. AURORA works through WorkBuddy and Studio Core; it is not a separate studio or source of truth. See [AURORA Directing System](docs/architecture/AURORA_DIRECTING_SYSTEM.md), the reusable [Codex skill](agents/aurora/SKILL.md), its [C++ 3D Styles playbook](agents/aurora/references/CPP_3D_STYLES_PLAYBOOK.md), [director guide](agents/aurora/references/DIRECTOR_GUIDE.md), [episode blueprints](agents/aurora/references/EPISODE_BLUEPRINTS.md), [animation and lip-sync playbook](agents/aurora/references/ANIMATION_AND_LIP_SYNC.md), and [review/QC playbook](agents/aurora/references/REVIEW_AND_QC.md).


## Production direction and continuity

Movie Studio's directing workflow uses bounded specialist departments coordinated by AURORA, with Studio Core as the sole source of truth. It adds versioned shot production records, stable asset identity/variant/version rules, independent evidence-based review, dependency-impact analysis and resumable production checkpoints. These are independently designed workflow principles informed by [Diko AI Film Director](https://github.com/zhaidike123456ai-ux/diko-ai-film-director) (reviewed as a workflow reference, not a runtime dependency or imported codebase). Native C++ remains the primary 3D animation/rendering engine. No AI video-generation workflows are permitted.

- [Production Direction and Continuity specification](docs/architecture/PRODUCTION_DIRECTION_AND_CONTINUITY.md)
- [AURORA Production Direction and Continuity playbook](agents/aurora/references/PRODUCTION_DIRECTION_AND_CONTINUITY.md)
