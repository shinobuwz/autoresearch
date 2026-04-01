# /autoresearch:fix — 错误终结者

接收一个处于故障状态的代码库，并迭代修复。每次迭代一个修复，原子性提交、经过验证，失败时自动回滚。当错误数量降至零时自动停止——即便在无边界模式下也如此。将失败的 CI 流水线、一堆类型错误或调试会话的发现交给它，它会有条不紊地处理积压问题，直至代码库恢复绿色。

---

## 工作原理 — 每次迭代的 5 步流程

```
Step 1  DETECT      Auto-detect failures across all categories
                    Priority order: build → tests → types → lint → warnings
Step 2  PRIORITIZE  Blockers first (build), then required (tests, types), then polish (lint)
Step 3  FIX ONE     Atomic change — one file, one root cause, one commit
Step 4  COMMIT → VERIFY → GUARD
                    Commit the change, run verify, run guard
                    If verify improves AND guard passes → KEEP
                    If verify regresses OR guard fails → REVERT
Step 5  KEEP / REVERT
                    Kept changes accumulate; reverted changes are logged to blocked.md
                    Loop continues until error count = 0 or iterations exhausted
```

自动停止：当所有可检测错误归零时，循环干净退出——不浪费迭代次数。

---

## 优先级顺序

| 优先级 | 类别 | 示例 |
|----------|----------|---------|
| 1 — Blocker | `build` | 编译失败、缺少导入、语法错误 |
| 2 — Required | `test` | 失败的单元/集成测试 |
| 2 — Required | `type` | TypeScript tsc 错误、mypy 违规、Rust 类型错误 |
| 3 — Polish | `lint` | ESLint、pylint、clippy、go vet 违规 |
| 4 — Advisory | `warning` | 弃用警告、未使用变量 |

先修复构建错误是有意为之——许多类型错误和测试错误是由构建故障引发的级联失败。解决根本原因往往能在一次迭代中消除数十个下游错误。

---

## 所有标志位

| 标志位 | 用途 | 示例 |
|------|---------|---------|
| `--target <command>` | 显式验证命令（覆盖自动检测） | `--target "tsc --noEmit"` |
| `--guard <command>` | 必须始终通过的安全命令 | `--guard "npm test"` |
| `--category <type>` | 仅修复特定类别：`test`、`type`、`lint`、`build` | `--category type` |
| `--from-debug` | 从最新的 `/autoresearch:debug` 会话读取发现结果 | `--from-debug` |

标志位可以组合使用：`--category type --guard "npm test"` 仅修复类型错误，同时保持测试通过。

---

## 规避的反模式

修复器永远不会采用以下捷径——它们是在压制错误而非修复：

- 永远不添加 `@ts-ignore` 或 `eslint-disable` 注释
- 永远不使用 `any` 类型绕过类型错误
- 永远不删除失败的测试来让测试套件通过
- 永远不用内联禁用注释压制 lint 警告
- 永远不使用空的 `catch` 块吞掉错误
- 永远不降低严格性阈值（例如放宽 tsconfig、禁用 lint 规则）
- 永远不将测试标记为 `.skip` 或 `.todo` 以规避失败

如果无法干净地完成修复，该次迭代会被回滚并记录到 `blocked.md` 以供人工审查。

---

## 示例

### 1. 自动检测并修复一切

```
/autoresearch:fix
```

自动检测故障（构建、测试、类型、lint），按严重程度排序，每次迭代修复一处，直至错误归零。

### 2. 仅修复测试失败

```
/autoresearch:fix --category test
Iterations: 20
```

忽略类型错误和 lint——专注于让测试套件变绿。

### 3. 仅修复类型错误

```
/autoresearch:fix --category type
Iterations: 25
```

针对 TypeScript（`tsc --noEmit`）或语言对应的类型检查器。不修改 lint 和测试。

### 4. 仅修复 lint 错误

```
/autoresearch:fix --category lint
Iterations: 15
```

逐一处理 ESLint、pylint 或同类工具的违规——每次迭代一个，若修复导致测试失败则自动回滚。

### 5. 修复构建失败

```
/autoresearch:fix --category build
Guard: npm test
Iterations: 10
```

仅处理编译错误。Guard 确保每个构建修复落地时测试仍然通过。

### 6. 从调试发现中修复

```
# Step 1: Hunt bugs
/autoresearch:debug
Scope: src/**/*.ts
Iterations: 15

# Step 2: Fix what was found
/autoresearch:fix --from-debug
Guard: npm test
Iterations: 30
```

读取最新调试会话的发现结果，按严重程度（Critical 优先）逐一处理。快捷方式：`/autoresearch:debug --fix`。

### 7. 使用 guard 防止回退的修复

```
/autoresearch:fix
Target: tsc --noEmit
Guard: npm test
```

在修复类型错误的同时确保测试套件不回退。每个候选修复必须同时通过 verify 和 guard 才会被保留。

### 8. 指定目标——mypy（Python）

```
/autoresearch:fix --target "mypy app/ --strict"
Guard: pytest
Iterations: 25
```

以严格模式的 mypy 作为验证命令。每次迭代修复一个 mypy 违规，Guard 确保 pytest 保持通过。

### 9. 修复 Python 类型错误

```
/autoresearch:fix --category type
Target: mypy app/ --strict
Guard: pytest
Iterations: 20
```

