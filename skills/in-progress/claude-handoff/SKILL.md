---
name: claude-handoff
description: 把当前对话交接给一个全新的后台代理，让它立即接手工作。
argument-hint: "下一个会话将用于做什么？"
disable-model-invocation: true
---

为当前对话写一份交接摘要，让一个全新的代理能接着干。把它保存到用户操作系统的临时目录，然后启动一个后台代理，把这份摘要作为它的提示词注入：`claude --bg --name "<descriptive name>" -- "$(cat <summary file>)"`。以文件方式传入可以避免 shell 执行摘要里的反引号或展开其中的 `$`。后台代理在当前工作目录启动并立即返回；用户用 `claude agents` 管理它。

始终传 `-n`/`--name` 并配一个有描述性的名字（例如 `--name "Fix login bug"`）；这个名字会显示在任务列表、会话选择器和终端标题里。

在摘要里包含一个"建议技能"（suggested skills）小节，写明下一个代理应当用 Skill 工具调用哪些技能。

不要重复其他产物（规格文档、计划、ADR、issue、提交、diff）里已有的内容。用路径或 URL 引用它们即可。

删节任何敏感信息，例如 API key、密码或个人身份信息，因为这份摘要会成为代理的提示词。

如果用户传入了参数，把参数当作对下一个会话重点的描述，按它来裁剪摘要。
