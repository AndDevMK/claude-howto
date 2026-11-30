# MCP（模型上下文协议）
这个文件夹里放的是关于 MCP 的完整文档和示例，教你如何在 Claude Code 里配置和使用 MCP 服务器。
## 概述
MCP（Model Context Protocol，模型上下文协议）说白了就是一套标准化的“插头”，让 Claude 能够连接外部的工具、API 和实时数据源。跟 Memory（记忆）不一样，MCP 给你的是“活的”数据——随时在变化的最新信息。
它有几个关键特点：
- 实时访问外部服务
- 数据实时同步
- 架构可扩展
- 安全认证
- 基于工具的交互方式
## MCP 架构
```mermaid
graph TB
    A["Claude"]
    B["MCP 服务器"]
    C["外部服务"]
    A -->|请求：list_issues| B
    B -->|查询| C
    C -->|数据| B
    B -->|响应| A
    A -->|请求：create_issue| B
    B -->|操作| C
    C -->|结果| B
    B -->|响应| A
    style A fill:#e1f5fe,stroke:#333,color:#333
    style B fill:#f3e5f5,stroke:#333,color:#333
    style C fill:#e8f5e9,stroke:#333,color:#333
```
简单理解就是：Claude 想拿数据，先告诉 MCP 服务器，MCP 服务器去找外部服务要，拿到结果再转交回给 Claude。一个“传话筒 + 翻译官”的角色。
## MCP 生态
```mermaid
graph TB
    A["Claude"] -->|MCP| B["文件系统<br/>MCP 服务器"]
    A -->|MCP| C["GitHub<br/>MCP 服务器"]
    A -->|MCP| D["数据库<br/>MCP 服务器"]
    A -->|MCP| E["Slack<br/>MCP 服务器"]
    A -->|MCP| F["Google Docs<br/>MCP 服务器"]
    B -->|文件读写| G["本地文件"]
    C -->|API| H["GitHub 仓库"]
    D -->|查询| I["PostgreSQL / MySQL"]
    E -->|消息| J["Slack 工作区"]
    F -->|文档| K["Google Drive"]
    style A fill:#e1f5fe,stroke:#333,color:#333
    style B fill:#f3e5f5,stroke:#333,color:#333
    style C fill:#f3e5f5,stroke:#333,color:#333
    style D fill:#f3e5f5,stroke:#333,color:#333
    style E fill:#f3e5f5,stroke:#333,color:#333
    style F fill:#f3e5f5,stroke:#333,color:#333
    style G fill:#e8f5e9,stroke:#333,color:#333
    style H fill:#e8f5e9,stroke:#333,color:#333
    style I fill:#e8f5e9,stroke:#333,color:#333
    style J fill:#e8f5e9,stroke:#333,color:#333
    style K fill:#e8f5e9,stroke:#333,color:#333
```
一个 Claude 可以同时连好几个 MCP 服务器，各管各的：管文件的、管 GitHub 的、管数据库的、管聊天软件的……
## MCP 的几种安装（连接）方式
Claude Code 支持好几种传输协议来连接 MCP 服务器：
### HTTP 传输（推荐）
```bash
# 最基本的 HTTP 连接
claude mcp add --transport http notion https://mcp.notion.com/mcp
# 带认证头的 HTTP 连接
claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer your-token"
```
### Stdio 传输（本地运行）
适合那些在你自己电脑上跑的 MCP 服务器：
```bash
# 本地 Node.js 服务器
claude mcp add --transport stdio myserver -- npx @myorg/mcp-server
# 带环境变量的
claude mcp add --transport stdio myserver --env KEY=value -- npx server
```
#### stdio 服务器的 `CLAUDE_PROJECT_DIR`（v2.1.139 及以上）
每个 stdio 类型的 MCP 服务器启动时，环境里都会自动带上一个 `CLAUDE_PROJECT_DIR=<仓库根目录的绝对路径>`——和 hooks 用的约定是一样的。插件和项目里的 `.mcp.json` 可以在 `command`、`args`、`env` 这些字段里引用 `${CLAUDE_PROJECT_DIR}`，替换会在真正执行（execve）之前完成：
```json
{
  "mcpServers": {
    "repo-tools": {
      "type": "stdio",
      "command": "node",
      "args": ["${CLAUDE_PROJECT_DIR:-.}/.claude/mcp/repo-tools.js"],
      "env": {
        "REPO_ROOT": "${CLAUDE_PROJECT_DIR:-.}"
      }
    }
  }
}
```
> **注意**：在项目、本地和用户配置里，要写成 `${CLAUDE_PROJECT_DIR:-.}` 带个默认值——因为这个变量是在服务器的环境里设置的，而不是 Claude Code 自己的环境里。只有插件 MCP 配置里才直接用 `${CLAUDE_PROJECT_DIR}`。当你的 stdio 服务器需要读取相对于项目根目录的文件、而不管 Claude Code 是从哪儿启动的时候，这个功能就很管用。

stdio 服务器还会收到 `CLAUDE_CODE_SESSION_ID`（和传给 hooks、Bash 的值一样），即使用 `--resume` 恢复会话也一样（v2.1.163+）。
### SSE 传输（已过时）
SSE（Server-Sent Events）传输方式已经被 `http` 取代了，但暂时还能用：
```bash
claude mcp add --transport sse legacy-server https://example.com/sse
```
### WebSocket 传输（`ws`）
WebSocket 服务器保持一条持久的双向连接，适合那些会“主动推送消息”给你的远程 MCP 服务器。如果你的服务器只是“你问我答”，那还是用 HTTP 好——因为 HTTP 支持 OAuth 和 `claude mcp add --transport` 参数，而 WebSocket 这两个都不支持。

因为 `--transport` 参数不接受 `ws`，所以你得在 `.mcp.json` 或 `claude mcp add-json` 里配置：
```json
{
  "type": "ws",
  "url": "wss://mcp.example.com/socket",
  "headers": {
    "Authorization": "Bearer YOUR_TOKEN"
  }
}
```
`type: "ws"` 这种写法可以接受和 `http` 一样的字段：`url`、`headers`、`headersHelper`、`timeout`、`alwaysLoad`。认证**只能用请求头**——WebSocket 服务器没有 OAuth 流程。
> **注意**：从 v2.1.285 开始，`claude mcp list` 会把 WebSocket（`ws`）服务器连同它的 URL 和健康状态一起列出来（以前的版本直接忽略它们）。你也可以用 `claude mcp get <名称>` 或 `/mcp` 面板查看。和 HTTP、SSE 一样，WebSocket 连接有 5 分钟的空闲窗口；而 stdio 和 WebSocket 没有单次请求计时器。

