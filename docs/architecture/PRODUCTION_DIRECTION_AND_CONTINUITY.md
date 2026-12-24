# Production Direction and Continuity Layer

Status: Approved architectural direction; implementation and runtime acceptance remain pending.

## 1. Purpose
Add a production-management and creative-direction layer inspired by useful workflow principles observed in Diko AI Film Director. This is an independent Movie Studio design, not a wholesale import of Diko code, prompts, assets or platform-specific workflows.

The layer makes AURORA's creative decisions executable, traceable and resumable while preserving the existing native C++ engine as the primary 3D animation and rendering system.

## 2. Authority and boundaries
- The human producer/director retains final creative authority, including story lock, creative approvals, exceptions and final cut.
- Studio Core is the sole authoritative store for project state, entity identity, versions, dependencies, approvals, budgets, jobs, permissions and audit history.
- AURORA is the directing intelligence. It routes bounded work, synthesises specialist recommendations and prepares decisions; it does not become a second database or self-approve.
- WorkBuddy is the execution coordinator. It dispatches approved tasks through explicit tool contracts and returns evidence.
- Specialist departments are logical, bounded roles, not mandatory always-on agents or independent sources of truth.
- Python is preferred orchestration. The native C++ engine remains the primary scene, animation and final-render execution environment. Blender and other DCC tools remain optional.
- AI video generation is prohibited, including Kling, Seedance, Wan, video-to-video, synthetic motion clips, placeholders, transitions and fallback footage. External video-prompt workflows are not part of this architecture.

## 3. Specialist routing model
AURORA may route a task to one or more bounded departments:

| Department | Owns | Must hand off |
|---|---|---|
| Story / Screenplay | premise, character arcs, story structure, scene objectives, dialogue and locked screenplay revisions | approved screenplay version, scene IDs, locked dialogue and change impact |
| Character / Performance | playable action, emotional beats, expression, body language, voice/performance continuity | character-state and performance instructions by scene/shot |
| Art Direction / Assets | character/prop/environment design, materials, approved visual references and asset readiness | stable asset IDs, immutable versions, provenance, technical readiness |
| Cinematography | framing, camera, lens intent, movement, composition, focus and screen geography | camera plan and shot-specific camera constraints |
| Animation Direction | blocking, poses, timing, spacing, contact, rig needs, motion and polish | engine-executable animation brief, rig/action dependencies and validation |
| Environment / Lighting | set geography, atmosphere, lighting motivation, palette and environmental state | environment/lighting versions and continuity constraints |
| Sound Direction | dialogue, voice, ambience, effects, music intent, sync and perspective | cue IDs, source/time ranges, sync and mix requirements |
| Editorial | shot order, coverage sufficiency, cut points, handles, pacing and transitions | edit decision/version, timing and sequence handoff |
| Continuity / QC | independent cross-stage checks, evidence and discrepancy reports | findings, severity, confidence, evidence and smallest practical fix |

### Routing rules
1. Resolve project, task, requested deliverable and authority boundary before dispatch.
2. Read the current approved source versions and relevant continuity state.
3. Dispatch only departments needed for the requested scope. Do not invoke all roles by default.
4. Each specialist receives a bounded brief, source version IDs, allowed scope, output contract and constraints.
5. Conflicting specialist recommendations are surfaced to AURORA and, when they affect locked creative decisions, to the human director. Do not silently merge contradictions.
6. AURORA synthesises a single recommended direction and records alternatives/reasons when the trade-off is material.
7. Specialists may review their own work for completeness, but cannot grant the independent approval gate for that work.
8. Human approvals, permissions, budget checks and lifecycle transitions are enforced by Studio Core, not by prompt instructions.

## 4. Production hierarchy and identity
Use persistent IDs and explicit parent relationships:

Project → Production / Episode → Sequence → Scene → Shot → Take / Render.

An episode may be absent for a feature or standalone short. A sequence and scene may contain multiple shots. A shot may have multiple takes and render attempts. Never use display names as primary keys.

Each entity has an immutable stable ID, project and parent IDs, current version pointer, lifecycle status, created/updated metadata, source/derivation references, dependency links and audit history.

### Version and asset identity
Separate identity, design/appearance and version:
- Asset identity: C001 (the character, independent of costume).
- Appearance/design variant: C001-A (standard costume) or C001-B (alternate costume).
- Immutable version: C001-A-V003.

The identifier example is illustrative; Studio Core generates IDs and validates uniqueness. Apply the same separation to props, environments, rigs, materials, textures, animation actions, audio sources and editorial sequences.

A version is immutable after registration. Changes create a new version with parent version, change summary/reason, authoring tool and exact version, source commit/path or source asset IDs, prompt/script/config hashes where applicable, licence/rights/consent/provenance, validation evidence, approval state, checksum and storage location.

