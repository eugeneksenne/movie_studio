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

## Architecture and directing references

| Reference | Scope |
|---|---|
| ../architecture/AURORA_DIRECTING_SYSTEM.md | Asset-based animation directing, native C++ scene production and rendering; optional DCC |
| ../architecture/ENGINE_EVOLUTION_DECISION.md | Preserve and evolve the working native C++ animation engine |
| ../architecture/CPP_3D_STYLES_INTEGRATION.md | Selective, licence-aware use of external C++ style/shot references |
| ../architecture/JUST_ADD_Z_INTEGRATION.md | Optional character preparation, rigging, motion diagnostics and native-engine asset handoff |
| ../architecture/CODE_FRAMES_ANIME_SCENES_INTEGRATION.md | Optional painterly anime environment techniques and isolated Remotion 2D/2.5D shot evaluation |
| ../../agents/aurora/SKILL.md | Reusable AURORA directing skill and operating constitution |
| ../../agents/aurora/references/DIRECTOR_GUIDE.md | Shot grammar, cinematography, performance and shot-card template |
| ../../agents/aurora/references/EPISODE_BLUEPRINTS.md | Episode structure, sequence planning and runtime validation |
| ../../agents/aurora/references/ANIMATION_AND_LIP_SYNC.md | Asset readiness, animation workflow, rig checks and dialogue sync |
| ../../agents/aurora/references/REVIEW_AND_QC.md | Evidence-based creative/technical review and delivery QC |
| ../../agents/aurora/references/CPP_3D_STYLES_PLAYBOOK.md | AURORA workflow for discovering, adapting and validating C++ style techniques |
| ../../agents/aurora/references/JUST_ADD_Z_CHARACTER_PIPELINE.md | AURORA workflow for optional character modelling, rigging, retargeting and motion QC |
| ../../agents/aurora/references/CODE_FRAMES_ANIME_SCENES_PLAYBOOK.md | AURORA workflow for painterly landscape design, procedural wind and Remotion shot review |

## Authority

Studio Core PostgreSQL is authoritative for workflow, permissions, approvals, budgets and relationships. Registered immutable asset versions are authoritative for media lineage. Portable manifests and append-only task logs are recovery evidence, not competing databases. Provider and creative-tool state is external evidence.

Conflicts must be surfaced and resolved; never silently choose the more permissive interpretation.

## Decisions still requiring environment validation

Runtime/language, WorkBuddy invocation mechanism, local versus managed PostgreSQL, initial asset-creation tools, native C++ engine source/build/runtime and optional pinned DCC versions, storage vendor, and UI technology remain open. AI video-generation providers are explicitly out of scope. No API, model ID, price, credential, or native tool capability may be invented.

A specification is not implementation evidence. Mark a capability operational only after code, tests and an end-to-end demonstration exist.


### Production direction and continuity

- [../architecture/PRODUCTION_DIRECTION_AND_CONTINUITY.md](../architecture/PRODUCTION_DIRECTION_AND_CONTINUITY.md) — specialist routing, shot production records, asset identity/versioning, independent review, continuity dependency graph, checkpoint/resume and acceptance tests.
- [../../agents/aurora/references/PRODUCTION_DIRECTION_AND_CONTINUITY.md](../../agents/aurora/references/PRODUCTION_DIRECTION_AND_CONTINUITY.md) — operational AURORA playbook for specialist handoffs, shot-to-render workflow, continuity, review and recovery.
