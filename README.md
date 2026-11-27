# Grok Build 怎么用？2026 xAI 终端编码 Agent 完整使用教程（安装 / 登录 / 实战 / FAQ）

> 📌 **最后更新：2026 年 11 月 27 日** ｜ 订阅档位与付款方式已按 11 月口径更新；CLI 安装、命令与实战章节保持不变，以官方实时文档为准。

> 想用 xAI（马斯克旗下）出的 **Grok Build** 在终端里写代码、改 Bug、跑测试，但不知道怎么装、怎么登录、怎么让它安全地改你的项目？这个仓库把 **Grok Build** 的安装、鉴权、核心命令、三种模式、实战工作流和常见问题一次讲清。
>
> **关键词**：Grok Build、Grok Build 教程、Grok Build 怎么用、xAI Grok Build、Grok 编码 Agent、Grok CLI、Grok 写代码、Grok 编程、SuperGrok Build、Grok Build 开源、Grok Build 手机版、grok build 使用教程。

## 最近更新（截至 2026-11-27）

| 时间 | 变化 | 对你的影响 |
|------|------|-----------|
| 2026-07-14 | **Grok Build 正式开源**，源码公开在 GitHub `xai-org/grok-build`（Rust、Apache-2.0） | 可自行审计代码、fork 自用，不必只信安装脚本 |
| 2026-08-07 | CLI **1.0.0 正式版**发布（不再只是 early beta） | 稳定性、错误恢复、Markdown 渲染改善 |
| 2026-08-12 | 当时旗舰模型接入 Grok Build | 默认模型随官方更新调整 |
| 2026-08-15 | CLI 更新至 **1.0.5** | 建议保持版本更新 |
| 2026-08-19/20 | **Build 放开给全体当时会员档与 X Premium**，上线 grok.com / iOS / Android | 不装终端也能用「一句话建站」，手机可用 |
| 2026-10 | 官方订阅改为 **The X Subscription 四档**（Plus / Premium / Super / Ultra），结账页陆续开放支付宝／银联 | 订阅名与价格口径已变，见下方「订阅要求与价格」 |

> 版本与可用性变动很快，本页事实以官方公告（x.ai/news）与实时文档为准。

## Grok Build 是什么

**Grok Build** 是 xAI 推出的官方**终端编码 Agent（coding agent）**与命令行工具（CLI）。它不是「问一句答一句」的代码补全插件，而是能**读整个代码仓库、规划任务、改多文件、跑终端命令、看测试结果**的开发工作流助手。你用自然语言描述需求，它在终端里帮你规划、编辑、执行和验证。

可用性：**Grok Build CLI 已于 2026-08-07 发布 1.0.0 正式版**（此前为 early beta），面向 **The X Subscription 与 X Premium 订阅用户**开放；免费档官方未宣布开放。订阅档名与价格见下方专节。

另一个重要事实：**Grok Build 是开源的。** 源码公开在 GitHub `xai-org/grok-build`，用 **Rust** 编写、**Apache-2.0** 许可，社区已累积约 **2.6 万 star / 4.9 千 fork**（2026-08 数据）。这意味着你可以自己读代码、审计它到底会对你的项目做什么，而不是盲信一条安装脚本——对企业和注重安全的开发者是关键加分项。

> 注意：官方仓库描述现已使用 **SpaceXAI** 这一名称（原 xAI），产品域名仍为 `x.ai`。本文沿用大众更熟悉的「xAI」表述。

一句话类比：**当前 Grok 模型是大脑，Grok Build 是能完成开发任务的工作台，`grok` 命令是从终端进入这个工作台的入口。**

## Grok Build CLI 和 Build 模式（网页 / 手机）有什么区别

这是最容易搞混的一点，务必分清：**xAI 现在用同一个「Grok Build」品牌，覆盖了两种完全不同的形态。** 你搜到的教程可能讲的不是你要用的那个。

