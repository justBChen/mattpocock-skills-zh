# GLOSSARY.md 格式

## 结构

```md
# {Context Name}

{One or two sentence description of what this context is and why it exists.}

## Language

**Order**:
{A one or two sentence description of the term}
_Avoid_: Purchase, transaction

**Invoice**:
A request for payment for an **Order**, sent to its **Customer** after delivery.
_Avoid_: Bill, payment request

**Customer**:
A person or organization that places an **Order**.
_Avoid_: Client, buyer, account
```

## 规则

- **要有立场。**同一个概念有多个叫法时，选出最好的一个，把其他的列进 `_Avoid_`。
- **定义要短。**最多一两句。定义它是什么，不是它做什么。
- **定义里提到其他术语表词条时加粗。**当一个定义提到另一个术语，写成 `**Order**` 这种形式，让周围的句子说明两者的关系。
- **只收本项目上下文特有的术语。**通用编程概念（超时、错误类型、工具模式）不够格，哪怕项目大量使用它们。添加一个术语之前先问：这是本上下文独有的概念，还是通用编程概念？只有前者够格。
- **出现自然的聚类时，把术语分组到子标题下。**如果所有术语属于同一个内聚的领域，平铺一个列表就可以。

## 单上下文与多上下文仓库

**单上下文（多数仓库）：**仓库根目录放一个 `GLOSSARY.md`。

**多个上下文：**仓库根目录放一个 `GLOSSARY-MAP.md`，列出各上下文、它们的所在位置、以及它们之间的关系：

```md
# Glossary Map

## Contexts

- [Ordering](./src/ordering/GLOSSARY.md): receives and tracks customer orders
- [Billing](./src/billing/GLOSSARY.md): generates invoices and processes payments
- [Fulfillment](./src/fulfillment/GLOSSARY.md): manages warehouse picking and shipping

## Relationships

- **Ordering → Fulfillment**: Ordering emits `OrderPlaced` events; Fulfillment consumes them to start picking
- **Fulfillment → Billing**: Fulfillment emits `ShipmentDispatched` events; Billing consumes them to generate invoices
- **Ordering ↔ Billing**: Shared types for `CustomerId` and `Money`
```

技能自行推断适用哪种结构：

- `GLOSSARY-MAP.md` 存在，就读它找到各上下文
- 只有根目录一个 `GLOSSARY.md`，就是单上下文
- 两者都不存在，就在第一个术语敲定时延迟创建根目录的 `GLOSSARY.md`

存在多个上下文时，推断当前话题关联哪一个。推断不出来就问。
