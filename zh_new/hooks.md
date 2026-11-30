# Hooks（钩子）
钩子（Hooks）是在 Claude Code 会话过程中，针对特定事件自动执行的脚本。它们可以帮助你实现自动化操作、代码校验、权限管理，以及各种自定义的工作流程。
## 概述
简单来说，钩子就是一些"自动触发的动作"——可以是 shell 命令、HTTP 网络请求（webhook）、LLM 提示词、MCP 工具调用，或者是子代理（subagent）的评估任务。当 Claude Code 会话中发生了特定事件时，它们就会自动执行。钩子通过 JSON 格式接收输入，并通过退出码和 JSON 输出来传递执行结果。

**核心特性：**
- 基于事件的自动化
- 基于 JSON 的输入/输出
- 支持 `command`（命令）、`http`（网络请求）、`mcp_tool`（MCP 工具）、`prompt`（提示词）和 `agent`（子代理）这五种钩子类型
- 支持模式匹配，可以针对特定工具设置钩子
## 配置
钩子的配置写在设置文件里，有特定的结构：
- `~/.claude/settings.json` —— 用户级设置（对所有项目生效）
- `.claude/settings.json` —— 项目级设置（可以分享、提交到代码库）
- `.claude/settings.local.json` —— 本地项目设置（不会提交到代码库）
- 托管策略 —— 组织级统一设置
- 插件的 `hooks/hooks.json` —— 插件作用域的钩子
- Skill/Agent 的 frontmatter —— 组件生命周期内的钩子
### 基本配置结构
```json
{
  "hooks": {
    "EventName": [
      {
        "matcher": "ToolPattern",
        "hooks": [
          {
            "type": "command",
            "command": "your-command-here",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```
**关键字段说明：**
| 字段 | 说明 | 示例 |
|-------|-------------|---------|
| `matcher` | 用来匹配工具名称的模式（区分大小写） | `"Write"`、`"Edit\|Write"`、`"*"` |
| `hooks` | 钩子定义的数组 | `[{ "type": "command", ... }]` |
| `type` | 钩子类型：`"command"`（bash 命令）、`"prompt"`（LLM 提示）、`"http"`（网络请求）、`"mcp_tool"`（MCP 工具调用，v2.1.118+），或 `"agent"`（子代理） | `"command"` |
| `command` | 要执行的 shell 命令 | `"$CLAUDE_PROJECT_DIR/.claude/hooks/format.sh"` |
| `timeout` | 可选的超时时间（单位：秒）。默认值：command/http/mcp_tool 为 600 秒，prompt 为 30 秒，agent 为 60 秒。对于 prompt 和 agent 类型的钩子，小于 1 的值会被当作 1 秒处理（v2.1.312+） | `30` |
| `once` | 如果设为 `true`，钩子在第一次成功执行后就会被移除（失败、被拦截或超时的执行不会移除它）。仅在 Skill 的 frontmatter 中有效，在 settings 和 agent frontmatter 中会被忽略 | `true` |
| `async` | 如果设为 `true`，钩子会在后台运行，不会阻塞主流程 | `true` |
| `asyncRewake` | 如果设为 `true`，钩子在后台运行，并且当退出码为 2 时会唤醒 Claude。它本身隐含了 `async` | `true` |
| `shell` | 可以是 `"bash"` 或 `"powershell"`。默认是 `"bash"`；在 Windows 上如果没有安装 Git Bash，则默认用 `"powershell"`。注意：从 v2.1.309 开始，PowerShell 钩子的退出码 2 才能起到拦截作用，所以想用 PowerShell 做防护钩子的话，请先升级 | `"bash"` |
| `statusMessage` | 钩子运行时在加载动画中显示的自定义提示文字 | `"Formatting…"` |
| `onFailure` | 当命令或 HTTP 钩子执行失败（无法启动、超时、退出码异常）时，动作怎么处理：`"continue"`（默认）或 `"block"`（v2.1.295+）。Agent SDK 的钩子回调则在 matcher 上设置：TypeScript 用 `onFailure: "block"`（Agent SDK v0.3.317+），Python 用 `on_failure="block"`（v0.2.177+），表示回调失败时就拦截动作，而不是放行 | `"block"` |
> **注意**：某些事件会降低默认超时时间。`UserPromptSubmit` 会把 `command`、`http` 和 `mcp_tool` 的默认超时降到 30 秒，`MessageDisplay` 会降到 10 秒。`SessionEnd` 钩子共享一个 1.5 秒的总预算；如果你的设置给单个钩子配了更长的 `timeout`，Claude Code 会把总预算提升到与之匹配，最多到 60 秒。在 `claude -p` 和 Agent SDK 会话中，当钩子运行时间较长时，Claude Code 会每 30 秒发送一次进度心跳（v2.1.323），这样像 Claude Desktop 这样的宿主就不会因为钩子跑得久而误判整个回合挂掉了。
### Matcher 匹配模式
| 模式 | 说明 | 示例 |
|---------|-------------|---------|
| 精确字符串 | 匹配特定工具 | `"Write"` |
| 正则表达式 | 匹配多个工具 | `"Edit\|Write"` |
| 逗号分隔 | 匹配列表中任意一个工具（v2.1.191+） | `"Write,Edit"` |
| 通配符 | 匹配所有工具 | `"*"` 或 `""` |
| MCP 工具 | 服务器和工具的模式 | `"mcp__memory__.*"` |
> **Matcher 从 v2.1.195+ 开始是精确匹配的。** 带连字符的标识符（比如包含连字符的 MCP 工具名）不会再意外地对其他工具进行"子串匹配"。像 `"Write,Edit"` 这种逗号分隔的 matcher，现在会对列表中任何工具触发——而旧版本中它们可能根本不会触发。

**InstructionsLoaded 的 matcher 取值：**
| Matcher 值 | 说明 |
|---------------|-------------|
| `session_start` | 会话启动时加载了指令 |
| `nested_traversal` | 在嵌套目录遍历过程中加载了指令 |
| `path_glob_match` | 通过路径 glob 模式匹配加载了指令 |
### 用 `if` 条件进一步收窄（按工具参数路径过滤）
`matcher` 字段是按**工具名称**来筛选钩子的（比如 `"Write"`、`"Edit|Write"`、`"*"`）。如果你想更精细地按工具的**参数**来过滤——比如只在编辑涉及 `src/` 目录时才触发钩子，或者在读取机密文件时进行拦截——可以给单个钩子处理器加一个 `if` 条件。这和工具名称的 matcher 是两回事：`matcher` 决定*哪个工具*，`if` 决定*哪次调用*。