| 维度 | Grok Build CLI（本文主角） | Build 模式（网页 / iOS / Android） |
|------|---------------------------|-----------------------------------|
| 形态 | 终端编码 Agent，需安装 | Grok 对话内建站，免安装 |
| 做什么 | 读仓库、改代码、跑测试、做工程任务 | 一句话生成网站 / App / 游戏 / 仪表盘并发布 |
| 跑在哪 | **你自己的电脑**（本地文件与命令） | xAI 云端 |
| 面向人群 | 开发者、工程自动化、CI | 想快速做出可分享成品的人 |
| 订阅要求 | The X Subscription / X Premium | **现行会员档与 X Premium**（2026-08-20 起放开） |
| 产物去向 | 直接改你的 Git 仓库 | 发布到 `grok.me` 域名或你自有域名，可导出源码 / GitHub |
| 典型入口 | `grok`、`grok -p "..."` | grok.com 或 App 里切到 Build |

简单判断：**要它改你已有的项目 → 用 CLI；想从零做个能分享的成品 → 用 Build 模式。** 本文重点讲 **CLI**，因为它才是真正进入日常开发工作流的那一环。

Build 模式（网页 / 手机）在 2026-08 放开后还支持：子代理、浏览器操作、数据库与 Secrets、Connectors 接外部数据、发布后可设「仅自己 / 知道链接可访问 / 完全公开」，以及把作品设为可 remix。

## 订阅要求与价格

要用 Grok Build，需要一个可用的 **The X Subscription 或 X Premium** 订阅（或用 xAI API Key 走开发者额度）。

| 档位 | 月付（美元） | 年付（美元） | 共享用量 | Grok Bot |
|------|--------------|--------------|----------|----------|
| Plus | 8 | 80 | 基础量 | 不含 |
| **Premium** | 30 | 300 | 4 倍基础量 | 含 |
| Super | 100 | 1000 | 15 倍基础量 | 含 |
| Ultra | 200 | 2000 | 50 倍基础量 | 含 |
| 免费版 | 免费 | 免费 | — | 官方未开放 Grok Build |

> 用量倍数以 **Plus 为基准**，按算力动态计算、每周刷新并有周上限，**不是固定任务数或不限量**。Grok、Grok Bot 与 Cursor 中的 Grok 模型共用一个额度池；在 Cursor 里调用第三方模型、以及 Grok API 均单独计费。CLI 与 Build 模式都吃这个池子，各档可见型号与功能以账号内实际显示为准。

