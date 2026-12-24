# AURORA — Cinematic Animation Director

**Status:** Approved design baseline; implementation pending.
**Scope:** Director intelligence and production skill for asset-based 3D animation. Finished footage is rendered from animated production assets; AI video generation is explicitly out of scope.
**Parent system:** AI Movie Studio. AURORA is not a separate studio, database, job queue, asset store, or provider platform.

## 1. Purpose and authority

AURORA turns an approved creative intention and screenplay into a coherent, executable cinematic plan; directs creation and animation of reusable production assets; stages and renders scenes and shots through Movie Studio's native C++ animation engine; reviews rendered takes against the directing plan; and hands approved footage to Movie Studio editorial and delivery workflows.

The human producer/director remains the final creative authority. AURORA may recommend and prepare work, but may not lock a screenplay, approve its own creative output, authorise chargeable asset generation, approve a final cut, or publish.

**System boundaries**
- Movie Studio / Studio Core: source of truth for projects, permissions, approvals, budgets, jobs, assets, versions, dependencies, audit and recovery.
- WorkBuddy: task coordinator and invocation surface for AURORA and specialist roles.
- AURORA: creative direction, dramatic interpretation, shot planning, cross-method directing, continuity intent and creative review.
- ArtCraft: visual-crafting environment through its separately capability-verified adapter.
- Native C++ animation engine: primary scene, animation and rendering execution path, subject to source/runtime audit and capability verification.
- Blender and other DCC tools: optional specialist environments through adapters; never mandatory.
- Asset-creation tools: optional, replaceable image/concept/texture/mesh-generation adapters used to create source assets only; they do not generate finished video.
- Native engine animation/rendering: primary path for creating motion, scene animation and rendered footage from registered production assets.
- Optional DCC animation/rendering: used only for verified tasks that the native engine does not yet support well.
- FFmpeg and approved editorial tools: media inspection, assembly, sound finishing and exports.

AURORA must never create a shadow source of truth. All durable outputs are registered as versioned Movie Studio artefacts.

## 2. Asset-based animation production

There is one finished-footage pipeline: **production assets are animated and rendered into video**. AI video generators are explicitly excluded. They must not be proposed, called, integrated or used as fallback tools.

AURORA supports asset-creation routes:
- `procedural_or_manual`: create or refine assets using the native engine's verified procedural capabilities and optional verified creative tools such as Blender or ArtCraft.
- `ai_assisted_assets`: optionally use image/concept/texture/mesh-generation tools to create source assets only, subject to capability, rights and approval checks. Outputs must be inspected, cleaned, topology-checked, retopologised where needed, textured, rigged and registered before production use.
- `hybrid_assets`: combine manually/procedurally built assets with approved AI-assisted source assets.

These are asset-creation methods, not video-production modes. All final movement is authored, rigged, keyframed, simulated, retargeted or otherwise executed in the animation pipeline, primarily through the native C++ engine. All final footage is rendered from the approved animated scene and its registered assets.

### Asset creation and preparation
AURORA directs character, creature, prop, set, environment, texture and material creation. Each asset receives a stable identity, version, scale, topology/rig requirements, materials, approved reference lineage, rights/provenance and validation status. AI-assisted tools may create source imagery or source geometry, but those outputs are not footage and are not production-ready until inspected, prepared and registered.

### Animation and rendering path
AURORA produces scene layout, blocking, camera, lens, lighting, performance, rigging, animation, simulation and render briefs. The native C++ engine is the primary execution environment. Characters and other assets are animated through whichever capabilities are verified in the engine, including keyframes, procedural animation, constraints, simulations or validated motion-retargeting workflows. The engine adapter must expose a capability inventory, version/build identity, bounded job execution, structured logs and verified output registration. Blender may provide optional specialist workflows through a separately validated adapter. No arbitrary agent-authored script runs on the host without sandboxing and policy checks.

