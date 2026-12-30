---
name: codebase-design
description: 设计深模块的共享词汇。当用户想设计或改进一个模块的接口、寻找加深机会、决定接缝放哪、让代码更可测试或更适合 AI 导航，或者其他技能需要深模块词汇时使用。
---

# Codebase Design

设计**深模块**（deep module）：小接口后面藏大量行为，放在干净的接缝上，透过接口可测试。凡是在设计或重构代码的场合，都用这套语言和这些原则。目标是：调用方拿到杠杆，维护者拿到局部性，所有人拿到可测试性。

## 术语表

这些词要精确使用：不要换成 "component"、"service"、"API" 或 "boundary"。用词保持一致，就是这一切的全部意义。

**Module（模块）**：任何有接口和实现的东西。刻意不限大小：函数、类、包、跨层的切片，都算。_避免用_：unit、component、service。

**Interface（接口）**：调用方要正确使用这个模块，必须知道的一切：类型签名，还有不变量、顺序约束、错误模式、必需配置和性能特征。_避免用_：API、signature（太窄，这两个词只指类型层面的表面）。

**Implementation（实现）**：模块内部的东西，它的代码主体。它和 **Adapter** 是两回事：一个东西可以是小适配器配大实现（一个 Postgres 仓储），也可以是大适配器配小实现（一个内存假件）。话题是接缝时说 "adapter"；其他时候说 "implementation"。

**Depth（深度）**：接口处的杠杆。调用方（或测试）每学一单位接口，能驱动多少行为。大量行为坐在小接口后面，模块就**深**；接口几乎和实现一样复杂，模块就**浅**。

**Seam（接缝）**_（Michael Feathers）_：不编辑某个位置就能改变该处行为的地方；模块接口所在的*位置*。接缝放在哪是一个独立的设计决定，和接缝后面放什么是两回事。_避免用_：boundary（会和 DDD 的限界上下文混淆）。

**Adapter（适配器）**：在某个接缝上满足接口的具体东西。描述的是*角色*（它占哪个位置），不是实质（里面装了什么）。

**Leverage（杠杆）**：深度给调用方的东西。每学一单位接口，换到更多能力。一份实现写一次，在 N 个调用点和 M 个测试里回本。

**Locality（局部性）**：深度给维护者的东西。变更、bug、知识和验证集中在一处，不散落在调用方各处。修一次，处处修好。

## 深与浅

**深模块** = 小接口 + 大实现：

```
┌─────────────────────┐
│   Small Interface   │  ← Few methods, simple params
├─────────────────────┤
│                     │
│  Deep Implementation│  ← Complex logic hidden
│                     │
└─────────────────────┘
```

**浅模块** = 大接口 + 小实现（避免）：

```
┌─────────────────────────────────┐
│       Large Interface           │  ← Many methods, complex params
├─────────────────────────────────┤
│  Thin Implementation            │  ← Just passes through
└─────────────────────────────────┘
```

设计接口时，问自己：

- 方法数量能减少吗？
- 参数能简化吗？
- 能把更多复杂度藏进里面吗？

## 原则

- **深度是接口的属性，不是实现的属性。**深模块内部可以由小的、可 mock、可替换的部件组成；它们只是不属于接口。一个模块可以有**内部接缝**（对实现私有、被自己的测试使用），同时接口处有**外部接缝**。
- **删除测试。**想象把这个模块删掉。如果复杂度随之消失，它原来只是过一遍手。如果复杂度在 N 个调用方那里重新出现，它就配得上自己的存在。
- **接口就是测试面。**调用方和测试跨的是同一条接缝。如果你想测到接口*外面*去，多半是模块的形状错了。
- **一个适配器是假想接缝。两个适配器才是真接缝。**除非真的有东西跨接缝变化，不要引入接缝。

## 为可测试性设计

好的接口让测试变得顺理成章：

1. **接收依赖，不要创建依赖。**

   ```typescript
   // Testable
   function processOrder(order, paymentGateway) {}

   // Hard to test
   function processOrder(order) {
     const gateway = new StripeGateway();
   }
   ```

2. **返回结果，不要产生副作用。**

   ```typescript
   // Testable
   function calculateDiscount(cart): Discount {}

   // Hard to test
   function applyDiscount(cart): void {
     cart.total -= discount;
   }
   ```

3. **表面积要小。**方法越少 = 需要的测试越少。参数越少 = 测试准备越简单。

## 关系

- 一个 **Module** 恰好有一个 **Interface**（它呈现给调用方和测试的表面）。
- **Depth** 是 **Module** 的属性，对照它的 **Interface** 来度量。
- **Seam** 就是 **Module** 的 **Interface** 所在的位置。
- **Adapter** 坐在 **Seam** 上，满足 **Interface**。
- **Depth** 给调用方产出 **Leverage**，给维护者产出 **Locality**。

## 被否决的表述

- **深度 = 实现行数与接口行数之比**（Ousterhout）：这会鼓励往实现里注水。我们改用"深度即杠杆"。
- **把 "Interface" 当成 TypeScript 的 `interface` 关键字或类的公开方法**：太窄。这里的接口包括调用方必须知道的每一条事实。
- **"Boundary"**：会和 DDD 的限界上下文混淆。要说 **seam** 或 **interface**。

## 深入阅读

- **按依赖类型加深一簇模块**，见 [DEEPENING.md](DEEPENING.md)：依赖分类、接缝纪律，以及替换而非叠加的测试策略。
- **探索备选接口**，见 [DESIGN-IT-TWICE.md](DESIGN-IT-TWICE.md)：启动并行子智能体，用几种根本不同的方式设计接口，再从深度、局部性和接缝位置三个角度比较。
