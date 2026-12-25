# 编写文档页

`engineering/` 和 `productivity/` 下的每个技能都有一个面向人的**文档页**，位于 `docs/<bucket>/<skill-name>.md`。docs 目录树与 `skills/` 下这两个分类目录一一对应。页面发布在 `https://aihero.dev/skills-<skill-name>`；无论技能属于哪个目录，URL 一律是 `skills-<skill-name>`，所以 docs 路径只是仓库内部的组织方式。文档页不是技能本身，也不是 `SKILL.md` 的副本。只有这两个目录是正式发布目录；其余目录（`misc/`、`in-progress/`、`deprecated/`）不发布文档页。

这些技能大多是**用户调用**的：代理永远不会替你自动触发它们，所以*你自己*就是那个必须记住它们存在、记住何时该用的索引。这份记忆就是**认知负担**。文档页的职责就是减轻它：让一位读者围绕一个技能建立完整认识，能把它记在脑子里，知道什么时候用它，知道它在整个系统中的位置。全部文档页合起来构成一套分布式的路由，每个页面是其中一个节点。

每当有正式发布的技能被新增、重命名或改变行为时就要行动：创建或重新同步它的文档页。重命名时文件也要跟着改名（从 `docs/<bucket>/<old>.md` 改为 `docs/<bucket>/<new>.md`），因为发布 URL 跟随技能名；技能在 `engineering/` 和 `productivity/` 之间移动时，它的文档文件也要移到对应目录。`misc/`、`in-progress/`、`deprecated/` 下的技能没有文档页，因为这些目录都不是正式发布目录。技能从这些目录*移出*、进入 `engineering/` 或 `productivity/` 时获得文档页；反向移动时失去文档页。正式发布的技能被整个移除时，它的页面保留为**已归档**页面：正文保持原样，开头加一段引用块声明（`> **Archived.** ...`），写明它在哪个版本被移除、有没有替代技能，让已发布的 URL 一直可以访问。

因为这些页面发布在 `aihero.dev` 上，**所有链接都用绝对地址**：绝不用仓库相对路径。指向另一个技能的链接用 `https://aihero.dev/skills-<name>`；指向仓库内文件的链接用完整的 `https://github.com/mattpocock/skills/...` 地址。相对链接在仓库里能用，页面发布后就会失效。

页面不写 H1 标题。发布后的页面用 URL 短名（slug）作标题。

## 页面结构

按下面的模板填写，保持模板的小节顺序。**固定骨架**（`## What it does`、`## When to reach for it`、`## Where it fits`）每个页面都有。`## Prerequisites` 和自由发挥的正文小节只写这个技能自己需要的内容；其余一律删掉。

有四个小节让页面值得读：`What it does`、`When to reach for it`、`Common questions`、`It's working if`。前两个帮读者建立整体认识；后两个是页面从"概括技能"转向"回答读者自身情况"的地方。后两个各有一条达标线，写在下面；两条都达不到的页面算未完成，不能算完成但内容少。

**页面不写任何安装命令。**ai-hero 的页面模板会自己在正文上方渲染安装组件（一个复制按钮、单技能命令、整套技能命令和更新说明）。页面里再写一遍安装命令，读者就会看到同一条命令出现两次，而且两份会各改各的：之前每个页面手写的命令就曾经和旁边的组件内容不一致。安装措辞是站点的事，不是页面的事。要改就去 ai-hero 那边改；标准措辞存放在[标准安装块](./install-block.md)里。

<page-template>

## What it does

一到两段大白话。先用一句话说明这个技能的职责，然后写出**定义性约束**：让这个技能的行为区别于直觉默认做法的那一条事实（对 `to-spec` 来说：它不再访谈用户，只归纳已知信息）。写成平铺直叙的陈述句，绝不加 "The defining constraint:" 或 "The key thing:" 这类标签式前缀；那种套路读起来是凑数。这句话是整页最有价值的一句；绝不能省。

## When to reach for it

写清怎么用、什么时候用这个技能，两个节拍的内容，实际上两项都必须有：

