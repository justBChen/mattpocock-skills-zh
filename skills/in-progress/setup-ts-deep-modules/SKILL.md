---
name: setup-ts-deep-modules
description: 在 TypeScript 仓库里接入 dependency-cruiser，让每个包成为深模块：实现代码藏在子文件夹里，只能通过入口文件访问。由用户手动调用。
disable-model-invocation: true
---

# 配置 TypeScript 深模块

让这个仓库里的每个包都成为**深模块** (deep module)：小接口后面藏着大量行为。一个包的公开面是它的**入口点** (entry points)，即包根目录下的文件；子文件夹里的所有内容都对外隐藏。本技能安装 [dependency-cruiser](https://github.com/sverweij/dependency-cruiser)（一个检查模块依赖关系的工具）并写入规则，让入口点成为唯一的访问路径，然后验证这些规则确实会报错。

相关词汇（深模块、接口、接缝、深度）请通过 Skill 工具调用 "codebase-design" 技能，并全程使用它的术语。

## 强制执行的目录结构

```
src/packages/
  <name>/
    index.ts        ← an entry point (public). Import this from outside.
    client.ts       ← another entry point. Packages may expose SEVERAL.
    lib/            ← implementation: hidden from outside, free to import each other.
    tests/          ← co-located tests + fixtures (a subfolder, so private).
```

公开面是包的**根目录文件**，不是指定的某一个 `index.ts`。按约定，实现代码放 `lib/`，测试放 `tests/`，让每个包都有相同的两文件夹结构。但规则本身是通用的：*任何*子文件夹里的*任何*内容都是私有的，所以新增文件夹永远不需要改配置。

四条规则，级别都是 `error`：

1. **入口点边界**：包外代码（应用代码或其他包）只能 import 该包的入口点（根目录文件），绝不能 import 其子文件夹里的任何内容。
2. **包内自由**：包自己的文件之间可以随意互相 import。
3. **测试走入口点**：`<pkg>/tests/` 下的文件可以 import 任何包的入口点和自己 `tests/` 里的测试数据，但绝不能 import 任何包子文件夹里的内部实现（自己包的也不行）。跨包集成测试没问题；绕过入口点的深层 import 不行。
4. **禁止循环**：不允许出现依赖循环。

**用入口点，不用桶文件。** 由于公开面是*每一个*根目录文件，一个包可以暴露多个小入口点（`index.ts`、`client.ts`、`server.ts`），而不是把所有东西都塞进一个巨大的 `index.ts`。不鼓励使用把整棵子树重新导出的桶文件 (barrel file)；入口点要保持小，实现代码藏进子文件夹。

分层（哪些包可以依赖哪些包）是*另一个*话题，配置里留了一段注释掉的占位代码，由本仓库自行填写。

## 步骤

### 1. 探测环境

- **包管理器**：仓库里有 `pnpm-lock.yaml` 就用 pnpm，有 `yarn.lock` 就用 yarn，有 `bun.lockb` 就用 bun，都没有就用 npm。下面所有命令都用它来执行（`pnpm`、`yarn`、`npm run`、`bunx`）。
- **包根目录**：存在 `src/` 就用 `src/packages`，否则用 `packages`。如果仓库已有明显不同的约定，先和用户确认。
- **已有配置**：检查是否已有 `.dependency-cruiser.*` 文件。如果有，**不要**覆盖：把四条规则和相关选项合并进去，并告诉用户你添加了什么。

**完成标志：** 已确定包管理器、包根目录，以及是否已有配置。

### 2. 安装 dependency-cruiser

用探测到的包管理器把 `dependency-cruiser` 安装为 devDependency（开发依赖）。

**完成标志：** `devDependencies` 里出现了 `dependency-cruiser`。

### 3. 写入配置

把 [`dependency-cruiser.config.cjs`](./dependency-cruiser.config.cjs) 复制到仓库根目录，命名为 `.dependency-cruiser.cjs`。把 `PACKAGES_ROOT` 设为第 1 步探测到的包根目录。这些规则基于路径深度、与文件扩展名无关，所以其他地方不需要改动。

**完成标志：** `.dependency-cruiser.cjs` 已存在，`PACKAGES_ROOT` 正确，四条禁止规则齐全。

### 4. 接入检查命令

- 添加一个 `lint:boundaries` 脚本：`depcruise <packages-root>`（或 `depcruise src`）。
- 把它并入仓库的总检查命令，也就是已经会跑类型检查的那个命令（例如 `check`、`ci` 或 `validate` 脚本）。**不要**改动 `tsconfig`，也不要添加路径别名。
- 如果没有总检查脚本，就只添加 `lint:boundaries`，并提醒用户把它加进 CI。

**完成标志：** `lint:boundaries` 已存在，并且和类型检查在同一个命令里运行。

### 5. 搭建示例包

创建一个会提交进仓库的 `<packages-root>/example/`，作为可以直接复制的模板：

- `index.ts` 是入口点。导出一个函数，函数内部转调一个内部文件（让人一眼看出这个包是「深」的，而不是简单转发）。
- `lib/impl.ts`：位于**子文件夹**里的内部文件，由 `index.ts` import，外部无法直接访问。
- `tests/example.test.ts` **只** import `../index`（一个入口点），并对公开函数做断言。

告诉用户这是一个起步模板，可以复制使用，也可以删除。

**完成标志：** 示例包已存在，行为通过根目录入口点暴露，`impl` 藏在子文件夹里。

### 6. 验证规则确实会报错

这是整个技能的完成标准：违规时不报错的配置没有价值。

1. 运行 `lint:boundaries`。在干净的示例上必须**通过**。
2. 在 `tests/example.test.ts` 里临时加一条深层 import（例如 `import { thing } from "../lib/impl"`）。再次运行 `lint:boundaries`，必须以 `tests-through-entrypoints` 规则**失败**。
3. 撤销这条深层 import。再运行一次，必须**通过**。

**完成标志：** 依次观察到通过、深层 import 导致失败、再次通过。如果第 2 步没有失败，说明规则没接对，必须修好再结束。如果运行结果显示检查了 0 个模块，说明 dependency-cruiser 解析不了项目的 TypeScript 版本：用 `npx depcruise --info` 查看支持的版本范围。

### 7. 把约定写进文档

在**包目录下**写一个 `README.md`（`<packages-root>/README.md`，和它管辖的各个包放在一起），内容涵盖：`src/packages/<name>/` 的目录结构（根目录放入口点，`lib/` 放实现，`tests/` 放测试）、「只能通过包的入口点（根目录文件）import」、以及如何运行 `lint:boundaries`。要明确写出**不鼓励桶文件**：暴露多个小入口点，而不是通过一个 index 把整棵子树重新导出。篇幅控制在一段可直接复制的示例代码加四条规则，每条规则一段话。

然后在仓库的 agent 指令文件里加一条**上下文指引**指向它（有 `CLAUDE.md` 就用它，否则用 `AGENTS.md`，两者都没有就新建 `AGENTS.md`）。一行就够，例如 `Packages are deep modules: see [src/packages/README.md](./src/packages/README.md) before adding or importing one.`。这一行能让 agent（自动执行任务的 AI 程序）主动发现边界规则，而不是撞上它。

**完成标志：** `<packages-root>/README.md` 已存在且写明不鼓励桶文件，仓库的 `CLAUDE.md` 或 `AGENTS.md` 里有指向它的链接。

## 注意事项

- 配置里的 `$1` 反向引用（dependency-cruiser 的分组匹配）是「包可以访问自己的内部、外部不行」的实现关键，不要把它们拆成每个包一条的独立规则。
- 公开还是私有由**路径深度**决定：包的根目录文件是入口点；子文件夹里的内容一律私有。约定的子文件夹是 `lib/`（实现）和 `tests/`，但规则没有写死这两个名字：任何子文件夹都是私有的，所以新建文件夹永远不用改配置。新增入口点只需要在根目录加一个文件（不用桶文件）。
- 包是**扁平**的：根目录下只有一层包。包的内部可以嵌套任意深；但一个包里面不能再放一个包。
- 配置文件用 `.cjs` 扩展名（不用 `.js`），这样即使仓库的 package.json 声明了 `"type": "module"`，配置里的 `module.exports` 也能正常工作。
