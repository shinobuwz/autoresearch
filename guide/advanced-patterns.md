# 高级模式 — Guard、MCP、CI/CD 及更多

高级用户参考：guard 命令、自定义验证、MCP 集成、CI/CD 流水线以及循环背后的原则。

---

## Guard 命令

Guard 在你优化其他指标时防止回归。当你的指标本身不是测试套件时，请设置 Guard——否则你可能在一个维度改善的同时悄悄破坏了另一个维度。

**使用 Guard 的场景：** 优化包体积、Lighthouse 分数、查询性能，或任何本身无法捕获功能回归的指标。

### Guard 恢复流程

1. 指标改善，但 guard 命令失败
2. Claude 立即回滚变更
3. 读取 guard 输出以了解什么坏了
4. 重新设计优化方案以避免回归（最多 2 次尝试）
5. 如果 2 次尝试均失败——丢弃并继续

### 示例

```
# 优化包体积但不破坏测试
/autoresearch
Goal: Reduce bundle size below 200KB
Verify: npm run build 2>&1 | grep "gzipped"
Guard: npm test
```

```
# 优化性能但不破坏类型
/autoresearch
Goal: Reduce p95 response time to under 100ms
Verify: npm run bench:api | grep "p95"
Guard: tsc --noEmit && npm test
```

```
# 优化 Lighthouse 但不破坏 e2e 测试
/autoresearch
Goal: Lighthouse performance score 95+
Verify: npx lighthouse http://localhost:3000 --output=json --quiet | jq '.categories.performance.score * 100'
Guard: npx playwright test
```

```
# 多个 guard 命令——用 && 链接
/autoresearch
Goal: Reduce LOC by 30% in services module
Verify: wc -l src/services/**/*.ts | tail -1
Guard: npm test && tsc --noEmit && npx eslint src/
```

```
# Python：覆盖率 + mypy
/autoresearch
Goal: Increase pytest coverage to 90%
Verify: pytest --cov=app 2>&1 | grep "TOTAL" | awk '{print $4}'
Guard: mypy app/ --strict
```

---

## 自定义验证脚本

对于无法用单行表达的复杂指标，编写专用脚本。

**验证脚本规则：**
- 必须输出可解析数字（Claude 机械地提取）
- 必须是确定性的——相同输入每次产生相同输出
- 必须快速——30 秒以内；越快 = 每次会话实验越多
- 必须以 0 表示成功退出，非零表示失败

### Python 示例

```python
#!/usr/bin/env python3
# scripts/verify-coverage.py
import subprocess, re, sys

result = subprocess.run(
    ["npm", "test", "--", "--coverage"],
    capture_output=True, text=True
)

match = re.search(r'All files\s*\|\s*([\d.]+)', result.stdout)
if match:
    print(f"coverage: {match.group(1)}")
    sys.exit(0)
else:
    print("coverage: 0")
    sys.exit(1)
```

```
/autoresearch
Verify: python scripts/verify-coverage.py | grep "coverage"
```

### Node.js 示例

```javascript
// scripts/score-example.js — 自定义评分模板
const fs = require('fs');
const file = process.argv[2];
const content = fs.readFileSync(file, 'utf-8');

// 你的评分逻辑
const score = content.split('\n').filter(l => l.startsWith('- ')).length;

// 输出必须是单行上的单个数字
console.log(`SCORE: ${score}`);
process.exit(score > 0 ? 0 : 1);
```

### Shell 脚本示例

```bash
#!/bin/bash
# scripts/lint-count.sh
count=$(npx eslint src/ 2>&1 | grep -c "error" || echo "0")
echo "lint_errors: $count"
exit 0
```

### 复合指标示例

将多个信号合并为一个加权分数：

