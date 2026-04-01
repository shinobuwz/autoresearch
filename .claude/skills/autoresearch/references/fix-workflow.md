# 修复工作流 —— /autoresearch:fix

自主修复循环，从损坏状态开始迭代修复，直到所有内容通过。每次迭代一个修复。原子化、已提交、已验证、失败时自动回滚。

**核心思路：** 检测 → 优先级排序 → 修复一个问题 → 验证 → 保留/回滚 → 重复，直到错误归零。

## 触发条件

- 用户调用 `/autoresearch:fix`
- 用户说"修复所有错误"、"让测试通过"、"修复构建"、"清理所有警告"
- 用户有来自 `/autoresearch:debug` 的输出并想修复发现的问题

## 循环支持

```
# 无限 —— 持续修复直到所有内容通过
/autoresearch:fix

# 有界 —— 精确 N 次修复迭代
/autoresearch:fix
Iterations: 30

# 带明确目标
/autoresearch:fix
Target: make all tests pass
Scope: src/**/*.ts
Guard: npm run typecheck
```

## 前置条件：交互式设置（无标志调用时）

**关键 —— 阻塞性前置条件：** 如果 `/autoresearch:fix` 在没有明确 `--target`、`--guard` 或 `--scope` 的情况下调用，你必须首先自动检测所有失败，然后使用 `AskUserQuestion` 在进入任何阶段之前收集用户输入。不要跳过此步骤。不要在没有完成交互式设置的情况下跳到第 1 阶段。

**预扫描：** 运行测试套件、类型检查器、Linter 和构建以检测失败。在第一个问题中呈现摘要。

**单次批量调用 —— 一次性提出全部 4 个问题：**

你必须在**一次**调用中使用 `AskUserQuestion` 提出全部 4 个问题：

| # | 标题 | 问题 | 选项（来自自动检测） |
|---|--------|----------|-------------------------------|
| 1 | `Fix What` | "发现了 [N] 个测试失败、[M] 个类型错误、[K] 个 lint 错误。我应该修复什么？" | "修复所有（推荐）"、"仅测试"、"仅类型错误"、"仅 lint" |
| 2 | `Guard` | "什么命令必须始终通过？（防止修复破坏其他内容）" | "npm test"、"tsc --noEmit"、"npm run build"、"跳过 —— 无 guard" |
| 3 | `Scope` | "我可以修改哪些文件？" | 来自错误位置的建议 glob + "所有项目文件" |
| 4 | `Launch` | "准备好修复了吗？" | "修复直到零错误"、"限制迭代次数修复"、"编辑配置"、"取消" |

**重要：** 始终在单次调用中询问全部 4 个问题 —— 永远不要一次一个。用户需要完整的图景（什么出了问题、guard 是什么、范围是什么）才能一起做出明智的决定。

如果用户提供了 `--target`、`--guard`、`--scope` 或 `--from-debug` 标志，跳过交互式设置，直接进入第 1 阶段。

## 架构

```
/autoresearch:fix
  ├── 第 1 阶段：检测（什么出了问题？）
  ├── 第 2 阶段：优先级（修复顺序）
  ├── 第 3 阶段：修复一个问题（原子变更）
  ├── 第 4 阶段：提交（在验证之前）
  ├── 第 5 阶段：验证（错误数量是否减少？）
  ├── 第 6 阶段：Guard（其他地方是否出了问题？）
  ├── 第 7 阶段：决策（保留 / 回滚 / 重做）
  └── 第 8 阶段：记录并重复
```

## 第 1 阶段：检测 —— 什么出了问题？

**停止：你已经完成上面的交互式设置了吗？** 如果没有 `--target`/`--guard`/`--scope` 标志调用，你必须先完成上面的 `AskUserQuestion` 调用再进入此阶段。

从上下文自动检测失败域，或接受明确目标。

