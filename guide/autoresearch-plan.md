# /autoresearch:plan — 配置向导

将一个自然语言目标转化为经过验证、可立即执行的 autoresearch 配置。

---

## 它解决的问题

直接运行 `/autoresearch` 需要三个输入：**Scope**、**Metric** 和 **Verify**。配置错误会白白浪费整次运行：

- **Scope 过宽** — 修改了错误的文件，迭代缓慢
- **Metric 不可机械测量** — Claude 无法衡量进度，循环卡住
- **Verify 命令损坏** — 每次迭代都失败，什么也落不了地
- **方向错误** — higher/lower 混淆导致循环反向优化

最难的部分不是循环本身——而是正确定义 Scope、Metric 和 Verify。plan 向导通过扫描代码库、建议合理默认值，并在你投入长时间运行前对 verify 命令进行试运行，来消除这种冷启动摩擦。

---

## 工作原理 — 7 步向导流程

```
Step 1  Capture goal       Plain-language input ("Make the API faster")
Step 2  Scan codebase      Detect tooling: test runners, build tools, linters
Step 3  Suggest scope      File globs → validate at least 1 file resolves
Step 4  Suggest metric     Mechanical metric → validate it outputs a number
Step 5  Determine direction Higher or lower is better?
Step 6  Dry-run verify     Run the verify command on your current codebase
Step 7  Present config     Ready-to-paste /autoresearch block
```

向导仅在必要时才会提出澄清问题。对于知名工具链（Jest、pytest、cargo、tsc），它会直接提出默认值而无需询问。

---

## 关键门控

向导必须所有三个门控都通过才会继续执行：

| 门控 | 要求 | 重要性 |
|------|-------------|----------------|
| **Metric** | 必须输出可解析的数字 | 循环每次迭代需要数值基线和 delta |
| **Verify** | 试运行必须以 0 退出 | 损坏的 verify 命令会让每次修复尝试看起来都像失败 |
| **Scope** | 必须解析出至少 1 个文件 | 空范围 = 没有文件可修改 |

如果任何门控失败，向导会解释原因并建议修正后的命令。

---

## 用法

```
# 交互模式——Claude 询问你的目标
/autoresearch:plan

# 内联目标
/autoresearch:plan Increase test coverage to 95%

# 较长的内联目标
/autoresearch:plan Make the API respond faster

# 特定目标
/autoresearch:plan Reduce bundle size below 200KB
```

---

## 示例

### 1. 基本目标——测试覆盖率

```
> /autoresearch:plan Increase test coverage to 95%

[Context]  Detected: Jest, TypeScript, 84 source files
[Scope]    src/**/*.ts, src/**/*.test.ts (84 + 31 files)
[Metric]   Coverage % from Jest (higher is better)
[Verify]   npx jest --coverage --silent 2>&1 | grep "All files" | awk '{print $4}'
[Dry run]  ✓ Exit 0 — Baseline: 72.3%

Ready-to-use:

  /autoresearch
  Goal: Increase test coverage to 95%
  Scope: src/**/*.ts, src/**/*.test.ts
  Metric: coverage % (higher is better)
  Verify: npx jest --coverage --silent 2>&1 | grep "All files" | awk '{print $4}'

Launch now? → [Unlimited] [Bounded] [Copy only]
```

### 2. 性能目标——API 延迟

```
> /autoresearch:plan Make the API respond faster

[Context]  Detected: Node.js, Express, custom bench script
[Scope]    src/api/**/*.ts, src/services/**/*.ts (23 files)
[Metric]   p95 response time in ms (lower is better)
[Verify]   npm run bench:api | grep "p95"
[Dry run]  ✓ Exit 0 — Baseline: 187ms
```

### 3. 覆盖率目标——Python

```
> /autoresearch:plan Improve pytest coverage

[Context]  Detected: pytest, FastAPI, 56 source files
[Scope]    tests/**/*.py, app/**/*.py (56 + 22 files)
[Metric]   Coverage % from pytest (higher is better)
[Verify]   pytest --cov=app 2>&1 | grep "TOTAL" | awk '{print $4}'
[Dry run]  ✓ Exit 0 — Baseline: 68%
```

### 4. 包大小目标

```
> /autoresearch:plan Reduce bundle size below 200KB

[Scope]    src/**/*.tsx, src/**/*.ts (127 files)
[Metric]   Bundle size in KB (lower is better)
[Verify]   npm run build 2>&1 | grep "First Load JS" | awk '{print $4}'
[Dry run]  ✓ Exit 0 — Baseline: 287KB

Ready-to-use:

  /autoresearch
  Goal: Reduce bundle size below 200KB
  Scope: src/**/*.tsx, src/**/*.ts
  Metric: bundle size in KB (lower is better)
  Verify: npm run build 2>&1 | grep "First Load JS" | awk '{print $4}'
```

### 5. 内容质量目标——博客 SEO

```
> /autoresearch:plan Improve blog SEO scores

[Context]  Detected: Markdown blog posts, custom scoring script
[Scope]    content/blog/*.md (12 files)
[Metric]   Average SEO score across posts (higher is better)
[Verify]   node scripts/seo-score.js content/blog/ | grep "average" | awk '{print $2}'
[Dry run]  ✓ Exit 0 — Baseline: 64
```

