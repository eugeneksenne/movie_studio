# AURORA Playbook — Just Add Z Character Pipeline

Use [Just Add Z](https://github.com/lurkar/just-add-z) only when its character preparation or motion-intake capabilities address a verified Movie Studio gap. It is optional and is not the production renderer.

## Workflow

1. Confirm the approved character brief, reference-image rights, intended engine, target platform, style and asset budget.
2. Check the local installation, exact plugin commit/version, OS, GPU/VRAM, disk space and selected model availability. Do not infer compatibility from marketing copy or simulated GPU benchmarks.
3. If using image-to-3D, generate a candidate mesh only from approved still references. Never use its video-generation features. Review silhouette, anatomy, topology, UVs, textures, materials and scale from multiple views.
4. Before rigging, preserve an immutable copy of the source mesh. Record rig engine, bone naming scheme, hierarchy, rest pose, bind pose, skin weights and any Blender/Mixamo dependency.
5. Import Mixamo FBX or BVH motions only when rights and source lineage are documented. Record retarget settings, frame rate, duration, root-motion policy and all corrective transforms.
6. Run the upstream motion check after each change to the mesh, rig or clip. Read every diagnostic image, including clips marked clean. Treat zero/unavailable measurements as an invalid check, not a pass.
7. Review the full animation in motion. Check the requested action, acting, silhouette, contact, foot sliding, intersections, secondary motion, cloth/hair/props, facing, loop, facial performance and continuity. The upstream checks are limited diagnostics, not final QC.
8. Export GLB/FBX to a staging folder. Verify file integrity and import into the native C++ engine. Check units, axes, skeleton, bind pose, weights, materials, texture paths, clips, root motion and timing.
9. Register the accepted asset candidate and source lineage through Studio Core. Never overwrite a prior version or make the tool's workspace authoritative.
10. Require AURORA QC and human approval before production use.

## Native-engine handoff manifest

For each candidate, capture:
- asset ID and immutable version;
- source image/mesh IDs and rights evidence;
- Just Add Z repository commit and plugin version;
- operating system, GPU, driver, VRAM and model/runtime versions;
- rig engine, skeleton schema and rest/bind pose;
- animation source, licence, clip names, FPS, duration and retarget settings;
- export format, file checksum, units, axis convention and texture dependencies;
- upstream motion-check result and diagnostic image references;
- native C++ engine import result, regression evidence and review decision.

## Restrictions

- AI video generation and Wan 2.2 video/effect outputs are prohibited.
- Blender is not mandatory. If an upstream operation depends on its Blender module, isolate that operation as an optional DCC adapter and review its GPL-3.0 implications before redistribution.
- Top-level MIT does not override the distinct licences and restrictions of bundled models, workflows and dependencies.
- Never expose the upstream local server beyond loopback or grant it unrestricted production filesystem access.
- Never claim an asset or motion is production-ready from a screenshot or automated check alone.
