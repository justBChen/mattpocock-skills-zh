# Matt Pocock 技能集（Matt Pocock Skills）

一组由 Claude Code 加载的代理技能（agent skills，即斜杠命令和行为约定）。技能按分类目录存放，使用时读的是 `/setup-matt-pocock-skills` 为每个仓库生成的配置。

## 语言

**Issue tracker**（问题跟踪器）：
托管一个仓库全部 issue（问题单）的工具：GitHub Issues、Linear、本地的 `.scratch/` markdown 约定，或其他类似工具。`to-tickets`、`to-spec`、`triage` 等技能都从这里读写。
_避免使用_：backlog manager、backlog backend、issue host

**Issue**（问题单）：
**Issue tracker** 里一条被跟踪的工作单元：一个 bug、一项任务、一份规格文档，或 `to-tickets` 切出的一个分片。
_避免使用_：ticket（只在引用把工单叫作 ticket 的外部系统时可用，或用于指 **Decision ticket**，见下文）

**Decision ticket**（决策工单）：
`wayfinder` 的工作单元：`wayfinder:map` 下的一个子 **Issue**，装着一个*问题*，解决它得到的是一条决策，不是一段要动手执行的开发工作。正是 **decision**（决策）这个限定词把它和实施工单区分开；`wayfinder` 先引入这个术语，之后就用 "ticket"。

**Triage role**（分诊角色）：
分诊（triage，指给问题单分类定级）时打在 **Issue** 上的标准状态机标签（例如 `needs-triage`、`ready-for-afk`）。每个角色在 `docs/agents/triage-labels.md` 里都映射到 **Issue tracker** 中一个真实的标签字符串。

## 关系

- 一个 **Issue tracker** 装着许多 **Issue**
- 一个 **Issue** 同一时间只带一个 **Triage role**
- 一个 **Decision ticket** 就是一个 **Issue**（`wayfinder:map` 的子 issue）

## 已标记的歧义

- "backlog" 以前既指托管 issue 的*工具*，又指工具里的*工作总量*。已解决：工具统一叫 **Issue tracker**；"backlog" 不再作为领域术语使用。
- "backlog backend" / "backlog manager"。已解决：合并为 **Issue tracker**。
