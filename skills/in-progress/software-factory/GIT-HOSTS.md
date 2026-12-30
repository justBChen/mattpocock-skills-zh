# Git 托管平台

> 调研时间为 2026-10，不保证信息仍然准确。先用它建立整体认识，再自行调研当前可选项：产品、价格、限制和测试版状态变化很快。

## 类型

### 一体化平台

Git 托管平台自带工单系统、可充当编排器的 CI 系统，以及托管运行器，全部共享同一条事件流和同一套权限模型。一个产品同时填上 Git 托管平台、工单系统、编排器和运行器四个槽位，它的 CI 运行页面往往还能覆盖可观测性平台。每个 PR、评审、标签和检查事件既可以通过 webhook（事件回调）获取，也是原生触发器，所以这一类型的触发事件目录最丰富。

**适合场景**：工厂从小起步、代码已经放在这里，或者用户想要一张账单和一个登录入口。这就是 [SKILL.md](SKILL.md) 里的「全在 GitHub」设计。这些厂商还提供自家 agent：它们可能与用户的运行竞争，也可以直接接入，成为其中的一个运行。

- [GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)：默认选择；有 Issues、Actions、Apps 和最大的集成生态。
- [GitLab](https://about.gitlab.com/pricing/)：一个产品里包含 issue、合并请求、CI/CD 和运行器，可选 SaaS（在线服务）或自管部署。

### 套件型 Git 托管平台

作为更大套件中一个模块销售的 Git 托管平台，工单系统是同一家族的另一个产品（Jira、Azure Boards），靠链接和 webhook 连接。工单事件从第二条事件流到达，所以编排器要合并两个事件源。

**适合场景**：组织已经在使用这套套件，成员日常都在 Jira 或 Azure Boards 里工作。工厂直接沿用该工单系统作为人机交互界面。

- [Bitbucket Cloud](https://support.atlassian.com/bitbucket-cloud/docs/api-request-limits/)：Atlassian 家的 Git 托管平台，与 Jira 和 Bitbucket Pipelines 配套。
- [Azure DevOps (Azure Repos)](https://learn.microsoft.com/en-us/azure/devops/integrate/concepts/rate-limits)：Repos、Boards、Pipelines 和 Entra 身份在同一个组织里，能填满全部四个槽位。
- [AWS CodeCommit](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability/)：使用 IAM 身份的纯 Git 托管平台；需要搭配外部工单系统和 CI。

### 自托管 Git 平台

用户在自己基础设施上运行的 Git 托管平台，通常和编排器、运行器在同一网络里。速率限制由运维方自己设定，上限取决于硬件。它填的每个槽位，升级、备份和可用性都由用户自己负责。

**适合场景**：代码必须留在内网或隔离网络里、用户不想按席位付费，或者 SaaS 的 API 配额限制了高频运行的工厂。Forgejo 和 Gitea 适合小团队，自带 issue 和兼容 GitHub Actions 的 CI；GitLab 自管版和 GitHub Enterprise Server 适合组织，保留各自的 Apps 和服务账号体系。

- [Forgejo](https://forgejo.org/2026-10-release-v17-0/)：社区治理、轻量，带 Forgejo Actions。
- [Gitea](https://about.gitea.com/)：轻量，带 Gitea Actions；也提供托管版。
- [GitLab 自管版](https://about.gitlab.com/install/)和 [GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@latest)：完整平台跑在用户自己的基础设施上。

### 评审优先与去中心化的 Git 托管平台

评审模式不同于「分支加 PR」的 Git 托管平台：按提交组织的补丁集 (patchset) 加投票标签，或者仓库分布在多个用户自运节点上组成联邦。多数工厂工具默认有 PR，所以要准备自己写更多胶水代码。在 Gerrit 里，自动检查运行用机器人账号投 `Verified` 票，人投 `Code-Review` 票。

**适合场景**：用户团队已经习惯这种评审方式，或者更看重联邦化而不是生态。

- [Gerrit](https://www.gerritcodereview.com/)：补丁集评审加标签投票；Android 和 Chromium 采用的模式。
- [Tangled](https://blog.tangled.org/ci/)：基于 AT Protocol 的 Git 托管，支持堆叠 PR，自带 CI 运行器。

### agent 原生 Git 托管平台

围绕 agent 是主要代码作者而设计的新一代 Git 托管平台：高提交吞吐、用服务端读取代替克隆、按 agent 归属记录操作。截至 2026-10，整个类型都还处于早期，门槛和速率限制可能没有公开资料：需要直接问厂商。

**适合场景**：工厂对同一个大仓库并发跑很多次运行，克隆耗时或 API 限制成为主要瓶颈。可以先用单个仓库的镜像试点，GitHub 留作退路。

- [Cursor Origin](https://cursor.com/origin)：出自 Graphite 团队，支持与 GitHub 同步，PR、评审和 push 事件的 webhook 带签名。
- [GitLab next-gen SCM](https://about.gitlab.com/blog/gitlab-next-gen-scm/)：重写的 GitLab 后端，提供无需克隆的 agent API。

### 面向运行的 Git 存储

无界面、API 优先的 Git 仓库服务，可以批量创建上千个仓库：有分支、提交和差异，但没有 PR、评审和门槛。它只填半个槽位，每次运行签发一个短命的单仓库令牌 (token)。

**适合场景**：运行需要便宜的临时仓库或派生仓库（每张工单一个 fork、存放 agent 的工作状态），而 PR 最终仍落在上面某种完整的 Git 托管平台上。

- [Cloudflare Artifacts](https://www.cloudflare.com/product/artifacts/)：构建在 Workers 上的兼容 Git 的存储；每个任务从基线派生一个仓库。
- [Pierre code.storage](https://code.storage/docs)：可贴牌的 Git API，支持临时分支。

## 进一步调研

用下面的问题逐个核对候选产品：

1. **触发事件**：哪些事件（PR 打开、push、评审提交、标签添加、检查完成）能以 webhook 形式到达编排器？投递内容是否带签名？
2. **身份**：运行能否以专用机器人或应用身份执行？这决定了运行是否可追溯、自动评审运行能否批准另一个身份提交的 PR，以及运行自己的 push 会不会触发下一次运行。
3. **门槛**：必过检查、必需批准和分支保护在用户的套餐和仓库可见性下是否可用？机器人能否加入豁免名单？
4. **速率限制**：所有运行器上的所有运行共享多少 API 配额，按什么单位计（安装、令牌、用户、工作区），配额如何随规模扩展？
5. **覆盖的槽位**：同一个产品覆盖了工单系统、编排器、运行器、可观测性平台中的哪几个？

答案要到一手资料里找：REST API 和 webhook 参考文档、速率限制页面、定价与套餐对比页面、访问令牌或应用文档、更新日志或发布说明。

最容易过时的信息：测试版和预览版状态（agent 原生和 Git 存储两个类型整体如此）、速率限制的具体数字、哪个套餐解锁哪些门槛，以及收购、关停、重新开放之后的可用性。举例来说，截至 2026-10，AWS CodeCommit 已重新对新客户开放，Bitbucket Data Center 只以与 Cloud 捆绑的混合许可证销售。

## 长期存在的坑

设计依赖其中任何一条之前，先核实它是否仍然成立。

- **GitHub 的 `GITHUB_TOKEN` 会掐断串联。** 内置 Actions 令牌触发的事件不会启动新的 workflow 运行（`workflow_dispatch` 和 `repository_dispatch` 除外），所以用它 push 的运行会悄悄中断下一次运行。从第一天起就给运行配 GitHub App 身份。
- **门槛功能往往要付费套餐。** 截至 2026-10，GitHub 私有仓库的 rulesets 需要 Pro、Team 或 Enterprise，GitLab 的审批规则需要 Premium，Bitbucket 的强制合并检查需要 Premium。
- **速率限制按身份计，机器人类型会改变限额。** 截至 2026-10，GitHub App 安装实例每小时 5000 次请求，`GITHUB_TOKEN` 只有 1000 次；Bitbucket 的用户令牌维持基础限额，访问令牌可随规模提升；Azure DevOps 按机器人的访问级别提高配额。
- **套件型工单系统意味着两条事件流。** 编排器要自己合并 Git 托管平台和工单系统两边的事件。
