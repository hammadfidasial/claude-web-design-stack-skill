# Claude Web Design Stack

Build a website with Claude Code and check the result in a real browser.

**Maintained by [Hammad Hussain](https://hammadfidasial.github.io/)** · [Open the skill](SKILL.md) · [MIT License](LICENSE)

```mermaid
flowchart TD
    A["Project brief"] --> B["Design direction"]
    F["Optional Figma reference"] --> B
    B --> C["Build the site"]
    C --> D["Check desktop and mobile"]
    D --> E{"Issues found?"}
    E -->|Yes| C
    E -->|No| G["Ship"]
```

## Quick start

1. Add this skill to your project using the installation steps below.
2. Open [SKILL.md](SKILL.md) and follow its setup for the design tools and the Playwright MCP server. Connect Figma MCP if your project has a Figma reference.
3. Give Claude Code a brief with the site's audience, required sections, desired style, and any reference links.
4. Start the development server and use Playwright to check desktop and mobile layouts, navigation, and key interactions. Review screenshots after fixes.

> Use the claude-web-design-stack skill to build a one-page portfolio. Include a project gallery and contact section. Check the result at 1440 px and 390 px and fix layout and interaction issues.

The skill file is free. The agent, connected accounts, or hosting you choose may have separate costs.

## Install this skill

Download [SKILL.md](SKILL.md) and save it inside your project at `.claude/skills/claude-web-design-stack/SKILL.md`. Open the project in Claude Code and ask it to use `claude-web-design-stack`. For manual use with another assistant, attach the file and ask the assistant to follow it for the current task.

The MIT license covers the files published here. External tools and starter projects retain their own licenses and terms.
