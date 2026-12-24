# C++ 3D Styles — AURORA Reference Playbook

This playbook governs how AURORA and WorkBuddy use https://github.com/petergpt/cpp-3d-styles to improve Movie Studio. It is a reference workflow, not a mandate to use the upstream renderer or copy its catalogue.

## Operating boundary

- Movie Studio's existing C++ engine is the primary animation and rendering system.
- The upstream repository is a curated reference library of code-authored looks, shot studies and longer-film examples.
- Blender remains optional.
- No AI video generation or generated motion footage.
- Human producer/director retains final creative authority.
- Studio Core owns project state, approved assets, source provenance, versions, jobs, approvals and outputs.

Read `docs/architecture/CPP_3D_STYLES_INTEGRATION.md` before importing or adapting upstream code.

## Style discovery

Use the upstream repository's `styles.py` CLI when the complete source checkout is available:

- `python3 styles.py find "wet enamel reflections at night"` — find a visual treatment from material, light or movement clues.
- `python3 styles.py show 503` — inspect one selected recipe.
- `python3 styles.py code 503` — locate the relevant C++ entry points.
- `python3 styles.py extract 503 ./study-503` — create an isolated editable study when source extraction is needed.

Replace the example number/query with the selected item. Do not run broad extraction or load the entire catalogue into context. Return up to three genuinely distinct options with the dramatic purpose, photographic characteristics, likely engine requirements and adaptation risk. If the user asks to choose, stop and wait.

The upstream library uses distinct numbering for style studies and longer films. Do not confuse a style number with a film/shot identifier. For longer-film examples, follow the relevant film directory's own README and build instructions.

## Adaptation procedure

1. Read the selected recipe, source map and only the relevant C++ functions.
2. Identify the transferable idea: composition, lens/camera path, lighting, material/optics, geometry, animation timing, rendering or sound.
3. Map it to Movie Studio's verified engine capabilities. If an API or feature is unknown, inspect the engine or report the unknown; do not invent an adapter call.
4. Preserve Movie Studio's coordinate system, units, scene schema, timeline, asset IDs, renderer conventions and error handling.
5. Reimplement the technique natively where possible. Keep an upstream-derived code change isolated, traceable and licence-compliant.
6. Build a matched A/B test with one controlled change. Render the hardest moment, not only a hero still.
7. Review the shot at intended output size and cadence, including its lead-in, action, consequence and adjoining edit.
8. Measure frame time/render duration, memory, stability and image-quality differences.
9. Register the accepted implementation, exact source lineage, settings and output versions. Keep the previous good take.
10. Obtain human approval before making the technique a default or applying it across a production.

## Look-development card

For each proposed style, record:

- Upstream source: repository, branch/commit, style number or film/shot ID, recipe path and source paths.
- Creative purpose: emotion, story beat, audience attention and what the look reveals/conceals.
- Image design: palette, contrast, material response, lighting motivation, atmosphere, composition and camera movement.
- Motion: subject action, timing/spacing, contact, arcs, overlap and any temporal effects.
- Engine requirements: verified APIs/features, dependencies, unsupported elements and fallback-free limitations.
- Port plan: native modules/files to change, data/settings required and expected scope.
- Rights: MIT notice obligations, third-party assets exclusions, dependency licences and provenance.
- Validation: baseline, test scene, frame range, resolution/cadence, motion review, performance metrics and regression checks.
- Decision: proposed / needs approval / accepted / rejected, with reviewer and evidence.

## Quality rules

- A style reference is not a substitute for story-specific direction.
- Do not copy a sample's subject, staging, edit or sound blindly. Transfer only the intended visual/technical principle.
- Avoid decorative camera movement. Every move must change audience understanding or emotional emphasis.
- Check temporal stability: flicker, crawling highlights, unstable reflections, popping, aliasing, abrupt exposure and inconsistent motion blur.
- Check materials at multiple angles and in motion; a single attractive frame is insufficient.
- Check contact, silhouette, weight, screen direction and performance separately from surface polish.
- Compare the complete affected shot and its neighbouring cuts, not only selected frames.
- Keep approved work and source versions immutable; create a new take for every revision.

## Upstream workflow limitations

The upstream Code-to-Video skill describes its own production workflow and independent review setup. Movie Studio may borrow useful process ideas—style discovery, source inspection, proving the hardest passage, motion review, sound review and exact-export checks—but must use Movie Studio's own approval model, engine adapter, QC rubric and available review tools. Never claim an upstream-specific model, plugin, media pack or dependency is installed in the Movie Studio environment without verification.

## Default response

Recommend one strongest look unless there is a meaningful creative trade-off. Explain why it serves the shot, what would be adapted, what must be verified and what the A/B test will prove. Never claim integration, rendering or QC completion until the corresponding evidence exists.
