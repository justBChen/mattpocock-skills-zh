## 它的功能

`grill-with-docs` 就一个计划或设计对你进行盘问，直到你和[代理](https://www.aihero.dev/ai-coding-dictionary/agent)对它有同一个理解，并在盘问过程中把词汇和重大决定写进你的仓库。它跑的盘问和 [grill-me](https://aihero.dev/skills-grill-me) 相同（问一轮，等你回答，再问下一轮），只是对象指向一个代码库。

它是**[有状态的](https://www.aihero.dev/ai-coding-dictionary/stateful)**。其他每个盘问技能把[会话](https://www.aihero.dev/ai-coding-dictionary/session)留在你脑子里；这一个在磁盘上留下文件。一个词定下来，技能立刻把它写进 `GLOSSARY.md`，不攒到最后批量写。一个决定过了三道门槛，技能把它写成一份 ADR（架构决策记录）。这就是全部区别，而人们用这个技能时的大部分麻烦也正是从这里来的：产物是真实仓库里的真实文件，所以它们可能在你以为存在的时候不存在，也可能在多人写入时互相跑偏。

## 什么时候用它

你输入 `/grill-with-docs` 来调用，代理不会主动使用它。

用它的时机是一次改动的开头：你在一个仓库里，计划还模糊，事情怎么称呼还没定下来。它是单会话工具。该用哪个盘问技能，取决于你面前有什么：

| 你手里有什么 | 该用 |
| --- | --- |
| 你根本不在一个工作目录里干活 | [grill-me](https://aihero.dev/skills-grill-me) |
| 一个仓库，加一个能在单会话内定下来的改动 | `grill-with-docs` |
| 一个单会话装不下的工作（全新构建、大功能） | [wayfinder](https://aihero.dev/skills-wayfinder) |
| 一个完全没有领域文档的仓库，也没有具体功能要做 | `grill-with-docs`，对象对准仓库而不是某个改动 |
| 一个决定卡在别人脑子里的知识上 | [to-questionnaire](https://aihero.dev/skills-to-questionnaire) |

和 wayfinder 的分界归结为会话数：单会话规划用 `/grill-with-docs`，多会话规划用 `/wayfinder`。

## 前置条件

技能往你的仓库里写，所以你要挑一个写坏了也不致命的地方。定下来的词写进根目录的 `GLOSSARY.md`；如果根目录有 `GLOSSARY-MAP.md` 标明仓库是多上下文的，就写进相关上下文的 `GLOSSARY.md`。决定写进 `docs/adr/`。两处都是用到了才创建，第一个词或决定定下来之前什么都不存在，所以你不需要提前准备任何东西。

它还需要另外两个技能在场，因为它自己的 `SKILL.md` 只有一行，活全委派给它们：[grilling](https://aihero.dev/skills-grilling) 提供盘问，[domain-modeling](https://aihero.dev/skills-domain-modeling) 提供写入。只装 `grill-with-docs`，你得到的是一个干不了活的技能。

## 书面痕迹

一次会话产出三样东西，它们的地位不一样。

| 定下来的是什么 | 落到哪里 |
| --- | --- |
| 一个词：项目对某个东西自己的叫法 | `GLOSSARY.md`，随写随记，定下来的那一刻就写 |
| 一个难以回头、没有背景会让人意外、并且是真实取舍的决定 | `docs/adr/` 下的一份 ADR |
| 你定下的其他一切 | 只留在对话里，别处没有 |

第三行是最容易让人栽跟头的。`GLOSSARY.md` 只是词汇表：不装实现细节、不装[规格](https://www.aihero.dev/ai-coding-dictionary/spec)、不装草稿笔记。一份 ADR 需要三个条件同时成立，所以大部分决定不够格，大部分会话一份 ADR 都不产出。一次会话产出了更锋利的词汇表和零份 ADR，这是按设计在正常工作，但这意味着你们达成的大部分共识只存在于达成它们的那个[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)里。所以要把同一场对话交给 [to-spec](https://aihero.dev/skills-to-spec)，不要[清空](https://www.aihero.dev/ai-coding-dictionary/clearing)它。

词汇表是主要产出。这个技能构建的是领域语言：项目自己的用词，商定一次，你、代理和你的同事就不用再反复推敲。不是所有人都同意这能提升代理表现。最强的反对意见是：一个术语和它的大白话展开，从[模型](https://www.aihero.dev/ai-coding-dictionary/model)那里拿到同样的结果，词汇主要缩短的是共享它的人与人之间的沟通。按这种看法，词汇表仍然有价值，只是价值归了人。

## 常见问题

**我该用这个还是 `/wayfinder`？**
范围说了算。单会话能定下来的事都用这个；工作量大到一个会话装不下时用 [wayfinder](https://aihero.dev/skills-wayfinder)，它会先把工作绘成一张由决定[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)组成的地图。wayfinder 更慢更重，对一个范围清楚的功能动用它是常见错误。它不替代本技能：地图上适合盘问的部分，它会发起一次盘问会话来做。

**它跑完了，但 `GLOSSARY.md` 和 ADR 都没出现。**
有两个已知原因。第一个是什么都不够格：ADR 需要三道门槛全过，一次没有新词汇的改动会话没什么可写的。第二个是真实缺陷。技能运行在另一个编排层里面时（一个规格驱动开发的包装器、一个多代理框架、一条把它当作别人流水线里一步来调用的规则），用户报告写文件的那一半悄悄没发生，盘问却照常进行。这个缺陷已立案，没修复。如果你处在那种环境里，先检查工作目录，再信这次会话的产出。

**它一次把所有问题全问了，没有建议，还从没提过 `GLOSSARY.md`。**
那是技能没能加载它的两个依赖。因为 `SKILL.md` 只是一行委派，一个没拿到 [grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling) 的代理只能靠猜来理解盘问是什么，你就得到一次性倒出来的全部问题，毫无结构。部分加载更让人困惑：`grilling` 加载了，`domain-modeling` 没有，你得到一场不错的盘问和零书面痕迹。发生频率取决于模型和 [effort](https://www.aihero.dev/ai-coding-dictionary/effort)（推理投入程度）档位，这是本技能被报告最多的问题。怀疑发生了就直接问代理加载了哪些技能。

**我其他那些决定都去哪了？**
只进了对话。这是关于本技能最严重的未解决抱怨。词汇表不是规格，大部分答案挣不到一份 ADR，而且没有任何记录把每个定下来的答案连到一份规格、一张工单和一个测试。后续步骤会把精确答案（顺序保证、否定性要求、数值默认值）软化成更弱的文字，结果看起来完整，却把你定下的东西丢了。目前的办法是保住这次会话，直接喂给 [to-spec](https://aihero.dev/skills-to-spec)。然后拿规格对照你自己的答案重读一遍，别假设它都记下了。

**我能把它指向一个完全没有文档的既有仓库吗？**
能。对一个没有 ADR、没有领域语言、没有设计原则的代码库，这就是该用的技能：调用它并说"帮我的仓库补文档"。用户经常把它和 [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 搭配，用来建立或修复 `GLOSSARY.md`。做好掌舵的准备：它读代码，就发现的东西问你，由你决定代码库里已有的词哪些是对的。

**会话结束后我该做什么？**
技能的收尾留言经常是开放式的，这是已知问题。在主流程里，答案是 [to-spec](https://aihero.dev/skills-to-spec)，在同一场对话里接着跑。如果改动小到可以立刻构建，直接去 [implement](https://aihero.dev/skills-implement)。

**为什么叫这个名字？**
没人对这个名字满意。有一个未关闭的建议要把它改名为 `grill-domain-model`，那个名字对行为的描述更准确。此事没有任何进展。如果改名落地，文档页会跟着搬，URL 会变。

## 正常工作的表现

- `GLOSSARY.md` 在会话*过程中*一词一词地变化，不是最后一整块冒出来。
- 词汇表读起来是纯词汇（你项目的词加紧凑的定义），不含实现细节或规格式的行文。
- 代码库自己答得上的问题靠读代码解决，不来问你。
- 你拿到很少或没有 ADR，拿到的那几份都是"再争一遍会让你恼火"的决定。
- 你用过的某个词被它挑战，原因是你现有的词汇表对那个词的定义不同。

## 它在体系中的位置

`grill-with-docs` 是主构建链的起点：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

任何东西被写成规格之前，它先运行。它产出共享理解和定下来的词汇，[to-spec](https://aihero.dev/skills-to-spec) 随后据此合成规格，不再重新盘问你。它的近邻是 [grill-me](https://aihero.dev/skills-grill-me)（同样的盘问，没有仓库、没有文件）和 [domain-modeling](https://aihero.dev/skills-domain-modeling)（它驱动的词汇表加 ADR 纪律）；两者都用 [grilling](https://aihero.dev/skills-grilling) 这个基元来做盘问。在它上游，[wayfinder](https://aihero.dev/skills-wayfinder) 负责单会话装不下的工作，还能把地图的一部分交回给它。拿不准该用哪个技能或哪条流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 为你路由。
