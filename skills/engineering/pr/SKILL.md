---
name: pr
description: "在编写 PR 正文时使用。"
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

写 PR 正文时使用这个模板：

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## 各小节

跳过一切开场白，文字要短。使用用户自己的领域语言，取自 `GLOSSARY.md`。

### Summary（摘要）

选能把关键点讲清楚的最小视图。

- 逻辑或算法用伪代码展示：

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- 运行时控制流用调用树展示：

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- UI 结构用组件树展示，带上重要的状态和模块边界：

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- 文件职责或大范围重构用浅层文件树展示：

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- 组件交互、控制流或数据流用 Mermaid 展示：

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- 当重点是"改了什么"、而周边结构本来就有、读者也知道时，用 `diff`。diff 的形状要和主题匹配。

组件改动：

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

文件布局改动：

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

调用树或调用栈改动：

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

状态或控制流改动：

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- 当代码块大部分是新的、省略上下文会掩盖归属或顺序、或者用户需要一个能直接照抄的目标形状时，展示完整代码块：

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### 取舍指引

每个视觉图紧挨着它所支撑的那句短文字放。只保留回答用户当前问题、或解决当前讨论点所需的调用、文件、props、状态和边界。

这些形式你可以只用一种，也可以用几种，但不太可能全用上。自行判断，别让用户看不过来。

### Evidence（证据）

拿出改动确实有效的具体证据。要有改造前和改造后的对照。

截图是 S 级（最高级）证据，前提是环境支持截图、而且改动是视觉性的。

基于执行的证据是 A 级：测试结果、控制台输出。用伪代码展示那个先失败、后通过的具体测试。

### Merge Danger（合并风险）

说明这是一扇单向门（one-way door，不可回退）还是双向门（two-way door，可回退）。双向门可以退回来，单向门退不回来。回滚代价低的 PR 风险更低。涉及破坏性操作或难以逆转的决策的改动是单向门。

爆炸半径（blast radius）指这个 PR 引入的改动的潜在影响范围。把所有可能性都考虑进去，例如布局偏移、下游使用方被破坏、移动端适配问题等。
