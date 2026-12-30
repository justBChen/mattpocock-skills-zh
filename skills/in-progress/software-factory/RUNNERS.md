# 运行器

> 调研时间为 2026-10，不保证信息仍然准确。先用它建立整体认识，再自行调研当前可选项：产品、价格、限制和测试版状态变化很快。

运行器 (runner) 是**可丢弃**的：每次运行都在一台全新的机器上开始，结束后什么都不留。填这个槽位的有五种类型，主要区别在于 agent 循环（agent 反复接收任务、调用工具、读取结果、决定下一步的循环）归谁、机器归谁：

| 类型 | agent 循环 | 机器 | 还能填的槽位 |
| --- | --- | --- | --- |
| CI 运行器 | 自己的，跑在 CI job 里 | CI 厂商的，或自己的 | 编排器、可观测性平台 |
| 微虚拟机 (microVM) API | 自己的，跑在编排器或运行器里 | 提供商的 | 无 |
| 捆绑 agent 平台 | 厂商的 | 厂商的 | 部分编排器、可观测性平台 |
| 自带工作机 (bring-your-own worker) | 厂商的 | 自己的 | 部分编排器、可观测性平台 |
| 自己的 VPS 或容器 | 自己的 | 自己的 | 无 |

运行器按运行逐个选择：评审运行用便宜的 CI 运行器、实现运行用微虚拟机，是正常的设计。

## CI 运行器

每个 CI job 都会拉起一台全新的虚拟机或 pod，由 Git 托管平台自己的 workflow 引擎负责启动；agent 命令行程序只是 job 里的一个步骤。编排器通过 workflow 触发器（issue、PR、定时、手动派发）启动运行，用并发组 (concurrency group) 防止两次运行处理同一张工单。托管运行器天生可丢弃；自托管运行器通过临时模式达到同样效果：每个 job 一个 pod，跑完就删。按分钟计费。

**适合场景**：Git 托管平台是 GitHub 或 GitLab，且每个触发事件都是 Git 托管平台事件或定时时钟：workflow 文件就是编排器，运行页面就是可观测性平台，一个产品填三个槽位。

