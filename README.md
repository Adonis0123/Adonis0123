<img width="100%" src="./assets/banner-header.svg" alt="Header banner" />

<p align="center">
  Frontend engineer based in Shenzhen (React · TypeScript).<br />
  Mostly building CLI tools, reusable skills, and everyday workflows for coding agents.
</p>

<!-- PROFILE_STATS:START -->
<p align="center">
  <b>43</b> published skills · runs in Claude Code · Codex · Cursor · Hermes · <b>420</b> public commits in the last 30 days
</p>
<!-- PROFILE_STATS:END -->

## Featured Projects

### [sideby](https://github.com/Adonis0123/sideby)

<a href="https://www.npmjs.com/package/sideby"><img src="./assets/badges/sideby-npm.svg" alt="npm version" /></a> <a href="https://github.com/Adonis0123/sideby/stargazers"><img src="./assets/badges/sideby-stars.svg" alt="Stars" /></a> <a href="https://github.com/Adonis0123/sideby/commits"><img src="./assets/badges/sideby-last-commit.svg" alt="Last commit" /></a>

Run work, personal and API-key accounts at the same time, without their configs drifting apart: Claude Code, Codex, Grok Build and pi, plus quota for Antigravity. Each account gets its own directory and terminal, while skills, hooks and settings stay linked to your main account; `sideby doctor --fix` repairs drift. One local panel and a macOS menu bar show every account's 5-hour and weekly quota, and `sideby next` starts the account with the most left. It never reads, prints or sends a credential value.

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

A macOS menu bar app for selecting words from screenshots and translating text in place. Capture a rail ticket, click the booking code, and press Return to copy just that code.

[Install](https://github.com/Adonis0123/glossa#install) · [Shortcuts](https://github.com/Adonis0123/glossa#shortcuts) · [简体中文](https://github.com/Adonis0123/glossa/blob/main/README.zh-CN.md)

<p>
  <a href="https://github.com/Adonis0123/glossa">
    <img width="640" src="https://raw.githubusercontent.com/Adonis0123/glossa/refs/heads/main/docs/images/select-en.jpg" alt="A red train beside a glacier lake on a Vancouver to Jasper ticket, with Glossa highlighting only the booking code MAPLE42" />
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
**[decision-first-technical-writing](https://github.com/Adonis0123/adonis-skills/tree/HEAD/skills/decision-first-technical-writing)** — Create, rewrite, or review internal technical design documents after decisions are settled or while proposals and open questions are explicitly labeled.

```bash
npx skills add adonis0123/adonis-skills --skill decision-first-technical-writing
```
<!-- SKILL_OF_WEEK:END -->

## Shipped This Week

My latest public commits, refreshed weekly.

<!-- SHIPPED_THIS_WEEK:START -->
- `sideby` [🔖 chore(release): v0.68.0](https://github.com/Adonis0123/sideby/commit/674f07e26e839543a3cfe32c1f2fd86d96b7155d) · 2026-12-14
- `sideby` [✨ feat(unattended): keep one card per matter and no pending decisions from evals](https://github.com/Adonis0123/sideby/commit/3b4b188e705e6eea78bbb4728c5d9f0cdcbd7139) · 2026-12-14
- `sideby` [🔖 chore(release): v0.67.0](https://github.com/Adonis0123/sideby/commit/3be7fa90588c341effe102ced0d00edf0578732e) · 2026-12-14
- `sideby` [✨ feat(unattended): show urgent Pending Decisions in a short list with a Pending Summary](https://github.com/Adonis0123/sideby/commit/5c8394024f47719dd921a10c3652d6a7925c8441) · 2026-12-14
- `agent-plugin-public` [✨ feat: update the adonis-public plugin generated by agent-env](https://github.com/Adonis0123/agent-plugin-public/commit/afed752bd8391a2d44cec1c8c6714c5f99ea499b) · 2026-12-14
<!-- SHIPPED_THIS_WEEK:END -->

## More Projects

Auto-selected every week from my most recently pushed public repositories.

<!-- RECENT_REPOS:START -->
- **[stars](https://github.com/Adonis0123/stars)** - My GitHub stars and tech posts from X, sorted by starsieve (Last update: 2026-12-14)
- **[starsieve](https://github.com/Adonis0123/starsieve)** - Sort your GitHub stars and X likes/bookmarks into a browsable collection; any agent can be the classifier (Last update: 2026-12-10)
<!-- RECENT_REPOS:END -->

## Latest Releases

The newest release of each featured project, refreshed weekly.

<!-- LATEST_RELEASES:START -->
- **[sideby](https://github.com/Adonis0123/sideby)** [v0.68.0](https://github.com/Adonis0123/sideby/releases/tag/v0.68.0) · 2026-12-14
- **[glossa](https://github.com/Adonis0123/glossa)** [v0.1.0](https://github.com/Adonis0123/glossa/releases/tag/v0.1.0) · 2026-12-14
- **[gemini-chrome-autoinstall](https://github.com/Adonis0123/gemini-chrome-autoinstall)** [v0.6.10](https://github.com/Adonis0123/gemini-chrome-autoinstall/releases/tag/v0.6.10) · 2026-11-26
- **[agent-env](https://github.com/Adonis0123/agent-env)** [v0.1.0](https://github.com/Adonis0123/agent-env/releases/tag/v0.1.0) · 2026-11-10
<!-- LATEST_RELEASES:END -->

## About Me

- Day job: frontend engineering with React, TypeScript, and Next.js.
- Side focus: multi-account management, environment sync, reusable skills, and browser/CLI utilities for coding agents (Claude Code, Codex, Grok Build, Cursor, and Hermes).
- Notes & write-ups: [TIL Garden](https://adonis-til.mintlify.app).

## Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=ts,react,nextjs,tailwind,nodejs,vite,electron,githubactions,docker,vercel&theme=light" alt="TypeScript, React, Next.js, Tailwind CSS, Node.js, Vite, Electron, GitHub Actions, Docker, Vercel" />
  </a>
</p>

<details>
<summary>Full tech stack details</summary>

### AI Agent Tooling

- Claude Code, Codex, Cursor, Grok Build, Hermes Agent
- Agent skills (`SKILL.md`), plugins, MCP servers

### Languages & Markup

- HTML, CSS, JavaScript, TypeScript
- Sass, Markdown, SVG, Regex

### Frameworks & Build

- React, Next.js, Astro, Tailwind CSS
- Electron, Vite, Webpack, Express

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