**检测算法：**
```
FUNCTION detectFailures(context):
  failures = []

  # 运行测试套件
  IF test runner detected (jest, pytest, vitest, go test, cargo test):
    result = run_tests()
    IF failures → ADD {type: "test", count: N, details: [...]}

  # 运行类型检查器
  IF typescript detected:
    result = run("tsc --noEmit")
    IF errors → ADD {type: "type", count: N, details: [...]}

  # 运行 linter
  IF linter detected (eslint, ruff, clippy):
    result = run_lint()
    IF errors → ADD {type: "lint", count: N, details: [...]}

  # 运行构建
  IF build script detected:
    result = run_build()
    IF fails → ADD {type: "build", count: 1, details: [...]}

  # 检查 debug 发现
  IF debug/{latest}/findings.md exists:
    bugs = parse_findings()
    ADD {type: "bug", count: N, details: [...]}

  # 检查 CI
  IF .github/workflows/ exists:
    IF user mentions CI failure → ADD {type: "ci", count: 1, details: [...]}

  # 检测警告（优先级较低但会追踪）
  IF warning-level output detected:
    result = run_warnings()
    IF warnings → ADD {type: "warning", count: N, details: [...]}

  RETURN failures sorted by severity
```

**输出：** `✓ 第 1 阶段：检测 —— [N] 个测试失败，[M] 个类型错误，[K] 个 lint 错误，[W] 个警告`

**检测优先级说明：** 先运行构建 —— 如果构建失败，类型/测试/lint 结果不可靠。警告最后检测；`{type: "warning"}` 项目进入最低优先级队列。

## 第 2 阶段：优先级 —— 修复顺序

按此顺序修复（阻塞问题优先，润色最后）：

| 优先级 | 类别 | 为什么优先 |
|----------|----------|-----------|
| 1 | **构建失败** | 如果无法编译，什么都不起作用 |
| 2 | **严重/高危 bug** | 来自 debug 发现 —— 数据丢失、安全问题 |
| 3 | **类型错误** | 类型安全可防止级联 bug |
| 4 | **测试失败** | 测试验证正确性 |
| 5 | **中等/低优先级 bug** | 来自 debug 发现 |
| 6 | **Lint 错误** | 代码质量 |
| 7 | **警告** | 润色 —— 检测中的 "warning" 类型 |

**在某个类别内，按以下优先级：**
1. 级联影响（修复一个可能修复其他下游问题）
2. 简单性（先拿快赢 —— 建立势头）
3. 文件局部性（同一文件中的修复分组）

**输出：** `✓ 第 2 阶段：优先级 —— 首先修复 [category]（[N] 项）`

## 第 3 阶段：修复一个问题 —— 原子变更

选取优先级最高的未修复项目，做**一个**专注的变更。

**按类别划分的修复策略：**

| 类别 | 策略 |
|----------|----------|
| 构建失败 | 读取错误，修复确切的行/导入/配置 |
| 类型错误 | 添加适当类型，修复签名，处理 null 情况 |
| 测试失败 | 读取测试 + 实现，找到不匹配，修复实现（不是测试） |
| Lint 错误 | 应用规则 —— 尽可能自动修复 |
| Bug（来自 debug） | 应用 findings.md 中建议的修复 |
| 警告 | 解决底层问题，不要压制 |

**按语言划分的修复策略：**

| 语言 | 永远不要这样做 | 正确模式 |
|----------|----------|-----------------|
| TypeScript | `any`、`@ts-ignore`、类型断言以绕过 | 适当的接口、泛型、判别联合 |
| Python | 裸 `except:`、公共 API 缺少类型提示 | `except SpecificError:`，带 `from __future__ import annotations` 的完整类型提示 |
| Go | 用 `_` 忽略错误，库代码中的 `panic` | 使用 `fmt.Errorf("context: %w", err)` 显式包装错误，带上下文传播 |
| Rust | 生产环境中的 `.unwrap()`，使用 `#[allow(unused)]` 压制警告 | 使用 `?` 传播 `Result<T, E>`，使用 `thiserror` 自定义错误类型 |
| Java | 吞掉异常，原始类型 | 类型化异常，泛型，已检查异常处理 |

**规则：**
- 每次迭代**一个**修复。不是两个。不是"顺手修一下"。
- 修复**实现**，而不是测试（除非测试本身确实有误）
- 永远不要添加 `@ts-ignore`、`eslint-disable`、`# type: ignore` 来压制错误
- 永远不要用 any | any 逃生舱不能解决类型错误 —— 使用适当的窄类型或泛型
- 永远不要删除测试 | 删除测试覆盖率无助于改善代码 —— 修复实现以满足测试
- 优先最小变更 —— 修复问题所需的最小 diff

