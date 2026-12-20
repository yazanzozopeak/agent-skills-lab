---
name: review-rtl-layout
description: Check right-to-left layouts when Arabic or Hebrew UI mixes with Latin names, numbers, URLs, punctuation or narrow responsive layouts. Use for visual QA, not translation, deployment or full accessibility certification.
---

# Review RTL layout

1. Record the expected reading direction, locale, viewport and zoom. Compare a working LTR control at the same viewport. Use synthetic text and approved pages only.
2. Test in the rendered page, not just HTML: inspect heading, mixed-direction price and SKU, punctuation near a link, form error, and the same component at 320 CSS pixels or the smallest supported width. Check whether navigation icons with directional meaning mirror, but do not assume media play buttons or logos should mirror.
3. Compare visible text order to expected wording and copy the mixed tokens into a plain-text field. Record visual reorder and literal copied content separately. Look for misplaced parentheses, clipped endings, overlapping controls and horizontal scrolling. Record screenshot or exact viewport and reproduction steps; do not capture personal data.
4. If one mixed token leaks direction into adjacent text, recommend local direction isolation such as an appropriate bdi element, not reversing strings. If clipping is present in RTL and LTR, report it as shared rather than direction-specific. Flag anything not seen as untested.

## Synthetic check

Use Arabic label السعر with adjacent Latin SKU AZ-12 and value $19.50, then a linked Latin name in parentheses. Expected: price and SKU retain internal ordering, punctuation stays attached to its intended phrase, and no content overlaps at the supported narrow width. Copy should preserve AZ-12 rather than reverse it. Compare in LTR to classify any clipping. Report each check as pass, fail or untested with evidence.
