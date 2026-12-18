# Studio Workspace UX Specification

Status: Product behaviour and information architecture; visual implementation pending.

## UX principles

Premium focused production workspace, not a cluttered dashboard. Keep human control visible. Show actual Studio Core status only. Place approval scope, budget impact and consequences beside each decision. Separate creative review from technical settings. Keep long-running jobs visible and resumable. Preserve history and enable version comparison.

## Primary navigation

Home (active projects, activity, blockers, pending approvals); Projects (library/create/archive/export); Production (story, visual development, pre-production, shots, audio, post); Review (take comparisons, comments, QC, version diffs, approvals); Jobs (provider/processing queue, attempts, costs, recovery); Settings (providers, discovery, storage, database, access, preferences).

## Project workspace

Header shows title, format, visual mode, status, runtime target, budget and current phase/gate. Overview shows synopsis, deliverable progress, next human decision and blockers. Production areas: Development/Screenplay; Visual Bible/Assets; Scene/Shot Breakdown; Generation Batches/Takes; Audio/Post-production; QC/Delivery.

## Approval screen

Show exact target/version/scope, consequences, blocked work, batch contents/count, provider/model and capability verification, prompt/reference versions, estimated and maximum spend, uncertainty, expected output and retry policy. Actions: approve, reject, request changes, defer. No preselected approval. Confirmation repeats exact scope.

## Job screen

Show studio job ID, attempt, provider/model, submitted time, latest verified status, last poll, estimated/actual cost, outputs and safe actions. Unknown/ambiguous is distinct from failed. Never offer resubmit while prior attempt is pending/unresolved.

## Take review

Provide playback, side-by-side/sequential comparison, provenance, technical metadata, notes and edit-context selection. Selection creates audit event. Rejected takes remain accessible.

## Accessibility and states

Desktop/laptop is primary for production management; mobile supports review and approvals. Require keyboard navigation, visible focus, labelled controls, contrast, non-colour-only status and captions/transcripts where available. Every screen defines first-use empty, loading, partial data, recoverable error, permission denied and offline/unavailable states. No dead buttons or fake success indicators.
