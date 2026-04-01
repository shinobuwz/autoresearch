# /autoresearch — 自主循环

## 功能说明

`/autoresearch` 是核心命令。它运行一个自主的"修改 → 验证 → 保留/丢弃"循环，可无限执行，也可在指定迭代次数后结束。你提供一个目标、一个允许修改的文件范围、一个输出数字指标的 Shell 命令，以及一个可选的守护命令（Guard）以保持绿灯。Claude 随后选择最高影响力的变更并提交，测量结果，然后保留改进或回滚提交——如此循环，直到目标达成或迭代次数耗尽。它从自身历史中学习：早期迭代中奏效的方法会指导后续尝试。最终产出是可累积的、有文档记录的进展，每次变更都在一个干净的 git 分支上，随时可查看、摘取或回滚。

---

## 完整语法

```
/autoresearch
Goal:       <你想要改进的内容>
Scope:      <Claude 可修改的文件 glob>
Metric:     <要跟踪的数字> (<方向>)
Verify:     <输出包含该指标的 Shell 命令>
Guard:      <可选命令，必须始终通过>
Iterations: <可选数字——省略则无限>
```

除 `Goal` 外，当上下文明确时其余字段均为可选，但提供所有字段能获得最可靠的运行结果。

### 配置参考

| 字段 | 是否必填 | 说明 |
|-------|----------|-------------|
| `Goal` | 是 | 目标的自然语言描述。尽量包含具体数字（"达到 90%"、"低于 200KB"）。 |
| `Scope` | 建议填写 | Claude 可读取和修改的文件 glob 模式，多个 glob 用逗号分隔。省略则允许访问整个仓库。 |
| `Metric` | 建议填写 | 被跟踪的数字。附加 `(higher is better)` 或 `(lower is better)` 以设定方向。 |
| `Verify` | 建议填写 | 标准输出中包含指标值的 Shell 命令。Claude 会自动从输出中解析数字。 |
| `Guard` | 可选 | 每次保留变更后必须以 0 退出的 Shell 命令。失败则触发重做后再接受变更。 |
| `Iterations` | 可选 | 整数。省略则无限。在需要限时冲刺或 CI 安全运行时添加。 |

---

## 每次迭代的执行过程

1. Claude 读取代码库、git 历史和历次迭代结果日志
2. 根据之前成功（和失败）的经验，选择最高影响力的变更
3. 做出一个原子性变更——可用一句话解释清楚
4. 提交，确保回滚干净
5. 运行你的 `Verify` 命令并提取指标值
6. 运行 `Guard`（如已设置）
7. 决策：
   - 指标改善 + Guard 通过 → **保留**
   - 指标变差 → 自动执行 `git revert`
   - Guard 失败 → 重做变更（最多 2 次），若仍失败则丢弃
8. 记录结果（增量、保留/丢弃、备注），进入下一次迭代

---

## 示例

### 软件工程示例

#### 提升测试覆盖率——无界

```
/autoresearch
Goal: Increase test coverage from 72% to 90%
Scope: src/**/*.test.ts, src/**/*.ts
Metric: coverage % (higher is better)
Verify: npm test -- --coverage | grep "All files"
```

Claude 逐一添加测试。每次迭代：编写测试 → 运行覆盖率检测 → 百分比上升则保留 → 否则丢弃 → 循环直到 90% 或被中止。

---

#### 提升测试覆盖率——有界（20 次迭代）

```
/autoresearch
Iterations: 20
Goal: Increase test coverage from 72% to 90%
Scope: src/**/*.test.ts, src/**/*.ts
Metric: coverage % (higher is better)
Verify: npm test -- --coverage | grep "All files"
```

适合专注冲刺，或需要在 CI 步骤中执行固定次数改进循环时使用。

---

#### 减小包体积

```
/autoresearch
Iterations: 15
Goal: Reduce production bundle size below 200KB
Scope: src/**/*.tsx, src/**/*.ts
Metric: bundle size in KB (lower is better)
Verify: npm run build 2>&1 | grep "First Load JS"
Guard: npm test
```

