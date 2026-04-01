---
name: autoresearch:debug
description: 自主 Bug 猎手循环 —— 科学方法 + autoresearch 迭代。找出所有 Bug，而不仅仅是一个。
argument-hint: "[--fix] [--scope <glob>] [--symptom <text>] [--severity <level>] [--technique <name>] [--iterations N]"
---

立即执行 —— 在读取协议之前不要犹豫，不要询问澄清问题。

## 参数解析（最先执行）

从 $ARGUMENTS 中提取以下内容 —— 用户可能在标志旁提供大量上下文。忽略散文，仅提取标志/配置：

- `--fix` —— 若存在，找到 Bug 后自动切换到 /autoresearch:fix
- `--scope <glob>` 或 `Scope:` —— 要调查的文件 glob
- `--symptom "<text>"` 或 `Symptom:` —— 问题描述
- `--severity <level>` —— 最低报告严重级别（critical/high/medium/low）
- `--technique <name>` —— 强制使用特定调查技术（binary-search, differential, minimal-reproduction, trace, pattern-search, working-backwards, rubber-duck）
- `Iterations:` 或 `--iterations N` —— 有界模式整数（重要：恰好运行 N 次迭代后停止）

若找到 `Iterations: N` 或 `--iterations N`，设置 `max_iterations = N`，从 0 开始追踪 `current_iteration`，到达迭代 N 后打印最终摘要并停止。

$ARGUMENTS 中剩余文本是额外上下文 —— 用于理解问题，但不视为标志。

## 执行

1. 读取调试工作流：`.claude/skills/autoresearch/references/debug-workflow.md`
2. 若缺少 scope 或 symptom —— 按 debug-workflow.md 使用 `AskUserQuestion` 批量提问
3. 执行 7 阶段调试循环
4. 若有界：每次迭代后检查 `current_iteration < max_iterations`，若不满足则停止并打印摘要。

实时流式输出所有内容 —— 不要在后台运行。
