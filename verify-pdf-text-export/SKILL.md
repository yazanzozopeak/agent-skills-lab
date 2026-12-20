---
name: verify-pdf-text-export
description: Check that the exact exported PDF has selectable or extractable text with usable order, including mixed-direction and multi-column pages. Use after export, not to certify full PDF accessibility or to change the source document.
---

# Verify PDF text export

1. Identify the final PDF revision, expected languages, page count, and representative source text. Use a local authorized viewer and extractor. Do not send sensitive documents to online converters. If encryption or permissions block inspection, report what is unavailable; do not strip protections.
2. Render the relevant pages and identify sample headings, Arabic or other RTL text with Latin IDs, a table row and a column boundary. Compare visible text to source, then separately select and copy from the viewer and extract text from the same PDF with local tooling. Record method and page for each result.
3. Check missing or duplicated text, replacement characters, text order, key-value association and whether a whole page is image-only. Note that a selectable text layer may be inaccurate OCR; compare exact strings. If tools disagree, note viewer dependence instead of claiming universal reading order.
4. Return a per-page matrix for visible fidelity, extractability, logical order and untested items. Recommend re-export or OCR only if justified; do not silently edit or publish. Passing these checks is not PDF/UA certification.

## Synthetic check

Page 1: a searchable title and two columns labeled A and B; extraction must not interleave unrelated rows. Page 2: Arabic heading with SKU AB-12 which should retain token order when copied. Page 3: screenshot-only text without a text layer, which should be visible but fail extractability. A PDF may pass visible fidelity independently of selection or order.