Never overwrite a registered asset or relabel an unapproved version as approved. A version's approval is scoped to stated uses and does not automatically approve downstream derivatives.

## 5. Shot production record
Every planned shot has a stable Shot ID and immutable shot-plan versions. The structured record is the contract between creative direction, Studio Core, WorkBuddy and the native engine adapter.

Required fields:

| Group | Required data |
|---|---|
| Identity | project, production/episode, sequence, scene, shot ID, shot-plan version and parent/source IDs |
| Intent | dramatic purpose, beat, audience information/emotion, point of view, priority and edit function |
| Screenplay | exact screenplay version, scene reference, locked dialogue lines, speaker IDs and approved deviations (normally none) |
| Cast/state | character identity, appearance version, rig version, costume/prop state, emotional state, gaze and performance objective |
| Geography | environment version, positions, screen direction, eyelines, axis, entrances/exits and spatial relationships |
| Camera | framing, angle, lens/focal intent, sensor assumptions if known, position, movement path, focus, composition and start/end camera state |
| Action | blocking, action beats, body mechanics, timing, contact, start/end pose/state and interaction constraints |
| Environment/light | location/time/weather, environment state, lighting motivation, palette, exposure intent and references |
| Animation | method, rig/action dependencies, clip timing, root-motion policy, constraints, simulation inputs and validation requirements |
| Audio | dialogue/cue IDs, exact source ranges, ambience, effects, music intent, sync points, perspective and transition |
| Render | verified engine/adapter ID and version, scene version, frame range, resolution, frame rate, colour/output profile and render settings |
| Dependencies | exact immutable asset versions, preceding/following shot state, required approvals and downstream consumers |
| Acceptance | creative criteria, technical checks, risks, review questions and human decision required |
| Provenance | author/role, instruction/schema version, task/job/attempt IDs, tools, source commits, settings, logs, cost and output checksums |

Unknowns must be explicit (unknown, pending, not applicable); do not invent camera, lens, frame-rate, engine capability or asset IDs. A shot cannot enter execution-ready state when required inputs, capability checks, permissions, approvals or dependencies are unresolved.

The native engine adapter consumes only the validated execution subset. Human-readable directing notes must not be mistaken for executable engine parameters. Unsupported fields fail validation or remain non-executable metadata; they must never be silently ignored when they affect the result.

## 6. Lifecycle and gates
Recommended lifecycle states are configurable but must be explicit:
- draft: editable proposal, not approved.
- in_review: a specific immutable version is under review.
- needs_revision: review identified unresolved required changes.
- approved: the exact version and scope were approved by an authorised human.
- ready: dependencies, permissions, budget and capability checks are satisfied.
- queued / running: execution job states, managed by Studio Core.
- rendered: output exists and has passed basic file/integrity verification; not yet creatively accepted.
- accepted: required technical and creative reviews passed and human acceptance is recorded.
- superseded: newer version exists; historical record remains readable.
- cancelled / failed: terminal or recoverable execution outcome with reason.

Minimum approval gates:
1. Creative brief and story premise.
2. Screenplay/story structure lock.
3. Character, environment and visual-design approvals.
4. Asset and rig readiness for production use.
5. Scene breakdown and shot-plan approval.
6. Animatic / timing / editorial lock.
7. Budget, render settings and test-shot approval.
8. Shot/take and sequence review.
9. Final sound, edit, technical QC and delivery approval.

Gate policy may vary by project profile, but cannot remove human final authority. A document's existence is not approval. Every decision records reviewer identity, role/authority, exact object/version/scope, decision, timestamp, rationale, evidence, exceptions and related revision. Any exception is explicit, human-authorised and bounded.

## 7. Independent review and evidence
Review is separate from authoring. The reviewer receives the exact version, acceptance criteria and evidence package. Review dimensions include story clarity and dramatic intent; performance and character continuity; composition and cinematography; geography and screen direction; animation timing, weight, contact and deformation; environment and lighting continuity; dialogue, lip-sync, sound and edit continuity; technical integrity and delivery requirements.

Every finding includes object/version/shot ID, dimension and severity, timecode/frame range or exact evidence reference, observed result versus expected result, confidence and uncertainty, required or recommended action, smallest practical correction, and retest criteria and reviewer.

A contact sheet cannot prove motion, acting, timing, lip-sync, sound or edit rhythm. Watch the affected shot/sequence in motion with sound. The existing 1–5 AURORA rubric remains; scores below 4 require revision or an explicit human-approved exception. Critical technical or continuity defects cannot be averaged away by a high overall score.

The authoring specialist may perform a preflight, but an independent reviewer and authorised human must decide acceptance at configured gates. AURORA cannot approve its own work.

