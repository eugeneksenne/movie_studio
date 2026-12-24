# Animation and Lip-Sync Playbook

## 1. Asset readiness before animation

A character is not production-ready because a mesh opens in Blender. Confirm:
- stable asset ID and immutable version;
- scale, orientation, origin and character facing convention;
- clean topology and normals;
- UVs, material slots and texture dependencies;
- armature, bone naming, hierarchy and control-rig documentation;
- skin weights and deformation around shoulders, elbows, hips, knees, wrists, neck and face;
- facial controls/morph targets required by the performance;
- animation actions, frame rate and root-motion convention;
- licence, source and reference provenance.

A static mesh without a usable rig/action is an asset-preparation task, not an animation-ready character.

## 2. Blocking-to-polish workflow

1. **Reference and intent:** define the action, emotional objective, physical constraints and timing.
2. **Key poses:** establish readable start, contact, accent and end poses. Check silhouettes and line of action.
3. **Breakdowns:** define arcs, weight shifts, anticipation, overlap and transitions between keys.
4. **Timing and spacing:** adjust holds, acceleration, deceleration and impact. Use stepped/blocking interpolation while judging poses.
5. **Spline and polish:** refine arcs, overlap, secondary action, eye direction, facial acting and subtle corrections.
6. **Integration:** test against camera, set, props, ground plane, lighting and dialogue.
7. **QC:** inspect full motion at playback speed and frame-by-frame around contacts and deformations.

## 3. Performance principles

- Anticipation prepares the audience for the action.
- Clear silhouettes and staging make the action readable.
- Arcs and weight shifts help movement feel intentional.
- Follow-through and overlap prevent the whole body from moving as one rigid unit.
- Squash and stretch may support stylised impact but must preserve character identity and design rules.
- Eyes often lead a head turn; the head often leads the torso.
- Add thinking pauses and reaction beats.
- Avoid constant floating, foot sliding, mechanical easing, unmotivated secondary motion and identical timing across characters.
- Contact with floors, furniture and props must feel grounded and maintain believable pressure.

## 4. Rig and deformation checks

Test extreme but plausible poses before production:
- shoulder lift and arm reach;
- elbow and wrist rotation;
- hip rotation, crouch and stride;
- knee bend and foot plant;
- spine twist and bend;
- neck/head rotation;
- facial expressions and jaw opening;
- hand contact and prop grip.

Record known rig limitations and shot-specific workarounds. A workaround must not silently alter the canonical rig.

## 5. Dialogue and lip sync

Rhubarb Lip Sync is an optional tool, not an assumed dependency. Verify its installation and version before use.

Workflow:
1. Lock the dialogue take and preserve the source WAV.
2. Generate timestamped mouth-cue data (for example TSV) from that WAV.
3. Map tool cue labels to the actual character rig's documented mouth controls or morph targets.
4. Apply cues on the correct scene frame rate and audio timebase.
5. Review plosives, closed-mouth consonants, vowels, pauses, breaths and emotional emphasis.
6. Edit timing manually where the tool misreads speech.
7. Animate jaw, cheeks, brows, eyes and head performance in addition to mouth shapes.
8. Watch the shot with sound at normal speed, then inspect close timing around difficult syllables.
9. Register the source audio, cue file, mapping version and resulting animation take.

A reference rig may expose mouth_A through mouth_H, mouth_X and blink shapes, but names are not universal. The actual rig definition is authoritative. If the rig lacks the necessary controls, report that lip sync cannot yet be completed; do not claim a static mouth is synced.

## 6. Motion and continuity

- Track root position, facing direction, foot contacts, prop grip, object handoff and pose handoff between shots.
- Ensure the outgoing pose/action of one shot can plausibly connect to the incoming state of the next.
- Keep animation frame ranges and action versions explicit.
- Record whether travel comes from root motion, in-place motion plus scene translation, or a documented hybrid. Never assume an object transform moves a character whose travel is baked into an action.
- Check collisions, penetration, sliding, clipping, joint collapse and unintended intersections.

## 7. Render preparation

Before final rendering verify rig versions, action versions, scene dependencies, frame range, sampling, motion blur, render engine, colour management, output naming and disk estimate. Render a representative test shot and inspect actual quality and render time before approving the full batch.