Claude 尝试 tree-shaking 未使用的导入、懒加载路由、替换重型库、代码分割——每次迭代一个变更。Guard 确保整个过程中测试始终保持绿灯。

---

#### 修复不稳定测试

```
/autoresearch
Iterations: 10
Goal: Zero flaky tests — all tests pass 5 consecutive runs
Scope: src/**/*.test.ts
Metric: failure count across 5 runs (lower is better)
Verify: for i in {1..5}; do npm test 2>&1; done | grep -c "FAIL"
```

每次迭代运行完整测试套件 5 次并统计失败次数。Claude 每次迭代针对抖动率最高的测试进行修复。

---

#### 性能优化——API p95 延迟

```
/autoresearch
Goal: API response time under 100ms (p95)
Scope: src/api/**/*.ts, src/services/**/*.ts
Metric: p95 response time in ms (lower is better)
Verify: npm run bench:api | grep "p95"
Guard: npm test
```

无界运行——直到 p95 降至 100ms 以下。添加 `Iterations: 10` 可进行 30 分钟的冲刺。

---

#### 消除 TypeScript `any` 类型

```
/autoresearch
Iterations: 25
Goal: Eliminate all TypeScript `any` types
Scope: src/**/*.ts
Metric: count of `any` occurrences (lower is better)
Verify: grep -r ":\s*any" src/ --include="*.ts" | wc -l
Guard: tsc --noEmit
```

Claude 每次迭代将一个 `any` 替换为合适的类型。Guard 确保在修复现有问题的同时不引入新的类型错误。

---

#### 减少代码行数

```
/autoresearch
Iterations: 20
Goal: Reduce lines of code in src/services/ by 30% while keeping all tests green
Scope: src/services/**/*.ts
Metric: LOC count (lower is better)
Verify: npm test && find src/services -name "*.ts" | xargs wc -l | tail -1
```

`Verify` 命令先运行测试——如果测试失败，输出中不会包含干净的 LOC 数字，Claude 将其视为 Guard 失败。优雅的双重保障。

---

#### 提升 Lighthouse 分数

```
/autoresearch
Goal: Improve Lighthouse performance score to 95+
Scope: src/components/**/*.tsx, src/pages/**/*.tsx
Metric: Lighthouse performance score (higher is better)
Verify: npx lighthouse http://localhost:3000 --output=json --quiet | jq '.categories.performance.score * 100'
Guard: npx playwright test
```

Claude 迭代优化图片、渲染阻塞资源、布局偏移和字体加载——通过 Guard 保持 e2e 测试通过。

---

### Python 示例

#### 提升 pytest 覆盖率

```
/autoresearch
Iterations: 30
Goal: Increase pytest coverage from 68% to 90%
Scope: tests/**/*.py, app/**/*.py
Metric: coverage % (higher is better)
Verify: pytest --cov=app --cov-report=term-missing 2>&1 | grep "TOTAL" | awk '{print $4}'
```

每次迭代添加一个测试函数。Claude 优先针对 `--cov-report=term-missing` 输出中可见的未覆盖分支。

---

#### 减少 Django N+1 查询

```
/autoresearch
Iterations: 15
Goal: Eliminate N+1 queries — reduce total DB queries per request
Scope: app/views/**/*.py, app/models/**/*.py
Metric: total query count per request (lower is better)
Verify: python manage.py test --settings=settings.test 2>&1 | grep "queries" | awk '{print $1}'
Guard: pytest
```

Claude 添加 `select_related`、`prefetch_related` 和查询注解——每次迭代修复一个查询集。Guard 确保所有现有测试保持通过。

---

#### FastAPI 响应时间

```
/autoresearch
Iterations: 20
Goal: Reduce p95 response time to under 50ms
Scope: app/routers/**/*.py, app/services/**/*.py
Metric: p95 response time in ms (lower is better)
Verify: python scripts/bench_api.py | grep "p95"
Guard: pytest
```

