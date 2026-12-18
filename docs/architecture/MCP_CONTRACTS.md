# MCP Contracts

**Status:** Proposed contracts; no server is considered implemented until tested.

## 1. Contract principles

- MCP tools are capability interfaces, not unrestricted shell or filesystem access.
- Tool names and schemas are versioned and documented.
- Every mutating tool validates project ownership, permissions, workflow state, approval, and budget.
- Long-running generation returns a stable studio job ID; it does not block indefinitely.
- Results include stable studio IDs and verified asset references.
- Errors are structured and actionable.
- Tool implementations must not claim unsupported ArtCraft or provider capabilities.
- Chargeable operations require a valid approval scoped to the exact request/batch.
- Provider IDs are external references; Studio Core IDs remain authoritative.

## 2. Studio Core MCP

Initial proposed tools:

| Tool | Purpose |
|---|---|
| `create_project` / `get_project` / `update_project` | Project configuration and state |
| `create_episode` | Add a series episode |
| `create_scene` / `create_shot` | Register scene and shot specifications |
| `get_production_status` | Read progress, approvals, jobs, and blockers |
| `submit_for_approval` / `record_approval` | Human approval workflow |
| `get_project_budget` / `reserve_budget` / `reconcile_cost` | Budget and usage ledger |
| `register_asset` / `get_asset` / `create_asset_version` | Verified assets and lineage |
| `lock_version` / `unlock_version` | Version approval and controlled revision |
| `append_audit_event` | Auditable state changes |
| `reconcile_project_workspace` | Compare manifest/log/files with authoritative state |

## 3. Character and continuity MCP

- `create_character`
- `get_character_bible`
- `create_character_version`
- `register_character_reference`
- `register_character_voice`
- `validate_character_reference`
- `get_asset_dependencies`
- `run_continuity_check`

Approved versions are immutable. Updates create new versions and trigger dependency-impact review where identity or continuity is affected.

## 4. ArtCraft Adapter MCP

Proposed capabilities:
- `get_capabilities`
- `inspect_installation`
- `open_project`
- `create_scene_composition`
- `stage_character`
- `configure_camera`
- `request_visual_generation`
- `export_asset`
- `verify_export`

These names describe intended studio capabilities, not confirmed ArtCraft-native API calls. The adapter maps only verified functions from the installed ArtCraft release. Unsupported capabilities return an explicit unsupported-capability error.

## 5. Provider MCP adapters

Common provider-neutral operations:
- `list_capabilities` — exact model IDs, versions, modalities, limits, reference support, audio, formats, and constraints.
- `estimate_generation` — estimated cost and expected output constraints.
- `submit_generation` — create one approved generation attempt.
- `get_generation_status` — normalised and raw provider status.
- `cancel_generation` — only where supported.
- `retrieve_result` — retrieve provider outputs.
- `validate_result` — verify media and metadata.

Provider-specific settings belong inside adapter-specific schemas. Studio Core uses provider-neutral project, shot, job, and asset records.

## 6. Post-production MCP

- `inspect_media`
- `create_timeline`
- `assemble_scene`
- `assemble_sequence`
- `mix_dialogue`
- `mix_audio`
- `generate_subtitles`
- `render_preview`
- `render_master`
- `validate_master`

Record tool version, input asset IDs, output asset IDs, and technical settings for every operation.

## 7. Common generation job lifecycle

`draft -> awaiting_approval -> queued -> running -> succeeded | failed | cancelled | timed_out`

A job is succeeded only after output retrieval and verification. Retries create separate attempts. Pending/running or ambiguous submissions must never be duplicated. Polling cadence follows provider guidance and rate limits rather than a universal fixed interval.

## 8. Common error categories

- `INVALID_ARGUMENT`
- `NOT_FOUND`
- `PERMISSION_DENIED`
- `INVALID_STATE`
- `BUDGET_EXCEEDED`
- `APPROVAL_REQUIRED`
- `CAPABILITY_UNAVAILABLE`
- `PROVIDER_UNAVAILABLE`
- `RATE_LIMITED`
- `GENERATION_FAILED`
- `ASSET_VERIFICATION_FAILED`
- `JOB_STATE_AMBIGUOUS`
- `INTERNAL_ERROR`

## 9. Idempotency, audit, and versioning

Every mutating call declares side effects, approval requirements, idempotency behaviour, timeout behaviour, and possible charges. Use idempotency keys where provider semantics support them. An ambiguous submission must be reconciled before retry. Every attempt records actor, approval, provider/model, prompt version, settings, reference versions, timestamps, status transitions, costs, outputs, and failure information. Secrets and unnecessary personal data must be excluded.

Breaking tool changes require a new contract version. These contracts are proposals until implemented and tested.