## 第 4 阶段：提交 —— 在验证之前

```bash
git add <modified-files>
git commit -m "fix: [what was fixed] — [file:line]"
```

在运行验证**之前**提交。这样如果修复破坏了什么，就能进行干净的回滚。

## 第 5 阶段：验证 —— 是否有帮助？

重新运行第 1 阶段的检测并比较：

```
previous_errors = error_count_before
current_errors = error_count_after

delta = previous_errors - current_errors
```

**预期：** `delta > 0`（比之前的错误更少）

## 第 6 阶段：Guard —— 其他地方是否出了问题？

如果指定了 guard 命令，则运行它：

```
guard_result = run(guard_command)  # 例如 "npm test"
```

**Guard 防止回归。** 修复类型错误不应破坏测试。修复测试不应破坏构建。

## 第 7 阶段：决策 —— 保留、回滚或重做

| 条件 | 操作 |
|-----------|--------|
| `delta > 0` 且 guard 通过 | **保留** —— 提交保留，记录"fixed" |
| `delta > 0` 且 guard 失败 | **重做** —— 回滚，尝试不同方法（最多 2 次尝试） |
| `delta == 0` | **丢弃** —— 回滚，修复没有帮助 |
| `delta < 0`（错误更多了！） | **立即丢弃** —— 立即回滚 |
| 修复期间崩溃 | **恢复** —— 回滚，尝试更简单的方法（最多 3 次尝试） |

**重做策略（当 guard 失败时）：**
1. 读取 guard 失败 —— 理解什么出现了回归
2. 回滚失败的修复：`git revert HEAD --no-edit`
3. 理解为什么修复破坏了其他东西（检查级联依赖）
4. 找到一种在**不破坏 guard** 的情况下修复目标的方法
5. 如果 2 次重做尝试失败 → 跳过此项，添加到 `blocked.md`，继续下一个
6. 在 fix-results.tsv 中以 "rework" 状态记录，并附上尝试内容的描述

**扩展决策矩阵：**

| 条件 | delta | Guard | 操作 | TSV 状态 |
|-----------|-------|-------|--------|-----------|
| 完美修复 | > 0 | pass | 保留 | fixed |
| 部分修复 | > 0 | pass | 保留 + 继续 | fixed |
| 引入回归 | > 0 | fail | 重做 | rework |
| 无效果 | == 0 | - | 丢弃 | discard |
| 使情况更糟 | < 0 | - | 立即丢弃 | discard |
| 崩溃/异常 | any | fail | 恢复（更简单） | recover |
| 第 3 次尝试失败 | any | any | 跳过到阻塞 | blocked |

## 第 8 阶段：记录并重复

**追加到 fix-results.tsv：**
```tsv
iteration	category	target	delta	guard	status	description
0	-	-	-	pass	baseline	47 test failures, 12 type errors, 3 lint errors
1	type	auth.ts:42	-2	pass	fixed	add return type annotation
2	type	db.ts:15	-1	pass	fixed	handle nullable column
3	test	api.test.ts	-3	pass	fixed	fix expected status code (was 200, should be 201)
4	test	auth.test.ts	0	-	discard	wrong approach — test expectation was correct
5	test	auth.test.ts	-1	pass	fixed	missing await on async handler
```

**每 5 次迭代打印进度：**
```
=== Fix Progress (iteration 15) ===
Baseline: 62 errors → Current: 23 errors (-39, -63%)
Category breakdown:
  Tests:  31/47 fixed
  Types:  8/12 fixed
  Lint:   0/3 fixed (not yet started — lower priority)
Keeps: 11 | Discards: 3 | Reworks: 1
```

**完成检测：**
```
IF current_errors == 0:
  PRINT "=== All Clear — Zero Errors ==="
  STOP (even in unbounded mode)
```

## 标志

| 标志 | 用途 |
|------|---------|
| `--target <command>` | 明确的验证命令（覆盖自动检测） |
| `--guard <command>` | 必须始终通过的安全命令 |
| `--scope <glob>` | 将修复限制到特定文件 |
| `--category <type>` | 仅修复特定类别（test、type、lint、build、bug） |
| `--skip-lint` | 不修复 lint 错误（专注于功能问题） |
| `--from-debug` | 从最新的 debug/ 会话读取发现 |

