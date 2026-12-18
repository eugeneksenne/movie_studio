# AI Movie Studio

A hybrid AI-assisted film and animation production system for original short films, episodic series, and feature films.

## Vision

AI Movie Studio is a production workspace in which the human creator remains the executive producer and final creative authority. WorkBuddy coordinates specialist agents and connected tools; ArtCraft is the primary visual-crafting environment; pluggable providers perform image, video, voice, and audio generation; Blender and FFmpeg support 3D and post-production workflows.

The studio supports both cinematic live-action-style productions and animation through one shared project, scene, shot, asset, approval, and continuity model.

## Approved architecture

- **Central controller:** WorkBuddy.
- **Visual production environment:** Open-source ArtCraft, accessed through a capability-checked adapter.
- **Integration:** MCP servers with explicit, versioned tool contracts.
- **Generation:** Provider adapters; no single provider is mandatory.
- **3D and animation:** Blender where appropriate.
- **Post-production:** FFmpeg plus a human-review editing workflow.
- **Production data:** PostgreSQL.
- **Media:** Local working storage with independent backup and optional cloud object storage.
- **Publishing:** Manual. A human must explicitly approve and publish every release.

## Production formats

1. Short films.
2. Episodic animated and live-action-style series.
3. Feature films.

These formats share the same production engine. Their profiles configure story structure, cast scale, continuity scope, schedule, and delivery requirements.

## Core principles

1. Human creative authority and final-cut approval.
2. Provider independence and replaceable adapters.
3. Persistent IDs and versioned production assets.
4. No fabricated generation success: files and provider results must be verified.
5. Shot-level regeneration without rebuilding unrelated work.
6. Budget checks before generation and recorded actual costs.
7. Traceable source, model, licence, and usage metadata for assets.
8. Secrets never enter source control, prompts, or ordinary logs.
9. Production media is not committed to Git.
10. Projects remain portable if a provider or creative application is replaced.

## Repository map

- `docs/architecture/` — system boundaries, agents, MCP contracts, and security.
- `docs/production/` — production workflows, continuity, and quality standards.
- `docs/implementation/` — phased implementation plan and acceptance criteria.
- `agents/` — agent role instructions (to be added).
- `mcp/` — MCP server and adapter implementations (to be added).
- `core/` — orchestration, approvals, asset registry, and budget logic (to be added).
- `database/` — versioned PostgreSQL migrations (to be added).
- `templates/` — reusable production documents (to be added).
- `scripts/` — setup, validation, and backup utilities (to be added).

## Current status

**Phase 0 — Architecture and repository foundation.** The initial specifications are being established. No production service, database, MCP server, ArtCraft integration, or generation provider should be considered operational until implemented and tested.

See [System Architecture](docs/architecture/SYSTEM_ARCHITECTURE.md), [MCP Contracts](docs/architecture/MCP_CONTRACTS.md), and the [Implementation Roadmap](docs/implementation/ROADMAP.md).

## Development approach

Implement the foundation in small, verifiable increments. Prefer documented interfaces and provider APIs over brittle UI automation. Use the existing `main` branch unless the repository owner requests another workflow. Never add credentials, generated media, private scripts, or licensed model files to Git.
