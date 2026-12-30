---
name: domain-modeling
description: 构建并打磨项目的领域模型。当讨论代码库术语、编写或编辑 GLOSSARY.md、记录或编辑 ADR 时使用。
---

# Domain Modeling

设计过程中，主动构建并打磨项目的领域模型。这是一门*主动*的纪律：挑战术语、设计边界场景，在术语和决定成形的那一刻，就把它们写进术语表和决定记录。（只是*读* `GLOSSARY.md` 取词汇不算这个技能：那是一行习惯，任何技能都做得到。这个技能用于你在改变模型的时候，不是只在消费模型的时候。）

## 文件结构

多数仓库只有一个[限界上下文](https://martinfowler.com/bliki/BoundedContext.html)（bounded context，DDD 里一块业务概念的边界）：

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

如果根目录存在 `GLOSSARY-MAP.md`，说明仓库里有多个上下文。地图指向每个上下文所在的位置：

```
/
├── GLOSSARY-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── ordering/
│   │   ├── GLOSSARY.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── billing/
│       ├── GLOSSARY.md
│       └── docs/adr/
```

文件延迟创建：有东西要写时才建。没有 `GLOSSARY.md`，就在第一个术语敲定时创建；没有 `docs/adr/`，就在需要第一份 ADR 时创建。

## 会话期间

### 对照术语表提出挑战

当用户用的词和 `GLOSSARY.md` 里已有的语言冲突时，当场指出来。"你的术语表把 'cancellation' 定义为 X，但你这时的意思像是 Y。到底是哪个？"

### 打磨含糊的语言

当用户用含糊或一词多义的术语时，提出一个精确的规范术语。"你说 'account'：你指的是 Customer 还是 User？这是两个不同的东西。"

### 给通用名词加限定

当一个通用名词（action、event、status、type）在同一个上下文里会有两个意思时，用拥有它的概念来**限定**它：用 **Message Action**，不用 **Action**。跨上下文时保持原样：上下文本身已经**限定**了它。

### 讨论具体场景

讨论领域关系时，用具体场景做压力测试。多设计探查边界情况的场景，逼用户把概念之间的边界说精确。

### 与代码交叉核对

当用户陈述某个东西怎么工作时，检查代码同不同意。发现矛盾就摆到台面上："你的代码取消的是整个 Order，但你刚说可以部分取消。哪个是对的？"

### 就地更新 GLOSSARY.md

术语一敲定，当场更新 `GLOSSARY.md`。不要攒一批再写：发生一条记一条。格式照 [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md) 里的来。

`GLOSSARY.md` 里必须完全不含实现细节。不要把 `GLOSSARY.md` 当规格、草稿本或实现决定的存放处。它是术语表，仅此而已。

### 谨慎提议 ADR

只有下面三条全部成立时，才提议创建 ADR：

1. **难以逆转**：以后改主意的代价不小
2. **缺了背景会让人费解**：未来的读者会纳闷"他们为什么这么做？"
3. **真实取舍的结果**：确实存在别的选项，你出于具体的理由选了这一个

三条缺任何一条，就跳过 ADR。格式照 [ADR-FORMAT.md](./ADR-FORMAT.md) 里的来。
