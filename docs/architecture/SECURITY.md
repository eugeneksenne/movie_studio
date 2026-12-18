# Security and Governance

**Status:** Required controls for all implementation phases.

## 1. Secrets

- Store provider credentials in an OS keychain or dedicated secrets manager.
- Keep local environment files out of Git.
- Commit only safe example configuration with placeholder values.
- Never include keys in prompts, model context, logs, screenshots, or asset metadata.
- Support credential rotation and provider revocation.
- Give each service only the credentials it needs.

## 2. MCP permissions

- Separate read-only tools from mutating tools.
- Restrict filesystem access to configured project roots.
- Do not expose unrestricted shell execution to creative agents.
- Require explicit permission for deletion, external upload, purchases, or publishing.
- Validate all paths and IDs server-side.
- Log material tool actions without recording secret values.

## 3. Budget controls

- Define project and batch spending limits.
- Estimate cost before a generation batch when provider data allows it.
- Reserve budget for revisions.
- Require human approval when a request exceeds the authorised envelope.
- Record estimated and actual costs separately.
- Never retry a chargeable failure indefinitely.

## 4. Human approval

Human approval is mandatory for locked screenplay, principal character identity, major visual bible decisions, material continuity changes, final cut, and publishing.

An approval must reference the exact artefact ID and version reviewed. A later version does not inherit approval automatically.

## 5. Asset rights and provenance

Every externally sourced or generated asset should record, where available:
- Source/provider and model.
- Generation or acquisition date.
- Prompt or production brief reference.
- Input asset IDs.
- Licence and commercial-use status.
- Attribution requirements.
- Consent or release status for voice/likeness where relevant.
- Restrictions and expiry conditions.

Unclear rights status must block commercial release until reviewed.

## 6. Data protection

- Keep private scripts and unreleased projects private by default.
- Do not send confidential scripts or personal data to a provider without an approved data-handling decision.
- Define retention and deletion procedures.
- Back up database and media separately.
- Test restoration, not merely backup creation.

## 7. Publishing

The studio prepares release packages only. No agent or MCP tool may publish automatically. Publishing credentials are not made available to production agents. The human producer performs the final platform action.
