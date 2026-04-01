<div align="center">

# /autoresearch:debug — 漏洞猎手

**作者：[Udit Goenka](https://udit.co)**

[![Version](https://img.shields.io/badge/version-1.8.1-blue.svg)](https://github.com/uditgoenka/autoresearch/releases)

</div>

---

科学方法与 autoresearch 循环的结合。`/autoresearch:debug` 不会止步于一个 bug——它通过迭代方式追踪所有 bug，提出可证伪的假设，每次迭代运行一个实验，记录已确认和已否定的结果，然后继续挖掘下一条线索，直到再无可查之处。每项发现都附有代码证据（文件:行号 + 复现步骤）。不记录任何理论推测，不将猜测登记为已确认。

---

## 工作原理 — 每次迭代的 7 阶段流程

调试循环的每次迭代都遵循相同的严格科学流程：

```
┌─────────────────────────────────────────────────────────────┐
│                    SETUP (once)                             │
│                                                             │
│  Run tests / lint / typecheck — collect baseline failures  │
│  Map the error surface and trace call chains               │
│  Build initial hypothesis queue                             │
├─────────────────────────────────────────────────────────────┤
│                    LOOP (N times or forever)                │
│                                                             │
│  1. GATHER     Collect symptoms: tests, lint, typecheck     │
│  2. RECON      Map error surface, trace call chains         │
│  3. HYPOTHESIZE  Form one falsifiable, testable hypothesis  │
│  4. TEST       Run ONE experiment (see techniques below)    │
│  5. CLASSIFY   Confirmed / Disproven / Inconclusive / Lead  │
│  6. LOG        Record to debug-results.tsv with severity    │
│  7. REPEAT     Next hypothesis or follow the new lead       │
└─────────────────────────────────────────────────────────────┘
```

每次迭代一个假设，每个假设一个实验。所有结果——包括已否定的——都会被记录并反馈到下一个循环。

---

## 7 种调查技术

每次迭代会针对当前假设选用最合适的技术：

| 技术 | 工作方式 |
|-----------|-------------|
| **Binary Search** | 将可疑代码一分为二，确定哪一半包含 bug，递归缩小范围直至精确定位 |
| **Differential Debugging** | 对比正常版本与异常版本、分支、配置或环境，隔离差异所在 |
| **Minimal Reproduction** | 将问题精简到仍能复现故障的最小用例 |
| **Trace Execution** | 端到端追踪实际代码路径，跟踪数据转换和状态变更 |
| **Pattern Search** | 使用 Grep 查找已知问题模式：缺少 await、未检查的 null、查询中的字符串拼接 |
| **Working Backwards** | 从故障点出发，沿调用栈向上追溯不变量被破坏的位置 |
| **Rubber Duck** | 逐步大声叙述代码路径——强制显式推理，暴露隐藏假设 |

---

## 所有标志位

| 标志位 | 用途 |
|------|---------|
| `--fix` | 追踪完 bug 后，自动切换到 `/autoresearch:fix` 修复所有发现的问题 |
| `--scope <glob>` | 将调查范围限制在特定文件（例如 `src/api/**/*.ts`） |
| `--symptom "<text>"` | 预填症状描述，跳过交互式提示 |
| `--severity <level>` | 最低报告严重级别（`critical`、`high`、`medium`、`low`） |

标志位可自由组合：

```
/autoresearch:debug --fix --scope src/api/**/*.ts --severity high
```

---

## 严重级别

| 级别 | 定义 |
|-------|-----------|
| **Critical** | 数据丢失、安全漏洞、认证绕过、生产中断、状态损坏 |
| **High** | 有用户影响的功能故障：静默失败、返回错误数据、合法输入导致崩溃 |
| **Medium** | 边界情况下的错误行为、性能下降、非关键路径缺少验证 |
| **Low** | 代码异味、轻微不一致、有优雅恢复的已记录错误、样式层面的逻辑问题 |

使用 `--severity high` 仅显示 High/Critical 级别的发现。默认记录所有级别。

---

## 示例

### 1. 交互模式（无参数）——Claude 询问问题所在

```
/autoresearch:debug
```

Claude 运行测试、lint 和类型检查，然后在构建假设队列前询问是否有额外上下文。

---

### 2. 预填症状的范围限定追踪

```
/autoresearch:debug
Scope: src/api/**/*.ts
Symptom: API returns 500 on POST /users
Iterations: 20
```

以已知入口点为起点，将 20 次迭代聚焦于 API 层。

---

### 3. 调试后自动修复

```
/autoresearch:debug --fix
```

追踪 bug 直至迭代耗尽，然后自动将发现结果移交给 `/autoresearch:fix` 进行修复。

---

### 4. API 500 错误

```
/autoresearch:debug
Scope: src/api/**/*.ts, src/middleware/**/*.ts
Symptom: POST /users returns 500 — stack trace shows TypeError in serializer
Iterations: 15
```

追踪请求生命周期：路由 → 中间件 → 处理器 → 序列化器 → 响应。

---

### 5. 间歇性登录失败

```
/autoresearch:debug
Scope: src/auth/**/*.ts, src/middleware/**/*.ts
Symptom: Login succeeds sometimes, fails with 401 on the same credentials
Iterations: 20
```

调查会话状态、JWT 生成差异、时钟偏斜和令牌存储竞态条件。

---

### 6. 内存泄漏排查

```
/autoresearch:debug
Scope: src/**/*.ts
Symptom: Node process memory grows 50MB/hour under normal load
Iterations: 25
```

搜索未关闭的流、累积的事件监听器、无淘汰机制的缓存以及被保留的闭包。

---

### 7. 性能回退

```
/autoresearch:debug
Scope: src/models/**/*.ts, src/api/**/*.ts
Symptom: Dashboard page went from 200ms to 4s after last deploy
Iterations: 20
```

检查 N+1 查询、最近变更中缺失的索引、移除的预加载以及新增的同步 I/O。

---

### 8. 爬虫失败

```
/autoresearch:debug
Scope: src/scraper/**/*.ts
Symptom: Scraper returns empty results for 30% of URLs since yesterday
Iterations: 15
```

调查选择器变更、限速响应、重定向处理以及 fetch 层中被吞掉的错误。

---

### 9. 数据库查询问题

```
/autoresearch:debug
Scope: src/models/**/*.ts, src/db/**/*.ts
Symptom: Slow queries on dashboard page, db CPU spiking to 80%
Iterations: 20
```

追踪缺少 await、N+1 模式、全表扫描、缺少分页以及事务持锁时间过长。

---

### 10. 生产事故快速定位

```
/autoresearch:debug --fix --severity high
Scope: src/**/*.ts
Symptom: Payment confirmations silently failing — transactions recorded but emails never sent
Iterations: 30
```

优先处理 Critical 和 High 级别发现。追踪完成后自动切换到修复模式。全范围扫描——支付、邮件、队列、工作进程。

---

### 11. 权限提升漏洞

```
/autoresearch:debug
Scope: src/auth/**/*.ts, src/middleware/**/*.ts
Symptom: Regular users can access /admin endpoints
Iterations: 15
```

检查中间件顺序、角色校验逻辑、路由定义中缺失的守卫以及通过路径操控绕过授权的情况。

---

### 12. 有边界的严重级别过滤扫描

```
/autoresearch:debug --severity critical
Scope: src/**/*.ts
Iterations: 40
```

在整个代码库运行 40 次迭代，但仅记录 Critical 级别发现——适用于发版前的紧急扫描。

---

## 示例会话输出

```
> /autoresearch:debug
> Iterations: 10

[Phase 1] Gathering symptoms...
  Tests: 3 failures | Lint: 0 errors | Types: 2 errors

[Iteration 1] Hypothesis: "db.insert() missing await at db.ts:88"
  → CONFIRMED HIGH — silent write failure on error path

[Iteration 2] Hypothesis: "JWT alg not validated at auth.ts:42"
  → CONFIRMED CRITICAL — algorithm confusion vulnerability

[Iteration 3] Hypothesis: "Rate limiting missing on /api/auth/login"
  → CONFIRMED MEDIUM — brute force possible

[Iteration 4] Hypothesis: "SQL injection via string concat in search"
  → DISPROVEN — parameterized queries used correctly

[Iteration 5] Hypothesis: "Type error from null return in getUserById"
  → CONFIRMED HIGH — crashes when user not found

[Iteration 6] Hypothesis: "Race condition in session store write"
  → INCONCLUSIVE — needs load test to reproduce reliably

[Iteration 7] Hypothesis: "Error swallowed in catch block at api.ts:201"
  → CONFIRMED MEDIUM — returns 200 on third-party timeout

[Iteration 8] Hypothesis: "Missing CORS header on /api/webhooks"
  → DISPROVEN — CORS configured correctly

[Iteration 9] Hypothesis: "Pagination off-by-one in list endpoint"
  → CONFIRMED LOW — last item duplicated across pages

[Iteration 10] Hypothesis: "Env var missing in production config"
  → CONFIRMED HIGH — SMTP_HOST undefined silently disables email

=== Debug Complete (10/10 iterations) ===
Bugs found: 7 (1 Critical, 3 High, 2 Medium, 1 Low)
Hypotheses: 10 tested (7 confirmed, 2 disproven, 1 inconclusive)
Files investigated: 18 / 47 in scope
```

---

## 链式调用模式

### debug → fix

先追踪，再修复：

```
# Step 1: Hunt bugs
/autoresearch:debug
Iterations: 20

# Step 2: Fix everything found
/autoresearch:fix --from-debug
Iterations: 40
```

或使用 `--fix` 一条命令完成：

```
/autoresearch:debug --fix
Iterations: 20
```

---

### predict → debug

在调查前先获取专家对可能故障点的意见：

```
# Step 1: Multi-persona prediction on where bugs hide
/autoresearch:predict
Question: Where are the most likely bugs in this auth system?
Personas: security-engineer, backend-engineer, qa-engineer

# Step 2: Debug with that context
/autoresearch:debug
Scope: src/auth/**/*.ts
Symptom: [informed by predict output]
```

---

### scenario → debug

先探索边界情况，再追踪其揭示的 bug：

```
# Step 1: Generate edge case scenarios
/autoresearch:scenario
Domain: software
Focus: payment processing edge cases

# Step 2: Debug the failures those scenarios surface
/autoresearch:debug
Scope: src/payments/**/*.ts
Symptom: [from scenario output]
```

---

### debug → fix → ship

完整的事故解决流水线：

```
# 1. Hunt bugs
/autoresearch:debug --severity high
Iterations: 20

# 2. Fix confirmed findings
/autoresearch:fix --from-debug
Iterations: 30

# 3. Ship when green
/autoresearch:ship --auto
```

---

## 输出结构

每次调试会话创建一个结构化文件夹：

```
debug/260318-1204-post-users-500-error/
├── findings.md          已确认的 bug，附代码证据和严重级别
├── eliminated.md        已否定的假设及推理过程
├── debug-results.tsv    所有迭代的机器可读日志
└── summary.md           执行摘要：总计、覆盖率、后续步骤
```

`findings.md` 每条 bug 的格式：

```markdown
### [HIGH] Missing await on db.insert()
- **Location:** src/db/users.ts:88
- **Symptom:** Silent write failure on error path — returns success, data never saved
- **Reproduction:** Call POST /users with valid payload while DB connection is slow
- **Code Evidence:**
  // Line 88 — missing await causes unhandled rejection
  db.insert(userData);  // should be: await db.insert(userData)
- **Fix:** Add await; wrap in try/catch to surface errors
```

---

## 已否定假设的价值

`eliminated.md` 不是失败日志——它是证据。每条已否定的假设：

- **缩小搜索空间** — 已排除的路径不会被重复调查
- **记录正确行为** — 确认哪些部分运行正常
- **防止未来的混淆** — 团队成员不会再去调查同样的死路
- **为下一个假设提供线索** — 已否定假设揭示了相邻代码的信息

一次有 6 个已否定假设和 4 个已确认发现的会话并不低效，而是彻底的。

---

## 使用技巧与常见模式

**从宽到窄。** 让前几次迭代广撒网。一旦错误面清晰后，再收窄 `--scope`。

**症状越精确，收敛越快。** 症状越具体，第一个假设越有针对性。模糊的症状意味着更多早期迭代被用于侦察。

**生产事故使用 `--severity high`。** 活跃事故期间跳过 Medium/Low——先找到并修复 Critical/High，稳定后再处理其余问题。

**面对不熟悉的代码库时与 predict 配合使用。** 先运行 `/autoresearch:predict` 获取专家假设，再将其作为起始症状传入。

**让 `--fix` 负责修复。** 不要在同一次会话中手动混合追踪和修复。找到所有 bug 后使用 `--fix` 标志位干净地移交。

**重新运行前检查 `eliminated.md`。** 修复后重新运行 debug 时，先回顾已否定的内容，避免冗余迭代。

**Inconclusive 发现需要复现步骤。** 如果某次迭代返回 Inconclusive，记录所需的环境条件，安排在满足这些条件（负载测试、特定时序、特定数据）时进行有针对性的重新运行。

---

<div align="center">

**作者：[Udit Goenka](https://udit.co)** | [GitHub](https://github.com/uditgoenka/autoresearch) | [Follow @iuditg](https://x.com/iuditg)

</div>
