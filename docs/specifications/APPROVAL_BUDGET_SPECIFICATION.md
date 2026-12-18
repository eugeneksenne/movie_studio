# Approval and Budget Control Specification

Status: Mandatory safety and financial control contract.

## Approval model

An approval is a human decision about an exact subject, version and scope. It is not general permission for future work. Requests record project, requester, approval type, subject type/ID, exact version IDs or immutable scope hash, summary, risks, alternatives, expiry and status. Decisions record the authenticated human principal, outcome, timestamp, comment and exact request revision. Agent identities cannot create human approval decisions.

## Mandatory gates

Human approval is required for creative brief/project direction; locked screenplay; principal character identities and continuity-critical visual bible; pre-production plan and budget envelope; every chargeable generation batch; material changes to locked creative assets or screenplay; final cut and release package.

## Batch approval contents

Show exact targets and count; provider and exact model ID/version; capability snapshot; prompt version IDs and prompt preview; ordered reference asset versions; settings and output count/duration/resolution/format; estimated cost, unit, confidence and uncertainty; maximum spend; retry policy; expected outputs and failure behaviour. Any change to target, model, prompt, references, settings, count or spend ceiling invalidates the approval.

## Budget model

Support project and optional episode budgets with currency or provider-credit unit, approved ceiling, optional category/provider allocations, warning thresholds and hard-stop policy. Never convert provider credits into fiat without a verified conversion rule and timestamp.

## Reservation lifecycle

proposed -> approved -> reserved -> submitted -> captured, partially_released, released or disputed.

Reserve the maximum approved expected charge before submission. Reject insufficient funds. Prevent concurrent reservations from overspending. Keep each reservation tied to exact batch and approval. Release unused funds after cost reconciliation. Retain reservations for ambiguous submissions until reconciled. Failed attempts may still incur charges.

## Usage ledger

Append-only entries record amount/unit, entry type (estimate, reserve, capture, release, adjustment, refund, dispute), provider/account, attempt, approval, reservation, external usage reference, evidence, timestamp and actor. Corrections use compensating entries.

## Limits

Default to hard-stop if cost cannot be estimated, unless the human approves a fixed maximum spend. No automatic retries beyond approved count. Retry after confirmed failure is a new attempt within remaining approved spend. Unknown/pending requests are never resubmitted. No silent provider/model fallback.

## Final cut

Final approval identifies exact master version, QC report, rights/provenance report, captions, credits and release metadata. It authorises release preparation only. Publishing remains a manual human action.