组合使用：类别过滤缩小焦点，显式目标指向 mypy，guard 保持测试套件干净。

### 10. 修复 Go staticcheck

```
/autoresearch:fix --target "go vet ./... && staticcheck ./..."
Guard: go test ./...
Iterations: 15
```

将 `go vet` 和 `staticcheck` 合并为单个验证命令。每次迭代修复一个违规，同时保持测试通过。

### 11. 修复 Rust clippy 警告

```
/autoresearch:fix --target "cargo clippy -- -D warnings"
Guard: cargo test
Iterations: 20
```

将每个 clippy 警告视为错误（`-D warnings`）。自动回滚任何引入新警告或导致测试失败的修复。

### 12. 修复 CI/CD 流水线

```
/autoresearch:fix
Target: gh run view --log-failed
Scope: .github/workflows/*.yml
```

从 GitHub Actions 读取 CI 失败日志并修复工作流配置错误。在依赖升级或运行器变更后特别有用。

---

## 示例会话输出

```
> /autoresearch:fix

[Phase 1] Detected: 47 test failures, 12 type errors, 3 lint errors
[Phase 2] Priority: types first (may cascade-fix test failures)

[Iteration 1] Fix: auth.ts:42 — add return type annotation
  delta: -2 errors | guard: pass | STATUS: KEEP

[Iteration 2] Fix: db.ts:15 — handle nullable column
  delta: -1 error | guard: pass | STATUS: KEEP

[Iteration 3] Fix: api.test.ts — fix expected status 200→201
  delta: -3 errors | guard: pass | STATUS: KEEP

[Iteration 4] Fix: auth.test.ts — wrong approach
  delta: 0 errors | guard: - | STATUS: DISCARD (reverted)

...

=== Fix Complete (23 iterations) ===
Baseline: 62 errors → Final: 3 errors (-95.2%)
Keeps: 19 | Discards: 3 | Reworks: 1
Blocked: 1 (circular dependency — escalated to /autoresearch:debug)
```

---

## 链式调用模式

### debug → fix（查找并修复）

```bash
# Step 1: Find all bugs
/autoresearch:debug
Scope: src/**/*.ts
Iterations: 15

# Step 2: Fix what was found
/autoresearch:fix --from-debug
Guard: npm test
Iterations: 30

# Or use the shortcut:
/autoresearch:debug --fix
Iterations: 30
```

### security → fix（发版前加固）

```bash
# Step 1: Find vulnerabilities
/autoresearch:security
Scope: src/**/*.ts
Iterations: 15

# Step 2: Fix Critical/High findings
/autoresearch:fix --from-debug
Guard: npm test
Iterations: 20

# Step 3: Re-audit to confirm fixes landed
/autoresearch:security --diff
Iterations: 10

# Step 4: Ship when clean
/autoresearch:ship --type code-release
```

### predict → fix（主动加固）

```bash
# Step 1: Find edge cases before they hit production
/autoresearch:scenario --domain software --focus edge-cases
Scope: src/upload/**/*.ts

# Step 2: Hunt bugs in discovered edge cases
/autoresearch:debug
Symptom: Edge cases from scenario — concurrent uploads, large files, network drops

# Step 3: Fix everything found
/autoresearch:fix --from-debug
Guard: npm test
```

### fix → ship（绿色即部署）

```bash
# Step 1: Fix everything
/autoresearch:fix
Guard: npm test
Iterations: 30

# Step 2: Ship once green
/autoresearch:ship --type code-pr --auto
```

---

## 输出结构

每次修复会话创建一个结构化文件夹：

```
fix/
└── 260318-1045-fix-type-errors-auth-module/
    ├── fix-results.tsv     迭代日志：尝试的修复、delta、状态（KEEP/DISCARD）
    ├── summary.md          最终错误数、基线与最终对比、保留/丢弃统计
    └── blocked.md          无法干净修复的项目——需要人工审查
```

### fix-results.tsv 列说明

| 列 | 描述 |
|--------|-------------|
| iteration | 迭代编号 |
| file | 修改的文件 |
| description | 修复内容 |
| error_delta | 错误数变化（负值表示改善） |
| guard_status | pass / fail / skip |
| status | KEEP / DISCARD / REWORK |

### blocked.md

`blocked.md` 中的条目是循环尝试但无法干净解决的修复——通常是循环依赖、需要安装依赖才能解决的缺失类型定义，或需要架构决策的错误。这些项目会被上报进行人工审查或后续的 `/autoresearch:debug` 会话。

---

## 使用技巧

**对未知代码库使用无边界模式。** 让修复器不设迭代上限地运行——错误归零时它会自动停止。添加 `--guard` 防止回退。

**有截止日期时使用 `--category`。** 如果需要在 PR 合并前让测试通过，`--category test` 会忽略类型噪音，专注于失败的测试套件。

**在调试会话后链式调用。** `--from-debug` 比自动检测更聚焦——它处理已排序的 bug 列表，而非每次迭代重新扫描。

**Guard 是你的安全网。** 修复类型或 lint 时务必设置 `Guard: npm test`（或等效命令）——级联修复有时会破坏行为。

**每次运行后检查 blocked.md。** 其中的条目通常指向更深层的架构问题。在下一次修复冲刺前，将它们路由到 `/autoresearch:debug` 进行调查。

**单独修复构建错误。** 如果构建已损坏，先运行 `--category build`。一旦编译成功，许多测试和类型错误将自行消失。
