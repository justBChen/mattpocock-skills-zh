## 它的功能

`code-review` 评审一份差异：你的工作区与你指定的固定点（一个提交、一个分支、一个标签、`main`、`HEAD~5`）之间的全部改动。它沿两个维度看这份差异。**标准维度**问代码是否遵循本仓库的写法；**规格维度**问代码是否做到了源头 issue 或[规格](https://www.aihero.dev/ai-coding-dictionary/spec)要求的事。两个维度各跑在一个[子代理](https://www.aihero.dev/ai-coding-dictionary/subagent)里，互相看不到对方的推理过程。

这个技能从不把两个维度的结果合并或重排。报告收尾时给的是"每个维度各自最严重的问题"，它拒绝在两个维度之间评出唯一的冠军。一个改动完全可以通过一个维度、栽在另一个维度上：代码遵循了全部约定但实现错了东西，标准维度通过、规格维度不通过；代码精确做到了[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)要求但破坏了仓库约定，结果反过来。把结论混在一起，通过的那个维度就会掩盖不通过的那个。

## 什么时候用它

输入 `/code-review`，或者当你要求评审一个分支、一个 PR、进行中的工作、任何"从 X 以来"的改动时，代理会自动使用它。

| 你的处境 | 该用 |
| --- | --- |
| 差异已经存在，你想知道它做得对不对、而且做的是不是对的事 | `code-review` |
| 你想在差异里找缺陷：空值路径、竞态、差一错误 | Claude Code 自带的评审功能，不是这个技能（见下文的命名冲突） |
| 什么都还没写，想按测试先行的方式写 | [tdd](https://aihero.dev/skills-tdd) |
| 一整份规格需要构建，评审也包含在内 | [implement](https://aihero.dev/skills-implement)，它会自己调用本技能 |
| 跑偏的是整个代码库，不是某一份差异 | [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) |
| 有东西坏了，你不知道为什么 | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |

固定点必须由你给出。你不给，技能会开口要，不会猜。派出任何子代理之前，它先检查引用能解析、差异非空，所以分支名打错会当面报错，而不是拖到两个子代理内部才失败。

## 前置条件

标准维度什么都不需要。它读仓库自己写下的文档（`CODING_STANDARDS.md`、`CONTRIBUTING.md` 之类）；仓库什么都没写，它就退回内置基线。

规格维度需要有一份找得到的规格。它按这个顺序找：

1. 提交信息里的 issue 引用（`#123`、`Closes #45`、GitLab 的 `!67`），通过跟踪器文档去取。
2. 你作为参数传入的路径。
3. `docs/`、`specs/` 或 `.scratch/` 下与分支名或功能名匹配的规格文件。
4. 问你。

第 1 步依赖跟踪器文档，那份文档由 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 写出。没有它也不要紧，只要你手动递一个路径，规格维度照样能跑。完全找不到规格时，技能跳过规格子代理，报告里如实写"无可用规格"，不会编造需求。

## 两个维度

| | 标准维度 | 规格维度 |
| --- | --- | --- |
| 问题 | 做得对不对？ | 做的是不是对的事？ |
| 读什么 | 仓库写下的标准，加上坏味道基线 | 源头 issue 或规格 |
| 报告什么 | 违反成文规定的问题（可以是硬性的），以及坏味道（永远是判断题） | 缺失或不完整的需求、范围蔓延、实现错了的需求 |
| 每条发现都引用 | 标准文件和具体规则，或者点名的坏味道加对应代码块 | 规格的具体行文 |

这样设计是为了避开一种通用评审技能：它不了解你仓库的标准，会把你代码库里故意为之的写法标成问题，又会漏掉你代码库依赖的不变量。所以在标准维度上，仓库自己的文档是[第一手来源](https://www.aihero.dev/ai-coding-dictionary/primary-source)，**仓库永远拥有最高优先级**。

**坏味道基线**排在仓库标准之下，内容是 Fowler 的《重构》第 3 章里的十二种代码坏味道：Mysterious Name、Duplicated Code、Feature Envy、Data Clumps、Primitive Obsession、Repeated Switches、Shotgun Surgery、Divergent Change、Speculative Generality、Message Chains、Middle Man、Refused Bequest。每一种都只是一个带标签的启发式判断（"疑似 Feature Envy"），永远不算硬性违规。每一种都写清了这个坏味道是什么、怎么修，所以每条发现都附带修法，不是只有抱怨。两个维度都会跳过你的 linter（静态检查工具）已经强制的内容。

## 常见问题

**它和 Claude Code 自带的 `/code-review` 冲突了，怎么办？**

这是本技能被报告最多的问题，而且没修。Claude Code 自带一个 `/code-review`，干的活不一样：自带的那个在差异里找缺陷，这个检查规格符合度和仓库标准。装上本技能库后，两者必有一个生效，生效的是哪个取决于你怎么装：

- **插件市场安装。** 每个技能都带 `mattpocock-skills:` 前缀，自带的那个反而很难用不带前缀的名字调到。
- **普通技能安装。** 本地文件生效，本技能遮住自带的。

推荐答案是关掉 Claude Code 的内置技能：在 `~/.claude/settings.json` 里设置 `"disableBundledSkills": true`。这一下能省下大量[上下文](https://www.aihero.dev/ai-coding-dictionary/context)，冲突也不再要紧，按名字调用 `code-review` 的技能（[implement](https://aihero.dev/skills-implement)、[implement-spec](https://aihero.dev/skills-implement-spec)）都能调到本技能。遮挡这件事本身可以说是一个 Claude Code [harness](https://www.aihero.dev/ai-coding-dictionary/harness)（运行代理的工具环境）缺陷：技能作者本该可以自由命名。所以另一个答案是给本地副本改名。注意 `npx skills update` 会撤销你对 frontmatter（文件头部的 YAML 配置区）的修改，也会把改过的目录名改回去。用户报告过一个能长期撑住的办法：把技能复制成一个新名字，并把 `code-review` 从受管理的技能集里去掉。复制时记下你基于的那个提交，方便以后手工同步。

**它的子代理反复调用 `/code-review`，派出更多代理。**

这是已知的未修复缺陷，多个人在不止一种 harness 里复现过。标准和规格两个维度的提示词都没禁止再委派，所以子代理能再次找到这个技能、再次扇出，有一份报告里的代理数量超过了 50 个。人们在分支副本上采用的修法，是在两个子代理的任务说明末尾各加一行："不要调用 `/code-review`，也不要派出更多代理：直接完成这次评审。"也有人选择在 harness 层面处理，让每个技能都继承这道防护。两种修法都还没进入正式发布的技能。无人值守跑它的时候，盯着代理数量。

**该在写代码的那个[会话](https://www.aihero.dev/ai-coding-dictionary/session)里跑它吗？**

优先开新会话。一位读者的说法是："同一份上下文自己评审自己不是评审，是带斜杠命令的确认偏误。"在写作会话里跑评审，代理的上下文里装着塑造这份代码的全部假设；独立评审者不会有那些假设。这也是有人要求 [implement](https://aihero.dev/skills-implement) 去掉内置评审步骤的原因：那个步骤恰恰是在刚写完差异的会话里跑评审的。想独立，就由你自己从干净会话调用 `/code-review`。

**每张工单之后跑，还是最后跑一次？**

两种都行，技能不替你决定。按工单跑，每份差异都够小，规格维度只对着一份明确的规格检查，这也是 `implement` 采用的模式。攒到分支末尾一起跑，能抓到工单之间的相互影响，那种影响按工单逐次评审是各自漏掉的。拿不准的话，按工单评审，最后再对着分支起点整体跑一遍。

**发现结果可信吗？**

不核对就不可信。子代理的输出是假设，不是证据。有一个团队报告说它找出了十几处破坏性改动，都是基于文字的评审漏掉的。技能只是把两份报告原样或轻度清理后拼起来，不会对着文件逐条复核，所以一条发现可能引错位置，也可能夸大影响。行动之前先读每条发现的引用。好在技能要求每条发现都带引用（一条标准规则、一个坏味道加代码块、或者一行规格），这正是发现结果可核查的原因。

**为什么每次跑都能找到新问题？**

每次修复都加入了要评审的新代码，而标准维度里判断题的那一半，每次跑出的结果都不一样。一位读者描述过这个循环："/code-review 和 /improve-code-architecture 每次都能找到新东西。我实现修复，重跑这些技能，如此往复。"这个循环没有收敛保证。把一次评审当成一份线索清单：对有规则引用支撑的那些采取行动，然后收手。别循环跑到它报干净为止，因为它永远不会报干净。

**它会评审我未提交的工作吗？**

会。它评审的是从与固定点的共同祖先以来的全部内容：提交、已暂存和未暂存的改动、还有 git 不忽略的新文件。工作区里无关的改动也会被一并评审，所以先把它们 stash（暂存收起）。

## 正常工作的表现

- 引用无效或差异为空时，它当场拒绝开工，一个子代理都不派。
- 报告以 `## Standards` 和 `## Spec` 两个独立区块送达，不是一份合并清单。
- 每条标准维度的发现都点名你仓库文件里的一条规则或十二种坏味道之一，并引用代码块；每条规格维度的发现都引用规格的一行。
- 收尾摘要给出每个维度各自最严重的问题，并拒绝评出总冠军。
- 没有可用规格时，规格区块如实说明，而不是列出它从代码里推断的需求。

## 它在体系中的位置

`code-review` 是构建链条靠尾部的评审步骤：`grill-with-docs → to-spec → to-tickets → implement → code-review → retro`。它也可以独立用于你指向的任何分支或 PR。

- [implement](https://aihero.dev/skills-implement) 是最近的邻居。它驱动构建，提交前把本技能当作自己的收尾评审来调用；[implement-spec](https://aihero.dev/skills-implement-spec) 对整条集成分支做同样的一次评审。
- [retro](https://aihero.dev/skills-retro) 在它之后运行，反过来调优它。一次会话显示评审漏掉了某类错误时，`retro` 会提出一条检查项或一条 `CODING_STANDARDS.md` 规则，供标准维度以后读取。
- [pr](https://aihero.dev/skills-pr) 在评审过的工作要提交上线时写拉取请求的正文。
- [to-spec](https://aihero.dev/skills-to-spec) 和 [to-tickets](https://aihero.dev/skills-to-tickets) 产出规格维度对照的那份文档，所以规格写得含糊，那个维度的结论就含糊。
- [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 是面向整个代码库的对应技能，因为本技能只看一份差异。

拿不准当前处境该用哪个技能时，[ask-matt](https://aihero.dev/skills-ask-matt) 在整套技能之上做路由。