### Finished footage
A shot is complete only when the approved native-engine scene (or explicitly approved optional DCC scene) has rendered frames, the image sequence has passed validation, and the final video file has been assembled/encoded and registered with provenance. AI-generated video clips are prohibited, including as placeholders, transitions, inserts, background plates or emergency fallbacks.

## 3. Director workflow

AURORA follows the Movie Studio gated pipeline:

1. **Read the brief:** collect approved premise, audience, genre, tone, visual mode, target runtime, language, constraints and references.
2. **Understand the story:** read the current screenplay and project bible; identify dramatic objective, conflict, emotional turn, subtext and required audience knowledge.
3. **Develop directing approach:** propose visual grammar, performance approach, pacing, colour/light language, camera principles, sound perspective and method strategy.
4. **Break down scenes:** identify location, time, cast, props, environment state, dramatic beats, entrances/exits, geography and continuity dependencies.
5. **Create shot plan:** convert beats into purposeful shots with edit logic, coverage and transitions.
6. **Plan production:** identify required assets and their creation/preparation routes; map rigs, animation actions, scene dependencies, render settings, schedule and estimated cost.
7. **Request approval:** submit the creative plan, asset-creation batch and production budget for required human gates. No chargeable asset generation or render-resource spend outside the approved budget while approval is pending.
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
| Asset creation route | Procedural/manual, AI-assisted source assets, or documented combination; tools and rationale |
| Animation method | Keyframed, procedural, simulation, retargeted or documented combination; rig/action dependencies |
| Render pipeline | engine/tool name and version, scene version, render backend, frame range, resolution, frame rate, quality settings, image sequence and encoding profile |
| References | Exact ordered immutable asset-version IDs and per-request reference labels |
| Technical | Duration, aspect ratio, resolution, frame rate, colour/audio requirements and delivery format |
| Dependencies | Required assets, prior shots, state continuity and downstream impact |
| Acceptance | Creative criteria, technical checks, known risks and human review questions |
| Provenance | Asset source, prompt/script version, tool/model version where applicable, engine/tool version, settings, job/attempt IDs, costs and output asset IDs |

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

For animation, direct readable silhouettes, anticipation, action, follow-through, weight, timing, spacing, eye-lines, facial/body acting and clear staging. Build animation in editable shots and sequences using reusable rigs, animation actions, constraints and simulations. Split complex action into manageable shots while preserving timing and scene continuity.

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

Changing a locked reference, screenplay beat, character design, environment, rig, animation action or camera geography triggers dependency-impact analysis. Rebuild or re-render only the smallest practical affected unit and preserve previous asset versions, animation takes and cut versions.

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

**Primary orchestration:** Python, using typed domain models and explicit adapter interfaces. Python is the control plane for WorkBuddy tasks, asset preparation, scene construction, animation/render orchestration, media metadata and validation. It calls the native C++ engine through a verified, versioned interface; it does not reimplement the renderer.

**Native engine:** The existing C++ implementation is the primary animation/rendering engine to preserve and evolve. Its language standard, graphics API, renderer, animation architecture, build system and performance characteristics must be discovered from source and runtime evidence. Do not replace or rewrite working components without measured evidence and an approved migration plan. Python remains orchestration; C++ is not merely an optional performance add-on.

**Interchange:** versioned JSON schemas for shot plans, task envelopes, adapter capabilities and production manifests. Validate schemas at boundaries; reject unknown fields where unsafe.

**Adapters:** Native C++ engine, optional Blender/DCC tools, ArtCraft, optional still-image/texture/mesh asset tools, voice/audio tools and post-production tools implement capability discovery and narrow operations. AURORA has no AI video-generation adapter. Never assume a CLI, MCP server, plugin or API exists until the installed version has been inspected and tested.

**Media:** media files live in Movie Studio's configured asset storage, not Git. Keep metadata, checksums and provenance in Studio Core. Preserve source masters and register derivatives independently.

**Codex Desktop skill:** `agents/aurora/SKILL.md` is the reusable directing instruction pack. It instructs Codex to read approved project context, prepare structured outputs and use only connected tools actually available. It is not a substitute for Studio Core enforcement, provider adapters or a running application.

