# Review and Quality-Control Playbook

## 1. Review principle

A contact sheet is useful for composition, framing and visual continuity, but it cannot establish motion quality, timing, facial performance, lip sync, audio quality or edit rhythm. Watch every sequence in motion with sound before recommending acceptance.

Separate:
- **objective defects:** missing frames, clipping, sliding feet, broken rig, flicker, missing textures, lip-sync offset, audio dropout, wrong frame rate;
- **creative notes:** unclear motivation, weak reaction, poor comedic timing, confusing composition, unearned camera movement or emotional beat that does not land.

Every note should identify evidence and a practical correction.

## 2. 1–5 creative and technical rubric

Score each applicable category from 1 to 5. A score below 4 requires a revision recommendation or an explicitly documented human-approved exception.

| Category | Review question |
|---|---|
| Story | Is the beat clear, motivated and necessary? |
| Acting | Are intention, emotion, gaze and reactions readable? |
| Composition | Does framing guide attention and preserve clear silhouettes? |
| Continuity | Are identity, geography, screen direction, props and state consistent? |
| Lighting | Does lighting support mood, readability and scene continuity? |
| Motion | Are timing, weight, arcs, contacts and follow-through convincing? |
| Technical | Are frames, assets, rig, render and audio technically sound? |

A numeric score does not replace evidence or human judgement. Do not average away a critical failure.

## 3. Technical checklist

### Image and render
- missing, duplicate, corrupt or misnumbered frames;
- flicker, exposure jumps, noise, aliasing and inconsistent motion blur;
- missing textures, broken materials, wrong colour management;
- camera clipping, object clipping, unwanted intersections and edge tangencies;
- warped faces, joint collapse, skinning artifacts and broken silhouettes;
- inconsistent resolution, frame rate, aspect ratio or colour space.

### Animation
- foot sliding, floating, penetration and ungrounded contact;
- abrupt pose pops, mechanical easing and unmotivated motion;
- incorrect root motion, scale, facing or screen direction;
- eye-line errors, frozen expressions and synchronized idle motion;
- missing anticipation, arcs, overlap or follow-through;
- discontinuous pose/action across cuts.

### Dialogue and sound
- lip-sync timing errors and incorrect mouth-shape mapping;
- dialogue clipped at shot boundaries or mismatched to the approved take;
- inconsistent voice identity, loudness or room tone;
- missing/duplicated ambience, effects or music;
- clipping, distortion, silence, phase issues and audio/video drift.

### Editorial
- unclear geography or axis crossing;
- jump cuts that are not motivated;
- repeated information or redundant coverage;
- missing reaction or action consequence;
- poor pacing, transition mismatch or broken scene rhythm.

## 4. Evidence and severity

Each finding should contain:
- finding ID and category;
- asset/scene/shot/take version;
- timecode and frame range where applicable;
- severity: blocker, major, minor or note;
- expected result and observed result;
- evidence source and confidence;
- smallest practical corrective action;
- affected dependencies and re-render scope.

Do not report a defect without evidence or mark a subjective preference as an objective failure.

## 5. Sequence acceptance

Before recommending acceptance:
1. Watch the entire sequence with sound at normal speed.
2. Review representative shots individually and inspect problem frames at full resolution.
3. Compare against approved screenplay, shot intent, character designs and continuity constraints.
4. Check technical media metadata and full frame sequence integrity.
5. Confirm dialogue, lip sync, ambience, effects and music.
6. Confirm all used assets and source audio have rights/provenance records.
7. Record score, findings, confidence, exceptions and human decision.

## 6. Delivery verification

A deliverable is not complete merely because an MP4 exists. Verify:
- source Blender scene and exact version;
- asset/rig/action dependencies and immutable IDs;
- rendered image sequence count and checksums;
- encoded file can be decoded/probed;
- frame rate, dimensions, aspect ratio and colour properties;
- audio stream presence, duration, sample rate and sync;
- credits and licence records;
- final output registration and audit references.

Preserve previous takes and renders. Corrections create new versions and only the affected dependencies should be rebuilt where practical.
