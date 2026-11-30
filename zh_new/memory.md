# 记忆指南
“记忆”让 Claude 能够跨会话、跨对话地保留上下文。它有两种形式：claude.ai 里的自动归纳记忆，以及 Claude Code 里基于文件系统的 CLAUDE.md。
## 概述
Claude Code 中的记忆提供了可以跨多个会话和对话使用的持久上下文。和那种用完就没的临时上下文窗口不一样，记忆文件能帮你：
- 让整个团队共享同一套项目规范
- 保存你个人的开发偏好
- 为不同目录维护各自专属的规则和配置
- 引入外部文档
- 把记忆纳入版本控制，当作项目的一部分来管理
这套记忆系统是分层的：从“全局的个人偏好”到“某个子目录的专属规则”，粒度很细，你可以精确控制 Claude 记什么、什么时候用。
## 记忆命令速查表
| 命令 | 用途 | 用法 | 什么时候用 |
|---------|---------|-------|-------------|
| `/init` | 初始化项目记忆 | `/init` | 刚开始一个新项目、第一次配置 CLAUDE.md |
| `/memory` | 在编辑器里编辑记忆文件 | `/memory` | 大量更新、重新组织内容、查看现有内容 |
| `#` 前缀 | ~~快速添加一行记忆~~ **已弃用** | — | 改用 `/memory` 或直接在对话里让 Claude 记住 |
| `@路径/文件` | 引入外部内容 | `@README.md` 或 `@docs/api.md` | 在 CLAUDE.md 里引用已有文档 |
## 快速上手：初始化记忆
### `/init` 命令
`/init` 是在 Claude Code 里搭项目记忆最快的方式。它会生成一个包含项目基础文档的 CLAUDE.md 文件。

**用法：**
```bash
/init
```
**它会做什么：**
- 在项目里创建一个新的 CLAUDE.md（通常是 `./CLAUDE.md` 或 `./.claude/CLAUDE.md`）
- 建立项目规范和指导原则
- 打好跨会话持久化上下文的基础
- 给你一个记录项目标准的模板结构

**增强的交互模式：** 设置 `CLAUDE_CODE_NEW_INIT=1` 可以开启多阶段交互流程，一步步带你完成项目配置：
```bash
CLAUDE_CODE_NEW_INIT=1 claude /init
```
**什么时候用 `/init`：**
- 在 Claude Code 里开始一个新项目
- 制定团队编码规范
- 编写关于代码库结构的文档
- 为协作开发搭建记忆层级

**示例流程：**
```markdown
# 在你的项目目录里
/init
# Claude 创建的 CLAUDE.md 大致长这样：
# 项目配置
## 项目概述
- 名称：你的项目
- 技术栈：[你用的技术]
- 团队规模：[开发人数]
## 开发规范
- 代码风格偏好
- 测试要求
- Git 工作流约定
```
### 快速添加记忆
> **注意**：用 `#` 内联添加记忆的快捷方式已经废弃了。请用 `/memory` 直接编辑记忆文件，或者在对话里直接让 Claude 记住（比如“记住这个项目里我们总是用 TypeScript 严格模式”）。

往记忆里加内容的推荐方式有两种：

**方式一：用 `/memory` 命令**
```bash
/memory
```
它会用系统编辑器打开你的记忆文件，直接改就行。

**方式二：直接在对话里说**
```
记住这个项目里我们总是用 TypeScript 严格模式。
请记到记忆里：优先用 async/await 而不是 promise 链。
```
让 Claude “记住”某件事会存到自动记忆（auto memory）里。如果你想改的是 CLAUDE.md，就说“把这条加到 CLAUDE.md 里”，或者自己用 `/memory` 打开文件编辑。

**历史用法**（已失效）：`#` 前缀以前可以这样内联添加规则：
```markdown
# 这个项目里始终使用 TypeScript 严格模式 ← 现在不行了
```
如果你以前用这个写法，请换成 `/memory` 命令或对话方式。
### `/memory` 命令
`/memory` 让你在 Claude Code 会话里直接编辑 CLAUDE.md 记忆文件。它会把记忆文件在系统默认编辑器里打开，方便你做大幅修改。

**用法：**
```bash
/memory
```
**它会做什么：**
- 用系统默认编辑器打开你的记忆文件
- 让你自由地添加、修改、重组内容
- 让你能直接访问记忆层级里的所有文件
- 让你管理跨会话的持久上下文

**什么时候用 `/memory`：**
- 查看现有记忆内容
- 大幅更新项目规范
- 重组记忆结构
- 添加详细文档或指导

**对比：`/memory` vs `/init`**

| 方面 | `/memory` | `/init` |
|--------|-----------|---------|
| **用途** | 编辑已有记忆文件 | 初始化新的 CLAUDE.md |
| **场景** | 更新/修改项目上下文 | 开始新项目 |
| **动作** | 打开编辑器修改 | 生成初始模板 |
| **流程** | 日常维护 | 一次性配置 |

**示例流程：**
```markdown
# 打开记忆进行编辑
/memory
# Claude 会给你选项：
# 1. 托管策略记忆（Managed Policy Memory）
# 2. 项目记忆（./CLAUDE.md）
# 3. 用户记忆（~/.claude/CLAUDE.md）
# 4. 本地项目记忆
# 选 2（项目记忆）
# 你的默认编辑器打开 ./CLAUDE.md
# 修改、保存、关闭编辑器
# Claude 自动加载更新后的记忆
```

**使用记忆导入（Import）：**
CLAUDE.md 支持 `@路径/文件` 语法来引入外部内容：
```markdown
# 项目文档
项目概述见 @README.md
可用的 npm 命令见 @package.json
系统设计见 @docs/architecture.md
# 用绝对路径从家目录引入
@~/.claude/my-project-instructions.md
```

