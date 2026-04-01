---
name: autoresearch:ship
description: 通用发布工作流 —— 通过结构化 8 阶段流程发布代码、内容、营销、销售、研究或任何内容
argument-hint: "[--dry-run] [--auto] [--force] [--rollback] [--monitor N] [--type <type>] [--target <path>] [--checklist-only] [--iterations N]"
---

立即执行 —— 在读取协议之前不要犹豫，不要询问澄清问题。

## 参数解析（最先执行）

从 $ARGUMENTS 中提取以下内容 —— 用户可能在标志旁提供大量上下文。忽略散文，仅提取标志/配置：

- `--dry-run` —— 验证所有内容但不实际发布
- `--auto` —— 无错误时自动批准
- `--force` —— 跳过非关键检查项（拦截项仍强制执行）
- `--rollback` —— 撤销上次发布操作
- `--monitor N` —— 发布后监控 N 分钟
- `--type <type>` —— 覆盖自动检测（code-pr, code-release, deployment, content 等）
- `--checklist-only` —— 仅生成检查清单
- `--target <path>` 或 `Target:` —— 要发布的内容（路径、PR、构件）
- `Iterations:` 或 `--iterations N` —— 有界准备迭代（重要：恰好运行 N 次准备迭代后发布）

若找到 `Iterations: N` 或 `--iterations N`，为准备循环设置 `max_iterations = N`。

$ARGUMENTS 中剩余文本是额外上下文 —— 用于理解发布内容，但不视为标志。

## 执行

1. 读取发布工作流：`.claude/skills/autoresearch/references/ship-workflow.md`
2. 若发布类型不明确 —— 按 ship-workflow.md 使用 `AskUserQuestion` 批量提问
3. 执行 8 阶段发布工作流

实时流式输出所有内容 —— 不要在后台运行。
