# System Architecture

**Status:** Approved target architecture; implementation pending.

## 1. Product boundary

AI Movie Studio is a standalone production system. It is not part of Findlyts or FOMO Admin Studio.

The studio manages creative intent, production planning, generation jobs, media assets, approvals, budgets, continuity, editing handoffs, and release packages. It does not assume ownership of external generation providers or publishing platforms.

## 2. Approved topology

```text
Human Producer / Director
          |
          v
WorkBuddy — central controller and agent coordinator
          |
          v
Studio Core — project state, workflow, approvals, budgets, audit
          |
          +---- Studio Core MCP
          +---- ArtCraft Adapter MCP
          +---- Image Provider MCP adapters
          +---- Voice / Audio MCP adapters
          +---- Native C++ Animation Engine Adapter (primary)
          +---- Optional Blender / DCC Adapter
          +---- Post-production Adapter
          |
          v
PostgreSQL metadata + asset registry
          |
          v
Local working media / optional cloud object storage / backups
```

WorkBuddy is the orchestration authority. The existing native C++ animation engine is the primary execution target, subject to source and runtime audit. ArtCraft and other DCC/asset tools are optional capability-checked tools, not sources of project state. The database and versioned project manifests remain authoritative.

## 3. Main components

### WorkBuddy
Coordinates agents, interprets approved tasks, invokes MCP tools, requests human decisions, and reports outcomes. It must not bypass budget, approval, or audit controls.

### Studio Core
Owns project and production state. It validates transitions, tracks dependencies, assigns stable IDs, enforces permissions, records events, and coordinates jobs.

### ArtCraft Adapter
Inspects the installed ArtCraft version and exposes only capabilities verified to work. Prefer documented APIs, command interfaces, or stable file formats. Use computer interaction only for capabilities that lack supported programmatic interfaces. Never represent a planned or unavailable ArtCraft MCP feature as implemented.

### Provider adapters
Wrap approved source-asset, voice, and audio services behind stable studio contracts. AI video-generation providers are excluded; rendered footage is produced by the native animation engine. Each adapter declares capabilities, constraints, cost-estimation support, asynchronous job behaviour, and licence metadata requirements.

### Native C++ Animation Engine Adapter
Wraps the existing C++ workflow reported to have produced a short 3D animation through WorkBuddy. The adapter must be based on the actual source and executable workflow, not assumptions. It exposes only verified operations and records engine build identity, inputs, settings, logs, resource use and output checksums.

### Optional Blender / DCC Adapter
Supports complementary modelling, rigging, animation, simulation, interchange or rendering workflows only where a pinned installation is verified and the task benefits from it. It is not a mandatory dependency.

### Post-production
Uses deterministic tools such as FFmpeg for media inspection, conversion, assembly, audio processing, and rendering. Complex creative editing remains reviewable by a human editor.

## 4. Production data flow

1. A human creates a project and chooses a production profile.
2. The Writer and Director agents develop a screenplay and breakdown.
3. The human approves the locked screenplay.
4. Art and character departments create references and bibles.
5. The human approves principal character and visual references.
6. The Director creates scenes, shots, dependencies, and estimates.
7. The budget manager validates the proposed generation batch.
8. Provider adapters generate candidate takes asynchronously.
9. Results are verified, registered, and reviewed.
10. Approved takes are assembled into scenes and timelines.
11. Post-production generates review exports.
12. Quality control validates the master candidate.
13. The human approves the final cut and manually publishes it.

## 5. State and reliability

- Database records are authoritative for status and relationships.
- Files are authoritative only after existence, size, format, and checksum verification.
- Generation requests are idempotent where provider semantics allow it.
- Jobs have explicit queued, running, succeeded, failed, cancelled, and timed-out states.
- A successful provider response without a verified media asset is not a completed shot.
- Retries create new attempts; they do not overwrite previous takes.
- Workflow transitions are validated by Studio Core.
- Every important action is auditable.

## 6. Deployment model

Use a hybrid deployment:
- Local: WorkBuddy integration, project workspace, lightweight services, review, and asset management.
- Cloud: demanding image/video generation and optional rendering.
- Storage: local working cache plus independently backed-up media storage.
- Database: PostgreSQL, local for initial development or managed hosting when remote access and reliability justify it.

The system must not require AI video generation. The native C++ engine's actual hardware requirements must be measured during Phase 0; remote rendering is optional and must not be assumed.

## 7. Non-goals for the foundation milestone

- Building a full custom nonlinear editor.
- Training foundation image or video models.
- Assuming ArtCraft has a complete supported MCP API.
- Automatically publishing to YouTube.
- Storing large generated media in Git.
- Launching every agent as a permanently running independent process.

## 8. Architecture decisions

| Decision | Choice |
|---|---|
| Controller | WorkBuddy |
| Visual environment | Optional, capability-verified asset/DCC tools |
| Integration | MCP |
| Production state | PostgreSQL |
| Media generation | Pluggable providers |
| 3D / animation | Existing C++ engine adapter (primary); optional Blender/DCC adapter |
| Media processing | FFmpeg and reviewable editing tools |
| Deployment | Hybrid |
| Release approval | Human, manual |
