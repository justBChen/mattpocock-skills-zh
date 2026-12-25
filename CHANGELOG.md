# mattpocock-skills

## 1.3.2

### Patch Changes

- [#1194](https://github.com/mattpocock/skills/pull/1194) [`b645f47`](https://github.com/mattpocock/skills/commit/b645f47de3e17ed3bf60586c9bebb8092e0f79fd) 感谢 [@mattpocock](https://github.com/mattpocock)! - `ask-matt` 现在会先读取技能的 `SKILL.md`，再介绍该技能的用途或建议跳过某个步骤，而不是只信自己那份一行摘要（[#614](https://github.com/mattpocock/skills/issues/614)）。

- [#1304](https://github.com/mattpocock/skills/pull/1304) [`5beb35b`](https://github.com/mattpocock/skills/commit/5beb35b040e3de97e54fa9e386d7e42d15c295c2) 感谢 [@mattpocock](https://github.com/mattpocock)! - `chief-of-staff` 现在把记忆保存在一个供 LLM 使用的 wiki 里（一个 `index.md` 加每个主题一个页面，通过收录、查询和检查来维护），并按历史记录的方式书写：每条论断都标注日期，每条关于代码的论断都注明它在哪个提交上成立。

- [#1208](https://github.com/mattpocock/skills/pull/1208) [`3da8c01`](https://github.com/mattpocock/skills/commit/3da8c01116264675eeefbd6e9d59c734de9095cc) 感谢 [@mattpocock](https://github.com/mattpocock)! - `code-review` 现在会在仓库里搜索规范文件，并始终把 `CODING_STANDARDS.md` / `CONTRIBUTING.md` 交给 Standards 子代理（[#1065](https://github.com/mattpocock/skills/issues/1065)）；两个子代理都在前台运行，并使用它们返回的报告（[#1073](https://github.com/mattpocock/skills/issues/1073)）；问题跟踪器通过提供的跟踪器文档解析，不再使用硬编码路径（[#937](https://github.com/mattpocock/skills/issues/937)）。

- [#1209](https://github.com/mattpocock/skills/pull/1209) [`f3fc563`](https://github.com/mattpocock/skills/commit/f3fc5632f401156837ee3872f14fe33ccf1024ea) 感谢 [@mattpocock](https://github.com/mattpocock)! - `diagnosing-bugs` 第 5 阶段现在要求代理在信任测试变红之前，先用 `diff` 对比强制引入的改动与原始副本，这样一次实际上什么都没改的编辑就无法冒充失败的测试（[#955](https://github.com/mattpocock/skills/issues/955)）。

- [#1187](https://github.com/mattpocock/skills/pull/1187) [`e0efb6e`](https://github.com/mattpocock/skills/commit/e0efb6e7435ebb420d8a25d6816ed1ebaa2d23d2) 感谢 [@mattpocock](https://github.com/mattpocock)! - 修复了 GitHub 跟踪器模板列出外部 PR 的功能，它之前在 `authorAssociation` 字段上出错（[#468](https://github.com/mattpocock/skills/issues/468)，感谢 @lofi-coding）。重新运行 `/setup-matt-pocock-skills` 以更新 `docs/agents/issue-tracker.md`。

- [#1169](https://github.com/mattpocock/skills/pull/1169) [`59db609`](https://github.com/mattpocock/skills/commit/59db609eb1e18aaf59b63284d0e52255aff0c63c) 感谢 [@mattpocock](https://github.com/mattpocock)! - `setup-matt-pocock-skills` 生成的 GitHub 问题跟踪器模板现在会告诉代理：只能把 issue 提交到用户自己的仓库，绝不能提交到 `mattpocock/skills`，并且在第一次运行 `gh issue create` 之前先核对目标仓库。此前在本仓库的克隆或分支仓库里工作的代理，把它们的规格文档和工单提交到了这里（[#541](https://github.com/mattpocock/skills/issues/541) 到 [#550](https://github.com/mattpocock/skills/issues/550)）。

- [#1193](https://github.com/mattpocock/skills/pull/1193) [`95249b0`](https://github.com/mattpocock/skills/commit/95249b0b49782349740fd9b8c6ce32b4e59e497a) 感谢 [@mattpocock](https://github.com/mattpocock)! - `grilling` 现在对每个问题的措辞都保证回答 "yes" 就是接受推荐答案，同意永远不会意味着回答 "no"（[#706](https://github.com/mattpocock/skills/issues/706)）。

- [#1184](https://github.com/mattpocock/skills/pull/1184) [`4f4e943`](https://github.com/mattpocock/skills/commit/4f4e9433bbb7c4957ef33b1ea26686fb7c2a4cf4) 感谢 [@mattpocock](https://github.com/mattpocock)! - `handoff` 现在会明确写出操作系统临时目录的位置（`$TMPDIR`，没有则用 `/tmp`；Windows 上是 `%TEMP%`），代理不用再猜（[#272](https://github.com/mattpocock/skills/issues/272)）。

- [#1189](https://github.com/mattpocock/skills/pull/1189) [`e48341a`](https://github.com/mattpocock/skills/commit/e48341a3d412cfeba4b9a79d3fd0331fc376ba82) 感谢 [@mattpocock](https://github.com/mattpocock)! - `implement` 现在通过调用 Skill 工具来使用 `tdd` 和 `code-review`，不再在正文里写裸的 `/skill` 提法，与 [#878](https://github.com/mattpocock/skills/issues/878) 保持一致。

- [#1196](https://github.com/mattpocock/skills/pull/1196) [`6d6a5b9`](https://github.com/mattpocock/skills/commit/6d6a5b9072f47ee7ba1d972d8ce0ee98b7ed4394) 感谢 [@mattpocock](https://github.com/mattpocock)! - `implement` 现在会从问题跟踪器获取传入的工单引用，并在开始前说出它的标题；引用有歧义时会先询问（[#700](https://github.com/mattpocock/skills/issues/700)）。

- [#1228](https://github.com/mattpocock/skills/pull/1228) [`ed0de59`](https://github.com/mattpocock/skills/commit/ed0de59eb5de8c2730a650cc69f588ffa64c1040) 感谢 [@mattpocock](https://github.com/mattpocock)! - `setup-matt-pocock-skills` 现在会先配置好 git 远程仓库，再生成 GitHub/GitLab 跟踪器文档，避免写出一个谁也访问不到的跟踪器（[#1201](https://github.com/mattpocock/skills/issues/1201)）；还会主动提出用 `git mv` 把旧的 `CONTEXT.md` / `CONTEXT-MAP.md` 改成新的 `GLOSSARY` 名称（[#1176](https://github.com/mattpocock/skills/issues/1176)）。GitHub 模板现在会先评论再关闭 issue（[#873](https://github.com/mattpocock/skills/issues/873)），除了评论还会读取 PR 的正文（[#1138](https://github.com/mattpocock/skills/issues/1138)），把 **Blocking** 部分移入 Conventions 并配上 `gh` 原生参数（[#855](https://github.com/mattpocock/skills/issues/855)），还写明了统计未解除阻塞项数量的命令（[#1118](https://github.com/mattpocock/skills/issues/1118)）。GitLab 模板用 `-O json` 列出 MR，并写明查询前沿工单的命令（[#1143](https://github.com/mattpocock/skills/issues/1143)）。重新运行 `/setup-matt-pocock-skills` 以更新 `docs/agents/`。

- [#1197](https://github.com/mattpocock/skills/pull/1197) [`5b7cade`](https://github.com/mattpocock/skills/commit/5b7cade4d68947f34dae71326a0ce89f09e22c9c) 感谢 [@mattpocock](https://github.com/mattpocock)! - `setup-matt-pocock-skills` 现在会在 GitHub/GitLab 上创建缺失的分诊标签（[#616](https://github.com/mattpocock/skills/issues/616)），修复 GitLab 模板里的 `glab` 命令（[#635](https://github.com/mattpocock/skills/issues/635)），用 `--json` 读取 GitHub issue 以便拿到标签和正文（[#733](https://github.com/mattpocock/skills/issues/733)），并在 `triage-labels.md` 里写明 "Label in our tracker" 这一列（[#801](https://github.com/mattpocock/skills/issues/801)）。重新运行 `/setup-matt-pocock-skills` 以更新 `docs/agents/`。

- [#1341](https://github.com/mattpocock/skills/pull/1341) [`7739eae`](https://github.com/mattpocock/skills/commit/7739eaed7f8f3915437a8def198a6d0d7206dbc7) 感谢 [@mattpocock](https://github.com/mattpocock)! - 派发子代理的技能（`implement-spec`、`code-review`、`codebase-design`、`improve-codebase-architecture`、`wayfinder`、`research`、`grilling`、`chief-of-staff`）现在都写明：每个子代理要用全新的上下文窗口启动，不要分叉当前对话。有些宿主环境（Codex）默认分叉对话，而这会丢掉子代理赖以存在的干净上下文。

- [#1192](https://github.com/mattpocock/skills/pull/1192) [`3f59913`](https://github.com/mattpocock/skills/commit/3f599139104dfceabc7754eeb91319802f85e042) 感谢 [@mattpocock](https://github.com/mattpocock)! - `tdd` 现在会给每个提议的接缝（seam）附一行说明，写明它能抓住什么、会漏掉什么，在接缝之间做选择不再靠猜（[#607](https://github.com/mattpocock/skills/issues/607)）。

- [#1183](https://github.com/mattpocock/skills/pull/1183) [`ad5400b`](https://github.com/mattpocock/skills/commit/ad5400b930b297b0c0cb231ff1ffe42a7da666aa) 感谢 [@mattpocock](https://github.com/mattpocock)! - `teach` 的测验题现在会变换正确答案所在的位置（[#611](https://github.com/mattpocock/skills/issues/611)）。

- [#1183](https://github.com/mattpocock/skills/pull/1183) [`ad5400b`](https://github.com/mattpocock/skills/commit/ad5400b930b297b0c0cb231ff1ffe42a7da666aa) 感谢 [@mattpocock](https://github.com/mattpocock)! - `teach` 现在把教学工作区写在你运行它的目录里，而不是技能文件夹里（[#377](https://github.com/mattpocock/skills/issues/377)）。

- [#1188](https://github.com/mattpocock/skills/pull/1188) [`cffab50`](https://github.com/mattpocock/skills/commit/cffab50350e3d96688f63f890f4d7ca0e6007cfe) 感谢 [@mattpocock](https://github.com/mattpocock)! - `to-tickets` 现在会把每张工单设为其源头 issue 的子 issue（GitHub 跟踪器模板已给出相应命令），并且在阻塞关系已是跟踪器原生关联时省略 `## Blocked by` 小节。重新运行 `/setup-matt-pocock-skills` 以更新 `docs/agents/issue-tracker.md`。感谢 @richardwhatever（[#554](https://github.com/mattpocock/skills/issues/554)）和 @adamslowe（[#262](https://github.com/mattpocock/skills/issues/262)）。

- [#1181](https://github.com/mattpocock/skills/pull/1181) [`8295b8e`](https://github.com/mattpocock/skills/commit/8295b8e10d4cdb6cce772a56dda7b7c37075074d) 感谢 [@mattpocock](https://github.com/mattpocock)! - `wayfinder` 不再给地图或工单打 `ready-for-agent` 标签（[#518](https://github.com/mattpocock/skills/issues/518)），交叉引用只写真实存在的 issue 编号（[#507](https://github.com/mattpocock/skills/issues/507)），不再从研究分支发起 PR（[#576](https://github.com/mattpocock/skills/issues/576)），并且按每张工单标签写明的类型去解决它（[#625](https://github.com/mattpocock/skills/issues/625)）。感谢 @jcwayne、@baob、@rynz 和 @sponge-b0b。

- [#1237](https://github.com/mattpocock/skills/pull/1237) [`49dd158`](https://github.com/mattpocock/skills/commit/49dd158d1076134a641b33efb035946536778336) 感谢 [@mattpocock](https://github.com/mattpocock)! - `wizard` 模板修复：`_existing` 会解码带双引号的 `.env` 值，直接按回车保留当前值时不会再把引号一起存进去（[#1220](https://github.com/mattpocock/skills/issues/1220)）；各阶段在 `run_wizard` 内部运行，运行中途编辑脚本不会中断它（[#1142](https://github.com/mattpocock/skills/issues/1142)）；`_clear` 在 `tput clear` 失败时退回 ANSI 转义序列（[#1081](https://github.com/mattpocock/skills/issues/1081)）；`write_env` 同时设置 shell 变量（[#1041](https://github.com/mattpocock/skills/issues/1041)）；删除未使用的 `RED`（[#1003](https://github.com/mattpocock/skills/issues/1003)）。

- [#1198](https://github.com/mattpocock/skills/pull/1198) [`868c4cf`](https://github.com/mattpocock/skills/commit/868c4cf20cb7e08bc805c388ff1f305dbedd261a) 感谢 [@mattpocock](https://github.com/mattpocock)! - `wizard` 模板修复：`ask` 使用 Readline，方向键可以移动光标（[#741](https://github.com/mattpocock/skills/issues/741)）；`write_env` 用单引号包住值，空格、`#`、`$` 和引号在经过 `source` 和 dotenv 后不会丢失（[#770](https://github.com/mattpocock/skills/issues/770)）；`open_url` 在找不到浏览器打开工具时打印"请自行打开"的提示（[#774](https://github.com/mattpocock/skills/issues/774)）；`write_env` 能穿透符号链接写入 `.env`，并保留已有文件的权限模式（[#811](https://github.com/mattpocock/skills/issues/811)）；`ask` 和 `ask_secret` 在输入结束（EOF）时报错退出，而不是无限循环（[#852](https://github.com/mattpocock/skills/issues/852)）。

## 1.3.1

### Patch Changes

- [#1121](https://github.com/mattpocock/skills/pull/1121) [`c5b9869`](https://github.com/mattpocock/skills/commit/c5b98691982c4f0d3a5e40ab09566b3b84721e00) 感谢 [@mattpocock](https://github.com/mattpocock)! - `ask-matt` 不再声称 `diagnosing-bugs` 会从复盘环节移交给 `improve-codebase-architecture`；那个步骤早已被移除。它现在会在修复完成后引导你用 `/retro` 追问当初怎样能避免这个 bug；当复盘发现缺少某个接缝时，引导你用 `/improve-codebase-architecture`。`diagnosing-bugs` 的文档页也删掉了同样过时的移交说明。感谢 @Ygilany 发现这个问题（[#1117](https://github.com/mattpocock/skills/issues/1117)）。

## 1.3.0

### Minor Changes

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) 感谢 [@mattpocock](https://github.com/mattpocock)! - **`implement-spec`** 升级为 **Engineering** 分类的正式技能，随 Claude Code 插件发布，获得文档页，并由 `ask-matt` 路由为按工单逐个执行的 `implement` 的并行替代方案。

  `implement-spec`（用户调用）一次运行实现整份规格文档。它把工单当作**任务图**来读，让实现子代理各自在自己的工作树（worktree，git 允许同一仓库同时检出多个目录的机制）里，对就绪**前沿**（frontier，指依赖已满足、可以开工的那批工单）并行开工，把全部成果落到一条**集成分支**上，最后用 `code-review` 收尾。升级前做了这些调整：

  - 目标现在是集成分支，不是 PR。只有当问题跟踪器通过 PR 关闭工作、或用户主动要求时才会开草稿 PR，而且要等第一次合并之后（一条没有领先 main 任何提交的分支开不了 PR）。不开 PR 时，工单按该跟踪器关闭工作的方式解决。
  - 它和同族技能一样指向问题跟踪器：没有配置跟踪器时提示你运行 `/setup-matt-pocock-skills`，而不是默默退回用 `gh`。
  - 每个实现子代理都要确认自己的工作树基于集成分支，用 `tdd` 完成自己的工单，并在报告完成前把集成分支的最新提交合并进自己的分支，让每次合并都是快进合并。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) 感谢 [@mattpocock](https://github.com/mattpocock)! - **`pr`** 升级为 **Engineering** 分类的正式技能，随 Claude Code 插件发布，获得文档页，并由 `ask-matt` 路由为撰写 PR 说明的收尾环节。

  `pr`（模型调用）规定拉取请求说明应有的样子：摘要用能把改动讲清楚的最小呈现形式（伪代码、调用树、文件树、Mermaid 图、diff），附上改动前后可用的证据，并给出合并风险判断（单向门还是双向门，外加影响范围）。摘要的呈现形式改编自 Dex Horthy 的 `show-me`，致谢写在该技能的 `CREDITS.md` 里。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) 感谢 [@mattpocock](https://github.com/mattpocock)! - **`retro`** 升级为 **Engineering** 分类的正式技能，随 Claude Code 插件发布，获得文档页，并由 `ask-matt` 路由为主流程的最后一步，排在 `code-review` 之后。

  `retro`（用户调用）回顾一场编码会话，对代理的环境而不是代码提出修改建议：导航指引、自动化检查、编码规范、引导文件、工具配置的经济性、信息获取途径。它会先给每条编码规范方面的发现分类：机械性的违规配一个确定性的检查（linter 规则、pre-commit 钩子或 CI 任务），`CODING_STANDARDS.md` 留给真正需要判断的情况。一个完全没有防护措施的仓库，本身就是一条发现。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`daa01d8`](https://github.com/mattpocock/skills/commit/daa01d8aa68ad5c61b68970ec2018d0ce9567be6) 感谢 [@mattpocock](https://github.com/mattpocock)! - 移除 **`resolving-merge-conflicts`** 技能。它已不再被需要，也没有替代者：代理不需要专门的技能就能处理进行中的合并或变基冲突。它退出 Claude Code 插件、README 和 `ask-matt` 路由。它在 `https://aihero.dev/skills-resolving-merge-conflicts` 的文档页保留，标记为已归档。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`006a52b`](https://github.com/mattpocock/skills/commit/006a52be23e0178375e083e30535fa8224471f3e) 感谢 [@mattpocock](https://github.com/mattpocock)! - 在所有读写这份领域文档的技能里（`domain-modeling`、`grill-with-docs`、`improve-codebase-architecture`、`setup-matt-pocock-skills`、`triage`、`tdd`、`diagnosing-bugs`、`ask-matt`、`codebase-design`、`wait-what`、`pr`），把 `CONTEXT.md`/`CONTEXT-MAP.md` 这一领域文档约定改名为 `GLOSSARY.md`/`GLOSSARY-MAP.md`，文档页和本仓库自己的根词汇表也一并改名。

  如果你手上还有这次改动之前的 `CONTEXT.md`（或 `CONTEXT-MAP.md`），用 `git mv` 把它改成新名字：此后技能只会查找 `GLOSSARY.md`/`GLOSSARY-MAP.md`。

### Patch Changes

- [#848](https://github.com/mattpocock/skills/pull/848) [`f02e2ed`](https://github.com/mattpocock/skills/commit/f02e2ed3624d031272f8547742d23bf6bca8b072) 感谢 [@mattpocock](https://github.com/mattpocock)! - domain-modeling：触发条件改为讨论代码库术语、以及直接编写或编辑 GLOSSARY.md 或 ADR，取代原先较窄的"确定领域术语或通用语言"/"记录架构决策"措辞。同时删去"需要另一个技能来维护领域模型"的但书，因为那应该由发起调用的技能自己明说，不该写在这条描述里。

- [#911](https://github.com/mattpocock/skills/pull/911) [`4f28947`](https://github.com/mattpocock/skills/commit/4f289474bad013fe2be8f8769d733f59d9103d6b) 感谢 [@mattpocock](https://github.com/mattpocock)! - 给 `to-spec`、`code-review`、`setup-matt-pocock-skills`、`writing-fragments`、`writing-shape`、`wait-what` 的 frontmatter `description` 加上引号。[#905](https://github.com/mattpocock/skills/issues/905) 清除破折号时留下的未加引号的"冒号加空格"让每个 frontmatter 块都成了无效 YAML，导致 `skills.sh` 在发现阶段跳过了全部六个技能，它们无法通过 `npx skills` 列出或安装。

- [#917](https://github.com/mattpocock/skills/pull/917) [`85f83d3`](https://github.com/mattpocock/skills/commit/85f83d3fde1d3a90d5c9a657f6998c79a6c37308) 感谢 [@mattpocock](https://github.com/mattpocock)! - grilling：更新轮次模板，连续的问题之间用水平分隔线（`---`）隔开，不再连成一片。

- [#879](https://github.com/mattpocock/skills/pull/879) [`d419977`](https://github.com/mattpocock/skills/commit/d419977fe07d9e1607d3523f3579310bbb076b93) 感谢 [@mattpocock](https://github.com/mattpocock)! - grilling：从 `SKILL.md` 中删除破折号，改用冒号和分号，让指令读起来是纯文本。

- [#905](https://github.com/mattpocock/skills/pull/905) [`e6e9577`](https://github.com/mattpocock/skills/commit/e6e957797d8cceb5b351c0dc840369523f9fb8fb) 感谢 [@mattpocock](https://github.com/mattpocock)! - 删除仓库全部书面文字里的破折号（文档、`SKILL.md` 文件、ADR、`README.md`、脚本、JSON/YAML 元数据），逐句手工用逗号、冒号、句号、括号或连词重写，而不是机械替换字符。`CLAUDE.md`/`AGENTS.md` 现在写明不得再把破折号写回来。

- [#878](https://github.com/mattpocock/skills/pull/878) [`e3e547b`](https://github.com/mattpocock/skills/commit/e3e547b57d549110a0aa6ff40fd7b871c01c76c9) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把跨技能调用的写法统一为明确的"调用 Skill 工具"指令，取代裸的 `/skill` 式正文提法，涉及 `code-review`、`diagnosing-bugs`、`grill-with-docs`、`grill-me`、`improve-codebase-architecture`、`tdd`、`to-spec`、`to-tickets`、`triage`、`wayfinder`。

  - 一个技能在正文里点名另一个技能（"run the `/grilling` skill"）并不能可靠地让它加载。这正是 `grill-with-docs` 被报告最多的问题背后、已有记录的缺陷。直接点名工具（`Call the Skill tool with "grilling"`）意在提高命中率。去掉开头的 `/` 还让指令更不绑定宿主环境：它不再预设 Claude Code 的触发语法。
  - 需要多个技能的步骤现在写成多次调用（"Call the Skill tool twice, for `grilling` and `domain-modeling`"），不是一次调用带两个名字。
  - 把这条约定写进 `.agents/invocation.md`，供以后的技能遵循。

- [#880](https://github.com/mattpocock/skills/pull/880) [`1dab982`](https://github.com/mattpocock/skills/commit/1dab98299c3b81f560026c01b7ebf55ed5d91373) 感谢 [@mattpocock](https://github.com/mattpocock)! - 阻止技能试图通过 Skill 工具触达用户调用的技能：修复 `to-spec`、`wayfinder`、`to-tickets`、`triage`、`code-review`、`diagnosing-bugs` 里违反 `.agents/invocation.md` 中"任何其他技能都不能调用它"这一不变式的跨技能引用。

  - `to-spec`、`wayfinder`、`to-tickets`、`triage`、`code-review` 各自带有一个前置条件（"……没有的话运行 `/setup-matt-pocock-skills`"），PR [#878](https://github.com/mattpocock/skills/issues/878) 把它改写成了字面的 `Call the Skill tool with "setup-matt-pocock-skills"` 指令。`setup-matt-pocock-skills` 是用户调用的，所以这些技能（无论用户调用还是模型调用）都不能调用它。五处全部改写为让代理转告用户去运行的指令。
  - `diagnosing-bugs` 第 6 阶段的复盘环节也用同样的方式移交给 `improve-codebase-architecture`（同样是用户调用的），而这个流程是自主运行、常常无人值守的修 bug 流程，没有人在场接住失败的调用。直接删掉了这个移交而不是弱化它，因为它在实际中很少触发。第 6 阶段现在只剩"清理"；机械性的检查清单没有改动。
  - 在 `.agents/invocation.md` 的 "Dependencies between them" 一节加了例外说明：`Call the Skill tool with "name"` 这条约定只在被指名的技能是模型调用时适用。这一节是 PR [#878](https://github.com/mattpocock/skills/issues/878) 引入的，当时没有和它上方八行处写明的用户调用/模型调用不变式对齐；这个缺口正是该 bug 扩散到六处调用点而不是一处的主要原因。

  修复 [#453](https://github.com/mattpocock/skills/issues/453)。

- [#904](https://github.com/mattpocock/skills/pull/904) [`594f0f8`](https://github.com/mattpocock/skills/commit/594f0f83188921a60d45d63d6cdac509de20df2c) 感谢 [@mattpocock](https://github.com/mattpocock)! - wait-what：当仓库用 `GLOSSARY-MAP.md` 索引多个上下文、而不是只保留一个根 `GLOSSARY.md` 时，顺着它找到正确的那份 `GLOSSARY.md`。

## 1.2.3

### Patch Changes

- [#779](https://github.com/mattpocock/skills/pull/779) [`efce423`](https://github.com/mattpocock/skills/commit/efce423018fc6468a3239621f1c1bcaacc723801) 感谢 [@mattpocock](https://github.com/mattpocock)! - 让 `diagnosing-bugs` 对机密信息做脱敏。

  - 在 `SKILL.md` 里加一个 **Redact**（脱敏）小节。这个技能会让代理展示命令、输出和捕获的产物；该小节把脱敏定为对每样东西的第一步处理：写出 `<REDACTED>`，让循环依赖环境变量运行以便凭据留在环境里，引用捕获产物时只引用携带关键信号的行。
  - 第 1 阶段的完成标准原来写的是"粘贴调用命令及其输出"。现在改为展示脱敏后的内容，并且第 1 阶段向用户索要**已脱敏**的捕获产物。
  - 在 `scripts/hitl-loop.template.sh` 里注明 `capture` 会把取到的值打印回终端，所以它用于获取观测信息，而登录操作仍然用 `step`。

- [#781](https://github.com/mattpocock/skills/pull/781) [`14bfbbd`](https://github.com/mattpocock/skills/commit/14bfbbd8654a8d2910299e1a004c19c1979687d8) 感谢 [@mattpocock](https://github.com/mattpocock)! - 从 `code-review`、`codebase-design`、`improve-codebase-architecture` 的子代理派发指令中去掉 Claude Code 专有的工具名和代理类型名，让这些步骤在 Codex 和其他宿主环境里也能照做。

- [#783](https://github.com/mattpocock/skills/pull/783) [`c0fd1e9`](https://github.com/mattpocock/skills/commit/c0fd1e973e040347d424e09934099f1bd6c2dee0) 感谢 [@mattpocock](https://github.com/mattpocock)! - wizard：移除时间预估。模板删掉 `TOTAL_MINUTES` 和剩余时间显示，`stage` 只接受一个名称，进度按阶段数统计。

## 1.2.2

### Patch Changes

- [#766](https://github.com/mattpocock/skills/pull/766) [`4aaccb5`](https://github.com/mattpocock/skills/commit/4aaccb58d40559d7e3c59a029b2290ae5ba538de) 感谢 [@mattpocock](https://github.com/mattpocock)! - 让 `writing-for-agents` 在 Codex 里重新变为模型可调用。

  - 从 `agents/openai.yaml` 删掉 `policy.allow_implicit_invocation: false`。Codex 会把该技能从模型可见的技能列表里过滤掉，它的描述因此无法触发它，只有显式提到 `$writing-for-agents` 才有效。
  - 更新过时的 `interface.display_name` 和 `interface.short_description`，它们还写着旧技能名 `writing-great-skills`。
  - 在 `README.md` 和 `skills/productivity/README.md` 里，把该技能从**用户调用**列表移到**模型调用**列表。

## 1.2.0

### Minor Changes

- [#551](https://github.com/mattpocock/skills/pull/551) [`697d4ce`](https://github.com/mattpocock/skills/commit/697d4ce9742da558fd1ba6697c8e9775e2e302dd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 在每个技能的 Claude Code frontmatter 旁边加上 Codex 元数据，让整套技能在两个宿主环境里都能用，且不需要生成副本。

  - 每个 `SKILL.md` 旁边加一个 `agents/openai.yaml`，存放 Codex 界面元数据（`interface.display_name`、`interface.short_description`）。
  - 给每个用户调用的技能标记 `policy.allow_implicit_invocation: false`，这是 `disable-model-invocation: true` 在 Codex 侧的对应配置，让 Codex 把它排除在隐式调用之外，而显式的 `$skill` 调用仍然有效。
  - 把双宿主环境的调用模型写进 `.agents/invocation.md`、`CLAUDE.md` 和正式发布目录的 README。
  - 增加 `AGENTS.md` 作为 `CLAUDE.md` 的符号链接，让 Codex 读到同一份仓库说明。

- [#593](https://github.com/mattpocock/skills/pull/593) [`0f2bdbd`](https://github.com/mattpocock/skills/commit/0f2bdbdb06220d2df3718b8f0483157c6c8a8600) 感谢 [@mattpocock](https://github.com/mattpocock)! - **`to-questionnaire`** 从 `in-progress/` 升级为 **Productivity** 分类的正式技能，随插件发布。它把你一个人定不了的决策，变成一份交给唯一能拍板的人的 Markdown 问卷，可以异步填写，也可以在会议上一起过。

  它的决定性一招是：拷问的是**发送**这件事，不是问题本身。常规拷问会话盘问的是主题，而主题恰恰是你在这里答不上来的东西，所以这场访谈只问问卷要发给谁、你需要拿回什么，然后让每个问题都对准两者之间的缺口。

  现已按正式技能接入：插件条目、顶层和 Productivity 两个 README 的**用户调用**分组、位于 `docs/productivity/to-questionnaire.md` 的文档页，以及 `ask-matt` 里的一条独立路线，把它定位为 `/grill-me` 的反向操作（盘问别人，而不是盘问自己）。

- [#680](https://github.com/mattpocock/skills/pull/680) [`b3376f8`](https://github.com/mattpocock/skills/commit/b3376f8d39848dd08572ec2667da4739a67c8c04) 感谢 [@mattpocock](https://github.com/mattpocock)! - **`wizard`** 从 `in-progress/` 升级为 **Engineering** 分类的正式技能，随插件发布，并改为模型调用。它生成交互式 bash 脚本，带领人完成手动流程：第三方服务开通、一次性迁移、从 A 状态到 B 状态的切换。脚本会打开每个 URL、说明该点什么、采集输入的值，并把值写进 `.env` 文件和 GitHub Actions 密钥。

  良好的使用体验由自带的 `template.sh` 预先解决（带剩余时间的进度显示、确认关卡、跨平台打开 URL 含 WSL、隐藏的密钥输入、可重复执行的 `.env` 写入更新、`gh secret`/`gh variable` 写入及失败时的平滑降级、结尾的跳过项汇总）。`STAGES` 标记以上的部分是固定库，从不手工修改；技能的职责只是划定流程范围并编写它的各个**阶段**（stage）。

  归入 Engineering 而不是 Productivity 的原因：它靠读取 `.env*`、`docker-compose*`、框架配置和 `.github/workflows/` 里的每处 `secrets.*`/`vars.*` 引用来划定自身范围，会写入 CI 密钥，并用 `bash -n` 和 `shellcheck` 校验产出。

  因为它是模型调用的，代理一碰到只有人能做的步骤就能取用它，而不是把带编号的操作说明倒进聊天窗口、指望你照着做。输入 `/wizard` 的用法和从前完全一样：模型调用只会_增加_代理的触达范围。描述被写成决定它何时触发的指引：它产出什么、四个触发分支（开通基础设施资源、设置凭据或 CI 密钥、在陌生的第三方管理后台里操作、一次性迁移或切换），以及一条明确的不触发项：代理自己能做的步骤不要调用它。代理能干的活就该由代理干；向导留给那些你不会交给代理的点击、审批和管理后台操作。在写入任何一行代码之前的阶段清单确认环节，现在在代理于构建中途触发它时兼任提案环节。

  现已按正式技能接入：插件条目、顶层和 Engineering 两个 README 的**模型调用**分组、位于 `docs/engineering/wizard.md` 的文档页，以及 `ask-matt` 里面向"只有人能做的步骤"的一条独立路线。模型调用还让它避开了 [#693](https://github.com/mattpocock/skills/issues/693) 的影响：那个改动会把用户调用的技能从 Claude 桌面端和网页端的列表中移除。

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)! - 围绕两个想法重塑 **`prototype`** 技能：演示成果是**单个可分享的 HTML 文件**，原型是**一手来源**（primary source，指直接产生结论的原始材料）。

  逻辑分支现在产出一个自包含的文件（纯 HTML/CSS/JS，无构建、无服务器），取代原来的终端应用：非开发者双击就能打开，并用自己领域的语言操作它。文件里有带标签的状态面板、随时可用的自由操作按钮，以及一组按页签切换的**引导演练**，每个演练是一个场景，下面按顺序列出要点的按钮。可移植的纯逻辑模块仍然会搬进真实代码；一次性丢弃的是 HTML 外壳。

  一次性不再等于删除。原型回答完它的问题后不会被移除，而是作为可运行的证据保存在从 main 分出去的一次性分支（`prototype/<name>`）上，并在实施工单里留一个指向它的上下文说明：主分支只保留经过验证的决定，探索过程仍然找得到。答案（结论加问题）仍然持久记录在 issue、ADR 或提交里。

- [#536](https://github.com/mattpocock/skills/pull/536) [`42a5b70`](https://github.com/mattpocock/skills/commit/42a5b70fcacc7baff1977b13f3919fb2f63af14e) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把技能集以原生 **Claude Code 插件**的形式发布，列入 Claude Code 官方市场。你现在可以把正式发布的技能当作托管的只读包来订阅，而不是复制可编辑的文件：

  ```bash
  claude plugins install mattpocock-skills
  ```

  或者在会话内运行：

  ```
  /plugin install mattpocock-skills
  ```

  不需要先添加任何市场：官方市场是默认配置好的。

  `.claude-plugin/plugin.json` 携带完整的插件元数据（版本、描述、作者、许可证、关键词）和正式发布技能的显式列表。`skills.sh` 仍是通用安装器（也是目前 Codex 和其他宿主环境的安装路径）；原生 Codex 插件被推迟，原因见 `.agents/adr/0002-ship-as-a-claude-code-plugin.md`。

- [#751](https://github.com/mattpocock/skills/pull/751) [`355fa74`](https://github.com/mattpocock/skills/commit/355fa7420b418af838998f7ec4365ceda1c8dfcc) 感谢 [@mattpocock](https://github.com/mattpocock)! - 新增 **`wait-what`**：用一个词纠正模型的啰嗦。某条消息没看懂时立刻输入它，代理会重新组织表达：补一点上下文、使用 ASD-STE100 简化技术英语、使用你 `CONTEXT.md` 里的通用语言。用户调用，全文三行。

  它的机制就是它的名字。追求简洁的技能往往败于自身越写越长：一个 400 行的技能照样让模型啰嗦，所以这个技能只有一个精准的引导词，别的什么都没有。描述_输出_的名字（`/tldr`、`/no-fluff`）会让模型砍字，让你更看不懂；用_听者_的状态命名，则一次要到两样东西：更少的词**和**你缺失的上下文。它还复用了你全局 `CLAUDE.md` 里已有的引导词，让这个技能、`CLAUDE.md` 和每份 `CONTEXT.md` 使用同一批词。

  它修复一条消息，不能防止下一条。行话的解药是用 `/grill-with-docs` 事先建立共享语言；在你还没有共享语言时，就用这个。

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把 `/wayfinder` 的工作单元命名为**决策工单**（decision ticket），并用子代理消化研究类工单。

  人们总把 wayfinder 工单读成普通的_实施_工单（一段要执行的开发工作），而 wayfinder 用它们做的是**决策工单**：解决结果是一个决策的问题。技能描述和开头一句现在引入了这个术语（并说明什么使它成为决策工单），`ask-matt`、engineering README 的介绍文字和文档页与之保持一致；术语立住之后，"ticket"仍是日常用词。`CONTEXT.md` 把 **Decision ticket** 记录为领域术语，于是"避免使用 ticket"的指引不再与 wayfinder 有意使用这个词相矛盾。

  研究类工单不再被搁置、等另开一场会话处理。研究仍是真实的工单类型：它是下游决策依赖的共享阻塞项，而这种依赖正是前沿阻塞关联要呈现的东西。变化在于解决方式：研究是无人值守（AFK）的，所以绘制地图的会话不会停下来读它。创建完工单后，绘制会话为每张研究工单启动一个 `/research` 子代理并行消化，把发现记录在一次性分支 `research/<name>` 上并留上下文说明。研究工单是"一场会话一张工单"的唯一例外。

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)! - **破坏性变更：**把 **`writing-great-skills`** 重命名为 **`writing-for-agents`**，重构它，并新增一个引导词。

  这份参考现在覆盖代理会读的任何文档：技能、`AGENTS.md` / `CLAUDE.md`、顺着指引会读到的文档，而不只是技能。`GLOSSARY.md` 被合并进 `SKILL.md`（每个术语只保留一处权威论述；`_Avoid_` 同义词列表和单独的 Predictability 定义被删除）；只和技能相关的机制（frontmatter、模型调用与用户调用之分、路由技能、按调用方式切分技能）被挪进新的 `SKILL-MECHANICS.md`。该技能现在是**模型调用**的：创建或编辑技能、修改 `AGENTS.md`/`CLAUDE.md` 时触发。`ask-matt` 的指引已更新。用新名字重新安装；旧名字已消失（没有别名）。

  删减一节新增 **cache**（缓存）条目。"单一权威来源"现在从文档延伸到环境：`package.json` 脚本、配置文件、目录布局、`--help` 输出本身就是权威，所以复述它们的文档只是一次查询的缓存，只有当查询代价高时才值得被加载。正面目标是：缓存代理靠自己查不到的东西（没写下来的约定、某个选择背后的原因、配置文件不会交代的坑），把翻一个文件、跑一条命令就能查到的东西留给环境，环境里的信息不会过时。

- [#533](https://github.com/mattpocock/skills/pull/533) [`45afd80`](https://github.com/mattpocock/skills/commit/45afd8074a8b7de5fe073845d080fa9dd6c429fa) 感谢 [@mattpocock](https://github.com/mattpocock)! - 给 **`improve-codebase-architecture`** 技能的探索步骤加上 YAGNI（You Aren't Gonna Need It，你不会需要它）范围过滤。它不再均匀扫描整个仓库，而是把范围对准改动实际会落到的地方：你指明方向它就采用；没有指明时，它读取最近约 20 条提交信息，把探索偏向活跃开发的路径。没人动的代码里的可做深之处，是你永远兑不了现的重构：收益只在你持续编辑的地方产生，所以报告不再去整理仓库里沉寂的角落。

### Patch Changes

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)! - 打磨 `/ask-matt`：路由现在覆盖阶段边界、wayfinder 的两种常见错误，以及两个它从未提过的技能。

  **阶段边界。**一个**阶段**（phase）是一场会话内的一段工作：拷问、实现、QA。两个阶段之间的边界，就是你决定如何处置已积累上下文的地方。原来只有两条列表项的 `Crossing sessions` 一节被替换为一棵决策树，按顺序携带全部五个选项（**继续**、`/clear`、`/handoff`、**子代理**、`/compact`），推理过程挪进新的 `PHASE-BOUNDARIES.md`。随它带来三处修正：

  - **`/handoff` 之前被抬得太高。**之前的介绍言过其实，把它说成上下文窗口之间的通用桥梁。它的适用面其实很窄：只有当某些东西必须_转移_时才需要它，比如换一个宿主环境、换一个目录、交给一位同事，或在阶段中途分叉出一个支线任务。它买到的是可携带性。
  - **`/compact` 是兜底选项，不是首选。**它位于决策树底部，排在上面四个代价更低或更精确的问题之后。一上来就用它，会得到一场在被摘要压平的内容上自信地出错的会话。
  - **有两个分支原先完全缺失。****继续**是第一个要排除的选项：它是唯一让对话保持为一手来源、而不是一份摘要的做法；范围收得足够紧、能无人值守跑完的活，交给**子代理**。

  上下文卫生一节的应急出口现在写的是 `/compact` 而不是 `/handoff`（同一宿主环境、同一目录、处在边界上，交接条款不适用），智能区间的参考数字从约 120k token 更新为约 150k token。

  **wayfinder 路由。**人们在最重、认知要求最高的这个流程上最常犯的两个错误：

  - **过早动用它。**它比单次拷问更慢、信息更密，所以被标记为最重的流程，只留给真正装不进一场会话的想法：范围清晰的功能应该走 `/grill-with-docs`，不是这里。
  - **在移交时迷路。**地图清晰之后，wayfinder 做的是移交，不是构建：在 `/to-spec` 处汇入主流程（它把地图上相互关联的决策收拢成一份可实施的计划），而不是把地图直接接进 `/implement`。直接走 `/implement` 只留给结果证明真的很小的工作。

  **缺失的路线。**`/grilling` 和 `/resolving-merge-conflicts` 之前完全不在路由里，现在都补进去了；`grill-me` 与 `grill-with-docs` 的分界是你是否身处一个工作目录。

- [#502](https://github.com/mattpocock/skills/pull/502) [`44eed54`](https://github.com/mattpocock/skills/commit/44eed545186ffd0263e8004867750b80cfddd215) 感谢 [@mattpocock](https://github.com/mattpocock)! - 让 `/setup-matt-pocock-skills` 更友好，并让本地 markdown 跟踪器与当前规格对齐。

  - **分诊标签**现在只在安装了 `triage` 技能时才询问，而且只问一个推荐回答"是"的问题（"保留默认分诊标签吗？"），不再是逐项覆盖式的盘问。没安装 `triage` 时，跳过这一节，也跳过 `docs/agents/triage-labels.md`。
  - **把外部 PR 当作需求入口**不再是设置阶段的问题。GitHub/GitLab 模板仍带这个开关，默认关闭；用户之后可以在 `docs/agents/issue-tracker.md` 里翻转它。
  - **领域文档**默认单上下文，不再询问；只有当仓库呈现 monorepo（单仓多项目）特征时才提供多上下文选项。
  - **本地 markdown 工单**现在是一张工单一个文件，放在 `.scratch/<feature>/issues/<NN>-<slug>.md`，绝不再用单个合并的 `tickets.md`。`/to-tickets` 和本地问题跟踪器模板现在保持一致，规格文件名是 `spec.md`（不是 `PRD.md`），与 `/to-spec` 对齐。

  `setup-matt-pocock-skills` 和 `to-tickets` 的文档页已重新同步。

- [#532](https://github.com/mattpocock/skills/pull/532) [`170ad48`](https://github.com/mattpocock/skills/commit/170ad48655825783d0193e850e31a9aac957bb95) 感谢 [@mattpocock](https://github.com/mattpocock)! - 改写 **`grilling`** 的措辞以便通用。它的描述和正文不再把访谈限定在软件计划上："this plan" 改成 "this"，"enact the plan" 改成 "act on it"，"exploring the codebase" 改成 "exploring the environment"。技术本身没变；它现在读起来是对任何计划、决策或想法的压力测试。

- [#593](https://github.com/mattpocock/skills/pull/593) [`a4b2009`](https://github.com/mattpocock/skills/commit/a4b2009a1a3ac9575506c10b4c84f08f9bba7a38) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把 **`grilling`** 从一次一问改为按轮进行。它现在先绘出决策树，把整个**前沿**（frontier，指前置问题都已解决的全部问题）放进一个带编号的轮次里一次问完，然后根据用户的回答重新计算前沿，再问下一轮。同样 13 个问题用约 3 轮问完，而不是 13 轮。环境能回答的事实派给后台子代理去查，调研永远不阻塞当前轮次：只有位于某个进行中的探索下游的问题才等它。前沿为空时会话结束。

  一轮里的每个问题都按固定格式输出：先 `❓ **Q1** - **<title>**`，然后正文（陈述或选择题），推荐答案单独占一行、以 `➡️` 开头。一轮读起来是一份可扫视的编号列表，每个推荐答案在视觉上与问题分开，你可以按编号回答，不用把问题引用回来。

  `grill-me`、`grill-with-docs`、`triage` 也同样按轮推进前沿：`triage` 的拷问步骤和 `grilling` 的 Codex `short_description` 现在都如此说明，不再描述旧的节奏。退出"一次一问"模式的方式（在你全局 `CLAUDE.md` 里写一行）保持不变。

- [#752](https://github.com/mattpocock/skills/pull/752) [`c66bdee`](https://github.com/mattpocock/skills/commit/c66bdeeee002d81e3f8b21403c07f9a0d7bea6da) 感谢 [@mattpocock](https://github.com/mattpocock)! - 从仓库移除六个技能。它们都不在 Claude Code 插件里，但六个都能通过 [skills.sh](https://skills.sh/mattpocock/skills) 安装，而它会提供仓库里的每个技能，所以它们退出的是那份列表。下面是每个技能的去向。

  四个退役技能，各自的职责都已被做得更好用的技能吸收：

  - **`ubiquitous-language`** 并入 **`/domain-modeling`**：后者构建并维护整个领域模型，而不是从一场对话里倒出一份词汇表。
  - **`design-an-interface`** 并入 **`/codebase-design`**。没有任何东西丢失：源自 Ousterhout 的"设计两遍"技术（让并行子代理生成差异极大的设计方案）以 `DESIGN-IT-TWICE.md` 的形式随该技能发布。
  - **`qa`** 并入 **`/triage`** 和 **`/to-tickets`**。
  - **`request-refactor-plan`** 并入 **`/to-spec`** 和 **`/improve-codebase-architecture`**。

  另外两个从来只属于我自己：它们绑定了我的个人机器，本就没打算给别人用。`personal/` 分类随它们一起移除：

  - **`edit-article`**
  - **`obsidian-vault`**：里面硬编码了我自己 Obsidian 库的路径。

  `skills/deprecated/` 作为分类目录保留，现在是空的。`skills/in-progress/` 没有变化，现在的描述如实反映了它的定位：一个测试通道，有意公开发布，可通过 skills.sh 按单个技能安装。

- [#734](https://github.com/mattpocock/skills/pull/734) [`a2f9333`](https://github.com/mattpocock/skills/commit/a2f9333669ff53db762c87ecda5a15442060a3be) 感谢 [@mattpocock](https://github.com/mattpocock)! - 完成 `to-prd` 到 `to-spec` 的改名收尾：发布文本里现在只用 "spec" 这一个词。

  - **`to-spec`** 不再以"你可能知道这份文档叫 PRD"开场：这句附注从技能和它的文档页里删除。本地 markdown 跟踪器模板也删掉了同样的保留措辞。
  - **`code-review`** 在 frontmatter 描述、双轴摘要和规格来源搜索顺序里，改说源头 issue/spec，不再说 issue/PRD。两个 README 已重新同步。
  - **GitHub 和 GitLab 跟踪器模板**现在写的是 "Issues and specs for this repo live as GitHub/GitLab issues"：当初更新本地模板时它们被漏掉、还留着 "PRDs"，导致这个过时的词传播进它们被写入的每个仓库。
  - **`docs/engineering/research.md`** 之前指向 `https://aihero.dev/skills-to-prd`，那是改名后已失效的短名；它现在和其他十九个文档页一样链接 `to-spec`。

  CHANGELOG 和已有的变更集在记录这次改名本身的地方仍会提到 PRD，这是正确的。

## 1.1.0

### Minor Changes

- [#406](https://github.com/mattpocock/skills/pull/406) [`930a450`](https://github.com/mattpocock/skills/commit/930a450089f77a49af09001d955db8452a4b867d) 感谢 [@mattpocock](https://github.com/mattpocock)! - 让 **`ask-matt`** 路由跟得上完整的技能集。它现在补上了缺失的五个技能：**`tdd`**（织入主流程，作为 `implement` 驱动的红绿引擎）、**`diagnosing-bugs`**（新增"东西坏了"入口，此前 bug 没有任何路线）、**`domain-modeling`** 和 **`codebase-design`**（新增"底层词汇"一节）、**`grilling`**（共享的访谈基础组件）。`prototype` 作为独立技能的描述被充实，技能集的说法从"用户调用的技能"放宽为"这些技能"。`CLAUDE.md` 新增一条维护规则：以后任何技能的新增、改名、移除或流程变化，都要触发对 `ask-matt` 的重新检查，与已有的文档页重新同步规则并列。

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)! - 升级并加固 **`code-review`**。处于开发中的 **`review`** 技能改名为 **`code-review`**，并从 `in-progress/` 移入 `engineering/`：它现在随插件发布，列在顶层和 Engineering 两个 README（模型调用分组）里，文档页在 `docs/engineering/code-review.md`。`/implement` 技能和文档都指向 `/code-review`。

  它的 Standards 轴还获得一份始终启用的 **Fowler 坏味道基线**：从"代码坏味道"里精选约 12 个高信号条目（Mysterious Name、Duplicated Code、Feature Envy、Data Clumps、Primitive Obsession、Repeated Switches、Shotgun Surgery、Divergent Change、Speculative Generality、Message Chains、Middle Man、Refused Bequest），内联进 `SKILL.md` 作为固定基线，与仓库自己的规范文档并行，而不是新增第三个轴。两条约束规则保证它不出格：仓库已成文的规范优先于基线；每种坏味道都作为需要判断的提示上报，绝不当作硬性违规。

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)! - 从两个方面打磨 **`grilling`**。

  **确认关卡。**代理在你确认已达成共同理解之前不会执行计划，把该技能已有的"共同理解"完成标准变成一道明确的停顿关卡。`description` 还引入了预训练里已有的 **`grill`** 引导词（"Grill the user relentlessly"）来提高触发精度，文档页已重新同步。

  **事实与决策分开。**grilling 现在把_事实_（自己去查：探索代码库）和_决策_（逐条交给用户、等待回答）区分开。旧的一刀切说法"如果探索代码库就能回答的问题，就去探索代码库"是为人就在场的场景写的，但一旦其他技能在"解决工单"的框架里运行 grilling，这句话就被读成允许它自主回答_决策_。把两者分开，能防止执行拷问的代理一路抢跑、自问自答。

- [#463](https://github.com/mattpocock/skills/pull/463) [`af6d692`](https://github.com/mattpocock/skills/commit/af6d6922c3e2b5288eef155346cbe319e4ed3bd0) 感谢 [@mattpocock](https://github.com/mattpocock)! - 给 **`writing-great-skills`** 新增两个相邻的引导（Steering）失败模式，讲的都是你以为"没在引导"的语言其实仍在引导代理。**否定式**（Negation，即那头_大象_）是用禁止来引导：点名_不要_做什么，会把被禁止的行为拖进上下文，让它_更_可能出现而不是更少（"别想大象"），所以解法是提示**正面行为**。**负空间**（Negative Space，即那片空白）是对"你_没写_的内容也在引导"的失明：技能放弃做出的每个决定，都被交给了代理的先验倾向，而不是留白中立，所以解法是审阅草稿时读出它的沉默之处，对每处省略做有意决定（补上，或作为真正的**分支**留开放）。两条各保留为独立条目而不合并：它们的诊断和解法不同；每条都是一个完整的 `GLOSSARY.md` 词条加一条 `SKILL.md` 失败模式列表项，与其他所有失败模式的承载方式一致。

- [`850873c`](https://github.com/mattpocock/skills/commit/850873cd73d5f81826ebf512ad35d2b1e113001f) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把 **`prototype`** 技能改为模型调用，代理可以自主取用（其他技能也可以）。它的描述围绕引导词 _prototype_（原型：用一次性代码回答一个设计问题）重写，每个分支一个触发条件（状态或逻辑的合理性验证，或界面探索）。

- [#409](https://github.com/mattpocock/skills/pull/409) [`0d74d01`](https://github.com/mattpocock/skills/commit/0d74d01cbc64ca27778a49b38599f70c534e76a0) 感谢 [@mattpocock](https://github.com/mattpocock)! - 新增 **`research`** 技能：一个小的模型调用技能，启动一个**后台代理**，对照**一手来源**（官方文档、源码、标准规范、第一方 API）调查一个问题，然后在仓库存放此类笔记的位置留下一份带引用的 Markdown 文件。这是可以外包出去的阅读跑腿活：它读书时你继续干活，最后拿回一份可供拷问、规划或设计时对照的文档。已列入顶层和 Engineering 两个 README（模型调用分组），加进 `.claude-plugin/plugin.json`，文档页在 `docs/engineering/research.md`，并在 `ask-matt` 里路由为独立技能。

- [#469](https://github.com/mattpocock/skills/pull/469) [`a0329ba`](https://github.com/mattpocock/skills/commit/a0329ba95751f58566ed7ab484475917a68f1629) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把 **`to-issues`** 技能拆成精简的 **Process**（流程）和 **Reference**（参考）两部分，并教会它处理**大范围重构**（wide refactor）：一个机械性的单一改动（比如重命名一个列），其**影响范围**（blast radius）波及整个代码库，一次弄坏成千上万个调用点，任何纵向切片都无法绿着落地。起草步骤现在指向两个放在一处的参考块：面向普通曳光弹工单的 **Vertical slice rules**，以及 **Wide refactors**。后者按**扩张收缩**（expand-contract：先在旧形式旁边加出新形式，按影响范围分批迁移调用点，最后收缩删掉旧形式）切分改动，让 CI 一批接一批保持绿色；实在做不到时，也只在最后一个"集成加验证"的 issue 上变红。issue 正文模板也移进 Reference。

- [#464](https://github.com/mattpocock/skills/pull/464) [`386d4ff`](https://github.com/mattpocock/skills/commit/386d4ff719a7c420ad1454232d0436b01f1b8c17) 感谢 [@mattpocock](https://github.com/mattpocock)! - 统一规划类技能。**`to-prd` 改名为 `to-spec`**："spec" 现在是贯穿始终的唯一用词（为了便于找到，它仍以"你可能知道这份文档叫 PRD"开场）。**`to-plan` 和 `to-issues` 合并为一个 `to-tickets` 技能，`to-issues` 被删除。**

  `to-tickets` 把一份计划、规格或对话拆成一组**工单**：每张都是曳光弹式的纵向切片，各自声明自己的**阻塞关联**。这一份产物按 `/setup-matt-pocock-skills` 配置的跟踪器不同有两种读法：**本地文件**（`tickets.md`）把阻塞关联写成文字，你手工从上往下做；**真实跟踪器**把它们写成原生阻塞链接，于是阻塞项全部完成的工单就进入前沿，多个代理可以同时开工。两种情况下阻塞关联都在工单里，介质只决定有没有东西据此并行调度。

  发布时，在跟踪器支持的场合，从父项到切片优先用跟踪器的**原生子 issue**，`Blocked by` 优先用**原生阻塞关联**，`## Parent` / `## Blocked by` 正文小节保留作后备。"What to build" 模板会指向 `/prototype` 代码所在的位置，而不是内联一段代码。

  `ask-matt` 的主流程现在按"想法，然后 `/to-spec`，然后 `/to-tickets`，然后 `/implement`"来路由，面向人的文档页在 `docs/engineering/to-spec.md` 和 `docs/engineering/to-tickets.md`。

- [#464](https://github.com/mattpocock/skills/pull/464) [`0557d57`](https://github.com/mattpocock/skills/commit/0557d57579d9b3d39839fdaf8d4a6542b17539ce) 感谢 [@mattpocock](https://github.com/mattpocock)! - 在文档里把 wayfinder 的定位定为**特定情形的入口**，而不是新的主入口流程：由拷问引导的"从想法到交付"链条仍是正门（把 wayfinder 立为默认主干是 v2 级别的动作，不是 1.1 该做的）。**`ask-matt`** 路由现在写明 wayfinder 的具体触发情形：全新项目，或一场会话装不下的超大功能构建；两个拷问正门（**`grill-me`**、**`grill-with-docs`**）在遇到一场会话装不下的工作时向_上_指路 wayfinder，让读者从自己实际出发的位置就能发现这个入口。

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)! - 升级并重新定位 **`wayfinder`**：用于规划超出单次代理会话容量的大块工作的技能。它从 `in-progress/` 移入 `engineering/`（插件条目、顶层和 Engineering 两个 README 的**用户调用**分组、位于 `docs/engineering/wayfinder.md` 的文档页、`ask-matt` 里的一条路线），以成熟技能的姿态落地。促成这一步的改名和重新定位：

  - **`decision-mapping` 改名为 `wayfinder`**，以 `/wayfinder` 调用。"Decision map"（决策地图）既像行话又不准确：实际上只有一种工单类型是决策。新定位改为在一个模糊的问题里绘制行进路线，给出一套连贯的引导词框架：**战争迷雾**（fog of war）、**前沿**（frontier）、**地图**（the map），而不是在旧词上再叠一个生造词。
  - **以目的地（destination）为引导词。**寻路做的是找到通往目的地的_路线_，不是一头扎进去施工。说出目的地是绘图的第一步：它定下范围、决定每张工单的形状，所以地图新增一个每场会话都用来定向的 `## Destination` 字段，分诊环节在任何工单出现之前先把它钉死。
  - **只做规划，不做实施。**地图产出的是**决策，不是交付物**；当"动工之前再没有什么需要决定"时，它就完成了。某项工作可以在自己的 Notes 里覆盖这一条。
  - **地图是索引，不是存储。**一个决策只存放在一个地方：它的工单里，所以地图只写要点和链接，从不复述内容；把一片迷雾升级为工单后，就把已升级的部分从迷雾里清掉，任何东西都不会同时留在两处。
  - **默认协作。**地图从本地 Markdown 文件搬到仓库的问题跟踪器上：一个 `wayfinder:map` issue，它的工单是它的子 issue，团队可以关注同一个共享 URL。会话以低分辨率加载地图，按需放大查看具体工单。wayfinder 仍不绑定跟踪器（GitHub、GitLab、本地 markdown 都行），靠 `docs/agents/issue-tracker.md` 里的指引切换，`setup-matt-pocock-skills` 会预置 "Wayfinding operations" 一节。
  - **认领靠指派，不靠标签。**一场会话通过把工单指派给驱动它的开发者来认领：被指派人_就是_认领标记，标签词汇因此可以只留给 `wayfinder:<type>`。
  - **原生阻塞。**阻塞关系优先用跟踪器的原生依赖关系，它能在跟踪器自己的界面里把前沿可视化呈现，人不用打开地图就能看到哪些工单可以领。GitHub 和 GitLab 模板写明了原生做法，并留有正文约定的后备方案。
  - **迷雾与范围外分开。**地图有两个名字直白的小节：`## Not yet specified`（范围内的迷雾，随前沿推进逐步升级为工单）和 `## Out of scope`（被判定超出目的地的工作，已关闭，永不升级），超出目的地的工作不再会被读成可领取的前沿。
  - **第四种工单类型 `task`。**留给阻塞某个决策的纯手动工作（开通访问权限、迁移数据、注册服务）：这是唯一"做事"而不是"做决定"的类型，它靠为决策解除阻塞来获得存在价值。
  - **HITL / AFK 工单分类。**每种工单类型要么是 **HITL**（human in the loop，人在回路：grilling、prototype），要么是 **AFK**（代理独立完成：research；task 两者皆可）。HITL 工单只能通过实时交流解决，所以"等人"直接由标签推出：一个自问自答的拷问代理，按定义已经破坏了 HITL。（这修复了学员报告的 `/wayfinder` 拷问_自己_而不是拷问用户的问题。）
  - **恢复"无迷雾提前退出"。**如果开场的广度优先拷问没有发现任何迷雾，说明这趟旅程小得一场会话就能装下：它会停下来问你想怎么继续，而不是构建一张没人需要的地图。

### Patch Changes

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把 **`tdd`** 重塑为纯参考型技能，并补上一个缺失的反模式。

  **纯参考。**红、绿、重构循环由模型早已掌握的引导词锚定，所以逐步的 Workflow 一节大多只是在复述这个循环。删掉 Workflow 和逐轮检查清单；把其中唯一值得长存的想法（纵向切片和曳光弹）并入反模式一节和一份简短的循环规则列表。引入 **seam**（接缝）作为"测试写在哪"的引导词：只在预先约定的接缝处测试，写任何测试之前先和用户确认接缝。还删掉了重构阶段：TDD 现在只有红和绿；重构属于评审阶段，所以重构规则和 `refactoring.md` 被移走（它的归属是 `code-review`）。

  **同义反复测试。**新增"同义反复测试"反模式：断言按代码同样的方式重新算一遍的测试，天生就会通过，提供的信心为零；它与已覆盖的"耦合实现"反模式是两回事。以同等地位加在相同的几处：Philosophy 里的一条原则（期望值必须来自独立的权威来源）、一道检查清单关卡，以及 `tests.md` 里一对 BAD/GOOD 示例。

- [`e00eadb`](https://github.com/mattpocock/skills/commit/e00eadb4bb32c3d5a631ead1a5ed5d6a7c5f74e2) 感谢 [@mattpocock](https://github.com/mattpocock)! - 扩展 **`triage`** 技能，让它能分诊外部拉取请求：把 PR 当作带代码的 issue，走同一套角色和状态机。PR 与 issue 在同一队列里流转（由每个仓库的设置开关控制），发现环节只浮出外部 PR，原来只针对 bug 的"复现"步骤泛化成一个"核实主张"步骤，冗余检查会把已实现的请求解决为 `wontfix`，不污染范围外知识库。`setup-matt-pocock-skills` 为 GitHub/GitLab 增加"把 PR 当作需求入口"的开关。

- [#472](https://github.com/mattpocock/skills/pull/472) [`d869d45`](https://github.com/mattpocock/skills/commit/d869d45afc32beab1c2d1350f8de5e81589512cd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 修复 **`wayfinder`** 硬编码问题跟踪器文档路径的问题，那破坏了整套技能依赖的间接引用机制。

  `to-issues`、`to-prd`、`triage` 从不写死路径：它们通过 `setup-matt-pocock-skills` 写进 `CLAUDE.md` / `AGENTS.md` 的 `### Issue tracker` 块来解析跟踪器，该块指向跟踪器文档的实际位置。wayfinder 却钉死了字面路径 `docs/agents/issue-tracker.md`，于是在把代理文档放在别处的仓库里，它会悄悄退回本地 markdown 跟踪器，哪怕那个仓库的 `CLAUDE.md` 明确写着用 GitHub issues。它现在通过同一个指引解析文档位置，并按名称读取其中的 "Wayfinding operations" 一节，让间接引用机制在整套技能里保持一致。

## 1.0.1

### Patch Changes

- [`d20ee26`](https://github.com/mattpocock/skills/commit/d20ee2684e2a9442698ac3c1e0f2c5b68c4cf296) 感谢 [@mattpocock](https://github.com/mattpocock)! - 让 **`teach`** 技能把复用放在第一位。课程现在用 `./assets/` 里可复用的**组件**搭建：样式表、测验小部件、模拟器、图表辅助件。复用是默认行为：代理在编写课程前先读 `./assets/`，用现有内容搭建，并把新增的可复用内容抽成组件，而不是内联进课程。

## 1.0.0

### Major Changes

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 新增 **`ask-matt`** 技能：一个用户调用的路由，根据你的情况指出该用哪个技能或流程。

  **破坏性变更：**`ask-matt` 对本仓库其他用户调用的技能做路由，所以它要求这些技能已安装。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 新增共享的设计类技能，并把现有技能改接到它们上面。

  - 新增 **`codebase-design`** 技能：深模块词汇（模块、接口、深度、接缝、适配器）和"把大量行为放进小接口之后"的原则。原先存放在 `improve-codebase-architecture/LANGUAGE.md` 里的论述现在搬到这里，做了泛化以便跨技能复用。
  - 新增 **`domain-modeling`** 技能：主动构建并打磨项目的领域模型，对照词汇表压力测试术语，并让 `CONTEXT.md` 和 ADR 保持最新。
  - `improve-codebase-architecture` 的架构词汇改从 `/codebase-design` 获取，领域模型改从 `/domain-modeling` 获取。
  - `tdd` 的接口设计指导改为依靠 `/codebase-design`：它内联的 `deep-modules.md` / `interface-design.md` 笔记被删除，改用共享技能。
  - `grill-with-docs` 现在通过 `/domain-modeling` 就地构建领域模型。

  **破坏性变更：**这些技能现在依赖新的 `codebase-design` / `domain-modeling` 技能，所以你也必须安装它们。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 移除 **`caveman`** 和 **`zoom-out`** 技能。

  - `caveman` 是我在测试的另一个技能的重复品，本来就没打算公开。
  - `zoom-out` 实际没人用，所以从仓库移除。

  **破坏性变更：**两个技能都已被移除。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 把 **`diagnose`** 技能改名为 **`diagnosing-bugs`**。

  **破坏性变更：**用 `/diagnosing-bugs` 调用它，旧的 `/diagnose` 名字已不存在。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 用 **`writing-great-skills`** 取代 **`write-a-skill`**。

  - 移除 `write-a-skill`。
  - 新增 `writing-great-skills`（附带它的 `GLOSSARY.md`）：一份关于如何写好、改好技能的参考，包含让技能可预测的词汇和原则，并把猎杀无实效语句（no-op，指对模型行为没有实际影响的语句）做到句子级。
  - 把 `grilling` 公开为模型调用技能：它是 `grill-me` 和 `grill-with-docs` 背后可复用的访谈循环。

  **破坏性变更：**`write-a-skill` 已被移除；改用 `writing-great-skills`。

### Minor Changes

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 新增 **`resolving-merge-conflicts`** 技能：解决进行中的 git 合并或变基冲突的循环。独立技能，不依赖其他技能。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 在全部文档里把技能分类从 **Commands / Skills** 改名为 **User-invoked / Model-invoked**，并新增 `docs/invocation.md` 定义这个划分：用户调用的技能只有你输入时才能触达，存在意义是编排；模型调用的技能还可以在任务匹配时被自动触达。用户调用的技能可以调用模型调用的技能，但绝不能调用另一个用户调用的技能。

### Patch Changes

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)! - 收紧 **`review`** 技能：快速失败的 ref 检查、规则单一来源、删掉无实效语句。
