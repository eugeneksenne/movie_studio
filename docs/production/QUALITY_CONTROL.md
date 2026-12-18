# Production Quality Control

**Status:** Required release gate.

## 1. Review layers

### Creative review
- Story beat is understandable.
- Performance and emotion fit the screenplay.
- Shot contributes to scene pacing.
- Visual style is coherent.

### Continuity review
- Character identity and wardrobe match.
- Location, props, lighting, and screen direction are coherent.
- Dialogue and voice identity match the scene.
- Story-state changes are intentional.

### Media integrity review
- File exists and is readable.
- Duration, frame rate, resolution, aspect ratio, and codec are recorded.
- Audio streams and channel layout are valid.
- File size and checksum are recorded.
- No accidental truncation or corrupt output.

### Audio review
- Dialogue is intelligible.
- Levels are consistent.
- Clipping, noise, sync, and unwanted silence are checked.
- Music and sound-effect rights are documented.

### Delivery review
- Correct master format and aspect ratio.
- Captions and subtitles are checked.
- Credits and required attributions are present.
- Thumbnail and metadata are prepared.
- Rights/provenance review is complete.

## 2. Severity

- **Blocker:** Corrupt media, missing rights clearance, wrong project/scene, prohibited or unapproved content, or missing required approval. Release is blocked.
- **Major:** Material continuity, dialogue, sync, or visual defect. Must be fixed or explicitly waived by the authorised human.
- **Minor:** Non-critical polish issue. May be accepted with a recorded note.

## 3. Shot review states

`pending -> review -> approved | rejected | needs_revision`

A rejected take remains in history. A revised take receives a new ID and review.

## 4. Final master checklist

- [ ] Final cut approved by human producer.
- [ ] All critical and major QC findings resolved or explicitly waived.
- [ ] Video and audio streams verified.
- [ ] Captions/subtitles reviewed.
- [ ] Credits and attributions reviewed.
- [ ] Asset provenance and commercial-use status reviewed.
- [ ] Master checksum and technical metadata recorded.
- [ ] Distribution package prepared.
- [ ] Manual publishing performed by the human producer.

## 5. No false completion

A render command completing is not enough. The output must be reopened or probed, checked for expected streams and duration, and registered with a checksum before it can be marked as a verified master.
