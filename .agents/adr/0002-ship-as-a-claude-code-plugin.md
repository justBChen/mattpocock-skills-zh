# 以原生 Claude Code 插件发布技能集；推迟原生 Codex 插件

这些技能一直可以通过 [skills.sh](https://skills.sh/mattpocock/skills) 安装（`npx skills add mattpocock/skills`），它把可编辑的技能文件复制进用户的项目，支持 Claude Code、Codex 以及其他遵循 Agent-Skills 标准的宿主环境（harness，指运行技能的 AI 工具）。用户反复提出的一个请求，是**开箱即用**的分发方式：把整套技能当作只读、始终最新的包来订阅，而不是自己持有一份可改的副本。原生插件系统提供的正是这种能力。

我们发布原生 **Claude Code 插件**，原生 **Codex 插件**暂时**推迟**。逼出这个取舍的冲突在于：两个生态的插件清单挑选技能的方式，和本仓库的分类目录布局对不上。

## 约束：分类目录布局与单路径选择的冲突

技能存放在 `skills/` 下的分类目录里：`engineering/` 和 `productivity/` 是**正式发布**（随插件发布）的；`misc/`、`personal/`、`in-progress/`、`deprecated/` **不是**。插件必须只暴露正式发布的技能，而它们横跨两个分类目录。

- **Claude Code**：`.claude-plugin/plugin.json` 的 `skills` 字段接受**显式技能目录路径的数组**。我们逐个列出正式发布的技能，毫无歧义地排除其余全部，并加上 `.claude-plugin/marketplace.json`，让仓库自身成为一个单插件市场。已做端到端验证：`claude plugin validate . --strict` 通过，先 `marketplace add` 再 `install` 能解析出全部正式发布技能。

- **Codex**：`.codex-plugin/plugin.json` 的 `skills` 字段只接受**单个路径字符串**（传数组会被拒绝，报 `missing or invalid plugin.json`），Codex 在该路径下递归发现 `SKILL.md` 文件。用一个路径没法同时指定两个分类目录，也没法从中挑选一个子集。测试过两条绕过路径，都被否决：
  - 指向 `./skills/`：会把 `deprecated/`、`in-progress/`、`personal/`、`misc/` 也一起发布，而这些退役的、草稿状态的、私人的技能是我们有意不对外发布的。
  - 建一个精选的扁平目录，里面放指向各分类目录的**符号链接**：这个办法撑不过安装过程。Codex 把插件目录树复制进自己的缓存时会**丢弃符号链接**，装出来的技能是空的。

要给 Codex 一个只含正式发布技能的单一路径，可靠的办法只有两种：（一）**重构目录**，让 `skills/` 只装正式发布的技能（把非发布分类挪出去，影响范围波及 `CLAUDE.md`、`scripts/link-skills.sh`、各分类的 README，以及依赖 `in-progress/` 和 `personal/` 的本地开发流程）；（二）把正式发布技能的**副本提交**进一个扁平目录（带来同步负担和第二个权威数据源）。两种都是结构性决定，不该和发布 Claude 插件捆在一起做。这很可能就是当初没有更早发布插件的原始原因，虽然记忆已经模糊：清单格式没法干净地表达"从分类仓库里精选一个子集"。

## 决定

- 立即发布 **Claude Code 插件**（`.claude-plugin/plugin.json` 加 `.claude-plugin/marketplace.json`），内容限定为正式发布技能集，作为 v1.2 最重要的交付物。
- 保留 **skills.sh** 作为通用安装器：它今天已经能服务 Codex 和其他宿主环境，所以没有 Codex 用户会失去安装路径。
- **推迟**原生 Codex 插件，直到在"重构 `skills/` 只留正式发布技能"和"提交生成的扁平副本"之间做出选择。等 Codex 支持 `skills` 数组或包含清单，或者安装时保留符号链接，再重新评估。

## 该决定确立的不变式

- 每个正式发布的技能在 `.claude-plugin/plugin.json` 的 `skills` 数组里都有一个条目（这本就是 `CLAUDE.md` 的规则；现在它还负责把关插件内容）。
- `.claude-plugin/plugin.json` 的 `version` 跟随 `package.json` 的版本：发版时两个版本号一起提升。Claude 用插件的 `version` 决定已安装用户何时看到更新。

## 更新（2026-08-05）

`mattpocock-skills` 已被 **Claude Code 官方市场**（配置名 `claude-plugins-official`，来源仓库 `anthropics/claude-plugins-official`）收录，每个 Claude Code 安装默认带有这个市场。`claude plugins install mattpocock-skills` 现在是写入文档的安装路线，上文"先 `marketplace add` 再 `install`"的路径已被取代。安装措辞存放在 [.agents/install-block.md](../install-block.md)。

官方市场条目指向本仓库的 git 地址，直接读取 `.claude-plugin/plugin.json`，所以它不依赖 `.claude-plugin/marketplace.json`。该文件仅保留作直接从仓库安装的后备方案（未发布的提交，或分支仓库）。

2026-08-05 用 Claude Code 2.1.222 对照线上市场条目验证：

- 不先添加任何市场，直接运行 `claude plugins install mattpocock-skills` 能解析成功，报告 `mattpocock-skills@claude-plugins-official`。
- 接着运行 `claude plugin details mattpocock-skills`，报告版本 1.2.0，并加载正式发布的技能。
- 市场条目的 `source` 是 `{"source": "url", "url": "https://github.com/mattpocock/skills.git", "sha": …}`：**sha 是固定住的**，所以新版本要等这个固定值移动才到达已安装用户，而不是我们打标签的那一刻。撰写时固定值落后 `main` 两个提交，因此市场里列出的是 22 个技能，而不是 `plugin.json` 里的 24 个。
- 会话内的 `/plugin install mattpocock-skills` **没有**实测：`/plugin` 在无头（`claude -p`）会话里不可用。它使用与命令行相同的解析逻辑，文档给出的示例格式是 `/plugin install <name>@claude-plugins-official`。

## 更新（2026-10-07）

上文的 Codex 约束已不再成立。Codex `main` 分支接受 `skills` 字段的字符串数组，并且在没有 `.codex-plugin/` 时回退读取 `.claude-plugin/`（[manifest.rs](https://github.com/openai/codex/blob/main/codex-rs/core-plugins/src/manifest.rs)）。Codex 仍然会丢弃符号链接。

在 Codex 0.161.0 上，从 `@mattpocock` 市场安装会加载正式发布的模型调用技能，`misc/` 和 `in-progress/` 里的一个都不装。Copilot CLI 读取同样的清单文件，报告 "Installed 27 skills"。

## 更新（2026-10-08）：托管安装优先

`@mattpocock` 现在是 Codex、Copilot、VS Code 上的首选路线，代价是 Copilot 需要一次性启用配置。Claude Code 继续用 `claude-plugins-official`（见 2026-08-05 的更新），因为它默认自动更新，且不需要 `marketplace add`。

上文的版本不变式现在适用于每条托管路线。`npm run version` 已经在维护这个不变式，靠的是运行 `scripts/sync-plugin-version.mjs`。`marketplace.json` 没有 `version` 字段，所以不存在跑偏的可能。