**导入功能说明：**
- 支持相对路径和绝对路径（比如 `@docs/api.md` 或 `@~/.claude/my-project-instructions.md`）
- 支持递归导入，最多嵌套 4 层
- 首次从外部位置导入时，出于安全考虑会弹出确认对话框
- 导入指令在 markdown 代码片段或代码块里不会被解析（所以在示例里写它是安全的）
- 引用已有文档，避免重复
- 被引用的内容会自动进入 Claude 的上下文
## 记忆架构
Claude Code 的记忆是一个分层体系，不同层级承担不同职责。和 Claude 网页版/桌面端的 24 小时归纳周期不同（见下文“Claude 网页版/桌面端中的记忆”），Claude Code 有两套记忆系统，都在**每次会话开始时**加载，并且**持续更新**——不是定时刷新：
```mermaid
graph TB
    A["会话开始"]
    B["CLAUDE.md 文件<br/>(你写的)"]
    C["自动记忆<br/>(Claude 写的)"]
    D["Claude 会话"]
    E["你的纠正 /<br/>偏好"]
    B -->|完整加载| A
    C -->|加载 MEMORY.md| A
    A --> D
    D -->|"记住……"| E
    E -->|会话期间写入| C
    D -->|"加到 CLAUDE.md"| B
```
## Claude Code 中的记忆层级
Claude Code 有两套互补的记忆系统，每次对话开始都会加载：**CLAUDE.md 文件**（你自己写的指令）和**自动记忆**（Claude 自己记的笔记）。CLAUDE.md 文件是**拼接进上下文的，而不是互相覆盖**——这不是“高层级替换低层级”的优先级链。`.claude/rules/*.md` 是另一套相关机制，用于按主题或路径限定指令。