```python
#!/usr/bin/env python3
# scripts/composite-score.py
import subprocess, re, sys

# 运行测试，获取覆盖率
cov_out = subprocess.run(["npm", "test", "--", "--coverage"],
    capture_output=True, text=True).stdout
cov = float(re.search(r'All files\s*\|\s*([\d.]+)', cov_out).group(1))

# 统计 lint 错误
lint_out = subprocess.run(["npx", "eslint", "src/"],
    capture_output=True, text=True).stderr
lint_errors = lint_out.count("error")

# 统计 TypeScript any 用法
ts_out = subprocess.run(["grep", "-r", "any", "src/", "--include=*.ts", "-l"],
    capture_output=True, text=True).stdout
any_count = len(ts_out.strip().split('\n')) if ts_out.strip() else 0

# 加权公式：覆盖率权重最大，对质量问题进行惩罚
score = (cov * 0.6) - (lint_errors * 0.5) - (any_count * 0.3)
print(f"composite: {score:.2f}")
sys.exit(0)
```

---

## 与 MCP 服务器配合使用

Claude Code 中配置的任何 MCP 服务器在循环期间均可使用。这支持实时数据驱动的迭代——Claude 可以在每个验证步骤中查询实时数据库、分析平台或外部 API。

### 数据库感知优化

使用 PostgreSQL MCP 服务器对真实查询性能进行迭代：

```
/autoresearch
Goal: Reduce average query time for dashboard queries
Scope: src/queries/**/*.sql, src/api/dashboard/**/*.ts
Metric: avg query time in ms (lower is better)
Verify: psql -c "SELECT avg(duration_ms) FROM query_log WHERE created_at > now() - interval '5 min'" | grep -oP '\d+\.\d+'
Guard: npm test
```

或通过 MCP 直接：

```
/autoresearch
Goal: Optimize slow dashboard queries — reduce p95 query time
Scope: queries/dashboard/*.sql
Metric: avg query time in ms (lower is better)
Verify: Use MCP postgres tool to run EXPLAIN ANALYZE on each query, sum total costs
```

### 分析驱动的内容优化

```
/autoresearch
Goal: Improve blog post structure based on engagement metrics
Scope: content/blog/*.md
Metric: avg time on page for modified posts (higher is better)
Verify: Use MCP analytics tool to fetch page metrics, compare against baseline
```

### API 端点验证

```
/autoresearch
Goal: All API endpoints return valid JSON with correct status codes in <200ms
Scope: src/api/**/*.ts
Metric: endpoints passing all checks (higher is better)
Verify: Use MCP HTTP tool to hit each endpoint, validate response schema + timing
```

### 推荐的 MCP 服务器

| MCP 服务器 | 用例 | 指标来源 |
|---|---|---|
| **PostgreSQL** | 查询优化、数据验证 | 查询执行时间、行数 |
| **GitHub** | 问题分类、PR 质量、CI 状态 | 问题计数、检查通过率 |
| **Filesystem** | 文件组织、清理 | 文件计数、目录深度 |
| **Puppeteer/Playwright** | 视觉回归测试、性能 | Lighthouse 分数、截图差异 |
| **Slack** | 通知质量、告警调优 | 消息投递、响应时间 |
| **Stripe** | 支付流程优化 | 结账完成率 |
| **Sentry** | 错误减少 | 错误数量、无崩溃率 |
| **Cloudflare** | 边缘性能 | 缓存命中率、TTFB |

---

## 与 API 结合使用

除 MCP 外，Claude 还可以通过验证步骤中的脚本直接调用 API。

### GitHub API 集成（使用 gh CLI）

```bash
# scripts/gh-check-rate.sh — 检查近期 PR 的 CI 通过率
gh pr list --state merged --limit 20 --json statusCheckRollup \
  | jq '[.[] | .statusCheckRollup[] | select(.conclusion=="SUCCESS")] | length'
```

```
/autoresearch
Goal: Improve CI pass rate for new PRs
Verify: bash scripts/gh-check-rate.sh
Guard: npm test
```

### REST API 验证

```javascript
// scripts/lighthouse-score.js
const { exec } = require('child_process');
exec('npx lighthouse http://localhost:3000 --output json --quiet', (err, stdout) => {
  const report = JSON.parse(stdout);
  const perf = report.categories.performance.score * 100;
  console.log(`SCORE: ${perf}`);
  process.exit(perf > 0 ? 0 : 1);
});
```

```
/autoresearch
Goal: Lighthouse performance score above 95
Scope: src/components/**/*.tsx, src/app/**/*.tsx
Metric: Lighthouse performance score (higher is better)
Verify: node scripts/lighthouse-score.js
```

