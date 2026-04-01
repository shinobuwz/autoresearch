---
name: autoresearch:predict
description: 多角色群体预测 —— 使用基于文件的知识表示从多个专家视角预分析代码。零外部依赖。
argument-hint: "[goal/focus] [--scope <glob>] [--chain debug|security|fix|ship|scenario] [--depth shallow|standard|deep] [--personas N] [--rounds N] [--adversarial] [--budget <N>] [--fail-on <severity>] [--iterations N]"
---

立即执行 —— 在读取协议之前不要犹豫，不要询问澄清问题。

## 参数解析（最先执行）

从 $ARGUMENTS 中提取以下内容 —— 用户可能在标志旁提供大量上下文。忽略散文，仅提取标志/配置：

- `--scope <glob>` 或 `Scope:` —— 要分析的文件 glob
- `--chain <targets>` 或 `Chain:` —— 逗号分隔：debug,security,fix,ship,scenario
- `--depth <level>` 或 `Depth:` —— shallow（3 角色，1 轮）、standard（5,2）、deep（8,3）
- `--personas N` —— 角色数量（3-8）
- `--rounds N` —— 辩论轮数（1-3）
- `--adversarial` —— 使用红队角色
- `--budget <N>` —— 所有角色的最大发现总数（默认：40）
- `--fail-on <severity>` —— CI/CD 门控
- `--incremental` —— 复用现有知识文件，仅更新变更文件
- `--goal <text>` 或 `Goal:` —— 分析重点
- `Iterations:` 或 `--iterations N` —— 有界模式整数（重要：恰好运行 N 次迭代后停止）

若找到 `Iterations: N` 或 `--iterations N`，设置 `max_iterations = N`，从 0 开始追踪 `current_iteration`，到达迭代 N 后打印最终摘要并停止。

所有不匹配标志的剩余文本即为目标/重点描述。

## 执行

1. 读取预测工作流：`.claude/skills/autoresearch/references/predict-workflow.md`
2. 若缺少 scope 或 goal —— 按 predict-workflow.md 使用 `AskUserQuestion` 批量提问
3. 执行 8 阶段预测工作流
4. 若有界：每次迭代后检查 `current_iteration < max_iterations`，若不满足则停止并打印摘要。
5. 若设置了 `--chain`，依次移交给每个链接命令

实时流式输出所有内容 —— 不要在后台运行。