- **调用方式。**写明是人输入命令触发，还是代理自动触发。用户调用技能的写法："You invoke this by typing `/<name>`, and the agent won't reach for it on its own."模型调用技能的写法："Type `/<name>`, or the agent reaches for it automatically when a task fits."
- **触发边界。**索引条目式的一句话："reach for this when …"。当技能容易和相邻技能混淆时，补上另一半："for <X> instead, use [<sibling>](https://aihero.dev/skills-<sibling>)."

## Prerequisites

可选：只有当技能必须先具备某些条件才能工作时才写这一节；否则整个标题都删掉。可写的内容：**它要写入的工作区**（`grill-with-docs` 这类带状态的技能会写 `GLOSSARY.md` 和 ADR；`teach` 会建一整个目录，所以要写清它写什么、写在哪）、**事先要完成的设置**（`triage`、`to-spec`、`to-tickets` 需要 `setup-matt-pocock-skills` 先配好问题跟踪器），或**仓库特有的工具**。无状态、在哪都能跑的技能没有前置条件，这一节直接删掉。

## <自由发挥的中间小节>

一到三个小节，用技能*自己的词汇*写，让读者一下子明白这个技能。标题按技能的特点自选：它运行的循环、它产出的成果物、它做的分岔决定、它专门消灭的那个反模式。不规定统一标题；技能之间差异太大，统一不了。

唯一不可协商的一条：**呈现技能的引导词（leading word，指代表技能核心思想的关键词）或定义性想法**（`tight` 反馈回路、`deep module`、用一次性代码回答设计问题、红绿）。这么做有两重回报：读者学会这个技能*是什么*，也学会之后想起*要用它*时脑子里出现的那个词。

## Common questions

读者真正会问的关于这个技能的问题，每个问题加粗，答案写在问题下面几行。不用子标题。

真实观察到的问题永远好过编出来的问题，所以动笔前先去搜集：

- **个人 wiki。**如果这台机器上存在 `~/repos/matt/personal-wiki` 目录，它是最丰富的来源。它的 `wiki/audience/` 区域按读者想要什么、讨论什么、**被什么搞糊涂**来组织：先读 `wiki/index.md` 拿到页面清单，再读与该技能相关的页面。每个页面都带 `sources:` 字段，回链到 X、Discord、GitHub 和邮件里的原始讨论串；wiki 是二手来源，所以要引用提问者的原话，不要引用 wiki 的转述。目录不存在时跳过这一条。
- **本仓库的 issue。**`gh issue list --repo mattpocock/skills --search "<skill-name>" --state all`。同一个问题被提过两次，文档页就欠读者一个回答。
- **`CHANGELOG.md`。**凡是改过名、移动过位置或改变过行为的东西，都会产生"它去哪了"的疑问，文档页要回答。

实在搜不到多少真实问题时，这一节也可以收录读者明摆着会问的问题，但**数量要对得起证据**。讨论热闹的技能配得上六个问题；冷门技能只有一两个，甚至一个都没有。把内容少的技能硬凑成和热门技能一样多，这一节就会塞满没人问过的问题，而编造的问题教不会读者任何东西。

按问题出现的频率排序，最尖锐的放最前，该说难听的就直说：一场特别长的拷问会话，通常说明范围定得太大了；让模型自己写技能，产出的东西就是啰嗦。没有值得回答的问题时，省略这个标题。

## It's working if

几条列表项，写明技能正常干活时读者会看到什么。每一条的达标线是：读者不用打开 `SKILL.md` 就能核对，信号出现在他自己的工作成果里，或眼前的执行记录里。"文档越改越好时反而越变越短"达标；"library 部分与 `template.sh` 逐字节一致"不达标，那是对技能内部实现的合规检查，只是借了这一节的名义。特征清晰时写这一节；特征含糊时省略这个标题。

## Where it fits

必有的一节。用一两句话把技能定位到整个系统里：