### 6. 安全目标

```
> /autoresearch:plan Eliminate all any types (TypeScript security hygiene)

[Context]  Detected: TypeScript 5.x, 147 source files
[Scope]    src/**/*.ts, src/**/*.tsx (147 files)
[Metric]   Count of `any` type annotations (lower is better)
[Verify]   grep -r ":\s*any" src/ --include="*.ts" --include="*.tsx" | wc -l | tr -d ' '
[Dry run]  ✓ Exit 0 — Baseline: 34
```

### 7. 多语言项目

```
> /autoresearch:plan Reduce Docker image size

[Context]  Detected: Dockerfile, .dockerignore, Node.js app
[Scope]    Dockerfile, .dockerignore (2 files)
[Metric]   Image size in MB (lower is better)
[Verify]   docker build -t bench . -q 2>&1 && docker images bench --format "{{.Size}}" | sed 's/MB//'
[Dry run]  ✓ Exit 0 — Baseline: 487
```

### 8. 复杂指标——Lighthouse 性能

```
> /autoresearch:plan Improve page load speed

[Context]  Detected: Next.js, React, Tailwind, 23 components
[Scope]    src/app/**/*.tsx, src/components/**/*.tsx (41 files)
[Metric]   Lighthouse performance score 0-100 (higher is better)
[Verify]   npx lighthouse http://localhost:3000 --output json --quiet | jq '.categories.performance.score * 100'
[Dry run]  ✓ Exit 0 — Baseline: 68
```

---

## 向导输出示例

所有门控通过后，向导呈现一个可直接粘贴的配置块：

```
=== Autoresearch Config ===

  /autoresearch
  Goal: Reduce bundle size below 200KB
  Scope: src/**/*.tsx, src/**/*.ts
  Metric: bundle size in KB (lower is better)
  Verify: npm run build 2>&1 | grep "First Load JS" | awk '{print $4}'
  Guard: npm test

Baseline: 287KB
Direction: lower is better
Dry run: ✓ passed

Launch now? → [Unlimited] [Bounded: 20 iterations] [Copy only]
```

选择 **Unlimited** 立即启动循环；**Bounded** 提示输入迭代次数；**Copy only** 将配置块放入剪贴板。

---

## 链式调用模式

### plan → loop

```bash
# Step 1: Figure out the right config
/autoresearch:plan
Goal: Reduce API response times

# Step 2: Run the loop with the wizard's output
/autoresearch
Iterations: 50
Goal: Reduce p95 API response time to under 100ms
Scope: src/api/**/*.ts
Metric: p95 latency in ms (lower is better)
Verify: npm run bench:api | grep "p95"
Guard: npm test
```

### plan → loop → ship

```bash
# Step 1: Validate config
/autoresearch:plan
Goal: Reduce bundle size below 200KB

# Step 2: Run until target is hit
/autoresearch
Iterations: 30
Goal: Reduce bundle size below 200KB
Scope: src/**/*.tsx, src/**/*.ts
Metric: bundle size in KB (lower is better)
Verify: npm run build 2>&1 | grep "First Load JS" | awk '{print $4}'

# Step 3: Ship the result
/autoresearch:ship --type code-pr --auto
```

---

## 使用技巧

### 何时不需要 plan 向导

| 场景 | 建议 |
|-----------|----------------|
| 已知确切的 metric/verify 命令 | 直接使用 `/autoresearch`，跳过向导 |
| 熟悉 autoresearch 格式 | 复制过去的配置，按需调整 |
| 单文件范围，指标显而易见 | 直接调用更快 |

### 何时必须使用 plan 向导

| 场景 | 建议 |
|-----------|----------------|
| 首次使用 autoresearch | 使用向导——了解格式 |
| 不确定用什么指标 | 向导为你的技术栈建议选项 |
| 希望在过夜运行前验证配置 | 向导在你提交前进行试运行 |
| 新代码库，工具链未知 | 向导扫描并提出工具链感知的默认值 |
| 运行无边界模式——需要高置信度 | 向导在 50+ 次迭代前消除配置错误 |

---

## 常见问题

**Q：如果我的 verify 命令输出的不只是一个数字怎么办？**
向导会帮你通过 `grep`、`awk` 或 `jq` 提取数字。输出必须是单个可解析的浮点数或整数。

**Q：如果试运行失败怎么办？**
向导会解释失败原因并建议修正后的命令。常见原因：命令未安装、服务器未运行、输出格式已变更。

**Q：能否在向导完成后添加 Guard？**
可以。向导会根据检测到的测试建议一个 Guard，你可以接受、修改或省略。

**Q：如果我的 scope 解析出 0 个文件怎么办？**
向导会拒绝并要求你扩大 glob 或检查路径。零文件范围意味着没有任何修改可以落地。

**Q：能否重新运行向导来调整配置？**
可以。随时运行 `/autoresearch:plan`，每次运行相互独立。

**Q：向导会提交任何内容吗？**
不会。向导是只读的——它只进行扫描和验证。在你启动循环之前，没有任何内容会被修改。
