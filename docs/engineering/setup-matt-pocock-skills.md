## 它的功能

`setup-matt-pocock-skills` 回答关于一个仓库的三个问题：issue 存放在哪、triage 的标签叫什么、领域文档放在哪。它把答案记录成 `docs/agents/` 下的 markdown 文件。

这些文件是仓库之间唯一有差异的东西。技能本身在哪儿都一样。它们在运行时读 `docs/agents/issue-tracker.md`，照上面写的做。这就是整套技能不绑定 GitHub 的原因，也是你永远不需要为了换一个跟踪器去改技能文件的原因。用"把技能连到一个自定义 issue 跟踪器"来调用它，对任何你能用程序连上的系统都有效，技能一个字都不用改。

它是一个由提示词驱动的技能，不是确定性脚本。它读你的 `git remote`、`CLAUDE.md` 和 `GLOSSARY.md`，把它发现的提出来，等你确认之后才写任何东西。

## 什么时候用它

你输入 `/setup-matt-pocock-skills` 来调用；[代理](https://www.aihero.dev/ai-coding-dictionary/agent)不会主动使用它。它的元数据故意把它标成不可被模型调用，所以其他技能也不能替你触发它。

每个仓库用一次，在第一次使用任何其他工程技能之前。如果 [triage](https://aihero.dev/skills-triage)、[to-spec](https://aihero.dev/skills-to-spec)、[to-tickets](https://aihero.dev/skills-to-tickets) 或 [wayfinder](https://aihero.dev/skills-wayfinder) 开始猜你的 issue 放在哪，或者套用你的跟踪器里没有的标签，说明这个仓库还没做过设置。你可以在项目进行到一半的仓库里跑它。技能会读已有的内容，所以早先的工作不会丢。

## 前置条件

它往你运行它的仓库里写：

| 它写什么 | 写到哪 |
| --- | --- |
| `issue-tracker.md` | `docs/agents/` |
| `domain.md` | `docs/agents/` |
| `triage-labels.md` | `docs/agents/`，仅当 `triage` 技能已安装 |
| 一个 `## Agent skills` 区块 | `CLAUDE.md` 和 `AGENTS.md` 里已存在的那一个 |

这些全部作为 markdown 提交。没有用户级或全局模式。配置住在仓库里，所以每个仓库有自己的那份。

## 三个决定

它每一节都从推荐答案开始，探索阶段已经答出来的问题就跳过。多数运行只需要两次确认。

| 决定 | 它提议什么 | 什么时候问你 |
| --- | --- | --- |
| **issue 跟踪器** | 和你 `git remote` 匹配的那一个 | 总是问，因为这是唯一真正的选择 |
| **triage 标签** | 保留五个标准名（`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`） | 仅当 `triage` 技能已安装 |
| **领域文档** | 单上下文：根目录一个 `GLOSSARY.md` 加 `docs/adr/` | 仅当它发现多个限界上下文，那时它会提供一个多上下文的 `GLOSSARY-MAP.md` |

跟踪器选项：

| 选项 | issue 存放在哪 | 需要什么 |
| --- | --- | --- |
| **GitHub** | 仓库的 GitHub Issues | `gh` CLI |
| **GitLab** | 仓库的 GitLab Issues | `glab` CLI |
| **本地 markdown** | 本仓库 `.scratch/<feature>/` 下的文件 | 什么都不需要，连远程都不用 |
| **其他** | 你说的任何地方 | 你写一段话描述工作流 |

前三个以模板形式随技能发布，开箱即用。本地 markdown 是一个完整选项，不是退路。技能支持一个没有远程仓库的个人项目。一个提醒：用 GitHub 就别用本地 markdown。它们是互斥的，选一个。

"其他"也是完整选项。Jira、Linear、Azure DevOps 和 Beads 都是这么接进来的。你描述工作流，技能把你的原话记进 `docs/agents/issue-tracker.md`，下游技能照着这段话做。用户已经这么建成了不少东西：一个走 [MCP](https://www.aihero.dev/ai-coding-dictionary/mcp)（模型上下文协议，让代理连接外部工具和数据）的 Jira 变体、一个长得和 `gh` 一样的 Gitea CLI、一个手工搭的本地看板。

## 常见问题

**我必须用 GitHub 吗？**

不。GitHub、GitLab 和 `.scratch/` 下的本地 markdown 都随附现成模板，其他一切走"其他"这条路。这是被问得最多的问题，措辞大致是：*"hard locked to github"*、*"can I use GitLab / Jira"*、*"what about Azure DevOps"*。答案始终一样：选跟踪器的是 setup，不是技能。

**更新技能之后我需要重跑它吗？**

v1.1 之后的直接答案是需要。技能自己的收尾留言更宽松，它告诉你只有在换跟踪器或从头再来时才重跑。两种说法都有道理。种子模板在版本之间会变，所以旧版本产出的 `docs/agents/issue-tracker.md` 可能和现在读它的技能对不上。如果某个下游技能做的事和文档描述的不一样，重跑 setup。它很便宜。

**它写了 `CLAUDE.md`，但我用的是 Codex。**

这是已知缺口，还开着。文件选择规则是"`CLAUDE.md` 存在就编辑它，否则编辑 `AGENTS.md`"。它检查的是哪个文件存在，不是哪个 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)（运行代理的工具环境）在运行。在一个留着 Claude Code 时代 `CLAUDE.md` 的仓库里，技能把它的 `## Agent skills` 区块写进一个 Codex 从不读的文件。用户有两个绕法：手工把区块挪到 `AGENTS.md`，或者把 `AGENTS.md` 当作正本、让 `CLAUDE.md` 只留一行指向它。两个文件都不存在时，技能会问你要建哪个，而不是自己挑。这让一些期待它自己做决定的人困惑。

**它没有创建我的 triage 标签。**

它本来就不创建。`docs/agents/triage-labels.md` 是一份*映射*：它告诉 `/triage` 你的跟踪器里哪些字符串对应五个标准角色。它不会运行 `gh label create`。在一个全新的 GitHub 仓库上那些标签还不存在，用户不止一次把这件事报成缺陷。两个后果：

- 如果你的跟踪器已经在用标准名，这份映射就是一张恒等表，没有东西要配。那是预期的常见情况，不是缺失的步骤。
- 本技能也不创建 [wayfinder](https://aihero.dev/skills-wayfinder) 的 `wayfinder:map` 和 `wayfinder:<type>` 标签，而 `gh issue create --label <missing>` 会失败而不是创建标签。在 GitHub 仓库上第一次跑 wayfinder 之前，手工建好它们。

**我能在这里配置其他技能的行为吗（[盘问](https://www.aihero.dev/ai-coding-dictionary/grilling)节奏、问题格式、语气）？**

不能。它配置三样东西：跟踪器、标签、文档布局。用户要求把它做成个人偏好的存放处。回答是：技能保持有主见、不接受按用户配置。偏好写进你的 `CLAUDE.md`，作为普通指令，每个技能本来就都会读它。

**我能把配置放在 `~/.claude` 里，而不是提交到每个仓库吗？**

现在不能。一位在很多仓库里跑这套技能的用户有一个未关闭的请求，但不存在用户级模式。每个仓库带自己的 `docs/agents/`。

**用"一个技能来配置其他技能"，不奇怪吗？**

一条长期存在的抱怨说奇怪，原话是：*"用一个技能来设置其他技能，我觉得不对劲：那意味着 LLM 在配置它自己的技能。"* 这个取舍是真实的。没有 setup 这一步，每个碰 issue 的技能都得带一份自己的跟踪器说明。产出是你能读能改的 markdown，这限制了风险。你可以读它写的每个文件、手工修改。日常的小改动走那条路，不要再跑一遍。

## 正常工作的表现

- `docs/agents/issue-tracker.md` 和 `docs/agents/domain.md` 存在，装了 `triage` 的话 `triage-labels.md` 也存在。
- 你的 harness 会读的那个指令文件里出现一个 `## Agent skills` 小节，用一行摘要分别指向那些文件。
- 它提议的跟踪器和你用的远程匹配，标签字符串和你跟踪器里存在的标签匹配。
- 之后，`/to-tickets` 发布时不再问你 issue 放在哪，`/triage` 套用标签而不是发明标签。
- 技能文件本身没有任何变化。如果 setup 改了一个 `SKILL.md`，说明出了问题。

## 它在体系中的位置

`setup-matt-pocock-skills` 是工程流程的**一次性设置**，是其他一切默认存在的前提，不是链条里的一步。它的邻居就是读它产出的那些技能：[triage](https://aihero.dev/skills-triage)，套用这里写下的标签词汇；[to-spec](https://aihero.dev/skills-to-spec) 和 [to-tickets](https://aihero.dev/skills-to-tickets)，往这里点名的跟踪器发布内容；[wayfinder](https://aihero.dev/skills-wayfinder)，读同一份跟踪器文件的 "Wayfinding operations" 一节，学会地图和子[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)怎么存。[domain-modeling](https://aihero.dev/skills-domain-modeling) 之后会往 setup 记录的领域文档布局里填内容。它只在你定下一个词或一个决定时才创建 `GLOSSARY.md` 和 ADR，所以设置完之后仓库里没有领域文档是正常的。下一步该用哪个技能，[ask-matt](https://aihero.dev/skills-ask-matt) 在整套技能之上做路由。
