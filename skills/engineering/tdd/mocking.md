# 什么时候该 mock

只在**系统边界**上做 mock（用测试替身顶替真实依赖）：

- 外部 API（支付、邮件等）
- 数据库（有时可以，优先用测试库）
- 时间 / 随机数
- 文件系统（有时可以）

不要 mock：

- 你自己的类或模块
- 内部协作者
- 任何你控制得了的东西

## 把代码设计得容易 mock

在系统边界上，把接口设计成容易 mock 的样子：

**1. 使用依赖注入**

外部依赖从参数传进来，不要在内部自己创建：

```typescript
// Easy to mock
function processPayment(order, paymentClient) {
  return paymentClient.charge(order.total);
}

// Hard to mock
function processPayment(order) {
  const client = new StripeClient(process.env.STRIPE_KEY);
  return client.charge(order.total);
}
```

**2. 优先用 SDK 风格的接口，不用万能 fetch 函数**

每个外部操作配一个专门的函数，不要用一个带条件逻辑的通用函数全包：

```typescript
// GOOD: Each function is independently mockable
const api = {
  getUser: (id) => fetch(`/users/${id}`),
  getOrders: (userId) => fetch(`/users/${userId}/orders`),
  createOrder: (data) => fetch('/orders', { method: 'POST', body: data }),
};

// BAD: Mocking requires conditional logic inside the mock
const api = {
  fetch: (endpoint, options) => fetch(endpoint, options),
};
```

SDK 方式带来的好处：
- 每个 mock 只返回一种确定的数据形状
- 测试准备工作里没有条件逻辑
- 一眼就能看清一个测试用到了哪些端点
- 每个端点都有类型安全
