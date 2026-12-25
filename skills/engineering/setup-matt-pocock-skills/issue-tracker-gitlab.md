# Issue 跟踪器：GitLab

本仓库的 issue 和规格说明以 GitLab issue 形式存在。所有操作使用 [`glab`](https://gitlab.com/gitlab-org/cli) CLI。

## 约定

- **创建 issue**：`glab issue create --title "..." --description "..."`。多行描述用 heredoc（here-document 的缩写，一种把多行文本直接传给命令的 shell 写法）。传 `--description -` 会打开编辑器。
- **读取 issue**：`glab issue view <number> --comments`。要机器可读的输出就加 `-F json`。
- **列出 issue**：`glab issue list -O json`，配合合适的 `--label` 过滤。
- **评论 issue**：`glab issue note <number> --message "..."`。GitLab 把评论叫做 "note"。
- **加标签 / 去标签**：`glab issue update <number> --label "..."` / `--unlabel "..."`。多个标签用逗号分隔，或重复传同一个参数。
- **关闭**：`glab issue close <number>`。`glab issue close` 不接受关闭说明，所以先用 `glab issue note <number> --message "..."` 发说明，再关闭。
- **合并请求**：GitLab 把 PR 叫做 "merge request"（合并请求，简称 MR）。使用 `glab mr create`、`glab mr view`、`glab mr note create` 等：把 `gh pr ...` 里的 `pr` 换成 `mr`，把 `comment --body` 换成 `note create --message`。

仓库信息从 `git remote -v` 推断；在克隆目录里运行时 `glab` 会自动做这件事。

## 把合并请求当作 triage 入口

**把 MR 当作请求入口：否。** _（如果本仓库把外部合并请求当成功能请求处理，就改成 `yes`；`/triage` 会读这个开关。）_

设为 `yes` 时，MR 走和 issue 相同的标签与状态流程，使用 `glab mr` 的对应命令：

- **读取 MR**：`glab mr view <number> --comments`，diff 用 `glab mr diff <number>`。
- **列出待 triage 的外部 MR**：`glab mr list -O json`，然后只保留作者不是项目成员或所有者的 MR（外部贡献者的 MR，而不是维护者自己正在做的活）。
- **评论 / 打标签 / 关闭**：`glab mr note create`、`glab mr update --label` / `--unlabel`、`glab mr close`。

和 GitHub 不同，GitLab 的 issue 和 MR 分开编号，所以只要知道维护者指的是哪个入口，`#42` 就没有歧义。

## 当技能说"发布到 issue 跟踪器"时

创建一个 GitLab issue。

## 当技能说"取回相关工单"时

运行 `glab issue view <number> --comments`。

## 寻路操作

供 `/wayfinder` 使用。**地图**是一个 issue，**子** issue 是它的工单。

- **地图**：一个打了 `wayfinder:map` 标签的 issue，正文承载 Notes / Decisions-so-far / Fog 三部分。`glab issue create --label wayfinder:map`。（在带原生 epic 功能的 GitLab 付费档位上，也可以用 epic 承载地图；打标签的 issue 在任何档位都能用。）
- **子工单**：一个 issue，描述顶部写 `Part of #<map>`，与地图建立关联（`glab issue create --linked-issues <map> --link-type relates_to`），标签为 `wayfinder:<type>`（`research` / `prototype` / `grilling` / `task`）。认领之后，工单指派给主导的开发者。
- **阻塞关系（Blocking）**：用 GitLab 的**原生阻塞链接**，这是标准的、界面上可见的表示方式。通过 `/blocked_by #<n>` 快捷指令添加，以评论形式发出（`glab issue note <child> --message "/blocked_by #<blocker>"`）。原生阻塞链接是 Premium/Ultimate 档位的功能；免费档（或功能不可用）时，退回在描述顶部写一行 `Blocked by: #<n>, #<n>`。所有阻塞方都关闭后，这张票就解除阻塞。
- **前沿查询**：用 `glab api projects/:id/issues/<map>/links` 列出地图的子工单，保留带 `wayfinder:<type>` 标签的未关闭 issue；剔除有未关闭阻塞方的（原生 `blocked_by` 链接指向未关闭 issue，用 `glab api projects/:id/issues/<child-iid>/links` 查；或 `Blocked by` 行里有未关闭 issue），以及有指派人的；按地图顺序第一个中选。
- **认领**：`glab issue update <n> --assignee @me`，这是本次会话的第一笔写操作。
- **办结**：`glab issue note <n> --message "<answer>"`，然后 `glab issue close <n>`，再在地图的 `## Decisions so far` 标题下加一条上下文指针（要点加链接）。
