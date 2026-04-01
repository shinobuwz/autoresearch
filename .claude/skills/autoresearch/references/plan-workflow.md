# 计划工作流 —— /autoresearch:plan

将文字目标转换为经过验证、可立即执行的 autoresearch 配置。

**输出：** 一个完整的 `/autoresearch` 调用，包含 Scope、Metric、Direction 和 Verify —— 所有内容在启动前均已验证。

## 触发条件

- 用户调用 `/autoresearch:plan`
- 用户说"帮我设置 autoresearch"、"规划一次 autoresearch 运行"、"我的指标应该是什么"

## 工作流

### 第 1 阶段：捕获目标

**关键 —— 阻塞性前提条件：** 如果没有内联提供目标，你**必须**使用 `AskUserQuestion` 来捕获它。不要跳过此步骤，不要在没有目标的情况下进入第 2 阶段。

```
AskUserQuestion:
  question: "What do you want to improve? Describe your goal in plain language."
  header: "Goal"
  options:
    - label: "Code quality"
      description: "Tests, coverage, type safety, linting, bundle size"
    - label: "Performance"
      description: "Response time, build speed, Lighthouse score, memory usage"
    - label: "Content"
      description: "SEO score, readability, word count, keyword density"
    - label: "Refactoring"
      description: "Reduce LOC, eliminate patterns, simplify architecture"
```

如果用户直接提供目标文本，跳到第 2 阶段。

### 第 2 阶段：分析上下文

1. 读取代码库结构（package.json、项目文件、测试配置）
2. 识别领域：后端、前端、ML、内容、DevOps 等
3. 检测现有工具：测试运行器、Linter、打包器、基准脚本
4. 根据目标 + 工具推断可能的指标候选项

### 第 3 阶段：定义范围

根据代码库分析展示范围选项：

```
AskUserQuestion:
  question: "Which files should autoresearch be allowed to modify?"
  header: "Scope"
  options:
    - label: "{inferred_scope_1}"
      description: "{file count} files — {rationale}"
    - label: "{inferred_scope_2}"
      description: "{file count} files — {rationale}"
    - label: "Entire project"
      description: "All source files (use with caution)"
```

**范围验证规则：**
- 范围必须解析为至少 1 个文件（运行 glob，确认匹配）
- 如果范围超过 50 个文件则发出警告（Agent 上下文可能有困难）
- 如果范围同时包含测试文件和源文件则发出警告（建议分开）

### 第 4 阶段：定义指标

这是关键步骤。指标必须是**机械化**的 —— 可从命令输出中提取为单个数字。

根据目标 + 工具展示指标选项：

```
AskUserQuestion:
  question: "What number tells you if things got better? Pick the mechanical metric."
  header: "Metric"
  options:
    - label: "{metric_1} (Recommended)"
      description: "{what it measures} — extracted via: {command snippet}"
    - label: "{metric_2}"
      description: "{what it measures} — extracted via: {command snippet}"
    - label: "{metric_3}"
      description: "{what it measures} — extracted via: {command snippet}"
```

**指标验证规则（关键）：**

| 检查 | 通过 | 失败 |
|------|------|------|
| 输出数字 | `87.3`、`0.95`、`42` | `PASS`、`looks good`、`✓` |
| 可由命令提取 | `grep`、`awk`、`jq` | 需要人工判断 |
| 确定性 | 相同输入 → 相同输出 | 随机、不稳定、时间依赖 |
| 快速 | < 30 秒 | > 2 分钟 |

如果指标验证失败，解释原因并建议替代方案。**在指标机械化之前不要继续。**

### 第 4.5 阶段：定义 Guard（可选）

询问用户是否需要 guard 命令来防止回归：

```
AskUserQuestion:
  question: "Do you want a guard command? This is a safety net that must ALWAYS pass — it prevents breaking existing behavior while optimizing."
  header: "Guard"
  options:
    - label: "Yes — run tests as guard (Recommended)"
      description: "{detected_test_command} must pass for every kept change"
    - label: "Yes — custom guard"
      description: "I'll provide my own guard command"
    - label: "No guard needed"
      description: "Skip — the metric is enough (e.g., test coverage where tests ARE the metric)"
```

**Guard 建议规则：**
- 如果指标是性能/基准/包大小 → 建议将 `{test_command}` 作为 guard
- 如果指标是 Lighthouse/可访问性 → 建议将 `{test_command}` 作为 guard
- 如果指标是重构（LOC 减少）→ 建议 `{test_command} && {typecheck_command}` 作为 guard
- 如果指标**就是**测试（覆盖率、通过数）→ 建议"不需要 guard"作为默认值
- 如果未检测到测试运行器 → 建议"不需要 guard"并附加说明

**Guard 验证：** 如果设置了 guard，运行一次以确认它在当前代码库上通过。如果失败，在继续之前帮助用户修复。

### 第 5 阶段：定义方向

```
AskUserQuestion:
  question: "Is a higher or lower number better for your metric?"
  header: "Direction"
  options:
    - label: "Higher is better"
      description: "Coverage %, score, count of passing tests, throughput"
    - label: "Lower is better"
      description: "Error count, response time, bundle size, LOC"
```

