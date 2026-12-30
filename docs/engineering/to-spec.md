## 它的功能

`to-spec` 把你刚进行完的那场对话收拢成一份**[规格](https://www.aihero.dev/ai-coding-dictionary/spec)**，把它作为一个单独的 issue 发布到你的事项跟踪器上。

它不访谈你。你调用它的时候，该决定的已经决定完了。所以它只合成已知的内容（来自对话串、代码库、你的 `GLOSSARY.md` 和 ADR），不开新一轮提问。规格记录你已经做出的决定，它不是做新决定的地方。

## 什么时候用它

你输入 `/to-spec` 来调用；[代理](https://www.aihero.dev/ai-coding-dictionary/agent)不会主动使用它。

当构建大到一个代理[会话](https://www.aihero.dev/ai-coding-dictionary/session)装不下、必须拆到好几个会话里时用它。这就是全部触发条件：

| 你处在什么位置 | 该跑什么 |
| --- | --- |
| 你什么都还没决定 | 先 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 已决定，工作量装得进一个[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window) | [implement](https://aihero.dev/skills-implement)：跳过规格 |
| 已决定，工作要跨多个会话 | `/to-spec`，然后 [to-tickets](https://aihero.dev/skills-to-tickets) |
| 一张 [wayfinder](https://aihero.dev/skills-wayfinder) 地图已经清空 | `/to-spec #<map_issue>` |

## 前置条件

`to-spec` 把规格发布成一个 issue，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须先为这个仓库配好一个跟踪器和 triage 标签词汇。两种跟踪器都行：GitHub 这样的真跟踪器，或者 `.scratch/` 下的本地 markdown 文件，后者不需要任何额外设置。

## 规格是一份决定记录

规格存在的原因是上下文窗口会结束。你在[盘问](https://www.aihero.dev/ai-coding-dictionary/grilling)期间定了很多事：方案的形状、你们辩过的选择、你们刻意拒绝的东西。这一切都在一场你即将清空的对话里，规格就是把它们留住的东西。

所以规格不验证也不决定任何东西。它用你项目自己的词汇记录你决定过的东西，让一个全新会话能接手工作，不用你再解释一遍。规格里写了一句你从没说过的话，那就是缺陷。

## 先接缝，后行文

`to-spec` 动笔之前，先勾出这个功能将在哪些**接缝**（seam，观察行为而不伸进内部的公开边界）上被测试，并和你核对。它优先用已有接缝而不是新接缝，并且尽可能选最高处的接缝。一次改动的理想接缝数量是一个。

其他技能之后会用这些商定好的接缝：[tdd](https://aihero.dev/skills-tdd) 只在事先商定的接缝上工作；[code-review](https://aihero.dev/skills-code-review) 拿差异对照规格评审，所以一条没人商定过的接缝会以评审发现的形式冒出来。这两条连接都经过这份文档。这就是你应该在这里认真对待接缝讨论的原因，别把它留到实现阶段。

## 常见问题

**`/to-prd` 去哪了？**
就是本技能，v1.1 改的名。"Spec"（规格）现在是通篇统一使用的词，旧的 `to-prd` 标识不再有效，所以按新名字重装。旧词汇被 *spec* 和 *tickets* 这一对取代：规格是目的地和钉死目的地的那些决定，[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)是走到那里的步骤。你改方向时，删掉未完成的工单、保留规格。

**为什么规格会被打上 `ready-for-agent` 标签？我不想让代理照着它做实现。**
这个标签的意思是"不需要再分诊"：这份文档完整到代理可以照着干活。它标记的是一份输入，不是一张工作指令。但轮询 `ready-for-agent` 的[离开工位](https://www.aihero.dev/ai-coding-dictionary/afk)代理看不出这个区别：它们会试图在一次运行里构建整份规格，而不是领取工单切片。这是本技能被报告最多的问题。它改掉之前有两个绕法：在你的无人值守代理的提示词里明确排除父级规格，或者在 `/to-tickets` 跑完之后把标签摘掉。

**为什么不从盘问直接跳到 `/to-tickets`、跳过规格？**
很多时候你就该这么干。规格只有在多会话的工作里才值回它那一步。它的价值在于：工单是一次性的，规格不是。每张工单按一个全新[上下文窗口](https://www.aihero.dev/what-is-the-context-window)的大小来切、用完就删或关；规格留下来，作为记录这些工单背后推理的唯一场所。单会话的改动里，这什么都给不了你，你还多付一步合成的成本，而[模型](https://www.aihero.dev/ai-coding-dictionary/model)在那一步可能跑偏。直接从盘问去 `/implement`。

**我刚清完一张 wayfinder 地图，该喂给它什么？**
给它主地图 issue：`/to-spec #<map_issue>`，不是单独的决定工单。[wayfinder](https://aihero.dev/skills-wayfinder) 产出的是散在一张地图上的决定，不是交付物。`to-spec` 把它们收拢成一份你能照着构建的文档。你要是把地图直接灌进 `/implement`，就丢了这一步。

**规格是给我评审的，还是只给代理看的？**
主要给代理，而且它读起来就是这个样子：完整、致密、满是引用。你评审时读接缝那一节和范围外那一节就够了：在这两个地方，一个错误的决定现在抓出来最便宜、以后发现最昂贵。确实有人抱怨要通读全文，而且没有摘要模式。但如果规格让你意外，那是盘问太浅了，不是规格太长。

**工单开工之后，规格是冻结，还是让代理重写？**
没有任何东西保持它同步。实践中它就是"你当时所知道的东西"的一张快照，实现第一次教会你新东西的那一刻它就过时了。工作上线之后把它当一次性用品。你的 `GLOSSARY.md` 和 ADR 才是设计来长期存在的文件：实现期间学到该长期保留的东西，放那里，不要放一份改过的规格里。

**我的工作是重构或模块边界调整，不是功能。模板合身吗？**
不太合身，这是已知局限。模板重度依赖用户故事，而用户故事不适配架构工作。你会发现自己围绕一堆其实是关于接口和不变量的决定，写没人要过的故事。改用实现决定和测试决定那两节。长期的架构决定通过 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 记成 ADR，不要放在规格里。

**它会去跟踪器上查相关工作吗？会引用它遵守的 ADR 吗？**
两个都不会。它会读并遵守它触及区域的 ADR，但不链接它们。它也不会在动笔前搜跟踪器找重叠的 issue，所以一份规格可能重复别人已经立过的工作，而且没有任何东西警告你。那块区域热闹的话，先自己去跟踪器搜一遍。

**`/to-tickets` 读不了我的规格：它不停截断。**
跟踪器的 issue 可能无法完整返回一份非常大的规格，而且没有本地副本可用作替代。绕开这个问题：别在 `/to-spec` 和 `/to-tickets` 之间[清空](https://www.aihero.dev/ai-coding-dictionary/clearing)或[压缩](https://www.aihero.dev/ai-coding-dictionary/compaction)上下文。在同一个窗口里连着跑，`/to-tickets` 就不用再去取一次规格。

## 正常工作的表现

- 它开始动笔写，而不是问你新一轮问题。
- 动笔之前它先把接缝给你看，并且提的接缝数量尽可能少。
- 它用你项目的名词，不是泛泛的产品管理套话。
- 里面的每个决定你都记得自己做过，它没有为了填满某一节发明任何东西。
- 范围外一节列的是真实的东西。你拒绝掉的那些，通常是整页里最有用的几行。

## 它在体系中的位置

`to-spec` 是主构建链里的一步，但只在它的多会话分支上：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

上游，[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 做出那些本技能只负责记录的决定，一张清完的 [wayfinder](https://aihero.dev/skills-wayfinder) 地图在这里汇入链条。下游，[to-tickets](https://aihero.dev/skills-to-tickets) 把规格切成曳光弹工单，交给 [implement](https://aihero.dev/skills-implement) 构建。拿不准该用哪个技能或哪条流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 为你路由。
