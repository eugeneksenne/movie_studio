# Asset Pipeline and Continuity Standard

## Purpose

Create a dependable visual source of truth so characters, environments, props and effects remain consistent across storyboards, shots, episodes, the feature film and future franchise productions.

## Lifecycle

1. **Brief** — identify story purpose, first appearance, reuse needs, narrative owner and required deliverables.
2. **Concept** — explore options. Label every exploratory image or model CONCEPT; do not mix it with approved references.
3. **Creative review** — compare against story canon, accepted reference board, originality requirements and franchise tone.
4. **Approval** — record the approving decision, date, asset ID and exact version. Mark APPROVED.
5. **Technical build** — create the required production files: model, topology, rig, UVs, materials, texture sets, LODs, collision, export settings or other relevant deliverables.
6. **Validation** — check technical integrity, scale, naming, materials, rig behaviour, deformation, render compatibility and continuity.
7. **Production readiness** — mark PRODUCTION_READY only for the specific intended use after validation.
8. **Change control** — create a new version for changes; never silently overwrite an approved asset.

## Character package requirements

Each principal character should ultimately have:
- Approved reference-board image and authoritative design notes.
- Front, side, back and three-quarter turnarounds.
- Consistent scale chart with other principal characters.
- Approved colour palette with named swatches and colour values.
- Surface/material and texture descriptions.
- Expression sheet and mouth shapes where dialogue requires them.
- Signature poses and movement/performance guide.
- Anatomy, silhouette and proportion constraints.
- Rigging/deformation requirements and technical validation notes.
- Continuity checklist and version history.

Do not fill missing visual facts by guessing. For the five existing heroes, derive these details from the accepted reference board and obtain approval where the board is ambiguous.

## Environment package requirements

- Location overview and geographic relationship to other locations.
- Establishing views and key camera angles.
- Layout/blockout and scale references.
- Architecture, vegetation, terrain and material language.
- Lighting/time-of-day variants.
- Weather, atmosphere and effects rules.
- Reusable set-dressing and landmark inventory.
- Continuity map for entrances, exits, travel routes and damage/state changes.

## Prop and effects package requirements

- Story function and first/last appearance.
- Shape, dimensions and handling rules.
- Approved views, material and colour references.
- State variants (intact, damaged, active, inactive, etc.) where story requires them.
- Interaction and animation requirements.
- Effects timing, intensity and safety/legibility constraints where applicable.

## Continuity rules

- Each asset used in a storyboard or shot must resolve to an asset ID and version.
- Do not use a concept image as a production reference unless explicitly approved.
- Preserve character proportions, markings, palette, materials, scale and signature features between shots.
- Record intentional changes such as damage, dirt, wetness, costume changes or magical transformations as explicit states.
- Maintain environment geography, prop placement and lighting continuity across connected scenes.
- Shared assets must be reused rather than redesigned independently for each scene.
- Any deviation from an approved design must be flagged for creative review.

## Rights and provenance

Record source, creator/provider, creation date, licence/usage terms and any restrictions for external references or supplied assets. Do not copy protected characters, logos, distinctive designs, scenes, dialogue, jokes, storylines or signature music. Similarity and rights review is required before commercial release; never claim worldwide uniqueness.

## Storage and technical policy

Git is for lightweight references, manifests and documentation. Heavy production files live in approved media storage. A manifest entry must still identify their storage location and version. Do not commit secrets, credentials, private scripts, generated media dumps or licensed model weights/files.

## Approval gates

No paid generation, bulk asset generation, final cut or publishing is authorised by creating this workflow. Exact chargeable batches and publishing require separate explicit approval.


## Tool hand-off and production records

The project-wide tool responsibilities and hand-offs are defined in [../PRODUCTION_ARCHITECTURE.md](../PRODUCTION_ARCHITECTURE.md). The first controlled test is defined in [../PRODUCTION_PILOT_PLAN.md](../PRODUCTION_PILOT_PLAN.md).

For each generated or rendered asset, preserve the originating prompt/request, provider and model/version, settings, reference asset IDs/versions, cost/credit estimate and actual usage, result ID, source locator, checksum where available, review notes and approval state. Keep original outputs separate from edited derivatives. A generated result remains CONCEPT until it has passed creative review and is explicitly approved.

Google Flow may be used for AI-assisted shot generation and scene sequencing; ArtCraft for visual development and supported asset exploration; Blender for deterministic scene, rig, camera and animation control; FilmCraft/FFmpeg for editorial and finishing. These are workflow assignments, not claims that connectors or runtimes are installed. Check the current capabilities, model availability, region restrictions and costs in each service before use.

MCP tools require a separate security and capability review. Blender MCP must run in an isolated environment with least privilege because it may execute code in Blender's Python environment.
