## 它的功能

`codebase-design` 固定你设计模块时用的词：**模块**（module）、**接口**（interface）、**深度**（depth）、**接缝**（seam）、**适配器**（adapter）、**杠杆**（leverage）、**局部性**（locality）。它给每个词下精确定义，禁用松散的替代词（"component"、"service"、"API"、"boundary"），再给出几条由这些定义推出来的原则。

它是参考资料，不是流程。它不跑循环、不产出工件、从不停下来向你提问。其他所有涉及设计的技能都用它的词汇。单独使用时，它给你词汇，然后就结束。调用之前先明白这一点：如果你把一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)指向一个既没有流程也没有停止规则的技能，然后说"开始"，代理会自己发明一个流程。下面的常见问题会展示那种情况长什么样。

## 什么时候用它

输入 `/codebase-design`，或者当设计任务匹配时，代理会自动使用它。

什么时候用它：你已经知道要重新设计哪部分代码，需要想清楚它的形状，比如接缝放哪、接口能收多小、一次抽取能不能替调用方消掉复杂度。也用它来裁定关于某个设计词含义的争论。

有几个技能和它很接近，按你手里的问题来选：

| 问题 | 技能 |
|---|---|
| 一个模块的形状：它的接口、接缝、深度 | `codebase-design` |
| *领域用词*的问题："account" 有三种含义，两个人对 "cancellation" 的理解不同 | [domain-modeling](https://aihero.dev/skills-domain-modeling) |
| 你还不知道*该*重新设计哪个模块 | [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture)（负责找出候选的扫描） |
| 你想让设计被人辩驳，而不只是被命名 | [grilling](https://aihero.dev/skills-grilling) |
| 有一个具体行为要构建，你想要扛得住重构的测试 | [tdd](https://aihero.dev/skills-tdd) |

## 词汇表

词汇表就是这个技能的全部。技能定义每个词时都拿其他词做对照，并给每个词标出它要替代的说法。

| 词 | 含义 | 不要说 |
|---|---|---|
| **模块（module）** | 任何有接口和实现的东西。故意不限定规模：一个函数、一个类、一个包、一个跨层切片都算。 | unit、component、service |
| **接口（interface）** | 调用方为了正确使用它必须知道的一切：类型签名，加上不变量、顺序约束、错误模式、必需配置、性能特征。 | API、signature |
| **深度（depth）** | 接口上的杠杆：调用方或测试每学一单位接口，能驱动多少行为。**深**：小接口背后有大量行为。**浅**：接口几乎和实现一样复杂。 | 无 |
| **接缝（seam）** | Michael Feathers 的术语：一个可以在不改动该处代码的前提下改变行为的位置。它是接口的*位置*，位置放哪本身就是一个决定，和接缝后面放什么是两件事。 | boundary |
| **适配器（adapter）** | 在接缝处满足某个接口的具体实现。它命名的是一种角色，不是一类东西：内存假实现和 Postgres 仓储都是适配器。 | 无 |
| **杠杆（leverage）** | 调用方从深度得到的东西：每学习一单位接口获得的能力更多。 | 无 |
| **局部性（locality）** | 维护者从深度得到的东西：改动、缺陷和验证都留在一个地方，一次修复覆盖所有调用方。 | 无 |

注意技能*没有*把深度定义为实现行数与接口行数的比值，那是 Ousterhout 本人的定义。那个指标会奖励往实现里灌水，所以技能改用"深度即杠杆"的定义。

## 四条原则

- **深度是接口的属性，不是实现的属性。** 一个深模块内部可以由小的可替换部件搭成，只是调用方看不见。一个模块可以有供自己测试使用的内部接缝，同时在接口处只有一个对外接缝。
- **删除测试。** 设想删掉这个模块。如果复杂度消失了，这个模块只是一个透传。如果复杂度在 N 个调用方那里重新出现，这个模块挡住的是真实复杂度。
- **接口就是测试面。** 调用方和测试穿过同一条接缝。如果你想越过接口去测，说明模块的形状不对。
- **一个适配器意味着假想接缝，两个适配器意味着真接缝。** 在接缝两侧出现变化之前不要切接缝。只有单个适配器的接缝只是绕了一层。

有两个配套文件走得更远，技能按需读取，不是一开始就读。[DEEPENING.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DEEPENING.md) 把候选模块的依赖分成四类（进程内、本地可替换、远程但自有、真正的外部依赖），加深后的模块怎么跨接缝测试，取决于依赖落在哪一类。[DESIGN-IT-TWICE.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DESIGN-IT-TWICE.md) 派出并行的[子代理](https://www.aihero.dev/ai-coding-dictionary/subagent)，为同一个模块产出三份以上差异极大的接口设计，再按深度、局部性和接缝位置做比较。

## 常见问题

**在 TypeScript 里到底怎么构建深模块？**

这是关于本技能被问得最多的问题，而技能没有回答它。它定义了深模块*是什么*；可怎么阻止一个乱入的 import 越过接口伸进来，它什么都没说。[Issue #458](https://github.com/mattpocock/skills/issues/458) 说得很直白："就算我们对接口满意、它藏住了细节，等等。可我们怎么强制执行？我认为没有 lint 或明确的护栏，人和 LLM 都会随着时间把它弄乱。"那个讨论串里的回答给了三个选项。第一，包进一个类或 IIFE（立即执行函数），接受这个类会变得巨大。第二，做成 monorepo（单仓多包）里的一个包，接受 monorepo 的工具链。第三，用 [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) 这样的 linter 禁止绕过接口的 import。在这几种机制里，Effect 最好，dependency-cruiser 次之。仓库的 `in-progress/`（进行中）目录里有一个 `setup-ts-deep-modules` 技能，铺了一套 `src/packages/<name>/index.ts` 约定，但它是一个测试通道的技能，没有文档页，也不带任何 lint 规则。

**我把一个会话指向它，结果烧掉 10 万 [token](https://www.aihero.dev/ai-coding-dictionary/token)，重新设计了我从没提过的东西。**

这是已知问题，记录在 [issue #449](https://github.com/mattpocock/skills/issues/449)。这个技能可被模型调用，自我描述是词汇表，但内容里没有任何硬性停止点，拦不住代理把它当成可运行的流程。被告知"在 /codebase-design 里继续，推进那些未决事项"后，代理挑中了技能里最接近流程的部分：`DESIGN-IT-TWICE.md` 里的并行子代理。它把上一个会话已经梳理过的代码重新探索了一遍，干了很久才开口问问题。驱动型技能该有的护栏（检查点、一次只问一个问题、不自动前进），它一样都没有，因为它是参考资料。绕开的办法是调用一个驱动型技能（`/grill-with-docs`、`/improve-codebase-architecture` 或 `/tdd`），把 `codebase-design` 当作它的词汇表。这个 issue 还没关闭。

**`design-an-interface` 去哪了？有没有 `/interface-design` 技能？**

本技能替代了 `design-an-interface`，接管了它的全部内容，没有东西丢失。它的"设计两遍"技法（并行子代理产出差异极大的设计，出自 Ousterhout）以 `DESIGN-IT-TWICE.md` 的形式随本技能发布。另外，好几个人要求为深模块薄接口的理念做一个专门的 `/interface-design` 技能；本技能已经覆盖那套理念，不计划再做一个单独的技能。如果你是来找这两个名字里的任何一个，这一页就是了。

**这是不是一种文件结构约定，比如文件夹、桶文件、功能切片？**

不是。人们对此提出过多次反驳，技能没有改口。[Issue #95](https://github.com/mattpocock/skills/issues/95) 提议把一种形式化的分形树文件结构作为深模块的具体实现；回复是两者互相独立："深模块讲的是接口的设计、以及通过严格接口访问，和文件系统长什么样无关。用那种文件结构完全可能做出浅模块。"同一个话题在 #458 里也出现过："我觉得你可能把模块概念和文件系统绑得太紧了。文件系统当然可以作为模块形状的有用提示，但构建深模块不需要动用文件系统。"词汇表故意把**模块**定义成不限规模。

**`tdd` 真的在用这套词汇吗？**

现在用了，但很长时间里没用。v1.0 把 `tdd` 里的深模块行内注释删掉，换成了这个共享技能，可没人补上一个指路的引用，结果 `tdd` 自己定义了 "seam"，什么也不引用。现在指路的引用已经补进 `tdd`，当悬而未决的问题是接口形状而不是测试时，代理会跟着它走。`tdd` 仍然拥有"接缝"这个词，指你*在那里*写测试的边界；本技能拥有接缝背后的模块形状。

**设计两遍的模式在 Claude Code 之外能用吗？**

不能顺畅地用。`DESIGN-IT-TWICE.md` 写的是"用 Agent 工具并行派出 3 个以上子代理"，而 "Agent" 是 Claude Code 一个[工具](https://www.aihero.dev/ai-coding-dictionary/tool)的名字。仓库为其他 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)（运行代理的工具环境，例如 Codex）提供了元数据，那些环境里可能没有叫这个名字的工具。所以并行设计这一段的跨平台程度低于技能元数据的暗示。[Issue #564](https://github.com/mattpocock/skills/issues/564) 在跟踪这件事，还没关闭。

**我能往词汇表里加自己的概念吗，比如 connascence、module secrets、[渐进式披露](https://www.aihero.dev/ai-coding-dictionary/progressive-disclosure)？**

有人提过这些。[Issue #180](https://github.com/mattpocock/skills/issues/180) 想把 Parnas 的 module secrets（模块秘密）和 Page-Jones 的 connascence（共生耦合）加进来，作为"接缝处泄漏的*是什么*"的命名层，还附了可用的差异补丁；[issue #303](https://github.com/mattpocock/skills/issues/303) 提议在实现内部也做渐进式披露，让一个公开接口很深的模块内部也有结构。两个都开着，都没合并。已发布的词汇表故意收得很小，技能自己给了理由：用词一致才是全部意义所在，一个没人能一致使用的词比没有这个词更糟。

## 正常工作的表现

- 设计讨论不再出现 "component"、"service"、"boundary" 这些词，开始出现 "module"、"interface"、"seam"。
- 有人能指着一个拟议的抽取说出它是否通过删除测试，不含糊其辞。
- 提出一条接缝时，同时点名了第二个适配器，而不只有第一个。
- 对接口的讨论覆盖不变量、顺序和错误模式，而不只是类型签名。
- 调用它不会开启一个会话。如果代理仅凭 `/codebase-design` 就开始读文件、提重构方案，说明它把参考资料误当成了驱动型技能。

## 它在体系中的位置

`codebase-design` 是一个**随时可取用的独立技能**，是垫在工程技能底下的词汇层，不是任何链条里的一步。最近的邻居是 [domain-modeling](https://aihero.dev/skills-domain-modeling)：那是面向*问题领域*用词的平行参考资料，本技能面向的是模块形状。两者通常要一起用，因为给一个深模块起好名字，两样都用得上。另一个邻居是 [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture)：它扫描代码库找加深候选，每一个候选都用本词汇表写出来，所以它负责找到模块，你用本技能的词来设计它。拿不准该用哪个技能或哪条流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 为你路由。
