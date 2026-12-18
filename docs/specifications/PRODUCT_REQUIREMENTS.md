# Product and Functional Requirements

Status: Baseline requirements; implementation pending.

## Purpose and authority

AI Movie Studio is a hybrid production workspace for original short films, episodic series and feature films in live-action-style, animation and hybrid formats. WorkBuddy coordinates specialist tasks; Studio Core governs project state; ArtCraft supports visual development; pluggable providers generate media; Blender and FFmpeg support 3D and post-production. The human producer/director remains executive producer and final creative authority.

## Users and roles

- Producer/project owner: configures scope and budget, approves gates, selects takes and approves the final cut.
- Director: owns creative interpretation and shot direction within approved scope.
- Collaborator/reviewer: receives explicitly scoped read, comment or review permissions.
- WorkBuddy/agent identity: performs bounded delegated tasks only.
- Adapter/service identity: performs bounded technical operations and records provenance.

Machine identities never inherit human approval authority.

## Supported formats

Short film, episodic series and feature film share one production engine. Format profiles configure scale, structure, continuity scope and deliverables; they do not create separate workflows.

## Functional requirements

1. Projects: create, configure, pause, resume, archive and export; store format, visual mode, genre, tone, language, audience, runtime target, delivery profile, content boundaries and references.
2. Story: capture an idea or import a screenplay; version logline, synopsis, outline, beat sheet, screenplay and revision notes; preserve supplied intent and disclose material rewrites.
3. Visual development: register characters, locations, props, costumes, creatures, vehicles and style guides with stable IDs, versioned descriptions, state changes and references.
4. Pre-production: break stories into acts/sequences/scenes/shots; specify intent, framing, camera, action, dialogue, duration, sound, references, dependencies, schedule and cost.
5. Generation: discover exact provider/model capabilities, estimate cost where possible, require scoped approval and reservation, track asynchronous jobs and attempts, verify outputs and preserve all takes.
6. Post-production: select takes, assemble scenes/sequences, manage audio layers, captions and subtitles, produce review renders and validate masters.
7. Quality/delivery: run technical, continuity, rights/provenance and delivery checks; prepare trailers, thumbnails, credits and metadata; require human final-cut approval.
8. Publishing: manual human action only; no autonomous external publishing.

## Non-functional requirements

Recoverability after restart; traceable prompts/models/settings/references/costs; provider and storage portability; secure least-privilege access; immutable version history; asynchronous long-running operations; usable on a modest laptop with heavy generation/rendering delegated remotely; accessible keyboard-operable review and approval.

## Initial non-goals

No custom professional nonlinear editor, foundation-model training, autonomous publishing, always-on independent agents, automatic acceptance of generated media, or silent edits to locked artefacts.

## Product invariants

- No chargeable generation without a valid batch approval and budget reservation.
- Agents cannot approve their own work as the human producer.
- Pending or ambiguous jobs are reconciled, never blindly resubmitted.
- A file is not an asset until verified and registered.
- Locked versions are never overwritten.
- Every retry is a new attempt.
- Final release requires a human approval record.
