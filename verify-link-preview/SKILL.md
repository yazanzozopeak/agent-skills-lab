---
name: verify-link-preview
description: Verify a draft link card title, description, thumbnail and destination before sharing a public link on social or messaging apps. Use for link preview quality and evidence, not for publishing, crawler configuration or SEO indexing.
---

# Verify a link preview

1. Pin the exact URL, destination platform and intended teaser. Confirm the link is already public; never paste unpublished, signed or private links into a third-party preview debugger. Do not publish just to see a preview.
2. Inspect the final public page after redirects. Record displayed title and preview metadata (such as Open Graph title, description and image), image URL, and final destination. Distinguish metadata present from what a specific platform actually renders.
3. In an authorized draft-only composer or official preview tool, verify the visible title, image and text. Check crop at a narrow size and whether the image and text match the actual destination. Note cache differences if displayed metadata is stale. Do not purge a cache, change page metadata or re-post automatically.
4. Return per-platform rows for expected, actual, date checked, pass/fail/untested and suggested correction. If the composer is inaccessible, label rendered preview untested rather than assuming its appearance from tags alone.

## Synthetic check

A mock article redirects to a public final URL with the right title and image B. A draft social card still displays image A, previously used for another campaign, and a narrow view crops out the focal point. Mark the destination and fresh metadata as passed, rendered preview as failed, and cache as a candidate cause rather than a proven fact. If a second platform has no verified draft, report untested there.
