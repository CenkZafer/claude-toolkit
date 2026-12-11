---
name: tool-radar
description: Cenk's short list of tools Claude already researched and recommended, grouped by project type. Use whenever a new project is started, a repo is opened for the first time, a stack is chosen, tooling is added, security/payment code is involved, or the user asks which plugin, MCP, skill or tool to use.
---

# Tool Radar

1. Detect the project type from the repo (package.json, composer.json, framework files, folder names) or ask once if unclear.
2. Suggest only tools from **Core** plus the matching section. Max 5, free first, one short line each in simple language.
3. Never install without the user's OK. Suggest once per session.
4. Install scope: **Core** at user scope (once per machine). Everything else at project scope in that repo (`--scope project` for plugins and MCPs, `.claude/skills/` for skills), so it does not load in unrelated projects.

Only recommended tools are listed here; do not suggest tools that are not on this list.

## Core — every project (user scope)
- claude-code-setup (free) — install first on every machine: `/plugin install claude-code-setup@claude-plugins-official`
- security-guidance (free) — any code with user input, shell, HTML or auth
- Superpowers — bigger features: plan → test → review
- Caveman — long sessions, saves tokens
- /grill-me (free, MIT) — start of every new project or big decision, before any code: `npx -y skills add mattpocock/skills --skill grill-me --agent claude-code`

## Web — websites, store fronts, landing pages (project scope)
- UI/UX Pro Max, Web Quality — design and quality checks

## Backend / payment — invum, ERP, APIs (project scope)
- claude-security (paid plan) — payment / POS / auth code: `/claude-security`
- TDD — writing tests first
- Matt Pocock Skills — TypeScript projects

## Content / POD — videos, product and marketing texts (project scope)
- Remotion — videos with React
- Humanizer — product / marketing texts

## AI / automation side projects (project scope)
- Ollaya (ollaya.dev) — free local decision/classification models, Jev-compatible; laya:multilingual for Turkish
- Avibe — scheduled or monitored agent jobs with Telegram alerts; test in isolation first

## Updating
When the user says "add X to the radar", add one line under the right section, bump version in plugin.json, commit and push.
