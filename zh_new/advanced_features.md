# 高级功能
这是 Claude Code 高级功能的完整指南，涵盖：规划模式（Plan Mode）、扩展思考（Extended Thinking）、自动模式（Auto Mode）、后台任务、权限模式、无头模式（非交互模式）、会话管理、交互功能、Channels、语音输入、远程控制、Web 会话、桌面应用、任务列表、提示建议、Git Worktree、沙箱、企业托管配置等等。
## 目录
1. [概览](#概览)
2. [规划模式（Planning Mode）](#规划模式planning-mode)
3. [扩展思考（Extended Thinking）](#扩展思考extended-thinking)
4. [自动模式（Auto Mode）](#自动模式auto-mode)
5. [后台任务](#后台任务)
6. [Monitor 工具（事件驱动的监听流）](#monitor-工具事件驱动的监听流)
7. [动态工作流（Dynamic Workflows）](#动态工作流dynamic-workflows)
8. [定时任务](#定时任务)
9. [权限模式](#权限模式)
10. [无头模式（Headless Mode）](#无头模式headless-mode)
11. [会话管理](#会话管理)
12. [跨会话消息](#跨会话消息)
13. [交互功能](#交互功能)
14. [输出风格](#输出风格)
15. [状态栏](#状态栏)
16. [TUI 模式（全屏模式）](#tui-模式全屏模式)
17. [语音输入](#语音输入)
18. [Channels](#channels)
19. [Chrome 集成](#chrome-集成)
20. [远程控制](#远程控制)
21. [Web 会话](#web-会话)
22. [桌面应用](#桌面应用)
23. [任务列表](#任务列表)
24. [提示建议](#提示建议)
25. [Git Worktree](#git-worktree)
26. [沙箱](#沙箱)
27. [托管配置（企业版）](#托管配置企业版)
28. [配置与设置](#配置与设置)
29. [信任与权限作用域](#信任与权限作用域)
30. [智能体团队（Agent Teams）](#智能体团队agent-teams)
31. [最佳实践](#最佳实践)
32. [更多资源](#更多资源)
---
## 概览
Claude Code 的高级功能，是在核心能力之上加的"外挂"——包括规划、深度推理、自动化和各种控制机制。有了这些功能，你就能搞定复杂的开发任务、代码审查、自动化流程和多会话管理。

**核心高级功能一览：**
- **规划模式（Planning Mode）**：写代码之前，先让 Claude 出一份详细的实施计划
- **扩展思考（Extended Thinking）**：遇到复杂问题，让 Claude 花更多时间深入思考
- **自动模式（Auto Mode）**：后台有个"安全审查员"，Claude 每个操作执行前都会先被检查一遍
- **后台任务（Background Tasks）**：让耗时的操作在后台跑，不打断你们的对话
- **权限模式（Permission Modes）**：控制 Claude 能做什么（`manual`——以前叫 `default`、`acceptEdits`、`plan`、`auto`、`dontAsk`、`bypassPermissions`）
- **打印模式（Print Mode）**：以非交互方式运行 Claude Code（`claude -p`），适合自动化和 CI/CD
- **会话管理（Session Management）**：管理多个工作会话
- **交互功能（Interactive Features）**：键盘快捷键、多行输入、命令历史
- **语音输入（Voice Dictation）**：按住说话就行，语音转文字支持 20 种语言
- **Channels**：MCP 服务器可以往正在运行的会话里"推"消息（研究预览版）
- **远程控制（Remote Control）**：用 Claude.ai 或 Claude App 来遥控你电脑上的 Claude Code
- **Web 会话（Web Sessions）**：直接在浏览器里用 Claude Code（claude.ai/code）
- **桌面应用（Desktop App）**：独立的桌面应用，支持可视化 diff 审查和多会话
- **任务列表（Task List）**：跨"上下文压缩"也能保留的任务追踪
- **提示建议（Prompt Suggestions）**：根据上下文智能推荐命令
- **Git Worktree**：用隔离的 worktree 分支并行干活
- **沙箱（Sandboxing）**：操作系统级别的文件系统和网络隔离
- **托管配置（Managed Settings）**：企业统一部署，通过 plist、注册表或托管文件管理
- **配置（Configuration）**：用 JSON 配置文件自定义行为
---
## 规划模式
规划模式让 Claude 在动手之前先想清楚，输出一份你可以审核的详细计划。
### 什么是规划模式？
规划模式是"两步走"：
1. **规划阶段**：Claude 先分析任务，给出详细的实施计划
2. **实施阶段**：你确认之后，Claude 才开始照着计划干活
### 什么时候用规划模式？
✅ 适合用：
- 涉及多个文件的复杂重构
- 新功能开发
- 架构调整
- 数据库迁移
- 大型 API 重设计
❌ 别用：
- 简单的 bug 修复
- 格式化改动
- 只改一个文件的小事
- 随口一问的查询
### 怎么开启规划模式？
**斜杠命令**：
```bash
/plan 实现用户认证系统
```
**命令行参数**：
```bash
claude --permission-mode plan
```
**设为默认**：
```json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```
**键盘快捷键**：
- `Shift + Tab` — 切换权限模式（包括 plan）
- `Alt + M` — 切换权限模式（仅 Windows，且在运行时不支持 VT 输入模式时可用）
### 规划模式的好处
- **结构化的实施方案**：步骤拆得清清楚楚
- **审核与确认**：动手前你可以批准或调整计划
- **提前发现风险**：实施前就把潜在问题暴露出来
- **阶段清晰**：实施阶段和里程碑一目了然
### 示例：功能实现
```
用户：/plan 添加实时通知系统
Claude：好的，我来制定实时通知功能的实施计划。
## 实施计划
### 阶段 1：基础设施搭建
1. 安装 WebSocket 库（socket.io）
2. 搭建 WebSocket 服务器
3. 配置连接管理
### 阶段 2：后端实现
4. 创建通知服务
5. 实现通知队列
6. 为通知添加数据库表结构
7. 创建 API 接口
### 阶段 3：前端集成
8. 搭建 WebSocket 客户端
9. 创建通知 UI 组件
10. 实现通知的状态管理
11. 添加通知权限
### 阶段 4：测试与部署
12. 写单元测试
13. 写集成测试
14. 更新文档
15. 部署到预发环境
预计耗时：3-4 小时
要修改的文件：12 个
要新建的文件：8 个
可以开始吗？（是 / 否 / 修改计划）
用户：可以
Claude：【按计划开始实施】
```
### 修改计划
```
用户：改一下计划——队列先不做，后面再说
Claude：计划已更新：【展示去掉队列后的修改版计划】
用户：没问题，开始吧
Claude：【按修改后的计划实施】
```
### 规划模式的配置
规划模式通过命令行参数或斜杠命令开启：
```bash
# 通过 CLI 参数开启 plan 模式
claude --permission-mode plan
# 或在交互界面里用 /plan 斜杠命令
/plan 实现用户认证系统
```
**规划专用的模型别名**：用 `opusplan` 这个别名，规划时用 Opus，写代码时用 Sonnet：
```bash
claude --model opusplan "设计并实现新 API"
```
**用外部编辑器改计划**：按 `Ctrl+G`，可以在你熟悉的外部编辑器里详细修改当前计划。
> **v2.1.111 更新**：计划文件不再用纯随机词命名，而是根据生成它的提示词来命名，比如 `fix-auth-race-snug-otter.md`，方便查找和复用。

> **v2.1.136 更新——规划模式下无条件禁止写入**：规划模式现在会屏蔽所有文件写入操作，即使 `permissions.allow` 里有匹配的 `Edit(...)` 规则也一样。以前宽松的 `Edit(...)` 规则可能在规划模式下"钻空子"放行写入，现在这个漏洞堵上了。如果你的工作流依赖旧行为，先按 `Shift+Tab` 退出规划模式再编辑。
---
## 扩展思考
扩展思考让 Claude 在回答复杂问题之前，先花更多时间"打草稿"。
### 什么是扩展思考？
扩展思考是刻意的、一步步的推理过程，Claude 会：
- 把复杂问题拆解开
- 考虑多种方案
- 权衡利弊
- 推演各种边界情况
### 怎么开启扩展思考？
**键盘快捷键**：
- `Option + T`（Mac）/ `Alt + T`（Windows/Linux）— 切换扩展思考。在 Opus 5.5（v2.1.280 起的默认模型）、Sonnet 5.5、Haiku 5.5 和 Fable 系列模型上，思考**关不掉**——快捷键、`alwaysThinkingEnabled` 和 `MAX_THINKING_TOKENS=0` 对它们都无效。
**自动开启**：
- 对所有模型（Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 系列、Opus 5、Sonnet 5、Opus 4.8、Opus 4.7、Sonnet 4.6、Haiku 4.5）默认开启
- Opus 5 / Opus 4.8：自适应推理带努力程度（effort levels）：`low`（○）、`medium`（◐）、`high`（●）、`xhigh`、`max`。Fable 5.2、Opus 5.5（v2.1.280 起的默认模型）、Sonnet 5.5 和 Haiku 5.5 默认是 `medium`；Fable 5.1、Fable 5、Opus 5（v2.1.219）、Sonnet 5、Opus 4.8（v2.1.154）、Opus 4.6 和 Sonnet 4.6 默认是 `high`；Opus 4.7 默认是 `xhigh`。`xhigh` 可用于 Fable 系列、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8 和 Opus 4.7（在 Opus 4.6 / Sonnet 4.6 上会退到 `high`）。`max` 可用于 Fable 系列、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5 以及 Opus 4.8/4.7/4.6 和 Sonnet 4.6（仅限当前会话）。Haiku 4.5 没有努力档位。Opus 5、Opus 4.8 和 Opus 4.7 有 1M token 的原生上下文窗口（1M 上下文的修复在 v2.1.117 落地——之前 `/context` 会按 200K 窗口错误统计 Opus 4.7，导致过早自动压缩）。
自 v2.1.129 起，`/context` 的可视化只在界面里显示，ASCII 图不再漏进对话上下文（每次调用省约 1.6k token），所以可以放心随便调 `/context`。
- Opus 4.6 / Sonnet 4.6 上的 Pro/Max 订阅用户：v2.1.117 起，默认努力档位从 `medium` 提到了 `high`。
- 其他模型：固定预算，最多 31,999 token
**配置方式**：
- 切换：`Alt+T` / `Option+T`，或通过 `/config`
- 查看推理过程：`Ctrl+O`（详细模式）
- 设置努力档位：`/effort` 命令或 `--effort` 参数
**自定义预算**：
```bash
export MAX_THINKING_TOKENS=1024
```
**努力档位**（Fable 系列、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8、Opus 4.7、Opus 4.6、Sonnet 4.6 支持——Haiku 4.5 不支持）：
```bash
export CLAUDE_CODE_EFFORT_LEVEL=high
# low (○)、medium (◐)、high (●)、xhigh（Fable 系列、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8/4.7）、或 max —— Opus 5 和 Opus 4.8 默认是 high
```
**命令行参数**：
```bash
claude --effort high "复杂的架构评审"
```
**斜杠命令**：
```
/effort high
```
> **注意**：在提示词里写 "ultrathink" 这个关键词，可以触发深度推理模式。从 v2.1.311 起，在交互终端里输入它，还会让该轮次以 `xhigh` 努力档位运行（适用于 Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2（v2.1.321+）和 Fable 5.1，走 Anthropic API 时；生效时这个词会变成彩虹色；Claude 正在工作时输入则提升该轮剩余部分；VS Code 自 v2.1.316 起支持）。在 Bedrock 或其他模型上，请改用设置努力档位的方式。`CLAUDE_CODE_DISABLE_ULTRATHINK=1`（v2.1.316）可关闭这个关键词。

> 努力档位 `low`、`medium`、`high` 和 `max` 在 Fable 系列、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8、Opus 4.7、Opus 4.6 和 Sonnet 4.6 上支持（Haiku 4.5 没有）。`xhigh` 可用于 Fable 系列、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8 和 Opus 4.7。

> 默认努力档位：Fable 5.2、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 是 `medium`；Fable 5.1、Fable 5、Opus 5、Sonnet 5、Opus 4.8（以及 Opus 4.6 / Sonnet 4.6）是 `high`；Opus 4.7 是 `xhigh`。和 Opus 4.8、Opus 4.7（首次运行就锁定默认档位）不同，Opus 5 没有"首次锁定"——你之前设置的档位会被保留。

> `/effort` 滑块还有一个 **Ultracode** 开关（Tab，或 `/effort ultracode [on|off]`），它**不是**模型的努力档位——它是让 Claude 在会话当前的努力档位下编排动态工作流。自 v2.1.284 起它不再强制 `xhigh`，且切换档位时保持开启；`--effort ultracode` 和 Agent SDK 的 `effortLevel: "ultracode"` 仍会设为 `xhigh`。
### Opus 5 上的安全分类器降级机制
和 [`fallbackModel` 设置](#备用模型fallbackmodel)（处理过载和不可用）不同，当安全分类器标记了某个请求时，Claude Code 还会做**按类别降级**。需要 Claude Code v2.1.219 或更高版本。
- **Opus 5**：被网络安全分类器标记的请求会在 Opus 4.8 上重跑。被生物安全分类器标记的请求则直接拒绝，因为 Opus 5 自己运行生物分类器，没有备用模型。第一次被标记你就会收到拒绝。
- 在进攻性安全或生物领域做工作——渗透测试、CTF 比赛、生物相关代码库——会频繁触发降级，往往第一个请求就中。
这对你的影响：如果你在 Opus 5 上跑[安全审查子智能体](../04-subagents/README.md)或 CTF/渗透测试任务，网络安全类提示可能被静默切到 Opus 4.8 重跑（努力档位上限和上下文窗口都不同），生物相关的则直接拒绝。如果这碍事，就明确固定一个其他模型。
**控制切换行为**——`switchModelsOnFlag` 设置（v2.1.170+，默认 `true`）决定降级是否静默进行。设为 `false` 时，Claude Code 会暂停下来，让你选是切模型还是改提示词。这个暂停只针对主对话：子智能体从不暂停——在**每次询问**（设为 `false`）模式下，被标记的子智能体请求会直接失败，而不是切模型（v2.1.318；更早版本会在备用模型上重跑）。它在 `/config` 里显示为"消息被标记时切换模型"。
```json
{
  "switchModelsOnFlag": false
}
```
### 扩展思考的好处
- **深度推理**：复杂问题上多想一会儿
- **更好的架构决策**：全面评估之后再拍板
- **边界情况考虑**：把潜在问题和场景想透
- **结构化分析**：复杂问题有章法地拆解
### 示例：架构决策
```
用户：ultrathink 我们电商平台该用微服务还是单体架构？
Claude：让我认真想想这个架构决策……
<extended_thinking>
## 背景分析
- 团队规模：5 名开发者
- 预期流量：初期每天 1 万用户
- 需要能扩展到 10 万+ 用户
- 运维资源有限
- 6 个月出 MVP
## 方案 1：微服务
优点：
+ 独立扩缩容
+ 技术选型灵活
+ 团队独立
+ 故障隔离
缺点：
- 运维复杂度高
- 网络开销
- 需要分布式追踪
- 需要运维专家
- 初期开发慢
## 方案 2：单体架构
优点：
+ 部署简单
+ 初期开发快
+ 调试容易
+ 运维负担低
+ 单一代码库
缺点：
- 后期扩展有挑战
- 部署"一荣俱荣一损俱损"
- 技术锁定
- 可能产生强耦合
## 决策因素
1. 团队规模（5 人）→ 倾向单体
2. 运维资源（有限）→ 倾向单体
3. 时间线（6 个月）→ 倾向单体
4. 未来规模（10 万用户）→ 单体 + 缓存也够用
5. 复杂度预算 → 有限
## 建议
先做**模块化单体**：
- 单一部署单元
- 清晰的模块边界
- 模块间干净接口
- 需要时为将来拆微服务做好准备
这样得到：
✓ 初期开发快
✓ 运维复杂度低
✓ 以后可以再拆服务
✓ 架构清晰
迁移路径：用户达到 5 万+，或某些模块需要独立扩缩容时，再把对应模块拆成微服务。
</extended_thinking>
**建议**：采用模块边界清晰的模块化单体。这样在你们当前的约束（团队规模、时间线、运维资源）和未来扩展需求之间取得平衡。有明确的业务需要时，再把特定模块迁移到微服务。
```
### 扩展思考的配置
扩展思考通过环境变量、键盘快捷键和命令行参数控制：
```bash
# 设置思考 token 预算
export MAX_THINKING_TOKENS=16000
# 设置努力档位（Fable 系列、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8、Opus 4.7、Opus 4.6、Sonnet 4.6）：
# low (○)、medium (◐)、high (●)、xhigh（Fable 系列、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8/4.7）、或 max —— Opus 5 和 Opus 4.8 默认 high
export CLAUDE_CODE_EFFORT_LEVEL=high
```
会话中用 `Alt+T` / `Option+T` 切换，用 `/effort` 设置档位，或通过 `/config` 配置。
> **精简系统提示（v2.1.154）**：精简版系统提示现在是除 Haiku 4.5、Sonnet 5、Opus 4.7 及这些家族早期模型之外所有模型的**默认**（Haiku 5.5 和 Sonnet 5.5 也用它），降低了 Opus 5 和 Opus 4.8 的基础 token 开销。
---
## 自动模式
自动模式是一种权限模式，靠一个后台"安全审查员"（分类器）在每个操作执行前进行审查。它让 Claude 可以自主干活，同时拦住危险操作。所有套餐都可用，但需要符合条件的模型（Anthropic API 和 AWS 上的 Claude Platform 需要 Claude Opus 4.6+、Sonnet 4.6+、Haiku 5.5 或 Fable 系列；Bedrock、Vertex、Foundry 和已登录的 Claude apps 网关会话需要 Sonnet 5+、Opus 4.7+、Haiku 5.5 或 Fable 系列）。走 `ANTHROPIC_BASE_URL` 网关时，自动模式会拒绝名字含 "haiku" 的模型（`claude-haiku-5-5` 除外），因为它本来就拒绝 Haiku 4.5（v2.1.323）。在 Team 和 Enterprise 套餐上默认开启——管理员可以在托管配置里对组织关闭。
### 前提条件
自动模式要同时满足这些条件：
- **套餐**：所有套餐都行。
- **组织**：Team 和 Enterprise 套餐上默认可用。管理员可在托管配置里把 `permissions.disableAutoMode` 设为 `"disable"` 来对组织关闭。
- **模型**：Anthropic API 和 AWS 上的 Claude Platform——Claude Opus 4.6+、Sonnet 4.6+、Haiku 5.5 或 Fable 系列。Amazon Bedrock、Google Cloud Agent Platform（Vertex AI）、Microsoft Foundry 和已登录的 Claude apps 网关会话——只有 Claude Sonnet 5+、Opus 4.7+、Haiku 5.5（v2.1.293+）和 Fable 系列。旧模型——Sonnet 4.5、Opus 4.5、Haiku 4.5 和 claude-3 系列——在所有提供商上都支持。
- **提供商**：Anthropic API、AWS 上的 Claude Platform、Amazon Bedrock、Google Cloud Agent Platform（Vertex AI）、Microsoft Foundry 和已登录的 Claude apps 网关会话上默认可用。v2.1.158 到 v2.1.206 期间，除 Anthropic API 和 AWS Claude Platform 之外，这些平台上要先设 `CLAUDE_CODE_ENABLE_AUTO_MODE=1`；v2.1.207 取消了这个要求。这个变量仍然被接受（为了兼容），但从 v2.1.207 起没有任何作用。
- **分类器**：会产生额外 token 开销；但 Enterprise 套餐和 Claude API 账号上，v2.1.278+ 的检查在服务端运行、不额外收费
### 开启自动模式
```bash
# 自 v2.1.284 起，未配置权限模式时交互会话默认以自动模式启动
# 想明确选择它（比如你的设置默认是别的模式）：
claude --permission-mode auto
# 或在 REPL 里用 Shift+Tab 切换过去
```
> **v2.1.111 更新**：自动模式不再需要 `--enable-auto-mode` 参数。Max 订阅用户在 Opus 4.7 上直接可用。

> **v2.1.158 更新**：自动模式在 Bedrock、Vertex、Foundry 上对 Opus 4.7/4.8 可用，需设 `CLAUDE_CODE_ENABLE_AUTO_MODE=1`。

> **v2.1.207 更新**：取消了上面的开关要求。自动模式现在在 Bedrock、Vertex AI、Microsoft Foundry 和已登录的 Claude apps 网关会话上默认可用（Claude Sonnet 5、Opus 4.7、Opus 4.8 和 Fable 5（Opus 5 自 v2.1.219））——不需要任何参数或环境变量。管理员可用托管配置里的 `disableAutoMode` 关闭。`CLAUDE_CODE_ENABLE_AUTO_MODE` 仍被接受但自 v2.1.207 起无效。

或者设为默认权限模式：
```bash
claude --permission-mode auto
```
通过配置设置：
```json
{
  "permissions": {
    "defaultMode": "auto"
  }
}
```
### 分类器是怎么工作的？
后台分类器按这个顺序评估每个操作：
1. **允许/拒绝规则**——先检查明确的权限规则
2. **只读/编辑操作自动放行**——文件读取和编辑直接通过
3. **分类器**——后台分类器审查该操作
4. **兜底**——连续拦截 3 次或累计拦截 20 次后，退回询问用户
### 默认拦截的操作
自动模式默认拦截这些：
| 被拦截的操作 | 示例 |
|---|---|
| 管道式安装 | `curl \| bash` |
| 向外发送敏感数据 | 通过网络传 API 密钥、凭证 |
| 生产环境部署 | 针对生产的部署命令 |
| 批量删除 | 对大目录 `rm -rf` |
| IAM 变更 | 权限和角色修改 |
| 强推主分支 | `git push --force origin main` |
> **更多判定交给分类器（v2.1.218）**：针对文件系统根目录或家目录的删除，如 `rm -rf /` 和 `rm -rf ~`，也由分类器判定，包括藏在命令替换或进程替换里的情况。v2.1.218 之前，这些形式会直接弹窗询问；替换形式在 v2.1.208 到 v2.1.217 之间会弹窗。后台 `&` 和可疑 Windows 路径检查同样不再弹权限对话框——由分类器判断。自 v2.1.281 起，自动模式下被识别的关键路径删除会再次弹窗，终端里带 2 分钟倒计时，其他场景立即拒绝；只有设了 `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1` 才交给分类器。
### 默认放行的操作
| 放行的操作 | 示例 |
|---|---|
| 本地文件操作 | 读取、写入、编辑项目文件 |
| 声明过的依赖安装 | 按清单执行 `npm install`、`pip install` |
| 只读 HTTP | 用 `curl` 拉文档 |
| 推送当前分支 | `git push origin feature-branch` |
### 自动模式的配置
**以 JSON 打印默认规则**：
```bash
claude auto-mode defaults
```
**恢复默认自动模式配置**（v2.1.212），会弹确认框（用 `--yes` 跳过）：
```bash
claude auto-mode reset
claude auto-mode reset --yes
```
**配置可信基础设施**：通过企业部署的 `autoMode.environment` 托管设置，管理员可以定义可信的 CI/CD 环境、部署目标和基础设施模式。

**用 `/auto-mode-setup` 起草环境条目**：这个引导式命令会读取你的项目和近期会话，提出 `autoMode.environment`（有时还有规则）条目建议，你接受后写入 `~/.claude/settings.json`。Pro、Max、Ultra、Team 需要 v2.1.228+（原生 Windows 要 v2.1.233+）；Enterprise 和 Claude Console API 密钥需要 v2.1.283+。自 v2.1.304 起，它也能在 Bedrock、Vertex、Foundry 上以及遥测关闭时使用。
#### 用 `"$defaults"` 扩展默认值（v2.1.118）
自 v2.1.118 起，`autoMode.allow`、`autoMode.soft_deny` 和 `autoMode.environment` 接受一个 `"$defaults"` 标记，作用是把你写的规则**追加**到内置列表后面，而不是替换掉。v2.1.118 之前，任何用户自定义数组都会悄悄覆盖内置规则。不带 `"$defaults"` 的数组仍会替换该节的内置项，不过自 v2.1.316 起，不带它的 `allow` 列表会保留内置的定时任务提示规则。
#### 用 `autoMode.hard_deny` 做无条件拦截（v2.1.136）
`autoMode.hard_deny`（v2.1.136+）是一组分类器规则，**无论推断出的用户意图如何**都会拦截一类操作。用于那些在自动模式下绝不能执行的操作——比如对根路径的 `rm -rf`、对保护分支的 `git push --force`。和 `soft_deny` 不同，hard-deny 规则分类器没法"商量"。
```json
{
  "autoMode": {
    "hard_deny": ["Bash(rm -rf /:*)", "Bash(git push --force*)"]
  }
}
```
**不带 `"$defaults"`（替换该节内置项——v2.1.118 之前唯一的行为）：**
```json
{
  "autoMode": {
    "allow": ["Bash(gh pr list:*)"]
  }
}
```
**之后（扩展内置项——v2.1.118+）：**
```json
{
  "autoMode": {
    "allow": ["$defaults", "Bash(gh pr list:*)"],
    "soft_deny": ["$defaults", "Bash(kubectl delete:*)"],
    "environment": ["$defaults", "trusted-ci.internal"]
  }
}
```
用 `"$defaults"` 可以保留出厂的基线规则，同时在上面叠加组织或项目自己的规则。
#### 用 `autoMode.classifyAllShell` 审查每条 shell 命令（v2.1.193）
`autoMode.classifyAllShell`（布尔值，v2.1.193+）把**所有** Bash/PowerShell 命令都送进自动模式分类器。想让分类器检查会话里每一条 shell 命令时打开它。
```json
{
  "autoMode": {
    "classifyAllShell": true
  }
}
```
同一版本还增加了**拒绝原因**显示——自动模式拦截操作时，在对话记录、拒绝提示条以及 `/permissions` 下的**最近拦截**（Recently blocked，v2.1.314 前叫 Recently denied）标签页里都能看到（v2.1.193+）。
#### 内置的基于意图的保护（v2.1.183）
和用户配置的 `hard_deny` 分开，自动模式默认还会拦截以下破坏性命令，除非你这个会话里明确要求过：
- `git reset --hard`、`git checkout -- .`、`git clean -fd`、`git stash drop`
- `git commit --amend`（当该提交不是本会话由智能体创建时）
- `terraform destroy`、`pulumi destroy`、`cdk destroy`（除非你明确指定了那个 stack）
这是内置的基于意图推断的默认保护——你不用自己往 `hard_deny` 里加。
### 兜底行为
分类器拿不准时，自动模式会退回问用户：
- **连续 3 次**分类器拦截后
- 会话中**累计 20 次**分类器拦截后
这样保证分类器没把握时，控制权永远在你手里。
### 铺垫自动模式等价的权限规则
如果你不想用后台分类器，想要更简单的办法，可以往 `~/.claude/settings.json` 里铺一套保守的安全权限基线。这个脚本从只读和本地检查规则起步，然后在你需要时才让你逐步开启编辑、测试、本地 git 写入、包安装和 GitHub 写操作。
**文件**：`09-advanced-features/setup-auto-mode-permissions.py`
```bash
# 预览会添加什么（不实际写入）
python3 09-advanced-features/setup-auto-mode-permissions.py --dry-run
# 应用保守基线
python3 09-advanced-features/setup-auto-mode-permissions.py
# 需要时再加更多能力
python3 09-advanced-features/setup-auto-mode-permissions.py --include-edits --include-tests
python3 09-advanced-features/setup-auto-mode-permissions.py --include-git-write --include-packages
```
脚本会添加这些类别的规则：
| 类别 | 示例 |
|---|---|
| 核心只读工具 | `Read(*)`、`Grep(*)`、`Agent(*)`、`WebSearch(*)`、`WebFetch(*)` |
| 本地检查 | `Bash(git status:*)`、`Bash(git log:*)`、`Bash(git diff:*)`、`Bash(cat:*)` |
| 可选编辑 | `Edit(*)` |
| 可选测试/构建 | `Bash(pytest:*)`、`Bash(python3 -m pytest:*)`、`Bash(cargo test:*)` |
| 可选 git 写入 | `Bash(git add:*)`、`Bash(git commit:*)`、`Bash(git checkout:*)`、`Bash(git switch:*)`、`Bash(git stash:*)`、`Bash(git tag:*)` |
| 包管理器 | `Bash(npm ci:*)`、`Bash(npm install:*)`、`Bash(pip install:*)`、`Bash(pip3 install:*)` |
| 构建与测试 | `Bash(make:*)`、`Bash(pytest:*)`、`Bash(go test:*)` |
| 常用 shell | `Bash(ls:*)`、`Bash(cat:*)`、`Bash(wc:*)` |
| GitHub CLI | `Bash(gh pr view:*)`、`Bash(gh pr create:*)`、`Bash(gh issue list:*)` |

危险操作（`rm -rf`、`sudo`、强推、`DROP TABLE`、`terraform destroy` 等）被有意排除在外。脚本是幂等的——跑两遍不会重复添加规则。

---
## 后台任务
后台任务让耗时的操作异步执行，不打断你们的对话。
### 什么是后台任务？
后台任务在后台异步跑，你继续干你的：
- 很长的测试套件
- 构建过程
- 数据库迁移
- 部署脚本
- 分析工具
**基本用法：**
```bash
用户：在后台跑测试
Claude：已启动任务 bg-1234
/tasks        # 查看和管理后台任务（shell 和子智能体）；在这里也可以停掉某个任务
Ctrl+B        # 把正在跑的 Bash 命令或智能体转到后台
```
### 启动后台任务
```
用户：在后台跑完整测试套件
Claude：正在后台启动测试（任务 ID：bg-1234）
测试跑着，你可以继续干别的。
【你继续对话】
用户：趁这个时间，我们重构一下 auth 模块
Claude：【后台测试跑着，Claude 改 auth 模块】
【之后测试完成】
Claude：📢 后台任务 bg-1234 已完成：
✅ 245 个测试通过
❌ 3 个测试失败
查看结果：/tasks
```
### 管理后台任务
运行 `/tasks`（别名 `/bashes`）可以列出正在运行的 shell 和子智能体，点开一个看它的输出，或者从这里停掉它。自 v2.1.319 起，多出一行"本会话早些时候"（Earlier in this session），列出已完成的子智能体——即使重启之后，你也可以重新打开它们并发消息。自 v2.1.321 起，对于超过 1000 字符的命令，后台命令通知和 `TaskStop` 结果只给 Claude 看命令的开头和结尾，以节省上下文。没有 `/task` 子命令。
```
用户：/tasks
【打开后台任务视图：正在运行的 shell 和子智能体，包括已完成的子智能体。选中一个可以看输出，也能从这里停掉。】
```
### 示例：并行开发
```
用户：在后台跑构建
Claude：构建已启动……（任务 ID：bg-5001）
用户：再在后台跑一下代码检查
Claude：检查已启动……（任务 ID：bg-5002）
用户：趁它们跑着，我们实现新的 API 接口
Claude：【构建和检查在后台跑，Claude 实现 API 接口】
【10 分钟后】
Claude：📢 构建成功完成（bg-5001）
📢 检查发现 12 个问题（bg-5002）
用户：给我看看检查发现的问题
Claude：【展示 bg-5002 的输出】
```
### 配置
后台任务没有 `settings.json` 配置项，由环境变量控制：
```bash
# 关闭后台 Bash/子智能体运行和 Ctrl+B（MCP 任务和 Monitor 工具仍然可以在后台跑）
export CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1
```
并发数也不是后台任务的设置——多少个智能体同时跑由 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`（默认 `20`）决定。后台 Bash 和 PowerShell 命令只在无人值守会话里有时间限制（v2.1.288）：在 `-p` 运行、Agent SDK 会话、CI 或云端会话里，用 `run_in_background` 启动的命令会在 `timeout` 后停止——默认 30 分钟（`-p` 运行中以文本而非 `--input-format stream-json` 传提示词时为 10 分钟），上限 2 小时——命令被停止时 Claude 会收到通知。终端、桌面应用或 VS Code 会话里的后台命令没有时间限制（v2.1.285–v2.1.287 期间这个限制曾对所有会话生效）。

---
## Monitor 工具（事件驱动的监听流）
> **v2.1.98 新增**：Monitor 工具让 Claude 盯着一条后台命令的 stdout，一出现匹配的事件就立即反应——取代了轮询循环和靠 `sleep` 等长进程的做法。Monitor 可以挂到任何往 stdout 写内容的命令上，命令输出的每一行都可能成为唤醒会话的事件，命令由 Claude 指定，运行时负责流式输出并按事件触发交付。它还可以打开一个 WebSocket，把每条收到的消息当作事件。相关的基础进程启动见[后台任务](#后台任务)一节。

> 自 v2.1.319 起，如果所有 Bash 命令都有 deny 规则（`Bash` 或 `Bash(*)`），会拒绝这些监听；在这种 ask 规则下，你总会被询问——Monitor 的 allow 规则、`bypassPermissions` 模式或自动模式分类器都替你批不了。

> 如果监听在代理后面失败，报 `could not resolve <host>`，请用 `CLAUDE_CODE_PROXY_RESOLVES_HOSTS=1` 重启。

> **截止时间（v2.1.271）**：每个 Monitor 监听现在都带截止时间——最多 30 分钟，单提示 `-p` 运行里是 10 分钟。到点后 Claude 会收到通知，可以重新挂监听。不再存在永不超时的监听。

> **可用性（v2.1.310）**：在 Amazon Bedrock、AWS 上的 Claude Platform、Google Cloud Agent Platform 或 Microsoft Foundry 上，或者设置了 `DISABLE_TELEMETRY` 或 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 时，Monitor 需要 Claude Code v2.1.310 或更高版本。Windows 上需要 Git Bash。

> **Hooks（v2.1.314）**：匹配 `Bash` 的 hooks 现在也会作用到 Monitor 工具启动的 shell 命令上——它们可以拦截或询问，但不能替你批准或改写——而且 `if` 条件里写 `Monitor(tail *)` 会像 `Bash(tail *)` 匹配 Bash 一样匹配 Monitor 的命令。
### 为什么重要
用 `/loop` 或 `sleep` 轮询，不管有没有新东西，每个周期都要烧一次完整的 API 往返。Monitor 在事件触发前保持安静——命令没动静就**零 token 消耗**。事件一出现，Claude 立刻反应——不用干等下一个轮询周期才发现。对任何要跑几分钟以上的东西来说，这都比轮询循环又便宜又快。
### 两种常见模式
**流式过滤**盯的是长时运行的连续输出。命令永远跑着，每个匹配的行都是事件。
```bash
tail -f /var/log/app.log | grep --line-buffered "ERROR"
```
**轮询触发过滤**定期检查数据源，只在有变化时输出。适合 API、数据库或任何没有原生流的东西。
```bash
last=$(date -u +%Y-%m-%dT%H:%M:%SZ)
while true; do
  gh api "repos/owner/repo/issues/123/comments?since=$last" || true
  last=$(date -u +%Y-%m-%dT%H:%M:%SZ)
  sleep 30
done
```
### 具体例子
"启动我的开发服务器，并监听报错。"
Claude 把服务器作为后台任务启动，挂上一个 Monitor 过滤器（`tail -F server.log | grep --line-buffered -E "ERROR|FATAL"`），然后会话就安静了。日志里一出现错误行，Claude 立刻醒来，读错误、做出反应——重启服务器、修 bug 或告诉你——完全不用你盯着看。
> **警告**：管道接 `grep` 时，**一定要**加 `grep --line-buffered`。不加的话，grep 会按 4KB 块缓冲 stdout，低流量的流上事件可能延迟好几分钟。这是 Monitor 在实践中最常见的翻车方式——如果你的过滤器该响没响，先检查 `--line-buffered`。
---
## 动态工作流
> **v2.1.154 新增**
动态工作流让 Claude 可以**确定性地**编排几十到几百个后台[子智能体](../04-subagents/README.md)——扇出、流水线、并行阶段都写在脚本里，而不是靠模型临场发挥。单个智能体只有一个上下文窗口，而工作流可以把任务拆给很多智能体，再把结果拼回来。自 v2.1.219 起，动态工作流默认遵循**中等规模指引（争取不超过 10 个智能体）**——Pro 套餐登录时自 v2.1.271 起默认是**小规模**。可以在 `/config` 的"动态工作流规模"里选别的规模——或不限制——也可以在设置文件里设 `workflowSizeGuideline`。运行中工作流的状态行会显示当前规模，并提示去 `/config` 修改。
### 什么时候用？
- **全面覆盖**——跨很多文件/维度并行做审计或审查。
- **提升把握**——生成多个独立视角，提交前再做对抗性交叉验证。
- **超出单个上下文的规模**——大型迁移、大范围扫描，或单个上下文装不下的大调研。
如果你已经完全理解的一次性任务，单个智能体（或直接改）仍然是正确工具——工作流的威力在于"扇出"型任务。
### 启动与查看
- **启动**：让 Claude 为任务创建工作流（比如"跑一个工作流，审查 `src/` 里的每个文件"）。Claude 会编写编排脚本并在后台运行。
- **查看**：`/workflows` 命令展示正在运行和已完成的工作流，带实时进度。
- **`ultracode`**：在 `/effort` 滑块里按 Tab 打开 Ultracode 开关，或运行 `/effort ultracode [on|off]`——之后 Claude 默认就会编排动态工作流，跑在会话当前的努力档位下。自 v2.1.284 起，开关不再改变努力档位（以前会强制 `xhigh`）；`--effort ultracode` 和 Agent SDK 的 `effortLevel: "ultracode"` 仍会设为 `xhigh`。`/effort ultracode` 只对当前会话有效；想在每次会话都默认开启，在设置里设 `ultracode` 键（`effortLevel` 和 `CLAUDE_CODE_EFFORT_LEVEL` 不接受 `ultracode`）。（自 v2.1.160 起，触发关键词是 `ultracode`；单独的"workflow"一词不再触发运行。）
工作流建立在子智能体模型之上——单个智能体怎么定义和定界，见[子智能体](../04-subagents/README.md)。
---
## 定时任务
定时任务让你按周期自动运行提示词，或设置一次性提醒。任务是会话级别的——只在 Claude Code 运行时触发。用 `--resume` 或 `--continue` 恢复时，未过期的任务会被还原（过期的、时间已过的一次性任务和自定节奏的 `/loop` 除外——再跑一次 `/loop` 可以重启它）。自 v2.1.72+ 可用。
> **"Routines" 已改名为"云定时任务"（2026 年 10 月）**：Anthropic 文档把用 `/schedule`（别名 `/routines`；见下文）创建的云端任务 Routines 改名为**云定时任务（cloud scheduled tasks，原 routines）**，并把本页讲的 `/loop` 和 cron 任务称为**会话级定时任务**。旧名字还保留在 `claude.ai/code/routines` URL、`/fire` API 和管理端开关"Scheduled tasks (Was Routines)"里。
### `/loop` 命令
```bash
# 明确指定间隔
/loop 5m 检查部署是否完成
# 自然语言
/loop 每 30 分钟检查一次构建状态
```
也支持标准的 5 字段 cron 表达式，精确调度。
### 一次性提醒
设置在指定时间触发一次的提醒：
```
提醒我下午 3 点推送 release 分支
45 分钟后跑一下集成测试
```
### 管理定时任务
| 工具 | 说明 |
|---|---|
| `CronCreate` | 创建新的定时任务 |
| `CronList` | 列出所有活跃定时任务。自 v2.1.136 起，输出还包括限定符和定时提示词正文，方便不打开任务就审查每个 cron 会跑什么。 |
| `CronDelete` | 删除定时任务 |
**限制与行为**：
- 每个会话最多 **50 个**定时任务
- 会话级——`--resume`/`--continue` 时恢复（过期的除外）
- 周期任务在创建 **7 天**后自动过期（最后触发一次，然后自我删除）
- 任务只在 Claude Code 运行时触发——错过的不会补跑
> **声明了 `allowed-tools` 或 hooks 的技能会先询问（v2.1.325）**：更新日志补充说，定时任务和 `/loop` 现在运行声明了 `allowed-tools` 或 hooks 的技能前会先询问；把 `Skill(name)` 加到 `permissions.allow` 可以让它无人值守运行。Desktop、IDE 和 SDK 主机里的"总是允许"现在只有在保存的规则确实会再次放行该命令时才单独提供规则选项，所以依赖这类规则的定时任务现在可以等待你。
### 行为细节
| 方面 | 细节 |
|---|---|
| **周期抖动** | 运行最多延迟到下次间隔的一半，不超过 30 分钟；`*/5 * * * *` 任务（`/loop 5m` 创建的就是这个）不受延迟，还会提前 15 秒启动 |
| **一次性抖动** | 安排在 `:00` 或 `:30` 时最多提前 90 秒 |
| **错过的触发** | 不补跑——Claude Code 没在运行就跳过 |
| **持久化** | `--resume`/`--continue` 时恢复，过期的、已过时间的一次性任务和自定节奏 `/loop` 除外；错过的运行不补 |
### 云定时任务
用 `/schedule` 创建跑在 Anthropic 基础设施上的云定时任务：
```
/schedule 每天 9 点跑测试套件并报告失败
```
云定时任务跨重启持久化，不要求本地 Claude Code 一直在跑。每次运行默认在自动模式下启动（自动模式不可用时除外），由分类器批准或拦截操作；当 ask 规则命中、或拦截次数达到自动模式的重复阈值时，运行仍会在其会话里停下等你回答。使用自定义角色的 Enterprise 套餐还需要一个带定时任务权限的角色。
### 关闭定时任务
```bash
export CLAUDE_CODE_DISABLE_CRON=1
```
> **API 密钥套餐下 `/schedule` 自动禁用（v2.1.139）**：当设置了 `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN` 或 `apiKeyHelper` 中任何一个时——即使你同时用 claude.ai 登录——云端 `/schedule` 会静默不可用。同样的条件也会禁用[远程控制](#关闭远程控制disableremotecontrol-v21128)、claude.ai MCP 连接器和通知偏好。想用 `/schedule`，请取消设置 API 密钥（或用 Pro/Max/Ultra OAuth 套餐）。本地 `CronCreate` 不受影响。
### 示例：监控部署
```
/loop 5m 检查 staging 环境的部署状态。部署成功就通知我并停止循环；失败就展示错误日志。
```
> **提示**：定时任务是会话级的。要跨重启的持久自动化，请用 CI/CD 流水线、GitHub Actions 或桌面应用的定时任务。
---
## 权限模式
权限模式控制 Claude 哪些操作不用你点头就能做。
### 可用的权限模式
| 模式 | 行为 |
|---|---|
| `manual` | 只读文件；其他所有操作都要问你。v2.1.200 由 `default` 改名——`default` 仍可用作别名 |
| `acceptEdits` | 可以读和改文件；执行命令仍要问你 |
| `plan` | 只读文件（研究模式，不改任何东西） |
| `auto` | 所有操作都执行，但有后台安全分类器把关。需要符合条件的模型（所有提供商上都要求 Sonnet 5+、Opus 4.7+、Haiku 5.5 或 Fable 系列；Anthropic API 和 AWS Claude Platform 上 Opus 4.6 和 Sonnet 4.6 也行）和提供商——所有套餐可用，见[自动模式](#自动模式auto-mode) |
| `bypassPermissions` | 所有操作不问直接做，除了任何模式都不会自动放行的操作，比如关键路径的 `rm` 删除（危险） |
| `dontAsk` | 只执行预先批准的工具；其他一律拒绝 |

> **注意**：`default` 权限模式在 v2.1.200 改名为 **Manual**（CLI、`--help`、VS Code 和 JetBrains 里都改了），v2.1.203 起激活时页脚会显示灰色 ⏸ 徽标。`--permission-mode manual` 和 `--permission-mode default` 都行，设置里 `"defaultMode": "manual"` 和 `"defaultMode": "default"` 也都行。注意设置键是 `permissions.defaultMode`——不存在 `permissions.mode` 键，所以下面的示例都用规范写法。
在 CLI 里用 `Shift+Tab` 切换模式。用 `--permission-mode` 参数或 `permissions.defaultMode` 设置默认值。自 v2.1.284 起（v2.1.283 只在 Bedrock、Google Cloud Agent Platform、Foundry 等第三方提供商或关闭遥测时如此），未配置权限模式时，交互式终端和 VS Code 会话在所有套餐和提供商上默认以自动模式启动；`permissions.defaultMode` 仍然优先于它。当 `--permission-mode` 参数、设置文件或这个默认值选了 `auto` 但该会话用不了自动模式时，会话以 Manual 模式启动（先问再做）；v2.1.323 修复了 `--permission-mode auto` 和设置 `defaultMode: auto` 让这类会话以可能放行更多的模式启动的问题。自 v2.1.302 起，未设置权限模式的 `claude -p` 或 Agent SDK 运行以 Manual 模式（配置值 `default`）启动，并拒绝需要批准的工具调用；请传 `--permission-mode`（如 `auto` 或 `acceptEdits`）或 `--allowedTools`。

> **规划模式把 shell 命令交给分类器（v2.1.218）**：当自动模式可用且 `useAutoModeDuringPlan` 设置开启（默认开启）时，规划期间的 shell 命令由分类器审查而不是问你。批准的命令执行，拒绝的被拦下。规划模式仍然无条件禁止文件写入。自 v2.1.160 起，即使是 `acceptEdits`，写入 shell 启动文件（`.zshenv`、`.zlogin`、`.bash_login`、`~/.config/git/`）和会执行代码的构建配置（`.npmrc`、`.yarnrc*`、`bunfig.toml`、`.bazelrc`、`.pre-commit-config.yaml`、`.devcontainer/` 等）之前也会询问，因为它们可能导致意外的命令执行。

> **`--dangerously-skip-permissions` 覆盖更广的路径（v2.1.121、v2.1.126）**：`--dangerously-skip-permissions` CLI 参数（等价于 `bypassPermissions` 模式）现在对一大片白名单路径的写入也跳过询问——`.claude/skills/`、`.claude/agents/`、`.claude/commands/`、`.claude/`、`.git/`、`.vscode/` 和 shell 配置文件。灾难性删除命令（`rm -rf /` 等）在这个模式里仍然会问——自 v2.1.281 起，终端里的提示等 2 分钟后拒绝命令并附上改写提示，让无人值守会话能继续；自 v2.1.309 起，桌面应用和 VS Code 立即拒绝并给出该提示（除非 `PermissionRequest` hook 放行；`CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1` 可关闭终端超时，并让 VS Code 面板改为询问）。自动模式对关键路径删除的处理一样——终端里 2 分钟提示，其他地方立即拒绝——只有设了那个变量才交给分类器。被标记"Dangerous rm operation not ruled out"的命令（shell 对它们的解析可能和预期不同）同样处理，任何 `Bash(*)` allow 规则、沙箱自动放行或 `PreToolUse` `"allow"` 都批不了它们。自 v2.1.311 起，在启动环境里（设置文件的 `env` 块里无效）设 `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS=1` 才能让这些删除在 `bypassPermissions` 模式里完全不问就执行——规划模式、VS Code 面板和桌面应用里不行，且当 `PermissionRequest` hook、Bash/Edit/Read 的 deny 或 ask 规则或 `--permission-prompt-tool` 生效时也不行。自 v2.1.304 起，对挂载盘路径（如 `/Volumes/USB` 或 WSL 的 `/mnt/c/Users`）的递归 `rm` 即使有 `rm` allow 规则也按同样方式处理；设 `CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT=1` 关闭该提示（设置文件的 `env` 块无效）。把这个参数当成比以前更锋利的工具；只在一次性的沙箱环境里用。

> **Windows shell 检测（v2.1.120、v2.1.126）**：不再要求装 Git for Windows / Git Bash。没有 Git Bash 时，Claude Code 用 PowerShell 作为 shell 工具。自 v2.1.126 起，当 PowerShell 工具启用时，PowerShell 是**首选** shell，检测范围覆盖通过 Microsoft Store、不含 PATH 的 MSI 或 .NET 全局工具安装的 PowerShell 7。

> **Windows 上 Bedrock/Vertex/Foundry 用户默认启用 PowerShell 工具（v2.1.143）**：自 v2.1.143 起，Windows 上 Bedrock、Vertex 和 Foundry 用户**默认启用** PowerShell 工具。Claude Code 用 `-ExecutionPolicy Bypass` 调 PowerShell，即使系统策略是 `Restricted` 脚本也能跑。想让 Claude Code 尊重系统执行策略，设 `CLAUDE_CODE_POWERSHELL_RESPECT_EXECUTION_POLICY=1`。想彻底关闭 PowerShell 工具，设 `CLAUDE_CODE_USE_POWERSHELL_TOOL=0`。
### 开启方式
**键盘快捷键**：
```
Shift + Tab    # 在 default → acceptEdits → plan 之间循环，可用时还包括 bypassPermissions/auto（dontAsk 不在循环里）
```
**斜杠命令**：
```
/plan    # 进入规划模式
```
**CLI 参数**：
```bash
claude --permission-mode plan
claude --permission-mode auto
```
**设置**：
```json
{
  "permissions": {
    "defaultMode": "auto"
  }
}
```
### 权限模式示例
#### Manual 模式（默认）
Claude 在重要操作前先问你：
```
用户：修复 auth.ts 里的 bug
Claude：我需要修改 src/auth.ts 来修复这个 bug。
改动会更新密码验证逻辑。
批准这个改动吗？（是 / 否 / 看详情）
```
#### Plan 模式
执行前先审方案：
```
用户：/plan 实现用户认证系统
Claude：我来制定认证功能的实施计划。
## 实施计划
【带阶段和步骤的详细计划】
可以开始吗？（是 / 否 / 修改）
```
#### Accept Edits 模式
自动接受文件修改：
```
用户：acceptEdits
用户：修复 auth.ts 里的 bug
Claude：【直接改，不再问】
```
### 使用场景
**代码审查**：
```
用户：claude --permission-mode plan
用户：审查这个 PR 并给出改进建议
Claude：【读代码、给反馈，但不能改】
```
**结对编程**：
```
用户：claude --permission-mode default
用户：我们一起实现这个功能
Claude：【每次改动前都问你】
```
**自动化任务**：
```
用户：claude --permission-mode acceptEdits
用户：修复代码库里所有 lint 问题
Claude：【自动接受文件修改，不问】
```
---
## 无头模式
打印模式（`claude -p`）让 Claude Code 不需要交互输入就能跑，非常适合自动化和 CI/CD。这就是非交互模式，取代了旧的 `--headless` 参数。
### 什么是打印模式？
打印模式可以做：
- 自动化脚本执行
- CI/CD 集成
- 批处理
- 定时任务
### 以打印模式（非交互）运行
```bash
# 跑指定任务
claude -p "跑所有测试" --permission-mode auto
# 处理管道输入的内容
cat error.log | claude -p "分析这些错误"
# CI/CD 集成（GitHub Actions）
- name: AI Code Review
  run: claude -p "Review PR"
```
自 v2.1.319 起，`-p` 运行在自动模式下，如果因为安全检查不可用而被拒绝执行动作，会以退出码 1 退出（文本和 JSON 输出都如此），而不是 0。
### 更多打印模式用法
```bash
# 跑指定任务并捕获输出
claude -p "跑所有测试并生成覆盖率报告" --permission-mode auto
# 结构化输出
claude -p --output-format json "分析代码质量"
# 从 stdin 接收输入
echo "Analyze code quality" | claude -p "explain this"
```
### 示例：CI/CD 集成
**GitHub Actions**：
```yaml
# .github/workflows/code-review.yml
name: AI Code Review
on: [pull_request]
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code
      - name: Run Claude Code Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p --output-format json \
            --max-turns 3 \
            "Review this PR for:
          - Code quality issues
          - Security vulnerabilities
          - Performance concerns
          - Test coverage
          Output results as JSON" > review.json
      - name: Post Review Comment
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const review = JSON.parse(fs.readFileSync('review.json', 'utf8'));
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: JSON.stringify(review, null, 2)
            });
```
### 打印模式配置
打印模式（`claude -p`）支持几个自动化专用的参数：
```bash
# 限制自主轮次
claude -p --max-turns 5 "refactor this module"
# 结构化 JSON 输出
claude -p --output-format json "analyze this codebase"
# 带 schema 校验
claude -p --json-schema '{"type":"object","properties":{"issues":{"type":"array"}}}' \
  "find bugs in this code"
# 关闭会话持久化
claude -p --no-session-persistence "one-off analysis"
```
### 安全模式（故障排查）
`--safe-mode`（以及 `CLAUDE_CODE_SAFE_MODE` 环境变量，如 `CLAUDE_CODE_SAFE_MODE=1`）会以**关闭所有自定义配置**的方式启动 Claude Code——CLAUDE.md、插件、技能、hooks 和 MCP 服务器全部关闭。
```bash
# 关闭所有自定义配置启动
claude --safe-mode
# 等价的环境变量写法
CLAUDE_CODE_SAFE_MODE=1 claude
```
这是排障工具：当自定义配置导致问题时，用安全模式启动，可以判断问题出在你的配置还是 Claude Code 本身。

---
## 会话管理
高效管理多个 Claude Code 会话。
### 会话管理命令
| 命令 | 说明 |
|---|---|
| `/resume` | 按会话 ID 或名字恢复对话 |
| `/rename` | 给当前会话起名字 |
| `/fork [prompt]` | 把对话复制到一个新的独立后台会话里，当前会话继续工作（v2.1.212+） |
| `/subtask <task>` | 派生一个继承完整对话的子智能体干活，结果汇报回当前会话（v2.1.212+） |
| `/branch [name]` | 切换到当前节点的对话副本，保留原对话 |
| `claude -c` | 继续最近的对话 |
| `claude -r "session"` | 按名字或 ID 恢复会话 |
### 恢复会话
**继续上次的对话**：
```bash
claude -c
```
**按名字恢复会话**：
```bash
claude -r "auth-refactor" "完成这个 PR"
```
**给当前会话改名**（在 REPL 里）：
```
/rename auth-refactor
```
> **v2.1.212 更新**：在智能体视图里输入 `/resume`（不带参数）会打开一个历史会话选择器——包括从可见列表里移除的会话——并把选中的作为后台会话恢复。

> **v2.1.304 更新**：Pro、Max 和 Ultra 套餐上，恢复一个长时间不活跃、且会占用你 5 小时用量额度可观比例的对话时，会弹出"恢复这个对话吗？"对话框：要么照常恢复，要么开新对话（之后你提到旧对话时 Claude 仍然可以查到它）。
### 会话的分叉与分支
三个命令都能复制对话，区别在于**副本在哪里跑**：`/subtask <task>` 派生一个继承完整对话的子智能体去干活，你继续干你的——它在 `claude agents` 里有自己的一行，干完后结果汇报回你的对话：
```
/subtask 调查一下为什么 auth 测试不稳定
```
`/fork [prompt]` 把对话复制到一个新的**后台会话**。副本带着之前的一切独立运行——不会有任何结果回到这个对话：
```
/fork 把 OAuth 方案从头到尾试一遍
```
如果你想亲自切换到副本而不是委托出去，用 `/branch [name]`，它会保留原对话，你之后可以用 `/resume` 回去：
```
/branch try-oauth-instead
```
> **注意**：`/fork` 和 `/subtask` 在 **v2.1.212** 互换了角色。v2.1.161 之前 `/fork` 是 `/branch` 的别名；v2.1.161 到 v2.1.211 期间它启动 forked 子智能体——也就是现在 `/subtask` 的行为。关闭智能体视图时，`/subtask` 不可用，`/fork` 保留 forked 子智能体的行为。
也可以从命令行分叉：
```bash
claude --resume auth-refactor --fork-session "try OAuth instead"
```
### 会话持久化
会话自动保存，可以随时恢复：
```bash
# 继续最近的对话
claude -c
# 按名字或 ID 恢复指定会话
claude -r "auth-refactor"
# 恢复并分叉，用于做实验
claude --resume auth-refactor --fork-session "alternative approach"
```
### 用量限制自动续跑（v2.1.234）
自 **v2.1.234** 起，被 claude.ai 用量限制卡住的会话，会在限制重置后自动续跑——不用你手动重新发提示。在 `/config` 的"用量限制时自动继续"里开关。
### 会话回顾（v2.1.108）
你离开一段时间回来后，Claude 可以简要回顾之前干了什么。这对所有套餐和提供商默认开启；在 `/config` → "Session recap" 里关。
> **OTEL 遥测——重新启用反馈问卷（v2.1.136+）**：采集 OpenTelemetry 数据的组织可以设 `CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL=1` 重新启用 Anthropic 的会话质量问卷。这个问卷在 OTEL 部署里默认关闭，因为它以前会被遥测管道改道。

> **OTEL 遥测——`assistant_response` 日志事件（v2.1.193+）**：Claude Code 会发出携带模型回复文本的 `claude_code.assistant_response` OpenTelemetry 日志事件，让 OTEL 管道在现有工具/事件遥测之外还能捕获 Claude 说了什么。

> **OTEL 遥测——缓存与 GenAI 属性（v2.1.300）**：`api_request` 事件新增 `cache_creation_5m_tokens`/`cache_creation_1h_tokens`，span 带上 GenAI 语义约定属性如 `gen_ai.provider.name`。

> **OTEL 遥测——`tool_decision` 属性（v2.1.301）**：`tool_decision` 事件新增 `classifier_verdict` 和 `permission_mode`。

> **OTEL 遥测——`safety_event`（v2.1.307；自 v2.1.312 起不再发送）**：每当某个工具调用被权限规则、自动模式、安全检查、hook 或沙箱拒绝、询问或退回，就发出一个 `claude_code.safety_event` 日志事件，带 `category`、`decision`（`accept`/`reject`/`sent_back`）和 `decision_source` 属性。不含命令文本、文件路径或主机名。按 v2.1.312 更新日志，Claude Code 不再发送该事件，但监控文档仍列着它。

> **OTEL 遥测——关联属性（v2.1.310）**：`tool_decision` 和 `tool_result` 事件新增 `request_id`，可以把调用关联到它的 API 响应；子智能体事件带 `parent_agent_id`。

> **OTEL 遥测——套餐与提供商属性（v2.1.317）**：指标、事件和 span 现在带 `anthropic.plan`、`anthropic.seat_type`、`anthropic.provider` 和 `anthropic.custom_base_url`。
**控制回顾行为：**
```bash
/recap    # 手动触发回顾
/config   # 开关自动回顾
```
或用环境变量：
```bash
CLAUDE_CODE_ENABLE_AWAY_SUMMARY=0 claude   # 关闭回顾
CLAUDE_CODE_ENABLE_AWAY_SUMMARY=1 claude   # 强制开启回顾
```
---
## 跨会话消息
> **v2.1.224 新增**，扩展到 v2.1.239。支持 **macOS、Linux，以及（自 v2.1.239 起）Windows**。
以前每个会话都是"孤岛"。跨会话消息让一个 Claude Code 会话可以和另一个会话对话——包括你其他机器上的会话和你的云会话——你可以把问题交给那个已经装好相关上下文的会话，而不用重新解释一遍。
### 发现会话
`ListAgents` 列出所有可以联系的对象：你派生的子智能体、这台机器上的其他本地会话、你的云会话，以及（连接了远程控制时）其他机器上的会话。每行按类型标注，自 v2.1.229 起还带 `offline` 和 `cloud` 标签，方便区分可达会话和休眠会话。**每行的名字就是地址**——发消息就发给它。
### 发送消息
`SendMessage` 接收目标和消息：
```
SendMessage({ to: "<会话名>", message: "你们对重试逻辑的结论是什么？" })
```
自 v2.1.232 起，只写名字就够了——除非两行真的重名，否则不用再加区分用的引用。
### 等会话空闲（`notify_when_idle`，v2.1.236）
你要联系的目标会话正在忙时，你通常想知道它什么时候干完，而不是反复去戳它。`SendMessage` 为此准备了 `notify_when_idle`：
```
SendMessage({ to: "auth-refactor", message: "迁移完了叫我一声", notify_when_idle: true })
```
它是**可选且一次性**的——目标会话下次空闲时发一条通知，然后订阅就结束了。没有轮询循环，也不会因为会话忙了又闲而重复通知。两个相关的 v2.1.239 变化：`ListAgents` 现在还报告**会话自己的名字**（让会话知道别人怎么联系它）和它在线的队友；跨会话消息在 **Windows** 上也可用了。
### `@` 提及简写（v2.1.232）
不用显式调工具，直接在提示词里 `@` 一个会话就能联系它：
```
@auth-refactor 迁移的测试都过了吗？
```
### 控制消息进来：`crossSessionInbound`
收到的消息由 `crossSessionInbound` 设置管理（v2.1.224+）：
| 取值 | 行为 |
|---|---|
| `"accept"` | 收到的消息会被交付给本会话的 Claude |
| `"hold"` | 你会看到消息到达的通知，但不交付 |
| `"refuse"` | 收到的消息直接丢弃 |

这些值构成一条阶梯——`accept < hold < refuse`——**项目设置和本地设置只能比用户级更严格**。项目可以收紧消息的接收，但永远不能放宽。自 v2.1.232 起，该设置在 `/config` 里也有对应行："来自你其他会话的消息"。
### 覆盖范围和限制
- 同一台机器上的本地会话，加上你的云会话。
- 其他机器上的远程控制会话，按名字可寻址（v2.1.225）。
- 云会话**能收到**你的消息，但目前还不能回复本地会话——去它自己的对话记录里看答案。
- macOS 和 Linux 自 v2.1.224 起支持；Windows 自 v2.1.239 起。
---
## 交互功能
### 键盘快捷键
Claude Code 支持快捷键提升效率。这是官方文档的完整参考：
| 快捷键 | 说明 |
|---|---|
| `Ctrl+C` | 取消当前输入/生成 |
| `Ctrl+D` | 退出 Claude Code |
| `Ctrl+G` | 在外部编辑器里编辑计划 |
| `Ctrl+L` | 重绘屏幕（仅重绘——双击 `/clear` 的快捷方式在 v2.1.238 被移除） |
| `Ctrl+O` | 切换详细输出（查看推理过程） |
| `Ctrl+R` | 反向搜索历史。默认搜索**所有项目的所有提示词**（v2.1.129+）；在选择器里按 `Ctrl+S` 可以缩小到当前项目。更早版本默认只搜当前项目。 |
| `Ctrl+T` | 切换任务列表视图 |
| `Ctrl+B` | 把任务转到后台 |
| `Esc+Esc` | 回退代码/对话 |
| `Shift+Tab` / `Alt+M` | 切换权限模式 |
| `Option+P` / `Alt+P` | 切换模型 |
| `Option+T` / `Alt+T` | 切换扩展思考 |
| `Option+O` / `Alt+O` | 切换快速模式（`/fast`） |
| `Ctrl+X` `Ctrl+K` | 停止所有后台子智能体 |
| `Ctrl+Enter`（或 `Ctrl+X` `Ctrl+S`） | 立即发送——把排队的消息一次全发出去。自 v2.1.281 起，正在运行的工具和子智能体会转入后台，而不是取消本轮。已发送和排队的消息在被模型接收前保持灰色（v2.1.275） |
| `Ctrl+S` | 暂存当前提示词；再按一次恢复 |
| `Ctrl+_` | 撤销输入框的上一次编辑 |
| `:` | 在单词开头输入 `:` 打开表情 shortcode 补全，如 `:heart:`（v2.1.217+） |
**行编辑（标准 readline 快捷键）：**
| 快捷键 | 动作 |
|---|---|
| `Ctrl + A` | 跳到行首 |
| `Ctrl + E` | 跳到行尾 |
| `Ctrl + K` | 剪切到行尾 |
| `Ctrl + U` | 剪切到行首 |
| `Ctrl + W` | 向前删一个词 |
| `Ctrl + Y` | 粘贴（yank） |
| `Tab` | 自动补全 |
| `↑ / ↓` | 命令历史 |
### 无障碍
屏幕阅读器模式（v2.1.208+）把 CLI 切换到为屏幕阅读器设计的纯文本渲染模式。用 CLI 参数、环境变量，或用户设置（`~/.claude/settings.json`）、托管设置或 `--settings` 传入的文件里的 `axScreenReader` 键开启——自 v2.1.305 起 Claude Code 忽略该键和设置文件 `env` 块里的 `CLAUDE_AX_*` 变量在项目与本地设置中的写法：
```bash
claude --ax-screen-reader
```
```bash
export CLAUDE_AX_SCREEN_READER=1
```
```json
{
  "axScreenReader": true
}
```
### 自定义按键绑定
运行 `/keybindings` 创建自定义快捷键，它会打开 `~/.claude/keybindings.json` 供编辑（v2.1.18+）。
**配置格式**：
```json
{
  "$schema": "https://www.schemastore.org/claude-code-keybindings.json",
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+e": "chat:externalEditor",
        "ctrl+u": null,
        "ctrl+k ctrl+s": "chat:stash"
      }
    },
    {
      "context": "Confirmation",
      "bindings": {
        "ctrl+a": "confirmation:yes"
      }
    }
  ]
}
```
把绑定设为 `null` 可以解除默认快捷键。
### 可用的上下文
按键绑定按 UI 上下文划分作用域：
| 上下文 | 可用的动作 |
|---|---|
| **Chat** | `submit`、`cancel`、`cycleMode`、`modelPicker`、`thinkingToggle`、`undo`、`externalEditor`、`stash`、`imagePaste` |
| **Confirmation** | `yes`、`no`、`previous`、`next`、`nextField`、`cycleMode`、`toggleExplanation` |
| **Global** | `interrupt`、`exit`、`toggleTodos`、`toggleTranscript` |
| **Autocomplete** | `accept`、`dismiss`、`next`、`previous` |
| **HistorySearch** | `search`、`previous`、`next` |
| **Settings** | 设置界面的上下文导航 |
| **Tabs** | 标签页切换和管理 |
| **Help** | 帮助面板导航 |

总共 18 个上下文，包括 `Transcript`、`Task`、`ThemePicker`、`Attachments`、`Footer`、`MessageSelector`、`DiffDialog`、`ModelPicker` 和 `Select`。
### 组合键支持
按键绑定支持组合键序列（多键组合）：
```
"ctrl+k ctrl+s"  → 两键序列：先按 ctrl+k，再按 ctrl+s
"ctrl+shift+p"   → 同时按修饰键
```
**按键语法**：
- **修饰键**：`ctrl`（或 `control`）、`alt`（或 `opt`、`option`、`meta`）、`shift`、以及 `cmd`（或 `command`、`super`、`win`）——`cmd` 是独立修饰键，不是 `meta` 的别名，且只在终端上报 Super 键时才能检测到
- **大写隐含 Shift**：`K` 等价于 `shift+k`
- **特殊键**：`escape`、`enter`、`return`、`tab`、`space`、`backspace`、`delete`、方向键
### 保留和冲突的按键
| 按键 | 状态 | 说明 |
|---|---|---|
| `Ctrl+C` | 保留 | 不能重绑（中断） |
| `Ctrl+D` | 保留 | 不能重绑（退出） |
| `Ctrl+B` | 终端冲突 | tmux 前缀键 |
| `Ctrl+A` | 终端冲突 | GNU Screen 前缀键 |
| `Ctrl+Z` | 终端冲突 | 进程挂起 |
> **提示**：如果某个快捷键没反应，检查是否和你的终端模拟器或多路复用器冲突。
### Tab 补全
Claude Code 提供智能 Tab 补全：
```
用户：/rew<TAB>     → /rewind
用户：/plu<TAB>     → /plugin
用户：/plugin <TAB> → /plugin install → /plugin enable → /plugin disable
```
### 命令历史
访问之前的命令：
```
用户：<↑>        # 上一条命令
用户：<↓>        # 下一条命令
用户：Ctrl+R     # 搜索历史（reverse-i-search)`test': run all tests
```
### 多行输入
写复杂提问时，用 `\` + 回车、Option+Enter（Mac）、Shift+Enter 或 Ctrl+J 起新行。没有 `\end` 结束符——按 Enter 直接发送：
```bash
用户：实现一个用户认证系统 \
要求如下： \
- JWT 令牌 \
- 邮箱验证 \
- 密码重置 \
- 支持 2FA
Claude：【处理多行请求】
```
### 行内编辑
发送之前直接改命令：
```
用户：Deploy to prodcution<退格><退格>uction
【发送前行内编辑】
```
### Vim 模式
给文本编辑启用 Vi/Vim 按键。

**开启方式**：
- 通过 `/config`（切换"Editor / Vim mode"）或在 `~/.claude/settings.json` 里设 `editorMode: "vim"` 开启。独立的 `/vim` 斜杠命令已被移除（见 [issue #43370](https://github.com/anthropics/claude-code/issues/43370)）；vim 模式现在完全靠配置驱动。
- 模式切换：`Esc` 进 NORMAL，`i/a/o` 进 INSERT，`v` 进 VISUAL，`V` 进 VISUAL-LINE（v2.1.118+）

**导航键**：
- `h` / `l` — 左右移动
- `j` / `k` — 上下移动
- `w` / `b` / `e` — 按词移动
- `0` / `$` — 跳到行首/行尾
- `gg` / `G` — 跳到开头/结尾
- `%` — 跳到匹配括号；配合 `d`、`c`、`y` 使用（v2.1.301）

**文本对象**：
- `iw` / `aw` — 词内/词周
- `i"` / `a"` — 引号字符串内/周
- `i(` / `a(` — 括号内/周

**Visual 模式（v2.1.118+）**：
| 按键 | 模式 | 行为 |
|---|---|---|
| `v` | Visual | 按字符选择，带视觉反馈；用移动键扩展 |
| `V` | Visual-line | 按行选择；总是选整行 |
| `y` | Yank | 复制当前选区 |
| `d` / `x` | Delete | 删除当前选区 |
| `c` | Change | 删除选区并进入 INSERT |
| `Esc` | 退出 | 回到 NORMAL |

Visual 选区会在输入框里高亮显示，提交 yank、删除或修改之前，你能先看清到底会操作什么。
### Bash 模式
用 `!` 前缀直接执行 shell 命令：
```bash
! npm test
! git status
! cat src/index.js
```
适合快速执行命令而不用切换上下文。
**自 v2.1.193 起**：bash 模式（`!`）支持实时文件路径补全，写 shell 命令时路径边打边补全，不用离开输入框。
**自 v2.1.186 起**：`!` 命令的输出会自动发给 Claude，Claude 会回应它。想保持旧行为（输出只进上下文、不回应），在 `settings.json` 里设 `"respondToBashCommands": false`。

---
## 输出风格
输出风格改变的是 Claude **怎么说**，而不是它知道什么。它修改系统提示来设定角色、语气和默认回复格式。当你每轮都要重复提醒同一种语气，或者想让 Claude 扮演工程师以外的角色时，就用它。要给项目或代码库下指令，请用 [CLAUDE.md](../02-memory/)——那是另一种机制，权衡不同。
### 内置风格
| 风格 | 行为 |
|---|---|
| **Default** | 标准系统提示，为高效完成软件工程任务调校 |
| **Proactive** | Claude 立即执行，对常规决策直接做合理假设而不是停下来问。比自动模式更强的自主执行指引，但**不改变**你的权限模式——权限提示照旧出现 |
| **Explanatory** | 在步骤之间加教学式"洞察"，解释实现选择和代码库模式 |
| **Learning** | 协作式边学边做。Claude 分享洞察，**并且**留 `TODO(human)` 标记让你亲自实现一些小的战略性部分 |
| **Concise**（v2.1.237） | Claude 开门见山给结果，跳过开场白和过程叙述。详尽程度不变——只是把答案周围的"包装"去掉。在 `/config` → Output style 里选，或设 `"outputStyle": "Concise"` |
### 选择风格
运行 `/config` 选 **Output style**，或运行 `/output-style <风格>` 直接切换——不带参数时列出可用风格并标出当前的。选择会保存到 `.claude/settings.local.json`。不想走菜单的话直接改设置：
```json
{
  "outputStyle": "Explanatory"
}
```
> **注意**：独立的 `/output-style` 命令在 v2.1.73 被弃用、v2.1.91 被移除，但**在 v2.1.269 回归了**，v2.1.278 里是活的。它在无头和远程控制会话里都能用。`/config` 和 `outputStyle` 设置也仍然有效。自 v2.1.251 起，会话中途切换风格从你的下一条消息起生效；Claude Code 会把新风格的指令作为一条消息送进对话。更早的版本只在 `/clear` 或新会话后生效。终端里风格文件在启动时读取，所以新建或修改风格文件后要重启 Claude Code。
### 自定义输出风格
自定义风格是一个带 frontmatter 的 Markdown 文件，放在三个层级之一：
- 用户：`~/.claude/output-styles/`
- 项目：`.claude/output-styles/`
- 托管策略：托管设置目录里的 `.claude/output-styles/`
项目风格从工作目录到仓库根目录之间的每个 `.claude/output-styles/` 加载。自 v2.1.178 起，当嵌套目录定义了同名风格时，离工作目录最近的那个赢。
```markdown
---
name: Diagrams first
description: Lead every explanation with a diagram
keep-coding-instructions: true
---
When explaining code, architecture, or data flow, start with a Mermaid diagram showing the structure, then explain in prose.
```
| Frontmatter | 用途 | 默认 |
|---|---|---|
| `name` | 风格名（不写就用文件名） | 继承文件名 |
| `description` | 显示在 `/config` 选择器里 | 无 |
| `keep-coding-instructions` | 保留 Claude Code 内置的软件工程指令 | `false` |
| `force-for-plugin` | 仅插件风格：插件启用时自动应用，覆盖用户的 `outputStyle` | `false` |

**设 `keep-coding-instructions: true`**：当你在改变 Claude 的沟通方式、但仍要它照常写代码时用。不设：当 Claude 根本不是在做软件工程时——比如写作助手或数据分析师。
### 作用域与成本
输出风格只作用于**主对话**。子智能体跑自己的系统提示，所以风格改变不了子智能体的回复；fork 是例外，它继承父级的完整系统提示。加指令会增加输入 token，不过提示词缓存能吸收首次请求后的大部分。Explanatory 和 Learning 天生输出更长，会增加输出 token。
### 对比
| 功能 | 工作方式 | 什么时候用 |
|---|---|---|
| 输出风格 | 修改系统提示 | 想每轮换角色、语气或格式 |
| [CLAUDE.md](../02-memory/) | 在系统提示后加一条用户消息 | Claude 应该永远了解你的项目约定 |
| `--append-system-prompt` | 向系统提示追加，不删任何东西 | 一次性、单次调用的追加 |
| [子智能体](../04-subagents/) | 用自己的系统提示、模型和工具运行 | 想要一个单独划定范围的帮手 |
| [技能](../03-skills/) | 被调用时加载任务专属指令 | 有可复用的工作流 |
---
## 状态栏
状态栏是自定义命令的输出，渲染在会话底部。用 `/statusline` 配置，或直接设置：
```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 0
  }
}
```
`padding` 默认 `0`。Claude Code 把一个 JSON 对象通过 stdin 传给命令，显示什么由脚本决定。
### 可用的输入字段
| 分组 | 字段 |
|---|---|
| 会话 | `session_id`、`session_name`、`prompt_id`、`transcript_path`、`cwd`、`version` |
| 模型 | `model.id`、`output_style.name`、`effort.level`、`fast_mode`、`thinking.enabled` |
| 智能体 | `agent.name`、`vim.mode` |
| 成本 | `cost.total_cost_usd`、`cost.total_duration_ms`、`cost.total_api_duration_ms`、`cost.total_lines_added` |
| 上下文 | `context_window.context_window_size`、`.current_usage`、`.remaining_percentage`、`.total_input_tokens`、`.used_percentage` |
| 限额 | `rate_limits.five_hour.used_percentage`、`.resets_at` |
| 仓库 | `pr.number`、`pr.review_state`、`workspace.project_dir`、`workspace.added_dirs`、`workspace.git_worktree`、`workspace.repo.host` |
| Worktree | `worktree.name`、`.branch`、`.path`、`.original_branch`、`.original_cwd` |
### 示例
```bash
#!/bin/bash
# ~/.claude/statusline.sh —— 模型、上下文用量和成本
input=$(cat)
model=$(echo "$input" | jq -r '.model.id')
used=$(echo "$input" | jq -r '.context_window.used_percentage')
cost=$(echo "$input" | jq -r '.cost.total_cost_usd')
printf '%s | ctx %.0f%% | $%.2f' "$model" "$used" "$cost"
```
> **注意**：`statusLine` 需要工作区信任。状态栏脚本的环境里还会收到 `COLUMNS` 和 `LINES`（v2.1.153+），以便按终端尺寸调整输出。
---
## TUI 模式（全屏模式）
> **v2.1.110 新增**：TUI（文本用户界面）模式以全屏、无闪烁的方式渲染 Claude Code——特别适合 tmux 或 iTerm2 分屏等终端多路复用场景。
### 开启 TUI 模式
用 `/tui` 命令切换渲染器，或启动前设 `CLAUDE_CODE_NO_FLICKER=1`：
```bash
/tui fullscreen   # 会话内切换到全屏
/tui default      # 切回经典渲染器
CLAUDE_CODE_NO_FLICKER=1 claude   # 直接以全屏启动
```
### 配置
| 设置 | 说明 | 默认 |
|---|---|---|
| `autoScrollEnabled` | 自动滚动到最新消息 | `true` |
通过 `/config` 或 `settings.json` 关闭自动滚动：
```json
{
  "autoScrollEnabled": false
}
```
### 专注视图
`/focus` 命令切换专注视图——一个只显示最重要输出的无干扰界面。`Ctrl+O` 现在只在普通/详细对话记录之间切换（专注视图归 `/focus` 管）。

---
## 语音输入
语音输入提供"按住说话"式的语音输入，让你开口说话就能给 Claude Code 下指令。
### 开启语音输入
```
/voice
```
### 功能
| 功能 | 说明 |
|---|---|
| **按住说话** | 按住键录音，松开发送 |
| **20 种语言** | 语音转文字支持 20 种语言 |
| **自定义按键** | 通过 `/keybindings` 配置说话键 |
| **账号要求** | 语音转文字需要 Claude.ai 账号处理 |
### 配置
在按键绑定文件里（`/keybindings`）自定义说话键。语音转文字使用你的 Claude.ai 账号处理。

---
## Channels
Channels 是一个研究预览功能，让外部服务通过 MCP 服务器把事件"推"进正在运行的 Claude Code 会话。来源包括 Telegram、Discord、iMessage 和任意 webhook，Claude 可以实时响应通知，不需要轮询。
> **鉴权（v2.1.128+）**：`--channels` 现在同时支持 Pro/Max/Ultra OAuth **和** API 密钥（console）鉴权。更早版本只支持 OAuth。
### 订阅 Channels
```bash
# 启动时订阅一个 channel 插件
claude --channels plugin:telegram@claude-plugins-official
# 订阅多个来源（空格分隔）
claude --channels plugin:discord@claude-plugins-official plugin:telegram@claude-plugins-official
```
### 支持的集成
| 集成 | 说明 |
|---|---|
| **Discord** | 在你的会话里收发 Discord 消息 |
| **Telegram** | 在你的会话里收发 Telegram 消息 |
| **iMessage** | 在你的会话里收 iMessage 通知 |
| **Webhooks** | 接收任意 webhook 来源的事件 |
### 配置
启动时用 `--channels` 参数配置 channels。企业部署用托管设置控制允许哪些 channel 插件：
```json
{
  "channelsEnabled": true,
  "allowedChannelPlugins": [
    { "marketplace": "claude-plugins-official", "plugin": "discord" },
    { "marketplace": "claude-plugins-official", "plugin": "telegram" }
  ]
}
```
`allowedChannelPlugins` 托管设置控制整个组织允许哪些 channel 插件。它替代 Anthropic 维护的允许列表，并要求 `channelsEnabled: true`。
### 工作原理
1. MCP 服务器充当连接外部服务的 channel 插件
2. 收到的消息和事件被推送到活跃的 Claude Code 会话
3. Claude 可以在会话上下文里阅读并回应消息
4. channel 插件必须在 Anthropic 维护的允许列表上，或管理员设置的 `allowedChannelPlugins` 列表上
5. 不需要轮询——事件实时推送
---
## Chrome 集成
Chrome 集成把 Claude Code 连到你的 Chrome 或 Microsoft Edge 浏览器，实现实时网页自动化和调试。这是自 v2.0.73+ 起的 beta 功能（需要 Claude in Chrome 扩展 v1.0.36+）。
### 开启 Chrome 集成
**启动时**：
```bash
claude --chrome     # 开启 Chrome 连接
claude --no-chrome  # 关闭 Chrome 连接
```
**会话内**：
```
/chrome
```
选"Enabled by default"（默认开启）即可对所有后续会话激活 Chrome 集成。Claude Code 共享你浏览器的登录状态，所以它能操作已登录的网页应用。
> **注意**：自 v2.1.290 起，项目的设置文件不能开启 Chrome 集成——请用 `--chrome`、`/chrome` 或你的用户设置。
### 能力
| 能力 | 说明 |
|---|---|
| **实时调试** | 读控制台日志、检查 DOM 元素、实时调试 JavaScript |
| **设计验证** | 对比渲染后的页面和设计稿 |
| **表单验证** | 测试表单提交、输入校验和错误处理 |
| **网页应用测试** | 操作已登录的应用（Gmail、Google Docs、Notion 等） |
| **数据提取** | 抓取并处理网页内容 |
| **会话录制** | 把浏览器操作录成 GIF |
### 站点级权限
Chrome 扩展管理按站点的访问权限。随时通过扩展弹窗为特定站点授权或撤销授权。Claude Code 只操作你明确允许的站点。
### 工作原理
Claude Code 在一个可见的窗口里控制浏览器——你可以实时看到每一步操作。当浏览器遇到登录页或验证码时，Claude 会暂停，等你手动处理完再继续。
### 已知限制
- **浏览器支持**：Chrome 和 Edge；Claude Code 也能连接 Brave、Arc、Vivaldi、Opera 等其他基于 Chromium 的浏览器
- **WSL**：Windows 子系统 Linux 里不可用
- **第三方提供商**：不支持 Bedrock、Vertex 或 Foundry API 提供商
- **Service worker 空闲**：Chrome 扩展的 service worker 在长会话中可能进入空闲状态
> **提示**：Chrome 集成是 beta 功能。浏览器支持未来可能扩大。
---
## 远程控制
远程控制让你用手机、平板或任意浏览器，继续操作本地正在跑的 Claude Code 会话。本地会话一直在你的机器上跑——什么都不会搬上云。支持 Pro、Max、Ultra、Team 和 Enterprise 套餐（v2.1.51+）。如果 Enterprise 自定义角色管着你的权限，你需要一个同时带云会话权限和 **Claude Code 远程控制**权限的角色。远程控制**不再是研究预览**——该标签在 2026 年第 34 周被移除。任何运行 `claude remote-control` 的机器现在都会作为**设备卡片**出现在 Claude 应用的 Code 标签页里，你可以直接从手机在那台机器上开会话，而不是先在机器上开好再连上去。
### 启动远程控制
**命令行启动**：
```bash
# 以默认会话名启动
claude remote-control
# 自定义会话名
claude remote-control --name "Auth Refactor"
```
**会话内启动**：
```
/remote-control
/remote-control "Auth Refactor"
```
**可用参数**：
| 参数 | 说明 |
|---|---|
| `--name "标题"` | 自定义会话标题，方便辨认 |
| `--verbose` | 显示详细连接日志 |
| `--settings <文件>` | 给服务器启动的每个会话应用一个设置文件（v2.1.321）。文件变化时，不重启 `claude remote-control` 就不会开新会话。要放在 `remote-control` 之后：放在动词前面的 `--settings` 会让远程控制拒绝启动 |
> **注意（v2.1.300）**：`claude remote-control` 不再接受 `--sandbox` 或 `--no-sandbox`（它们从来没有生效过；现在传了会直接报错退出）。想给远程控制会话加沙箱，请在设置文件里设 `sandbox.enabled`。

> **退出状态与分享链接（v2.1.325）**：更新日志补充说，`claude remote-control` 自行停止时以状态码 4 退出（单会话运行仍为 0），无法注册时以 69 退出，方便服务管理器重启它。如果连接的会话有分享链接，或 Claude Code 无法检查是否有，`/resume` 和 `/teleport` 在打开另一个对话时会断开远程控制——否则持有链接的人能看到；运行 `/remote-control` 可以连接新对话。远程控制文档把分享链接检查的时间定在 v2.1.324；更新日志列在 v2.1.325。
### 连接到会话
从其他设备连接有三种方式：
1. **会话 URL**——会话启动时打印在终端里；任意浏览器打开即可
2. **二维码**——启动后按空格键显示可扫描的二维码
3. **按名字找**——在 claude.ai/code 或 Claude 移动应用（iOS/Android）里浏览你的会话
### 安全性
- 你的机器**不开任何入站端口**
- 仅出站 HTTPS，走 TLS
- **范围受限的凭证**——多个短效、窄范围 token
- **会话隔离**——每个远程会话相互独立
### 远程控制 vs 网页版 Claude Code
| 方面 | 远程控制 | 网页版 Claude Code |
|---|---|---|
| **执行位置** | 你的机器上 | Anthropic 云端 |
| **本地工具** | 完整访问本地 MCP 服务器、文件和 CLI | 没有本地依赖 |
| **使用场景** | 换个设备继续本地的工作 | 从任意浏览器全新开始 |
### 限制
- 每个交互式 Claude Code 进程一个远程会话——服务器模式（`claude remote-control`）可同时服务多个（`--capacity`，默认 32）
- 主机上的终端必须保持打开
- 网络不可达时，服务器模式约 10 分钟后退出；交互式会话会持续重试，网络恢复后自动重连
- 会话固定在启动时所在的文件夹；连接的客户端不能把它挪到别的文件夹（v2.1.321）
### 使用场景
- 不在电脑前时，用手机或平板控制 Claude Code
- 享受 claude.ai 更丰富的界面，同时保持本地工具执行
- 出门在外做快速代码审查，用上完整的本地开发环境
### 推送通知（v2.1.110）
远程控制激活且 `/config` 里开启了"Claude 决定时推送"后，Claude 可以给你的手机发推送——比如长任务完成或需要你输入时。开启方法：
1. 激活远程控制：`/remote-control` 或 `claude --rc`
2. 打开 `/config`，开启 **Push when Claude decides**
推送通知需要 Claude 订阅和 Claude 移动应用。
### 关闭远程控制（`disableRemoteControl`，v2.1.128+）
Team 或 Enterprise 管理员可以用 `disableRemoteControl` 设置彻底禁用远程控制。设为 `true` 时，`claude remote-control` 和 `/remote-control` 都拒绝启动。
```json
{
  "disableRemoteControl": true
}
```
该设置在**托管/策略**作用域生效（如 macOS 上的 `/Library/Application Support/ClaudeCode/managed-settings.json`），个人用户无法覆盖。适用于全组织强制"只能本地执行"的场景。
> **API 密钥套餐下远程控制被自动禁用（v2.1.139）**：只要设置了以下任何一项——即使你同时用 claude.ai 登录——远程控制就**被静默禁用**：
> - `ANTHROPIC_API_KEY`
> - `ANTHROPIC_AUTH_TOKEN`
> - `apiKeyHelper`（settings.json）
>
> 同样的条件会禁用 [`/schedule`](#定时任务)、claude.ai MCP 连接器和通知偏好——这四个走 claude.ai 桥接的功能都要求 OAuth 登录是活跃凭证。想用这些功能，请取消设置 API 密钥（或用 Pro/Max/Ultra OAuth 套餐）。
---
## Web 会话
Web 会话让你直接在浏览器里（claude.ai/code）运行 Claude Code，或从命令行创建网页会话。
### 创建 Web 会话
```bash
# 从命令行创建新的网页会话
claude --cloud "implement the new API endpoints"
# --remote 是弃用的别名
```
这会在 claude.ai 上启动一个 Claude Code 会话，你可以在任意浏览器访问。
### 在本地恢复 Web 会话
如果你在网页上开了会话，想在本地继续：
```bash
# 在本地终端恢复网页会话——打开你的网页会话选择器
claude --teleport
```
或在交互式 REPL 里：
```
/teleport
```
`/tp` 是 `/teleport` 的别名。两者都需要 claude.ai 订阅。云会话会显示 `/teleport` 提示，教你怎么在本地继续（v2.1.223）。如果云会话被压缩过，只有摘要会被带过来——被摘要覆盖的早期消息不会复制到你的终端（Claude Code 自 v2.1.311 起会对此警告）。
> **来自更新日志**：v2.1.223 的更新日志显示了一个参数形式 `claude --teleport <会话 id>`，可以直接跳到已知会话。CLI 参考只记录了不带参数的选择器形式，所以除非你手里已有会话 ID，否则推荐用 `claude --teleport`。
### 使用场景
- 在一台机器上开工，在另一台继续
- 把会话 URL 分享给团队成员
- 用网页 UI 做可视化 diff 审查，再切回终端执行
---
## 桌面应用
Claude Code 桌面应用是一个独立应用，提供可视化 diff 审查、并行会话和集成连接器。支持 macOS 和 Windows（Pro、Max、Ultra、Team 和 Enterprise 套餐）。
### 安装
从 [claude.ai](https://claude.ai) 下载对应平台版本：
- **macOS**：通用构建（Apple Silicon 和 Intel）
- **Windows**：提供 x64 和 ARM64 安装包
安装步骤见[桌面应用快速上手](https://code.claude.com/docs/en/desktop-quickstart)。
### 从 CLI 移交
把当前 CLI 会话转到桌面应用：
```
/desktop
```
### 核心功能
| 功能 | 说明 |
|---|---|
| **Diff 视图** | 按文件的可视化审查，支持行内评论；Claude 会读评论并据此修改 |
| **应用预览** | 用内嵌浏览器自动启动开发服务器，实时验证 |
| **PR 监控** | **自动修复**让 Claude 修失败的 CI 检查和审查评论；**准备好就合并**开启 GitHub 自动合并（本地会话里默认 squash，除非基础分支使用合并队列）。两者都在会话 **Changes** 卡片里该 PR 的 **⋮** 菜单里 |
| **并行会话** | 侧边栏多个会话；打开提示框下的 **Worktree** 按钮可以给会话配一个独立的 Git worktree（默认关闭） |
| **定时任务** | 周期任务（每小时、每天、工作日、每周），应用打开时运行 |
| **富渲染** | 代码、markdown 和图表渲染，带语法高亮；GitHub 风格 Markdown 任务列表复选框（`- [ ]` / `- [x]`）渲染为复选框（v2.1.149+） |
### 应用预览配置
在 `.claude/launch.json` 里配置开发服务器行为：
```json
{
  "version": "0.0.1",
  "configurations": [
    {
      "name": "my-app",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "dev"],
      "port": 3000
    }
  ]
}
```
### 连接器
连接外部服务获得更丰富的上下文：
| 连接器 | 能力 |
|---|---|
| **GitHub** | PR 监控、issue 追踪、代码审查 |
| **Slack** | 通知、频道上下文 |
| **Linear** | issue 追踪、sprint 管理 |
| **Notion** | 文档、知识库访问 |
| **Asana** | 任务管理、项目追踪 |
| **日历** | 日程感知、会议上下文 |
> **注意**：远程（云）会话不支持连接器。
### 远程和 SSH 会话
- **远程会话**：跑在 Anthropic 云基础设施上，应用关了也在继续。可从 claude.ai/code 或 Claude 移动应用访问
- **SSH 会话**：通过 SSH 连接远程机器，完整访问远程文件系统和工具。远程机器上必须装有 Claude Code
### 桌面应用中的权限模式
桌面应用支持和 CLI 相同的权限模式：
| 模式 | 行为 |
|---|---|
| **Manual**（默认） | 审查并批准每一次编辑和命令 |
| **Accept edits** | 文件编辑自动放行；命令仍需手动批准 |
| **Plan** | 动手之前先审方案 |
| **Auto** | 常规操作不打扰；先由后台分类器检查 |
| **Bypass permissions** | 自动执行（仅限沙箱，管理员控制） |
### 企业功能
- **管理控制台**：控制组织的 Code 标签页访问和权限设置
- **MDM 部署**：macOS 用 MDM，Windows 用 MSIX 部署
- **SSO 集成**：组织成员强制单点登录
- **托管配置**：集中管理团队配置和模型可用性
---
## 任务列表
任务列表提供持久的任务追踪，即使上下文被压缩（对话历史被裁剪以塞进上下文窗口）也不丢。
### 切换任务列表
会话中按 `Ctrl+T` 开关任务列表视图。
### 持久任务
任务跨上下文压缩保留，保证复杂多步实施中的长期工作项不会因为上下文被裁剪而丢失。
### 命名任务目录
用 `CLAUDE_CODE_TASK_LIST_ID` 环境变量创建跨会话共享的命名任务目录：
```bash
export CLAUDE_CODE_TASK_LIST_ID=my-project-sprint-3
```
这样多个会话共享同一个任务列表，适合团队协作或多会话项目。
---
## 提示建议
提示建议会根据你的 git 历史和当前对话上下文，在输入框下方显示灰色的示例命令。
### 工作原理
- 建议以灰色文字显示在输入提示下方
- 按 `Tab` 或 `右方向键` 把建议填进输入框，再按 `Enter` 发送
- 开始打字即消除建议
- 建议是上下文感知的，取材于 git 历史和对话状态
- **VS Code（v2.1.325）**：Claude 回复后，扩展面板可以在空的提示框里以灰色斜体显示建议的下一条提示。按 `Tab` 把它变成可编辑文字再发送；在接受前按 `Enter` 不会把建议发出去。每条建议用一个简短的后台请求，计入套餐用量或 API 成本
### 关闭提示建议
```bash
export CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION=false
```
或在设置文件里把 `promptSuggestionEnabled` 设为 `false`，或在 `/config` 里关闭"Prompt suggestions"。VS Code 里请在 `~/.claude/settings.json` 设置：新对话不再显示建议，已打开的对话在运行 **Developer: Reload Window** 后也不再显示。`CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` 优先于设置，所以如果你把它设成 `true`，请在设置处改成 `false`。

---
## Git Worktree
Git Worktree 让你在一个隔离的 worktree 里启动 Claude Code，可以并行处理不同分支，不用 stash 或来回切换。
### 在 Worktree 里启动
```bash
# 在隔离的 worktree 里启动 Claude Code
claude --worktree
# 或
claude -w
```
### Worktree 位置
Worktree 创建在：
```
<repo>/.claude/worktrees/<name>
```
### Monorepo 的稀疏检出
用 `worktree.sparsePaths` 设置在 monorepo 里做稀疏检出，降低磁盘占用和克隆时间：
```json
{
  "worktree": {
    "sparsePaths": [".claude", "packages/my-package", "shared/"]
  }
}
```
记得包含 `.claude`，这样每个 worktree 也能拿到仓库的 `.claude/settings.json` 和 `.claude/rules/`。
### 基础分支引用（`worktree.baseRef`）
**`worktree.baseRef`**（v2.1.133 新增）——控制 `claude --worktree` 从 `origin/<default>` 还是本地 `HEAD` 建分支。
- `"fresh"`（默认）——从 `origin/<默认分支>` 建分支，忽略本地未推送的提交。**这撤销了 v2.1.128 引入的行为**，v2.1.128 之后依赖"本地 HEAD 建分支"的用户需要显式改回来。
- `"head"`——从本地 `HEAD` 建分支，保留未推送的提交。
设在 `~/.claude/settings.json`：
```json
{
  "worktree": {
    "baseRef": "head"
  }
}
```
### 后台会话隔离（`worktree.bgIsolation`）
**`worktree.bgIsolation`**（v2.1.143 新增）——控制后台会话（来自 `/bg`、`claude --bg` 或智能体视图）是拥有自己的 worktree，还是直接改当前工作副本。
- *（默认）*——后台会话在 `<repo>/.claude/worktrees/` 下创建隔离的 worktree，和 `--worktree` 一样。
- `"none"`——后台会话直接改当前工作副本。
适用于 worktree 不现实时（比如繁重的原生构建产物）或后台智能体必须和前台会话协同编辑时：
```json
{
  "worktree": {
    "bgIsolation": "none"
  }
}
```
代价：`"none"` 去掉了 worktree 隔离这层保险——后台和前台会话的并发编辑可能在实时工作副本上产生合并冲突。
### Worktree 工具与 Hooks
| 项目 | 说明 |
|---|---|
| `EnterWorktree` | 进入 worktree 的工具；自 v2.1.157 起，可以在会话中途切换到 Claude 管理的其他 worktree |
| `ExitWorktree` | 退出并清理当前 worktree |
| `WorktreeCreate` | 创建 worktree 时触发的 hook 事件。让 hook 打印真实路径：Claude Code 会拒绝经过仓库根目录之下符号链接的路径；自 v2.1.325 起 `EnterWorktree` 也一样 |
| `WorktreeRemove` | 移除 worktree 时触发的 hook 事件 |

自 v2.1.157 起，Claude 管理的 worktree 在智能体完成后保持未锁定状态，`git worktree remove`/`prune` 可以清理它们。对于 `-p` 非交互运行，[worktree 文档](https://code.claude.com/docs/en/worktrees#clean-up-worktrees)说 Claude 不会清理它们的 worktree，Claude Code 会把创建时对每个 worktree 加的锁一直留着，直到之后某个会话的过期锁清理释放它。
> **隔离的 worktree 拒绝部分 git 命令（v2.1.325）**：更新日志补充说，隔离 worktree 里的会话或智能体现在会被拒绝 `git bisect run`、`git maintenance register|start` 和 `scalar` 的设置命令，并被告知哪些命令仍可用。worktree 文档尚未列出这一点。
### 自动清理
退出交互式 worktree 会话时，如果 worktree 没有改动，Claude 会自动删除它和它的分支（命名的会话会先问）。如果它有改动或新提交，或者有带新提交的其他分支检出于其中（自 v2.1.304 起），Claude 会问你要保留还是删除。非交互 `-p` 运行的 worktree 会原地保留。
### 使用场景
- 在功能分支上干活，同时保持 main 分支不受影响
- 在隔离环境跑测试，不影响工作目录
- 在可丢弃的环境里做实验性改动
- 在 monorepo 里稀疏检出特定包，加快启动
---
## 沙箱
沙箱为 Claude Code 执行的 Bash 命令提供操作系统级的文件系统和网络隔离。它和权限规则互为补充，提供额外的安全层。
### 开启沙箱
**斜杠命令**（在其 **Mode** 标签页选择自动放行还是常规权限；选择会保存到本项目的 `.claude/settings.local.json`）：
```
/sandbox
```
**设置文件**（所有项目）：在 `~/.claude/settings.json` 里设 `"sandbox": { "enabled": true }`。
**单次会话**，不写设置文件：
```bash
claude --settings '{"sandbox": {"enabled": true}}'
```
> 没有 `claude --sandbox` / `--no-sandbox` 参数。自 v2.1.300 起，把它们传给 `claude remote-control` 会报错退出。

> **开启沙箱不再跳过询问（自 v2.1.324 起，见设置参考；更新日志列在 v2.1.325）**：`sandbox.autoAllowBashIfSandboxed` 现在默认为 `false`，沙箱化的 Bash 命令走常规权限流程，由你的 allow 规则和权限模式决定。`/sandbox` 的 **Mode** 标签页把这个叫"常规权限模式"；上面的设置文件和单次会话示例都以它启动。想让沙箱命令不出权限提示就运行（自动放行模式），还要在 `sandbox` 块里设 `"autoAllowBashIfSandboxed": true`，例如 `claude --settings '{"sandbox": {"enabled": true, "autoAllowBashIfSandboxed": true}}'`。托管设置里，加到最高优先级托管来源的 `sandbox` 块里。
>

> 自动放行仍有边界：没法在沙箱里跑的命令走常规权限流程；`deny` 规则和内容级的 `ask` 规则（如 `Bash(git push *)`）仍然生效，不过裸 `Bash` ask 规则对沙箱命令会被跳过（规划模式除外）；指向关键路径的 `rm` 或 `rmdir` 走常规权限流程；Monitor 工具的命令不会自动放行；`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` 会关掉自动放行。有些沙箱命令，如 `FOO=bar npm test`、`make CC=clang` 或 `eval "ls"`，也走常规权限流程，由你的 allow 规则和权限模式决定。规划模式里自动放行不会扩大批准范围。[自动放行模式](https://code.claude.com/docs/en/sandboxing#auto-allow-mode)有完整列表。
### 配置设置
| 设置 | 说明 |
|---|---|
| `sandbox.enabled` | 开启或关闭沙箱 |
| `sandbox.failIfUnavailable` | 沙箱无法激活时直接失败。Claude Code on the web、云定时任务和 Cowork 云会话除外，照常启动（v2.1.325）：托管容器没有命令沙箱。更新日志补充了这一点；设置参考尚未列出 |
| `sandbox.autoAllowBashIfSandboxed` | 沙箱化的 Bash 命令不出权限提示直接运行（自动放行模式）。自 v2.1.324 起默认 `false`（设置参考；更新日志列在 v2.1.325），沙箱命令走你的 allow 规则和权限模式；见上文注释中设为 `true` 时仍会询问的情况 |
| `sandbox.filesystem.allowWrite` | 允许写入的路径 |
| `sandbox.filesystem.allowRead` | 允许读取的路径 |
| `sandbox.filesystem.denyRead` | 拒绝读取的路径 |
| `sandbox.network.allowedDomains` | Bash 启动的进程允许访问的域名（支持 `*.` 通配符） |
| `sandbox.network.deniedDomains` | 即使 `allowedDomains` 通配符会放行也照样拦截的域名（v2.1.113+） |
| `sandbox.network.strictAllowlist` | （v2.1.219）沙箱命令访问非白名单主机时直接拒绝、不询问 |
| `sandbox.enableWeakerNetworkIsolation` | 在 macOS 上启用较弱的网络隔离 |
| `sandbox.bwrapPath` | （v2.1.133+，Linux/WSL）`bubblewrap` 二进制路径。默认：`$PATH` 查找 |
| `sandbox.socatPath` | （v2.1.133+，Linux/WSL）`socat` 二进制路径。默认：`$PATH` 查找 |
| `sandbox.credentials` | （v2.1.187+）阻止沙箱命令读取凭证文件和秘密环境变量 |
| `sandbox.allowAppleEvents` | （v2.1.181+，macOS）允许沙箱命令发送 Apple Events |
| `sandbox.filesystem.disabled` | （v2.1.216+）完全跳过文件系统隔离，同时保持网络隔离——文件沙箱破坏工具链但必须控制网络出站时有用。只从用户设置、托管设置或 `--settings` 接受；项目设置不能设 |
| `sandbox.excludedCommands` | 用 `Bash(...)` 规则语法写的命令模式，如 `"docker compose *"`，让它们在沙箱外运行、走常规权限流程——但前提是你的条目覆盖了 Bash 调用里的每一条命令（只写 `docker compose *` 一条，`npm ci && docker compose build` 仍然被沙箱化），而且某些形态，如 `sudo`、`cd`、重定向或 heredoc，即使这样也留在沙箱里（v2.1.314 修正了该设置的描述）。自 v2.1.309 起，沙箱已启用但无法运行时，它们在写沙箱写入列表路径之前会先询问 |
| `sandbox.allowNestedUserNamespaces` | （v2.1.305+，Linux/WSL2）允许沙箱命令创建用户命名空间（Chromium/Electron 沙箱、嵌套 bubblewrap、`unshare`）。这会关掉一层安全边界；只从用户或托管设置或 `--settings` 接受。无 root 的 Podman 请改用 `excludedCommands` |

**Linux/WSL 二进制路径**（v2.1.133+）——把 Claude Code 指向非标准安装位置：
```json
{
  "sandbox": {
    "bwrapPath": "/opt/bubblewrap/bin/bwrap",
    "socatPath": "/opt/socat/bin/socat"
  }
}
```
`deniedDomains` 覆盖宽泛通配符的例子（v2.1.113+）：
```json
{
  "sandbox": {
    "network": {
      "allowedDomains": ["*.example.com"],
      "deniedDomains": ["evil.example.com"]
    }
  }
}
```
通配符放行 `example.com` 上的一切，但 `deniedDomains` 仍然拦住点名的主机。
> **注意**（v2.1.243）：沙箱 Bash 工具的权限提示**不再列出允许的网络主机**。Claude 直接尝试请求，每个新主机出现时你逐个批准——所以别指望提示里会提前给你看白名单。同一版本还停止了在被拦截命令恰好退出码为 0 时丢弃网络违规详情，所以看起来"成功"了也照样报告被拦了什么。
### 凭证掩码（v2.1.221、v2.1.224）
> **来自更新日志**：这些 `sandbox.credentials` 选项来自 v2.1.221 和 v2.1.224 的更新日志条目；设置参考尚未详述。

> v2.1.221 之前，`sandbox.credentials` 只能 `deny` 一个凭证文件——沙箱命令需要那个凭证时只能失败。`mode: "mask"` 让命令继续工作又不暴露秘密：沙箱进程读到的是文件的**哨兵副本**，沙箱代理在数据发往网络时替换成真值。
```json
{
  "sandbox": {
    "network": {
      "tlsTerminate": true
    },
    "credentials": {
      "files": [
        { "path": "~/.aws/credentials", "mode": "mask" }
      ]
    }
  }
}
```
| 能力 | 起始版本 | 作用 |
|---|---|---|
| 凭证**文件**的 `mode: "mask"` | v2.1.221 | 沙箱命令读哨兵；代理在出站时替换真值。**仅限 Linux 和 WSL**——macOS 上文件掩码退回 `deny` |
| `extract` / `onExtractNoMatch` | v2.1.224 | 掩码结构化环境值中的一个字段而非整个变量，并决定模式不匹配时怎么办 |
| `decode: "jwt"` 加 `maskClaims` | v2.1.224 | 解码 JWT，只掩码指定的 claims，其余保持可读 |
| `awsPairs` / `sigv4` | v2.1.224 | 替换真实访问密钥后，在代理处重新签 AWS SigV4 请求 |
**两个容易漏掉的约束：**
- 所有掩码都需要 `network.tlsTerminate`——代理必须能看到请求内部才能替换值。
- 这些选项**只**从用户设置、托管设置或 `--settings` 接受。项目设置不能开启掩码或修改掩码内容。
### 配置示例
```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "filesystem": {
      "allowWrite": ["/Users/me/project"],
      "allowRead": ["/Users/me/project", "/usr/local/lib"],
      "denyRead": ["/Users/me/.ssh", "/Users/me/.aws"]
    }
  }
}
```
### 工作原理
- Bash 命令在受限文件系统访问的沙箱环境里运行
- 可以隔离网络访问，防止意外的外部连接
- 与权限规则配合，形成纵深防御
- 沙箱对 `.claude` 设置、技能、智能体、命令和 hooks 的写入也会被拒绝，附加目录里也一样，与启动目录相同（v2.1.325；更新日志补充了这一点，沙箱文档的受保护路径列表尚未点名附加目录）
- macOS 上，Seatbelt 拦截所有网络连接，只留到沙箱代理的那一个；`sandbox.enableWeakerNetworkIsolation` 会**削弱**这种隔离，只适用于 MITM `httpProxyPort` 代理背后的 Go CLI 之类的工具
### 使用场景
- 安全运行不可信或生成的代码
- 防止意外修改项目外的文件
- 自动化任务时限制网络访问
---
## 托管配置（企业版）
托管配置让企业管理员用平台原生的管理工具，在组织内统一部署 Claude Code 配置。
### 部署方式
| 平台 | 方式 | 起始版本 |
|---|---|---|
| macOS | 托管 plist 文件（MDM） | v2.1.51+ |
| Windows | Windows 注册表 | v2.1.51+ |
| 跨平台 | 托管配置文件 | v2.1.51+ |
| 跨平台 | 托管投递目录（`managed-settings.d/`） | v2.1.83+ |
### 托管投递目录
自 v2.1.83 起，管理员可以把多个托管设置文件部署到 `managed-settings.d/` 目录。文件按字母顺序合并，方便各团队模块化配置。目录在系统目录里 `managed-settings.json` 旁边（macOS 的 `/Library/Application Support/ClaudeCode/`、Linux 的 `/etc/claude-code/`、Windows 的 `C:\Program Files\ClaudeCode\`）：
```
/etc/claude-code/managed-settings.d/
00-org-defaults.json
10-team-policies.json
20-project-overrides.json
```
### 可用的托管设置
| 设置 | 说明 |
|---|---|
| `permissions.disableBypassPermissionsMode` | 设为 `"disable"` 可阻止用户开启 bypass permissions |
| `availableModels` | 限制用户可选的模型 |
| `enforceAvailableModels` | （v2.1.175）设为 `true` 时，`availableModels` 白名单**还**约束**默认**模型——配置的默认模型不在列表里时，Claude Code 退回第一个允许的模型。用户和项目设置无法再扩大托管的 `availableModels` 列表 |
| `allowedChannelPlugins` | 控制允许哪些 channel 插件 |
| `autoMode.environment` | 为自动模式配置可信基础设施 |
| `workflowSizeGuideline` | （v2.1.219）设置动态工作流规模指引（建议值）。从任何设置文件都能读，不只托管设置；有设置在生效时，`/config` 里的"动态工作流规模"行会被隐藏 |
| `wslInheritsWindowsSettings` | 仅 Windows/WSL（v2.1.118+）：设为 `true` 时，WSL 里运行的 Claude Code 继承 Windows 主机的托管设置，通过注册表/MDM 部署的企业策略在 Windows 和 WSL 两个 shell 里统一生效 |
| `parentSettingsBehavior` | （v2.1.133+，管理员层）控制 SDK 的 `managedSettings` 如何与父进程设置合并。`"first-wins"` 保持现有优先级（先设置的赢）；`"merge"` 深度合并 |
| 自定义策略 | 组织专属的权限和工具策略 |
### 示例：macOS Plist
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>permissions</key>
    <dict>
      <key>disableBypassPermissionsMode</key>
      <string>disable</string>
    </dict>
    <key>availableModels</key>
    <array>
      <string>claude-sonnet-4-6</string>
      <string>claude-haiku-4-5</string>
    </array>
  </dict>
</plist>
```
---
## 配置与设置
### 配置文件位置
1. **用户设置**：`~/.claude/settings.json`
2. **项目设置**：`.claude/settings.json`（提交到仓库）
3. **本地项目设置**：`.claude/settings.local.json`（不提交）
4. **托管设置**：系统目录里的 `managed-settings.json`（见[托管配置](#托管配置企业版)）
### 完整配置示例
**核心高级功能配置**（`.claude/settings.json`）：
```json
{
  "permissions": {
    "defaultMode": "manual"
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit",
        "hooks": [{ "type": "command", "command": "~/.claude/hooks/eslint-fix.sh" }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [{ "type": "command", "command": "~/.claude/hooks/security-scan.sh" }]
      }
    ]
  }
}
```
Hook 脚本通过 stdin 接收工具输入的 JSON（比如 `tool_input.file_path`）；没有 `${file_path}` 这种替换。MCP 服务器不是设置键——在项目根目录的 `.mcp.json` 里定义：
```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"
      }
    }
  }
}
```
**扩展配置示例：**
```json
{
  "permissions": {
    "defaultMode": "manual",
    "allow": ["Bash(git log:*)", "Read"],
    "deny": ["Bash(rm -rf:*)"]
  },
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit",
      "hooks": [{ "type": "command", "command": "~/.claude/hooks/eslint-fix.sh" }]
    }],
    "PostToolUse": [{
      "matcher": "Write",
      "hooks": [{ "type": "command", "command": "~/.claude/hooks/security-scan.sh" }]
    }],
    "Stop": [{
      "hooks": [{ "type": "command", "command": "~/.claude/hooks/notify.sh" }]
    }]
  }
}
```
上面这套的 GitHub MCP 服务器放在 `.mcp.json` 里，如上所示。
### 更多用户级设置
这些键放在 `~/.claude/settings.json`（或项目 `.claude/settings.json`）里，控制个人的交互行为：
| 设置 | 说明 |
|---|---|
| `askUserQuestionTimeout` | `AskUserQuestion` 对话框闲置一段时间后自动继续。**v2.1.200** 起对话框默认不再自动继续——想重新启用定时自动继续请设置此项 |
| `enableArtifact` | 用户级开关 Artifact 工具（v2.1.196） |
| `crossSessionInbound` | （v2.1.224）处理收到的[跨会话消息](#跨会话消息)的方式——`"accept"`、`"hold"` 或 `"refuse"`。项目与本地设置只有在**更严格**时生效，遵循 `accept < hold < refuse` 阶梯。自 v2.1.232 起在 `/config` 里显示为"来自你其他会话的消息" |
| `dialogExpiry` | （v2.1.224）未回应的对话框保持打开的时长。默认 `"5m"`；接受 `"60s"`、`"5m"`、`"10m"` 或 `"never"`。被 `CLAUDE_CODE_USER_DIALOG_TIMEOUT_MS` 覆盖。自 v2.1.232 起在 `/config` 里显示为"Dialog expiry" |
| `modelPicker` | （v2.1.243）自选 `/model` 选择器列出哪些模型、按什么顺序、显示什么标签。是少数几个**替换而非合并**的设置之一——作用域最近的值完全获胜 |
| `promptCacheTtl` | （v2.1.243）选主对话的提示词缓存时长 |
| `subagentPromptCacheTtl` | （v2.1.243）子智能体及主对话之外请求的同一选项 |
| `modelPricing` | （v2.1.243）**托管设置**。提供组织签约的费率，让 `/cost`、状态栏和遥测按签约价而非牌价报告 |
| `keybindingFlavor` | **自 v2.1.261 起弃用，无任何效果。**提示词的词级编辑键永远遵循 readline 约定（与 Bash 一致）：`Ctrl+W` 向前删到空白、`Alt+F` 和 `Alt+D` 停在词尾、标点分词。Claude Code 仍接受该键，设了它的设置文件依然有效。（v2.1.238–v2.1.260 曾在 `"classic"` 和 `"readline"` 之间选择） |
| `spellcheck` | （v2.1.235）用 `PATH` 上的 `aspell`、`hunspell` 或 `ispell`（按此顺序尝试）在输入框里给拼错的词加下划线。对象值——`{"enabled": true, "language": "en_GB"}`——默认关闭。**只从用户设置、`--settings` 参数和托管设置读取**：项目 `.claude/settings.json` 或 `.claude/settings.local.json` 里的 `spellcheck` 块被忽略 |
| `bashOutputMaxChars` | （v2.1.261）Claude 行内收到**成功** Bash 或 PowerShell 命令输出的字符数上限，最高 128K。超过限制时 Claude Code 把输出存到文件，Claude 收到简短预览和路径。设置它会让 Claude Code 忽略 `BASH_MAX_OUTPUT_LENGTH` |
| `taskOutputMaxChars` | （v2.1.261）**自 v2.1.278 起被取代，无任何效果。**它曾限制 Claude 用 `TaskOutput` 工具读取时行内收到的**后台任务**输出字符数。v2.1.278 移除了 `TaskOutput` 工具——Claude 现在用 `Read` 读后台任务的输出文件——所以这个键和 `TASK_MAX_OUTPUT_LENGTH` 都失效了。Claude Code 仍接受该键，设了它的设置文件依然有效 |
| `maxEffortLevel` | （v2.1.267）限制 Claude Code 可用的最高努力档位，包括 Bedrock、Vertex、Foundry 在内的所有提供商。设在顶层或 `modelSettings` 下按模型设置。用户仍可选更低的档位 |
| `bashEditDiffEnabled` | （v2.1.269）Bash 工具结果附带命令所改文件的 diff |
| `syncClaudeAiSkills` / `syncClaudeAiPlugins` | （v2.1.275）任一设为 `false` 可选择不同步你在 claude.ai 账号上启用的技能或插件到终端会话 |
### 备用模型（`fallbackModel`）
`fallbackModel` 设置让你配置**最多三个**备用模型，主模型过载或不可用时按顺序尝试：
```json
{
  "fallbackModel": ["claude-opus-4-8", "claude-sonnet-4-6", "claude-haiku-4-5"]
}
```
自 **v2.1.166** 起，`--fallback-model` 参数也作用于交互会话（不只无头模式）。降级时，Claude Code 对意外的不可重试错误重试一次；鉴权、限流、请求过大和传输错误仍然立即失败。
### 环境变量
用环境变量覆盖配置：
```bash
# 模型选择
export ANTHROPIC_MODEL=claude-opus-4-8
export ANTHROPIC_DEFAULT_MODEL=claude-opus-4-8
# （v2.1.236）新会话的起始模型。与 ANTHROPIC_MODEL 不同，/model 的选择仍可覆盖它——且该选择跨重启持久
export ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-8
export ANTHROPIC_DEFAULT_SONNET_MODEL=claude-sonnet-4-6
export ANTHROPIC_DEFAULT_HAIKU_MODEL=claude-haiku-4-5
# API 配置
export ANTHROPIC_API_KEY=sk-ant-...
# 思考配置
export MAX_THINKING_TOKENS=16000
export CLAUDE_CODE_EFFORT_LEVEL=high
# low, medium, high, xhigh（Fable 系列、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8/4.7）、或 max —— Opus 5 和 Opus 4.8 默认 high（支持于 Fable 系列、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8、Opus 4.7、Opus 4.6、Sonnet 4.6）
# 功能开关
export CLAUDE_CODE_DISABLE_AUTO_MEMORY=1      # 关闭自动记忆（不创建也不加载自动记忆文件）
export CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=true
export CLAUDE_CODE_DISABLE_CRON=1
export CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS=true
export CLAUDE_CODE_DISABLE_TERMINAL_TITLE=true
export CLAUDE_CODE_DISABLE_1M_CONTEXT=true
export CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK=true
export CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION=false
export CLAUDE_CODE_ENABLE_TASKS=0             # 任务工具是默认；0 回退到旧的 TodoWrite 工具
export CLAUDE_CODE_SIMPLE=true                # 由 --bare 参数设置
# MCP 配置
export MAX_MCP_OUTPUT_TOKENS=50000
export ENABLE_TOOL_SEARCH=true
# 提示词缓存
export ENABLE_PROMPT_CACHING_1H=1             # 所有请求申请 1 小时缓存 TTL（订阅的主对话默认 1h，API 密钥 / 云提供商默认 5 分钟）
# 任务管理
export CLAUDE_CODE_TASK_LIST_ID=my-project-tasks
# 智能体团队（实验性）
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
# 子智能体与插件配置
export CLAUDE_CODE_SUBAGENT_MODEL=sonnet
export CLAUDE_CODE_PLUGIN_SEED_DIR=./my-plugins
export CLAUDE_CODE_NEW_INIT=1
# 子进程与流式输出
export CLAUDE_CODE_SUBPROCESS_ENV_SCRUB="SECRET_KEY,DB_PASSWORD"
export CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=80
export CLAUDE_STREAM_IDLE_TIMEOUT_MS=30000
export ANTHROPIC_CUSTOM_MODEL_OPTION=my-custom-model
export SLASH_COMMAND_TOOL_CHAR_BUDGET=50000
# 输出与包管理器（v2.1.129+）
export CLAUDE_CODE_FORCE_SYNC_OUTPUT=1        # 自检失灵的终端（Emacs eat 等）强制同步输出
export CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1   # 开启 Homebrew/WinGet 安装的后台升级
export CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1   # 设了 ANTHROPIC_BASE_URL 时加入 /v1/models 网关发现
# Windows PowerShell 工具（v2.1.143+）——Windows 上 Bedrock/Vertex/Foundry 默认开启
export CLAUDE_CODE_USE_POWERSHELL_TOOL=0            # 彻底关闭 PowerShell 工具
export CLAUDE_CODE_POWERSHELL_RESPECT_EXECUTION_POLICY=1   # 尊重系统 ExecutionPolicy 而非 -ExecutionPolicy Bypass
# 工作负载身份联合（v2.1.141+）
export ANTHROPIC_WORKSPACE_ID=ws_abc123       # 规则覆盖多个工作区时，把联合令牌限定到指定工作区
# Stop hook 安全上限（v2.1.143+）
export CLAUDE_CODE_STOP_HOOK_BLOCK_CAP=8      # 连续 Stop-hook 拦截达到此数后，会话以警告结束。设 0 关闭上限
# 会话级生成上限（v2.1.212）
export CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION=200   # 每会话 WebSearch 调用上限，防止失控的搜索循环。默认 200
export CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR=100    # （v2.1.290）该预算的每小时补充量。交互默认 100，-p 默认 0（不补充）
# 无障碍（v2.1.208）
export CLAUDE_AX_SCREEN_READER=1      # 开启纯文本屏幕阅读器渲染模式。与 --ax-screen-reader 或用户/托管设置里的 "axScreenReader": true 效果相同（自 v2.1.305 起项目/本地设置中无效）
# 较新的变量（v2.1.221–v2.1.234）——来自更新日志；CLI 参考没有环境变量章节
export CLAUDE_CODE_ENABLE_TODO_TOOLS=1        # （v2.1.233）恢复 todo/任务追踪工具（TaskCreate/Get/Update/List、TodoWrite），默认只在 Claude 3.x、Opus 4–4.7、Sonnet 4–4.6、Haiku 4.5（v2.1.268）上可用
export CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS=900000   # （v2.1.233）WebFetch URL 缓存 TTL。默认 15 分钟
export CLAUDE_CODE_TOOL_MEMORY_LIMIT=2G       # （v2.1.233，Linux）给 Bash 命令加可选的内存 cgroup
export ANTHROPIC_BEDROCK_REGION_PREFIX=us     # （v2.1.224）优先使用特定的 Bedrock 跨区推理 profile
export CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT=1   # （v2.1.223）在无法识别的模型 ID 上恢复 v2.1.223 之前的自动压缩行为
export CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS=0   # （v2.1.229）关闭动态工作流扇出的前缀错峰
export CLAUDE_CODE_USER_DIALOG_TIMEOUT_MS=300000  # （v2.1.224）覆盖 dialogExpiry 设置
export CLAUDE_CODE_PROJECT_DIR_NAME=my-app    # （v2.1.234）每项目对话目录的短名，给给每个会话独立配置目录的主机用
export CLAUDE_CODE_GOAL_CHECKIN_MINUTES=30    # （v2.1.234）激活 /goal 时，后台任务停滞多少分钟后 Claude 检查一次。设 0 关闭检查
# 较新的变量（v2.1.268–v2.1.278）——来自更新日志
export CLAUDE_CODE_MCP_STARTUP_WAIT_MS=5000   # （v2.1.274）首个非交互轮次等仍在连接的 MCP 服务器多久。0 = 不等（--allowedTools 或 mcp_tool hook 点名的服务器除外，仍最多 2 秒，v2.1.284+）
export CLAUDE_CODE_WEBFETCH_DEADLINE_MS=300000    # （v2.1.268）覆盖 WebFetch 新的 300 秒截止时间。0 关闭截止
export CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS=32  # （v2.1.269）提高 Workflow 工具的单次并发智能体上限。接受 1-256
export CLAUDE_CODE_AUTO_MODE_SERVER=0         # （v2.1.278；自 v2.1.281 起直连 Anthropic API）退出服务端自动模式分类器审查
# 较新的变量（v2.1.299–v2.1.300）
export CLAUDE_CODE_DISABLE_FILE_MENTIONS=1    # （v2.1.299）不展开 @ 文件/目录提及；Claude 拿到路径，用自己的文件工具去读。项目/本地设置中无效
export CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS=200000   # （v2.1.299，需 v2.1.290+）空闲压缩生效的上下文大小。默认 200000，最小 100000。"idleCompaction": false 关闭它
export CLAUDE_CODE_GZIP_REQUEST_BODIES=0      # （v2.1.300）关闭发往 api.anthropic.com 的大请求体 gzip（TLS 检查代理处理不好时用）
export CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS=0   # （v2.1.300）用文件工具编辑 artifact 文件后再单独发布，而不是发布中编辑
# 较新的变量（v2.1.301–v2.1.302）
export CLAUDE_CODE_AUTO_MODE_MODEL=claude-sonnet-4-6   # 客户端自动模式分类器模型（v2.1.302）；对 Opus 5、Sonnet 5.5、Opus 5.5 或被策略排除的模型无效；自 v2.1.323 起在第三方提供商上的 Claude Desktop 会话的托管设置里生效（待 Claude Desktop 带上该版本后生效）
export CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS=3600000   # 不再等待过远的用量限制重置（v2.1.301）
# 较新的变量（v2.1.304–v2.1.310）——在启动 shell 里设置
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=200k   # （v2.1.304）自动压缩窗口，100000-1000000 token；k/M 后缀需 v2.1.304+，纯数字按 token 解析
export CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT=1   # （v2.1.304）关闭 /Volumes/USB 或 /mnt/c 等挂载盘的递归 rm 提示；设置文件 env 块无效
export CLAUDE_CODE_WARN_DISK_FREE_GIB=10      # （v2.1.304）工作目录所在文件系统剩余空间低于 N GiB 时提醒 Claude
export CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND=1   # （v2.1.304）交互会话里让 Claude 等 MCP 任务结果
export CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS=600000   # （v2.1.305）启用 CLAUDE_CODE_RETRY_WATCHDOG 时，按此频率复查用量限制（60000-10800000 ms），限额解除可提前恢复
export CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1   # （v2.1.309）让 `claude ultrareview` 在无法询问的不受信文件夹（CI）里运行；仅限你信任的检出
```
> **v2.1.223 —— `CLAUDE_CODE_DISABLE_1M_CONTEXT` 扩大范围**：该变量现在把**所有**带原生 1M token 窗口的 Claude 模型经自动压缩降到 200K，不再只是固定模型 ID 列表。

> **v2.1.108**：`ENABLE_PROMPT_CACHING_1H=1` —— 主对话及其他请求申请 1 小时提示词缓存 TTL。不设的话，Claude 订阅套餐内的主对话缓存 1 小时（在套餐用量内），API 密钥、用量积分或云提供商 5 分钟；`FORCE_PROMPT_CACHING_5M=1` 强制 5 分钟。（v2.1.129 修复了一个回归：1 小时 TTL 曾被静默降级为 5 分钟。）

> **v2.1.129**：`CLAUDE_CODE_FORCE_SYNC_OUTPUT=1` 对能力自检失败的终端（如 Emacs `eat`）强制同步输出。`CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE=1` 开启 Homebrew/WinGet 安装的后台升级（否则这些安装从不自动更新）。
### 配置管理命令
```
用户：/config
【打开交互式配置菜单】
```
`/config` 提供交互菜单，可切换的设置包括：
- 扩展思考开/关
- 详细输出
- 权限模式
- 模型选择
- 动态工作流规模（v2.1.219）——设置文件里设了 `workflowSizeGuideline` 时隐藏，见[动态工作流](#动态工作流dynamic-workflows)
- 空闲压缩（v2.1.302）
交互菜单里，按 Enter 或空格修改选中的设置，按 Esc 保存并关闭（v2.1.183+）。也可以不打开菜单，直接在提示词里设：
```bash
/config thinking=false    # 行内设置单个配置（v2.1.181+）
/config --help            # 列出可用的简写键（v2.1.183+）
```
`key=value` 简写在交互会话、`-p` 和远程控制里都可用。
### 每项目配置
在项目里创建 `.claude/settings.json`：
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "npm test && npm run lint"
      }]
    }]
  },
  "permissions": {
    "defaultMode": "manual"
  }
}
```
项目的 MCP 服务器放在项目根目录的 `.mcp.json`：
```json
{
  "mcpServers": {
    "project-db": {
      "command": "mcp-postgres",
      "env": {
        "DATABASE_URL": "${PROJECT_DB_URL}"
      }
    }
  }
}
```
`PROJECT_DB_URL` 请用只读数据库用户；只读配置方法见 [MCP → 数据库示例](../05-mcp/README.md)。

---
## 信任与权限作用域
> **来自更新日志（v2.1.222、v2.1.232）**：这些收紧来自更新日志；设置参考尚未详细说明。
近期版本的一个反复出现的主题：与安全相关的设置，不能再被你 clone 下来的仓库悄悄放宽。以下六点要记住。
**嵌套仓库需要单独信任确认（v2.1.232）。**受信任父目录里的 git 仓库不再自动继承信任。如果你信任 `~/work/monorepo`，而里面有个 vendored 子模块，Claude Code 第一次在子模块里干活时，会单独要你信任它。
**`sandbox.ripgrep` 只在用户作用域生效（v2.1.232）。**指定沙箱使用的 ripgrep 二进制的这个设置，只从用户设置、托管设置或 `--settings` 接受。项目设置不能再让沙箱指向别的二进制。
**远程控制自动启动只在用户作用域（v2.1.222）。**仓库本地设置不能再开启远程控制自动启动；只能通过 `/config` 在用户级打开。
**`--add-dir` 的市场需要那个目录的信任（v2.1.319）。**用 `--add-dir` 加的目录，只有在该目录自己的信任对话框被接受后才会注册插件市场。
**自动模式的服务端检查保持关闭（v2.1.319）。**一旦你在项目之外关闭了自动模式的服务端检查，项目的设置文件或插件就不能再把它打开。
**受管网络下 `CLAUDE_CODE_PROXY_RESOLVES_HOSTS` 只认环境变量（v2.1.319）。**主机托管网络时，设置文件不能再设 `CLAUDE_CODE_PROXY_RESOLVES_HOSTS`——要设在进程环境里。
要内化的规律：如果一个设置会让仓库里的文件扩大 Claude Code 在你机器上被允许做的事，就默认它现在是用户作用域的。
---
## 智能体团队
智能体团队是一个实验性功能，让多个 Claude Code 实例协作完成任务。默认关闭。
### 开启智能体团队
用环境变量或设置开启：
```bash
# 环境变量
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```
或加到设置 JSON 里：
```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```
### 智能体团队怎么工作
- **团队负责人**统筹整体任务，把子任务分给队友
- **队友**独立工作，各自有自己的上下文窗口
- **共享任务列表**让成员之间自我协调
- 用子智能体定义（`.claude/agents/` 或 `--agents` 参数）定义队友的角色和专长
### 显示模式
智能体团队支持两种显示模式，用 `--teammate-mode` 配置：
| 模式 | 说明 |
|---|---|
| `in-process`（默认） | 队友跑在同一个终端进程里 |
| `tmux` | 每个队友一个专属分屏（需要 tmux 或 iTerm2） |
| `auto` | 自动选最好的显示模式 |
```bash
# 用 tmux 分屏显示队友
claude --teammate-mode tmux
# 明确用进程内模式
claude --teammate-mode in-process
```
### 使用场景
- 大型重构，不同队友负责不同模块
- 并行代码审查和实现
- 跨代码库多个文件的协同修改
> **注意**：智能体团队是实验性功能，未来版本可能会变。完整参考见 [code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams)。
---
## 最佳实践
### 规划模式
- ✅ 复杂多步任务要用
- ✅ 批准前先审计划
- ✅ 需要时修改计划
- ❌ 简单任务别用
### 扩展思考
- ✅ 架构决策要用
- ✅ 复杂问题求解要用
- ✅ 回看思考过程
- ❌ 简单查询别用
### 后台任务
- ✅ 耗时操作要用
- ✅ 盯着任务进度
- ✅ 优雅处理任务失败
- ❌ 别同时开太多任务
### 权限
- ✅ 代码审查用 `plan`（只读）
- ✅ 交互开发用 `default`
- ✅ 自动化工作流用 `acceptEdits`
- ✅ 有安全护栏的自主工作用 `auto`
- ❌ 万不得已别用 `bypassPermissions`
### 会话
- ✅ 不同任务用不同会话
- ✅ 保存重要的会话状态
- ✅ 清理旧会话
- ❌ 别把不相关的工作混在一个会话里
---
## 更多资源
了解更多 Claude Code 相关功能：
- [官方交互模式文档](https://code.claude.com/docs/en/interactive-mode)
- [官方无头模式文档](https://code.claude.com/docs/en/headless)
- [CLI 参考](https://code.claude.com/docs/en/cli-reference)
- [检查点指南](../08-checkpoints/) — 会话管理与回退
- [斜杠命令](../01-slash-commands/) — 命令参考
- [记忆指南](../02-memory/) — 持久上下文
- [技能指南](../03-skills/) — 自主能力
- [子智能体指南](../04-subagents/) — 委派任务执行
- [MCP 指南](../05-mcp/) — 访问外部数据
- [Hooks 指南](../06-hooks/) — 事件驱动自动化
- [插件指南](../07-plugins/) — 打包扩展
- [官方定时任务文档](https://code.claude.com/docs/en/scheduled-tasks)
- [官方 Chrome 集成文档](https://code.claude.com/docs/en/chrome)
- [官方远程控制文档](https://code.claude.com/docs/en/remote-control)
- [官方按键绑定文档](https://code.claude.com/docs/en/keybindings)
- [官方桌面应用文档](https://code.claude.com/docs/en/desktop)
- [官方智能体团队文档](https://code.claude.com/docs/en/agent-teams)
---
**最后更新**：2026 年 11 月 14 日
**Claude Code 版本**：2.1.325
**来源**（略，同原文档来源列表）：
- https://code.claude.com/docs/en/permission-modes#turn-off-the-critical-path-removal-prompt-in-bypasspermissions-mode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.314
- https://code.claude.com/docs/en/desktop#run-a-session-in-its-own-worktree
- https://code.claude.com/docs/en/settings-reference#worktree-sparsepaths
- https://code.claude.com/docs/en/model-config#use-ultrathink-for-one-off-deep-reasoning
- https://code.claude.com/docs/en/feature-availability#ultra-plan
- https://code.claude.com/docs/en/changelog#2-1-312
- https://code.claude.com/docs/en/auto-mode-config#override-the-block-and-allow-rules
- https://code.claude.com/docs/en/changelog#2-1-314
- https://code.claude.com/docs/en/changelog#2-1-316
- https://code.claude.com/docs/en/claude-code-on-the-web#continue-a-cloud-session-in-your-terminal
- https://code.claude.com/docs/en/output-styles
- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- https://code.claude.com/docs/en/permissions
- https://code.claude.com/docs/en/workflows#set-a-size-guideline
- https://code.claude.com/docs/en/tools-reference#task-tool-availability
- https://code.claude.com/docs/en/auto-mode-classifier-billing
- https://code.claude.com/docs/en/env-vars
- https://code.claude.com/docs/en/settings
- https://code.claude.com/docs/en/sandboxing
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/cli-reference
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/permission-modes
- https://code.claude.com/docs/en/settings.md
- https://code.claude.com/docs/en/settings-reference
- https://code.claude.com/docs/en/whats-new/2026-w34
- https://code.claude.com/docs/en/model-config#adjust-effort-level
- https://code.claude.com/docs/en/interactive-mode
- https://code.claude.com/docs/en/keybindings#modifiers
- https://code.claude.com/docs/en/model-config#extended-thinking
- https://github.com/anthropics/claude-code/releases/tag/v2.1.281
- https://github.com/anthropics/claude-code/releases/tag/v2.1.283
- https://code.claude.com/docs/en/permission-modes#critical-paths
- https://code.claude.com/docs/en/settings-reference#ultracode
- https://code.claude.com/docs/en/permission-modes#which-mode-a-session-starts-in
- https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.284
- https://github.com/anthropics/claude-code/releases/tag/v2.1.285
- https://code.claude.com/docs/en/tools-reference
- https://code.claude.com/docs/en/chrome
- https://github.com/anthropics/claude-code/releases/tag/v2.1.288
- https://github.com/anthropics/claude-code/releases/tag/v2.1.290
- https://github.com/anthropics/claude-code/releases/tag/v2.1.293
- https://code.claude.com/docs/en/remote-control
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/changelog#2-1-300
- https://code.claude.com/docs/en/settings-reference#sandbox-enabled
- https://code.claude.com/docs/en/prompt-caching
- https://code.claude.com/docs/en/agent-teams
- https://code.claude.com/docs/en/monitoring-usage
- https://code.claude.com/docs/en/hooks
- https://code.claude.com/docs/en/managed-settings
- https://code.claude.com/docs/en/channels
- https://code.claude.com/docs/en/desktop
- https://code.claude.com/docs/en/fullscreen
- https://code.claude.com/docs/en/changelog#2-1-301
- https://code.claude.com/docs/en/changelog#2-1-302
- https://code.claude.com/docs/en/permission-modes#which-mode-a-non-interactive-run-starts-in
- https://code.claude.com/docs/en/permission-modes#choose-the-classifier-model
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/permission-modes#critical-path-removals-in-each-permission-mode
- https://code.claude.com/docs/en/permission-modes#the-mounted-drive-prompt
- https://code.claude.com/docs/en/permission-modes#time-limits-and-denials-in-auto-and-bypasspermissions-modes
- https://code.claude.com/docs/en/changelog#2-1-307
- https://code.claude.com/docs/en/settings-reference#axscreenreader
- https://code.claude.com/docs/en/routines#where-the-name-routines-still-appears
- https://code.claude.com/docs/en/scheduled-tasks
- https://code.claude.com/docs/en/desktop#monitor-pull-request-status
- https://code.claude.com/docs/en/changelog#2-1-281
- https://code.claude.com/docs/en/mcp#example-query-your-postgresql-database
- https://code.claude.com/docs/en/routines#permission-prompts-during-a-run
- https://code.claude.com/docs/en/changelog#2-1-310
- https://code.claude.com/docs/en/tools-reference#monitor-tool
- https://code.claude.com/docs/en/monitoring-usage#safety-event
- https://code.claude.com/docs/en/monitoring-usage#standard-attributes
- https://code.claude.com/docs/en/monitoring-usage#tool-decision-event
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/sessions#the-resume-this-conversation-dialog
- https://code.claude.com/docs/en/worktrees#clean-up-worktrees
- https://code.claude.com/docs/en/sandboxing#run-commands-outside-the-sandbox-with-excludedcommands
- https://code.claude.com/docs/en/settings-reference#sandbox-allownestedusernamespaces
- https://code.claude.com/docs/en/env-vars#variables
- https://code.claude.com/docs/en/model-config#values-and-warnings-for-claude_code_auto_compact_window
- https://code.claude.com/docs/en/auto-mode-config#generate-environment-entries-with-auto-mode-setup
- https://code.claude.com/docs/en/remote-control#requirements
- https://code.claude.com/docs/en/cli-reference#cli-flags
- https://code.claude.com/docs/en/scheduled-tasks#seven-day-expiry
- https://code.claude.com/docs/en/scheduled-tasks#jitter
- https://code.claude.com/docs/en/scheduled-tasks#limitations
- https://code.claude.com/docs/en/model-config#subagents-switch-or-fail-without-asking
- https://code.claude.com/docs/en/changelog#2-1-318
- https://code.claude.com/docs/en/tools-reference#time-limit-for-background-commands
- https://code.claude.com/docs/en/changelog#2-1-321
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/errors#not-carried-over-to-the-sessions-remote-control-starts
- https://code.claude.com/docs/en/changelog#2-1-317
- https://code.claude.com/docs/en/permissions#what-runs-before-you-trust-a-folder
- https://code.claude.com/docs/en/headless
- https://code.claude.com/docs/en/tools-reference#bash-rules-that-deny-or-prompt-for-websocket-watches
- https://code.claude.com/docs/en/tools-reference#addresses-and-hosts-denied-to-websocket-watches
- https://code.claude.com/docs/en/changelog#2-1-323
- https://code.claude.com/docs/en/settings-reference#sandbox-autoallowbashifsandboxed
- https://code.claude.com/docs/en/sandboxing#auto-allow-mode
- https://code.claude.com/docs/en/changelog#2-1-325
- https://code.claude.com/docs/en/interactive-mode#prompt-suggestions
- https://code.claude.com/docs/en/vs-code#use-or-turn-off-suggested-prompts
- https://code.claude.com/docs/en/settings-reference#promptsuggestionenabled
- https://code.claude.com/docs/en/remote-control#what-connected-devices-see

**兼容模型**：Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Opus 4.8、Claude Haiku 5.5、Claude Haiku 4.5