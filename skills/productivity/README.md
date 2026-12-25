# 效率工具

通用的工作流程工具，不针对具体代码。

## 用户手动调用

只有你亲手输入名字才能触发（Claude Code 里是 `disable-model-invocation: true`；Codex 里是 `agents/openai.yaml` 中的 `policy.allow_implicit_invocation: false`）。

- **[grill-me](./grill-me/SKILL.md)**：围绕一份计划或设计接受不留情面的连续追问，直到设计树的每个分支都有结论。
- **[handoff](./handoff/SKILL.md)**：把当前对话压缩成一份交接文档，让另一个智能体接着干。
- **[teach](./teach/SKILL.md)**：分多次会话教用户一项新技能或新概念，把当前目录当作带状态的教学工作区。
- **[to-questionnaire](./to-questionnaire/SKILL.md)**：把你一个人定不了的决策变成一份 Markdown 问卷，交给唯一能定的人（可以异步填写，也可以开会时一起填）。
- **[wait-what](./wait-what/SKILL.md)**：哪条消息一没看懂就立刻触发它。智能体会补上你缺少的背景，用浅显直白的话和你 `GLOSSARY.md` 里的统一术语重新讲一遍。

## 模型可调用

模型或用户都能触发（description 里写了丰富的触发说法，方便模型主动找到它们）。

- **[grilling](./grilling/SKILL.md)**：围绕计划、决策或想法对用户不留情面地连续追问，直到设计树的每个分支都有结论。
- **[writing-for-agents](./writing-for-agents/SKILL.md)**：给智能体写文档：技能文件、AGENTS.md/CLAUDE.md，以及任何智能体通过指针找到的文档。
