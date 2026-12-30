# 领域文档

工程技能探索代码库时，该怎么用本仓库的领域文档。

## 探索之前，先读这些

- 仓库根目录的 **`GLOSSARY.md`**，或者
- 仓库根目录的 **`GLOSSARY-MAP.md`**（如果存在）：它指向每个上下文各自的 `GLOSSARY.md`。与当前主题相关的每一份都要读。
- **`docs/adr/`**：读涉及你即将动手的区域的 ADR（架构决策记录）。多上下文仓库还要查 `src/<context>/docs/adr/` 里上下文范围内的决策。

以上任何文件不存在时，**默默继续**。不用点破缺了什么，也不要一上来就建议创建。`/domain-modeling` 技能（经由 `/grill-with-docs` 和 `/improve-codebase-architecture` 触达）会在术语或决策真正敲定时顺手创建它们。

## 文件结构

单上下文仓库（大多数仓库）：

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 0001-event-sourced-orders.md
│   └── 0002-postgres-for-write-model.md
└── src/
```

多上下文仓库（根目录存在 `GLOSSARY-MAP.md`）：

```
/
├── GLOSSARY-MAP.md
├── docs/adr/                          ← system-wide decisions
└── src/
    ├── ordering/
    │   ├── GLOSSARY.md
    │   └── docs/adr/                  ← context-specific decisions
    └── billing/
        ├── GLOSSARY.md
        └── docs/adr/
```

## 使用术语表里的词

你的输出要给某个领域概念起名字时（issue 标题、重构提案、假设、测试名），用 `GLOSSARY.md` 里定义的词。术语表明确避开的同义词，不要漂过去用。

你需要的概念还不在术语表里，这本身就是信号：要么你在发明项目不用的说法（重新考虑），要么术语表真缺一块（记下来交给 `/domain-modeling`）。

## 标出 ADR 冲突

如果你的输出和现有 ADR 矛盾，要明确指出，不要悄悄推翻：

> _与 ADR-0007（事件溯源订单）矛盾，但值得重新讨论，因为……_
