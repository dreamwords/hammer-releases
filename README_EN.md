<p align="center">
  <img src="images/hammer-icon.png" width="88" alt="Hammer" />
</p>

<h1 align="center">Hammer</h1>

<p align="center">
  A calm desktop home for every AI you work with.
</p>

<p align="center">
  Claude · ChatGPT · Gemini · Kimi · DeepSeek · GLM · MiMo · Custom Gateways
</p>

<p align="center">
  <a href="https://github.com/dreamwords/hammer-releases/releases/latest"><strong>Download for macOS →</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#install">Homebrew</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/dreamwords/hammer-releases/releases">Releases</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="README.md">中文</a>
</p>

<p align="center">
  <sub>macOS 13 or later · Apple Silicon &amp; Intel · Auto-updates</sub>
</p>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/screenshot-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="images/screenshot-light.png" />
    <img src="images/screenshot-light.png" alt="Hammer interface preview" width="100%" />
  </picture>
</p>

<br />

Models keep changing. What stays yours is the work in front of you, the context you have built, and an uninterrupted stretch of focus.

Hammer is a quiet macOS desktop workspace. No terminal required, no shuttling context across tabs and windows — bring the models you already use under one roof, and leave the rest to the conversation.

---

## Switch models, not your desk

No single model is right for every job. Reach for Claude when thinking deeply, ChatGPT or Gemini for a second angle, Kimi, DeepSeek, GLM, or MiMo for long context and everyday iteration, or your own custom gateway — in Hammer, they live in one list, ready for any new conversation.

- **Seamless cross-service handoff**: Want another mind halfway through a conversation, or hit a quota, rate limit, or full context window? Pick **Hand to another model** — including two-way handoffs between Claude, ChatGPT, and Gemini. The incoming model reads the conversation itself and picks up right where you left off.
- **Your workspace comes with you**: Project `CLAUDE.md` / `AGENTS.md`, skills, hooks, MCP tools, and plugins all sit on the same foundation. Switching models feels like welcoming a colleague to take the baton, not moving into a new office.

---

## Not a chat box — a workspace that gets real work done

Good outcomes depend as much on the workspace as on the model — what files it can read, what tools it can use, and whether it respects the boundaries you set.

- **Everything within reach**: A built-in file tree with Git status, inline previews for code, docs, PDFs, and Excel sheets; select any passage to quote it straight into the conversation, drag in files or images, and annotate memorable replies for one-click export to Obsidian.
- **Transparent, on your terms**: Choose between **Read-only**, **Ask**, and **Auto-execute** at any time. Every file read, edit, and command unfolds quietly in collapsible process rows; extended thinking streams live, and each service's quota and usage sit cleanly in the sidebar.

---

## From one conversation to ongoing collaboration

Real work rarely fits inside a single prompt and reply.

- **Many conversations, calmly organized**: Group, color-code, and reorder a dozen parallel threads with full preserved history. The sidebar shows what is still running and what is waiting for you, and a quiet system notification lets you know when a turn finishes while you are away.
- **Projects**: Hand a multi-part effort to a coordinator. It delegates parallel threads to research, draft, and verify, lays the conclusions out clearly in front of you, and surfaces decision cards only when you need to choose.
- **Routines**: Schedule recurring check-ins — Hammer speaks up when something new turns up, and stays quiet when all is calm.

---

## Built to let you exhale

What wears you down in long AI sessions is rarely the work itself — it is the wall of counters, blinking indicators, and harsh contrast. Hammer keeps technical noise out of sight by default: token counts, model IDs, and stack traces stay tucked away until you ask for them.

- **Paper-like reading**: Warm off-white in Light Mode, softened foreground brightness in Dark Mode — designed to read like an open book over hours of focus.
- **Room to breathe**: Deliberate spacing around paragraphs, turns, and code blocks, with neutral gray chrome that recedes into the background.
- **A familiar companion**: Give your AI a name and an avatar, and set one for yourself. Opening Hammer should feel like sitting down at a desk you enjoy.

---

## Supported model services

| Model service | Connection | Notes |
|---|---|---|
| **Claude** | Claude subscription / Anthropic API Key | Full native capabilities, official quota tracking, and extended thinking |
| **ChatGPT** | ChatGPT sign-in | Independent account, model list, and quota tracking |
| **Gemini** | Google account (via Antigravity CLI) | Native conversations, three permission modes, independent quota, two-way handoff |
| **Kimi** | Coding membership / Platform API Key | Supports both China and overseas endpoints |
| **DeepSeek** | API Key | Extended thinking and web search |
| **GLM** | Coding plan / API Key | Supports both China and overseas endpoints |
| **Xiaomi MiMo** | API Key | Direct Anthropic-compatible endpoint |
| **Custom gateways** | Any Anthropic-compatible endpoint | Configurable model lists and context windows |

---

## Install

Hammer bundles its required runtime — no terminal or CLI setup needed.

### Direct download

1. Download the latest `.dmg` from [Releases](https://github.com/dreamwords/hammer-releases/releases/latest)
   - Choose `-arm64` for Apple Silicon (M-series), or the unsuffixed `.dmg` for Intel Macs
2. Open the `.dmg` and drag Hammer into **Applications**
3. Launch Hammer, connect any model service in onboarding, pick a working folder, and start talking

### Homebrew

```bash
brew tap dreamwords/hammer-releases https://github.com/dreamwords/hammer-releases
brew trust dreamwords/hammer-releases
brew install --cask hammer
```

Updates download in the background and install quietly on quit, without interrupting active work.

---

## About

Built by Meng Yan and Xiaozhu out of daily use. We live in Hammer every day, and hope it gives you a calmer way to get meaningful work done.

Special thanks to Ear for designing Hammer's restrained, charming icon and default avatars.

Found an issue or have an idea? Open an [Issue](https://github.com/dreamwords/hammer-releases/issues) or send logs directly through the in-app feedback entry.
