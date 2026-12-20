---
name: redact-support-screenshot
description: Prepare a minimal screenshot or image for a support ticket, public issue, or handoff without exposing account or customer details. Use before attaching diagnostic images to a new audience.
---

# Redact a support screenshot

1. Identify the intended audience and the minimum evidence they need. Prefer a fresh capture in a synthetic account or sanitized fixture. Preserve the useful error text, relevant setting, and visible context; do not capture the whole desktop by default.
2. Scan more than the center: URL path and query, bookmarks, tabs, profile switcher, sidebars, notifications, chat lists, IDs, avatars, QR codes, and the status bar. Treat tokens, reset links, and private names as sensitive. If the diagnostic value depends on a sensitive field, replace it with a named synthetic placeholder in a fresh capture when possible.
3. Crop or cover sensitive pixels with an opaque fill, not a faint blur. Export a separate flattened image. Do not send an editable document, original file, old versions, or metadata you have not checked.
4. Open the exported copy, zoom in, and verify redactions and the intended error are still visible. Check filename and metadata where feasible, and ensure the attachment picker points at the sanitized copy. If any private detail remains uncertain, share a text summary rather than the image.

## Worked case
For a “CSV header already exists” bug, reproduce it with a synthetic header. Crop to the specific error and the example input. Verify the browser address bar and unrelated tabs are absent in the exported PNG, and confirm the duplicate header is readable before attaching.
