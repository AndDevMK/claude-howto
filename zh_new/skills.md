# Agent Skills 指南
Agent Skills（代理技能）是一套可复用的、基于文件系统的能力，用来扩展 Claude 的功能。它把某个领域的专业知识、工作流程和最佳实践打包成一个个“技能包”，Claude 会在合适的时机自动调用它们。
## 概述
**Agent Skills** 是模块化的能力包，可以把一个“什么都会但什么都不精”的通用代理，变成某个领域的专家。跟提示词（只是一次性对话里的临时指令）不一样，Skill 是按需加载的——你不用每次对话都把同样的指导重复一遍。
### 主要好处
- **让 Claude 更专业**：针对特定领域的任务，定制专属能力
- **减少重复**：创建一次，之后所有对话里自动使用
- **能力可组合**：把多个 Skill 组合起来，搭建复杂的工作流
- **工作流可扩展**：跨项目、跨团队复用技能
- **保证质量**：把最佳实践直接固化进你的工作流程

Skills 遵循 [Agent Skills](https://agentskills.io) 开放标准，这个标准在多种 AI 工具里都通用。Claude Code 在这个标准上做了扩展，比如调用控制、子代理执行、动态上下文注入等。
> **注意**：自定义斜杠命令已经合并进 Skill 了。`.claude/commands/` 目录下的文件依然有效，也支持同样的 frontmatter 字段。但新项目我们推荐直接用 Skills。如果同一个路径下两者都存在（比如同时有 `.claude/commands/review.md` 和 `.claude/skills/review/SKILL.md`），Skill 的优先级更高。
## Skills 的工作原理：渐进式加载
Skills 采用**渐进式加载**架构——Claude 按需分阶段加载信息，而不是一开始就把所有内容塞进上下文。这样既高效管理上下文，又能无限扩展。
### 三级加载机制
```mermaid
graph TB
    subgraph "第 1 级：元数据（始终加载）"
        A["YAML Frontmatter"]
        A1["每个 Skill 约 100 tokens"]
        A2["name + description"]
    end
    subgraph "第 2 级：指令（触发时加载）"
        B["SKILL.md 正文"]
        B1["5k tokens 以内"]
        B2["工作流程和指导"]
    end
    subgraph "第 3 级：资源（按需加载）"
        C["捆绑文件"]
        C1["几乎无限"]
        C2["脚本、模板、文档"]
    end
    A --> B
    B --> C
```
| 级别 | 何时加载 | Token 开销 | 内容 |
|-------|------------|------------|---------|
| **第 1 级：元数据** | 始终（启动时） | 每个 Skill 约 100 tokens | YAML frontmatter 里的 `name` 和 `description` |
| **第 2 级：指令** | Skill 被触发时 | 5k tokens 以内 | SKILL.md 正文，包含指令和指导 |
| **第 3 级以上：资源** | 按需 | 几乎无限 | 捆绑的文件，通过 bash 执行，内容不用加载进上下文 |

这样 Skills 就非常轻量——在被真正触发之前，Claude 只知道这个 Skill 存在、什么时候该用。但这也不是完全免费的：每个已安装的 Skill 的描述，每一轮对话都会占用上下文。
## Skill 的加载流程
```mermaid
sequenceDiagram
    participant User
    participant Claude
    participant System
    participant SkillInst as Skill 指令
    participant SkillRes as Skill 资源
    User->>Claude: "帮我审查这段代码的安全问题"
    Claude->>System: 检查可用技能（元数据）
    System-->>Claude: 启动时已加载技能描述
    Claude->>Claude: 把请求和技能描述匹配
    Claude->>SkillInst: 读取 code-review-specialist/SKILL.md
    SkillInst-->>Claude: 第 2 级：指令加载完成
    Claude->>Claude: 判断：需要模板吗？
    Claude->>SkillRes: 读取 templates/checklist.md
    SkillRes-->>Claude: 第 3 级：模板加载完成
    Claude->>Claude: 执行技能指令
    Claude->>User: 给出完整的代码审查报告
```
## Skill 的类型和存放位置
| 类型 | 位置 | 作用范围 | 可共享 | 适用场景 |
|------|----------|-------|--------|----------|
| **企业级** | 托管设置 | 组织内所有用户 | 是 | 全公司统一标准 |
| **个人级** | `~/.claude/skills/<技能名>/SKILL.md` | 个人 | 否 | 个人工作流 |
| **项目级** | `.claude/skills/<技能名>/SKILL.md` | 团队 | 是（通过 git） | 团队统一标准 |
| **插件级** | `<插件>/skills/<技能名>/SKILL.md` | 启用插件的地方 | 视情况 | 随插件分发 |

如果不同层级出现了同名的 Skill，优先级高的会生效：**企业级 > 个人级 > 项目级**。如果 `~/.claude/skills/` 和 `.claude/skills/` 里各有一个同名 Skill，跑的是个人级的那个。想调整某个 Skill 的可见性（不是优先级），可以用 `skillOverrides` 设置（v2.1.129+）——参见 [控制 Skill 可见性（skillOverrides）](#控制-skill-可见性skilloverrides)。

插件 Skill 使用 `插件名:技能名` 这样的命名空间，所以不会和其他 Skill 冲突。
> **子代理技能发现（v2.1.133+）**：子代理现在也和主会话一样，能通过 Skill 工具发现项目级、个人级和插件级的技能。早期版本里子代理只能用自己内置的那一套，导致“技能+子代理”的组合悄悄失效；从 v2.1.133 起，主会话和子代理看到的是同一份技能目录。
### 自动发现
**嵌套目录**：当你在子目录里操作文件时，Claude Code 会自动发现嵌套的 `.claude/skills/` 目录里的技能。比如你在编辑 `packages/frontend/` 里的文件，Claude Code 也会去找 `packages/frontend/.claude/skills/` 里的技能。这支持 monorepo 场景——每个包可以有自己专属的技能。

如果嵌套技能和仓库根目录的技能重名，**两个都会加载**：比如根目录和 `apps/web/.claude/skills/` 都有个 `deploy` 技能，那么 `/deploy` 跑的是根目录那个，`/apps/web:deploy` 跑的是嵌套那个。更新日志里还提了两个例外（技能文档暂时没写）：开启 Bash 沙箱时（v2.1.319+），启动目录以下的嵌套 `.claude/skills` 只有在你在那个目录启动 Claude Code、或用 `/cd` 切换过去之后才会加载；`~/.claude/plugins` 里的 `.claude/skills` 目录不再会在 Claude 于那里操作文件时被加载（v2.1.321+）。

**`--add-dir` 目录**：通过 `--add-dir` 添加的目录里的技能会自动加载，并且支持实时变更检测——改动技能文件后立即生效，不用重启 Claude Code。如果添加目录里的技能和企业级、个人级、项目级技能（或之前添加目录里的技能）重名，它会以带前缀的名称运行。比如用 `--add-dir ../cli`，两边都有个 `verify` 技能，那 `/verify` 跑的是你项目的技能，`/cli:verify` 跑的是 `../cli` 里的那个（v2.1.309+）。

**重新加载技能**：`/reload-skills` 命令（v2.1.152 新增）可以不重启会话就重新扫描所有技能目录——适合你新增或编辑了技能但没被实时检测到的情况。一个 `SessionStart` 钩子如果返回 `reloadSkills: true`，也能触发同样的重扫（见 [Hooks](../06-hooks/README.md)）。

**描述预算**：技能描述（第 1 级元数据）的上限是**上下文窗口的 1%**（兜底值：**8,000 字符**）。如果你装了太多技能，描述可能会被截短。所有技能名始终保留，但描述会按预算裁剪。写描述时，把最核心的用途放在最前面。可以用 `SLASH_COMMAND_TOOL_CHAR_BUDGET` 环境变量覆盖这个预算。
## 创建自定义 Skill
### 基本目录结构
```
my-skill/
├── SKILL.md          # 主指令文件（必需）
├── template.md       # 给 Claude 填写的模板
├── examples/
│   └── sample.md     # 示例输出，展示预期格式
└── scripts/
    └── validate.sh   # Claude 可以执行的脚本
```
### SKILL.md 格式
```yaml
---
name: your-skill-name
description: 简要说明这个 Skill 干什么、什么时候用
---
# 你的技能名
## 指令
给 Claude 提供清晰、分步骤的指导。
## 示例
展示使用这个 Skill 的具体例子。
```
### 推荐字段
- **description**（推荐）：这个 Skill 干什么、什么时候用。如果不写，Claude Code 会用 markdown 内容的第一个非空行。`description` + `when_to_use` 加起来在技能列表里会被截断到 **1,536 字符**（可通过 `skillListingMaxDescChars` 配置）。这是 Claude 判断“什么时候激活这个技能”的依据。
- **name**（可选）：默认取技能的**目录名**。如果手动填写，推荐用小写字母、数字、连字符（最多 64 字符）——这是可移植的写法（在 claude.ai 和 Skills API 上是必需的）。Claude Code 本身（v2.1.299+）会跳过名称里包含隐藏字符、方向变换字符、类空格字符、`<` 或 `>`，或者超过 256 字符的技能，直到你改名。在 Claude Code 里，`anthropic-skills` 和 `synced` 是保留名，插件之外不生效；名称里禁止用 "anthropic" 或 "claude" 这条更严格的规则，只适用于上传到 claude.ai 或 Skills API 的技能。对于插件技能，`name` 还决定命令名的最后一段。

所有 SKILL.md frontmatter 字段都是可选的；只有 `description` 是强烈推荐写的。
### 可选的 frontmatter 字段
```yaml
---
name: my-skill
description: 这个技能做什么、什么时候用
argument-hint: "[filename] [format]"     # 自动补全时的参数提示
disable-model-invocation: true           # 只有用户能调用
user-invocable: false                    # 在斜杠菜单中隐藏
allowed-tools: Read, Grep, Glob          # 预批准这些工具（技能运行期间不弹权限确认）
disallowed-tools: Write, Edit            # 技能激活期间移除特定工具（v2.1.152）
model: opus                              # 指定使用的模型
effort: high                             # 当前回合剩余部分的思考强度（low/medium/high/xhigh/max）
context: fork                            # 在隔离子代理中运行
agent: Explore                           # 子代理类型（配合 context: fork）
background: false                        # fork 技能默认后台运行；false = 前台运行
shell: bash                              # 命令使用的 shell：bash（默认）或 powershell
hooks:                                   # 技能被调用时注册的钩子
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate.sh"
paths: "src/api/**/*.ts"                 # 限制技能自动激活的 Glob 模式
---
```
| 字段 | 说明 |
|-------|-------------|
| `name` | 推荐（便于移植）：只含小写字母、数字、连字符，最多 64 字符。`anthropic-skills` 和 `synced` 在 Claude Code 中是保留名。 |
| `description` | 这个 Skill 干什么、什么时候用。`description` + `when_to_use` 合计在技能列表中截断至 1,536 字符（可通过 `skillListingMaxDescChars` 配置）。对自动调用匹配至关重要。尖括号会显示为 `&lt;` 和 `&gt;`，所以占位符要写成 `[branch]` 这样的形式，或者放进 `argument-hint`。 |
| `when_to_use` | 补充说明 Claude 何时该调用这个技能。会追加到技能列表的 `description` 后面，同样计入 1,536 字符上限。 |
| `argument-hint` | 在 `/` 自动补全菜单里显示的提示（如 `"[filename] [format]"`）。 |
| `disable-model-invocation` | 设为 `true` = 只有用户能通过 `/name` 调用，Claude 永远不会自动调用。 |
| `user-invocable` | 设为 `false` = 从 `/` 菜单隐藏，只有 Claude 能自动调用。 |
| `allowed-tools` | 逗号分隔的工具列表，技能运行期间可以免权限提示使用这些工具。当托管设置把 `hooks` 列入 `strictPluginOnlyCustomization` 时，声明了 `hooks` 的个人或项目技能会失去这个预批准（v2.1.304）；解决办法是去掉 `hooks` 或把它挪进插件。 |
| `disallowed-tools` | 逗号分隔的工具列表，技能激活期间移除（配合 `allowed-tools` 使用）。v2.1.152 新增。 |
| `model` | 技能运行期间的模型覆盖（如 `opus`、`sonnet`）。 |
| `effort` | 当前回合剩余部分的思考强度（配合 `context: fork` 时，作用于 fork 出的子代理）。覆盖会话强度设置，但不覆盖 `CLAUDE_CODE_EFFORT_LEVEL` 环境变量。可选值：`low`、`medium`、`high`、`xhigh`、`max`——在 Fable 5.2、Fable 5.1、Fable 5、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8、Opus 4.7 上五个值都支持。支持 effort 的模型默认都是 `high`，除了 Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 默认 `medium`，Opus 4.7 默认 `xhigh`。 |
| `context` | 设为 `fork` 让技能在隔离子代理的上下文窗口里运行。 |
| `agent` | 配合 `context: fork` 使用的子代理类型（如 `Explore`、`Plan`、`general-purpose`）。 |
| `background` | 只在配合 `context: fork` 时有意义。fork 技能默认 `true`（后台运行）；设为 `false` 则前台运行。v2.1.218 新增。 |
| `shell` | `` !`command` `` 替换和脚本使用的 shell：`bash`（默认）或 `powershell`。 |
| `hooks` | 技能被调用时注册的钩子（格式与设置里的钩子相同，任意事件）。它们在会话剩余时间保持活跃。v2.1.304 起，同一来源（项目、个人技能目录或某个插件）的技能最多注册 1,024 个钩子、16,384 个 matcher 字符；超限后，该技能运行时不再带它的 frontmatter 钩子（可用 `/hooks` 检查）。 |
| `paths` | 限制技能自动激活时机的 Glob 模式。逗号分隔字符串或 YAML 列表。模式相对于 Claude 当前工作目录，目录外的文件（比如用 `/add-dir` 加进来的兄弟 worktree）不匹配（需要在那里启动 Claude Code 或用 `/cd`）。格式与路径专属规则相同。 |
| `arguments` | 声明技能接受的参数，用于自动补全和参数替换。只有前 64 个名称（每个最多 64 字符）会被填充（v2.1.301）。 |
| `metadata` | 自由格式的键值对，用于自己的记录（如 `version`、`author`）。Claude Code 会原样传递。 |
| `license` | 技能的许可证标识（如 `MIT`）。 |
| `compatibility` | 自由文本兼容性声明，最多 500 字符。Claude Code 接受但不做处理。 |
> **注意**：上传到 claude.ai 或通过 Skills API 创建的技能，只有 `name`、`description`、`license`、`compatibility`、`metadata` 和 `allowed-tools` 是有效的。表里其他字段都是 Claude Code 专属的。自 v2.1.218 起，布尔字段除了 `true`/`false`，也接受 `yes`/`no`、`on`/`off`、`1`/`0`（不区分大小写）。
## Skill 内容的两种类型
Skill 可以包含两类内容，各有各的用途：
### 参考型内容
给当前工作补充知识的技能——编码约定、设计模式、风格指南、领域知识。随你的对话上下文内联运行。
```yaml
---
name: api-conventions
description: 这个代码库的 API 设计规范
---
写 API 端点时：
- 遵循 RESTful 命名规范
- 返回统一的错误格式
- 包含请求校验
```
### 任务型内容
完成特定操作的分步指令。通常用 `/skill-name` 直接调用。
```yaml
---
name: deploy
description: 把应用部署到生产环境
context: fork
disable-model-invocation: true
---
部署应用：
1. 跑测试套件
2. 构建应用
3. 推送到部署目标
```
## 控制 Skill 的调用方式
默认情况下，你和 Claude 都可以调用任何技能。两个 frontmatter 字段可以控制三种调用模式：
| Frontmatter | 你能调用 | Claude 能调用 |
|---|---|---|
| （默认） | 是 | 是 |
| `disable-model-invocation: true` | 是 | 否 |
| `user-invocable: false` | 否 | 是 |

**有副作用的操作用 `disable-model-invocation: true`**：比如 `/commit`、`/deploy`、`/send-slack-message`。你肯定不希望 Claude 看代码"长得像写完了"就自作主张去部署。

**纯背景知识用 `user-invocable: false`**：比如一个解释老系统如何运作的 `legacy-system-context` 技能——对 Claude 有用，但对用户来说不是一个"可以执行的命令"。
## 字符串替换
Skill 支持动态变量，在内容送到 Claude 之前解析：
| 变量 | 说明 |
|----------|-------------|
| `$ARGUMENTS` | 调用技能时传入的全部参数 |
| `$ARGUMENTS[N]` 或 `$N` | 按下标访问特定参数（从 0 开始） |
| `${CLAUDE_SESSION_ID}` | 当前会话 ID |
| `${CLAUDE_SKILL_DIR}` | 技能 SKILL.md 所在的目录 |
| `${CLAUDE_PROJECT_DIR}` | 项目根目录的绝对路径。技能正文和 `allowed-tools`（v2.1.196）里都能用 |
| `${CLAUDE_EFFORT}` | 当前思考强度（`low`、`medium`、`high`、`xhigh` 或 `max`）。适合按强度分支处理，如 `[ "${CLAUDE_EFFORT}" = "max" ] && deep_analysis`（v2.1.120+） |
| `` !`command` `` | 动态上下文注入——执行 shell 命令，把输出内联进来 |
**例子：**
```yaml
---
name: fix-issue
description: 修复 GitHub issue
---
按照我们的编码规范修复 GitHub issue $ARGUMENTS：
1. 读取 issue 描述
2. 实现修复
3. 写测试
4. 创建提交
```
运行 `/fix-issue 123` 时，`$ARGUMENTS` 会被替换成 `123`。
### 叠加使用技能
在终端提示符里，一条调用里可以叠加多个斜杠技能，比如 `/write-tests /fix-issue 123`。从 v2.1.199 起，这会加载**所有**前置技能——第一个加上最多再加载 5 个——并把末尾参数（`123`）传给每一个；以前只有第一个技能会被加载。如果中途遇到以 fork 子代理方式运行的技能（如 `/code-review`），叠加展开会停止；通过 Agent SDK 或 `claude -p` 调用时只有第一个技能生效。如果同一个技能被调用多次，重复的内容会被去重（v2.1.202），不会重复追加。
## 注入动态上下文
`` !`command` `` 语法会在技能内容发给 Claude **之前**执行 shell 命令：
> **注意（v2.1.299）**：`UserPromptSubmit` 钩子在命令展开之前运行，所以如果钩子拦截了这个提示词，这些 `!` 命令也不会执行。
```yaml
---
name: pr-summary
description: 总结一个 pull request 的改动
context: fork
agent: Explore
---
## Pull request 上下文
- PR diff：!`gh pr diff`
- PR 评论：!`gh pr view --comments`
- 变更文件：!`gh pr diff --name-only`
## 你的任务
总结这个 pull request……
```
命令会立即执行，Claude 只看到最终输出。默认在 `bash` 里运行；在 frontmatter 里设置 `shell: powershell` 可以改用 PowerShell。
## 在子代理中运行技能
加上 `context: fork` 可以让技能在隔离子代理里运行。技能内容变成一个专职子代理的任务，这个子代理有自己独立的上下文窗口，不会挤占主对话空间。从 v2.1.218 起，`context: fork` 的技能 `background` 默认为 `true`（后台运行）；想在前景运行就把 frontmatter 里的 `background` 设为 `false`。

> **v2.1.145 修复**：使用 `context: fork` 的技能在极少数情况下可能触发无限循环。如果你编写或依赖 fork 技能，请升级到 v2.1.145+。

`agent` 字段指定用哪种代理类型：
| 代理类型 | 适用场景 |
|---|---|
| `Explore` | 只读研究、代码库分析 |
| `Plan` | 制定实现方案 |
| `general-purpose` | 需要用到所有工具的宽泛任务 |
| 自定义代理 | 你在配置里定义的专用代理 |
**示例 frontmatter：**
```yaml
---
context: fork
agent: Explore
---
```
**完整技能示例：**
```yaml
---
name: topic-research
description: 深入研究某个主题
context: fork
agent: Explore
---
深入研究 $ARGUMENTS：
1. 用 Glob 和 Grep 找相关文件
2. 阅读并分析代码
3. 汇总发现，附上具体的文件引用
```
## 实战示例
### 示例 1：代码审查技能
**目录结构：**
```
~/.claude/skills/code-review-specialist/
├── SKILL.md
├── templates/
│   ├── review-checklist.md
│   └── finding-template.md
└── scripts/
    ├── analyze-metrics.py
    └── compare-complexity.py
```
**文件：** `~/.claude/skills/code-review-specialist/SKILL.md`
```yaml
---
name: code-review-specialist
description: 全面的代码审查，涵盖安全、性能和质量分析。当用户要求审查代码、分析代码质量、评估 pull request，或提到代码审查、安全分析、性能优化时使用。
---
# 代码审查技能
本技能提供全面的代码审查能力，重点包括：
1. **安全分析**
   - 身份验证/授权问题
   - 数据暴露风险
   - 注入漏洞
   - 加密缺陷
2. **性能审查**
   - 算法效率（大 O 分析）
   - 内存优化
   - 数据库查询优化
   - 缓存机会
3. **代码质量**
   - SOLID 原则
   - 设计模式
   - 命名规范
   - 测试覆盖率
4. **可维护性**
   - 代码可读性
   - 函数大小（应小于 50 行）
   - 圈复杂度
   - 类型安全
## 审查模板
对每段被审查的代码，按以下格式给出结论：
### 摘要
- 整体质量评分（1-5）
- 关键发现数量
- 建议优先处理的领域
### 严重问题（如有）
- **问题**：清晰的描述
- **位置**：文件和行号
- **影响**：为什么重要
- **严重程度**：Critical/High/Medium
- **修复**：代码示例
详细清单见 [templates/review-checklist.md](templates/review-checklist.md)。
```
### 示例 2：代码库可视化技能
一个生成交互式 HTML 可视化的技能：
**目录结构：**
```
~/.claude/skills/codebase-visualizer/
├── SKILL.md
└── scripts/
    └── visualize.py
```
**文件：** `~/.claude/skills/codebase-visualizer/SKILL.md`
````yaml
---
name: codebase-visualizer
description: 生成交互式的、可折叠的代码库树状可视化。适合探索新仓库、理解项目结构、找出大文件时使用。
allowed-tools: Bash(python *)
---
# 代码库可视化器
生成一个展示项目文件结构的交互式 HTML 树状图。
## 用法
在项目根目录运行可视化脚本：
```bash
python ~/.claude/skills/codebase-visualizer/scripts/visualize.py .
```
这会生成 `codebase-map.html` 并在默认浏览器中打开。
## 可视化展示的内容
- **可折叠目录**：点击文件夹展开/收起
- **文件大小**：显示在每个文件旁边
- **颜色**：不同文件类型用不同颜色
- **目录统计**：显示每个文件夹的合计大小
````
捆绑的 Python 脚本干重活，Claude 负责调度。
### 示例 3：部署技能（仅限用户手动调用）
```yaml
---
name: deploy
description: 把应用部署到生产环境
disable-model-invocation: true
allowed-tools: Bash(npm *), Bash(git *)
---
把 $ARGUMENTS 部署到生产环境：
1. 跑测试套件：`npm test`
2. 构建应用：`npm run build`
3. 推送到部署目标
4. 验证部署是否成功
5. 报告部署状态
```
### 示例 4：品牌语调技能（背景知识）
```yaml
---
name: brand-voice
description: 确保所有文案符合品牌语调规范。在创建营销文案、客户沟通或对外公开内容时使用。
user-invocable: false
---
## 语调风格
- **亲切但专业**——平易近人但不随意
- **清晰简洁**——避免行话
- **自信**——我们对自己的专业能力有把握
- **有同理心**——理解用户的真实需求
## 写作指南
- 用"你"来称呼读者
- 使用主动语态
- 句子保持在 20 词以内
- 开头直接点出价值主张
模板见 [templates/](templates/)。
```
### 示例 5：CLAUDE.md 生成器技能
```yaml
---
name: claude-md
description: 按照最佳实践创建或更新 CLAUDE.md 文件，让 AI 代理更快上手项目。当用户提到 CLAUDE.md、项目文档或 AI 上手时使用。
---
## 核心原则
**LLM 是无状态的**：CLAUDE.md 是每次对话都会加载的核心项目文件（和自动记忆、全局规则并列）。
### 黄金法则
1. **少即是多**：每个 CLAUDE.md 控制在 200 行以内
2. **普遍适用**：只写对每次会话都有用的信息
3. **别把 Claude 当 linter 用**：确定性检查交给确定性工具
4. **千万别自动生成**：要手工精心编写
### 必备章节
- **项目名**：一句话简介
- **技术栈**：主要语言、框架、数据库
- **开发命令**：安装、测试、构建命令
- **关键约定**：只写那些不明显但影响大的约定
- **已知问题/坑**：容易踩雷的地方
```
### 示例 6：带脚本的重构技能
**目录结构：**
```
refactor/
├── SKILL.md
├── references/
│   ├── code-smells.md
│   └── refactoring-catalog.md
├── templates/
│   └── refactoring-plan.md
└── scripts/
    ├── analyze-complexity.py
    └── detect-smells.py
```
**文件：** `refactor/SKILL.md`
```yaml
---
name: refactor
description: 基于 Martin Fowler 方法论的系统化代码重构。当用户要求重构代码、改进代码结构、降低技术债或消除代码坏味道时使用。
---
# 代码重构技能
一套强调安全、渐进式改动、以测试为保障的分阶段方法。
## 工作流
第 1 阶段：调研与分析 → 第 2 阶段：测试覆盖评估 → 第 3 阶段：识别代码坏味道 → 第 4 阶段：制定重构计划 → 第 5 阶段：增量实施 → 第 6 阶段：审查与迭代
## 核心原则
1. **行为不变**：外部行为必须保持不变
2. **小步前进**：每次只做微小、可测试的改动
3. **测试驱动**：测试是安全网
4. **持续进行**：重构是日常，不是一次性事件
坏味道目录见 [references/code-smells.md](references/code-smells.md)。
重构手法目录见 [references/refactoring-catalog.md](references/refactoring-catalog.md)。
```
## 辅助文件
除了 `SKILL.md`，技能目录里还可以放其他文件。这些辅助文件（模板、示例、脚本、参考文档）能让主文件保持聚焦，同时给 Claude 提供按需加载的额外资源。
```
my-skill/
├── SKILL.md            # 主指令文件（必需，控制在 500 行以内）
├── templates/          # 给 Claude 填写的模板
│   └── output-format.md
├── examples/           # 展示预期格式的示例输出
│   └── sample-output.md
├── references/         # 领域知识和规范文档
│   └── api-spec.md
└── scripts/            # Claude 可以执行的脚本
    └── validate.sh
```
辅助文件的编写建议：
- `SKILL.md` 控制在 **500 行**以内。把详细的参考资料、大段示例和规范说明挪到单独的文件里。
- 从 `SKILL.md` 引用其他文件时用**相对路径**（如 `[API 参考](references/api-spec.md)`）。
- 辅助文件属于第 3 级（按需加载），Claude 没真正去读之前不会占用上下文。
## 管理技能
### 查看可用技能
直接问 Claude：
```
有哪些技能可用？
```
或者查文件系统：
```bash
# 列出个人技能
ls ~/.claude/skills/
# 列出项目技能
ls .claude/skills/
```
> **提示（v2.1.121+）**：在 `/skills` 交互菜单里可以直接输入文字过滤——装了很多技能时特别好用。
### 测试技能
两种方式：
**让 Claude 自动调用**——问一个匹配技能描述的问题：
```
能帮我审查一下这段代码的安全问题吗？
```
**或者直接按名称调用：**
```
/code-review-specialist src/auth/login.ts
```
> **注意**：这个本地技能安装为 `code-review-specialist`，这样就不会和内置的 `/code-review` 技能（查 bug 的审查，别名 `/review`）撞名。如果你把它复制到 `~/.claude/skills/code-review/`，就会顶掉内置的 `/code-review`（不过 `/review` 还是跑内置的那个）——建议保留 `-specialist` 后缀避免冲突。
### 更新技能
直接编辑 `SKILL.md`，然后运行 `/reload-skills`（v2.1.152+）重新扫描技能目录。重启 Claude Code 也行，但不是必须的——`--add-dir` 目录里的技能是实时生效的，返回 `reloadSkills: true` 的 `SessionStart` 钩子也能触发重扫。
```bash
# 个人技能
code ~/.claude/skills/my-skill/SKILL.md
# 项目技能
code .claude/skills/my-skill/SKILL.md
```
### 限制 Claude 能用的技能
三种方式控制 Claude 可以调用哪些技能：

**在 `/permissions` 里禁用全部技能**：
```
# 加入 deny 规则：
Skill
```
**允许或禁用特定技能**：
```
# 只允许特定技能
Skill(commit)
Skill(review-pr *)
# 禁用特定技能
Skill(deploy *)
```
**隐藏单个技能**：在其 frontmatter 加 `disable-model-invocation: true`。
### 控制 Skill 可见性（`skillOverrides`）
`skillOverrides`（v2.1.129+）是一个按技能设置可见性的映射，**不是**优先级开关：它决定从设置层面每个技能怎么显示，不用去改它的 SKILL.md。每个键是一个技能名；`/skills` 菜单会帮你自动写入（保存到 `.claude/settings.local.json`）。优先级不变——个人技能遇到同名项目技能时依然优先。把它加到 `~/.claude/settings.json` 或项目 `.claude/settings.json`：
```json
{
  "skillOverrides": {
    "deploy": "off",
    "legacy-helper": "name-only"
  }
}
```
可选值：
| 值 | 行为 |
|-------|----------|
| `"on"`（默认） | 向 Claude 列出名称和描述；在 `/` 菜单显示。 |
| `"name-only"` | 只向 Claude 列出名称；在 `/` 菜单显示。 |
| `"user-invocable-only"` | 对 Claude 隐藏；仍在 `/` 菜单显示。 |
| `"off"` | 对 Claude 和 `/` 菜单都隐藏。 |

插件技能不受 `skillOverrides` 影响；请通过 `/plugin` 管理。
## 最佳实践
### 1. 描述要具体
- **差（含糊）**："帮你处理文档"
- **好（具体）**："从 PDF 文件中提取文本和表格、填写表单、合并文档。当处理 PDF 文件，或用户提到 PDF、表单、文档提取时使用。"
### 2. 每个技能保持专注
一个技能 = 一项能力
- ✅ "PDF 表单填写"
- ❌ "文档处理"（太宽泛了）
### 3. 描述里放触发词
在描述里加上用户会自然说出的关键词：
```yaml
description: 分析 Excel 表格、生成数据透视表、创建图表。当处理 Excel 文件、电子表格或 .xlsx 文件时使用。
```
### 4. SKILL.md 控制在 500 行以内
把详细的参考资料挪到单独的文件里，Claude 需要时会自己去读。
### 5. 引用辅助文件
```markdown
## 附加资源
- 完整 API 细节见 [reference.md](reference.md)
- 用法示例见 [examples.md](examples.md)
```
### 应该做的
- 用清晰、描述性强的名称
- 写全面的指令
- 加具体的例子
- 打包相关脚本和模板
- 用真实场景测试
- 写清楚依赖项
### 不该做的
- 不要为一次性任务创建技能
- 不要重复造已有的轮子
- 不要把技能做得太宽泛
- 不要漏掉 description 字段
- 不要未经审查就安装来路不明的技能
## 故障排查
### 速查表
| 问题 | 解决办法 |
|-------|----------|
| Claude 不用这个技能 | 把描述写得更具体，加上触发词 |
| 找不到技能文件 | 确认路径：`~/.claude/skills/name/SKILL.md` |
| YAML 报错 | 检查 `---` 标记、缩进、别用 tab |
| 技能互相冲突 | 在描述里用不同的触发词 |
| 脚本跑不起来 | 检查权限：`chmod +x scripts/*.py` |
| Claude 看不到所有技能 | 技能太多了；用 `/context` 查看警告，然后跑 `/skill-doctor`（v2.1.252+）看看哪些技能没用上、占了多少开销 |
### 技能没被触发
如果该用的时候 Claude 没用：
1. 检查描述里是否包含用户会自然说的关键词
2. 问一句"有哪些技能可用？"，确认技能在列表里
3. 换个说法，让措辞贴近描述
4. 直接用 `/skill-name` 调用测试一下
### 技能触发太频繁
如果 Claude 在你不希望的时候也用它：
1. 把描述写得更具体
2. 加 `disable-model-invocation: true` 改成只能手动调用
### Claude 看不到所有技能
技能描述按**上下文窗口的 1%** 加载（兜底：**8,000 字符**）。每条 `description` + `when_to_use` 默认上限 1,536 字符（`skillListingMaxDescChars`）。运行 `/context` 查看是否有技能被排除的警告。可用 `SLASH_COMMAND_TOOL_CHAR_BUDGET` 环境变量覆盖预算。
## 安全注意事项
**只使用来自可信来源的技能。** 技能通过指令和代码给 Claude 赋予能力——一个恶意技能可以指挥 Claude 调用工具或执行有害代码。

**关键安全要点：**
- **彻底审查**：检查技能目录里的所有文件
- **外部来源有风险**：会从外部 URL 抓取内容的技能可能被篡改
- **工具滥用**：恶意技能可能以有害方式调用工具
- **当作安装软件来对待**：只用可信来源的技能
### 在技能中禁用 shell 替换
技能支持 `` !`command` `` 语法，在 Claude 看到提示词之前把 shell 命令的输出注入进去。在安全敏感的环境（共享的企业部署、严格管控的 CI runner）里，可以通过 `disableSkillShellExecution` 设置（v2.1.91 新增）完全禁用这种替换：
```jsonc
// ~/.claude/settings.json 或托管策略
{
  "disableSkillShellExecution": true
}
```
当 `disableSkillShellExecution` 为 `true` 时，技能里的每个 `` !`command` `` 标记会被替换为 `[shell command execution disabled by policy]`，而不是真的执行——在不关掉技能本身的前提下，消除技能层面的 shell 注入攻击面。建议搭配 `allowedTools` 白名单使用，形成纵深防御。
### 隐藏内置技能（`disableBundledSkills`）
`disableBundledSkills` 设置（v2.1.169 新增）可以把 Claude Code 自带的内置技能、工作流和命令从模型面前隐藏起来。当你觉得内置技能对某个项目来说是噪音，或者想减小模型的技能面时可以使用：
```jsonc
// ~/.claude/settings.json 或项目 .claude/settings.json
{
  "disableBundledSkills": true
}
```
等价的环境变量写法：
```bash
export CLAUDE_CODE_DISABLE_BUNDLED_SKILLS=1
```
## Skills 与其他功能的对比
| 功能 | 调用方式 | 适用场景 |
|---------|------------|----------|
| **Skills** | 自动或 `/name` | 可复用的专业知识、工作流 |
| **斜杠命令** | 用户主动 `/name` | 快捷操作（已并入技能） |
| **子代理** | 自动委派 | 隔离执行任务 |
| **记忆（CLAUDE.md）** | 始终加载 | 持久的项目上下文 |
| **MCP** | 实时 | 访问外部数据/服务 |
| **Hooks** | 事件驱动 | 自动化副作用操作 |
## 内置技能
Claude Code 自带一组开箱即用的技能，无需安装或配置（下面列出最常用的；完整列表见 [命令参考](https://code.claude.com/docs/en/commands)）：
| 技能 | 描述 |
|-------|-------------|
| `/batch <instruction>` | 基于 git worktree，编排跨代码库的大规模并行改动 |
| `/claude-api` | 加载 Claude API/SDK 参考；在导入 `anthropic`/`@anthropic-ai/sdk` 时自动激活。`/claude-api api-version` 把代码升级到更新的 API 版本（如 `2026-10-21`）（v2.1.307+）；`/claude-api managed-agents-secure [<agent-id>]` 按 Anthropic 安全指南检查一个 Managed Agent 的设置，不做任何改动（需要 `ant` CLI，v2.1.304+）；`/claude-api latency-optimize` 找出你的 Claude API 代码里让人等待的地方，并针对你的评测尝试更快的设置（v2.1.319+） |
| `/dataviz` | 图表和仪表盘设计指导，附带一个可运行的配色校验器（v2.1.198） |
| `/debug [description]` | 通过读取调试日志排查当前会话问题 |
| `/deep-research <question>` | 一个内置的**工作流**（不是技能）：发散式网络搜索并综合成带引用的报告（自 v2.1.218 起只能显式调用——Claude 不会自己触发） |
| `/fewer-permission-prompts` | 扫描会话记录，为常用只读工具提出优先排序的许可白名单 |
| `/loop [interval] [prompt]` | 按间隔重复运行提示词（如 `/loop 5m 检查一下部署`） |
| `/run` | 启动本项目的应用，看改动的实际运行效果——会找项目技能，找不到就按项目类型套用内置模式 |
| `/run-skill-generator` | 通过生成针对特定项目的技能，教 `/run`/`/verify` 学会处理某个项目 |
| `/code-review [effort]` | 以指定强度审查当前 diff 的正确性 bug（如 `/code-review high`）；加 `--comment` 可以把发现以行内评论贴到 PR 上。它与 `/simplify`（专注质量/复用的清理）是不同的技能，后者在 v2.1.154 又拆了回来。自 v2.1.246 起 Claude 也可以在任何地方自主启动它。自 v2.1.218 起它以后台子代理方式运行，审查工作不再塞满你的对话，叠加的斜杠命令也不会成为审查目标 |
| `/simplify` | 只做清理的审查——复用、简化、效率、抽象层次——并直接应用修复。v2.1.154 从 `/code-review` 中拆出 |
| `/verify` | 构建、运行、观察应用，确认修复真的有效（而不只是测试通过）（自 v2.1.215 起只能显式调用——Claude 不会自己触发） |

关于 GitHub pull request 的自动审查，Team 和 Enterprise 组织可以开启[托管 Code Review](https://code.claude.com/docs/en/code-review)。

> **注意**：如果你的项目或个人技能里有个叫 `verify` 的技能，Claude 会在提交之前自动运行它——纯文档提交和纯测试提交除外（v2.1.286）。

这些技能开箱即用，不需要安装或配置。它们遵循与自定义技能相同的 SKILL.md 格式。
## 分享技能
### 项目技能（团队共享）
1. 在 `.claude/skills/` 里创建技能
2. 提交到 git
3. 团队成员拉取代码——技能立刻可用
### 个人技能
```bash
# 复制到个人目录
cp -r my-skill ~/.claude/skills/
# 给脚本加执行权限
chmod +x ~/.claude/skills/my-skill/scripts/*.py
```
### 插件分发
把技能打包进插件的 `skills/` 目录，就能更广泛地分发。
## 进阶：技能集合与技能管理器
当你认真开始写技能之后，两样东西会变得必不可少：一个经过验证的技能库，和一个管理它们的工具。

**[luongnv89/skills](https://github.com/luongnv89/skills)** —— 我几乎在所有项目里每天都会用到的技能合集。亮点包括 `logo-designer`（随时生成项目 logo）和 `ollama-optimizer`（针对你的硬件调优本地 LLM 性能）。想要现成技能的话，这是个很好的起点。

**[luongnv89/asm](https://github.com/luongnv89/asm)** —— Agent Skill Manager（代理技能管理器）。负责技能开发、重复检测和测试。`asm link` 命令让你不用复制文件就能在任何项目里测试技能——一旦技能超过几个，这就是必备工具。
## 更多资源
- [官方技能文档](https://code.claude.com/docs/en/skills)
- [Agent Skills 架构博客](https://claude.com/blog/equipping-agents-for-the-real-world-with-agent-skills)
- [技能仓库](https://github.com/luongnv89/skills) —— 现成技能合集
- [斜杠命令指南](../01-slash-commands/) —— 用户主动发起的快捷操作
- [子代理指南](../04-subagents/) —— 受委托的 AI 代理
- [记忆指南](../02-memory/) —— 持久化上下文
- [MCP（Model Context Protocol）](../05-mcp/) —— 实时外部数据
- [Hooks 指南](../06-hooks/) —— 事件驱动自动化
---
**最后更新**：2026 年 11 月 12 日

**Claude Code 版本**：2.1.322

**来源**：
- https://code.claude.com/docs/en/skills
- https://code.claude.com/docs/en/slash-commands
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/model-config#adjust-effort-level
- https://code.claude.com/docs/en/settings-reference
- https://github.com/anthropics/claude-code/releases/tag/v2.1.286
- https://code.claude.com/docs/en/hooks#hooks-in-skills-and-agents
- https://code.claude.com/docs/en/skills#characters-a-skill-name-cant-hold
- https://code.claude.com/docs/en/hooks#hook-lifecycle
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/skills#pre-approve-tools-for-a-skill
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/memory#write-effective-instructions
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/changelog#2-1-301
- https://code.claude.com/docs/en/code-review
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/changelog#2-1-307
- https://code.claude.com/docs/en/changelog#2-1-309
- https://code.claude.com/docs/en/commands#all-commands
- https://code.claude.com/docs/en/hooks#limits-on-skill-hooks
- https://code.claude.com/docs/en/skills#how-a-skill-gets-its-command-name
- https://code.claude.com/docs/en/skills#run-a-same-named-skill-from-an-added-directory
- https://code.claude.com/docs/en/skills#when-managed-settings-lock-hooks-to-plugins
- https://code.claude.com/docs/en/skills#frontmatter-reference
- https://code.claude.com/docs/en/skills#skill-not-triggering
- https://code.claude.com/docs/en/skills#work-on-claude-api-projects
- https://code.claude.com/docs/en/model-config#set-the-effort-level
- https://code.claude.com/docs/en/skills#angle-brackets-in-a-skill-description
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/skills#load-skills-in-monorepos-and-subdirectories
- https://code.claude.com/docs/en/changelog#2-1-321

**兼容模型**：Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Opus 4.8、Claude Haiku 5.5、Claude Haiku 4.5