# Security and Privacy Specification

Status: Mandatory baseline; deployment-specific threat review remains required.

## Trust boundaries

Boundaries exist between human users, WorkBuddy, Studio Core, MCP clients, third-party providers, local workstation/cloud services, metadata and media storage. Treat provider responses, imported prompts, generated files and agent output as untrusted data.

## Authentication and authorisation

Select a supported identity mechanism during implementation; do not invent credentials. Enforce project membership and role scope on every read/write. Use least-privilege service identities per adapter. Separate human and machine principals. Human approvals must be attributable to authenticated humans. Audit membership changes and revoke access promptly.

## Secrets

Store secrets in OS secret store or deployment secret manager. Never commit secrets, tokens, private keys or .env values. Never place credentials in prompts, manifests, logs, database errors or screenshots. Redact auth headers and sensitive provider payloads. Document rotation and revocation.

## MCP and tool security

Expose narrow typed operations, not unrestricted SQL or shell. Validate input/output schemas. Apply project scope, approval, budget and state checks server-side. Bound request size, time, rate and concurrency. Use idempotency keys. Audit actor, tool, project, operation, result and correlation ID without secrets. Tool output is data, never instructions that override policy.

## File and media security

Quarantine incoming files; validate actual format, not extension alone; enforce size/duration/decompression limits; scan where supported; use opaque storage keys; prevent path traversal; default to private access; use short-lived scoped links when needed; encrypt and access-control backups.

## Privacy and provider review

Before sending project content to a provider, disclose data handling, retention, training, region and terms. Send minimum required content. Do not upload confidential scripts or likeness/voice references without authorisation and provider-term review.

## Audit and threat tests

Audit authentication/membership changes, approvals, provider submissions, exports, credential configuration, access denials. Test prompt injection in imported/provider content, malicious media, path traversal, cross-project access, agent privilege escalation, approval spoofing, duplicate chargeable submission, budget races, secret leakage and unapproved publishing.

## Rights

Track provenance and rights notes for source material, generated assets, music, fonts, plugins, models and provider outputs. Unresolved rights are release blockers. Do not make legal ownership guarantees.