**CLAUDE.md 文件的位置，按加载顺序排列（从最宽泛到最具体）：**
| 层级 | 位置 | 用途 |
|-------|----------|---------|
| 托管策略 | macOS: `/Library/Application Support/ClaudeCode/CLAUDE.md`<br>Linux/WSL: `/etc/claude-code/CLAUDE.md`<br>Windows: `C:\Program Files\ClaudeCode\CLAUDE.md` | 由 IT/运维管理的全组织指令。托管 CLAUDE.md 最先加载，不能被 `claudeMdExcludes` 跳过；但如果会话本身关闭了 CLAUDE.md 加载，它也不会加载。硬性规则请用托管的 `permissions.deny` 来强制。 |
| 用户指令 | `~/.claude/CLAUDE.md` | 你在所有项目里的个人偏好 |
| 项目指令 | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 团队共享指令，纳入版本控制。自 v2.1.277 起，当工作目录及以上没有 `CLAUDE.md` 或 `CLAUDE.local.md` 时，`./AGENTS.md` 会在同一层级加载——由 `/config` 里的“项目指令”设置控制 |
| 本地指令 | `./CLAUDE.local.md` | 项目内你个人的偏好；加进 `.gitignore` |
在目录树里，Claude Code 会从工作目录往上找：如果你在 `foo/bar/` 启动，`foo/CLAUDE.md` 会先于 `foo/bar/CLAUDE.md` 加载——也就是说离启动位置越近的文件在上下文中出现得**越晚**，注意这不是“覆盖优先级最高”的意思，只是上下文中的位置先后。在同一个目录里，`CLAUDE.local.md` 会排在 `CLAUDE.md` 之后。工作目录**之下**的子目录里的 CLAUDE.md 和 CLAUDE.local.md 不会在启动时加载，而是当 Claude 读取那些子目录的文件时按需加载。自 v2.1.309 起，按需加载的文件如果超过单文件大小限制，只会加载开头部分，并附一条提示让 Claude 用 Read 工具读取其余内容。这适用于子目录的 CLAUDE.md/CLAUDE.local.md、子目录 `.claude/rules/` 里的规则，以及 `.claude/rules/` 或 `~/.claude/rules/` 中的路径限定规则。200K 上下文窗口下限制是 40,000 字符；1M 窗口下 Opus 4.6 和 Sonnet 4.6 是 200,000 字符，更新的模型是 150,000。可以用 `wc -m path/to/CLAUDE.md` 检查文件大小。组织也可以把托管 CLAUDE.md 的内容直接写进 `managed-settings.json` 的 `claudeMd` 键里，而不必单独部署一个文件。这只在托管/策略设置中生效——在用户或项目设置里写 `claudeMd` 没有任何作用。
**`.claude/rules/*.md`** —— 模块化、按主题拆分的指令，可以通过 `paths` frontmatter 限定到特定文件路径。没有 `paths` 字段的规则会无条件加载，优先级与 `.claude/CLAUDE.md` 相同；带路径限定的规则会在 Claude 读取、写入或编辑匹配文件时按需加载——包括用单文件 Bash 命令查看它，比如 `cat`、`head`、`tail`、`sed -n` 或 `grep`（Write/Edit 自 v2.1.288 起，Bash 读取自 v2.1.293 起）。用户级规则（`~/.claude/rules/`）会在项目规则之前加载。每个 `paths` 模式相对于规则所在的基础目录：对项目规则来说是包含该规则的 `.claude` 文件夹的目录；对用户级规则来说是会话的主工作目录。想让路径限定规则对同级 git worktree 里的文件生效，请直接在那个 worktree 里启动 Claude Code，或用 `/cd` 把会话切过去。
**自动记忆**（`~/.claude/projects/<project>/memory/`）是另一套独立系统：它是 Claude 自己的笔记，不是 CLAUDE.md 的内容，也不参与上面说的拼接顺序。详见下文[自动记忆](#自动记忆)。
> **注意**：`CLAUDE.local.md` 是官方文档完整支持的功能，用于保存不进版本控制的项目内个人偏好。记得把 `CLAUDE.local.md` 加进 `.gitignore`。

**记忆的发现过程：**
```mermaid
graph TD
    A["托管策略<br/>/Library/.../ClaudeCode/CLAUDE.md"] -->|最先加载| B["用户指令<br/>~/.claude/CLAUDE.md"]
    B --> C["项目指令<br/>./CLAUDE.md 或 ./.claude/CLAUDE.md"]
    C --> D["本地指令<br/>./CLAUDE.local.md"]
    C -->|导入| H["@docs/architecture.md"]
    H -->|导入| I["@docs/api-standards.md"]
    style A fill:#fce4ec,stroke:#333,color:#333
    style B fill:#f3e5f5,stroke:#333,color:#333
    style C fill:#e1f5fe,stroke:#333,color:#333
    style D fill:#e8f5e9,stroke:#333,color:#333
    style H fill:#e1f5fe,stroke:#333,color:#333
    style I fill:#e1f5fe,stroke:#333,color:#333
```
注意：上面所有文件是**拼接进同一个上下文**的，不是“后来者替换前者”——后面的文件只是在上下文里出现得更晚，而不是“取代”前面的。
## AGENTS.md
`AGENTS.md` 是一个跨工具的项目上下文文件：它和 CLAUDE.md 属于同一类文档，但写法上让多个编码智能体可以共享同一套项目规范。从 **v2.1.277** 起，Claude Code 可以直接把它当作项目指令读取，不再需要你在 CLAUDE.md 里导入。

**默认行为**（`claude-md-or-agents-md`）：
| 项目里有什么 | Claude Code 读什么 |
|---------------------------|------------------------|
| 只有 `AGENTS.md`，没有 `CLAUDE.md` | `AGENTS.md` |
| 两者都有 | 只读 `CLAUDE.md` |
| `CLAUDE.md` 里用 `@AGENTS.md` 导入它 | 读 `CLAUDE.md`，并展开导入内容 |
**哪些文件会屏蔽 AGENTS.md。** Claude Code 会检查工作目录及所有上级目录里有没有 `CLAUDE.md`、`.claude/CLAUDE.md` 或 `CLAUDE.local.md`。只要找到任何一个，`AGENTS.md` 就不会被读取。`~/.claude/CLAUDE.md`、托管 CLAUDE.md 和 `.claude/rules/` **不**参与这个检查，会和胜出的项目文件一起加载。
> **警告**：加一个 `CLAUDE.local.md` 会让 `AGENTS.md` 静默失效。如果你的项目指令在创建本地覆盖文件后突然“消失”了，多半就是这个原因。

**哪些文件会被读取。** 工作目录及其上级的所有 `AGENTS.md` 和 `.claude/AGENTS.md` 会在会话开始时加载；子目录里的文件则在 Claude 读取那里的文件时按需加载。`@path` 导入的展开方式和 CLAUDE.md 一样，`claudeMdExcludes` 也同样适用。

**永远不会被读取的**：`AGENTS.local.md`、`AGENTS.override.md`，以及 `.agents/` 目录下的任何东西。

**选择行为方式。** “项目指令”设置有四个取值：
| 取值 | 效果 |
|-------|--------|
| `claude-md-or-agents-md` | 默认——只有找不到 CLAUDE.md 文件时才读 `AGENTS.md` |
| `claude-md-and-agents-md` | 两者都存在时两个都读 |
| `claude-md` | 只读 CLAUDE.md 文件；忽略 `AGENTS.md` |
| `managed-only` | 只读托管策略指令 |
通过 `/config` 设置，或写在设置文件里：
```jsonc
{
  "pluginConfigs": {
    "agents-md@builtin": {
      "options": {
        "instructionFiles": "claude-md-and-agents-md"
      }
    }
  }
}
```
这个键只在用户和托管设置里生效——写在项目或本地设置里没有作用。

**直接读取不可用的场景。** 在 v2.1.277 之前的版本（Bedrock/Vertex/Foundry 上是 v2.1.281 之前）、走 LLM 网关、或关闭遥测的情况下；升级后第一次会话；或者内置的 `agents-md` 插件被禁用时，Claude Code 不会自动识别 `AGENTS.md`。这些情况下，请在 CLAUDE.md 里导入它：
```markdown
@AGENTS.md
```
## 用 `claudeMdExcludes` 排除 CLAUDE.md 文件
在大型 monorepo 里，有些 CLAUDE.md 可能和你当前的工作毫无关系。`claudeMdExcludes` 设置可以让你跳过特定的 CLAUDE.md，不把它们加载进上下文：
```jsonc
// 写在 ~/.claude/settings.json 或 .claude/settings.json 里
{
  "claudeMdExcludes": [
    "**/packages/legacy-app/CLAUDE.md",
    "**/vendors/**/CLAUDE.md"
  ]
}
```
模式使用 glob 语法，按绝对文件路径匹配，所以仓库相对路径的写法要以 `**/` 开头。这在以下场景特别有用：
- 子项目众多的 monorepo，只有部分与你相关
- 仓库里包含第三方或 vendored 的 CLAUDE.md
- 通过排除过时或无关的指令，减少上下文窗口里的噪音
## 设置文件层级
Claude Code 的设置（包括 `autoMemoryDirectory`、`claudeMdExcludes` 等配置）按优先级解析——和上面拼接式的 CLAUDE.md 不同，设置是**真正会互相覆盖**的。同一个设置出现在多个层级时，高层级胜出：
| 层级 | 位置 | 范围 |
|-------|----------|---------|
| 1（最高） | 托管——`managed-settings.json`、plist/注册表、或服务端管理 | 全组织强制；不可覆盖 |
| 2 | 命令行参数 | 临时会话覆盖 |
| 3 | `.claude/settings.local.json` | 本地覆盖（不进 git） |
| 4 | `.claude/settings.json` | 项目级（提交进 git） |
| 5（最低） | `~/.claude/settings.json` | 用户偏好 |
托管设置还支持一个随附目录 `managed-settings.d/`：基础文件先合并，然后该目录里的 `*.json` 文件按文件名 alphabetical 顺序依次叠加（标量覆盖、数组拼接去重、对象深度合并）。这让不同的团队可以各自部署独立的策略片段，而不用去改共享文件。注意这是 **settings.json** 的机制，不是 CLAUDE.md 的——它不适用于上面说的 CLAUDE.md 文件位置。
权限规则（`allow`/`ask`/`deny`）和其他设置不一样：它们跨层级**合并**，而不是高层级直接替换低层级。

**平台专属配置（v2.1.51+）：** 设置还可以通过以下方式配置：
- **macOS**：属性列表文件
- **Windows**：注册表
这些平台原生机制与 JSON 设置文件一起读取，遵循相同的优先级规则。
> **注意（v2.1.119）**：`/config` 的修改现在会持久化到 `~/.claude/settings.json`。通过 `/config` 写入的值参与正常的策略/本地/项目优先级链——不再是仅限本次会话。交互式修改用 `/config`，脚本化或托管配置直接编辑 `settings.json`。

### 保留与清理设置
| 设置 | 类型 | 默认值 | 说明 |
|---------|------|---------|-------------|
| `cleanupPeriodDays` | 整数（天） | 30 | `~/.claude/` 下会话记录及其他应用数据的保留窗口，包括 `file-history/`（检查点快照）、`plans/`、`debug/`、`tasks/`、`shell-snapshots/` 和 `backups/`。没有 `~/.claude/checkpoints/` 这个目录。超过窗口的文件在启动时清理。 |
```jsonc
// ~/.claude/settings.json
{
  "cleanupPeriodDays": 14
}
```
### 署名、语音与 PR 链接设置
| 设置 | 类型 | 说明 |
|---------|------|-------------|
| `attribution.commit` | 字符串 | 追加在 Claude 创建的提交后面的文本（默认是 `Co-Authored-By: Claude` 尾注）；`""` 表示隐藏。取代已弃用的 `includeCoAuthoredBy`。 |
| `attribution.pr` | 字符串 | 追加在 Claude 创建的 PR 描述后面的文本；`""` 表示隐藏。取代已弃用的 `includeCoAuthoredBy`。 |
| `attribution.sessionUrl` | 布尔 | 在网页和远程控制会话创建的提交和 PR 中省略 claude.ai 会话链接（v2.1.183+）。 |
| `voice.enabled` | 布尔 | 启用按住说话的语音输入（`/voice`）。取代已弃用的 `voiceEnabled`。 |
| `prUrlTemplate` | 字符串 | **v2.1.119 新增。** 页脚 PR 徽章的自定义链接模板；适用于 GitLab、Bitbucket 或内部代码评审平台。支持 `{host}`、`{owner}`、`{repo}`、`{number}`、`{url}` 占位符；GitLab 合并请求链接保持不变。 |
```jsonc
// ~/.claude/settings.json
{
  "attribution": {
    "commit": "",
    "pr": ""
  },
  "voice": {
    "enabled": true
  },
  "prUrlTemplate": "https://reviews.example.com/{owner}/{repo}/pull/{number}"
}
```
空字符串（`""`）隐藏对应署名；`"attribution": false` 隐藏全部署名（v2.1.281+）。
#### 已弃用的设置名
以下旧设置键仍然有效但已弃用，请改用上面的替代方案。
| 旧键 | 替代 | 说明 |
|----------------|-------|-------|
| `includeCoAuthoredBy` | `attribution.commit` / `attribution.pr` | 原来的单一开关拆成了提交和 PR 两个开关。老版本安装的用户可以继续用旧键；新项目请用嵌套形式。 |
| `voiceEnabled` | `voice.enabled` | 归入 `voice` 命名空间，方便未来的语音相关选项。 |
## 模块化规则系统
用 `.claude/rules/` 目录结构来组织有序的、按路径限定的规则。规则可以定义在项目级和用户级：
```
your-project/
├── .claude/
│   ├── CLAUDE.md
│   └── rules/
│       ├── code-style.md
│       ├── testing.md
│       ├── security.md
│       └── api/          # 支持子目录
│           ├── conventions.md
│           └── validation.md
~/.claude/
├── CLAUDE.md
└── rules/                # 用户级规则（作用于所有项目）
    ├── personal-style.md
    └── preferred-patterns.md
```
规则会在 `rules/` 目录内递归发现，包括所有子目录。用户级规则（`~/.claude/rules/`）先于项目级规则加载，相当于“个人默认值”，项目可以覆盖。
### 用 YAML frontmatter 定义路径限定规则
定义只对特定文件路径生效的规则：
```markdown
---
paths: src/api/**/*.ts
---
# API 开发规则
- 所有 API 端点必须做输入校验
- 用 Zod 做模式校验
- 记录所有参数和响应类型
- 所有操作都要有错误处理
```
**Glob 模式示例：**
- `**/*.ts` —— 所有 TypeScript 文件
- `src/**/*` —— src 下的所有文件
- `src/**/*.{ts,tsx}` —— 多种扩展名
- `{src,lib}/**/*.ts, tests/**/*.test.ts` —— 多种模式
### 子目录与符号链接
`.claude/rules/` 里的规则支持两种组织方式：
- **子目录**：规则会递归发现，你可以按主题建文件夹（比如 `rules/api/`、`rules/testing/`、`rules/security/`）
- **符号链接**：支持用符号链接在多个项目之间共享规则。比如把一份共享规则从中心位置符号链接进每个项目的 `.claude/rules/` 目录。自 v2.1.284 起，从项目外部符号链接进来的规则——或从外部链接进来的 `.claude` 目录——会像 `@path` 导入一样触发外部导入确认提示
## 记忆位置一览表
CLAUDE.md 文件和规则是拼接进上下文的，不存在严格的覆盖关系——下表的“加载顺序”指的是**在上下文中出现的位置**，而不是“谁说了算”。自动记忆则是另一套独立机制，有自己的存储位置。
| 位置 | 类型 | 加载顺序 | 共享范围 | 访问方式 | 适用场景 |
|----------|------|-------------|--------|--------|----------|
| `/Library/Application Support/ClaudeCode/CLAUDE.md`（macOS） | 托管策略 | 第 1（最先加载） | 组织 | 系统 | 公司级政策 |
| `/etc/claude-code/CLAUDE.md`（Linux/WSL） | 托管策略 | 第 1（最先加载） | 组织 | 系统 | 组织标准 |
| `C:\Program Files\ClaudeCode\CLAUDE.md`（Windows） | 托管策略 | 第 1（最先加载） | 组织 | 系统 | 公司指南 |
| `~/.claude/rules/*.md` | 用户规则 | 第 2 | 个人 | 文件系统 | 个人规则（所有项目） |
| `~/.claude/CLAUDE.md` | 用户记忆 | 第 3 | 个人 | 文件系统 | 个人偏好（所有项目） |
| `./.claude/rules/*.md` | 项目规则 | 第 4 | 团队 | Git | 按路径限定的模块化规则 |
| `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 项目记忆 | 第 5 | 团队 | Git | 团队标准、共享架构 |
| `./CLAUDE.local.md` | 项目本地 | 第 6（最后加载） | 个人 | Git（忽略） | 项目内个人偏好 |
| `~/.claude/projects/<project>/memory/` | 自动记忆 | 不适用——独立机制 | 个人 | 文件系统 | Claude 的自动笔记和学习记录 |
## 记忆更新流程
来看看记忆更新在 Claude Code 会话里是怎么流转的：
```mermaid
sequenceDiagram
    participant 用户
    participant Claude as Claude Code
    participant Editor as 文件系统
    participant Memory as CLAUDE.md
    用户->>Claude: "把 async/await 规则加到 CLAUDE.md"
    Claude->>用户: "加到哪个记忆文件？"
    用户->>Claude: "项目记忆"
    Claude->>Editor: 打开 ./CLAUDE.md
    Claude->>Memory: 写入 ./CLAUDE.md
    Memory-->>Claude: 文件已保存
    Claude->>Claude: 加载更新后的记忆
    Claude-->>用户: "记忆已保存！"
```
## 自动记忆
自动记忆是一个持久化目录，Claude 在协助你工作的过程中会自动往里保存分类的笔记（`user` 用户、`feedback` 反馈、`project` 项目、`reference` 参考）。它能从代码库推导出来的东西（架构、文件路径、调试修法之类）是不会存的。和需要你手动维护的 CLAUDE.md 不同，自动记忆是 Claude 在会话中**自己写**的。
### 自动记忆是怎么工作的
- **位置**：`~/.claude/projects/<project>/memory/`
- **入口文件**：`MEMORY.md` 是自动记忆目录里的主文件
- **主题文件**：可选的其他文件，一条记忆一个文件（比如 `prefers-pnpm.md`、`release-checklist.md`）
- **加载行为**：`MEMORY.md` 的前 200 行（或前 25KB，先到为准）会在会话开始时加载进上下文。主题文件按需加载，不在启动时加载。
- **读写**：Claude 在会话中了解你的偏好、反馈和项目背景时，会读写这些记忆文件
- **Frontmatter**：以 YAML frontmatter 开头的文件会带一个 `modified` 字段——Claude Code 每次写入时记录的 ISO 8601 时间戳（v2.1.214）
### 自动记忆架构
```mermaid
graph TD
    A["Claude 会话开始"] --> B["加载 MEMORY.md<br/>(前 200 行 / 25KB)"]
    B --> C["会话进行中"]
    C --> D["Claude 学习<br/>偏好与反馈"]
    D --> E{"写入<br/>自动记忆"}
    E -->|一般笔记| F["MEMORY.md"]
    E -->|特定主题| G["prefers-pnpm.md"]
    E -->|特定主题| H["release-checklist.md"]
    C --> I["按需加载<br/>主题文件"]
    I --> C
    style A fill:#e1f5fe,stroke:#333,color:#333
    style B fill:#e1f5fe,stroke:#333,color:#333
    style C fill:#e8f5e9,stroke:#333,color:#333
    style D fill:#f3e5f5,stroke:#333,color:#333
    style E fill:#fff3e0,stroke:#333,color:#333
    style F fill:#fce4ec,stroke:#333,color:#333
    style G fill:#fce4ec,stroke:#333,color:#333
    style H fill:#fce4ec,stroke:#333,color:#333
    style I fill:#f3e5f5,stroke:#333,color:#333
```
### 自动记忆目录结构
```
~/.claude/projects/<project>/memory/
├── MEMORY.md            # 入口文件（启动时加载前 200 行 / 25KB）
├── prefers-pnpm.md      # 主题文件（按需加载）
├── release-checklist.md # 主题文件（按需加载）
└── team-contacts.md     # 主题文件（按需加载）
```
### 版本要求
自动记忆需要 **Claude Code v2.1.59 或更高版本**。版本太旧请先升级：
```bash
npm install -g @anthropic-ai/claude-code@latest
```
> **注意**：在 npm 12 上（默认跳过 Claude Code 的 postinstall 步骤），这条命令会以 `Error: claude native binary not installed.` 结尾。请改用原生安装器，或参考“修复 npm 12 安装”的官方文档。

### 开启或关闭自动记忆
自动记忆**默认开启**。`autoMemoryEnabled` 设置（默认 `true`）控制它；设为 `false` 时，Claude 既不读也不写自动记忆目录。也可以在会话里用 `/memory` 切换。
```json
{
  "autoMemoryEnabled": false
}
```
也可以用环境变量关闭：设 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`。设为 `0` 则强制**开启**自动记忆，即使 `--bare` 模式或 `autoMemoryEnabled: false` 本来会禁用它。
### 自定义自动记忆目录
自动记忆默认存在 `~/.claude/projects/<project>/memory/`。可以用 `autoMemoryDirectory` 设置（**v2.1.74** 起可用）改变位置：
```jsonc
// 写在任意设置文件：用户、项目、本地或托管策略
{
  "autoMemoryDirectory": "/path/to/custom/memory/directory"
}
```
> **注意**：`autoMemoryDirectory` 可以从任意设置层级读取：用户、项目、本地、托管策略或 `--settings`。值必须是绝对路径或以 `~/` 开头。适用于这些场景：
>
> - 把自动记忆存在共享或同步的位置
> - 把自动记忆和默认的 Claude 配置目录分开
> - 使用默认层级之外的项目专属路径
### Worktree 与仓库共享
同一个 git 仓库内的所有 worktree 和子目录共享同一个自动记忆目录。也就是说在同一个仓库里切换 worktree 或在不同子目录下工作，读写的是同一批记忆文件。
### 子智能体记忆
子智能体（通过 Agent 工具生成的）可以维护自己的持久记忆。子智能体定义里的 `memory` frontmatter 字段决定记忆目录的位置：
```yaml
memory: user    # ~/.claude/agent-memory/<agent-name>/
memory: project # .claude/agent-memory/<agent-name>/（可随 git 共享）
memory: local   # .claude/agent-memory-local/<agent-name>/（不提交）
```
子智能体启动时会读取该目录下 `MEMORY.md` 的前 200 行 / 25KB，并获得 Read/Write/Edit 权限来维护它。自动记忆被禁用时该设置无效。
> **注意**：子智能体也可以维护自己的自动记忆。详见官方子智能体记忆文档。

### 控制自动记忆
自动记忆可以通过 `CLAUDE_CODE_DISABLE_AUTO_MEMORY` 环境变量控制：
| 取值 | 行为 |
|-------|----------|
| `0` | 强制自动记忆**开启** |
| `1` | 强制自动记忆**关闭** |
| *（未设置）* | 默认行为（自动记忆开启） |
```bash
# 本次会话禁用自动记忆
CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 claude
# 显式强制开启自动记忆
CLAUDE_CODE_DISABLE_AUTO_MEMORY=0 claude
```
## 用 `--add-dir` 添加额外目录
`--add-dir` 标志可以让 Claude Code 加载当前工作目录之外其他目录的 CLAUDE.md 文件。这对 monorepo 或多项目环境很有用——其他目录的上下文也可能相关。启用此功能需设置环境变量：
```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1
```
然后带标志启动 Claude Code：
```bash
claude --add-dir /path/to/other/project
```
Claude 会把指定目录的 CLAUDE.md 和当前工作目录的记忆文件一起加载。
## 实战示例
### 示例 1：项目记忆结构
**文件：** `./CLAUDE.md`
```markdown
# 项目配置
## 项目概述
- **名称**：电商平台
- **技术栈**：Node.js、PostgreSQL、React 18、Docker
- **团队规模**：5 名开发者
- **截止时间**：2025 年 Q4
## 架构
@docs/architecture.md
@docs/api-standards.md
@docs/database-schema.md
## 开发规范
### 代码风格
- 用 Prettier 格式化
- ESLint 使用 airbnb 配置
- 每行最长 100 字符
- 2 空格缩进
### 命名约定
- **文件**：kebab-case（user-controller.js）
- **类**：PascalCase（UserService）
- **函数/变量**：camelCase（getUserById）
- **常量**：UPPER_SNAKE_CASE（API_BASE_URL）
- **数据库表**：snake_case（user_accounts）
### Git 工作流
- 分支名：`feature/描述` 或 `fix/描述`
- 提交信息：遵循 conventional commits
- 合并前必须有 PR
- 所有 CI/CD 检查必须通过
- 至少 1 个批准
### 测试要求
- 代码覆盖率至少 80%
- 所有关键路径必须有测试
- 单元测试用 Jest
- 端到端测试用 Cypress
- 测试文件名：`*.test.ts` 或 `*.spec.ts`
### API 标准
- 只用 RESTful 端点
- JSON 请求/响应
- 正确使用 HTTP 状态码
- API 加版本号：`/api/v1/`
- 所有端点都要文档化并附示例
### 数据库
- 模式变更用迁移
- 永远不要硬编码凭据
- 使用连接池
- 开发环境开启查询日志
- 定期备份
### 部署
- 基于 Docker 的部署
- Kubernetes 编排
- 蓝绿部署策略
- 失败自动回滚
- 部署前先跑数据库迁移
## 常用命令
| 命令 | 用途 |
|---------|---------|
| `npm run dev` | 启动开发服务器 |
| `npm test` | 运行测试套件 |
| `npm run lint` | 检查代码风格 |
| `npm run build` | 生产环境构建 |
| `npm run migrate` | 运行数据库迁移 |
## 团队联系人
- 技术负责人：Sarah Chen（@sarah.chen）
- 产品经理：Mike Johnson（@mike.j）
- DevOps：Alex Kim（@alex.k）
## 已知问题与规避方案
- 高峰时段 PostgreSQL 连接池上限 20
- 规避方案：实现查询排队
- Safari 14 对异步生成器的兼容性问题
- 规避方案：使用 Babel 转译
## 相关项目
- 分析看板：`/projects/analytics`
- 移动应用：`/projects/mobile`
- 管理后台：`/projects/admin`
```
### 示例 2：目录专属记忆
**文件：** `./src/api/CLAUDE.md`
````markdown
# API 模块规范
本文件是对根目录 CLAUDE.md 在 /src/api/ 范围内的补充。
记忆文件是拼接而不是覆盖的——根目录 CLAUDE.md 依然有效，
Claude Code 会在读取、写入或编辑本目录的文件时按需加载本文件。
## API 专属规范
### 请求校验
- 用 Zod 做模式校验
- 必须校验输入
- 返回 400 及校验错误
- 包含字段级错误详情
### 身份认证
- 所有端点需要 JWT token
- token 放在 Authorization 头
- token 24 小时后过期
- 实现 refresh token 机制
### 响应格式
所有响应必须遵循这个结构：
```json
{
  "success": true,
  "data": { /* 实际数据 */ },
  "timestamp": "2025-11-06T10:30:00Z",
  "version": "1.0"
}
```
错误响应：
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "用户可见信息",
    "details": { /* 字段错误 */ }
  },
  "timestamp": "2025-11-06T10:30:00Z"
}
```
### 分页
- 使用游标分页（不要用 offset）
- 包含 `hasMore` 布尔值
- 每页最大 100 条
- 默认每页 20 条
### 限流
- 已登录用户每小时 1000 次请求
- 公开端点每小时 100 次请求
- 超限返回 429
- 包含 retry-after 头
### 缓存
- 会话缓存用 Redis
- 默认缓存 5 分钟
- 写操作时使缓存失效
- 缓存键按资源类型打标签
````
### 示例 3：个人记忆
**文件：** `~/.claude/CLAUDE.md`
```markdown
# 我的开发偏好
## 关于我
- **经验水平**：8 年全栈开发
- **偏好语言**：TypeScript、Python
- **沟通风格**：直接，多给例子
- **学习方式**：带代码的图表
## 代码偏好
### 错误处理
我偏好用 try-catch 块做显式错误处理，错误信息要有意义。
避免笼统的错误。错误都要记录日志方便调试。
### 注释
注释写“为什么”，不写“是什么”。代码应该自解释。
注释用来解释业务逻辑或非显而易见的决策。
### 测试
我偏好 TDD（测试驱动开发）。先写测试，再写实现。
关注行为，而不是实现细节。
### 架构
我偏好模块化、松耦合的设计。用依赖注入提升可测试性。
关注点分离（Controller、Service、Repository）。
## 调试偏好
- console.log 加前缀：`[DEBUG]`
- 带上下文：函数名、相关变量
- 有堆栈就用堆栈
- 日志一律带时间戳
## 沟通
- 用图解释复杂概念
- 先给具体例子再讲理论
- 给出修改前/后的代码片段
- 结尾总结要点
## 项目组织
我的项目这样组织：
project/
├── src/
│   ├── api/
│   ├── services/
│   ├── models/
│   └── utils/
├── tests/
├── docs/
└── docker/
## 工具链
- **IDE**：VS Code + vim 键位
- **终端**：Zsh + Oh-My-Zsh
- **格式化**：Prettier（100 字符行宽）
- **Lint**：ESLint + airbnb 配置
- **测试框架**：Jest + React Testing Library
```
_我的测试_
让 Claude 保存一条新规则
![让 Claude 保存一条新规则](memory-ask-claude.png)
因为我没有在任何地方创建 `Claude.md` 文件，Claude 没有保存这条规则。然后我让它确认位置。
![询问保存位置](memory-saved.png)
### 示例 4：会话中更新记忆
你可以在 Claude Code 会话进行中直接让 Claude 往 CLAUDE.md 加新规则（注意：让 Claude“记住”某件事存的是自动记忆，不是 CLAUDE.md）：
```markdown
用户：加到 CLAUDE.md：所有新组件我都偏好用 React hooks 而不是 class 组件。
Claude：好的，我来加到记忆里。加到哪个记忆文件？
1. 项目记忆（./CLAUDE.md）
2. 个人记忆（~/.claude/CLAUDE.md）
用户：项目记忆
Claude：✅ 记忆已保存！已加到 ./CLAUDE.md：
---
### 组件开发
- 用带 hooks 的函数组件
- hooks 优先于 class 组件
- 可复用逻辑封装成自定义 hooks
- 事件处理器用 useCallback
- 昂贵计算用 useMemo
```
或者用 `/memory` 直接编辑记忆文件，适合大量更新或重组。
#### 添加记忆的小技巧
- 规则要具体、可执行
- 相关规则用小节标题归类放一起
- 更新已有内容，别重复添加
- 选对记忆层级（项目 vs 个人）
## 记忆功能对比
| 功能 | Claude 网页版/桌面端 | Claude Code（CLAUDE.md） |
|---------|-------------------|------------------------|
| 自动归纳 | ✅ 每 24 小时 | ✅ 自动记忆 |
| 跨项目 | ✅ 共享 | ❌ 项目专属 |
| 团队访问 | ✅ 共享项目 | ✅ Git 管理 |
| 可搜索 | ✅ 内置 | ✅ 通过 `/memory` |
| 可编辑 | ✅ 聊天中编辑 | ✅ 直接改文件 |
| 导入/导出 | ✅ 支持 | ✅ 复制粘贴 |
| 持久化 | ✅ 24 小时+ | ✅ 无限期 |
### Claude 网页版/桌面端中的记忆
#### 记忆归纳时间线
```mermaid
graph LR
    A["第 1 天：用户<br/>对话"] -->|24 小时| B["第 2 天：记忆<br/>归纳"]
    B -->|自动| C["记忆更新<br/>摘要化"]
    C -->|加载进| D["第 2-N 天：<br/>新对话"]
    D -->|添加到| E["记忆"]
    E -->|24 小时后| F["记忆刷新"]
