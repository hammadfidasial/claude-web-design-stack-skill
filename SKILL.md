---
name: claude-web-design-stack
description: Set up and run the 5-repo Claude Code web design workflow (emilkowalski/skills, pbakaus/impeccable, Leonxlnx/taste-skill, figma/mcp-server-guide, and microsoft/playwright-mcp) to build high-craft, non-generic websites without paid builders or templates. Use when the user wants to set up Claude Code for web design, install these 5 design repos or MCP servers, avoid generic AI website slop, run a Figma-to-Playwright visual verification loop, or write a Claude Code website build prompt using this stack.
---
# Claude Web Design Stack

Set up and operate a 5-repo open-source stack for Claude Code that replaces generic AI website output with deliberate typography, spacing, motion, art direction, Figma integration, and live browser self-checking.

## When to Use

- Setting up Claude Code to design and build production-grade websites without paid AI builders or templates.
- Installing or troubleshooting any of the 5 stack repositories: `emilkowalski/skills`, `pbakaus/impeccable`, `Leonxlnx/taste-skill`, `figma/mcp-server-guide`, or `microsoft/playwright-mcp`.
- Fixing generic "AI slop" UI (overused fonts, purple gradients, cramped padding, weak animations) in an existing frontend project.
- Writing a structured Claude Code prompt that leverages these skills and MCP servers in a Design -> Build -> Test -> Check loop.

## Stack Overview

1. **Emil Kowalski's Skills** (`https://github.com/emilkowalski/skills`): Design-engineering rules for UI polish, fonts, spacing, layout, motion, and micro-interactions.
2. **Impeccable** (`https://github.com/pbakaus/impeccable`): 24 design commands (`init`, `shape`, `polish`, `bolder`, `critique`, `audit`, `live`) plus a 62-rule local AI slop detector and design hook.
3. **Taste Skill** (`https://github.com/leonxlnx/taste-skill`): Art direction and reference-site taste so pages follow strong visual systems instead of generic templates.
4. **Figma MCP** (`https://github.com/figma/mcp-server-guide`): Official Figma MCP server (`https://mcp.figma.com/mcp`) for extracting design tokens, components, and layouts or writing to Figma canvas.
5. **Playwright MCP** (`https://github.com/microsoft/playwright-mcp`): Official Microsoft MCP server (`@playwright/mcp@latest`) for opening the local dev server in a real browser, inspecting accessibility trees, taking screenshots, and fixing UI bugs automatically.

## Steps

### Step 1: Install Core Design and Motion Skills

Install Emil Kowalski's skills and Impeccable first so Claude Code has foundational typography, spacing, layout, motion, and anti-slop guardrails.

- Run Emil Kowalski's skills installer:
  `npx skills@latest add emilkowalski/skills`
  (Or inside Claude Code: `/plugin marketplace add emilkowalski/skills` followed by `/plugin install emil@emilkowalski`.)
- Run Impeccable installer from the project root (requires Node.js 18.19+):
  `npx impeccable install`
  (Enable the automatic design hook when prompted so edited UI files are checked automatically.)
- Initialize project context inside Claude Code:
  `/impeccable init` (creates `PRODUCT.md`) and `/impeccable document` if an existing visual system should be captured in `DESIGN.md`.

### Step 2: Add Art Direction with Taste Skill

Install Taste Skill so Claude Code studies reference sites and applies cohesive art direction instead of falling back to default AI layouts.

- Install via skills CLI (requires Node 22+ and Chrome, Edge, or Chromium):
  `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`
- Or install as a Claude Code plugin:
  `/plugin marketplace add Leonxlnx/taste-skill`
  `/plugin install taste-skill@taste-skill`

### Step 3: Connect Figma MCP and Playwright MCP

Hook up both MCP servers so Claude Code can close the design-and-verification loop without manual screenshot pasting.

- Add Figma remote MCP server:
  `claude mcp add --transport http figma https://mcp.figma.com/mcp`
  (Then authenticate with Figma when prompted. See `https://github.com/figma/mcp-server-guide` for IDE-specific configs.)
- Add Microsoft Playwright MCP server:
  `claude mcp add playwright -s user -- npx -y @playwright/mcp@latest --isolated`
- Verify both servers are active in Claude Code by running:
  `claude mcp list`

### Step 4: Run the Design-Build-Test-Check Loop

Guide the user to prompt Claude Code in plain English while explicitly triggering the closed verification loop:

1. **Design**: Pull layout, tokens, or reference structure via Figma MCP (if a Figma file exists) and apply Taste Skill art direction.
2. **Build**: Implement the page in the chosen framework (Next.js, Vite, Astro, or HTML/CSS) following `emilkowalski/skills` and Impeccable rules.
3. **Test**: Start the local dev server and use Playwright MCP to navigate pages, click interactive states, and inspect desktop + mobile viewports.
4. **Check and Refine**: Review screenshots, run `/impeccable critique` and `/impeccable audit`, then run `/impeccable polish` or `/emil:review-animations` until visual and layout issues are resolved.

### Step 5: Starter Prompt Template for Claude Code

When the user asks for a ready-to-use prompt, provide an English prompt structured like this:

```text
Build a [type of website] for [brand/purpose] with [key sections and visual vibe].
Use Taste Skill for art direction, Emil Kowalski's skills for typography, spacing, and motion polish, and Impeccable to avoid generic AI design patterns.
[Optional: Pull design tokens and layout from this Figma link: <URL>.]
After building, start the local dev server, open the site with Playwright MCP at desktop (1440px) and mobile (390px) viewports, inspect screenshots for layout, contrast, and spacing issues, and fix any defects before finishing.
```

## Gotchas

- **Wrong Playwright npm package name**: Always use `@playwright/mcp@latest`, never `@anthropic-ai/playwright-mcp` (which does not exist).
- **Skipping the Impeccable design hook**: Without enabling the hook during `npx impeccable install`, the 62-rule slop detector only runs when manually invoked.
- **Skipping `/impeccable init`**: Running polish or critique without `PRODUCT.md` gives weaker, generic feedback because Claude lacks audience and constraint context.
- **Node version requirements**: Impeccable requires Node.js 18.19+ and Taste Skill scripts require Node.js 22+ with Chrome, Edge, or Chromium available.
- **Unverified visual output**: Never stop after generating code. Always confirm the Playwright MCP screenshot check ran on both desktop and mobile viewports.
