# Native Animation Engine Evolution Decision

**Status:** Direction approved; source/runtime audit pending.
**Decision:** Evolve the existing C++-based 3D animation and rendering workflow as Movie Studio's primary animation engine. Blender is optional and must not be treated as a required dependency.

## Context

The project owner reports that WorkBuddy used the Movie Studio workflow to create a short 3D animation of approximately two minutes using C++ without Blender. This is important evidence that a native animation workflow already exists in the user's working environment.

The current `eugeneksenne/movie_studio` GitHub tree, however, contains documentation and AURORA directing instructions only. The inspected `main` tree has no C/C++ source files, build-system files, engine executable, native engine adapter, or generated video artifact. Therefore, this repository snapshot does not yet provide enough evidence to identify the implementation that produced the video. This is a repository observation, not a claim that the engine does not exist elsewhere.

The upstream `petergpt/cpp-3d-styles` repository has now been reviewed as a reference library. Its C++ style studies and longer films provide useful examples for look development, camera, lighting, materials, procedural scenes, motion, sound and shot-level production. It is not a replacement for Movie Studio's engine and its sample renderers are not assumed to be a general-purpose production engine.

## Non-negotiable principles

1. Preserve and improve the working C++ engine; do not replace it merely to adopt a familiar DCC tool or sample renderer.
2. Do not rewrite working renderer, animation or scene systems without a measured technical reason, a migration plan and approval.
3. Python is the preferred orchestration/control plane; it must call the native engine through a verified interface rather than duplicate rendering.
4. Blender and other DCC tools are optional complementary tools. Use them only for verified capabilities that materially improve a workflow.
5. The C++ 3D Styles repository is reference material first. Adapt selected techniques to Movie Studio's native engine; do not import the full catalogue or media library into the production repository.
6. No AI video generators. Finished footage must be rendered from registered production assets animated by the production engine.
7. Studio Core remains authoritative for projects, assets, versions, jobs, approvals, budgets, provenance and audit.
8. AURORA directs creative intent and shot execution but cannot claim an engine capability until it has been verified.
9. Human producer/director retains final creative authority.

## Phase 0 — locate and reproduce the successful workflow

Before engine changes, obtain and record:

- Exact source repository/workspace path and commit or source archive identity.
- Compiler, C++ standard, build system, dependencies and reproducible build command.
- Graphics API, renderer architecture, supported platforms and hardware requirements.
- Exact WorkBuddy task/invocation, command arguments, configuration and environment variables.
- Scene description, geometry/assets, materials, animation data, camera/light settings and render configuration used.
- Generated video file, metadata, frame rate, resolution, duration, audio presence and checksum.
- Logs, warnings, runtime metrics, render time, memory/CPU/GPU use and any manual interventions.
- Whether the output can be regenerated from a clean checkout/workspace.

The two-minute video is a successful user-reported result. It becomes a reproducible baseline only after the exact inputs and build/run process are captured and the render is reproduced.

## Engine capability inventory

Audit the implementation for:

- Scene graph/entity/component model and scene serialization.
- Geometry, mesh import/export, procedural modelling and topology validation.
- Materials, texture pipeline, UVs, shaders and physically based rendering.
- Camera, lens/projection, depth of field and camera animation.
- Lighting, shadows, global illumination, reflections and colour management.
- Character skeletons, rigging, skinning, deformation and reusable rigs.
- Keyframe animation, interpolation, curves, constraints, blending and retargeting.
- Facial controls, expressions, phoneme/lip-sync mapping and eye direction.
- Physics, collisions, cloth, hair, particles, fluids and other simulations.
- Audio timing, timeline/sequence assembly and FFmpeg/media handoff.
- Renderer backends, anti-aliasing, motion blur, denoising, frame determinism and output formats.
- Parallelism, resource management, caching, profiling, crash recovery and diagnostics.
- Automated tests, sample scenes, regression images and render-quality comparisons.

For every item, record one of: verified implemented, partially implemented, not implemented, or not yet inspected. Attach code/test/render evidence.

## C++ 3D Styles reference integration

Use the reviewed upstream repository to accelerate technique discovery and visual problem solving, not to replace Movie Studio's engine.

- Search by the visual or technical problem in the shot; return at most three distinct candidate looks.
- Inspect only the chosen recipe and relevant C++ source entry points.
- Extract the transferable principle—such as camera path, lighting relationship, material response, procedural pattern, animation timing or optical effect.
- Port it into Movie Studio's native engine conventions. Do not assume upstream APIs, renderer architecture, build scripts or dependencies exist in Movie Studio.
- Prove the adaptation with a matched A/B render and motion review; measure render time, memory, stability and image quality.
- Record upstream repository commit, recipe/source paths, modifications, dependency licences and the required MIT notice when copying or adapting substantial portions.
- Do not treat third-party footage, audio, trademarks or likenesses shown in upstream examples as cleared assets. The upstream MIT grant explicitly excludes certain third-party material.
- Keep the large offline catalogue/media package external. Import only a small, approved, licence-cleared technique or code module when there is a demonstrated need.

The detailed workflow and acceptance rules are in [C++ 3D Styles Integration](CPP_3D_STYLES_INTEGRATION.md) and the [AURORA playbook](../../agents/aurora/references/CPP_3D_STYLES_PLAYBOOK.md).