针对慢速端点进行缓存、异步重构和数据库查询优化——每次迭代一个变更，测试始终受到保护。

---

### Go 示例

#### 提升 Go 测试覆盖率

```
/autoresearch
Iterations: 25
Goal: Increase test coverage to 85%
Scope: **/*.go
Metric: coverage % (higher is better)
Verify: go test ./... -coverprofile=cover.out && go tool cover -func=cover.out | grep "total:" | awk '{print $3}'
```

为未覆盖的函数生成测试用例，每次迭代一个。`coverprofile` 方式为 Claude 提供精确的行级数据以进行针对性覆盖。

---

#### 减小 Go 二进制体积

```
/autoresearch
Iterations: 10
Goal: Reduce compiled binary size
Scope: cmd/**/*.go, internal/**/*.go
Metric: binary size in MB (lower is better)
Verify: go build -o /tmp/bench ./cmd/server && ls -la /tmp/bench | awk '{print $5/1048576}'
Guard: go test ./...
```

Claude 尝试 `-ldflags="-s -w"`、移除未使用的依赖、消除死代码——每次变更都通过新鲜的二进制构建来衡量。

---

#### Go 基准优化

```
/autoresearch
Iterations: 20
Goal: Improve hot-path benchmark by 2x
Scope: internal/parser/**/*.go
Metric: ns/op from benchmark (lower is better)
Verify: go test -bench=BenchmarkParse -benchmem ./internal/parser/ | grep "BenchmarkParse" | awk '{print $3}'
Guard: go test ./...
```

针对热路径中的内存分配减少、接口规避和缓冲区复用——每次迭代一个微优化。

---

### Rust 示例

#### 提升 Rust 测试覆盖率

```
/autoresearch
Iterations: 20
Goal: Increase test coverage to 80%
Scope: src/**/*.rs
Metric: coverage % (higher is better)
Verify: cargo tarpaulin --out Stdout 2>&1 | grep "coverage" | awk '{print $2}'
```

使用 `cargo-tarpaulin` 进行行覆盖率检测。Claude 优先为未覆盖的 match 分支和错误路径添加 `#[test]` 函数。

---

#### 减少编译时间

```
/autoresearch
Iterations: 15
Goal: Reduce incremental compile time
Scope: src/**/*.rs, Cargo.toml
Metric: compile time in seconds (lower is better)
Verify: cargo build --timings 2>&1 | grep "Finished" | awk '{print $2}'
Guard: cargo test
```

Claude 针对大型单体模块、不必要的 proc-macro 依赖和 feature flag 膨胀进行拆分或移除——每次迭代处理一项。

---

#### Criterion 基准优化

```
/autoresearch
Iterations: 25
Goal: Reduce p95 request handling time
Scope: src/handlers/**/*.rs
Metric: ns/iter from criterion (lower is better)
Verify: cargo bench -- --output-format bencher 2>&1 | grep "bench:" | awk '{print $5}'
Guard: cargo test
```

Criterion 的统计输出为 Claude 提供稳定的基准进行比对。每次迭代针对一个分配路径或 clone 调用进行优化。

---

### 非代码示例

#### 销售邮件优化

```
/autoresearch
Iterations: 15
Goal: Improve cold email reply rate prediction score
Scope: content/email-templates/*.md
Metric: readability score + personalization token count (higher is better)
Verify: node scripts/score-email-template.js
```

Claude 迭代优化主题行、开场钩子、CTA 和个性化变量——保留在自定义评分器上得分更高的变更。

---

#### SEO 内容优化

```
/autoresearch
Goal: Maximize SEO score for target keywords
Scope: content/blog/*.md
Metric: SEO score from audit tool (higher is better)
Verify: node scripts/seo-score.js --file content/blog/target-post.md
```