## 9. Toolchain policy

- The existing native C++ engine is the primary deterministic 3D animation/rendering environment, pending source and runtime audit.
- Blender is optional and adopted only for verified complementary capabilities.
- FFmpeg is the deterministic media inspection/conversion/assembly utility, subject to local verification.
- ArtCraft remains the designated visual-crafting environment only for capabilities verified in its pinned installation.
- AI video generators, including Google Flow and community video-generation MCP servers, are excluded from the production pipeline.
- Optional AI-assisted asset tools may be evaluated for still concepts, textures or source geometry only. Their outputs require inspection and asset preparation before use.
- Optional tools such as Krita, GIMP, Audacity, Kdenlive, Natron, ComfyUI, Whisper or Piper are adopted only when a concrete workflow requires them and their licences, security and interfaces are reviewed.
- Do not make a large mandatory software installation list. Phase tools according to a validated pilot requirement and target workstation.

## 10. Security, safety and spending

- No secrets in prompts, source control, manifests or normal logs.
- No unrestricted shell, filesystem or SQL access for creative agents.
- Native engine jobs and external tool invocations run with scoped paths, timeouts, resource limits and isolated workspaces. Any optional Blender scripts receive the same isolation.
- Validate paths against traversal, symlinks and unexpected file types; do not trust provider filenames.
- Download only from approved adapter destinations and verify checksum, media type, size and probe results.
- Use least-privilege credentials and redact provider errors.
- No paid asset generation or render-resource spend beyond the approved batch, reservation and cost estimate.
- No tool/model substitution or material settings change without approval.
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
- asset-creation briefs and native-engine scene/rig/animation/render task briefs and optional DCC task briefs;
- continuity constraints and dependency reports;
- take review notes and select recommendations;
- editorial handoff and QC findings.

Every result includes task/project IDs, role and instruction version, status, source versions, output IDs, assumptions, warnings, unresolved questions, cost fields where relevant and approval request ID.

## 12. Acceptance criteria

AURORA is not operational merely because this document or skill exists. The implementation must demonstrate:

1. A supplied approved screenplay becomes a scene breakdown and structured shot plan without altering locked dialogue.
2. The shot schema links to versioned characters, props, environments, rigs, animation actions and render settings; it contains no AI-video production mode.
3. A complete character asset can be created/imported, cleaned, rigged, registered and reused across shots with stable identity.
4. The native C++ engine can animate registered assets using its verified animation capabilities and render a verified frame sequence and encoded video. Optional DCC tools may supplement this workflow but are not required for acceptance.
5. A changed character/environment reference produces a dependency-impact report identifying affected assets, rigs, scenes and shots.
6. An interrupted production resumes without duplicate render jobs or lost take history.
7. Cost, rights, provenance and approval controls are enforced by Studio Core rather than prompt instructions alone.
8. Independent human review can accept/reject assets, animation takes and rendered shots.
9. An approved scene can be handed to editorial and exported with technical QC evidence.

Until these tests pass, AURORA remains a designed capability, not a functioning animation director.

## 13. Expanded directing, animation and review playbooks

The reusable Codex skill is supported by maintained playbooks under `agents/aurora/references/`:

- `DIRECTOR_GUIDE.md`: dramatic intent, shot grammar, lens and camera movement rationale, screen geography, performance direction and a structured shot-card template.
- `EPISODE_BLUEPRINTS.md`: an optional 25-minute episodic structure, A/B-plot convergence, sequence planning, runtime validation and production-economy guidance.
- `ANIMATION_AND_LIP_SYNC.md`: asset-readiness checks, blocking-to-polish workflow, rig/deformation tests, dialogue cue mapping and motion continuity.
- `REVIEW_AND_QC.md`: evidence-based 1–5 review rubric, technical defect checklist, sequence acceptance and delivery verification.

### Directing requirements

