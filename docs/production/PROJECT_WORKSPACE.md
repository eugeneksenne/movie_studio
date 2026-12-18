# Project Workspace and File Layout

**Status:** Target workspace standard; implementation pending.

## 1. Purpose

Every production has a portable workspace for creative documents, prompts, review media, job logs, and delivery files. The workspace is a durable working representation, not a second competing database.

- PostgreSQL / Studio Core is authoritative for relationships, approvals, permissions, audit events, and current workflow state.
- `project_state.json` is a portable snapshot for recovery and interoperability.
- `task_log.jsonl` is an append-only local event/export log for provider and processing jobs.
- Verified media files live in project storage, not Git.

## 2. Recommended structure

```text
project_slug/
├── project_state.json
├── project_manifest.json
├── task_log.jsonl
├── 01_development/
│   ├── brief.md
│   ├── concept.md
│   ├── synopsis.md
│   └── creative_direction.md
├── 02_story/
│   ├── screenplay/
│   ├── outlines/
│   ├── beat_sheets/
│   └── revisions/
├── 03_visual_development/
│   ├── characters/
│   ├── locations/
│   ├── props/
│   ├── costumes/
│   ├── style_guides/
│   └── references/
├── 04_preproduction/
│   ├── asset_breakdown.md
│   ├── scene_breakdown.md
│   ├── shot_lists/
│   ├── storyboards/
│   ├── camera_plans/
│   └── production_budget.md
├── 05_production/
│   ├── prompts/
│   ├── images/
│   ├── videos/
│   ├── animation/
│   ├── voice/
│   └── takes/
├── 06_audio/
│   ├── dialogue/
│   ├── sound_effects/
│   ├── ambience/
│   ├── music/
│   └── mix/
├── 07_postproduction/
│   ├── timelines/
│   ├── edit_notes/
│   ├── subtitles/
│   ├── previews/
│   └── exports/
├── 08_quality_control/
│   ├── continuity_reports/
│   ├── technical_reports/
│   └── final_approval/
└── 09_delivery/
    ├── masters/
    ├── trailers/
    ├── thumbnails/
    └── release_metadata/
```

The workspace may create episode subfolders beneath story, preproduction, production, postproduction, QC, and delivery for series projects. Unused folders need not contain placeholder files.

## 3. State manifest

`project_state.json` should include:
- Schema version and project ID.
- Project format, visual mode, language, target runtime, and delivery profile.
- Current lifecycle phase and gate status.
- Locked screenplay, bible, and asset version IDs.
- Provider/model capability snapshot references (never credentials).
- Approved budget envelope, reservations, and actual spend references.
- Active jobs and last known statuses.
- Pending human decisions and approval IDs.
- Workspace-relative paths and last successful reconciliation timestamp.

The manifest must not contain API keys, access tokens, passwords, or other secrets.

## 4. Task log

Each `task_log.jsonl` line is one valid JSON object representing an immutable event or job attempt. Recommended fields:
- `event_id`, `project_id`, `studio_job_id`, `provider_job_id`.
- `job_type`, `provider`, `model_id`, `model_version`.
- `input_prompt_path`, `prompt_version`, `reference_asset_versions`.
- `settings`, `status`, `attempt_number`.
- `submitted_at`, `last_polled_at`, `completed_at`.
- `estimated_cost`, `actual_cost`, `currency_or_credit_unit`.
- `output_paths`, `output_checksums`, `error_code`, `error_summary`.

Append events; do not rewrite history to conceal earlier attempts. Sensitive provider response payloads must be filtered before logging.

## 5. Naming and IDs

Use stable opaque IDs for database identity and readable labels for filenames. Suggested filename pattern: `<TYPE>-<ID>_<short-name>_v<N>.<ext>`. Scene and shot labels may use `SC-001` and `SH-001`, but must be unique within their parent scope. Never reuse an ID for a different creative entity.

## 6. Storage and backup

- Store large media outside Git in configured local or object storage.
- Verify downloads using file size, media probe, and checksum before registration.
- Preserve original provider output when permitted, plus normalised working copies.
- Back up manifests, prompts, project documents, database, and media independently.
- Define retention and rights-aware deletion rules before production deployment.
- Do not assume a local cache is a backup.

## 7. Reconciliation

On startup or RESUME, compare the manifest and task log with Studio Core. Studio Core wins for approvals and workflow state. Verified file checksums and provider job references are reconciled as evidence. Conflicts are reported; they are not silently overwritten.
