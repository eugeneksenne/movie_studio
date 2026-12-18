# Luma — Character Model Sheet Specification

**Asset ID:** CHAR-LUMA  
**Document status:** VISUAL BASELINE EXTRACTED — TECHNICAL VIEWS PENDING  
**Character profile:** [Narrative character profile](../../../../CHARACTER_LUMA.md)  
**Visual authority:** *The Chaos Crew Character Lineup* — accepted reference board in the project Library.  
**Asset state:** APPROVED visual direction; not yet a production-ready 3D model or final technical turnaround.

## 1. Character identity

**Board title:** Luma — The Magical Guide  
**Story role:** Calm, mysterious guide with dry humour and deeper knowledge of Heartline. Learns to trust the others with the truth.

## 2. Locked appearance extracted from the accepted board

- **Species/read:** Tiny, luminous blue/turquoise magical sprite. Luma is the smallest, lightest and most ethereal member of the lineup.
- **Silhouette:** Petite floating body with a large expressive head, small torso and delicate limbs. The silhouette is defined by the glowing body, delicate wing forms and fine antenna-like tendrils.
- **Body/light:** Translucent-looking cyan/turquoise body with a bright inner glow and luminous edge highlights. Preserve a readable body core; do not render Luma as only a featureless light orb.
- **Head and face:** Large sparkling eyes, small friendly mouth and expressive brows/eye shapes. The face must remain clearly readable through the glow.
- **Antennae/tendrils:** Fine curved luminous tendrils extending from the head. Keep their delicate, curling character and avoid making them heavy horns or solid hair.
- **Wings:** Two pairs of delicate translucent, butterfly-like wing forms are visible in the hero design. Preserve the paired, airy silhouette and their cyan/blue luminous edges. Exact articulation and wing attachment need a technical view.
- **Palette direction:** Bright cyan and turquoise body, lighter icy-blue highlights, deeper blue edge accents and restrained violet/purple accents visible in the concept palette. Exact numeric values and emission levels remain pending.
- **Material direction:** Semi-translucent magical surface with controlled emission; translucent wings with subtle gradients and edge glow. Avoid bloom so strong that facial features disappear.
- **Pose/personality read:** Floating, open, joyful and welcoming. Movement should feel light and graceful, with dry-humour timing expressed through pauses and precise reactions.

## 3. Design invariants

1. Preserve the tiny luminous cyan/turquoise sprite identity.
2. Preserve the large readable eyes and small expressive face.
3. Keep the delicate curved antennae/tendrils.
4. Preserve the paired translucent wing silhouette; do not remove wings or turn them into a solid cape.
5. Keep the body readable against both bright and dark backgrounds; glow must not erase shape.
6. Do not add clothing, heavy armour or mechanical accessories not present in the accepted hero design.
7. Effects may vary in intensity by scene, but the underlying body colour, wing form and face must remain recognisable.

## 4. Model-sheet deliverables

| Deliverable | Required specification | Status |
|---|---|---|
| Hero three-quarter | Match accepted board's luminous sprite | Visual baseline extracted |
| Front / side / back | Resolve body volume, wing pairs, attachment points and tendril roots | To draw and approve |
| Opposite three-quarter | Verify wing layering and glow consistency | To draw |
| Expression sheet | Neutral, serene, amused, knowing, worried, startled, determined, sad, delighted | To draw |
| Mouth shapes | Small readable phoneme set; retain face legibility at small scale | To draw |
| Pose sheet | Hover, drift, quick dart, gentle landing/hover-stop, guiding gesture, protective glow | To draw |
| Scale chart | Show Luma's small physical size beside all four companions | To establish |
| Palette/material chart | Numeric body/wing colours, emission and transparency ranges | To approve |
| Construction sheet | Sprite body, wing rig, tendril controls, emission layers and compositing limits | To document |

## 5. Rig and animation notes

- Wings need paired articulation and subtle flutter; avoid chaotic motion that competes with dialogue.
- Tendrils require delicate secondary motion and must remain individually readable.
- Hovering should use controlled drift and easing, not constant random bobbing.
- Emission and bloom must be exposure-safe; retain eye, mouth and silhouette detail.
- Prepare separate controls for body glow, wing translucency and edge light.
- Ensure Luma remains visible and readable over bright sky, foliage, crystal light and dark interiors.

## 6. Continuity / approval checklist

- [ ] Hero model matches the accepted board.
- [ ] Body remains cyan/turquoise and recognisably translucent/luminous.
- [ ] Face stays readable at intended shot sizes.
- [ ] Wing count, pairing, shape and attachment are consistent.
- [ ] Antennae/tendrils preserve their curved silhouette.
- [ ] Glow does not bloom away the silhouette or facial detail.
- [ ] Front, side, back and three-quarter views describe one model.
- [ ] Numeric palette, transparency and emission values are approved.
- [ ] Creative approval is separate from rig/technical validation.

## 7. Version record

| Version | State | Change |
|---|---|---|
| v0.1 | Brief | Requirements created; visual extraction pending |
| v0.2 | Visual baseline extracted | Accepted hero appearance and design invariants transcribed; turnaround artwork and numeric palette remain pending |

**Important:** The promotional board does not fully expose wing anatomy or rear construction. Those details must be resolved in a turnaround and reviewed; do not claim a final production rig from the hero image alone.
