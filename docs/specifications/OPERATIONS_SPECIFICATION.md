# Operations, Deployment, Backup and Observability Specification

Status: Target operations contract; no environment is deployed by this document.

## Deployment profile

Hybrid by design. Local workstation runs WorkBuddy connection, UI, lightweight Studio Core services, cache and review. Cloud/remote services handle demanding generation and optional rendering. PostgreSQL may be local for development or managed after explicit selection. Media storage is local working space with independent backup and optional object storage. Local GPU is not required.

## Environments

Development uses isolated local DB/storage and synthetic fixtures. Pilot uses real credentials in secret storage, explicit budget ceilings, private projects and verified backups. Production requires hardened identity, encrypted transport/storage, monitoring, tested restore and incident response. Development never points to production by default.

## Configuration

Validate environment-driven configuration for database reference, workspace root, storage adapter, provider adapters, polling/concurrency limits, retention and logging. Inject secrets at runtime; exclude from manifests.

## Backup and restore

Back up PostgreSQL/migration state; project documents/prompts/manifests/task logs; original media and approved masters; non-secret configuration metadata. Use 3-2-1 where practical. Define RPO/RTO per deployment and run restore drills. A successful backup job alone is not proof.

Recovery: stop chargeable submissions; restore DB consistently; restore files and verify checksums; reconcile provider jobs/usage; reconcile manifests/logs; identify missing outputs, duplicate attempts and financial discrepancies; resume only after human review of unresolved conflicts.

## Observability

Structured logs include timestamp, severity, service/environment, project/job/task IDs, actor class, operation, duration, result and correlation ID. Exclude secrets and unnecessary personal data.

Metrics: API/MCP latency/errors; DB health/pool saturation; jobs by status/provider/model; completion/failure/timeout; polling/rate limits; reserved/actual spend and budget utilisation; asset verification failures; storage throughput; backup/restore outcomes.

Alert on repeated provider failures, ambiguous jobs, budget anomalies, DB/storage failure, backup failure and security events.

## Resource controls and upgrades

Bound concurrent jobs/transfers; obey provider rate limits/backoff; stream large transfers; avoid loading full media for metadata work; bound render time/space; offload intensive work. Version application, schema, adapters and capability snapshots. Back up before destructive migrations. Review capability/output regressions before changing provider models or creative-tool versions.
