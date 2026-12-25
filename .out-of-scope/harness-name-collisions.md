# 为避开宿主环境内置命令而给技能改名

宿主环境（harness，指运行技能的 AI 工具）自带了同名的内置命令或技能（`/prototype`、`/research`、`/code-review` 等）时，本仓库不会因此改技能名。以下请求都在收录范围之外：为避开重名而给技能改名，或增加别名。

## 为什么这在收录范围之外

宿主环境一直在新增内置命令，而且各家自己定名字。每次有内置命令撞上我们在用的名字就改名，等于在 Claude Code、Copilot、Devin 及其他工具之间追赶一个不停移动的目标，而且每次改名都会破坏所有用户已经养成的使用习惯和技能之间的全部互相引用。

两个同名条目如何取舍，是宿主环境的行为，不是技能的行为。无论它选中哪个，技能文本本身都是对的。

在 Claude Code 里，最简单的解决办法是关掉内置技能：在 `~/.claude/settings.json` 里设 `"disableBundledSkills": true`。这样每个名字只指向一个技能，我们的技能之间用裸名字互相调用时也不例外。

其他情况下，解决办法是带命名空间的调用。Claude Code 插件把每个技能都挂在插件名下，所以总能显式地调用到我们的技能：

```
/mattpocock-skills:research
/mattpocock-skills:code-review
```

如果你是用 skills.sh 安装的，文件归你所有：在你自己的副本里改目录名和 `name:` 字段即可。

如果某个宿主环境完全不提供任何途径去调用带命名空间的或改过名的技能，把这个问题报告给该宿主环境。

## 过往请求

- #423："/code-review 遮住了 Claude Code 自己的 review 技能"
- #483："/code-review 与 Claude Code 内置命令重名"
- #857："给 research 技能改名，避开 Copilot 内置的 /research 命令"
- #1019："简写 `/prototype` 与 Claude Code 新的隐藏内置技能 `/prototype` 冲突"
- #1037："技能名与 devin cli 内置命令重叠"
