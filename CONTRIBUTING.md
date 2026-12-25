# 参与贡献

每个 issue（问题单）都按 [`SCOPE.md`](./SCOPE.md) 里的标准来评判。请先读它。

## 每类请求去哪里提

| 你有的东西 | 去这里 |
| --- | --- |
| 某个技能的 bug | [Bug issue](https://github.com/mattpocock/skills/issues/new?template=bug.yml) |
| 对现有技能的修改 | [想法或反馈 issue](https://github.com/mattpocock/skills/issues/new?template=idea.yml) |
| 一个疑问，或"我该怎么……" | [讨论区：问答](https://github.com/mattpocock/skills/discussions/categories/q-a) |
| 新技能的点子，或想捐赠一个技能 | [讨论区：想法](https://github.com/mattpocock/skills/discussions/categories/ideas) |
| 对其他宿主环境（harness，指运行技能的 AI 工具）或问题跟踪器的支持 | 先读 [`.out-of-scope/`](./.out-of-scope)，再去[讨论区：想法](https://github.com/mattpocock/skills/discussions/categories/ideas) |

拉取请求只对协作者开放，所以请改为在 issue 里描述你的修法。

## 用 AI 写的 issue

欢迎代理（agent，指 AI 编码工具）帮忙写，但 issue 是用你的名义发布的，所以由你负责：

- **一个 issue 只讲一个问题。**一次会话里发现的多个问题，要么拆成多个 issue，要么不提。
- **短。**如果一屏放不下，就删减。
- **复现步骤放最前。**先给出能展示问题的操作步骤，再写任何分析。
- **不要粘贴规格文档。**不要贴完整的提案、计划或重写好的 `SKILL.md` 文件。描述问题就行；怎么修由维护者来设计。
- **不要提你自己项目的 issue。**如果你的代理把你自己项目的规格或工单提到了这里，说明它找错了仓库。请在你自己的项目里运行 `/setup-matt-pocock-skills`。
