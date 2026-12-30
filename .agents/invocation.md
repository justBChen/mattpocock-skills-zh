# 模型调用与用户调用

本仓库的每个 `SKILL.md` 都是一个技能。区分它们的唯一维度是**调用方式**，即谁能触发它：

- **用户调用**：**只有人输入它的名字**才能触发。在 frontmatter（文件头部用 `---` 包围的 YAML 配置区）里设 `disable-model-invocation: true`（Claude Code），并在 `agents/openai.yaml` 里设 `policy.allow_implicit_invocation: false`（Codex）。它的 `description` 是**给人看的**：一行摘要，供浏览斜杠命令的人阅读。去掉触发词列表（"Use when the user says…" 这类内容）。
- **模型调用**：**模型或用户都能**触发。这是默认情况：frontmatter 里不写 `disable-model-invocation`，`agents/openai.yaml` 里不写 `policy` 块。它的 `description` 是**给模型看的**，保留丰富的触发措辞（"Use when the user wants…, mentions…, asks for…" 这类内容），自动调用靠它触发。判断一个技能要不要保持模型调用，标准只有一条：_模型自主使用它能不能产生价值？_（可复用是把技能拆出来的理由，不是判断标准。）

每个宿主环境（harness，指运行技能的 AI 工具）都用自己的机制把用户调用的技能排除在模型的可达范围之外，因此除了人谁也触发不了它：其他技能也不能。用户调用的技能可以调用模型调用的技能，但永远不能触达另一个用户调用的技能。

每个技能还在 `SKILL.md` 旁边带一个 `agents/openai.yaml`。它存放 Codex 的界面元数据：供技能选择器使用的 `interface.display_name` 和 `interface.short_description`；用户调用的技能还要多写一项 `policy.allow_implicit_invocation: false`，和 `disable-model-invocation` 配对。两边要保持同步：一个技能在两个宿主环境里要么都是用户调用，要么都不是。

分类目录的 `README.md` 和顶层 `README.md` 把条目分成**用户调用**与**模型调用**两组。

## 技能之间的依赖

依赖用明确的指令表达：**调用 Skill 工具**并指名技能（`Call the Skill tool with "grilling"`），不用 `../other-skill/FILE.md` 这类跨目录的深层引用，也不写一个裸的 `/skill` 式提法留给模型自行解释。点名工具才能让它真的被调用：多数宿主环境把技能调用暴露为模型可调用的一个工具，明确写出这一点，命中率高于在正文里丢一个 `/name` 并指望它被当成命令。不带开头的 `/`，措辞也就不绑死在某一家宿主环境上：单独一个技能名不预设任何一家宿主环境的触发语法。共享的参考文档放在拥有它的技能内部；其他技能要用这些内容，就调用 Skill 工具去取，不要跨目录链接。

这条约定只针对**指令性**内容：技能自身的步骤告诉代理"现在就去运行另一个技能"。只为人列出技能名供挑选的路由正文（`ask-matt`、分类目录的 `README.md`）不在调用任何技能，所以那些地方保留 `/skill` 式名称，只当作标签用。

Skill 工具一次调用只接受一个技能。需要两个技能的步骤就是两次调用，不是一次调用带两个名字：要写成 `Call the Skill tool twice, for "grilling" and "domain-modeling"`，不要写成 "call it with X and Y"，后者读起来是一次调用同时带两个。

整套约定只在被指名的技能是**模型调用**时成立。用户调用的技能永远不能通过这种方式触达，没有例外：按上文的不变式，任何其他技能都不能调用它，向 Skill 工具指名它也不行。当一个步骤的前置条件是用户调用的技能（例如 `setup-matt-pocock-skills`）时，要写成让人去执行的指令："tell the user to run `/setup-matt-pocock-skills`"，绝不写成 Skill 工具调用。

## 被动与主动的领域工作

只是_读_ `GLOSSARY.md` 获取词汇，属于一行文字指引，不算使用 `domain-modeling` 技能。只有主动的构建与打磨工作（质疑术语、用边界场景做压力测试、写 ADR、就地更新 `GLOSSARY.md`）才算 `domain-modeling`。
