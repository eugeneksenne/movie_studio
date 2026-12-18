# Production Workflow

**Status:** Shared target workflow for live-action-style and animated productions.

## 1. Production profiles

The studio supports:
- Short film.
- Episodic series.
- Feature film.

Each project also selects a visual mode:
- Live-action-style.
- Animation.
- Hybrid, when a production intentionally combines techniques.

Profiles configure scope and delivery; they do not create separate production engines.

## 2. Lifecycle gates

### Gate A — Development
Deliverables: concept, genre, logline, synopsis, audience, tone, and creative brief.
Approval: human approves premise and direction.

### Gate B — Screenwriting
Deliverables: outline, acts or episode structure, scenes, dialogue, screenplay versions.
Approval: human locks the screenplay version.

### Gate C — Visual development
Deliverables: character bible, location bible, props, visual references, style guide, voice direction.
Approval: human approves principal characters and core visual language.

### Gate D — Pre-production
Deliverables: scene breakdown, shot list, storyboards, camera plan, animation plan, asset dependencies, schedule, cost estimate.
Approval: human approves production plan and budget envelope.

### Gate E — Production
Deliverables: generated stills, video takes, animation renders, dialogue, sound elements.
Control: every generation is a traceable job; every take is retained; selected takes are explicitly marked.

### Gate F — Post-production
Deliverables: scene assemblies, timeline, dialogue edit, sound design, music, colour treatment, captions, review export.
Approval: human reviews the cut and requests changes or approves final cut.

### Gate G — Quality assurance
Deliverables: continuity report, media integrity report, audio report, subtitle report, rights/provenance report, final master validation.
Release is blocked by unresolved critical issues.

### Gate H — Distribution
Deliverables: master, trailer, vertical cutdowns, thumbnail, title, description, captions, credits, rights records.
Publishing: manual by the human producer.

## 3. Scene and shot hierarchy

`Project -> Episode or Feature Act -> Scene -> Shot -> Take -> Asset`

A short film may omit episode and act groupings where they add no value. Stable IDs are required at every level.

## 4. Shot record

Each shot should include:
- Shot ID and scene ID.
- Script page/scene reference.
- Purpose and dramatic beat.
- Characters, locations, props.
- Shot size, angle, lens intent, camera movement.
- Composition, lighting, time of day, visual style.
- Performance and motion direction.
- Dialogue and audio requirements.
- Duration target and aspect ratio.
- Reference asset IDs.
- Provider capability constraints.
- Budget estimate and approval state.

## 5. Takes and revisions

- Never overwrite a take.
- A shot may have multiple candidate takes.
- Exactly one take may be designated active for a given cut version.
- Replacing the active take preserves the previous selection in history.
- Regeneration must reference the reason and source prompt/version.
- A change to a locked screenplay or approved character bible triggers an impact review.

## 6. Scale-specific behaviour

### Short films
Optimise for a small cast, limited locations, compact shot lists, and rapid review.

### Episodic series
Maintain a series bible, episode continuity, recurring character versions, location references, and season-level story arcs.

### Feature films
Support acts, large scene counts, screenplay revisions, shooting units, reshoots, alternate cuts, and a locked final edit.

## 7. Production readiness

A project is not production-ready merely because a screenplay exists. It needs approved visual references, a shot plan, asset dependencies, a budget envelope, and a recovery plan for provider failures.
