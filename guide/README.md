<div align="center">

# Autoresearch 使用指南

**作者：[Udit Goenka](https://udit.co)**

[![Version](https://img.shields.io/badge/version-1.9.0-blue.svg)](https://github.com/uditgoenka/autoresearch/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

掌握自主迭代所需的一切——从首次运行到高级多命令链。每篇指南均独立成册，包含示例、参数、命令链和使用技巧。

---

## 快速开始

```bash
/plugin marketplace add uditgoenka/autoresearch
/plugin install autoresearch@autoresearch
/autoresearch
```

---

## 指南目录

| 指南 | 说明 |
|-------|-------------|
| [快速入门](getting-started.md) | 安装、首次运行、核心概念、7 大原则 |
| [/autoresearch](autoresearch.md) | 核心自主循环——修改、验证、保留/丢弃、重复 |
| [/autoresearch:plan](autoresearch-plan.md) | 交互式向导——目标 → 范围、指标、方向、验证 |
| [/autoresearch:debug](autoresearch-debug.md) | 使用科学方法进行自主 Bug 排查 |
| [/autoresearch:fix](autoresearch-fix.md) | 自主错误修复——测试、类型、Lint、构建 |
| [/autoresearch:security](autoresearch-security.md) | STRIDE + OWASP + 红队安全审计 |
| [/autoresearch:ship](autoresearch-ship.md) | 通用发布工作流——9 种发布类型 |
| [/autoresearch:scenario](autoresearch-scenario.md) | 场景探索——12 个维度、5 个领域 |
| [/autoresearch:predict](autoresearch-predict.md) | 多角色群体预测——行动前专家辩论 |
| [/autoresearch:learn](autoresearch-learn.md) | 自主文档引擎——扫描、学习、生成、验证、修复 |
| [/autoresearch:reason](autoresearch-reason.md) | 对抗性精炼——盲评法裁判收敛，适用于主观决策 |
| [命令链与组合](chains-and-combinations.md) | 多命令流水线与链式模式 |
| [按领域分类的示例](examples-by-domain.md) | 真实场景示例：软件、销售、营销、DevOps、ML、HR |
| [高级模式](advanced-patterns.md) | Guard、MCP 服务器、CI/CD、自定义脚本、FAQ |
| **[场景指南](scenario/)** | **11 个真实场景演练——聊天、SaaS、CI/CD、医疗、金融、IoT 等** |

---

## 快速决策指南

| 我想要… | 使用 |
|--------------|-----|
| 提升测试覆盖率 / 减小包体积 / 任何可量化指标 | `/autoresearch`（加上 `Iterations: N` 可限制运行次数） |
| 不知道用哪个指标 | `/autoresearch:plan` |
| 运行安全审计 | `/autoresearch:security` |
| 提交 PR / 部署 / 发布版本 | `/autoresearch:ship` |
| 优化的同时不破坏现有测试 | 添加 `Guard: npm test` |
| 排查代码库中的所有 Bug | `/autoresearch:debug`（加上 `Iterations: 20` 可限制运行次数） |
| 修复所有错误（测试、类型、Lint） | `/autoresearch:fix` |
| 调试后自动修复 | `/autoresearch:debug --fix` |
| 检查是否已准备好发布 | `/autoresearch:ship --checklist-only` |
| 探索某功能的边界情况 | `/autoresearch:scenario` |
| 生成测试场景 | `/autoresearch:scenario --domain software --format test-scenarios` |
| 对用户路径进行压力测试 | `/autoresearch:scenario --depth deep` |
| 开始前征询专家意见 | `/autoresearch:predict` |
| 从多角度分析问题 | `/autoresearch:predict --chain debug` |
| 为新代码库生成文档 | `/autoresearch:learn --mode init` |
| 变更后更新现有文档 | `/autoresearch:learn --mode update` |
| 检查文档是否过时或损坏 | `/autoresearch:learn --mode check` |
| 快速了解代码库概况 | `/autoresearch:learn --mode summarize` |
| 就架构决策展开辩论 | `/autoresearch:reason --domain software` |
| 对提案进行对抗性精炼 | `/autoresearch:reason --domain business --iterations 8` |
| 收敛后再经专家验证 | `/autoresearch:reason --chain predict` |
| 纯粹的 A vs B 竞争（不做综合） | `/autoresearch:reason --mode debate` |

---

<div align="center">

**作者：[Udit Goenka](https://udit.co)** | [GitHub](https://github.com/uditgoenka/autoresearch) | [关注 @iuditg](https://x.com/iuditg)

</div>
