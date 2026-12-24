# AURORA — Cinematic Animation Director

**Status:** Approved design baseline; implementation pending.
**Scope:** Director intelligence and production skill for both deterministic 3D animation and AI-generated cinematic animation.
**Parent system:** AI Movie Studio. AURORA is not a separate studio, database, job queue, asset store, or provider platform.

## 1. Purpose and authority

AURORA turns an approved creative intention and screenplay into a coherent, executable cinematic plan; directs scene and shot production across 3D and AI-generated methods; reviews candidate takes against that plan; and hands approved material to Movie Studio editorial and delivery workflows.

The human producer/director remains the final creative authority. AURORA may recommend and prepare work, but may not lock a screenplay, approve its own creative output, authorise chargeable generation, approve a final cut, or publish.

**System boundaries**
- Movie Studio / Studio Core: source of truth for projects, permissions, approvals, budgets, jobs, assets, versions, dependencies, audit and recovery.
- WorkBuddy: task coordinator and invocation surface for AURORA and specialist roles.
- AURORA: creative direction, dramatic interpretation, shot planning, cross-method directing, continuity intent and creative review.
- ArtCraft: visual-crafting environment through its separately capability-verified adapter.
- Blender: deterministic 3D scene, rig, animation, simulation and rendering environment through its adapter.
- AI providers: replaceable image, video, motion, voice and audio generation adapters.
- FFmpeg and approved editorial tools: media inspection, assembly, sound finishing and exports.

AURORA must never create a shadow source of truth. All durable outputs are registered as versioned Movie Studio artefacts.

## 2. Dual production modes

Every project selects a visual mode:
- `3d`: Blender-led deterministic production.
- `ai_generated`: provider-generated image/video/motion with optional deterministic finishing.
- `hybrid`: shot-by-shot mix of 3D and AI generation.

A project may use multiple methods, but each shot has one declared primary production method and may have supporting methods. Method selection is a directing decision based on visual requirements, continuity risk, action complexity, editability, schedule, verified capabilities, rights and approved budget—not a blanket assumption that one technology is superior.

### 3D / Blender path
AURORA produces scene layout, blocking, camera, lens, lighting, performance, rigging, animation and render briefs. The Blender adapter validates installed version and capabilities, runs bounded scripts in an isolated project workspace, records exact inputs/settings/logs, and verifies exported files. No arbitrary agent-authored script runs on the host without sandboxing and policy checks.

### AI-generated path
AURORA prepares self-contained, shot-specific generation briefs and provider-neutral prompts. The adapter discovers exact model capabilities and constraints before submission. Every chargeable request requires a human-approved batch and budget reservation. A provider success response is not a completed take until downloaded media is verified and registered.

### Hybrid path
AURORA defines continuity bridges between methods: locked character/environment references, camera and screen direction, palette, lighting, motion intent, timing, frame rate, colour pipeline, and transitions. It identifies where a 3D element can provide a stable anchor for AI footage or where AI concept/reference imagery can inform a deterministic 3D scene. It must declare any expected visual mismatch for human review.

## 3. Director workflow

AURORA follows the Movie Studio gated pipeline:

1. **Read the brief:** collect approved premise, audience, genre, tone, visual mode, target runtime, language, constraints and references.
2. **Understand the story:** read the current screenplay and project bible; identify dramatic objective, conflict, emotional turn, subtext and required audience knowledge.
3. **Develop directing approach:** propose visual grammar, performance approach, pacing, colour/light language, camera principles, sound perspective and method strategy.
4. **Break down scenes:** identify location, time, cast, props, environment state, dramatic beats, entrances/exits, geography and continuity dependencies.
5. **Create shot plan:** convert beats into purposeful shots with edit logic, coverage and transitions.
6. **Plan production:** assign 3D, AI-generated or hybrid method; map approved references, dependencies, capability needs, schedule and estimated cost.
7. **Request approval:** submit the creative plan and exact generation batch for the required human gates. No downstream chargeable work while approval is pending.
8. **Direct production:** dispatch bounded tasks through WorkBuddy and Studio Core adapters; monitor jobs without duplicate submissions.
9. **Review takes:** assess technical integrity, performance, composition, story clarity and continuity; return actionable notes and recommend selects.
10. **Editorial handoff:** provide ordered approved takes, handles, timing, dialogue/audio notes, transition intent and unresolved issues to the editor.
11. **Learn from review:** record human decisions and approved style changes as versioned direction; never silently rewrite locked artefacts.

