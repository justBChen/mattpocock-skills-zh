# 进行中（In Progress）

本目录内容译自上游仓库 [mattpocock/skills](https://github.com/mattpocock/skills)（MIT 协议），本中文版仓库为 [justBChen/mattpocock-skills-zh](https://github.com/justBChen/mattpocock-skills-zh)。

Beta 阶段。这些技能是有意公开的：拿去用，坏了什么告诉我。在它们毕业、进入稳定分组之前，不会进插件，不会进顶层 README，也没有文档页面，而且可能不打招呼就改动或消失。

插件不会带上这些技能。想装某一个，直接安装：

```bash
npx skills@latest add justBChen/mattpocock-skills-zh --skill=<name>
```

- **[loop-me](./loop-me/SKILL.md)**：跨多个会话连环追问，产出可实现的工作流规格文档，用当前目录作为有状态的工作区。用户手动调用。
- **[writing-beats](./writing-beats/SKILL.md)**：把文章塑造成一段由节拍（beat）组成的旅程，采用自选路线的写法：挑一个起始节拍，只写这个节拍，然后转向下一个节拍，直到文章自然收尾。
- **[writing-fragments](./writing-fragments/SKILL.md)**：一场连环追问会话，从你身上挖出碎片（fragment，各种形态的写作素材小块），并把它们追加到一份文档里，作为未来文章的原材料。
- **[writing-shape](./writing-shape/SKILL.md)**：拿一份装满原材料的 markdown 文件，逐段把它塑造成文章，每一步都为格式上的选择给出论证。
- **[claude-handoff](./claude-handoff/SKILL.md)**：把当前对话交接给一个全新的后台代理，让它立即接手工作；交接摘要通过 `claude --bg` 注入为它的初始提示词。用户手动调用。
- **[setup-ts-deep-modules](./setup-ts-deep-modules/SKILL.md)**：把 dependency-cruiser 接入一个 TypeScript 仓库，让每个包都成为深模块（deep module）：实现藏在子文件夹里，只能通过入口文件访问，测试也只经由入口文件来检验它。用户手动调用。
- **[software-factory](./software-factory/SKILL.md)**：为设计"软件工厂"提供共享语言：它运行的任务、它对接的服务。配合一场 grilling（连环追问）会话一起调用。用户手动调用。
- **[ea](./ea/SKILL.md)**：你的行政助理：把任何事交给它，它会记住学到的东西，你永远不用管理它的上下文。用户手动调用。
- **[perfect-docs](./perfect-docs/SKILL.md)**：库文档站点的目标状态：快速开始、Learn、Guides 与 Reference，每条事实只有一个归属地，概念按学习图顺序讲解，每个代码示例都对照源码校验，每个导出都有覆盖，严格的交叉链接和重定向。
