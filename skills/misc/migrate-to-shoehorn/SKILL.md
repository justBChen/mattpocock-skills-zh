---
name: migrate-to-shoehorn
description: 把测试文件里的 `as` 类型断言迁移到 @total-typescript/shoehorn。当用户提到 shoehorn、想替换测试里的 `as`，或者需要传部分测试数据时使用。
---

# 迁移到 Shoehorn

## 为什么用 shoehorn？

`shoehorn` 让你在测试里只传一部分数据，同时让 TypeScript 的类型检查照常通过。它用类型安全的替代写法换掉 `as` 断言。

**只用于测试代码。** 绝对不要在生产代码里使用 shoehorn。

测试里用 `as` 的问题：

- 模型被训练成不使用它
- 必须手动指定目标类型
- 故意传错误数据时要写双重断言（`as unknown as Type`）

## 安装

```bash
npm i @total-typescript/shoehorn
```

## 迁移写法

### 大对象但只需要少数属性

迁移前：

```ts
type Request = {
  body: { id: string };
  headers: Record<string, string>;
  cookies: Record<string, string>;
  // ...20 more properties
};

it("gets user by id", () => {
  // Only care about body.id but must fake entire Request
  getUser({
    body: { id: "123" },
    headers: {},
    cookies: {},
    // ...fake all 20 properties
  });
});
```

迁移后：

```ts
import { fromPartial } from "@total-typescript/shoehorn";

it("gets user by id", () => {
  getUser(
    fromPartial({
      body: { id: "123" },
    }),
  );
});
```

### 把 `as Type` 改为 `fromPartial()`

迁移前：

```ts
getUser({ body: { id: "123" } } as Request);
```

迁移后：

```ts
import { fromPartial } from "@total-typescript/shoehorn";

getUser(fromPartial({ body: { id: "123" } }));
```

### 把 `as unknown as Type` 改为 `fromAny()`

迁移前：

```ts
getUser({ body: { id: 123 } } as unknown as Request); // wrong type on purpose
```

迁移后：

```ts
import { fromAny } from "@total-typescript/shoehorn";

getUser(fromAny({ body: { id: 123 } }));
```

## 什么时候用哪个

| 函数            | 适用场景                                           |
| --------------- | -------------------------------------------------- |
| `fromPartial()` | 传部分数据，且仍能通过类型检查                     |
| `fromAny()`     | 故意传错误数据（保留自动补全）                     |
| `fromExact()`   | 强制要求完整对象（之后可换成 fromPartial）         |

## 工作流程

1. **收集需求**：问用户：
   - 哪些测试文件里的 `as` 断言造成了问题？
   - 是否在处理只需要部分属性的大对象？
   - 是否需要为错误场景测试故意传入错误数据？

2. **安装并迁移**：
   - [ ] 安装：`npm i @total-typescript/shoehorn`
   - [ ] 找出含 `as` 断言的测试文件：`grep -r " as [A-Z]" --include="*.test.ts" --include="*.spec.ts"`
   - [ ] 把 `as Type` 替换为 `fromPartial()`
   - [ ] 把 `as unknown as Type` 替换为 `fromAny()`
   - [ ] 加上 `@total-typescript/shoehorn` 的 import 语句
   - [ ] 运行类型检查来验证
