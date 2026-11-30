# 斜杠命令（Slash Commands）
## 概述
斜杠命令就是在和 Claude 聊天的过程中，用 `/` 开头敲出来的快捷指令，可以快速控制 Claude 的行为。它们有好几种类型：
- **内置命令**：Claude Code 自带的（比如 `/help`、`/clear`、`/model`）
- **技能（Skills）**：你自己定义的命令，本质是一个 `SKILL.md` 文件（比如 `/optimize`、`/pr`）
- **插件命令**：你装了某个插件之后带来的命令（比如 `/frontend-design:frontend-design`）
- **MCP 提示词**：来自 MCP 服务器的命令（比如 `/mcp__github__list_prs`）
> **小贴士**：自定义斜杠命令现在已经合并进「技能（Skills）」体系了。放在 `.claude/commands/` 目录下的文件仍然能用，但现在官方更推荐用技能（放在 `.claude/skills/` 目录）。两种方式都会生成 `/命令名` 这样的快捷指令。想看完整说明请参考[技能指南](../03-skills/)。
## 内置命令参考
内置命令就是官方帮你封装好的常用操作快捷方式。目前有 **60 多个内置命令**，还有 **大约 20 个随包自带的技能**（部分是功能门控的，不一定所有人都能用）。想看完整列表，在 Claude Code 里敲一个 `/` 就能看到；敲 `/` 再加几个字母还能筛选。
> **注意**：从 v2.1.236 版本开始，如果你敲错了一个斜杠命令，或者这个命令在当前会话里不可用，按回车后会直接报错，而不是悄悄执行一个最接近的模糊匹配命令。不过没有歧义的前缀和已定义的别名还是会照常执行。