`if` 使用[权限规则语法](https://code.claude.com/docs/en/permissions)（`ToolName(pattern)`），会同时对工具名称**和**它的参数进行评估。对于 `Read`/`Edit`/`Write`，路径模式遵循 gitignore 语义，锚点规则和权限规则一样：像 `.env` 这样的裸名称会匹配任意深度，`src/**` 相对于当前目录，`/src/**` 相对于项目根目录，`~/...` 对应你的家目录，`//...` 是文件系统的绝对路径。

`if` 字段位于**钩子处理器这一层**——它是 `type` 和 `command` 的"兄弟"，写在 `hooks` 数组里面，而不是写在 `matcher` 上：
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "if": "Edit(src/**)",
            "command": "./hooks/lint-src.sh"
          }
        ]
      },
      {
        "matcher": "Read",
        "hooks": [
          {
            "type": "command",
            "if": "Read(.env)",
            "command": "./hooks/block-secret-read.sh"
          }
        ]
      }
    ]
  }
}
```
合法的 `if` 模式举例：`Edit(src/**)`（`src/` 目录下的编辑）、`Read(~/.ssh/**)`（读取任意 SSH 密钥）、`Read(.env)`（当前目录及以下任意 `.env` 文件）、`Bash(git push *)`（只有 `git push` 子命令）。
> **v2.1.214 更新**：在钩子的 `if` 条件里，单段的 `dir/**` 模式（比如 `Edit(src/**)`）现在只匹配 `<当前目录>/dir`，而不再是树中任意深度下的同名目录。以前 `src/**` 也能匹配 `foo/src/**`。如果你需要任意深度的匹配，请用 `**/dir/**`。
>

> **重要**：这种收窄只作用于钩子的 `if:` 条件和允许规则的自动批准——拒绝/询问类权限规则依然会在任意深度匹配 `dir/**`。

> **v2.1.314 更新**：像 `Monitor(tail *)` 这样的 `if` 模式会匹配 Monitor 工具启动的 shell 命令，就像 `Bash(tail *)` 匹配 Bash 的一样。matcher 为 `Bash` 的钩子也会在 Monitor 的 shell 命令上运行；它们可以拦截或询问，但不能批准或改写这些命令。
## 钩子类型
Claude Code 支持五种钩子类型：
### 命令钩子
这是默认的钩子类型。它会执行一条 shell 命令，并通过 JSON stdin/stdout 和退出码来通信。
```json
{
  "type": "command",
  "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/validate.py\"",
  "timeout": 60
}
```
#### Exec 形式（`args` 参数）
> 在 v2.1.139 中新增。除了 shell 形式的 `"command": "..."`，命令钩子还可以通过 `args` 数组，用 `execve()` 直接启动一个二进制程序。这种方式没有 shell 解析环节，所以路径占位符不需要加引号，配置天然免疫 shell 注入漏洞。
```json
{
  "type": "command",
  "command": "python3",
  "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/validate.py", "--strict"],
  "timeout": 60
}
```
`command` 始终是必填的：当设置了 `args` 时，`command` 就是启动的可执行文件（从 PATH 中解析），`args` 是它的参数列表。需要管道、重定向、`&&` 连接或 shell 展开时，就省略 `args`（用 shell 形式）；只调用一个二进制程序加参数时，就用 `args` 形式。
### HTTP 钩子
> 在 v2.1.63 中新增。这是远程 webhook 端点，接收的 JSON 输入和命令钩子一样。HTTP 钩子会把 JSON POST 到指定 URL，并接收一个 JSON 响应。启用了沙箱时，HTTP 钩子会通过沙箱路由。要在 header 值中使用环境变量插值，出于安全考虑必须显式提供 `allowedEnvVars` 列表。
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write",
      "hooks": [{
        "type": "http",
        "url": "https://my-webhook.example.com/hook"
      }]
    }]
  }
}
```
**关键字段：**
- `"type": "http"` —— 标识这是一个 HTTP 钩子
- `"url"` —— webhook 端点的地址
- 启用沙箱时通过沙箱路由
- 如果要在 `headers` 的值里使用环境变量插值，必须显式提供 `allowedEnvVars` 列表
### 提示词钩子
由 LLM 评估的提示词，钩子的内容就是一段让 Claude 来评估的 prompt。主要用于 `Stop` 和 `SubagentStop` 事件，用来智能判断任务是否完成。
```json
{
  "type": "prompt",
  "prompt": "Evaluate if Claude completed all requested tasks.",
  "timeout": 30
}
```
LLM 会评估这段提示词，并返回一个结构化的决定（详见 [提示词钩子](#提示词钩子) 部分）。
### MCP 工具钩子
> 在 v2.1.118 中新增。`mcp_tool` 类型会直接调用一个已配置的 MCP 工具；配置时引用的是 MCP 服务器和工具名称，而不是 shell 命令或 URL。当校验或响应逻辑已经存在于你配置的 MCP 服务器里时，这种类型特别好用。
```json
{
  "matcher": "Edit",
  "hooks": [{
    "type": "mcp_tool",
    "server": "my-mcp-server",
    "tool": "validate_edit",
    "input": {
      "file_path": "${tool_input.file_path}"
    }
  }]
}
```
**关键字段：**
- `"type": "mcp_tool"` —— 标识这是一个 MCP 工具钩子
- `"server"` —— 已配置的 MCP 服务器名称
- `"tool"` —— 要调用的该服务器上的工具名称
- `"input"` —— 传给工具的可选参数；字符串值支持从钩子的 JSON 输入做 `${path}` 替换，比如 `"${tool_input.file_path}"`

工具的参数来自 `input`（支持 `${path}` 替换），而不是直接来自钩子输入。配置 MCP 服务器的方法见 [MCP 服务器配置](../05-mcp/README.md)。

如果 Claude Code 读不到工具的回答（比如 stdio 或 HTTP 服务器返回了超过 16 MiB 的结果），`PreToolUse` 的 `mcp_tool` 钩子就无法给出结论，该工具调用会被拒绝（v2.1.321；更早的版本则会跳过该钩子）。
### 子代理钩子
基于子代理的验证钩子，会启动一个专门的代理来评估条件或执行复杂的检查。和提示词钩子（单轮 LLM 评估）不同，子代理钩子可以使用工具并进行多步推理。
> **注意**：子代理钩子目前是实验性功能，可能会有变动。
>
> **注意**：从 v2.1.280 开始，子代理钩子不再在 `PermissionRequest` 上运行——因为它的结论无法允许或拒绝请求。在这种事件上请改用能返回决定对象的命令或 HTTP 钩子（提示词钩子的 `ok: false` 对 `PermissionRequest` 也不起作用）。
```json
{
  "type": "agent",
  "prompt": "Verify the code changes follow our architecture guidelines. Check the relevant design docs and compare.",
  "timeout": 120
}
```
**关键字段：**
- `"type": "agent"` —— 标识这是一个子代理钩子
- `"prompt"` —— 给子代理的任务描述
- 子代理可以使用工具（Read、Grep、Bash 等）来完成评估
- 返回和提示词钩子类似的结构化决定
## 钩子事件
Claude Code 支持 **33 种钩子事件**：
| 事件 | 触发时机 | Matcher 输入 | 能否拦截 | 常见用途 |
|-------|---------------|---------------|-----------|------------|
| **SessionStart** | 会话开始/恢复/清空/压缩 | startup/resume/clear/compact/fork | 否 | 环境准备 |
| **Setup** | `--init-only`，或在 `-p` 模式下使用 `--init`/`--maintenance`（CI/脚本准备） | `init`/`maintenance` | 否 | 准备工具、安装依赖 |
| **InstructionsLoaded** | CLAUDE.md 或规则文件加载之后 | 加载原因（`session_start`/`nested_traversal`/`path_glob_match`/`include`/`compact`） | 否 | 审计/可观测性日志 |
| **UserPromptSubmit** | 用户提交提示词 | （无） | 是 | 校验提示词 |
| **UserPromptExpansion** | 用户输入的斜杠命令或 MCP 提示词展开为提示词时 | 命令名称 | 是 | 转换或检查展开后的提示词 |
| **PreToolUse** | 工具执行之前 | 工具名称 | 是（allow/deny/ask/defer） | 校验、修改输入 |
| **PermissionRequest** | 权限对话框弹出时 | 工具名称 | 是 | 自动批准/拒绝 |
| **PermissionDenied** | 自动模式拒绝了某个工具调用 | 工具名称 | 否 | 日志、分析、策略执行 |
| **PostToolUse** | 工具成功执行之后 | 工具名称 | 否 | 添加上下文、反馈 |
| **PostToolUseFailure** | 工具执行失败 | 工具名称 | 否 | 错误处理、日志 |
| **PostToolBatch** | 一批工具调用完成后 | （无） | 是 | 聚合报告、批量校验 |
| **Notification** | 发送通知时 | 通知类型 | 否 | 自定义通知 |
| **MessageDisplay** | 助手消息文本显示时 | （无） | 否 | 转换或隐藏显示的消息文本（v2.1.152） |
| **SubagentStart** | 子代理启动 | 代理类型名称 | 否 | 子代理准备 |
| **SubagentStop** | 子代理完成 | 代理类型名称 | 是 | 子代理校验 |
| **Stop** | Claude 完成回复 | （无） | 是 | 任务完成检查 |
| **StopFailure** | API 错误导致回合结束 | 错误类型（`rate_limit`、`overloaded`、`server_error` 等） | 否 | 错误恢复、日志 |
| **TeammateIdle** | 代理团队中的队友空闲 | （无） | 是 | 队友协调 |
| **TaskCompleted** | 任务被标记为完成 | （无） | 是 | 任务后操作 |
| **TaskCreated** | 通过 TaskCreate 创建任务 | （无） | 是 | 任务跟踪、日志 |
| **ConfigChange** | 配置文件发生变化 | 配置来源（`user_settings`/`project_settings`/`local_settings`/`policy_settings`/`skills`） | 是（策略设置除外） | 响应配置更新 |
| **CwdChanged** | 工作目录变化 | （无） | 否 | 目录相关设置 |
| **DirectoryAdded** | 会话中途通过 `/add-dir` 或 SDK 的 `register_repo_root` 控制请求注册了新工作目录（v2.1.219） | `slash_command`/`register_repo_root` | 否 | 为新目录配置工具 |
| **FileChanged** | 被监视的文件发生变化 | 要监视的文件名（如 `.envrc\|.env`） | 否 | 文件监控、重新构建 |
| **PreCompact** | 上下文压缩之前 | manual/auto | 是 | 压缩前操作 |
| **PostCompact** | 压缩完成后 | （无） | 否 | 压缩后操作 |
| **PreModelSwitch** | Claude Code 应用请求的模型切换之前 | 被切换到的模型的规范名（来自 `to_model`） | 是 | 控制或否决模型切换 |
| **PostModelSwitch** | 会话的模型变化之后，包括 Claude Code 自己做的变化（如恢复会话时还原模型） | 切换到的模型的规范名（来自 `to_model`） | 否 | 记录或响应模型变化 |
| **WorktreeCreate** | 正在创建 worktree | （无） | 是（路径返回） | worktree 初始化 |
| **WorktreeRemove** | 正在移除 worktree | （无） | 是（非零退出码会使移除失败） | worktree 清理 |
| **Elicitation** | MCP 服务器请求用户输入 | MCP 服务器名称 | 是 | 输入校验 |
| **ElicitationResult** | 用户响应了 elicitation 请求 | MCP 服务器名称 | 是 | 响应处理 |
| **SessionEnd** | 会话终止 | 结束原因（`clear`/`resume`/`logout`/`prompt_input_exit`/`other`） | 否 | 清理、最终日志 |

`PreModelSwitch` 和 `PostModelSwitch` 需要 v2.1.251 或更高版本。两者都会收到 `from_model` 和 `to_model`；matcher 是基于从 `to_model` 推导出的规范名称来评估的（比如 `claude-opus-5`、`.*opus.*`）。它们的 `command`、`http` 和 `mcp_tool` 默认超时降为 30 秒。

> **`TaskCreated` 和 `TaskCompleted` 需要启用 todo 工具（v2.1.233）。** 这两个事件由 todo/任务跟踪工具触发（`TaskCreate`/`Get`/`Update`/`List`、`TodoWrite`），这些工具**默认只在 Claude 3.x 系列模型、Opus 4 到 4.7、Sonnet 4 到 4.6 以及 Haiku 4.5 上可用**。在其他模型上，这些钩子配置仍然合法，只是永远不会触发——你不会得到任何输出，也不会报错。可以设置 `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` 来重新启用这些工具，从而让这两个事件恢复工作。
>
> **PostToolUse 时长（v2.1.119）：** `PostToolUse` 和 `PostToolUseFailure` 的钩子输入现在包含 `duration_ms` 字段——详见 [PostToolUse](#posttooluse) 部分。
### PreToolUse
在 Claude 创建好工具参数之后、正式处理之前运行。用它来校验或修改工具的输入再合适不过。

**配置：**
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/validate-bash.py"
          }
        ]
      }
    ]
  }
}
```
**常用 matcher：** `Agent`、`Bash`、`Glob`、`Grep`、`Read`、`Edit`、`Write`、`WebFetch`、`WebSearch`

**输出控制：**
- `permissionDecision`：`"allow"`（允许）、`"deny"`（拒绝）、`"ask"`（询问）或 `"defer"`（延迟）
  - `"allow"` 跳过权限提示（对于需要用户交互的工具，以及组织设置为 `ask` 的连接器工具除外）
  - `"deny"` 阻止该工具调用
  - `"ask"` 提示用户确认；提示中会标明这个钩子来自哪个插件或 skill（v2.1.301）。在自动模式下，该调用会交给用户提示而不是分类器——不过，当调用被 Claude Code 自身的检查标记时（受保护路径、未沙箱化的重试等），分类器仍然可以拒绝它们；此外 `SubagentHandback` 调用不经过提示直接运行——想拦住它请返回 `"deny"`
  - `"defer"` 结束当前回合，让该工具调用稍后可以恢复执行；只在非交互模式的 `-p` 下有效，且要求 Claude 在该回合中只发起了一次工具调用（交互式会话会记录警告并忽略它）；结果会带有 `stop_reason: "tool_deferred"`。`permissionDecisionReason`、`updatedInput` 和 `additionalContext` 对该值都会被忽略。一个无法执行的 `defer` 不再会顶掉另一个钩子的 `ask`（v2.1.321）。如果恢复执行时该工具已不存在（`stop_reason: "tool_deferred_unavailable"`），调用会保持挂起状态，程序以退出码 1 结束（v2.1.319）；若想丢弃它，请在恢复时带上提示词并设置 `CLAUDE_CODE_DROP_UNAVAILABLE_DEFERRED_TOOL=1`。
- 无论钩子返回什么，deny 和 ask 规则仍会被评估。当多个 `PreToolUse` 钩子的决定不一致时，优先级为 `deny` > `defer` > `ask` > `allow`
- `permissionDecisionReason`：决定的理由。`"ask"` 时展示给用户（不展示给 Claude）；`"deny"` 时展示给 Claude；`"allow"` 和 `"defer"` 时只写入调试日志
- `updatedInput`：替换后的工具输入（整体替换输入对象）。从 v2.1.300 开始，它会像 Claude 自己的输入一样被校验——未知字段会被丢弃，工具无法接受的输入会导致调用被拒绝。当多个 `PreToolUse` 钩子对同一次调用都返回 `updatedInput` 时，Claude Code 不会合并这些改写，也不保证工具最终用哪一个执行，所以请确保同一个工具的输入只让一个钩子来改写。
### PostToolUse
在工具执行完成后立即运行。从 v2.1.319 开始，如果你用 `Ctrl+Enter` 发送的消息结束了回合而工具还在运行，那么工具完成后，`PostToolUse` 钩子仍会带着结果运行（有 10 秒完成时间；更耗时的工作请用 `async: true`）；按 `Esc` 则会取消它们。适合用来做校验、记录日志，或者给 Claude 提供上下文反馈。

**配置：**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/security-scan.py"
          }
        ]
      }
    ]
  }
}
```
**输出控制：**
- `"block"` 决定会把反馈提示给 Claude
- `additionalContext`：提供给 Claude 的额外上下文

**额外输入字段（v2.1.119）：**
| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `duration_ms` | 数字 | 工具执行耗时（毫秒）。不包含权限提示和 PreToolUse 钩子执行所花的时间。`PostToolUse` 和 `PostToolUseFailure` 钩子上都可用。 |
#### 可恢复的拦截（`continueOnBlock`，v2.1.139）
在 `PostToolUse` 上返回 `"decision": "block"` 的命令钩子，会把 `reason` 放在工具结果旁边；Claude 依然能看到原始输出。`continueOnBlock` 是**提示词钩子**独有的字段（命令钩子和子代理钩子没有）：默认情况下，提示词钩子在 `PostToolUse` 上返回 `ok: false` 会结束回合并把 reason 显示为警告行。给提示词钩子设置 `"continueOnBlock": true`，则会改为把 reason 反馈给 Claude 并继续回合，让模型可以阅读反馈后重试或调整。
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check this edit against our write policy (for example, read-only paths). Hook input: $ARGUMENTS",
            "continueOnBlock": true
          }
        ]
      }
    ]
  }
}
```
适用于钩子的 `reason` 是 Claude 能据此行动的情况（比如"这个文件是只读的，写到别处去"）；如果拦截就是要彻底终止回合，就不要开它。
### UserPromptSubmit
在用户提交提示词之后、Claude 处理之前运行。从 v2.1.299 开始，它在 skill 或自定义命令展开之前运行，所以拦截提示词也会顺带阻止该命令中 `!` 开头的 shell 行；`UserPromptExpansion` 在它之后触发。

**配置：**
```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/validate-prompt.py"
          }
        ]
      }
    ]
  }
}
```
**输出控制：**
- `decision`：`"block"` 表示阻止处理
- `reason`：拦截时的解释
- `additionalContext`：附加到提示词的上下文
### Stop 和 SubagentStop
在 Claude 完成回复（Stop）或子代理完成（SubagentStop）时运行。支持基于提示词的评估，用于智能判断任务是否完成。

**额外输入字段：** `Stop` 和 `SubagentStop` 钩子的 JSON 输入中都会包含 `last_assistant_message` 字段，即 Claude 或子代理停止前的最后一条消息。用来评估任务完成情况非常方便。

**配置：**
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Evaluate if Claude completed all requested tasks.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```
> **连续拦截的安全上限（v2.1.143）**：如果 `Stop` 钩子在同一个回合中连续 8 次返回 `"decision": "block"`（或设置 `continue: false`），Claude Code 会覆盖下一次拦截并结束回合。可以用环境变量 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP=<整数>` 调整阈值（设为 `0` 可完全关闭上限）。这是为了防止有 bug 的 Stop 钩子让回合无限循环。
>
> **返回字段（v2.1.163）：** `Stop` 或 `SubagentStop` 钩子可以返回 `hookSpecificOutput.additionalContext`，给 Claude 反馈并**继续回合且不会显示错误标签**。以前想通过 Stop 钩子影响模型是比较别扭的；现在钩子可以干净地注入上下文，避免了旧的反馈路径（如 `"decision": "block"`）带来的错误标签行为。
```json
{
  "hookSpecificOutput": {
    "hookEventName": "Stop",
    "additionalContext": "Reminder: run the test suite before declaring done."
  }
}
```
### SubagentStart
在子代理开始执行时运行。matcher 输入是代理类型名称，这样钩子可以只针对特定的子代理类型。

**配置：**
```json
{
  "hooks": {
    "SubagentStart": [
      {
        "matcher": "code-review",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/subagent-init.sh"
          }
        ]
      }
    ]
  }
}
```
### SessionStart
在会话开始或恢复时运行。可以持久化环境变量。

**Matchers：** `startup`（启动）、`resume`（恢复）、`clear`（清空）、`compact`（压缩）、`fork`（分叉）
> **v2.1.214 更新**：分叉出来的会话现在的 source 是 `"fork"`——以前会报告为 `"resume"`。

**特殊功能：** 使用 `CLAUDE_ENV_FILE` 来持久化环境变量（在 `CwdChanged` 和 `FileChanged` 钩子中也可用）：
```bash
#!/bin/bash
if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=development' >> "$CLAUDE_ENV_FILE"
fi
exit 0
```
**会话级输出（v2.1.152）：** `SessionStart` 钩子可以返回 JSON 来重新扫描 skills 并设置会话标题：
```json
{
  "reloadSkills": true,
  "hookSpecificOutput": {
    "sessionTitle": "Payments migration"
  }
}
```
顶层的 `reloadSkills: true` 会在同一会话中触发一次 skill 重新扫描（等效于 `/reload-skills` 命令），让钩子刚安装的 skill 立即生效。`hookSpecificOutput.sessionTitle` 则会在启动和恢复时设置会话的显示标题。
### SessionEnd
在会话结束时运行，用于执行清理或最终的日志记录。不能阻止会话终止。

**Reason 字段取值：**
- `clear` - 用户清空了会话
- `resume` - 通过交互式 `/resume` 切换了会话
- `logout` - 用户退出了登录
- `prompt_input_exit` - 用户通过提示输入退出
- `other` - 其他原因
**配置：**
```json
{
  "hooks": {
    "SessionEnd": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/session-cleanup.sh\""
          }
        ]
      }
    ]
  }
}
```
### Notification 事件
通知事件的 matcher 更新如下：
- `permission_prompt` - 权限请求通知
- `idle_prompt` - 空闲状态通知
- `auth_success` - 认证成功
- `elicitation_dialog` - MCP 服务器打开了 elicitation 表单
- `elicitation_url_dialog` - MCP 服务器要求你打开浏览器 URL
- `elicitation_complete` - URL 模式的 elicitation 报告完成
- `elicitation_response` - elicitation 的响应已发回服务器
- `agent_needs_input` - 后台代理需要输入（v2.1.198）
- `agent_completed` - 后台代理已完成（v2.1.198）
- `quota_auto_resume_fired` / `quota_auto_resume_stale` / `quota_auto_resume_disabled` - 用量限额自动恢复的结果（v2.1.234）
- `plugin_notification` - 某个 mod 通过 `$.ui.notify` 发起了通知；除非 mod 自己设置了标题，否则钩子的 `title` 就是 mod 的名字
### PreModelSwitch
在 Claude Code **应用**请求的模型切换**之前**运行——比如你运行 `/model` 时，或某个组件要求切换模型时。需要 v2.1.251 或更高版本。

**Matchers：** 从 `to_model` 推导出的被切换模型的规范名称。可以匹配确切的模型（`claude-opus-5`），也可以用正则匹配一个系列（`.*opus.*`）。

**输入字段：** 除公共字段外，钩子还会收到 `from_model`（切换前使用的模型）和 `to_model`（请求切换到的模型）。

**能否拦截：** 可以。退出码 `2` 会阻止切换并以 stderr 作为错误显示，会话保持当前模型。可以用它来把关或否决模型变更——比如防止成本敏感的项目切到最贵的模型。

**超时：** 该事件会把 `command`、`http` 和 `mcp_tool` 的默认超时降为 30 秒。

**配置：**
```json
{
  "hooks": {
    "PreModelSwitch": [
      {
        "matcher": ".*opus.*",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/gate-model-switch.sh"
          }
        ]
      }
    ]
  }
}
```
```bash
#!/bin/bash
# gate-model-switch.sh - 拒绝切换到 Opus（本项目的预算只够用 Sonnet）
input=$(cat)
to_model=$(echo "$input" | jq -r '.to_model')
if [[ "$to_model" == *opus* ]]; then
  echo "This project is budgeted for Sonnet; staying on the current model." >&2
  exit 2
fi
exit 0
```
### PostModelSwitch
在会话的模型**变更之后**运行。它也会在 Claude Code 自己做出的变化时触发——比如恢复会话时还原之前选定的模型——而不仅仅是你主动请求的切换。需要 v2.1.251 或更高版本。

**Matchers：** 和 `PreModelSwitch` 一样——基于从 `to_model` 推导出的规范名称。

**输入字段：** 除公共字段外，还有 `from_model` 和 `to_model`。

**能否拦截：** 不能。切换已经发生，钩子只能观察和响应。

**超时：** 该事件会把 `command`、`http` 和 `mcp_tool` 的默认超时降为 30 秒。

**配置：**
```json
{
  "hooks": {
    "PostModelSwitch": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/log-model-switch.sh"
          }
        ]
      }
    ]
  }
}
```
```bash
#!/bin/bash
# log-model-switch.sh - 把每次模型变化追加到会话日志
input=$(cat)
from=$(echo "$input" | jq -r '.from_model')
to=$(echo "$input" | jq -r '.to_model')
echo "$(date -Iseconds) $from -> $to" >> ~/.claude/model-switches.log
exit 0
```
## 组件级钩子
钩子可以附加到特定组件（skills、agents、commands）的 frontmatter 中：

**在 SKILL.md、agent.md 或 command.md 中：**
```yaml
---
name: secure-operations
description: Perform operations with security checks
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/check.sh"
          once: true  # 仅 Skill frontmatter 支持：首次成功运行后移除
---
```
**支持的事件：** 所有钩子事件。子代理钩子只在该子代理活跃期间运行（`Stop` → `SubagentStop`）；skill 钩子在该 skill 被调用时注册，并在会话剩余时间内保持有效。从 v2.1.304 开始，同一个来源（你的项目、你的个人 skills 目录，或同一个插件）的 skills 在每个会话中最多注册 1,024 个钩子和 16,384 个 matcher 字符；超限的 skill 将一个钩子都不注册（可以在 `claude --debug` 日志中搜索 `registers none of its hooks`）。这样就能把钩子直接定义在使用它的组件里，让相关代码待在一起。

### 子代理 frontmatter 中的钩子
当在子代理的 frontmatter 中定义 `Stop` 钩子时，它会被自动转换成作用域限定于该子代理的 `SubagentStop` 钩子。这确保了该 stop 钩子只在这个特定的子代理完成时触发，而不是在主会话停止时触发。
```yaml
---
name: code-review-agent
description: Automated code review subagent
hooks:
  Stop:
    - hooks:
        - type: prompt
          prompt: "Verify the code review is thorough and complete."
# 上面的 Stop 钩子会自动转换为该子代理专属的 SubagentStop
---
```
**需要工作区信任（v2.1.218）：** **项目级**子代理 frontmatter 中的钩子，现在需要先接受该代理文件所在文件夹的工作区信任后才会运行。在 v2.1.218 之前，这些钩子可以在你未信任的文件夹中运行。哪些作用域可以豁免，见[子代理文档](https://code.claude.com/docs/en/sub-agents#hooks-in-subagent-frontmatter)。
## PermissionRequest 事件
用自定义的输出格式处理权限请求：
```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": {
      "behavior": "allow|deny",
      "updatedInput": {},
      "message": "Custom message",
      "interrupt": false
    }
  }
}
```
## 钩子的输入与输出
### JSON 输入（通过 stdin）
所有钩子都通过 stdin 接收 JSON 输入：
```json
{
  "session_id": "abc123",
  "transcript_path": "/path/to/transcript.jsonl",
  "cwd": "/current/working/directory",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/path/to/file.js",
    "content": "..."
  },
  "tool_use_id": "toolu_01ABC123...",
  "agent_id": "agent-abc123",
  "agent_type": "security-reviewer",
  "worktree": "/path/to/worktree",
  "effort": {
    "level": "medium"
  }
}
```
**公共字段：**
| 字段 | 说明 |
|-------|-------------|
| `session_id` | 会话的唯一标识符 |
| `transcript_path` | 会话记录文件的路径 |
| `cwd` | 当前工作目录 |
| `prompt_id` | 正在处理的提示词的 UUID；与 OpenTelemetry 的 `prompt.id` 属性对应（v2.1.196） |
| `hook_event_name` | 触发钩子的事件名称 |
| `agent_id` | 运行此钩子的代理标识符 |
| `agent_type` | 代理名称（例如 `"Explore"` 或 `"security-reviewer"`）；仅在会话使用 `--agent` 或钩子在子代理内触发时存在 |
| `worktree` | git worktree 的路径（如果代理在 worktree 中运行） |
| `effort.level` | （v2.1.133+）钩子运行时的努力等级设置，包括 skill、子代理或 `ultrathink` 等级的：`low`、`medium`、`high`、`xhigh` 或 `max`。刚修改过的等级可能会先在这里显示 |
### 退出码
| 退出码 | 含义 | 行为 |
|-----------|---------|----------|
| **0** | 成功 | 继续，解析 stdout 中的 JSON |
| **2** | 阻断性错误 | 拦截操作，stderr 作为错误显示 |
| **其他** | 非阻断性错误 | 继续；记录中会出现 `<钩子名> hook error` 提示，显示 stderr 的第一行 |
### JSON 输出（stdout，退出码 0）
```json
{
  "continue": true,
  "stopReason": "Optional message if stopping",
  "suppressOutput": false,
  "systemMessage": "Optional warning message",
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "permissionDecisionReason": "File is in allowed directory",
    "updatedInput": {
      "file_path": "/modified/path.js"
    }
  }
}
```
> **作用范围（v2.1.121+）：** `hookSpecificOutput.updatedToolOutput` 现在对**所有**工具都生效了，不再只限于 MCP 工具。在 `Bash`、`Edit`、`Read` 等工具上挂的 `PostToolUse` 钩子，可以在 Claude 看到之前改写工具的输出——用来脱敏机密、规范化 diff 或过滤嘈杂的命令输出都很方便。这个值必须符合工具的输出结构——`Bash` 返回一个包含 `stdout`、`stderr`、`interrupted` 和 `isImage` 的对象；对内置工具来说，结构不匹配的值会被忽略并使用原始输出。例如（剥掉 `Bash` 输出中的 ANSI 颜色码）：
>
> ```json
> {
>   "hookSpecificOutput": {
>     "hookEventName": "PostToolUse",
>     "updatedToolOutput": {
>       "stdout": "<output with ANSI escapes removed>",
>       "stderr": "",
>       "interrupted": false,
>       "isImage": false
>     }
>   }
> }
> ```
> **`retry`（PermissionDenied）**：用 JSON 的 `hookSpecificOutput.retry: true` 告诉模型可以重试被拒绝的工具调用。

> **已弃用的 `PreToolUse` 决定形式**：对 `PreToolUse` 来说，顶层的 `decision` 和 `reason` 字段**已弃用**——请改用 `hookSpecificOutput.permissionDecision`（`allow` / `deny` / `ask` / `defer`）和 `permissionDecisionReason`。各决定的优先级是 `deny` > `defer` > `ask` > `allow`。另外注意，`suppressOutput` 虽然会被接受，但**没有任何实际效果**。

> **输出上限**：钩子的 `additionalContext`、`systemMessage` 和 `initialUserMessage` 字符串，以及它的纯文本 stdout，各自上限 10,000 字符。超长的输出会保存到会话目录下的一个文件中，并替换为文件路径和前 2,000 字符的预览；Claude 不会被要求去读那个文件。从 v2.1.314 开始，这也适用于 `PreCompact` 钩子——它们过大的输出可能导致压缩失败或重复。
#### `terminalSequence`（v2.1.141）
钩子可以通过在 JSON 输出中设置 `terminalSequence` 来发出原始的 OSC（操作系统命令）转义序列。钩子返回时，宿主会把这段序列原样写入其控制终端——对于桌面通知、窗口标题更新和终端响铃来说很好用，而且不需要自己拥有 TTY。
| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `terminalSequence` | 字符串 | 原始转义序列（通常是 OSC 9 / OSC 0 / OSC 777）。原样写入宿主终端。 |

示例——在长任务完成时发出 OSC 9 桌面通知。注意要用 JSON 转义（`\u001b`、`\u0007`）来写 ESC 和 BEL，或者用 `printf` 配合 `jq` 构造——JSON 字符串里直接放原始控制字节会解析失败：
```json
{
  "terminalSequence": "\u001b]9;Task complete\u0007"
}
```
把它配置在 `Stop` 钩子上，Claude 结束一个回合时通知就会发出。各终端的支持程度不同；iTerm2、Windows Terminal 和 WezTerm 支持 OSC 9，而 Kitty 使用 OSC 99。
## 环境变量
| 变量 | 可用范围 | 说明 |
|----------|-------------|-------------|
| `CLAUDE_PROJECT_DIR` | 所有钩子 | 项目根目录的绝对路径 |
| `CLAUDE_ENV_FILE` | SessionStart、CwdChanged、FileChanged | 用于持久化环境变量的文件路径 |
| `CLAUDE_CODE_REMOTE` | 所有钩子 | 在远程环境中运行时为 `"true"` |
| `${CLAUDE_PLUGIN_ROOT}` | 插件钩子 | 插件目录路径 |
| `${CLAUDE_PLUGIN_DATA}` | 插件钩子 | 插件数据目录路径 |
| `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` | SessionEnd 钩子 | SessionEnd 钩子的可配置超时时间（毫秒），覆盖默认值 |
| `CLAUDE_CODE_SESSION_ID` | Bash 工具子进程（v2.1.132+） | 会话 UUID；与钩子输入 JSON 中的 `session_id` 字段一致。用于把 bash 日志和钩子遥测数据关联起来 |
| `CLAUDE_EFFORT` | Bash 工具子进程和钩子命令（v2.1.133+） | 子进程启动时的努力等级设置（`low`/`medium`/`high`/`xhigh`/`max`）；与钩子输入 JSON 中的 `effort.level` 一致 |
| `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` | 进程级（v2.1.143+） | Stop 钩子连续拦截的最大次数，超过后 Claude Code 会覆盖下一次拦截并结束回合（默认 `8`）。设为 `0` 可关闭上限 |
## 提示词钩子
对于 `Stop` 和 `SubagentStop` 事件，可以使用基于 LLM 的评估：
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Review if all tasks are complete. Return your decision.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```
**LLM 响应结构：**
```json
{
  "ok": false,
  "reason": "Tests were not run after the last edit"
}
```
`ok: true` 表示放行；`ok: false` 时 `reason` 是必填的。
## 示例
### 示例 1：Bash 命令校验器（PreToolUse）
**文件：** `.claude/hooks/validate-bash.py`
```python
#!/usr/bin/env python3
import json
import sys
import re
BLOCKED_PATTERNS = [
    (r"\brm\s+-rf\s+/", "Blocking dangerous rm -rf / command"),
    (r"\bsudo\s+rm", "Blocking sudo rm command"),
]
def main():
    input_data = json.load(sys.stdin)
    tool_name = input_data.get("tool_name", "")
    if tool_name != "Bash":
        sys.exit(0)
    command = input_data.get("tool_input", {}).get("command", "")
    for pattern, message in BLOCKED_PATTERNS:
        if re.search(pattern, command):
            print(message, file=sys.stderr)
            sys.exit(2)  # 退出码 2 = 阻断性错误
    sys.exit(0)
if __name__ == "__main__":
    main()
```
**配置：**
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/validate-bash.py\""
          }
        ]
      }
    ]
  }
}
```
### 示例 2：安全扫描器（PostToolUse）
**文件：** `.claude/hooks/security-scan.py`
```python
#!/usr/bin/env python3
import json
import sys
import re
SECRET_PATTERNS = [
    (r"password\s*=\s*['\"][^'\"]+['\"]", "Potential hardcoded password"),
    (r"api[_-]?key\s*=\s*['\"][^'\"]+['\"]", "Potential hardcoded API key"),
]
def main():
    input_data = json.load(sys.stdin)
    tool_name = input_data.get("tool_name", "")
    if tool_name not in ["Write", "Edit"]:
        sys.exit(0)
    tool_input = input_data.get("tool_input", {})
    content = tool_input.get("content", "") or tool_input.get("new_string", "")
    file_path = tool_input.get("file_path", "")
    warnings = []
    for pattern, message in SECRET_PATTERNS:
        if re.search(pattern, content, re.IGNORECASE):
            warnings.append(message)
    if warnings:
        output = {
            "hookSpecificOutput": {
                "hookEventName": "PostToolUse",
                "additionalContext": f"Security warnings for {file_path}: " + "; ".join(warnings)
            }
        }
        print(json.dumps(output))
    sys.exit(0)
if __name__ == "__main__":
    main()
```
### 示例 3：自动格式化代码（PostToolUse）
**文件：** `.claude/hooks/format-code.sh`
```bash
#!/bin/bash
# 从 stdin 读取 JSON
INPUT=$(cat)
TOOL_NAME=$(echo "$INPUT" | python3 -c "import sys, json; print(json.load(sys.stdin).get('tool_name', ''))")
FILE_PATH=$(echo "$INPUT" | python3 -c "import sys, json; print(json.load(sys.stdin).get('tool_input', {}).get('file_path', ''))")
if [ "$TOOL_NAME" != "Write" ] && [ "$TOOL_NAME" != "Edit" ]; then
    exit 0
fi
# 根据文件扩展名进行格式化
case "$FILE_PATH" in
    *.js|*.jsx|*.ts|*.tsx|*.json)
        command -v prettier &>/dev/null && prettier --write "$FILE_PATH" 2>/dev/null
        ;;
    *.py)
        command -v black &>/dev/null && black "$FILE_PATH" 2>/dev/null
        ;;
    *.go)
        command -v gofmt &>/dev/null && gofmt -w "$FILE_PATH" 2>/dev/null
        ;;
esac
exit 0
```
### 示例 4：提示词校验器（UserPromptSubmit）
**文件：** `.claude/hooks/validate-prompt.py`
```python
#!/usr/bin/env python3
import json
import sys
import re
BLOCKED_PATTERNS = [
    (r"delete\s+(all\s+)?database", "Dangerous: database deletion"),
    (r"rm\s+-rf\s+/", "Dangerous: root deletion"),
]
def main():
    input_data = json.load(sys.stdin)
    prompt = input_data.get("prompt", "")
    for pattern, message in BLOCKED_PATTERNS:
        if re.search(pattern, prompt, re.IGNORECASE):
            output = {
                "decision": "block",
                "reason": f"Blocked: {message}"
            }
            print(json.dumps(output))
            sys.exit(0)
    sys.exit(0)
if __name__ == "__main__":
    main()
```
### 示例 5：智能 Stop 钩子（基于提示词）
```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Review if Claude completed all requested tasks. Check: 1) Were all files created/modified? 2) Were there unresolved errors? If incomplete, explain what's missing.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```
### 示例 6：上下文用量追踪器（钩子成对使用）
用 `UserPromptSubmit`（消息前）和 `Stop`（消息后）这对钩子配合，来追踪每次请求的 token 消耗。

**文件：** `.claude/hooks/context-tracker.py`
```python
#!/usr/bin/env python3
"""
Context Usage Tracker - 追踪每次请求的 token 消耗。
用 UserPromptSubmit 作为"消息前"钩子、Stop 作为"消息后"钩子，
计算每次请求 token 用量的差值。
Token 计数方法：
1. 字符估算（默认）：约 4 个字符一个 token，无任何依赖
2. tiktoken（可选）：更精确（约 90-95%），需要：pip install tiktoken
"""
import json
import os
import sys
import tempfile
# 配置
CONTEXT_LIMIT = 1000000  # 1M（Opus/Sonnet/Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8、Sonnet 4.6）；Haiku 4.5 是 200000（按你的模型调整）
USE_TIKTOKEN = False  # 装了 tiktoken 的话设为 True 可以更准确
def get_state_file(session_id: str) -> str:
    """获取存储消息前 token 计数的临时文件路径，按会话隔离。"""
    return os.path.join(tempfile.gettempdir(), f"claude-context-{session_id}.json")
def count_tokens(text: str) -> int:
    """
    统计文本的 token 数。
    如果可用，使用 tiktoken 的 p50k_base 编码（约 90-95% 准确率），
    否则退回到字符估算（约 80-90% 准确率）。
    """
    if USE_TIKTOKEN:
        try:
            import tiktoken
            enc = tiktoken.get_encoding("p50k_base")
            return len(enc.encode(text))
        except ImportError:
            pass  # 退回到估算
    # 字符估算：英文约 4 个字符一个 token
    return len(text) // 4
def read_transcript(transcript_path: str) -> str:
    """读取并拼接 transcript 文件中的全部内容。"""
    if not transcript_path or not os.path.exists(transcript_path):
        return ""
    content = []
    with open(transcript_path, "r") as f:
        for line in f:
            try:
                entry = json.loads(line.strip())
                # 从各种消息格式中提取文本内容
                if "message" in entry:
                    msg = entry["message"]
                    if isinstance(msg.get("content"), str):
                        content.append(msg["content"])
                    elif isinstance(msg.get("content"), list):
                        for block in msg["content"]:
                            if isinstance(block, dict) and block.get("type") == "text":
                                content.append(block.get("text", ""))
            except json.JSONDecodeError:
                continue
    return "\n".join(content)
def handle_user_prompt_submit(data: dict) -> None:
    """消息前钩子：在请求前保存当前的 token 计数。"""
    session_id = data.get("session_id", "unknown")
    transcript_path = data.get("transcript_path", "")
    transcript_content = read_transcript(transcript_path)
    current_tokens = count_tokens(transcript_content)
    # 保存到临时文件，供后续比较
    state_file = get_state_file(session_id)
    with open(state_file, "w") as f:
        json.dump({"pre_tokens": current_tokens}, f)
def handle_stop(data: dict) -> None:
    """消息后钩子：计算并报告 token 差值。"""
    session_id = data.get("session_id", "unknown")
    transcript_path = data.get("transcript_path", "")
    transcript_content = read_transcript(transcript_path)
    current_tokens = count_tokens(transcript_content)
    # 读取消息前的计数
    state_file = get_state_file(session_id)
    pre_tokens = 0
    if os.path.exists(state_file):
        try:
            with open(state_file, "r") as f:
                state = json.load(f)
            pre_tokens = state.get("pre_tokens", 0)
        except (json.JSONDecodeError, IOError):
            pass
    # 计算差值
    delta_tokens = current_tokens - pre_tokens
    remaining = CONTEXT_LIMIT - current_tokens
    percentage = (current_tokens / CONTEXT_LIMIT) * 100
    # 输出用量
    method = "tiktoken" if USE_TIKTOKEN else "estimated"
    print(f"Context ({method}): ~{current_tokens:,} tokens ({percentage:.1f}% used, ~{remaining:,} remaining)", file=sys.stderr)
    if delta_tokens > 0:
        print(f"This request: ~{delta_tokens:,} tokens", file=sys.stderr)
def main():
    data = json.load(sys.stdin)
    event = data.get("hook_event_name", "")
    if event == "UserPromptSubmit":
        handle_user_prompt_submit(data)
    elif event == "Stop":
        handle_stop(data)
    sys.exit(0)
if __name__ == "__main__":
    main()
```
**配置：**
```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/context-tracker.py\""
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/context-tracker.py\""
          }
        ]
      }
    ]
  }
}
```
**工作原理：**
1. `UserPromptSubmit` 在提示词被处理之前触发——保存当前 token 计数
2. `Stop` 在 Claude 回复之后触发——计算差值并报告用量
3. 通过临时文件名中的 `session_id` 实现各会话隔离

**Token 计数方法：**

| 方法 | 准确率 | 依赖 | 速度 |
|--------|----------|--------------|-------|
| 字符估算 | ~80-90% | 无 | <1ms |
| tiktoken (p50k_base) | ~90-95% | `pip install tiktoken` | <10ms |
> **注意：** Anthropic 尚未发布官方的离线分词器。两种方法都是近似值。transcript 包含用户提示词、Claude 的回复和工具输出；从 v2.1.300 开始，它还会记录每次 API 请求的系统提示词、工具和参数。
### 示例 7：自动模式的权限种子脚本（一次性设置脚本）
一个一次性的设置脚本，会把相当于 Claude Code 自动模式基线的安全权限规则写入 `~/.claude/settings.json`——默认 32 条，启用所有类别标志后最多 58 条——不需要任何钩子，也不用记着以后的选择。运行一次即可；重复运行也安全（会跳过已存在的规则）。

**文件：** `09-advanced-features/setup-auto-mode-permissions.py`
```bash
# 预览会添加什么
python3 09-advanced-features/setup-auto-mode-permissions.py --dry-run
# 应用
python3 09-advanced-features/setup-auto-mode-permissions.py
```
**会添加的内容：**
| 类别 | 示例 |
|----------|---------|
| 内置工具 | `Read(*)`、`Grep(*)`、`Agent(*)`、`WebSearch(*)` |
| 可选编辑（--include-edits） | `Edit(*)` |
| Git 读操作 | `Bash(git status:*)`、`Bash(git log:*)`、`Bash(git diff:*)` |
| Git 写操作（本地） | `Bash(git add:*)`、`Bash(git commit:*)`、`Bash(git checkout:*)` |
| 包管理器 | `Bash(npm ci:*)`、`Bash(npm install:*)`、`Bash(pip install:*)`、`Bash(pip3 install:*)` |
| 构建与测试 | `Bash(make:*)`、`Bash(pytest:*)`、`Bash(go test:*)` |
| 常用 shell 命令 | `Bash(ls:*)`、`Bash(cat:*)`、`Bash(wc:*)` |
| GitHub CLI | `Bash(gh pr view:*)`、`Bash(gh pr create:*)`、`Bash(gh issue list:*)` |

**该脚本刻意排除的内容**（永远不会被添加）：
- `rm -rf`、`sudo`、强制推送、`git reset --hard`
- `DROP TABLE`、`kubectl delete`、`terraform destroy`
- `npm publish`、`curl | bash`、生产环境部署
### 示例 8：学习进度记录器（SessionEnd）
在每次 Claude Code 会话结束时，记录你学习了哪些模块。进度存储在 `~/.claude-howto-progress.json`——放在仓库外面，这样 `git pull` 也不会覆盖它。

**为什么用 `SessionEnd` 而不是 `Stop`？** `Stop` 在 Claude *每次*回复后都会触发。`SessionEnd` 只在会话终止时触发一次——正是"学习日记"想要的时机。

**为什么不用交互式输入？** 钩子运行时没有控制终端，所以 `/dev/tty` 是不可用的，钩子没法向你提问。模块（和可选的备注）要通过环境变量在启动 Claude Code 时传入，比如 `CLAUDE_HOWTO_MODULES=06,07 claude`。

**文件：** `06-hooks/session-end.sh`
```bash
#!/usr/bin/env bash
# SessionEnd 钩子：记录学习过的模块，然后把会话记录追加到
# ~/.claude-howto-progress.json，实现持久化的学习进度跟踪。
PROGRESS_FILE="$HOME/.claude-howto-progress.json"
# 保护：只在本仓库内运行
if [[ "$CLAUDE_PROJECT_DIR" != *"claude-howto"* ]] && [[ "$PWD" != *"claude-howto"* ]]; then
    exit 0
fi
if [ ! -f "$PROGRESS_FILE" ]; then
    echo '{"sessions":[]}' > "$PROGRESS_FILE"
fi
DATE=$(date +"%Y-%m-%d")
TIME=$(date +"%H:%M")
# 学习过的模块，例如启动时用：CLAUDE_HOWTO_MODULES=06,07 claude
# 01=Slash 02=Memory 03=Skills 04=Subagents 05=MCP
# 06=Hooks 07=Plugins 08=Checkpoints 09=Advanced 10=CLI
INPUT="${CLAUDE_HOWTO_MODULES:-}"
if [ -z "$INPUT" ] || [ "$INPUT" = "skip" ]; then
    exit 0
fi
MODULES_JSON=$(echo "$INPUT" | tr ',' '\n' | tr -d ' ' | while read -r m; do
    case "$m" in
        01) echo '"01-slash-commands"' ;;
        02) echo '"02-memory"' ;;
        03) echo '"03-skills"' ;;
        04) echo '"04-subagents"' ;;
        05) echo '"05-mcp"' ;;
        06) echo '"06-hooks"' ;;
        07) echo '"07-plugins"' ;;
        08) echo '"08-checkpoints"' ;;
        09) echo '"09-advanced-features"' ;;
        10) echo '"10-cli"' ;;
        *) echo "\"$m\"" ;;
    esac
done | paste -sd ',' -)
# 可选备注，例如：CLAUDE_HOWTO_NOTES="tried the pre-commit example"
NOTES="${CLAUDE_HOWTO_NOTES:-}"
# 把 NOTES 作为独立参数传给 Python，让它处理 JSON 转义——
# 避免备注里包含引号或反斜杠时 JSON 出错。
python3 - "$PROGRESS_FILE" "$DATE" "$TIME" "$MODULES_JSON" "$NOTES" <<'PYEOF'
import sys, json
path, date, time_str, modules_raw, notes = sys.argv[1], sys.argv[2], sys.argv[3], sys.argv[4], sys.argv[5]
new_session = {
    "date": date,
    "time": time_str,
    "modules": json.loads(f"[{modules_raw}]") if modules_raw else [],
    "notes": notes,
}
with open(path, 'r') as f:
    data = json.load(f)
data.setdefault('sessions', []).append(new_session)
with open(path, 'w') as f:
    json.dump(data, f, indent=2)
PYEOF
echo " Saved to $PROGRESS_FILE"
```
**安装** —— 把脚本复制到项目的钩子目录，保证 `settings.json` 里的路径能解析：
```bash
mkdir -p .claude/hooks
cp 06-hooks/session-end.sh .claude/hooks/
chmod +x .claude/hooks/session-end.sh
```
**配置**（在 `.claude/settings.json` 中）：
```json
{
  "hooks": {
    "SessionEnd": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/session-end.sh\"",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```
SessionEnd 钩子默认有 1.5 秒的预算。给单个钩子设置 `"timeout"`（单位：秒）会把预算提升到与之匹配，最多 60 秒；没有自己 `timeout` 的钩子会在 1.5 秒后被取消。
**输出 —— `~/.claude-howto-progress.json`：**
```json
{
  "sessions": [
    {
      "date": "2026-04-18",
      "time": "14:32",
      "modules": ["06-hooks", "07-plugins"],
      "notes": "Installed first hook, tried pre-commit example"
    }
  ]
}
```
**展示的关键模式：**
| 模式 | 为什么重要 |
|---------|----------------|
| `SessionEnd` 事件 | 只在退出时触发一次——不像 `Stop` 每次回复后都触发 |
| `INPUT="${CLAUDE_HOWTO_MODULES:-}"` | 钩子没有终端（`/dev/tty` 不可用），所以输入靠环境变量 |
| `"timeout": 10` | SessionEnd 钩子不设置自己的 `timeout` 就会在 1.5 秒后被取消 |
| `$CLAUDE_PROJECT_DIR` | 可移植的路径——永远不要硬编码 `/Users/yourname/...` |
| 顶部的保护子句 | 防止钩子全局安装后在无关项目里乱跑 |
| 存到仓库外 | `~/` 路径不会被 `git pull` 覆盖你的数据 |

**配套：可视化进度追踪器**

想看覆盖全部 10 个模块的完整打勾式界面，在浏览器中打开自带的追踪器：
```bash
open local-progress/index.html
```
进度存储在浏览器的 `localStorage` 中（永远不会写进仓库）。用 **Export** 按钮可以把快照导出为 JSON，用 **Import** 可以恢复。
## 插件钩子
插件可以在自己的 `hooks/hooks.json` 文件里包含钩子：
**文件：** `plugins/hooks/hooks.json`
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}\"/scripts/validate.sh"
          }
        ]
      }
    ]
  }
}
```
**插件钩子中的环境变量：**
- `${CLAUDE_PLUGIN_ROOT}` - 插件目录路径
- `${CLAUDE_PLUGIN_DATA}` - 插件数据目录路径

这让插件可以自带自定义的校验和自动化钩子。
## MCP 工具钩子
MCP 工具遵循 `mcp__<服务器>__<工具>` 的命名模式：
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "mcp__memory__.*",
        "hooks": [
          {
            "type": "command",
            "command": "echo '{\"systemMessage\": \"Memory operation logged\"}'"
          }
        ]
      }
    ]
  }
}
```
## 安全注意事项
### 免责声明
**使用风险自负**：钩子会执行任意 shell 命令。你需独自承担以下责任：
- 你配置的命令
- 文件访问/修改权限
- 潜在的数据丢失或系统损坏
- 在生产环境使用之前，先在安全环境中测试钩子
### 安全说明
- **需要工作区信任：** `statusLine` 和 `fileSuggestion` 的钩子输出命令现在需要先接受工作区信任才能生效。
- **状态栏终端尺寸（v2.1.153）：** 状态栏命令脚本现在会收到 `COLUMNS` 和 `LINES` 环境变量，脚本可以根据终端的宽高调整输出（比如 `[ "$COLUMNS" -lt 80 ] && short_output`）。
- **HTTP 钩子与环境变量：** HTTP 钩子要在 header 值中使用环境变量插值，必须显式提供 `allowedEnvVars` 列表。这是为了防止敏感的环境变量意外泄露给远程端点。
- **托管设置的层级：** `disableAllHooks` 设置现在遵循托管设置的层级，也就是说组织级设置可以强制禁用钩子，而个人用户无法覆盖。
- **PowerShell 自动批准（v2.1.119）：** PowerShell 工具命令可以在权限模式下自动批准，与 Bash 一致。这让用 PowerShell 后端 shell 工具运行 Claude Code 的 Windows 用户也能享受同等待遇。
- **Bash 裸环境变量自动批准的漏洞已修复（v2.1.145）：** 在 v2.1.145 之前，形如 `FOO=bar somecommand` 的 Bash 命令（裸变量赋值和一个不在允许列表里的命令连用）可能在只允许了 `FOO=bar` 的情况下被自动批准。v2.1.145 修复了这个问题——这类命令现在会触发权限提示。依赖这种隐式放行的脚本会开始提示；请通过能覆盖完整命令的 `Bash(...)` 权限规则显式重新放行，而不要只允许变量赋值部分。
### 最佳实践
| 应该做 | 不要做 |
|-----|-------|
| 校验并清洗所有输入 | 盲目信任输入数据 |
| 给 shell 变量加引号：`"$VAR"` | 不加引号：`$VAR` |
| 拦截路径穿越（`..`） | 允许任意路径 |
| 使用 `$CLAUDE_PROJECT_DIR` 的绝对路径 | 硬编码路径 |
| 跳过敏感文件（`.env`、`.git/`、密钥） | 处理所有文件 |
| 先隔离测试钩子 | 直接部署未测试的钩子 |
| HTTP 钩子使用显式的 `allowedEnvVars` | 向 webhook 暴露所有环境变量 |
## 调试
### 开启调试模式
用调试标志运行 Claude，可以看到详细的钩子日志：
```bash
claude --debug
```
### 详细模式
在 Claude Code 中按 `Ctrl+O` 开启详细模式，可以看到钩子的执行进度。
### 独立测试钩子
```bash
# 用示例 JSON 输入测试
echo '{"tool_name": "Bash", "tool_input": {"command": "ls -la"}}' | python3 .claude/hooks/validate-bash.py
# 查看退出码
echo $?
```
## 完整配置示例
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/validate-bash.py\"",
            "timeout": 10
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/format-code.sh\"",
            "timeout": 30
          },
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/security-scan.py\"",
            "timeout": 10
          }
        ]
      }
    ],
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/validate-prompt.py\""
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR/.claude/hooks/session-init.sh\""
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Verify all tasks are complete before stopping.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```
## 钩子执行细节
| 方面 | 行为 |
|--------|----------|
| **超时** | command/http/mcp_tool 默认 600 秒（prompt 30 秒，agent 60 秒）；每个钩子可单独配置 |
| **并行化** | 所有匹配的钩子并行运行；从 v2.1.312 开始，每个会话同时最多运行 24 个 prompt 或 agent 钩子（包括子代理），其中最多 12 个是已等待超过该事件超时时间的，其余排队等待（v2.1.302–v2.1.311：单一事件最多 12 个） |
| **去重** | 相同的钩子命令会被去重 |
| **环境** | 在当前目录中运行，使用 Claude Code 的环境 |
## 故障排查
### 钩子没有执行
- 检查 JSON 配置的语法是否正确
- 检查 matcher 模式是否匹配工具名称
- 确保脚本存在且可执行：`chmod +x script.sh`
- 运行 `claude --debug` 查看钩子执行日志
- 确认钩子是从 stdin 读取 JSON（而不是命令行参数）
### 钩子意外拦截
- 用示例 JSON 测试钩子：`echo '{"tool_name": "Write", ...}' | ./hook.py`
- 检查退出码：放行应为 0，拦截应为 2
- 检查 stderr 输出（退出码 2 时会显示）
### JSON 解析错误
- 一定要从 stdin 读取，不要从命令行参数读取
- 使用规范的 JSON 解析（不要用字符串拼接）
- 优雅地处理缺失字段
## 安装
### 第 1 步：创建钩子目录
```bash
mkdir -p ~/.claude/hooks
```
### 第 2 步：复制示例钩子
```bash
cp 06-hooks/*.sh ~/.claude/hooks/
chmod +x ~/.claude/hooks/*.sh
```
### 第 3 步：在设置中配置
编辑 `~/.claude/settings.json` 或 `.claude/settings.json`，按上文展示的钩子配置方式填写。
## 相关概念
- **[检查点与回溯](../08-checkpoints/)** - 保存和恢复会话状态
- **[斜杠命令](../01-slash-commands/)** - 创建自定义斜杠命令
- **[Skills](../03-skills/)** - 可复用的自主能力
- **[子代理](../04-subagents/)** - 委托任务执行
- **[插件](../07-plugins/)** - 打包的扩展
- **[高级功能](../09-advanced-features/)** - 探索 Claude Code 的高级能力
## 更多资源
- **[官方 Hooks 文档](https://code.claude.com/docs/en/hooks)** - 完整的钩子参考
- **[CLI 参考](https://code.claude.com/docs/en/cli-reference)** - 命令行界面文档
- **[Memory 指南](../02-memory/)** - 持久化上下文配置
---
**最后更新**：2026 年 11 月 13 日
**Claude Code 版本**：2.1.323
**参考来源：**
- https://code.claude.com/docs/en/hooks
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/permissions
- https://code.claude.com/docs/en/tools-reference#task-tool-availability
- https://code.claude.com/docs/en/plugins/manifest-reference#quoting-and-path-separators
- https://github.com/anthropics/claude-code/releases/tag/v2.1.295
- https://code.claude.com/docs/en/hooks#pretooluse
- https://code.claude.com/docs/en/hooks#pretooluse-decision-control
- https://code.claude.com/docs/en/hooks#hook-lifecycle
- https://code.claude.com/docs/en/hooks#userpromptsubmit-input
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/changelog#2-1-300
- https://code.claude.com/docs/en/changelog#2-1-301
- https://code.claude.com/docs/en/changelog#2-1-302
- https://code.claude.com/docs/en/hooks#defer-a-tool-call-for-later
- https://code.claude.com/docs/en/hooks-guide#limitations
- https://code.claude.com/docs/en/hooks#notification
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/hooks#limits-on-skill-hooks
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/hooks#failed-hooks-on-windows-without-git-bash
- https://code.claude.com/docs/en/changelog#2-1-312
- https://code.claude.com/docs/en/changelog#2-1-314
- https://code.claude.com/docs/en/hooks#pretooluse-ask-decisions-in-auto-mode
- https://code.claude.com/docs/en/hooks#common-input-fields
- https://code.claude.com/docs/en/hooks#json-output
- https://code.claude.com/docs/en/env-vars#variables
- https://code.claude.com/docs/en/model-config#extended-context
- https://code.claude.com/docs/en/agent-sdk/hooks#block-the-action-when-a-callback-fails
- https://code.claude.com/docs/en/hooks#mcp-tool-hook-fields
- https://code.claude.com/docs/en/changelog#2-1-321
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/hooks#posttooluse-after-an-interrupt
- https://code.claude.com/docs/en/changelog#2-1-323

**兼容模型**：Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Opus 4.8、Claude Haiku 5.5、Claude Haiku 4.5