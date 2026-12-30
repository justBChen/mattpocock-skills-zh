# 撰写 agent brief（代理任务说明）

issue 或 PR 进入 `ready-for-agent` 状态时，要在 GitHub issue 或 PR 上发一条结构化评论，这就是 agent brief（代理任务说明）。AFK 代理（AFK 指无人盯着、自主运行的代理）干活时，依据的权威规格就是它。原始正文和讨论只是上下文；agent brief 才是契约。

brief 说明**代理应该做什么**，这个定义覆盖两种对象：对 issue，是从零构建这项改动；对 PR，是*对现有 diff（代码差异）*还剩什么要做：完成它、补齐缺口、处理评审意见。两种情况原则相同；下面的 PR 示例展示差别在哪。

## 原则

### 耐久性优先于精确性

issue 可能在 `ready-for-agent` 状态停留几天甚至几周，期间代码库会变。写 brief 时要保证：文件被重命名、移动或重构之后，它依然有用。

- **要**描述接口、类型和行为契约
- **要**点名代理应该查找或修改的具体类型、函数签名或配置形状
- **不要**引用文件路径：会过时
- **不要**引用行号
- **不要**假设当前的实现结构会保持不变

### 写行为，不写操作步骤

说清系统应该做**什么**，别规定**怎么**实现。代理会重新探索代码库，自己做实现决策。

- **好：** "`SkillConfig` 类型应当接受一个可选的 `schedule` 字段，类型为 `CronExpression`"
- **坏：** "打开 src/types/skill.ts，在第 42 行加一个 schedule 字段"
- **好：** "用户不带参数运行 `/triage` 时，应当看到需要关注的 issue 摘要"
- **坏：** "在主处理函数里加一个 switch 语句"

### 完整的验收标准

代理需要知道干到什么程度算完成。所以每份 agent brief 都必须写出具体、可测试的验收标准，而且每一条都能单独验证。

- **好：** "运行 `gh issue list --label needs-triage` 返回的 issue 都经过了初步分类"
- **坏：** "分诊应该正常工作"

### 明确的范围边界

把什么在范围之外写明白。这样代理就不会做过头，也不会对相邻功能乱加臆测。

## 模板

```markdown
## 代理任务说明

**Category:** bug / enhancement
**Summary:** 一行描述要做成什么事

**Current behavior:**
描述现在的行为。对 bug，这是坏掉的行为。
对 enhancement，这是新功能建立在其上的现状。

**Desired behavior:**
描述代理完成工作之后应该发生什么。
边界情况和错误条件要写具体。

**Key interfaces:**
- `TypeName`：要改什么、为什么改
- `functionName()` 返回类型：现在返回什么、应该返回什么
- 配置形状：需要哪些新的配置项

**Acceptance criteria:**
- [ ] 具体、可测试的标准 1
- [ ] 具体、可测试的标准 2
- [ ] 具体、可测试的标准 3

**Out of scope:**
- 本 issue 里不该改动、不该处理的东西
- 看似相关、实则独立的相邻功能
```

## 示例

### 好的 agent brief（bug）

```markdown
## 代理任务说明

**Category:** bug
**Summary:** 技能描述截断时切在单词中间，产出残缺的输出

**Current behavior:**
技能描述超过 1024 个字符时，会在恰好第 1024 个字符处截断，不管单词边界。
这会产生在单词中间结束的描述（例如 "Use when the user wants to confi"）。

**Desired behavior:**
截断应当切在 1024 字符之前的最后一个单词边界处，并追加 "..." 标明发生了
截断。

**Key interfaces:**
- `SkillMetadata` 类型的 `description` 字段：类型不用改，但填充它的
  校验/处理逻辑需要遵守单词边界
- 任何读取 SKILL.md frontmatter 并提取 description 的函数

**Acceptance criteria:**
- [ ] 不足 1024 字符的描述保持原样
- [ ] 超过 1024 字符的描述在 1024 字符之前的最后一个单词边界处截断
- [ ] 截断后的描述以 "..." 结尾
- [ ] 算上 "..." 的总长度不超过 1024 字符

**Out of scope:**
- 修改 1024 字符上限本身
- 多行描述支持
```

