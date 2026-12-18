# THE CHAOS CREW — Visual Asset Library

This is the canonical visual-asset index for the franchise. It defines where approved references live, how assets are named and versioned, and which files are authoritative.

## Asset authority

1. The accepted five-character reference board is the current visual baseline.
2. Approved character model sheets and approved asset records supersede exploratory concepts for production use.
3. A scene, storyboard, prompt or render must reference the approved asset IDs/versions it uses.
4. Never silently replace an approved design. Changes require an explicit creative decision and a recorded version update.
5. A folder or placeholder README does not mean an asset exists or has been approved.

## Asset states

- **CONCEPT** — exploratory, not approved for production.
- **APPROVED** — creatively approved; preserve this version as the current design authority.
- **PRODUCTION_READY** — technically prepared and validated for its intended production use.

An asset may move between states only through documented review. Production readiness does not itself imply creative approval.

## Folder map

- `characters/` — hero and supporting character references.
- `environments/` — world and location design references.
- `props/` — story-critical and recurring objects.
- `creatures/` — non-principal creature designs.
- `vehicles/` — transports and moving machinery.
- `effects/` — magic, energy, weather and simulation references.
- `textures_materials/` — material and surface references.
- `lighting/` — lighting and look-development references.
- `typography_graphics/` — maps, signage, titles and in-world graphics.
- `reference_library/` — research and visual reference material with provenance.

## Storage policy

Git stores lightweight documentation, manifests, approved reference images when practical, and small preview files. Large 3D scenes, rigs, simulation caches, high-resolution image sequences, audio sessions, rendered video and other heavy binaries belong in approved dedicated media storage. Track their asset ID, version, storage locator, checksum where available, owner, and approval state in the manifest. Never commit credentials, private scripts, licensed model files or unapproved third-party material.

## Naming

Use lowercase kebab-case IDs and filenames. Recommended pattern:

`<asset-id>_v<major>.<minor>_<state>.<extension>`

Do not overwrite approved versions. Keep a change note when a new version supersedes an earlier one.

## Current truth

The accepted character reference board is the baseline, but its exact technical details still need to be transcribed into production model sheets. Do not invent missing proportions, palette values, anatomy, materials or turnaround details. All other folders begin as structured placeholders until real assets are created and reviewed.

See [ASSET_PIPELINE.md](ASSET_PIPELINE.md) for the workflow and [ASSET_REGISTER.md](ASSET_REGISTER.md) for the index. The project-wide tool hand-offs are in [../PRODUCTION_ARCHITECTURE.md](../PRODUCTION_ARCHITECTURE.md), and the first controlled test is in [../PRODUCTION_PILOT_PLAN.md](../PRODUCTION_PILOT_PLAN.md).