### 第 6 阶段：定义 Verify 命令

构建满足以下条件的验证命令：
1. 运行工具/测试/基准
2. 将指标提取为单个数字
3. 成功时退出代码为 0，崩溃时为非零

展示构建好的命令：

```
AskUserQuestion:
  question: "This is the verify command I'll run each iteration. Does this look right?"
  header: "Verify"
  options:
    - label: "Looks good, use this (Recommended)"
      description: "{full_verify_command}"
    - label: "Modify it"
      description: "I'll adjust the command"
    - label: "I have my own command"
      description: "Let me provide a custom verify command"
```

**Verify 验证（强制 —— 运行后再接受）：**

1. 在当前代码库上**试运行** verify 命令
2. 确认它以退出代码 0 退出
3. 确认输出包含可解析的数字
4. 记录基线指标值
5. 如果试运行失败 → 显示错误，请用户修复，重新验证

```
Dry run result:
  Exit code: {0 or error}
  Output snippet: {relevant line}
  Extracted metric: {number}
  Baseline: {number}
  Status: ✓ VALID / ✗ INVALID — {reason}
```

**如果 verify 命令试运行失败，不要继续。** 帮助用户修复它。

### 第 7 阶段：确认并启动

展示完整配置：

```markdown
## Autoresearch Configuration

**Goal:** {user's goal}
**Scope:** {glob pattern}
**Metric:** {metric name} ({direction})
**Verify:** `{command}`
**Guard:** `{guard_command}` *(or "none")*
**Baseline:** {value from dry run}

### Ready-to-use command:

/autoresearch
Goal: {goal}
Scope: {scope}
Metric: {metric} ({direction})
Verify: {verify_command}
Guard: {guard_command}
```

如果未设置 guard，从输出中省略 Guard 行。

然后询问：

```
AskUserQuestion:
  question: "Configuration validated. How do you want to run it?"
  header: "Launch"
  options:
    - label: "Launch now — unlimited (Recommended)"
      description: "Start /autoresearch immediately, loop until interrupted"
    - label: "Launch now — bounded"
      description: "Run a fixed number of iterations (I'll ask how many)"
    - label: "Copy config only"
      description: "Just show me the command, I'll run it myself later"
```

如果"立即启动 — 无限"：使用配置调用 `/autoresearch`。
如果"立即启动 — 有界"：询问迭代次数，然后在内联配置中带 `Iterations: N` 调用 `/autoresearch`。
如果"仅复制配置"：输出可粘贴的命令块并停止。

## 指标建议数据库

根据检测到的领域/工具作为起点使用：

### 代码质量
| 目标模式 | 指标 | Verify 模板 |
|---------|------|------------|
| 测试覆盖率 | 覆盖率 % | `{test_runner} --coverage \| grep "All files"` |
| 类型安全 | `any` 数量 | `grep -r ":\s*any" {scope} --include="*.ts" \| wc -l` |
| Lint 错误 | 错误数 | `{linter} {scope} 2>&1 \| grep -c "error"` |
| 构建错误 | 错误数 | `{build_cmd} 2>&1 \| grep -c "error"` |

### 性能
| 目标模式 | 指标 | Verify 模板 |
|---------|------|------------|
| 包大小 | KB 大小 | `{build_cmd} 2>&1 \| grep "First Load JS"` |
| 响应时间 | 毫秒 | `{bench_cmd} \| grep "p95"` |
| Lighthouse | 0-100 分 | `npx lighthouse {url} --output json --quiet \| jq '.categories.performance.score * 100'` |
| 构建时间 | 秒 | `time {build_cmd} 2>&1 \| grep real` |

### 内容
| 目标模式 | 指标 | Verify 模板 |
|---------|------|------------|
| 可读性 | Flesch 分数 | `node scripts/readability.js {file}` |
| 字数 | 字数 | `wc -w {scope}` |
| SEO 分数 | 0-100 分 | `node scripts/seo-score.js {file}` |

### 重构
| 目标模式 | 指标 | Verify 模板 |
|---------|------|------------|
| 减少 LOC | 行数 | `{test_cmd} && find {scope} -name "*.ts" \| xargs wc -l \| tail -1` |
| 降低复杂度 | 圈复杂度 | `npx complexity-report {scope} \| grep "average"` |
| 消除模式 | 模式数量 | `grep -r "{pattern}" {scope} \| wc -l` |

## 错误恢复

| 错误 | 恢复 |
|------|------|
| 未检测到测试运行器 | 询问用户提供测试命令 |
| Verify 命令失败 | 显示错误，建议修复，重新验证 |
| 指标不可解析 | 建议添加 `grep`/`awk` 以提取数字 |
| 范围解析为 0 个文件 | 显示 glob 结果，请用户修复模式 |
| 范围太宽（>100 个文件） | 建议缩小，警告上下文限制 |

## 反模式

- **不要接受主观指标** —— "看起来更好"不是指标
- **不要跳过试运行** —— 始终验证 verify 命令有效
- **不要建议未经测试的 verify 命令** —— 先运行它
- **不要用问题淹没用户** —— 所有阶段总共最多 5-6 个问题
- **不要在没有明确用户同意的情况下自动启动** —— 始终在第 7 阶段确认
