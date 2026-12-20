---
name: audit-empty-error-states
description: Audit no-data, no-match, partial-data, and failed-request states. Use when a user needs to know whether a UI explains the actual state and offers recovery without losing input.
---

# Audit empty and error states

1. Start at the real entry point with one known-good record. Vary one condition at a time in an authorized test environment using a tiny fixture or controlled response. Note the active route, filters and any unsaved input without copying sensitive values.
2. Distinguish loading, successful but empty, filtered to zero, partially loaded, and failed. A failed request should not say “no results”; a settled empty state should not show a spinner. Do not guess at an uncertain cause.
3. Check the message and an action that fits: create or import for first use, clear relevant filters for zero matches, or retry only the failed scope. For non-retryable errors, give the relevant next step, not an endless retry.
4. Take the recovery action. Verify that the intended data returns or the empty state changes correctly. Keep unrelated filters, unsaved input, and successfully loaded content unless a clearly labeled reset was explicitly requested.
5. Report the trigger, message and action observed, retained or lost state, and recovery outcome. Label real UI observations, simulated checks, and untested cases separately. If retries can submit changes, use a safe fixture and do not replay a real write.

## Scenario checks

| Setup | Expected behavior |
| --- | --- |
| Fresh workspace successfully loads an empty list | First-use message and a create/import action; no spinner or retry. |
| One known row is hidden by a filter | No matches and visible filter; clearing the relevant filter restores the row without discarding unrelated input. |
| Read fails once, then succeeds on retry | Shows an error, not no matches; retains query and filters; retry restores the matching row. |
| One panel loads and a second fails | Keeps successful content, identifies the failed panel, and scopes retry to that panel. |

## Ambiguous write outcome

If a write times out, do not assume it failed. Check the current state or an authorized read-only receipt before considering a retry. If the outcome is still unknown and there is no isolated fixture with resettable synthetic data and no external side effects, stop and report the uncertainty; do not replay a real write.
