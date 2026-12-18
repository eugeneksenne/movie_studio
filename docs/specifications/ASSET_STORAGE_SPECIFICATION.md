# Asset Registry and Storage Specification

Status: Target implementation contract.

## Metadata and bytes

PostgreSQL stores asset identity, versions, metadata, lineage and storage references. Media bytes live in local project storage or configured object storage. Git stores source and documentation only.

## Asset categories

Development documents and screenplays; character/location/prop/costume/style references; storyboards and animatics; generated images and video; voice/dialogue/music/ambience/effects; Blender projects/caches/renders; timelines/previews/subtitles/masters; QC reports, credits, rights and delivery metadata.

## Registration workflow

1. Create logical asset record with project, category, owner and intended use.
2. Receive file into quarantine/incoming storage.
3. Validate allowed type, size and media structure.
4. Compute SHA-256 and byte size.
5. Probe duration, dimensions, frame rate, channels and codec where applicable.
6. Scan for malware where supported.
7. Move to managed storage and record immutable storage key/version.
8. Register verified asset version and provenance.
9. Request creative approval where required.

A provider URL or success response alone does not make an asset verified.

## Version and lineage metadata

Record logical asset ID, monotonic version, storage provider/bucket/volume, opaque key/object version, checksum, size, MIME type, media metadata, source job/attempt, prompt version, provider/model snapshot, ordered reference versions, source/parent versions, transformation metadata, rights/licence/provenance, verification and approval state. Never overwrite registered bytes; new content creates a new version.

## Storage layout

Use project folders defined in PROJECT_WORKSPACE.md. Separate quarantine, original provider outputs, normalised working media, review renders, approved masters and backups. Opaque internal keys are security identifiers; filenames are display metadata only.

## Local/cloud behaviour

Local working storage is allowed. Cloud object storage is optional until selected. Local cache is not backup. Sync is resumable and checksum-verified. Do not delete local originals until remote copies and backup policy are verified. Large transfers occur outside database transactions.

## Retention and portability

Define retention by asset class and provider terms. Legal deletion identifies affected assets/descendants, checks dependencies and backups, records authorisation and completion, and leaves a lawful minimal tombstone. Project export includes metadata, manifests, prompts, approvals, logs and media with a checksum manifest; never include credentials.
