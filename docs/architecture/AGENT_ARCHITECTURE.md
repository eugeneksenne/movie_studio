# Agent Architecture

**Status:** Target design; agent implementations pending.

## 1. Operating model

Use a central Director/Orchestrator role coordinated by WorkBuddy. Specialist roles are initially logical agents invoked for bounded tasks, not independent always-on services. This reduces cost, duplicated context, and conflicting decisions.

Every agent receives:
- Project and task IDs.
- Relevant approved project-bible excerpts.
- Its role and allowed actions.
- Required output schema.
- Budget and deadline constraints.
- Approval requirements.
- Explicit prohibited actions.

## 2. Agent roles

| Role | Responsibility | Typical output |
|---|---|---|
| Executive Producer | Scope, schedule, budget, approvals | Production plan |
| Creative Director | Creative intent and style consistency | Creative brief |
| Screenwriter | Story, screenplay, dialogue | Versioned screenplay |
| Story Editor | Structure, pacing, character arcs | Script notes |
| Casting / Character Designer | Character identity and voice requirements | Character bible |
| Art Director | Visual language, sets, props, locations | Art bible and references |
| Cinematographer | Shot design, framing, camera movement | Shot specifications |
| Animation Director | Performance, motion, rigging requirements | Animation brief |
| Video Supervisor | Generation, take review, retry coordination | Verified takes |
| Sound Director | Dialogue, ambience, effects, music requirements | Audio plan |
| Film Editor | Assembly, pacing, transitions | Timeline and edit notes |
| Quality Controller | Continuity and technical checks | QC report |
| Distribution Manager | Metadata, captions, thumbnails, release package | Distribution package |

## 3. Delegation rules

- The orchestrator owns task assignment and dependency ordering.
- Specialist agents may recommend changes but cannot silently alter locked artefacts.
- Agents cannot approve their own final deliverables where independent review is required.
- An agent must return blockers rather than invent missing source information.
- Generation agents may create candidate takes only within an approved budget envelope.
- Distribution agents may prepare release materials but cannot publish.

## 4. Common agent response envelope

Every agent task should return a structured result with:
- `task_id`
- `project_id`
- `agent_role`
- `status`: completed, needs_approval, blocked, or failed
- `summary`
- `outputs`: IDs of created or updated records
- `assumptions`
- `warnings`
- `estimated_cost` and `actual_cost`, when applicable
- `approval_request_id`, when applicable

## 5. Common studio constitution

1. Never claim an asset exists until it has been verified.
2. Retrieve the latest approved project bible before creative production.
3. Respect locked screenplay and approved references.
4. Preserve previous versions and rejected takes.
5. Respect budget, provider, rights, and content constraints.
6. Record material decisions and tool actions.
7. Escalate ambiguity, missing references, or conflicting instructions.
8. Never publish or distribute externally.
9. Do not expose credentials in prompts, logs, or outputs.
10. Prefer reusable, portable artefacts over provider-specific state.

## 6. Approval boundaries

Human approval is required for:
- Project premise and creative direction.
- Locked screenplay.
- Principal character identity and voice.
- Core visual style and production bible.
- Material screenplay or continuity changes.
- Final cut and release package.
- Any publishing action.

Routine technical work can proceed under previously approved instructions and spending limits.

## AURORA integration

AURORA is a bounded Director capability invoked by WorkBuddy, not a second orchestrator. It synthesises the Story Director, Character/Performance Director, Art Director, Cinematographer, Animation Director, Lighting Director, Sound Director, Editor and Continuity/QC roles. It supports 3D, AI-generated and hybrid shot methods, and returns structured, versioned directing artefacts. Blender and generation providers remain replaceable adapters. See [AURORA Directing System](AURORA_DIRECTING_SYSTEM.md) and the reusable skill at [agents/aurora/SKILL.md](../../agents/aurora/SKILL.md).
