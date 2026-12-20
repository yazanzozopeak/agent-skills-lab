---
name: validate-spreadsheet-formulas
description: Check that important spreadsheet formulas still calculate correctly after template changes, imports, or row additions. Use for controlled QA, not as permission to edit the live file, enable macros, or refresh external data.
---

# Validate spreadsheet formulas

1. Identify the exact workbook revision, sheet, calculation mode, app and the cells that drive the result. Inspect formulas and displayed values separately. If a reader only exposes cached values, mark calculations unverified instead of treating cached results as recalculated.
2. In an authorized working copy, trace source and output cells. Check boundary rows, formulas copied down, absolute versus relative references, coverage of newly appended rows, missing or hidden inputs and units. Do not refresh external connections, enable macros or expose sensitive rows.
3. Reconcile results against independent arithmetic using synthetic control values. Include a normal case, zero, true blank, and a row added at the boundary. Test only relevant engine behavior; mark cross-engine differences and volatile/external formulas unverified unless independently checked.
4. Return a table of expected and observed values, exact cells, input scenario, pass/fail/untested and proposed correction. Keep any dry run isolated. Do not change production formulas without approval.

## Synthetic check

Rows 2 and 3 have 5 and 7; SUM(B2:B3) returns 12. Append a value of 4 at B4; if the range still stops at B3, report 12 versus expected 16. In a separate average, confirm a true blank is excluded but a numeric zero is included. When only a cached total is available, mark recalculation untested.

## Make workbook inspection side-effect-free

Start with a read-only static inspection that does not execute formulas, macros, or external connections. Before opening even a working copy in a spreadsheet app, ensure macros, external link updates, and data-connection refresh are disabled. Use an isolated offline copy with synthetic data for any required recalculation. If these conditions cannot be verified, do not open or recalculate; report the difference between cached values and what remains unverified.
