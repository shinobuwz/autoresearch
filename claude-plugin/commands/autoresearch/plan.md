---
name: autoresearch:plan
description: 交互式向导，从目标构建 Scope、Metric、Direction 和 Verify 配置
argument-hint: "[goal description]"
---

立即执行 —— 在读取协议之前不要犹豫，不要询问澄清问题。

## 参数解析（最先执行）

从 $ARGUMENTS 中提取目标。用户可能提供大量上下文 —— 将整段文本视为目标上下文。寻找 `Goal:` 关键字；若不存在，则整个 $ARGUMENTS 文本即为目标。

## 执行

1. 读取规划工作流：`.claude/skills/autoresearch/references/plan-workflow.md`
2. 执行 7 步规划向导

实时流式输出所有内容 —— 不要在后台运行。