- **角色。**点名它是哪种：**流程链中的一步**（由 `grill-with-docs`、`to-spec`、`to-tickets`、`implement`、`code-review` 依次组成的链）、**只运行一次的设置**（`setup-matt-pocock-skills`）、**周期性维护**（`improve-codebase-architecture`，"每隔几天跑一次"），还是**随时可取的独立技能**（`diagnosing-bugs`、`prototype`、`handoff`）。独立技能的地图就是老老实实的一句话，这也远好过整节不写。
- **邻居。**写最重要的一两个相邻技能，各带一句原因说明，链接用绝对地址。
- **总地图。**指向 [ask-matt](https://aihero.dev/skills-ask-matt)，也就是覆盖全部技能的路由，让这个页面只当一个节点，永远不用自己重画全局关系图。

</page-template>

## 约定

- 解释**为什么**，不解释过程。文档页帮读者建立整体认识、给技能定位；绝不复述 `SKILL.md` 的步骤，也不大段倾倒模板：正在挑选工具的人不需要操作手册。
- **绝不点名作者。**文档页是技术文档，不是"谁说过什么"的记录。"Matt says"、"Matt's own answer"、"his position is"、引用的答复：全部删掉。搜集问题得来的发现值得保留，出处归属不值得。把实质内容直接写成对技能的判断（"the fix is a direct instruction: …"、"the split comes down to session count"），去掉"某某说"的框架。读者在决定是否使用一个工具；一个观点有没有署名，分量都一样，而署了名的观点在立场变化后就过时了。引用*用户*仍然可以："one user reported …"是这个技能实际表现的证据，并且保持匿名。
- 使用技能自己的**引导词**（_seam_、_deep module_、_tracer bullet_），让文档页和技能说同一种语言。
- **[AI Coding Dictionary](https://www.aihero.dev/ai-coding-dictionary) 里有对应词条时就用它的词，并在页面里该词第一次出现处加链接。**这本词典是 AI 编码领域的统一词汇：_context window_、_subagent_、_harness_、_primary source_、_agent mode_。优先用它的词，不要自造同义词。每个术语第一次出现时链接到 `https://www.aihero.dev/ai-coding-dictionary/<slug>`（slug 是术语转小写、非字母数字字符换成连字符：_context window_ 对应 `context-window`），之后每次出现都不加链接。只有该词确实取词典里的含义时才加链接：领域*模型*（model）、背景*上下文*（context）、鉴权*令牌*（token）只是拼写相同的另外的词。标题里、行内代码里、已有链接里不加链接；指代本仓库某个技能名而非概念的词也不加链接。完整术语清单：这台机器上存在 `~/repos/ai/ai-coding-dictionary/dictionary/` 时读它（一个术语一个文件，文件名就是术语），不存在时读 [mattpocock/dictionary-of-ai-coding](https://github.com/mattpocock/dictionary-of-ai-coding)；两种情况下权威来源都是这个 GitHub 仓库。
- **分支写成表格或列表，绝不写成段落。**页面呈现选择的地方（技能能产出的两种成果物、触发它的四种情形、某个边界处的五个选项），读者是在扫视查找符合自己情况的那一行。段落逼他们通读全部才能找到。一个小的 markdown 表格（左列条件、右列做法）或一个项目符号列表，让人一眼看清。分支出现在哪里这条规则就适用于哪里，最常见于 `## When to reach for it` 和自由发挥的中间小节。
- 页面自身保持低负担。这些页面是*介绍*低认知负担技能的文档；多余的标题、重复的链接这类摆设，正是它自己反对的东西。

## 完成标准

- 页面存在于 `docs/<bucket>/<name>.md`，且重命名或移动分类目录后没有留下旧页面。
- 页面不带出处归属链接，也不自己写任何安装命令。
- `## What it does` 写出了定义性约束，用平铺直叙的陈述句，不带标签式前缀。
- 页面不点名任何作者、不引用任何作者：每个判断都独立成立。
- `## When to reach for it` 写明了调用方式和触发边界。
- `## Where it fits` 点名了角色，并链接到 `ask-matt`。
- 存在前置条件（工作区、事先设置、工具）时写明了，不存在时整节不出现。
- 中间小节呈现了引导词。
- 页面用到的每个 AI Coding Dictionary 术语都按词典的拼写，且第一次出现（仅第一次）链接到词典条目。
- 每个多路分支都是表格或列表，不是需要通读的段落。
- 真实问题的搜集工作做过了（wiki、issue、changelog），`## Common questions` 的条目数量与搜集结果相称，没有为对齐热门技能的页面而凑数。
- `## It's working if` 的每一条都不用打开 `SKILL.md` 就能核对。
- 各小节按模板顺序出现。
- 所有链接都是绝对地址，且每个都能打开。