## 修复会话状态机

```
状态: DETECTING → PRIORITIZING → FIXING → VERIFYING → DECIDING → [DONE | LOOP]

DETECTING:
  → 运行所有错误检测命令
  → 如果发现零错误 → DONE（没有什么要修复的）
  → 如果发现错误 → PRIORITIZING

PRIORITIZING:
  → 按优先级表排序错误
  → 分组级联错误（修复一个修复其他）
  → 选取第一个未修复项目 → FIXING

FIXING:
  → 读取错误详情 + 周围代码
  → 评估影响范围（影响评估）
  → 检查 git 历史以了解此文件的先前尝试
  → 应用最小变更
  → 提交 → VERIFYING

VERIFYING:
  → 重新运行错误检测
  → 计算 delta（之前 - 之后）
  → 运行 guard 命令 → DECIDING

DECIDING:
  → delta > 0 且 guard 通过 → 保留 → 记录"fixed" → LOOP
  → delta > 0 且 guard 失败 → 重做（最多 2 次）→ FIXING
  → delta == 0 → 丢弃 → 回滚 → PRIORITIZING（下一项）
  → delta < 0 → 立即丢弃 → 回滚 → PRIORITIZING
  → 同一项目 3 次失败尝试 → 跳过 → 阻塞列表 → PRIORITIZING
  → 所有项目已修复或跳过 → DONE

DONE:
  → 生成 summary.md
  → 打印 fix_score
  → 建议对阻塞项目使用 /autoresearch:debug
```

## 不要做的事 —— 反模式

这些快捷方式看起来修复了错误，但实际上使情况更糟：

| 反模式 | 为什么错 | 应该这样做 |
|--------------|----------------|-----------------|
| 添加 `@ts-ignore` / `eslint-disable` | 隐藏问题 —— 会作为运行时错误重新出现 | 修复根本原因 |
| 使用 `any` 类型来使 TypeScript 安静 | 破坏整个链的类型安全 | 使用适当类型、泛型或带窄化的 `unknown` |
| 删除或跳过失败的测试 | 移除安全网 | 修复实现以满足测试 |
| 用内联注释压制 lint | 悄悄累积技术债务 | 正确应用 lint 规则 |
| `catch (e) {}` 空 catch 块 | 吞掉错误 —— bug 变得不可见 | 至少记录日志；处理或重新抛出 |
| 注释掉损坏的代码 | 它永远不会被取消注释 | 修复它或完全删除它 |
| 硬编码值以通过特定测试 | 测试通过，但功能在真实数据上损坏 | 修复逻辑，而不是值 |
| npm/yarn install 时使用 `--force` | 忽略导致运行时崩溃的对等依赖冲突 | 显式解决冲突 |
| 增加测试超时而不修复原因 | 掩盖缓慢的代码或死锁 | 分析并修复底层问题 |

**一个修复规则可防止大多数反模式。** 当诱惑使用某种反模式时，这意味着真正的修复更难 —— 记录它，跳到下一项，带着新的上下文回来。

## 修复验证深度

验证深度随影响范围缩放：

| 变更范围 | 最低验证 | 完整验证 |
|-------------|---------------------|-------------------|
| 单个工具函数 | 该函数的单元测试 | 调用者的单元 + 集成测试 |
| 公共 API 变更 | 集成测试 | 单元 + 集成 + 契约测试 |
| 数据库 schema | 迁移演习 | 暂存环境冒烟测试 |
| 配置 / 环境变量 | CI 流水线运行 | 完整部署到暂存 |
| 依赖升级 | `npm test` | 完整回归套件 + e2e |
| 认证 / 安全代码 | 单元 + 集成 | 安全审计 + 渗透测试 |

## 综合指标

对于有界循环，考虑修复质量的细微 fix_score：

