# Continuity and Visual Asset System

**Status:** Target production standard; implementation pending.

## 1. Source of truth

Approved, immutable asset versions are the continuity source of truth. Every shot references exact versions, not merely mutable character or location names. A revised design creates a new version and triggers dependency-impact review.

## 2. Asset categories

Track as applicable:
- Characters and creatures.
- Locations and sets.
- Props and hero objects.
- Costumes and costume variants.
- Vehicles.
- Recurring environmental elements.
- Visual style and animation references.
- Voice identity/direction metadata where authorised.

Assign stable IDs such as `CHR-001`, `LOC-001`, and `PRP-001`. IDs are unique within the project and never recycled.

## 3. Asset record

Each asset version should include:
- Asset ID, version, name, category, and concise description.
- Full visual specification and distinguishing features.
- Approved reference images and their checksums.
- Source prompt/version and generation job IDs.
- Scenes and shots where it appears.
- State variants and transitions.
- Rights/provenance and usage restrictions.
- Review status: draft, awaiting_review, approved_locked, superseded, or rejected.

## 4. Design sheets

Design-sheet prompts should be tailored to asset type and visual mode. A sheet may include:
- Character: identity portrait, front/side/back full-body views, facial details, emotions, costume materials, and keywords.
- Location: establishing view, reverse/side/top-down layout, set-piece details, lighting states, materials, and spatial geography.
- Prop: hero view, orthographic views, detail callouts, scale reference, operational states, materials, and wear.

Use consistent layout requirements where supported, but never assume a provider can render exact typography, labels, arrows, or panel layouts. Inspect generated sheets; record garbled text or missing panels as QC findings. Critical identity/reference content must be understandable even if on-image text fails.

## 5. State and continuity changes

Distinguish identity from temporary state. Examples:
- Identity: face, body proportions, defining marks, base hairstyle.
- Costume: garment design and approved variants.
- Scene state: wet, dusty, damaged, carrying an object, emotional/performance state.
- Prop state: intact, powered on, cracked, empty, opened.
- Location state: time of day, weather, lighting, temporary damage or set dressing.

State changes must be tied to screenplay beats and scene/shot records. Do not create a new identity version for every temporary state.

## 6. Shot reference mapping

For each generation request:
1. Resolve the exact locked asset versions used in the shot.
2. Order references by priority: on-screen principal characters, location, story-critical props, then secondary references.
3. Check the selected model's reference limit and supported attachment mechanism.
4. Attach references and record the exact order.
5. Ensure prompt reference labels match that request's attachment order.
6. If the limit forces omissions, disclose omitted references and obtain approval when continuity-critical elements are affected.

Prompts must repeat the visual details and current state needed by the model; do not rely on memory from prior generations.

## 7. Continuity validation

Review:
- Face, body, hairstyle, age presentation, and defining marks.
- Costume, accessories, and costume state.
- Prop design, hand, orientation, condition, and state.
- Location layout, entrances/exits, screen direction, and spatial geography.
- Time of day, weather, lighting, and colour treatment.
- Performance, eyelines, handedness, and action progression.
- Voice characteristics and dialogue language where applicable.

Findings are classified as blocker, major, or minor. A failed continuity check prevents a take from being selected as active until resolved or explicitly waived by the human producer.

## 8. Change impact

When a locked asset changes, Studio Core identifies dependent shots, takes, scenes, and cut versions. WorkBuddy presents the impact list and asks whether to revise affected prompts, regenerate selected shots, or preserve existing approved footage. No cascade regeneration occurs automatically.
