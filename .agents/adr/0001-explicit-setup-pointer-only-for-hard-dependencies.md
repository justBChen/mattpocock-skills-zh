# 只给硬依赖加显式的 `/setup-matt-pocock-skills` 指引

工程类技能要用到每个仓库自己的配置（问题跟踪器、分诊标签词汇、领域文档布局），这份配置由 `/setup-matt-pocock-skills` 生成。有些技能没有这份配置就无法正常工作：它们必须发布到特定的问题跟踪器，或打上特定的标签字符串。另一些技能只是用配置让输出更精准（词汇、ADR 感知），没有配置也只是效果打折，不会出错。

据此把技能分成**硬依赖**和**软依赖**两类：

- **硬依赖**（`to-tickets`、`to-spec`、`triage`）：包含一句显式说明：_"… should have been provided to you; run `/setup-matt-pocock-skills` if not."_。缺少映射关系时，输出是错的，不只是模糊。
- **软依赖**（`diagnose`、`tdd`、`improve-codebase-architecture`）：只用含糊的措辞提到"项目的领域词汇表"和"你要改动区域里的 ADR"。这些文档不存在时，技能照常工作；输出只是没那么精炼。

这个区分让软依赖技能保持低 token 消耗，也避免把 setup 指引照搬进它并不起作用的地方。