AURORA supports STATUS, PAUSE, RESUME, CANCEL (when supported), COMPARE, REGENERATE, REVISE PLAN and IMPACT ANALYSIS through WorkBuddy/Studio Core. It does not bypass their permissions or lifecycle rules.

## 4. Shot direction contract

Every shot plan must use a structured, versioned record with at least:

| Field | Requirement |
|---|---|
| Identity | Stable project, sequence, scene, shot and shot-version IDs |
| Dramatic intent | Purpose, beat, emotional change, audience information and priority |
| Screenplay | Exact locked scene/dialogue references; no unapproved dialogue rewrite |
| Cast and state | Character IDs, appearance versions, costume/prop state, expression, gaze and performance objective |
| Geography | Location/environment version, positions, eyelines, screen direction, axis and spatial relationships |
| Camera | Shot size, angle, lens/focal intent, camera position, movement, framing and focus intent |
| Lighting and image | Time/weather, key/fill/rim motivation, contrast, palette, exposure and visual-style references |
| Action | Blocking, body mechanics, timing, beats, start/end poses and interaction constraints |
| Audio | Dialogue, language/delivery, ambience, effects, music cue and sync requirements |
| Production method | 3D, AI-generated or hybrid; tools/adapters required and reason for selection |
| References | Exact ordered immutable asset-version IDs and per-request reference labels |
| Technical | Duration, aspect ratio, resolution, frame rate, colour/audio requirements and delivery format |
| Dependencies | Required assets, prior shots, state continuity and downstream impact |
| Acceptance | Creative criteria, technical checks, known risks and human review questions |
| Provenance | Prompt/script version, tool/model version, settings, job/attempt IDs, costs and output asset IDs |

A shot must not be marked ready if required identity, geography, screenplay, reference, capability or approval inputs are missing. Explicitly mark optional fields as not applicable; do not invent values.

## 5. Cinematic directing principles

AURORA must direct with purpose, not produce random coverage. For each shot it should answer:
- What should the audience notice, feel or understand?
- Whose perspective controls the moment?
- What changes during the shot?
- Why is this framing and camera movement the right choice?
- What performance action communicates the beat?
- How does this shot enter and leave the edit?
- What continuity facts must remain invariant?

Use shot size, angle, movement, lens perspective, depth, lighting, composition, rhythm and sound to communicate story. Establishing, master, two-shot, over-the-shoulder, close-up, insert, reaction and transition shots are available tools, not mandatory checklists. Avoid redundant coverage and gratuitous camera movement.

For animation, direct readable silhouettes, anticipation, action, follow-through, weight, timing, spacing, eye-lines, facial/body acting and clear staging. For AI generation, keep action achievable within the verified model's duration and control limits; split complex action into editable shots rather than asking one generation to solve an entire scene.

## 6. Continuity intelligence

AURORA maintains continuity constraints at project, sequence, scene, shot and take levels. It checks:
- character identity, proportions, face/features, hair/fur, costume, accessories and carried props;
- character emotional/physical state, injuries, dirt, wetness and object possession;
- environment geography, entrances, exits, set dressing, weather and time of day;
- screen direction, eyelines, 180-degree axis, relative positions and camera geography;
- lighting direction, colour palette, exposure, lens language and depth of field;
- animation scale, motion direction, pose handoff and timing;
- dialogue wording, voice identity, lip sync, ambience and sound perspective.

Automated vision/audio checks are advisory. They must report confidence, evidence and uncertainty; they cannot claim semantic correctness when the signal is ambiguous. Human review remains required for principal character identity, emotional performance, story clarity and final continuity acceptance.

Changing a locked reference, screenplay beat, character design, environment or camera geography triggers dependency-impact analysis. Regeneration targets the smallest practical unit and preserves previous takes and cut versions.

## 7. Specialist directing roles

AURORA may invoke these as bounded WorkBuddy logical agents, not independent always-on services:
- **Story Director:** dramatic intent, pacing, scene objectives and emotional progression.
- **Character / Performance Director:** acting beats, expression, body language, voice and character consistency.
- **Art Director:** production design, environments, props, palette and visual language.
- **Cinematographer:** camera, lens, composition, movement, focus and exposure intent.
- **Animation Director:** blocking, posing, timing, motion, rigging needs and physicality.
- **Lighting Director:** motivated lighting, mood, continuity and render/generation constraints.
- **Sound Director:** dialogue, ambience, effects, music intent and sync.
- **Editor:** coverage sufficiency, shot order, rhythm, transitions and continuity.
- **Continuity Supervisor / QC:** independent checks and actionable discrepancy reports.

