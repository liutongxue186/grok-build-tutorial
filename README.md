# Grok Build 怎么用？2026 xAI 终端编码 Agent 完整使用教程（安装 / 登录 / 实战 / FAQ）

> 想用 xAI（马斯克旗下）出的 **Grok Build** 在终端里写代码、改 Bug、跑测试，但不知道怎么装、怎么登录、怎么让它安全地改你的项目？这个仓库把 **Grok Build** 的安装、鉴权、核心命令、三种模式、实战工作流和常见问题一次讲清。
>
> **关键词**：Grok Build、Grok Build 教程、Grok Build 怎么用、xAI Grok Build、Grok 编码 Agent、Grok CLI、Grok 写代码、Grok 编程、SuperGrok Build、grok build 使用教程。

## Grok Build 是什么

**Grok Build** 是 xAI 推出的官方**终端编码 Agent（coding agent）**与命令行工具（CLI）。它不是「问一句答一句」的代码补全插件，而是能**读整个代码仓库、规划任务、改多文件、跑终端命令、看测试结果**的开发工作流助手。你用自然语言描述需求，它在终端里帮你规划、编辑、执行和验证。

官方说明：**Grok Build 目前处于 early beta，已面向所有 SuperGrok 与 X Premium+ 订阅用户开放**（部分文档提到对 Heavy 档用户优先，以官方实时页面为准）。

一句话类比：**Grok 4.6 是大脑，Grok Build 是能完成开发任务的工作台，`grok` 命令是从终端进入这个工作台的入口。**

## Grok Build 和 Build Mode 有什么区别

很多人会把这两个名字搞混，它们其实是**两个不同产品**：

| 维度 | Grok Build（本文主角） | Build Mode |
|------|------------------------|------------|
| 形态 | 终端 CLI 编码 Agent，需安装 | grok.com / App 内对话式建站，免安装 |
| 做什么 | 读仓库、改代码、跑测试、做工程任务 | 一句话生成网站 / App / 游戏 / 仪表盘并分享链接 |
| 面向人群 | 开发者、工程自动化 | 想快速做出可分享作品的人 |
| 订阅要求 | 所有 SuperGrok / X Premium+ | 早期 Beta 偏 SuperGrok Heavy |
| 典型命令 | `grok`、`grok -p "..."` | 在 grok.com 模式切换器选 Build |

本文只讲 **Grok Build（CLI 编码 Agent）** 的用法。

## 订阅要求与价格

要用 Grok Build，需要一个可用的 **SuperGrok 或 X Premium+** 订阅（或用 xAI API Key 走开发者额度）。

| 档位 | 官方价 | Grok Build 可用性 |
|------|--------|-------------------|
| **SuperGrok（标准）** | 30 美元/月（约 300 美元/年） | 可用，完整 Grok 4.6 能力 |
| SuperGrok Heavy | 300 美元/月 | 可用，更长上下文 + 多智能体并行 |
| X Premium+（附带） | 随 X 平台定价 | 可用，额度低于独立 SuperGrok |
| 免费版 | 免费 | 不可用 Grok Build |

