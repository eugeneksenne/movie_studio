# Production Workflow

**Status:** Shared target workflow for live-action-style and animated productions; implementation pending.

## 1. Production profiles

The studio supports short films, episodic series, and feature films. Each project selects a visual mode: live-action-style, animation, or hybrid. Profiles configure scope and delivery; they do not create separate production engines.

## 2. Gated lifecycle

The detailed lifecycle and hard-stop rules are defined in [Master Production Pipeline](MASTER_PRODUCTION_PIPELINE.md). The lifecycle has nine gates:

A. Environment and capability check.
B. Development brief.
C. Screenplay.
D. Asset breakdown and visual development.
E. Pre-production.
F. Generation batch approval.
G. Production.
H. Editorial assembly and quality assurance.
I. Final approval and delivery.

A gate remains closed until the required human approval is recorded. No chargeable generation or downstream work may begin while its approval is pending.

## 3. Production hierarchy

`Project -> Season (optional) -> Episode (optional) -> Act (optional) -> Scene -> Shot -> Take -> Asset`

A scene is a dramatic unit; a shot is an independently framed production/editing unit. A scene may contain multiple shots. A short film may omit episode and act groupings where they add no value.

## 4. Shot record

Each shot should include:
- Stable shot ID and parent scene ID.
- Screenplay version and beat reference.
- Dramatic purpose and action.
- Characters, locations, props, and exact locked asset-version IDs.
- Shot size, angle, lens intent, camera movement, composition, and screen direction.
- Lighting, time of day, visual style, and current continuity states.
- Performance, motion, and animation direction.
- Dialogue text, language, delivery, and timing.
- Sound and music requirements.
- Target duration, aspect ratio, resolution, and frame rate.
- Provider capability constraints, prompt version, and reference mapping.
- Estimated cost, approval ID, job IDs, and take status.

## 5. Takes and revisions

- Never overwrite a take or approved asset version.
- A shot may have multiple candidate takes.
- Exactly one take may be active for a given cut version.
- Replacing an active take preserves selection history.
- Regeneration records its reason, source prompt/version, approval, and job attempt.
- Changes to locked screenplay or visual assets trigger dependency-impact review.
- Regenerate the smallest practical unit, normally an individual shot.

## 6. Production scale

**Short films:** compact cast, locations, shot lists, and review cycles.

**Episodic series:** series bible, season arcs, episode continuity, recurring character versions, and reusable locations.

**Feature films:** acts, large scene/shot counts, screenplay revisions, production units, reshoots, alternate cuts, and locked final edit.

## 7. Readiness

A project is not production-ready merely because a screenplay exists. It requires an approved screenplay, approved principal visual references, scene and shot plan, dependency mapping, budget envelope, provider capability check, storage plan, and recovery plan.

## 8. Workspace and job tracking

Follow [Project Workspace](PROJECT_WORKSPACE.md) for folders, manifests, task logs, naming, storage, and reconciliation. Follow [Generation Job Lifecycle](GENERATION_JOB_LIFECYCLE.md) for capability discovery, batch approval, asynchronous job handling, retries, verification, and cost accounting. Follow [Continuity System](CONTINUITY_SYSTEM.md) for immutable asset versions and shot reference mapping.
