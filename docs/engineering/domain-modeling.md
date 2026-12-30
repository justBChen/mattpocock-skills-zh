## 它的功能

`domain-modeling` 在你做设计的过程中建立并打磨项目的**统一语言**（ubiquitous language，指团队和代理共用的固定用词）。碰到与词汇表冲突的词，它会挑战；你用了含糊词的地方，它要一个精确的词；一个关系，它拿具体场景来检验，直到边界完全清楚。

它是**主动的**纪律，不是被动的。任何技能都可以读 `GLOSSARY.md` 借用词汇；本技能用于你正在*修改*模型的时候，这也是它会打断你的原因。你在对话中途把一个词定下来的那一刻，它就把这个词写进 `GLOSSARY.md`，不会攒到最后再产出一份整齐的词汇表。最后一次性写出来的词汇表只是一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)的摘要；随写随记的版本才是会话的产出。

## 什么时候用它

输入 `/domain-modeling`，或者任务匹配时代理会自动使用它。实际用下来，自动调用是这个技能最弱的一环：`grill-with-docs` 或 `wayfinder` 说要加载它时，[模型](https://www.aihero.dev/ai-coding-dictionary/model)经常只加载了 `grilling`，把它跳过去。一次[盘问](https://www.aihero.dev/ai-coding-dictionary/grilling)会话跑完而 `GLOSSARY.md` 一点没变，发生的就是这种情况。所以调用时，把它和另一个技能一起点名。

当*用词*本身就是问题时用它：

| 处境 | 动作 |
| --- | --- |
| 两个人对 "cancellation" 的理解不同 | `domain-modeling`：定下标准词，把另一个列在 `_Avoid_` 下 |
| "Account" 在三个文件里干着三份活 | `domain-modeling`：把它拆成 Customer 和 User |
| 你刚做了一个难以回头的架构选择 | `domain-modeling`：如果这个选择过了门槛，它会提出写一份 ADR |
| 问题在模块的*形状*：接缝放哪、接口多深 | [codebase-design](https://aihero.dev/skills-codebase-design) |
| 你想在开工前让整个计划被盘问一遍 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，它在底下驱动本技能 |
| 你只想查一个词，不想改它 | 什么都不用。读 `GLOSSARY.md`。它就是一个文件。 |

## 前置条件

不需要任何前置准备。技能往两个地方写，两处都是用到时才建：

- 仓库根目录的 **`GLOSSARY.md`**。你定下第一个词时技能才创建它。如果仓库根目录有 `GLOSSARY-MAP.md`，词就写进地图指向的各个上下文的 `GLOSSARY.md`。
- **`docs/adr/`**。第一份过了门槛的 ADR 出现时技能才创建它。

开始前不需要存在任何东西，技能也不会提前创建任何东西。

## 两种产物，两条门槛

词汇表和 ADR 的写入门槛不一样。这个技能的大部分麻烦，都来自把两者搞混。

| | `GLOSSARY.md` | `docs/adr/NNNN-slug.md` |
| --- | --- | --- |
| 装什么 | 词。一个东西**是什么**，一两句话说清，被否决的同义词列在 `_Avoid_` 下 | 一个决定，一到三句话：背景、选择、理由 |
| 写入门槛 | 一个含糊的词定成了标准词 | **三条全中**：难以回头、没有背景会让人意外、是真实取舍的结果 |
| 何时写 | 随写随记，词一定下来就写 | 只提出建议，不擅自写 |
| 永远不装 | 实现细节、[规格](https://www.aihero.dev/ai-coding-dictionary/spec)、草稿笔记、通用编程概念 | 本次会话每个选择的流水账 |

ADR 的三条检验少中一条就不写 ADR。轻易能撤销的决定迟早会被撤销；不让人意外的决定没人会问；没有真实备选方案的决定，记下来只是记下你做了件显而易见的事。

`GLOSSARY.md` 的规则最要紧，因为它在实践中最容易破。**它是词汇表，仅此而已。** 没人盯着的话，模型会把"写入 `GLOSSARY.md`"当成把你给的每个答案都存下来的许可，文件就变成一份滚动的规格。这是本技能被报告最多的问题，跨了好几个模型。

## 交叉核对，以及它核对到哪为止

你嘴里说出某个东西如何工作时，技能会去核对代码，把矛盾当面指出来。*"你的代码取消的是整个 Order，但你刚说支持部分取消，哪个对？"* 技能让语言和代码先达成一致，然后才改其中任何一边。

它交叉核对的对象只有**代码**和已提交的 `GLOSSARY.md` 与 ADR，别的都不查，比如它不搜你的 issue 跟踪器。你的团队几个月前在一个已关闭的 issue 里争论过命名冲突、定了案，技能不知道这件事，会把它当成新问题再提一遍。有一个[未关闭的请求](https://github.com/mattpocock/skills/issues/717)要修这件事。在那之前，绕开的办法是把指示写进你自己的 `docs/agents/domain.md`，技能已经会读那个文件。

## 常见问题

**我的 `GLOSSARY.md` 有 500 行，1000 行，3000 行了，怎么办？**
体积只是症状。病根是文件收进了实现细节和本就不该进词汇表的决定。修法是直接下指令：`/grill-with-docs make my GLOSSARY.md more concise and remove any implementation details from it`。对着一个臃肿的文件跑一遍，大部分内容会消失。只有当文件已经精简、却仍覆盖两个读者不想同时装进脑子的领域时，才用 `GLOSSARY-MAP.md` 拆分。拆一个臃肿文件，只会得到好几个臃肿文件。技能在这方面的约束还不够强，防不住一开始的膨胀，跟踪此事的 issue 还开着。

**我需要 `GLOSSARY.md` 还是 `GLOSSARY-MAP.md`？**
从一个 `GLOSSARY.md` 开始。按[限界上下文](https://martinfowler.com/bliki/BoundedContext.html)（bounded context，模型和用词自洽的领域边界）来数，不是按包数：一个有二十个包的 monorepo 可以共用一套语言。当同一个词在仓库的两个部分含义不同、而且两个含义都对时，改用 `GLOSSARY-MAP.md`。要拆分就跑 `/domain-modeling split GLOSSARY.md by bounded context`。每个上下文得到自己的 `GLOSSARY.md`，仓库根目录的地图链接到它们。

**为什么叫 `GLOSSARY.md` 而不叫 `CONTEXT.md`？**
1.3.0 之前它就叫 `CONTEXT.md`（以及 `CONTEXT-MAP.md`）。这个文件是词汇表、仅此而已，所以 `GLOSSARY.md` 把话说明白了，而且一位读者的说法是："在 AI 代理这里，什么都是[上下文](https://www.aihero.dev/ai-coding-dictionary/context)"。如果你的仓库还留着 `CONTEXT.md`，重跑 `/setup-matt-pocock-skills`：它会提出用 `git mv` 移动文件并更新 `docs/agents/domain.md`。整套技能都找 `GLOSSARY.md`，保留旧名字意味着要给所有技能打补丁。

**`/ubiquitous-language` 去哪了？**
它被移除了，而且不是弃用而是直接删掉。它的职责并入了 `domain-modeling`，后者持续维护整个模型，而不是从一次对话里倒出一份词汇表。用词强制执行现在更重要了，不是更不重要。它在盘问、triage 和绘图的底下运行，而不是作为一个你得记得单独跑的环节。

**怎么给一个没有词汇表的代码库弄一份词汇表？**
明确提出要求，不要等它慢慢积累。`/grill-with-docs help me scaffold my existing repo with a GLOSSARY.md` 是文档给出的路径。做好被长时间盘问的准备。一位用户报告说文件成型之前被问了 50 多个问题。对既有代码库来说，靠顺带使用来积累词汇表太慢了。

**我能保留领域模型、但用自己的 ADR 格式吗？**
目前不能顺畅做到。词汇表那一半和 ADR 那一半装在同一个技能里发布，所以一个已有 ADR 规范的团队（不同模板、不同位置、不同命名）拿到的指令会和自家风格冲突。现在的选项是把技能复制到本地再改，或者在你仓库自己的代理文档里覆盖 ADR 约定。把两半拆开是[一个未关闭的请求](https://github.com/mattpocock/skills/issues/557)。

**词汇表真的值回成本吗？它多一份要评审的产物，还会过时。**
有时确实不值。DDD（领域驱动设计）离实现越近就越没用处。回报在上游，在命名和概念对齐，不在聚合和分层的仪式。同义词管控在命名边界上最要紧：模块名、表名、状态枚举、issue 标题、CLI 命令；在普通行文里就没那么要紧。还有一种反对意见：领域词压缩的是*已经共享这些词的人与人之间*的沟通，而代理对大白话描述的反应是一样的。按这种看法，词汇表的价值是让你和你的评审者跟上代理在做什么，而不是让代理干得更好。只有一天的构建就跳过它。还有一条：没人评审、由代理自己写出的词汇表比没有更糟，它会充满自信的断言，后续会话把它们当成真的。

**它能把我含糊的提示词转成领域语言吗？**
不能，也没有做这件事的技能计划。你自己都不懂的领域语言，写下来也没有意义。这个技能是在你已经有理解之后强制精确；它不会发明你没有的词汇。相关的陷阱是不做建模却用领域词：正确的名词盖在错误的概念上，产出的东西读起来对，其实不对。

## 正常工作的表现

- 它会打断你的话，问你说的是两个东西里的哪一个，而不是自己挑一个继续走。
- `GLOSSARY.md` 在对话**过程中**变化，不是最后一口气冒出来。
- 它拒绝为一个明天就能撤销的东西写 ADR，并说出三条检验里哪条没过。
- 新条目用一两句话定义一个东西*是什么*，并在 `_Avoid_` 下列出你放弃的词。
- 当你的代码和你的说法不一致时，它把你的代码原样引给你看。
- `GLOSSARY.md` 变短的次数和变长的次数差不多。

## 它在体系中的位置

`domain-modeling` 是一个**由模型调用的参考资料**，它在其他技能*底下*运行的次数多于单独运行。[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 在盘问会话里驱动它，[wayfinder](https://aihero.dev/skills-wayfinder) 绘图时加载它，[triage](https://aihero.dev/skills-triage) 用它让[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)保持项目自己的用词，[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 在决定落定时调用它。最近的兄弟技能是 [codebase-design](https://aihero.dev/skills-codebase-design)。两者合起来是垫在所有东西底下的词汇层：本技能管*领域*用词，那个管模块*形状*。它也可以直接调用：你想要这套纪律、又不想承诺走某个通常会加载它的技能的全部步骤时，就直接调它。拿不准该用哪个技能时，[ask-matt](https://aihero.dev/skills-ask-matt) 为你路由。
