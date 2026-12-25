---
name: setup-matt-pocock-skills
description: "为本仓库配置工程技能所需的设置：确定 issue 跟踪器、triage 标签词汇表和领域文档布局。在首次使用其他工程技能之前运行一次。"
disable-model-invocation: true
---

# 配置 Matt Pocock 技能集

为工程技能所依赖的每仓库配置搭好骨架：

- **Issue 跟踪器**：issue 存在哪里（默认 GitHub；本地 Markdown 也开箱支持）
- **Triage 标签**：五个标准 triage 角色各自使用的字符串
- **领域文档**：`GLOSSARY.md` 和 ADR 放在哪里，以及读取它们的消费规则

这是一个靠提示词驱动的技能，不是确定性脚本。先探索，再汇报发现，和用户确认，然后写入。

## 流程

### 1. 探索

查看当前仓库，弄清它的初始状态。有什么读什么，不要假设：

- `git remote -v` 和 `.git/config`：这是 GitHub 仓库吗？是哪一个？
- 仓库根目录的 `AGENTS.md` 和 `CLAUDE.md`：存在吗？其中一个里已经有 `## Agent skills` 小节了吗？
- 仓库根目录的 `GLOSSARY.md` 和 `GLOSSARY-MAP.md`，以及旧命名 `CONTEXT.md` / `CONTEXT-MAP.md`。如果旧命名文件存在、并且内容是领域术语表（而不是 `CLAUDE.md` 链接的那个代理上下文文件），主动提出用 `git mv` 把它改成 `GLOSSARY` 命名，并在 `docs/agents/domain.md` 里改写这些名字。
- `docs/adr/` 和任何 `src/*/docs/adr/` 目录
- `docs/agents/`：这个技能之前的输出已经存在了吗？
- `.scratch/`：有这个目录说明本地 Markdown issue 跟踪器的惯例已经在使用中
- `triage` 技能装了吗？（本技能旁边有 `triage` 技能文件夹，或你的可用技能列表里有 `triage`。）这决定 B 部分要不要跑。
- DDD（领域驱动设计）意义上的[限界上下文](https://martinfowler.com/bliki/BoundedContext.html)（bounded context，一套领域术语和规则适用的边界）。绝大多数仓库只有一个。

### 2. 汇报发现并提问

总结哪些已存在、哪些缺失。然后按顺序过各个部分。一个部分，一个回答，再过下一个。

每个部分先给出推荐答案，让用户一个词就能接受。只有选择确实存在分岔时才给一行解释；探索阶段已经能确定的部分直接跳过（`triage` 没装就跳过 B 部分，只有一个限界上下文就跳过 C 部分）。

**A 部分：Issue 跟踪器。**

> 解释："issue 跟踪器"就是这个仓库的 issue 存放地。`to-tickets`、`triage`、`to-spec` 这些技能要读写它。它们需要知道该调 `gh issue create`、该往 `.scratch/` 下写 Markdown 文件，还是按你描述的其他流程走。选你实际用来跟踪这个仓库工作的地方。

默认立场：这些技能是为 GitHub 设计的。如果某个 `git remote` 指向 GitHub，就提议 GitHub。如果某个 `git remote` 指向 GitLab（`gitlab.com` 或自建实例），就提议 GitLab。其余情况（或用户另有偏好），给出选项：

- **GitHub**：issue 存在仓库的 GitHub Issues 里（使用 `gh` CLI）
- **GitLab**：issue 存在仓库的 GitLab Issues 里（使用 [`glab`](https://gitlab.com/gitlab-org/cli) CLI）
- **本地 Markdown**：issue 以文件形式存在本仓库的 `.scratch/<feature>/` 下（适合个人项目或没有远端的仓库）
- **其他**（Jira、Linear 等）：请用户用一段话描述工作流程；技能会把它记录为自由格式的文字

把选择写进 `docs/agents/issue-tracker.md`。GitHub 和 GitLab 模板带有一个"把 PR 当作请求入口"的开关，默认**关**。保持关闭：想让外部 PR 进入 triage 队列的用户，以后可以自己改文件里的这个开关。

GitHub 或 GitLab 跟踪器需要一个能连上的仓库。用户选了其中之一、但没有任何 `git remote` 指向该主机时，先向用户要仓库 URL 并接好线（需要时先 `git init`，再 `git remote add origin <url>`），然后才继续。完成的标志是在本目录里运行 `gh repo view` / `glab repo view` 能打印出项目信息；打印不出来就停下，告诉用户缺什么。

**B 部分：Triage 标签词汇表。** `triage` 技能没装（探索阶段已经告诉你了）就整段跳过，没装的技能不需要标签。

装了的话，只问一个问题：

> 要保留默认的 triage 标签吗？（推荐：**是**）

默认值是五个标准角色，标签字符串和角色名相同：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。回答**是**就原样写入。只有用户说不要（通常因为他们的跟踪器已经在用别的名字，例如用 `bug:triage` 对应 `needs-triage`），才收集替换名，让 `triage` 使用已有标签，而不是建出重复标签。

**C 部分：领域文档。** 默认**单上下文**（仓库根目录一个 `GLOSSARY.md` 加 `docs/adr/`）。这适合绝大多数仓库，直接写入，不用问。

只有探索发现多个限界上下文时，才提供**多上下文**方案（根目录一个 `GLOSSARY-MAP.md`，指向每个上下文各自的 `GLOSSARY.md`），然后确认他们要哪种布局。

### 3. 确认并允许修改

给用户看一份草稿，包括：

- 要加进 `CLAUDE.md` / `AGENTS.md`（选哪个见第 4 步的规则）的 `## Agent skills` 块
- `docs/agents/issue-tracker.md`、`docs/agents/domain.md`、`docs/agents/triage-labels.md` 的内容（最后一个只在 `triage` 装了的时候有）

写入之前允许用户修改。

### 4. 写入

**选要编辑的文件：**

- `CLAUDE.md` 存在就编辑它。
- 否则 `AGENTS.md` 存在就编辑它。
- 两个都不存在，就问用户要建哪个；不要替他们选。

`CLAUDE.md` 已存在时绝不新建 `AGENTS.md`（反之亦然）；永远编辑已有的那个。

选定文件里已有 `## Agent skills` 块时，就地更新其内容，不要追加重复块。不要覆盖用户对周边小节的修改。

块内容：

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.
```

GitLab 场景下，`### Issue tracker` 的摘要末尾加一句："用 `pr` 技能编写合并请求（MR）描述。"

只有 `triage` 装了、B 部分跑过，才写入 `### Triage labels` 子块和 `docs/agents/triage-labels.md`。没装时两者都省略。

B 部分在 GitHub 或 GitLab 上跑过时，为跟踪器缺少的每个已配置标签执行创建（`gh label create` / `glab label create`）。

然后以本技能文件夹里的种子模板为起点写入各文档文件：

- [issue-tracker-github.md](./issue-tracker-github.md)：GitHub issue 跟踪器
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md)：GitLab issue 跟踪器
- [issue-tracker-local.md](./issue-tracker-local.md)：本地 Markdown issue 跟踪器
- [triage-labels.md](./triage-labels.md)：标签映射（仅当 `triage` 已安装）
- [domain.md](./domain.md)：领域文档消费规则加布局

"其他"类 issue 跟踪器则根据用户的描述从零写 `docs/agents/issue-tracker.md`。

### 5. 完成

告诉用户配置完成。提一句：以后可以直接编辑 `docs/agents/*.md`；只有想更换 issue 跟踪器或从头再来时才需要重跑本技能。
