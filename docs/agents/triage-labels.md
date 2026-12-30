# 分诊标签

这套技能谈论问题时，只用五个标准分诊角色（triage role，分诊指给问题单分类定级）。本文件把每个角色对应到本仓库问题跟踪器里实际使用的标签字符串。

| mattpocock/skills 里的标签 | 我们跟踪器里的标签 | 含义 |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | 维护者需要评估这个 issue |
| `needs-info`               | `needs-info`         | 等待提交者补充信息 |
| `ready-for-agent`          | `ready-for-agent`    | 已完全明确，可交给无人值守（AFK，代理独立完成）的代理执行 |
| `ready-for-human`          | `ready-for-human`    | 需要人来实现 |
| `wontfix`                  | `wontfix`            | 不予处理 |

技能提到某个角色时（例如"打上 AFK 就绪的分诊标签"），你要拿这张表里对应的标签字符串去操作。

给 issue 选状态之前，先对照 [`SCOPE.md`](../../SCOPE.md) 评判每个 issue。评判不通过的 issue 用 "not planned" 状态关闭。
