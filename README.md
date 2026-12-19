<p align="center">
  <img src="images/hammer-icon.png" width="88" alt="Hammer" />
</p>

<h1 align="center">Hammer</h1>

<p align="center">
  一个安静的桌面，安放你所有正在用的 AI。
</p>

<p align="center">
  Claude · ChatGPT · Gemini · Kimi · DeepSeek · GLM · MiMo · 自定义网关
</p>

<p align="center">
  <a href="https://github.com/dreamwords/hammer-releases/releases/latest"><strong>下载 macOS 版 →</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#通过-homebrew">Homebrew 安装</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/dreamwords/hammer-releases/releases">更新日志</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="README_EN.md">English</a>
</p>

<p align="center">
  <sub>macOS 13 及以上 · 支持 Apple Silicon 与 Intel · 自动更新</sub>
</p>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/screenshot-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="images/screenshot-light.png" />
    <img src="images/screenshot-light.png" alt="Hammer 界面预览" width="100%" />
  </picture>
</p>

<br />

Hammer 是一张安静的 macOS 工作台。你可以用自己的订阅或 API Key，把常用的 AI 接到一起，和它们一起处理 Mac 上的文件。

比如，你和 Claude 对着几份访谈记录写了一篇初稿。现在想请 Gemini 挑挑毛病，看看哪些结论缺少原文支持。你可以把这段对话交给它，再把它提到的原文打开，放在回答旁边，逐条核对。

## 换模型，不用从头讲起

- **聊到一半，交给另一位搭档。** 在模型菜单里点「交给别的模型」，选一家已连接的服务。接手的模型会根据前面的对话继续工作。想听听第二种意见，或是这家的额度用完了，都可以这样换。
- **新开对话，按用量自动选。** 在「设置 → 新对话默认使用」里勾选「按用量自动选」，Hammer 会根据剩余额度和重置时间，从你选中的订阅里挑一家。输入框下方会告诉你为什么选它。临时换一家，只影响这次对话。

## 把回答和原文摆在一起

点开回答里的本地文档链接，原文就在右侧打开。你可以一边读回答，一边对照原文，选中一段引用到下一条消息里。值得留住的回答，可以加上标注，导出到 Obsidian。

- **找文件。** 按 `⌘K` 搜索工作区文件、最近的对话或常用操作。文件树里能看到 Git 状态，也能预览代码、PDF 和 Excel 表格。
- **决定 AI 能做什么。** 只想听建议时用「只读」，准备动手时再选「需确认」或「自动执行」。展开对话里的操作记录，可以看它读了什么、改了哪里、运行了哪些命令。
- **沿用熟悉的工具。** Hammer 支持项目指令、技能、钩子、MCP 工具和插件。不同服务能用的工具和规则有所不同，交接对话并不会把这些设置一并复制过去。

## 需要专心时，只留一页对话

按 `⌘⇧I` 进入沉浸模式。浅色像一张暖白的纸，深色下文字也不会太亮。指针移到窗口顶边，左边可以找其他对话，右边可以看文件和上下文。要仔细对照时，点「并排」把文件留在手边。

切走也不用记住读到了哪儿。用 `⌘[` 和 `⌘]` 在最近看过的对话间来回切换，有新回复时，「上次读到这里」会标出你离开的地方。

## 有些事，一次对话做不完

- **项目**适合几件事同时推进。比如写报告时，让协调者安排不同的对话分别梳理访谈、核对数字、审阅初稿。你在总览里看结论，遇到分歧再做决定。
- **约定**适合反复要做的事。比如「每周五看看这周的会议记录，列出还没人跟进的事」。可以指定模型，也可以让它每次运行时跟随当时的默认设置。

---

## 支持的模型服务

| 模型服务 | 接入方式 | 说明 |
|---|---|---|
| **Claude** | 账号订阅登录 / Anthropic API Key | 订阅支持查看额度；支持的模型可开启扩展思考 |
| **ChatGPT** | ChatGPT 账号登录 | GPT-6.3 Astra 可开启「持续模式」推进多阶段任务，可能消耗更多额度 |
| **Gemini** | Google 账号（通过 Antigravity CLI） | 原生对话、三档权限与独立额度，支持与其他服务双向交接 |
| **Kimi** | 编程会员 / Platform API Key | 支持国内与海外节点 |
| **DeepSeek** | API Key | 支持深度思考与联网搜索 |
| **GLM** | 编程套餐 / API Key | 支持国内与海外节点 |
| **Xiaomi MiMo** | API Key | 官方 Anthropic 兼容接口直连 |
| **自定义网关** | 任意 Anthropic 协议兼容端点 | 支持自定义模型列表与上下文窗口 |

---

## 安装

使用 Claude 或 ChatGPT 不需要另装 Claude Code。**如果要用 Gemini**，请先安装 Google Antigravity 命令行工具（`agy`），再到「设置 → 模型服务」连接 Google 账号。只安装 Antigravity 桌面应用还不够。

### 直接下载

1. 前往 [Releases](https://github.com/dreamwords/hammer-releases/releases/latest) 下载最新版 `.dmg`
   - Apple Silicon（M 系列芯片）选带 `-arm64` 的安装包；Intel 芯片选不带架构后缀的安装包
2. 打开 `.dmg`，将 Hammer 拖入「应用程序」
3. 打开后按引导连接模型服务，选好工作目录，就可以开始第一段对话

### 通过 Homebrew

```bash
brew tap dreamwords/hammer-releases https://github.com/dreamwords/hammer-releases
brew trust dreamwords/hammer-releases
brew install --cask hammer
```

后续版本会在后台自动检查更新，退出应用时静默安装，不打断正在进行的工作。

---

## 反馈

遇到问题或有想法，欢迎在 [Issues](https://github.com/dreamwords/hammer-releases/issues) 里告诉我们，也可以直接在应用内的反馈入口提交日志。
