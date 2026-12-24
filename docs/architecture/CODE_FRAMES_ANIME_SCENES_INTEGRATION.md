# Code Frames Anime Scenes — Environment Art Integration

**Status:** Approved as an optional, style-specific environment-art reference and controlled 2D/2.5D rendering candidate. Not approved as a replacement for the native C++ 3D engine or as a universal scene renderer.

**Upstream:** [code-frames/codeframes-anime-scenes](https://github.com/code-frames/codeframes-anime-scenes)  
**Reviewed branch/commit:** `main` / `7e59cefd1a16e7b5cf2521367f014e96ebb88dc1`  
**Licence:** MIT (retain the copyright and permission notice in copies/substantial adaptations).

## Decision

Use this repository selectively for painterly, anime-inspired landscape construction and procedural environmental motion. It is especially relevant to stylised establishing shots, distant backgrounds, meadows, forest edges, hillside environments and atmospheric transitions.

The code is a TypeScript/React/Remotion Canvas 2D renderer, not a 3D scene engine. Its own description says the scene pixels are drawn from code without AI images, stock footage or downloaded textures. Its strengths are hand-authored procedural drawing, seeded variation, layered parallax and a shared wind field driving trees, leaves, shrubs, grass, clouds, poles and fences.

Movie Studio's native C++ engine remains the authoritative 3D scene, character animation and final production renderer. Code Frames is an optional specialist technique source and possible 2D/2.5D scene/plate renderer only when the shot design and output tests justify it.

## Useful capabilities

- Procedural painterly tree generation with a species registry and study sheets.
- Grass blades and seed heads, depth bands, path cut-outs, parallax and gust ripples.
- Bushes animated as a single cloth-like mass rather than detached pieces.
- Cumulus clouds, sky gradients, cloud shadows, haze and drifting.
- Utility poles, moving wires, weathered fences, loose rails and windblown details.
- A shared, spatially varying wind field with gust propagation and species-specific response.
- Deterministic, frame-index-driven scene evaluation with seeded variation.
- Remotion still and moving compositions for look development and rendering.

## Intended Movie Studio uses

1. **Stylised environment studies:** prototype a painterly forest edge, meadow, hillside, path, fence or windy landscape.
2. **Backgrounds and establishing shots:** consider as a separate 2D/2.5D render path for shots whose approved art direction calls for this exact illustrated treatment.
3. **Environmental motion reference:** extract the shared wind-field, gust propagation, species response, parallax and cloth-like shrub techniques for a native C++ implementation where appropriate.
4. **Continuity references:** use approved still frames and scene parameters as visual references for matching native-engine 3D environments.
5. **AURORA look development:** provide a distinct anime landscape look option when the story, audience and approved visual bible support it.

Do not use this repository to create character rigs, 3D props, volumetric environments, physically based lighting, or native C++ engine features. Those capabilities are not established by the inspected source.

## Integration boundary

- Keep the upstream TypeScript/Remotion engine isolated from the C++ engine. No shared runtime or renderer replacement is assumed.
- Prefer technique extraction and native C++ adaptation for production 3D scenes.
- If a 2D/2.5D Remotion path is selected, treat it as a separate, explicitly approved render adapter with pinned Node, React and Remotion versions, reproducible build instructions, deterministic frame settings and validated output colour/alpha behaviour.
- Do not assume transparent-layer export, camera projection, depth maps, compositing passes or 3D interchange. Verify each with an executable test before depending on it.
- Render candidate outputs to a staging area. Verify dimensions, frame rate, duration, frame integrity, colour space, alpha channel if required, and audio policy before registering with Studio Core.
- Studio Core owns asset IDs, immutable versions, approvals, budgets, jobs, provenance and audit. Preserve the exact upstream commit, copied source paths, modifications and licence notice.
- Do not import the whole repository into the C++ runtime or add a mandatory Remotion/Node dependency to the native engine.

## Creative and technical constraints

- The repository is purpose-built for a specific anime landscape style. Its defaults (warm afternoon, summer, 1920×1080 at 30 fps) are examples, not Movie Studio global defaults.
- The wind implementation is a useful reference: gusts travel across screen space; trunk/branch/leaf response differs by species; shrubs move as a whole; grass and environmental details share the field.
- Its own documentation notes significant rendering cost: the hillside draws thousands of grass blades per frame, including many gradients. Benchmark on the actual render host and use draft scale/concurrency settings only for previews.
- The Remotion compositions use Canvas and module-level caches. Verify behaviour in the actual render process, especially when multiple compositions, parallel renders or differing props are rendered in the same process.
- Still-first review is required. Inspect beginning, middle and end frames of motion; do not approve a single attractive still as proof of animation quality.
- No AI image or AI video providers are required by this repository. Code-rendered animation is allowed under Movie Studio's no-AI-video rule; do not introduce generated video or stock footage as a fallback.

## Pilot and acceptance

Create one 8–24 second stylised landscape shot with a defined dramatic purpose:

1. Pin the upstream commit and record Node/React/Remotion versions and render-host hardware.
2. Render a still and inspect composition, painterly quality, species variety, lighting and continuity with the visual bible.
3. Render the moving shot; inspect beginning, middle, end and full playback for wind coherence, temporal stability, parallax, camera motion and loops.
4. Test repeatability by rendering the same frame/shot twice and comparing frame hashes or documented pixel tolerances.
5. Benchmark wall time, peak memory and concurrency behaviour at final output dimensions.
6. Test colour, alpha/transparency and compositing only if the shot requires those features.
7. Compare the candidate with a native C++ implementation or intended native-engine scene. Evaluate quality, integration cost, continuity, render cost and maintainability.
8. Require AURORA creative/technical QC and human approval; register source, settings, output checksum and decision in Studio Core.

**Acceptance:** a repeatable, review-approved shot that either demonstrates a justified separate 2D/2.5D use or yields a specific, measurable technique worth porting into the native C++ engine. Otherwise retain the repository as a reference only.
