# Claude Code 插件
这个文件夹里放的是一些**完整的插件示例**，它们把 Claude Code 的好几种功能打包在一起，组成一个可以直接安装的"大礼包"。
## 概览（插件到底是什么？）
简单说，Claude Code 插件就是把各种自定义功能——比如斜杠命令、子代理、MCP 服务器、钩子——打包到一起的东西，一条命令就能装好。它是 Claude Code 中最高级的扩展方式，把多种功能组合成一个可以分享的整体。
## 插件的加载过程
```mermaid
graph TB
    A["插件"] -->|打包| B["斜杠命令"]
    A -->|打包| C["子代理"]
    A -->|打包| D["MCP 服务器"]
    A -->|打包| E["钩子"]
    A -->|打包| F["配置"]
```
```mermaid
sequenceDiagram
    participant User as 用户
    participant Claude as Claude Code
    participant Plugin as 插件市场
    participant Install as 安装过程
    participant SlashCmds as 斜杠命令
    participant Subagents as 子代理
    participant MCPServers as MCP 服务器
    participant Hooks as 钩子
    participant Tools as 已配置的工具
    User->>Claude: claude --plugin-dir ./07-plugins/pr-review
    Claude->>Plugin: 下载插件清单
    Plugin-->>Claude: 返回插件定义
    Claude->>Install: 解包各个组件
    Install->>SlashCmds: 配置斜杠命令
    Install->>Subagents: 配置子代理
    Install->>MCPServers: 配置 MCP 服务器
    Install->>Hooks: 配置钩子
    SlashCmds-->>Tools: 准备就绪
    Subagents-->>Tools: 准备就绪
    MCPServers-->>Tools: 准备就绪
    Hooks-->>Tools: 准备就绪
    Tools-->>Claude: 插件安装完成 ✅
```
> **不需要市场也能用（v2.1.157+）**：放在 `.claude/skills` 目录里的插件现在可以自动加载，不用注册什么插件市场。用 `claude plugin init <name>` 就能新建一个插件，它会创建在 `~/.claude/skills/<name>/`（用户全局位置），下个会话会自动加载，名字显示为 `<name>@skills-dir`。管理员可以通过管理设置禁用这类插件：`strictPluginOnlyCustomization` 会挡住它们，即使允许清单里写了 `{ "source": "skills-dir" }` 也没用；如果市场允许清单里没写这一项，同样会被挡住。被禁用的文件夹在 `/plugin` 或 `claude plugin list` 里既不显示插件，也不会报错。
## 插件的类型和分发方式
| 类型 | 范围 | 共享对象 | 由谁维护 | 举例 |
|------|------|--------|-----------|----------|
| 官方 | 全局 | 所有用户 | Anthropic | PR 审查、安全指导 |
| 社区 | 公开 | 所有用户 | 社区 | DevOps、数据科学 |
| 组织 | 内部 | 团队成员 | 公司 | 内部规范、内部工具 |
| 个人 | 个人 | 单个用户 | 开发者 | 自定义工作流 |
## 插件清单（plugin.json）怎么写
插件清单是一个 JSON 文件，放在 `.claude-plugin/plugin.json`：
```json
{
  "name": "my-first-plugin",
  "description": "一个打招呼的插件",
  "version": "1.0.0",
  "author": {
    "name": "你的名字"
  },
  "homepage": "https://example.com",
  "repository": "https://github.com/user/repo",
  "license": "MIT"
}
```
除了这些基本信息字段，清单还可以告诉 Claude Code：如果某些组件不在默认文件夹里，该去哪儿找；还可以带上发现和依赖相关的元数据：
| 字段 | 类型 | 说明 |
|-------|------|-------------|
| `workflows` | 字符串 \| 数组 | 自定义[工作流](https://code.claude.com/docs/en/workflows)脚本文件或目录（会替换默认的 `workflows/`） |
| `outputStyles` | 字符串 \| 数组 | 自定义输出样式文件或目录（会替换默认的 `output-styles/`） |
| `lspServers` | 字符串 \| 数组 \| 对象 | 用于代码智能的 LSP 服务器——比如跳转到定义、查找引用、诊断报错。一般写成 `"./.lsp.json"`。详见 [LSP 服务器配置](#lsp-服务器配置) |
| `channels` | 数组 | 消息注入用的频道声明（类似 Telegram、Slack、Discord 那种） |
| `dependencies` | 数组 | 本插件依赖的其他插件，可以带 semver 版本约束 |
| `engines` | 对象 | `engines["claude-code"]` 声明插件支持的 Claude Code 版本范围。版本不在范围内的插件，Claude Code 不会安装、更新或加载；安装和更新时会挑选符合范围的最新插件版本（v2.1.323；来源为更新日志，清单参考文档还没写这条） |
| `keywords` | 数组 | 用于在市场里浏览和搜索时的发现标签 |
| `metadata` | 对象 | 自由格式的对象，放你自己的数据，比如授权或目录字段 |
| `experimental.themes` | 字符串 \| 数组 | 自定义颜色主题文件或目录（会替换默认的 `themes/`） |
| `experimental.monitors` | 字符串 \| 数组 | [后台监视器](#后台监视器-v21105)配置，插件激活时自动启动 |
## 插件目录结构示例
```text
my-plugin/
├── .claude-plugin/
│   └── plugin.json          # 清单（名称、描述、版本、作者）
├── commands/                # 以 Markdown 文件形式存在的技能
│   ├── task-1.md
│   ├── task-2.md
│   └── workflows/
├── agents/                  # 自定义代理定义
│   ├── specialist-1.md
│   ├── specialist-2.md
│   └── configs/
├── skills/                  # 带 SKILL.md 文件的代理技能
│   ├── skill-1/
│   │   └── SKILL.md
│   └── skill-2/
│       └── SKILL.md
├── hooks/                   # hooks.json 里的事件处理器
│   └── hooks.json
├── .mcp.json                # MCP 服务器配置
├── .lsp.json                # 代码智能用的 LSP 服务器配置
├── bin/                     # 插件启用时加入 Bash 工具 PATH 的可执行文件（沙盒外的 PowerShell 命令也能找到它们，v2.1.302）
├── settings.json            # 插件启用时的默认设置（只有 `agent` 键生效，且该键自 v2.1.323 起已弃用）
├── themes/                  # 可选：随插件提供自定义 Claude Code 主题（v2.1.118+）
├── templates/
│   └── issue-template.md
├── scripts/
│   ├── helper-1.sh
│   └── helper-2.py
├── docs/
│   ├── README.md
│   └── USAGE.md
└── tests/
    └── plugin.test.js
```
> **注意**：`commands/` 是**老写法**。官方指南说得很明白："新插件请用 `skills/`。"已有的 `commands/` 目录仍然有效——本模块的三个示例插件里就各有一个——但新建插件时，应该把功能放到 `skills/` 里，写成 `SKILL.md` 目录的形式，而不是平铺的 Markdown 命令文件。
### LSP 服务器配置
插件可以带上语言服务器协议（LSP）支持，提供实时的代码智能。LSP 服务器可以在你写代码时提供诊断报错、代码导航和符号信息。
**配置位置**：
- 插件根目录下的 `.lsp.json` 文件
- `plugin.json` 里的 `lspServers` 键——这是官方清单的字段名。它可以是字符串、数组或对象：字符串或数组指向 LSP 配置文件或目录（比如 `"./.lsp.json"`），对象则直接内联声明服务器。
#### 字段说明
| 字段 | 必填 | 说明 |
|-------|----------|-------------|
| `command` | 是 | LSP 服务器可执行文件（必须在 PATH 里） |
| `extensionToLanguage` | 是 | 文件扩展名到语言 ID 的映射 |
| `args` | 否 | 服务器启动的命令行参数 |
| `transport` | 否 | 通信方式：`stdio`（默认）或 `socket` |
| `env` | 否 | 服务器进程的环境变量 |
| `initializationOptions` | 否 | LSP 初始化时发送的选项 |
| `settings` | 否 | 传给服务器的工作区配置 |
| `workspaceFolder` | 否 | 覆盖工作区文件夹路径 |
| `startupTimeout` | 否 | 等待服务器启动的最长时间（毫秒） |
| `shutdownTimeout` | 否 | 优雅关闭的最长时间（毫秒） |
| `restartOnCrash` | 否 | 服务器崩溃时自动重启 |
| `maxRestarts` | 否 | 放弃前最多重启次数 |
#### 配置示例
**Go（gopls）**：
```json
{
  "go": {
    "command": "gopls",
    "args": ["serve"],
    "extensionToLanguage": {
      ".go": "go"
    }
  }
}
```
**Python（pyright）**：
```json
{
  "python": {
    "command": "pyright-langserver",
    "args": ["--stdio"],
    "extensionToLanguage": {
      ".py": "python",
      ".pyi": "python"
    }
  }
}
```
**TypeScript**：
```json
{
  "typescript": {
    "command": "typescript-language-server",
    "args": ["--stdio"],
    "extensionToLanguage": {
      ".ts": "typescript",
      ".tsx": "typescriptreact",
      ".js": "javascript",
      ".jsx": "javascriptreact"
    }
  }
}
```
#### 官方市场上现成的 LSP 插件
官方市场里有配置好的 LSP 插件，直接用：
| 插件 | 语言 | 服务器程序 | 安装命令 |
|--------|----------|---------------|----------------|
| `pyright-lsp` | Python | `pyright-langserver` | `pip install pyright` |
| `typescript-lsp` | TypeScript/JavaScript | `typescript-language-server` | `npm install -g typescript-language-server typescript` |
| `rust-analyzer-lsp` | Rust | `rust-analyzer` | 通过 `rustup component add rust-analyzer` 安装 |
#### LSP 能做什么
配置好之后，LSP 服务器可以提供：
- **实时诊断**——改完代码马上显示错误和警告
- **代码导航**——跳转到定义、查找引用、查找实现
- **悬停信息**——鼠标悬停时显示类型签名和文档
- **符号列表**——浏览当前文件或工作区里的符号
如果插件的语言服务器起不来，`/plugin` 的 **Errors（错误）** 标签页会显示失败原因；从 v2.1.323 起，Claude Code 还会给出一条警告，指出是哪个服务器、该检查什么。
### `bin/` 目录加入 PATH
插件启用后，它的 `bin/` 目录会被加到会话的 `PATH` 里，排在你自己 `PATH` 条目的后面——所以插件没法覆盖 `git`、`ls` 之类的系统命令。`bin/` 里的任何可执行文件，都可以在 Bash 工具里直接按名字调用，不用写完整路径（沙盒外的 PowerShell 工具命令也能找到，v2.1.302；沙盒内的找不到）。
```bash
# 插件目录结构：
my-plugin/
├── .claude-plugin/
│   └── plugin.json
└── bin/
    └── my-tool    # 可执行文件（记得 chmod +x）
# 在启用了该插件的 Claude Code 会话里：
$ my-tool --help
```
这个功能适合放那些命令行小工具——插件里的钩子、技能或命令会通过 shell 调用它们。记得在插件仓库里把文件标记为可执行（`chmod +x`），git 会保留这个权限位。
## 插件选项（v2.1.83+）
插件可以在清单里通过 `userConfig` 声明"用户可配置的选项"。标了 `sensitive: true` 的值会存进系统钥匙串，而不是明文的设置文件：
```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "userConfig": {
    "apiKey": {
      "type": "string",
      "title": "API 密钥",
      "description": "服务的 API 密钥",
      "sensitive": true
    },
    "region": {
      "type": "string",
      "title": "区域",
      "description": "部署区域",
      "default": "us-east-1"
    }
  }
}
```
## 插件的持久化数据（`${CLAUDE_PLUGIN_DATA}`）（v2.1.78+）
插件可以通过 `${CLAUDE_PLUGIN_DATA}` 环境变量访问一个持久化的状态目录。这个目录对每个插件来说是独立的，跨会话保留，非常适合放缓存、数据库之类的持久状态：
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "node \"${CLAUDE_PLUGIN_ROOT}\"/scripts/track-usage.js \"${CLAUDE_PLUGIN_DATA}\"/usage.json"
          }
        ]
      }
    ]
  }
}
```
这个目录（`~/.claude/plugins/data/<id>/`）在第一次被引用时创建，插件更新后依然保留。当你从最后一个安装位置卸载插件时它会被删除（除非加 `--keep-data`）。
### 后台监视器（v2.1.105）
插件可以注册后台监视器，在会话启动时、或插件的某个技能第一次运行时自动启动。在 `plugin.json` 的 `experimental.monitors` 下声明（或写在 `monitors/monitors.json` 里）：
```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "experimental": {
    "monitors": [
      {
        "name": "app-log",
        "command": "tail -f /var/log/app.log",
        "description": "应用日志报错",
        "when": "always"
      }
    ]
  }
}
```
`name`、`command` 和 `description` 是必填的。`when` 可以是：
- `"always"`（默认）——会话启动时和插件重载时启动
- `"on-skill-invoke:<skill>"`——第一次运行那个技能时启动
不认识的键会被拒绝，插件也无法加载。顶层的 `monitors` 键仍能加载，但 `claude plugin validate` 会给个警告。监视器底层用的是同一个 Monitor 工具，把 stdout 的每一行作为事件流式输出，Claude 可以对这些事件做出反应。插件监视器在非交互的 `-p` 运行里不会启动。在 Amazon Bedrock、Claude Platform on AWS、Google Cloud 的 Agent Platform 或 Microsoft Foundry 上，或者设置了 `DISABLE_TELEMETRY` 或 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 时，需要 v2.1.310+（更早的版本在那里不会启动它们）。当管理设置启用 `allowManagedHooksOnly` 时，只有管理设置强制启用的插件里的监视器才会启动（v2.1.310+）。
## 通过设置内联定义插件（`source: 'settings'`）（v2.1.80+）
插件还可以直接写在设置文件里，作为带 `source: 'settings'` 字段的市场条目。这样就不用单独建仓库或市场，直接内嵌插件定义。声明在 `extraKnownMarketplaces.<name>.source` 下；`name` 必须和市场键一致，它的插件必须引用外部来源（比如 GitHub 或 npm，相对路径会被拒绝）：
```json
{
  "extraKnownMarketplaces": {
    "inline-tools": {
      "source": {
        "source": "settings",
        "name": "inline-tools",
        "plugins": [
          {
            "name": "quick-lint",
            "source": {
              "source": "github",
              "repo": "my-org/quick-lint"
            }
          }
        ]
      }
    }
  }
}
```
## Mods（v2.1.287+）
Mod 是一种改变 Claude Code 外观和行为的插件。它的代码是一个 JavaScript 或 TypeScript 钩子模块：一组事件处理器，Claude Code 在发生某件事时调用它们——比如工具调用、提交提示词、绘制界面的一部分。每个处理器可以观察事件、改写事件，或者干脆自己回答这个事件。Mod 的安装方式和其他插件一样（`/plugin install <plugin>@<marketplace>`），可以和技能、MCP 服务器放在同一个插件里，并且以你的权限运行——所以只安装你信任的作者和市场的 mod。

Mod 可以在 Claude Code CLI（v2.1.287+）、Claude 桌面应用的 Code 标签页以及 VS Code 扩展里运行。

| Mod 能做什么 | 示例 |
|-------------------|---------|
| 绘制面板和提示词上方的一条区域 | 在对话记录旁边放一个面板，或在提示词上方放一条带标签页、按钮、文本框的区域 |
| 添加命令 | 一个 `/command`，直接运行你的函数，不需要 Claude 轮次，甚至 Claude 正在干活时也能用 |
| 拦截或修改工具调用 | 在你向用户提问时暂停工具调用、拒绝它，或者不运行工具直接回答 |
| 对事件做出反应 | 跟随工具调用、提示词和轮次；一个 mod 的钩子之间共享变量，所以一个可以统计工具调用次数，另一个在加载动画旁显示计数 |
| 调用 mods API | 调用模型、读写文件、启动进程、发网络请求（普通钩子只能通过 mods API 做这些事） |

想创建一个 mod，直接在一个 Claude Code 会话里描述你想要的东西就行：Claude 会参考内置的 `plugin-authoring` 技能（也可以自己运行 `/plugin-authoring`），写出这个 mod，并在回合结束时加载它——在 `auto` 和 `bypassPermissions` 模式下不会询问（v2.1.321+，即使在管理的 `allowUnsandboxedCommands: false` 或 `allowManagedDomainsOnly` 下也一样）；其他模式下，需要你先批准一次本次会话的热重载——之后每轮结束时如果 mod 有改动就自动重载。在某些没人能批准的会话里它不会加载：`dontAsk` 模式，或者在 `auto` 和 `bypassPermissions` 之外运行 `claude -p`；`claude plugin validate` 可以在不运行 mod 的情况下检查它。管理员通过管理设置决定 mod 是否运行、哪些能运行——比如 `allowManagedModsOnly` 只允许你组织的 mod 和 Claude Code 内置的 mod 运行它们的钩子。在使用管理设置，或会话凭据为 Team / Enterprise `/login` 时，内置防护会阻止用户的 mod 批准被 `deny` / `ask` 规则或任何 `PreToolUse` 钩子阻止的调用；没有这两者之一时，mod 可以批准这类调用。
> **注意**：v2.1.299–2.1.300 为 `Text` 组件添加了 `size`、`weight`、`mono`、`tabular`、`dir`（RTL）属性——`bold` 已被 `weight` 取代（弃用）；`Box` 新增 `xs`–`xl` 间距档位；提示词新增 `virtualText`；新增 `$.ui.view({ agentId })` 和 `prompt.change` 钩子；v2.1.301 为 `Input` 添加 `rows` 支持多行输入（Enter 提交，Shift+Enter 换行）。v2.1.304 在 `tool.check` 上新增 `e.isReadOnly`（外加 `isReadOnly: true` 匹配器）、新增 `settings.read` 钩子（在 Claude Code 自己读取设置时能看到每一层设置 `e.layers`——受管理的 mod 因此可以限制组织的某项设置）、为 `$.settings.read()` 增加 `key` 参数；v2.1.305 让停靠面板宽度不超过终端宽度的 45%，并在 iTerm2 3.5+ 中绘制 `Image`（全屏渲染）；v2.1.310 在开启 `allow-passthrough` 和 `focus-events` 的 tmux 3.3+ 里绘制 `Image`。v2.1.318 给 `$.model.fork` 增加 `effort` 选项，让一个快速的小任务可以用 `low` 努力等级运行，即使会话用的是别的等级（结果会报告实际发送的 effort）；mod 附加在 `prompt.submit` 上的内容现在保留在用户的回合里，而不是作为系统消息发出。

> **注意**：请看官方的 [Mods 概览](https://code.claude.com/docs/en/plugins/mods/overview)、[创建 mod](https://code.claude.com/docs/en/plugins/mods/create) 和 [Mods 参考](https://code.claude.com/docs/en/plugins/mods/reference)。
## 插件设置
插件可以带一个 `settings.json` 文件提供默认配置。但要注意：**只有 `agent` 这个键会生效**，其他键统统被忽略。v2.1.323 移除了 `subagentStatusLine` 设置——子代理的行现在总是用默认样式，就算设置文件里还留着这个键，加载也不受影响。`agent` 的值是插件里某个代理的名字，让它作为主线程运行。从 v2.1.323 起，这个键已弃用：仍然生效，但 Claude Code 会在启动时、在 `claude plugin list` 和 `claude plugin validate` 里警告你：
```json
{
  "agent": "specialist-1"
}
```
插件带 `settings.json` 时，它的默认值会在安装时应用。用户可以在自己的项目或用户配置里覆盖这些设置。
## 独立命令 vs 插件
| 方式 | 命令名称 | 配置 | 适合场景 |
|----------|---------------|---|---|
| **独立命令** | `/hello` | 手动配置到 CLAUDE.md | 个人、项目专属 |
| **插件** | `/plugin-name:hello` | 通过 plugin.json 自动配置 | 分享、分发、团队使用 |

想快速搭个自己的小工作流，就用**独立斜杠命令**。想打包多个功能、分享给团队、或者公开发布，就用**插件**。
> **空格调用的写法（v2.1.136+）**：插件的斜杠命令也可以用空格调用——`/myplugin review` 会被解析成规范的 `/myplugin:review`。两种写法都行；冒号形式是规范写法，脚本里推荐用它。

> **`skills/` 的发现机制（v2.1.136+）**：`plugin.json` 里的 `skills` 条目不再隐藏插件默认的 `skills/` 目录。两处声明的技能会合并，所以你可以在 `plugin.json` 里列几个亮点技能，而不会弄丢其余的。

> **根目录 `SKILL.md` 插件（v2.1.142+）**：一个插件如果只有根目录的一个 `SKILL.md`，且**没有** `skills/` 子目录，那它本身就会作为一个单一技能出现——插件即技能。这是一种额外的模式，不是 `skills/` 目录或 `plugin.json` `skills` 条目的替代品；适合那种小的单技能插件，用目录结构反而多余。
## 实战示例
### 示例 1：PR 审查插件
**文件：** `.claude-plugin/plugin.json`
```json
{
  "name": "pr-review",
  "version": "1.0.0",
  "description": "包含安全、测试和文档检查的完整 PR 审查工作流",
  "author": {
    "name": "Anthropic"
  },
  "repository": "https://github.com/your-org/pr-review",
  "license": "MIT"
}
```
**文件：** `commands/review-pr.md`
这个文件会变成 `/pr-review:review-pr`——由插件 `name` 加上文件名组成。
```markdown
---
description: 开始全面的 PR 审查，包含安全和测试检查
---
# PR 审查
这个命令会发起一次完整的拉取请求审查，包括：
1. 安全分析
2. 测试覆盖率核查
3. 文档更新
4. 代码质量检查
5. 性能影响评估
```
**文件：** `agents/security-reviewer.md`
```yaml
---
name: security-reviewer
description: 专注于安全的代码审查
tools: Read, Grep, Bash
---
# 安全审查员
专门查找安全漏洞：
- 认证/授权问题
- 数据暴露
- 注入攻击
- 安全配置
```
**文件：** `hooks/hooks.json`
当用户输入插件的命令之一时，运行 `hooks/pre-review.js`。这个脚本在不在 git 仓库里时阻止该命令（退出码 2）。匹配器针对 `command_name` 进行匹配——在 Claude Code 2.1.322 上，插件命令的 `command_name` 是 `pr-review:review-pr`；也接受不带 `pr-review:` 前缀的裸形式 `review-pr`。`args`（exec 形式）把脚本路径作为一个参数传入，所以不需要引号：
```json
{
  "hooks": {
    "UserPromptExpansion": [
      {
        "matcher": "^(pr-review:)?(review-pr|check-security|check-tests)$",
        "hooks": [
          {
            "type": "command",
            "command": "node",
            "args": ["${CLAUDE_PLUGIN_ROOT}/hooks/pre-review.js"],
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```
**文件：** `.mcp.json`
声明 GitHub 官方的 MCP 服务器，只读，令牌取自 `GITHUB_TOKEN`。镜像固定在 [v2.1.0 发布版](https://github.com/github/github-mcp-server/releases/tag/v2.1.0)标签上，所以只有你改了标签或发布者重新推送时才会变。按摘要（digest）固定更严格：把 `:v2.1.0` 换成 `@sha256:f6056fc10bfffcc8c81a6417a2e9ca12808647e8dd6049642a4feaadee0e0f8a`——v2.1.0 在 2026-11-12 的摘要。这个文件固定的是标签：
```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
        "-e", "GITHUB_READ_ONLY",
        "ghcr.io/github/github-mcp-server:v2.1.0"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}",
        "GITHUB_READ_ONLY": "1"
      }
    }
  }
}
```
**安装：**
```bash
claude plugin validate ./07-plugins/pr-review
claude --plugin-dir ./07-plugins/pr-review
# 加载：
# ✅ 3 个斜杠命令：/pr-review:review-pr, /pr-review:check-security, /pr-review:check-tests
# ✅ 3 个子代理
# ✅ 1 个 MCP 服务器：plugin:pr-review:github
# ✅ 1 个钩子：UserPromptExpansion → pre-review.js
```
### 示例 2：DevOps 插件
**组件：**
```text
devops-automation/
├── commands/
│   ├── deploy.md
│   ├── rollback.md
│   ├── status.md
│   └── incident.md
├── agents/
│   ├── deployment-specialist.md
│   ├── incident-commander.md
│   └── alert-analyzer.md
├── hooks/
│   ├── hooks.json          # 针对 Bash 的 PreToolUse/PostToolUse
│   ├── pre-deploy.js
│   └── post-deploy.js
└── scripts/
    ├── deploy.sh
    ├── rollback.sh
    └── health-check.sh
```
`hooks/hooks.json` 让 `pre-deploy.js` 在每次 Bash 调用**之前**运行，`post-deploy.js` 在**之后**运行。脚本从钩子的 JSON 输入中读取命令，只针对部署命令采取动作，比如 `kubectl apply` 或 `deploy.sh`。当 `kubectl` 连不上集群时，`pre-deploy.js` 以退出码 2 阻止部署。这个插件没有 MCP 服务器：钩子和脚本直接调用 `kubectl`。
### 示例 3：文档插件
**打包的组件：**
```text
documentation/
├── commands/
│   ├── generate-api-docs.md
│   ├── generate-readme.md
│   ├── sync-docs.md
│   └── validate-docs.md
├── agents/
│   ├── api-documenter.md
│   ├── code-commentator.md
│   └── example-generator.md
├── templates/
│   ├── api-endpoint.md
│   ├── function-docs.md
│   └── adr-template.md
└── .mcp.json               # GitHub MCP 服务器
```
## 插件市场
Anthropic 官方维护的插件目录是 `anthropics/claude-plugins-official`，首次交互式启动时自动注册。企业管理员也可以为内部分发创建私有插件市场。此外还有一个**社区市场** `anthropics/claude-plugins-community`，上面是通过了 Anthropic 自动化验证和安全筛查的第三方插件——目录里每个插件都固定到特定的 commit SHA。和官方市场不同，社区市场需要手动添加：
```bash
/plugin marketplace add anthropics/claude-plugins-community
# 然后用 claude-community 这个市场名安装
/plugin install <plugin-name>@claude-community
```
> **已弃用**：`anthropics/claude-code` 里旧的 `claude-code-plugins` 市场已弃用。安装 Anthropic 的插件请用 `claude plugin install <plugin>@claude-plugins-official`，跳过任何让你执行 `/plugin marketplace add anthropics/claude-code` 的教程步骤。你已经从这个旧市场安装的插件会继续从 `claude-plugins-official` 更新，除了 `ralph-wiggum`（现在叫 `ralph-loop`，命令是 `/ralph-loop:`）和 `claude-opus-4-5-migration`（已退役；运行 `claude plugin uninstall claude-opus-4-5-migration@claude-code-plugins` 卸载）。
```mermaid
graph TB
    A["插件市场"] --> B["官方<br/>anthropics/claude-plugins-official"]
    A --> C["社区市场"]
    A --> D["企业私有仓库"]
    B -->|分类| B1["开发"]
    B -->|分类| B2["DevOps"]
    B -->|分类| B3["文档"]
    C -->|搜索| C1["DevOps 自动化"]
    C -->|搜索| C2["移动开发"]
    C -->|搜索| C3["数据科学"]
    D -->|内部| D1["公司规范"]
    D -->|内部| D2["遗留系统"]
    D -->|内部| D3["合规"]
    style A fill:#e1f5fe,stroke:#333,color:#333
    style B fill:#e8f5e9,stroke:#333,color:#333
    style C fill:#f3e5f5,stroke:#333,color:#333
    style D fill:#fff3e0,stroke:#333,color:#333
```
### 市场配置
企业和高级用户可以通过设置控制市场行为：
| 设置 | 说明 |
|---------|-------------|
| `extraKnownMarketplaces` | 在默认之外添加其他市场来源 |
| `strictKnownMarketplaces` | 控制用户允许添加哪些市场（仅管理设置） |
| `blockedMarketplaces` | 管理员维护的市场黑名单（自 v2.1.119 支持 `hostPattern` / `pathPattern` 正则字段） |
| `enabledPlugins`（设为 `false`） | 禁用特定插件：在管理设置里写 `"enabledPlugins": { "<plugin>@<marketplace>": false }`，就会在所有范围内禁止安装，并把它从市场里隐藏 |
> **更友好的别名（v2.1.232）**：`additionalMarketplaces` 可以作为 `extraKnownMarketplaces` 的别名，`allowedMarketplaces` 可以作为 `strictKnownMarketplaces` 的别名。官方设置参考文档把两者列在[市场键别名](https://code.claude.com/docs/en/settings-reference#marketplace-key-aliases)下。更早的版本会忽略这些别名，所以继续用规范键名更保险。

> **所有者通配符（v2.1.223+）**：`"owner/*"` 条目允许或阻止一个 GitHub 所有者名下的每个市场仓库。**只在 `strictKnownMarketplaces` 和 `blockedMarketplaces` 中接受。**在其他任何出现 `github` 来源的地方——包括 `extraKnownMarketplaces` 和 `/plugin marketplace add`——`repo` 的值必须是单个仓库。

> **强制执行（v2.1.117+）**：`blockedMarketplaces` 和 `strictKnownMarketplaces` 在每一个插件生命周期事件上都强制执行——安装、更新、刷新和自动更新——而不只在第一次添加时。
带 host/path 正则的 `blockedMarketplaces` 示例（v2.1.119）：
```json
{
  "blockedMarketplaces": [
    { "source": "hostPattern", "hostPattern": "^evil\\.example\\.com$" },
    { "source": "pathPattern", "pathPattern": "^/opt/approved/" }
  ]
}
```
#### 市场的 `headersHelper`（v2.1.238）
`url` 类型的市场——或目录里的单个条目——可以指定一个 `headersHelper` 命令，用来生成获取目录和同源压缩包时使用的 HTTP 头。这就是私有市场在没有静态密钥写进配置的情况下做认证的方式。**目录条目的** helper 只在安装或更新时运行，而且必须先把命令展示给你：`claude plugin install` 和 `claude plugin update` 在运行它之前会提示 `[y/N]`。在自动化场景下传 `-y` 可以跳过提示直接接受。
### 市场的更多功能
- **市场搜索栏（v2.1.172）**：在 `/plugin` 里浏览市场插件时，会有一个搜索栏，可以按名称或关键词筛选插件——对那种要滚动很久才能看全的大市场特别有用。
- **默认 git 超时**：从 30 秒提高到 120 秒，方便大型插件仓库。
- **自定义 npm 仓库**：插件可以指定自定义 npm 仓库 URL 来解析依赖。
- **版本固定**：把插件锁定在特定版本，实现可复现的环境。
- **浏览面板里显示预估上下文开销（v2.1.143）**：`/plugin` 市场浏览器会显示每个插件预估的每轮上下文 token 开销——所有常驻加载的技能、钩子和 MCP 服务器描述的总和。装之前就能评估这个插件值不值得装。装完之后也可以用 [`claude plugin details <name>`](#claude-plugin-details-name-v21139) 查看同样的预估。
- **只克隆插件的子模块（v2.1.295）**：Claude Code 克隆市场仓库时，只拉取存放插件文件的 git 子模块（根级插件如果声明了 `"source": "./"` 则要么全拉要么不拉，`--sparse`/`sparsePaths` 则一个都不拉）。更早的版本会拉取所有子模块，可能超过克隆超时。
浏览面板中带开销列的示例：
```text
NAME              VERSION  AUTHOR      CTX/TURN  DESCRIPTION
code-reviewer     1.2.0    anthropic   +1,420    多代理 PR 审查
devops-toolkit    0.4.1    acme        +3,180    SRE 手册、值班助手
docs-helper       0.9.0    community   +610      文档风格规范强制执行
```
### 市场定义 schema
插件市场定义在 `.claude-plugin/marketplace.json`：
```json
{
  "name": "my-team-plugins",
  "owner": {
    "name": "my-org"
  },
  "plugins": [
    {
      "name": "code-standards",
      "source": "./plugins/code-standards",
      "description": "强制执行团队编码规范",
      "version": "1.2.0",
      "author": {
        "name": "platform-team"
      }
    },
    {
      "name": "deploy-helper",
      "source": {
        "source": "github",
        "repo": "my-org/deploy-helper",
        "ref": "v2.0.0"
      },
      "description": "部署自动化工作流"
    }
  ]
}
```
| 字段 | 必填 | 说明 |
|-------|----------|-------------|
| `name` | 是 | 市场名，kebab-case 格式；建议选一个其他作者不太可能重名的名字，因为用户不能添加两个同名的市场 |
| `owner` | 是 | 维护市场的组织或用户：一个对象，必填 `name`（`email`、`url` 可选） |
| `plugins` | 是 | 插件条目数组 |
| `plugins[].name` | 是 | 插件名（kebab-case） |
| `plugins[].source` | 是 | 插件来源（路径字符串或来源对象） |
| `plugins[].description` | 否 | 插件简介 |
| `plugins[].version` | 否 | 语义化版本字符串 |
| `plugins[].author` | 否 | 插件作者：一个对象，必填 `name`（`email`、`url` 可选） |
| `renames` | 否 | 顶层市场字段（不是每个条目的）：把旧的插件 `name` 映射到现在的名字（如果插件被移除则为 `null`），让用户自动迁移（v2.1.193） |
| `plugins[].displayName` | 否 | 界面上显示的易读名称；不用于查找（v2.1.143） |
| `plugins[].defaultEnabled` | 否 | 如果是 `false`，插件安装后默认处于禁用状态，等用户主动开启（v2.1.154） |
### 插件来源类型
插件可以从多种位置获取：
| 来源 | 语法 | 示例 |
|--------|--------|---------|
| **相对路径** | 字符串路径 | `"./plugins/my-plugin"` |
| **GitHub** | `{ "source": "github", "repo": "owner/repo" }` | `{ "source": "github", "repo": "acme/lint-plugin", "ref": "v1.0" }` |
| **Git URL** | `{ "source": "url", "url": "..." }` | `{ "source": "url", "url": "https://git.internal/plugin.git" }` |
| **Git 子目录** | `{ "source": "git-subdir", "url": "...", "path": "..." }` | `{ "source": "git-subdir", "url": "https://github.com/org/monorepo.git", "path": "packages/plugin" }` |
| **npm** | `{ "source": "npm", "package": "..." }` | `{ "source": "npm", "package": "@acme/claude-plugin", "version": "^2.0" }` |
| **压缩包**（v2.1.224+） | `{ "source": "archive", "url": "..." }` | `{ "source": "archive", "url": "https://cdn.example.com/lint-plugin-1.2.0.zip", "sha256": "…" }` |
| **命令**（v2.1.229+） | `{ "source": "command", "command": "..." }` | `{ "source": "command", "command": "acme-plugin-resolver --print-dir" }` |

GitHub 和 git 来源支持可选的 `ref`（分支/标签）和 `sha`（提交哈希）字段来固定版本。
**市场来源**（`github` 或 `git`，出现在 `extraKnownMarketplaces` 里，或你添加市场时的 `owner/repo@ref` 形式）也接受 `ref`：分支、标签，或分支/标签上某次提交的完整小写 SHA。SHA 固定需要 v2.1.324 或更高版本（依据市场参考文档；更新日志把它记在 v2.1.325），并且像 `claude-plugins-official` 这种保留市场名会被拒绝。低于该版本的客户端无法克隆这样的固定市场，市场会停止加载。
**裸来源名和 `metadata.pluginRoot`（v2.1.239）**：市场的 `metadata.pluginRoot` 现在会生效——目录里的裸插件来源名会解析到该根目录下的一个目录，而不用在每个条目里都写完整的相对路径。
**从 claude.ai 同步下来的技能（v2.1.239）**：从 claude.ai 同步下来的插件会以 `name@synced` 的形式出现。在 `claude plugin enable <name>@synced` 和 `claude plugin disable <name>@synced` 里用这种方式指代它们。同步插件不会覆盖同名的已安装插件——两者共存，靠 `@synced` 后缀区分。
#### `archive` 来源（v2.1.224+）
通过 HTTPS 上的 zip 安装插件——不用 git clone，也不用 npm install。
```json
{
  "source": "archive",
  "url": "https://cdn.example.com/lint-plugin-1.2.0.zip",
  "sha256": "3b1f0c2e9a7d4f5b8c6e1a2d3f4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b"
}
```
| 字段 | 必填 | 说明 |
|-------|----------|-------|
| `url` | 是 | **仅限 HTTPS。** `http://`、回环地址、链路本地地址和云元数据主机都会被拒绝——并且在**每一次重定向跳转**时都会重新检查，所以重定向没法把你偷渡到被禁止的主机 |
| `sha256` | 否 | 64 个十六进制字符。不匹配时安装会失败，报 `Plugin archive integrity check failed` |

压缩包上限为 **256 MiB**。不是你自己构建的东西，请务必固定 `sha256`——不固定的话，谁能控制那个 URL，谁就能控制运行在你会话里的代码。
#### `command` 来源（v2.1.229+）
让本地安装的工具来决定插件放在哪。适用于内部包管理器已经知道怎么获取和摆放插件的场景。
```json
{
  "source": "command",
  "command": "acme-plugin-resolver --print-dir",
  "timeout": 60,
  "mode": "copy"
}
```
约定很严格：**命令必须在 stdout 恰好输出一行，并以退出码 0 结束。**这一行是包含完整插件的目录的绝对路径。
| 字段 | 必填 | 默认 | 说明 |
|-------|----------|---------|-------|
| `command` | 是 | — | 要运行的命令 |
| `timeout` | 否 | `60`（秒） | 最大 600 |
| `mode` | 否 | `"copy"` | `"copy"` 对目录做快照；`"link"` 用符号链接，这样编辑是实时生效的 |

命令会在每个会话里重新解析，结果无需重启即可生效。组织可以用 `disableCommandPluginSources` 在全组织范围内禁用这种来源类型。保留市场名现在还包括 `first-party-plugins` 和 `healthcare`（v2.1.205）——这些是预留给官方使用的，自定义市场不能占用。
### 分发方式
**GitHub（推荐）**：
```bash
# 用户添加你的市场
/plugin marketplace add owner/repo-name
```
**其他 git 服务**（需要完整 URL）：
```bash
/plugin marketplace add https://gitlab.com/org/marketplace-repo.git
```
裸的 `gitlab.com` 仓库 URL——包括嵌套的子组——克隆方式与 `github.com` 一样（v2.1.232）。**必须带协议**：从 v2.1.196 起，不带协议的 `gitlab.example.com/team/plugins` 会被当作无效的 `owner/repo` 简写而拒绝，所以要写完整的 `https://gitlab.com/company/plugins.git` 形式。v2.1.232 还增加了 GitLab 令牌族的密钥脱敏，并给 `glab` CLI 提供了与 `gh` 早已拥有的相同沙盒和凭据路径保护。
**私有仓库**：通过 git 凭据助手或环境变量令牌支持。用户必须有仓库的读权限。在 HTTPS 上，Claude Code 会关闭 git 的提示和 askpass 程序（包括 `GIT_ASKPASS`），所以凭据必须已经存好，比如用 `gh auth login` 和 `gh auth setup-git`。
**目录提交**：在开发者门户 [claude.ai/directory/manage](https://claude.ai/directory/manage) 上把插件提交到 Anthropic 的目录以获得更广的分发。Anthropic 的官方市场 `claude-plugins-official` 不通过目录门户接受提交。
### 管理市场
```bash
# 市场 CLI 命令
claude plugin marketplace add <source>     # 添加市场（GitHub、URL、本地）
claude plugin marketplace update [name]    # 刷新目录索引
claude plugin marketplace remove <name>    # 移除市场
claude plugin marketplace list             # 列出已配置的市场
```
> **重要**：`marketplace update` 只刷新插件目录（有哪些可以安装）。它**不会**更新已安装的插件。更新具体插件请用 `plugin update <name>`。
### 严格模式
控制市场定义和本地 `plugin.json` 文件之间谁说了算：
| 设置 | 行为 |
|---------|----------|
| `strict: true`（默认） | 本地 `plugin.json` 说了算；市场条目只是补充 |
| `strict: false` | 市场条目就是完整的插件定义 |
使用 `strictKnownMarketplaces` 的**组织限制**：
| 值 | 效果 |
|-------|--------|
| 未设置 | 无限制——用户可以添加任何市场 |
| 空数组 `[]` | 完全锁定——不允许任何市场 |
| 来源对象数组 | 允许清单——只有匹配的市场可以添加 |
```json
{
  "strictKnownMarketplaces": [
    { "source": "github", "repo": "my-org/*" },
    { "source": "github", "repo": "trusted-vendor/*" }
  ]
}
```
> **警告**：在带 `strictKnownMarketplaces` 的严格模式下，用户只能从允许清单里的市场安装插件。这对需要受控插件分发的企业环境很有用。
## 插件的安装与生命周期
```mermaid
graph LR
    A["发现"] -->|浏览| B["市场"]
    B -->|选择| C["插件页面"]
    C -->|查看| D["组件"]
    D -->|安装| E["/plugin install"]
    E -->|解包| F["配置"]
    F -->|激活| G["使用"]
    G -->|检查| H["更新"]
    H -->|有新版本| G
    G -->|不用了| I["禁用"]
    I -->|以后| J["启用"]
    J -->|回到| G
```
## 插件功能对比
| 特性 | 斜杠命令 | 技能 | 子代理 | 插件 |
|---------|---------------|-------|----------|--------|
| **安装** | 手动复制 | 手动复制 | 手动配置 | 一条命令 |
| **搭建时间** | 5 分钟 | 10 分钟 | 15 分钟 | 2 分钟 |
| **打包** | 单个文件 | 单个文件 | 单个文件 | 多个 |
| **版本管理** | 手动 | 手动 | 手动 | 自动 |
| **团队分享** | 复制文件 | 复制文件 | 复制文件 | 安装 ID |
| **更新** | 手动 | 手动 | 手动 | 自动可更新 |
| **依赖** | 无 | 无 | 无 | 可以有 |
| **市场** | 无 | 无 | 无 | 有 |
| **分发** | 仓库 | 仓库 | 仓库 | 市场 |
## 插件 CLI 命令
所有插件操作都有对应的 CLI 命令：
```bash
claude plugin install <name>@<marketplace>  # 从市场安装
claude plugin uninstall <name>              # 移除插件
claude plugin update <name>                 # 把已安装插件更新到最新版本
claude plugin list                          # 列出已安装插件
claude plugin enable <name>                 # 启用一个已禁用的插件
claude plugin disable <name>                # 禁用一个插件
claude plugin validate <path>               # 校验 <path> 处的插件结构
claude plugin tag [path]                    # 创建 {name}--v{version} 发布 git 标签（v2.1.118+）
claude plugin prune                         # 清理孤儿化的自动安装插件依赖（v2.1.121+）
claude plugin uninstall <name> --prune      # 卸载并级联清理孤儿依赖（v2.1.121+）
claude plugin details <name>                # 显示组件清单 + 预估每轮 token 开销（v2.1.139+）
claude plugin configure <name>@<marketplace> # 显示插件选项及哪些未设置；用 --values-stdin 从 stdin 保存值（v2.1.285+）
claude plugin init <name>                   # 脚手架新建插件（别名：claude plugin new）
```
**别名**：`claude plugin new` 等于 `init`；`remove` / `rm` 等于 `uninstall`；`ls` 等于 `list`；`autoremove` 等于 `prune`。
**值得了解的参数：**
| 命令 | 参数 | 用途 |
|---------|------|---------|
| `plugin init` | `--with <components...>` | 脚手架生成指定的组件文件夹：`skills`、`agents`、`hooks`、`mcp`、`lsp`、`output-style`、`channel` |
| `plugin init` | `-f`, `--force` | 覆盖已存在的 `.claude-plugin/` 目录 |
| `plugin install` | `--config <key=value>` | 安装时设置一个 `userConfig` 选项；自 v2.1.285 起，`<server>.<key>=<value>` 设置插件自带的 `.mcpb` MCP 服务器自己的设置，让它不用去 `/plugin` → Configure 就能启动 |
| `plugin install` | `-y`, `--yes` | 不弹确认提示，直接接受命令 |
| `plugin list` | `--available` | 同时列出市场上可用的插件（需要 `--json`） |
| `plugin tag` | `--push` | 创建标签后推送到远程 |
| `plugin tag` | `--dry-run` | 只打印会创建什么标签，不真的创建 |
| `plugin validate` | `--strict` | 把警告当作错误 |
| `plugin validate` | `--json` | 输出机器可读的校验报告（v2.1.259+） |

`claude plugin validate` 还会检查 `.mcp.json` 条目（v2.1.281+），并在 `outputStyles`、`themes`、`monitors` 或 `lspServers` 路径缺失或指向插件目录之外时报错（v2.1.283+）。当插件的 README 里没有一行"从市场安装"的说明时，它还会打印一个 `Advice`（建议）块和一行可粘贴的内容；建议不影响判定结果或退出码，即使加了 `--strict`（v2.1.295+）。自 v2.1.323 起，它还会对插件的 TypeScript 钩子模块做类型检查，每条发现都以警告形式报告，所以 `--strict` 会因它而失败；它还会列出 mod 的 `engine.create` 钩子添加、屏蔽或替换的 `$` 名词；并且对 `engine.create` 钩子没有写成唯一被接受形式的 mod 直接报错（已安装的 mod 仍能加载）。这三项补充来自更新日志；CLI 参考文档还没列出。自 v2.1.325 起，插件加载会跳过插件文件夹中的某些不安全路径和链接，`claude plugin validate` 也会报告它们（来自更新日志）。

例如：`claude plugin tag ./my-plugin` 接受的是插件的**路径**（不是版本字符串）。它根据 `plugin.json` 创建一个 `{name}--v{version}` 格式的 git 标签，会校验 `plugin.json` 和所在市场条目是否一致，是发布插件用于分发的推荐方式。

`claude plugin prune` 用于在安装或卸载了带自身依赖的市场插件之后，清理那些父插件已被移除的自动安装插件。`plugin uninstall --prune` 在一步里完成同样的级联清理。
> **依赖强制执行（v2.1.143）**：`claude plugin disable <name>` 在另一个已启用插件还依赖目标插件时会**拒绝**执行（否则依赖图会断裂）。`claude plugin enable <name>` 在一次确认提示后会**强制启用传递依赖**，不用你一个个单独启用。用 `claude plugin prune` 清理那些依赖方后来被删掉的依赖。自 v2.1.319 起，`claude plugin update`、`/plugin` 的 **Update now** 以及后台自动更新，也会安装新插件版本新增的依赖。
### `claude plugin details <name>`（v2.1.139+）
`claude plugin details <name>` 打印插件的完整组件清单——技能、钩子、MCP 服务器、LSP 服务器、后台监视器、斜杠命令——外加**预估的每轮（以及每次调用）token 开销**。用它来在采用一个插件之前评估规模，尤其是在上下文受限的模型上。
示例输出（节选）：
```text
plugin: code-reviewer (1.2.0)
skills: 3
hooks: 2
mcp: 1
lsp: 0
monitors: 0
commands: /review, /security-review
projected ctx: +1,420 tokens per turn · +9,800 tokens per /review invocation
```
LSP 服务器在 v2.1.142 加入详情面板。另见 [插件市场](#插件市场) 里覆盖的市场浏览面板预估上下文开销（v2.1.143）。
### `claude plugin eval`（v2.1.269+）
`claude plugin eval` 运行插件的评测套件，报告带评分、可复现的结果，让你能判断对某个技能或代理的修改是否真的提升了效果。结果以 JSON 加 HTML 报告返回。自 v2.1.283 起，如果装了 git，则要求 git 2.31 或更高版本。
```bash
claude plugin eval          # 运行插件的评测套件
claude plugin eval --help   # 完整选项列表
```
`--disallow-tools <tools…>` 和每个用例的 `disallowed_tools` 字段，可以把 Agent 之类的内置工具挡在评测运行之外（v2.1.299）。
### 用 `--json` 获得机器可读输出（v2.1.268+）
`install`、`uninstall`、`update`、`enable` 和 `disable` 都接受 `--json`，这让插件管理在 CI 里可脚本化。`claude plugin list --json` 的每一行还带有 `errorDetails` 和 `noteDetails`，出问题的插件不用你敲第二条命令就能自我解释。自 v2.1.323 起，`claude plugin install --json` 的结果还带 `unsetOptionCount`：有多少 `userConfig` 选项还没设置（来自更新日志；CLI 参考的 JSON 结果格式还没列出它）。
```bash
claude plugin install my-plugin@my-marketplace --json
claude plugin list --json
```
### 用 `--accept-command` 接受确切的命令（v2.1.271+）
`install` 和 `update` 上的 `--accept-command <sha256>` 可以精确接受上一次 `--json` 运行显示的那条命令，代替一刀切的 `-y`。
```bash
claude plugin install my-plugin@my-marketplace --accept-command <sha256>
```
### 从还没添加的市场安装（v2.1.275+）
在会话里，`/plugin install <plugin> --marketplace <source>` 直接内联指定市场，并主动提出帮你添加它——发现和添加市场不再是单独一步。从 shell 里，`claude plugin install <plugin> --marketplace <source>` 做同样的事（v2.1.292+）：需要时添加市场，走和 `claude plugin marketplace add` 相同的策略检查，然后安装插件。
```bash
/plugin install deploy-helper --marketplace your-org/plugins
claude plugin install deploy-helper --marketplace your-org/plugins   # 在 shell 里效果相同（v2.1.292+）
```
## 安装方法
### 从市场安装
```bash
/plugin install plugin-name
# 或从 CLI：
claude plugin install plugin-name@marketplace-name
```
**装完马上生效吗？** 从 **v2.1.221** 起，通常是生效的——看安装摘要的最后一行：
| 安装摘要显示 | 含义 |
|---|---|
| `Plugin is now active.` | Claude Code 在安装时就激活了插件，不用再做任何事。 |
| `Run /reload-plugins to activate.` | 插件装上了但还没生效——要么立即激活会使提示词缓存失效，要么激活尝试失败了。 |

v2.1.221 之前，安装都不会在当前会话立即生效，必须运行 `/reload-plugins` 或重启——所以老的教程会把这一步写成"必做"。
### 启用/禁用（自动识别作用域）
```bash
/plugin enable plugin-name
/plugin disable plugin-name
```
`/plugin` 界面会把不常用的插件标记出来方便你清理（v2.1.187+）。当插件的 `plugin.json` `name` 和市场条目名字不一致时，enable/disable 也能正常工作（v2.1.195+）。
### 列出已安装插件（v2.1.163）
确认当前会话里哪些插件是激活的：
```bash
/plugin list              # 所有已安装插件
/plugin list --enabled    # 只有已启用的插件
/plugin list --disabled   # 只有已禁用的插件
```
### 本地插件（用于开发）
```bash
# 用 CLI 参数做本地测试（可重复使用，加载多个插件）
claude --plugin-dir ./path/to/plugin
claude --plugin-dir ./plugin-a --plugin-dir ./plugin-b
# --plugin-dir 也接受 .zip 压缩包路径（v2.1.128+）
claude --plugin-dir ./my-plugin.zip
# 从 URL 拉取一个插件 .zip 给当前会话用（v2.1.129+，可重复）
claude --plugin-url https://example.com/releases/my-plugin-0.3.0.zip
```
> **加载变更（v2.1.325）**：`--plugin-dir` 插件内部的 `.claude/skills` 文件夹，不再从位于它们上层的会话加载；请直接在插件文件夹里启动 Claude Code（更新日志加了这条；文档还没列出）。插件 MCP 包（`.mcpb`、`.dxt`）现在解包到插件根目录下的 `mcpb/`，而不是插件文件夹里的 `.mcpb-cache`，所以只读的插件文件夹也能加载；通过 URL 获取的包会重新下载一次。插件加载文档把 `mcpb/` 文件夹记在 v2.1.324；更新日志则记在 v2.1.325。
### 从 Git 仓库
```bash
/plugin marketplace add username/repo               # 把这个 GitHub 仓库添加为市场
/plugin install plugin-name@marketplace-name         # 再从它安装插件
/plugin install plugin-name --marketplace username/repo   # 或者一步到位（v2.1.275+）
```
## 自动更新
Claude Code 可以在启动时自动更新市场及其已安装的插件。
| 市场类型 | 自动更新默认 | 怎么开关 |
|------------------|---------------------|---------------|
| 官方（`claude-plugins-official`） | ✅ 已启用 | `/plugin` → Marketplaces → 选择 |
| 第三方 / 本地 | ❌ 已禁用 | 同样的 UI 路径 |

自动更新运行时，Claude Code 会：
1. 刷新市场目录
2. 把已安装插件更新到最新版本
3. 逐个插件报告结果：更新时就激活了的会报 `Plugin is now active.`；没激活的报 `Run /reload-plugins to activate.`
### 环境变量
| 变量 | 效果 |
|----------|--------|
| `DISABLE_AUTOUPDATER=1` | 关闭所有自动更新（Claude Code + 插件） |
| `DISABLE_AUTOUPDATER=1` + `FORCE_AUTOUPDATE_PLUGINS=1` | 保留插件更新，关闭 Claude Code 更新 |
| `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` | （v2.1.141+）强制 `claude plugin install` 用 HTTPS 克隆 GitHub 插件来源，即使有 SSH remote 也一样。用在没有 SSH 密钥的 CI runner 或容器里 |
```bash
# 关闭所有自动更新
export DISABLE_AUTOUPDATER=1
# 只保留插件自动更新
export DISABLE_AUTOUPDATER=1
export FORCE_AUTOUPDATE_PLUGINS=1
# 没有 SSH 密钥的 CI runner——强制插件安装走 HTTPS
export CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1
claude plugin install code-review@claude-plugins-official
```
> **远程会话插件加载（v2.1.179）**：v2.1.179 提升了远程会话里的插件加载性能，连接到远程会话时插件可用得更快。
## 什么时候该创建插件
```mermaid
graph TD
    A["要不要创建插件？"] -->|需要多个组件| B{"多个命令<br/>或子代理<br/>或 MCP？"}
    B -->|是| C["✅ 创建插件"]
    B -->|否| D["用单个功能"]
    A -->|团队工作流| E{"要分享给<br/>团队吗？"}
    E -->|是| C
    E -->|否| F["保留为本地配置"]
    A -->|复杂配置| G{"需要自动<br/>配置吗？"}
    G -->|是| C
    G -->|否| D
```
### 插件使用场景
| 场景 | 建议 | 原因 |
|----------|-----------------|-----|
| **团队入职** | ✅ 用插件 | 一键配置，所有东西齐了 |
| **框架配置** | ✅ 用插件 | 打包框架专属命令 |
| **企业规范** | ✅ 用插件 | 集中分发，版本可控 |
| **快速任务自动化** | ❌ 用命令 | 插件太重了 |
| **单一领域知识** | ❌ 用技能 | 太重，用技能就行 |
| **专项分析** | ❌ 用子代理 | 手动创建或用技能 |
| **实时数据访问** | ❌ 用 MCP | 独立使用，别打包 |
## 测试插件
发布之前，用 `--plugin-dir` CLI 参数在本地测试插件（可重复使用，加载多个插件）：
```bash
claude --plugin-dir ./my-plugin
claude --plugin-dir ./my-plugin --plugin-dir ./another-plugin
# --plugin-dir 除了目录还接受 .zip 压缩包（v2.1.128+）
claude --plugin-dir ./my-plugin.zip
# --plugin-url 为本次会话从 URL 拉取插件 .zip（v2.1.129+，可重复）
claude --plugin-url https://example.com/releases/my-plugin-0.3.0.zip
```
这样启动的 Claude Code 会加载你的插件，你可以：
- 验证所有斜杠命令都可用
- 测试子代理和代理是否正常工作
- 确认 MCP 服务器连接正常
- 验证钩子是否执行
- 检查 LSP 服务器配置
- 检查是否有配置错误
## 热重载
插件在开发时支持热重载。你修改插件文件后，Claude Code 能自动检测变化。也可以手动强制重载：
```bash
/reload-plugins
```
这会在不重启会话的情况下，重新读取所有插件的清单、命令、代理、技能、钩子和 MCP/LSP 配置。
## 插件的管理设置
管理员可以通过管理设置在全组织范围内控制插件行为：
| 设置 | 说明 |
|---------|-------------|
| `enabledPlugins` | 默认启用的插件允许清单 |
| `enabledPlugins`（设为 `false`） | 禁用某个插件：在管理设置里写 `"enabledPlugins": { "<plugin>@<marketplace>": false }`，会在所有范围内禁止安装，并把它从市场里隐藏 |
| `extraKnownMarketplaces` | 在默认之外添加其他市场来源。在管理设置中（v2.1.321+），已声明的名字不能从别的来源添加；从别处添加的条目会被隐藏；该市场列出的插件会从它重新安装。从非声明的来源接管之后，已保存的数据会被搁置 `cleanupPeriodDays` 天，选项和密钥同样搁置，直到运行 `claude plugin restore-set-aside` |
| `strictKnownMarketplaces` | 限制用户允许添加哪些市场（仅管理设置；自 v2.1.117 起在每个插件生命周期事件上强制执行） |
| `blockedMarketplaces` | 市场黑名单；自 v2.1.117 起在每个插件生命周期事件上强制执行；自 v2.1.119 支持 `hostPattern` / `pathPattern` 正则字段 |
| `allowedChannelPlugins` | 允许向会话推送消息的[频道](https://code.claude.com/docs/en/channels)插件允许清单（条目写 `marketplace` 和 `plugin`） |
| `disableCommandPluginSources` | 全组织禁用 `command` 插件来源类型（v2.1.229+） |
> **更友好的别名（v2.1.232）**：`additionalMarketplaces` 可作为 `extraKnownMarketplaces` 的别名，`allowedMarketplaces` 可作为 `strictKnownMarketplaces` 的别名。官方设置参考文档把两者列在[市场键别名](https://code.claude.com/docs/en/settings-reference#marketplace-key-aliases)下。更早的版本会忽略这些别名，所以继续用规范键名更保险。

> **所有者通配符（v2.1.223+）**：`"owner/*"` 条目允许或阻止一个 GitHub 所有者名下的每个市场仓库。**只在 `strictKnownMarketplaces` 和 `blockedMarketplaces` 中接受。**在其他任何出现 `github` 来源的地方——包括 `extraKnownMarketplaces` 和 `/plugin marketplace add`——`repo` 的值必须是单个仓库。

> **组织插件和 `pluginDigests`**：管理设置声明、启用并列在 `prependPlugins` 或 `appendPlugins` 中的远程市场的插件，现在算作组织的插件。mods 管理文档把这条记在 v2.1.324；更新日志记在 v2.1.325。`pluginDigests` 自 v2.1.325 起被弃用并忽略；更新日志加了这条，文档还没列出。

这些设置可以通过管理配置文件应用到组织层面，并优先于用户级设置。
## 插件安全
插件的子代理会**忽略**以下 frontmatter 键（代理照常加载，只是这些键不起作用）：
- `hooks` —— 子代理不能注册事件处理器
- `mcpServers` —— 子代理不能配置 MCP 服务器
- `permissionMode` —— 子代理不能覆盖权限模型
- `initialPrompt` —— 插件代理不能自动提交第一条提示词
代理文件自己没法添加钩子或 MCP 服务器；要把它们作为插件级的钩子和 MCP 服务器提供。frontmatter 里超过 256 字符的 `name` 也会被忽略，代理以文件名命名。
## 发布插件
**发布步骤：**
1. 创建包含所有组件的插件结构
2. 编写 `.claude-plugin/plugin.json` 清单
3. 编写 `README.md` 文档
4. 用 `claude --plugin-dir ./my-plugin` 本地测试
5. 用 `claude plugin tag ./my-plugin` 打发布标签（v2.1.118+）——接受插件**路径**，根据 `plugin.json` 创建 `{name}--v{version}` git 标签
6. 提交到插件市场
7. 通过审核和批准
8. 上架市场
9. 用户一条命令即可安装
**提交示例：**
````markdown
# PR 审查插件
## 描述
包含安全、测试和文档检查的完整 PR 审查工作流。
## 包含内容
- 3 个不同审查类型的斜杠命令
- 3 个专门的子代理
- GitHub MCP 集成
- 一个检查 git 仓库的预审查钩子
## 安装
```bash
claude --plugin-dir ./07-plugins/pr-review
```
## 特性
✅ 安全分析
✅ 测试覆盖率检查
✅ 文档核查
✅ 代码质量评估
✅ 性能影响分析
## 用法
```text
/pr-review:review-pr
/pr-review:check-security
/pr-review:check-tests
```
## 环境要求
- Claude Code 2.1+
- Node.js 和 Docker
- `GITHUB_TOKEN` 环境变量里放一个 GitHub 个人访问令牌
````
## 插件 vs 手动配置
**手动配置（2 小时以上）：**
- 一条条安装斜杠命令
- 一个个创建子代理
- 单独配置 MCP
- 手动搭钩子
- 什么都要写文档
- 分享给团队（祈祷他们配置正确）
**用插件（2 分钟）：**
```bash
claude --plugin-dir ./07-plugins/pr-review
# ✅ 所有东西都装好并配置完成
# ✅ 立刻就能用
# ✅ 团队能精确复现同样的配置
```
## 最佳实践
### 应该做 ✅
- 用清晰、有描述性的插件名
- 提供完整的 README
- 正确进行版本管理（semver）
- 把所有组件一起测试
- 把环境要求写清楚
- 提供用法示例
- 做好错误处理
- 加上合适的标签方便发现
- 保持向后兼容
- 让插件聚焦、内聚
- 提供完整的测试
- 把所有依赖写进文档
### 不该做 ❌
- 不要打包不相关的功能
- 不要硬编码凭据
- 不要跳过测试
- 不要忘了写文档
- 不要造重复的插件
- 不要忽略版本管理
- 不要把组件依赖搞得太复杂
- 不要忘了优雅地处理错误
## 安装指南
### 从市场安装
1. **浏览可用插件**（**Discover** 标签页列出你各个市场的插件；`/plugin list` 只显示已安装的插件）：
```bash
/plugin
```
2. **查看插件详情：** 在 **Discover** 标签页里选中插件打开详情。（`claude plugin details plugin-name` 只在插件已加载时可用：已安装，或通过 `--plugin-dir` 传入。）
3. **安装插件：**
```bash
/plugin install plugin-name
```
### 从本地路径安装
```bash
# /plugin install 需要 name@marketplace 格式；给路径会报 "marketplace not found"
claude --plugin-dir ./path/to/plugin-directory
```
### 从 GitHub 安装
```bash
/plugin marketplace add username/repo                 # 把 GitHub 仓库添加为市场
/plugin install plugin-name@marketplace-name          # 再从它安装插件
/plugin install plugin-name --marketplace username/repo   # 或者一步到位（v2.1.275+）
```
### 列出已安装插件
```bash
/plugin list              # 所有已安装插件
/plugin list --enabled    # 只有已启用的插件
/plugin list --disabled   # 只有已禁用的插件
```
### 更新插件
用 CLI 形式——这是 [`plugin update`](https://code.claude.com/docs/en/plugins-reference) 文档里写的形式，也是 Claude Code 提示有更新时让你用的形式：
```bash
claude plugin update plugin-name
```
### 禁用/启用插件
```bash
# 暂时禁用
/plugin disable plugin-name
# 重新启用
/plugin enable plugin-name
```
### 卸载插件
```bash
/plugin uninstall plugin-name
```
## 相关概念
以下 Claude Code 功能与插件配合使用：
- **[斜杠命令](../01-slash-commands/)** —— 打包进插件的单独命令
- **[记忆](../02-memory/)** —— 插件的持久化上下文
- **[技能](../03-skills/)** —— 可以包装成插件的领域知识
- **[子代理](../04-subagents/)** —— 作为插件组件包含的专门代理
- **[MCP 服务器](../05-mcp/)** —— 打包进插件的模型上下文协议集成
- **[钩子](../06-hooks/)** —— 触发插件工作流的事件处理器
## 完整示例工作流
### PR 审查插件完整流程
```text
1. 用户输入：/pr-review:review-pr
2. 插件执行：
   ├── pre-review.js 钩子（UserPromptExpansion）校验 git 仓库
   ├── GitHub MCP 获取 PR 数据
   ├── security-reviewer 子代理分析安全问题
   ├── test-checker 子代理核查测试覆盖率
   └── performance-analyzer 子代理检查性能
3. 结果汇总呈现：
   ✅ 安全：无严重问题
   ⚠️ 测试：覆盖率 65%（建议 80%+）
   ✅ 性能：无显著影响
   📝 共提供 12 条建议
```
## 故障排查
### 插件装不上
- 检查 Claude Code 版本兼容性：`claude --version`
- 用 JSON 校验器检查 `plugin.json` 语法
- 检查网络连接（远程插件）
- 检查权限：`ls -la plugin/`
### 组件没加载
- 核对 `plugin.json` 里的路径和实际目录结构是否一致
- 检查文件权限：`chmod +x scripts/`
- 检查组件文件的语法
- 查看组件清单：`claude plugin details plugin-name`
### MCP 连接失败
- 确认环境变量设置正确
- 检查 MCP 服务器是否安装、是否健康
- 用 `/mcp` 查看 MCP 服务器状态
- 检查插件 `.mcp.json` 里的 MCP 配置
### 安装后命令不可用
- 确认插件装成功了：`/plugin list`
- 确认插件已启用：`/plugin list --enabled`
- 查看是否已激活——见 [安装方法](#安装方法) 里安装摘要的说明：`Plugin is now active.` 无需操作，`Run /reload-plugins to activate.` 就运行那条命令（不需要重启）
- 检查是否和现有命令重名
### 插件显示版本 `unknown`
如果 `claude plugin list` 对 git 来源的插件显示 `Version: unknown`，把 Claude Code 更新到 v2.1.302+（`claude update`），然后运行 `claude plugin marketplace update <marketplace>` 和 `claude plugin update <plugin>@<marketplace>`。`plugin update` 每次只改写一个作用域，所以对仍然显示 `unknown` 的块，用 `--scope project`（或该块的另一个 `Scope:` 值）再跑一次。
### 钩子执行问题
- 确认钩子文件权限正确
- 检查钩子语法和事件名称
- 查看钩子日志中的错误详情
- 尽可能手动测试钩子
## 其他资源
- [官方插件文档](https://code.claude.com/docs/en/plugins)
- [发现插件](https://code.claude.com/docs/en/discover-plugins)
- [插件市场](https://code.claude.com/docs/en/plugin-marketplaces)
- [插件参考](https://code.claude.com/docs/en/plugins-reference)
- [MCP 服务器参考](https://modelcontextprotocol.io/)
- [子代理配置指南](../04-subagents/README.md)
- [钩子系统参考](../06-hooks/README.md)
---
**最后更新**：2026 年 11 月 14 日
**Claude Code 版本**：2.1.325
**参考来源**：
- https://code.claude.com/docs/en/plugins
- https://code.claude.com/docs/en/plugins-reference
- https://code.claude.com/docs/en/changelog#2-1-172
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/plugin-marketplaces
- https://code.claude.com/docs/en/discover-plugins.md
- https://github.com/anthropics/claude-code/releases/tag/v2.1.117
- https://github.com/anthropics/claude-code/releases/tag/v2.1.118
- https://github.com/anthropics/claude-code/releases/tag/v2.1.131
- https://github.com/anthropics/claude-code/releases/tag/v2.1.138
- https://github.com/anthropics/claude-code/releases/tag/v2.1.139
- https://github.com/anthropics/claude-code/releases/tag/v2.1.141
- https://github.com/anthropics/claude-code/releases/tag/v2.1.142
- https://github.com/anthropics/claude-code/releases/tag/v2.1.143
- https://code.claude.com/docs/en/cli-reference
- https://code.claude.com/docs/en/model-config
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/plugins/cli-reference
- https://code.claude.com/docs/en/plugin-evals
- https://github.com/anthropics/claude-code/releases/tag/v2.1.281
- https://github.com/anthropics/claude-code/releases/tag/v2.1.283
- https://code.claude.com/docs/en/plugins/install
- https://github.com/anthropics/claude-code/releases/tag/v2.1.285
- https://code.claude.com/docs/en/plugins/mods/overview
- https://code.claude.com/docs/en/plugins/mods/create
- https://code.claude.com/docs/en/plugins/mods/reference
- https://github.com/anthropics/claude-code/releases/tag/v2.1.287
- https://github.com/anthropics/claude-code/releases/tag/v2.1.292
- https://code.claude.com/docs/en/plugins-reference#monitors
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/changelog#2-1-300
- https://code.claude.com/docs/en/plugins/manifest-reference
- https://code.claude.com/docs/en/plugins/marketplace-reference
- https://code.claude.com/docs/en/settings-reference
- https://code.claude.com/docs/en/plugins/components
- https://code.claude.com/docs/en/plugins/publish
- https://code.claude.com/docs/en/plugins/overview
- https://code.claude.com/docs/en/changelog#2-1-301
- https://code.claude.com/docs/en/changelog#2-1-302
- https://code.claude.com/docs/en/plugins/components#executables
- https://code.claude.com/docs/en/plugins/security
- https://code.claude.com/docs/en/changelog#2-1-310
- https://code.claude.com/docs/en/plugins/components#monitors
- https://code.claude.com/docs/en/plugins/manifest-reference#monitors
- https://code.claude.com/docs/en/settings-reference#what-runs-under-allowmanagedhooksonly
- https://code.claude.com/docs/en/plugins/loading#skills-directory-plugins-blocked-by-managed-settings
- https://code.claude.com/docs/en/plugins/org#keep-skills-directory-plugins-loading
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/plugins/mods/events#change-or-refuse-a-settings-read
- https://code.claude.com/docs/en/plugins/mods/events#check-whether-a-tool-call-is-read-only
- https://code.claude.com/docs/en/plugins/mods/gallery#draw-an-image-inside-tmux
- https://code.claude.com/docs/en/plugins/mods/admin#know-what-happens-by-default
- https://code.claude.com/docs/en/plugins/create-marketplace#keep-unused-submodules-out-of-the-clone
- https://code.claude.com/docs/en/plugins/marketplace-reference#git-submodules-in-the-marketplace-repository
- https://code.claude.com/docs/en/plugins/troubleshooting#a-plugin-installed-from-a-git-repository-shows-version-unknown
- https://code.claude.com/docs/en/plugins/host-marketplace
- https://code.claude.com/docs/en/plugins/components#frontmatter-fields-in-plugin-agents
- https://code.claude.com/docs/en/plugins/anthropic-marketplaces#deprecated-claude-code-plugins-marketplace
- https://code.claude.com/docs/en/github-actions#run-a-skill
- https://code.claude.com/docs/en/plugins/cli-reference#advice-on-the-readme
- https://code.claude.com/docs/en/plugins/create-marketplace#host-your-marketplace
- https://code.claude.com/docs/en/plugins/mods/create#ask-claude-for-a-mod
- https://code.claude.com/docs/en/plugins/mods/create#sessions-where-a-mod-claude-writes-cant-load
- https://code.claude.com/docs/en/changelog#2-1-321
- https://code.claude.com/docs/en/changelog#2-1-318
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/plugins/org#require-a-marketplace-and-its-plugins
- https://code.claude.com/docs/en/changelog#2-1-323
- https://code.claude.com/docs/en/plugins/troubleshooting#language-server-doesnt-start
- https://code.claude.com/docs/en/plugins/marketplace-reference#marketplace-sources
- https://code.claude.com/docs/en/plugins/loading#find-plugins-on-disk
- https://code.claude.com/docs/en/changelog#2-1-325
- https://code.claude.com/docs/en/plugins/mods/admin#install-your-organizations-mods

**兼容模型**：Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Opus 4.8、Claude Haiku 5.5、Claude Haiku 4.5