---
name: keyboard-accessibility-readback
description: Check the real keyboard path through a changed web interaction. Use when a change adds or edits a form, dialog, menu, or dynamic result; a passing check is not a full accessibility audit.
---

# Keyboard accessibility readback

## Before testing
Open the finished interaction in a real browser with synthetic data. Pick one primary task and one recovery path. Record the browser and routes; don't infer a pass from markup or a scanner. Do not send real submissions or change account settings while testing.

## Checks
1. Reload and enter using only Tab and Shift+Tab. Check focus is visible, not hidden under sticky UI, and progresses in a sensible order. Do not count disabled controls as expected stops.
2. Perform the primary task with the keys the actual controls support: Enter/Space for native buttons, arrows only where a composite widget expects them. Check useful feedback is visible and the next step is reachable.
3. For a modal, check initial focus, both ends of the focus boundary, Escape if the dialog permits dismissal, and return focus to the opener or the next logical control. A forced decision needs another explicit, reachable exit.
4. Trigger one validation error using synthetic input. Verify the error is understandable and focus is placed at, or can readily return to, the failing field. Inspect the accessible name and error association in browser tools where available.
5. Re-run after fixing, including a reverse Tab pass. Never infer screen-reader announcements from the presence of a live region; mark them untested unless heard with assistive technology.

## Example and evidence
For a “Rename draft” dialog, open it with Enter, confirm focus lands on the name input, submit an empty name, correct it in a fixture, then use Escape on a fresh opening. The test passes only if the error is reachable, the correction works, and focus returns to the opener after dismissal. For each check record expected focus, actual focus, and pass / fail / not tested. If a browser isn't available, return the test steps without declaring a pass.
