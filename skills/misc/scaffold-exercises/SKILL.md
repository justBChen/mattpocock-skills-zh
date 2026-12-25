---
name: scaffold-exercises
description: 创建能通过 lint（静态检查）的练习目录结构，包含章节、题目、答案和讲解。当用户想搭建练习骨架、创建练习占位文件，或新开一个课程章节时使用。
---

# 搭建练习骨架

创建能通过 `pnpm ai-hero-cli internal lint` 检查的练习目录结构，然后用 `git commit` 提交。

## 目录命名

- **章节**：`exercises/` 下的 `XX-section-name/`（例如 `01-retrieval-skill-building`）
- **练习**：章节目录下的 `XX.YY-exercise-name/`（例如 `01.03-retrieval-with-bm25`）
- 章节编号是 `XX`，练习编号是 `XX.YY`
- 名称用 dash-case（短横线命名：全小写，单词间用连字符）

## 练习的组成变体

每个练习至少要有下面这些子目录中的一个：

- `problem/`：学生工作区，里面放着留给学生完成的待办项
- `solution/`：参考答案实现
- `explainer/`：概念讲解材料，没有待办项

搭骨架时，除非计划里另有说明，默认用 `explainer/`。

## 必备文件

每个子目录（`problem/`、`solution/`、`explainer/`）都需要一个 `readme.md`，要求：

- **不能为空**（必须有真实内容，哪怕只有一行标题也行）
- 没有失效链接

搭骨架时，创建一个最小的 readme，包含标题和一句描述：

```md
# Exercise Title

Description here
```

如果子目录里有代码，还需要一个 `main.ts`（超过 1 行）。但对于骨架来说，只有 readme 的练习也可以。

## 工作流程

1. **解析计划**：提取章节名、练习名和变体类型
2. **创建目录**：对每个路径执行 `mkdir -p`
3. **创建占位 readme**：每个变体目录放一个带标题的 `readme.md`
4. **运行 lint**：用 `pnpm ai-hero-cli internal lint` 校验
5. **修复错误**：反复修改直到 lint 通过

## lint 规则摘要

lint 工具（`pnpm ai-hero-cli internal lint`）会检查：

- 每个练习都有子目录（`problem/`、`solution/`、`explainer/`）
- `problem/`、`explainer/`、`explainer.1/` 至少存在一个
- 主子目录里的 `readme.md` 存在且非空
- 没有 `.gitkeep` 文件
- 没有 `speaker-notes.md` 文件
- readme 里没有失效链接
- readme 里没有 `pnpm run exercise` 命令
- 每个子目录都需要 `main.ts`，除非它只有 readme

## 移动或重命名练习

重新编号或移动练习时：

1. 用 `git mv`（不要用 `mv`）重命名目录，保留 git 历史
2. 更新数字前缀以保持顺序
3. 移动之后重新运行 lint

示例：

```bash
git mv exercises/01-retrieval/01.03-embeddings exercises/01-retrieval/01.04-embeddings
```

## 示例：根据计划搭骨架

给定这样的计划：

```
Section 05: Memory Skill Building
- 05.01 Introduction to Memory
- 05.02 Short-term Memory (explainer + problem + solution)
- 05.03 Long-term Memory
```

创建：

```bash
mkdir -p exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer
mkdir -p exercises/05-memory-skill-building/05.02-short-term-memory/{explainer,problem,solution}
mkdir -p exercises/05-memory-skill-building/05.03-long-term-memory/explainer
```

然后创建 readme 占位文件：

```
exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer/readme.md -> "# Introduction to Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/explainer/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/problem/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/solution/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.03-long-term-memory/explainer/readme.md -> "# Long-term Memory"
```