| 命令 | 用途 |
|---------|---------|
| `/add-dir <path>` | 添加工作目录 |
| `/advisor [model\|off]` | 配置 advisor。会弹出交互式对话框；在桌面版、远程控制和无头（`-p` / Agent SDK）会话里则改用文本形式——直接 `/advisor`、`/advisor <模型>` 或 `/advisor off` 都行（v2.1.260+） |
| `/agents` | 这个命令已经不能用了：交互式向导在 v2.1.198 被移除，从 v2.1.281 起 `/agents` 也不出现在 `/` 菜单和 `/help` 里了——敲它只会告诉你向导去哪了。想让 Claude 创建或管理子代理，直接跟它说，或者自己编辑 `.claude/agents/` 目录下的文件 |
| `/artifacts` | 列出你拥有的或分享给你的 artifacts，然后可以附加到会话里、在浏览器打开、或者复制链接（v2.1.208+）。按 `d` 删除时会让你确认：按 1 或回车保留，按 2 删除，按 Esc 取消（v2.1.305） |
| `/auto-mode-setup` | 根据你的项目和最近的会话，起草 `autoMode.environment` 配置，确认无误后保存到用户设置。Pro/Max/Ultra/Team 用户：v2.1.228+（原生 Windows 上是 v2.1.233+）；企业版或 Console API key 用户：v2.1.283+。从 v2.1.304 起，Bedrock、Vertex、Foundry、Claude 应用网关和关闭遥测的会话也都支持 |
| `/branch [name]` | 从当前位置切出一个对话副本继续聊，原对话原样保留（之后可以用 `/resume` 回去） |
| `/fork [prompt]` | 把当前对话复制到一个**后台会话**里，你这边继续干活；从那一刻起两边互不影响，副本会在 `claude agents` 里有自己的条目（v2.1.212+）。除非副本是原地修改文件，否则 Claude Code 会让它先建一个自己的 worktree 再改代码（隔离指令需要 v2.1.221+） |
| `/subtask <task>` | 启动一个**派生子代理**，它会继承完整对话上下文，在后台干这个活儿，你这边照常继续；它干完后结果会送回当前对话（v2.1.212+） |
| `/btw [question]` | 在 Claude 忙主线任务时，顺便问个小问题，不会污染主对话的上下文。光敲 `/btw` 会重新打开你上次的小问题（v2.1.212+） |
| `/cd <path>` | 把会话切到新的工作目录，而且不破坏提示词缓存（v2.1.169 新增） |
| `/chrome` | 配置 Chrome 浏览器集成 |
| `/clear` | 清空对话（别名：`/reset`、`/new`） |
| `/color [color\|default]` | 设置输入条颜色。不带参数的 `/color` 会随机挑一个会话颜色（v2.1.128+）；传颜色名或十六进制值可以明确指定 |
| `/compact [instructions]` | 压缩对话，可以带上焦点说明。压缩失败现在会在界面上报错，而不是默默什么都不做（v2.1.216） |
| `/config` | 打开设置（别名：`/settings`） |
| `/context` | 用彩色网格可视化上下文占用。用量超过上下文窗口上限时会显式警告（v2.1.216）。从 v2.1.319 起，Claude 只读那张表格、不读网格，而且终端里表格保持精简：每个列表只保留最大的 10 行，按需加载的 MCP 工具在没被调用前每个服务器只占一行 |
| `/copy [N]` | 把助手的回复复制到剪贴板；按 `w` 可以写到文件 |
| `/cost` | `/usage` 的输入快捷别名——打开费用标签页（v2.1.118+） |
| `/desktop` | 转到桌面应用继续（别名：`/app`） |
| `/diff` | 未提交改动的交互式 diff 查看器。在全屏渲染模式下，它会在对话旁边打开一个常驻的 diff 面板，你继续干活它也一直开着——里面列出被改的文件和增删行数，每次 Claude 编辑文件或跑 shell 命令都会刷新；再敲一次 `/diff` 或点 `✕` 关闭（v2.1.260+）。经典渲染模式则会直接打开查看器替代输入提示 |
| `/doctor` | 诊断安装健康状况——Claude 正在回复时也能打开；这是一个自带技能：Claude 会检查你的环境并提出修复方案，你确认后它才动手（`claude doctor` 只做只读诊断）；在 Pro、Max、Ultra、Team 和企业版上，体检还会顺带给出 `/usage` 推荐的改动建议（v2.1.305；远程控制连接期间跳过）；`/doctor prompt-audit`（也叫 `/checkup prompt-audit`）会审计你的 CLAUDE.md、技能、代理和命令文件里那些为旧模型写的提示词套路（v2.1.283） |
| `/effort [low\|medium\|high\|xhigh\|max\|auto\|ultracode [on\|off]]` | 用方向键滑块设置"努力程度"。档位从低到高：`low` → `medium` → `high` → `xhigh`（v2.1.111 新增）→ `max`。Opus 5.5（v2.1.280 起的默认模型）、Sonnet 5.5、Haiku 5.5、Fable 5.2 默认是 `medium`；Fable 5.1、Fable 5、Opus 5、Sonnet 5、Opus 4.8 默认 `high`；Opus 4.7 默认 `xhigh`。`xhigh` 需要 Fable 5.2、Fable 5.1、Fable 5、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8 或 Opus 4.7；`max` 支持 Fable 5.2、Fable 5.1、Fable 5、Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Sonnet 5、Opus 4.8/4.7/4.6 和 Sonnet 4.6。`/effort` 改为按模型独立设置后，旧设置对新发布的模型（比如 Opus 5.5，v2.1.280）不生效。滑块上还有个 **Ultracode** 开关（按 Tab，或用 `/effort ultracode [on\|off]`）——注意它不是模型的努力档位：它是让 Claude 按当前档位编排动态工作流。从 v2.1.284 起它不再强制 `xhigh`，切换档位时也保持开启；`/effort ultracode` 只对本次会话有效，`ultracode` 设置项则让它持久化。在 Claude 干活时敲这个命令，新档位从你下一条消息开始生效；想在当前轮内切换，就排队发一条消息（比如 `继续`） |
| `/exit` | 退出 REPL（别名：`/quit`） |
| `/export [filename]` | 把当前对话导出到文件或剪贴板 |
| `/usage-credits` | 配置额外用量以应对速率限制（v2.1.144 从 `/extra-usage` 改名；旧名仍可用作别名） |
| `/fast [on\|off]` | 开关快速模式。适用于 Fable 5.2（v2.1.321+）、Opus 5.5（v2.1.280 起的快速模式默认模型）、Opus 5 和 Opus 4.8。Opus 4.8 上的快速模式已于 2026 年 10 月 30 日弃用，2026 年 11 月 30 日移除；之后对 Opus 4.8 的快速请求会直接报错而不再回退到标准速度，想继续提速就换 Opus 5.5（v2.1.316） |
| `/feedback` | 提交反馈。从 v2.1.141 起，可以附上最近的会话（过去 24 小时或 7 天），让跨会话的问题报告带上上下文。从 v2.1.178 起，`/bug` 必须先写描述才能提交 |
| `/focus` | 切换专注视图（v2.1.110 新增；取代原来 Ctrl+O 的专注切换功能） |
| `/goal <statement>` | 注册一个会话级的完成条件；Claude 会一直干到目标达成为止。`/goal clear` 可以清除。活跃目标会显示在状态栏，并有实时浮层显示已用时间、轮数和 token 用量（v2.1.139 新增） |
| `/help` | 显示帮助 |
| `/hooks` | 查看 hook 配置 |
| `/ide` | 管理 IDE 集成。从 v2.1.318 起，在 IDE 内置终端里启动 `claude` 不再自动安装或更新 IDE 扩展：请从编辑器的扩展视图安装（或在 IDE 外的终端里运行 `/ide`）；没装好之前，`/ide` 会提示"未检测到可用 IDE" |
| `/init` | 初始化 `CLAUDE.md`。设置 `CLAUDE_CODE_NEW_INIT=1` 可进入交互式流程 |
| `/insights` | 生成会话分析报告 |
| `/install-github-app` | 设置 GitHub Actions 应用 |
| `/install-slack-app` | 安装 Slack 应用 |
| `/keybindings` | 打开快捷键配置 |
| `/fewer-permission-prompts` | 分析最近的 Bash/MCP 工具调用，往 `.claude/settings.json` 里加一个按优先级排序的允许清单，减少权限弹窗（v2.1.111 新增） |
| `/login` | 切换 Anthropic 账号 |
| `/logout` | 退出 Anthropic 账号 |
| `/mcp` | 管理 MCP 服务器和 OAuth |
| `/memory` | 编辑 `CLAUDE.md`，开关自动记忆 |
| `/mobile` | 显示手机版二维码（别名：`/ios`、`/android`） |
| `/model [model]` | 选模型，左右方向键还能顺便调努力档位。从 v2.1.153 起，选择会**保存为新会话的默认值**（和 IDE 一致）；选完按 `s` 可以只对当前会话生效。（快捷键 `modelPicker:setAsDefault` 改名为 `modelPicker:thisSessionOnly`；原来的 `d` 操作变成了 `s`。）v2.1.219 起，选择器把合并后的 Opus 行显示为"Opus (1M context)"；v2.1.283 起，Opus 和 Default 行不再显示这个标签，因为 Opus 本来就有 1M 窗口（窗口大小没变）。v2.1.319 起，老模型归到 **More models** 行下；v2.1.321 起它变成其他行下面的无编号行，打开它不会让其他行重新编号 |
| `/output-style [name]` | 列出并切换输出风格（v2.1.91 移除后，v2.1.269 重新加回）。不带参数就列出所有风格并标出当前的。无头模式和远程控制会话里也能用；选择会保存到 `.claude/settings.local.json` |
| `/passes` | 分享 Claude Code 免费体验周 |
| `/permissions` | 查看/更新权限（别名：`/allowed-tools`） |
| `/plan [description]` | 进入计划模式 |
| `/plugin` | 管理插件 |
| `/proactive` | `/loop` 的别名（v2.1.105 新增） |
| `/powerup` | 通过带动画演示的互动课程发现各种功能 |
| `/privacy-settings` | 隐私设置（仅限 Pro/Max/Ultra） |
| `/release-notes` | 查看更新日志 |
| `/recap` | 回到某个会话时查看会话回顾/摘要（v2.1.108 新增） |
| `/reload-plugins` | 重新加载已激活的插件。从 v2.1.221 起，大多数安装会立即激活，所以只有安装摘要提示"Run /reload-plugins to activate."时才需要。v2.1.260 起在无头会话里也可用，因此也会出现在 Claude Code 桌面版和 SDK 的命令列表里 |
| `/reload-skills` | 不重启会话就重新扫描技能目录（v2.1.152 新增）。从 v2.1.304 起，它只把新增或有改动的技能发给 Claude；压缩会话时会自动重发技能列表，所以压缩后不需要再敲 `/reload-skills` |
| `/remote-control` | 从 claude.ai 远程控制（别名：`/rc`） |
| `/remote-env` | 配置默认远程环境 |
| `/rename [name]` | 重命名会话 |
| `/restart` | 重启 Claude Code 并恢复本会话，以应用刚安装的更新；更新装完页脚提示时运行。需要 Pro、Max 或 Ultra 套餐，以及 macOS 或 Linux 原生安装（不支持 WSL）；v2.1.288+（别名：`/update`） |
| `/resume [session]` | 恢复对话（别名：`/continue`） |
| `/review [low\|medium\|high\|xhigh\|max\|ultra] [--fix] [--comment] [pr#\|branch\|path]` | `/code-review` 的别名（v2.1.223）：审查当前 diff，或你传入的 PR 号、分支或路径——比如 `/review 1234`。接受相同的努力档位和参数。不写档位时，会沿用你上次输入的 `low`–`max` 档位 |
| `/rewind` | 回退对话和/或代码（别名：`/checkpoint`、`/undo`） |
| `/sandbox` | 开关沙箱模式 |
| `/schedule [description]` | 创建、更新、列出或运行云端定时任务（以前叫 routines）。别名：`/routines` |
| `/scroll-speed` | 打开交互对话框，调整全屏模式下鼠标滚轮速度：按 ←/→ 调整，按 `r` 重置，回车保存。保存到 `~/.claude/settings.json`（v2.1.139 新增） |
| `/security-review` | 分析分支里的安全漏洞 |
| `/skill-doctor` | 显示哪些已加载的技能从没被用过、每个占了多少上下文，方便你决定关掉哪些。报告会打开在 `/plugin` 管理器的 **Stats** 标签页里；在非交互 `-p` 模式下则以文本打印。通过远程控制时它会回复"Skill usage reports are not available on this connection."——请在承载会话的机器上的终端里运行（需要 v2.1.252+） |
| `/skills` | 列出可用技能 |
| `/stats` | `/usage` 的输入快捷别名——打开统计标签页（每日用量、会话数、连续使用天数）（v2.1.118+） |
| `/stickers` | 查看 Claude Code 贴纸的库存情况 |
| `/status` | 显示版本、模型、账号，以及一行 `Session kind`，取值为 `background job · attached`、`background job · unattended` 或 `interactive`（该行 v2.1.221 新增）。Claude 回复时也能打开 |
| `/statusline` | 配置状态栏 |
| `/tasks` | 列出/管理后台任务。v2.1.319 起有一行 **Earlier in this session**，列出已完成的子代理，这样即使它们已从列表消失、甚至你重启过后，也能重新打开并给它发消息 |
| `/team-onboarding` | 根据你过去 30 天的 Claude Code 会话、命令和 MCP 使用记录，生成一份新人上手指南（v2.1.101 新增） |
| `/teleport` | 在当前终端里恢复一个 Claude Code 网页版会话；会打开一个网页会话选择器（别名：`/tp`）。需要 claude.ai 订阅 |
| `/terminal-setup` | 配置终端快捷键 |
| `/theme` | 打开主题选择器 / 管理自定义主题（v2.1.118）。自定义主题通过 `~/.claude/themes/<name>.json` 里的 JSON 定义 |
| `/tui [default\|fullscreen]` | 设置终端 UI 渲染器（`fullscreen` 无闪烁），并重启进入；光敲 `/tui` 会打印当前渲染器（v2.1.110 新增） |
| `/ultrareview` | 全面的云端多代理代码审查（v2.1.111 新增）。现在推荐的调用方式是 `/code-review ultra`；`/ultrareview` 保留为别名。Pro、Max 和 Ultra 用户有 3 次免费额度，之后需要用量积分 |
| `/upgrade` | 打开更高套餐的升级页面 |
| `/usage` | 官方使用情况仪表盘（v2.1.118）——把套餐用量上限、速率限制、费用和每日会话统计合在一处。`/cost` 和 `/stats` 是打开特定标签页的输入快捷别名。会就最大努力档位、工作流、常驻上下文和超大工具结果给出警告（v2.1.299）；v2.1.305 起每条警告都是一行修复建议，按 `f` 就能应用 Claude Code 能自动改的那些 |
| `/voice` | 开关按键说话式语音输入 |
| `/workflows` | 查看运行中和已完成的动态工作流（v2.1.154 新增）。详见[动态工作流](../09-advanced-features/README.md#dynamic-workflows) |
> **为什么 `/cd` 很重要**：以前切换目录会丢掉缓存热度（让下一轮变慢、变贵）；`/cd` 在切换时能保住提示词缓存。
### 自带技能（Bundled Skills）
这些技能随 Claude Code 一起发布，用起来和斜杠命令一样：
| 技能 | 用途 |
|-------|---------|
| `/batch <instruction>` | 用 worktree 编排大规模并行改动 |
| `/claude-api` | 加载针对你项目所用语言的 Claude API 参考。子命令包括 `api-version`（把代码迁移到更新的 API 版本，v2.1.307+）、`managed-agents-secure`（审计 Managed Agent 的设置，v2.1.304+）和 `latency-optimize`（找出 Claude API 代码里让人干等的地方，并对照你的评测尝试更快的配置，v2.1.319+） |
| `/dataviz` | 图表和仪表盘设计指导，附带一个可运行的颜色调色板校验器（v2.1.198） |
| `/debug [description]` | 开启调试日志 |
| `/design [description]` | 创建一个**设计画布**——一份多画板的视觉设计（UI 原型、页面流程、落地页、海报），以 artifact 形式发布，靠可视化打磨而不是写代码。布局需要反复调整时，用它比手写 HTML 更合适。需要 v2.1.265+、支持 artifact 的会话，以及带 Design 模板的账号；Bedrock、Vertex、Foundry 或 AWS 上的 Claude Platform 不可用。独立的 Claude Design（claude.ai/design）将于 2026 年 12 月 14 日关闭。`/design consent` 和 `/design revoke` 用于授予或撤回 Claude 对 Claude Design 的访问权限；当 Claude 让你运行 `/design consent` 时，请你在提示处亲手敲这条命令 |
| `/loop [interval] [prompt]` | 按时间间隔反复运行某个提示 |
| `/code-review [low\|medium\|high\|xhigh\|max\|ultra] [--fix] [--comment] [--max-findings n\|all\|default] [pr#\|branch\|path]` | 审查当前 diff——或你传入的 PR 号、分支或路径——专找正确性 bug。传 `--fix` 应用修复建议，传 `--comment` 以 GitHub PR 内联评论形式发布，传 `ultra` 走深度云端审查；对 `github.com` 的 PR 目标用 `ultra` 时，`--post` 会预选把发现发布到 PR。不写努力档位时，沿用你上次输入的档位（v2.1.223）。它曾在 v2.1.147 吸收了 `/simplify`，但 `/simplify` 在 v2.1.154 又作为独立命令回归。传 `--max-findings <n>\|all` 可以多报或少报发现；这个选择会一直沿用，直到你传 `--max-findings default`（v2.1.288） |
| `/simplify` | 跑一次只做清理的审查（复用 / 简化 / 效率 / 抽象层级）并直接应用修复；它**不找 bug**——找 bug 用 `/code-review`。它曾在 v2.1.152 短暂成为 `/code-review --fix` 的别名，v2.1.154 起变为只做清理 |
### 已弃用的命令
| 命令 | 状态 |
|---------|--------|
| `/pr-comments` | v2.1.91 移除——想看 PR 评论直接跟 Claude 说 |
| `/vim` | v2.1.92 移除——去 /config → 编辑器模式设置 |
### 近期变化
- `/fork` 和 `/subtask` 在 **v2.1.212** 互换了职责。现在 `/fork` 把对话复制成一个独立的后台会话；它以前那种"派生子代理"的行为挪到了新的 `/subtask` 命令上。历史小剧场：`/fork` 从 v2.1.77 到 v2.1.161 是 `/branch` 的别名；从 v2.1.161 到 v2.1.211 它启动的是派生子代理（也就是现在 `/subtask` 干的事）。关闭代理视图时，`/subtask` 不可用，`/fork` 则保留派生子代理的行为
- `/resume`（不带参数）会打开历史会话选择器——包括那些已从可见列表移除的——并以后台会话方式恢复选中的那个（v2.1.212）
- 对正在后台运行的会话使用 `/resume` 和 `claude --resume`，会直接打开那个会话而不是拒绝；`claude --resume <id> "prompt"` 会把提示作为它的下一轮发过去（v2.1.285）
- `/output-style` 曾在 v2.1.73 弃用、v2.1.91 移除，然后在 **v2.1.269 重新加回**——v2.1.278 起它又是活命令了，而且在无头和远程控制会话里都能用。输出风格也依然可以通过 `/config` → 输出风格或 `outputStyle` 设置项使用；内置风格有 Default、Proactive、Explanatory、Learning 和 Concise（v2.1.237 新增）
- `/review` 成了 `/code-review` 的完整别名——目标、努力档位、参数全一样（v2.1.223）。历史：它最早在 v2.1.186 挂到 `/code-review medium` 引擎上，但当时还只能审 PR
- 新增 `/effort` 命令；`max` 档位在 Opus 4.6+ 上可用（最初仅限 Opus 4.6）
- 新增 `/voice` 命令，支持按键说话式语音输入
- 新增 `/schedule` 命令，用于创建/管理定时任务
- 新增 `/color` 命令，自定义输入条颜色
- `/pr-comments` 在 v2.1.91 移除——想看 PR 评论直接问 Claude
- `/vim` 在 v2.1.92 移除——改用 /config → 编辑器模式
- `/ultraplan` 在 v2.1.222 移除——改用计划模式
- 新增 `/powerup`，提供互动式功能课程
- 新增 `/sandbox`，切换沙箱模式
- `/model` 选择器现在显示人类可读的名称（比如 "Sonnet 4.6"），不再显示原始模型 ID
- `/resume` 支持 `/continue` 别名
- MCP 提示词可以作为 `/mcp__<server>__<prompt>` 命令使用（见 [MCP 提示词作为命令](#mcp-prompts-as-commands)）
- 新增 `/team-onboarding`，自动生成新人上手指南（v2.1.101）
- 新增 `/tui` 命令，提供无闪烁的全屏 TUI 渲染（v2.1.110）
- 新增 `/focus` 命令切换专注视图；`Ctrl+O` 现在只切换详细记录（v2.1.110）
- 新增 `/recap` 命令，手动触发会话上下文回顾（v2.1.108）
- 新增 `/undo` 作为 `/rewind` 的别名（v2.1.108）；它仍是 `/rewind` 的别名，和 `/checkpoint` 并列
- 新增 `/proactive` 作为 `/loop` 的别名（v2.1.105）
- `/effort` 增加了方向键滑块，并在 `high` 和 `max` 之间新增 `xhigh` 档；Opus 4.7 套餐默认档位升到 `xhigh`（v2.1.111）。Opus 4.8 默认 `high`（v2.1.154）；Opus 5 也默认 `high`（v2.1.219）
- 新增 `/ultrareview`，全面云端多代理代码审查（v2.1.111）
- 新增 `/fewer-permission-prompts`，分析 Bash/MCP 工具调用并通过 `.claude/settings.json` 里的允许清单减少权限弹窗（v2.1.111）
- Auto 模式对 Opus 4.7 上的 Max 订阅者不再需要 `--enable-auto-mode` 标志（v2.1.112）
- 新增 `/goal`——会话级完成条件，Claude 跨轮次朝目标推进；实时浮层显示已用时间、轮数和 token 用量（v2.1.139）
- 新增 `/scroll-speed`——实时调整 TUI 实时预览面板的滚轮速度；按机器持久保存（v2.1.139）
- 新增 `/reload-skills`——不重启会话就重新扫描技能目录（v2.1.152）
- `/model` 现在会把选中的模型保存为新会话默认值；按 `s` 只对当前会话生效（快捷键 `modelPicker:setAsDefault` → `modelPicker:thisSessionOnly`）（v2.1.153）
- 新增 `/workflows`——查看运行中和已完成的动态工作流（v2.1.154）
- `/simplify` 作为独立的清理型审查命令回归（复用 / 简化 / 效率 / 抽象层级），和 `/code-review` 的找 bug 职责分开（v2.1.154）
- `/status` 新增 `Session kind` 行，区分后台附加任务、后台无人值守任务和交互式会话（v2.1.221）
- 插件安装现在在安全的情况下立即激活；只有安装摘要要求时才需要 `/reload-plugins`（v2.1.221）
- `/ultraplan` 移除——改用计划模式（v2.1.222）
- `/code-review` 和 `/review` 省略档位时会记住你上次输入的档位（v2.1.223）
- `/code-review ultra` 成为云端多代理审查的推荐入口；`/ultrareview` 保留为别名（v2.1.223）
- `/code-review` 在 `high`、`xhigh` 和 `max` 档位下现在像其他档位一样在后台代理里运行（v2.1.232）
- 建议你创建自定义子代理的启动提示，以及 `/powerup` 导览里的对应提醒，都被移除了（v2.1.232）
- `/permissions` 现在可以在 Claude 干活时打开——规则修改对当前轮剩余部分生效（v2.1.234）
- `/add-dir <path>` 现在可以在 Claude 干活时使用；`/add-dir`、`/autocompact`、`/theme`、`/help`、`/config` 和 `/advisor` 的对话框在全屏 TUI 下可以在回合中**直接弹出**，不用排队等 Claude 回完（`/bug` 早就支持了，从 v2.1.232 起）（v2.1.234）
### `/goal` —— 会话级完成条件
> **v2.1.139 新增**

用 `/goal` 给当前会话注册一个完成条件。Claude 会跨轮次朝它推进，浮层面板会显示已用时间、轮数和 token 用量。用 `/goal clear` 清除。交互模式、`claude -p` 和远程控制都支持。
```
User: /goal 把支付服务从 REST 迁移到 gRPC，并让集成测试全部通过。
Claude: 目标已登记。在清除之前我会一直朝这个目标推进。
[Goal 面板: ⏱ 0s · turns 0 · tokens 0]
User: 先列出所有 REST 端点
Claude: [开始干活，面板实时更新]
```
**对卡住的后台任务做检查（v2.1.234）**：目标激活期间，如果某个后台任务超过 30 分钟毫无进展，Claude 会主动发个状态更新，而不是默默干等。可以用环境变量 `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` 调整阈值（单位：分钟），设为 `0` 则完全关闭检查。
### `/team-onboarding` —— 新人上手指南
> **v2.1.101 新增**

用 `/team-onboarding` 根据项目本地的 Claude Code 使用情况生成新人上手指南。Claude 会分析你过去 30 天的会话、命令和 MCP 服务器使用记录，产出一份帮助新同事快速上手的入职指南。对 Team 和企业版的 claude.ai 订阅者，还会返回一个分享链接，队友可以直接在 Claude Code 里打开。
它是内置命令——什么都不用装。

**用法：**
```bash
claude /team-onboarding
```
生成的指南主要基于：
- 你近期会话中反复出现的工作流
- 你最常运行的命令
- 你使用的 [MCP 服务器](../05-mcp/README.md)

**可用性**：随 Claude Code v2.1.101（2026 年 4 月 11 日）发布。
## 自定义命令（现已成为技能）
自定义斜杠命令已经**合并进技能体系**。两种方式都会生成可以用 `/命令名` 调用的命令：
| 方式 | 位置 | 状态 |
|----------|----------|--------|
| **技能（推荐）** | `.claude/skills/<name>/SKILL.md` | 当前标准做法 |
| **旧版命令** | `.claude/commands/<name>.md` | 仍然可用 |
如果技能和旧命令重名，**技能优先**。比如同时存在 `.claude/commands/review.md` 和 `.claude/skills/review/SKILL.md` 时，用的是技能版本。
### 迁移路径
你现有的 `.claude/commands/` 文件不用改也能继续用。想迁移到技能的话：
**之前（命令）：**
```
.claude/commands/optimize.md
```
**之后（技能）：**
```
.claude/skills/optimize/SKILL.md
```
### 为什么要用技能？
技能比旧版命令多了不少好东西：
- **目录结构**：可以打包脚本、模板和参考文件
- **自动调用**：Claude 可以在相关时自动触发技能
- **调用控制**：可以选择让用户调、Claude 调，或两者都行
- **子代理执行**：用 `context: fork` 在隔离的上下文里跑技能
- **渐进式加载**：只在需要时才加载额外文件
### 把自定义命令做成技能
创建一个带 `SKILL.md` 文件的目录：
```bash
mkdir -p .claude/skills/my-command
```
**文件内容：** `.claude/skills/my-command/SKILL.md`
```yaml
---
name: my-command
description: 这个命令干什么、什么时候用
---
# 我的命令
这个命令被调用时，Claude 按下面的步骤来。
1. 第一步
2. 第二步
3. 第三步
```
### Frontmatter 字段参考
| 字段 | 用途 | 默认值 |
|-------|---------|---------|
| `name` | 命令名（变成 `/name`） | 目录名 |
| `description` | 简要描述（帮 Claude 判断什么时候用） | 第一行非空内容 |
| `argument-hint` | 预期参数，用于自动补全 | 无 |
| `allowed-tools` | 命令可以不经许可使用的工具 | 继承 |
| `model` | 指定使用的模型 | 继承 |
| `disable-model-invocation` | 设为 `true` 则只能用户手动调用（Claude 不能自动调） | `false` |
| `user-invocable` | 设为 `false` 则不在 `/` 菜单里显示 | `true` |
| `context` | 设为 `fork` 则在隔离的子代理里运行 | 无 |
| `agent` | 使用 `context: fork` 时的代理类型 | `general-purpose` |
| `hooks` | 技能运行时注册的 hook（任意 hook 事件；它们在本会话剩余时间内保持生效） | 无 |
### 参数
命令可以接收参数：
**用 `$ARGUMENTS` 接收全部参数：**
```yaml
---
name: fix-issue
description: 按 issue 编号修复 GitHub issue
---
按照我们的编码规范修复 issue #$ARGUMENTS
```
用法：`/fix-issue 123` → `$ARGUMENTS` 变成 "123"
**用 `$0`、`$1` 等接收单个参数：**
```yaml
---
name: review-pr
description: 带优先级审查 PR
---
以 $1 的优先级审查 PR #$0
```
用法：`/review-pr 456 high` → `$0`="456"，`$1`="high"
`${CLAUDE_PROJECT_DIR}` 会解析为项目根目录的绝对路径（v2.1.196）。
### 用 Shell 命令注入动态上下文
在提示词之前用 `` !`command` `` 执行 bash 命令：
> **注意（v2.1.299）**：`UserPromptSubmit` hook 在命令展开之前运行，所以一个拦截提示词的 hook 也会阻止这些 `!` 命令执行。
```yaml
---
name: commit
description: 结合仓库上下文创建 git 提交
allowed-tools: Bash(git *)
---
## 上下文
- 当前 git 状态: !`git status`
- 当前 git diff: !`git diff HEAD`
- 当前分支: !`git branch --show-current`
- 最近提交: !`git log --oneline -5`
## 你的任务
根据上面的改动，创建一个 git 提交。
```
### 文件引用
用 `@` 引入文件内容：
```markdown
审查 @src/utils/helpers.js 里的实现
对比 @src/old-version.js 和 @src/new-version.js
```
## 插件命令
插件可以自带自定义命令：
```
/plugin-name:command-name
```
没有命名冲突时也可以直接写 `/command-name`。

**例子：**
```bash
/frontend-design:frontend-design
/commit-commands:commit
```
## MCP 提示词作为命令
MCP 服务器可以把提示词暴露成斜杠命令：
```
/mcp__<server-name>__<prompt-name> [arguments]
```
**例子：**
```bash
/mcp__github__list_prs
/mcp__github__pr_review 456
/mcp__jira__create_issue "Bug 标题" high
```
### MCP 权限语法
在权限设置里这样控制 MCP 服务器的访问：
- `mcp__github` —— 访问整个 GitHub MCP 服务器
- `mcp__github__*` —— 通配符访问该服务器的所有工具
- `mcp__github__get_issue` —— 只允许特定工具
> **v2.1.299+**：权限规则只作用于它点名的那个服务器——`mcp__github` 不再匹配名为 `github__x` 或 `github_` 的服务器。对规范化名字里含 `__` 的服务器，要写 `mcp__<完整规范化名字>__*`（子代理的 `tools:` 列表同理）。
## 命令架构
```mermaid
graph TD
    A["用户输入: /command-name"] --> B{"这是什么类型的命令?"}
    B -->|内置| C["执行内置命令"]
    B -->|技能| D["加载 SKILL.md"]
    B -->|插件| E["加载插件命令"]
    B -->|MCP| F["执行 MCP 提示词"]
    D --> G["解析 frontmatter"]
    G --> H["替换变量"]
    H --> I["执行 Shell 命令"]
    I --> J["发送给 Claude"]
    J --> K["返回结果"]
```
## 命令生命周期
```mermaid
sequenceDiagram
    participant User as 用户
    participant Claude as Claude Code
    participant FS as 文件系统
    participant CLI as Shell/Bash
    User->>Claude: 输入 /optimize
    Claude->>FS: 搜索 .claude/skills/ 和 .claude/commands/
    FS-->>Claude: 返回 optimize/SKILL.md
    Claude->>Claude: 解析 frontmatter
    Claude->>CLI: 执行 !`command` 替换
    CLI-->>Claude: 返回命令输出
    Claude->>Claude: 替换 $ARGUMENTS
    Claude->>User: 处理提示词
    Claude->>User: 返回结果
```
## 本目录提供的命令示例
下面这些示例命令既可以装成技能，也可以装成旧版命令。
### 1. `/optimize` —— 代码优化
分析代码里的性能问题、内存泄漏和优化空间。

**用法：**
```
/optimize [粘贴你的代码]
```
### 2. `/pr` —— 准备 Pull Request
带你走一遍 PR 准备清单，包括 lint、测试和提交格式。

**用法：**
```
/pr
```
**截图：** ![/pr](pr-slash-command.png)
### 3. `/generate-api-docs` —— API 文档生成器
从源码生成完整的 API 文档。

**用法：**
```
/generate-api-docs
```
### 4. `/commit` —— 带上下文的 Git 提交
结合仓库的动态上下文创建 git 提交。

**用法：**
```
/commit [可选的提交信息]
```
### 5. `/push-all` —— 暂存、提交并推送
暂存所有改动、创建提交并推送到远程，还带安全检查。

**用法：**
```
/push-all
```
**安全检查项：**
- 密钥：`.env*`、`*.key`、`*.pem`、`credentials.json`
- API Key：区分真实密钥和占位符
- 大文件：超过 `10MB` 且未使用 Git LFS
- 构建产物：`node_modules/`、`dist/`、`__pycache__/`
### 6. `/doc-refactor` —— 文档重构
重新组织项目文档，让它更清晰、更好读。

**用法：**
```
/doc-refactor
```
### 7. `/setup-ci-cd` —— CI/CD 流水线搭建
实现 pre-commit 钩子和 GitHub Actions 来保障质量。

**用法：**
```
/setup-ci-cd
```
### 8. `/unit-test-expand` —— 测试覆盖率扩展
针对没覆盖到的分支和边界情况，提高测试覆盖率。

**用法：**
```
/unit-test-expand
```
## 安装
### 装成技能（推荐）
复制到你的技能目录：
```bash
# 创建技能目录
mkdir -p .claude/skills
# 把每个命令文件装成一个技能目录
for cmd in optimize pr commit; do
  mkdir -p .claude/skills/$cmd
  cp 01-slash-commands/$cmd.md .claude/skills/$cmd/SKILL.md
done
```
### 装成旧版命令
复制到命令目录：
```bash
# 项目级（团队共用）
mkdir -p .claude/commands
cp 01-slash-commands/*.md .claude/commands/ && rm .claude/commands/README.md
# 个人使用
mkdir -p ~/.claude/commands
cp 01-slash-commands/*.md ~/.claude/commands/ && rm ~/.claude/commands/README.md
```
## 创建你自己的命令
### 技能模板（推荐）
创建 `.claude/skills/my-command/SKILL.md`：
```yaml
---
name: my-command
description: 这个命令干什么。当 [触发条件] 时使用。
argument-hint: [optional-args]
allowed-tools: Bash(npm *), Read, Grep
---
# 命令标题
## 上下文
- 当前分支: !`git branch --show-current`
- 相关文件: @package.json
## 指令
1. 第一步
2. 使用参数的第二步: $ARGUMENTS
3. 第三步
## 输出格式
- 回复怎么组织
- 需要包含哪些内容
```
### 仅限用户的命令（不允许 Claude 自动调用）
对于有副作用、不该让 Claude 自动触发的命令：
```yaml
---
name: deploy
description: 部署到生产环境
disable-model-invocation: true
allowed-tools: Bash(npm *), Bash(git *)
---
把应用部署到生产环境：
1. 跑测试
2. 构建应用
3. 推送到部署目标
4. 验证部署结果
```
## 最佳实践
| 应该做 | 不该做 |
|------|---------|
| 用清晰、动作导向的命名 | 别为一次性任务创建命令 |
| 在 `description` 里写清触发条件 | 别把复杂逻辑塞进命令里 |
| 让每个命令专注单一任务 | 别硬编码敏感信息 |
| 有副作用的命令用 `disable-model-invocation` | 别省略 description 字段 |
| 用 `!` 前缀注入动态上下文 | 别假设 Claude 已经知道当前状态 |
| 把相关文件整理进技能目录 | 别把所有东西塞一个文件 |
## 常见问题排查
### 找不到命令
**解决办法：**
- 确认文件在 `.claude/skills/<name>/SKILL.md` 或 `.claude/commands/<name>.md`
- 检查 frontmatter 里的 `name` 字段是否和预期的命令名一致
- 重启 Claude Code 会话
- 运行 `/help` 看看有哪些可用命令
### 命令没按预期执行
**解决办法：**
- 写更具体的指令
- 在技能文件里加示例
- 如果用了 bash 命令，检查 `allowed-tools`
- 先用简单的输入测试
### 技能和命令重名冲突
如果重名，**技能优先**。删掉一个或者改名。
## 相关指南
- **[技能](../03-skills/)** —— 技能的完整参考（可自动调用的能力）
- **[记忆](../02-memory/)** —— 用 CLAUDE.md 实现持久上下文
- **[子代理](../04-subagents/)** —— 委派出去的 AI 代理
- **[插件](../07-plugins/)** —— 打包好的命令合集
- **[钩子](../06-hooks/)** —— 事件驱动的自动化
## 其他资源
- [官方交互模式文档](https://code.claude.com/docs/en/interactive-mode) —— 内置命令参考
- [官方技能文档](https://code.claude.com/docs/en/skills) —— 技能完整参考
- [CLI 参考](https://code.claude.com/docs/en/cli-reference) —— 命令行选项
---
**最后更新**：2026 年 11 月 14 日
**Claude Code 版本**：2.1.325
**信息来源**：
- https://code.claude.com/docs/en/output-styles
- https://code.claude.com/docs/en/skills
- https://code.claude.com/docs/en/slash-commands
- https://code.claude.com/docs/en/interactive-mode
- https://code.claude.com/docs/en/interactive-mode#review-changes-with-diff
- https://code.claude.com/docs/en/changelog
- https://code.claude.com/docs/en/commands
- https://code.claude.com/docs/en/whats-new/2026-w34
- https://code.claude.com/docs/en/model-config
- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- https://github.com/anthropics/claude-code/releases/tag/v2.1.139
- https://github.com/anthropics/claude-code/releases/tag/v2.1.144
- https://github.com/anthropics/claude-code/releases/tag/v2.1.152
- https://github.com/anthropics/claude-code/releases/tag/v2.1.153
- https://github.com/anthropics/claude-code/releases/tag/v2.1.154
- https://github.com/anthropics/claude-code/releases/tag/v2.1.281
- https://code.claude.com/docs/en/fast-mode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.283
- https://code.claude.com/docs/en/workflows#let-claude-decide-with-ultracode
- https://github.com/anthropics/claude-code/releases/tag/v2.1.285
- https://code.claude.com/docs/en/hooks#hooks-in-skills-and-agents
- https://code.claude.com/docs/en/permissions#mcp
- https://code.claude.com/docs/en/changelog#2-1-299
- https://code.claude.com/docs/en/hooks#hook-lifecycle
- https://code.claude.com/docs/en/fullscreen
- https://support.claude.com/en/articles/17440474-migrate-from-standalone-claude-design-to-claude
- https://code.claude.com/docs/en/changelog#2-1-304
- https://code.claude.com/docs/en/commands#all-commands
- https://code.claude.com/docs/en/context-window#what-survives-compaction
- https://code.claude.com/docs/en/changelog#2-1-305
- https://code.claude.com/docs/en/changelog#2-1-307
- https://code.claude.com/docs/en/skills#work-on-claude-api-projects
- https://code.claude.com/docs/en/costs#apply-recommendations-with-the-fix-shortcut
- https://code.claude.com/docs/en/skills#check-your-setup-with-/doctor
- https://code.claude.com/docs/en/routines#where-the-name-routines-still-appears
- https://code.claude.com/docs/en/artifacts#find-an-artifact-again
- https://code.claude.com/docs/en/auto-mode-config#generate-environment-entries-with-auto-mode-setup
- https://code.claude.com/docs/en/feature-availability#ultra-plan
- https://code.claude.com/docs/en/changelog#2-1-316
- https://code.claude.com/docs/en/model-config#when-a-new-effort-level-starts
- https://code.claude.com/docs/en/changelog#2-1-321
- https://code.claude.com/docs/en/changelog#2-1-319
- https://code.claude.com/docs/en/vs-code#run-cli-in-vs-code
- https://code.claude.com/docs/en/changelog#2-1-318
**兼容模型**：Claude Fable 5.2、Claude Fable 5.1、Claude Fable 5、Claude Opus 5.5、Claude Opus 5、Claude Sonnet 5.5、Claude Sonnet 5、Claude Sonnet 4.6、Claude Opus 4.8、Claude Haiku 5.5、Claude Haiku 4.5
*本文是 [Claude How To](../) 系列指南的一部分*