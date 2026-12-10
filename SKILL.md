---
name: design
description: Owen Cope's design kit for coding agents. Use for any design or front-end work, without being asked - a product or landing page, a Mac, iPhone or iPad app screen, an app icon, a prototype or mock-up, motion, pictures, release notes, product copy, building from a Proto design, or reviewing any of it.
---

# /design

The kit's guides come from the `design` MCP server, a section at a time.

1. Call `design_route` with the task and the project's folder. It returns the router and this project's saved choices and corrections. Follow the router.
2. Read only the guides it names, with `design_guide` (for example `patterns`, `words/humanizer`).
3. Save what the project decides with `design_record`: the once-per-project parts choice, the current stage, and every correction the user makes.

## First run

If there's no `design_route` tool, the kit's server isn't installed yet. Ask the user once, then run:

    brew trust owencope/tap && brew install owencope/tap/design-kit && design-kit-setup

It installs the design server and maccontrol (which lets you see and use the Mac) for Claude Code, Codex and Cursor. Then tell the user to allow maccontrol in System Settings > Privacy & Security (Accessibility and Screen Recording) and to restart the agent.