> **老用户说明**：原 SuperGrok / Heavy 档保留原价，且切换到新套餐后**不可撤销**，换档前先核对原有额度与权益。存量档的人民币参考价约 **¥218/月**、**¥2180/月**；现行四档不写死人民币价，档位与实时价见 [Grok 代充官网](https://grokvip.top) 下单页。

> **国内付款**：2026 年 10 月底起官方结账页陆续开放支付宝／银联，账单国家选 China 后若出现 Alipay 即可直付；覆盖是灰度，以自己页面显示为准，也可走人民币代充。订阅默认自动续费，取消须至少提前 24 小时。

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
| 开源可审计 | Rust 实现，Apache-2.0，源码见 `xai-org/grok-build` |
| 本地优先 | 代码在你自己机器上读写，适合在意源码外传的团队 |

## 常见问题 FAQ

**Q：Grok Build 免费吗？**
不免费。它需要有效的 The X Subscription / X Premium 订阅，或用 xAI API Key 走开发者额度；免费版不可用 Grok Build。

**Q：Grok Build 和 Build 模式是一个东西吗？**
同一品牌下的两种形态。Grok Build **CLI** 是终端编码 Agent（需安装，改你本地仓库，面向开发者）；**Build 模式**在 grok.com / iOS / Android 里，免安装、对话式建站，发布后给 `grok.me` 域名。2026-08-20 起 Build 模式已对当时全体会员档与 X Premium 开放。现行订阅档名见上方「订阅要求与价格」。详见上文对比表。

**Q：Grok Build 开源吗？源码在哪？**
开源。仓库为 GitHub `xai-org/grok-build`，Rust 编写、Apache-2.0 许可，2026-07-14 起公开。可以读、可以 fork 自用；但它是内部仓库的定期导出，官方**不接受外部 PR**，所以「开源」指许可与可读性，不等于开放共建。

**Q：手机上能用 Grok Build 吗？**
CLI 不行（它是终端工具）。但 2026-08-20 起 **Build 模式已上线 iOS 与 Android**，用手机也能一句话生成并发布网站 / App / 游戏 / 仪表盘。想在手机上改现有代码仓库，目前仍需电脑端 CLI。

**Q：当前是什么版本？怎么更新？**
CLI 已进入 **1.0.x 正式版**（1.0.0 于 2026-08-07 发布，1.0.5 于 08-15）。用 `grok --version` 看版本；默认会自动检查更新，CI 场景建议加 `--no-auto-update` 保持可复现。

**Q：Windows 能装吗？**
可以。用 PowerShell 命令 `irm https://x.ai/cli/install.ps1 | iex` 安装，再 `grok --version` 验证。

**Q：没有浏览器（服务器 / 容器）怎么登录？**
用 `grok login --device-auth` 走设备码登录，或设置 `XAI_API_KEY` 环境变量用 API Key 鉴权。

**Q：默认模型是哪个？能换吗？**
默认模型随官方更新调整，可用 `grok models` 查看、在 `~/.grok/config.toml` 或会话内 `/model` 切换；**不要写死版本号**，以实时文档与命令输出为准。更多见 [Grok 版本与模型说明](https://grokvip.top/guides/grok-4-6-release-2026/)。

**Q：它改错代码怎么办？**
默认会在操作前请求确认；生产项目建议先用 Ask/Plan 模式建立上下文，再逐条批准。所有改动以 diff 展示，可结合 `git diff` 与测试审查，关键改动自己再跑一次完整测试。

**Q：能把 Grok Build 接进 CI 吗？**
能。用 `grok -p "..." --output-format json` 无头模式接脚本/CI，建议加 `--no-auto-update`；自动写代码前确保隔离分支、最小权限令牌、命令白名单与人工合并审核都具备。

**Q：和 Claude Code / Codex 比如何？**
Grok Build 把 MCP 当作一等公民，原生支持终端闭环（读仓库→规划→执行→验证），并兼容 Claude Code 的插件/Skills/MCP/`CLAUDE.md` 与 `AGENTS.md`。选型看团队既有规范与模型偏好。

---

延伸阅读：
- [Grok 代充官网](https://grokvip.top) · [Grok Build 中文教程](https://grokvip.top/guides/grok-build-tutorial-2026/) · [Grok 写代码教程](https://grokvip.top/guides/grok-coding-tutorial-2026/)
- [现行四档价格](https://grokvip.top/guides/grok-daichong-price-2026/) · [新旧档位区别](https://grokvip.top/guides/grok-supergrok-vs-heavy-2026/) · [Grok 国内怎么用](https://grokvip.top/guides/grok-in-china-2026/)
- [Grok API 国内调用](https://grokvip.top/guides/grok-api-china-2026/) · [Grok 代充安全吗](https://grokvip.top/guides/grok-daichong-safe-2026/) · [Grok 国内充值总攻略](https://grokvip.top/guides/grok-recharge-china-guide-2026/)

> ⚠️ **免责声明**：本文为个人经验整理，非 xAI 官方指南，本站为非官方第三方服务。内容核对于 2026-11-27；Grok Build 迭代很快，命令、模型名、版本号、订阅要求与可用性随官方更新调整，请以 xAI 实时文档（x.ai/build）与官方公告（x.ai/news）为准。代充服务处于相关平台服务条款（ToS）的灰区，存在账号风控可能，使用前请自行评估风险。价格随渠道波动，以实际下单页为准。请遵守所在地法律法规。
