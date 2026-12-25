# 工程

我日常用于代码工作的技能。

## 用户调用

只有你亲自输入才能用到（Claude Code：`disable-model-invocation: true`；Codex：`agents/openai.yaml` 里的 `policy.allow_implicit_invocation: false`）。

- **[ask-matt](./ask-matt/SKILL.md)**：问一问哪个技能或流程适合你当前的情况。一个架在本仓库用户调用技能之上的路由器。
- **[grill-with-docs](./grill-with-docs/SKILL.md)**：盘问会话，同时构建你项目的领域模型，打磨术语，并就地更新 `GLOSSARY.md` 和 ADR。
- **[triage](./triage/SKILL.md)**：让 issue 沿着一套分诊角色的状态机流转。
- **[improve-codebase-architecture](./improve-codebase-architecture/SKILL.md)**：扫描代码库，找出可以加深模块的机会，用可视化 HTML 报告呈现，然后针对你选中的那一个进行盘问。
- **[setup-matt-pocock-skills](./setup-matt-pocock-skills/SKILL.md)**：为这套工程技能配置本仓库（issue 跟踪器、分诊标签、领域文档布局）。每个仓库运行一次。
- **[to-spec](./to-spec/SKILL.md)**：把当前对话变成一份规格，并发布到 issue 跟踪器。
- **[to-tickets](./to-tickets/SKILL.md)**：把任何计划、规格或对话拆成一组 tracer-bullet 工单（tracer bullet，指先打通全链路的小任务），每张工单声明自己的阻塞边，可以是本地文件里的文字，也可以是真实跟踪系统上的原生阻塞链接。
- **[implement](./implement/SKILL.md)**：构建规格或工单组描述的工作，在事先商定的接缝处驱动 `/tdd`，提交前用 `/code-review` 收尾。
- **[implement-spec](./implement-spec/SKILL.md)**：在一条集成分支上实现整份规格。把工单当任务图处理，在就绪前沿上并行运行实现者子智能体，把并发拉满，最后用 `/code-review` 收尾。
- **[wayfinder](./wayfinder/SKILL.md)**：把超大块的工作（一个智能体会话装不下）规划成 issue 跟踪器上一张由决定工单组成的共享地图，逐个解决，直到通往目标的路清晰可见。
- **[retro](./retro/SKILL.md)**：会话结束后，对编码智能体的环境（导航、自动检查、编码规范、引导文件、工具链）提出改进建议，按严重程度排序。

## 模型调用

模型和用户都能触发（触发描述写得丰富，方便模型自己找到它们）。

- **[prototype](./prototype/SKILL.md)**：构建一个用完即弃的原型来回答一个设计问题：一个可分享的单 HTML 文件，装状态和逻辑；或者多个可切换的 UI 变体。

- **[diagnosing-bugs](./diagnosing-bugs/SKILL.md)**：针对疑难 bug 和性能退化的有纪律的诊断循环：先建一个对这个 bug 会变红的反馈回路，然后最小化、提假设、插桩、修复、回归测试。
- **[research](./research/SKILL.md)**：对照高可信度的第一手资料调查一个问题，把发现写成仓库里一份带引用的 Markdown 文件，以后台智能体运行。
- **[tdd](./tdd/SKILL.md)**：测试驱动开发，走红绿重构循环。一次一个纵向切片地构建功能或修复 bug。
- **[domain-modeling](./domain-modeling/SKILL.md)**：主动构建并打磨项目的领域模型：挑战术语、用场景做压力测试、就地更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./codebase-design/SKILL.md)**：设计深模块的共享纪律和词汇：小接口、干净接缝、透过接口可测试。
- **[code-review](./code-review/SKILL.md)**：对固定点以来的 diff 做双轴评审：**Standards**（是否遵循仓库的编码规范，外加 Fowler 坏味道基线？）和 **Spec**（是否忠实实现了源头 issue/规格？），以并行子智能体运行。
- **[pr](./pr/SKILL.md)**：pull request 正文该有的形态：用最小的可视化呈现变更的摘要、证明它有效的前后对比证据，以及一个合并风险判定（单向门还是双向门，外加影响范围）。
- **[wizard](./wizard/SKILL.md)**：生成一个交互式 bash 向导脚本，带人走完只有人能做的步骤：开通基础设施、设置凭据或 CI 密钥、操作不熟悉的第三方控制台、运行一次性的迁移或切换。
