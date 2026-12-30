## 它的功能

`ask-matt` 是架在本仓库全部技能之上的路由器。你把当前的处境说给它听：一个不知道从哪下手的想法、一堆陆续报进来的缺陷单，或者一个拖得太久的[会话](https://www.aihero.dev/ai-coding-dictionary/session)。它会告诉你该用哪个技能、按什么顺序用，并指出这条顺序里哪些环节要人来拍板。

它只给推荐，给完就停。它不盘问、不写[规格](https://www.aihero.dev/ai-coding-dictionary/spec)、不打开文件，也不会直接触发它刚点名的技能；你拿到的只是下一步该输入什么，输入这个动作由你自己完成。它还是一份手写的本仓库技能地图，不扫描你实际装了哪些技能，所以你自己写的技能、别的作者的技能，它一概不做路由。

## 什么时候用它

你输入 `/ask-matt` 来调用；[代理](https://www.aihero.dev/ai-coding-dictionary/agent)不会主动使用它。

| 你的处境 | 路由器给出的结果 |
| --- | --- |
| 有个想法，不知道从哪开始 | 主流程的起点，以及这次构建是否小到可以跳过规格这一步 |
| 别人报来的缺陷和需求 | [triage](https://aihero.dev/skills-triage) 这个入口，以及为什么你自己生成的[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)不该走这个入口 |
| 两个看起来可以互换的技能 | 两者的分界线，而且这条线通常是一个具体判据，不是口味问题。[grill-me](https://aihero.dev/skills-grill-me) 还是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，看你有没有在一个工作目录里；[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 还是 [wayfinder](https://aihero.dev/skills-wayfinder)，看工作量能不能在一个会话内装下 |
| 会话拖得很长，要决定怎么处理[上下文](https://www.aihero.dev/ai-coding-dictionary/context) | 阶段边界处五个选项的排序树 |
| 你已经选好了某个技能 | 给不出有用的东西。直接去调用那个技能。 |

## 前置条件

路由器只点名技能，不管安装。它点到的每个技能你都得先装好，推荐才跑得起来；而且它只认识本仓库正式发布的那批技能。

依赖跟踪器的路线（triage、`to-spec`、`to-tickets`、`implement`）有一个前提：[setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 已经为仓库配好了 issue 跟踪器（记录和管理工作事项的系统，例如 GitHub Issues）。就算还没配，路由器也照样推荐，不会改口。

## 它给的是流程，不是单个技能

这个技能的核心词是**流程**（flow）：一条穿过多个技能的路径，而不是单个技能。你说完处境，路由器把你放到某条流程的某一步上。它给的不是"匹配到关键词的那个技能"，这是两种完全不同的回答。路线一共五种，技能文件里有完整描述：

- **主流程**：从想法到上线。先盘问，再规格、工单、实现（一次一张工单，或者用 [implement-spec](https://aihero.dev/skills-implement-spec) 把整张任务图并行做完）、评审，最后是 [retro](https://aihero.dev/skills-retro)，把这次构建学到的东西写回代理的运行环境。这条流程有两个分岔。一个是原型绕道，专门应付必须靠能运行的代码才能定论的问题。另一个是规格加工单的拆分，只有构建跨多个会话时，这个成本才值得付。
- **入口**（on-ramp）：用于先产生工作、再汇入主流程的处境：别人报来的缺陷单、坏掉的东西，或者模糊又庞大、一个会话装不下的工作。
- **代码库健康**：做保养而不是做功能。[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 扫描代码找可以加深的地方，每找到一处，就作为一个想法重新进入主流程。
- **独立技能**：不属于任何流程、单独使用的技能：原型、问卷、调研。
- **底下的词汇层**：两份参考资料，当问题出在用词而不是流程上时，其他技能会把它们拉进来。

## 阶段边界

这个技能还有一个关键概念：**阶段边界**。一个阶段就是会话内部的一段工作（[盘问](https://www.aihero.dev/ai-coding-dictionary/grilling)、实现、质检）。只有站在两个阶段之间的边界上，问"这份上下文怎么处理"才有意义；阶段中间没什么可决定的，要么继续做，要么把剩下的部分拆给[子代理](https://www.aihero.dev/ai-coding-dictionary/subagent)。

| 选项 | 什么时候选 |
| --- | --- |
| **继续** | 下一个阶段需要原封不动地使用这一阶段的产出，或者你还在[高效区](https://www.aihero.dev/ai-coding-dictionary/smart-zone)内。只有这个选项能让会话保持[第一手来源](https://www.aihero.dev/ai-coding-dictionary/primary-source)的身份，所以先排除它，再看别的 |
| **`/clear`** | 之前的内容全都可以丢弃。最便宜的选项，但选错了也无法撤销 |
| **[handoff](https://aihero.dev/skills-handoff)** | 有东西需要转移：新的 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)（运行代理的工具环境）、新目录、同事、阶段中途分出去的支线任务 |
| **子代理** | 任务范围收得足够紧，可以在你[离开工位](https://www.aihero.dev/ai-coding-dictionary/afk)期间跑完 |
| **`/compact`** | 以上都不适用时才轮到它。它是兜底选项，排序树经常走到这里结束 |

有两项人们经常选错，所以路由器给的是顺序，不只是列表。`/handoff` 看着像在上下文窗口之间转移的万能办法，其实不是：它只给你可携带性。`/compact` 排在最后而不是最前，因为它上面那四个选项，每一个都更便宜或更精准。

## 常见问题

**难道就没有一份按正确顺序排列的技能清单吗？**

人们一直在 README 里要这样一份清单，这个技能就是那份清单。一张静态表格会写 `wayfinder → to-spec → to-tickets → implement → code-review → retro`，但这个顺序对多数处境来说都是错的。真正值钱的是分支：有没有代码库、构建跨不跨会话、聊一轮能不能把问题定下来。代价是路由器靠手工维护，会落后于仓库：`/grilling` 上线很久之后，路由器才开始提它。

**它告诉我有一半技能没安装。**

这是已知缺陷，而且没修。路由器带你走的大部分技能都设置了 `disable-model-invocation: true`，harness 因此不会把它们放进注入代理上下文的技能清单里。代理拿那份清单当全集，于是报告这些技能缺失。有一次会话留下了记录：它宣称整条规格加工单流程根本不存在，改道去了裸的 `/grilling` 和 `/tdd`。插件的二十七个技能里有十六个带这个标记，所以这是常态，不是个例。技能其实都装好了。你照样输入斜杠命令就行，或者去看 `.claude-plugin/plugin.json`：那个文件才是"装了什么"的权威来源。

**它描述了某个技能的行为，但那个技能并不这么做。**

这也是真实存在的缺陷，同样没修。路由器回答问题靠的是它对每个技能的一行摘要，不是技能本身。有一份详细报告在一次会话里追到了三个实例，其中一个：它仅凭摘要"把讨论串变成规格"就建议跳过 [to-spec](https://aihero.dev/skills-to-spec)，而它从没打开过 `to-spec/SKILL.md`。每一次，它都要等用户反驳了才去核实，从不主动核实。那次跳过 `to-spec` 的代价是一次实打实的接缝核查没做，产出的工单也把工作量算少了。所以当路由器对另一个技能做出你要照着执行的说法时，先让它打开那个技能的 `SKILL.md`。地图完全没覆盖的问题也是同样道理，例如要不要用[计划模式](https://www.aihero.dev/ai-coding-dictionary/agent-mode)：那种回答是[模型](https://www.aihero.dev/ai-coding-dictionary/model)自己的推断，不是这里写下的内容。

**为什么它是一段段文字，而不是编号清单？**

这个抱怨有道理。有一个未关闭的 issue 提出：大部分路由是确定性的，叙述式写法让人难以扫读。不过你想要压缩版随时能要：说"直接给我顺序"就能拿到顺序。文字承载的是条件部分：分支在哪、哪里预期有人拍板、哪两步之间要清空或压缩上下文。一张平铺的清单丢掉的恰恰是这些。

**它能针对我自己的技能或其他作者的技能做路由吗？**

不能。有人提过三份独立提案，要做一个会读本地 `skills/` 目录、按你实际装了什么来推荐的路由器。`ask-matt` 不是那个东西。它是一套固定技能的手写地图，对你自己写的技能、从别处装的技能一无所知。

**它让我去改一个 SKILL.md。**

这个建议经常是对的，但改动很难留下来。有人问它怎么让 [implement](https://aihero.dev/skills-implement) 关闭工单，得到的答案是在技能里加一行；他照做了，问题马上现形：`npx skills update` 会覆盖这个文件，而插件安装是只读的。想长期生效，行为要写进你自己的 `CLAUDE.md` 或 `AGENTS.md`，或者在调用时直接说出来。写在提示词里的改动不怕更新。人们用这个办法把流程指向 Linear 而不是 GitHub，或者问它哪些未关闭的工单可以并行跑。

**它点名了一个我没有的技能，或者漏掉了一个我有的技能。**

先查更新日志里有没有改名，再下结论说技能没了。`writing-great-skills` 变成了 [writing-for-agents](https://aihero.dev/skills-writing-for-agents)，没有留别名；`to-prd` 变成了 [to-spec](https://aihero.dev/skills-to-spec)；`pathfinder` 变成了 [wayfinder](https://aihero.dev/skills-wayfinder)。还有四个技能直接退役，内容并进了接手的技能：`ubiquitous-language`、`design-an-interface`、`qa` 和 `request-refactor-plan`。如果它漏掉了一个你明明装着的技能，那就是上面说过的路由器自身滞后。

## 正常工作的表现

- 它说完"接下来输入什么"就停，不会自己动手开工。
- 它给的路线不只有一串技能名，还会说清哪里要清空或压缩上下文、哪里等着你评审。
- 两个技能很接近时，它说清该选哪个，也说清另一个为什么不适合你。
- 它对别的技能的行为下了说法，执行轨迹里就能翻到它读过那个技能 `SKILL.md` 的记录。
- 它给回的内容里，你认得出自己的处境，而不是一个凑得最近的通用场景。

## 它在体系中的位置

`ask-matt` 是一个**独立的路由器**，架在整套技能之上，永远不是链条里的一步。每一条链它都指得到，其他文档页也都链接回它，这样每一页都不用重画整张图。从这里出发，你最常落到的地方是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)（主流程的起点）或 [triage](https://aihero.dev/skills-triage)（外来工作的入口，区别于你自己发起的工作）。

对于它描述的那些技能，它是[第二手来源](https://www.aihero.dev/ai-coding-dictionary/secondary-source)。路由器和 `SKILL.md` 说法不一致时，以 `SKILL.md` 为准。