Claude 调整标题、关键词密度、meta 描述和内部链接——每次迭代一个变更。可无限通宵运行，或添加 `Iterations: 25` 进行专注会话。

---

#### 营销落地页

```
/autoresearch
Iterations: 15
Goal: Maximize Flesch readability + keyword density for "AI automation"
Scope: content/landing-pages/ai-automation.md
Metric: readability_score * 0.7 + keyword_density_score * 0.3 (higher is better)
Verify: node scripts/content-score.js content/landing-pages/ai-automation.md
```

复合指标允许你给可读性赋予更高权重。Claude 在决定保留哪些变更时会尊重这一权重设置。

---

#### 职位描述清晰度与包容性

```
/autoresearch
Iterations: 15
Goal: Improve job descriptions — bias-free language, clear requirements, inclusive tone
Scope: content/job-descriptions/*.md
Metric: inclusivity score from textio-style checker (higher is better)
Verify: node scripts/jd-inclusivity-score.js
```

每次迭代针对一个有问题的短语、带性别色彩的词汇或模糊要求进行修改。支持一次处理整个职位描述文件目录。

---

## Guard 模式

### Guard 的工作原理

Guard 是一个 Shell 命令，在 Claude 想要保留的每次变更后必须以 0 退出。它与 `Verify` 分开运行。`Verify` 测量你正在优化的指标；Guard 则保护其他方面——通常是你的测试套件、类型检查器或 Linter。

**Guard 失败时的恢复流程：**

1. 指标改善，但 Guard 失败
2. Claude 立即回滚变更（`git revert`）
3. 读取 Guard 输出以了解哪里出了问题
4. 重做优化以避免回归（最多 2 次尝试）
5. 如果两次重做均失败 → 完全丢弃，进入下一次迭代

这意味着每次迭代结束时 Guard 绝不会处于失败状态。循环始终处于可工作状态。

### Guard 示例 1 — 减小包体积且不破坏测试

```
/autoresearch
Goal: Reduce bundle size below 200KB
Scope: src/**/*.tsx, src/**/*.ts
Metric: bundle size in KB (lower is better)
Verify: npm run build 2>&1 | grep "gzipped"
Guard: npm test
```

Claude 可以激进地删除代码以缩小包体积——Guard 捕获任何破坏测试断言的删除操作。

### Guard 示例 2 — 提升性能且不破坏类型

```
/autoresearch
Goal: Reduce response time under 100ms
Scope: src/api/**/*.ts, src/services/**/*.ts
Metric: p95 response time in ms (lower is better)
Verify: npm run bench | grep "p95"
Guard: tsc --noEmit && npm test
```

链式 Guard：类型必须编译通过，且测试必须通过。任一失败都会触发重做。

### Guard 示例 3 — 提升 Lighthouse 分数且不破坏 e2e

```
/autoresearch
Goal: Improve Lighthouse performance to 95+
Scope: src/**/*.tsx
Metric: Lighthouse score (higher is better)
Verify: npx lighthouse http://localhost:3000 --output=json --quiet | jq '.categories.performance.score * 100'
Guard: npx playwright test
```

Playwright e2e 测试能捕获单元测试会遗漏的视觉回归和交互问题——在修改布局和渲染代码时尤为重要。

---

## 有界 vs 无界

| | 有界（`Iterations: N`） | 无界（不填 `Iterations`） |
|---|---|---|
| **停止时机** | N 次迭代完成后 | 目标达成（或被中断） |
| **适合场景** | 限时冲刺、CI 任务、固定预算 | 通宵运行、最大化改进 |
| **可预测性** | 可精确估计运行时间 | 开放式 |
| **CI 使用** | 是——可放入流水线 | 仅在有外部超时的情况下 |
| **典型 N 值** | 10（快速）、20（标准）、50（深度） | 不适用 |
| **风险** | 可能未达到目标 | 可能无限运行 |

**使用建议：** 需要今天发布或在 CI 中运行时使用有界模式。需要最大化改进且可以通宵运行时使用无界模式。