### GraphQL 查询优化

```javascript
// scripts/gql-response-time.js
const { execSync } = require('child_process');

const start = Date.now();
const result = execSync(`curl -s -X POST http://localhost:4000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ products(first:20) { id name price } }"}'`);
const duration = Date.now() - start;

const data = JSON.parse(result.toString());
const hasErrors = data.errors && data.errors.length > 0;

console.log(`response_ms: ${duration}`);
process.exit(hasErrors ? 1 : 0);
```

---

## Claude Code 模式

### 与其他 Claude Code 技能配合使用

Autoresearch 在你的 Claude Code 会话内运行——它可以访问所有技能、MCP 工具和文件上下文。常见组合：

- 首先运行 `/autoresearch:plan` 来验证你的 verify 命令，然后再进行长时间循环
- 链接命令：`debug → fix → ship`，`plan → loop → security → ship`
- 在实现新认证流程后使用 `/autoresearch:security --diff`

### 模式目录

| 模式 | 使用场景 | 配置提示 |
|---------|-------------|-------------|
| 整夜运行 | 大目标，时间宽裕 | 不设 `Iterations:` 限制 |
| 受控冲刺 | 30 分钟专注会话 | `Iterations: 10-15` |
| 复合改进 | 许多小收益积累 | 从最容易的开始 |
| 探索与利用 | 卡住了，需要大胆实验 | 提示 Claude 尝试激进方案 |
| 安全重构 | 安全减少代码行数 | 将指标与 Guard 配对 |
| 渐进加固 | 多阶段质量门控 | 在提示中链接目标 |

### 工作区配置

Autoresearch 自动读取你的 Claude Code 设置。不需要额外的配置文件。

**全局安装**（在每个项目中可用）：

```bash
# 通过 Claude Code 技能系统一次性安装
# 参见 autoresearch 技能目录中的 INSTALLATION.md
```

**项目级别**——将 `/autoresearch` 添加到你的仓库中的 `.claude/`，这样团队可以共享一致的命令而无需个人安装。

---

## CI/CD 集成

### GitHub Actions：安全门控

如果存在 critical 发现则阻断 PR；运行更深度的每周定时审计：

```yaml
# .github/workflows/autoresearch-security.yml
name: Security Gate
on:
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * 1'  # 每周一凌晨 2 点
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Security audit
        run: |
          if [ "${{ github.event_name }}" = "pull_request" ]; then
            claude -p "/autoresearch:security --diff --fail-on critical --iterations 5"
          else
            claude -p "/autoresearch:security --fail-on high --iterations 15"
          fi
      - name: Upload Report
        uses: actions/upload-artifact@v4
        with:
          name: security-report
          path: security/
```

### GitHub Actions：自动修复工作流

手动触发，可配置迭代次数：

```yaml
# .github/workflows/autoresearch-fix.yml
name: Auto-Fix
on:
  workflow_dispatch:
    inputs:
      iterations:
        description: 'Number of fix iterations'
        default: '20'
jobs:
  fix:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Auto-fix
        run: |
          claude "/autoresearch:fix Iterations: ${{ inputs.iterations }}"
```

### GitHub Actions：定时夜间运行

```yaml
# .github/workflows/autoresearch-nightly.yml
name: Nightly Optimization
on:
  schedule:
    - cron: '0 1 * * *'  # 每天凌晨 1 点
jobs:
  optimize:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run overnight loop
        run: |
          claude -p "/autoresearch
          Goal: Reduce lint errors and improve coverage
          Iterations: 50
          Guard: npm test"
      - name: Commit improvements
        run: |
          git config user.name "autoresearch-bot"
          git config user.email "bot@example.com"
          git push origin main
```

### GitLab CI 示例

```yaml
# .gitlab-ci.yml
autoresearch-security:
  stage: test
  only:
    - merge_requests
  script:
    - claude -p "/autoresearch:security --diff --fail-on critical --iterations 5"
  artifacts:
    paths:
      - security/
