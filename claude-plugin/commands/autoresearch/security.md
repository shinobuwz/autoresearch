---
name: autoresearch:security
description: 自主安全审计 —— STRIDE 威胁建模 + OWASP Top 10 + 4 个对抗性角色红队测试
argument-hint: "[--diff] [--fix] [--fail-on <severity>] [--scope <glob>] [--depth <level>] [--iterations N]"
---

立即执行 —— 在读取协议之前不要犹豫，不要询问澄清问题。

## 参数解析（最先执行）

从 $ARGUMENTS 中提取以下内容 —— 用户可能在标志旁提供大量上下文。忽略散文，仅提取标志/配置：

- `--diff` —— 仅审计自上次审计以来变更的文件
- `--fix` —— 自动修复已确认的 Critical/High 发现
- `--fail-on <severity>` —— CI/CD 门控时以非零退出（critical/high/medium）
- `--scope <glob>` 或 `Scope:` —— 要审计的文件 glob
- `--depth <level>` 或 `Depth:` —— shallow（5 次迭代）、standard（15 次）、deep（30+）
- `Focus:` —— 重点关注的特定区域（如"身份验证和授权"）
- `Iterations:` 或 `--iterations N` —— 有界模式整数（重要：恰好运行 N 次迭代后停止）

若找到 `Iterations: N` 或 `--iterations N`，设置 `max_iterations = N`，从 0 开始追踪 `current_iteration`，到达迭代 N 后打印最终摘要并停止。

$ARGUMENTS 中剩余文本是额外上下文 —— 用于理解范围，但不视为标志。

## 执行

1. 读取安全工作流：`.claude/skills/autoresearch/references/security-workflow.md`
2. 若缺少 scope —— 按 security-workflow.md 使用 `AskUserQuestion` 批量提问
3. 执行 7 步安全审计
4. 若有界：每次迭代后检查 `current_iteration < max_iterations`，若不满足则停止并打印摘要。

实时流式输出所有内容 —— 不要在后台运行。
