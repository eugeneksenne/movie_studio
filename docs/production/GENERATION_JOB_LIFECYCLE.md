# Generation Job Lifecycle

**Status:** Provider-neutral target contract; implementation pending.

## 1. Capability discovery

Before selecting a model, query the provider adapter for exact model IDs and versions and record:
- Modalities and task types.
- Aspect ratios, resolutions, frame rates, and duration limits.
- Reference image/video/audio limits and attachment syntax.
- Audio generation or audio-in-video support.
- Input/output formats and file-size limits.
- Cost estimation, billing unit, and relevant commercial-use/licensing metadata.
- Async job behaviour, polling guidance, cancellation support, and result retention period.

Capability data is timestamped and scoped to the provider/model version. Never infer support from a model's marketing name. If a required capability is missing, present alternatives and wait for the user's selection.

## 2. Batch approval

Before submission, prepare a batch manifest containing:
- Exact asset/shot IDs and quantity.
- Provider, model ID/version, and adapter version.
- Prompt file paths and prompt hashes/versions.
- Reference asset IDs and versions in attachment order.
- All generation settings.
- Estimated cost/credits and budget reservation.
- Expected output count and destination.
- Retry policy.

No chargeable request may be submitted until the user approves that specific batch. Changes to model, settings, quantity, prompt, or references after approval invalidate the approval and require a new one.

## 3. Submission and idempotency

1. Validate approval, budget reservation, project state, and model capabilities.
2. Persist a studio job and submission intent before calling the provider.
3. Submit once using an idempotency key when supported.
4. Immediately persist the provider task ID and response metadata.
5. If the submission outcome is ambiguous, reconcile with the provider before attempting another submission.
6. Never resubmit a job known to be queued or running.

Studio job IDs are internal stable identifiers. Provider job IDs are external references. A retry creates a new attempt linked to the failed attempt and original generation intent.

## 4. Polling and status

Normalised states:
`draft -> awaiting_approval -> queued -> running -> succeeded | failed | cancelled | timed_out`

A provider adapter may expose additional states, which it maps without losing the raw provider status. Poll according to provider guidance and rate limits; do not hard-code a universal 15-second interval. Record every status transition and polling timestamp.

## 5. Retry policy

- Retry only after a confirmed terminal failure or an explicitly recoverable provider response.
- Never retry a pending, running, or ambiguous submission.
- Default maximum: two automatic retries after the initial attempt, unless project policy sets a lower limit.
- Retry must remain within the approved budget reservation. Any additional cost requires a new approval.
- Simplify or alter prompts only when the failure evidence supports that change; prompt changes create a new prompt version.
- After the retry limit, stop and request human direction.

## 6. Retrieval and verification

A successful provider status is not sufficient. Retrieve outputs and verify:
- Download completed and file is non-empty.
- MIME/container and codec are recognised.
- Image/video/audio can be decoded or probed.
- Expected dimensions, duration, frame rate, and audio streams meet the request.
- Checksum is calculated.
- Output is stored in the project workspace or configured object storage.
- Asset record includes source job, model, prompt, settings, references, rights/provenance, and checksum.

Only then can the job be marked completed and its output registered as a usable asset/take.

## 7. Cancellation and timeout

Cancellation is capability-dependent. If unsupported, mark cancellation as requested and continue tracking the provider job until terminal state. A timeout does not imply provider failure; reconcile status before retrying. Record possible charges for cancelled or timed-out jobs where the provider reports them.

## 8. Cost ledger

Record estimated and actual usage separately. Reserve budget before submission and reconcile actual cost after completion or failure. Prevent duplicate reservations and duplicate charge records using stable transaction/event IDs. Never claim a provider price is exact when the provider only supplies an estimate.

## 9. Audit requirements

Every attempt records actor, approval, provider/model, prompt version, settings, reference versions, timestamps, status transitions, costs, outputs, and failure information. Secrets and unnecessary personal data must be excluded.
