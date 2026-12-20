---
name: audit-utm-contract
description: Check that draft campaign links follow an approved UTM naming contract across email, social and landing pages. Use before publishing links; do not activate campaigns or infer attribution from URLs alone.
---

# Audit UTM contract

1. Get the declared source, medium and campaign values, expected destinations, and policy for optional content and term. Ask for the missing contract if needed; do not invent allowed values.
2. Parse URLs locally without following them. Compare decoded parameter values exactly once. Flag duplicate keys even if values match, empty required values, inconsistent case or separators, and parameters embedded only after a fragment. Preserve non-UTM parameters and any original URL when reporting.
3. Flag personal identifiers in tags; use synthetic replacements in tickets. Do not copy signed URLs, personal values or tokens into shared reports. A redirect or signed URL requires separate authorized delivery testing; never rewrite or open a draft tracking link just to validate the naming contract.
4. Return a row per link: destination host/path, expected versus actual using redaction, pass/fail/untested, and proposed general correction. Do not modify the source links or publish. Distinguish naming validation from tracking actually being received.

## Synthetic check

Contract: source=newsletter, medium=email, campaign=summer_sale. On example.com use one clean link; one with medium duplicated; one with campaign set to Summer_Sale; and one with campaign only after a fragment. Expect pass, duplicate fail, mismatch fail, and missing fail, with tracking delivery untested in all four cases.
