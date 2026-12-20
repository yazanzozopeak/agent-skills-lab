---
name: release-evidence-checklist
description: Verify release evidence for a tagged build or authorized rollout. Use when someone asks whether a build was tested, uploaded, deployed, or actually reached users. Does not authorize a release.
---

# Verify release evidence

Build, test, upload, rollout, and live verification are distinct. Do not copy a green status from one stage to the next.

1. Pin the requested environment and revision. Record the exact commit or build identifier and the test job that used it. If the branch moved, use the job's immutable revision rather than today's branch head.
2. Check the artifact actually used for the next stage. Compare build IDs or other trusted release metadata. A green build for A does not verify a deployment of B.
3. For an authorized rollout, read the environment's release record for status, rollout fraction, and fallback revision when available. Distinguish an uploaded artifact, a rollout in progress, and a completed rollout.
4. Verify one meaningful user entry point without mutating production data. Prefer a read-only indicator of the running revision and one behavior specific to the change. If caching or traffic splitting can produce two answers, state exactly which route or slice you observed.
5. Give a short ledger with stages and evidence. Use not run, blocked, or not independently verified rather than filling gaps from assumptions. Never deploy or roll back merely to obtain evidence.

## Worked case
CI passed for revision A. The live route still reports B, and the dashboard shows A at 10%. Report “A tested; rollout recorded at 10%; primary route still observed on B.” Do not report A as fully deployed. Recheck the intended route after rollout only when authorized.
