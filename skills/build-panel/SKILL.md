---
name: build-panel
description: Build a reusable synthetic customer panel. Triggers on "build a panel", "create a panel", "define my audience", "set up personas".
---

# Build Panel

Collect the following inputs, then invoke the `mcp__simpanel__build_panel` prompt.

## Inputs to collect

Ask one or two questions at a time — never dump a list.

| Input | Required | Default |
|---|---|---|
| Target audience description | Yes | — |
| Industry / vertical | Yes | — |
| Conversion type | Yes | `lead_gen`, `ecommerce`, `saas_trial`, or `consultation` |
| Traffic source | No | `cold_social` |
| Panel size | No | 10 |

## Then

Once you have the required inputs, invoke the `mcp__simpanel__build_panel` prompt and follow all instructions it returns.
