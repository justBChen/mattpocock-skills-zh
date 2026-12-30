# 可观测性平台

> 调研时间为 2026-10，不保证信息仍然准确。先用它建立整体认识，再自行调研当前可选项：产品、价格、限制和测试版状态变化很快。

这份文档帮助你填可观测性平台这个槽位，或者明确决定让它空缺。类型按**人需要看到一次运行内部的什么**来划分：运行的日志、agent 追踪数据（每次模型调用和每次工具调用成为一个 span，即追踪数据里的一个时间区段），或者把这份追踪数据和用户系统的其余部分串起来。自托管还是 SaaS，这个区分在后三种类型里都存在。当运行需要针对平台发现的问题采取行动时，把平台做成工单来源：监控提交工单，运行读取工单。

## 运行器如何接入

每种类型都通过五种接入方式 (hook) 之一接收数据。填槽位时要同时写明产品和接入方式。

- **执行框架自带 OTel**：agent 执行框架 (harness，承载 agent 循环的程序) 自己导出 OpenTelemetry。Claude Code 和 Claude Agent SDK 接受 `CLAUDE_CODE_ENABLE_TELEMETRY=1` 加 `OTEL_*` 环境变量，提示词和工具输出要额外开启；Codex CLI 使用 `config.toml` 里的 `[otel]` 配置块。（[Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/observability)、[Claude Code](https://code.claude.com/docs/en/monitoring-usage)、[Codex config](https://developers.openai.com/codex/config-advanced)）
- **平台推送**：模型平台替你发送追踪数据，例如 Claude Managed Agents 会发送到在 Claude Console 里设置的 OTLP 目标地址。（[Claude docs](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api)）
- **SDK 封装**：在运行器代码里调用一次，例如 LangSmith 的 `configure_claude_agent_sdk()`。
- **hook 插件**：Claude Code 的 hook（在特定事件自动执行的命令）在每次 Stop 事件时读取会话记录并发送出去，Langfuse 的 Claude Code 插件就是这种做法。
- **网关**：把运行器的模型 base URL 指向一个记录日志的代理。运行器代码零改动，但它只能看到模型调用：执行框架内部的工具调用不可见。

OpenTelemetry 是通用的传输格式：执行框架自带 OTel 和平台推送都能落到任何支持 OTLP 的后端。GenAI 语义约定（`invoke_agent`、`chat`、`execute_tool` 这些 span）还在定型中，span 名称可能会变。（[OTel GenAI agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans)）

## 类型 1：空缺（运行器或编排器产品自带的展示已够用）

**是什么**：人在运行器或编排器已经提供的界面里查看每次运行：CI 运行页面、沙箱控制台、以运行产物 (artifact) 形式保存的 agent 会话记录。不需要开发接入，自托管程度与运行器一致，费用也包含在运行器费用里。

**什么时候选**：每天运行次数少、只有一个人看，问题只有「失败没有、打印了什么」。多数工厂从这里起步；当需要跨运行搜索、每次运行的 token 或成本汇总，或者需要比运行器更长的保存时间时，再升级。

**起点**：[GitHub Actions run logs](https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization)、[E2B sandbox logs and metrics](https://e2b.dev/docs)、[Daytona sandbox telemetry](https://www.daytona.io/docs/en/observability/otel-collection/)、[OpenAI Agents SDK traces](https://openai.github.io/openai-agents-python/tracing/)。沙箱产品往往把同一份数据经 OTLP 转发出去，这就是通往类型 2 的升级路径。

**要核实**：每个运行器产品的数据保存天数；有些沙箱保存时间很短（截至 2026-10，Daytona 只保存 3 天）。

## 类型 2：LLM 与 agent 追踪平台

**是什么**：围绕 agent 追踪数据构建的后端：每次运行呈现为一棵模型调用和工具调用的树，带 token 成本、提示词和会话，通常还提供评测和数据集功能。

**什么时候选**：人需要跨大量运行追问「agent 为什么这么做」；复盘运行或人要对比多次运行；token 花费需要按运行汇总。自托管开源产品可以让会话记录留在自己手里。

**类型特征**：接受执行框架自带 OTel、SDK 封装或 hook 插件，通常也接受平台推送。按量计费，而 agent 运行产生的 span 很多（每次工具调用一个），所以预算要按每次运行估算，而不是按每次请求。

**起点**：[Langfuse](https://langfuse.com/pricing) 和 [Arize Phoenix](https://phoenix.arize.com)（开源、可自托管）、[LangSmith](https://www.langchain.com/pricing-langsmith)、[Braintrust](https://www.braintrust.dev/pricing)。

**要核实**：免费额度限制、计费单位（trace、span、unit 或 GB；Braintrust 在 2026-03 改按 GB 计费）、哪个层级解锁自托管，以及当前的归属公司。

## 类型 3：通用 APM 与日志后端

**是什么**：用户已有的可观测性体系（覆盖所有服务的日志、指标、分布式追踪），再加一个 agent 或 LLM 视图。

**什么时候选**：团队已经在付费使用；运行需要和应用自身的追踪数据串起来（Agent SDK 会传递 `TRACEPARENT`，一次运行会嵌套在调用方的追踪里）；或者监控类工单来源已经在读取它。

**类型特征**：执行框架的 OTel 数据直接发到厂商的 OTLP 端点。按 GB、事件数或主机数计费，所以工厂的数据量在已有账单上几乎可以忽略，在新开账单上却可能是个意外。

**起点**：[Datadog Agent Observability](https://www.datadoghq.com/product/llm-observability/)、[Grafana Cloud](https://grafana.com/pricing/)、[Honeycomb](https://www.honeycomb.io/pricing)、[SigNoz](https://signoz.io/pricing/)（开源）。

**要核实**：agent 视图是正式版还是预览版、哪些执行框架有接入指南、免费额度是多少。

## 类型 4：带请求日志的 LLM 网关

**是什么**：位于运行器和模型提供商之间的代理，记录每个请求和响应，同时提供路由、密钥、预算和缓存功能。

**什么时候选**：用户想限制每次运行的花费上限，或者想让多台运行器共用一个密钥库，日志功能是顺带的；或者执行框架自身没有导出能力。它只能看到模型调用，工具调用要搭配类型 2 或类型 3。

**起点**：[LiteLLM Proxy](https://docs.litellm.ai/docs/proxy/logging)（开源，可把日志转发给 Langfuse 或 OTel）、[Portkey](https://portkey.ai/pricing)。

**要核实**：SaaS 版本的按请求定价，以及产品是否仍在积极开发（截至 2026-10，Helicone 被收购后进入维护模式）。

## 进一步调研

用决定这个槽位的问题逐个核对候选产品：

1. **运行器或编排器自带的展示够不够用？** 把人需要的东西（跨运行搜索、单次运行成本、保存时长）和运行页面或沙箱控制台实际提供的东西做对比。如果够用，就明确决定此槽位空缺。
2. **agent 执行框架如何导出追踪数据？** 先查清执行框架支持五种接入方式中的哪几种，再查产品接受哪几种。确认工具调用会以 span 形式到达，以及提示词和工具输出是否需要额外开启。
3. **能否自托管？** 许可证、哪个层级允许自托管、跑在什么环境上。当会话记录必须留在内部时，这一条是决定性的。
4. **成本结构是什么？** 计费单位、免费额度，以及按每次工具调用一个 span 估算的单次运行成本，再乘以每天的运行次数。
5. **数据保存多久？** 各层级的保存天数，对照出问题时人需要回看多久。

**答案在哪里**：厂商的定价页面（计费单位、层级、保存时长）；厂商针对具体执行框架的集成文档；执行框架自己的监控文档（导出什么、哪些开关还是测试版）；OpenTelemetry GenAI 语义约定；产品仓库里的许可证和发布活跃度；厂商更新日志或博客里的归属变更。

**最容易过时的信息**：免费额度和价格；测试版与预览版标记（Claude Code 追踪导出、Console 平台推送、厂商的 agent 视图）；归属和维护状态；计费单位；保存天数；GenAI span 名称。
