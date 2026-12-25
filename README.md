<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 给认真做工程的人的技能集

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

> 出处说明：本仓库是上游英文仓库 [mattpocock/skills](https://github.com/mattpocock/skills)（MIT 协议）的简体中文迁移版，中文版仓库为 [justBChen/mattpocock-skills-zh](https://github.com/justBChen/mattpocock-skills-zh)。下文所有安装命令里的仓库标识都已改为中文版仓库地址。

这是我每天用来做真正工程工作的代理技能（agent skills），不是凭感觉让 AI 随手生成代码用的。

开发真正的应用很难。GSD、BMAD、Spec-Kit 这类框架式方法试图靠接管流程来帮忙。但这样做的同时，它们拿走了你的控制权，流程自身出了问题也很难排查。

这套技能的设计目标是：小、容易改、能组合。它们能配合任何模型使用。它们建立在几十年的工程经验之上。随便动手改，把它们变成你自己的东西，用得开心。

如果你想跟进这些技能的变化，以及我之后新写的技能，可以和另外约 60,000 名开发者一起订阅我的邮件列表：

[订阅邮件列表](https://www.aihero.dev/s/skills-newsletter)

## 安装（30 秒完成）

插件方式会自己更新。[skills.sh](https://skills.sh/mattpocock/skills) 则是把可编辑的文件复制进你的项目，由你手动更新。每个代理工具只选一种方式，因为两种都装会让每个技能装出两份。

### 1. 获取技能

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add justBChen/mattpocock-skills-zh
claude plugin install mattpocock-skills@mattpocock
```

从本中文版仓库自带的插件市场清单安装，默认自动更新。

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add justBChen/mattpocock-skills-zh
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</details>

<details>
<summary><strong>GitHub Copilot</strong>（CLI 和 VS Code）</summary>

```bash
copilot plugin marketplace add justBChen/mattpocock-skills-zh
copilot plugin install mattpocock-skills@mattpocock
```

然后一次性把下面的内容加进 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "justBChen/mattpocock-skills-zh" }, "autoUpdate": true }
  }
}
```

在 VS Code 里运行 **Chat: Install Plugin From Source**，输入 `https://github.com/justBChen/mattpocock-skills-zh`。它每天自动更新。

</details>

<details>
<summary><strong>Gemini CLI</strong>（手动更新）</summary>

```bash
gemini skills install https://github.com/justBChen/mattpocock-skills-zh.git --path skills/engineering
gemini skills install https://github.com/justBChen/mattpocock-skills-zh.git --path skills/productivity
```

更新时重新运行这两条命令。

</details>

<details>
<summary><strong>其他任何代理工具，或需要可编辑文件</strong>（手动更新）</summary>

```bash
npx skills@latest add justBChen/mattpocock-skills-zh -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

安装器询问要装哪些技能时，记得包含 `setup-matt-pocock-skills`。更新时运行 `npx skills@latest update`；要拿到新增的技能，重新运行 `add`。

要安装某个提交时点的技能原样，把安装器版本固定住，并使用完整 SHA：

```bash
npx skills@1.10.1 add https://github.com/justBChen/mattpocock-skills-zh/tree/<full-sha>/skills/engineering/domain-modeling --copy
```

`skills-lock.json` 会记录它来自哪个提交。

</details>

### 2. 运行 `/setup-matt-pocock-skills`

在你的代理工具里，每个仓库运行一次。它会：

- 询问你想用哪个问题跟踪器（GitHub、GitLab、本地文件，或你描述的其他任何方式）
- 询问你分诊（triage，指给问题单分类定级）工单时打哪些标签（`/triage` 技能会用到标签）
- 询问你想把创建出来的文档保存到哪里

### 3. 完成，可以直接开始用了。

## 为什么会有这些技能

我写这套技能，是为了修复我在 Claude Code、Codex 和其他编码代理身上常见到的几种失败模式。

### #1：代理没做出我想要的东西

> "没有人能一开始就说清楚自己到底想要什么"
>
> David Thomas 与 Andrew Hunt，[The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题所在**。软件开发里最常见的失败模式是理解不一致。你以为开发者明白你想要什么。然后你看到他们做出来的东西，才发现对方根本没理解你。

AI 时代也一样。你和代理之间存在一条沟通鸿沟。修复办法是**拷问会话**（grilling session，让代理就你要构建的东西逐条向你详细提问）。

**修复办法**是使用：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md)：用于非编码场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md)：与 [`/grill-me`](./skills/productivity/grill-me/SKILL.md) 相同，但附带更多功能（见下文）

这是我最受欢迎的两个技能。它们帮你在动手之前和代理达成一致，并促使你深入思考要做的改动。_每一次_要做改动时都用它们。

### #2：代理太啰嗦

> 有了通用语言（ubiquitous language），开发者之间的对话和代码的表达都出自同一个领域模型。
>
> Eric Evans，[Domain-Driven-Design](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**问题所在**：项目开始时，开发者和他们服务的对象（领域专家）通常说的不是同一种语言。

我在自己的代理身上感受到同样的矛盾。代理通常被直接丢进项目，被要求边干边弄懂行话。于是一个词能说清的事，它要用二十个词。

**修复办法**是一套共享语言：一份帮助代理解读项目内行话的文档。

<details>
<summary>
示例
</summary>

这是来自我的 `course-video-manager` 仓库的一份[词汇表](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md)示例（在那个固定的提交上它还叫 `CONTEXT.md`，早于技能给这份约定文档改名之前）。哪一句更容易读？

- **改名前**："当课程某个章节里的一节课被'落实'（即在文件系统中分到一个位置）时，会出一个问题"
- **改名后**："物化级联出了一个问题"

这种简洁会在一次次的会话里持续带来回报。

</details>

这个能力内置在 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 里。它是一场拷问会话，但同时帮你和 AI 建立共享语言，并把难以解释的决定写进 ADR（架构决策记录）。

这招有多强，很难用语言说清。它可能是整个仓库里最出色的一项技术。自己试试就知道。

> [!TIP]
> 共享语言除了减少啰嗦，还有很多别的好处：
>
> - **变量、函数和文件的命名保持一致**，全部使用共享语言
> - 因此，代理在**代码库里找路更容易**
> - 代理**思考时消耗的 token 也更少**，因为它手上有更简洁的语言

### #3：代码跑不起来

> "永远采取小而审慎的步骤。反馈的速率就是你的速度上限。永远不要接一个过大的任务。"
>
> David Thomas 与 Andrew Hunt，[The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题所在**：假设你和代理已经就要构建什么达成了一致。如果代理写出来的东西_仍然_很糟糕，怎么办？

这时候要检查你的反馈回路。如果没有关于代码实际运行情况的反馈，代理就是在盲干。

**修复办法**：你需要常规的那几套反馈回路：静态类型、浏览器访问和自动化测试。

对自动化测试来说，红绿重构循环至关重要。代理先写一个会失败的测试，然后把这个失败的测试变通过。这能给代理提供稳定的反馈，产出的代码会好得多。

我写了一个 **[`/tdd`](./skills/engineering/tdd/SKILL.md) 技能**，可以放进任何项目。它鼓励红绿重构流程，并就什么是好测试、什么是坏测试给代理大量指导。

针对调试，我还写了一个 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)** 技能，把调试的最佳实践包装成一个有纪律的循环，每个阶段设卡把关。

### #4：我们做出了一团大泥球

> "_每一天_都要在系统设计上投入。"
>
> Kent Beck，[Extreme Programming Explained](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "最好的模块是深模块。它们让大量功能可以通过一个简单的接口访问。"
>
> John Ousterhout，[A Philosophy Of Software Design](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**问题所在**：多数用代理构建的应用复杂且难以修改。因为代理能大幅加快写代码的速度，它们同时也在加速软件的熵增。代码库变复杂的速度前所未有。

**修复办法**是一种完全不同的 AI 辅助开发思路：真正关心代码的设计。

这个思路内置在这套技能的每一层：

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) 在生成规格文档之前，会先追问你要动哪些模块

更关键的是 [`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md)，它扫描代码库、找出可以做深的地方，并把候选项交到你手上。我建议每隔几天就在你的代码库上运行一次。它的职责是排查和报告，不是替你抢救：在一个真正老旧的代码库上，它能找出真实的候选项，但不会替你把泥球解开。

### 小结

软件工程基本功比以往任何时候都更重要。这套技能是我把这些基本功浓缩成可重复实践的最大努力，帮助你交付职业生涯里最好的应用。用得开心。

## 参考

下面的技能按一个维度划分：谁能调用它们。**用户调用**的技能只有你亲手输入命令才能触发（例如 `/grill-me`），职责是编排调度。**模型调用**的技能既可以由你调用，代理也可以在任务匹配时自动使用；可复用的严谨做法沉淀在这类技能里。用户调用的技能可以调用模型调用的技能，但绝不能调用另一个用户调用的技能。

### 工程类（Engineering）

我每天用于编码工作的技能。

**用户调用**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**：询问哪个技能或流程适合你当前的情况。它是覆盖本仓库全部用户调用技能的路由技能。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**：拷问式访谈，同时构建你项目的领域模型，打磨术语，并就地更新 `GLOSSARY.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：按分诊角色的状态机推进 issue（问题单）。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**：扫描代码库找出可以做深的地方，用可视化 HTML 报告呈现，然后针对你选中的那一项展开拷问式访谈。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**：为工程类技能配置本仓库（问题跟踪器、分诊标签、领域文档布局）。在使用其他工程类技能之前，每个仓库运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**：把当前对话整理成规格文档（spec）并发布到问题跟踪器。不做访谈，只归纳你们已经讨论过的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**：把任何计划、规格文档或对话拆成一组曳光弹工单（tracer-bullet，指贯通全流程的小工单），每张工单声明它被哪些工单阻塞，可以写成本地文件里的文字，也可以写成真实跟踪器里的原生阻塞关联。
- **[implement](./skills/engineering/implement/SKILL.md)**：实现规格文档或工单集描述的工作，在预先约定的接缝（seam，指约定好可以插入测试的位置）驱动 `/tdd`，提交之前用 `/code-review` 收尾。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**：在一条集成分支上实现整份规格文档。把工单当作任务图处理，在就绪前沿（frontier，指依赖已满足、可以开工的那批工单）上并行运行实现子代理以获得最大并发，最后用 `/code-review` 收尾。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：规划超出单次代理会话容量的大块工作：在问题跟踪器上建立一张共享的决策工单地图，逐个解决，直到通往目标的路径完全清晰。
- **[retro](./skills/engineering/retro/SKILL.md)**：会话结束后，对编码代理的环境（代码导航、自动化检查、编码规范、引导文件、工具链）提出改进建议，最严重的排最前。

**模型调用**

- **[prototype](./skills/engineering/prototype/SKILL.md)**：构建一次性原型来回答一个设计问题：针对状态或逻辑问题，产出单个可分享的 HTML 文件；针对界面问题，产出多个差异极大的界面变体，可在同一路由下切换。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**：针对疑难 bug 和性能回退的有纪律的诊断循环：先建立一个遇到该 bug 就变红的反馈回路，然后缩小复现范围、提出假设、插入观测点、修复、补回归测试。
- **[research](./skills/engineering/research/SKILL.md)**：对照高可信度的一手来源调查一个问题，把发现写成带引用的 Markdown 文件放进仓库，以后台代理方式运行。
- **[tdd](./skills/engineering/tdd/SKILL.md)**：测试驱动开发，走红绿重构循环。按纵向切片逐个构建功能或修复 bug。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**：主动构建并打磨项目的领域模型：对照词汇表质疑术语，用边界场景做压力测试，并就地更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**：设计深模块的共享方法与词汇：把大量行为放进一个小接口之后，放在干净的接缝处，并能通过该接口测试。
- **[code-review](./skills/engineering/code-review/SKILL.md)**：对固定起点以来的差异做双轴评审：**Standards** 轴（是否遵守仓库的编码规范，外加 Fowler 坏味道基线）和 **Spec** 轴（是否忠实实现了源头 issue 或规格文档），由两个并行子代理分别执行，互不污染。
- **[pr](./skills/engineering/pr/SKILL.md)**：规定拉取请求说明应该长什么样：摘要用能把改动讲清楚的最小呈现形式，附上改动前后可用的证据，并给出合并风险判断（单向门还是双向门，外加影响范围）。
- **[wizard](./skills/engineering/wizard/SKILL.md)**：生成交互式 bash 向导脚本，带领人完成只有人能做的步骤：开通基础设施资源、设置凭据或 CI 密钥、在陌生的第三方管理后台里操作，或执行一次性迁移和切换。

### 效率类（Productivity）

通用流程工具，不绑定代码。

**用户调用**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**：就一个计划或设计接受不留情面的连续提问，直到设计树的每个分支都有确定答案。
- **[handoff](./skills/productivity/handoff/SKILL.md)**：把当前对话压缩成一份交接文档，让另一个代理能接着干。
- **[teach](./skills/productivity/teach/SKILL.md)**：跨多次会话教用户一项新技能或新概念，把当前目录当作带状态的教学工作区。
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**：把你一个人定不了的决策，变成一份 Markdown 问卷，交给唯一能拍板的那个人，可以异步填写，也可以在会议上一起过。它拷问的是发送这件事本身（发给谁、要拿回什么），而不是问题内容。
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**：某条消息没看懂时立刻使用。代理会补上你缺失的上下文，用平实语言、按你 `GLOSSARY.md` 里的词汇重新解释一遍。

**模型调用**

- **[grilling](./skills/productivity/grilling/SKILL.md)**：就计划、决策或想法对用户展开不留情面的连续提问，直到设计树的每个分支都有确定答案。它是 `grill-me`、`grill-with-docs`、`triage`、`wayfinder` 和 `improve-codebase-architecture` 背后可复用的访谈基础组件。
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**：为代理编写文档：技能、AGENTS.md/CLAUDE.md，以及任何代理顺着指引会去读的文档。
