---
name: audit-image-alt-text
description: Review image alternative text by its purpose and placement in a rendered page. Use for accessible image QA, not keyword stuffing or claiming full accessibility conformance.
---

# Audit image alternative text

1. Review the rendered image, its adjacent label or caption, any action it performs, and its accessible name. Classify it as informative, decorative or redundant, functional, or complex in this placement. The same image may need different alternatives on different pages.
2. For decorative or fully redundant images, check for intentional empty alt or equivalent decorative treatment. A missing alt is not equivalent to empty alt. If an image alone labels a button or link, check the control name describes the purpose, not the artwork.
3. For informative images, include the detail needed for the task without repeating nearby text. For complex charts or maps, check that a concise alternative points to equivalent accessible data or explanation. Do not invent the identities, emotions, or other sensitive traits of people shown.
4. Return a per-image record with placement, role, observed accessible name, recommended text or empty alt, and any untested screen reader behavior. Distinguish an observed DOM value from a verified spoken announcement. Do not deploy without authorization.

## Synthetic check

A flourish beside a heading is decorative: expect intentional empty alt. A magnifier alone inside a search button needs a control name such as Search. A sales chart needs a concise name and equivalent data or explanation; a filename alone fails. An article photo with an identical nearby description may be redundant in that placement. Verify each based on context, not word count.
