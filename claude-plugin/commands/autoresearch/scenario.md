---
name: autoresearch:scenario
description: 场景驱动的用例生成器 —— 通过自主迭代从种子场景探索情况、边缘案例和衍生场景。
argument-hint: "[scenario description] [--scope <glob>] [--depth shallow|standard|deep] [--domain <type>] [--format <type>] [--focus <area>] [--iterations N]"
---

立即执行 —— 在读取协议之前不要犹豫，不要询问澄清问题。

## 参数解析（最先执行）

从 $ARGUMENTS 中提取以下内容 —— 用户可能在标志旁提供大量上下文。忽略散文，仅提取标志/配置：

- `--domain <type>` 或 `Domain:` —— software, product, business, security, marketing
- `--depth <level>` 或 `Depth:` —— shallow（10 次迭代）、standard（25 次）、deep（50+）
- `--scope <glob>` 或 `Scope:` —— 文件 glob
- `--format <type>` —— use-cases, user-stories, test-scenarios, threat-scenarios
- `--focus <area>` —— edge-cases, failures, security, scale
- `Iterations:` 或 `--iterations N` —— 有界模式整数（重要：恰好运行 N 次迭代后停止）。覆盖深度预设。
- `Scenario:` —— "Scenario:" 关键字后的文本

所有不匹配标志的剩余文本即为场景描述。

若找到 `Iterations: N` 或 `--iterations N`，设置 `max_iterations = N`，追踪 `current_iteration`，到达 N 后停止。

## 执行

1. 读取场景工作流：`.claude/skills/autoresearch/references/scenario-workflow.md`
2. 若缺少场景或域 —— 按 scenario-workflow.md 使用 `AskUserQuestion` 自适应提问
3. 执行 7 阶段场景循环
4. 若有界：每次迭代后检查 `current_iteration < max_iterations`，若不满足则停止并打印摘要。

实时流式输出所有内容 —— 不要在后台运行。