如果你在 `url` 配置里没写 `type`，会报错，并提示 `"http"`、`"sse"`、`"ws"` 这三个是合法值。
### 会话工作目录（roots/list）
MCP 服务器可以获知当前会话的工作目录：启动目录加上所有 `--add-dir` / `additionalDirectories` 指定的目录，会通过 MCP 的 `roots/list` 请求返回，而且只要这个集合变了，还会发一条 `notifications/roots/list_changed` 通知（v2.1.203）。空闲超时现在也适用于 stdio 服务器了（30 分钟），每个服务器的 `timeout` 可以作为空闲时间的下限（v2.1.203）。
### Windows 特别提醒
在原生 Windows 上（注意，不是 WSL），运行 npx 命令要加 `cmd /c`：
```bash
claude mcp add --transport stdio my-server -- cmd /c npx -y @some/package
```
### OAuth 2.0 认证
Claude Code 支持为需要 OAuth 的 MCP 服务器走 OAuth 2.0 认证。连接开启了 OAuth 的服务器时，Claude Code 会帮你搞定整个认证流程：
```bash
# 连接开启了 OAuth 的 MCP 服务器（交互式流程）
claude mcp add --transport http my-service https://my-service.example.com/mcp
# 预先配置好 OAuth 凭据，实现无人值守安装
claude mcp add --transport http my-service https://my-service.example.com/mcp \
  --client-id "your-client-id" \
  --client-secret "your-client-secret" \
  --callback-port 8080
```
| 功能 | 说明 |
|---------|-------------|
| **交互式 OAuth** | 用 `/mcp` 触发浏览器里的 OAuth 登录流程 |
| **预配置的 OAuth 客户端** | 内置常见服务（如 Notion、Stripe 等）的 OAuth 客户端（v2.1.30+） |
| **预配置凭据** | `--client-id`、`--client-secret`、`--callback-port` 参数用于自动化配置 |
| **令牌存储** | 令牌安全地存在系统钥匙串里 |
| **分级认证** | 支持特权操作的二次认证 |
| **发现缓存** | OAuth 发现元数据会缓存，重连更快 |
| **元数据覆盖** | 在 `.mcp.json` 里用 `oauth.authServerMetadataUrl` 覆盖默认的 OAuth 元数据发现 |
#### 覆盖 OAuth 元数据发现
如果你的 MCP 服务器在标准 OAuth 元数据端点（`/.well-known/oauth-authorization-server`）上报错，但有能用的 OIDC 端点，你可以让 Claude Code 从指定 URL 获取 OAuth 元数据。在服务器配置的 `oauth` 对象里设置 `authServerMetadataUrl`：
```json
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "authServerMetadataUrl": "https://auth.example.com/.well-known/openid-configuration"
      }
    }
  }
}
```
这个 URL 必须是 `https://`。此功能需要 Claude Code v2.1.64 或更高版本。
#### 认证启动提醒与动态请求头刷新（v2.1.193）
- **启动时的认证提醒（v2.1.193+）**：启动时，Claude Code 会列出还有哪些 MCP 服务器需要登录认证，不会让某个没登录的服务器默默失效。
- **`headersHelper` 自动刷新（v2.1.193+）**：如果你通过 `headersHelper` 提供自定义认证，当服务器返回 HTTP 401 或 403 时，会自动重新调用这个 helper。凭据可以随时刷新，不用手动重连。参见[为自定义认证使用动态请求头](https://code.claude.com/docs/en/mcp)。
- **在带认证的代理后面使用 OAuth（v2.1.299+）**：通过 `--header`、`headers` 或 `headersHelper` 传入代理自己的请求头，但不要在这些头里放 `Authorization`，然后用 `claude mcp login <名称>` 登录。如果配置了 `Authorization` 头，它会被当作凭据使用，不再回退到 OAuth。
> **警告**（v2.1.238）：项目 `.mcp.json` 里的 `headersHelper`，以及项目或 `--add-dir` agent 文件里的内联 MCP 服务器，现在要求先接受该文件夹的信任对话框——包括在 `claude -p` 下也一样。这类 helper 运行时**不会继承凭据环境变量**；用户、托管和 claude.ai 范围的 helper 会从 Claude 配置目录运行。如果你的项目配置依赖继承的凭据或在未受信任状态下运行，将无法工作，除非接受信任对话框并用其他方式提供凭据。
### Claude.ai 的 MCP 连接器
你在 Claude.ai 账号里配置的 MCP 服务器，在 Claude Code 里会自动可用。也就是说，你在 Claude.ai 网页端设置好的 MCP 连接，不用额外配置就能直接用。Claude.ai 的 MCP 连接器在 `--print` 模式下也能用（v2.1.83+），支持非交互和脚本化使用。
> **启动说明（v2.1.117+）**：当本地和 claude.ai 的 MCP 服务器都配置了时，默认会并发连接（以前是串行的），多服务器场景下启动更快。

想在 Claude Code 里禁用 claude.ai 的 MCP 服务器，把 `ENABLE_CLAUDEAI_MCP_SERVERS` 环境变量设为 `false`：
```bash
ENABLE_CLAUDEAI_MCP_SERVERS=false claude
```
> **注意**：此功能只对用 Claude.ai 账号登录的用户可用。
## MCP 设置流程
```mermaid
sequenceDiagram
    participant User as 用户
    participant Claude as Claude Code
    participant Config as 配置文件
    participant Service as 外部服务
    User->>Claude: 输入 /mcp
    Claude->>Claude: 列出可用的 MCP 服务器
    Claude->>User: 显示选项
    User->>Claude: 选择 GitHub MCP
    Claude->>Config: 更新配置
    Config->>Claude: 激活连接
    Claude->>Service: 测试连接
    Service-->>Claude: 认证成功
    Claude->>User: ✅ MCP 已连接！
```
### `/mcp` 命令
在会话里输入 `/mcp`，可以列出已连接的服务器、触发 OAuth 登录、查看连接状态。
- 从 **v2.1.121** 开始，遇到临时错误时，MCP 会自动重试初始连接，最多 3 次。
- 从 **v2.1.128** 开始，`/mcp` 会显示每个已连接服务器的**工具数量**，并给那些报告 **0 个工具**的服务器打上醒目标记——配置错了的服务器一眼就能看出来。
## MCP 工具搜索
工具搜索默认是开启的：MCP 工具是“按需加载”的，工具定义不会一股脑塞满模型的上下文。从 v2.1.304 开始，即使用了自定义 `ANTHROPIC_BASE_URL` 网关，工具搜索也保持开启——不过网关必须转发 `defer_loading` 工具字段和 `tool_reference` 块；从 v2.1.305 开始，如果网关用 400 或 422 拒绝了请求，Claude Code 会去掉工具搜索重试一次。设置 `ENABLE_TOOL_SEARCH=false` 可以把所有工具一次性全量加载，跳过那些被拒绝的请求。

在 v2.1.304 之前，走网关时工具搜索默认是关闭的，除非把 `ENABLE_TOOL_SEARCH` 设为 `true`、`auto` 或 `auto:N`。
| 设置项 | 取值 | 说明 |
|---------|-------|-------------|
| `ENABLE_TOOL_SEARCH` | （未设置 — 默认） | 所有 MCP 工具延迟加载、按需获取 |
| `ENABLE_TOOL_SEARCH` | `auto` | 阈值模式：工具定义加起来不超过上下文窗口 10% 时就全量加载，超过则全部延迟加载 |
| `ENABLE_TOOL_SEARCH` | `auto:<N>` | 自定义百分比的阈值模式（0-100）——比如 `auto:5` 就是 5% |
| `ENABLE_TOOL_SEARCH` | `true` | 所有 MCP 工具延迟加载 |
| `ENABLE_TOOL_SEARCH` | `false` | 关闭；所有工具描述全量发送 |
> **注意**：工具搜索需要模型支持 `tool_reference` 块：Claude Opus 4、Claude Sonnet 4、Claude Haiku 4.5 及之后的模型（Google Cloud Agent Platform 上的 Opus 4.5、Sonnet 4.5、Haiku 4.5 及之后版本）。
### 按服务器绕过工具搜索（v2.1.121+）
如果某个 MCP 服务器的工具每轮对话都需要，可以在它的配置里加 `"alwaysLoad": true`，跳过工具搜索的延迟加载，让它的工具始终可用：
```json
{
  "mcpServers": {
    "always-on-tool": {
      "command": "node",
      "args": ["./tools/always.js"],
      "alwaysLoad": true
    }
  }
}
```
省着点用——每个始终加载的工具都会占用上下文，而这些上下文本可以留给工具搜索去找更相关的工具。

想让某个服务器的所有工具都走工具搜索，可以在该服务器的配置项里设 `"alwaysLoad": false`（v2.1.287+）。这也包括服务器作者标记为“前置加载”的工具；如果你不写 `alwaysLoad`，那些被标记的工具会前置加载。

服务器作者可以在某个工具的 `tools/list` 条目的 `_meta` 对象里设置 `"anthropic/alwaysLoad"` 来标记单个工具，而你在配置里设置的服务器级 `alwaysLoad` 可以覆盖它。

服务器作者：对于可以安全重复调用的工具，在它们的 `tools/list` 条目里加上 `idempotentHint` 或 `readOnlyHint` 注解。

从 v2.1.307 开始，如果 HTTP 或 claude.ai 连接器连接关闭时有还在等待的工具调用，Claude Code 只会对这些工具重复调用；其他调用会报错"connection closed before the tool call was answered"（连接在工具调用被回答之前已关闭）。
## 动态工具更新
Claude Code 支持 MCP 的 `list_changed` 通知。当 MCP 服务器动态地增加、删除或修改可用工具时，Claude Code 会收到更新并自动调整工具列表——不需要重连或重启。
## MCP 应用（MCP Apps）
MCP Apps 是第一个官方 MCP 扩展，它让 MCP 工具调用可以返回交互式 UI 组件，直接渲染在聊天界面里。MCP 服务器不再只能返回纯文本，而是可以提供丰富的仪表盘、表单、数据可视化和多步骤工作流——全部内联显示，不用离开对话。
## MCP 引导式输入（Elicitation）
MCP 服务器可以通过交互式对话框向用户请求结构化输入（v2.1.49+）。这让 MCP 服务器可以在工作流程中途请求补充信息——比如弹出确认框、让你从列表里选一项、或者填写必填字段——给 MCP 服务器交互增加了互动性。

如果基于 Java MCP SDK 0.17.0 或更早版本构建的服务器拒绝连接并报"rejected Claude Code's elicitation capability"，请升级到 Java MCP SDK 0.17.1+，或者在它的配置项里加 `"bareElicitationCapability": true`（stdio、`sse`、`http` 和 `ws` 都支持；v2.1.281+），把它限制为表单模式的 elicitation。
## 工具描述和指令的长度上限
Claude Code 会截断每个 MCP 工具的描述和每个服务器的指令，防止话痨型服务器撑爆上下文。默认上限是：服务器指令和前置加载工具的描述各 **4,096 字符**（v2.1.296；从 v2.1.84 到该版本之前是 2,048），通过工具搜索加载的描述是 **16,384 字符**（v2.1.295）。

从 v2.1.280 开始，可以用 `CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` 覆盖它们：你设置的数字会**同时**替换两个上限（比如 `8192` 会抬高较短的、压低较长的）。

从 v2.1.299 开始，来自 Anthropic 自家的 `api.anthropic.com` MCP 服务器的描述和指令会完整传给 Claude，不截断。
重要信息尽量放在描述的开头。
## MCP 提示（Prompts）变成斜杠命令
MCP 服务器可以暴露一些提示（prompts），在 Claude Code 里显示为斜杠命令。命名规则是：
```
/mcp__<服务器名>__<提示名>
```
比如，一个叫 `github` 的服务器有个叫 `review` 的提示，你就可以这样调用：`/mcp__github__review`。
## 服务器去重
同一个 MCP 服务器如果在多个层级（本地、项目、用户）都有定义，**本地配置优先生效**。这样你就可以在本地覆盖项目级或用户级的 MCP 设置，不会产生冲突。
## 近期的生命周期修复（v2.1.136）
v2.1.136 修复了两个存在已久的 MCP 生命周期 bug——如果你跑的是多服务器环境，值得为此升级：
- **MCP 服务器在 `/clear` 后不再消失**：通过 `.mcp.json`、插件或 claude.ai 连接器配置的服务器，在 VS Code、JetBrains 或 Agent SDK 里执行 `/clear` 之后不会再消失了。以前的版本会悄悄丢掉它们，需要重启。
- **OAuth 刷新令牌并发刷新修复**：多服务器 OAuth 环境里，几个服务器同时抢着刷新令牌时不会再丢刷新令牌了。这解决了“每天早上都得重新登录”的问题，它曾经困扰着多个受 OAuth 保护的 MCP 服务器组合。
## 通过 @ 提及使用 MCP 资源
你可以在提示里用 `@` 提及语法直接引用 MCP 资源：
```
@服务器名:协议://资源/路径
```
比如引用某个数据库资源：
```
@database:postgres://mydb/users
```
这样 Claude 就能获取 MCP 资源的内容，并把它作为对话上下文的一部分内联进来。
## MCP 的作用域
MCP 配置可以存在不同的作用域，共享范围不同：
| 作用域 | 参数 | 位置 | 说明 | 共享给谁 | 需要批准吗 |
|-------|------|----------|-------------|------------------|-----------|
| **本地**（默认） | `--scope local` | `~/.claude.json`（按项目路径存放） | 只属于当前用户、当前项目（老版本里叫 `project`） | 只有你自己 | 不需要 |
| **项目** | `--scope project` | `.mcp.json` | 提交进 git 仓库 | 团队成员 | 需要（首次使用时） |
| **用户** | `--scope user` | `~/.claude.json` | 所有项目都可用（老版本里叫 `global`） | 只有你自己 | 不需要 |

添加服务器时用 `--scope`（简写 `-s`）选择作用域。不写的话，Claude Code 默认用 `local`：
```bash
# 项目作用域 —— 写入 .mcp.json，团队共享
claude mcp add --scope project --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"
# 用户作用域 —— 所有项目都能用
claude mcp add --scope user --transport stdio memory -- npx @modelcontextprotocol/server-memory
```
### 使用项目作用域
把项目专用的 MCP 配置放在 `.mcp.json` 里：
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
团队成员第一次使用项目 MCP 时会看到批准提示。在不受信任的工作区里，仓库通过提交 `.claude/settings.json` 自行批准的服务器，**不会**被 `claude mcp list` / `get` 自动启动——它们会显示 `⏸ Pending approval`（等待批准），直到你接受信任对话框；而且在不受信任的文件夹里 `enableAllProjectMcpServers` 会被忽略（v2.1.196）。
## MCP 配置管理
### 添加 MCP 服务器
```bash
# 添加基于 HTTP 的服务器
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"
# 添加本地 stdio 服务器
claude mcp add --transport stdio database -- npx @company/db-server
# 列出所有 MCP 服务器
claude mcp list
# 查看某个服务器的详情
claude mcp get github
# 删除一个 MCP 服务器
claude mcp remove github
# 重置项目级批准选项
claude mcp reset-project-choices
# 从命令行认证一个 MCP 服务器（v2.1.186+）
claude mcp login github
# 退出某个 MCP 服务器的登录（v2.1.186+）
claude mcp logout github
# 从 Claude Desktop 导入
claude mcp add-from-claude-desktop
# 用一段 JSON 添加服务器（脚本化安装很有用）
claude mcp add-json events-server '{"type":"stdio","command":"npx","args":["@modelcontextprotocol/server-events"]}'
```
> **注意**：在 JSON 配置里——`.mcp.json`、`~/.claude.json` 或 `claude mcp add-json`——`type` 字段接受 `streamable-http` 作为 `http` 的别名。MCP 规范里这种传输方式就叫 `streamable-http`，所以从服务器官方文档里抄来的配置不用改就能用。

从 v2.1.238 开始，`claude mcp list` 和 `claude mcp get` 会把已禁用的服务器显示为 `⊘ Disabled`，并且不会连接它们做健康检查。被组织策略拒绝的服务器在这两个命令里会显示 `✘ Blocked by enterprise managed policy`；被允许列表、拒绝列表或其他托管 MCP 限制过滤掉的服务器则直接不显示。

`claude mcp login <名称>` / `claude mcp logout <名称>` 是 `/mcp` 菜单里 OAuth 流程的非交互版——不开菜单就能登录或登出。给 `login` 加 `--no-browser` 可以在 SSH 或无头会话里完成 OAuth（流程会通过标准输入转发）。

`claude mcp remove` 会删除已存的 OAuth 令牌，但不会吊销它们；如果授权服务器支持吊销，请先运行 `claude mcp logout <名称>` 再 `claude mcp remove <名称>`。
## 可用的 MCP 服务器一览表
| MCP 服务器 | 用途 | 常用工具 | 认证方式 | 实时性 |
|------------|---------|--------------|------|-----------|
| **文件系统** | 文件操作 | read、write、delete | 系统权限 | ✅ 是 |
| **GitHub** | 仓库管理 | list_prs、create_issue、push | OAuth | ✅ 是 |
| **Slack** | 团队沟通 | send_message、list_channels | 令牌 | ✅ 是 |
| **数据库** | SQL 查询 | query、insert、update | 凭据 | ✅ 是 |
| **Google Docs** | 文档访问 | read、write、share | OAuth | ✅ 是 |
| **Asana** | 项目管理 | create_task、update_status | API Key | ✅ 是 |
| **Stripe** | 支付数据 | list_charges、create_invoice | API Key | ✅ 是 |
| **Memory** | 持久记忆 | store、retrieve、delete | 本地 | ❌ 否 |
## 实战示例
### 示例 1：GitHub MCP 配置
**文件：** `.mcp.json`（项目根目录）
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
**GitHub MCP 可用的工具：**
#### Pull Request（PR）管理
- `list_prs` - 列出仓库里所有 PR
- `get_pr` - 获取 PR 详情（包括 diff）
- `create_pr` - 创建新 PR
- `update_pr` - 更新 PR 描述/标题
- `merge_pr` - 把 PR 合并进主分支
- `review_pr` - 添加评审评论
**示例请求：**
```
/mcp__github__get_pr 456
# 返回：标题：Add dark mode support
# 作者：@alice
# 描述：用 CSS 变量实现暗色主题
# 状态：OPEN
# 评审人：@bob, @charlie
```
#### Issue（议题）管理
- `list_issues` - 列出所有 issue
- `get_issue` - 获取 issue 详情
- `create_issue` - 创建新 issue
- `close_issue` - 关闭 issue
- `add_comment` - 给 issue 加评论
#### 仓库信息
- `get_repo_info` - 仓库详情
- `list_files` - 文件树结构
- `get_file_content` - 读取文件内容
- `search_code` - 全库代码搜索
#### 提交操作
- `list_commits` - 提交历史
- `get_commit` - 某次提交的详情
- `create_commit` - 创建新提交
**配置方法：**
```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="your_github_token"
# 或者直接用 CLI 添加：
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"
```
### 配置中的环境变量展开
MCP 配置支持环境变量展开和默认值回退。`${VAR}` 和 `${VAR:-default}` 语法可以用在以下字段：`command`、`args`、`env`、`url` 和 `headers`。
```json
{
  "mcpServers": {
    "api-server": {
      "type": "http",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}",
        "X-Custom-Header": "${CUSTOM_HEADER:-default-value}"
      }
    },
    "local-server": {
      "command": "${MCP_BIN_PATH:-npx}",
      "args": ["${MCP_PACKAGE:-@company/mcp-server}"],
      "env": {
        "DB_URL": "${DATABASE_URL:-postgresql://localhost/dev}"
      }
    }
  }
}
```
变量在运行时展开：
- `${VAR}` - 使用环境变量；如果没设置（也没有默认值），服务器还是会加载，用字面量 `${VAR}`，并且 `claude mcp list` 和 `/mcp` 会警告缺少变量
- `${VAR:-default}` - 使用环境变量，没设置就用默认值。注意：变量被设置为**空字符串**也算“已设置”，会展开为空（比如 `url` 变成 `/mcp`）；想用默认值就得把它彻底取消设置
### 示例 2：数据库 MCP 配置
**配置：**
```json
{
  "mcpServers": {
    "database": {
      "command": "npx",
      "args": ["-y", "@bytebase/dbhub", "--dsn", "${DATABASE_URL}"]
    }
  }
}
```
**使用示例：**
```markdown
用户：帮我把下了超过 10 单的用户查出来
Claude：好的，我来查数据库。
# 用 MCP 数据库工具执行：
SELECT u.*, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id
HAVING COUNT(o.id) > 10
ORDER BY order_count DESC;
# 结果：
- Alice：15 单
- Bob：12 单
- Charlie：11 单
```
**配置方法：**
```bash
export DATABASE_URL="postgresql://user:pass@localhost/mydb"
claude mcp add --transport stdio database -- npx -y @bytebase/dbhub \
  --dsn "$DATABASE_URL"
```
> **警告**：这样配置等于把写权限给了 Claude。DBHub 的 `execute_sql` 工具会执行收到的任何 SQL，包括 `UPDATE`、`DELETE` 和 `DROP`，除非你开启只读模式。请用本地或一次性数据库，千万别连生产库。

**只读配置（推荐）：**
先创建一个只能执行 `SELECT` 的数据库用户（PostgreSQL 示例）：
```sql
CREATE ROLE claude_readonly LOGIN PASSWORD 'change-me';
GRANT CONNECT ON DATABASE mydb TO claude_readonly;
GRANT USAGE ON SCHEMA public TO claude_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO claude_readonly;
```
在 `dbhub.toml` 里开启只读模式。旧的 `--readonly` 参数已经失效了。DBHub 会从环境变量里读取 `${DATABASE_URL}`，所以凭据不用写进文件：
```toml
[[sources]]
id = "default"
dsn = "${DATABASE_URL}"
[[tools]]
name = "execute_sql"
source = "default"
readonly = true
```
然后把 DBHub 指向这个文件，而不是传 `--dsn`。先删掉上面添加的有写权限的 `database` 服务器，因为 Claude Code 不允许添加同名服务器：
```bash
# 替换上面添加的可写服务器
claude mcp remove database
export DATABASE_URL="postgresql://claude_readonly:change-me@localhost/mydb"
claude mcp add --transport stdio database -- npx -y @bytebase/dbhub \
  --config "$PWD/dbhub.toml"
```
只读模式是靠过滤 SQL 文本来实现的，过去曾被绕过过（DBHub 0.22.6 已修复），所以真正能保护你数据的还是那个只能 `SELECT` 的数据库用户。参见 [DBHub 只读模式](https://dbhub.ai/tools/execute-sql#read-only-mode)。
### 示例 3：多 MCP 联合作战
**场景：生成每日报告**
```markdown
# 用多个 MCP 生成每日报告的工作流
## 准备
1. GitHub MCP - 拉取 PR 指标
2. 数据库 MCP - 查询销售数据
3. Slack MCP - 发布报告
4. 文件系统 MCP - 保存报告
## 工作流
### 第 1 步：获取 GitHub 数据
/mcp__github__list_prs completed:true last:7days
输出：
- PR 总数：42
- 平均合并时间：2.3 小时
- 评审周转：1.1 小时
### 第 2 步：查询数据库
SELECT COUNT(*) as sales, SUM(amount) as revenue
FROM orders
WHERE created_at > NOW() - INTERVAL '1 day'
输出：
- 销量：247
- 营收：$12,450
### 第 3 步：生成报告
把数据整合成 HTML 报告
### 第 4 步：保存到文件系统
把 report.html 写入 /reports/
### 第 5 步：发到 Slack
把摘要发到 #daily-reports 频道
最终输出：
✅ 报告已生成并发布
📊 本周合并了 47 个 PR
💰 今日销售额 $12,450
```
**配置方法：**
```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="your_github_token"
export DATABASE_URL="postgresql://user:pass@localhost/mydb"
export SLACK_BOT_TOKEN="your_slack_bot_token"
export SLACK_TEAM_ID="your_slack_team_id"
# 通过 CLI 添加每个 MCP 服务器，或者在 .mcp.json 里配置
```
### 示例 4：文件系统 MCP 操作
**配置：**
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-filesystem", "/home/user/projects"]
    }
  }
}
```
**可用操作：**
| 操作 | 命令 | 用途 |
|-----------|---------|---------|
| 列出文件 | `ls ~/projects` | 显示目录内容 |
| 读文件 | `cat src/main.ts` | 读取文件内容 |
| 写文件 | `create docs/api.md` | 创建新文件 |
| 编辑文件 | `edit src/app.ts` | 修改文件 |
| 搜索 | `grep "async function"` | 在文件中搜索 |
| 删除 | `rm old-file.js` | 删除文件 |
**配置方法：**
```bash
# 直接用 CLI 添加：
claude mcp add --transport stdio filesystem -- npx @modelcontextprotocol/server-filesystem /home/user/projects
```
## MCP 和 Memory 怎么选？决策图
```mermaid
graph TD
    A["需要外部数据吗？"]
    A -->|不需要| B["用 Memory"]
    A -->|需要| C["数据变化频繁吗？"]
    C -->|不/很少变| B
    C -->|经常变| D["用 MCP"]
    B -->|存储| E["偏好设置<br/>上下文<br/>历史记录"]
    D -->|访问| F["实时 API<br/>数据库<br/>外部服务"]
    style A fill:#fff3e0,stroke:#333,color:#333
    style B fill:#e1f5fe,stroke:#333,color:#333
    style C fill:#fff3e0,stroke:#333,color:#333
    style D fill:#f3e5f5,stroke:#333,color:#333
    style E fill:#e8f5e9,stroke:#333,color:#333
    style F fill:#e8f5e9,stroke:#333,color:#333
