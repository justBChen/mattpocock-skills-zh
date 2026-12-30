## 它的功能

`to-tickets` 接过一个计划、一份[规格](https://www.aihero.dev/ai-coding-dictionary/spec)，或者你正在进行的这场对话，把它拆成你事项跟踪器上的一组**[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)**。每张工单声明自己的**阻塞边**（blocking edge）：必须先完成、它才能开工的其他工单。

每张工单都是一颗**[曳光弹](https://www.aihero.dev/tracer-bullets)**（tracer bullet）：一条窄而完整、穿过改动每一层（数据库结构、API、界面、测试）的路径，落地之后马上能单独演示。这就是本技能和"拆工作的直觉办法"的区别：直觉办法是一次切一层、最后再集成。它还把每张工单的大小控制在一个全新[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)装得下的范围内，因为接手工单的是一个从没见过你的规格的[会话](https://www.aihero.dev/ai-coding-dictionary/session)。

## 什么时候用它

你输入 `/to-tickets` 来调用。[代理](https://www.aihero.dev/ai-coding-dictionary/agent)不会主动使用它。

| 你处在什么位置 | 该跑什么 |
| --- | --- |
| 你有一个规格 issue，构建要跨多个会话 | `/to-tickets`，或者 `/to-tickets #<spec_issue>` |
| 计划只在对话里，从没写下来 | `/to-tickets` 直接读对话串，不需要规格 |
| 整个改动装得进一个[上下文窗口](https://www.aihero.dev/what-is-the-context-window) | [implement](https://aihero.dev/skills-implement)，跳过工单 |
| 什么都还没决定 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，然后 [to-spec](https://aihero.dev/skills-to-spec) |
| 一张 [wayfinder](https://aihero.dev/skills-wayfinder) 地图已经清空 | 先 [to-spec](https://aihero.dev/skills-to-spec) 收拢地图，然后 `/to-tickets` |

`to-tickets` 产出的工单天生就是代理可接的状态，别再对它们跑 [triage](https://aihero.dev/skills-triage)：triage 是给从别人那里进来的工作用的。

## 前置条件

`to-tickets` 往跟踪器上发布，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须已经为这个仓库配好一个跟踪器，连同 triage 标签词汇。两种都行：GitHub 或 Linear 这样的真跟踪器，或者 `.scratch/` 下的本地 markdown 文件，后者不需要任何额外设置。

## 曳光弹，不是分层

**横向**切片交付改动的一层。每一层都落地之前什么都不工作，而且每张工单的验收标准都得伸进另一张工单负责的工作里。**纵向**切片（曳光弹）一次交付穿过所有层的一条窄路径，所以它能单独验证，而且它考核的东西全都归它自己管。

这是人们最常违反的规则。一个团队跑过一叠按层切的 26 张工单（语料、生产者、聚合器、选择器），每关一张工单平均花了大约二十次代理运行，其中约四分之三是返工。他们自己的事后复盘把每一类失败都追到了横向切片上，而不是实现上。

发布任何东西之前有两件事发生。第一，`to-tickets` 先找预重构（prefactoring，即"先让改动变容易，再做那个容易的改动"的原则），把那部分工作排在最前。第二，它把拆分结果作为一个编号清单摆给你，就它考问你：粒度对不对、阻塞边是不是真的、有什么该合并或拆开。你点头之前没有任何东西到达跟踪器，而那个考问环节就是你该提出反对的地方。

## 阻塞边

阻塞边是这份产物的核心。按跟踪器不同，它们以两种方式工作：

| 跟踪器 | 阻塞边存在哪 | 怎么用它们干活 |
| --- | --- | --- |
| 本地 markdown | `.scratch/<feature>/issues/<NN>-<slug>.md` 每张工单一个文件里的文字，按阻塞者优先编号 | 从上往下，手工做 |
| 真跟踪器（GitHub、Linear） | 原生阻塞链接，或者跟踪器有子 issue 时用子 issue | 阻塞项全部完成的工单都在**前沿**上，谁都可以领 |

无论哪种方式，阻塞边都写在工单里，跟踪器只决定有没有东西能并行地利用它们。`to-tickets` 产出这份产物；怎么跑它（一次一个会话，或者一支舰队）是你的事，不是技能的事。

## 大范围重构的例外

有一种形状会破坏曳光弹规则。**大范围重构**是一次机械性的单一改动（重命名一列、给一个共享符号换类型），它的**影响范围**（blast radius）覆盖整个代码库。一次编辑破坏几千个调用点，所以没有任何纵向切片能绿灯落地。

`to-tickets` 把它改排成**先扩展后收缩**（expand-contract）：

- **扩展**：在旧形式旁边加上新形式，什么都不破坏。
- **迁移**：按影响范围定批量（按包、按目录），分批把调用点搬过去，一批一张工单，每张都被扩展那一步阻塞。CI 保持绿灯，因为旧形式还在。
- **收缩**：调用方一个不剩之后删掉旧形式，放在一张被所有迁移批次阻塞的工单里。

连分批都无法单独保持绿灯时，它们共用一条集成分支，并且全部阻塞最后一张"集成加验证"工单。CI 只要求在那张工单处是绿的。

## 常见问题

**它为一个三行改动产出了十二张工单。**
过度拆分是本技能被报告最多的问题，很多用户都碰到过。[模型](https://www.aihero.dev/ai-coding-dictionary/model)默认切到原子单位，丢掉了让这些小块有意义的分组。考问环节就是你修这个的地方：让它合并工单，它就合并。还有一个下限：整个改动装得进一个上下文窗口的话，你根本不需要本技能，直接去 [implement](https://aihero.dev/skills-implement)。

**工单出来是一层一张：数据库结构全在一张里，API 全在另一张里。**
这正是纵向切片规则写来防的失败，技能有时还是会产出它。在考问环节抓它：每张工单问一个问题，这张做完我能演示什么？答不上来的工单就是横向切片。有人为此给每张工单加一行"演示路径"，报告说这能把模型推向纵向切片。

**在 GitHub 上，工单没有被创建成规格 issue 的子 issue。**
这个问题跨十几次运行、好几个模型被报告过，[记录最全的是 issue #554](https://github.com/mattpocock/skills/issues/554)。已修复：`to-tickets` 现在把每张工单做成其源头 issue 的子 issue，GitHub 跟踪器模板给出了命令（`gh issue create --parent <n>`，需要 `gh` 2.94 以上）。重跑 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 来刷新旧的 `docs/agents/issue-tracker.md`。

**"Blocked by" 被写进了 issue 正文，而不是一个真正的阻塞链接。**
同一类问题，[记录在 issue #513](https://github.com/mattpocock/skills/issues/513)，那次代理甚至声称 GitHub 根本没有原生阻塞关系。它有：`gh issue create --blocked-by 12,15`。因为技能先发布阻塞者，创建时它们的编号永远拿得到。正文文字是给没有原生阻塞边的跟踪器准备的退路，不是默认做法。工单模板现在在阻塞边是原生的时候会省略 `## Blocked by`。

**本地工单放哪？v1.1 的说明写的是根目录一个 `tickets.md`。**
写过，那是个缺陷。单个共享文件在并行代理写入时还会造成竞态。本地模式现在是每张工单一个文件，放在 `.scratch/<feature-slug>/issues/<NN>-<slug>.md`，按依赖顺序，和本地跟踪器模板已经描述的布局一致。`NN` 前缀是一个真正的工单 ID，所以 `/implement 03` 可以用，不用重打一长串标题。

**它读我的规格时不停截断。**
一份非常大的规格可能超出跟踪器 issue 能干净返回的范围。没有本地副本可退，代理就一遍遍花[工具调用](https://www.aihero.dev/ai-coding-dictionary/tool-call)取碎片，永远到不了结尾。绕法同样是别在 `/to-spec` 和 `/to-tickets` 之间[清空](https://www.aihero.dev/ai-coding-dictionary/clearing)或[压缩](https://www.aihero.dev/ai-coding-dictionary/compaction)上下文：在同一个上下文窗口里连着跑，代理就不用再把规格取回来。

**验收标准什么都没考核：有些在任何工作开始之前就通过了。**
模板要求写标准，但对"标准能不能失败"只字未提，所以这会发生。三种形状反复出现：一条在基线提交上就已经为真的标准、一条只有另一张工单的工作才能满足的标准、一条复述需求而不是从产物推出来的标准。纵向切片能防住大部分：交付新行为的切片按构造在基线提交上就是失败的。手工检查仍然值得做。对每条标准，说出那个能证明它为假的观察结果，并确认它在实现者起步的那个提交上是失败的。

**工单发布了，我到底怎么跑它们？**
技能到产物为止，没有自动派发模式。派发是手工的：看看板，数出没有未完成阻塞项的工单有几张，就开几个代理会话。每张工单给一个全新的上下文，工单之间清空。注意 [implement](https://aihero.dev/skills-implement) 跑完时不能可靠地关闭或勾选工单，GitHub 和本地 markdown 都不能，所以工单状态由你自己更新。

## 正常工作的表现

- 每张工单都答得上"这张做完我能演示什么？"，而且答案是行为，不是一层。
- 清单带着编号、每张带一行 "Blocked by" 回到你手上，然后才有东西被发布。
- 排最前的工单没有阻塞项，马上可以开工。
- 工单正文里没有文件路径和行号，除了原型产出的代码片段。
- 每张工单读起来都像一个全新会话能在你不在场的情况下做完的东西。
- 找到的预重构（如果有）排在顺序最前面，而不是混在功能工单里。

## 它在体系中的位置

`to-tickets` 是主构建链里的一步：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

上游是 [to-spec](https://aihero.dev/skills-to-spec)，它交给本技能一份定好的规格用来切片。两者待在同一个上下文窗口里，中间不清空。下游是 [implement](https://aihero.dev/skills-implement)，它一个全新会话构建一张工单，测试由 [tdd](https://aihero.dev/skills-tdd) 驱动，收尾跑 [code-review](https://aihero.dev/skills-code-review)。另一条下游路是 [implement-spec](https://aihero.dev/skills-implement-spec)：它把同样的阻塞边读成一张任务图，在一条集成分支上并行构建每张就绪的工单。拿不准该用哪个技能或哪条流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 为你路由。
