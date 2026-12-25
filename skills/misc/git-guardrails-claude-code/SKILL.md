---
name: git-guardrails-claude-code
description: 设置 Claude Code hook，在危险 git 命令（push、reset --hard、clean、branch -D 等）执行前拦截它们。当用户想阻止破坏性 git 操作、添加 git 安全 hook，或想在 Claude Code 里拦截 git push/reset 时使用。
---

# 设置 Git 防护栏

设置一个 PreToolUse hook（在工具调用前自动运行的钩子脚本），在 Claude 执行危险 git 命令之前拦截它们。

## 会被拦截的命令

- `git push`（所有变体，包括 `--force`）
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

被拦截时，Claude 会看到一条消息，告诉它没有权限执行这些命令。

## 步骤

### 1. 询问作用范围

问用户：只给**当前项目**安装（`.claude/settings.json`），还是给**所有项目**安装（`~/.claude/settings.json`）？

### 2. 复制 hook 脚本

自带的脚本在：[scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh)

按作用范围把它复制到目标位置：

- **项目级**：`.claude/hooks/block-dangerous-git.sh`
- **全局级**：`~/.claude/hooks/block-dangerous-git.sh`

用 `chmod +x` 给它加上可执行权限。

### 3. 把 hook 加进设置文件

在对应的设置文件里加入：

**项目级**（`.claude/settings.json`）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

**全局级**（`~/.claude/settings.json`）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

如果设置文件已经存在，把这个 hook 合并进已有的 `hooks.PreToolUse` 数组里。不要覆盖其他设置。

### 4. 询问是否要自定义

问用户要不要往拦截列表里增加或删除某些匹配模式。按需修改复制出来的脚本。

### 5. 验证

跑一个快速测试：

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <path-to-script>
```

脚本应该以退出码 2 结束，并向 stderr 打印一条 BLOCKED 消息。
