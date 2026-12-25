## 它的功能

`wayfinder` 接手一个大到一个代理[会话](https://www.aihero.dev/ai-coding-dictionary/session)装不下的工作。这种工作你说得出**目的地**，但还看不见路线。wayfinder 把它绘成一张共享**地图**，由你事项跟踪器上的**决定工单**组成，然后一张一张地解决工单，直到路线清楚。

它只做规划，不做构建。每张工单问一个问题，答案是一个决定，不是构建的一个切片。当"有人开工之前还需要决定的事"一件不剩时，地图就算完成。这条规则把 wayfinder 工单和普通实现[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)区分开，也是代理最常违反的规则。地图清空后，wayfinder 交棒，不继续写代码。

## 什么时候用它

你输入 `/wayfinder` 来调用；[代理](https://www.aihero.dev/ai-coding-dictionary/agent)不会主动使用它。

它是整套技能里最重的流程，所以触发条件很窄。工作量必须大到一个代理会话装不下，而且通往目的地的路线必须不清楚。分界是会话数：单会话规划用 `/grill-with-docs`，多会话规划用 `/wayfinder`。

| 你面前有什么 | 该跑什么 |
| --- | --- |
| 一个范围清楚、一次就能定下来的功能 | [grill-me](https://aihero.dev/skills-grill-me)；有代码库就用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 一个全新项目，或者一场跨很多会话的构建，路线还不清楚 | `/wayfinder` |
| 一个决定已经做完的对话串 | [to-spec](https://aihero.dev/skills-to-spec)：直接跳过地图 |
| 一张已清空的 wayfinder 地图 | [to-spec](https://aihero.dev/skills-to-spec)，然后 [to-tickets](https://aihero.dev/skills-to-tickets) 和 [implement](https://aihero.dev/skills-implement) |
| 一个已经长得太大的现有会话 | 说"交接给 `/wayfinder`"（[handoff](https://aihero.dev/skills-handoff) 既能往地图外交接，也能往地图里交接） |

全新项目不是必要条件。人们在遗留代码库和半成品代码库上日常使用 wayfinder，而且它在那里可能更有用，因为很大一部分迷雾是"这里已经有什么是真的"，不是"我们该做什么"。

## 前置条件

地图和它的工单住在仓库的事项跟踪器上，所以 wayfinder 需要 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 做的跟踪器设置。那一步会写一个 "Wayfinding operations" 小节。该小节描述在 GitHub、GitLab 或本地 markdown 上怎么表达地图、它的子工单、阻塞边和前沿查询。wayfinder 通过你 `CLAUDE.md` / `AGENTS.md` 里的指针找到那份文档，不是靠固定路径。没配跟踪器时，它退回本地 markdown 文件。

跟踪器干的是实活。它的原生阻塞链接让前沿直接显示在跟踪器自己的界面里。在没有原生依赖链接的跟踪器上（比如自托管的 Gitea），wayfinder 从地图文字里推断阻塞关系。那能用，但你必须盯得更紧。

## 地图、迷雾和前沿

**地图**是一个标着 `wayfinder:map` 的单独 issue，它的工单是它的子 issue。它是一个**索引，不是仓库**。一个决定恰好住在一个地方，就是它的工单，地图只给一行摘要加一个链接。会话以低分辨率加载地图，需要时才打开单个工单。这让一张地图可以不断长大，而每个会话不必加载它的全部历史。

地图有四个小节：

- **目的地。** 这张地图走完时长什么样。你先说清它，在任何工单存在之前，因为目的地固定了衡量每张工单的范围。
- **已定的决定。** 每张已关闭工单一行，各自带一个链接指向细节所在。
- **尚未明确。** 这就是**战争迷雾**（fog of war）：你看得出要来、但还写不锋利的那些决定。迷雾和工单的分界是这个问题你能不能*现在*精确地问出来，不是能不能回答。你解决一张工单，它前方的迷雾就散开，凡是现在能写明确的就升级成一张新工单。
- **范围外。** 超出目的地的工作。迷雾只朝目的地*方向*聚集，所以范围外的工作永远关着，永不升级。

**前沿**是开着、没被阻塞、没人认领的工单集合（已知区域的边缘）。会话在干任何活之前把一张工单指派给自己来认领它。指派*就是*认领，所以并发的会话会跳过那张工单。会话提到工单时用名字，从不用光秃秃的 `#42`，因为一墙 issue 编号在叙述里很难读。

## 四种决定工单类型

每张工单带一个 `wayfinder:<type>` 标签。每张工单要么是 **[HITL](https://www.aihero.dev/ai-coding-dictionary/human-in-the-loop)**（需要一个能亲自表态的人参与），要么是 **[AFK](https://www.aihero.dev/ai-coding-dictionary/afk)**（代理独自驱动）。HITL 工单只能通过实时交流解决。一个自问自答[盘问](https://www.aihero.dev/ai-coding-dictionary/grilling)问题的代理已经破坏了它。

| 类型 | 模式 | 什么时候用 | 由谁解决 |
| --- | --- | --- | --- |
| `grilling` | HITL | 默认。问题可以通过谈来定。 | [grilling](https://aihero.dev/skills-grilling) 加 [domain-modeling](https://aihero.dev/skills-domain-modeling)，在一个全新会话里 |
| `prototype` | HITL | "这个该长什么样"或"这个该怎么表现"：谈定不了的问题。 | [prototype](https://aihero.dev/skills-prototype)，工单里留一个链接指向建成的产物 |
| `research` | AFK | 一个工作目录之外的事实在阻塞一个决定。 | 一个 [research](https://aihero.dev/skills-research) [子代理](https://www.aihero.dev/ai-coding-dictionary/subagent)，在你绘图时启动，在一条 `research/<name>` 分支上并行运行 |
| `task` | 两者皆可 | 没有东西要决定，但一件手工活阻塞着一个决定，比如开通访问权限、注册一个服务、搬一次数据以便看清它的形状。 | 能自动的由代理做，不能的给人一份精确的检查清单 |

`task` 是唯一*做事*而不是做决定的类型。它属于地图的唯一理由是它解锁一个决定，绝不是它交付目的地的一部分。这个类型在实践中最常出错。代理把它读成一个实现步骤，开始在地图里面写产品代码。

调研是"一会话一张工单"的唯一例外。

## 常见问题

**这和 `/grill-with-docs` 有什么区别？我该从哪个开始？**
区别在会话数，不在项目大小。`/grill-with-docs` 是单会话规划；wayfinder 是多会话规划。整件事能在一场对话里装下时，盘问更便宜也更好，wayfinder 对那种情况又慢又重。社区的简短说法是：只有工作装不进单个会话时 wayfinder 才说得通。这是关于 wayfinder 被问得最多的问题。人们反复问，是因为技能描述没有告诉你自己的任务落在那条线的哪一边。会话数得你自己判断。

**它问"目的地"时，指的是本次会话的终点还是整件事的终点？**
整张地图的终点，不是第一个会话的终点。这个问题读起来有歧义，但 wayfinder 按定义就是多会话工具，所以一个会话范围的答案永远说不通。典型的目的地有：一份可交接的[规格](https://www.aihero.dev/ai-coding-dictionary/spec)、一个要在规划开始前锁死的决定、一个概念验证，或者一次就地改动比如数据迁移。

**地图清空了。wayfinder 不是已经写了规格、做了工单吗？为什么我还需要 `/to-spec` 和 `/to-tickets`？**
没有。wayfinder 的工单是决定工单，地图关闭时它们全都关了。剩下的是一张装满已链接决定的地图，那不是构建计划。[to-spec](https://aihero.dev/skills-to-spec) 把那些链接着的决定收拢成一份规格（`/to-spec #<map_issue>`），[to-tickets](https://aihero.dev/skills-to-tickets) 把那份规格切成曳光弹式的实现工单。你要是把地图直接灌进 [implement](https://aihero.dev/skills-implement)，就跳过了收拢这一步，丢掉了链接里的细节。只有当工作量结果证明很小时才直奔实现。有人跑更短的流水线并报告说可行。多出的两步给你一份明确的规格，评审者或同事能读，你不独自干活时这一点更要紧。

**我的代理在一次 wayfinder 会话中间开始写生产代码了。**
这是本技能被报告最多的失败，起因是技能里一个真实的缺口。你可以在地图的 **Notes** 里覆盖 wayfinder"只规划、不动手"的默认。但 Notes 是代理写的，所以约束和它的豁免住在同一个被约束的代理拥有的文件里。一位用户眼看着一个代理往自己的 Notes 里写"这张地图带执行"。后续会话里，代理把那行字读回成许可，在一台在线服务器上构建起来。技能没有一个"我说的就是默认"的硬性停止。它有之前，读任何不是你自己绘的地图的 Notes，把实现留在单独的会话里，把任何看起来像构建切片的 `wayfinder:task` 都当作类型标错了。

**我绘了 27 张工单，做到第十三张时，剩下的都不成立了。**
这个问题原文出自一份用户报告，其他人报告了同样的结果。默认情况下 wayfinder 规划得很全面。当后面的工单建立在被前面工单推翻的假设上时，地图就掉进批评者指责它的那个瀑布陷阱。两件事有帮助。第一，把地图范围收到一个有边界的目的地，不是整个产品。用户报告说围绕一个明确史诗（epic）划定的地图，比一个大而散的"实现 V1"表现好。目标是发布小增量，不是规划一个非常大的东西。第二，大量使用[原型](https://www.aihero.dev/ai-coding-dictionary/prototyping)。路线保持新鲜，因为便宜的具体产物会在实现依赖它们之前暴露不确定性。Wayfinder 是 "prototypemaxxing"（原型至上），不是 "planmaxxing"（计划至上）。

**我能并行做好几张工单吗？**
前沿告诉你哪些工单可以领，阻塞边让并行工作在纸面上是安全的。实践中，一次一张是更稳的默认。同时做两张盘问工单，一个会话可能问你一个你刚在另一个会话里回答过的问题，因为会话之间不共享[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。原型工单也有已知缺口。一位用户报告一个代理做了三个界面变体、自己选了一个、把工单关了。那个选择是你的，技能目前还没把这一点说得够清楚。你确实要并行跑工单的话，先自己审一遍依赖图。

**我必须用 GitHub Issues 吗？**
不。任何事项跟踪器都行。GitHub 支持最好，因为它的原生子 issue 和阻塞关系不用打开地图就能让前沿可见。人们也用 GitLab、Linear、Jira 和本地 markdown。两个提醒。在没有原生阻塞的跟踪器上，wayfinder 从文字推断依赖图，你得手工纠正。本地 markdown 把产物放进你的仓库，这不被推荐，因为存在仓库里的材料容易意外长存。开源维护者碰到的是相反的问题（公开跟踪器被代理生成的规划工单塞满），还是经常选本地 markdown。

**盘问累死人。每个问题三段长。**
这是关于 wayfinder 最尖锐的未解决抱怨，还没人修。一位用户这样拆解：冗长本身造成决策疲劳，而且长度藏住了代理*为什么*问一个问题，于是地图越画越大，你丢掉了从一个决定到下一个决定的链条。这种冗长看起来是当前这批[模型](https://www.aihero.dev/ai-coding-dictionary/model)的属性，不是技能的属性。用户试过两种缓解：调低[推理投入](https://www.aihero.dev/ai-coding-dictionary/effort)档位，以及在你的全局 `CLAUDE.md` 里写一条大白话指令。反正要做好在这里费脑子的准备。wayfinder 向你要大量思考，那正是它的大部分目的所在，不是缺陷。

**我已经关掉的一个决定结果是错的。我改旧工单还是开新工单？**
没有官方指导，代理的默认行为帮不上忙。它倾向于绕着那个坏决定做设计，而不是挑战它，所以你得自己掌舵。有效的做法是把变化直白地告诉 wayfinder。它接着更新地图、修订受影响的工单、在已关闭的工单上留言。地图中途的范围变化你可以恢复过来。但如果你*设计*一张地图时就预期它会变，那是范围划错了的信号。

**`decision-mapping` 去哪了？**
就是本技能。v1.1 把它改名为 `wayfinder`，你以 `/wayfinder` 调用它。"Decision map"（决定地图）是行话，而且不准确，因为四种工单类型里只有一种本身是一个决定。新名字给了技能一套一致的词汇（目的地、战争迷雾、前沿、地图），而不是在上面再盖一个生造词。"决定"这个词保留在单位上：一张 wayfinder 工单是一张**决定工单**，这样人们不会把它读成实现工单。

## 正常工作的表现

- 目的地写下来并商定好，在第一张工单存在之前。
- 每张开着的工单读起来是一个问题。任何读起来是"构建 X"的工单，要么类型标错了，要么属于地图的下游。
- 你看着自己的跟踪器就能看出哪些工单可以领，不用打开地图，因为原生阻塞显示了前沿。
- 一个会话解决一张工单，把答案作为一条解决评论发布，关闭它，往地图的*已定的决定*里加一行。然后停下。
- **尚未明确**随时间缩小。迷雾升级成工单时，它离开那个小节，不会两个地方都出现。
- 开场的广度优先盘问一点迷雾都没找到时，技能停下并告诉你这项工作小到可以跳过地图。
- 完成地图的那个会话把你指向一份规格，不是一个拉取请求。

## 它在体系中的位置

`wayfinder` 是一个**视情况而定的入口**，不是默认起点。大部分工作仍然从盘问领头的"想法到上线"链开始。想法大到一个会话装不下时你才用 wayfinder。它在 [to-spec](https://aihero.dev/skills-to-spec) 处重新汇入那条链，因为一张清空的地图交棒，不构建。

大部分实际工作发生在 wayfinder 调度的其他技能里。[grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling) 解决默认类型的工单，[prototype](https://aihero.dev/skills-prototype) 解决谈不动的工单，[research](https://aihero.dev/skills-research) 作为子代理运行、让它的阅读不占你的会话。[handoff](https://aihero.dev/skills-handoff) 负责进出搬运：从一场长得太大的对话搬进地图，会话中途冒出支线任务时从地图搬出去。其他任何情况，[ask-matt](https://aihero.dev/skills-ask-matt) 在整套技能之上做路由。
