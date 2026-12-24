# AURORA Playbook — Code Frames Anime Scenes

Use [Code Frames Anime Scenes](https://github.com/code-frames/codeframes-anime-scenes) when an approved shot calls for a painterly anime landscape, procedural foliage, meadow, cloudscape or coherent environmental wind. Read the [integration decision](../../../docs/architecture/CODE_FRAMES_ANIME_SCENES_INTEGRATION.md) first.

## Directing workflow

1. Confirm the shot's dramatic function, visual-bible fit, aspect ratio, resolution, frame rate, duration, camera movement, continuity references and whether it is a background, plate or standalone scene.
2. Choose a restrained look. The upstream defaults (summer afternoon, warm upper-left sun, breeze/gust, 1920×1080 at 30 fps) are starting values only. Do not impose them on every Movie Studio project.
3. Build the composition far-to-near: sky/clouds, distant hills and hazy groves, middle-distance trees, hero tree/subject, shrubs, foreground grass and set dressing.
4. Use species and seeded variation to avoid repeated silhouettes. Use the species study sheet before adding a new tree species.
5. Direct wind as one coherent environmental performance: trunks and branches respond with different inertia; leaf clusters flutter subtly; shrubs remain whole and move like cloth; grass and loose details follow the same gust field; clouds drift more slowly.
6. Render a still first. Review framing, values, silhouette, palette, depth, species mix, horizon and subject separation. Fix the still before rendering motion.
7. Render the moving composition and inspect beginning, middle, end and full playback. Check gust propagation, parallax, ground contact, temporal flicker, loop behaviour and camera move.
8. For a native 3D shot, extract only the relevant technique (for example, gust propagation or species-specific wind response) and adapt it to verified C++ engine capabilities. Do not copy a Canvas renderer into the 3D engine or claim unsupported depth/lighting.
9. Register output and source provenance through Studio Core. Retain MIT notices for copied/substantially adapted code. Obtain human approval before production use.

## Technical safeguards

- The engine uses React, Remotion and Canvas 2D; it is not a 3D renderer.
- Do not assume alpha-capable output, depth maps, multilayer EXR, 3D camera integration or native engine interchange. Test before promising them.
- Frames should be deterministic functions of frame/time and seeded inputs. Avoid wall-clock state or unseeded randomness.
- Benchmark the grass-heavy hillside at final dimensions; draft scale and low concurrency are preview options, not final-quality settings.
- Check module-level caches and composition isolation under the actual Remotion render invocation.
- Keep Node/React/Remotion in an optional isolated adapter. Do not make them dependencies of the native C++ engine.
- No AI images, AI video or stock footage. The code-rendered frames are allowed; no AI-video fallback is permitted.

## Shot review checklist

- Does the painterly style match the approved visual bible?
- Is the scene composition readable and the subject clearly staged?
- Do foreground/midground/background layers create convincing depth?
- Are tree species, sizes and placements varied without visual noise?
- Do gusts travel coherently across foliage, grass, shrubs and loose details?
- Are clouds, shadows and lighting stable across frames?
- Is camera motion motivated and free of unwanted drift?
- Does the shot reproduce consistently from pinned inputs?
- Are output dimensions, frame rate, colour, alpha (if required), duration and frame integrity verified?
- Are provenance, MIT notice, output checksum and human approval recorded?

A beautiful still is not sufficient: review the complete shot in motion.
