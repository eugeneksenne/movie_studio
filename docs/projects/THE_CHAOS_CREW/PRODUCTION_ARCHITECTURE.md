# THE CHAOS CREW — Production Architecture

**Document version:** 1.0  
**Status:** Approved workflow direction; integrations and runtime not yet verified  
**Project ID:** CHAOS-CREW-001  
**Creative authority:** Human executive producer

## 1. Purpose

Define a hybrid production system for creating one continuous animated feature from controlled, reviewable shots. The system combines AI-assisted visual development and video generation with deterministic 3D production, editorial assembly and human creative approval.

The eight connected episodes/chapters remain parts of one feature film. The pipeline must preserve character identity, world geography, props, screen direction, performance, lighting and story continuity across all scenes.

This document records the intended architecture. It does not claim that any provider integration, MCP connector, automation, subscription entitlement or production runtime is installed or operational.

## 2. Production roles

| System | Primary responsibility | Appropriate use | Not its authority |
|---|---|---|---|
| WorkBuddy | Orchestration and production tracking | Coordinate briefs, shot manifests, asset versions, review gates, task status and hand-offs | Does not approve creative changes or spend credits without approval |
| ArtCraft | Visual development and asset exploration | Concept images, reference editing, visual composition, image/video/3D exploration where supported | Not the canonical source of character design unless a resulting version is approved |
| Google Flow | AI-assisted filmmaking and shot generation | Generate image/video shots from text, ingredients/references and frames; iterate and sequence clips using supported Flow features | Not a guarantee of frame-accurate continuity, final feature assembly or approved character canon |
| Blender + MCP | Deterministic 3D scene and animation control | Reusable models, rigs, environments, blocking, camera, lighting, animation, render and interchange | MCP is not trusted by default; generated code must run in an isolated, controlled environment |
| FilmCraft / FFmpeg | Editorial and finishing | Assemble approved shots, dialogue, music, effects, titles, mixes, exports and technical QC | No final cut or publication without explicit approval |
| Dedicated media storage | Heavy production files | Native project files, models, rigs, caches, audio sessions, generated clips, renders and masters | Not a substitute for asset register, versioning or backup |

Tools may overlap. Choose the simplest tool that satisfies the shot's continuity and quality requirements; do not force every shot through every system.

## 3. Authority and source of truth

1. The approved story treatment, character bible, individual character profiles, world bible and approved asset versions are creative authority.
2. The accepted five-character hero lineup remains the visual baseline. The five v0.2 model-sheet briefs document visible attributes; they are not finished orthographic production sheets.
3. An AI-generated image or clip is a candidate result until reviewed and assigned an asset ID/version and approval state.
4. A prompt is not a substitute for a reference asset. Every recurring character and story-critical location/prop must cite its approved asset IDs and versions.
5. Never allow a generated result to silently redefine character anatomy, silhouette, palette, accessories, scale, personality or story canon.
6. Record approved exceptions as intentional versioned changes.

## 4. Shot-first hybrid workflow

### Stage A — Creative preparation
- Start from an approved screenplay scene and storyboard.
- Break the scene into a shot list with shot IDs, duration targets, framing, camera movement, action, dialogue, sound, location, time of day and continuity notes.
- Identify required character, environment, prop and effect asset IDs.
- Mark unresolved creative questions before production.

### Stage B — Visual development
- Use ArtCraft and/or image-generation tools for concepts, composition tests, moodboards and visual references.
- Label exploratory results CONCEPT.
- Compare every character result with its accepted reference and model-sheet brief.
- Human review is required before an exploratory design becomes an approved reference.

### Stage C — Scene blocking and deterministic assets
- Use Blender for reusable 3D assets, set blockouts, scale, screen geography, camera and repeatable actions when these controls matter.
- Prefer reusable character rigs and environment assets over regenerating a character independently for every shot.
- Validate models, rigs, materials, animation and scene files before marking an asset PRODUCTION_READY.
- Use Blender MCP only after connector provenance, permissions and isolation have been reviewed.

### Stage D — AI shot generation
- Use Google Flow for shots where generated performance, atmosphere, camera motion or rapid visual iteration is appropriate.
- Use approved character/location/prop references as ingredients or frames when supported by the selected model.
- Keep each request focused on one clear action and camera intention.
- Record provider, project, model name/version, settings, aspect ratio, duration, reference asset IDs, prompt version, credit estimate and result ID.
- Check the active model's supported features and credit quote in Flow before each chargeable request.
- Treat every result as a candidate; review identity, anatomy, movement, camera, lighting, continuity, dialogue/audio and unwanted artefacts.
- If Flow cannot maintain required continuity, use a controlled Blender shot or revise the shot design rather than accepting a visibly inconsistent result.

### Stage E — Editorial and finishing
- Ingest only reviewed shot versions into the edit.
- Assemble the scene in FilmCraft where its current capabilities are suitable, or use FFmpeg and a conventional editor for repeatable finishing.
- Maintain edit decision lists, source clip IDs, audio references, frame rate, resolution, aspect ratio, colour settings and export version.
- Perform picture, sound, subtitle, continuity and technical quality checks.

### Stage F — Review and approval
- Present scene cuts for human review.
- Record notes against exact shot IDs and versions.
- Revisions create new versions; do not overwrite approved source files.
- Final feature lock, master export and publishing each require separate explicit approval.

## 5. Google Flow operating notes