## Just Add Z character-pipeline evaluation

The upstream [lurkar/just-add-z](https://github.com/lurkar/just-add-z) repository has been reviewed as an optional character preparation and motion-intake candidate (plugin version 0.5.0, main branch at review). It provides image/multi-view-to-3D character creation, humanoid rigging, Mixamo/BVH motion intake and retargeting, frame-sampled motion diagnostics, mesh inspection, and GLB/FBX/USDZ export.

It is not a production renderer and must not replace the native C++ engine. The proposed boundary is a staged file-based handoff: Just Add Z creates a candidate asset/motion; Studio Core records provenance and immutable versions; the native C++ engine performs the authoritative import, animation, scene assembly and rendering. WorkBuddy compatibility is not assumed from the upstream Claude Code plugin.

The pilot must verify rig hierarchy, rest/bind pose, skin weights, coordinate axes, units, materials, texture references, clip timing, root motion and deformation after import into the C++ engine. Upstream motion checks are supplementary diagnostics, not proof of production-quality acting or motion. Their coverage is limited and every diagnostic image must be inspected.

The top-level upstream licence is MIT, but bundled engines/models/dependencies have separate terms. In particular, DINOv3 and Llama 3 have their own terms, and the SkinTokens route includes a Blender/GPL-3.0 module. Review the exact selected component bill of materials and intended distribution before adoption. Do not infer that all model weights or bundled assets are MIT-licensed.

The upstream offers AI video/effect-video features; these are explicitly excluded. No Wan 2.2 or other generated video may enter Movie Studio. Blender is not mandatory. If a specific rigging path requires Blender, keep it optional and isolated. Keep the upstream local server loopback-only, do not expose it to a network, and sandbox its process and filesystem access.

The integration spec and AURORA workflow are [Just Add Z Integration](JUST_ADD_Z_INTEGRATION.md) and [Just Add Z Character Pipeline](../../agents/aurora/references/JUST_ADD_Z_CHARACTER_PIPELINE.md).

## Code Frames Anime Scenes environment-art evaluation

The upstream [code-frames/codeframes-anime-scenes](https://github.com/code-frames/codeframes-anime-scenes) repository was reviewed at commit `7e59cefd1a16e7b5cf2521367f014e96ebb88dc1`. It is a TypeScript/React/Remotion Canvas 2D system for painterly anime landscapes, including procedural tree species, grass, shrubs, clouds, fences, poles, parallax and a shared gust/wind field. Its code draws frames without AI images, stock footage or downloaded textures.

It is a useful specialist source for stylised background/establishing shots and environmental-motion techniques, but it is not a 3D engine. It does not establish character rigging, 3D scene geometry, volumetric lighting or native C++ interoperability. Any separate Remotion render path must remain optional and isolated; validate frame determinism, module-level cache behaviour, output colour/alpha, concurrency, memory and render time before depending on it. Do not assume transparent plates, depth maps or camera interchange.

Prefer extracting specific wind, parallax, species-response and painterly composition techniques into the native C++ engine for 3D production shots. Retain MIT notices when copying or substantially adapting code. No AI video, AI images or stock footage may be introduced as a fallback.

See [Code Frames Anime Scenes Integration](CODE_FRAMES_ANIME_SCENES_INTEGRATION.md) and the [AURORA playbook](../../agents/aurora/references/CODE_FRAMES_ANIME_SCENES_PLAYBOOK.md).

## Evolution sequence

1. Reproduce the existing short video unchanged.
2. Establish baseline visual, runtime and resource measurements.
3. Fix reliability, determinism, diagnostics and asset/scene serialization gaps first.
4. Use selected C++ 3D Styles references to test and improve the highest-impact camera, lighting, material, procedural-scene and animation limitations demonstrated by evidence.
5. Expand animation capabilities (character rigs, deformation, facial performance, motion systems and simulation) according to the actual gaps.
6. Add a versioned native-engine adapter and Studio Core job/asset registration.
7. Connect AURORA shot plans to engine capabilities through typed schemas and capability discovery.
8. Validate a 3–5 minute pilot with continuity, sound, sequence-level review and technical QC.
9. Evaluate Sculta or optional DCC integrations only against concrete gaps and measured outcomes.

## Acceptance gates

- The original short video is reproducible from a documented environment.
- The engine reports its version/build identity and verified capabilities.
- A scene job is resumable and produces traceable outputs without overwriting prior takes.
- Registered assets and scene inputs are versioned and checksummed.
- Adapted style techniques have source/licence records, matched baseline tests and motion-review evidence.
- Rendered frames and encoded footage pass media integrity checks.
- AURORA can direct only supported operations and receives explicit capability errors for unsupported ones.
- A complete pilot demonstrates visual quality, animation continuity, audio sync, recovery and human review.
- No optional tool becomes a mandatory dependency without a separately approved architecture decision.

## Current audit conclusion

The documentation now identifies the native C++ engine as the primary evolution target and C++ 3D Styles as a curated technique/reference source. No C++ engine source was changed because none is present in the inspected Movie Studio repository tree. The next implementation step depends on locating the source/workspace and output artifact used by WorkBuddy. The upstream styles repository has not been copied wholesale or built as part of Movie Studio.