```

### Pre-commit hook 示例

```bash
#!/bin/bash
# .git/hooks/pre-commit
# 仅对暂存文件进行快速安全扫描
staged=$(git diff --cached --name-only | tr '\n' ' ')
if [ -n "$staged" ]; then
  claude -p "/autoresearch:security --diff --fail-on critical --iterations 3 --scope $staged"
fi
```

### CI/CD 集成

在自动化流水线中运行 autoresearch 进行夜间优化：

```yaml
# .github/workflows/autoresearch.yml
name: Nightly Autoresearch
on:
  schedule:
    - cron: '0 2 * * *'  # 每天 UTC 凌晨 2 点
  workflow_dispatch:
    inputs:
      iterations:
        description: 'Number of iterations'
        default: '10'

jobs:
  optimize:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci

      - name: Run autoresearch
        run: |
          claude --print "/autoresearch
          Goal: Improve test coverage
          Scope: src/**/*.ts
          Verify: npx jest --coverage 2>&1 | grep 'All files' | awk '{print \$4}'
          Iterations: ${{ github.event.inputs.iterations || '10' }}"

      - name: Upload results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: autoresearch-results
          path: autoresearch-results.tsv

      - name: Create PR with improvements
        if: success()
        run: |
          git diff --quiet || (
            git checkout -b autoresearch/nightly-$(date +%Y%m%d)
            git add -A && git commit -m "feat: autoresearch nightly improvements"
            gh pr create --title "Autoresearch nightly improvements" --body "Automated optimization run"
          )
```

**GitLab CI 等效配置：**
```yaml
autoresearch:
  stage: optimize
  rules:
    - if: $CI_PIPELINE_SOURCE == "schedule"
  script:
    - claude --print "/autoresearch Iterations: 10 Goal: Improve coverage Verify: pytest --cov"
  artifacts:
    paths:
      - autoresearch-results.tsv
```

---

## 结果追踪深入解析

### 按语言分类的验证命令模板

| 语言 | 验证命令 | 指标 | 方向 |
|----------|---------------|--------|-----------|
| **Node.js** | `npx jest --coverage 2>&1 \| grep 'All files' \| awk '{print $4}'` | 覆盖率 % | 越高越好 |
| **Python** | `pytest --cov=src --cov-report=term 2>&1 \| grep TOTAL \| awk '{print $4}'` | 覆盖率 % | 越高越好 |
| **Rust** | `cargo test 2>&1 \| grep -oP '\d+ passed' \| grep -oP '\d+'` | 通过测试数 | 越高越好 |
| **Go** | `go test -count=1 ./... 2>&1 \| grep -c '^ok'` | 通过的包数 | 越高越好 |
| **Java** | `mvn test 2>&1 \| grep 'Tests run:' \| tail -1 \| grep -oP 'Failures: \d+' \| grep -oP '\d+'` | 失败数 | 越低越好 |
| **Ruby** | `bundle exec rspec 2>&1 \| tail -1 \| grep -oP '\d+ examples'` | 示例数 | 越高越好 |
| **包体积** | `npx esbuild src/index.ts --bundle --minify \| wc -c` | 字节数 | 越低越好 |
| **Lighthouse** | `npx lighthouse http://localhost:3000 --output=json \| jq '.categories.performance.score * 100'` | 分数 | 越高越好 |
| **API 延迟** | `wrk -t2 -c10 -d10s http://localhost:3000/api 2>&1 \| grep 'Avg Lat' \| awk '{print $2}'` | 毫秒 | 越低越好 |

每个命令输出一个数字。Claude 解析它来做保留/丢弃决策。

### TSV 格式规范

每次迭代以制表符分隔格式追加到结果日志：

```tsv
iteration  commit   metric  delta   guard  status    description
0          a1b2c3d  85.2    0.0     -      baseline  initial state
1          b2c3d4e  87.1    +1.9    pass   keep      add auth edge case tests
2          -        86.5    -0.6    -      discard   refactor helpers (broke 2 tests)
3          c3d4e5f  88.3    +1.2    pass   keep      add error handling tests
```

