# Just Add Z — Character Pipeline Integration

**Status:** Approved for controlled evaluation as an optional character-asset and animation-preparation subsystem. Not approved as Movie Studio's production renderer or a mandatory dependency.

**Upstream:** [lurkar/just-add-z](https://github.com/lurkar/just-add-z)  
**Reviewed branch:** `main`  
**Reviewed plugin version:** `0.5.0`  
**Top-level licence:** MIT; component/model licences and restrictions remain independently applicable.

## Decision

Use Just Add Z as a candidate **character preparation and motion-validation workstation**. Its useful capabilities include image/multi-view-to-3D character creation, humanoid rigging, Mixamo-compatible skeleton naming, Mixamo FBX/BVH motion import, motion retargeting/fitting, frame-sampled motion checks, mesh inspection, and GLB/FBX/USDZ export.

The Movie Studio native C++ engine remains authoritative for production scene assembly, animation playback, shot rendering and final footage. Just Add Z is an optional upstream asset-preparation tool. It must not displace or rewrite the C++ engine.

## Where it may fit

1. **Character concept to candidate mesh:** use approved reference images to create a candidate textured mesh. Treat the result as a draft asset, not final art.
2. **Mesh inspection and preparation:** inspect topology, triangle/vertex counts, UVs, textures, materials, scale, orientation and missing geometry. Retopology, deformation quality and production topology still require independent validation.
3. **Rigging:** evaluate SkinTokens and/or Mixamo-compatible rigging on a representative Movie Studio character. Verify bone names, hierarchy, rest pose, bind pose, weights, joint orientation and deformation.
4. **Motion intake:** evaluate Mixamo FBX and BVH motion import, fitting and retargeting. Preserve original motion source and all fitting settings.
5. **Motion QC:** use Just Add Z's per-frame numeric checks and multi-view frame sheets as an additional diagnostic. Its checks focus on humanoid hands/wrists, feet/ground contact, body intersections and some hanging cloth. They do not prove full animation quality, facial performance, weapon/hair/cloth correctness, creature locomotion or cinematic intent. AURORA must still review the actual motion in the native engine.
6. **Handoff:** export a versioned GLB or FBX candidate, import it into the C++ engine, and verify skeleton, skin weights, materials, texture paths, coordinate system, units, animation clips, root motion and frame timing. USDZ is not a production interchange target unless a concrete downstream need is approved.

## Required integration boundary

- Just Add Z is not a source of truth. Studio Core owns asset IDs, immutable versions, approvals, rights/provenance, job state and audit.
- Do not connect its local workspace directly to production storage or allow it to overwrite registered assets.
- Use a staged import area and validate every file before registration.
- The adapter contract should be file-oriented first: input asset manifest, explicit operation/settings, output manifest, checksums, tool/plugin version, engine/model versions, licence snapshot, logs and validation report.
- A future MCP/WorkBuddy adapter must expose only verified operations and must not assume the upstream Claude Code plugin is directly compatible with WorkBuddy.
- Keep its local HTTP service loopback-only. Do not expose it on a LAN, public interface or reverse proxy. Add process isolation, path restrictions, request limits, origin/host checks and explicit user approval before any paid or network-backed operation.
- Never install model weights, generated media, API keys or the upstream offline model cache in Movie Studio Git.

## Hard exclusions

- No AI-generated video, video-to-video footage, Wan 2.2 effect-video outputs or synthetic video inserts. This project rule overrides features offered by the upstream repository.
- No mandatory Blender dependency. The upstream SkinTokens implementation includes a Blender module; evaluate whether a supported non-Blender route exists before adopting it. If Blender is needed for that particular operation, it remains an explicitly optional adapter and cannot become a prerequisite for Movie Studio.
- No automatic promotion of generated meshes or retargeted motion to production assets.
- No copying the entire upstream repository, model weights, ComfyUI installation or large model package into Movie Studio.
- No unreviewed third-party character, likeness, texture, audio or animation rights.

## Compatibility and licence review

The upstream repository's top-level MIT licence does not make every bundled model, workflow, dependency or downloaded weight MIT-licensed. Its README identifies separate terms for Pixal3D/TRELLIS.2 dependencies, DINOv3, SkinTokens, Wan 2.2, FLUX.2 klein, Kimodo, Llama 3 and ComfyUI. Some terms carry use restrictions or attribution/acceptable-use requirements. Build a per-component bill of materials for the exact engines selected; exclude components whose terms conflict with Movie Studio's intended distribution or use. The SkinTokens route also includes a Blender/GPL-3.0 module, requiring a separate architecture and legal review before redistribution or linking.

Do not assume the upstream's reported GPU measurements are portable. Its README says the smaller-GPU columns were simulated by reserving memory on an RTX 4090 rather than measured on physical 8/12/16 GB cards. Re-benchmark on the actual target workstation and record GPU, driver, system RAM, VRAM, disk, engine versions, cold/warm timings and peak memory.

## Security and operational review before execution

The upstream local server binds to loopback and checks the Host header and a custom request header. Those controls are useful but are not a substitute for a threat-modelled authenticated boundary against other local processes, browser-origin attacks or compromised dependencies. Keep the server local to a dedicated user session; do not expose it remotely. Review file import/export path handling, browser trust, subprocess invocation, model downloads, archive extraction, dependency pinning and update integrity before production use. Run untrusted assets and model operations in a restricted workspace with least privilege and resource quotas.

## Pilot and acceptance

Run a small controlled pilot with one approved hero character and two motions (one idle, one walk):

- Capture upstream commit, plugin version, exact environment and per-component licence manifest.
- Create or import one representative character; retain the original source images and source mesh.
- Inspect topology, UVs, materials, scale and orientation.
- Rig and retarget both motions; record all settings and original files.
- Run the upstream motion checks, inspect every diagnostic image and independently review the clips in motion.
- Import the exported asset into the native C++ engine and verify skeleton/clip fidelity, deformation, textures, root motion, scale, axes and timing.
- Render a matched native-engine baseline and candidate test shot.
- Measure preparation time, import failures, memory, render performance, visual quality and correction effort.
- Require AURORA QC and human approval. Any failed criterion means reject or revise the candidate; do not silently weaken acceptance.

**Acceptance:** repeatable import into the native C++ engine, no broken references or deformation regressions, verified rights, complete provenance, and a measurable production benefit. Until then, Just Add Z remains an evaluated optional tool, not an integrated runtime dependency.
