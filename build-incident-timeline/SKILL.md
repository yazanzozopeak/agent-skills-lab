---
name: build-incident-timeline
description: Turn approved incident records into a timestamped factual timeline. Use for service interruptions, publishing errors, or broken workflows when events and causes must be separated.
---

# Build an incident timeline

1. Establish the affected workflow, known time window and approved sources. Gather only relevant evidence; remove identifiers and secrets before distributing the timeline. Record log coverage gaps.
2. Normalize display times to one stated zone and retain original source timestamps. Keep occurrence time, detection time and time reported in separate fields. If only a time window is known, preserve that uncertainty instead of inventing an instant.
3. For each row, capture time, observation, evidence pointer and confidence. Merge duplicate reports of the same event, but keep independent confirmations. When timestamps conflict, show both and note any known clock or ingestion issue.
4. Label suspected causes as hypotheses. Do not equate the preceding deployment with a cause. Separate recovery action from restoration, and verify recovery on an affected user path where authorized. Do not change production or contact people while building this report.
5. End with earliest confirmed impact, first detection, and verified recovery or last known status. List the missing evidence that could materially change the conclusion.

## Validation case

Synthetic source A records a deploy at 13:06 UTC; source B shows successful requests through 13:09 and the first observed failure at 13:12. A notice was posted at 13:19. A rollback is recorded at 13:21, but no post-rollback requests were checked. Expected: impact began between the last confirmed success and first observed failure; notice is not onset; rollback is not evidence of recovery; deployment is not established as the cause.
