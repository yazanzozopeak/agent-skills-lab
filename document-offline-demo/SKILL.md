---
name: document-offline-demo
description: Write a reproducible offline demo for a small local tool, with a synthetic fixture and a trustworthy expected result. Use when handing off an offline web tool or local CLI; not for deployment or marketing copy.
---

# Document an offline demo

1. Specify the exact entry point and any prerequisites. Distinguish opening a local HTML file from a development server. Test offline claims by running the supported entry point without outbound access, or explicitly mark offline behavior unverified.
2. Provide one small synthetic input. Include the action that loads it and its expected visible output: an exact count or label plus one visual landmark. For a CLI include the expected exit code and where output is written.
3. Include one boundary or rejection that a user can intentionally reproduce. Explain what happens to existing files or manually entered data when the demo or reset is clicked.
4. Capture an optional screenshot only after the outcome is visible. Use synthetic data, remove account UI and private records, and caption the exact entry-point result. Do not present a mockup as execution evidence.
5. End with the single reproducible verification command or button, what it covers, and anything not tested. If no real browser was available, do not claim a visual or accessibility pass.

## Example
For a local subtitle checker, open its HTML file, load three synthetic cues, and expect “3 valid • 2 overlapping • 0 invalid” with two orange tracks. Include the no-overlap boundary where one cue starts exactly when another ends. Warn that reloading its example replaces pasted input. A parser self-test is not a full browser-rendering check.
