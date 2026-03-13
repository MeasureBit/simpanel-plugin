---
name: simpanel
description: Simpanel onboarding and help. Use when the user says "hi", "help", "what can you do", "how does this work", or wants to know what Simpanel does.
---

# Simpanel

Validate marketing content against synthetic customer panels before spending ad budget.

Show this menu:

> **Welcome to Simpanel.** I validate ads, landing pages, and offers against synthetic customer panels before you spend budget on them.
>
> What would you like to do?
>
> **A) Quick check** — Gut-check a headline or short copy in 30 seconds (no setup needed)
> **B) Build a panel** — Create a reusable audience panel for your business first
> **C) Full validation** — Run your content against a panel for a detailed conversion report
> **D) A/B test** — Compare 2-5 variants to find the strongest one

Then route:

| Choice | Invoke |
|--------|--------|
| A | `/simpanel:quick-validate` |
| B | `/simpanel:build-panel` |
| C | `/simpanel:validate` |
| D | `/simpanel:compare` |

Ask for missing inputs one at a time — maximum two questions per turn.
