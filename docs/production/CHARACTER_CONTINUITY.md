# Character and World Continuity

**Status:** Required production standard.

## 1. Character Bible

Each character has a stable character ID and versioned identity record.

Required fields:
- Name and story role.
- Narrative background and personality.
- Age presentation (where relevant to the story).
- Face and defining visual features.
- Hair, body proportions, and distinguishing details.
- Wardrobe and costume variants.
- Voice direction, accent, cadence, and pronunciation.
- Behaviour, gestures, expressions, and movement.
- Approved reference images and source metadata.
- Continuity notes and approved changes.

Avoid inferring sensitive real-world attributes from reference images. Record only creative attributes intentionally defined for the fictional character.

## 2. Character versioning

- Character versions are immutable once approved.
- A change creates a new version.
- Each shot references the exact character version used.
- Identity-defining changes require human approval.
- Episode-to-episode continuity uses the approved series-bible version unless a story event authorises a change.

## 3. Visual reference set

Where the chosen tools support it, maintain:
- Front, side, and back views.
- Neutral face and expression sheet.
- Full-body proportions.
- Costume references.
- Lighting and environment examples.
- Pose and movement references.
- Voice sample or approved voice profile reference.

The reference set is a guide, not proof that a generative model will reproduce the identity perfectly. Every selected take still requires review.

## 4. Locations, props, and costumes

Locations and important props receive stable IDs, versioned descriptions, visual references, and continuity notes. Track scene-specific changes such as damage, weather, time of day, carried objects, costume state, and lighting.

## 5. Continuity validation

For every candidate shot, compare:
- Character identity and proportions.
- Hair, wardrobe, accessories, and props.
- Location geometry and set dressing.
- Screen direction and eyelines.
- Time of day, weather, and lighting.
- Physical state and story progression.
- Voice identity and dialogue pronunciation.

## 6. Exceptions

Intentional transformations, disguises, ageing, injuries, costume changes, and other story-driven changes must be represented as approved continuity events. The system must not treat them as accidental drift.
