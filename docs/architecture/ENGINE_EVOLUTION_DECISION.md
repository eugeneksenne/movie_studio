# Native Animation Engine Evolution Decision

**Status:** Direction approved; source/runtime audit pending.
**Decision:** Evolve the existing C++-based 3D animation and rendering workflow as Movie Studio's primary animation engine. Blender is optional and must not be treated as a required dependency.

## Context

The project owner reports that WorkBuddy used the Movie Studio workflow to create a short 3D animation of approximately two minutes using C++ without Blender. This is important evidence that a native animation workflow already exists in the user's working environment.

The current `eugeneksenne/movie_studio` GitHub tree, however, contains documentation and AURORA directing instructions only. The inspected `main` tree has no C/C++ source files, build-system files, engine executable, native engine adapter, or generated video artifact. Therefore, this repository snapshot does not yet provide enough evidence to identify the implementation that produced the video. This is a repository observation, not a claim that the engine does not exist elsewhere.

## Non-negotiable principles

1. Preserve and improve the working C++ engine; do not replace it merely to adopt a familiar DCC tool.
2. Do not rewrite working renderer, animation or scene systems without a measured technical reason, a migration plan and approval.
3. Python is the preferred orchestration/control plane; it must call the native engine through a verified interface rather than duplicate rendering.
4. Blender and other DCC tools are optional complementary tools. Use them only for verified capabilities that materially improve a workflow.
5. No AI video generators. Finished footage must be rendered from registered production assets animated by the production engine.
6. Studio Core remains authoritative for projects, assets, versions, jobs, approvals, budgets, provenance and audit.
7. AURORA directs creative intent and shot execution but cannot claim an engine capability until it has been verified.
8. Human producer/director retains final creative authority.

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

## Evolution sequence

1. Reproduce the existing short video unchanged.
2. Establish baseline visual, runtime and resource measurements.
3. Fix reliability, determinism, diagnostics and asset/scene serialization gaps first.
4. Improve the highest-impact visual/rendering limitations demonstrated by evidence.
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
- Rendered frames and encoded footage pass media integrity checks.
- AURORA can direct only supported operations and receives explicit capability errors for unsupported ones.
- A complete pilot demonstrates visual quality, animation continuity, audio sync, recovery and human review.
- No optional tool becomes a mandatory dependency without a separately approved architecture decision.

## Current audit conclusion

The documentation has been corrected to make the native C++ engine the primary evolution target. No C++ engine source was changed because none is present in the inspected repository tree. The next implementation step depends on locating the source/workspace and output artifact used by WorkBuddy.
