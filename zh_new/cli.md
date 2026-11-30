# CLI 参考手册
## 概览
Claude Code CLI（命令行界面）是你跟 Claude Code 打交道的主要方式。它能帮你运行查询、管理会话、配置模型，还能把 Claude 集成到你的开发工作流里。
## 架构
```mermaid
graph TD
A["用户终端"] -->|"claude [选项] [查询]"| B["Claude Code CLI"]
B -->|交互模式| C["REPL 模式"]
B -->|"--print"| D["打印模式（SDK）"]
B -->|"--resume"| E["恢复会话"]
C -->|对话| F["Claude API"]
D -->|单次查询| F
E -->|加载上下文| F
F -->|响应| G["输出"]
G -->|text/json/stream-json| H["终端/管道"]
```
## 运行时与打包方式
从 **v2.1.113** 开始，Claude Code CLI 会通过可选的 npm 依赖，启动一个**针对各平台的原生二进制文件**（macOS、Linux、Windows）。安装时会自动匹配你的操作系统和架构——以前那种“打包一堆 JavaScript”的运行方式，在 macOS 和 Linux 上已经不是默认选项了。

**推荐的安装方式**是原生安装器（`curl -fsSL https://claude.ai/install.sh | bash`；Windows 上用 `irm https://claude.ai/install.ps1 | iex`）。官方 README 已经不推荐 npm 安装了，建议用原生安装器、Homebrew（`brew install --cask claude-code`）或 WinGet（`winget install Anthropic.ClaudeCode`）。

