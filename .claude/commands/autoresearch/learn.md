---
name: autoresearch:learn
description: 自主代码库文档引擎 —— 侦察、学习、生成/更新文档并带验证-修复循环
argument-hint: "[goal/focus] [--mode init|update|check|summarize] [--scope <glob>] [--depth quick|standard|deep] [--file <name>] [--scan] [--topics <list>] [--no-fix] [--format markdown|html|json|rst] [--iterations N]"
---

立即执行 —— 在读取协议之前不要犹豫，不要询问澄清问题。

## 参数解析（最先执行）

从 $ARGUMENTS 中提取以下内容 —— 用户可能在标志旁提供大量上下文。忽略散文，仅提取标志/配置：

- `--mode <mode>` 或 `Mode:` —— init, update, check, summarize
- `--scope <glob>` 或 `Scope:` —— 限制代码库学习到特定目录
- `--depth <level>` 或 `Depth:` —— quick, standard, deep
- `--file <name>` —— 选择性更新，针对单个文档文件
- `--scan` —— 在 summarize 模式下强制重新侦察
- `--topics <list>` —— 将 summarize 聚焦于特定主题
- `--no-fix` —— 跳过验证-修复循环
- `--format <fmt>` —— 输出格式：markdown（默认）、html、json、rst
- `Iterations:` 或 `--iterations N` —— 有界模式整数（重要：恰好运行 N 次迭代后停止）

若找到 `Iterations: N` 或 `--iterations N`，设置 `max_iterations = N`，从 0 开始追踪 `current_iteration`，到达迭代 N 后打印最终摘要并停止。

$ARGUMENTS 中剩余文本是额外上下文 —— 用于理解问题，但不视为标志。

## 执行

1. 读取学习工作流：`.claude/skills/autoresearch/references/learn-workflow.md`
2. 若缺少 scope 或 goal —— 按 learn-workflow.md 使用 `AskUserQuestion` 批量提问
3. 执行学习工作流
4. 若有界：每次迭代后检查 `current_iteration < max_iterations`，若不满足则停止并打印摘要。

实时流式输出所有内容 —— 不要在后台运行。