```
一句话记住：**Memory 存的是“不会变的东西”**（你的偏好、上下文、历史），**MCP 连的是“一直变的东西”**（最新的 GitHub issue、实时数据库查询、即时数据）。
## 请求/响应模式
```mermaid
sequenceDiagram
    participant App as Claude
    participant MCP as MCP 服务器
    participant DB as 数据库
    App->>MCP: 请求："SELECT * FROM users WHERE id=1"
    MCP->>DB: 执行查询
    DB-->>MCP: 结果集
    MCP-->>App: 返回解析后的数据
    App->>App: 处理结果
    App->>App: 继续任务
    Note over MCP,DB: 实时访问<br/>不做缓存
```
## 环境变量
把敏感凭据存到环境变量里：
```bash
# ~/.bashrc 或 ~/.zshrc
export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_xxxxxxxxxxxxx"
export DATABASE_URL="postgresql://user:pass@localhost/mydb"
export SLACK_BOT_TOKEN="your-slack-bot-token"
export SLACK_TEAM_ID="T0000000000"
```
然后在 MCP 配置里引用它们：
```json
{
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PERSONAL_ACCESS_TOKEN}"
  }
}
```
## 让 Claude 自己当 MCP 服务器（`claude mcp serve`）
Claude Code 本身也能反过来当 MCP 服务器，给其他应用用。这样外部工具、编辑器、自动化系统都可以通过标准 MCP 协议调用 Claude 的能力。
```bash
# 在 stdio 上把 Claude Code 启动为 MCP 服务器
claude mcp serve
```
其他应用可以像连接任何 stdio 类型的 MCP 服务器一样连上来。比如，在另一个 Claude Code 实例里把 Claude Code 当作 MCP 服务器添加：
```bash
claude mcp add --transport stdio claude-agent -- claude mcp serve
```
这在搭建多智能体工作流时很有用——让一个 Claude 实例指挥另一个。
## 托管 MCP 配置（企业版）
对于企业部署，IT 管理员通过两套独立机制来强制执行 MCP 服务器策略：一个 `managed-mcp.json` 文件用于部署一套固定的服务器（管理员独占控制），以及 `allowedMcpServers` / `deniedMcpServers` 设置键用于筛选哪些已配置的服务器可以加载。
**位置：**
- macOS：`/Library/Application Support/ClaudeCode/managed-mcp.json`
- Linux 和 WSL：`/etc/claude-code/managed-mcp.json`
- Windows：`C:\Program Files\ClaudeCode\managed-mcp.json`
`managed-mcp.json` 的格式和项目 `.mcp.json` 一样——顶层是 `mcpServers` 映射。它的作用是**部署**服务器，不是筛选：
```json
{
  "mcpServers": {
    "example-remote": {
      "type": "http",
      "url": "https://mcp.example.com/mcp"
    },
    "company-internal": {
      "type": "stdio",
      "command": "/usr/local/bin/company-mcp-server",
      "args": ["--config", "/etc/company/mcp-config.json"]
    }
  }
}
```
这台机器上的任何用户都能读到这个文件，所以千万别把凭据放在 `env` 块里。请使用 `${VAR}` 展开、OAuth 或 `headersHelper`。
> **注意（v2.1.305）**：`managed-mcp.json` 里的服务器不需要写进 `allowedMcpServers`。只有当托管服务器在 `env` 之外使用了 `${VAR}` 展开时，允许列表才会检查它；v2.1.305 之前连只在 `env` 里用 `${VAR}` 的服务器也会被检查。如果你以前靠 `allowedMcpServers` 来挡住这类服务器，升级后它会直接加载、不弹提示；想继续挡住它，请加一条 `deniedMcpServers`。

**筛选：允许列表和拒绝列表**
`allowedMcpServers`、`deniedMcpServers` 和 `allowAllClaudeAiMcps` 是**设置键，不是 `managed-mcp.json` 的字段**。要放到托管设置源里——服务器托管设置、`managed-settings.json`、MDM 配置文件或注册表——它们才会生效：
- `allowedMcpServers` —— 允许的服务器白名单。要同时设置 `allowManagedMcpServersOnly: true`，并放在**同一个**托管源里，否则允许列表会在所有作用域之间合并，用户可以自己放宽你的限制。
- `deniedMcpServers` —— 被封禁的服务器黑名单。无论怎样都会从所有作用域合并。
- `allowAllClaudeAiMcps` —— 在部署 `managed-mcp.json` 的同时，允许加载 claude.ai 云端连接器（v2.1.149+）。只从管理员控制的策略层读取。
每一项是一个对象，只带**一个**键：

| 键 | 匹配对象 |
|-----|---------|
| `serverUrl` | 远程服务器 URL，精确匹配或用 `*` 通配符 |
| `serverCommand` | 启动 stdio 服务器的确切命令和参数，数组形式——每个参数、按顺序 |
| `serverName` | 用户起的名字。**只能精确匹配，不支持通配符** |
**配置示例：**
```json
{
  "allowedMcpServers": [
    { "serverUrl": "https://mcp.example.com/*" },
    { "serverCommand": ["/usr/local/bin/company-mcp-server", "--config", "/etc/company/mcp-config.json"] }
  ],
  "deniedMcpServers": [
    { "serverName": "untrusted-server" },
    { "serverUrl": "http://*" }
  ],
  "allowManagedMcpServersOnly": true
}
```
第三个托管设置 `managedMcpServers`（v2.1.259+），让组织能给所有用户下发 HTTP/SSE MCP 服务器。条目格式和 `.mcp.json` 一样；写了要运行命令的条目会被跳过。
> **注意**：当一个服务器同时被 `allowedMcpServers` 和 `deniedMcpServers` 匹配时，**拒绝规则优先**。
## 插件自带的 MCP 服务器
插件可以捆绑自己的 MCP 服务器，装上插件就自动可用。插件 MCP 服务器有两种定义方式：
1. **独立的 `.mcp.json`** —— 在插件根目录放一个 `.mcp.json` 文件
2. **内联在 `plugin.json` 里** —— 直接在插件清单里定义 MCP 服务器
用 `${CLAUDE_PLUGIN_ROOT}` 变量来引用相对于插件安装目录的路径：
```json
{
  "mcpServers": {
    "plugin-tools": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/dist/mcp-server.js"],
      "env": {
        "CONFIG_PATH": "${CLAUDE_PLUGIN_ROOT}/config.json"
      }
    }
  }
}
```
## 子代理专属的 MCP
MCP 服务器可以直接在 agent 的 frontmatter 里用 `mcpServers:` 键定义，把作用域限定在某个特定子代理上，而不是整个项目。当某个 agent 需要用一个别的 agent 都不需要的 MCP 服务器时，这招很好使。
```yaml
---
name: my-tool-agent
description: 使用 my-tool 执行特殊操作
mcpServers:
  my-tool:
    type: http
    url: https://my-tool.example.com/mcp
