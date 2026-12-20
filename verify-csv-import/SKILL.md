---
name: verify-csv-import
description: Verify a CSV import before it writes real records. Use for imports with headers, optional values, duplicate keys, or spreadsheet exports. Not for verifying spreadsheet formulas or approving a production run.
---

# Verify a CSV import

Use a dry run or a disposable fixture with synthetic data. Keep the real import disabled until its expected writes, rejects, and overwrite policy are clear.

1. State the expected delimiter, encoding, identifier column, and mapping. Preserve identifiers as strings (e.g. `00042`). Decide whether blank means clear, keep, or reject; do not silently equate zero with blank.
2. Build separate small cases: valid control; BOM and CRLF if supported; quoted delimiter and multiline text; malformed row; repeated key in one CSV; a key that already exists in the destination. Check case and surrounding spaces only under the documented key policy.
3. For each fixture compare logical record count, accepted and rejected rows, mapped values, and planned inserts/updates. Count multiline quoted cells as part of one record, not another row. Use source row or record IDs in the reject report.
4. Replay the valid fixture. Report exactly what happened: no duplicate, update, conflict, or a duplicate known to be allowed. If dry run cannot exercise destination constraints, mark replay unverified and use a disposable destination if authorized.
5. Give one compact report: input records → inserted/updated/skipped/rejected. Separate planned from executed writes, and flag any rejected subset or unexpected overwrite. Never present a dry run as a production import.

## Worked case
For a catalog keyed by SKU, import a scratch file with SKU `00042`, a quoted title `"red, small"`, and stock `0`. Expect one complete record, an unchanged string SKU, and numeric zero. A second record with the same SKU must follow the declared duplicate policy. Replay against the scratch catalog and compare final rows with the expected plan.