### 好的 agent brief（enhancement）

```markdown
## 代理任务说明

**Category:** enhancement
**Summary:** 增加 `.out-of-scope/` 目录支持，用来跟踪被拒绝的功能请求

**Current behavior:**
功能请求被拒绝时，issue 会被打上 `wontfix` 标签、附一条评论后关闭。
决定和理由没有持久记录。以后再出现类似的请求，维护者得靠回忆或搜索
找回先前的讨论。

**Desired behavior:**
被拒绝的功能请求应当记录在 `.out-of-scope/<concept>.md` 文件里，写下
决定、理由，以及所有提出过该功能的 issue 的链接。分诊新 issue 时，
应当检查这些文件里有没有相符的记录。

**Key interfaces:**
- `.out-of-scope/` 里的 Markdown 文件格式：每个文件应有一个
  `# 概念名` 标题、一行 `**Decision:**`、一行 `**Reason:**`，以及一个
  带 issue 链接的「历史请求」列表
- 分诊流程应当尽早读取所有 `.out-of-scope/*.md` 文件，按概念相似度
  把新进来的 issue 与它们比对

**Acceptance criteria:**
- [ ] 以 wontfix 关闭一个功能请求时，在 `.out-of-scope/` 里创建或更新一个文件
- [ ] 文件里包含决定、理由，以及指向被关闭 issue 的链接
- [ ] 已存在相符的 `.out-of-scope/` 文件时，新 issue 追加进它的
      「历史请求」列表，而不是新建重复文件
- [ ] 分诊期间会检查已有的 `.out-of-scope/` 文件，新 issue 与先前的拒绝
      相符时把它亮出来

**Out of scope:**
- 自动匹配（由人确认匹配）
- 重开之前被拒绝的功能
- bug 报告（只有 enhancement 的拒绝才进 `.out-of-scope/`）
```

### 好的 agent brief（PR）

对 PR 来说，"Current behavior"（当前行为）写的是 diff 的现状；brief 要求代理把它完成或修好，而不是从零构建。

```markdown
## 代理任务说明

**Category:** enhancement
**Summary:** 完成贡献者为 `triage list` 添加的 `--json` 输出开关

**Current behavior:**
这个 PR 增加了一个 `--json` 开关，把 issue 列表序列化成 JSON。正常路径
已经能用，diff 也符合项目的命令结构。还剩两个缺口：错误仍然以人类可读
文本打印（不是 JSON），而且新开关没有测试覆盖。

**Desired behavior:**
带 `--json` 时，所有输出（包括错误）都是 stdout 上格式正确的 JSON，
且命令的退出码不变。不带该开关时，现有的人类可读输出保持原样。

**Key interfaces:**
- 命令的错误路径在 `--json` 下应输出 `{ "error": string }`，而不是
  纯文本错误
- 复用 PR 已经加好的序列化器；不要引入第二个

**Acceptance criteria:**
- [ ] `triage list --json` 在成功和出错两种情况下都输出合法的 JSON
- [ ] 退出码与不带 JSON 的命令一致
- [ ] 有一个测试覆盖 `--json` 的成功输出和一个错误情况
- [ ] 默认（非 JSON）输出逐字节不变

**Out of scope:**
- 给其他任何命令加 `--json`
- 改动 PR 已定义的成功载荷的 JSON 形状
```

### 坏的 agent brief

```markdown
## 代理任务说明

**Summary:** 修复分诊 bug

**What to do:**
分诊那个东西坏了。看主文件，把它修好。
150 行附近的那个函数有问题。

**Files to change:**
- src/triage/handler.ts（第 150 行）
- src/types.ts（第 42 行）
```

这份 brief 坏在：
- 没有类别
- 描述含糊（只说"分诊那个东西坏了"）
- 引用了会过时的文件路径和行号
- 没有验收标准
- 没有范围边界
- 没有描述当前行为与期望行为
