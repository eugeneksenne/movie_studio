# C++ 3D Styles Integration Decision

**Status:** Approved as a reference library and optional technique source; runtime integration is not yet approved.
**Upstream:** https://github.com/petergpt/cpp-3d-styles
**Reviewed branch:** main
**Reviewed scope:** repository README, AGENTS.md, Code-to-Video skill, filmmaking guide, repository layout and MIT licence.
**Decision:** Use selected, licence-cleared techniques and examples to improve Movie Studio's existing native C++ production engine and AURORA workflows. Do not replace the engine or import the upstream repository wholesale.

## Why this repository is relevant

The upstream project documents 630 short visual-style studies and longer C++ films. Its examples demonstrate that code-authored 3D scenes can combine geometry, materials, lighting, animation, camera work, frame rendering, sound and editable shot logic. It also supplies a structured agent workflow for finding a visual reference, extracting a selected example, adapting it to a new subject, testing motion and reviewing a print.

This is a valuable cinematography, look-development and code-to-shot reference corpus. It is not evidence that every technique or sample is directly portable into Movie Studio's currently unaudited native engine.

## Architecture decision

1. **Movie Studio's existing C++ engine remains primary.** Preserve its working scene, animation and rendering path. No wholesale renderer replacement or mandatory new framework.
2. **Upstream styles are reference material first.** Search the catalogue for a relevant look or technical problem, inspect only selected recipes/source, then translate the technique into Movie Studio's engine conventions.
3. **Port selectively.** A technique may be adapted as a self-contained algorithm, material model, camera method, lighting setup, animation curve, procedural geometry pattern, optical effect or sound cue after compatibility, performance and licence review.
4. **Do not conflate style examples with production capability.** A sample that renders a particular shot does not prove the Movie Studio engine supports general character rigging, skinning, facial animation, simulation, PBR, GI or real-time preview.
5. **Keep Blender optional.** Upstream C++ examples reinforce a code-first production path; Blender is still only an optional adapter where a verified gap warrants it.
6. **No AI video.** No generated video clips, video-to-video outputs or synthetic motion footage enter the pipeline. Style references inform original code-authored scenes and registered assets.
7. **AURORA remains the director.** It proposes a look and explains the dramatic/photographic purpose. Human producer/director approves the direction and any cost-bearing work.
8. **Studio Core remains authoritative.** Register adapted code, source references, assets, versions, settings, provenance, licence evidence, jobs and outputs in the existing project/asset/version model.

## Recommended capability areas to mine

Prioritise techniques that can be expressed in or adapted to the existing engine:

- **Cinematography:** lens and field-of-view choices, camera placement, framing, blocking, camera paths, focus and motivated movement.
- **Lighting and atmosphere:** key/fill/rim relationships, practical-light motivation, exposure, fog/volumetrics where supported, shadows and reflections.
- **Materials and optics:** wet surfaces, enamel, glass, metal, translucency, layered shading, scratches, droplets, reflections and controlled image finishing.
- **Procedural environments:** repeatable architecture, props, set dressing, curves, patterns and scene composition.
- **Animation and performance:** readable silhouettes, anticipation, arcs, timing/spacing, overlap, follow-through, contact, weight shifts and coordinated action.
- **Rendering and finishing:** frame determinism, anti-aliasing, motion blur, temporal stability, image-sequence output, sound timing and encode verification.

These are investigation targets, not claims that the current engine already supports them. For each candidate, record the upstream example/recipe ID, source paths, required dependencies, algorithm summary, Movie Studio compatibility, licence status, visual test, performance delta and decision.

## Integration workflow

1. Start with a concrete shot requirement or visual defect, not a catalogue-wide import.
2. Search the upstream library and return no more than three relevant styles to AURORA/director.
3. Inspect one selected recipe and its actual C++ entry points. Preserve the original source and its provenance.
4. Translate the technique into a Movie Studio-native implementation. Prefer a small adapter or isolated module over copying an entire sample renderer.
5. Build a matched A/B test: same subject, camera, frame range, resolution, cadence and output settings; change only the technique under evaluation.
6. Review the result in motion and with sound where applicable. Measure render time, memory, stability, image quality and regressions.
7. Keep, revise or reject the port based on evidence. Register accepted code and outputs as versioned studio assets/components.
8. Do not promote an example to a production default until the native implementation passes regression tests and human approval.

## Licensing and source hygiene

The reviewed upstream repository declares MIT for the repository's code, viewer, skill, recipes, documentation and specified original films/media, subject to retaining the copyright and permission notice with copies or substantial portions. The repository explicitly excludes certain third-party footage, audio, trademarks and likeness rights from that grant.

- Prefer independent reimplementation of the described technique when practical.
- If copying or adapting upstream code or substantial portions, retain the required copyright and MIT permission notice in the copied file/package and record source commit, path and modifications.
- Do not use excluded third-party footage, audio, trademarks or likenesses as cleared production assets merely because they appear in an example.
- Check the exact file and media provenance before reuse; do not assume all linked or bundled material has identical rights.
- Record third-party dependencies and their licences separately.
- This is an engineering provenance rule, not legal advice; obtain legal review for distribution questions.

## What not to do

- Do not clone the 1.1 GB offline media package into Movie Studio's Git repository.
- Do not copy all 630 examples or all 15 longer films into the production source tree.
- Do not replace the native renderer with a sample-specific rasteriser or renderer without measured proof and an approved migration decision.
- Do not make the upstream skill's separate reviewer model/plugin requirement a Movie Studio requirement; use Movie Studio's own approved QC and available review tools.
- Do not claim a technique is integrated because a recipe was read or a reference video was watched.
- Do not add dependencies, services, CI workflows, credentials, generated media or unapproved paid services as part of this reference integration.

## Pilot acceptance

The first pilot should adapt one camera/lighting technique and one material/optical or procedural-environment technique to an existing Movie Studio scene. It must include:

- source recipe and upstream commit recorded;
- licence/provenance record and excluded third-party content check;
- native C++ implementation with no Blender dependency;
- matched baseline and adapted renders;
- motion review of the complete affected shot;
- render-time and memory comparison;
- automated regression checks for output integrity and scene stability;
- AURORA/director notes and explicit human keep/reject decision.

Only after this pilot succeeds should we consider a curated, version-pinned subset or reusable technique package. The upstream catalogue remains external reference material by default.