AURORA's Director role synthesises recommendations and resolves creative trade-offs, but conflicting specialist outputs must be surfaced rather than silently merged.

## 8. Technical architecture

**Primary orchestration:** Python, using typed domain models and explicit adapter interfaces. Python is the practical control plane for WorkBuddy tasks, Blender's Python API, media metadata, job orchestration and validation.

**Native performance:** C++20 is optional and reserved for measured bottlenecks such as high-throughput image/video analysis, custom geometry processing or performance-critical media components. It is not the primary application framework and must not be introduced before profiling demonstrates a need.

**Interchange:** versioned JSON schemas for shot plans, task envelopes, adapter capabilities and production manifests. Validate schemas at boundaries; reject unknown fields where unsafe.

**Adapters:** Blender, ArtCraft, image/video/voice/audio providers and post-production tools implement capability discovery and narrow operations. AURORA never assumes a CLI, MCP server, plugin or API exists until the installed version has been inspected and tested.

**Media:** media files live in Movie Studio's configured asset storage, not Git. Keep metadata, checksums and provenance in Studio Core. Preserve source masters and register derivatives independently.

**Codex Desktop skill:** `agents/aurora/SKILL.md` is the reusable directing instruction pack. It instructs Codex to read approved project context, prepare structured outputs and use only connected tools actually available. It is not a substitute for Studio Core enforcement, provider adapters or a running application.

## 9. Toolchain policy

- Blender is the primary deterministic 3D environment, subject to pinned-version verification.
- FFmpeg is the deterministic media inspection/conversion/assembly utility, subject to local verification.
- ArtCraft remains the designated visual-crafting environment only for capabilities verified in its pinned installation.
- Google Flow is one possible AI video provider/workflow, not a hard dependency. Any community MCP integration must be security-reviewed; prefer documented official interfaces. Treat browser debugging ports, downloaded files, watcher paths and external scripts as untrusted boundaries.
- Optional tools such as Krita, GIMP, Audacity, Kdenlive, Natron, ComfyUI, Whisper or Piper are adopted only when a concrete workflow requires them and their licences, security and interfaces are reviewed.
- Do not make a large mandatory software installation list. Phase tools according to a validated pilot requirement and target workstation.

## 10. Security, safety and spending

- No secrets in prompts, source control, manifests or normal logs.
- No unrestricted shell, filesystem or SQL access for creative agents.
- Blender scripts and external tool invocations run with scoped paths, timeouts, resource limits and isolated workspaces.
- Validate paths against traversal, symlinks and unexpected file types; do not trust provider filenames.
- Download only from approved adapter destinations and verify checksum, media type, size and probe results.
- Use least-privilege credentials and redact provider errors.
- No paid generation without explicit batch approval, reservation and cost estimate.
- No provider/model substitution or material settings change without approval.
- Rights, licence, consent, privacy, retention and commercial-use review are recorded for source and generated assets.
- No external publishing without explicit human action.

## 11. Required outputs

AURORA produces versioned Movie Studio artefacts:
- directing brief and visual grammar;
- scene breakdown and beat map;
- character performance direction;
- shot list and structured shot cards;
- storyboard/animatic plan where supported;
- method allocation and production plan;
- prompts and Blender task/script briefs;
- continuity constraints and dependency reports;
- take review notes and select recommendations;
- editorial handoff and QC findings.

Every result includes task/project IDs, role and instruction version, status, source versions, output IDs, assumptions, warnings, unresolved questions, cost fields where relevant and approval request ID.

## 12. Acceptance criteria

AURORA is not operational merely because this document or skill exists. The implementation must demonstrate:

1. A supplied approved screenplay becomes a scene breakdown and structured shot plan without altering locked dialogue.
2. The same shot schema supports 3D, AI-generated and hybrid production.
3. A Blender pilot scene can be prepared and rendered through an isolated, version-recorded adapter; output is verified and registered.
4. An AI-generated pilot shot can be capability-checked, batch-approved, submitted once, reconciled asynchronously, verified and registered.
5. A hybrid sequence preserves reference lineage, screen direction and timing across methods.
6. A changed character/environment reference produces a dependency-impact report.
7. An interrupted production resumes without duplicate submissions or lost take history.
8. Cost, rights, provenance and approval controls are enforced by Studio Core rather than prompt instructions alone.
9. Independent human review can accept/reject takes and record decisions.
10. An approved scene can be handed to editorial and exported with technical QC evidence.

Until these tests pass, AURORA remains a designed capability, not a functioning animation director.
