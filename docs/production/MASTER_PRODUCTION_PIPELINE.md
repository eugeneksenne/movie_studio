# Master Production Pipeline

**Status:** Approved target workflow; implementation pending.
**Scope:** Short films, episodic series, feature films; live-action-style, animation, and hybrid productions.

## 1. Operating principles

1. The human producer/director retains creative authority and final-cut approval.
2. WorkBuddy coordinates specialist roles and tools; Studio Core owns validated project state.
3. Every irreversible creative decision and every chargeable generation action is gated by explicit human approval.
4. A gate is a hard stop. WorkBuddy must not begin downstream work while approval is pending.
5. Provider/model capabilities must be discovered and verified. Never invent model IDs, limits, reference syntax, costs, or supported operations.
6. Generation is asynchronous where the provider is asynchronous. Record the provider job ID immediately, poll existing jobs, and never duplicate a pending/running request.
7. Every prompt is versioned and saved before submission. Every output is retrieved, verified, and registered before it is treated as complete.
8. Keep all takes. Never overwrite approved assets or prior takes.
9. Continuity references are explicit, versioned, and attached to each relevant shot.
10. Production can be paused and resumed from persisted state without resubmitting completed or active work.
11. Secrets, private credentials, licensed model files, and generated media are not committed to Git.
12. Distribution is manual and requires explicit human approval.

## 2. Production profiles

A project selects:
- Format: short film, episodic series, or feature film.
- Visual mode: live-action-style, animation, or hybrid.
- Delivery profile: target runtime, frame rate, resolution, aspect ratio, audio layout, captions, and delivery codecs.

Profiles configure scope and deliverables. They do not create separate production engines.

## 3. Gated lifecycle

### Gate 0 — Environment and capability check
Inspect configured providers and local tools. Verify authentication, exact model IDs, supported media types, output constraints, reference-image limits and syntax, audio support, maximum clip duration, pricing/cost estimation, and compose capabilities. Record capability snapshots with retrieval time and provider version. If a requested model or capability is unavailable, present verified alternatives and wait for the human's choice.

### Gate 1 — Development brief
Capture the idea or supplied script, audience, genre, tone, visual mode, target format, runtime, language, content boundaries, and creative references. For ambiguous input, ask one concise clarification. Human approves the creative brief.

### Gate 2 — Screenplay
For an idea, develop logline, synopsis, outline, screenplay, and timed beat sheet. For a supplied script, preserve its story and dialogue; formatting changes must not silently rewrite intent. Check runtime feasibility and disclose any required trimming or extension. Human locks a screenplay version.

### Gate 3 — Asset breakdown and visual development
Extract principal characters, locations, props, costumes, creatures, vehicles, and recurring visual elements. Assign stable IDs and document scene appearances, state changes, and dependencies. Create design-sheet prompts and reference artwork. Human approves and locks the required asset versions before dependent shot generation.

### Gate 4 — Pre-production
Break the screenplay into scenes and then shots. Prepare storyboards or visual plans, camera and performance direction, animation requirements, dialogue/audio requirements, reference mappings, generation settings, dependencies, schedule, estimated cost, and recovery plan. Human approves the production plan and budget envelope.

### Gate 5 — Generation batch approval
Before any chargeable batch, show the exact assets/shots, count, provider, model ID/version, prompt versions, references, settings, estimated cost/credits, and expected outputs. Wait for explicit approval. Approval is scoped to that batch and does not authorise later batches or regeneration.

### Gate 6 — Production
Submit approved jobs, log identifiers and parameters, poll without duplicate submission, retrieve outputs, verify files, register takes, and perform technical/creative review. Failed attempts remain in history. A retry is a new attempt and must respect retry and budget policy.

### Gate 7 — Editorial assembly
Assemble selected takes into scenes and a project timeline. Keep edit decisions reviewable. Mix dialogue, production sound, ambience, effects, and music in separate controllable layers where possible. Produce review exports.

### Gate 8 — Quality assurance
Check media integrity, picture/audio sync, continuity, dialogue, captions, aspect ratio, frame rate, rights/provenance, and delivery requirements. Critical blockers prevent final approval.

### Gate 9 — Final approval and delivery
Present the final review master, QC report, runtime, export specifications, credits/rights records, and delivery package. Only the human can approve the final cut and publish or distribute it.

## 4. Scene and shot hierarchy

`Project -> Season (optional) -> Episode (optional) -> Act (optional) -> Scene -> Shot -> Take -> Asset`

Scenes represent dramatic units and locations/moments. Shots are the independently framed and generated/editable units. A scene may contain one or many shots. Do not assume one generated video clip equals one complete scene.

## 5. Prompt and reference rules

- Store the exact prompt text, prompt version, model ID/version, settings, and reference asset version IDs.
- Prompts must be self-contained because generation models may not retain context between requests.
- Describe character appearance, costume, current state, location geography, screen direction, camera, lighting, action, dialogue, and sound requirements as applicable.
- Map reference labels to the exact attachment order for each individual request. Re-number references per request.
- Respect provider reference limits. If references must be omitted, report which ones and why; never silently drop continuity-critical references.
- Keep dialogue exact to the locked screenplay and label spoken language and delivery.
- Avoid real-person likenesses, unauthorised logos/brands, and copyrighted readable text unless rights and explicit creative requirements are documented.
- Content restrictions and safety requirements apply to all prompts and outputs.

## 6. Review, revision, and impact analysis

A revision creates a new version; it does not overwrite the previous one. Regeneration targets the smallest practical unit (normally a shot or asset). Before changing a locked screenplay, character, location, or prop, identify dependent scenes/shots and request approval for the revision scope. Preserve previous active-take selections for earlier cut versions.

## 7. Recovery and control

WorkBuddy must support STATUS, RESUME, PAUSE, CANCEL (where supported), BACK TO PHASE, EDIT, REGENERATE, COMPARE, LOCK, and UNLOCK workflows. Recovery reads the authoritative Studio Core state and reconciles the portable project manifest and task log. Pending/running jobs are polled, not resubmitted. Unknown or inconsistent job state is surfaced for human resolution.

## 8. Completion definition

A production step is complete only when its required files exist, pass verification, are registered with lineage and metadata, and have passed the relevant approval gate. A provider's success response alone is not proof of a usable output.
