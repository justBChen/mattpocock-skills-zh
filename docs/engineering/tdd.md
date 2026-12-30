## 它的功能

`tdd` 以测试先行的方式构建功能或修复缺陷：先写一个失败的测试，然后只写刚好让它通过的代码，再做下一个行为。它还带着让这套循环产出"值得保留的测试"的标准：什么是好测试、测试放在哪、mock 是干什么的，以及让测试套件一文不值的三种反模式。

未经你事先同意的接缝，它一个测试都不写。任何测试存在之前，它先说出自己打算在哪些公开边界上测试，然后停下等你确认。测试的精力是有限的，这一步就是把精力花在关键路径上，而不是每一个边界情况上。还有一点：`tdd` 是一份**参考资料**，不是驱动器。它装着循环的规则，而运行那个[会话](https://www.aihero.dev/ai-coding-dictionary/session)、把规则用起来的是别的东西（你，或者 [implement](https://aihero.dev/skills-implement)）。

## 什么时候用它

输入 `/tdd`，或者任务匹配时[代理](https://www.aihero.dev/ai-coding-dictionary/agent)会自动使用它：以测试先行的方式构建功能或修复缺陷，或者你说出 "red-green-refactor"。

用它的时机：有一个具体行为要构建，有输入和可观察的输出，而且你想要扛得住重构的测试。

| 你的处境 | 该去哪 |
| --- | --- |
| 一个输入输出都已定义的行为（业务逻辑、请求响应约定、一次转换、一项校验） | `tdd` |
| 行为本身还没定下来 | [to-spec](https://aihero.dev/skills-to-spec)，它在写任何代码之前还会把测试接缝商定好 |
| 问题其实是接口的形状，不是测试 | [codebase-design](https://aihero.dev/skills-codebase-design) |
| 你有[规格](https://www.aihero.dev/ai-coding-dictionary/spec)或[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)，想让整个构建替你跑 | [implement](https://aihero.dev/skills-implement)，它按工单驱动 `tdd` |
| 配置、接线、胶水代码、类型标注、纯 CRUD 转发 | 这里没有一个合适；见下文的公开缺口 |

最后一行是一个真实缺口。技能决定接缝放*哪里*，但其中没有任何东西决定一个改动*值不值得*走这套循环。在一个没有独立事实来源可供断言的改动上跑它，你得到的就是复述实现的测试：那正是技能警告过的同义反复反模式，只是从另一个方向到达。记录在 [issue #746](https://github.com/mattpocock/skills/issues/746)，还开着。它关闭之前，这个判断由你自己做，或者把规则写进你的 `CLAUDE.md`。

## 前置条件

[codebase-design](https://aihero.dev/skills-codebase-design) 需要已安装。`tdd` 以前自带深模块和接口设计的注释；v1.0 删掉了它们，换成这个共享技能，`tdd` 现在使用它的接口设计词汇。别的都不需要；本技能[无状态](https://www.aihero.dev/ai-coding-dictionary/stateless)，不写任何自己的文件。

## 循环，以及它运行所在的接缝

技能立足于三个词。

**红绿（red-green）。** 写失败的测试，然后只写刚好让它通过的代码。不要为下下个测试写代码。没有重构阶段：技能在 2026 年 6 月去掉了它，因为代理几乎从不执行那一步，也因为评审和实现分成两个会话效果更好。重构归 [code-review](https://aihero.dev/skills-code-review) 管。

**纵向切片（vertical slice）。** 在一条接缝上写一个测试，然后写最小实现，然后重复。第一个循环是一颗**[曳光弹](https://www.aihero.dev/tracer-bullets)**（tracer bullet，指窄而完整、能从头到尾打通一条路径的切片），证明单条路径端到端可行。反面是横向切片：先写全部测试，再写全部代码。成批写的测试验证的是*想象中*的行为：它们检查的是东西的形状，不是用户做的事，而且在你理解实现之前就把你锁进一个测试结构里。

**事先商定的接缝（pre-agreed seam）。** 接缝是你在那里观察行为、但不伸进内部的公开边界。这条规则没有例外：未经确认的接缝上不放测试。在完整链条里，接缝在更早的 [to-spec](https://aihero.dev/skills-to-spec) 阶段商定："`/tdd` 被告知只在事先商定的测试接缝上工作，`/code-review` 检查是否只用了商定过的测试接缝。"单独调用时，`tdd` 直接问你。

这套循环写来防住三种反模式：

| 反模式 | 识别特征 |
| --- | --- |
| 与实现耦合 | 重命名一个内部函数测试就坏，虽然行为没变。mock 了内部协作对象、断言了调用次数、用数据库查询代替接口来做验证。 |
| 同义反复 | 期望值按代码计算它的方式算出来，测试构造出来就通过。期望值必须来自别处：一个已知正确的字面量、一个手工算出的例子、规格。 |
| 横向切片 | 一批测试在任何实现之前就落地了。 |

mock 只用于系统边界：外部 API、时间、随机数，有时是文件系统或数据库。永远不要 mock 你自己的模块。

## 常见问题

**它为什么不重构？描述里写的是 "red-green-refactor"。**

因为重构那一步被删了，描述没跟着改。删除是有意的：代理几乎从不做那一步，而且实现和评审放在分开的会话里效果更好。结果还算不算教科书意义的 TDD，不如这套循环能不能产出更好的代码重要。触发词和正文不一致这件事记录在 [issue #589](https://github.com/mattpocock/skills/issues/589)，还开着，所以 "red-green-refactor" 作为触发本技能的短语继续有效。你拿到的是红绿循环，重构在 [code-review](https://aihero.dev/skills-code-review) 里。

**它让我选一个测试接缝，我完全不知道该选哪个。**

这是本技能被报告最多的摩擦点（[issue #607](https://github.com/mattpocock/skills/issues/607)）。提示词只按名字列出候选接缝，关于每个接缝能抓到什么、漏掉什么一个字没有，所以你其实是在标签之间做选择。还没有已发布的修复。实用的绕法是回答之前先问代理取舍：组件级接缝会漏掉什么、集成接缝能抓到什么、后者慢多少。这也是链条在 `to-spec` 里提前商定接缝的原因：在那里你看到的是整个功能，不是一条提示词。

**它先写了实现再写测试，可技能说先红。**

会发生。一位用户就这个追问[模型](https://www.aihero.dev/ai-coding-dictionary/model)，得到一个少见的诚实回答："我知道技能说'一次一个测试，看着它因为正确的理由失败'。我读了。我只是回到了我的老习惯。"技能接受这一点：没有任何指令能让代理百分之百遵守，而更严格的措辞换来的收益很小，损失的是代理的创造性。就算代理不严格遵守，这套循环仍然值得跑，因为整体结果仍然更好。某个切片必须严格执行的话，盯住那次运行，别指望技能能强制。

**它该先写浏览器测试或端到端测试吗？**

通常不该，而技能不会拦。一位用户报告代理先写了一个 Playwright 测试，然后花很长的循环反复重跑它，最后断定是*测试*坏了，可那个功能根本还不存在。浏览器测试慢到让红绿反馈循环入不敷出。在你仓库的 `CLAUDE.md` 里写明：浏览器测试放在行为跑通之后。

**`/tdd` 能替代 `/implement`，或者课程里的 `/do-work` 吗？**

不能。`/tdd` 记录的是方法论；`/implement` 是一个简单的工作、反馈、提交循环，是 `/do-work` 的直接替代。课程里单一的 `/do-work` 步骤现在拆到了 `/implement`、`/tdd` 和 `/code-review` 三个技能里。如果你问的是对着一张工单该跑哪个，答案几乎总是 `/implement`。

**深模块和接口设计的指导内容去哪了？**

进了 v1.0 的 [codebase-design](https://aihero.dev/skills-codebase-design)，做了泛化以便多个技能共享一套词汇。`refactoring.md` 同一时间离开；重构现在是 [code-review](https://aihero.dev/skills-code-review) 的事，那个技能带着 Fowler 的坏味道基线。

**它知道我其他的工单吗？**

不知道。对着一张工单跑时，它可能提出本属于兄弟工单的工作，因为它看不到 issue 图的其他部分（[issue #129](https://github.com/mattpocock/skills/issues/129)）。这不是 `tdd` 的职责。把规格和工单一起传给它有帮助；一开始就把工单切到合适大小，帮助更大。

## 正常工作的表现

- 任何测试文件存在之前，它停下、说出自己打算在哪些接缝上测试，然后等。
- 一个测试出现、报红、拿到刚好让它通过的代码，然后下一个测试才出现；不是一批测试跟着一批代码走。
- 测试名读起来是能力（"user can checkout with valid cart"），不是内部结构（"checkout calls paymentService.process"）。
- 断言里的期望值是能追溯到规格的字面量，不是按代码的计算方式重算出来的值。
- 重命名一个内部函数，测试套件里什么都不坏。
- mock 只出现在外部边界（支付 API、时钟），从不包在你自己的模块外面。

## 它在体系中的位置

`tdd` 在主链的构建步骤内部运行；它自己不是独立的一步：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

[to-spec](https://aihero.dev/skills-to-spec) 提前商定测试接缝，[implement](https://aihero.dev/skills-implement) 按工单驱动 `tdd`，[code-review](https://aihero.dev/skills-code-review) 事后检查是否只用了商定过的接缝，并接手 `tdd` 不再做的重构。它的另一个邻居是 [codebase-design](https://aihero.dev/skills-codebase-design)，`tdd` 使用的接缝和深模块词汇的共享来源。你也可以单独取用它：每当有一个具体行为要构建、又没有完整规格在场时。拿不准当前处境该用哪个技能时，[ask-matt](https://aihero.dev/skills-ask-matt) 为你路由。
