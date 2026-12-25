# Issue 跟踪器：本地 Markdown

本仓库的 issue 和规格说明以 Markdown 文件形式存在 `.scratch/` 里。

## 约定

- 一个功能一个目录：`.scratch/<feature-slug>/`
- 规格说明是 `.scratch/<feature-slug>/spec.md`
- 实现 issue 一张票一个文件，放在 `.scratch/<feature-slug>/issues/<NN>-<slug>.md`，编号从 `01` 开始，绝不把所有票合进一个文件
- triage 状态记录在每个 issue 文件靠顶部的一行 `Status:` 里（角色对应的字符串见 `triage-labels.md`）
- 评论和对话历史追加到文件底部的 `## Comments` 标题下

## 当技能说"发布到 issue 跟踪器"时

在 `.scratch/<feature-slug>/` 下创建一个新文件（目录不存在就先建）。

## 当技能说"取回相关工单"时

读取被引用路径上的文件。用户通常会直接给出路径或 issue 编号。

## 寻路操作

供 `/wayfinder` 使用。**地图**是一个文件，每张**子**工单一个文件。

- **地图**：`.scratch/<effort>/map.md`（正文承载 Notes / Decisions-so-far / Fog 三部分）。
- **子工单**：`.scratch/<effort>/issues/NN-<slug>.md`，编号从 `01` 开始，正文写明问题。一行 `Type:` 记录工单类型（`research` / `prototype` / `grilling` / `task`）；一行 `Status:` 记录 `claimed` / `resolved`。
- **阻塞关系**：靠顶部一行 `Blocked by: NN, NN`。它列出的所有文件都 `resolved` 后，这张票就解除阻塞。
- **前沿**：扫描 `.scratch/<effort>/issues/`，找未办结、未阻塞、未认领的文件；编号最小的中选。
- **认领**：把 `Status:` 设为 `claimed` 并保存，然后才能开工。
- **办结**：在 `## Answer` 标题下追加答案，把 `Status:` 设为 `resolved`，再在 `map.md` 的 `## Decisions so far` 标题下加一条上下文指针（要点加链接）。
