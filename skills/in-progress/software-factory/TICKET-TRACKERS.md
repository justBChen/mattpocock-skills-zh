# 工单系统

> 调研时间为 2026-10，不保证信息仍然准确。先用它建立整体认识，再自行调研当前可选项：产品、价格、限制和测试版状态变化很快。

工单系统 (ticket tracker) 是工厂与人交互的界面。下面每个类型都是起点：先读它是什么、工厂什么时候选它，再用[进一步调研](#researching-further)里的问题核对具体产品。

## 类型

### 1. Git 托管平台自带工单系统

工单系统内置在 Git 托管平台里，工单、分支和 PR 共用同一个产品、同一套权限模型和同一套身份。工厂规模小、团队已经常驻 Git 托管平台，或者仓库是公开的时候选它。这就是「全在 GitHub」设计：Git 托管平台的 CI 不需要胶水代码就能填编排器槽位。标签才是可靠的路由手段，因为状态放在单独的看板里。外部开发者在代码所在的地方提工单；非开发者需要账号，所以反馈按钮通过 API 提工单。自托管 Git 平台也自带工单系统。

- [GitHub Issues](https://docs.github.com/en/copilot/concepts/agents/about-third-party-agents)：默认选择；支持把工单指派给 Copilot、Claude 和 Codex 的 agent。
- [GitLab Issues](https://about.gitlab.com/blog/how-to-use-a-work-item-created-trigger/)：可以由工作项 (work item) 触发 Duo Agent Platform 流程。
- [Forgejo](https://forgejo.org/2026-10-release-v17-0/)：自托管，兼容 Actions。

要核实：哪些「指派给 agent」功能还在预览阶段、哪些套餐包含；原生 agent 是只读指派时刻的工单内容，还是也会读后续评论（截至 2026-10，Copilot 只读指派时刻的内容）。

### 2. agent 原生的开发工单系统

面向软件团队的独立 SaaS 工单系统，把 agent 当作一等的受指派对象，提供 agent API 和自家编码 agent。产品、支持或设计人员要安排工作、团队已经常驻其中，或者想要成熟的分诊和规划视图时，工厂选它。对应「Linear 工单」设计。状态和工作流是一等公民，所以「移到就绪状态」就是一个干净的触发事件。agent 以应用用户的形式出现，人可以把工作委派给它，运行可以把进度持续写进工单。这一类型的原生 agent 能力最深，所以它还能部分填上编排器和运行器槽位。

- [Linear](https://linear.app/developers/agents)：对 agent 支持最完整的工单系统。
- [Jira](https://support.atlassian.com/jira-software-cloud/docs/collaborate-on-work-items-with-ai-agents/)：状态触发 agent；适合已经在用 Atlassian 的组织。
- [Shortcut](https://www.shortcut.com/help/integrations/using-ai-agents)：指派一个 story，或在评论里提及 agent。
- [YouTrack](https://www.jetbrains.com/youtrack/)：工作流即代码；可自托管。

要核实：agent API 的状态（截至 2026-10，Linear 的还是开发者预览版）；原生 agent 运行如何计量和定价；agent 席位费用；agent webhook 的响应确认时限；哪个套餐解锁面向客户的表单；自托管版本的停止维护日期。

### 3. 开源开发工单系统

风格接近 Linear、可以跑在自己基础设施上的工单系统，同时提供云版本。数据必须留在内部（隔离网络、受监管），或者用户想买现成产品、同时又能读改工单系统的源码时，工厂选它。按状态、标签和自定义属性路由的方式与类型 2 基本相同；原生 agent 功能更年轻。

- [Plane](https://developers.plane.so/dev-tools/agents/overview)：接近 Linear；每个应用一个机器人用户；agent 在评论里回复。
- [Huly](https://github.com/hcengineering/huly-selfhost)：一体化工作区，与 GitHub 双向同步；运维栈比较重。
- [OpenProject](https://www.openproject.org/)：成熟、传统的项目管理工具。

要核实：agent 功能状态（截至 2026-10，Plane 的还是测试版）；哪个版本带访客角色和工单收集表单；许可证；自托管栈的运维成本。

### 4. 通用工作工具

工作管理或文档工具，用它的数据库或任务列表兼作工单系统。工厂服务的非工程团队已经常驻其中，或者工单内容以文案、运营、调研为主而不是代码时选它。强项是表单：拿到链接的任何人都能提工单。路由靠灵活的数据库属性，所以每个工厂都要自己设计一套字段结构。开发者需要的上下文（差异、PR）却在 Git 托管平台上，点一次才能看到。只有 SaaS 版本。

- [Notion](https://www.notion.com/help/custom-agents)：数据库即工单系统；数据库变化触发 agent。
- [Asana](https://asana.com/product/ai/ai-teammates)：AI Teammates 接受指派的任务。
- [ClickUp](https://clickup.com/brain/cloud-agents)：Cloud Agents 在任务会话里交回 PR。
- [Trello](https://developer.atlassian.com/cloud/trello/guides/rest-api/webhooks/)：看板和列表；webhook 加 Butler 自动化。

要核实：webhook 的延迟和粒度（截至 2026-10，Notion 的内容更新是批量发送的，会晚一两分钟）；哪个套餐包含 agent。

### 5. 仓库原生工单系统

工单以文件形式存在仓库里（JSONL、Markdown），agent 通过命令行或 MCP server（模型上下文协议服务）编辑，改动走代码合并流程。单个开发者在本地驱动 agent、想把计划放进 git，或者需要在正式工单系统旁边给运行加一块工作记忆时，工厂选它。push 到 Git 托管平台是唯一触发事件，所以编排器要靠对比文件差异找出变化。身份用 Git 托管平台的。外部提工单只能靠提交或 PR，是所有类型里最弱的，所以一旦有其他人提工单，工厂就会升级到 Git 托管平台自带的工单系统。

- [Beads](https://github.com/steveyegge/beads)：JSONL 格式并带依赖跟踪，运行可以挑出下一张没有被阻塞的工单。
- [Backlog.md](https://github.com/MrLesk/Backlog.md)：Markdown 任务，带看板视图和 MCP server。

### 6. 自建

工厂自己的应用把工单存在自己的数据库里，通常和编排器放在一起。对应「自建工单系统」设计。工单系统*本身*就是产品（内部平台、面向客户的支持工厂），或者现成产品的模型都不合适时，工厂选它。触发事件变成函数调用；下面问题清单里的每一项特性都变成要自己写和维护的代码，这也是本技能倾向购买现成产品的原因。带 webhook 的 [Airtable](https://airtable.com/developers/web/api/webhooks-overview) 表格是介于两者之间的半成品方案。

## 进一步调研

用下面的问题逐个核对候选产品，它们决定这个槽位：

- **触发事件**：哪些工单变化（创建、打标签、状态移动、指派、评论、提及）会发出编排器可以转成运行的 webhook 或事件？速度多快、粒度多细？
- **路由**：运行能读哪些标签、状态或字段来判断自己的类型（探查、实现、返工）？
- **会话**：人能否在评论里回复 agent，这条回复会不会触发下一次运行？
- **身份**：有没有 API 加机器人身份，让运行以自己的名义操作、让人能区分 agent 和同事？机器人占不占席位？
- **原生 agent**：工单能否直接指派给 agent？支持哪些 agent、哪个套餐、怎么计量？它读的是指派时刻的工单，还是整个会话？
- **外部提单**：工单来源或客户怎么创建工单：表单、邮件、聊天、API？哪个套餐解锁？
- **部署方式**：只有 SaaS，还是可以自托管？许可证是什么？

答案在一手资料里：API 和 webhook 参考文档（事件列表、负载、投递和重试规则）、agent 或应用开发文档、定价页面和套餐对比表、更新日志或发布说明。优先看这些，少看博客文章和对比网站。

按过时速度排序：agent 功能及其预览或测试版状态、agent 计量和点数价格、agent 和表单的套餐门槛、速率限制，以及收购、关停和自托管版本的停止维护日期。webhook 事件列表和路由模型变化慢。

## 长期存在的坑

依赖之前先核实每一条是否仍然成立：

- **GitHub 的 `GITHUB_TOKEN` 陷阱**：用默认 `GITHUB_TOKEN` 做的修改不会触发新的 workflow 运行。要靠给工单打标签或评论来触发下一次运行的话，运行必须用 GitHub App 令牌操作。
- **指派时刻的上下文**：有些原生 agent 只在被指派时读工单，所以后续补充的上下文要放到 PR 上。
- **agent webhook 要求快速确认收到**：编排器要立刻返回确认，然后再启动运行。
- **通用工作工具的批量 webhook** 到达得晚；需要及时运行的工厂改用属性变化触发，或者换其他类型。
