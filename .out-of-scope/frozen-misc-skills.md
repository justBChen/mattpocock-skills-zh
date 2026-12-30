# 对 `misc/` 技能的修改

`skills/misc/` 下的技能（`git-guardrails-claude-code`、`migrate-to-shoehorn`、`scaffold-exercises`，以及以后放进这个目录的任何技能）已冻结。针对它们的 bug 报告、功能请求和 PR 一律关闭。

## 为什么这在收录范围之外

`misc/` 存放的是我保留但很少使用的技能。它们不是正式发布技能：不随 Claude Code 插件发布，没有文档页，我自己日常也不再用了，所以我没法判断一个修复对不对，也没法发现一个修复弄坏了别的东西。按正式发布技能同样的标准维护它们，要付出和正式发布技能一样的成本，换来的使用量却只有零头。

它们留在仓库里不维护，因为有些人按现状还能用。如果某个技能对你不管用，用 skills.sh 安装后修改你自己的那份副本：那些文件归你，随便改。

如果以后某个 `misc/` 技能被移回 `engineering/` 或 `productivity/` 正式发布，从那时起它重新回到收录范围内。

## 过往请求

- #14："setup-pre-commit/SKILL.md 里可能的错别字"
- #301："`block-dangerous-git.sh` 能被任何 git 全局选项绕过（例如 `git -C <dir> push`）"
- #465："git-guardrails-claude-code 的文档没写它相对 Claude Code 内置 deny 规则的优势"
- #898："git-guardrails-claude-code：缺少 jq 时钩子会放行，且漏掉常见的 git 写法"