---
你是一个可以使用 my-tool 执行特殊操作的 agent。
```
子代理专属的 MCP 服务器只在那个 agent 的执行上下文里可用，不会共享给父代理或兄弟代理。
## MCP 输出限制
Claude Code 会限制 MCP 工具的输出量，防止上下文爆炸：
| 限制 | 阈值 | 行为 |
|-------|-----------|----------|
| **警告** | 10,000 tokens | 显示“输出过大”的警告 |
| **默认上限** | 25,000 tokens | 超过就保存到文件，对话里只放文件路径 |
| **磁盘持久化** | 50,000 字符 | 超过 5 万字符的工具结果会写到磁盘上 |

最大输出上限可以通过 `MAX_MCP_OUTPUT_TOKENS` 环境变量调整：
```bash
# 把最大输出调到 50,000 tokens
export MAX_MCP_OUTPUT_TOKENS=50000
```
## 长耗时工具调用自动转入后台（v2.1.212）
MCP 工具调用超过 2 分钟后会自动转到后台，会话不会被慢工具卡住，可以继续干别的。阈值可以通过 `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` 调整或关闭：
```bash
# 把自动转后台的阈值改成 5 分钟（300,000 毫秒）
export CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS=300000
```
设为 `0` 可以关闭自动转后台；`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` 会把后台任务、后台命令和后台子代理一起关掉。想给单次调用限时，可以在服务器配置里加 `timeout`（毫秒，硬性挂钟时限），或者用 `MCP_TOOL_TIMEOUT` 对所有服务器生效（默认约 28 小时）。
### MCP 任务（公开测试版，v2.1.304+）
支持 MCP 任务扩展的服务器可以自己跑长任务：Claude 的工具调用在服务器接受任务后立刻返回，底部状态栏会显示类似 `1 MCP task` 的计数，任务结束时 Claude 拿到结果。在 `/tasks` 里用 `x` 可以停止一个任务。远程服务器上的任务在你退出后还会继续跑；恢复同一个会话就能继续跟踪它。

任务需要协议版本 2026-07-28、功能标志拉取（所以 Bedrock、Vertex、Foundry 或关闭遥测的不行）以及终端 CLI、Agent SDK 或 GitHub Actions 会话。非交互式运行只有通过 Agent SDK 或 `claude -p --input-format stream-json` 才能拿到任务，而且还需要 `CLAUDE_AUTO_BACKGROUND_TASKS=1`（普通的 `claude -p "<提示>"` 拿不到）。VS Code 和桌面应用拿不到，子代理发起的调用也永远不会变成任务。

想让 Claude 等待任务结果，设 `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND=1`（或者设 `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS=0` 等待每一次 MCP 调用）。
## 用代码执行解决上下文膨胀
随着 MCP 的普及，同时连接几十个服务器、成百上千个工具会带来一个大难题：**上下文膨胀**。这可以说是 MCP 规模化之后最大的痛点，Anthropic 工程团队提出了一个优雅的解法——用代码执行代替直接工具调用。
> **来源**：[Code Execution with MCP: Building More Efficient Agents](https://www.anthropic.com/engineering/code-execution-with-mcp) —— Anthropic 工程博客
### 问题所在：两种 token 浪费
**1. 工具定义挤爆上下文窗口**
大多数 MCP 客户端会把所有工具定义一次性加载进来。连了几千个工具时，模型还没读用户的请求，就得先消化几十万 token 的工具定义。

**2. 中间结果额外消耗 token**
每个中间工具结果都要经过模型上下文。想象把一份会议记录从 Google Drive 搬到 Salesforce——完整记录会在上下文里**跑两遍**：读一遍、写一遍。一份 2 小时的会议记录可能意味着 5 万多个多余的 token。
```mermaid
graph LR
    A["模型"] -->|"工具调用：getDocument"| B["MCP 服务器"]
    B -->|"完整会议记录（5万 token）"| A
    A -->|"工具调用：updateRecord<br/>（完整记录再发一遍）"| B
    B -->|"确认"| A
    style A fill:#ffcdd2,stroke:#333,color:#333
    style B fill:#f3e5f5,stroke:#333,color:#333