起点：
- [GitHub Actions](https://docs.github.com/en/actions/reference/limits)：全 GitHub 工厂的默认选择；[定价](https://docs.github.com/en/billing/reference/actions-runner-pricing)。
- [Claude Code GitHub Action](https://code.claude.com/docs/en/github-actions)：把 Claude Code 作为 workflow 里的一个步骤。
- [GitLab hosted runners](https://docs.gitlab.com/ci/runners/hosted_runners/linux/)：每个 job 一台临时虚拟机。
- [Actions Runner Controller](https://docs.github.com/en/actions/concepts/runners/actions-runner-controller)：自托管，在用户自己的 Kubernetes 上每个 job 跑一个临时 pod。

## 微虚拟机 API

一次 SDK 调用就能在大约一秒内创建一台隔离的微虚拟机 (microVM，厂商称「沙箱」)；编排器在它里面执行命令，或者在里面启动 agent 命令行程序。按 vCPU 和内存的秒数计费。编排器每次运行创建一台，结束时销毁，并设置超时作为最后保底。提供商还卖持久化功能（暂停和恢复、快照、磁盘）；工厂只把它们当缓存用，跨运行的记忆保存在工单系统、Git 托管平台和编排器里。

**适合场景**：工厂有自己的编排器（一个服务、一个队列），需要大量短命、并行的运行，又不想管机器。对比时看三点：最长运行时间、并发上限、等待模型的时间是否计费：截至 2026-10，Vercel 只对实际占用的 CPU 计费，所以在那里等模型的时间几乎免费。

起点：[E2B](https://e2b.dev/pricing)、[Daytona](https://www.daytona.io/pricing)、[Modal Sandboxes](https://modal.com/docs/guide/sandboxes)、[Vercel Sandbox](https://vercel.com/docs/vercel-sandbox/pricing)。

## 捆绑 agent 平台

自带运行器的托管编码 agent：厂商为每次运行分配一台全新的虚拟机或容器，在里面跑自己的 agent 循环，最后 push 一个分支或 PR。运行结束后只有分支保留下来。运行由 Git 托管平台或工单系统里的 @提及或指派、聊天消息、定时计划或 HTTP 调用启动，所以平台承担了编排器的大部分职责；它的会话记录视图则填上可观测性平台。费用并入席位或订阅，或按运行次数计费。

**适合场景**：用户想要最少的活动部件，并且认可该厂商的 agent。要确认它的触发器覆盖用户在用的工单系统。

起点：
- [Claude Code cloud](https://code.claude.com/docs/en/claude-code-on-the-web)，其[定时任务](https://code.claude.com/docs/en/routines)支持 cron、API 和 GitHub 事件触发。
- [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)：API 优先；针对一个环境创建运行，并以流的方式接收事件。
- [Codex cloud](https://developers.openai.com/codex/cloud)：每个任务一个容器。
- [Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)：把 issue 指派给 Copilot；它的运行器是 GitHub Actions 运行器。

## 自带工作机

捆绑平台保留自己的 agent 循环和运行队列，但工具调用在用户自己托管的工作机 (worker) 上执行。工作机主动向厂商轮询、认领一次运行、执行完退出：结构与自托管 CI 运行器相同。可丢弃性由用户负责：把工作机放在 Kubernetes 或微虚拟机 API 上运行，让每次运行拿到全新磁盘。费用是厂商的席位费或用量费，加上用户自己的机器成本。

**适合场景**：用户想用捆绑 agent，但运行需要访问私有网络、数据必须留在用户自己的机器上，或者要用定制硬件。

起点：[Claude Code self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)、[Cursor self-hosted pool](https://cursor.com/docs/cloud-agent/self-hosted-pool)、[Copilot coding agent on ARC](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment)。

## 自己的 VPS 或容器

用户租用或自己运维的机器，每次运行用一个全新容器（或全新机器）：机器可以存在几个月，容器只活一次运行。最长运行时间由编排器设定的截止时间决定。可丢弃性靠 `docker run --rm`、设置 `ttlSecondsAfterFinished: 0` 的 Kubernetes Job，或者运行结束就销毁机器来实现；所有缓存都放在下次运行可有可无的路径上。费用是包月固定，或者按运行秒数计。

**适合场景**：运行时间长、稳定或计算量大，每小时成本是主要因素，或者已经有一台服务器在承载编排器。

起点：[Fly Machines](https://docs.fly.io/machines/overview)（[定价](https://docs.fly.io/about/pricing)）、[Hetzner Cloud](https://www.hetzner.com/cloud/) 加 Docker、[Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)。

## 进一步调研

### 决定这个槽位的问题

带着工厂实际的运行需求，用下面的问题逐个核对候选产品：

1. **编排器如何启动一次运行？** workflow 触发器、SDK 调用、@提及、HTTP 调用，还是工作机从厂商队列领取。这与设计里已选定的编排器合不合得上？
2. **最长运行时间和并发上限是多少？** 查清每个套餐层级的默认超时和上限，以及达到上限时会发生什么，再对照设计里最长的运行和最忙的突发时段。
3. **成本结构是什么？** 按分钟、按 vCPU 和内存秒数、只按实际占用 CPU、按运行次数、按席位，还是包月。等待模型的时间计不计费？模型 token 是含在价格里还是另算？
4. **可丢弃性如何实现？** 默认全新、一个临时模式开关，还是编排器自己负责销毁。有哪些持久化功能，设计能否把它们只当缓存用？
5. **一次运行能访问什么？** 私有网络访问、出站防火墙或白名单、密钥如何送达运行器，以及还有谁能读到这些密钥。
6. **它还能填哪些槽位？** 它能读取的触发事件算作编排器的覆盖范围，它的运行页面或会话记录算作可观测性平台的覆盖范围。

### 答案在哪里

- 厂商的**限制或配额页面**和**定价页面**，优先于产品介绍页。
- 创建调用的 **SDK 或 API 参考文档**：其中的超时、生命周期和网络参数。
- **安全或网络文档**：防火墙、白名单和密钥处理。
- **更新日志或发布说明**：测试版、预览版和正式版状态，以及套餐门槛（Team、Enterprise）。
- CI 运行器还要看 Git 托管平台的**计费文档**。

### 最容易过时的信息

- **价格和免费额度。** 截至 2026-10，GitHub 曾宣布对自托管运行器按分钟收费，后来又推迟了。
- **测试版、预览版和抢先体验状态**，以及哪个套餐解锁哪个功能。截至 2026-10，Claude Managed Agents 和 Claude Code 自托管环境都还在测试版。
- 各层级的**默认超时和最长运行时间**。
- 捆绑平台的**触发器集成**：哪些工单系统和聊天工具能启动运行。
- **启动耗时**，这是厂商口径的数字；如果重要就自己实测。

上面各类型的特征（循环归谁、机器归谁、能填哪些槽位）变化很慢；相比文中的任何数字，优先相信这些特征。
