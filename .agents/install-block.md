# 标准安装块

一套安装说明，一种措辞。`README.md`、`.changeset/*` 和 `docs/` 下的每个页面都必须原样使用**本文件**的内容，不得另写一套。要改先改这里，再同步到各处。

## 托管安装优先

把能自动更新的安装方式放在最前。只有当某个代理工具没有这类安装方式时，才退回 skills.sh，并标注"手动更新"。只有当用户不用运行任何命令就能获得更新时，才可以把一条路线称为托管路线。一次性的启用配置写在对应安装命令旁边。永远不承诺"即时"更新。

Claude Code 从它的官方市场 `claude-plugins-official` 安装。其他每条托管路线都从本仓库自带的市场清单安装，即 `.claude-plugin/marketplace.json` 和 `plugin.json`。这些路线只在 `plugin.json` 里的 `version` 变化时才重新安装。Release 工作流会运行 `npm run version`，该命令从 `package.json` 复制版本号字段，所以 "chore: version skills" 这个 PR 合并后用户就能拿到新版本。

| 代理工具 | 路线 | 自动更新？ |
| ------------- | -------------------------------- | ---------------------------------------------------------------- |
| Claude Code   | `@claude-plugins-official`       | 会，默认开启 |
| Codex         | `@mattpocock` 市场               | 会，启动时更新，默认开启 |
| Copilot CLI   | `@mattpocock` 市场               | 会，需一次性设置 `autoUpdate: true` |
| VS Code       | Chat: Install Plugin From Source | 会，每天更新，默认开启 |
| Gemini CLI    | `gemini skills install`（复制文件） | 不会。Gemini 扩展需要扁平的 `skills/<name>/` 目录布局 |
| 其他所有工具 | skills.sh                        | 不会。运行 `npx skills update`，新技能要重新运行 `add` |

来源（2026-10-08）：Codex `core-plugins/src/manager.rs`；Copilot [cli-config-dir-reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference)；VS Code `pluginAutoUpdate.ts`；Gemini `skillLoader.ts`。

还没有人用 Auggie、Droid、Qwen、Goose 对本仓库做过实测，所以在有人实测之前，它们继续走 skills.sh。

## Claude Code

<canonical-block name="claude-code">

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认自动更新。

</canonical-block>

## Codex

<canonical-block name="codex">

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</canonical-block>

## GitHub Copilot（CLI 和 VS Code）

用市场方式安装，不要用 `copilot plugin install mattpocock/skills`。Copilot 已废弃从仓库直接安装的方式，而且直接安装无法自动更新。`extraKnownMarketplaces` 条目遵循官方文档的格式，但还没有人实际运行过。

<canonical-block name="copilot">

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后一次性把下面的内容加进 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 里运行 **Chat: Install Plugin From Source**，输入 `https://github.com/mattpocock/skills`。它每天自动更新。

</canonical-block>

## Gemini CLI

Gemini 不读取 `.claude-plugin`，而且 `--path` 一次只接受一个分类目录。每个正式发布目录各装一次，得到的正好是完整的正式发布技能集（27 个技能，2026-10-07 验证）。

<canonical-block name="gemini">

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

更新时重新运行这两条命令。

</canonical-block>

## 其他所有代理工具，或需要可编辑文件（skills.sh）

`-a` 参数用于预选代理工具。注释里列出的每个代理工具都在 2026-10-07 实测过。优先用 skills.sh，而不是各代理工具自己的仓库安装器（例如 `amp skill add` 或 `pi install git:…`），因为那些安装器会把 `misc/` 和 `in-progress/` 也一起装进来。`npx skills update` 会跳过 `add` 之后上游新增的技能，所以这个安装块告诉用户要重新运行 `add`。

<canonical-block name="other-agents">

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

安装器询问要装哪些技能时，记得包含 `setup-matt-pocock-skills`。更新时运行 `npx skills@latest update`；要拿到新增的技能，重新运行 `add`。

</canonical-block>

凡是单独提到某一个技能的地方，用单技能安装格式。`docs/` 下的页面不使用这个安装块，因为 ai-hero 站点会在页面正文上方渲染安装组件。见 [writing-docs.md](./writing-docs.md)。

<canonical-block name="skills-sh-one-skill">

```bash
npx skills@latest add mattpocock/skills --skill=<name>
```

```bash
npx skills@latest update <name>
```

</canonical-block>

`skills@latest` 是所有地方统一使用的固定写法。

## 两种路线互斥

插件是托管的只读技能包，你订阅使用。skills.sh 写出的文件归你所有、由你编辑。两种方式同时安装会让每个技能装出两份：所以永远告诉用户"只选一种"。