作为参考：`npm install -g @anthropic-ai/claude-code`（需要 Node.js 22+）装上的其实也是同一个原生二进制，只不过是通过各平台的可选依赖装进去的。在 npm 12 上，它默认会跳过 Claude Code 的 postinstall 步骤，最后会报 `Error: claude native binary not installed.`——这时候请换用原生安装器，或参考 [修复 npm 12 安装问题](https://code.claude.com/docs/en/troubleshoot-install#fix-an-npm-12-install)。

**下载主机**（v2.1.116+）：原生二进制文件从 `https://downloads.claude.ai/claude-code-releases` 下载。
> **企业 / 代理用户注意**：如果你的网络需要设置白名单，请把 `downloads.claude.ai`（以及 `https://downloads.claude.ai/claude-code-releases`）加进代理出站规则里。以前只放行了 `storage.googleapis.com` 或 npm 仓库的环境，需要更新规则，否则 `claude update` 和首次安装都会失败。在 Bedrock、Mantle、Vertex 和 Foundry 上，Claude Code 还会从 `downloads.claude.ai` 上的一个签名文件加载模型设置（v2.1.311）；设置 `CLAUDE_CODE_MODEL_CATALOG=off` 可以关掉这个行为。
## CLI 命令一览
| 命令 | 说明 | 示例 |
|------|------|------|
| `claude` | 启动交互式 REPL | `claude` |
| `claude "问题"` | 启动 REPL 并带上初始提示 | `claude "explain this project"` |
| `claude -p "问题"` | 打印模式——回答完就退出 | `claude -p "explain this function"` |
| `cat 文件 \| claude -p "问题"` | 处理管道传入的内容 | `cat logs.txt \| claude -p "explain"` |
| `claude -c` | 继续最近一次对话 | `claude -c` |
| `claude -c -p "问题"` | 在打印模式下继续对话 | `claude -c -p "check for type errors"` |
| `claude -r "<会话>" "问题"` | 按 ID 或名称恢复会话 | `claude -r "auth-refactor" "finish this PR"` |
| `claude update` | 更新到最新版本 | `claude update` |
| `/restart`（斜杠命令，别名 `/update`） | 重启 Claude Code 并恢复当前会话，让已安装的更新生效。限 Pro、Max、Ultra 套餐；限 macOS 或 Linux 原生安装，不支持 WSL（v2.1.288+） | `/restart` |
| `/doctor`（斜杠命令） | 诊断安装、配置和插件的健康状态。从 v2.1.116 起可以在 Claude 回复过程中打开，内联显示状态图标，按 `f` 键可自动修复发现的问题。v2.1.178 把界面刷新为扁平树状结构，状态图标更清晰，命令也更醒目 | 在 REPL 里运行 `/doctor` |
| `claude mcp` | 配置 MCP 服务器（v2.1.186+ 起还支持 `login`/`logout` 认证） | 见 [MCP 文档](../05-mcp/) |
| `claude mcp serve` | 把 Claude Code 当成 MCP 服务器来跑 | `claude mcp serve` |
| `claude agents` | 打开 **Agent 视图**（Research Preview，v2.1.139+）——多会话管理器，列出机器上每个 Claude Code 会话及其状态。详见下文 [Agent 视图](#agent-视图-claude-agents-v21139) | `claude agents` |
| `claude auto-mode defaults` | 以 JSON 形式打印自动模式的默认规则 | `claude auto-mode defaults` |
| `claude auto-mode reset` | 恢复默认的自动模式配置，会先确认（用 `--yes` 可跳过确认）（v2.1.212） | `claude auto-mode reset --yes` |
| `claude remote-control` | 启动一个远程控制服务器（服务器模式，没有本地交互会话；可服务多个会话，`--capacity` 默认 32） | `claude remote-control --name "My Project"` |
| `claude --remote-control [名称]` | 启动一个开启了远程控制的交互会话（别名 `--rc`） | `claude --rc` |
| `claude plugin` | 管理插件（安装、启用、禁用） | `claude plugin install my-plugin` |
| `claude plugin init <名称>` | 在 `~/.claude/skills/<名称>/` 创建新插件骨架（用户全局）——下个会话自动加载为 `<名称>@skills-dir`，不需要市场（v2.1.157+） | `claude plugin init my-plugin` |
| `claude plugin tag [路径]` | 为 `[路径]` 下的插件打一个 `{名称}--v{版本}` 的发布 git 标签，并校验 `plugin.json` 与所在市场的条目是否一致（v2.1.118+） | `claude plugin tag ./my-plugin` |
| `claude install [版本]` | 安装指定的原生二进制版本。可以是 `stable`、`latest` 或具体版本号 | `claude install 2.1.131` |
| `claude purge [路径]` | 删除某个项目的全部本地 Claude Code 状态（对话记录、任务、调试日志、文件编辑历史、提示历史，以及 `~/.claude.json` 里的条目）。不填 `[路径]` 会进入交互式选择。参数：`--dry-run` 预览、`-y/--yes` 跳过确认、`-i/--interactive` 逐项确认、`--all` 清理所有项目（v2.1.126+）——v2.1.288 由 `claude project purge` 改名而来，旧命令仍可用并会提示 | `claude purge ~/work/repo --dry-run` |
| `claude plugin prune` | 清理孤儿化的自动安装插件依赖（父插件已被删除）。`plugin uninstall --prune` 在卸载目标插件后也会做同样的级联清理（v2.1.121+） | `claude plugin prune` |
| `claude ultrareview [目标]` | 以非交互方式运行 `/ultrareview`。结果输出到 stdout，成功退出 0 / 失败退出 1 / 被 Ctrl-C 打断退出 130。`--json` 输出原始数据，`--timeout <分钟>` 覆盖默认的 45 分钟（v2.1.260 起），`--post` / `--no-post` 控制是否把结论回帖到 PR。在未信任的目录里会询问终端，否则退出 1；在脚本和 CI 中，在目标后加 `--trust-workspace`（v2.1.309+）。**需要 Claude Code v2.1.227 或更高版本** | `claude ultrareview 1234 --json --no-post` |
| `claude self-hosted-runner [setup\|doctor\|orchestrator]` | 在你自己的机器或容器上启动一个 runner，托管 Claude Code 云端会话。`setup` 是引导式的配置流程，`doctor` 诊断已部署的 runner，`orchestrator` 按需拉起 runner（`--shutdown-drain-sec`，v2.1.299，让收到 SIGTERM 后在途的轮询和拉起钩子跑完）。**限 Team 和 Enterprise 套餐；需要 v2.1.224 或更高版本。** Windows 上启动必须显式传 `--base-dir`（v2.1.229）。v2.1.307 起，checkout 钩子默认 30 分钟后停止，导致会话 setup 失败；可调高 `--checkout-hook-timeout-min` 或设为 `0`。v2.1.311 起，`--hold-idle-file <路径>` 和 `--max-hold-min <n>`（默认 `1440`，`0` 关闭）可在你的宿主机上报它遗留的运行进程时保持空闲会话 | `claude self-hosted-runner setup` |
| `claude auth login` | 登录（支持 `--email`、`--sso`）。v2.1.126 起，当浏览器回调无法连到 localhost 时（WSL2、SSH、容器），可以把 OAuth 码直接粘贴到终端作为兜底 | `claude auth login --email user@example.com` |
| `claude auth logout` | 退出当前账号 | `claude auth logout` |
| `claude auth status` | 查看登录状态（已登录退出码 0，未登录 1）；v2.1.318 起输出里包含 `loginExpiresAt`，即 claude.ai 登录凭据的到期日期 | `claude auth status` |
## 核心参数（Flags）
| 参数 | 说明 | 示例 |
|------|------|------|
| `-p, --print` | 输出回答后直接退出，不进入交互模式 | `claude -p "query"` |
| `-c, --continue` | 加载最近一次对话 | `claude --continue` |
| `-r, --resume` | 按 ID 或名称恢复指定会话 | `claude --resume auth-refactor` |
| `-v, --version` | 输出版本号 | `claude -v` |
| `--system-prompt-snapshot off` | 每次请求都重新渲染系统提示词，而不是复用会话里记录的那份。调试提示词文本时很有用（v2.1.257+） | `claude --system-prompt-snapshot off` |
| `-w, --worktree` | 在隔离的 git worktree 里启动。v2.1.233 起也接受 GitLab merge-request 链接和 GitHub PR 链接 | `claude -w` |
| `-n, --name` | 会话显示名称 | `claude -n "auth-refactor"` |
| `--from-pr <链接或编号>` | 恢复与某个 PR/MR 关联的会话。v2.1.119 起支持 GitHub（云 + 企业版）、GitLab MR 和 Bitbucket PR 链接；之前只支持 GitHub.com | `claude --from-pr 42` 或 `claude --from-pr https://gitlab.example.com/org/repo/-/merge_requests/17` |
| `--cloud [描述\|会话ID\|链接]` | 在 claude.ai 上按描述创建一个云会话，或按会话 ID / claude.ai/code 链接接入已有会话 | `claude --cloud "implement API"` |
| `--remote "任务"` | **已废弃**，是 `--cloud` 的旧别名（包括接入已有会话的写法）。请改用 `--cloud` | `claude --remote "implement API"` |
| `--remote-control, --rc` | 开启远程控制的交互会话 | `claude --rc` |
| `--teleport [会话]` | 在本地恢复一个网页端会话。不带参数会弹出选择器；传会话 ID 则直接恢复。需要 claude.ai 订阅 | `claude --teleport` |
| `--teammate-mode` | Agent 团队显示模式 | `claude --teammate-mode tmux` |
| `--bare` | 极简模式（跳过 hooks、skills、插件、MCP、自动记忆、CLAUDE.md） | `claude --bare` |
| `--safe-mode` | 启动时禁用所有自定义配置（CLAUDE.md、插件、skills、hooks、MCP），方便排查配置问题；也可以用 `CLAUDE_CODE_SAFE_MODE=1`（v2.1.169） | `claude --safe-mode` |
| `--restricted` | 把会话锁死，适合不可信或共享场景：移除内置的命令执行和代码运行工具以及 WebFetch，忽略用户/项目/本地设置，文件工具只限当前工作目录，并拒绝 `bypassPermissions` 和云会话。也可以用 `CLAUDE_CODE_RESTRICTED=1`（v2.1.248+） | `claude --restricted -p "summarize this repo"` |
| `--permission-mode auto` | 以自动权限模式启动（取代了 v2.1.111 起被移除的 `--enable-auto-mode`） | `claude --permission-mode auto` |
| `--channels` | 订阅 MCP channel 插件。条目必须写成 `plugin:<名称>@<市场>`，不接受裸名称 | `claude --channels plugin:discord@my-marketplace` |
| `--chrome` / `--no-chrome` | 启用/禁用 Chrome 浏览器集成 | `claude --chrome` |
| `--effort` | 设置思考投入级别 | `claude --effort high` |
| `--desktop` | 在 Claude 桌面应用里以当前目录打开会话；加 `--continue` 或 `--resume <id>` 可选择会话（v2.1.285） | `claude --desktop --continue` |
| `--init` / `--init-only` | `--init` 在会话前先运行初始化（Setup）钩子，仅打印模式；`--init-only` 运行 Setup 和 `SessionStart` 钩子后退出 | `claude -p --init "query"` |
| `--maintenance` | 会话前先运行维护（Setup）钩子（仅打印模式） | `claude -p --maintenance "query"` |
| `--disable-slash-commands` | 禁用所有 skills 和斜杠命令 | `claude --disable-slash-commands` |
| `--no-session-persistence` | 不保存会话（打印模式） | `claude -p --no-session-persistence "query"` |
| `--exclude-dynamic-system-prompt-sections` | 从系统提示词里去掉动态部分，提高提示缓存命中率 | `claude -p --exclude-dynamic-system-prompt-sections "query"` |
### 受限模式（`--restricted`，v2.1.248+）
`--restricted`（或 `CLAUDE_CODE_RESTRICTED=1`）适用于"替别人跑 claude"的场景——对方输入什么你控制不了，比如共享机器上的评测框架、外部贡献者触发的 CI 任务、演示机。它会做这几件事：
- **移除能执行命令或代码的工具**——Bash、PowerShell 和 REPL，以及 WebFetch，除非 `--tools` 显式点名保留。
- **忽略用户、项目、本地设置文件。** 托管设置和显式传入的 `--settings` 文件仍然生效，所以管理员保留控制权，而仓库里 check-in 的 `.claude/settings.json` 无法扩大沙箱范围。
- **把文件工具限制在工作目录内**，读写都跑不出你启动时所在的路径。
- **拒绝 `bypassPermissions`**，无论你怎么请求。
- **拒绝创建云会话**，受限运行没法把工作推到机器之外。
```bash
# 评测框架：没有 shell、没有网络抓取、不继承设置
claude --restricted -p "summarize the architecture of this repo"
# 同样的锁定，但特意保留一个工具
claude --restricted --tools WebFetch -p "check the linked RFC"
```
> **注意**：`--restricted` 比 `--permission-mode` 更"粗"——它是直接把工具删掉，而不是对它们做提示确认，所以受限会话没法在会话内部被放宽。
### 交互模式 vs 打印模式
```mermaid
graph LR
A["claude"] -->|默认| B["交互式 REPL"]
A -->|"-p 参数"| C["打印模式"]
B -->|特性| D["多轮对话<br>Tab 补全<br>历史记录<br>斜杠命令"]
C -->|特性| E["单次查询<br>可脚本化<br>可管道<br>JSON 输出"]
```
**交互模式**（默认）：
```bash
# 启动交互会话
claude
# 带初始提示启动
claude "explain the authentication flow"
```
**打印模式**（非交互）：
```bash
# 问一个问题，回答完就退出
claude -p "what does this function do?"
# 处理文件内容
cat error.log | claude -p "explain this error"
# 和其他工具串联
claude -p "list todos" | grep "URGENT"
```
## 模型与配置
| 参数 | 说明 | 示例 |
|------|------|------|
| `--model` | 指定模型（sonnet、opus、haiku 或完整名称） | `claude --model opus` |
| `--fallback-model` | 主模型过载/不可用时自动切换的备用模型；可通过 `fallbackModel` 设置最多配三个。v2.1.166 起交互会话也支持（之前仅打印模式） | `claude -p --fallback-model sonnet "query"` |
| `--agent` | 为会话指定 agent | `claude --agent my-custom-agent` |
| `--agents` | 用 JSON 定义自定义子代理 | 见 [Agents 配置](#agents-配置) |
| `--effort` | 设置投入级别（low、medium、high、xhigh、max） | `claude --effort xhigh` |
### 模型选择示例
```bash
# 复杂任务用 Opus 5.5
claude --model opus "design a caching strategy"
# 快速任务用 Haiku（v2.1.293 起 Anthropic API 上是 Haiku 5.5；Bedrock、Vertex、Foundry 上是 Haiku 4.5）
claude --model haiku -p "format this JSON"
# 完整模型名
claude --model claude-sonnet-4-6 "review this code"
# 加备用模型保证可靠性
claude -p --model opus --fallback-model sonnet "analyze architecture"
# 用 opusplan（Opus 做规划，Sonnet 干活）
claude --model opusplan "design and implement the caching layer"
```
> **网关模型发现（v2.1.129+，需手动开启）**：当 `ANTHROPIC_BASE_URL` 指向 Anthropic 兼容网关时，设置 `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1`，`/model` 列表就会从网关的 `/v1/models` 接口拉取。不设这个环境变量时，`/model` 会退回到内置静态列表。之所以是手动开启（v2.1.129 改回来的），是因为发现接口可能暴露用户无权使用的模型；v2.1.126 曾默认开启，后来被撤销。
> **自定义 base URL 下的 1M 上下文（v2.1.285）**：当 `ANTHROPIC_BASE_URL` 指向自定义端点时，会话现在也会用支持 1M 上下文的模型（Opus 4.7+、Sonnet 5+、Fable）。如果你的网关只支持 200K，运行 `/autocompact 200k`。
> **第三方供应商默认 1M 上下文（v2.1.287）**：Opus 4.7+ 和 Fable 在 Amazon Bedrock、Google Vertex AI、Microsoft Foundry 及 Claude 应用网关上默认使用 1M 上下文窗口，不需要 `[1m]` 后缀。想保持 200K 就设 `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`。
> **组织默认模型（v2.1.196）**：管理员设置了组织默认模型后，`/model` 会标成 "Org default"（或 "Role default"）。
## 系统提示词自定义
| 参数 | 说明 | 示例 |
|------|------|------|
| `--system-prompt` | 整个替换默认提示词 | `claude --system-prompt "You are a Python expert"` |
| `--system-prompt-file` | 从文件加载提示词，替换默认提示词 | `claude -p --system-prompt-file ./prompt.txt "query"` |
| `--append-system-prompt` | 追加到默认提示词后面 | `claude --append-system-prompt "Always use TypeScript"` |
| `--append-subagent-system-prompt` | 给每个子代理的系统提示词追加文字（非交互） | `claude -p --append-subagent-system-prompt "Cite sources" "query"` |
| `--append-subagent-system-prompt-file` | （v2.1.261）从文件加载那段追加文字，适合太长放不进命令行的提示词。仅非交互模式，**不能**与 `--append-subagent-system-prompt` 同时用 | `claude -p --append-subagent-system-prompt-file ./subagent-rules.txt "query"` |
### 系统提示词示例
```bash
# 完全自定义人设
claude --system-prompt "You are a senior security engineer. Focus on vulnerabilities."
# 追加具体指令
claude --append-system-prompt "Always include unit tests with code examples"
# 从文件加载复杂提示词
claude -p --system-prompt-file ./prompts/code-reviewer.txt "review main.py"
```
### 系统提示词参数对比
| 参数 | 行为 | 交互模式 | 打印模式 |
|------|------|----------|----------|
| `--system-prompt` | 整体替换默认系统提示词 | ✅ | ✅ |
| `--system-prompt-file` | 用文件里的提示词替换 | ✅ | ✅ |
| `--append-system-prompt` | 追加到默认系统提示词 | ✅ | ✅ |
**所有系统提示词参数在交互和打印模式下都可用（文件形式从 v2.1.69 起）。`--system-prompt` 和 `--system-prompt-file` 是替换默认提示词；append 系列是往后面加。**
## 工具与权限管理
| 参数 | 说明 | 示例 |
|------|------|------|
| `--tools` | 限制可用的内置工具 | `claude -p --tools "Bash,Edit,Read" "query"` |
| `--allowedTools` | 不经提示直接执行的工具 | `"Bash(git log:*)" "Read"` |
| `--disallowedTools` | 从上下文里移除的工具 | `"Bash(rm:*)" "Edit"` |
| `--dangerously-skip-permissions` | 跳过所有权限确认 | `claude --dangerously-skip-permissions` |
| `--permission-mode` | 以指定权限模式启动 | `claude --permission-mode auto` |
| `--permission-prompt-tool` | 在打印模式下由某个 MCP 工具来回答权限确认；要传完整的 `mcp__<服务器>__<工具>` 名称，且来自本次运行加载的服务器 | `claude -p --mcp-config ./mcp.json --permission-prompt-tool mcp__permissions__approve "query"` |
| `--permission-prompts` | （v2.1.259）打印模式下谁来回答权限确认。默认 `host` 会发给 Agent SDK 宿主或 `--permission-prompt-tool` 指定的工具；没人能回答时传 `none`，直接拒绝 | `claude -p --permission-prompts none "query"` |
> **v2.1.111 更新**：`--enable-auto-mode` 已移除；自动模式默认已加入 `Shift+Tab` 循环——想直接以它启动就用 `--permission-mode auto`。

> **Glob / Grep 脚注（v2.1.113+）**：在 macOS/Linux 原生构建上，`Glob` 和 `Grep` 由 Bash 工具调用内嵌的 `bfs` 和 `ugrep` 二进制来提供，不再是独立的一等工具。Windows 和 npm 打包（JS）安装仍然是独立工具。子代理的 `allowedTools` / `disallowedTools` 配置里这种替换是透明的——任何平台上你都可以继续写 `Glob` / `Grep`。

> **PowerShell 自动放行（v2.1.119）**：PowerShell 工具的命令现在可以像 Bash 一样在权限模式里自动放行。用你熟悉的 `Bash(...)` 匹配语法来限定 PowerShell 权限即可，比如 `PowerShell(Get-ChildItem:*)`。

> **恢复会话时也认 `--permission-mode`（v2.1.132+）**：`claude -p --continue --permission-mode plan`（以及 `--resume`）现在会遵守这个参数。之前恢复会话时 `--permission-mode` 会被悄悄丢掉，一个计划模式的会话不带参数恢复就会悄悄降级——已修复。

> **权限加固（v2.1.214）**：使用 daemon 重定向参数（如 `--url`、`--connection`、`--identity`）的 Docker/Podman 命令，现在需要权限确认而不是自动运行。使用 `-m`/`--magic-file` 或 `-f`/`--files-from` 的 `file` 命令同样需要确认。超过 10000 字符的 Bash 命令一律提示确认，不管有没有放行规则。

> **权限加固（v2.1.319–v2.1.321）**：Bash 工具在运行带非查询/展示类参数的 `which` 时会先询问；包裹在纯 `timeout 时长` 里的只读命令（如 `timeout 30 rg foo`）不再提示；当更宽的拒绝规则已覆盖某命令时，会话里精确的 Bash/PowerShell ask 规则会被拒绝而不是询问（v2.1.319）。按路径写的 `cp`/`mv`（如 `/bin/cp`）享有与 `cp`、`mv` 相同的路径检查，且拒绝规则和受保护文件提示现在也会作用于复制/移动进目录时写出的那个文件（v2.1.321）。

> **权限加固（v2.1.323）**：Claude Code 启动时会警告形如 `Bash(PORT=* npm run dev)` 这种变量值里带 `*` 的 Bash 放行规则。它会修复形如 `Bash(ls*)` 这种带尾随通配、有时会跳过确认的放行规则；点名变量的规则如 `Bash(NODE_ENV*)` 现在会询问。Bash 的 deny 和 ask 规则不再漏掉经 `sudo`、`env` 等包装器运行的命令，也修复了 Write/Edit 工具可能写到被 `Read` deny 规则覆盖的路径的情况。设置了 `plansDirectory` 后，无法确认留在项目内的计划文件写入会被拒绝。对写入敏感路径（如 `.git`、`.claude`）的命令，Bash 提示不再提供"不再询问"选项（因为保存的规则并不阻止下一次提示）；对疑似含密钥的放行规则、或会被保存到 git 跟踪的 `settings.local.json` 的"不再询问"，只在当前会话有效、不会保存。

> **权限加固（v2.1.325）**：在非本项目或未信任的仓库里，只读 git 命令现在会先询问；想无提示地运行，请用 `--add-dir` 指定那个仓库，而不是 `additionalDirectories` 设置。相对路径的 deny/ask 规则（如 `Read(./.env)`）在 `cd` 之后仍然覆盖项目，且现在也适用于新增目录。某些此前无需询问的复合 Bash 命令现在会询问；一条 Bash 放行规则不能再运行与它所写名称不同的程序；一些之前未作用于特定 Bash 命令的 deny/ask 规则现在会生效。设置了 `plansDirectory` 后，已批准但目标文件夹放不下的计划编辑会保存到默认计划文件夹，并给出警告说明位置和原因。这些来自更新日志；权限文档尚未列出 git 和新增目录的变更。
### 权限示例
```bash
# 代码评审用只读模式
claude --permission-mode plan "review this codebase"
# 只给安全工具
claude --tools "Read,Grep,Glob" -p "find all TODO comments"
# 特定 git 命令免提示
claude --allowedTools "Bash(git status:*)" "Bash(git log:*)"
# 拦下危险操作
claude --disallowedTools "Bash(rm -rf:*)" "Bash(git push --force:*)" "help me clean up this project"
```
> **参数匹配 `Tool(param:value)`（v2.1.178）**：权限规则格式是 `Tool`（每次使用）或 `Tool(限定符)`。从 v2.1.178 起，限定符可以匹配工具的**输入参数**，而不仅仅是命令或路径模式——即支持通配符的 `Tool(param:value)` 形式。它把你已有的 `Bash(...)` 命令前缀匹配（如 `Bash(npm run test *)`）和 `Read(...)` 路径 glob（如 `Read(./.env.*)`）推广到其他工具的参数上。写规则前请查看 [权限参考](https://code.claude.com/docs/en/settings) 里各工具的示例字符串，因为参数名因工具而异。
## 输出与格式
| 参数 | 说明 | 选项 | 示例 |
|------|------|------|------|
| `--output-format` | 指定输出格式（打印模式） | `text`、`json`、`stream-json` | `claude -p --output-format json "query"` |
| `--input-format` | 指定输入格式（打印模式） | `text`、`stream-json` | `claude -p --input-format stream-json` |
| `--verbose` | 开启详细日志 | | `claude --verbose` |
| `--include-partial-messages` | 包含流式事件 | 需要 `stream-json` | `claude -p --output-format stream-json --include-partial-messages "query"` |
| `--forward-subagent-text` | 把子代理的文字输出转发进流。v2.1.219 起，深度 2 及以下的子代理也会转发，以其父级 `Agent` `tool_use` id 作为键（这是观察 `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` 默认开启的嵌套的方式） | 需要 `stream-json` | `claude -p --output-format stream-json --forward-subagent-text "query"` |
| `--json-schema` | 返回符合 schema 且经过校验的 JSON | | `claude -p --json-schema '{"type":"object"}' "query"` |
| `--max-budget-usd` | 打印模式的最大花费。v2.1.217 起，达到上限还会停掉正在运行的后台子代理并拒绝新的拉起（之前后台代理会超限继续跑） | | `claude -p --max-budget-usd 5.00 "query"` |
### 输出格式示例
```bash
# 纯文本（默认）
claude -p "explain this code"
# JSON，给程序用
claude -p --output-format json "list all functions in main.py"
# 流式 JSON，实时处理
claude -p --output-format stream-json "generate a long report"
# 带 schema 校验的结构化输出
claude -p --json-schema '{"type":"object","properties":{"bugs":{"type":"array"}}}' \
"find bugs in this code and return as JSON"
```
## 工作区与目录
| 参数 | 说明 | 示例 |
|------|------|------|
| `--add-dir` | 添加额外工作目录 | `claude --add-dir ../apps ../lib` |
| `--setting-sources` | 逗号分隔的设置来源 | `claude --setting-sources user,project` |
| `--settings` | 从文件或 JSON 加载设置。文件不得超过 2 MiB（v2.1.214） | `claude --settings ./settings.json` |
| `--plugin-dir` | 从目录加载插件（可重复）。v2.1.265 起还接受一个**插件文件夹**——每个含清单的子文件夹都会加载，会话运行期间新增/移除的子目录也会被识别 | `claude --plugin-dir ./my-plugin` |
> **`/config` 持久化（v2.1.119）**：在 `/config` 里交互式做的修改，现在会写入 `~/.claude/settings.json` 并按正常的优先级链生效（policy → local → project → user）。v2.1.119 之前，有些 `/config` 修改只在会话内有效。完整的优先级顺序见 [Memory & Settings](../02-memory/README.md)。
### 多目录示例
```bash
# 跨多个项目目录工作
claude --add-dir ../frontend ../backend ../shared "find all API endpoints"
# 加载自定义设置
claude --settings '{"model":"opus","verbose":true}' "complex task"
```
## MCP 配置
| 参数 | 说明 | 示例 |
|------|------|------|
| `--mcp-config` | 从 JSON 加载 MCP 服务器 | `claude --mcp-config ./mcp.json` |
| `--strict-mcp-config` | 只用指定的 MCP 配置 | `claude --strict-mcp-config --mcp-config ./mcp.json` |
| `--channels` | 订阅 MCP channel 插件。条目必须带 `plugin:<名称>@<市场>` 标签，裸名称会被拒绝 | `claude --channels plugin:discord@my-marketplace` |
### MCP 示例
```bash
# 加载 GitHub MCP 服务器
claude --mcp-config ./github-mcp.json "list open PRs"
# 严格模式——只用指定的服务器
claude --strict-mcp-config --mcp-config ./production-mcp.json "deploy to staging"
```
## 会话管理
| 参数 | 说明 | 示例 |
|------|------|------|
| `--session-id` | 使用指定会话 ID（UUID） | `claude --session-id "550e8400-..."` |
| `--fork-session` | 恢复时创建新会话（分叉） | `claude --resume abc123 --fork-session` |
### 会话示例
```bash
# 继续上次对话
claude -c
# 恢复命名会话
claude -r "feature-auth" "continue implementing login"
# 分叉会话做实验
claude --resume feature-auth --fork-session "try alternative approach"
# 使用具体会话 ID
claude --session-id "550e8400-e29b-41d4-a716-446655440000" "continue"
```
> **v2.1.299**：退出时打印的恢复命令用会话 ID 指名会话。v2.1.317 起还会在 `--resume` 前复述你启动时用的参数（如 `--chrome --debug`）。
### 会话分叉
从已有会话分出一个分支做实验：
```bash
# 分叉会话试试别的思路
claude --resume abc123 --fork-session "try alternative implementation"
# 带自定义消息分叉
claude -r "feature-auth" --fork-session "test with different architecture"
```
**适用场景：**
- 不丢原会话的前提下尝试别的实现
- 并行试验不同方案
- 从成功的工作里分出分支做变体
- 测试破坏性改动而不影响主会话

原会话保持不变，分叉出来的成为一个独立的新会话。
### 项目状态清理（v2.1.126+）
`claude purge` 会删除某个项目的全部本地 Claude Code 状态——对话记录、任务列表、调试日志、文件编辑历史、提示历史行，以及 `~/.claude.json` 里该项目的条目。v2.1.288 之前叫 `claude project purge`；旧名字仍可用并会打印提示。先用 `--dry-run` 预览要删什么；`--all` 会遍历机器上每个项目。
```bash
# 预览将删除的内容（安全）
claude purge ~/work/repo --dry-run
# 删除指定项目的状态，不询问
claude purge ~/work/repo --yes
# 交互式遍历所有项目
claude purge --all --interactive
```
## 高级功能
| 参数 | 说明 | 示例 |
|------|------|------|
| `--chrome` | 启用 Chrome 浏览器集成 | `claude --chrome` |
| `--no-chrome` | 禁用 Chrome 浏览器集成 | `claude --no-chrome` |
| `--ide` | 有 IDE 就自动连接 | `claude --ide` |
| `--max-turns` | 限制代理轮数（非交互） | `claude -p --max-turns 3 "query"` |
| `--debug` | 开启带过滤的调试模式（过滤只在 `=` 形式下生效） | `claude --debug=api,mcp` |
| `--enable-lsp-logging` | 开启详细的 LSP 日志 | `claude --enable-lsp-logging` |
| `--betas` | API 请求的 beta 头 | `claude --betas interleaved-thinking` |
| `--plugin-dir` | 从目录加载插件（可重复）。v2.1.265 起也接受插件文件夹 | `claude --plugin-dir ./my-plugin` |
| `--effort` | 设置思考投入级别 | `claude --effort high` |
| `--bare` | 极简模式（跳过 hooks、skills、插件、MCP、自动记忆、CLAUDE.md） | `claude --bare` |
| `--channels` | 订阅 MCP channel 插件（须带 `plugin:<名称>@<市场>` 标签） | `claude --channels plugin:discord@my-marketplace` |
| `--tmux` | 为 worktree 创建 tmux 会话（需配合 `--worktree`） | `claude --worktree feature-x --tmux` |
| `--fork-session` | 恢复时创建新会话 ID | `claude --resume abc --fork-session` |
| `--max-budget-usd` | 最大花费（打印模式）；达到上限时也会停掉后台子代理（v2.1.217） | `claude -p --max-budget-usd 5.00 "query"` |
| `--json-schema` | 经过校验的 JSON 输出 | `claude -p --json-schema '{"type":"object"}' "q"` |
| `--ax-screen-reader` | 面向屏幕阅读器的纯文本渲染模式（v2.1.208） | `claude --ax-screen-reader` |
### 平台与主题说明（v2.1.111）
- **Windows 上的 PowerShell 工具**：专用的 PowerShell 工具正在 Windows 上推出，可通过环境变量控制。
- **自动（跟随终端）主题**：新的"Auto (match terminal)"主题让 Claude Code 的明暗外观与终端同步。
- **更少的权限提示**：带 glob 的只读 Bash 命令（如 `ls *.ts`），以及以 `cd <项目目录> &&` 开头的命令，不再触发权限提示。
### 高级示例
```bash
# 限制自主操作轮数
claude -p --max-turns 5 "refactor this module"
# 调试 API 调用
claude --debug=api "test query"
# 启用 IDE 集成
claude --ide "help me with this file"
```
## Agents 配置
`--agents` 参数接受一个 JSON 对象，为会话定义自定义子代理。从 **v2.1.243** 起，`--agents` 遇到非法 JSON 或非法 agent 定义时不再默默忽略——它会报清楚错误后退出，和 `--mcp-config` 的行为保持一致。
### Agents JSON 格式
```json
{
  "agent名称": {
    "description": "必填：什么时候调用这个 agent",
    "prompt": "必填：该 agent 的系统提示词",
    "tools": ["可选", "工具", "数组"],
    "model": "可选: sonnet|opus|haiku"
  }
}
```
**必填字段：**
- `description` — 用自然语言说明这个 agent 何时该被使用
- `prompt` — 定义 agent 角色和行为的系统提示词
**可选字段：**
- `tools` — 可用工具数组（省略则继承全部）
- 格式：`["Read", "Grep", "Glob", "Bash"]`
- `model` — 使用的模型：`sonnet`、`opus` 或 `haiku`
### 完整 Agents 示例
```json
{
  "code-reviewer": {
    "description": "专家代码评审。代码改动后主动使用。",
    "prompt": "You are a senior code reviewer. Focus on code quality, security, and best practices.",
    "tools": ["Read", "Grep", "Glob", "Bash"],
    "model": "sonnet"
  },
  "debugger": {
    "description": "错误和测试失败的调试专家。",
    "prompt": "You are an expert debugger. Analyze errors, identify root causes, and provide fixes.",
    "tools": ["Read", "Edit", "Bash", "Grep"],
    "model": "opus"
  },
  "documenter": {
    "description": "生成指南的文档专家。",
    "prompt": "You are a technical writer. Create clear, comprehensive documentation.",
    "tools": ["Read", "Write"],
    "model": "haiku"
  }
}
```
### Agents 命令示例
```bash
# 行内定义自定义 agents
claude --agents '{
  "security-auditor": {
    "description": "Security specialist for vulnerability analysis",
    "prompt": "You are a security expert. Find vulnerabilities and suggest fixes.",
    "tools": ["Read", "Grep", "Glob"],
    "model": "opus"
  }
}' "audit this codebase for security issues"
# 从文件加载 agents
claude --agents "$(cat ~/.claude/agents.json)" "review the auth module"
# 与其他参数组合
claude -p --agents "$(cat agents.json)" --model sonnet "analyze performance"
```
### Agent 优先级
存在多个 agent 定义时，按以下优先级加载：
1. **CLI 定义**（`--agents` 参数）— 会话级
2. **项目级**（`.claude/agents/`）— 当前项目
3. **用户级**（`~/.claude/agents/`）— 所有项目

CLI 定义的 agent 在会话内覆盖项目和用户 agent。名称冲突时项目级覆盖用户级。包含插件级 agent 的完整优先级表见 [Lesson 04 — Subagents](../04-subagents/README.md#file-locations)。
### Agent 视图（`claude agents`，v2.1.139+）
> **Research Preview** —— 功能已稳定到可以日常使用，但仍可能变化。

`claude agents` 会打开 **Agent 视图**——一个列表，展示机器上每个 Claude Code 会话及其当前状态（`running`、`blocked on you`、`done`）。当你跑后台代理、定时任务或 `--bg` 启动的会话时，它就是代替"一堆终端标签页"的方案。
```bash
# 打开 Agent 视图
claude agents
```
从视图派发会话（或用 `claude --bg <提示>`），可以传和 `claude` 一样的配置参数。为 Agent 视图派发路径新引入的参数：
| 参数 | 起始版本 | 说明 |
|------|----------|------|
| `--cwd <路径>` | v2.1.141 | 把会话列表（或新会话）限定到某个工作目录 |
| `--add-dir <路径>` | v2.1.142 | 给派发的会话添加工作目录 |
| `--settings <路径>` | v2.1.142 | 派发会话使用指定的 `settings.json` |
| `--mcp-config <路径>` | v2.1.142 | 派发会话使用指定的 MCP 配置 |
| `--plugin-dir <路径>` | v2.1.142 | 派发会话使用指定的插件目录 |
| `--permission-mode <模式>` | v2.1.142 | 设置派发会话的权限模式（`plan`、`acceptEdits`、`auto` 等） |
| `--model <模型>` | v2.1.142 | 为派发会话固定模型 |
| `--effort <级别>` | v2.1.142 | 设置派发会话的起始投入级别（`low`/`medium`/`high`/`xhigh`/`max`）——会话内选择的级别或 `CLAUDE_CODE_EFFORT_LEVEL` 优先级更高 |
| `--dangerously-skip-permissions` | v2.1.142 | 派发会话不做权限确认（仅在沙箱中使用） |
| `--agent <名称>` | — | 派发提示未指名时使用的子代理（通过 `@名称` 或首词）；默认取 `agent` 设置，否则用内置 `claude` agent |
| `--json` | v2.1.145 | 以机器可读的 JSON 打印 agent 列表，方便脚本化（状态栏、会话选择器、tmux-resurrect 集成等） |
v2.1.321 之前，在 `agents` 之前连同 `--verbose` 之类的参数一起输入的 `--permission-mode`、`--dangerously-skip-permissions`、`--model`、`--effort` 和 `--agent` 会被忽略。会话完成工作但还开着后台 shell 的，会从"Working"变为"Completed"（v2.1.141 修复）。在已附着的 agent 会话里，`Shift+Tab` 可循环切换包括自动模式在内的权限模式（v2.1.143）。
**GitLab merge request（v2.1.233）** —— Agent 视图现在也识别 GitLab MR 链接，并把 merge request 显示为 `!N`（GitHub pull request 仍是 `#N`）。同一版本也让 `--worktree` 接受 GitLab MR 链接。
**固定会话** —— 在 `claude agents` 里按 `Ctrl+T` 可固定某个会话（v2.1.147）。被固定的后台会话空闲时保持存活，会原地重启以应用 Claude Code 更新，且内存紧张时比未固定会话更晚被清理。（这个 `Ctrl+T` 只在 Agent 视图有效；主会话里它是切换任务列表视图。）
**新会话默认值（v2.1.299）** —— 在 agent 视图中，`/effort` 和 `/fast` 设置新会话的起始状态；裸的 `/model`、`/effort` 或 `/fast` 会打开选择器。
---
## 高价值使用场景
### 1. CI/CD 集成
把 Claude Code 用在你的 CI/CD 流水线里，做自动化代码评审、测试和文档。
**GitHub Actions 示例：**
```yaml
name: AI Code Review
on: [pull_request]
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code
      - name: Run Code Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude -p --output-format json \
            --max-turns 5 \
            "Review the changes in this PR for:
            - Security vulnerabilities
            - Performance issues
            - Code quality
            Output as JSON with 'issues' array" > review.json
      - name: Post Review Comment
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const review = JSON.parse(fs.readFileSync('review.json', 'utf8'));
            // 处理并发布评审评论
```
**Jenkins 流水线：**
```groovy
pipeline {
  agent any
  stages {
    stage('AI Review') {
      steps {
        sh '''
          claude -p --output-format json \
            --max-turns 3 \
            "Analyze test coverage and suggest missing tests" \
            > coverage-analysis.json
        '''
      }
    }
  }
}
```
**无头 `ultrareview`（需要 v2.1.227+；`--trust-workspace` 需要 v2.1.309+）：**
```yaml
# .github/workflows/ultrareview.yml
# 检出一个你信任的分支，比如 actions/checkout 加 `ref: ${{ github.base_ref }}`；
# ultrareview 会在云端克隆 PR 本身。
- name: Claude ultrareview
  run: claude ultrareview ${{ github.event.pull_request.number }} --trust-workspace --json --no-post > review.json
```
`claude ultrareview` 在评审完成时退出 0（无论有没有发现），启动失败、出错、超时或目录不受信任时退出 1，在拉起评审、等待结果或发布 `--post` 评论时按 Ctrl-C 退出 130。所以请基于 `review.json` 里的发现来卡 PR，而不是看退出码。在 CI 里没法询问你是否信任这次 checkout，所以从 v2.1.309 起它会以 `Error: Workspace not trusted` 退出 1，除非你在 PR 编号或基础分支后面加 `--trust-workspace`（不带值），或在任务环境里设 `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1`。两者都只在信任的 checkout 上使用。用 `--timeout <分钟>` 覆盖 45 分钟默认值（v2.1.260 起）。`--post` 会把完成的发现贴到 PR；`--no-post` 只留在 stdout——当你想用后续 CI 步骤自行排版报告时用它。
### 2. 脚本管道
把文件、日志、数据通过管道喂给 Claude 分析。
**日志分析：**
```bash
# 分析错误日志
tail -1000 /var/log/app/error.log | claude -p "summarize these errors and suggest fixes"
# 从访问日志找模式
cat access.log | claude -p "identify suspicious access patterns"
# 分析 git 历史
git log --oneline -50 | claude -p "summarize recent development activity"
```
**代码处理：**
```bash
# 评审指定文件
cat src/auth.ts | claude -p "review this authentication code for security issues"
# 生成文档
cat src/api/*.ts | claude -p "generate API documentation in markdown"
# 找 TODO 并排优先级
grep -r "TODO" src/ | claude -p "prioritize these TODOs by importance"
```
### 3. 多会话工作流
用多个对话线程管理复杂项目。
```bash
# 开一个功能分支会话
claude -r "feature-auth" "let's implement user authentication"
# 之后继续这个会话
claude -r "feature-auth" "add password reset functionality"
# 分叉试试 OAuth 方案
claude --resume feature-auth --fork-session "try OAuth instead"
# 切到另一个功能会话
claude -r "feature-payments" "continue with Stripe integration"
```
### 4. 自定义 Agent 配置
为团队工作流定义专用 agent。
```bash
# 把 agents 配置存到文件
cat > ~/.claude/agents.json << 'EOF'
{
  "reviewer": {
    "description": "Code reviewer for PR reviews",
    "prompt": "Review code for quality, security, and maintainability.",
    "model": "opus"
  },
  "documenter": {
    "description": "Documentation specialist",
    "prompt": "Generate clear, comprehensive documentation.",
    "model": "sonnet"
  },
  "refactorer": {
    "description": "Code refactoring expert",
    "prompt": "Suggest and implement clean code refactoring.",
    "tools": ["Read", "Edit", "Glob"]
  }
}
EOF
# 会话中使用 agents
claude --agents "$(cat ~/.claude/agents.json)" "review the auth module"
```
### 5. 批量处理
用统一配置处理多个查询。
```bash
# 逐个处理文件
for file in src/*.ts; do
  echo "Processing $file..."
  claude -p --model haiku "summarize this file: $(cat $file)" >> summaries.md
done
# 批量代码评审
find src -name "*.py" -exec sh -c '
  echo "## $1" >> review.md
  cat "$1" | claude -p "brief code review" >> review.md
' _ {} \;
# 给所有模块生成测试
for module in $(ls src/modules/); do
  claude -p "generate unit tests for src/modules/$module" > "tests/$module.test.ts"
done
```
### 6. 安全敏感的开发
用权限控制保证安全运行。
```bash
# 只读安全审计
claude --permission-mode plan \
  --tools "Read,Grep,Glob" \
  "audit this codebase for security vulnerabilities"
# 拦截危险命令
claude --disallowedTools "Bash(rm:*)" "Bash(curl:*)" "Bash(wget:*)" \
  "help me clean up this project"
# 受限自动化
claude -p --max-turns 2 \
  --allowedTools "Read" "Glob" \
  "find all hardcoded credentials"
```
### 7. JSON API 集成
用 `jq` 解析，把 Claude 当成可编程 API。
```bash
# 获取结构化分析
claude -p --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array"},"complexity":{"type":"string"}}}' \
  "analyze main.py and return function list with complexity rating"
# 配合 jq 处理（schema 输出在 .structured_output 里）
claude -p --output-format json \
  --json-schema '{"type":"object","properties":{"endpoints":{"type":"array"}}}' \
  "list all API endpoints" | jq '.structured_output.endpoints[]'
# 在脚本中使用
RESULT=$(claude -p --output-format json \
  --json-schema '{"type":"object","properties":{"secure":{"type":"boolean"},"issues":{"type":"array"}},"required":["secure","issues"]}' \
  "is this code secure?" < code.py)
if echo "$RESULT" | jq -e '.structured_output.secure == false' > /dev/null; then
  echo "Security issues found!"
  echo "$RESULT" | jq '.structured_output.issues[]'
fi
```
### jq 解析示例
用 `jq` 解析 Claude 的 JSON 输出。回答文本在 `.result` 里；用 `--json-schema` 时，校验过的对象在 `.structured_output` 里（下面的 `$SCHEMA` 代表一个定义了各过滤器所需字段的 schema）：
```bash
# 提取回答文本
claude -p --output-format json "analyze this code" | jq -r '.result'
# 过滤数组元素
claude -p --output-format json --json-schema "$SCHEMA" "list issues" | jq -r '.structured_output.issues[] | select(.severity=="high")'
# 提取多个字段
claude -p --output-format json --json-schema "$SCHEMA" "describe the project" | jq -r '.structured_output | {name, version, description}'
# 转成 CSV
claude -p --output-format json --json-schema "$SCHEMA" "list functions" | jq -r '.structured_output.functions[] | [.name, .lineCount] | @csv'
# 条件处理
claude -p --output-format json --json-schema "$SCHEMA" "check security" | jq 'if (.structured_output.vulnerabilities | length) > 0 then "UNSAFE" else "SAFE" end'
# 提取嵌套值
claude -p --output-format json --json-schema "$SCHEMA" "analyze performance" | jq '.structured_output.metrics.cpu.usage'
# 处理整个数组
claude -p --output-format json --json-schema "$SCHEMA" "find todos" | jq '.structured_output.todos | length'
# 转换输出
claude -p --output-format json --json-schema "$SCHEMA" "list improvements" | jq '.structured_output.improvements | map({title: .title, priority: .priority})'
```
存储了 claude.ai 登录时，JSON 结果还带 `credential_expires_at`；从登录到期前 10 天起，文本输出会在 stderr 打一行警告（v2.1.318）。
---
## 模型
Claude Code 支持多种能力不同的模型：
| 模型 | ID | 上下文窗口 | 说明 |
|------|-----|------------|------|
| Opus 5.5 | `claude-opus-5-5` | 1M tokens | v2.1.280 起在 Pro、Max、Ultra、Team、Enterprise、Anthropic API、Claude Platform on AWS、Amazon Bedrock 和 Google Cloud's Agent Platform 上的默认模型及默认 Opus（Pro 和 Team Standard 之前默认 Sonnet 5）；Microsoft Foundry 上 `opus` 仍解析为 Opus 4.6，`default` 为 Sonnet 4.5。自适应投入级别 `low → max`，默认 `medium`；思考不可关闭。需要 v2.1.280+ |
| Sonnet 5.5 | `claude-sonnet-5-5` | 1M tokens | v2.1.284 起在 Anthropic API 上是默认 Sonnet 模型（`sonnet` 别名在此解析为它）；自适应投入级别 `low → max`，默认 `medium`；思考不可关闭；不支持快速模式。需要 v2.1.284+ |
| Haiku 5.5 | `claude-haiku-5-5` | 1M tokens | v2.1.293 起在 Anthropic API 上是默认 Haiku（`haiku` 别名在此解析为它；Bedrock、Vertex、Foundry 及 Claude Platform on AWS 上仍解析为 Haiku 4.5）；自适应投入级别 `low → max`，默认 `medium`；思考不可关闭。需要 v2.1.293+ |
| Sonnet 5 | `claude-sonnet-5` | 1M tokens | 从 v2.1.197 到 v2.1.280 是 Pro / Team Standard 席位的默认模型，之后这些套餐转向 Opus 5.5；原生 1M-token 上下文窗口 |
| Opus 5 | `claude-opus-5` | 1M tokens | 从 v2.1.219 到 v2.1.280 是默认 Opus 模型（现在是 Opus 5.5）；仍可选；自适应投入级别 `low → max`，默认 `high` |
| Opus 4.8 | `claude-opus-4-8` | 1M tokens | 上一代旗舰 Opus，仍可选；自适应投入级别 `low → max`；默认投入 `high`（v2.1.154） |
| Sonnet 4.6 | `claude-sonnet-4-6` | 1M tokens | 速度与能力的平衡；Pro/Max 订阅者的默认投入从 `medium` 提升到 `high`（v2.1.117） |
| Haiku 4.5 | `claude-haiku-4-5` | 200K tokens | 上一代 Haiku，仍是 Bedrock、Vertex、Foundry 和 Claude Platform on AWS 上的 `haiku` 别名；无投入级别 |
| Fable 5.2 | `claude-fable-5-2` | 1M tokens | v2.1.321 起的当前 Fable 模型；`fable` 别名解析为它，Claude 应用网关会话除外（那里是 Fable 5）；默认投入 `medium`；支持快速模式。需要 v2.1.321+ |
| Fable 5.1 | `claude-fable-5-1` | — | 上一代 Fable 模型（`fable` 别名从 v2.1.257 到 v2.1.321 指向它）；用 `/model claude-fable-5-1` 选择。需要 v2.1.257+ |
| Fable 5 | `claude-fable-5` | — | Mythos 级模型，v2.1.170 起安全地开放使用 |
> **注意**：Sonnet 4.5 将于 2026 年 11 月 30 日在 Claude API、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic 托管）和 Microsoft Foundry 上退役；Amazon Bedrock 和 Google Cloud's Agent Platform 自定时间。Foundry 上 `default` 和 `sonnet` 仍解析为 Sonnet 4.5，请显式设置更新的模型。
### 模型选择
```bash
# 用短名
claude --model opus "complex architectural review"
claude --model sonnet "implement this feature"
claude --model haiku -p "format this JSON"
# 用 opusplan 别名（Opus 规划，Sonnet 执行）
claude --model opusplan "design and implement the API"
# 会话中切换快速模式
/fast
```
> **Fable 5.2 与 `fable` 别名（v2.1.321）**：Fable 5.2（`claude-fable-5-2`）随 **v2.1.321** 发布，`fable` 现在解析为它；但 Claude 应用网关会话除外，那里 `fable` 仍解析为 **Fable 5**（如果网关支持，在那里运行 `/model claude-fable-5-2`）。Fable 5.2 有 1M 上下文窗口，价格为 $8/$40 每百万 token，缓存读 $0.20/百万 token。`best` 别名现在解析为与 `opus` 相同的模型；v2.1.321 之前它解析为 `fable` 所指的模型（Fable 可用时）。Fable 5.1（v2.1.257+）和 Fable 仍可按模型 ID 选择。在 Pro、Max 和 Ultra 套餐上，用户设置里保存的 `claude-fable-5-1` 会在你首次运行 v2.1.321+ 时迁移到 `fable`；在 Team 和 Enterprise 上则等组织设置后迁移。Console 账户、第三方供应商及项目、本地或托管设置仍保留 `claude-fable-5-1`；运行 `/model claude-fable-5-1` 可切回。如果你的组织无法使用最新 Fable 模型，`fable` 会自动重试上一个 Fable 模型一次（v2.1.301）。

> **快速模式运行在 Fable 5.2、Opus 5.5、Opus 5 和 Opus 4.8 上（v2.1.321）**：从 v2.1.219 起，`/fast` 适用于 **Opus 5 和 Opus 4.8** —— Opus 4.7 已从快速模式移除。Opus 5 的快速模式按 $10/$50 每百万 token 计费。快速模式最早在 v2.1.154 落到 Opus 4.8（约 2 倍标准费率换约 2.5 倍输出速度），此前在 v2.1.142 从 Opus 4.6 切到 Opus 4.7。`CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE` 环境变量**在 v2.1.154 被废弃，并于 2026-06-01 移除**；Opus 4.6 不再支持快速模式——请选 Opus 5 或 Opus 4.8。**v2.1.280 起，快速模式默认为 Opus 5.5**（$8/$40 每百万 token）；Opus 5 和 Opus 4.8 仍以 $10/$50 作为研究预览支持（Opus 5.5 上的快速模式已正式可用）。**v2.1.321 起快速模式也支持 Fable 5.2**，费率 $16/$80 每百万 token；在 Fable 5.2 上，只有你用 `/fast` 开启过才跨会话保持，仅设 `"fastMode": true` 无效。**Opus 4.8 上的快速模式已于 2026 年 10 月 30 日废弃，2026 年 11 月 30 日移除**（v2.1.316）；之后 Opus 4.8 的快速模式请求会报错而不是退回标准速度，请迁移到 Opus 5.5 保留加速。快速模式和标准速度使用独立的提示缓存：首次切换会以快速模式费率重读未缓存的对话，之后的每次切换（包括限流后的自动回退）都会重读该速度未缓存的部分，所以请在会话开始时就开启。

> **Google Cloud Agent Platform 上的快速模式（Vertex AI，v2.1.322）**：那里只有 Fable 5.2 支持快速模式，限 `global`、`us` 或 `eu` 区域（如 `export VERTEX_REGION_CLAUDE_FABLE_5_2=global`）。`/fast` 会把会话切到 Fable 5.2 且不把快速模式保存为默认，设置里的 `"fastMode": true` 无效；在 `-p` 运行里传 `--model claude-fable-5-2 --settings '{"fastMode": true}'`。若 Agent Platform 拒绝快速模式，Claude Code 会退回标准速度。
### 投入级别（Opus 5 / Sonnet 5 / Opus 4.8 / Opus 4.7）
Fable 模型、Opus 5、Sonnet 5、Opus 4.8 和 Opus 4.7 支持自适应推理的投入级别，由轻到重：`low`（○）、`medium`（◐）、`high`（●）、`xhigh` 和 `max`。Opus 5.5、Sonnet 5.5 和 Haiku 5.5 也支持全部五档。**默认值**：Fable 5.2、Opus 5.5（v2.1.280 起的默认模型）、Sonnet 5.5 和 Haiku 5.5 是 `medium`；Fable 5.1、Fable 5、Opus 5、Sonnet 5、Opus 4.8（v2.1.154 起）、Opus 4.6 和 Sonnet 4.6 是 `high`；Opus 4.7 是 `xhigh`。`xhigh` 适用于 Fable 模型、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8 和 4.7；`max` 适用于 Fable 模型、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8/4.7/4.6 和 Sonnet 4.6（仅会话内）。Haiku 4.5 没有投入级别。在 Opus 4.6 / Sonnet 4.6 上，Pro/Max 订阅者的默认投入在 v2.1.117 从 `medium` 提升到 `high`。
```bash
# 用 CLI 参数设置投入级别
claude --effort high "complex review"
# 用斜杠命令设置
/effort high
# 用环境变量设置
export CLAUDE_CODE_EFFORT_LEVEL=high
# low, medium, high, xhigh（Fable 模型、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8/4.7），或 max——Opus 5 默认为 high
```
提示词里的 "ultrathink" 关键词会激活深度推理；v2.1.311 起，在交互终端输入它还会让该轮以 `xhigh` 运行（Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2（v2.1.321+）以及经 Anthropic API 的 Fable 5.1，能渲染时会显示彩虹色；VS Code 自 v2.1.316）；`CLAUDE_CODE_DISABLE_ULTRATHINK=1`（v2.1.316）可关闭。`/effort` 滑块还有一个 **Ultracode** 开关（Tab，或 `/effort ultracode [on|off]`），它**不是**模型的投入级别——它让 Claude 以会话当前投入级别编排动态工作流。自 v2.1.284 起它不再强制 `xhigh`，切换级别时保持开启；`--effort ultracode` 和 Agent SDK 的 `effortLevel: "ultracode"` 仍会设置 `xhigh`。
---
## 关键环境变量
| 变量 | 说明 |
|------|------|
| `ANTHROPIC_API_KEY` | 用于认证的 API 密钥 |
| `ANTHROPIC_MODEL` | 覆盖默认模型 |
| `ANTHROPIC_DEFAULT_MODEL` | （v2.1.236）设置新会话的起始模型。与"锁死模型"的 `ANTHROPIC_MODEL` 不同，`/model` 的选择仍会覆盖它**并在重启后保持**——这正是这个变量的意义 |
| `ANTHROPIC_CUSTOM_MODEL_OPTION` | API 的自定义模型选项 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | 覆盖默认 Opus 模型 ID |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | 覆盖默认 Sonnet 模型 ID |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | 覆盖默认 Haiku 模型 ID |
| `MAX_THINKING_TOKENS` | 设置扩展思考的 token 预算 |
| `CLAUDE_CODE_EFFORT_LEVEL` | 设置投入级别（`low`/`medium`/`high`/`xhigh`/`max`）——默认在 Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 上为 `medium`，在 Fable 5.1、Fable 5、Opus 5、Sonnet 5、Opus 4.8 上为 `high`（Opus 4.7 为 `xhigh`）；`xhigh` 需要 Fable 模型、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5 或 Opus 4.8/4.7；`max` 适用于 Fable 模型、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8/4.7/4.6 和 Sonnet 4.6；设 `auto` 或 `unset` 则不发送投入级别，走 API 默认。它的优先级高于 `--effort` 和 `/effort` |
| `CLAUDE_CODE_SIMPLE` | 极简模式，由 `--bare` 参数设置 |
| `CLAUDE_CODE_SAFE_MODE` | 设为 `1` 则禁用所有自定义配置启动（CLAUDE.md、插件、skills、hooks、MCP）——`--safe-mode` 的环境变量形式，用于排查配置问题（v2.1.169） |
| `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS` | 设为 `1` 对模型隐藏内置 skills、工作流和命令（v2.1.169） |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | 设为 `1` 禁用自动记忆（不创建、不加载自动记忆文件） |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | 禁用后台任务执行 |
| `CLAUDE_CODE_DISABLE_CRON` | 禁用会话级定时任务（`/loop`、cron 工具）；云端定时任务不受影响 |
| `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` | 设为 `1` 停止拉取功能开关但不关遥测；每个开关使用内置默认值。设置后，需要功能开关的远程控制等功能不可用。旧名 `DISABLE_GROWTHBOOK` 仍有效（v2.1.319） |
| `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS` | 禁用 git 相关指令 |
| `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` | 禁用终端标题更新 |
| `CLAUDE_CODE_DISABLE_1M_CONTEXT` | 禁用 1M token 上下文窗口 |
| `CLAUDE_CODE_DISABLE_MOUSE_CLICKS` | 禁用全屏模式下的鼠标点击/拖动/悬停；滚轮滚动仍可用（v2.1.195+） |
| `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` | 在自托管 runner 上设为 `1`，让会话内的 `claude -p` 运行使用该会话的 ID 和记录，如同 v2.1.317 之前 |
| `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` | 禁用非流式回退 |
| `CLAUDE_CODE_ENABLE_TASKS` | 任务工具是默认的；设为 `0` 回退到旧版 `TodoWrite` 工具 |
| `CLAUDE_CODE_TASK_LIST_ID` | 跨会话共享的命名任务目录 |
| `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` | 开关提示建议（`true`/`false`） |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | 启用实验性 agent 团队 |
| `CLAUDE_CODE_NEW_INIT` | 使用新的初始化流程 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 子代理执行的模型 |
| `CLAUDE_CODE_PLUGIN_SEED_DIR` | 插件种子文件目录 |
| `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` | 从子进程清除的环境变量 |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 覆盖自动压缩百分比 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 自动压缩窗口，从 `100000` 到 `1000000` tokens。v2.1.304 起接受 `k`/`M` 后缀（如 `200k`，更早版本把 `200k` 读作 200 并钳到 100K），超出范围会警告 |
| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | 流空闲超时（毫秒） |
| `API_TIMEOUT_MS` | 每次 API 请求收到响应头的时限（默认 600000）。v2.1.305 起 `0` 表示不设限；非流式尝试在本地仍于 300 秒后停止 |
| `CLAUDE_CODE_WARN_DISK_FREE_GIB` / `CLAUDE_CODE_WARN_MEMORY_FREE_GIB` | 低于该 GiB 阈值时警告工作目录文件系统的磁盘可用空间 / 可用内存（内存仅限 Linux 和 WSL）；仅启动环境生效（v2.1.304） |
| `SLASH_COMMAND_TOOL_CHAR_BUDGET` | 斜杠命令工具的字符预算 |
| `ENABLE_TOOL_SEARCH` | 启用工具搜索能力 |
| `MAX_MCP_OUTPUT_TOKENS` | MCP 工具输出的最大 token 数 |
| `CLAUDE_CODE_PERFORCE_MODE` | 设为 `1` 启用 Perforce 感知的写保护：当目标文件缺属主写位时（Perforce 在同步文件上会清除该位，直到 `p4 edit` 打开），Edit、Write 和 NotebookEdit 会失败并提示 `p4 edit <文件>`（v2.1.98 加入）。v2.1.323 起，发现 Perforce 设置而模式未开时，启动时一次性提示该变量 |
| `DISABLE_UPDATES` | 阻断所有更新路径，包括手动 `claude update`。比只阻断后台自动更新器的 `DISABLE_AUTOUPDATER` 更严格（v2.1.118+） |
| `CLAUDE_CODE_HIDE_CWD` | 设为 `1` 时在启动 logo 中隐藏当前工作目录（隐私 / 屏幕共享）（v2.1.119+） |
| `CLAUDE_CODE_FORK_SUBAGENT` | 设为 `0` 关闭分叉子代理。v2.1.302 起在终端、`claude -p`、Agent SDK、桌面应用和 VS Code 中默认开启；v2.1.302 之前，在 `claude -p` 和 Agent SDK 中设 `1` 开启 |
| `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN` | 设为 `1` 退出全屏备用屏渲染器；会话保持在普通终端回滚区。把记录管道到日志或配合 `script(1)` 时有用（v2.1.132+） |
| `CLAUDE_CODE_SESSION_ID` | 由 Claude Code 启动的每个 Bash 工具子进程都会设置；等于 hook 输入 JSON 中的 `session_id`。用于把 bash 日志与 hook 遥测关联（v2.1.132+） |
| `CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL` | 设为 `1` 重新启用 Anthropic 的会话质量调查，供采集 OpenTelemetry 数据的组织使用。OTEL 部署默认关闭（v2.1.136+） |
| `OTEL_LOG_TOOL_DETAILS` | 设为 `1` 在 OpenTelemetry 事件中不脱敏自定义命令和 MCP 命令名（v2.1.117+）。默认脱敏。还给 `tool_decision` 事件加 `classifier_category`（v2.1.301） |
| `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` | 配置 OpenTelemetry 内容属性的截断上限（默认 60 KB）（v2.1.214） |
| `FORCE_HYPERLINK` | 设为 `0` 关闭页脚 PR 徽章的可点击超链接，现在即使终端支持无法自动检测也会渲染（v2.1.217） |
| `ANTHROPIC_BEDROCK_SERVICE_TIER` | 选择 Bedrock 服务层级：`default`、`flex` 或 `priority`（v2.1.122+） |
| `AI_AGENT` | 自动设置到子进程上，让外部 CLI（如 `gh`）把流量归因给 Claude Code（v2.1.120+） |
| `CLAUDE_CODE_FORCE_SYNC_OUTPUT` | 设为 `1` 强制同步输出，用于自动检测失灵的终端（如 Emacs `eat`）（v2.1.129+） |
| `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE` | 设为 `1` 启用 Homebrew/WinGet 安装的后台升级（这类安装通常不自动更新）（v2.1.129+） |
| `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY` | 设为 `1` 在设置了 `ANTHROPIC_BASE_URL` 时启用网关 `/v1/models` 发现。否则 `/model` 显示内置静态列表（v2.1.129+） |
| `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` | 设为 `1` 停止发送结构化输出的 `output_config.format` 字段及其配套 `anthropic-beta` 值，适用于上游会拒绝它们的 LLM 网关。保留 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` 关闭的其他预发布能力（v2.1.288） |
| `CLAUDE_CODE_ENABLE_AUTO_MODE` | Bedrock、Vertex、Foundry 上自动模式的旧版手动开启（v2.1.158–v2.1.206）。v2.1.207 起自动模式在这些供应商上默认可用（Sonnet 5、Opus 4.7/4.8 和 Fable 5；Opus 5 于 v2.1.219 加入）——该变量仅为兼容而接受，无实际作用 |
| `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` | 限制每会话 WebSearch 工具调用次数，防止搜索失控循环。默认 200（v2.1.212）。v2.1.290 起交互会话的额度会随时间回充——见 `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR` |
| `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR` | 会话 WebSearch 额度每小时的回充量（次/小时）。交互会话默认 `100`；非交互（`-p`）会话为 `0`（不回充）。仅纯数字（v2.1.290） |
| `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` | 并发子代理上限。默认 20（v2.1.217） |
| `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` | 控制嵌套子代理拉起的深度。v2.1.219 起默认 **3 层**（原为 1）；设为 `1` 完全禁用嵌套 |
| `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` | 长时间运行的 MCP 工具调用自动转后台的阈值（毫秒）。默认 120000（2 分钟）（v2.1.212） |
| `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` | 设为 `1` 让 Claude 在交互会话中等待 MCP 任务结果；两分钟后仍会自动转后台（v2.1.304） |
| `CLAUDE_AX_SCREEN_READER` | 设为 `1` 启用屏幕阅读器纯文本渲染模式，`0` 强制关闭。效果同 `--ax-screen-reader` 或用户/托管设置里的 `"axScreenReader": true`（v2.1.208）。v2.1.305 起，该键及设置 `env` 块中的此变量在项目与本地设置中被忽略 |
| `CLAUDE_CLIENT_PRESENCE_FILE` | 指向一个标记文件，在你坐在机器前时抑制手机推送通知（v2.1.181+）。注意名字是 `CLAUDE_CLIENT_PRESENCE_FILE`，不是 `CLAUDE_CODE_CLIENT_PRESENCE_FILE`。 |
| `CLAUDE_CODE_MAX_RETRIES` | API 最大重试次数。v2.1.186 起上限 15 |
| `CLAUDE_CODE_RETRY_WATCHDOG` | 无人值守会话推荐的重试控制，作为调高 `CLAUDE_CODE_MAX_RETRIES` 的替代（v2.1.186+） |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS` | 设置了 `CLAUDE_CODE_RETRY_WATCHDOG` 时，每次 API 请求用于等待 `429` 和 `529` 错误的最长时间（毫秒）；耗尽后，下一个此类错误直接终止请求。正整数（如 `1800000` 表示 30 分钟）；未设则不限（v2.1.295） |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS` | 无人值守重试模式（`CLAUDE_CODE_RETRY_WATCHDOG`）愿意等待的最长用量限额重置时间；重置更晚的限额请求会直接结束而不是等待（v2.1.301） |
| `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` | 等待重置期间检查 claude.ai 用量限额是否提前解除的最小间隔；`60000` 到 `10800000` 的纯数字。未设则不检查（v2.1.305） |
| `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` | 替代默认 500 的指数退避起始延迟（毫秒），针对被 `529` 过载错误拒绝的请求的自动重试。500 到 32000 的纯毫秒数；`CLAUDE_CODE_RETRY_WATCHDOG=1` 或快速模式下无效（v2.1.292） |
| `CLAUDE_ENABLE_STREAM_WATCHDOG` | 流空闲看门狗（5 分钟无流事件后中止/重试）默认对所有供应商开启；设为 `0` 关闭（v2.1.196） |
| `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` | 覆盖远程 MCP 工具调用挂起无响应的 5 分钟空闲中止（v2.1.187+） |
| `CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE` | **已移除（v2.1.160 起无效）。** 曾用于把快速模式（`/fast`）固定到 Opus 4.6。`/fast` 现仅适用于 **Fable 5.2（v2.1.321+）、Opus 5.5（v2.1.280 起默认）、Opus 5 和 Opus 4.8**（Opus 4.8 快速模式已废弃并于 2026 年 11 月 30 日移除，v2.1.316）——Opus 4.6 和 4.7 不再是快速模式目标 |
| `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` | 限制首个非交互轮次等待仍在连接的 MCP 服务器的时间。设 `0` 不等待（v2.1.274）；但 v2.1.284 起，首轮仍会为 `--allowedTools` 或 `mcp_tool` hook 点名的服务器等待最多 2 秒 |
| `MCP_PROTOCOL_NEGOTIATION` | 仅限 v2 MCP 客户端运行时：Claude Code 是否向服务器探测 MCP 协议版本 2026-07-28：`auto` 探测 HTTP、claude.ai 连接器和 stdio 服务器；`legacy` 不探测。其他值在调试日志中带警告忽略（v2.1.221）。未设置时，Claude Code 可跳过询问 stdio 服务器 7 天，比如被询问后服务器退出的情况（v2.1.318）；设 `auto` 让升级后的服务器更快被询问 |
| `CLAUDE_CODE_DISABLE_WEB_FETCH` | 关闭 WebFetch 工具（v2.1.285） |
| `CLAUDE_CODE_NONSTREAMING_TIMEOUT_RETRIES` | 限制超时非流式回退请求的重发次数（v2.1.285） |
| `CLAUDE_CODE_WEBFETCH_DEADLINE_MS` | 覆盖 WebFetch 的 300 秒截止时间（v2.1.268 引入）。设 `0` 禁用截止时间（v2.1.268） |
| `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` | 提高工作流工具单次运行的并发 agent 上限。接受 1–256（v2.1.269） |
| `CLAUDE_CODE_AUTO_MODE_SERVER` | 设为 `0` 改用 Claude Code 自己的自动模式分类器请求而非服务端审查——v2.1.278 起适用于 Bedrock、Vertex、Foundry 和网关，v2.1.281 起适用于直连 Anthropic API（此时本地分类器计入用量，`1` 则选择服务端） |
| `CLAUDE_CODE_AUTO_MODE_MODEL` | 客户端自动模式分类器的完整模型 ID（如 `claude-sonnet-4-6`），否则用 Sonnet 5；不改变服务端自动模式的模型。对 Opus 5、Sonnet 5.5、Opus 5.5 或组织策略排除的模型无效（v2.1.302）。v2.1.323 起也适用于第三方供应商上 Claude Desktop 会话的托管设置，待 Claude Desktop 包含该版本后生效 |
| `CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT` | 在启动环境中设为 `1` 改变关键路径 `rm` 的提示：在 `--dangerously-skip-permissions`（bypassPermissions）模式下终端提示无时限、VS Code 聊天面板会问你；在自动模式下由分类器决定（终端、VS Code 面板、`-p` 运行和 Agent SDK 会话）。不设时终端提示 2 分钟后拒绝该命令并给出重写提示，让无人值守会话继续（v2.1.281） |
| `CLAUDE_CODE_DISABLE_MOUNTED_DRIVE_RM_PROMPT` | 在启动环境中（设置 `env` 块中忽略）设为 `1`，关闭对挂载盘路径（如 `/Volumes/USB` 或 WSL 的 `/mnt/c`）递归 `rm` 的提示（v2.1.304） |
| `CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK` | 在启动环境中设为 `1`，让 `claude ultrareview` 在无法询问的目录（如 CI）中不以 `Error: Workspace not trusted` 退出；仅在每次运行都从你信任的目录开始时使用（v2.1.309） |
| `CLAUDE_CODE_DISABLE_FILE_MENTIONS` | 设为 `1` 停止展开文件和目录的 `@` 提及；Claude 会拿到被提及的路径，并被告知用文件工具读取。项目与本地设置中忽略（v2.1.299） |
| `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` | 空闲压缩生效的上下文大小（tokens）（默认 `200000`；低于 `100000` 的值会被提升到 `100000`）。用 `"idleCompaction": false` 或在 `/config` 的 `Idle compaction` 行关闭（v2.1.302）。v2.1.299 加入；需 v2.1.290+ |
| `CLAUDE_CODE_GZIP_REQUEST_BODIES` | 设为 `0` 关闭发给 `api.anthropic.com` 的大型 API、遥测和工件发布请求体的 gzip 压缩。在代理后、有客户端证书或有 `NODE_EXTRA_CA_CERTS` 时会自动跳过压缩；如果 Claude Code 检测不到的 TLS 检查代理无法处理压缩请求，就用 `0`。v2.1.300 起即使禁用遥测也会压缩（v2.1.300） |
| `CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS` | 设为 `0` 阻止 Claude 在发布工件时对其文件做小改动；Claude 会改用文件工具编辑文件，发布作为独立步骤（v2.1.300） |
| `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS` | 在启动环境中（设置 `env` 块中忽略）设为 `1`，让关键路径的 `rm`/`rmdir` 在 bypassPermissions 模式下无需提示运行；对计划模式、VS Code 面板、桌面应用，以及存在 `PermissionRequest` hook 或 Bash/Edit/Read 的 ask 或 deny 规则时无效（v2.1.311） |
| `CLAUDE_CODE_MODEL_CATALOG` | 设为 `off` 阻止 Bedrock、Mantle、Vertex 和 Foundry 上的 Claude Code 从 `downloads.claude.ai` 的签名文件加载模型设置（v2.1.311） |
| `CLAUDE_CODE_DISABLE_ULTRATHINK` | 设为 `1` 关闭 `ultrathink` 关键词（v2.1.316） |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | 没有其他地方指定时子代理运行的投入级别，替代继承会话的（v2.1.316）。v2.1.317 起，与主对话不同模型的子代理使用该模型保存的投入级别或其默认值，而非会话的投入级别 |
| `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES` | 设为 `1` 关闭子代理进度摘要及生成它们的请求。v2.1.318 起可用并在 v2.1.323 更新日志中公布；环境变量文档页尚未列出 |
| `CLAUDE_CODE_RESUME_HINT_COMMAND` | 启动 Claude Code 的程序可设置它，让退出提示显示该程序自己的恢复命令（v2.1.323；来自更新日志，环境变量文档页尚未列出） |
| `CLAUDE_CODE_ENABLE_TODO_TOOLS` | 设为 `1` 恢复 todo/任务跟踪工具（`TaskCreate`/`Get`/`Update`/`List`、`TodoWrite`），它们默认仅在 Claude 3.x 模型、Opus 4 至 4.7、Sonnet 4 至 4.6 和 Haiku 4.5 上可用（v2.1.268） |
| `CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS` | WebFetch 缓存已抓取 URL 的时长。默认 15 分钟（v2.1.233） |
| `CLAUDE_CODE_TOOL_MEMORY_LIMIT` | 仅 Linux：为 Bash 命令启用内存 cgroup（需主动开启）（v2.1.233） |
| `ANTHROPIC_BEDROCK_REGION_PREFIX` | 偏好特定的 Bedrock 跨区域推理配置（v2.1.224） |
| `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT` | 设为 `1` 恢复 v2.1.223 之前对未识别模型 ID 的自动压缩行为（v2.1.223） |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | 覆盖 Claude Code 为当前模型假定的上下文窗口大小（tokens），如网关或自定义模型 ID 设 `400000`。对它不识别且无 `[1m]` 的 ID，该值单独生效；v2.1.324 起（模型配置文档；更新日志记在 v2.1.325）包括以 `claude-` 开头的 ID，如网关的 `claude-sonnet-latest`。对带 `[1m]` 的未识别 ID，低于 1M 的值还需 `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`；对它识别的 ID，该值只在 `DISABLE_COMPACT`（关闭所有压缩）时生效 |
| `CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS` | 设为 `0` 禁用动态工作流扇出的前缀错峰（v2.1.229） |
| `CLAUDE_CODE_USER_DIALOG_TIMEOUT_MS` | 覆盖 `dialogExpiry` 设置（v2.1.224） |
| `CLAUDE_CODE_PROJECT_DIR_NAME` | 覆盖 Claude Code 从项目路径派生的每项目记录目录名（v2.1.234） |
> **这八行来自更新日志。** CLI 参考页没有专门的环境变量章节，所以这些内容基于 v2.1.221–v2.1.234 的更新日志条目而非参考页。

> **`CLAUDE_CODE_DISABLE_1M_CONTEXT` 在 v2.1.223 扩大范围**：它现在把所有具备原生 1M-token 窗口的 Claude 模型都限制在 200K（通过自动压缩），不再只是一份固定的模型 ID 清单。

> **`ENABLE_TOOL_SEARCH` 在 Agent Platform（Vertex AI）和网关上**：v2.1.221 之前，除非设置 `ENABLE_TOOL_SEARCH=true`，Google Cloud Agent Platform 上的工具搜索是关闭的；现在对 Claude Opus 4.5、Sonnet 4.5、Haiku 4.5 及更新模型默认开启（更早的模型会预加载所有 MCP 工具，`true` 不改变这一点）。工具搜索默认开启，包括自定义 `ANTHROPIC_BASE_URL` 网关之后（v2.1.304 起；v2.1.305 起，被网关以 400 或 422 拒绝时会不带它重试）；设 `ENABLE_TOOL_SEARCH=false` 预加载所有工具。

> **项目设置中的 OpenTelemetry 变量（v2.1.282）**：项目与本地设置会忽略开启导出、设置端点或采集内容的 OpenTelemetry 变量，如 `CLAUDE_CODE_ENABLE_TELEMETRY` 和 `OTEL_LOG_*`。
---
## Settings.json 键
这些键放在 `settings.json` 文件里（用户级在 `~/.claude/settings.json`，项目级在 `.claude/settings.json`），而不是通过参数或环境变量传入。下表涵盖几个近期加入的 UI/UX 键；托管的 `enforceAvailableModels` 键见 [高级功能 → 托管设置](../09-advanced-features/README.md#available-managed-settings)。
| 键 | 说明 |
|-----|------|
| `respondToBashCommands` | （v2.1.186）自动响应 `!` bash 命令的输出。默认 `true`。设 `false` 则仅作上下文（v2.1.186 之前的行为）。见 [高级功能 → Bash 模式](../09-advanced-features/README.md#bash-mode) |
| `wheelScrollAccelerationEnabled` | （v2.1.174）设为 `false` 禁用全屏渲染器中的滚轮滚动加速。快速甩滚轮容易过头时有用 |
| `footerLinksRegexes` | （v2.1.176）正则数组，匹配到的链接在页脚渲染为徽章。可在用户或托管设置中配置 |
| `language` | 设置 Claude 的回答语言和语音听写语言（如 `"french"`、`"japanese"`）。**v2.1.176** 起也固定自动生成会话标题的语言 |
| `sandbox.filesystem.disabled` | （v2.1.216）跳过文件系统沙箱，但保留网络出站控制。文件沙箱破坏工具链、而网络策略必须执行的工作流适用 |
| `emojiCompletionEnabled` | （v2.1.217）在输入框启用 emoji 短代码自动补全（如输入 `:heart:` 插入 ❤️）。设 `false` 关闭 |
| `workflowSizeGuideline` | （v2.1.219）从任何设置文件设置动态工作流大小的建议值。这是 Claude 力求达到的指导而非硬上限——默认 medium（目标少于 10 个 agent），Pro 套餐登录时为 small（v2.1.271+），也可选其他大小或不限制。设置后 `/config` 中的"动态工作流大小"行会被隐藏。与 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`（强制并发上限）不同 |
| `spellcheck` | （v2.1.235）用 `PATH` 中的 `aspell`、`hunspell` 或 `ispell`（按此顺序尝试）在输入框给拼错的词加下划线。接受对象值——`{"enabled": true, "language": "en_GB"}`——默认关闭。**只从用户设置、`--settings` 参数和托管设置读取**：项目 `.claude/settings.json` 或 `.claude/settings.local.json` 中的 `spellcheck` 块会被忽略。另见 [高级功能 → 附加用户级设置](../09-advanced-features/README.md#additional-per-user-settings) |
| `modelPicker` | （v2.1.243）自定义 `/model` 选择器列出哪些模型、以什么顺序和标签。是为数不多的**跨设置层级替换而非合并**的设置之一 |
| `promptCacheTtl` | （v2.1.243）选择主对话的提示缓存生存期 |
| `subagentPromptCacheTtl` | （v2.1.243）子代理和主对话之外请求的同类选择 |
| `modelPricing` | （v2.1.243）**托管设置。** 提供组织签约费率，让 `/cost`、状态栏和遥测报告用它而非标价 |
| `availableModelsMatch` | （v2.1.283）**托管设置。** 设为 `"exact"` 时，`availableModels` 条目只允许其点名的那个模型版本，新版本在被列出前保持屏蔽 |
| `deniedModels` | （v2.1.283）**托管设置。** 屏蔽特定模型，即使 `availableModels` 允许 |
| `keybindingFlavor` | **v2.1.261 起废弃，无效果。** 输入框的词编辑按键始终遵循 readline 约定（如 Bash）：`Ctrl+W` 向前删到空白，`Alt+F` 和 `Alt+D` 到词尾停止，标点分隔单词。Claude Code 仍接受该键，所以设置了它的设置文件仍然有效（v2.1.238–v2.1.260 期间它曾在 `"classic"` 和 `"readline"` 间选择） |
| `bashOutputMaxChars` | （v2.1.261）**成功**的 Bash 或 PowerShell 命令输出，Claude 内联接收的字符数，上限 128K。超限后 Claude Code 会把输出存到文件，Claude 拿到简短预览加路径。设置它会忽略 `BASH_MAX_OUTPUT_LENGTH` |
| `taskOutputMaxChars` | （v2.1.261）**v2.1.278 起被取代，无效果。** 曾限制 Claude 用 `TaskOutput` 工具读取后台任务时内联接收的字符数。v2.1.278 移除了 `TaskOutput` 工具——Claude 现在用 `Read` 读后台任务的输出文件——所以该键和 `TASK_MAX_OUTPUT_LENGTH` 都失效了。Claude Code 仍接受该键，设置了它的设置文件仍有效 |
| `maxEffortLevel` | （v2.1.267）限制 Claude Code 可用的最高投入级别，覆盖包括 Bedrock、Vertex 和 Foundry 在内的所有供应商。可顶层设置，或在 `modelSettings` 下按模型设置。用户仍可选更低的级别 |
| `bashEditDiffEnabled` | （v2.1.269）Bash 工具结果包含其改动文件的 diff |
| `syncClaudeAiSkills` / `syncClaudeAiPlugins` | （v2.1.275）设为 `false` 可选择不把你在 claude.ai 账户上启用的 skills 或插件同步到终端会话 |
| `attribution` | （v2.1.281）设 `"attribution": false` 隐藏所有 commit 和 PR 署名。旧版 CLI 会跳过含此键的设置文件，跨版本共享的文件请保留对象形式 |
| `maxProseWidth` | （v2.1.282）在宽终端中限制 Claude 正文文字的宽度；表格和代码块保持全宽 |
| `idleCompaction` | （v2.1.290）在你离开后、提示缓存即将到期前压缩长对话，这样你下次发消息发送的是摘要而不是整段对话。在交互终端会话中默认开启（1 小时缓存 TTL 且上下文达 200K tokens（`CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`）且约一小时未动时）。v2.1.314 起也运行于 VS Code 聊天面板和桌面应用的 Code 标签页（本地或 SSH 会话）（限关闭遥测的订阅者），以及一旦开启一小时提示缓存的 Bedrock、Vertex、Foundry 和 LLM 网关。设 `false` 关闭，或在 `/config` 的 `Idle compaction` 行关闭（v2.1.302）；`DISABLE_AUTO_COMPACT` 也会关闭它 |
| `permissions.denyInsteadOfPrompting` | （v2.1.319）`true` 会拒绝本应等待权限提示的工具调用并继续本轮；被放行规则、权限模式或自动模式批准的调用照常运行。仅用户或托管设置、或 `--settings`——仓库不能设置它 |
```json
{
  "wheelScrollAccelerationEnabled": false,
  "language": "french",
  "footerLinksRegexes": ["https://jira\\.example\\.com/.*"]
}
```
---
## 快速参考
### 最常用命令
```bash
# 交互会话
claude
# 快速提问
claude -p "how do I..."
# 继续对话
claude -c
# 处理文件
cat file.py | claude -p "review this"
# 给脚本用的 JSON 输出
claude -p --output-format json "query"
```
### 参数组合
| 使用场景 | 命令 |
|----------|------|
| 快速代码评审 | `cat file \| claude -p "review"` |
| 结构化输出 | `claude -p --output-format json "query"` |
| 安全探索 | `claude --permission-mode plan` |
| 自主运行（带安全） | `claude --permission-mode auto` |
| CI/CD 集成 | `claude -p --max-turns 3 --output-format json` |
| 恢复工作 | `claude -r "session-name"` |
| 自定义模型 | `claude --model opus "complex task"` |
| 极简模式 | `claude --bare "quick query"` |
| 限额运行 | `claude -p --max-budget-usd 2.00 "analyze code"` |
---
## 故障排查
### 命令找不到
**问题：** `claude: command not found`

**解决办法：**
- 安装 Claude Code：`curl -fsSL https://claude.ai/install.sh | bash`（原生，推荐）或 `npm install -g @anthropic-ai/claude-code`
- 检查 PATH 是否包含 `~/.local/bin`（原生安装）或 npm 的全局 bin 目录
- 运行 `claude doctor`
### API 密钥问题
**问题：** 认证失败

**解决办法：**
- 设置 API 密钥：`export ANTHROPIC_API_KEY=你的密钥`
- 检查密钥有效且额度充足
- 确认密钥有权限访问所请求的模型
### 会话找不到
**问题：** 无法恢复会话

**解决办法：**
- 列出可用会话，找到正确的名称/ID
- 会话在一段时间不活动后可能过期
- 用 `-c` 继续最近的会话
### 输出格式问题
**问题：** JSON 输出格式错误

**解决办法：**
- 用 `--json-schema` 强制结构
- 在提示词里加明确的 JSON 指令
- 用 `--output-format json`（别只在提示词里"要求 JSON"）
### 权限被拒
**问题：** 工具执行被阻止

**解决办法：**
- 检查 `--permission-mode` 设置
- v2.1.302 起，`claude -p` 或 Agent SDK 运行若未设置权限模式，默认以 Manual 模式（配置值 `default`）启动，拒绝需要批准的工具调用；请传 `--permission-mode`（如 `auto` 或 `acceptEdits`）或 `--allowedTools`
- 检查 `--allowedTools` 和 `--disallowedTools` 参数
- 自动化场景（谨慎）可用 `--dangerously-skip-permissions`
---
## 更多资源
- **[官方 CLI 参考](https://code.claude.com/docs/en/cli-reference)** —— 完整命令参考
- **[无头模式文档](https://code.claude.com/docs/en/headless)** —— 自动化执行
- **[斜杠命令](../01-slash-commands/)** —— Claude 内自定义快捷方式
- **[记忆指南](../02-memory/)** —— 通过 CLAUDE.md 实现持久上下文
- **[MCP 协议](../05-mcp/)** —— 外部工具集成
- **[高级功能](../09-advanced-features/)** —— 计划模式、扩展思考
- **[子代理指南](../04-subagents/)** —— 委派任务执行
---
*属于 [Claude How To](../) 教程系列的一部分*
---
**最后更新**：2026 年 11 月 14 日
**Claude Code 版本**：2.1.325
**来源**：
- https://code.claude.com/docs/en/agent-sdk/agent-loop#turns-and-messages
- https://code.claude.com/docs/en/permission-modes#time-limits-and-denials-in-auto-and-bypasspermissions-modes
- https://code.claude.com/docs/en/changelog#2-1-316
- https://code.claude.com/docs/en/model-config#use-ultrathink-for-one-off-deep-reasoning
- https://code.claude.com/docs/en/model-config#adjust-effort-level
- https://code.claude.com/docs/en/feature-availability#ultra-plan
- https://code.claude.com/docs/en/troubleshoot-install#fix-an-npm-12-install
- https://code.claude.com/docs/en/model-config#send-no-effort-level
- https://code.claude.com/docs/en/changelog#2-1-311
- https://code.claude.com/docs/en/changelog#2-1-314
- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- https://code.claude.com/docs/en/workflows#set-a-size-guideline
- https://code.claude.com/docs/en/tools-reference#task-tool-availability
- https://code.claude.com/docs/en/cli-reference
- https://code.claude.com/docs/en/env-vars
- https://code.claude.com/docs/en/changelog#2-1-174
- https://code.claude.com/docs/en/changelog#2-1-176
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/settings
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/troubleshooting
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/model-config
- https://platform.claude.com/docs/en/about-claude/models/overview
- https://www.anthropic.com/news/claude-opus-4-8
- https://github.com/anthropics/claude-code/releases/tag/v2.1.117
- https://github.com/anthropics/claude-code/releases/tag/v2.1.139
- https://github.com/anthropics/claude-code/releases/tag/v2.1.142
- https://github.com/anthropics/claude-code/releases/tag/v2.1.154
- https://code.claude.com/docs/en/plugins
- https://code.claude.com/docs/en/overview
- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/headless
- https://code.claude.com/docs/en/cli-reference.md
- https://code.claude.com/docs/en/settings.md
- https://code.claude.com/docs/en/settings-reference
- https://code.claude.com/docs/en/fast-mode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.281
- https://github.com/anthropics/claude-code/releases/tag/v2.1.282
- https://github.com/anthropics/claude-code/releases/tag/v2.1.283
- https://code.claude.com/docs/en/settings-reference#ultracode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.284
- https://github.com/anthropics/claude-code/releases/tag/v2.1.285
- https://code.claude.com/docs/en/permission-modes
- https://github.com/anthropics/claude-code/releases/tag/v2.1.287
- https://github.com/anthropics/claude-code/releases/tag/v2.1.288
- https://github.com/anthropics/claude-code/releases/tag/v2.1.290
- https://github.com/anthropics/claude-code/releases/tag/v2.1.293
- https://code.claude.com/docs/en/cli-reference#cli-commands
- https://code.claude.com/docs/en/remote-control
- https://code.claude.com/docs/en/setup
- https://code.claude.com/docs/en/troubleshoot-install#command-not-found-claude-after-installation
- https://code.claude.com/docs/en/self-hosted-environments-reference
- https://code.claude.com/docs/en/settings-reference#idlecompaction
- https://code.claude.com/docs/en/prompt-caching#compacting-the-conversation
- https://code.claude.com/docs/en/agent-view
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/changelog#2-1-300
- https://code.claude.com/docs/en/changelog#2-1-301
- https://code.claude.com/docs/en/changelog#2-1-302
- https://github.com/anthropics/claude-code
- https://platform.claude.com/docs/en/about-claude/model-deprecations
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/errors#workspace-not-trusted-when-running-claude-ultrareview
- https://code.claude.com/docs/en/ultrareview#trust-the-folder-before-the-review-runs
- https://code.claude.com/docs/en/env-vars#variables
- https://code.claude.com/docs/en/ultrareview#run-ultrareview-non-interactively
- https://code.claude.com/docs/en/settings-reference#axscreenreader
- https://code.claude.com/docs/en/cli-reference#cli-flags
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/mcp#configure-tool-search
- https://code.claude.com/docs/en/mcp#tool-search-through-a-gateway
- https://code.claude.com/docs/en/permission-modes#default-classifier-model
- https://code.claude.com/docs/en/permission-modes#which-mode-a-non-interactive-run-starts-in
- https://code.claude.com/docs/en/prompt-caching#turning-on-fast-mode
- https://code.claude.com/docs/en/changelog#2-1-307
- https://code.claude.com/docs/en/scheduled-tasks
- https://code.claude.com/docs/en/model-config#model-aliases
- https://code.claude.com/docs/en/changelog#2-1-321
- https://code.claude.com/docs/en/model-config#work-with-fable
- https://code.claude.com/docs/en/model-config#version-history
- https://code.claude.com/docs/en/model-config#effort-level-of-subagents-and-teammates
- https://code.claude.com/docs/en/fast-mode#use-fast-mode-on-agent-platform
- https://code.claude.com/docs/en/changelog#2-1-322
- https://code.claude.com/docs/en/changelog#2-1-318
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/permissions#read-only-commands
- https://code.claude.com/docs/en/agent-view#dispatch-defaults
- https://code.claude.com/docs/en/mcp#mcp-client-runtimes
- https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching
- https://code.claude.com/docs/en/settings-reference#permissions-denyinsteadofprompting
- https://code.claude.com/docs/en/changelog#2-1-317
- https://code.claude.com/docs/en/changelog#2-1-323
- https://code.claude.com/docs/en/permissions#wildcard-patterns
- https://code.claude.com/docs/en/changelog#2-1-325
- https://code.claude.com/docs/en/model-config#which-ids-claude_code_max_context_tokens-applies-to

**兼容模型**：Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Opus 4.8、Claude Haiku 5.5、Claude Haiku 4.5