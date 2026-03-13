---
name: validate
description: Validate marketing content against a synthetic customer panel. Triggers on "validate my ad", "test this landing page", "will this convert", "score this copy".
---

# Validate Content

Collect the following inputs, then invoke the `mcp__simpanel__validate` prompt.

## Inputs to collect

Ask one or two questions at a time.

| Input | Required | Notes |
|---|---|---|
| Content to validate | Yes | Paste the full ad, landing page, email, headline, or offer |
| Content type | Yes | `ad`, `landing_page`, `email`, `headline`, or `offer` |
| Panel | Yes | Use existing panel from conversation or project knowledge — if none exists, run `/simpanel:build-panel` first |
| Call to action | No | What action should the reader take? |

## Then

Once you have the required inputs, invoke the `mcp__simpanel__validate` prompt and follow all instructions it returns.