> 国内用户想用人民币开通 SuperGrok，可走正规代充：SuperGrok 约 **¥218/月**、Heavy 约 **¥2180/月**，与官网等值（按汇率折算），优势在免国际卡、人民币直付、几分钟到账。实时价与开通方式见 [Grok 代充官网](https://grokvip.top)。

## 安装 Grok Build

### macOS / Linux / WSL

```bash
curl -fsSL https://x.ai/cli/install.sh | bash
```

安装完**关闭并重新打开终端**，验证命令可用：

```bash
grok --version
```

### Windows（PowerShell）

```powershell
powershell irm https://x.ai/cli/install.ps1 | iex
```

完成后重新打开 PowerShell，运行 `grok --version` 确认。

> 安全提醒：安装脚本从网络下载并执行，请只从 x.ai 官方文档复制命令、确认域名为 `x.ai`；企业环境按内部软件分发与安全审计流程安装。

## 登录与鉴权

进入你的项目目录，运行：

```bash
cd your-project
grok
```

首次启动通常会**打开浏览器完成 xAI 账号登录授权**。不同环境这样处理：

- **无浏览器 / 远程服务器 / 容器**：用设备码登录

  ```bash
  grok login --device-auth
  ```

- **用 API Key（环境变量，推荐脚本/CI 用）**：

  ```bash
  # macOS / Linux / WSL
  export XAI_API_KEY="xai-your-key"
  grok

  # Windows PowerShell（仅当前终端生效）
  $env:XAI_API_KEY = "xai-your-key"
  grok
  ```

> 不要把 API Key 写进代码、截图、README 或 Git 仓库。更合适的做法是配置系统环境变量、密钥管理服务或 CI 平台的 Secrets。

## 核心命令速查

| 命令 | 用途 |
|------|------|
| `grok` | 在当前项目启动交互式 TUI |
| `grok -p "..."` | 无头（headless）单次执行，适合脚本/CI |
| `grok inspect` | 查看当前目录发现的配置、规则、Skills、Hooks 与 MCP |
| `grok models` | 查看可用模型 |
| `grok login` / `grok login --device-auth` | 浏览器登录 / 设备码登录 |
| `grok agent stdio` | 以 ACP 协议接入 IDE 或其他宿主应用 |
| `grok mcp list` / `grok mcp doctor` | 查看 / 诊断已接入的 MCP 服务 |

## 三种模式：先计划，再执行，再审查

Grok Build 不是一上来就改文件。它支持三种模式，理解清楚能避免误改：

- **Code 模式（默认）**：`grok` 直接读、改、跑命令，改动立即生效。适合你很有把握的小任务。
- **Plan 模式**：`grok --mode plan`（会话内用 `/plan` 切换）。它列出完整方案与 diff，等你**审批**后再执行——新手和陌生仓库最推荐。
- **Ask 模式**：`grok --mode ask` 只读，能读代码、回答问题，但**不修改任何文件、不跑命令**。适合先理解项目。

## 分步使用教程

**第 1 步：先让它「只读」理解项目**
启动后先别急着改代码，输入：

```
Explain this repo. Identify the entry point, build command, test command, and the most important directories. Do not edit files yet.
```

也可以指向具体文件：

```
@src/main.ts Explain this file and its callers. Do not change anything.
```

**第 2 步：用 Plan 模式要方案**
复杂任务先 `/plan`，审查它会改哪些文件、有哪些风险，确认无误再让它执行。

**第 3 步：给出带约束的任务指令**
好的指令要包含**范围、约束、验收标准**。例如修复测试失败：

```
Investigate the failing tests in this repository. Requirements:
- Do not modify dependencies or lockfiles unless necessary.
- Identify the root cause before editing files.
- Make the smallest safe fix.
- Run the relevant tests and report the exact command and result.
Show a concise summary of changed files and remaining risks.
```

**第 4 步：审 diff、跑测试、再 commit**
查看 `git diff`，确认不该动的文件/依赖没被改；关键改动自己再跑一次完整测试或代码审查，最后再人工提交。

> 推荐提示词：「先给出计划，不要修改文件。等我确认后，再逐步执行每一步，并在每次执行命令前说明目的。」

## 实战示例：用 Grok Build 修一个失败测试

把上面第 3 步的指令直接贴进 TUI，Grok Build 会：读相关文件 → 定位根因 → 给出最小安全修改 → 跑测试验证 → 展示 diff 与风险摘要。你 review 后批准，它才落盘。这正是它和普通聊天补全工具最大的区别——**改完会用测试验证结果**。

## 进阶能力

- **并行子代理（Subagents）**：大任务会被拆给多个专用子代理**并行**处理，并支持在独立 Git worktree 中工作，互不干扰。
- **MCP / Skills / Hooks / 插件**：通过 MCP 接入数据库、私有 API、CI 等外部工具；把编码规范、测试步骤沉淀成项目规则（如 `AGENTS.md`），每次进仓库都有一致上下文。
- **兼容 Claude Code 生态**：官方说明 Grok Build 能读取 Claude Code 的插件、Skills、MCP、Agents、Hooks 与 `CLAUDE.md`，以及 `AGENTS.md` 文件族——已有规范有机会直接复用。
- **无头模式（Headless）**：用 `-p` 把 Agent 放进脚本、机器人或 CI：

  ```bash
  grok -p "Explain this codebase"
  grok -p "List TODO comments" --output-format json
  ```

  在 CI/Cron 中建议加 `--no-auto-update`，避免后台更新检查影响任务。
- **ACP 接入 IDE**：`grok agent stdio` 用 JSON-RPC 通过标准输入输出通信，便于 IDE/桌面工具接管会话与界面。

## Grok Build 能力一览

| 能力 | 说明 |
|------|------|
| 读仓库 / 解释架构 | 索引整个项目，讲清入口、依赖、关键目录 |
| 多文件编辑 | 一次任务可创建 / 修改多个文件 |
| 跑命令 | 执行安装、构建、测试、Lint 等终端命令 |
| Plan 先审后改 | 改动以 clean diff 展示，审批后才落盘 |
| 并行子代理 | 大任务拆给专用子代理并行，支持 worktree |
| MCP / Skills / Hooks | 接入外部工具，沉淀可复用工作流 |
| 无头模式 `-p` | 接入脚本、CI、自动化流水线 |
| ACP | 对接支持该协议的 IDE / 宿主应用 |

## 常见问题 FAQ

**Q：Grok Build 免费吗？**
不免费。它需要有效的 SuperGrok / X Premium+ 订阅，或用 xAI API Key 走开发者额度；免费版不可用 Grok Build。

**Q：Grok Build 和 Build Mode 是一个东西吗？**
不是。Grok Build 是终端 CLI 编码 Agent（需安装，面向开发者）；Build Mode 是 grok.com 内对话式建站工具（免安装，偏 Heavy）。详见上文对比表。

**Q：Windows 能装吗？**
可以。用 PowerShell 命令 `irm https://x.ai/cli/install.ps1 | iex` 安装，再 `grok --version` 验证。

**Q：没有浏览器（服务器 / 容器）怎么登录？**
用 `grok login --device-auth` 走设备码登录，或设置 `XAI_API_KEY` 环境变量用 API Key 鉴权。

**Q：默认模型是哪个？能换吗？**
当前默认模型已升级为 xAI 旗舰 **Grok 4.6**；可用 `grok models` 查看、在 `~/.grok/config.toml` 或会话内 `/model` 切换。模型名随官方更新调整，以实时文档为准。更多见 [Grok 4.6 发布说明](https://grokvip.top/guides/grok-4-6-release-2026/)。

**Q：它改错代码怎么办？**
默认会在操作前请求确认；生产项目建议先用 Ask/Plan 模式建立上下文，再逐条批准。所有改动以 diff 展示，可结合 `git diff` 与测试审查，关键改动自己再跑一次完整测试。

**Q：能把 Grok Build 接进 CI 吗？**
能。用 `grok -p "..." --output-format json` 无头模式接脚本/CI，建议加 `--no-auto-update`；自动写代码前确保隔离分支、最小权限令牌、命令白名单与人工合并审核都具备。

**Q：和 Claude Code / Codex 比如何？**
Grok Build 把 MCP 当作一等公民，原生支持终端闭环（读仓库→规划→执行→验证），并兼容 Claude Code 的插件/Skills/MCP/`CLAUDE.md` 与 `AGENTS.md`。选型看团队既有规范与模型偏好。

---

延伸阅读：
- [Grok 代充官网](https://grokvip.top) · [Grok Build 中文教程](https://grokvip.top/guides/grok-build-tutorial-2026/) · [Grok 写代码教程](https://grokvip.top/guides/grok-coding-tutorial-2026/)
- [SuperGrok 会员价格](https://grokvip.top/guides/grok-daichong-price-2026/) · [SuperGrok 和 Heavy 区别](https://grokvip.top/guides/grok-supergrok-vs-heavy-2026/) · [Grok 国内怎么用](https://grokvip.top/guides/grok-in-china-2026/)
- [Grok API 国内调用](https://grokvip.top/guides/grok-api-china-2026/) · [Grok 代充安全吗](https://grokvip.top/guides/grok-daichong-safe-2026/) · [Grok 国内充值总攻略](https://grokvip.top/guides/grok-recharge-china-guide-2026/)

> ⚠️ **免责声明**：本文为个人经验整理，非 xAI 官方指南。Grok Build 处于 early beta，命令、模型名、订阅要求与可用性随官方更新调整，请以 xAI 实时文档（x.ai/build）为准。代充服务处于相关平台服务条款（ToS）的灰区，存在账号风控可能，使用前请自行评估风险。价格随渠道波动，以实际下单页为准。请遵守所在地法律法规。
