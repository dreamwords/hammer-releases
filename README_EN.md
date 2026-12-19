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
  <a href="#homebrew">Homebrew</a>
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

Hammer is a quiet workspace for macOS. Connect the AI services you already use with your own subscriptions or API keys, then work with them on files on your Mac.

Say you and Claude have drafted a report from a folder of interview notes. Now you want Gemini to flag claims the interviews don’t support. Hand over the conversation, open the notes Gemini points to, and check each claim against the original, side by side.

## Switch models without starting over

- **Hand off a conversation.** Choose **Hand to another model** from the model menu and pick a connected service. The next model uses the conversation so far to continue the work. It’s a handy way to get a second opinion or keep going when you hit a limit.
- **Let Hammer pick a subscription.** Turn on **Pick by usage** in Settings. For each new conversation, Hammer weighs remaining quota and reset times across the subscriptions you select. You’ll see why it chose one below the message box. Picking another service here won’t change your default.

## Read the answer alongside the source

Click a local document link in a reply to open it on the right. Compare the answer with the original, then select a passage to quote in your next message. You can annotate replies you want to keep and export them to Obsidian.

- **Find a file.** Press `⌘K` to search workspace files, recent conversations, and common actions. The file tree shows Git status and lets you preview code, PDFs, and Excel spreadsheets.
- **Choose what the AI can do.** Start in **Read-only** for advice, then switch to **Ask** or **Auto-execute** when you’re ready to make changes. Expand an action in the conversation to see what the model read, edited, or ran.
- **Bring your tools.** Hammer supports project instructions, skills, hooks, MCP tools, and plugins. Support varies by service. Handing off a conversation doesn’t copy these settings to the next service.

## Make room to read

Press `⌘⇧I` for Immersive Mode. The conversation fills a warm, paper-like page in light mode, with softer text in dark mode. Move the pointer to the top edge to find conversations on the left or files and context on the right. Keep a document open beside the conversation when you want to compare them.

Use `⌘[` and `⌘]` to move back and forth between recent conversations. If new replies arrived while you were away, a marker shows where you left off.

## Work that takes more than one conversation

- **Projects** let a coordinator divide the work among parallel conversations. For a report, one can organize interview notes while others check figures and review the draft. See their findings in the overview and weigh in when there’s a decision to make.
- **Routines** take care of recurring work. Try “Every Friday, review this week’s meeting notes and list action items that still need an owner.” Choose a specific model or let each run use your current default.

---

## Supported model services

| Model service | Connection | Notes |
|---|---|---|
| **Claude** | Claude subscription / Anthropic API Key | Quota tracking for subscriptions; extended thinking on supported models |
| **ChatGPT** | ChatGPT sign-in | Persistent mode on GPT-6.3 Astra can carry out multi-step tasks and may use more quota |
| **Gemini** | Google account (via Antigravity CLI) | Native conversations, three permission modes, independent quota, two-way handoff |
| **Kimi** | Coding membership / Platform API Key | Supports both China and overseas endpoints |
| **DeepSeek** | API Key | Extended thinking and web search |
| **GLM** | Coding plan / API Key | Supports both China and overseas endpoints |
| **Xiaomi MiMo** | API Key | Direct Anthropic-compatible endpoint |
| **Custom gateways** | Any Anthropic-compatible endpoint | Configurable model lists and context windows |

---

## Install

Claude and ChatGPT don’t require a separate Claude Code installation. **For Gemini**, install the Google Antigravity command-line tool (`agy`), then connect your Google account under Settings → Model Services. The Antigravity desktop app alone isn’t enough.

### Direct download

1. Download the latest `.dmg` from [Releases](https://github.com/dreamwords/hammer-releases/releases/latest)
   - Choose `-arm64` for Apple Silicon (M-series), or the unsuffixed `.dmg` for Intel Macs
2. Open the `.dmg` and drag Hammer into **Applications**
3. Launch Hammer, connect a model service in onboarding, pick a working folder, and start talking

### Homebrew

```bash
brew tap dreamwords/hammer-releases https://github.com/dreamwords/hammer-releases
brew trust dreamwords/hammer-releases
brew install --cask hammer
```

Updates download in the background and install quietly on quit, without interrupting active work.

---

## Feedback

Found an issue or have an idea? Open an [Issue](https://github.com/dreamwords/hammer-releases/issues) or send logs directly through the in-app feedback entry.
