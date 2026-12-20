---
name: compare-metric-windows
description: Compare two analytics windows without mixing report filters, partial days, or denominators. Use for traffic, content performance, and conversion readbacks; not for claiming a change caused the result.
---

# Compare two metric windows

1. Name the question and write down both windows, report timezone, report source, and metric definitions. Exclude an incomplete current day from like-for-like comparisons unless both observations cover the same local time and the reporting delay is known.
2. Keep country, device, property, channel, attribution settings, and route filters identical. Record anything you cannot match. Distinguish zero, missing, suppressed, and not yet processed.
3. Compute differences from totals with explicit denominators. For rates, show numerator and denominator for both windows; do not average daily percentages if daily traffic differs. When baseline is zero, report the absolute change and skip relative percentage.
4. Describe difference and competing explanations separately. Record a relevant release or event as context, not proof of cause. If ordering matters, verify timestamps before connecting the events.
5. Produce a small table with both values, absolute movement, relative movement if defined, and material limitations. Offer the smallest useful next slice, not a broad set of speculative explanations.

## Worked case
Window A: 2 clicks from 80 impressions. Window B: 3 clicks from 300 impressions. Clicks rose by 1 while click-through rate went from 2.5% to 1.0%. A filter shift or partial day can make this comparison invalid even if the arithmetic is correct.
