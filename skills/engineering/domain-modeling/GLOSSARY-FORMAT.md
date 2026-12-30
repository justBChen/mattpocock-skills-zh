# GLOSSARY.md 格式

## 结构

```md
# {上下文名}

{一两句话描述这个上下文是什么、为什么存在。}

## 语言

**Order**:
{一两句对该术语的描述}
_Avoid_: Purchase, transaction

**Invoice**:
交付后就一笔 **Order** 向其 **Customer** 发出的付款请求。
_Avoid_: Bill, payment request

**Customer**:
下达 **Order** 的个人或组织。
_Avoid_: Client, buyer, account
```

## 规则

- **要有立场。**同一个概念有多个叫法时，选出最好的一个，把其他的列进 `_Avoid_`。
- **定义要短。**最多一两句。定义它是什么，不是它做什么。
- **定义里提到其他术语表词条时加粗。**当一个定义提到另一个术语，写成 `**Order**` 这种形式，让周围的句子说明两者的关系。
- **只收本项目上下文特有的术语。**通用编程概念（超时、错误类型、工具模式）不够格，哪怕项目里大量用到也一样。添加一个术语之前先问：这是本上下文独有的概念，还是通用编程概念？只有前者够格。
- **术语出现自然聚类时，分组到子标题下。**如果所有术语都属于同一个内聚的领域，平铺一个列表就可以。

## 单上下文与多上下文仓库

**单上下文（多数仓库）：**仓库根目录放一个 `GLOSSARY.md`。

**多个上下文：**仓库根目录放一个 `GLOSSARY-MAP.md`，列出各个上下文、它们所在的位置、还有彼此之间的关系：

```md
# 术语表地图

## 上下文

- [Ordering](./src/ordering/GLOSSARY.md)：接收并跟踪客户订单
- [Billing](./src/billing/GLOSSARY.md)：生成发票并处理付款
- [Fulfillment](./src/fulfillment/GLOSSARY.md)：管理仓库拣货与发货

## 关系

- **Ordering → Fulfillment**：Ordering 发出 `OrderPlaced` 事件；Fulfillment 消费这些事件、开始拣货
- **Fulfillment → Billing**：Fulfillment 发出 `ShipmentDispatched` 事件；Billing 消费这些事件、生成发票
- **Ordering ↔ Billing**：共享 `CustomerId` 和 `Money` 类型
```

技能自己推断该用哪种结构：

- `GLOSSARY-MAP.md` 存在，就读它找到各上下文
- 只有根目录一个 `GLOSSARY.md`，就是单上下文
- 两者都不存在，就延迟创建：等第一个术语敲定时再建根目录的 `GLOSSARY.md`

有多个上下文时，推断当前话题关联的是哪一个。推断不出来就问。
