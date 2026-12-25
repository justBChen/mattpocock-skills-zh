# 范围外知识库（Out-of-Scope）

仓库里的 `.out-of-scope/` 目录存放被拒绝的功能请求的持久记录。它有两个用途：

1. **组织记忆**：记下某个功能为什么被拒绝，issue 关闭后理由不会丢失
2. **去重**：新 issue 进来时如果与之前某次拒绝相符，技能可以直接亮出先前的决定，不必重新争论一遍

## 目录结构

```
.out-of-scope/
├── dark-mode.md
├── plugin-system.md
└── graphql-api.md
```

每个**概念（concept）**一个文件，而不是每个 issue 一个文件。多个请求同一件事的 issue 归入同一个文件。

## 文件格式

文件应当用轻松、易读的风格来写，按短设计文档的写法，而不是数据库条目的写法。用段落、代码示例和例子把理由讲清楚，让第一次读到的人也能看明白、用得上。

```markdown
# Dark Mode

This project does not support dark mode or user-facing theming.

## Why this is out of scope

The rendering pipeline assumes a single color palette defined in
`ThemeConfig`. Supporting multiple themes would require:

- A theme context provider wrapping the entire component tree
- Per-component theme-aware style resolution
- A persistence layer for user theme preferences

This is a significant architectural change that doesn't align with the
project's focus on content authoring. Theming is a concern for downstream
consumers who embed or redistribute the output.

```ts
// The current ThemeConfig interface is not designed for runtime switching:
interface ThemeConfig {
  colors: ColorPalette; // single palette, resolved at build time
  fonts: FontStack;
}
```

## Prior requests

- #42: "Add dark mode support"
- #87: "Night theme for accessibility"
- #134: "Dark theme option"
```

### 文件命名

概念用简短、有描述性的 kebab-case 名称（全小写、单词间用连字符）：`dark-mode.md`、`plugin-system.md`、`graphql-api.md`。名称要做到让人浏览目录时不用打开文件就知道拒绝的是什么。

### 写理由

理由要有实质内容：不是"我们不想要"，而是为什么。好的理由会引用：

- 项目范围或理念（"本项目专注于 X；主题是下游使用者的事"）
- 技术约束（"支持它需要 Y，这与我们的 Z 架构冲突"）
- 战略决策（"我们选择用 A 而不是 B，因为……"）

理由要经得起时间。避免引用临时情况（"我们现在太忙"）；那不是真正的拒绝，是推迟。

## 什么时候查 `.out-of-scope/`

分诊期间（第 1 步：收集上下文），读取 `.out-of-scope/` 下的所有文件。评估新 issue 时：

- 检查该请求是否与某个已有的范围外概念相符
- 匹配按概念相似度来，不按关键词："night theme"（夜间主题）与 `dark-mode.md` 相符
- 如果匹配上了，把它呈给维护者："这与 `.out-of-scope/dark-mode.md` 说的是同一件事。我们之前因为[理由]拒绝过。你现在还是同样的看法吗？"

维护者可能：

- **确认**：新 issue 被追加到已有文件的 "Prior requests" 列表里，然后关闭
- **重新考虑**：删除或更新该范围外文件，issue 走正常分诊流程
- **不认同**：两个 issue 相关但不是一回事，继续正常分诊

## 什么时候写 `.out-of-scope/`

只有当一项 **enhancement（功能增强，不是 bug）**被*拒绝*并标为 `wontfix` 时才写。这条规则对 enhancement PR 与对 issue 完全一样：被拒绝的 PR 也记录在这里，防止同样的请求换成新代码再来一遍。

当某样东西因为**已经实现**而被标为 `wontfix` 关闭时，**不要**写到这里。那是已建成的功能，不是被拒绝的功能；把它记进去会用假拒绝污染去重检查。这种情况下，关闭评论应当指向该功能已存在的位置。

流程：

1. 维护者判定某项功能请求在范围之外
2. 检查是否已有匹配的 `.out-of-scope/` 文件
3. 有：把新 issue 追加到 "Prior requests" 列表
4. 没有：新建文件，写入概念名、决定、理由和第一条历史请求
5. 在 issue 上发一条评论，解释这个决定并提到对应的 `.out-of-scope/` 文件
6. 给 issue 打上 `wontfix` 标签并关闭

## 更新或删除范围外文件

如果维护者改变了主意，想重新考虑之前拒绝过的概念：

- 删除对应的 `.out-of-scope/` 文件
- 技能不需要重开旧 issue；它们是历史记录
- 触发这次重新考虑的新 issue 走正常分诊流程