Google Flow's documented workflow supports text-to-video, frames-to-video, ingredients/references-to-video and video editing, with features depending on the active model, subscription and region. Its SceneBuilder can arrange, trim, preview and download sequences of clips. These capabilities make Flow useful for shot creation and rough scene sequencing, not a replacement for a complete feature-film production and archival pipeline.

Flow's model and duration options change. At the time this architecture was recorded, Google's help documentation described Omni Flash 1.2 with 3–10 second generation without a Google AI subscription and 3–15 seconds with eligible Google AI subscriptions; other models have different supported durations and features. Always check the current in-product model, resolution, feature availability and credit quote before submitting a job. Do not hard-code these limits into production scripts.

Google announced a multi-shot Flow Agent preview on 15 December 2026, up to 60 seconds per generated multi-shot video, with early access limited to eligible Google AI Ultra subscribers on desktop web. Treat this as an optional preview capability, not a guaranteed production dependency. Verify account eligibility and availability before planning around it.

## 6. MCP and execution security

- MCP connector availability is not assumed. Distinguish official integrations, experimental previews and community-maintained servers.
- Before connecting any MCP server, record repository/provider, maintainer, licence, release/commit, required permissions, network access, authentication method, data handling and known issues.
- Blender MCP can execute code through Blender's Python API. Run it in an isolated VM/container or dedicated environment with no sensitive files, credentials or unrestricted host access.
- Use least privilege, allow-listed operations, human review of destructive or external actions, and checkpoints before scene changes or renders.
- Do not expose private project media or credentials to an unreviewed connector.
- A successful documentation update does not mean a connector has been installed, authenticated or tested.

## 7. Asset and shot records

Every shot record should include:
- Shot ID, scene ID, episode/chapter, screenplay revision and storyboard revision.
- Shot purpose, framing, camera, action, timing, dialogue and sound.
- Character, environment, prop and effect asset IDs with exact versions.
- Tool/provider, model and version, connector version where applicable.
- Prompt ID/version and generation settings.
- Estimated and actual credit/cost, approval reference and job/result identifier.
- Source file locator, checksum where available, review notes and state.
- Final editorial usage and superseding version.

See [assets/ASSET_REGISTER.md](assets/ASSET_REGISTER.md) for canonical asset tracking and [PRODUCTION_PILOT_PLAN.md](PRODUCTION_PILOT_PLAN.md) for the first controlled test.

## 8. Cost and approval controls

- No chargeable image, video, audio, 3D or cloud-render batch is authorised by this architecture.
- Before a paid batch, present the exact provider, model, number of outputs, duration/resolution, reference assets, estimated credits/currency, maximum spend and intended deliverables.
- Obtain explicit approval for that exact batch. Changes to scope or estimated cost require renewed approval.
- Prefer local, non-credit-consuming preparation, storyboards, blocking and tests before paid generation.
- No automatic retries that can create additional charges without an approved cap.
- No final cut, public release or publishing without explicit approval.

## 9. Storage, backup and portability

- GitHub stores lightweight specifications, manifests, prompt records, small previews and approved documentation.
- Dedicated media storage holds heavy binary files. Each file must have a stable asset/shot ID, immutable version, storage locator and checksum where available.
- Preserve original generated outputs and project files separately from edited derivatives.
- Keep an exportable copy of approved assets and edit decisions so the project is not locked to one provider.
- Never commit credentials, private scripts, licensed model weights or large generated media dumps to Git.

## 10. Quality gates

| Gate | Required evidence | Result |
|---|---|---|
| G0 — Story ready | Approved scene script and storyboard | Scene may be planned |
| G1 — References ready | Approved assets and shot manifest | Scene may be blocked/generated |
| G2 — Tool ready | Connector/provider and model capability verified | Tool may be used for the defined task |
| G3 — Spend approved | Exact paid batch and maximum spend explicitly approved | Chargeable generation may proceed |
| G4 — Shot accepted | Human review and continuity checklist complete | Shot may enter edit |
| G5 — Scene accepted | Picture, sound and continuity review complete | Scene may enter feature assembly |
| G6 — Feature locked | Full-film review and explicit approval | Master export may be prepared |
| G7 — Release approved | Explicit publishing approval and rights/QC checks | Release may proceed |

## 11. Current implementation status

- Workflow architecture: documented.
- Google Flow: selected as a production tool candidate; account entitlement, region/model availability and project workflow still require verification.
- ArtCraft: selected as a visual-development tool candidate; exact service and connector must be identified and verified before integration.
- Blender: selected for controlled 3D production; version, runtime and asset pipeline remain to be established.
- Blender MCP: not installed or verified.
- ArtCraft MCP: not installed or verified; do not assume an official native MCP server is available.
- FilmCraft: candidate editorial tool; availability and export workflow require verification.
- FFmpeg: proposed fallback/finishing utility; runtime not verified.
- WorkBuddy orchestration: intended design; automation implementation and runtime not verified.
- Paid generation: not authorised.
- Production pilot: not yet executed.

## References

- [Google Flow Help — Get started](https://support.google.com/flow/answer/16353333)
- [Google Flow Help — Create videos](https://support.google.com/flow/answer/16353334)
- [Google Flow Help — Models and supported features](https://support.google.com/flow/answer/16352836)
- [Google Labs Help — Edit videos and build scenes](https://support.google.com/labs/answer/16935718)
- [Google Blog — Flow Agent multi-shot preview, 15 December 2026](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-agent-preview/)
- [ArtCraft](https://artcraft.art/)
- [Blender](https://www.blender.org/)