| 列 | 值 | 含义 |
|--------|--------|---------|
| `iteration` | 整数 | 从 0（基线）开始的循环计数器 |
| `commit` | 短 SHA 或 `-` | 保留时的 git 提交；丢弃时为 `-` |
| `metric` | 浮点数 | 来自 verify 命令的原始指标值 |
| `delta` | 有符号浮点数 | 相对于上一次保留迭代的变化 |
| `guard` | `pass`、`fail`、`-` | Guard 结果；未设置 guard 时为 `-` |
| `status` | `baseline`、`keep`、`discard`、`rework` | 本次迭代的结果 |
| `description` | 字符串 | 变更内容的单行摘要 |

### 如何阅读结果日志

Claude 在每次迭代开始时读取完整日志。它利用历史记录避免重复失败的方案，并将成功的模式组合起来。

### 进度摘要

每 10 次迭代，Claude 打印一个内联摘要：

```
=== Progress (iteration 20) ===
Baseline: 72.0% → Current: 84.1% (+12.1%)
Keeps: 8 | Discards: 11 | Crashes: 1
Best so far: +3.2% (iteration 14 — add payment edge case tests)
```

### 有界循环最终摘要

```
=== Autoresearch Complete (25/25 iterations) ===
Baseline: 72.0% → Final: 89.3% (+17.3%)
Keeps: 12 | Discards: 11 | Crashes: 2
Best iteration: #18 — add tests for payment processing edge cases
```

---

## 性能提示

### 快速验证命令 = 更多实验

验证中节省的每一秒都是每分钟多一次实验的机会。在启动长时间运行之前优化 verify 命令。

| 慢 | 快 |
|------|------|
| 完整 E2E 套件（分钟） | 仅单元测试（秒） |
| 构建整个项目 | 仅构建变更的模块 |
| 运行全部覆盖率 | `--testPathPattern` 目标目录 |
| 真实浏览器 Lighthouse | Lighthouse `--preset desktop` |

### 范围缩小以进行专注运行

范围越窄 = 上下文加载越快 = 实验越大胆。Claude 每次迭代读取所有范围内文件——保持范围精简。

```
# 太宽泛
Scope: src/**/*.ts

# 针对目标工作更好
Scope: src/api/payments/**/*.ts
```

### 何时使用有界与无界模式

| 场景 | 模式 | 迭代次数 |
|----------|------|-----------|
| 整夜深度优化 | 无界 | 无限 |
| CI/CD 门控 | 有界 | 5-10 |
| 针对性 bug 修复 | 有界 | 5 |
| 适度改进冲刺 | 有界 | 15-25 |
| 探索性 | 有界 | 15 |
| 深度机器学习训练优化 | 有界 | 50+ |

### 按任务类型的最优迭代次数

- **语法/类型错误** — 5-10；通常很快解决
- **测试覆盖率** — 15-25；增量添加积累
- **性能/Lighthouse** — 20-50；需要探索
- **重构** — 15-30；保守变更积累
- **内容质量** — 10-20；达到目标后收益递减

---

## 核心原则

