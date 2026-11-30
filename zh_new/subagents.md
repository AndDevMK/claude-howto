# 子代理（Subagents）—— 完整参考指南
子代理是 Claude Code 可以把任务“外包”给它们的专用 AI 助手。每个子代理都有自己的专属用途、自己独立的上下文窗口（相当于它自己的“小脑袋”，不占用主对话的记性），还可以配置它能用哪些工具、给它写一份专属的系统提示词。
## 目录
1. [概览](#概览)
2. [核心优势](#核心优势)
3. [文件存放位置](#文件存放位置)
4. [配置方法](#配置方法)
5. [内置子代理](#内置子代理)
6. [管理子代理](#管理子代理)
7. [使用子代理](#使用子代理)
8. [可恢复的代理](#可恢复的代理)
9. [链式调用子代理](#链式调用子代理)
10. [子代理的持久记忆](#子代理的持久记忆)
11. [后台子代理](#后台子代理)
12. [Worktree 隔离](#worktree-隔离)
13. [ fork 子代理（分身模式）](#fork-子代理分身模式)
14. [限制可生成的子代理](#限制可生成的子代理)
15. [`claude agents` CLI 命令](#claude-agents-cli-命令)
16. [代理团队（实验性功能）](#代理团队实验性功能)
17. [插件子代理的安全性](#插件子代理的安全性)
18. [架构](#架构)
19. [上下文管理](#上下文管理)
20. [什么时候该用子代理](#什么时候该用子代理)
21. [最佳实践](#最佳实践)
22. [本文件夹中的示例子代理](#本文件夹中的示例子代理)
23. [安装说明](#安装说明)
24. [文件结构](#文件结构)
25. [相关概念](#相关概念)
26. [可观测性](#可观测性)
27. [更多资源](#更多资源)
---
## 概览
子代理让 Claude Code 能“分工干活”，具体做到这些事：
- 创建**相互隔离的 AI 助手**，各自有独立的上下文窗口
- 通过**定制的系统提示词**让它们变成某个领域的专家
- 用**工具访问控制**限制它们能做什么
- 避免**上下文污染**——复杂任务不会把主对话的“记性”撑爆
- 支持**并行执行**多个专门任务
每个子代理都是“白纸一张”独立开工，只拿到完成自己任务所需的上下文，干完活把结果交回主代理做汇总。

**快速上手**：直接让 Claude 帮你建一个子代理（比如说“帮我创建一个做安全审查的子代理”），或者直接往 `.claude/agents/<名字>.md` 里写一个文件——详见下面 [管理子代理](#管理子代理) 部分。
> **注意**：从 v2.1.198 开始，`/agents` 命令不再打开交互式创建向导了。创建和管理子代理请直接让 Claude 帮你写，或者自己编辑 `.claude/agents/` 目录下的文件。
---
## 核心优势
| 优势 | 说明 |
|---------|-------------|
| **保护上下文** | 在独立上下文中运行，不会污染主对话 |
| **专业分工** | 针对特定领域精调，成功率更高 |
| **可复用** | 可以跨项目使用，还能分享给团队 |
| **权限灵活** | 不同类型的子代理可以有不同的工具权限 |
| **可扩展** | 多个代理可以同时处理不同方面的工作 |
---
## 文件存放位置
子代理文件可以放在好几个地方，优先级不一样：
| 优先级 | 类型 | 位置 | 生效范围 |
|----------|------|----------|-------|
| 1（最高） | **托管配置** | 托管设置 | 全组织 |
| 2 | **命令行定义** | 通过 `--agents` 参数（JSON） | 仅当前会话 |
| 3 | **项目级子代理** | `.claude/agents/` | 当前项目 |
| 4 | **用户级子代理** | `~/.claude/agents/` | 你的所有项目 |
| 5（最低） | **插件代理** | 插件的 `agents/` 目录 | 通过插件生效 |

如果出现了重名的代理，优先级高的说了算。
> **嵌套 `.claude/` 的优先级规则（v2.1.178）**：如果同一个代理名字在多层嵌套的 `.claude/agents/` 目录里都有定义（比如 monorepo 里每个子包都有自己的 `.claude/` 文件夹），那么**离你当前工作目录最近的那个定义生效**。workflow 和 output-style 的嵌套定义也遵循同样的“就近优先”规则。
---
## 配置方法
### 文件格式
子代理用 YAML 头部（frontmatter）+ Markdown 正文（就是系统提示词）来定义：
```yaml
---
name: your-sub-agent-name
description: 描述什么时候应该调用这个子代理
tools: tool1, tool2, tool3 # 可选——不写就继承所有工具
disallowedTools: tool4 # 可选——明确禁止使用的工具
model: sonnet # 可选——sonnet、opus、haiku 或 inherit
permissionMode: default # 可选——权限模式
maxTurns: 20 # 可选——限制代理的最大轮数
skills: skill1, skill2 # 可选——预加载到上下文的技能
mcpServers: server1 # 可选——开放给子代理的 MCP 服务器
memory: user # 可选——持久记忆范围（user、project、local）
background: false # 可选——是否作为后台任务运行
effort: high # 可选——推理努力程度
isolation: worktree # 可选——git worktree 隔离
initialPrompt: "Start by analyzing the codebase" # 可选——自动提交的首轮提示
experimental: # 可选——实验性设置块
  cacheTtl: "1h" # 这个子代理的缓存 TTL："5m" 或 "1h"（v2.1.248+）
hooks: # 可选——仅在此子代理运行期间生效的钩子
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/security-check.sh"
---
你的子代理系统提示词写在这里。
可以写好几段，要把子代理的角色、能力、解决问题的方法都讲清楚。
```
### 配置字段一览
| 字段 | 必填 | 说明 |
|-------|----------|-------------|
| `name` | 是 | 唯一标识（小写字母和连字符）。查找时会做归一化（不区分大小写和分隔符），但从 v2.1.218 起名字里**不能包含 `:`**——这个符号保留给插件命名空间用 |
| `description` | 是 | 用自然语言描述它的用途。写上 "use PROACTIVELY" 可以鼓励自动调用 |
| `tools` | 否 | 逗号分隔的工具列表。不写就继承所有工具。支持 `Agent(agent_name)` 语法：当代理通过 `claude --agent` 作为主线程运行时，可以限制它能生成哪些子代理；在子代理内部则忽略这个类型列表。MCP 工具：`mcp__<server>__*` 授权整台服务器（v2.1.299+：只匹配那个确切的服务器名） |
| `disallowedTools` | 否 | 禁止该子代理使用的工具列表（逗号分隔）。对于名字里带 `__` 的 MCP 服务器：在这里写 `mcp__reports__*` 会连 `reports__v2` 的工具一起屏蔽，所以请逐个列出 reports 的工具；在 `tools` 里则可以用 `mcp__reports__v2__*` 来授权 |
| `model` | 否 | 使用的模型：`sonnet`、`opus`、`haiku`、完整模型 ID 或 `inherit`。默认用配置的子代理模型。Claude 调用 Agent 工具时也可以传 `model`，但只能传别名（`sonnet`、`opus`、`haiku` 或 `fable`），不能传完整模型 ID 或 `inherit` |
| `permissionMode` | 否 | `default`（手动模式；v2.1.200 起也接受 `manual` 别名）、`acceptEdits`、`dontAsk`、`bypassPermissions`、`plan`、`auto`。从 v2.1.212 起，Task 工具的 `mode` 调用参数已弃用且被忽略——子代理默认继承父会话的权限模式，除非在这里另行指定。父会话运行在 `bypassPermissions`、`acceptEdits` 或 `auto` 时，子代理的 `permissionMode` 会被忽略。父会话处于 `plan` 模式时，子代理无论如何都会待在 plan 模式（除非它作为代理团队成员运行）；如果你设了 `dontAsk`，plan 模式下本该询问的操作会直接被拒绝 |
| `maxTurns` | 否 | 子代理最多能进行多少轮代理式操作 |
| `skills` | 否 | 要预加载的技能列表（逗号分隔）。启动时会把技能的完整内容注入子代理上下文。**v2.1.133+：**子代理还能通过 Skill 工具发现项目级、用户级和插件级技能——和主会话共用同一份技能目录，不再局限于自己内嵌的那部分。最多预加载 32 个技能、每个一次；拥有 Skill 工具的子代理仍然可以调用其余技能（v2.1.295） |
| `mcpServers` | 否 | 开放给子代理使用的 MCP 服务器 |
| `hooks` | 否 | 只在这个子代理活跃期间运行的钩子。支持所有钩子事件；最常用的是 `PreToolUse`、`PostToolUse`、`Stop`（以 `SubagentStop` 形式运行） |
| `memory` | 否 | 持久记忆目录范围：`user`、`project` 或 `local` |
| `background` | 否 | 子代理默认就已经在后台运行（v2.1.198）。从 v2.1.302 起，桌面应用和 VS Code 中主对话的子代理也是后台启动。fork 模式开启时（默认开启），Claude 无法等待它们。子代理自己在 `claude -p`、Agent SDK、桌面应用和 VS Code 里发起的 Agent 调用默认前台运行。设为 `true` 可以*强制*它永远在后台运行，阻止内联执行 |
| `effort` | 否 | 推理努力程度：`low`、`medium`、`high`、`xhigh` 或 `max`。会覆盖会话的努力程度；可用级别取决于模型。Claude 调用 Agent 工具时也可以传 `effort`（v2.1.292）。当没有任何地方指定级别时，`CLAUDE_CODE_SUBAGENT_EFFORT` 会设定子代理的运行级别，替代会话的级别（v2.1.316）。运行在与主对话不同模型上的子代理不会使用会话的级别：它会按该模型保存的努力程度或默认值运行（v2.1.317），所以想指定就在这里设置 `effort` |
| `isolation` | 否 | 设为 `worktree` 可以给子代理分配独立的 git worktree |
| `initialPrompt` | 否 | 当子代理作为主代理运行时，自动提交的首轮提示 |
| `color` | 否 | 任务列表和转录中该子代理的显示颜色。可选 `red`、`blue`、`green`、`yellow`、`purple`、`orange`、`pink` 或 `cyan` |
| `experimental` | 否 | 实验性设置块（v2.1.248+）。`experimental.cacheTtl` 设置该子代理的缓存 TTL——`"5m"` 或 `"1h"` |
| `omitClaudeMd` | 否 | 设为 `true` 可以在启动子代理时不加载用户、项目和本地 CLAUDE.md 文件（v2.1.271+）。托管策略文件仍会加载，托管子代理除外。当代理通过 `--agent` 或 `agent` 设置作为主会话代理运行时会被忽略。在 `--agents` JSON 中同样接受 |
| `autoCompactWindow` | 否 | 让该子代理比主对话更早自动压缩上下文窗口（v2.1.296+；`--agents` JSON 也接受）。从 v2.1.312 起，它还能压低由 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 设置的窗口（以前压不了）；但永远不会抬高这个窗口 |
#### 子代理模型相关的环境变量
两个环境变量会影响子代理用什么模型运行：
| 变量 | 版本 | 说明 |
|----------|---------|-------------|
| `CLAUDE_CODE_SUBAGENT_MODEL` | — | 设置子代理使用的模型 |
| `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` | v2.1.257+ | 设为 `1` 可强制子代理模型压过子代理 frontmatter 里的 `model:` |
> **优先级在 v2.1.251 变了**：在那之前，`CLAUDE_CODE_SUBAGENT_MODEL` 优先级最高，会覆盖代理的 frontmatter——连 `model: inherit` 也不例外。从 v2.1.251 开始，子代理自己的 `model:` frontmatter 优先。如果你想重新让环境变量覆盖 frontmatter（比如把整个评估测试固定在同一个模型上），就设 `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`（v2.1.257+）。
### 主线程代理的 frontmatter 生效规则（v2.1.117+/v2.1.119+）
当某个代理作为主线程代理被调用（通过 `claude --agent <名字>` 或 `--print` 模式）时，以下 frontmatter 字段会生效：
| 字段 | 版本 | 说明 |
|-------|---------|------|
| `mcpServers` | v2.1.117+ | 代理通过 `claude --agent <名字>` 作为主线程代理调用时加载 |
| `permissionMode` | v2.1.119+ | 通过 `--agent <名字>` 调用内置代理时生效 |
| `tools` / `disallowedTools` | v2.1.119+ | 在 `--print` 模式（非交互/脚本用法）下生效 |

**示例——带 `mcpServers` 和 `permissionMode` 的代理：**
```yaml
---
name: secure-researcher
description: Research agent with scoped MCP access and restricted permissions
permissionMode: acceptEdits
mcpServers:
  notion:
    type: http
    url: https://mcp.notion.com/mcp
  github:
    type: http
    url: https://api.githubcopilot.com/mcp/
    headers:
      Authorization: "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"
tools: Read, Grep, Glob
---
You are a research agent. You may query Notion and GitHub through the configured
MCP servers, and read local files, but you cannot write or execute commands
outside of accepted edits.
```
运行方式：
```bash
claude --agent secure-researcher
```
### 工具配置的几种玩法
**方式一：继承所有工具（不写 tools 字段）**
```yaml
---
name: full-access-agent
description: Agent with all available tools
---
```
**方式二：只给指定的工具**
```yaml
---
name: limited-agent
description: Agent with specific tools only
tools: Read, Grep, Glob, Bash
---
```
> **关于 Glob/Grep 的提示（v2.1.113+）**：在原生 macOS/Linux 构建中，Glob 和 Grep 是通过 Bash 工具以 `bfs`/`ugrep` 的形式提供的，而不是作为独立工具。Windows 和 npm-JS 构建版本仍然把它们作为独立工具暴露出来。作者仍然可以在 `allowedTools` 里引用 Glob/Grep，后端的替换是透明的。
**方式三：有条件地给工具权限**
```yaml
---
name: conditional-agent
description: Agent with filtered tool access
tools: Read, Bash(npm:*), Bash(test:*)
---
```
### 基于命令行的配置
用 `--agents` 参数加 JSON 格式，可以为单个会话定义子代理：
```bash
claude --agents '{ "code-reviewer": { "description": "Expert code reviewer. Use proactively after code changes.", "prompt": "You are a senior code reviewer. Focus on code quality, security, and best practices.", "tools": ["Read", "Grep", "Glob", "Bash"], "model": "sonnet" } }'
```
**`--agents` 参数的 JSON 格式：**
```json
{
  "agent-name": {
    "description": "必填：什么时候调用这个代理",
    "prompt": "必填：代理的系统提示词",
    "tools": ["可选", "工具", "数组"],
    "model": "可选: sonnet|opus|haiku"
  }
}
```
> **注意**：从 v2.1.243 起，`--agents` 不再默默忽略无效 JSON 或无效代理定义——Claude Code 会报错退出并给出清晰提示，行为和 `--mcp-config` 保持一致。

**代理定义的优先级**：代理定义按这个优先顺序加载（先匹配到的优先）：
1. **托管配置** - 托管设置（全组织）
2. **命令行定义** - `--agents` 参数（仅当前会话，JSON）
3. **项目级** - `.claude/agents/`（当前项目）
4. **用户级** - `~/.claude/agents/`（所有项目）
5. **插件级** - 插件的 `agents/` 目录
这让 CLI 定义可以在单个会话中覆盖项目、用户和插件定义；托管定义仍然优先。
---
## 内置子代理
Claude Code 自带几个始终可用的内置子代理：
| 代理 | 模型 | 用途 |
|-------|-------|---------|
| **general-purpose** | 继承 | 复杂的多步骤任务 |
| **Plan** | 继承 | 为 plan 模式做调研 |
| **Explore** | 继承（上限 Opus） | 只读的代码库探索（快速/中等/非常彻底） |
| **claude** | 继承 | 兜底用的代理，任务不适合其他专门代理时用它；拥有子代理可用的全部工具。也是派发后台会话时的默认代理 |
| **statusline-setup** | Sonnet | 当你使用 `/statusline` 配置状态栏时运行 |
| **claude-code-guide** | Haiku | 回答关于 Claude Code 功能的问题 |
### 通用子代理
| 属性 | 值 |
|----------|-------------|
| **模型** | 继承父级 |
| **工具** | 所有工具 |
| **用途** | 复杂的研究任务、多步骤操作、代码修改 |

**什么时候用**：任务既需要探索又需要修改、还要复杂推理的时候。
### Plan 子代理
| 属性 | 值 |
|----------|-------------|
| **模型** | 继承父级 |
| **工具** | Read, Glob, Grep, Bash |
| **用途** | 在 plan 模式下自动调研代码库 |

**什么时候用**：Claude 在给出计划之前需要先理解代码库的时候。
### Explore 子代理
| 属性 | 值 |
|----------|-------------|
| **模型** | 继承会话模型，上限 Opus（v2.1.198）。设 `model: haiku` 可以让它更快更省 |
| **模式** | 严格只读 |
| **工具** | Glob, Grep, Read, Bash（只能执行只读命令） |
| **用途** | 快速搜索和分析代码库 |

**什么时候用**：只是想搜索、理解代码而不做改动的时候。

**彻底程度级别**——指定探索的深度：
- **"quick"（快速）** - 快速搜索、少量探索，适合找特定的模式
- **"medium"（中等）** - 适度探索，速度和彻底性均衡，默认方式
- **"very thorough"（非常彻底）** - 跨多个位置和命名规范做全面分析，可能耗时更久
### Claude 子代理
| 属性 | 值 |
|----------|-------------|
| **模型** | 继承父级 |
| **工具** | 子代理可用的所有工具 |
| **用途** | 兜底代理，任务不适合更专门的代理时用 |

**什么时候用**：任务跟哪个专门的内置代理都对不上号的时候。它也是派发后台会话时的默认代理；它以什么权限模式启动，取决于那个会话是怎么启动的。
### 状态栏设置子代理
| 属性 | 值 |
|----------|-------------|
| **模型** | Sonnet |
| **工具** | Read, Write, Bash |
| **用途** | 配置 Claude Code 状态栏显示 |
**什么时候用**：设置或自定义状态栏的时候。
### Claude Code 指南子代理（`claude-code-guide`）
| 属性 | 值 |
|----------|-------------|
| **模型** | Haiku（快、低延迟） |
| **工具** | 只读 |
| **用途** | 回答关于 Claude Code 功能和使用方法的问题 |

**什么时候用**：用户问 Claude Code 怎么用、某个功能怎么工作的时候。

---
## 管理子代理
### 直接让 Claude 帮你创建（推荐）
最简单的方法就是直接告诉 Claude：
```text
Create a subagent that reviews code for security vulnerabilities.
```
Claude 会帮你写好 `.claude/agents/<名字>.md` 文件，并自动选好合理的 frontmatter（工具、模型、描述）。之后你可以手动微调这个文件，或者继续让 Claude 帮你改。
> **注意**：`/agents` 命令不再打开交互式创建向导（v2.1.198 移除）。现在它会提示你让 Claude 来建，或者直接编辑 `.claude/agents/` 下的文件。
### 直接管理文件
```bash
# 创建一个项目级子代理
mkdir -p .claude/agents
cat > .claude/agents/test-runner.md << 'EOF'
---
name: test-runner
description: Use proactively to run tests and fix failures
---
You are a test automation expert. When you see code changes, proactively run
the appropriate tests. If tests fail, analyze the failures and fix them while
preserving the original test intent.
EOF
# 创建一个用户级子代理（在所有项目中可用）
mkdir -p ~/.claude/agents
```
---
## 使用子代理
### 自动委派
Claude 会根据以下几点主动把任务交给子代理：
- 你请求里的任务描述
- 子代理配置中的 `description` 字段
- 当前上下文和可用工具
想鼓励 Claude 主动使用某个子代理，就在 `description` 里写上 "use PROACTIVELY" 或 "MUST BE USED"：
```yaml
---
name: code-reviewer
description: Expert code review specialist. Use PROACTIVELY after writing or modifying code.
---
```
### 显式调用
你可以点名某个子代理：
```text
> Use the test-runner subagent to fix failing tests
> Have the code-reviewer subagent look at my recent changes
> Ask the debugger subagent to investigate this error
```
> **`subagent_type` 不区分大小写和分隔符（v2.1.140）**：`subagent_type`（在 Agent 工具调用或 `--agent` 参数里）匹配时不区分大小写、也不在乎分隔符风格——`code-reviewer`、`Code Reviewer`、`code_reviewer` 都会解析到同一个代理。这消除了一个老坑：以前大小写写错一点就会默默回退到默认代理。
### @-提及调用
用 `@` 前缀可以保证调用某个特定的子代理（绕过自动委派的判断逻辑）：
```text
> @"code-reviewer (agent)" review the auth module
```
### 整个会话都用某个代理
让整个会话以某个代理作为主代理运行：
```bash
# 通过命令行参数
claude --agent code-reviewer
# 通过 settings.json
{ "agent": "code-reviewer" }
```
### 查看可用的代理

想知道配置了哪些子代理，可以直接问 Claude，或者翻一下 `.claude/agents/` 和 `~/.claude/agents/` 目录。（`claude agents` 是另一回事：它打开的是后台会话的代理视图——见 [CLI](../10-cli/README.md#agent-view-claude-agents-v21139) 一节。）

---
## 可恢复的代理
子代理可以带着完整上下文继续之前的对话：
```bash
# 第一次调用
> Use the code-analyzer agent to start reviewing the authentication module
# 返回 agentId: "abc123"
# 之后再恢复它
> Resume agent abc123 and now analyze the authorization logic as well
```
**典型用途**：
- 跨多个会话的长期研究
- 不丢上下文的迭代打磨
- 保持上下文连贯的多步骤工作流
---
## 链式调用子代理
把多个子代理按顺序串起来执行：
```bash
> First use the code-analyzer subagent to find performance issues, then use the optimizer subagent to fix them
```

这样就能搭建复杂工作流：上一个子代理的输出，作为下一个子代理的输入。

---
## 子代理的持久记忆
`memory` 字段可以给子代理一个跨对话持久存在的目录。这样子代理就能随时间积累知识，把笔记、发现和上下文存下来，下次会话接着用。
### 记忆范围
| 范围 | 目录 | 适用场景 |
|-------|-----------|----------|
| `user` | `~/.claude/agent-memory/<名字>/` | 跨所有项目的个人笔记和偏好 |
| `project` | `.claude/agent-memory/<名字>/` | 团队共享的项目知识 |
| `local` | `.claude/agent-memory-local/<名字>/` | 不提交到版本控制的本地项目知识 |
### 工作原理
- 记忆目录中 `MEMORY.md` 的前 200 行会自动加载到子代理的系统提示词里
- 会自动为子代理启用 `Read`、`Write`、`Edit` 工具，让它能管理自己的记忆文件
- 子代理可以在自己的记忆目录里按需创建其他文件
### 配置示例
```yaml
---
name: researcher
description: Research assistant that keeps findings in persistent memory across sessions
memory: user
---
You are a research assistant. Use your memory directory to store findings,
track progress across sessions, and build up knowledge over time. Check your
MEMORY.md file at the start of each session to recall previous context.
```
```mermaid
graph LR
    A["子代理<br/>第 1 次会话"] -->|写入| M["MEMORY.md<br/>（持久存储）"]
    M -->|加载到| B["子代理<br/>第 2 次会话"]
    B -->|更新| M
    M -->|加载到| C["子代理<br/>第 3 次会话"]
    style A fill:#e1f5fe,stroke:#333,color:#333
    style B fill:#e1f5fe,stroke:#333,color:#333
    style C fill:#e1f5fe,stroke:#333,color:#333
    style M fill:#f3e5f5,stroke:#333,color:#333
```
---
## 后台子代理
子代理默认就在后台运行（v2.1.198）。从 v2.1.302 起，桌面应用和 VS Code 中主对话的子代理也是后台启动。fork 模式开启时（默认开启），Claude 无法等待它们。子代理自己在 `claude -p`、Agent SDK、桌面应用和 VS Code 里发起的 Agent 调用默认前台运行。子代理在后台干活时，Claude 可以继续主对话的工作，等它干完了会收到通知——你不用干等着子代理返回结果。

后台子代理的 shell 命令如果跑了 3 分钟还没结束，会自动移到后台，避免提示缓存过期（v2.1.318）。给正在运行的后台子代理发 `SendMessage`，也会把它正在运行的命令移到后台而不中断它，这样消息能更早送达（v2.1.317）。在 VS Code（v2.1.304+）中，后台子代理在它的代理卡片下面显示为一行状态，而不是把每一步都流式刷进聊天窗口；打开 `/tasks` 点进去就能看到它的工具调用和转录。
### 配置
因为后台运行已经是默认行为了，frontmatter 里的 `background: true` 是用来*强制*子代理永远后台运行、禁止内联执行的：
```yaml
---
name: long-runner
background: true
description: Performs long-running analysis tasks in the background
---
```
### 键盘快捷键
| 快捷键 | 作用 |
|----------|------|
| `Ctrl+B` | 把当前正在运行的子代理任务转入后台 |
| `Ctrl+X` `Ctrl+K` | 停止所有正在运行的后台子代理（3 秒内按两次确认；这个组合键取代了 `Ctrl+F`） |
### 关闭后台任务
设置这个环境变量可以彻底关闭后台任务支持：
```bash
export CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1
```
### 让 Claude 等待子代理
什么都不配置时，Claude 从主对话生成的子代理会在后台启动。在 `claude -p` 和 Agent SDK 里，Claude 仍可自行判断或应你要求等待某个子代理。在交互式终端、VS Code 或桌面会话中，只有当你关掉 fork 模式后 Claude 才能等待（v2.1.302+）：
```json
{
  "env": {
    "CLAUDE_CODE_FORK_SUBAGENT": "0"
  }
}
```
重新启动 `claude`（或新建一个 VS Code 对话），然后比如说“运行 reviewer 子代理并等它的报告”。`Ctrl+B` 仍然可以把等待中的任务转入后台。改设 `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` 则会让 Claude 等待每一个子代理，同时也会关掉后台命令功能。

---
## Worktree 隔离
`isolation: worktree` 设置会给子代理分配一个专属的 git worktree，让它可以独立地修改代码，完全不影响主工作区。
### 配置
```yaml
---
name: feature-builder
isolation: worktree
description: Implements features in an isolated git worktree
tools: Read, Write, Edit, Bash, Grep, Glob
---
```
### 工作原理
```mermaid
graph TB
    Main["主工作区"] -->|生成| Sub["带隔离 Worktree 的<br/>子代理"]
    Sub -->|在其中修改| WT["独立的 Git<br/>Worktree + 分支"]
    WT -->|没有改动| Clean["自动清理"]
    WT -->|有改动| Return["返回 Worktree<br/>路径和分支"]
    style Main fill:#e1f5fe,stroke:#333,color:#333
    style Sub fill:#f3e5f5,stroke:#333,color:#333
    style WT fill:#e8f5e9,stroke:#333,color:#333
    style Clean fill:#fff3e0,stroke:#333,color:#333
    style Return fill:#fff3e0,stroke:#333,color:#333
```
- 子代理在自己独立的 git worktree 上的独立分支里干活
- 如果子代理没做任何改动，worktree 会被自动清理掉
- 如果有改动，worktree 的路径和分支名会返回给主代理，供你审查或合并
---
## Fork 子代理（分身模式）
fork 子代理在被“分身”的那一刻会继承父级的全部对话——系统提示词、工具、模型、消息历史和提示缓存——而不是白纸一张重新开始。这很适合探索不同的方案路线，同时不丢掉目前为止的工作。
> **可用性**：v2.1.117 正式发布（GA）。**从 v2.1.232 起，交互式会话中 fork 模式默认开启**——所有版本都是如此，不分第一方与否。从 v2.1.302 起，非交互模式（`claude -p`）、Agent SDK、桌面应用和 VS Code 中也默认开启；`claude mcp serve` 从不提供 fork 子代理。在 v2.1.232 之前的 Claude Code 上，设 `CLAUDE_CODE_FORK_SUBAGENT=1` 来开启。

> **fork模式的子代理在后台运行。** 凡是 fork 模式开启的地方——自 v2.1.302 起默认处处开启——Claude Code 都会在后台运行该子代理，fork 和非 fork 的都一样。在交互式终端、VS Code 或桌面会话中，Claude 就没法等待子代理了；想让它能等待，请关闭 fork 模式（见下文）。
### 配置
fork 不需要在代理文件里定义。Claude 通过 Agent 工具用 `subagent_type: "fork"` 启动一个 fork，或者你自己用 `/subtask <任务>` 来启动（v2.1.212+）：
```text
/subtask Explore an alternative implementation path and report the trade-offs
```
一个 fork 不能再生成新的 fork。要禁止 fork，添加拒绝规则 `Agent(fork)`：
```json
{
  "permissions": {
    "deny": ["Agent(fork)"]
  }
}
```
> **注意**：`context: fork` 是**技能（skill）**的 frontmatter 字段（见 [Skills](../03-skills/README.md)），不是子代理的字段。Claude Code 会静默忽略代理定义中不认识的其他字段。
### 显式开关 fork 模式
设 `CLAUDE_CODE_FORK_SUBAGENT=0` 可以在所有地方关闭 fork 模式。在 v2.1.302 之前的版本上，设为 `1` 可以在 `claude -p` 和 Agent SDK 中开启 fork。
```bash
export CLAUDE_CODE_FORK_SUBAGENT=0
claude
```
### 什么时候用 fork，什么时候用干净上下文
| 场景 | Fork（`subagent_type: "fork"`） | 干净上下文（默认） |
|----------|-----------------|-------------------------|
| 探索不同的实现方案 | 是 | 否（会丢上下文） |
| 基于已有上下文的长期研究 | 是 | 否 |
| 独立的专门任务 | 否 | 是 |
| 避免上下文污染 | 否 | 是 |
---
## 限制可生成的子代理
你可以用 `tools` 字段里的 `Agent(agent_type)` 语法，控制通过 `claude --agent` 作为主线程运行的代理允许生成哪些子代理。这样就能给委派行为加一个白名单。在子代理定义中，括号里的类型列表会被忽略。
> **注意**：v2.1.63 中，`Task` 工具被重命名为 `Agent`。已有的 `Task(...)` 写法仍然有效，作为别名。
### 示例
```yaml
---
name: coordinator
description: Coordinates work between specialized agents
tools: Agent(worker, researcher), Read, Bash
---
You are a coordinator agent. You can delegate work to the "worker" and
"researcher" subagents only. Use Read and Bash for your own exploration.
```
在这个例子里，当你运行 `claude --agent coordinator` 时，主线程只能生成 `worker` 和 `researcher` 两个子代理，别的一概不行，哪怕它们在别处有定义。如果 `coordinator` 是作为子代理运行的，那个类型列表会被忽略。

---
## `claude agents` CLI 命令
`claude agents` 打开的是**代理视图**（v2.1.139+）：一个全屏界面，按状态分组列出你的后台会话。它并不列出已配置的子代理定义；想用脚本操作会话状态可以用 `claude agents --json`。
```bash
claude agents
claude agents --json
```
配置好的子代理放在 `.claude/agents/`（项目）和 `~/.claude/agents/`（用户）里。

---
## 代理团队（实验性功能）
代理团队让多个 Claude Code 实例协作完成复杂任务。和子代理不同（子代理是被委派的子任务、干完活交回结果），团队成员是独立工作的，各有自己的上下文窗口，还能通过共享邮箱系统直接互相发消息。
> **官方文档**：[code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams)
> **注意**：代理团队是实验性功能，默认关闭。需要 Claude Code v2.1.32+。使用前请先启用。
### 子代理 vs 代理团队
| 方面 | 子代理 | 代理团队 |
|--------|-----------|-------------|
| **委派模式** | 父级委派子任务，等待结果 | 团队领导协调工作，成员独立执行 |
| **上下文** | 每个子任务都是全新上下文，结果提炼后交回 | 每个成员都维护自己的持久上下文窗口 |
| **协调方式** | 顺序或并行，由父级管理 | 共享任务列表，自动管理依赖 |
| **通信方式** | 结果只返回给父级（代理之间不能互发消息） | 成员之间可以通过邮箱直接互发消息 |
| **会话恢复** | 支持 | 进程内成员不支持 |
| **最适合** | 聚焦、边界清晰的任务 | 需要代理间通信和并行执行的复杂工作 |
### 启用代理团队
设置环境变量，或者加到 `settings.json` 里：
```bash
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```
或者在 `settings.json` 中：
```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```
### 组建团队
启用之后，直接在提示词里让 Claude 带团队干活：
```text
User: Build the authentication module. Use a team — one teammate for the
API endpoints, one for the database schema, and one for the test suite.
```
Claude 会自动创建团队、分配任务并协调工作。
### 显示模式
控制团队成员的活动如何显示：
| 模式 | 参数 | 说明 |
|------|------|------|
| **Auto（自动）** | `--teammate-mode auto` | 自动为你的终端选最佳显示模式 |
| **In-process（进程内，默认）** | `--teammate-mode in-process` | 在当前终端内联显示成员输出 |
| **Split-panes（分屏）** | `--teammate-mode tmux` | 每个成员开一个独立的 tmux 或 iTerm2 窗格 |
| **iTerm2** | `--teammate-mode iterm2` | （v2.1.186+）在专属 iTerm2 窗格中启动成员。需要 `it2` 命令行工具；auto 模式找不到它会给出警告 |
```bash
claude --teammate-mode tmux
```
也可以在 `settings.json` 里设置显示模式：
```json
{
  "teammateMode": "tmux"
}
```
> **注意**：分屏模式需要 tmux 或 iTerm2。在 VS Code 终端、Windows Terminal 或 Ghostty 中不可用。

> **注意（v2.1.325）**：tmux 和 iTerm2 成员现在会在会话所在目录启动，而不是 shell 上次 `cd` 到的目录。无法识别的 `teammateMode` 值仍然不会被应用，但 `claude -p`、启动警告和 `claude doctor` 现在会把它列为已跳过的条目。这两点都来自更新日志；代理团队官方文档尚未列出。
### 导航
在成员之间切换：在代理面板里用上下方向键，然后按 Enter（进程内模式）；或者在分屏模式下直接点进成员的窗格。
### 团队配置
团队配置保存在 `~/.claude/teams/{团队名}/config.json`。
### 团队成员的模型选择
从 v2.1.234 起，`/config` 里"默认团队成员模型"这个设置被移除了。成员现在默认继承团队领导的模型，除非生成调用明确指定了不同的模型。从 v2.1.317 起，使用与领导不同模型的成员，会按该模型保存的努力程度或默认值运行，而不是领导会话的级别。
### 架构
```mermaid
graph TB
    Lead["团队领导<br/>（协调者）"]
    TaskList["共享任务列表<br/>（含依赖）"]
    Mailbox["邮箱<br/>（消息系统）"]
    T1["成员 1<br/>（独立上下文）"]
    T2["成员 2<br/>（独立上下文）"]
    T3["成员 3<br/>（独立上下文）"]
    Lead -->|分配任务| TaskList
    Lead -->|发送消息| Mailbox
    TaskList -->|认领工作| T1
    TaskList -->|认领工作| T2
    TaskList -->|认领工作| T3
    T1 -->|读写| Mailbox
    T2 -->|读写| Mailbox
    T3 -->|读写| Mailbox
    T1 -->|更新状态| TaskList
    T2 -->|更新状态| TaskList
    T3 -->|更新状态| TaskList
    style Lead fill:#e1f5fe,stroke:#333,color:#333
    style TaskList fill:#fff9c4,stroke:#333,color:#333
    style Mailbox fill:#f3e5f5,stroke:#333,color:#333
    style T1 fill:#e8f5e9,stroke:#333,color:#333
    style T2 fill:#e8f5e9,stroke:#333,color:#333
    style T3 fill:#e8f5e9,stroke:#333,color:#333
```
**关键组件**：
- **团队领导**：创建团队、分配任务、协调工作的主 Claude Code 会话
- **共享任务列表**：带自动依赖追踪的同步任务列表
- **邮箱**：代理间消息系统，成员用来沟通状态和协调
- **成员**：独立的 Claude Code 实例，各有自己的上下文窗口
### 任务分配和消息传递
团队领导把工作拆成任务，分给各个成员。共享任务列表负责：
- **自动依赖管理** —— 依赖其他任务的任务会显示为阻塞，直到那些任务完成；成员不会自己认领阻塞任务，但你或领导仍然可以手动指派
- **状态跟踪** —— 成员边干边更新任务状态
- **代理间通信** —— 成员通过邮箱发消息来协调（比如"数据库表结构好了，可以开始写查询了"）
### 计划审批流程
对复杂或有风险的任务，先让领导切到 plan 模式再要求生成成员：领导处于 plan 模式时生成的成员会以只读方式工作，直到它的计划就绪，然后向领导发送计划审批请求。如果你没改过那个成员的权限模式，Claude Code 会在请求到达时自动批准（不会来问你），而成员的编辑和命令仍走正常的权限确认流程。如果你用 `Shift+Tab` 把一个正在运行的进程内成员切到 plan 模式，则由领导来审查那个计划。
### 团队相关的钩子事件
代理团队引入了两个新的[钩子事件](../06-hooks/)：
| 事件 | 触发时机 | 用途 |
|-------|-----------|------|
| `TeammateIdle` | 成员完成当前任务且没有待办工作 | 触发通知、分配后续任务 |
| `TaskCompleted` | 共享任务列表中的任务被标记完成 | 运行验证、更新看板、串联后续工作 |
### 最佳实践
- **团队规模**：团队保持 3-5 个成员最利于协调
- **任务粒度**：每个任务控制在 5-15 分钟——小到可以并行，大到有意义
- **避免文件冲突**：给不同成员分配不同的文件或目录，防止合并冲突
- **从简单开始**：第一次组队用进程内模式；熟悉了再换分屏模式
- **任务描述要清楚**：给出具体、可执行的任务描述，让成员能独立工作
### 局限性
- **实验性**：未来版本中行为可能改变
- **不支持会话恢复**：进程内成员在会话结束后无法恢复
- **每会话一个团队**：不能在一个会话里建嵌套团队或多个团队
- **领导固定**：团队领导的角色不能转交给成员
- **分屏限制**：需要 tmux/iTerm2；VS Code 终端、Windows Terminal 或 Ghostty 中不可用
- **分屏权限**：分屏成员会继承领导的 `--disallowedTools` 和 `--tools`（v2.1.309+），但不含 `--allowedTools`；想在那里预先批准操作，可以用 `claude --settings '{"permissions":{"allow":["Bash(npm *)"]}}'` 启动领导。进程内成员使用领导的实时规则。如果命令行的拒绝规则无法完整交给成员，生成会中止（"cannot be handed to a teammate intact"）；此时请在 `/config` 中把**成员模式**设为 `in-process`
- **不能跨会话组队**：成员只存在于当前会话中
> **警告**：代理团队是实验性功能。请先在非关键工作上试用，并留意成员协作中是否出现异常行为。
---
## 插件子代理的安全性
插件提供的子代理出于安全考虑，其 frontmatter 能力受到限制。以下字段在插件子代理定义中**不允许使用**：
- `hooks` —— 不能定义生命周期钩子
- `mcpServers` —— 不能配置 MCP 服务器
- `permissionMode` —— 不能覆盖权限设置
这样是为了防止插件通过子代理钩子提权或执行任意命令。
### 子代理输出扫描（v2.1.210+）
从 v2.1.210 起，Claude Code 会扫描每个子代理的最终报告，查找模仿框架自身输出格式的文本——伪造的 `<system-reminder>` 式标签、捏造的 `Human:`/`Assistant:` 轮次，或者提及权限绕过参数和设置文件路径的内容。这是为了防御通过子代理输出 carried 进来的提示注入，比如某个子代理抓取了一个恶意网页，里面藏了伪造的控制令牌，想操纵父会话。

当扫描发现可疑内容时，Claude Code 会将其"中和"——插入一个反斜杠或行内标记，比如 `[harness: subagent output matched instruction-shaped pattern(s): ...]`，说明是什么触发了扫描——父会话应把被标记的文本当作"需要转达的发现"，而不是"要执行的指令"。这个扫描默认开启，没有记录在案的关闭选项。它倾向于宁可错杀：一个子代理报告如果原样引用了真实的参数名（比如 `--dangerously-skip-permissions`），即使毫无恶意也可能触发标记——漏掉一次注入比误报一次更糟。
### 子代理并发与深度限制
> **每会话生成上限已经取消。**Claude Code 曾在 v2.1.212 起把每会话的子代理生成数限制在 200 个，但 **v2.1.224 取消了这个限制**——长会话不再拒绝新代理，官方子代理参考文档也明确说明：一个会话内 Claude 能生成的子代理总数没有上限。用来覆盖该限制的 `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION` 变量也随之移除了。目前子代理的扇出仍然有两个限制，都由环境变量控制：
- `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`（v2.1.217）——同时**并发**运行的子代理最大数量。默认：20。
- `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`（v2.1.217）——子代理再生成子代理的最大**嵌套深度**。自 v2.1.219 起默认为 3（v2.1.217–v2.1.218 期间是 1）。设为 `1` 可以禁用嵌套（见 [关键行为](#关键行为)）。
```bash
export CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS=20
export CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=5
```
---
## 架构
### 高层架构
```mermaid
graph TB
    User["用户"]
    Main["主代理<br/>（协调者）"]
    Reviewer["代码审查<br/>子代理"]
    Tester["测试工程师<br/>子代理"]
    Docs["文档撰写<br/>子代理"]
    User -->|提问| Main
    Main -->|委派| Reviewer
    Main -->|委派| Tester
    Main -->|委派| Docs
    Reviewer -->|返回结果| Main
    Tester -->|返回结果| Main
    Docs -->|返回结果| Main
    Main -->|汇总| User
```
### 子代理的生命周期
```mermaid
sequenceDiagram
    participant User
    participant MainAgent as 主代理
    participant CodeReviewer as 代码审查<br/>子代理
    participant Context as 独立的<br/>上下文窗口
    User->>MainAgent: "构建新的认证功能"
    MainAgent->>MainAgent: 分析任务
    MainAgent->>CodeReviewer: "审查这段代码"
    CodeReviewer->>Context: 初始化干净的上下文
    Context->>CodeReviewer: 加载审查指令
    CodeReviewer->>CodeReviewer: 执行审查
    CodeReviewer-->>MainAgent: 返回发现的问题
    MainAgent->>MainAgent: 整合结果
    MainAgent-->>User: 给出综合结论
```
---
## 上下文管理
```mermaid
graph TB
    A["主代理上下文<br/>50,000 tokens"]
    B["子代理 1 上下文<br/>20,000 tokens"]
    C["子代理 2 上下文<br/>20,000 tokens"]
    D["子代理 3 上下文<br/>20,000 tokens"]
    A -->|干净的起点| B
    A -->|干净的起点| C
    A -->|干净的起点| D
    B -->|只交回结果| A
    C -->|只交回结果| A
    D -->|只交回结果| A
    style A fill:#e1f5fe
    style B fill:#fff9c4
    style C fill:#fff9c4
    style D fill:#fff9c4
```
### 关键点
- 每个子代理都有一个**全新的上下文窗口**，不带主对话的历史记录
- 只有**与任务相关的上下文**会传给子代理
- 结果会被**提炼**后交回主代理
- 这样可以避免长项目中的**上下文 token 消耗殆尽**
### 性能考量
- **上下文效率** —— 代理会保护主上下文，让会话能撑得更久
- **延迟** —— 子代理从零开始，收集初始上下文可能增加延迟
- **token 成本** —— 每个子代理都会发出自己的请求，计入与主对话相同的用量。委派买到的是并行能力、"新眼睛"的审查视角，或者把杂乱输出挡在你的上下文之外——而不是更聪明的答案。简单的活用 `model: haiku`，并要求它只回简短总结
### 关键行为
- **嵌套生成默认开启，深度 3（v2.1.219）** —— 子代理可以在主对话之下最多三层继续生成自己的子代理。设 `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` 可以调整限制，设 `1` 则关闭嵌套。到达深度上限时，Claude Code 会从除 fork 以外的所有子代理手中收回 `Agent` 工具。（历史：v2.1.172–v2.1.216 默认嵌套最多 5 层且不可改；v2.1.217 改为默认开启但深度只有 1；v2.1.219 把默认深度设为 3。）使用 `Agent(agent_type)` 限制语法（见 [限制可生成的子代理](#限制可生成的子代理)）可以控制主线程代理（`claude --agent`）能生成哪些子代理；在子代理内部则忽略该类型列表
- **后台权限** —— 当后台子代理需要一个未预先批准的权限时，提示会出现在你的主会话里，并注明是哪个子代理在请求
- **转入后台** —— 按 `Ctrl+B` 可以把当前正在运行的任务转入后台
- **转录** —— 子代理的转录保存在 `~/.claude/projects/{项目}/{会话Id}/subagents/agent-{代理Id}.jsonl`
- **自动压缩** —— 子代理上下文在约 95% 容量时自动压缩（可用 `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` 环境变量覆盖）
- **继承扩展思考（v2.1.198）** —— 子代理和上下文压缩现在会继承会话的扩展思考配置（之前一律禁用）。没有按子代理单独设置思考的字段
### 其他控制项
- **禁用内置 Explore/Plan 代理** —— 设 `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1` 可移除内置的 Explore 和 Plan 代理（v2.1.198）
- **追加到每个子代理的提示词** —— 在非交互 / `--print` 模式下，`--append-subagent-system-prompt "<文本>"` 会把文本追加到每个子代理的系统提示词后面（v2.1.205）
- **从文件追加** —— `--append-subagent-system-prompt-file ./subagent-rules.txt` 从文件读取同样的追加文本，适合提示太长没法放命令行的情况。同样仅限 `-p` 模式，且不能与 `--append-subagent-system-prompt` 同时使用（v2.1.261）
---
## 什么时候该用子代理
| 场景 | 要不要用子代理 | 为什么 |
|----------|--------------|-----|
| 多步骤的复杂功能 | 要 | 分工明确，防止上下文污染 |
| 快速代码审查 | 不要 | 没必要多此一举 |
| 并行执行任务 | 要 | 每个子代理有自己的上下文 |
| 需要专业知识 | 要 | 定制系统提示词 |
| 长时间分析 | 要 | 防止主上下文被撑爆 |
| 单一任务 | 不要 | 白白增加延迟 |
---
## 最佳实践
### 设计原则
**该做的：**
- 先让 Claude 生成初版代理 —— 用 Claude 生成初始子代理，然后再迭代定制
- 设计聚焦的子代理 —— 职责单一、目标清晰，别做一个"什么都会"的大杂烩
- 提示词写详细 —— 包含具体的指令、示例和约束条件
- 限制工具权限 —— 只授予子代理完成任务所必需的工具
- 纳入版本控制 —— 把项目子代理提交到版本库，方便团队协作
**不该做的：**
- 不要创建职责重叠、角色相同的子代理
- 不要给子代理多余的工具权限
- 不要用子代理干简单的单步任务
- 不要把多个关注点混在一个子代理的提示词里
- 不要忘了传递必要的上下文
### 系统提示词的最佳实践
1. **把角色说清楚**
```text
You are an expert code reviewer specializing in [specific areas]
```
2. **明确优先级**
```text
Review priorities (in order):
1. Security Issues
2. Performance Problems
3. Code Quality
```
3. **指定输出格式**
```text
For each issue provide: Severity, Category, Location, Description, Fix, Impact
```
4. **写上行动步骤**
```text
When invoked:
1. Run git diff to see recent changes
2. Focus on modified files
3. Begin review immediately
```
### 工具权限策略
1. **先收紧**：从只给必备工具开始
2. **按需放开**：需求真的出现了再加工具
3. **能只读就只读**：分析类代理用 Read/Grep 就够了
4. **沙箱化执行**：把 Bash 命令限制在特定模式内
---
## 本文件夹中的示例子代理
这个文件夹包含几个拿来就能用的示例子代理：
### 1. 代码审查员（`code-reviewer.md`）
**用途**：全面的代码质量和可维护性分析
**工具**：Read, Grep, Glob, Bash
**专长**：
- 安全漏洞检测
- 性能优化建议
- 可维护性评估
- 测试覆盖率分析
**什么时候用**：需要自动化代码审查、重点关注质量和安全的时候。
---
### 2. 测试工程师（`test-engineer.md`）
**用途**：测试策略、覆盖率分析和自动化测试
**工具**：Read, Write, Bash, Grep
**专长**：
- 单元测试编写
- 集成测试设计
- 边界用例识别
- 覆盖率分析（目标 >80%）
**什么时候用**：需要搭建完整测试套件或做覆盖率分析的时候。
---
### 3. 文档撰写者（`documentation-writer.md`）
**用途**：技术文档、API 文档和用户指南
**工具**：Read, Write, Grep
**专长**：
- API 端点文档
- 用户指南撰写
- 架构文档
- 改进代码注释
**什么时候用**：需要创建或更新项目文档的时候。
---
### 4. 安全审查员（`secure-reviewer.md`）
**用途**：以最小权限做安全审查
**工具**：Read, Grep
**专长**：
- 安全漏洞检测
- 认证/授权问题
- 数据暴露风险
- 注入攻击识别
**什么时候用**：需要安全审计、但不想给它改代码权限的时候。
---
### 5. 实现代理（`implementation-agent.md`）
**用途**：功能开发的全能实现能力
**工具**：Read, Write, Edit, Bash, Grep, Glob
**专长**：
- 功能实现
- 代码生成
- 构建与测试执行
- 代码库修改
**什么时候用**：需要子代理端到端实现功能的时候。
---
### 6. 调试专家（`debugger.md`）
**用途**：专治报错、测试失败和各种意外行为
**工具**：Read, Edit, Bash, Grep, Glob
**专长**：
- 根因分析
- 错误排查
- 测试失败修复
- 最小化修复实现
**什么时候用**：遇到 bug、报错或意外行为的时候。
---
### 7. 数据科学家（`data-scientist.md`）
**用途**：擅长 SQL 查询和数据分析的数据分析专家
**工具**：Bash, Read, Write
**专长**：
- SQL 查询优化
- BigQuery 操作
- 数据分析与可视化
- 统计洞察
**什么时候用**：需要数据分析、SQL 查询或 BigQuery 操作的时候。
---
### 8. 整洁代码审查员（`clean-code-reviewer.md`）
**用途**：按整洁代码原则审查可读性和可维护性
**工具**：Read, Grep, Glob, Bash
**专长**：
- 命名、函数长度和参数数量
- 重复代码和死代码
- 注释质量和意图表达
- 结构清晰优先于炫技
**什么时候用**：想在不谈正确性的前提下，专门做一轮风格和可维护性审查的时候。
---
### 9. 性能优化师（`performance-optimizer.md`）
**用途**：发现并修复性能瓶颈
**工具**：Read, Edit, Bash, Grep, Glob
**专长**：
- 算法复杂度和热点路径
- 内存分配与泄漏
- 缓存与查询优化
- 并发与 I/O 瓶颈
**什么时候用**：代码实测明显变慢、需要针对性优化的时候。
---
## 安装说明
### 方式一：让 Claude 帮你创建（推荐）
描述一下你想要的子代理，让 Claude 来写文件：
```text
Create a project-level subagent that runs tests and fixes failures.
Give it access to Bash, Read, Edit, and Grep.
```
Claude 会生成 `.claude/agents/<名字>.md`，frontmatter 也配好。检查一下生成的文件，然后就能用了。（`/agents` 的交互式创建向导在 v2.1.198 已移除——请让 Claude 来建，或直接编辑文件。）
### 方式二：复制到项目
把代理文件复制到你项目的 `.claude/agents/` 目录：
```bash
# 进入你的项目
cd /path/to/your/project
# 如果 agents 目录不存在就创建
mkdir -p .claude/agents
# 把这个文件夹里的所有代理文件复制过来
cp /path/to/04-subagents/*.md .claude/agents/
# 删掉 README（.claude/agents 里用不着）
rm .claude/agents/README.md
```
### 方式三：复制到用户目录
想让代理在你所有项目里都可用：
```bash
# 创建用户级 agents 目录
mkdir -p ~/.claude/agents
# 复制代理
cp /path/to/04-subagents/code-reviewer.md ~/.claude/agents/
cp /path/to/04-subagents/debugger.md ~/.claude/agents/
# ...按需复制其他代理
```
### 验证
安装完后，列一下目录确认代理被识别了：
```bash
ls .claude/agents/
```
你也可以直接问 Claude 当前会话里有哪些子代理可用，它会告诉你内置的和你自定义的代理都有哪些。

---
## 文件结构
```text
project/
├── .claude/
│   └── agents/
│       ├── code-reviewer.md
│       ├── test-engineer.md
│       ├── documentation-writer.md
│       ├── secure-reviewer.md
│       ├── implementation-agent.md
│       ├── debugger.md
│       ├── data-scientist.md
│       ├── clean-code-reviewer.md
│       └── performance-optimizer.md
└── ...
```
---
## 相关概念
### 相关功能
- **[斜杠命令（Slash Commands）](../01-slash-commands/)** - 用户手动触发的快捷操作
- **[记忆（Memory）](../02-memory/)** - 跨会话的持久上下文
- **[技能（Skills）](../03-skills/)** - 可复用的自动化能力
- **[MCP 协议](../05-mcp/)** - 实时访问外部数据
- **[钩子（Hooks）](../06-hooks/)** - 事件驱动的 shell 命令自动化
- **[插件（Plugins）](../07-plugins/)** - 打包好的扩展套件
### 与其他功能的对比
| 功能 | 用户触发 | 自动触发 | 持久化 | 访问外部 | 上下文隔离 |
|---------|--------------|--------------|-----------|------------------|------------------|
| 斜杠命令 | 是 | 否 | 否 | 否 | 否 |
| 子代理 | 是 | 是 | 否 | 否 | 是 |
| 记忆 | 自动 | 自动 | 是 | 否 | 否 |
| MCP | 自动 | 是 | 否 | 是 | 否 |
| 技能 | 是 | 是 | 否 | 否 | 否 |
### 集成模式
```mermaid
graph TD
    User["用户请求"] --> Main["主代理"]
    Main -->|使用| Memory["记忆<br/>（上下文）"]
    Main -->|查询| MCP["MCP<br/>（实时数据）"]
    Main -->|调用| Skills["技能<br/>（自动工具）"]
    Main -->|委派| Subagents["子代理<br/>（专家团队）"]
    Subagents -->|使用| Memory
    Subagents -->|查询| MCP
    Subagents -->|隔离| Context["干净的<br/>上下文窗口"]
```
---
## 可观测性
> **v2.1.139 新增。**来自子代理的 API 请求会带上两个额外的 HTTP 头，方便把日志和追踪信息关联回派发它的会话：

| 请求头 | 说明 |
|--------|-------------|
| `x-claude-code-agent-id` | 发起请求的子代理的 UUID |
| `x-claude-code-parent-agent-id` | 派发该子代理的代理（主代理，或链路上更高层的子代理）的 UUID |

同样的标识也会出现在 `claude_code.llm_request` 的 OpenTelemetry span 属性上：`claude.code.agent.id` 和 `claude.code.agent.parent_id`。可以用来：
- 把 API 开销归因到具体的子代理类型，而不是笼统算到父会话头上
- 事后重建代理调用的调用链（parent_id 会形成一棵树）
- 对失控的子代理告警（比如某个 `agent.id` 占了会话开销的 50% 以上）
端到端的导出器配置见 [高级功能 → 遥测](../09-advanced-features/README.md) 中的 OpenTelemetry 一节。
---
## 更多资源
- [子代理官方文档](https://code.claude.com/docs/en/sub-agents)
- [CLI 参考](https://code.claude.com/docs/en/cli-reference) —— `--agents` 参数和其他命令行选项
- [插件指南](../07-plugins/) —— 把代理和其他功能打包在一起
- [技能指南](../03-skills/) —— 自动调用的能力
- [记忆指南](../02-memory/) —— 持久上下文
- [钩子指南](../06-hooks/) —— 事件驱动的自动化
---
**最后更新**：2026 年 11 月 14 日
**Claude Code 版本**：2.1.325
**来源**：
- https://code.claude.com/docs/en/sub-agents
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/cli-reference
- https://code.claude.com/docs/en/agent-teams
- https://code.claude.com/docs/en/changelog#2-1-172
- https://code.claude.com/docs/en/changelog
- https://github.com/anthropics/claude-code/releases/tag/v2.1.117
- https://github.com/anthropics/claude-code/releases/tag/v2.1.131
- https://github.com/anthropics/claude-code/releases/tag/v2.1.138
- https://github.com/anthropics/claude-code/releases/tag/v2.1.139
- https://github.com/anthropics/claude-code/releases/tag/v2.1.140
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/interactive-mode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.296
- https://code.claude.com/docs/en/hooks
- https://code.claude.com/docs/en/agent-view
- https://code.claude.com/docs/en/sub-agents#permission-modes
- https://code.claude.com/docs/en/sub-agents#available-tools
- https://code.claude.com/docs/en/mcp
- https://code.claude.com/docs/en/changelog#2-1-302
- https://code.claude.com/docs/en/sub-agents#turn-fork-mode-on-or-off
- https://code.claude.com/docs/en/sub-agents#which-subagents-run-in-the-background
- https://code.claude.com/docs/en/agent-teams#have-teammates-plan-before-implementing
- https://code.claude.com/docs/en/sub-agents#let-claude-wait-for-a-subagent
- https://code.claude.com/docs/en/sub-agents#mcp-server-names-that-contain-a-double-underscore
- https://code.claude.com/docs/en/agent-teams#permissions
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/vs-code#see-a-background-subagents-tool-calls
- https://code.claude.com/docs/en/changelog#2-1-312
- https://code.claude.com/docs/en/agent-teams#assign-and-claim-tasks
- https://code.claude.com/docs/en/best-practices#know-what-subagents-cost
- https://code.claude.com/docs/en/changelog#2-1-316
- https://code.claude.com/docs/en/sub-agents#choose-a-model
- https://code.claude.com/docs/en/errors#a-command-line-deny-rule-cannot-be-handed-to-a-teammate-intact
- https://code.claude.com/docs/en/model-config#effort-level-of-subagents-and-teammates
- https://code.claude.com/docs/en/changelog#2-1-317
- https://code.claude.com/docs/en/changelog#2-1-318
- https://code.claude.com/docs/en/changelog#2-1-325

**兼容模型**：Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Opus 4.8、Claude Haiku 5.5、Claude Haiku 4.5