---
name: quick-validate
description: Fast gut-check of marketing content with no panel setup needed. Triggers on "quick check", "gut check", "fast test", "will this headline work".
---

# Quick Validate

Collect the following inputs, then invoke the `mcp__simpanel__quick_validate` prompt.

## Inputs to collect

Ask together if neither is provided.

| Input | Required | Notes |
|---|---|---|
| Content to test | Yes | Headline, ad, short offer — keep it brief |
| Target audience | Yes | One sentence describing who this is for |
| Content type | Yes | `ad`, `landing_page`, `email`, `headline`, or `offer` |
| Industry / vertical | Yes | e.g. ecommerce, SaaS, fitness |
| Conversion type | No | Default: `lead_gen` |

## Then

Once you have the required inputs, invoke the `mcp__simpanel__quick_validate` prompt and follow all instructions it returns.
