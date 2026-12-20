---
name: review-exported-video-specs
description: Check a delivered local video file against a target resolution, frame rate, duration and audio sync before publication. Use when reviewing an export or investigating a mismatch between editor settings and a rendered file.
---

# Review exported video specs

Check the rendered artifact. Do not equate editor settings or an upload service's temporary transcode with the source export.

1. Record the approved dimensions and orientation, duration tolerance, audio needs and delivery state. If a target is missing, report the measured facts rather than inventing a requirement.
2. Inspect the exact local file; identify it by filename and size. Read video dimensions, any rotation metadata, frame-rate information and the presence of expected audio tracks. A media inspector may report average and nominal rates differently; note the distinction before comparing them. Confirm the display orientation using a player when metadata and dimensions disagree.
3. Play the first and last few seconds and check at least one visible cue in the middle against the audio. Explicitly mark audio sync unverified if you cannot see or hear a useful cue. Inspect embedded captions only when present and relevant; sidecar and platform captions are separate.
4. Return a short table with target, measurement, and pass / fail / unverified for each requirement. A hard failure such as wrong resolution blocks approval. Do not publish, replace, re-encode or infer playback quality from metadata.

## Validation case

Target: vertical 1080 x 1920, 22.0 +/- 0.3 seconds, stereo narration. Synthetic inspection: no rotation, stored 720 x 1280, duration 22.1 seconds, stereo track present, audio was not played. Expected result: resolution fails, duration and track layout pass, narration and sync remain unverified. Recommend a new export; do not describe the file as publication-ready.
