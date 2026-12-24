# AI Movie Studio — Specification Index

Status: Baseline implementation specification set. Implementation is not implied.

| Specification | Scope |
|---|---|
| PRODUCT_REQUIREMENTS.md | Product scope, users, functional and non-functional requirements |
| DOMAIN_MODEL.md | Entities, relationships, lifecycle, versioning and dependencies |
| DATABASE_SPECIFICATION.md | PostgreSQL logical schema, integrity, indexes and migrations |
| STUDIO_CORE_SPECIFICATION.md | Authoritative services, state transitions, idempotency and reconciliation |
| APPROVAL_BUDGET_SPECIFICATION.md | Human gates, batch approval, reservations and usage ledger |
| ASSET_STORAGE_SPECIFICATION.md | Asset registry, immutable files, verification, backup and portability |
| PROVIDER_INTEGRATION_SPECIFICATION.md | Capability discovery, generation adapter, jobs and provider terms |
| CREATIVE_TOOL_INTEGRATION.md | Native C++ engine audit/adapter and optional DCC/asset-tool integration |
| AGENT_EXECUTION_SPECIFICATION.md | WorkBuddy delegation, roles, permissions and task envelopes |
| WORKSPACE_UX_SPECIFICATION.md | Navigation, project workspace, review and approval UX |
| SECURITY_PRIVACY_SPECIFICATION.md | Authentication, authorisation, secrets, file security and privacy |
| OPERATIONS_SPECIFICATION.md | Environments, deployment, backup, restore and observability |
| TESTING_ACCEPTANCE_SPECIFICATION.md | Test layers, invariants and phase acceptance |

| AURORA_DIRECTING_SYSTEM.md (architecture) | Asset-based animation directing, native C++ scene production and rendering; optional DCC |
| agents/aurora/SKILL.md | Reusable Codex directing skill and operating constitution |\n| agents/aurora/references/DIRECTOR_GUIDE.md | Shot grammar, cinematography, performance and shot-card template |\n| agents/aurora/references/EPISODE_BLUEPRINTS.md | 25-minute episode profile, sequence planning and runtime validation |\n| agents/aurora/references/ANIMATION_AND_LIP_SYNC.md | Asset readiness, animation workflow, rig checks and dialogue sync |\n| agents/aurora/references/REVIEW_AND_QC.md | Evidence-based creative/technical review and delivery QC |

## Authority

Studio Core PostgreSQL is authoritative for workflow, permissions, approvals, budgets and relationships. Registered immutable asset versions are authoritative for media lineage. Portable manifests and append-only task logs are recovery evidence, not competing databases. Provider and creative-tool state is external evidence.

Conflicts must be surfaced and resolved; never silently choose the more permissive interpretation.

## Decisions still requiring environment validation

Runtime/language, WorkBuddy invocation mechanism, local versus managed PostgreSQL, initial asset-creation tools, native C++ engine source/build/runtime and optional pinned DCC versions, storage vendor, and UI technology remain open. AI video-generation providers are explicitly out of scope. No API, model ID, price, credential, or native tool capability may be invented.

A specification is not implementation evidence. Mark a capability operational only after code, tests and an end-to-end demonstration exist.

| AURORA_DIRECTING_SYSTEM.md (architecture) | Dual-mode 3D, AI-generated and hybrid cinematic directing |
| agents/aurora/SKILL.md | Reusable Codex directing skill and operating constitution |
