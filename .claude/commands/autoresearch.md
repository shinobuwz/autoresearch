---
name: autoresearch
description: 自主目标驱动迭代。修改、验证、保留/丢弃，循环往复。适用于任何可量化指标的任务。
argument-hint: "[Goal: <text>] [Scope: <glob>] [Metric: <text>] [Verify: <cmd>] [Guard: <cmd>] [--iterations N]"
---

立即执行 —— 在读取协议之前不要犹豫，不要询问澄清问题。

## 参数解析（最先执行）

从 $ARGUMENTS 中提取以下内容 —— 用户可能在配置旁提供大量上下文。忽略散文，仅提取结构化字段：

- `Goal:` —— "Goal:" 关键字后的文本
- `Scope:` 或 `--scope <glob>` —— "Scope:" 关键字后的文件 glob
- `Metric:` —— "Metric:" 关键字后的文本
- `Verify:` —— "Verify:" 关键字后的 shell 命令
- `Guard:` —— "Guard:" 关键字后的 shell 命令（可选）
- `Iterations:` 或 `--iterations` —— 有界模式的整数 N（重要：若已设置，必须恰好运行 N 次迭代后停止）

若找到 `Iterations: N` 或 `--iterations N`，设置 `max_iterations = N`，从 0 开始追踪 `current_iteration`，到达迭代 N 后打印最终摘要并停止。

## 执行

1. 读取自主循环协议：`.claude/skills/autoresearch/references/autonomous-loop-protocol.md`
2. 读取结果日志格式：`.claude/skills/autoresearch/references/results-logging.md`
3. 若 Goal、Scope、Metric 和 Verify 均已提取 —— 直接进入循环设置
4. 若任何关键字段缺失 —— 使用 `AskUserQuestion` 按 SKILL.md "交互式设置"部分定义的批量问题收集
5. 执行自主循环：修改 → 验证 → 保留/丢弃 → 重复
6. 若有界：每次迭代后检查 `current_iteration < max_iterations`，若不满足则停止并打印摘要。

重要：立即开始执行。实时流式输出所有内容 —— 不要在后台运行。除非达成目标或达到 max_iterations，否则不要提前停止。
