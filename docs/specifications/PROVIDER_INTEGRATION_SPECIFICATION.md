# Media Provider Integration Specification

Status: Provider-neutral adapter contract. No provider/model is pre-approved.

## Modalities

Image, video, voice/dialogue, music, sound effects and optional 3D/motion generation may use separate providers.

## Capability discovery

Adapters expose verified provider and adapter versions; exact model IDs/revisions; modalities/task types; input/output formats; duration, resolution, aspect ratio, frame rate and size limits; reference-image/audio/video support and syntax; audio/lip-sync support; seed/control/reproducibility limits; sync/async behaviour and polling guidance; cancellation support; pricing/estimate support and timestamp; content, regional, account and licence restrictions. Save timestamped capability snapshots. Never infer undocumented capabilities.

## Adapter operations

discover_capabilities, get_model_details, estimate_request, submit_request, get_request_status, cancel_request (only if supported), retrieve_outputs, get_usage (only if supported), validate_output. Provider-specific settings are validated against discovered schemas; unknown options are rejected.

## Submission preconditions

Require valid studio job/attempt IDs, human batch approval, active budget reservation, frozen prompt/settings, exact ordered reference versions, idempotency key/request fingerprint, current capability snapshot, and rights/content checks. Persist provider response and provider job ID immediately. Lost/ambiguous response becomes needs_reconciliation; query provider before retry.

## Async lifecycle

Normalise provider statuses to queued, running, succeeded, failed, cancelled, timed_out or unknown; preserve raw status. Poll according to provider documentation/rate limits with bounded backoff. Unknown is not failure and must not trigger duplicate submission.

## Output verification

Retrieve through authenticated adapter. Verify type, size, checksum and media probe. Preserve provider original; register normalized derivatives separately. Record provenance and watermark metadata. Provider success without verified outputs remains incomplete.

## Retry and rights

Retry only confirmed transient failures or explicit retryable errors. Each retry creates a new attempt. Do not automatically retry policy, permission, invalid-input, budget or unsupported-capability errors. No model/provider switch without fresh approval. Review commercial use, ownership/licence, attribution, training/data retention, privacy, region, prohibited content and refund/cancellation terms before production use. Store dated review evidence; never promise legal ownership beyond terms and law.

## Conformance

Test discovery, schema validation, idempotency, status mapping, ambiguous submission recovery, cancellation claims, output verification, cost reconciliation, error redaction and capability drift.
