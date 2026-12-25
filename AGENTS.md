技能按分类目录存放在 `skills/` 下：

- `engineering/`：日常编码工作
- `productivity/`：日常的非编码流程工具
- `misc/`：保留但很少使用，不对外发布
- `in-progress/`：测试版：有意公开以收集反馈，但不随插件发布
- `deprecated/`：已不再使用

`engineering/` 或 `productivity/` 下的每个技能（即两个**正式发布**分类目录）都必须在顶层 `README.md` 里有一条记录，并且在 `.claude-plugin/plugin.json` 的 `skills` 数组里有一个条目（Claude Code 插件发布的正是这批正式发布的技能）。`misc/`、`in-progress/`、`deprecated/` 下的技能在这两处都不得出现。

安装命令一律从 [.agents/install-block.md](./.agents/install-block.md) 原样复制。`.claude-plugin/marketplace.json` 是本仓库自带的插件市场清单。除 Claude Code 之外的每个代理工具（agent，指加载并运行技能的 AI 工具，例如 Claude Code、Codex、Copilot）都从这个清单安装以获得自动更新，而 Claude Code 使用 `claude-plugins-official`。改动任一清单文件之后，运行 `claude plugin validate . --strict` 校验。原因记录在 [ADR 0002](./.agents/adr/0002-ship-as-a-claude-code-plugin.md)（ADR：架构决策记录）。

顶层 `README.md` 里的每个技能条目，都必须把技能名链接到对应的 `SKILL.md`。

每个分类目录都有一个 `README.md`，列出该目录下的全部技能并各配一行说明，技能名链接到对应的 `SKILL.md`。正式发布目录的 `README.md` 和顶层 `README.md` 把条目分成**用户调用**与**模型调用**两组；非正式发布目录（`misc/`、`in-progress/`）的 `README.md` 用一个平铺列表。

`engineering/` 和 `productivity/` 下的技能还有一个面向人的文档页，位于 `docs/<bucket>/<skill-name>.md`（docs 目录树与 `skills/` 下这两个分类目录一一对应）。发布后的 URL 一律是 `https://aihero.dev/skills-<skill-name>`，与所属分类无关：docs 路径只是仓库内部的组织方式。当你在 `engineering/` 或 `productivity/` 下新增技能、重命名技能或改变技能行为时，按 [.agents/writing-docs.md](./.agents/writing-docs.md) 创建或重新同步它的文档页。一个完成的文档页带有四个小节：**What it does**、**When to reach for it**、**Common questions**、**It's working if**。`writing-docs.md` 里有模板、小节顺序，以及去哪里搜集问题。非正式发布目录（`misc/`、`in-progress/`、`deprecated/`）下的技能**没有**文档页。唯一的例外是正式发布后被整个移除的技能：它的页面保留，并标记为已归档（见 `writing-docs.md`）。

每个 `SKILL.md` 要么是用户调用的（frontmatter 里设 `disable-model-invocation: true`，且 `agents/openai.yaml` 里设 `policy.allow_implicit_invocation: false`，只有人能触发），要么是模型调用的（模型或用户都能触发）。见 [.agents/invocation.md](./.agents/invocation.md)。

[`ask-matt`](./skills/engineering/ask-matt/SKILL.md) 是路由技能，记录了每个用户可用技能以及它们之间的关系。触发文档页重新同步的同一条规则也适用于它：每当你新增、重命名、移除某个用户可用技能，或改变它在各流程中的位置时，都要重读 `ask-matt` 的 `SKILL.md` 并更新它，让这张技能地图保持准确：一张漏掉新技能、或仍指向旧技能的路由地图就是在说假话。

要把除 `deprecated/` 和 `misc/` 之外的每个技能（重新）链接进本地宿主环境（harness，指加载技能的 AI 工具本地目录）的技能目录（`~/.claude/skills`、`~/.agents/skills`），运行 `scripts/link-skills.sh`。每个条目都是指向本仓库的符号链接，所以 `git pull` 之后已安装的技能自动保持最新；新增、移除或重命名技能后要重新运行这个脚本。

本仓库的全部书面文字（`SKILL.md` 文件、文档、`README.md`、`CHANGELOG.md`、ADR、变更集、代码注释）都禁止使用破折号。凡是想写破折号的句子，改用逗号、冒号、句号、括号或连词重写，按句子实际需要选择；绝不做机械的字符替换。

每个派发子代理（subagent，由技能派生出来独立干活的代理）的技能都写明：要用全新的上下文窗口启动子代理。有些宿主环境（比如 Codex）默认分叉父对话，而分叉会继承父对话的上下文，这正是子代理本来要摆脱的东西。

## 代理技能

### 分诊标签

标准角色名保持原样不译。见 `docs/agents/triage-labels.md`。判断 issue（问题单）时以 [`SCOPE.md`](./SCOPE.md) 为准。
