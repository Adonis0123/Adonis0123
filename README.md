<img width="100%" src="./assets/banner-header.svg" alt="Header banner" />

<p align="center">
  Frontend engineer based in Shenzhen (React · TypeScript).<br />
  Building CLI tools and workflows for coding agents, plus native macOS &amp; Windows utilities.
</p>

<!-- PROFILE_STATS:START -->
<p align="center">
  <b>43</b> published skills · runs in Claude Code · Codex · Cursor · Hermes · <b>468</b> public commits in the last 30 days
</p>
<!-- PROFILE_STATS:END -->

## Featured Projects

### [sideby](https://github.com/Adonis0123/sideby)

<a href="https://www.npmjs.com/package/sideby"><img src="./assets/badges/sideby-npm.svg" alt="npm version" /></a> <a href="https://github.com/Adonis0123/sideby/stargazers"><img src="./assets/badges/sideby-stars.svg" alt="Stars" /></a> <a href="https://github.com/Adonis0123/sideby/commits"><img src="./assets/badges/sideby-last-commit.svg" alt="Last commit" /></a>

Run work, personal and API-key accounts at the same time, without their configs drifting apart: Claude Code, Codex, Grok Build, pi and Antigravity CLI. Each account gets its own directory and terminal, while skills, hooks and settings stay linked to your main account; `sideby doctor --fix` repairs drift. One local panel and a macOS menu bar show every account's 5-hour and weekly quota, and `sideby next` starts the account with the most left. It never reads, prints or sends a credential value.

```bash
npm i -g sideby && sideby new claude work && sideby ui --background
```

<p>
<a href="https://github.com/Adonis0123/sideby">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adonis0123/sideby/main/docs/assets/panel-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Adonis0123/sideby/main/docs/assets/panel.png" />
    <img width="640" src="https://raw.githubusercontent.com/Adonis0123/sideby/main/docs/assets/panel.png" alt="sideby panel: every account's 5h and 7d quota, 7-day token usage and health in one page" />
  </picture>
</a>
</p>

### [Glossa](https://github.com/Adonis0123/glossa)

<a href="https://github.com/Adonis0123/glossa/stargazers"><img src="./assets/badges/glossa-stars.svg" alt="Stars" /></a> <a href="https://github.com/Adonis0123/glossa/commits"><img src="./assets/badges/glossa-last-commit.svg" alt="Last commit" /></a>

A native translator for Windows and macOS with F5 word lookup in context, in-place screenshot translation, on-device OCR, and offline language packs. Capture a rail ticket, click the booking code, and press Enter/Return to copy just that code.