---

## 何时使用 /autoresearch 而非其他命令

| 场景 | 命令 |
|-----------|---------|
| 有可量化指标需要改进 | `/autoresearch` |
| 不知道用哪个指标 | `/autoresearch:plan` |
| 测试失败、类型报错、Lint 飘红 | `/autoresearch:fix` |
| 怀疑有 Bug 但不知道在哪里 | `/autoresearch:debug` |
| 发布前的安全审查 | `/autoresearch:security` |
| 准备提交 PR 或部署 | `/autoresearch:ship` |
| 构建前想探索边界情况 | `/autoresearch:scenario` |
| 开始前想征询专家意见 | `/autoresearch:predict` |
| 优化的同时不破坏现有测试 | `/autoresearch` 配合 `Guard: npm test` |

---

## 技巧与反模式

### 技巧

**写一个精准的 Verify 命令。** 命令应输出恰好一个数字（或包含一个数字的行）。有噪声的输出没关系——Claude 会解析——但含有多个数字的模糊输出会导致读取错误。使用 `grep`、`awk` 或 `jq` 来隔离数值。

**从基准开始。** 在启动循环前先手动运行你的 `Verify` 命令，了解起点数字。这为 Claude 提供参考，也让你能对第一次迭代结果进行完整性检查。

**大胆使用 Guard。** 如果你在优化除测试通过率以外的任何指标，添加 `Guard: npm test`。代价是每次迭代多一次测试运行；收益是循环永不回归。

**先有界，后无界。** 先运行 `Iterations: 10` 观察循环在你的代码库上的表现——Claude 选择什么变更、增量有多大。如果看起来不错，再去掉限制。

**紧缩范围。** 窄范围（如 `src/api/**/*.ts`）比 `src/**` 给 Claude 更清晰的约束。广范围适合通宵无界运行，但在有界冲刺中可能导致意外变更。

**提交历史就是输出。** 每个保留的变更都是一次提交。运行结束后，`git log` 精确展示变更内容和原因。`git revert <hash>` 可干净地撤销任意单次变更。

### 反模式

**不要设置无法解析为数字的 Verify 命令。** 如果 `npm run build` 在出错时以非零退出，通过 `grep` 管道时构建失败会产生无输出——Claude 会陷入停滞。添加 `2>&1` 并先单独测试命令。

**不要使用耗时超过 10 分钟的 Guard。** 如果完整 e2e 套件需要 15 分钟，使用快速冒烟测试作为 Guard，将完整套件单独运行。Guard 过慢会使每次迭代代价极高。

**不要省略 Metric 方向。** 没有 `(higher is better)` 或 `(lower is better)`，Claude 只能猜测。请务必明确指定。

**不要设置相互矛盾的 Goal 和 Metric。** 如果 Goal 说"提升覆盖率"但 Metric 说"越低越好"，Claude 会朝错误方向优化。保持两者一致。

**不要在没有超时的情况下在 CI 中运行无界模式。** 用 CI 超时包裹，或使用 `Iterations: N`。CI 流水线中的无界循环可能一直运行到任务时限。

**不要使用会修改状态的 Verify 命令。** 如果基准脚本向数据库写入数据或向生产环境发送 HTTP 请求，每次迭代都会产生副作用。请使用隔离的基准环境或模拟数据。

---

## 相关指南

- [/autoresearch:plan](autoresearch-plan.md) — 需要帮助选择 Goal、Scope 和 Metric 时
- [/autoresearch:fix](autoresearch-fix.md) — 需要先修复错误才能开始优化时
- [命令链与组合](chains-and-combinations.md) — 将 `/autoresearch` 与 debug、security、ship 结合使用
- [高级模式](advanced-patterns.md) — 自定义验证脚本、MCP 集成、CI/CD
- [按领域分类的示例](examples-by-domain.md) — 覆盖软件、营销、DevOps、ML、HR 的完整示例
