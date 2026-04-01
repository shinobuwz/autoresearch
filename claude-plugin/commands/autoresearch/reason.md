---
name: autoresearch:reason
description: 隔离式多智能体对抗性精炼 —— 通过反复轮次生成、批判、综合并盲判输出直至收敛。形成带决策依据的演化候选方案谱系。零外部依赖。
argument-hint: "[task/question] [--domain <domain>] [--mode convergent|creative|debate] [--judges N] [--iterations N] [--convergence N] [--chain debug|plan|fix|scenario|predict|ship|learn]"
---

立即执行 —— 在读取协议之前不要犹豫，不要询问澄清问题。

## 参数解析（最先执行）

从 $ARGUMENTS 中提取以下内容 —— 用户可能在标志旁提供大量上下文。忽略散文，仅提取标志/配置：

- `--domain <domain>` 或 `Domain:` —— 主题领域（software, product, security, research, content 等）
- `--mode <mode>` 或 `Mode:` —— convergent（默认）、creative、debate
- `--judges N` 或 `Judges:` —— 盲判法官数量（默认 3，深度 5，精深 7）
- `--iterations N` 或 `Iterations:` —— 有界模式：恰好运行 N 轮精炼后停止
- `--convergence N` 或 `Convergence:` —— 赢家重复 N 次时停止（默认：3）
- `--chain <targets>` 或 `Chain:` —— 收敛后链接的逗号分隔工具
- `--judge-personas <list>` —— 自定义法官角色覆盖
- `--no-synthesis` —— 跳过综合阶段，仅纯辩论
- `--temperature <value>` —— 生成温度提示

若找到 `Iterations: N` 或 `--iterations N`，设置 `max_iterations = N`，从 0 开始追踪 `current_iteration`，到达迭代 N 后打印最终摘要并停止。

所有不匹配标志的剩余文本即为任务/问题描述。

## 执行

1. 读取推理工作流：`.claude/skills/autoresearch/references/reason-workflow.md`
2. 若缺少 task、domain 或 mode —— 按 reason-workflow.md 使用 `AskUserQuestion` 批量提问
3. 执行多阶段推理工作流
4. 若有界：每次迭代后检查 `current_iteration < max_iterations`，若不满足则停止并打印摘要。
5. 若设置了 `--chain`，依次移交给每个链接命令

实时流式输出所有内容 —— 不要在后台运行。
