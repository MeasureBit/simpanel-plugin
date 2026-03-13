# Simpanel — Claude Code Plugin

Validate marketing content against synthetic customer panels before spending ad budget.

Build panels, score conversion likelihood, compare variants — all inside Claude Code.

---

## What it does

- **Builds synthetic customer panels** tailored to your audience
- **Scores marketing content** (ads, landing pages, emails, headlines, offers) against each persona
- **Compares variants** side-by-side against the same panel for a fair A/B test
- **Quick-checks** copy in ~30 seconds with no setup

---

## Installation

### Step 1 — Add the Simpanel marketplace

```
/plugin marketplace add MeasureBit/simpanel-fastmcp
```

### Step 2 — Install the plugin

```
/plugin install simpanel@MeasureBit-simpanel-fastmcp
```

### Step 3 — Authenticate

The plugin connects to the Simpanel MCP server at `https://simpanel.mcp.measurebit.com/mcp`.

On first use, Claude Code will prompt you to authenticate. You'll need a Simpanel account — sign up at [simpanel.measurebit.com](https://simpanel.measurebit.com).

---

## Slash commands

| Command | What it does |
|---|---|
| `/simpanel:simpanel` | Onboarding and help |
| `/simpanel:build-panel` | Build a reusable audience panel |
| `/simpanel:validate` | Full validation — content against a panel |
| `/simpanel:quick-validate` | Fast gut-check, no panel needed |
| `/simpanel:compare` | A/B test 2-5 variants against the same panel |

---

## Quick start

**Option A — Quick check (no setup):**
```
/simpanel:quick-validate
```
Paste your headline and describe your audience. Done in ~30 seconds.

**Option B — Full validation:**
```
/simpanel:build-panel
```
Build a panel for your audience, then:
```
/simpanel:validate
```
Paste your content and get a full per-persona conversion report.

**Option C — A/B test:**
```
/simpanel:build-panel
```
Build a panel once, then:
```
/simpanel:compare
```
Paste 2-5 variants. The same panel scores all of them for a fair comparison.

---

## Reusing panels

After building a panel, Simpanel will offer to save it as a JSON file. Add that file to your Claude Code project knowledge and it will be automatically reused in future conversations — no rebuilding needed.

---

## MCP server

The plugin connects to the Simpanel MCP server:

- **Endpoint:** `https://simpanel.mcp.measurebit.com/mcp`
- **Transport:** Streamable HTTP (FastMCP)
- **Auth:** OAuth 2.0 + PKCE

---

## Made by

[Measurebit](https://measurebit.com) — built by practitioners, for practitioners.
