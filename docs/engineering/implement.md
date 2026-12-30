## 它的功能

`implement` 构建已经定下来的工作。你把它指向一张[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)、一份[规格](https://www.aihero.dev/ai-coding-dictionary/spec)，或者你们刚在对话里商定的计划，它就写代码、在接缝处驱动 [tdd](https://aihero.dev/skills-tdd)、边写边做类型检查、最后跑一遍 [code-review](https://aihero.dev/skills-code-review)，并提交到当前分支。

它从不重开计划。没有访谈、没有澄清环节、不会提出另一种做法。上游定下来的东西就是输入，技能的全部工作就是把它变成一个提交。这也是它和对着一个新[代理](https://www.aihero.dev/ai-coding-dictionary/agent)说"把这个做出来"的区别：后者经常一边构建，一边把这份工作重新设计了一遍。

## 什么时候用它

你自己输入 `/implement` 来调用，代理不会主动使用它。它发布时带着 `disable-model-invocation: true`，所以其他技能也不能替你调用它。凡是 [ask-matt](https://aihero.dev/skills-ask-matt) 或 [to-tickets](https://aihero.dev/skills-to-tickets) 说"然后对每张工单跑 `/implement`"的地方，那是对你的指示，不是代理会擅自做的事。

工作现在存放在哪里，决定这是不是该用的技能：

| 工作在…… | 该用 |
| --- | --- |
| 跟踪器上的一张工单 | `/implement #42`，一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)一张工单，工单之间[清空](https://www.aihero.dev/ai-coding-dictionary/clearing)上下文 |
| 一份规格，还没拆，构建要跨多个会话 | 先 [to-tickets](https://aihero.dev/skills-to-tickets)，然后每张工单跑 `/implement` |
| 一份规格，构建规模小 | `/implement` 直接对着规格跑 |
| 只存在于你刚进行的那场对话里，而且规模仍小 | 就地 `/implement`，在同一个窗口里 |
| 还没写到任何地方 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)；没有代码库就用 [grill-me](https://aihero.dev/skills-grill-me) |
| 一个你想测试先行的具体行为，没有规格 | 直接 [tdd](https://aihero.dev/skills-tdd) |
| 已经建好，你想让人检查 | 直接 [code-review](https://aihero.dev/skills-code-review) |

"同一个会话"这种情况值得单说，因为技能自己的第一行没覆盖它。`SKILL.md` 写的是"规格或工单"，这会推着[模型](https://www.aihero.dev/ai-coding-dictionary/model)去找一个根本不存在的文件。计划只存在于对话串里时，调用就直接说明。

## 前置条件

`implement` 提交到你所在的分支。它不建分支，也不问。开工前确认你在你想放这份工作的那条分支上。

如果工单来自 [to-tickets](https://aihero.dev/skills-to-tickets)，那么 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 已经配置了工单所在的跟踪器。`code-review` 在收尾时读同一份配置来找源头规格。

## 一次运行做什么

一次运行有五步，按顺序：

1. 读工单和它的规格（如果有），推算出接缝。
2. 在事先商定的接缝处驱动 [tdd](https://aihero.dev/skills-tdd)，一次一个红绿切片。
3. 经常做类型检查，边做边跑单个测试文件。
4. 最后完整跑一遍测试套件。
5. 跑 [code-review](https://aihero.dev/skills-code-review)，然后提交到当前分支。

一次运行覆盖一张工单。[to-tickets](https://aihero.dev/skills-to-tickets) 产出的工单是曳光弹式的纵向切片，大小按"装进一个全新[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)"来定，所以预期的节奏是：清空上下文，实现一张工单，提交，再清空。每次运行只需要自己的工单和规格，所以上一张工单的上下文可以丢弃。

## 事先商定的接缝

技能的中心概念是**接缝**（seam）：你在那里观察行为、但不伸进内部的公开边界。测试放在接缝上。当接缝在任何代码存在之前就商定好，测试就能长存，你可以重写底下的实现而不动测试。

"事先商定"这几个字很要紧，而它也是这个技能最弱的一环：`implement` 内部没有任何环节负责商定接缝。负责开口问的是 `tdd`，它拒绝在未经确认的接缝上写测试。所以实践中，商定要么发生在上游的规格里，要么发生在本次运行的第一轮交流里。哪儿都没发生的话，这次运行就退化成"把代码写出来"，而且没有任何东西会警告你。在规格里点名接缝，就是防这一手的办法。

## 常见问题

**它跑完了，但我的工单还开着，验收标准也没勾。**

对，这是预期行为。`implement` 没有收尾完结的步骤：它到提交就结束，从不碰工作项本身。这在 GitHub Issues 和本地 markdown 跟踪器上表现一致，所以不是跟踪器集成的问题。它也不会对 `code-review` 产出的发现采取行动，不会去勾源头 issue 上的 `- [ ]` 复选框。工单由你自己关闭，验收标准由你自己核对。这一点在依赖链上最要紧，因为 `to-tickets` 把前沿定义为"所有阻塞项都已关闭"的工单：什么都不关，就永远看不到什么东西解除了阻塞。

**我能一次指向所有工单，或者并行跑好几个吗？**

用 `/implement` 不行：一次调用一张工单。想一次运行做完一整份规格，用 [implement-spec](https://aihero.dev/skills-implement-spec)：它把前沿上每张就绪的工单交给一个自有 worktree（工作树）里的[子代理](https://www.aihero.dev/ai-coding-dictionary/subagent)，然后把结果合并到一条集成分支上。在同一个检出目录里并排跑多个 `/implement` 会话，比"不支持"更糟。一份现场报告描述了这样的下午：一个会话里的 `git commit --amend` 落到了另一个会话的提交上，一个 stash 从 `refs/stash` 里消失，提交落到错误的分支上，全部发生在一个下午、涉及三个 issue。这些会话共享一个工作目录、一个索引和一个 HEAD。用户用 git worktree 绕开，但 `refs/stash` 在 worktree 之间也是共享的，所以光靠 worktree 解决不了 stash 那种情况。

**它能开一个拉取请求而不是直接提交吗？**

没有内置这个功能，它就是直接提交到当前分支。好几个人觉得这样太急：代码在他们来得及验证之前就落地了。没有配置开关，也没有 PR 模式。人们在调用时覆盖它（"提交到一条分支并开一个 PR"），或者改自己本地的技能副本。代理确实要写 PR 时，[pr](https://aihero.dev/skills-pr) 负责定正文的格式。

**我能把评审从运行里拿掉吗？**

能。有人不希望它在那里，因为让代理评审自己刚写的代码，它会偏向自己的解法。在一个全新会话里对着固定点跑 [code-review](https://aihero.dev/skills-code-review) 是一个成立的替代方案。同样的偏向也是那个技能把两个维度放在分开的子代理里跑的原因。

**一张工单烧掉 15 万 token，是我用错了吗？**

多半不是，更可能是工单太大。一次运行要做代码库探索、每条接缝一个红绿循环、一遍完整套件、一次评审，所以一个不小的工单超过 10 万 [token](https://www.aihero.dev/ai-coding-dictionary/token) 是正常现象，不是东西坏了的信号。修法在上游：在 [to-tickets](https://aihero.dev/skills-to-tickets) 里把工单切到合适大小，让每张都装得进一个全新窗口。单张工单还是超的话，把它拆开，别去调高 [effort](https://www.aihero.dev/ai-coding-dictionary/effort)（推理投入程度）档位。

**新会话里 `/implement #2` 干了一件完全不相干的事。**

代理把 `#2` 对上了上下文里另一个带编号的清单，比如一个待办文件或检查清单，而不是配置好的跟踪器。`implement` 现在会从 issue 跟踪器取回传入的引用（连带它的规格，如果有），开工前说出工单标题，引用有歧义时开口问。核对那个标题是不是你想要的工单；传 issue 的 URL 或 `owner/repo#2` 能彻底消除歧义。

## 正常工作的表现

- 会话开头是读工单或规格、复述它要构建什么，而不是问你要构建什么。
- 你能在执行轨迹里看到一次真实的 `tdd` Skill 工具调用，而不只是差异里冒出来的测试。
- 类型检查和单个测试文件在运行期间反复执行，完整套件在临近结束时跑一次。
- 运行不需要你催促就走到了当前分支上的一次提交。
- 差异是一张工单的量：穿过每一层的纵向切片，不是几张工单扫在一起。

## 它在体系中的位置

`implement` 是主链的构建步骤：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

它的邻居是 [to-tickets](https://aihero.dev/skills-to-tickets)（产出它消费的工单、声明决定顺序的阻塞边）、[tdd](https://aihero.dev/skills-tdd)（它在每条接缝内部驱动的技能）、[code-review](https://aihero.dev/skills-code-review)（它在提交前运行的技能）。它坐在规划类技能的下游，并且信任它们：交到它手里的东西，它不会重新验证形状，所以一张结构糟糕的地图或一张按横向分层的工单，会照写的样子被构建出来。

正因为这份信任，[wayfinder](https://aihero.dev/skills-wayfinder) 是在 [to-spec](https://aihero.dev/skills-to-spec) 处汇入这条链的，而不是把它的地图直接灌进 `implement`。只有当工作量结果证明很小时，才从地图直接跳到 `implement`。

拿不准自己在哪条流程里时，[ask-matt](https://aihero.dev/skills-ask-matt) 是整套技能之上的路由器。
