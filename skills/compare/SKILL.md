---
name: compare
description: A/B test 2-5 content variants against the same panel. Triggers on "compare these", "which headline is better", "A/B test", "test variants", "which version wins".
---

# Compare Variants

Collect the following inputs, then invoke the `mcp__simpanel__compare` prompt.

## Inputs to collect

Ask one or two questions at a time.

| Input | Required | Notes |
|---|---|---|
| Variant A | Yes | First version of the content |
| Variant B | Yes | Second version |
| Variant C–E | No | Up to 5 variants total |
| Content type | Yes | `ad`, `landing_page`, `email`, `headline`, or `offer` |
| Panel | Yes | Use existing panel from conversation or project knowledge — if none exists, run `/simpanel:build-panel` first |

## Then

Once you have the required inputs, invoke the `mcp__simpanel__compare` prompt and follow all instructions it returns.
