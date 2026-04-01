# Autoresearch 快速入门

**作者：[Udit Goenka](https://udit.co)**

Autoresearch 将 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 变为一个自主改进引擎。基于 [Karpathy 的 autoresearch](https://github.com/karpathy/autoresearch)，它遵循一个简单的理念：

**设定目标。定义指标。让 Claude 循环直到完成。**

每次迭代：做出一个变更 → 度量 → 如果更好则保留 → 如果更差则回滚 → 重复。每次改进都会叠加。每次失败都会自动回滚。所有过程都有日志记录。

这不仅限于代码。Autoresearch 适用于任何有可量化结果的任务——销售邮件、营销文案、SEO 内容、测试覆盖率、包体积、API 性能、安全态势等。

---

## 7 大原则

| # | 原则 | 含义 |
|---|-----------|---------------|
| 1 | **约束即赋能** | 有限范围 + 单一指标 + 时间预算 = 自主能力 |
| 2 | **战略与战术分离** | 你设定目标（做什么/为什么）。Claude 负责执行（怎么做） |
| 3 | **指标必须机械可测** | 只要数字。不要"看起来不错"。通过/失败，可量化，确定性 |
| 4 | **验证必须快速** | 验证越快 = 实验越多 = 结果越好 |
| 5 | **迭代成本塑造行为** | 5 分钟验证 = 每晚 100 次实验。10 秒验证 = 每小时 360 次 |
| 6 | **Git 即记忆** | 每次实验都有提交。Claude 读取历史以学习规律 |
| 7 | **诚实面对局限** | 了解系统能做什么、不能做什么 |

**元原则：** *当你约束范围、明确成功标准、机械化验证，并让 Agent 优化战术、人类优化战略时，自主能力才能规模化。*

---

## 安装

### 方案 A — 插件安装（推荐）

在 Claude Code 中运行：
```
/plugin marketplace add uditgoenka/autoresearch
/plugin install autoresearch@autoresearch
```

然后运行 `/reload-plugins` 或重启 Claude Code。全部 9 个命令立即可用。

### 方案 B — 手动安装（项目级）

```bash
git clone https://github.com/uditgoenka/autoresearch.git

# 复制到你的项目
cp -r autoresearch/claude-plugin/skills/autoresearch .claude/skills/autoresearch
cp -r autoresearch/claude-plugin/commands/autoresearch .claude/commands/autoresearch
cp autoresearch/claude-plugin/commands/autoresearch.md .claude/commands/autoresearch.md
```

### 方案 C — 手动安装（全局）

```bash
git clone https://github.com/uditgoenka/autoresearch.git

# 全局复制（在所有项目中可用）
cp -r autoresearch/claude-plugin/skills/autoresearch ~/.claude/skills/autoresearch
cp -r autoresearch/claude-plugin/commands/autoresearch ~/.claude/commands/autoresearch
cp autoresearch/claude-plugin/commands/autoresearch.md ~/.claude/commands/autoresearch.md
```

> **重要：** 子命令（`/autoresearch:plan`、`/autoresearch:ship` 等）正常工作需要 `commands/` 目录。

### 验证安装

在 Claude Code 中输入 `/autoresearch`。如果看到交互式设置向导询问你的目标，说明安装成功。

### 完成初始化（迭代 #0 — 基准建立）

调用 `/autoresearch` 时，Agent 会在第一次真正迭代前自动执行以下初始化流程：

```bash
# 阶段 0：前置条件检查
git rev-parse --git-dir 2>/dev/null   # ✓ 验证 git 仓库存在
git status --porcelain                 # ✓ 验证工作区干净
git symbolic-ref HEAD 2>/dev/null      # ✓ 验证不处于游离 HEAD 状态

# 阶段 0：建立基准指标（迭代 #0）
# Agent 运行 Verify 命令以获取初始值：
BASELINE=$(npx jest --coverage 2>&1 | grep 'All files' | awk '{print $4}')
echo "Baseline: ${BASELINE}%"

# 阶段 0：初始化结果日志
echo "# metric_direction: higher_is_better" > autoresearch-results.tsv
echo -e "iteration\tcommit\tmetric\tdelta\tguard\tstatus\tdescription" >> autoresearch-results.tsv
echo -e "0\t$(git rev-parse --short HEAD)\t${BASELINE}\t0.0\tpass\tbaseline\tinitial state — coverage ${BASELINE}%" >> autoresearch-results.tsv

# 阶段 0：将日志文件加入 git 忽略列表
echo "autoresearch-results.tsv" >> .gitignore
git add .gitignore && git commit -m "chore: add autoresearch results log to gitignore"

# ✓ 初始化完成——进入迭代循环
# Agent 现在进入阶段 1（审查）→ 阶段 2（构思）→ …
```

这一切都是自动完成的——你只需运行 `/autoresearch` 并提供目标、范围和验证命令。Agent 会在内部处理阶段 0。

---

## 第一次运行

### 60 秒快速启动

```
/autoresearch
Goal: Increase test coverage from 72% to 90%
Scope: src/**/*.test.ts, src/**/*.ts
Metric: coverage % (higher is better)
Verify: npm test -- --coverage | grep "All files"
```

就这些。Claude 读取所有文件，建立基准，然后开始迭代。放手让它运行吧。

### 引导式启动（无需配置）

只需输入：
```
/autoresearch
```

Claude 会根据你的代码库提出智能问题：

1. **你的目标是什么？** — "提升测试覆盖率"、"减小包体积"等
2. **哪些文件可以修改？** — 根据项目结构建议 glob 模式
3. **什么指标说明效果变好了？** — 根据检测到的工具链建议指标
4. **越高越好还是越低越好？** — 改进方向
5. **哪个命令能输出该指标？** — 建议命令，并试运行确认
6. **是否需要 guard 命令？** — 可选的安全防护，防止回归
7. **准备好了吗？** — 无限运行、指定迭代次数或取消

### 不知道用哪个指标？

```
/autoresearch:plan
Goal: Make the API respond faster
```

计划向导带你走过 5 个步骤，对验证命令进行试运行，并给你一份可以直接粘贴使用的配置。

---

## 核心概念

### 循环机制

每次 autoresearch 运行都遵循相同的循环：

```
LOOP:
  1. Review — 读取当前状态 + git 历史 + 结果日志
  2. Ideate — 根据历史结果选择下一个变更
  3. Modify — 做出一个有针对性的变更
  4. Commit — Git 提交（在验证前）
  5. Verify — 运行机械化指标
  6. Guard — 运行安全命令（如已设置）
  7. Decide — 保留 / 丢弃 / 重做
  8. Log — 将结果记录到 TSV
  9. Repeat
```

### 指标（Metric）vs 守护（Guard）

| | 指标（Verify） | Guard |
|--|-----------------|-------|
| **目的** | "我们是否有改进？" | "我们是否破坏了什么？" |
| **是否必填** | 是 | 否（可选） |
| **示例** | `coverage %`、`bundle size KB` | `npm test`、`tsc --noEmit` |
| **失败时** | 回滚变更 | 重做变更（最多 2 次尝试） |

**何时使用 Guard：** 当你的指标不是测试套件时。如果你在优化包体积、性能或 Lighthouse 分数——设置 `Guard: npm test` 以防止回归。

### 结果日志

每次迭代都以 TSV 格式记录：

```tsv
iteration  commit   metric  delta   guard  status    description
0          a1b2c3d  85.2    0.0     -      baseline  initial state
1          b2c3d4e  87.1    +1.9    pass   keep      add auth edge case tests
2          -        86.5    -0.6    -      discard   refactor helpers (broke 2 tests)
3          c3d4e5f  88.3    +1.2    pass   keep      add error handling tests
```

每 10 次迭代，Claude 会打印一次进度摘要。有界循环结束时打印最终摘要。

### 有界 vs 无界

| 模式 | 语法 | 行为 |
|------|--------|----------|
| **无界** | 不填 `Iterations:` | 无限循环，直到你按 `Ctrl+C` |
| **有界** | `Iterations: 25` | 精确循环 25 次，然后打印摘要 |

**各场景推荐：**

| 场景 | 模式 |
|----------|------|
| 通宵改进运行 | 无界 |
| 快速 30 分钟会话 | `Iterations: 10` |
| 有针对性的修复，范围已知 | `Iterations: 5` |
| 探索性——测试方法 | `Iterations: 15` |
| CI/CD 流水线 | `Iterations: N`（根据时间预算） |

---

## 写出高质量指标

指标的质量决定结果的质量。以下是编写有效指标的方法。

### 4 大规则

1. **机械可测** — 输出可解析的数字。不要"看起来不错"
2. **确定性** — 相同输入 = 相同输出。不能有随机性
3. **快速** — 30 秒以内。越快 = 实验越多
4. **可提取** — 能通过 grep/awk/jq 管道提取出数字

### 指标速查表

| 领域 | 指标 | 方向 | 验证命令 |
|--------|--------|-----------|----------------|
| 测试 | 覆盖率 % | 越高越好 | `npm test -- --coverage \| grep "All files"` |
| 测试 | 通过测试数 | 越高越好 | `npm test 2>&1 \| grep "Tests:"` |
| 包体积 | 大小（KB） | 越低越好 | `npm run build 2>&1 \| grep "gzipped"` |
| 性能 | p95 延迟（ms） | 越低越好 | `npm run bench \| grep "p95"` |
| 性能 | Lighthouse 分数 | 越高越好 | `npx lighthouse URL --output=json \| jq '.categories.performance.score * 100'` |
| 代码质量 | `any` 数量 | 越低越好 | `grep -r "any" src/ --include="*.ts" \| wc -l` |
| 代码质量 | Lint 错误数 | 越低越好 | `npx eslint src/ 2>&1 \| grep "problems"` |
| 代码质量 | 代码行数 | 越低越好 | `wc -l src/**/*.ts \| tail -1` |
| 代码质量 | 复杂度 | 越低越好 | `npx complexity-report src/ \| grep "avg"` |
| 构建 | 构建时间（秒） | 越低越好 | `time npm run build 2>&1 \| grep real` |
| 内容 | 可读性分数 | 越高越好 | `python scripts/readability.py \| grep "score"` |
| 内容 | 字数 | 越高越好 | `wc -w content/**/*.md \| tail -1` |
| SEO | Meta 合规数量 | 越高越好 | `python scripts/meta-audit.py \| grep "compliant"` |
| 无障碍 | 违规数量 | 越低越好 | `npx axe-cli URL \| grep "violations"` |
| Docker | 镜像大小（MB） | 越低越好 | `docker images app:test --format '{{.Size}}'` |
| CI/CD | 流水线时长（分钟） | 越低越好 | 通过 `gh` CLI 自定义脚本 |
| 安全 | OWASP 覆盖率 % | 越高越好 | 复合指标（security 命令内置） |
| ML | 验证集准确率 | 越高越好 | `python train.py --eval \| grep "val_acc"` |
| ML | 推理时间（ms） | 越低越好 | `python benchmark.py \| grep "avg_ms"` |

### 糟糕的指标（避免使用）

| 糟糕的指标 | 为什么不好 | 更好的替代方案 |
|------------|--------------|-------------------|
| "代码看起来更整洁" | 主观，无法机械测量 | Lint 错误数（越低越好） |
| "感觉更快了" | 没有数字，无法验证 | p95 延迟（ms） |
| "测试质量更好" | 无法直接测量质量 | 覆盖率 %、变异分数 |
| "更易读" | 主观 | 可读性分数（Flesch-Kincaid） |
| 随机测试输出 | 非确定性 | 重试 3 次，取中位数 |

---

## 崩溃恢复

| 失败类型 | 自动响应 |
|--------------|-------------------|
| 语法错误 | 立即修复，不计入迭代次数 |
| 运行时错误 | 尝试修复（最多 3 次），然后继续 |
| 资源耗尽 | 回滚，尝试更小的变体 |
| 无限循环 / 挂起 | 超时后终止，回滚 |
| 外部依赖故障 | 跳过，记录日志，尝试不同方案 |

---

## 故障排查

### 常见问题

| 问题 | 原因 | 解决方案 |
|---------|-------|-----|
| "Verify command failed" | 命令在当前代码库上无法运行 | 先手动运行该命令。使用 `/autoresearch:plan` 进行验证 |
| 指标没有提升 | 范围太窄，或已接近最优 | 扩大范围，降低目标，或尝试不同方案 |
| Guard 持续失败 | 变更破坏了现有行为 | 缩小范围，或将失败的测试加入范围 |
| "5+ consecutive discards" | 陷入局部最优 | Claude 会自动尝试激进变更。若仍卡住，扩大范围 |
| 循环速度慢 | 验证命令耗时过长 | 优化验证命令（使用 `--quick-eval`，缩小测试范围） |
| 提取到错误指标 | 验证输出格式发生变化 | 手动检查验证命令输出，调整 grep 模式 |

### 陷入僵局时

如果 Claude 连续 5 次以上丢弃变更，它会自动：
1. 重新读取范围内的所有文件
2. 重新读取原始目标
3. 审查整个结果日志以寻找规律
4. 尝试组合 2-3 个成功的变更
5. 尝试与失败方案完全相反的做法
6. 尝试激进的架构性变更

---

## 常见问题

**问：我不知道用哪个指标。**
答：运行 `/autoresearch:plan`——它会分析你的代码库，建议指标，并在启动前对验证命令进行试运行。

**问：这适用于任何项目吗？**
答：是的。任何语言、框架或领域。只要能用命令测量，autoresearch 就能优化。

**问：如何停止循环？**
答：`Ctrl+C`，或添加 `Iterations: N` 进行有界运行。Claude 在验证前提交，所以最后一个成功状态始终在 git 中。

**问：可以用于非代码任务吗？**
答：完全可以。销售邮件、营销文案、HR 政策、研究论文——任何有可量化指标的任务都适用。

**问：`/autoresearch:security` 会修改我的代码吗？**
答：不会。它是只读的。使用 `--fix` 可选择自动修复已确认的严重/高危发现。

**问：可以链式使用命令吗？**
答：可以。运行 `debug → fix → ship`，或 `plan → loop → ship`，或 `scenario → debug → fix`。每个命令的输出会传给下一个。参见[命令链与组合](chains-and-combinations.md)。

**问：Metric 和 Guard 有什么区别？**
答：Metric = "我们是否有改进？"（目标）。Guard = "我们是否破坏了什么？"（安全防护）。如果指标改善但 Guard 失败，Claude 会重做变更。

**问：循环期间可以使用 MCP 服务器吗？**
答：可以。Claude Code 中配置的任何 MCP 服务器都可用——数据库、分析、API 等。

**问：应该运行多少次迭代？**
答：取决于范围。针对性修复 5-10 次。中等改进 15-25 次。深度优化 50 次以上。通宵运行可以无限次。

**问：可以在 CI/CD 中使用吗？**
答：可以。使用 `--fail-on`（security）或有界迭代。参见[高级模式](advanced-patterns.md)。

**问：如果 Claude 把事情搞得更糟怎么办？**
答：每次变更在验证前都已提交。如果结果更差，会立即执行 `git revert`。你的代码库始终处于已知的良好状态。

**问：可以通宵运行吗？**
答：可以。这正是无界模式的预期使用场景。运行不带 `Iterations:` 的 `/autoresearch`，离开，早上查看结果。

**问：支持哪些语言？**
答：所有语言。循环与语言无关。验证命令可适配你的工具链（npm、pytest、cargo、go test 等）。

---

<div align="center">

**作者：[Udit Goenka](https://udit.co)** | [GitHub](https://github.com/uditgoenka/autoresearch) | [关注 @iuditg](https://x.com/iuditg)

*"设定目标 → Claude 运行循环 → 醒来看到结果"*

</div>
