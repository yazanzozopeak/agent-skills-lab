---
name: verify-batch-rename-plan
description: Check a proposed batch of file renames for collisions, path escapes, and rollback readiness before any files move.
---

# Verify a batch rename plan

1. Fix the authorized root, candidate set and rule. Collect only names and other metadata needed for the plan. Refuse paths outside the authorized root, and exclude symlinks or resolve them only when their scope is explicitly allowed.
2. Produce a read-only manifest of original path, proposed path, and reason. Detect many-to-one targets, existing unrelated files, unsupported names, lost extensions, and case or Unicode-normalization collisions under the actual destination filesystem. Do not overwrite or silently add suffixes.
3. Detect cycles, including swaps and case-only changes on case-insensitive systems. If execution is authorized separately, prepare a reversible staging sequence using unique names on the same filesystem and save the exact reverse mapping. Never rely on a filename pattern to reconstruct an inverse.
4. Return counts for ready, unchanged, and blocked rows; include the blocker on each affected row. Do not execute a dry-run request. Before any authorized execution, recheck targets and source identities, stop on a mismatch, and verify moved counts by readback.

## Validation case

Synthetic dry run: alpha.jpg and beta.jpg both map to cover.jpg, and Cover.JPG belongs to an unrelated file on a case-insensitive destination. Block both source rows, preserve the existing file, and do not move anything. In a separate swap from A.txt to B.txt and B.txt to A.txt, flag a cycle requiring temporary names; a direct rename sequence is not ready.

## Verify actual paths before batch rename

For each proposed pair, check both source and destination against the canonical approved root. Inspect each existing path component for symlinks and platform equivalents such as Windows junctions or other reparse points, not just the leaf. For a missing target, resolve its nearest existing parent first. If containment or path type cannot be verified, stop and report the pair. Recheck immediately before an approved rename and verify the exact source-to-destination mapping afterward, not just file counts.
