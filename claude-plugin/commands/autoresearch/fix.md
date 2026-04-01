---
name: autoresearch:fix
description: 自主修复循环 —— 迭代修复错误直至归零。每次迭代一个修复，原子操作，失败自动回滚。
argument-hint: "[--target <cmd>] [--guard <cmd>] [--scope <glob>] [--category <type>] [--skip-lint] [--from-debug] [--iterations N]"
---

立即执行 —— 在读取协议之前不要犹豫，不要询问澄清问题。

## 参数解析（最先执行）

从 $ARGUMENTS 中提取以下内容 —— 用户可能在标志旁提供大量上下文。忽略散文，仅提取标志/配置：

- `--target <cmd>` 或 `Target:` —— 显式验证命令
- `--guard <cmd>` 或 `Guard:` —— 必须始终通过的安全命令
- `--scope <glob>` 或 `Scope:` —— 要修复的文件 glob
- `--category <type>` —— 仅修复：test、type、lint 或 build
- `--skip-lint` —— 跳过 lint 修复，专注于 tests/types/build
- `--from-debug` —— 从最近的调试会话读取发现结果
- `Iterations:` 或 `--iterations N` —— 有界模式整数（重要：恰好运行 N 次迭代后停止）

若找到 `Iterations: N` 或 `--iterations N`，设置 `max_iterations = N`，从 0 开始追踪 `current_iteration`，到达迭代 N 后打印最终摘要并停止。当错误数为 0 时也停止。

$ARGUMENTS 中剩余文本是额外上下文 —— 用于理解问题，但不视为标志。

## 执行

1. 读取修复工作流：`.claude/skills/autoresearch/references/fix-workflow.md`
2. 若缺少 target 和 scope —— 按 fix-workflow.md 使用 `AskUserQuestion` 批量提问
3. 执行 8 阶段修复循环：每次迭代一个修复，绝不压制错误，回归时自动回滚
4. 若有界：每次迭代后检查 `current_iteration < max_iterations`，若不满足则停止并打印摘要。

实时流式输出所有内容 —— 不要在后台运行。