```
### 解法：把 MCP 工具当代码 API 用
工具定义和结果不再经过上下文窗口，而是让 agent **写代码**去调用作为 API 的 MCP 工具。代码在沙盒执行环境里跑，只有最终结果返回给模型。
```mermaid
graph LR
    A["模型"] -->|"写代码"| B["代码执行<br/>环境"]
    B -->|"直接调用工具"| C["MCP 服务器"]
    C -->|"数据留在<br/>执行环境里"| B
    B -->|"只有最终结果<br/>（少量 token）"| A
    style A fill:#c8e6c9,stroke:#333,color:#333
    style B fill:#e1f5fe,stroke:#333,color:#333
    style C fill:#e8f5e9,stroke:#333,color:#333
```
#### 工作原理
MCP 工具被呈现成一棵带类型定义的函数文件树：
```
servers/
├── google-drive/
│   ├── getDocument.ts
│   └── index.ts
├── salesforce/
│   ├── updateRecord.ts
│   └── index.ts
└── ...
```
每个工具文件是一个带类型的包装函数：
```typescript
// ./servers/google-drive/getDocument.ts
import { callMCPTool } from "../../../client.js";
interface GetDocumentInput {
  documentId: string;
}
interface GetDocumentResponse {
  content: string;
}
export async function getDocument(
  input: GetDocumentInput
): Promise<GetDocumentResponse> {
  return callMCPTool<GetDocumentResponse>(
    'google_drive__get_document',
    input
  );
}
```
然后 agent 写代码来编排工具：
```typescript
import * as gdrive from './servers/google-drive';
import * as salesforce from './servers/salesforce';
// 数据在工具之间直接流动——完全不经过模型
const transcript = (
  await gdrive.getDocument({ documentId: 'abc123' })
).content;
await salesforce.updateRecord({
  objectType: 'SalesMeeting',
  recordId: '00Q5f000001abcXYZ',
  data: { Notes: transcript }
});
```
**结果：token 消耗从约 150,000 降到约 2,000——减少了 98.7%。**
### 主要好处
| 好处 | 说明 |
|---------|-------------|
| **渐进式披露** | Agent 浏览文件系统，只加载需要的工具定义，而不是全部预加载 |
| **节省上下文的结果** | 数据在返回给模型之前，先在执行环境里被过滤/加工 |
| **强大的控制流** | 循环、条件、错误处理都在代码里跑，不用在模型那边来回折腾 |
| **隐私保护** | 中间数据（个人敏感信息等）留在执行环境里，永远不进模型上下文 |
| **状态持久化** | Agent 可以把中间结果存成文件，构建可复用的技能函数 |
#### 示例：过滤大数据集
```typescript
// 不用代码执行 —— 10,000 行数据全部涌入上下文
// TOOL CALL: gdrive.getSheet(sheetId: 'abc123')
// -> 10,000 行全在上下文里
// 用代码执行 —— 在执行环境里先过滤
const allRows = await gdrive.getSheet({ sheetId: 'abc123' });
const pendingOrders = allRows.filter(
  row => row["Status"] === 'pending'
);
console.log(`找到 ${pendingOrders.length} 个待处理订单`);
console.log(pendingOrders.slice(0, 5)); // 只有 5 行到达模型
```
#### 示例：不用来回跑的循环
```typescript
// 轮询部署通知 —— 完全在代码里跑
let found = false;
while (!found) {
  const messages = await slack.getChannelHistory({
    channel: 'C123456'
  });
  found = messages.some(
    m => m.text.includes('deployment complete')
  );
  if (!found) await new Promise(r => setTimeout(r, 5000));
}
console.log('收到部署通知');
```
### 权衡与代价
代码执行也带来自己的复杂度。运行 agent 生成的代码需要：
- 一个**安全的沙盒执行环境**，要有合适的资源限制
- 对执行的代码做**监控和日志记录**
- 相比直接工具调用有额外的**基础设施开销**
好处——更低的 token 成本、更低的延迟、更强的工具组合能力——要和这些实现成本放一起权衡。只有几个 MCP 服务器的 agent，直接工具调用可能更简单；规模化场景（几十个服务器、几百个工具），代码执行是质的飞跃。
### MCPorter：MCP 工具组合的运行时
[MCPorter](https://github.com/steipete/mcporter) 是一个 TypeScript 运行时和 CLI 工具集，让调用 MCP 服务器不用写一堆样板代码——还通过按需暴露工具和带类型的包装来减少上下文膨胀。
**它解决什么问题：**
与其把所有 MCP 服务器的所有工具定义一次性加载进来，MCPorter 让你按需发现、查看和调用特定工具——保持上下文精瘦。
**主要功能：**
| 功能 | 说明 |
|---------|-------------|
| **零配置发现** | 自动从 Cursor、Claude、Codex 或本地配置里发现 MCP 服务器 |
| **带类型的工具客户端** | `mcporter emit-ts` 生成 `.d.ts` 接口和可直接运行的包装 |
| **可组合的 API** | `createServerProxy()` 把工具暴露为驼峰命名的方法，带 `.text()`、`.json()`、`.markdown()` 辅助函数 |
| **CLI 生成** | `mcporter generate-cli` 把任何 MCP 服务器变成独立 CLI，支持 `--include-tools` / `--exclude-tools` 过滤 |
| **参数隐藏** | 可选参数默认隐藏，减少 schema 的冗长 |
**安装：**
```bash
npx mcporter list          # 无需安装 —— 立刻发现服务器
pnpm add mcporter          # 加到项目里
brew install steipete/tap/mcporter  # macOS 用 Homebrew
```
**示例 —— 在 TypeScript 里组合工具：**
```typescript
import { createRuntime, createServerProxy } from "mcporter";
const runtime = await createRuntime();
const gdrive = createServerProxy(runtime, "google-drive");
const salesforce = createServerProxy(runtime, "salesforce");
// 数据在工具之间流动，不经过模型上下文
const doc = await gdrive.getDocument({ documentId: "abc123" });
await salesforce.updateRecord({
  objectType: "SalesMeeting",
  recordId: "00Q5f000001abcXYZ",
  data: { Notes: doc.text() }
});
```
**示例 —— CLI 直接调用工具：**
```bash
# 直接调用某个工具
npx mcporter call linear.create_comment issueId:ENG-123 body:'Looks good!'
# 列出可用的服务器和工具
npx mcporter list
```
MCPorter 和上面讲的代码执行方案是互补的：它提供了把 MCP 工具当作带类型 API 调用的运行时基础设施——让中间数据不进模型上下文变得简单直接。
## 最佳实践
### 安全注意事项
#### 应该做的 ✅
- 所有凭据都用环境变量存
- 定期轮换令牌和 API 密钥（建议每月）
- 尽量用只读令牌
- 把 MCP 服务器的访问权限限制到最小必需范围
- 监控 MCP 服务器的使用和访问日志
- 外部服务尽量用 OAuth 认证
- 给 MCP 请求加限流
- 上生产前先测试 MCP 连接
- 把所有在用的 MCP 连接记录在案
- 及时更新 MCP 服务器软件包
#### 不要做的 ❌
- 别把凭据硬编码在配置文件里
- 别把令牌和密钥提交进 git
- 别在团队聊天或邮件里发令牌
- 团队项目别用个人令牌
- 别授予多余的权限
- 别忽视认证错误
- 别把 MCP 端点暴露到公网
- 别用 root/管理员权限跑 MCP 服务器
- 别把敏感数据缓存在日志里
- 别禁用认证机制
### 配置最佳实践
1. **版本控制**：`.mcp.json` 提交进 git，但机密用环境变量
2. **最小权限**：每个 MCP 服务器只给它需要的最少权限
3. **隔离**：可能的话让不同 MCP 服务器跑在独立进程里
4. **监控**：记录所有 MCP 请求和错误，方便审计
5. **测试**：上线前把所有 MCP 配置测一遍
### 性能小贴士
- 常用数据在应用层做缓存
- MCP 查询写具体一点，减少数据传输
- 监控 MCP 操作的响应时间
- 外部 API 考虑加限流
- 多个操作尽量批量执行
## 安装指引
### 前置条件
- 已安装 Node.js 和 npm
- 已安装 Claude Code CLI
- 备好外部服务的 API 令牌/凭据
### 一步一步来
1. **添加第一个 MCP 服务器**（以 GitHub 为例）：
```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer YOUR_GITHUB_PAT"
```
或者在项目根目录创建 `.mcp.json`：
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
2. **设置环境变量：**
```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="your_github_personal_access_token"
```
3. **测试连接：**
```bash
claude /mcp
```
4. **使用 MCP 工具：**
```bash
/mcp__github__list_prs
/mcp__github__create_issue "标题" "描述"
```
### 各服务的安装方法
**GitHub MCP：**
```bash
npm install -g @modelcontextprotocol/server-github
```
**数据库 MCP：**
```bash
npm install -g @bytebase/dbhub
```
**文件系统 MCP：**
```bash
npm install -g @modelcontextprotocol/server-filesystem
```
**Slack MCP（该包已弃用）：**
```bash
npm install -g @modelcontextprotocol/server-slack
```
## 故障排查
### 先看错误输出（v2.1.219+）
服务器连不上时，先运行 `claude mcp list`（或会话里的 `/mcp`），别急着乱改。Claude Code 现在会在失败的服务器旁边打印 **HTTP 状态码和服务器的错误文本**，你看到的是 `401 Unauthorized` 或 `404 Not Found`，而不是一句笼统的“连接失败”：
```bash
# 显示连接状态，失败的还会附上 HTTP 状态和错误文本
claude mcp list
```
先读状态码——它告诉你该用哪个修法：
- `401` / `403` → 凭据错误或过期；用 `claude mcp login <名称>` 重新认证
- `404` → URL 不对（通常是少了 `/mcp` 或 `/sse` 路径后缀）
- `5xx` / 超时 → 远程服务器挂了；参见[连接超时](#连接超时)
### 配置值里有隐藏空白（v2.1.219+）
当 MCP 配置值有**前后空格**时，Claude Code 会发出警告。这是导致认证失败的常见又难发现的坑：从浏览器或聊天消息里复制的令牌，经常带着一个结尾的空格或换行，它会原封不动地出现在 `Authorization` 头里，然后被当成无效凭据。看到这个警告，去 `.mcp.json`（或它展开的环境变量）里检查并修剪一下：
```bash
# 用分隔符把隐藏的前后空白暴露出来
printf '[%s]\n' "$GITHUB_PERSONAL_ACCESS_TOKEN"
```
### 无头运行中被跳过的服务器（v2.1.219+）
通过 `--mcp-config` 传入的服务器如果配置校验失败，会被**跳过**而不是中止运行——所以无头脚本可能看起来一切正常，其实少了一半工具。Claude Code 现在会报告哪些被丢弃了：
- **无头 / `-p` 运行**：stream-json 的 `init` 事件带一个 `mcp_server_errors` 字段，列出每个被跳过的条目。信任运行结果之前先检查它。
- **交互式终端运行**：同样的问题在会话开始时打印成启动警告。
```bash
# 检查无头运行中被跳过的 --mcp-config 条目
claude -p "list my tools" --mcp-config ./servers.json \
  --output-format stream-json --verbose \
  | jq -r 'select(.type == "system" and .subtype == "init") | .mcp_server_errors'
