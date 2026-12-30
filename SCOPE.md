# 收录范围

本仓库是我每天使用的技能集合，收录是精心筛选过的：欢迎提想法，但每个想法都按下面的标准评判。issue（问题单）只用于跟踪对技能的修改。疑问和讨论请去 [GitHub Discussions](https://github.com/mattpocock/skills/discussions)。

## 标准

一个想法或反馈 issue 只有同时满足**两条**才会保持开放：

1. **观察到的失败。**它描述的是真实会话里出过的具体问题：你运行了什么、技能做了什么、你期望什么。假想式的改进（"如果能……就更好了"）不满足这一条。
2. **符合理念。**它不与 [`.out-of-scope/`](./.out-of-scope/) 里的任何文件或过去的拒绝决定相抵触，也不是配置选项、不是针对特定宿主环境（harness，指运行技能的 AI 工具）的分支、不是迁就某一个人工作流的小改动。这些东西应该放进你自己的 `CLAUDE.md` / `AGENTS.md`，或者放进一个分支仓库（skills.sh 给你的就是可编辑的副本）。

改动大小不影响评判：一个词的修复和一次重写面对同样的标准。表情回应和 +1 评论不算数。

## 按分类目录

- **`engineering/`、`productivity/`、`in-progress/`**：按上面的标准评判。
- **`misc/`**：已冻结、不维护。所有 issue 一律关闭。见 [`frozen-misc-skills.md`](./.out-of-scope/frozen-misc-skills.md)。
- **新技能**：不再接受提案和贡献。如果这个行为能用现有技能组合出来，就不新建技能。见 [`new-skills.md`](./.out-of-scope/new-skills.md)。

## 已决定的事项

[`.out-of-scope/`](./.out-of-scope/) 下的每个文件记录一个被拒绝的概念和拒绝原因。提 issue 之前先读它们：

- [`frozen-misc-skills.md`](./.out-of-scope/frozen-misc-skills.md)
- [`harness-name-collisions.md`](./.out-of-scope/harness-name-collisions.md)
- [`mainstream-issue-trackers-only.md`](./.out-of-scope/mainstream-issue-trackers-only.md)
- [`native-question-tool.md`](./.out-of-scope/native-question-tool.md)
- [`new-skills.md`](./.out-of-scope/new-skills.md)
- [`question-limits.md`](./.out-of-scope/question-limits.md)
- [`setup-skill-verify-mode.md`](./.out-of-scope/setup-skill-verify-mode.md)
- [`subagent-recursion.md`](./.out-of-scope/subagent-recursion.md)

## 无法明确判断的 issue

如果一个 issue 没法按标准评判，就追问一轮并打上 `needs-info` 标签。提交者 14 天内不回复，issue 关闭。被拒绝的 issue 以 "not planned" 状态关闭。