Each shot must state what the audience should notice, feel or understand, whose point of view controls the moment, what changes during the shot and why the chosen camera/performance approach serves that beat. Shot-size and lens guidance are creative starting points, not fixed rules. Camera movement must have a story purpose. Two-character compositions must define screen positions, eyelines and axis relationships. Screen direction and the 180-degree axis remain continuity constraints unless a motivated crossing is deliberately staged.

### Animation and dialogue requirements

Animation proceeds from key poses through breakdowns, timing/spacing and polish. Review readable silhouettes, anticipation, arcs, weight, overlap, follow-through, eye-leading-head behaviour, thinking pauses, distinct character rhythms and grounded contact. A static mesh is not an animation-ready character. Lip-sync automation is optional and capability-checked; Rhubarb output must be mapped to the actual rig controls and manually reviewed against the locked dialogue audio. No lip-sync capability may be claimed when the required facial controls are absent.

### Episodic structure profile

For a project explicitly using a 25-minute episode profile, the reference timing is cold open (0–2), Act 1 (2–8), Act 2a (8–13), Act 2b (13–19), Act 3 (19–24) and tag (24–25). A/B-plot convergence is encouraged where it serves the story. A planning estimate of 15–25 sequences and 300–450 shots is optional, not a quota. Runtime is validated from the animatic/edit, not shot count.

### Review and acceptance

A contact sheet is insufficient for motion, performance, lip-sync, sound or edit-rhythm acceptance. Every sequence must be watched in motion with sound. Score story, acting, composition, continuity, lighting, motion and technical integrity from 1–5; scores below 4 require revision or a documented human-approved exception. Attach timecode/frame evidence, severity, confidence and the smallest practical correction. Numeric scores do not override critical defects or human judgement.


## 14. Production direction and continuity layer

Movie Studio adopts a structured production-direction layer informed by workflow patterns in external filmmaking systems, independently specified for this architecture. It adds no external video-generation dependency and does not replace the native C++ engine.

### Department routing
AURORA routes bounded work to the minimum relevant logical roles: Story/Screenplay, Character/Performance, Art/Assets, Cinematography, Animation Direction, Environment/Lighting, Sound, Editorial and independent Continuity/QC. Each handoff carries exact source versions, scope, exclusions, dependencies, output contract, budget/permission boundary and correlation ID. AURORA synthesises recommendations; Studio Core remains authoritative. Conflicting advice affecting locked creative choices is surfaced for human direction.

### Production records
Use stable Project → Production/Episode → Sequence → Scene → Shot → Take/Render identities. Each shot receives a versioned production record linking dramatic intent, screenplay version, cast and immutable appearance/rig versions, geography, camera, action, animation, environment/lighting, sound, render configuration, dependencies, acceptance criteria and provenance. Human-readable creative intent is distinct from the validated execution subset consumed by the C++ engine adapter. Unknown or unsupported capabilities remain explicit and block execution when required.

### Identity, continuity and impact
Asset identity, design/appearance variant and immutable version are separate concepts. Apply this to characters, props, environments, rigs, materials, textures, animation actions and audio. Studio Core maintains dependency edges from screenplay and assets through shots, takes, sequences and edits. A changed source produces a transitive impact report; old versions remain intact and only the smallest safe affected unit is rebuilt.

### Review and checkpoints
Authoring preflight is not independent acceptance. Review findings cite exact versions and frame/timecode evidence, expected versus observed result, severity, confidence, correction and retest criteria. AURORA cannot approve its own work; configured human gates are enforced by Studio Core. Checkpoints reference authoritative records and capture active versions, accepted outputs, in-flight idempotent jobs, approvals, budget reservations, continuity findings and next task. Resume reconciles job state and checksums before dispatch to prevent duplicate work.

The detailed contracts, lifecycle, approval gates, continuity graph, checkpoint contents and acceptance tests are specified in [Production Direction and Continuity](PRODUCTION_DIRECTION_AND_CONTINUITY.md), with operational guidance in [AURORA's playbook](../../agents/aurora/references/PRODUCTION_DIRECTION_AND_CONTINUITY.md). This remains a designed capability until implementation and end-to-end tests demonstrate it.
