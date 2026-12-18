# MCP Contracts

**Status:** Proposed contracts; no server is considered implemented until tested.

## 1. Contract principles

- MCP tools are capability interfaces, not an excuse to expose unrestricted shell or filesystem access.
- Tool names and schemas are versioned and documented.
- Every mutating tool validates project ownership, permissions, state, and budget.
- Long-running generation returns a job ID and status; it does not block indefinitely.
- Results include stable studio IDs and verified asset references.
- Errors are structured and actionable.
- Tool implementations must not claim unsupported ArtCraft or provider capabilities.

## 2. Studio Core MCP

Initial proposed tools:

| Tool | Purpose |
|---|---|
| `create_project` | Create a film or series project |
| `get_project` | Retrieve project and production profile |
| `update_project` | Update permitted project metadata |
| `create_episode` | Add a series episode |
| `create_scene` | Register a screenplay scene |
| `create_shot` | Register a shot specification |
| `get_production_status` | Read progress and blockers |
| `submit_for_approval` | Create an approval request |
| `record_approval` | Record an authorised human decision |
| `get_project_budget` | Read budget, commitments, and actuals |
| `register_asset` | Register a verified media or document asset |
| `get_asset` | Retrieve asset metadata and lineage |

## 3. Character MCP

- `create_character`
- `get_character_bible`
- `create_character_version`
- `register_character_reference`
- `register_character_voice`
- `validate_character_reference`

Character versions are immutable after approval. Updates create a new version and require review if they change identity-defining attributes.

## 4. ArtCraft Adapter MCP

- `get_capabilities`
- `inspect_installation`
- `open_project`
- `create_scene_composition`
- `stage_character`
- `configure_camera`
- `request_visual_generation`
- `export_asset`
- `verify_export`

These names describe intended studio capabilities, not confirmed ArtCraft-native API calls. The adapter must map only verified functions from the installed ArtCraft release. Unsupported capabilities must return an explicit unsupported-capability error.

## 5. Provider MCP adapters

Common image, video, voice, and audio operations:
- `list_capabilities`
- `estimate_generation`
- `submit_generation`
- `get_generation_status`
- `cancel_generation`, if supported
- `retrieve_result`
- `validate_result`

Provider-specific parameters belong inside adapter-specific schemas. The Studio Core should use provider-neutral shot and asset records.

## 6. Post-production MCP

- `inspect_media`
- `create_timeline`
- `assemble_scene`
- `mix_dialogue`
- `mix_audio`
- `generate_subtitles`
- `render_preview`
- `render_master`
- `validate_master`

All operations must record tool version, input asset IDs, output asset IDs, and relevant technical settings.

## 7. Common job lifecycle

`queued -> running -> succeeded | failed | cancelled | timed_out`

A job can be marked succeeded only after its output is retrieved and verified. Retries create separate job attempts. Provider request IDs are stored as external references, not used as studio primary keys.

## 8. Common error categories

- `INVALID_ARGUMENT`
- `NOT_FOUND`
- `PERMISSION_DENIED`
- `INVALID_STATE`
- `BUDGET_EXCEEDED`
- `CAPABILITY_UNAVAILABLE`
- `PROVIDER_UNAVAILABLE`
- `RATE_LIMITED`
- `GENERATION_FAILED`
- `ASSET_VERIFICATION_FAILED`
- `APPROVAL_REQUIRED`
- `INTERNAL_ERROR`

## 9. Versioning

Breaking tool changes require a new contract version. Tool descriptions must state side effects, required approvals, idempotency behaviour, timeout behaviour, and whether an operation can incur a charge.
