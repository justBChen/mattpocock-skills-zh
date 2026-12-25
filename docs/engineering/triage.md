## 它的功能

`triage` 逐个处理你项目跟踪器上的 issue。它让每一个 issue 走过一个由**分诊角色**（一个类别角色加一个状态角色）组成的小状态机。每个 issue 最终变成一份代理可接手的工作说明、一个给报告者的具体问题，或者一个记录了原因的已关闭 issue。

它只用于**不是你创建的** issue。也就是原始的缺陷报告、进来的功能请求，或者不打招呼就出现的外部拉取请求：从外部进入跟踪器、保持报告者留下的原始形状的工作。[to-tickets](https://aihero.dev/skills-to-tickets) 产出的[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)已经是代理可接手的状态，对它们跑 `triage` 是浪费功夫。规则很简单：`/triage` 只用于进来的 issue，不用于你自己创建的 issue。

它和手工打标签的区别在于：它先推荐、然后等。它把自己的类别判断、状态判断连同理由，加上它在代码库里的发现一起给你，你不发话它什么都不套用。

## 什么时候用它

你输入 `/triage`，然后用大白话说你想要什么。[代理](https://www.aihero.dev/ai-coding-dictionary/agent)不会主动使用它。例子："给我看需要我关注的东西"、"我们看看 #42"、"把 #42 移到 ready-for-agent"。

| 你手里有什么 | 该去哪 |
| --- | --- |
| 一个装满别人原始报告的跟踪器 | `/triage` |
| 你自己的一个粗想法，什么都没写 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 一场定好的对话要变成[规格](https://www.aihero.dev/ai-coding-dictionary/spec) | [to-spec](https://aihero.dev/skills-to-spec) |
| 一份规格要拆成代理可接手的工单 | [to-tickets](https://aihero.dev/skills-to-tickets) |
| 一个已确认、需要根因而不是标签的缺陷 | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |

## 前置条件

`triage` 读写你的 issue 跟踪器，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须先配好那个跟踪器和它的标签词汇。下面的角色名是**标准名**。你跟踪器里的标签字符串可以不同，映射由 setup 提供。如果你的跟踪器本来就一字不差地用标准名，你没有东西要映射、没有东西要设置。

跟踪器配置还决定外部拉取请求算不算一个请求入口、以及谁算外部。那个开关默认关着，setup 现在也不再问它。要把 PR 纳入范围，在 `docs/agents/issue-tracker.md` 里把它打开。

## 状态机

每个被分诊的条目最终恰好带一个类别角色和一个状态角色。类别有两个：`bug`（有东西坏了）和 `enhancement`（新功能或改进）。状态有五个：

| 状态 | 含义 |
| --- | --- |
| `needs-triage` | 需要你来评估。没打标签的 issue 通常先落在这里。 |
| `needs-info` | 在等报告者。对方回复后回到 `needs-triage`。 |
| `ready-for-agent` | 已完整定义，附一份代理工作说明。一个[离开工位](https://www.aihero.dev/ai-coding-dictionary/afk)的代理可以直接领走。 |
| `ready-for-human` | 同样的工作说明，外加代理为什么做不了：需要判断力、需要外部访问权限、需要手工测试。 |
| `wontfix` | 已关闭，原因有记录。 |

这就是全部词汇。"每个条目恰好一个状态角色"的规则让查询保持简单。这些状态也是本[技能](https://www.aihero.dev/ai-coding-dictionary/skill)被要求最多的区域。用户要过一个"已定义但被另一个 issue 阻塞"的状态、一个等待未来触发条件的 `deferred`（延后）状态、一个表示已实现的终态。这些一个都没发布。见下面的常见问题。

`wontfix` 有三种情况。区别很要紧，因为其中只有一种会写进知识库：

| 你为什么关它 | 会发生什么 |
| --- | --- |
| 已经实现了 | 一条评论指向该功能已经在哪。什么都不写进 `.out-of-scope/`，因为这是一个建成的功能，不是一个被拒绝的功能，往那里放文件会弄坏去重检查。 |
| 被拒绝的缺陷 | 礼貌地解释，然后关闭。 |
| 被拒绝的功能请求 | `.out-of-scope/` 里一个文件，从关闭评论里链接过去，然后关闭。 |

`.out-of-scope/` 每个被拒绝的**概念**一个 markdown 文件，不是每个 issue 一个。每个文件是一份简短的设计文档，不是一行数据库记录。它写清被拒绝的是什么、为什么被拒，并列出每一个提过它的 issue。`triage` 在评估任何东西之前先读完整个目录。它按概念匹配，不按关键词，所以 "night theme" 能匹配上 `dark-mode.md`。找到匹配时，它把旧决定摆给你看、问你现在还同不同意，而不是把那个请求从头再争一遍。

## 先核实，再写工作说明

任何[盘问](https://www.aihero.dev/ai-coding-dictionary/grilling)之前，`triage` 先核实说法站不站得住。对缺陷，它按报告者的步骤复现。对 PR，它检出那条分支、跑相关测试。然后它报告三种结果之一：

- 已确认，附代码路径。
- 复现失败。
- 细节少到没法尝试。这是最强的 `needs-info` 信号。

同一趟里，它还对着代码库跑两项检查。**冗余**检查问这个功能是不是已经实现了，搜索按领域概念进行，不按报告者的措辞。**先前拒绝**检查问 `.out-of-scope/` 是不是已经说过不。两项检查都很便宜，任何一项命中就产出一个 `wontfix`。

所有这些工作都是为了一份产物：**代理工作说明**（agent brief）。这是 issue 移到 `ready-for-agent` 时 `triage` 发布的那条结构化评论。`triage` 发布之后，工作说明就是契约，原始报告只是背景。工作说明追求**耐久**而不是精确，因为一个 issue 可能在 `ready-for-agent` 里一放几周，而代码一直在变。所以工作说明点名类型、签名和行为契约，从不写文件路径或行号。一个确认过的复现做出来的工作说明，比一个猜测做的强得多。

## PR 是一个附带代码的 issue

如果跟踪器把外部拉取请求当作一个请求入口，它们就走同一台状态机，同样的类别、状态和转移。状态套用在差异上。`ready-for-agent` 的意思是附了工作说明、代理该接手代码的下一步。`ready-for-human` 的意思是人可以合并它。PR 上的工作说明描述的是对现有差异还剩什么要做，不是从零构建这个东西。

发现环节只显示*外部* PR，因为协作者进行中的分支不是分诊工作。那个过滤只用于发现环节。你明确点名一个 PR 时，`triage` 照办，不管是谁写的。

## 常见问题

**我跑了 `/to-spec` 和 `/to-tickets`，现在那些工单在那儿放着没分诊。我要对它们跑 `/triage` 吗？**
不要。它们已经是代理可接手的状态。`to-tickets` 发布它们时就套用了 `ready-for-agent` 标签，所以无人值守的执行器不用再走一遍就能领走。碰到这个问题的用户跑完了规格流程，在产出上看到了 `needs-triage`，结果他的无人值守执行器把一切都忽略了。`triage` 是从外部进来的工作的入口。规格流程是你自己发起的工作的车道。两条车道在 `ready-for-agent` 汇合，不在更早的地方。

**既然有了 `to-spec`、`to-tickets`、`implement` 的流程，`triage` 还有意义吗？**
只有当你有进来的工作时才有。`triage` 比那条流程古老，干的是不同的活：它处理别人提交的报告。如果你跟踪器里的一切都来自你自己的规划，你很少会用它。如果你维护任何公开的东西，或者你的团队向你报缺陷，那就是这类工作开始的地方。主要用途是接受外部贡献者提 issue 的开源仓库。

**代理想套用 `ready-for-agent`，`gh` 说这个标签不存在。**
这是已知的未修复缺陷（[#616](https://github.com/mattpocock/skills/issues/616)）。`setup-matt-pocock-skills` 把标签词汇写进 `docs/agents/triage-labels.md`，但不在你的跟踪器里创建标签。用 `gh label create` 或跟踪器的界面，自己一次性建好五个状态标签和两个类别标签，这个报错就消失了。那个 issue 链接了一个社区修复分支，还没合并。

**五个状态不够用，被阻塞的、延后的、已实现的怎么办？**
这是本技能被提得最多的缺口。它以三种形式出现：

- 一个已完整定义、但在等另一个 issue 关闭的 issue（[#139](https://github.com/mattpocock/skills/issues/139)）。报告者说 `ready-for-agent` 在那里"技术上为真"但有误导性，代理领走它就卡住。
- 有意要做、但在等一个触发条件的未来工作，所以它还不可行动（[#297](https://github.com/mattpocock/skills/issues/297)）。
- 一个"已实现、待验证"的终态。没有它，无人值守的执行器会把完成的工单再排一遍队。

被阻塞那种情况被承认为真问题，但名字没定（`blocked` 还是 `paused`）。这些都没发布。绕开的办法是在类别旁边加一个仓库本地的额外标签。状态槽里于是放着一个准确的值，但技能不认识那个额外标签。一个社区分支走得更远，加了 `needs-slicing`、`tracking` 和工作量标签。那能用，但它属于那个分支，不属于本技能。

**这和 `/diagnosing-bugs` 有什么区别？**
这里的核实步骤故意做得浅。它回答"这是真的吗、大概住在哪里"，不找根因。如果一个缺陷几分钟内没法按报告者的步骤复现，用 `needs-info`，或者想现在就查它就用 [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs)。两个技能的文本目前都没提到对方。一位用户报告了这个缺口，还开着。

**我能把它指向我的整个积压队列让它跑吗？**
可以要求，但盯住它读了什么。"给我看需要关注的东西"那一趟是一次便宜的列表，用于*挑选*。你挑一个 issue，然后 `triage` 为那个 issue 收集完整[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。如果你一次对着二十个 issue 跑它，代理可能把那份便宜的列表当成唯一的证据，还不告诉你。列表返回 issue 正文但不返回评论。一位用户碰到的正是这个：三个 issue 已经有一条"已修复，建议关闭"的评论，结果三个都拿到了新的代理工作说明。批量跑的时候，明确说它必须读每个 issue 的评论。

**它能配 Linear，或者 GitHub Issues 之外的任何东西吗？**
能。跟踪器是配置，不是写死的假设。人们对着 Linear（通过 `linear` CLI）、GitLab 和 `.scratch/` 下的普通 markdown 文件跑它。一种常见分工是 Linear 管 issue 和规划、GitHub 管代码和 PR。写"issue 跟踪器"的技能于是对应 Linear，写"PR"的技能对应 GitHub。本地 markdown 跟踪器有一个未修复的模板缺陷：生成的文件里验收标准可能出现两次，一次在顶层、一次在代理工作说明里（[#200](https://github.com/mattpocock/skills/issues/200)）。

## 正常工作的表现

- 它碰过的每个条目最终恰好带一个类别角色和一个状态角色，从不是零个，也从不是两个互相冲突的状态。
- 它给你一个带理由的推荐，然后停下。它不会改完标签就走。
- 任何东西到达 `ready-for-agent` 之前，它复现过那个缺陷，或者检出并跑过那个 PR。
- 它写的工作说明点名类型和行为，不含文件路径、不含行号。
- 你六个月前拒绝过的一个请求回来时，它告诉你并引用旧的理由，而不是再分诊一遍。
- 它发布的每条评论都以 `> *This was generated by AI during triage.*` 开头。

## 它在体系中的位置

`triage` 是一个**入口**，不是主链里的一步。主流程从你自己产生的想法开始（盘问、规格、工单、实现、评审）。`triage` 是来自别人的工作的平行车道。两条车道终点相同：一个标着 `ready-for-agent`、带着工作说明的 issue。[implement](https://aihero.dev/skills-implement) 领取它的方式和领取一张 [to-tickets](https://aihero.dev/skills-to-tickets) 工单完全一样。当一个请求需要更多细节 `triage` 才能写工作说明时，`triage` 把 [grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling) 放在一起跑，一次一轮问题，所以你做决定的同时它就把决定记进 `GLOSSARY.md` 和 ADR。不确定自己在哪条车道时，[ask-matt](https://aihero.dev/skills-ask-matt) 为你路由。
