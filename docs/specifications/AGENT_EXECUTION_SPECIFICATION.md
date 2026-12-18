# Agent Execution and WorkBuddy Delegation Specification

Status: Target operating contract.

## Control hierarchy

Human producer/director -> WorkBuddy orchestrator -> Studio Core -> specialist tasks and adapters. WorkBuddy coordinates but cannot bypass Studio Core. Specialist agents are bounded task workers, not authorities over project state or approvals.

## Roles

Executive Producer assistant (scope/schedule/budget); Creative Director (brief/tone/visual direction); Screenwriter and Story Editor (story/revisions); Director (scene/shot plan); Character Designer and Art Director (bibles/references); Cinematographer (framing/camera/light); Animation Director (performance/motion/rigging); Video Supervisor (provider/batch/job monitoring); Sound Director (dialogue/music/ambience/effects); Film Editor (timeline/pacing); Quality Controller (independent checks); Distribution Manager (release preparation only).

Initially these are role prompts/configurations invoked by WorkBuddy, not permanently running services.

## Task envelope

Every task includes task/project/parent correlation IDs, role and instruction version, objective, allowed operations, approved source/version IDs, output schema, deadline, budget/tool constraints, approval gates and prohibited actions.

## Result envelope

Return task ID; status completed, needs_approval, blocked or failed; summary; output entity/version IDs; assumptions/warnings/unresolved questions; estimated/actual cost when applicable; approval request ID; tool/audit correlation references. Never claim success before persistence and verification.

## Permissions and context

Agents default read-only. Write permissions are explicitly scoped. Generation requires batch approval and reservation. Locked artefacts cannot be edited in place. Agents cannot approve their own work, impersonate a human, access unrestricted shell/SQL/filesystem, or publish externally. WorkBuddy assembles only relevant approved bible excerpts, locked screenplay, scene/shot context, exact references and constraints; context packages are versioned and auditable.

## Conflicts and quality

Conflicting agent output is not silently merged. Identify source versions, describe impact, propose revision and request human resolution when required. Validate structured output; reject missing IDs, invented references, unsupported model claims, fabricated costs, unapproved changes and incomplete deliverables. Independent QC is required for critical outputs.