```
**记忆摘要示例：**
```markdown
## Claude 对用户的记忆
### 职业背景
- 资深全栈开发者，8 年经验
- 专注 TypeScript/Node.js 后端和 React 前端
- 活跃的开源贡献者
- 对 AI 和机器学习感兴趣
### 项目背景
- 目前在开发电商平台
- 技术栈：Node.js、PostgreSQL、React 18、Docker
- 5 人团队协作
- 使用 CI/CD 和蓝绿部署
### 沟通偏好
- 偏好直接、简洁的解释
- 喜欢图表和例子
- 喜欢代码片段
- 注释中解释业务逻辑
### 当前目标
- 提升 API 性能
- 测试覆盖率提到 90%
- 实现缓存策略
- 编写架构文档
```
## 最佳实践
### 该做的
**写什么进去：**
- **要具体、详细**：用清晰详细的指令，而不是模糊的建议
  - ✅ 好：“所有 JavaScript 文件用 2 空格缩进”
  - ❌ 差：“遵循最佳实践”
- **保持条理**：用清晰的 markdown 小节和标题组织记忆文件
- **用对层级**：
  - **托管策略**：公司级政策、安全标准、合规要求
  - **项目记忆**：团队规范、编码约定、以及 Claude 从代码里读不出来的决策（提交进 git）
  - **用户记忆**：个人偏好、沟通风格、工具选择
  - **目录记忆**：模块专属的规则和覆盖
- **善用导入**：用 `@路径/文件` 语法引用已有文档
  - 递归导入最多 4 层
  - 避免记忆文件之间重复
  - 例如：`项目概述见 @README.md`
- **记录常用命令**：把你反复用的命令写进去，省时间
- **项目记忆纳入版本控制**：项目级 CLAUDE.md 提交进 git，团队受益
- **定期回顾**：项目演进、需求变化时及时更新记忆
- **给具体例子**：放代码片段和具体场景
### 不该做的
**要避免什么：**
- **不要存密钥**：API key、密码、token、凭据统统不要放
- **不要放敏感数据**：不要 PII、隐私信息、专有机密
- **不要重复内容**：用 `@path` 导入引用已有文档，别复制
- **不要写 Claude 自己能读到的东西**：架构概览、文件清单都可以省，Claude 会自己读仓库。也别在 Claude 总是忽略的那行上加 IMPORTANT 或全大写——正确做法是缩短文件，或者把“不能让步的规则”改成 hook 或 deny 规则
- **不要含糊**：避免“遵循最佳实践”“写好代码”这类空话
- **不要太长**：每个 CLAUDE.md 控制在 **200 行以内**。超过限制的启动文件仍会完整加载，但指令遵循度会下降——见下文“让 CLAUDE.md 保持精简”
- **不要过度组织**：层级要克制，别搞太多子目录覆盖
- **别忘了更新**：过时的记忆会造成混乱和过时做法
- **别超出嵌套限制**：记忆导入最多 4 层
### 让 CLAUDE.md 保持精简
Anthropic 现在的建议和“把所有东西都塞进 CLAUDE.md”正好相反。这个文件会加载进**每一个**会话，你多写一行，就多一行在无关任务上分散注意力的内容。

**经验法则：CLAUDE.md 控制在 200 行以内。** 启动时加载的 CLAUDE.md 仍会完整加载（上限 4 MiB，超过则 Claude Code 跳过该文件），但文件越长，指令遵循度越差。按需加载的子目录 CLAUDE.md 和路径限定规则则受单文件限制约束（v2.1.309）：见上文“Claude Code 中的记忆层级”。

文件开始膨胀时，做法是**把内容挪出去**，而不是精简措辞：
| 内容 | 该放哪 | 为什么 |
|---------|------------------|-----|
| 多步骤流程 | [技能（skill）](../03-skills/) | 按需加载，只在相关时出现 |
| 目录或文件类型专属的规则 | 带有 `paths:` frontmatter 的 `.claude/rules/*.md` | 按 glob 限定；只有碰到匹配文件才加载 |
| 参考资料和长示例 | 技能的 `references/` 目录 | 只在技能需要时读取 |
| 关于“你”的记忆 | 自动记忆（默认开启） | 自动写入、自动加载 |
> **注意**：`@path` 导入能帮你有条理地组织一个大 CLAUDE.md，但**并不省上下文**——被导入的文件照样在加载时被拉进来。真正减少加载量的办法是拆成路径限定规则。`/doctor`（v2.1.206+）会检查你的配置，当 CLAUDE.md 大到失去作用时会建议精简。

### 不要写“验证提醒”
以前的建议会鼓励写“说完成之前必须先跑测试”“请再检查一遍你的工作”这类句子。在 **Claude Opus 5 和 Fable 5** 上，这会引发**过度验证**——Claude 会反复检查本来就没问题的东西，浪费轮次和 token。Anthropic 在 Claude 5 世代把 Claude Code 自己的系统提示词删了 80% 以上，效果毫无下降。同样的原则适用于你的 CLAUDE.md：说明目标就好，让 Claude 自己判断该做什么检查。面向 Opus 5 或 Fable 5 的 CLAUDE.md 里，请删掉这类验证提醒。真正非显而易见的项目要求可以保留——“跑集成测试需要 Docker 先启动”这是信息，不是提醒。
## 记忆管理技巧
**选对记忆层级：**
| 场景 | 层级 | 理由 |
|----------|-------------|-----------|
| 公司安全政策 | 托管策略 | 作用于全组织所有项目 |
| 团队代码风格指南 | 项目 | 通过 git 与团队共享 |
| 你个人的编辑器快捷键 | 用户 | 个人偏好，不共享 |
| API 模块规范 | 目录 | 只对该模块生效 |

**快速更新流程：**
1. 单条规则：用 `/memory` 打开编辑器，或在对话里直接说
2. 多处修改：用 `/memory` 打开编辑器
3. 初始配置：用 `/init` 生成模板

**导入的最佳实践：**
```markdown
# 好：引用已有文档
@README.md
@docs/architecture.md
@package.json
# 差：复制别处已有的内容
# 与其把 README 复制进 CLAUDE.md，不如直接导入
```
## 安装说明
### 配置项目记忆
#### 方法一：用 `/init` 命令（推荐）
搭建项目记忆最快的方式：
1. **进入项目目录：**
```bash
cd /path/to/your/project
```
2. **在 Claude Code 里运行 init 命令：**
```bash
/init
```
3. **Claude 会创建并填充 CLAUDE.md**，生成模板结构
4. **按需自定义生成的文件**
5. **提交到 git：**
```bash
git add CLAUDE.md
git commit -m "Initialize project memory with /init"
```
#### 方法二：手动创建
如果你喜欢手动来：
1. **在项目根目录创建 CLAUDE.md：**
```bash
cd /path/to/your/project
touch CLAUDE.md
```
2. **写上项目规范：**
```bash
cat > CLAUDE.md << 'EOF'
# 项目配置
## 项目概述
- **名称**：你的项目名
- **技术栈**：列出你的技术
- **团队规模**：开发人数
## 开发规范
- 你的编码规范
- 命名约定
- 测试要求
EOF
```
3. **提交到 git：**
```bash
git add CLAUDE.md
git commit -m "Add project memory configuration"
```
### 配置个人记忆
1. **创建 ~/.claude 目录：**
```bash
mkdir -p ~/.claude
```
2. **创建个人 CLAUDE.md：**
```bash
touch ~/.claude/CLAUDE.md
```
3. **写上你的偏好：**
```bash
cat > ~/.claude/CLAUDE.md << 'EOF'
# 我的开发偏好
## 关于我
- 经验水平：[你的水平]
- 偏好语言：[你的语言]
- 沟通风格：[你的风格]
## 代码偏好
- [你的偏好]
EOF
```
### 配置目录专属记忆
1. **为特定目录创建记忆：**
```bash
mkdir -p /path/to/directory/.claude
touch /path/to/directory/CLAUDE.md
```
2. **写上目录专属规则：**
```bash
cat > /path/to/directory/CLAUDE.md << 'EOF'
# [目录名] 规范
本文件是对根目录 CLAUDE.md 在本目录范围内的补充。
记忆文件是拼接而不是覆盖的——Claude Code 会在读取、写入或编辑本目录的文件时按需加载本文件。
## [具体规范]
EOF
```
3. **提交到版本控制：**
```bash
git add /path/to/directory/CLAUDE.md
git commit -m "Add [directory] memory configuration"
```
### 验证配置
1. **检查记忆位置：**
```bash
# 项目根目录记忆
ls -la ./CLAUDE.md
# 个人记忆
ls -la ~/.claude/CLAUDE.md
```
2. **Claude Code 会在会话启动时自动加载**这些文件
3. **用 Claude Code 测试**：在项目里开一个新会话试试
## 官方文档
最新信息请参考 Claude Code 官方文档：
- **[记忆文档](https://code.claude.com/docs/en/memory)** —— 记忆系统完整参考
- **[斜杠命令参考](https://code.claude.com/docs/en/interactive-mode)** —— 所有内置命令，包括 `/init` 和 `/memory`
- **[CLI 参考](https://code.claude.com/docs/en/cli-reference)** —— 命令行界面文档
### 官方文档中的关键技术细节

**记忆加载：**
- 工作目录及其上级的 CLAUDE.md 文件、不限范围的规则、以及 `MEMORY.md` 的开头部分会在 Claude Code 启动时自动加载
- Claude 会从当前工作目录向上遍历发现 CLAUDE.md 文件
- 子目录里的文件会在访问那些目录时按上下文发现和加载

**导入语法：**
- 用 `@路径/文件` 引入外部内容（比如 `@~/.claude/my-project-instructions.md`）
- 支持相对路径和绝对路径（相对路径是相对**包含该导入的文件**解析的，不是工作目录）
- 支持递归导入，最多 4 层
- 首次外部导入会弹出确认对话框
- 在 markdown 代码片段或代码块内不会被解析
- 被引用内容自动进入 Claude 的上下文
**CLAUDE.md 加载顺序**（拼接进上下文，非严格覆盖——见上文“Claude Code 中的记忆层级”）：
1. 托管策略（最先加载）
2. 用户级规则（`~/.claude/rules/`）
3. 用户记忆
4. 项目规则（`.claude/rules/`）
5. 项目记忆
6. 本地项目记忆（最后加载）
自动记忆是另一套机制（`~/.claude/projects/<project>/memory/`），不在上述拼接顺序之内。
## 相关概念
### 链接
### 集成点
- [MCP 协议](../05-mcp/) —— 在记忆之外获取实时数据
- [斜杠命令](../01-slash-commands/) —— 会话内的快捷方式
- [技能](../03-skills/) —— 带记忆上下文的自动化工作流
### 相关 Claude 功能
- [Claude 网页版记忆](https://claude.ai) —— 自动归纳
- [官方记忆文档](https://code.claude.com/docs/en/memory) —— Anthropic 文档
---
**最后更新**：2026 年 11 月 1 日
**Claude Code 版本**：2.1.316
**来源**：
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/memory#agents-md
- https://code.claude.com/docs/en/memory#when-agents-md-support-is-unavailable
- https://github.com/anthropics/claude-code/releases/tag/v2.1.284
- https://github.com/anthropics/claude-code/releases/tag/v2.1.288
- https://github.com/anthropics/claude-code/releases/tag/v2.1.293
- https://code.claude.com/docs/en/sub-agents#enable-persistent-memory
- https://code.claude.com/docs/en/settings-reference
- https://code.claude.com/docs/en/claude-directory
- https://code.claude.com/docs/en/memory#deploy-organization-wide-claude-md
- https://code.claude.com/docs/en/memory#exclude-specific-claude-md-files
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/memory#claude-ignores-the-end-of-my-subdirectory-claude-md
- https://code.claude.com/docs/en/memory#how-it-works
- https://code.claude.com/docs/en/memory#path-specific-rules
- https://code.claude.com/docs/en/memory#how-claude-md-files-load
- https://code.claude.com/docs/en/troubleshoot-install#fix-an-npm-12-install
- https://code.claude.com/docs/en/best-practices
**兼容模型**：Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Opus 4.8、Claude Haiku 5.5、Claude Haiku 4.5