```
fix_score = reduction_score + quality_score + bonus_score

reduction_score = ((baseline_errors - current_errors) / baseline_errors) * 60
  # 权重：60% —— 主要目标是减少错误

quality_score = 0
  # 低质量修复（使用反模式）扣分：
  quality_score -= (suppression_count * 5)   # 使用了 @ts-ignore, eslint-disable
  quality_score -= (skipped_test_count * 10)  # 测试被删除/注释掉
  quality_score -= (any_type_count * 3)       # 引入了 `any` 类型
  quality_score = max(quality_score, -20)     # 下限：永远不低于 -20

guard_score = (guard_always_passed ? 25 : 0)
  # 权重：25% —— 无回归至关重要

bonus_score = 0
  bonus_score += (zero_errors ? 10 : 0)              # 全清奖励
  bonus_score += (no_discards ? 5 : 0)               # 每次修复第一次就成功
  bonus_score += (compound_detected_and_fixed ? 5 : 0) # 发现了隐藏的 bug
```

**解读：**
- **100+** = 完美：所有错误已修复，无回归，无反模式
- **80-99** = 良好：显著进展，guard 保持，最少反模式
- **60-79** = 可接受：有意义的减少，但有一些回归或反模式
- **<60** = 需要改进：太多丢弃、guard 失败或使用了反模式

## 修复影响评估

在应用修复之前，估计影响范围：

```
FUNCTION assessImpact(target_file, fix_type):
  # 有多少文件导入此文件？
  dependents = grep -r "import.*{target_file}" src/

  # 这是关键路径吗？
  is_critical = target_file in [auth, payments, database, api-gateway]

  # 有多少测试覆盖此文件？
  test_coverage = count tests that import or test target_file

  RETURN {
    dependents: N,
    is_critical: bool,
    test_coverage: N,
    risk_level: HIGH if (dependents > 10 OR is_critical) else MEDIUM if dependents > 3 else LOW
  }
```

| 风险级别 | 操作 |
|------------|--------|
| LOW | 修复并用单元测试验证 |
| MEDIUM | 修复并以单元 + 集成测试作为 guard |
| HIGH | 在隔离分支中修复，针对完整套件验证，合并前审查 |

## 复合修复检测

当修复一个错误揭示另一个错误，或修复只是部分的：

```
FUNCTION detectCompound(before_errors, after_errors):
  new_errors = after_errors - before_errors  # 之前不存在的错误

  IF new_errors > 0:
    LOG "Compound fix detected: {N} new errors surfaced"
    # 这些可能是被掩盖的预先存在的错误
    ADD new_errors to fix queue at current priority
    CONTINUE (do not treat as regression)

  IF delta == 0 AND error_details_changed:
    LOG "Error transformed — not fixed, just moved"
    REVERT and try different approach
```

**常见复合模式：**
- 修复类型错误揭示了错误类型所隐藏的逻辑错误
- 修复 null 检查揭示了缺少的初始化
- 升级依赖揭示了之前通过的测试依赖于一个 bug
- 修复测试 A 揭示测试 B 共享了可变状态

## 回滚协议

当修复使情况更糟（delta < 0）或破坏了 guard 时：

```
步骤 1：识别坏提交
  git log --oneline -5

步骤 2：回滚特定提交
  git revert HEAD --no-edit
  # 或在更难的情况下：
  git reset --soft HEAD~1  # 取消暂存提交
  git checkout -- .        # 丢弃工作变更

步骤 3：验证回滚成功
  运行原来的失败命令 —— 应该返回到修复前的错误数

步骤 4：在 fix-results.tsv 中记录失败的方法
  标记为"discard"，附上失败原因描述

步骤 5：重试前分析
  - 哪个假设是错的？
  - 修复破坏了什么？
  - 是否有更小、更安全的变更？
```

**永远不要跳过回滚。** 在损坏状态下的部分修复使下一次迭代的错误检测不可靠。

## 并行修复检测

一些错误是独立的，可以并行修复（不同文件，没有共享状态）：

```
FUNCTION detectParallelizable(error_list):
  groups = {}

  FOR each error:
    affected_files = error.file
    FOR each group:
      IF affected_files overlaps group.files:
        MERGE error into group  # 依赖
      ELSE:
        CREATE new group        # 独立

  independent_groups = groups where len(group.files) == 1

  RETURN independent_groups  # 可以用并行子 agent 修复
```

**何时并行化：** 跨不同模块的 5+ 个独立错误。使用 `--scope` 生成并行修复 agent 以隔离。

## 修复历史模式学习

