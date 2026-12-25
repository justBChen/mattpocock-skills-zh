# 在评审代理向文档的技能里延迟加载 `writing-for-agents`

`retro` 每次运行都会加载 `writing-for-agents`，不是只在要写文档之前才加载。以下请求在收录范围之外：把加载推迟到技能真正要编辑某个技能文件、`AGENTS.md`/`CLAUDE.md` 或文档的那一刻。

## 为什么这在收录范围之外

`writing-for-agents` 不只是风格指南。它定义了什么是无实效指令（no-op，指对模型行为没有实际影响的语句）、什么是好技能，而 `retro` 在写出任何东西之前，就要用这些定义去评审它读到的引导文件（steering files，指 CLAUDE.md、AGENTS.md 这类给代理定方向的文件）。一场只读文件、只出报告的 retro 同样需要它。改成延迟加载，评审 No-ops 和 Skills 类候选项时手上就没有评判标准了。

## 过往请求

- #1238："retro：只在写文档前加载 writing-for-agents"（已关闭）
