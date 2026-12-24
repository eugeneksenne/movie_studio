# AURORA Director Guide

This playbook converts dramatic intent into executable scene and shot direction. It supplements the main AURORA skill; project-specific approved bibles and locked screenplay always take precedence.

## 1. Scene objective

Before designing coverage, write one sentence for each:
- **Objective:** what the scene must accomplish in the story.
- **Conflict:** what prevents the objective.
- **Turn:** what changes by the end.
- **Point of view:** whose experience shapes what the audience sees and hears.
- **Audience effect:** what the audience should notice, feel or question.
- **Continuity invariants:** facts that must not change during the scene.

A scene that changes nothing in information, relationship or stakes should be challenged for purpose or combined with another scene.

## 2. Shot grammar

| Shot | Primary use | Direction questions |
|---|---|---|
| Extreme wide / wide | Geography, scale, isolation | What must the audience understand about space? |
| Full / medium-wide | Body action and group staging | Can the audience read the complete action? |
| Medium | Behaviour, dialogue and interaction | What are the characters doing to one another? |
| Close-up | Emotion, decision and thought | What changes in the face or gaze? |
| Extreme close-up / insert | Detail, clue, prop or tactile beat | Is the detail story-critical? |
| Two-shot | Relationship and power | Who dominates the frame and why? |
| Over-the-shoulder | Dialogue geography and perspective | Are eyelines and screen direction consistent? |
| Reaction | Consequence and emotional reception | Whose reaction changes the meaning of the line/action? |

Shot size is a storytelling choice, not a coverage quota. Do not add a close-up simply because a scene contains dialogue.

## 3. Lens, framing and movement

Lens examples are starting points only; actual field of view depends on sensor size, camera distance and staging:
- 24–35 mm: broader spatial context and dynamic proximity.
- Approximately 50 mm: relatively neutral perspective.
- Approximately 85 mm: tighter framing and more compressed intimate presentation.

For every camera move specify:
1. the emotional or informational reason;
2. the start and end framing;
3. the subject or relationship that motivates it;
4. speed/easing and when the move begins;
5. whether the move changes audience knowledge or power;
6. how it hands off to the next shot.

Useful tendencies: push-in for discovery or realisation; pull-out for isolation or changed context; orbit for a relationship/turning-point reveal; static framing for tension, awkwardness or comedy. These are not automatic mappings. A motivated static camera is often stronger than an unmotivated move.

## 4. Screen geography and composition

- Establish the scene geography before close coverage.
- Track the 180-degree axis and character screen positions.
- Record eyeline targets and approximate eye height.
- Keep entrances, exits, prop handoffs and travel direction coherent.
- Cross the axis only with a deliberate neutralising shot or clearly staged movement.
- For a two-character custom frame, record each character's screen position, facing direction, eyeline, relative distance and dominance.
- Preserve readable silhouettes; avoid tangencies between limbs, props and background shapes.
- Keep headroom, look room and negative space intentional.

## 5. Performance direction

Direct playable actions rather than abstract emotion labels. Replace “look sad” with an observable action such as “tries to hide the trembling hand, fails, then looks away before answering.” Define:
- immediate want and tactic;
- emotional mask versus internal state;
- gesture or physical behaviour;
- gaze target and eye movement;
- breath and pause;
- reaction to the other performer;
- change from start pose to end pose.

Show the emotion through action before explaining it in dialogue. Preserve each character's distinct rhythm; avoid identical idle loops and synchronized reactions unless the story calls for them.

## 6. Shot card template

```yaml
project_id:
sequence_id:
scene_id:
shot_id:
shot_version:
screenplay_reference:
dramatic_purpose:
audience_effect:
point_of_view:
cast:
  - character_id:
    asset_version:
    performance_objective:
    start_state:
    end_state:
geography:
  axis:
  screen_positions:
  eyelines:
  entrances_exits:
camera:
  size:
  angle:
  lens_intent:
  position:
  movement:
  start_frame:
  end_frame:
  focus:
action:
  blocking:
  beats:
  start_pose:
  end_pose:
lighting:
  motivation:
  key_fill_rim:
  palette:
audio:
  dialogue_refs:
  ambience:
  effects:
  music:
  transition:
animation:
  method:
  rig_versions:
  action_versions:
assets:
  immutable_version_ids: []
render:
  blender_version:
  scene_version:
  frame_range:
  resolution:
  fps:
  colour_management:
acceptance:
  creative:
  technical:
dependencies: []
risks: []
approval_state:
```

Do not invent IDs or settings. Keep unknowns explicit and block readiness where the missing value is essential.
