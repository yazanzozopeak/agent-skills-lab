---
name: reproduce-with-a-tiny-fixture
description: Reduce a reported software bug to a safe synthetic input, capture the failing behavior, and add a focused regression check. Use when a failure depends on a large, private, or flaky input. Not for probing live systems or reproducing security exploits.
---

# Reproduce with a tiny fixture

1. **Write the observation first.** Record the entry point, input shape, actual result and expected result. Identify the source of the expectation (spec, existing behavior or user instruction). Do not turn a guess into an assertion.
2. **Replace private inputs, not the behavior.** Preserve just the properties that may affect the outcome, such as a blank cell, repeated IDs, a quoted line break or a timestamp boundary. Invent values; never copy production rows, credentials, paths or filenames that identify a person. Disconnect external services and use local stubs where needed.
3. **Reduce one dimension at a time.** Remove half the records or unnecessary fields, rerun, and keep the smaller input only if the same symptom survives. Stop when removing any remaining field or row makes the symptom disappear, or when further reduction would hide why it fails.
4. **Run before and after the fix.** Test the normal public entry point and assert a specific value, exception type, or other observable result. A test that passes before the fix did not reproduce the bug. Include one ordinary input that should still work, and use a fixed clock or seed if relevant.
5. **Leave a handoff.** Give the exact test command, fixture location, expected vs. actual result, and whether the same assertion failed before and passed after. If the symptom never reproduces locally, preserve the observations and state what still needs confirmation.

## Example: duplicated CSV labels

- Report: two rows whose labels differ only by case are counted twice. The import requirement explicitly treats labels case-insensitively.
- Synthetic data: header `store`, then two rows `Cedar Shop` and `cedar shop`.
- Check: the normal CSV entry point returns one label and preserves `Cedar Shop` as its display spelling.
- Control: add a clearly different label and check that it stays as a distinct second result.
- If the real issue only appears when records are quoted, keep the quotes in the fixture; a similar result on unquoted data is not the same reproduction.