从 [Karpathy 的 autoresearch](https://github.com/karpathy/autoresearch) 中提炼的 7 条原则，推广到任何领域。

### 1. 约束 = 赋能者

自主性通过有意约束而成功，而非尽管有约束。适合代理上下文的窄范围、固定迭代预算和单一机械成功标准，使无监督改进成为可能。

| Autoresearch | 推广版 |
|---|---|
| 630 行训练代码库 | 适合代理上下文的有界范围 |
| 每次迭代 5 分钟时间预算 | 固定迭代成本 |
| 一个指标（val_bpb） | 单一机械成功标准 |

### 2. 战略 != 战术

人类设定方向（改善什么）。代理执行迭代（如何改善）。将两者混合——让 Claude 也选择目标——会产生不专注的循环。

| 战略（人类） | 战术（代理） |
|---|---|
| "提高页面加载速度" | "懒加载图片，代码分割路由" |
| "提高测试覆盖率" | "为未覆盖的边缘案例添加测试" |
| "减少 API 错误" | "添加重试逻辑，改进验证" |

### 3. 只用机械指标

如果指标需要判断，循环就会中断。Claude 无法根据"看起来更干净"行动——它需要一个数字。

好的：`npm test -- --coverage | grep "All files"` 输出 `87.3%`

坏的："看起来更好"、"可能改善了"——扼杀反馈循环。

### 4. 快速验证

验证速度决定实验吞吐量。30 秒的 verify 命令每分钟给出 2 次实验。5 秒的命令每分钟给出 12 次。

| 快速（支持迭代） | 慢速（扼杀迭代） |
|---|---|
| 单元测试（秒） | 完整 E2E 套件（分钟） |
| 类型检查（秒） | 人工 QA（小时） |
| Lint 检查（即时） | 代码审查（异步） |

### 5. 迭代成本塑造行为

廉价的迭代鼓励大胆探索和大量实验。昂贵的迭代迫使 Claude 保守。优化验证速度以解锁更好的结果。

### 6. Git 即记忆

每个成功的变更在验证前都会提交。失败则回滚。git 日志成为 Claude 的研究日记——支持跨迭代的因果追踪、成果叠加和模式学习。

### 7. 诚实面对局限性

如果代理碰到了障碍——缺少权限、外部依赖或需要人类判断的决策——它会清晰地说明，而不是猜测或悄悄降级。信任丢弃机制。

---

### 处理嘈杂指标

某些指标在运行之间会波动（基准时间、Lighthouse 分数、机器学习损失）。配置噪声处理：

```
/autoresearch
Goal: Reduce API response time below 100ms
Verify: wrk -t2 -c10 -d10s http://localhost:3000/api 2>&1 | grep 'Avg Lat' | awk '{print $2}'
Noise: high          # 运行 verify 3 次，使用中位数
Min-Delta: 5.0       # 仅在改善 > 5ms 时保留
Noise-Runs: 5        # 使用 5 次运行而非默认的 3 次
```

| 指标类型 | 噪声级别 | 推荐配置 |
|-------------|-------------|-------------------|
| 测试覆盖率 | 无 | 无需配置 |
| 包体积 | 无 | 无需配置 |
| 基准测试时间 | 中等 | `Noise: high` |
| Lighthouse 分数 | 中等 | `Noise: high` + `Noise-Runs: 5` |
| 机器学习训练损失 | 高 | `Noise: high` + `Min-Delta: 0.01` + 环境固定 |
| API 延迟 | 高 | `Noise: high` + `Min-Delta: 5.0` + 预热 |

有关详细的噪声处理策略（多次运行、确认运行、环境固定），请参阅[自主循环协议](../skills/autoresearch/references/autonomous-loop-protocol.md#phase-51-noise-handling)。

---

## 常见问题

**Q：我不知道该用什么指标。**
A：运行 `/autoresearch:plan`——它分析你的代码库，建议指标，并在你启动前 dry-run verify 命令。

**Q：这适用于任何项目吗？**
A：是的。任何语言、框架或领域。如果你可以用命令测量它，autoresearch 就可以优化它。

**Q：如何停止循环？**
A：`Ctrl+C` 或添加 `Iterations: N` 进行有界运行。Claude 在验证前提交，所以你的最后成功状态总是在 git 中。

**Q：我可以将其用于非代码任务吗？**
A：完全可以。销售邮件、营销文案、HR 政策、研究论文——任何有可测量指标的东西都有效。

**Q：/autoresearch:security 会修改我的代码吗？**
A：默认不会。它是只读的。使用 `--fix` 选择加入对已确认 Critical/High 发现的自动修复。

**Q：我可以链接命令吗？**
A：可以。运行 `debug → fix → ship`，或 `plan → loop → ship`，或 `scenario → debug → fix`。每个命令的输出作为下一个命令的输入。

**Q：Metric 和 Guard 有什么区别？**
A：Metric = "我们改善了吗？"（目标）。Guard = "我们破坏了什么吗？"（安全网）。如果指标改善但 guard 失败，Claude 会重新处理变更。

**Q：我可以在循环期间使用 MCP 服务器吗？**
A：可以。Claude Code 中配置的任何 MCP 服务器都可用——数据库、分析、API 等。

**Q：我应该运行多少次迭代？**
A：针对性修复 5-10 次。适度改进 15-25 次。深度优化 50+。整夜运行无限制。

**Q：它在 CI/CD 中有效吗？**
A：有效。使用 `--fail-on`（security 命令）或带 `Iterations: N` 的有界迭代。参见 [CI/CD 集成](#cicd-集成)。

**Q：如果 Claude 让情况变得更糟怎么办？**
A：每个变更在验证前提交。如果更糟，立即 `git revert`。你的代码库始终处于已知的良好状态。

**Q：我可以整夜运行它吗？**
A：可以——这是无界模式的预期用途。运行 `/autoresearch` 不带 `Iterations:`，离开，早上审查结果。

**Q：支持哪些语言？**
A：全部。循环与语言无关。verify 命令适应你的工具链（npm、pytest、cargo、go test 等）。

**Q：如果我不喜欢结果，如何回滚？**
A：每个保留的迭代都是一个 git 提交。使用 `git log` 查看，`git revert` 或 `git reset` 撤销特定迭代。TSV 日志告诉你哪个提交对应哪个结果。

**Q：我可以在长时间运行前预测 token/成本使用量吗？**
A：使用 `/autoresearch:predict --budget 1.00` 在进行完整循环前估算发现结果和成本。

**Q：什么是对抗模式？**
A：`/autoresearch:security` 使用红队角色（安全对手、供应链攻击者、内部威胁）从攻击者而非审查者的角度压测你的代码库。

**Q：第一次运行的好预算是多少？**
A：从 `Iterations: 10` 开始校准。查看 TSV 日志。如果结果看起来有希望，移除限制或增加到 25-50。

### 我可以在 monorepo 中使用 `learn` 吗？

可以。探索阶段检测工作区配置（`package.json` workspaces、`lerna.json`、`pnpm-workspace.yaml`、`Cargo.toml [workspace]`）并在生成上下文中注明结构。使用 `--scope packages/api/**` 专注于特定包。

### 什么是验证修复循环？

生成文档后，Claude 运行 `validate-docs.cjs`（如果存在）检查代码引用、内部链接和配置键。如果有失败，它会重新启动文档管理器处理具体问题——最多重试 3 次。这防止了困扰一次性文档生成器的幻觉代码引用。

---

## 崩溃恢复

| 失败类型 | 自动响应 |
|---|---|
| 语法错误 | 立即修复——不计为迭代 |
| 运行时错误 | 尝试修复（最多 3 次），然后继续 |
| 资源耗尽 | 回滚，尝试同一想法的更小变体 |
| 无限循环/挂起 | 超时后终止，回滚，记录为丢弃 |
| 外部依赖失败 | 跳过，记录原因，尝试不同方法 |

---

## 故障排除

### 常见问题

| 问题 | 原因 | 解决方法 |
|---------|-------|-----|
| "Verify command failed" | 命令在当前代码库上不起作用 | 先手动运行它；使用 `/autoresearch:plan` 验证 |
| 指标没有改善 | 范围太窄或已接近最优 | 扩展范围，降低目标，或尝试不同方法 |
| Guard 持续失败 | 变更破坏了现有行为 | 进一步缩小范围，或将损坏的测试添加到范围 |
| 循环看起来很慢 | Verify 命令太慢 | 优化验证：使用 `--quick-eval`，减少测试范围，拆分套件 |
| 提取的指标错误 | Verify 输出格式已更改 | 手动检查输出，调整 grep/jq 模式 |
| 第一次迭代就崩溃 | 缺少依赖或路径错误 | 先在终端运行 verify 命令确认它能工作 |

### 卡住时——连续 5 次以上丢弃

如果 Claude 累计连续 5 次以上丢弃，它会自动升级策略：

1. 重新从头读取所有范围内文件
2. 重新读取原始目标声明
3. 审查所有迭代的完整结果日志以寻找模式
4. 尝试组合之前迭代中 2-3 个成功的变更
5. 尝试之前失败方案的相反方法
6. 尝试激进的架构变更（不同的算法、数据结构或抽象）

如果升级后仍然卡住，扩展范围或调整目标——你可能已经达到了需要当前范围边界之外的结构性变化的局部最优。
