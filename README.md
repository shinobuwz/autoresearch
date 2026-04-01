<div align="center">

# Claude Autoresearch

**将 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 打造成永不停歇的改进引擎。**

基于 [Karpathy 的 autoresearch](https://github.com/karpathy/autoresearch) — 约束 + 机械化指标 + 自主迭代 = 持续增益。

[![Claude Code Skill](https://img.shields.io/badge/Claude_Code-Skill-blue?logo=anthropic&logoColor=white)](https://docs.anthropic.com/en/docs/claude-code)
[![Version](https://img.shields.io/badge/version-1.9.0-blue.svg)](https://github.com/uditgoenka/autoresearch/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[![Based on](https://img.shields.io/badge/Based_on-Karpathy's_Autoresearch-orange)](https://github.com/karpathy/autoresearch)
[![Follow @iuditg](https://img.shields.io/badge/Follow-@iuditg-000000?style=flat&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=iuditg)
[![Support](https://img.shields.io/badge/Support-PayPal-00457C?style=flat&logo=paypal&logoColor=white)](https://paypal.me/uditgoenka)

<br>

*"设定目标 → Claude 运行循环 → 你醒来看结果"*

*你不需要 AGI。你只需要一个目标、一个指标，以及一个永不停止的循环。*

<br>

[工作原理](#工作原理) · [命令列表](#命令列表) · [快速上手](#快速上手) · [指南](guide/) · [常见问题](#常见问题)

</div>

---

## 为何存在

[Karpathy 的 autoresearch](https://github.com/karpathy/autoresearch) 证明了一个 630 行的 Python 脚本能够在一夜之间自主改进 ML 模型——**每晚 100 次实验**——通过遵循简单原则：单一指标、约束范围、快速验证、自动回滚、git 作为记忆。

**Claude Autoresearch 将这些原则推广到任意领域。** 不仅限于 ML——代码、内容、营销、销售、HR、DevOps，或任何能用数字衡量的事物。

---

## 工作原理

```
循环（永远 或 N 次）：
  1. 审查当前状态 + git 历史 + 结果日志
  2. 选择下一个改动（基于成功经验、失败教训、未尝试方向）
  3. 做出一个专注的改动
  4. Git 提交（在验证之前）
  5. 运行机械化验证（测试、基准测试、评分）
  6. 如有改进 → 保留。如果变差 → git revert。如果崩溃 → 修复或跳过。
  7. 记录结果
  8. 重复。永不停止，直到你中断（或完成 N 次迭代）。
```

每一次改进都会叠加。每一次失败都会自动回滚。进度以 TSV 格式记录。

### 准备阶段

在循环开始前，Claude 执行一次性准备工作：

1. **读取上下文** — 读取所有范围内的文件
2. **定义目标** — 提取或询问机械化指标
3. **定义范围** — 哪些文件可修改，哪些只读
4. **建立基准** — 在当前状态下运行验证（第 #0 次迭代）
5. **确认并启动** — 展示配置，然后开始循环

### 8 条核心规则

| # | 规则 |
|---|------|
| 1 | **循环直到完成** — 无界限：永远。有界限：N 次后总结 |
| 2 | **先读后写** — 修改前先理解完整上下文 |
| 3 | **每次迭代只做一个改动** — 原子性改动。如果出错，你知道原因 |
| 4 | **仅用机械化验证** — 不能主观判断"看起来不错"。使用指标 |
| 5 | **自动回滚** — 失败的改动立即回滚 |
| 6 | **简洁优先** — 结果相同 + 代码更少 = 保留 |
| 7 | **Git 是记忆** — 实验以 `experiment:` 前缀提交，`git revert` 保留失败实验的历史，智能体在每次迭代前必须读取 `git log` + `git diff` |
| 8 | **卡住时深入思考** — 重新阅读、组合接近成功的尝试、尝试激进的变化 |

---

## 命令列表

| 命令 | 功能说明 |
|---------|--------------|
| `/autoresearch` | 运行自主迭代循环（无限制） |
| `Iterations: N` | 添加到内联配置，精确运行 N 次迭代后停止 |
| `/autoresearch:plan` | 交互式向导：目标 → 范围、指标、验证配置 |
| `/autoresearch:security` | 自主 STRIDE + OWASP + 红队安全审计 |
| `/autoresearch:ship` | 通用发布工作流（代码、内容、营销、销售、研究、设计） |
| `/autoresearch:debug` | 自主 Bug 猎杀循环 — 科学方法 + 迭代调查 |
| `/autoresearch:fix` | 自主修复循环 — 迭代修复错误直到归零 |
| `/autoresearch:scenario` | 场景驱动用例生成器 — 探索情境、边缘案例、衍生场景 |
| `/autoresearch:predict` | 多角色预测 | 从 5 位专家视角预分析代码再行动 |
| `/autoresearch:learn` | 自主文档引擎 — 探索代码库、生成/更新文档、验证、修复循环 |
| `/autoresearch:reason` | 对抗性精炼 — 盲评裁判团通过隔离多智能体辩论收敛主观内容 |
| `Guard: <command>` | 可选安全网 — 必须通过才能保留改动 |

**所有命令在无参数调用时均使用 `AskUserQuestion` 进行交互式设置。** 只需输入命令——Claude 会逐步询问你的需求，并基于你的代码库给出智能默认值。高级用户可以通过内联标志跳过向导。

### 快速决策指南

| 我想要… | 使用 |
|--------------|-----|
| 提升测试覆盖率 / 缩减包体积 / 任意指标 | `/autoresearch`（添加 `Iterations: N` 进行有界运行） |
| 不知道该用什么指标 | `/autoresearch:plan` |
| 运行安全审计 | `/autoresearch:security` |
| 发布 PR / 部署 / 版本发布 | `/autoresearch:ship` |
| 在不破坏现有测试的前提下优化 | 添加 `Guard: npm test` |
| 猎杀代码库中的所有 Bug | `/autoresearch:debug`（添加 `Iterations: 20` 进行有界运行） |
| 修复所有错误（测试、类型、lint） | `/autoresearch:fix` |
| 先调试再自动修复 | `/autoresearch:debug --fix` |
| 检查某项功能是否已准备好发布 | `/autoresearch:ship --checklist-only` |
| 探索某功能的边缘案例 | `/autoresearch:scenario` |
| 生成测试场景 | `/autoresearch:scenario --domain software --format test-scenarios` |
| 对用户旅程进行压力测试 | `/autoresearch:scenario --depth deep` |
| 行动前希望听取专家意见 | `/autoresearch:predict` |
| 从多个角度分析 | `/autoresearch:predict --chain debug` |
| 为新代码库生成文档 | `/autoresearch:learn --mode init` |
| 修改后更新现有文档 | `/autoresearch:learn --mode update` |
| 检查文档是否已过时 | `/autoresearch:learn --mode check` |
| 辩论架构决策 | `/autoresearch:reason --domain software` |
| 对提案或方案进行对抗性精炼 | `/autoresearch:reason --domain business` |
| 收敛至最佳设计后验证 | `/autoresearch:reason --chain predict` |

---

## 快速上手

### 1. 安装

**方式 A — 插件安装（推荐）：**

在 Claude Code 中运行：
```
/plugin marketplace add uditgoenka/autoresearch
/plugin install autoresearch@autoresearch
```

完成。重启 Claude Code 后所有 10 个命令即可使用。

> **注意：** 安装后请开启新的 Claude Code 会话。引用文件在安装所在的同一会话中无法解析——这是 Claude Code 平台的限制。

**更新（无需重新安装）：**
```
/plugin update autoresearch
```

此命令拉取最新版本。运行 `/reload-plugins` 以激活。无需卸载或重新克隆。

**方式 B — 手动复制：**
```bash
git clone https://github.com/uditgoenka/autoresearch.git

# 将 skill 和子命令复制到你的项目
cp -r autoresearch/claude-plugin/skills/autoresearch .claude/skills/autoresearch
cp -r autoresearch/claude-plugin/commands/autoresearch .claude/commands/autoresearch
cp autoresearch/claude-plugin/commands/autoresearch.md .claude/commands/autoresearch.md
```

或全局安装：
```bash
cp -r autoresearch/claude-plugin/skills/autoresearch ~/.claude/skills/autoresearch
cp -r autoresearch/claude-plugin/commands/autoresearch ~/.claude/commands/autoresearch
cp autoresearch/claude-plugin/commands/autoresearch.md ~/.claude/commands/autoresearch.md
```

> **注意：** 子命令（`/autoresearch:ship`、`/autoresearch:plan`、`/autoresearch:security`）需要 `commands/` 目录才能正常工作。

### 2. 运行

```
/autoresearch
Goal: Increase test coverage from 72% to 90%
Scope: src/**/*.test.ts, src/**/*.ts
Metric: coverage % (higher is better)
Verify: npm test -- --coverage | grep "All files"
```

### 3. 离开去做别的

Claude 读取所有文件，建立基准，然后开始迭代——每次一个改动。保留改进，自动回滚失败，记录一切。**永不停止，直到你中断**（或完成 N 次迭代）。

---

## /autoresearch:plan — 目标 → 配置向导

最难的部分不是循环本身——而是正确定义范围、指标和验证命令。`/autoresearch:plan` 将你的自然语言目标转换为经过验证、可直接执行的配置。

```
/autoresearch:plan
Goal: Make the API respond faster
```

向导引导你完成 5 个步骤：捕获目标 → 定义范围 → 定义指标 → 定义方向 → 验证命令（空跑）。每个关卡都是机械化的——范围必须能解析为文件，指标必须输出数字，验证必须通过空跑。

---

## /autoresearch:security — 自主安全审计

使用 STRIDE 威胁建模、OWASP Top 10 扫描以及 4 个敌对角色的红队对抗分析进行只读安全审计。

```
/autoresearch:security
Iterations: 10
```

**功能说明：** 代码库侦察 → 资产清单 → 信任边界 → STRIDE 威胁模型 → 攻击面映射 → 自主测试循环 → 结构化报告。

每个发现都需要**代码证据**（文件:行号 + 攻击场景）。没有理论上的空谈。

| 标志 | 用途 |
|------|---------|
| `--diff` | 仅审计自上次审计以来变更的文件 |
| `--fix` | 自动修复已确认的严重/高危发现 |
| `--fail-on <severity>` | 用于 CI/CD 门控的非零退出 |

**输出：** 在 `security/{date}-{slug}/` 目录下创建 7 个结构化报告文件。

---

## /autoresearch:ship — 通用发布工作流

通过 8 个阶段发布任何内容：**识别 → 清点 → 检查清单 → 准备 → 空跑 → 发布 → 验证 → 记录。**

```
/autoresearch:ship --auto
```

自动检测你要发布的内容类型（代码 PR、部署、博客文章、邮件营销活动、销售演示、研究论文、设计资产），并生成特定领域的检查清单——每项均可机械化验证。

| 标志 | 用途 |
|------|---------|
| `--dry-run` | 验证一切但不实际发布 |
| `--auto` | 检查清单通过则自动批准 |
| `--force` | 跳过非关键项（拦截项仍然强制执行） |
| `--rollback` | 撤销上次发布操作 |
| `--monitor N` | 发布后监控 N 分钟 |
| `--type <type>` | 覆盖自动检测 |
| `--checklist-only` | 仅检查就绪状态 |

**支持 9 种类型：** code-pr、code-release、deployment、content、marketing-email、marketing-campaign、sales、research、design。

---

## /autoresearch:debug — 自主 Bug 猎手（v1.3.0）

科学方法与 autoresearch 循环的结合。不止步于一个 Bug——使用可证伪的假设、基于证据的调查和 7 种调查技术迭代猎杀所有 Bug。

```
/autoresearch:debug
Scope: src/api/**/*.ts
Symptom: API returns 500 on POST /users
Iterations: 20
```

**工作方式：** 收集症状 → 侦察（映射错误表面）→ 假设（具体、可测试）→ 测试（每次迭代一个实验）→ 分类（已确认/已证伪/不确定）→ 记录 → 重复。

每个发现都需要**代码证据**（文件:行号 + 复现步骤）。每个被证伪的假设都会记录——同样有价值。使用 7 种技术：二分查找、差异调试、最小复现、跟踪执行、模式搜索、逆向推导、橡皮鸭调试。

| 标志 | 用途 |
|------|---------|
| `--fix` | 猎杀完成后自动切换到 `/autoresearch:fix` |
| `--scope <glob>` | 限制调查范围 |
| `--symptom "<text>"` | 预填症状 |
| `--severity <level>` | 报告的最低严重性级别 |

---

## /autoresearch:fix — 自主错误清除器（v1.3.0）

接管损坏状态并迭代修复，直到一切通过。每次迭代只做一个修复。原子性、已提交、已验证、失败时自动回滚。

```
/autoresearch:fix
```

**工作方式：** 自动检测损坏内容（测试、类型、lint、构建）→ 优先级排序（拦截项优先）→ 修复一个问题 → 提交 → 验证错误数减少 → 守卫检查（无回归）→ 保留/回滚 → 重复直到错误归零。

**错误计数降至零时自动停止**——即使在无界模式下。

| 标志 | 用途 |
|------|---------|
| `--target <command>` | 显式验证命令 |
| `--guard <command>` | 必须始终通过的安全命令 |
| `--category <type>` | 只修复特定类型（test、type、lint、build） |
| `--from-debug` | 从最新调试会话读取发现 |

**链式使用：** 运行 `/autoresearch:debug`（`Iterations: 15`），然后运行 `/autoresearch:fix --from-debug`（`Iterations: 30`）

---

## /autoresearch:learn — 自主文档引擎

探索代码库 → 生成文档 → 验证 → 修复 → 重复。4 种模式：init（从头创建）、update（刷新现有）、check（只读健康报告）、summarize（快速概览）。

```
/autoresearch:learn --mode init --depth deep
```

动态文档发现（扫描 `docs/*.md`）、项目类型检测、验证-修复循环（最多 3 次重试）、规模感知探索、用于更新的 git-diff 范围、使用 `--file` 进行选择性单文档更新。自动生成 Mermaid 架构图、条件文档（API 参考、测试指南、配置指南、变更日志）、文档间交叉引用链接以及依赖文档。支持 `--format` 以输出替代格式。

---

## /autoresearch:predict — 多角色预测（v1.7.0）

在你调试、修复或发布之前——用 2 分钟获取 5 位专家的视角。

`/autoresearch:predict` 模拟一支专家团队（架构师、安全分析师、性能工程师、可靠性工程师、魔鬼代言人），他们独立分析你的代码、辩论发现并达成共识。可将输出直接链接到任何其他命令：

- `/autoresearch:predict --chain debug` — 调试前预先排列假设优先级
- `/autoresearch:predict --chain security` — 多角色红队分析
- `/autoresearch:predict --chain scenario,debug,fix` — 完整质量流水线

---

## /autoresearch:reason — 对抗性精炼（v1.9.0）

将 autoresearch 扩展到**主观领域**——在没有客观指标的情况下使用。盲评裁判团本身就是适应度函数——它是架构决策、产品战略、内容质量和设计辩论的 val_bpb。

```
/autoresearch:reason
Task: Should we use event sourcing for our order management system?
Domain: software
Iterations: 8
```

**工作方式：** 生成-A → 批评者攻击（稻草人）→ 作者-B 回应 → 合成器融合 → 盲评裁判团（随机化标签）选出胜者 → 胜者成为新的 A → 重复直到收敛。

**关键不变量：** 每个智能体都是冷启动的全新调用——无共享会话，无历史泄漏。裁判从不看到 A/B/AB 标签，只看到 X/Y/Z。

| 标志 | 用途 |
|------|---------|
| `--iterations N` | 有界模式——精确运行 N 轮 |
| `--judges N` | 裁判数量（3-7，优先奇数） |
| `--convergence N` | 连续获胜次数以收敛（默认：3） |
| `--mode <mode>` | convergent（默认）、creative、debate |
| `--domain <type>` | software、product、business、security、research、content |
| `--chain <targets>` | 将收敛输出链接到任意 autoresearch 命令 |

**链式模式：** `reason → predict`（收敛后压力测试）、`reason → plan,fix`（收敛后实施）、`reason → scenario`（收敛后探索边缘案例）。

**输出：** 在 `reason/{date}-{slug}/` 目录下创建 lineage.md、candidates.md、judge-transcripts.md、reason-results.tsv、handoff.json。

---

## /autoresearch:scenario — 场景探索器（v1.6.0）

自主场景探索引擎。以一个种子场景为起点，跨 12 个维度迭代生成情境——正常路径、错误、边缘案例、滥用、规模、并发、时序、数据变化、权限、集成、恢复和状态转换。

```
/autoresearch:scenario
Scenario: User attempts to checkout with multiple payment methods
Iterations: 25
```

**工作方式：** 种子分析 → 分解为 12 个维度 → 每次迭代生成一个情境 → 分类（新/变体/重复）→ 扩展边缘案例 → 记录 → 重复直到所有维度探索完毕。

自适应设置：根据你提供的上下文量提出 4-8 个问题。只需输入 `/autoresearch:scenario` 不带任何参数，它会引导你完成一切。

| 标志 | 用途 |
|------|---------|
| `--domain <type>` | 领域：software、product、business、security、marketing |
| `--depth <level>` | 深度：shallow（10）、standard（25）、deep（50+） |
| `--format <type>` | 输出：use-cases、user-stories、test-scenarios、threat-scenarios |
| `--focus <area>` | 优先关注：edge-cases、failures、security、scale |
| `--scope <glob>` | 限制到特定文件/功能 |

**支持 5 个领域**，具有定制化的维度优先级和输出格式。**可链接** `/autoresearch:debug` 猎杀已发现边缘案例中的 Bug，或链接 `/autoresearch:security` 审计已发现的威胁场景。

---

## Guard — 防止回归（v1.0.4）

在优化指标时，循环可能破坏现有行为。**Guard** 是一个可选的安全网。

```
/autoresearch
Goal: Reduce API response time to under 100ms
Verify: npm run bench:api | grep "p95"
Guard: npm test
```

- **Verify** = "指标是否改进？"（目标）
- **Guard** = "其他地方是否出现了问题？"（安全网）

如果指标改进但守卫失败，Claude 会重新优化（最多 2 次尝试）。守卫/测试文件永远不会被修改。

> **致谢：** Guard 由 [@pronskiy](https://github.com/pronskiy)（JetBrains）在 [PR #7](https://github.com/uditgoenka/autoresearch/pull/7) 中贡献。

---

## 结果追踪

每次迭代以 TSV 格式记录：

```tsv
iteration  commit   metric  delta   status    description
0          a1b2c3d  85.2    0.0     baseline  initial state
1          b2c3d4e  87.1    +1.9    keep      add tests for auth edge cases
2          -        86.5    -0.6    discard   refactor test helpers (broke 2 tests)
3          c3d4e5f  88.3    +1.2    keep      add error handling tests
```

每 10 次迭代，Claude 打印一次进度摘要。有界循环在结束时打印基准 → 当前最佳的最终摘要。

---

## 崩溃恢复

| 故障类型 | 响应措施 |
|---------|----------|
| 语法错误 | 立即修复，不计为一次迭代 |
| 运行时错误 | 尝试修复（最多 3 次），然后继续 |
| 资源耗尽 | 回滚，尝试更小的变体 |
| 无限循环/挂起 | 超时后终止，回滚 |
| 外部依赖 | 跳过、记录、尝试不同方案 |

---

## 仓库结构

```
autoresearch/
├── README.md
├── COMPARISON.md                                  ← Karpathy's Autoresearch vs Claude Autoresearch
├── guide/                                         ← 综合指南——每个命令一份 + 高级模式
│   ├── README.md                                  ← 指南索引
│   ├── getting-started.md                         ← 安装、核心概念、FAQ
│   ├── autoresearch.md                            ← 自主循环
│   ├── autoresearch-plan.md                       ← 设置向导
│   ├── autoresearch-debug.md                      ← Bug 猎手
│   ├── autoresearch-fix.md                        ← 错误清除器
│   ├── autoresearch-security.md                   ← 安全审计器
│   ├── autoresearch-ship.md                       ← 发布工作流
│   ├── autoresearch-scenario.md                   ← 场景探索器
│   ├── autoresearch-predict.md                    ← 多角色群体预测
│   ├── autoresearch-learn.md                      ← 文档引擎
│   ├── autoresearch-reason.md                     ← 对抗性精炼
│   ├── chains-and-combinations.md                 ← 多命令流水线
│   ├── examples-by-domain.md                      ← 按领域划分的真实案例
│   ├── advanced-patterns.md                       ← Guards、MCP、CI/CD、FAQ
│   └── scenario/                                  ← 10 个真实场景演练
│       ├── README.md                              ← 场景指南索引
│       ├── real-time-chat-messaging.md
│       ├── multi-tenant-saas-onboarding.md
│       ├── cicd-pipeline-deployment.md
│       ├── healthcare-appointment-scheduling.md
│       ├── social-media-content-moderation.md
│       ├── iot-firmware-updates.md
│       ├── document-collaboration.md
│       ├── cross-border-wire-transfers.md
│       ├── search-autocomplete.md
│       ├── mobile-push-notifications.md
│       └── adversarial-architecture-decisions.md
├── LICENSE
├── .claude-plugin/
│   └── marketplace.json                           ← 插件市场清单（来源：./claude-plugin）
├── claude-plugin/                                 ← 分发包（用户安装的内容）
│   ├── .claude-plugin/
│   │   └── plugin.json                            ← 插件元数据 + 版本
│   ├── commands/
│   │   ├── autoresearch.md                        ← 主 /autoresearch 命令
│   │   └── autoresearch/
│   │       ├── ship.md                            ← /autoresearch:ship 注册
│   │       ├── plan.md                            ← /autoresearch:plan 注册
│   │       ├── security.md                        ← /autoresearch:security 注册
│   │       ├── debug.md                           ← /autoresearch:debug 注册
│   │       ├── fix.md                             ← /autoresearch:fix 注册
│   │       ├── scenario.md                        ← /autoresearch:scenario 注册
│   │       ├── predict.md                         ← /autoresearch:predict 注册
│   │       ├── learn.md                           ← /autoresearch:learn 注册
│   │       └── reason.md                          ← /autoresearch:reason 注册
│   └── skills/
│       └── autoresearch/
│           ├── SKILL.md                           ← 主 skill（由 Claude Code 加载）
│           └── references/
│               ├── autonomous-loop-protocol.md    ← 8 阶段循环协议
│               ├── core-principles.md             ← 7 条通用原则
│               ├── plan-workflow.md               ← Plan 向导协议
│               ├── security-workflow.md           ← 安全审计协议
│               ├── ship-workflow.md               ← Ship 工作流协议
│               ├── debug-workflow.md              ← Debug 循环协议
│               ├── fix-workflow.md                ← Fix 循环协议
│               ├── scenario-workflow.md           ← 场景探索协议
│               ├── predict-workflow.md            ← 多角色群体预测工作流
│               ├── learn-workflow.md              ← 文档引擎协议
│               ├── reason-workflow.md             ← 对抗性精炼协议
│               └── results-logging.md             ← TSV 追踪格式
```

---

## 常见问题

**Q：我不知道该用什么指标。**
A：运行 `/autoresearch:plan`——它会分析你的代码库、建议指标，并在启动前对验证命令进行空跑。

**Q：这适用于任何项目吗？**
A：是的。任何语言、框架或领域。通过 `/plugin marketplace add uditgoenka/autoresearch` 安装，或从 `claude-plugin/` 目录手动复制。

**Q：如何停止循环？**
A：`Ctrl+C`，或在内联配置中添加 `Iterations: N` 以精确运行 N 次迭代。Claude 在验证之前提交，因此你的最后一个成功状态始终在 git 中。

**Q：我可以将其用于非代码任务吗？**
A：当然。销售邮件、营销文案、HR 政策、运维手册——任何有可衡量指标的事物。参见[按领域划分的示例](guide/examples-by-domain.md)。

**Q：/autoresearch:security 会修改我的代码吗？**
A：不会。它是只读的——分析代码并生成结构化报告。使用 `--fix` 可选择性地自动修复已确认的严重/高危发现。

**Q：我可以使用 MCP 服务器吗？**
A：可以。Claude Code 中配置的任何 MCP 服务器在循环期间都可用，可用于数据库查询、API 调用、分析等。参见[高级模式](guide/advanced-patterns.md#using-with-mcp-servers)。

**Q：`/autoresearch:predict` 和 `/autoresearch:reason` 有什么区别？**
A：Predict 是一次性分析——5 位专家辩论你现有的代码。Reason 是迭代精炼循环——竞争候选方案被生成、批评、合成，并经过多轮盲评直到收敛。在行动前使用 predict 进行分析；在没有客观指标存在的决策场景中使用 reason。

---

## 参与贡献

欢迎贡献！参见 [CONTRIBUTING.md](CONTRIBUTING.md)。

感兴趣的方向：新领域示例、验证脚本模板、CI/CD 集成、真实世界基准测试。所有指南均在 [guide/](guide/) 文件夹中。

---

## Star 历史

<a href="https://www.star-history.com/?repos=uditgoenka%2Fautoresearch&type=timeline&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/image?repos=uditgoenka/autoresearch&type=timeline&theme=dark&legend=bottom-right&v=20260319" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/image?repos=uditgoenka/autoresearch&type=timeline&legend=bottom-right&v=20260319" />
   <img alt="Star History Chart" src="https://api.star-history.com/image?repos=uditgoenka/autoresearch&type=timeline&legend=bottom-right&v=20260319" />
 </picture>
</a>

---

## 许可证

MIT — 参见 [LICENSE](LICENSE)。

---

## 致谢

- **[Andrej Karpathy](https://github.com/karpathy)** — 感谢 [autoresearch](https://github.com/karpathy/autoresearch)
- **[Anthropic](https://anthropic.com)** — 感谢 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 和 skills 系统

---

<div align="center">

## 关于作者

<a href="https://udit.co">
  <img src="https://avatars.githubusercontent.com/uditgoenka" width="80" style="border-radius: 50%;" alt="Udit Goenka" />
</a>

**[Udit Goenka](https://udit.co)** — AI 产品专家、创始人兼天使投资人

自学成才的创业者，从印度网速缓慢的小城出发，创立了多家公司，帮助 700 多家初创企业创造了超过约 2500 万美元的收入。

**正在构建：** [TinyCheque](https://tinycheque.com)（印度首家智能 AI 创投工作室）· [Firstsales.io](https://firstsales.io)（销售自动化）

**投资：** 已投资 38 家初创企业，6 次退出。专注于早期 AI 和 SaaS。

**联系：** [udit.co](https://udit.co) · [@iuditg](https://x.com/iuditg) · [@uditgoenka](https://github.com/uditgoenka) · [Newsletter](https://udit.co/blog)

> *"当你约束范围、明确成功标准、机械化验证，并让智能体优化战术而人类优化战略时，自主性才能真正规模化。"*

</div>