## 8. Continuity graph and change impact
Studio Core maintains versioned dependency edges between screenplay lines/beats → scenes → shots; characters/appearances/props/environments → scenes and shots; rigs/materials/textures/animation actions → assets and shots; camera/light/audio cues → shots; shots/takes → sequences/edits; outputs → source assets, engine build, settings and jobs.

Continuity constraints can be scoped at project, production, sequence, scene, shot or take level. Examples include identity, costume, prop possession, injury/dirt/wetness, character emotional/physical state, environment geography, screen direction, eyelines, axis, lighting, motion direction, pose handoff, dialogue, voice identity and sound perspective.

When a source version changes:
1. Record the new immutable version.
2. Traverse dependency edges to identify directly and transitively affected descendants.
3. Produce an impact report with affected entities, dependency path, risk, required reapproval and smallest practical rebuild.
4. Do not mutate existing downstream records or auto-approve replacements.
5. Rebuild only the smallest safe affected unit; preserve previous versions, takes and edit history.
6. Re-run the checks whose inputs changed and retain their evidence.

Automated vision/audio checks are advisory. Store method, model/tool version, confidence, evidence and uncertainty. Human review remains mandatory for principal identity, performance, story clarity and final continuity.

## 9. Checkpoints, resume and recovery
A production checkpoint is a durable snapshot/reference of project and production IDs; active screenplay, bible and creative-direction versions; current sequence/scene/shot and plan versions; approved asset/rig/action versions; completed and in-flight jobs with idempotency keys; latest accepted outputs and checksums; pending approvals, blockers and budget reservations; continuity constraints and unresolved findings; and next recommended task and dependencies.

Checkpoints reference immutable Studio Core records; they are not a competing state database. Create checkpoints at meaningful boundaries (approved screenplay/sequence, accepted asset batch, animatic lock, completed sequence, before large render batches, and before/after recovery). Resume must reconcile job state and checksums before dispatch; never duplicate a render because the previous response was lost. If state conflicts, pause and surface the conflict.

## 10. Execution and handoff contracts
Use versioned, schema-validated JSON contracts for specialist task envelopes, shot plans and engine execution subset, asset manifests and provenance, continuity constraints and impact reports, review findings and approval decisions, checkpoints and resume requests, and job submission/results.

Every task envelope includes task/project IDs, role, instruction/schema version, source entity/version IDs, allowed scope, explicit exclusions, expected output schema, budget/permission references, dependencies, deadline/resource limits and correlation/idempotency key.

WorkBuddy may execute only after Studio Core confirms state, permissions, approvals, budget, dependencies and capability. Adapter results include exact tool/engine version, inputs, settings, logs, outputs, checksums, resource usage and job/attempt IDs. Tool errors or missing outputs are not success. Retry policy must be bounded and idempotent.

## 11. Storage and implementation constraints
- Studio Core PostgreSQL remains authoritative; append-only audit events record state transitions.
- Media is stored outside Git with immutable object identity, checksum and backup policy.
- Portable manifests and logs support disaster recovery but never override the database without reconciliation.
- Use the existing domain model and schema where possible; do not create duplicate project, asset, approval or job tables without a migration design.
- Prefer additive schema evolution and tested migrations. Enforce critical state transitions and authorisation server-side.
- Keep orchestration in Python where appropriate; C++ remains the engine runtime.
- No new CI workflow, deployment or mandatory external service is implied by this specification.
- No third-party Diko source, prompt pack, image, model or teaching material is copied by this specification. Implement independently; verify rights before any later reuse.

## 12. Acceptance tests
The layer is not operational until tests demonstrate:
1. A locked screenplay produces stable scene/shot identities and a versioned shot record without changing locked dialogue.
2. A task is routed only to relevant specialist roles, with source versions and explicit scope.
3. Conflicting specialist recommendations are surfaced and not silently merged.
4. Asset identity, appearance variant and immutable version remain distinct across scenes.
5. A shot record validates against a versioned schema and rejects missing required fields or unsupported native-engine capabilities.
6. A changed character appearance or prop version produces a correct transitive dependency-impact report without altering prior outputs.
7. A reviewer can reject a shot with timecode/frame evidence and a bounded correction; the replacement is separately versioned and retested.
8. An author cannot self-approve; only an authorised human can accept a configured gate.
9. A checkpoint resumes after interruption without duplicate jobs or loss of take history.
10. Budget, permissions, approval and idempotency checks are enforced by Studio Core before engine execution.
11. The native C++ engine consumes a validated shot execution contract and produces verified frames/output with provenance.
12. A complete sequence is reviewed in motion with sound, and final delivery retains a traceable path to screenplay, shot plans, assets, engine build, jobs and approvals.

Passing documentation review alone does not satisfy these tests. Record implementation evidence and mark each capability operational only after its end-to-end acceptance test passes.
