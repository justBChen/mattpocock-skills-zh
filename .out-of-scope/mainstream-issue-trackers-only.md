# 问题跟踪器集成：只支持 GitHub、GitLab 和本地 markdown

`setup-matt-pocock-skills` 只为三种问题跟踪器提供一等支持，每种对应 `skills/engineering/setup-matt-pocock-skills/` 下的一个种子模板：

- **GitHub**（`issue-tracker-github.md`，通过 `gh`）
- **GitLab**（`issue-tracker-gitlab.md`，通过 `glab`）
- **本地 markdown**（`issue-tracker-local.md`，`.scratch/` 下的文件）

为任何其他跟踪器增加一等后端的请求都在收录范围之外。这包括 Jira、Linear、Azure DevOps、Trello、YouTrack，以及各种新的面向代理的跟踪器。

## 为什么这在收录范围之外

每个问题跟踪器后端都会把一套命令行接口形态（命令、参数、输出解析）硬编码进技能里。每加一个后端就是一块永久的维护面：它要随着该工具命令行接口的演进保持可用，还要持续和 `/to-spec`、`/to-tickets`、`/triage` 等技能放在一起测试。我用 GitHub，所以那是我唯一能真正保持正确的后端。GitLab 的接口形态和 GitHub 足够接近，可以顺带支持；本地 markdown 完全不需要命令行工具。

流行程度改变不了这一点。Jira 使用广泛，也有官方命令行工具（`acli`），但它仍然不会得到模板：它不是我自己运行的后端，有自己的一套链接语义、工作流状态和命令行怪癖要持续测试。不管这个工具主流不主流，这份成本都落在我身上。

其他所有跟踪器都走 `/setup-matt-pocock-skills` 里的 **Other** 选项：你用一段话描述你的工作流，技能把它以文字形式记录进 `docs/agents/issue-tracker.md`。那个文件归你所有。如果你打磨出了一套能用的 Jira 或 Linear 工作流，把它放在你自己的仓库里或发布出去，然后让 setup 指向它。

## 过往请求

- #99："把 dex 加为问题跟踪器后端"（提出请求时 dex 诞生约 3 个月，约 300 个 star）
- #258："通过 Rovo MCP 把 Jira 加为一等问题跟踪器"
- #1137："通过 Atlassian 官方命令行工具（`acli`）把 Jira 加为一等问题跟踪器"