```
### MCP 服务器找不到
```bash
# 确认 MCP 服务器已安装
npm list -g @modelcontextprotocol/server-github
# 没装就装上
npm install -g @modelcontextprotocol/server-github
```
### 认证失败
```bash
# 确认环境变量已设置
echo $GITHUB_PERSONAL_ACCESS_TOKEN
# 需要的话重新导出
export GITHUB_PERSONAL_ACCESS_TOKEN="your_token"
# 确认令牌权限正确
# 在这里检查 GitHub 令牌的作用域：https://github.com/settings/tokens
```
### 连接超时
- 检查网络连通性：`ping api.github.com`
- 确认 API 端点可以访问
- 检查 API 限流
- 在服务器配置里调高 `timeout`（毫秒），或者用 `MCP_TOOL_TIMEOUT` 作用于所有服务器
- 检查防火墙或代理问题
### MCP 服务器崩溃
- 查看日志：`~/.claude/logs/`
- 确认所有环境变量已设置
- 确认文件权限正确
- 尝试重装 MCP 服务器包
- 检查同端口是否有冲突进程
## 相关概念
### Memory 与 MCP 的区别
- **Memory**：存储持久的、不变的数据（偏好、上下文、历史）
- **MCP**：访问实时的、变化的数据（API、数据库、实时服务）
### 什么时候用哪个
- **用 Memory**：用户偏好、对话历史、学习到的上下文
- **用 MCP**：最新的 GitHub issue、实时数据库查询、即时数据
### 与 Claude 其他功能的配合
- MCP 和 Memory 结合使用，获得丰富的上下文
- 在提示里使用 MCP 工具，提升推理质量
- 用多个 MCP 完成复杂工作流
## 更多资源
- [MCP 官方文档](https://code.claude.com/docs/en/mcp)
- [MCP 协议规范](https://modelcontextprotocol.io/specification)
- [MCP GitHub 仓库](https://github.com/modelcontextprotocol/servers)
- [可用的 MCP 服务器](https://github.com/modelcontextprotocol/servers)
- [MCPorter](https://github.com/steipete/mcporter) —— 调用 MCP 服务器的 TypeScript 运行时与 CLI，无需样板代码
- [Code Execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) —— Anthropic 工程博客：解决上下文膨胀
- [Claude Code CLI 参考](https://code.claude.com/docs/en/cli-reference)
- [Claude API 文档](https://docs.anthropic.com)
---
**最后更新**：2026 年 11 月 1 日
**Claude Code 版本**：2.1.316
**来源**：
- https://code.claude.com/docs/en/mcp
- https://code.claude.com/docs/en/managed-mcp
- https://code.claude.com/docs/en/changelog
- https://github.com/anthropics/claude-code/releases/tag/v2.1.117
- https://github.com/anthropics/claude-code/releases/tag/v2.1.139
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/mcp#configure-tool-search
- https://code.claude.com/docs/en/env-vars
- https://github.com/anthropics/claude-code/releases/tag/v2.1.285
- https://github.com/anthropics/claude-code/releases/tag/v2.1.296
- https://code.claude.com/docs/en/mcp#tool-search-for-mcp-server-authors
- https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcp-json
- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/changelog#2-1-305
- https://code.claude.com/docs/en/mcp#tool-search-through-an-llm-gateway
- https://code.claude.com/docs/en/managed-mcp#how-allowlists-and-denylists-apply-to-the-managed-set
- https://code.claude.com/docs/en/mcp#mcp-tasks-that-run-on-the-server
- https://code.claude.com/docs/en/mcp#what-a-call-needs-to-become-an-mcp-task
- https://code.claude.com/docs/en/mcp#make-claude-wait-for-the-result-of-an-mcp-task
- https://code.claude.com/docs/en/mcp#automatic-backgrounding-of-long-tool-calls
- https://code.claude.com/docs/en/mcp#time-limits-on-mcp-tool-calls
- https://code.claude.com/docs/en/changelog#2-1-307
- https://code.claude.com/docs/en/mcp#mark-tools-that-are-safe-to-call-twice
- https://code.claude.com/docs/en/mcp#variables-set-to-an-empty-string
- https://code.claude.com/docs/en/mcp#managing-your-servers
- https://code.claude.com/docs/en/mcp#server-status
- https://code.claude.com/docs/en/errors#mcp-server-rejected-the-elicitation-capability
- https://code.claude.com/docs/en/mcp#elicitation-modes-claude-code-declares
- https://code.claude.com/docs/en/mcp#use-oauth-with-a-server-behind-an-authenticating-proxy

**兼容模型**：Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Opus 4.8、Claude Haiku 5.5、Claude Haiku 4.5