## 它的功能

`implement-spec` 接过一份[规格](https://www.aihero.dev/ai-coding-dictionary/spec)和它的[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)，一次运行把整件事落地。负责编排的[代理](https://www.aihero.dev/ai-coding-dictionary/agent)把每张工单交给一个实现者[子代理](https://www.aihero.dev/ai-coding-dictionary/subagent)，每个子代理在自己的 git worktree（工作树，同一仓库的另一份工作目录）里干活，把每条完成的分支合并进一条**集成分支**，对结果跑 [code-review](https://aihero.dev/skills-code-review)，然后把工单标记为已解决。

它把工单读成一张**任务图**，不是一份清单。阻塞边决定什么能开工，所以任何时刻都存在一个**前沿**：所有前置项都已落地的工单集合，前沿上的每张工单同时开跑。这就是它和逐张做工单的区别。节奏由图的形状决定，不由工单在跟踪器上的排列顺序决定。

## 什么时候用它

你输入 `/implement-spec` 来调用，代理不会主动使用它。

| 你的处境 | 该用 |
| --- | --- |
| 一份规格，已拆成带阻塞边的工单，你想一次运行落地 | `/implement-spec` |
| 一次一张工单，在你自己的[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)里做，工单之间[清空](https://www.aihero.dev/ai-coding-dictionary/clearing)上下文 | [implement](https://aihero.dev/skills-implement) |
| 一份还没拆成工单的规格 | 先走 [to-tickets](https://aihero.dev/skills-to-tickets) |
| 一小块工作，构不成真正的图 | 直接用 [implement](https://aihero.dev/skills-implement) |

## 前置条件

- **一个 issue 跟踪器。** 技能从 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 配置好的跟踪器上读工单、并在其上把工单标记为已解决。没配置的话，它会停下并告诉你先跑那个技能，而不是猜。
- **带阻塞边的工单**，即 [to-tickets](https://aihero.dev/skills-to-tickets) 写出的那种。没有边，图就是平的，所有工单同时开工。
- **一个能在后台运行子代理、并给每个子代理一个 git worktree 的 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)（运行代理的工具环境）。** 这个技能存在的意义就是让工单同时跑，所以在一次只跑一个子代理的 harness 上，它只是一个更慢的 `implement`。

## 集成分支

所有东西都落到一条分支上。每个实现者：

1. 开工前确认自己的 worktree 基于集成分支，
2. 用 [tdd](https://aihero.dev/skills-tdd) 构建自己的工单，一次一个红绿切片，
3. 在报告完成之前把集成分支的最新提交合并进自己的分支，这样落地时是一次快进合并。

拉取请求存不存在由跟踪器决定。如果你的跟踪器通过 PR 关闭工作，或者你主动要一个，技能会在第一次合并后开一个草稿 PR。结束时它重写 PR 正文，把代码评审的报告评论到 PR 上，并标记为就绪。否则这次运行就停在集成分支上，每张工单都按你的跟踪器关闭工作的方式标记完成，这在对着本地 markdown 跟踪器完全离线时也照常工作。

实现者通过[上下文指针](https://www.aihero.dev/ai-coding-dictionary/context-pointer)（规格、工单、共享的探索笔记、早先的提交）和编排者交流，而不是靠粘贴的摘要。这让每个子代理的提示词保持很小，也给编排者的窗口留出装整张图的空间。

## 常见问题

**这和我自己对每张工单跑 `/implement` 有什么区别？**

这就是本技能存在要回答的问题。它发布之前，人们一直在搭自己的版本，一位用户描述过这个需求：他们想要"子代理来实现工单"，而不是"当一份规格可能包含 5 张以上工单时，不得不逐个新建会话、逐个告诉它们实现一张工单"。用 `implement` 时你自己是调度员：一张工单一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)，中间清空上下文，还得自己记住哪些工单解除了阻塞。`implement-spec` 把这份工作交给一个编排会话。代价是你不再在每张工单落地时读它的工作；你在最后评审集成分支。要开始一次运行，清空上下文，输入 `/implement-spec` 并给一个指向规格的指针（一个 issue 编号或一个文件路径）。对构不成真正图的小改动，跳过它，直接用 `implement`。

**它需要 GitHub 吗？我想让它停在分支上。**

不，现在不需要了。一位喜欢进行中版本的用户提的正是这个抱怨："它最后会创建一个 PR，这需要 GitHub 这样的在线仓库。我希望它能离线做同样的工作，停在那条合并了全部工作的分支上。"现在运行结束在集成分支上。只有当配置的跟踪器通过 PR 关闭工作、或你主动要 PR 时才会开 PR，所以在本地 markdown 跟踪器上，运行结束时每张工单都已标记完成、工作都合并在分支上。

**它的评审加修复循环跑了好几个小时，或者不停"修复"还没构建的工单。**

只要 `code-review` 在技能指定的那一个时点之外的任何地方运行，这两种情况都会发生。它拿代码对照整份规格，所以只有在每张工单都落地之后运行才有意义。运行中途跑它，每张没构建的工单都读起来像一个失败项。代理接着去构建那张工单，又触发另一轮评审。在结尾处，技能只跑一次 `code-review`，把每条发现交给一个修复子代理，但它还没写清那次修复之后什么时候停。一位用户报告一个五工单的功能"评审加修复循环花了大约四个小时"。如果你看到第二轮大范围评审启动，告诉它只对已修复的发现做聚焦检查，然后停下。第一轮评审找到真问题是预期内的。这次运行的产出是一份由评审补全的草稿，不是可以直接上线的东西。

**它像 implement 一样驱动 tdd 吗？**

现在会了，最初不会。运行进行中版本的用户注意到"实现者子代理没有继承 /tdd 指令"，所以从一张工单放大到一整份规格时红绿循环就停了。现在每个实现者都用 `tdd` 构建自己的工单。但仍然没有 `implement` 会话里那种和你交互确认接缝的步骤，所以想把接缝钉死，就写在规格或工单里。

**两个并行运行的实现者在同一个文件上撞车，或者对同一个东西起了不同的名字。**

worktree 不消除冲突，只是把冲突推迟到合并时。从工单文字写出来的阻塞边是对"每张工单会动哪些文件"的猜测，而两张"代码库不同部分"的工单仍可能共享一份文案目录、一个配置注册表或一个类型。每个实现者只看得到自己的工单和共享笔记，看不到对方进行中的工作，所以一位用户的 web 工单和 mobile 工单把同一个字符串分别加成了 `blockedSince` 和 `blockedOn`。当两张前沿工单要动同一个共享文件时，要么在它们之间加一条阻塞边让它们一先一后，要么在探索笔记里钉死每张工单要加的确切名字。

**被阻塞的工单永远不开工，连阻塞项已合并之后也不开工。**

这是 GitHub 上的已知问题。跟踪器的"被阻塞数"只有在阻塞项*关闭*时才下降，而工单通常在 PR 合并时才关闭，那是整次运行的末尾。跟踪器是起始图的正确来源，但运行中途它已经过时。告诉编排者自己记录哪些工单已经合进集成分支，并据此计算前沿。

**它能替代 Sandcastle 或无人值守脚本吗？**

不能。人们会这么问是因为这些技能现在伸进了实现环节："Sandcastle 还有意义吗？你们的技能现在看起来也能处理实现了。"`implement-spec` 是让一个代理在一个 harness 会话内部负责编排，不需要基础设施，你能看着它、随时掌舵。对真正[离开工位](https://www.aihero.dev/ai-coding-dictionary/afk)的工作，一个确定性循环（[Sandcastle](https://github.com/mattpocock/sandcastle)、一个 shell 脚本、一个 CI 任务）更快、更便宜、更可靠，因为编排决定不由代理来做。

**一张工单的关键测试在它的 worktree 里被跳过了，还报告了绿色。**

worktree 里只有 git 跟踪的内容。读取被 gitignore 的测试数据、本地数据库或凭据的测试在那里会悄悄跳过。对验证依赖未跟踪材料的工单，告诉编排者改在主检出目录里跑它。

## 正常工作的表现

- 只要图允许，就有多个实现者同时在跑，而不是一个接一个。
- 一张工单在它的最后一个阻塞项落进集成分支后就开工，而不是等整次运行结束。
- 每张工单的执行轨迹里都能看到 `tdd` 在运行，代码之前先有失败的测试。
- 合进集成分支的都是快进合并，不是冲突解决。
- 运行结束时只有一条分支、每张工单都已标记完成，而且只有你的跟踪器需要 PR 时才有 PR。

## 它在体系中的位置

`implement-spec` 是主链的构建步骤，是"每张工单跑一次 [implement](https://aihero.dev/skills-implement)"的并行替代方案：

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → retro
```

它的邻居是 [to-tickets](https://aihero.dev/skills-to-tickets)（声明它当作任务图来读的那些阻塞边）和 [code-review](https://aihero.dev/skills-code-review)（它在收尾前对集成分支运行这个技能）。拿不准自己在哪条流程里时，[ask-matt](https://aihero.dev/skills-ask-matt) 是整套技能之上的路由器。
