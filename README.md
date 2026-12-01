# Coordinator

Coordinator 是一个 Claude Code 技能，用来协调多个子 Agent 在同一个 Git 项目里并行开发。用 `/coordinator` 发起任务后，Claude 会拆分工作、为每个子任务建立独立分支和工作树，再验收并合回当前分支。

## 安装

先准备好 Claude Code、Git 和 Bash，然后在终端运行：

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/xiaofu2000/coordinator.git "$HOME/.claude/skills/coordinator"
```

安装到这个目录后，本机各项目的 Claude Code 会话都能使用该技能。目录规则见 [Claude Code 技能文档](https://code.claude.com/docs/en/skills#choose-where-skills-load)。

## 使用

1. 在要修改的 Git 项目里启动 `claude`。确保项目已有至少一个提交，且当前工作树干净。
2. 在 Claude Code 中输入 `/coordinator`，后面写上目标、范围和验收要求。例如：

   ```text
   /coordinator 给 CLI 增加配置校验，并补上对应测试和使用示例。合并后运行全量测试。
   ```

Claude 会按文件和依赖关系拆分任务，最多同时派出 4 个子 Agent。简单或耦合紧密的任务可以由 Claude 直接完成。

每个子任务交付一个提交。Claude 按依赖顺序执行变基和快进合并，让当前分支保持线性历史。合并后会清理已合入的临时分支和工作树，并运行项目检查。推送和创建 Pull Request 需要你明确要求。

## 工作树脚本

日常使用只需 `/coordinator`。需要手动管理工作树时，可以在目标 Git 项目里调用 [`scripts/coord-worktrees`](scripts/coord-worktrees)：

```bash
CW="$HOME/.claude/skills/coordinator/scripts/coord-worktrees"
"$CW" list
```

| 命令 | 用途 |
| --- | --- |
| `create <任务> <子任务>... [--base <提交>]` | 从指定提交创建子分支和工作树，默认以 `HEAD` 为起点。 |
| `check <任务> --base <提交>` | 检查子任务的提交数和工作树状态。 |
| `squash <任务> <子任务> --base <提交> -m <说明>` | 将子任务的多次提交压缩为一次。也可以用 `-F <文件>` 读取提交说明。 |
| `land <任务> <子任务>` | 将子任务变基到当前分支后快进合入。 |
| `cleanup <任务>` | 清理已合入的子分支及其工作树。 |
| `list [任务]` | 列出工作树和对应的任务分支。 |

子分支命名为 `coord/<任务>-<子任务>`，工作树位于目标项目的 `.claude/worktrees/` 下。完整协调流程见 [`SKILL.md`](SKILL.md)。
