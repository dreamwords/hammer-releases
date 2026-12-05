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
  <a href="#安装">Homebrew 安装</a>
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

模型一直在变，真正属于你的，是手头的工作、积累的上下文，和一段不被打扰的专注。

Hammer 是一座安静的 macOS 桌面工作台。不用打开终端，也不用在不同网页和窗口之间反复搬运上下文——你把常用的模型都接进来，剩下的，只管好好对话。

---

## 换模型，不搬家

同一个模型很难包打天下。想把复杂问题想透时用 Claude，换个视角推进时用 ChatGPT 或 Gemini，跑长上下文或日常试错时用 Kimi、DeepSeek、GLM、MiMo，或者接上你自己的自定义网关——在 Hammer 里，它们住在同一张列表里，新对话随手选。

- **随时跨服务交接**：聊到一半想换个脑子，或者遇上额度用完、限流、上下文已满，点一下「交给别的模型」——包括在 Claude、ChatGPT 与 Gemini 之间双向交接。接手的新模型会自己读懂前情，接着往下做，不用你从头复述。
- **整套工作环境跟着走**：项目里的 `CLAUDE.md` / `AGENTS.md`、技能（Skills）、钩子（Hooks）、MCP 工具与插件，都落在同一块地基上。换模型像请另一位搭档接班，而不是重新收拾一张书桌。

---

## 不是聊天框，是一张能干活的工作台

好结果不只取决于模型多聪明，也取决于它能不能真正看到你的文件、用上工具、守住你定下的规矩。

- **手边的一切都能直接用**：内置带 Git 状态的文件树，本地文档、代码、PDF、Excel 随点随看；看到关键段落选中即可引用进对话，图片和文件直接拖进输入框；觉得有价值的回答可以随时加标注，一键导出到 Obsidian。
- **每一步透明，边界由你掌握**：提供「只读 / 需确认 / 自动执行」三档权限。AI 读了哪个文件、改了哪几行、跑了什么命令，都会安静地展开在过程行里；扩展思考实时可见，各服务的用量与额度也在侧边栏一目了然。

---

## 从一段对话，长出持续的协作

真实的工作往往不止一来一回。

- **多对话，从容并行**：按分组、颜色与排序打理十几条线，历史永久保留。谁在干活、谁已经做完等你去看，侧边栏一眼清楚；切去忙别的也不必盯着，完成后会安静弹一条系统通知。
- **项目（Projects）**：把一件需要多线推进的事交给一位协调者。它分派多个线程并行调研、写作与核对，把结论直接摊开给你看，只在需要你拍板时递上选择卡片。
- **定时任务（Routines）**：把需要定期留心的事交给它按日程看一眼——有新情况才汇报，风平浪静就不打扰。

---

## 让人放松下来的阅读与对话

长时间和 AI 协作，最消耗人的往往不是任务本身，而是密密麻麻的指标、闪烁的状态和刺眼的界面。Hammer 尽量把技术退到幕后——token 数、模型 ID、报错堆栈默认藏好，把舞台留给对话。

- **纸质阅读感**：浅色是柔和的暖白纸面，深色压低前景亮度，像翻开一页书，看一整天也不刺眼。
- **呼吸感与沉浸感**：段落、轮次与代码块之间留着克制的空白，装饰元素退回中性灰，让你很快忘记界面的存在。
- **像和一位熟悉的搭档共事**：给你的 AI 起个名字、换张头像，也给自己留一席之地。希望每天打开 Hammer 的那一刻，你是松弛的。

---

## 支持的模型服务

| 模型服务 | 接入方式 | 说明 |
|---|---|---|
| **Claude** | 账号订阅登录 / Anthropic API Key | 完整原生能力，支持官方用量查看与扩展思考 |
| **ChatGPT** | ChatGPT 账号登录 | 独立管理账号、模型与用量 |
| **Gemini** | Google 账号（通过 Antigravity CLI） | 原生对话、三档权限与独立额度，支持与其他服务双向交接 |
| **Kimi** | 编程会员 / Platform API Key | 支持国内与海外节点 |
| **DeepSeek** | API Key | 支持深度思考与联网搜索 |
| **GLM** | 编程套餐 / API Key | 支持国内与海外节点 |
| **Xiaomi MiMo** | API Key | 官方 Anthropic 兼容接口直连 |
| **自定义网关** | 任意 Anthropic 协议兼容端点 | 支持自定义模型列表与上下文窗口 |

---

## 安装

Hammer 内置所需运行环境，无需提前在终端安装命令行工具。

### 直接下载

1. 前往 [Releases](https://github.com/dreamwords/hammer-releases/releases/latest) 下载最新版 `.dmg`
   - Apple Silicon（M 系列芯片）选带 `-arm64` 的安装包；Intel 芯片选不带架构后缀的安装包
2. 打开 `.dmg`，将 Hammer 拖入「应用程序」
3. 打开后按引导连接任意一家模型服务，选好工作目录，就可以开始第一段对话

### 通过 Homebrew

```bash
brew tap dreamwords/hammer-releases https://github.com/dreamwords/hammer-releases
brew trust dreamwords/hammer-releases
brew install --cask hammer
```

后续版本会在后台自动检查更新，退出应用时静默安装，不打断正在进行的工作。

---

## 关于

Hammer 由孟岩和小主在日常使用中一点一点打磨出来。我们自己每天都在用，也希望它能陪你安静地把事情做好。

特别感谢耳总，为 Hammer 设计了既克制又可爱的图标和默认头像。

遇到问题或有想法，欢迎在 [Issues](https://github.com/dreamwords/hammer-releases/issues) 里告诉我们，也可以直接在应用内的反馈入口提交日志。