[Windows](https://github.com/Adonis0123/glossa#windows-install) · [macOS](https://github.com/Adonis0123/glossa#macos-install) · [Shortcuts](https://github.com/Adonis0123/glossa#shortcuts) · [简体中文](https://github.com/Adonis0123/glossa/blob/main/README.zh-CN.md)

<p>
  <a href="https://github.com/Adonis0123/glossa">
    <img width="640" src="https://raw.githubusercontent.com/Adonis0123/glossa/refs/heads/main/docs/images/select-en.jpg" alt="A red train beside a glacier lake on a Vancouver to Jasper ticket, with Glossa highlighting only the booking code MAPLE42" />
  </a>
</p>

### [TypePilot](https://github.com/Adonis0123/typepilot)

<a href="https://github.com/Adonis0123/typepilot/stargazers"><img src="./assets/badges/typepilot-stars.svg" alt="Stars" /></a> <a href="https://github.com/Adonis0123/typepilot/commits"><img src="./assets/badges/typepilot-last-commit.svg" alt="Last commit" /></a>

A native input method switcher for Windows and macOS that remembers your input source per app — and lets you use English in Chrome's address bar while keeping Chinese on web pages. Built with a shared Rust core, zero polling, and an independent settings window.

[Windows](https://github.com/Adonis0123/typepilot#windows) · [macOS](https://github.com/Adonis0123/typepilot#macos) · [Releases](https://github.com/Adonis0123/typepilot/releases) · [简体中文](https://github.com/Adonis0123/typepilot/blob/main/README.zh-CN.md)

<p>
  <a href="https://github.com/Adonis0123/typepilot">
    <img width="640" src="https://raw.githubusercontent.com/Adonis0123/typepilot/main/docs/images/typepilot.png" alt="TypePilot showing per-app input source rules with separate Chrome address bar and web page settings" />
  </a>
</p>

### [agent-env](https://github.com/Adonis0123/agent-env)

<a href="https://github.com/Adonis0123/agent-env/stargazers"><img src="./assets/badges/agent-env-stars.svg" alt="Stars" /></a> <a href="https://github.com/Adonis0123/agent-env/commits"><img src="./assets/badges/agent-env-last-commit.svg" alt="Last commit" /></a>

One manifest for the rules and skills of every AI agent I run: Claude Code, Codex, Grok, Cursor, Hermes and cloud chat bots. It ships them as plugins with a visibility (public, personal, company or local), scans public and personal ones for home paths, emails and secrets before they are written, and `bin/agent-env doctor` checks every machine against the manifest. It also builds [agent-plugin-public](https://github.com/Adonis0123/agent-plugin-public), the plugin of shared rules and general skills you can install directly.

```bash
git clone https://github.com/Adonis0123/agent-env.git && cd agent-env
bin/agent-env check --manifest examples/demo/manifest/habits.toml
```

How my skill and plugin projects fit together:

```mermaid
flowchart LR
  SRC["My private rules, skills<br/>& plugin source"] --> GATE{"Allowlist export<br/>+ privacy scan"}
  GATE --> SK["adonis-skills"]
  GATE --> HK["hermes-kit"]
  SRC --> AE{"agent-env<br/>manifest + privacy scan"}
  AE --> PUB["agent-plugin-public"]
  SK --> HOSTS["Claude Code · Codex<br/>Grok Build · Cursor<br/>Hermes"]
  HK --> HOSTS
  PUB --> HOSTS
```

### [adonis-skills](https://github.com/Adonis0123/adonis-skills)

<a href="https://github.com/Adonis0123/adonis-skills/stargazers"><img src="./assets/badges/adonis-skills-stars.svg" alt="Stars" /></a> <a href="https://github.com/Adonis0123/adonis-skills/commits"><img src="./assets/badges/adonis-skills-last-commit.svg" alt="Last commit" /></a>

Agent-agnostic skills for coding agents: review loops, workflow gates, MCP setup, Git delivery and local environment audits. Works in Claude Code, Codex, Cursor, Hermes or any agent that reads `SKILL.md`. · [Live site](https://adonis-skills.vercel.app/)

```bash
npx skills add adonis0123/adonis-skills --list
```

### [hermes-kit](https://github.com/Adonis0123/hermes-kit)

<a href="https://github.com/Adonis0123/hermes-kit/stargazers"><img src="./assets/badges/hermes-kit-stars.svg" alt="Stars" /></a> <a href="https://github.com/Adonis0123/hermes-kit/commits"><img src="./assets/badges/hermes-kit-last-commit.svg" alt="Last commit" /></a>

Plugins, skills and field notes for running [Hermes Agent](https://github.com/NousResearch/hermes-agent) day to day, plus docs for a patched Hermes fork. The skills also install into Claude Code and Codex.

```bash
hermes skills tap add Adonis0123/hermes-kit
```

### [gemini-chrome-autoinstall](https://github.com/Adonis0123/gemini-chrome-autoinstall)

<a href="https://github.com/Adonis0123/gemini-chrome-autoinstall/stargazers"><img src="./assets/badges/gemini-chrome-autoinstall-stars.svg" alt="Stars" /></a> <a href="https://github.com/Adonis0123/gemini-chrome-autoinstall/commits"><img src="./assets/badges/gemini-chrome-autoinstall-last-commit.svg" alt="Last commit" /></a> <a href="https://github.com/Adonis0123/gemini-chrome-autoinstall/releases"><img src="./assets/badges/gemini-chrome-autoinstall-release.svg" alt="Latest release" /></a>

A self-healing wrapper that keeps [Gemini-in-Chrome](https://github.com/appsail/Gemini-in-Chrome) working after Chrome updates: it watches for version changes and repairs `Local State` only when it is safe to write. macOS and Windows.

```bash
curl -fsSL https://raw.githubusercontent.com/Adonis0123/gemini-chrome-autoinstall/master/install.sh | bash
```

## Skill of the Week

A different skill from [adonis-skills](https://github.com/Adonis0123/adonis-skills) every week.

<!-- SKILL_OF_WEEK:START -->
**[delete-comment](https://github.com/Adonis0123/adonis-skills/tree/HEAD/skills/delete-comment)** — Audit code comments (tautology/stale/excuse/decision/directive), prune noise, move decisions to ADRs, add comment ratchet.

```bash
npx skills add adonis0123/adonis-skills --skill delete-comment
```
<!-- SKILL_OF_WEEK:END -->

## Shipped This Week

My latest public commits, refreshed weekly.

<!-- SHIPPED_THIS_WEEK:START -->
- `typepilot` [♻️ refactor: separate platform sources and share the panel model](https://github.com/Adonis0123/typepilot/commit/2b1a377274eb26b36f3673d53c0d494eb4c84c53) · 2026-12-18
- `adonis-skills` [📝 docs: remove catalog context, product brief, and UI contract](https://github.com/Adonis0123/adonis-skills/commit/177924344ac99424888074ece2f8d37a993fec44) · 2026-12-18
- `stars` [starsieve: publish 2026-12-18 (507 public Items) (#14)](https://github.com/Adonis0123/stars/commit/e08b128e6f5f330361c0dce6ecfff39f94c91afe) · 2026-12-18
- `typepilot` [✨ feat(windows): add startup and update controls to settings](https://github.com/Adonis0123/typepilot/commit/736df81ac55d9a19a0bf3f835a6f62d717d0bafd) · 2026-12-18
- `glossa` [✨ feat(windows): verify and apply signed updates automatically](https://github.com/Adonis0123/glossa/commit/b96d78366c883fff1139d4786baaf5c054d951a7) · 2026-12-18
<!-- SHIPPED_THIS_WEEK:END -->

## More Projects

Auto-selected every week from my most recently pushed public repositories.

<!-- RECENT_REPOS:START -->
- **[stars](https://github.com/Adonis0123/stars)** - My GitHub stars and tech posts from X, sorted by starsieve (Tech: `ai-agents`, `awesome-list`, `developer-tools`, `github-stars` | Last update: 2026-12-18)
- **[npm-release-guide](https://github.com/Adonis0123/npm-release-guide)** - Publish npm packages without getting stuck on two-factor prompts: an agent skill and a plain-language guide (EN/中文) (Tech: `agent-skills`, `claude-code-plugin`, `npm`, `npm-publish`, `semantic-versioning` | Last update: 2026-12-16)
<!-- RECENT_REPOS:END -->

## Latest Releases

The newest release of each featured project, refreshed weekly.

<!-- LATEST_RELEASES:START -->
- **[gemini-chrome-autoinstall](https://github.com/Adonis0123/gemini-chrome-autoinstall)** [v0.6.11](https://github.com/Adonis0123/gemini-chrome-autoinstall/releases/tag/v0.6.11) · 2026-12-16
- **[sideby](https://github.com/Adonis0123/sideby)** [v0.69.1](https://github.com/Adonis0123/sideby/releases/tag/v0.69.1) · 2026-12-16
- **[glossa](https://github.com/Adonis0123/glossa)** [v0.6.0](https://github.com/Adonis0123/glossa/releases/tag/v0.6.0) · 2026-12-16
- **[typepilot](https://github.com/Adonis0123/typepilot)** [v0.1.0](https://github.com/Adonis0123/typepilot/releases/tag/v0.1.0) · 2026-12-16
- **[agent-env](https://github.com/Adonis0123/agent-env)** [v0.1.0](https://github.com/Adonis0123/agent-env/releases/tag/v0.1.0) · 2026-11-10
<!-- LATEST_RELEASES:END -->

## About Me

- Day job: frontend engineering with React, TypeScript, and Next.js.
- Side focus: coding-agent workflows (multi-account management, environment sync, reusable skills for Claude Code, Codex, Grok Build, Cursor, and Hermes) and native macOS / Windows desktop utilities ([Glossa](https://github.com/Adonis0123/glossa), [TypePilot](https://github.com/Adonis0123/typepilot)).
- Notes & write-ups: [TIL Garden](https://adonis-til.mintlify.app).

## Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=ts,react,nextjs,tailwind,nodejs,vite,rust,swift,electron,githubactions,docker,vercel&theme=light" alt="TypeScript, React, Next.js, Tailwind CSS, Node.js, Vite, Rust, Swift, Electron, GitHub Actions, Docker, Vercel" />
  </a>
</p>

<details>
<summary>Full tech stack details</summary>

### AI Agent Tooling

- Claude Code, Codex, Cursor, Grok Build, Antigravity, Hermes Agent
- Agent skills (`SKILL.md`), plugins, MCP servers

### Languages & Markup

- TypeScript, JavaScript, Rust, Swift
- HTML, CSS, Sass, Markdown, SVG, Regex

### Frameworks & Build

- React, Next.js, Astro, Tailwind CSS
- SwiftUI, Native Shell, Electron, Vite, Webpack, Express

### Runtime & Tools

- Node.js, Python, Git, VS Code, Figma
- GitHub, Cloudflare Workers

### Infra & DevOps

- PostgreSQL, Docker, GitHub Actions
- Nginx, Cloudflare, Vercel, Linux

</details>

## GitHub Stats

<p align="center">
  <a href="https://github.com/Adonis0123">
    <img height="170" src="./assets/cards/stats.svg" alt="GitHub stats for Adonis0123" />
  </a>
  <a href="https://github.com/Adonis0123">
    <img height="170" src="./assets/cards/top-langs.svg" alt="Top languages used by Adonis0123" />
  </a>
</p>

## Contact

<p align="left">
  <a href="https://github.com/Adonis0123">
    <img src="https://img.shields.io/badge/GitHub-Adonis0123-181717?style=for-the-badge&logo=github" alt="GitHub" />
  </a>
  <a href="mailto:adonis20210809@gmail.com">
    <img src="https://img.shields.io/badge/Email-adonis20210809@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Adonis0123/Adonis0123/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Adonis0123/Adonis0123/output/github-snake.svg" />
  <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/Adonis0123/Adonis0123/output/github-snake.svg" />
</picture>

<p align="center">
  <sub>This profile is refreshed weekly by <a href="https://github.com/Adonis0123/Adonis0123/blob/main/.github/workflows/profile-refresh.yml">GitHub Actions</a> — and edited by coding agents.</sub>
</p>

<img width="100%" src="./assets/banner-footer.svg" alt="Footer wave" />