在尝试修复之前，检查 git 历史以了解同一文件的过去方法：

```bash
# 查看此文件之前尝试的修复
git log --oneline --follow -- src/auth/handler.ts

# 查看特定过去修复的 diff
git show <commit-hash> -- src/auth/handler.ts

# 搜索针对此错误类型的过去修复尝试
git log --grep="fix: type error" --oneline
```

**模式信号：**
- 同一错误修复了 3+ 次 → 根本原因未解决，修复架构问题
- 同一文件中最近有回滚 → 以前的方法失败了，避免重复
- "简单"修复有大 diff → 该文件中隐藏的复杂性，小心变更

## 修复不起作用 —— 升级路径

当 3 次尝试针对同一错误失败时：

```
尝试 1：FAIL → 记录方法，尝试不同策略
尝试 2：FAIL → 记录方法，读取 git 历史以了解先前尝试
尝试 3：FAIL → 升级：

  1. 记录：尝试了什么（3 种方法），每种为什么失败
  2. 隔离：创建最小重现案例
  3. 跳过：将此错误移到"阻塞"列表，继续处理其他
  4. 标记：在 summary.md 中注明 —— "错误 X 需要调查"
  5. 建议：针对特定错误使用 /autoresearch:debug 进行根本原因分析
```

**永远不要在同一失败方法上循环。** 每次尝试必须使用材质上不同的策略。

## 依赖修复模式

当错误来源于 `node_modules`、`pip` 包或供应商依赖时：

| 症状 | 策略 | 命令 |
|---------|----------|---------|
| 对等依赖冲突 | 升级到兼容版本 | `npm install pkg@latest` |
| 次要更新中的破坏性变更 | 固定到最后一个有效版本 | `npm install pkg@1.2.3` |
| 安全漏洞 | 补丁或替换 | `npm audit fix` / 替换为替代品 |
| 传递依赖冲突 | 强制解析 | `package.json` 中的 resolutions/overrides 字段 |
| Python 包不兼容 | 固定在 requirements 中 | `pip install pkg==x.y.z` |
| 缺少原生绑定 | 从源代码重建 | `npm rebuild` / `pip install --no-binary` |

**规则：** 永远不要直接在 `node_modules` 中打补丁 —— 它会被覆盖。添加 `patch-package` 补丁或 fork。

## 数据库迁移修复模式

当错误涉及 schema 冲突或数据完整性时：

| 错误类型 | 策略 |
|------------|----------|
| 迁移顺序错误 | 检查迁移历史表，按顺序应用缺少的迁移 |
| Schema 冲突（列已存在） | 使迁移幂等：`IF NOT EXISTS` / `ADD COLUMN IF NOT EXISTS` |
| 数据完整性违规 | 在应用约束之前修复数据，或分两步迁移：添加可空 → 回填 → 添加约束 |
| 回滚失败 | 从备份恢复，重放到已知好的点的正向迁移 |
| 枚举类型冲突（Postgres） | 无法在事务中修改枚举 —— 在事务块外使用 `ALTER TYPE` |

**规则：** 在应用之前始终在生产数据副本上测试迁移。如果可用，使用 `--dry-run`。

## CI/CD 流水线修复模式

当错误只在 CI 中出现（不是本地）时：

| 症状 | 根本原因 | 修复 |
|---------|------------|-----|
| `env var not found` | Secret 不在 CI 环境中 | 将 secret 添加到 CI 设置，通过 `${{ secrets.NAME }}` 引用 |
| 权限拒绝 | 缺少 IAM 角色 / 工作流权限 | 向工作流 YAML 添加 `permissions:` 块 |
| 超时 | 测试慢 / 缺少缓存 | 添加缓存步骤，增加超时，并行化任务 |
| 本地可用，CI 失败 | OS 差异（macOS vs Linux） | 在匹配 CI OS 的 Docker 中测试；检查路径大小写敏感性 |
| CI 中的不稳定测试 | 竞态条件或时序 | 添加重试逻辑，修复异步处理，隔离测试状态 |
| 缓存投毒 | 损坏状态的旧缓存 | 清除 CI 缓存，添加缓存键版本号增量 |

## 自动检测参考

