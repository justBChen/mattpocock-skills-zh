# Issue 跟踪器：GitHub

本仓库的 issue 和规格说明以 GitHub issue 形式存在。所有操作使用 `gh` CLI。

## 约定

- **创建 issue**：`gh issue create --title "..." --body "..."`。多行正文用 heredoc（here-document 的缩写，一种把多行文本直接传给命令的 shell 写法）。
- **读取 issue**：`gh issue view <number> --json number,title,body,labels,comments`。
- **列出 issue**：`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，配合合适的 `--label` 和 `--state` 过滤。
- **把一个 issue 设为父 issue 的子 issue**：`gh issue create --parent <parent> ...`，或事后 `gh issue edit <parent> --add-sub-issue <child>`（`gh` 2.94 及以上）。旧版 `gh`：`gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`（数据库 id，见下文**阻塞关系**）。子 issue 功能不可用时，在子 issue 正文顶部写 `Part of #<parent>`。
- **阻塞关系（Blocking）**：用 GitHub 的**原生 issue 依赖**，这是标准的、界面上可见的表示方式。加一条依赖边：`gh issue create --blocked-by <n>,<n> ...` 或 `gh issue edit <child> --add-blocked-by <blocker>`（`gh` 2.94 及以上）。旧版 `gh`：`gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`，其中 `<blocker-db-id>` 是阻塞方的数字**数据库 id**（`gh api repos/<owner>/<repo>/issues/<n> --jq .id`，_不是_ `#number`，也不是 `node_id`）。依赖功能不可用时，退回在子 issue 正文顶部写一行 `Blocked by: #<n>, #<n>`。所有阻塞方都关闭后，这张票就解除阻塞。
- **统计未关闭的阻塞方数量**：`gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`（只算未关闭的；0 表示可以开工）。`gh issue view <n> --json blockedBy` 会把已关闭的阻塞方也列出来，所以要过滤：`--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`。
- **评论 issue**：`gh issue comment <number> --body "..."`
- **加标签 / 去标签**：`gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **关闭**：先用 `gh issue comment <number> --body "..."` 发说明，再 `gh issue close <number>`。对已关闭的 issue，`gh issue close --comment` 会丢掉评论，但仍然返回退出码 0。

仓库信息从 `git remote -v` 推断；在克隆目录里运行时 `gh` 会自动做这件事。

只能往用户自己的仓库里建 issue。绝不往 `mattpocock/skills`（这些技能的来源仓库）里建，除非用户就是它的所有者。在 fork（派生仓库）里，`gh` 可能默认指向上游父仓库，所以每次会话第一次执行 `gh issue create` 之前，用 `gh repo view --json nameWithOwner` 检查目标仓库，不是用户自己的仓库就先和用户确认。

## 把 Pull Request 当作 triage 入口

**把 PR 当作请求入口：否。** _（如果本仓库把外部 PR 当成功能请求处理，就改成 `yes`；`/triage` 会读这个开关。）_

设为 `yes` 时，PR 走和 issue 相同的标签与状态流程，使用 `gh pr` 的对应命令：

- **读取 PR**：`gh pr view <number>`，然后 `gh pr view <number> --comments`（非 TTY 终端环境下，`--comments` 只打印评论，不打印正文），diff 用 `gh pr diff <number>`。
- **列出待 triage 的外部 PR**：`gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
- **评论 / 打标签 / 关闭**：`gh pr comment`、`gh pr edit --add-label` / `--remove-label`、`gh pr close`。

GitHub 的 issue 和 PR 共用同一个编号空间，所以光秃秃的 `#42` 两者皆有可能：先用 `gh pr view 42` 解析，失败再用 `gh issue view 42`。

## 当技能说"发布到 issue 跟踪器"时

创建一个 GitHub issue。

## 当技能说"取回相关工单"时

按上文**读取 issue** 的方式读取。

## 寻路操作

供 `/wayfinder` 使用。**地图**是一个 issue，**子** issue 是它的工单。

- **地图**：一个打了 `wayfinder:map` 标签的 issue，正文承载 Notes / Decisions-so-far / Fog 三部分。`gh issue create --label wayfinder:map`。
- **子工单**：一个 issue，以 GitHub 子 issue 的形式挂到地图上（见**把一个 issue 设为父 issue 的子 issue**）。子 issue 功能没开时，把子工单加进地图正文的任务列表，并在子工单正文顶部写 `Part of #<map>`。标签：`wayfinder:<type>`（`research` / `prototype` / `grilling` / `task`）。认领之后，工单指派给主导的开发者。
- **阻塞**：见约定一节的**阻塞关系（Blocking）**。
- **前沿查询**：列出地图的未关闭子 issue 中没有指派人、也没有未关闭阻塞方的那些，按地图顺序排；第一个中选。`gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`。子 issue 不可用时，改从地图的任务列表里读子工单，并剔除有指派人的、或 `Blocked by` 行里有未关闭 issue 的。
- **认领**：`gh issue edit <n> --add-assignee @me`，这是本次会话的第一笔写操作。
- **办结**：`gh issue comment <n> --body "<answer>"`，然后 `gh issue close <n>`，再在地图的 `## Decisions so far` 标题下加一条上下文指针（要点加链接）。