| 信号 | 检测类型 | 验证命令 |
|--------|---------------|----------------|
| `package.json` 有 `test` 脚本 | test | `npm test` |
| `tsconfig.json` 存在 | type | `tsc --noEmit` |
| `.eslintrc*` 或 `eslint.config.*` 存在 | lint | `npx eslint .` |
| `pyproject.toml` 有 `pytest` | test | `pytest` |
| `pyproject.toml` 有 `mypy` 或 `ruff` | type + lint | `mypy .`、`ruff check .` |
| `Cargo.toml` 存在 | test + lint | `cargo test`、`cargo clippy` |
| `go.mod` 存在 | test + lint | `go test ./...`、`golangci-lint run` |
| package.json 中有 `build` 脚本 | build | `npm run build` |
| `next.config.*` 存在 | build | `next build` |
| `vite.config.*` 存在 | build | `vite build` |
| `.github/workflows/*.yml` 存在 | ci | 检查最新运行：`gh run list --limit 1` |
| `debug/*/findings.md` 存在 | bug | 解析发现 |
| `tsc --noEmit` 显示 `TS2322`、`TS2345` | 类型错误 | 修复类型不匹配 |
| 测试输出显示 `Expected.*Received` | 测试失败 | 修复断言 |
| 构建日志显示 `Module not found` | 构建失败 | 修复导入路径 |
| CI 日志显示 `exit code 1` | ci | 检查失败步骤 |

## 链式模式

```bash
# 先 debug，然后修复发现的内容
/autoresearch:debug
Iterations: 15

/autoresearch:fix --from-debug
Iterations: 30

# 带 guard 的修复
/autoresearch:fix
Target: npm run typecheck
Guard: npm test

# 仅修复测试，用类型作为 guard
/autoresearch:fix --category test --guard "tsc --noEmit"

# 修复所有 —— 迭代直到干净
/autoresearch:fix

# 有界冲刺 —— 在 20 次迭代中尽可能多地修复
/autoresearch:fix
Iterations: 20
```

## 输出目录

创建 `fix/{YYMMDD}-{HHMM}-{fix-slug}/`，包含：
- `fix-results.tsv` —— 迭代日志
- `summary.md` —— 修复了什么，剩下什么，统计数据
- `blocked.md` —— 需要 3+ 次尝试并被升级的错误
- `impact-assessment.md` —— 每次应用修复的影响范围分析

## 扩展链式模式

```bash
# 完整流水线：debug → fix → ship
/autoresearch:debug
Iterations: 15

/autoresearch:fix --from-debug --guard "npm test"
Iterations: 30

/autoresearch:ship

# 仅修复关键问题，然后验证干净
/autoresearch:fix --category build
/autoresearch:fix --category type --guard "npm run build"
/autoresearch:fix --category test --guard "tsc --noEmit"

# 带并行 agent 的范围修复
/autoresearch:fix --scope "src/api/**" --category type
/autoresearch:fix --scope "src/auth/**" --category test

# 禁用警告压制的修复
/autoresearch:fix --category warning --skip-lint

# CI 特定修复：在 CI 失败时重新运行
/autoresearch:fix --target "npm run ci" --guard "npm test"

# 依赖升级后：修复级联
npm upgrade && /autoresearch:fix --category type --category test
```

## 摘要报告格式

```markdown
# Fix Session Summary

## Stats
- Session: fix/260316-1805-auth-fixes/
- Duration: 23 iterations
- Baseline: 47 errors (31 test, 12 type, 4 lint)
- Final: 3 errors (2 test, 1 type, 0 lint)
- Reduction: 93.6% (-44 errors)

## Fix Score
fix_score: 97/100
- Reduction: 58/60 (93.6%)
- Guard: 25/25 (no regressions)
- Bonus: +10 (zero lint errors)
- Anti-patterns used: 0

## Fixed
- auth.ts:42 — add return type annotation (type)
- db.ts:15 — handle nullable column (type)
- api.test.ts — fix expected status code 200→201 (test)
[... 41 more ...]

## Blocked (requires investigation)
- auth/token-refresh.ts — circular dependency blocks type resolution
  → Suggested: /autoresearch:debug --scope auth/token-refresh.ts

## Remaining
- user.test.ts:88 — flaky timing test (not a code bug)
- config.ts:12 — type error requires breaking API change
```
