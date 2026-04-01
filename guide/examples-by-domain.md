# 按领域分类的示例 — 真实场景配置

按领域组织的复制粘贴配置。每个示例包含命令、配置以及 Claude 的执行内容。所有验证命令都是真实可用的——将其粘贴到你的项目中并按需调整路径。

[软件工程](#软件工程-typescriptjavascript) · [Python & Django](#python--django) · [Go](#go) · [Rust](#rust) · [销售与潜在客户生成](#销售与潜在客户生成) · [SEO 与内容营销](#seo--内容营销) · [市场营销与增长](#市场营销与增长) · [网络爬虫与数据采集](#网络爬虫与数据采集) · [研究与分析](#研究与分析) · [DevOps 与基础设施](#devops--基础设施) · [数据科学与机器学习](#数据科学与机器学习) · [设计与无障碍性](#设计与无障碍性) · [人力资源与人员管理](#人力资源与人员管理) · [运营](#运营) · [文档与知识管理](#文档与知识管理) · [MCP 服务器](#与-mcp-服务器结合使用) · [CI/CD 集成](#cicd-集成) · [验证脚本](#自定义验证脚本)

---

## 软件工程 (TypeScript/JavaScript)

### 提高测试覆盖率

```
/autoresearch
Goal: Increase test coverage from 72% to 90%
Scope: src/**/*.test.ts, src/**/*.ts
Metric: coverage % (higher is better)
Verify: npm test -- --coverage | grep "All files"
```

有界变体——恰好运行 20 次迭代后停止：

```
/autoresearch
Iterations: 20
Goal: Increase test coverage from 72% to 90%
Scope: src/**/*.test.ts, src/**/*.ts
Metric: coverage % (higher is better)
Verify: npm test -- --coverage | grep "All files"
```

Claude 逐一添加测试。每次迭代：编写测试 → 运行覆盖率 → 如果 % 增加则保留 → 否则丢弃 → 重复。

### 减少包体积

```
/autoresearch
Iterations: 15
Goal: Reduce production bundle size
Scope: src/**/*.tsx, src/**/*.ts
Metric: bundle size in KB (lower is better)
Verify: npm run build 2>&1 | grep "First Load JS"
```

Claude 逐一尝试：去除未使用的导入、懒加载路由、替换重型库、代码分割。15 次迭代通常足以找到主要优化点。

### 修复不稳定测试

```
/autoresearch
Iterations: 10
Goal: Zero flaky tests (all tests pass 5 consecutive runs)
Scope: src/**/*.test.ts
Metric: failure count across 5 runs (lower is better)
Verify: for i in {1..5}; do npm test 2>&1; done | grep -c "FAIL"
```

### API 性能优化

```
/autoresearch
Goal: API response time under 100ms (p95)
Scope: src/api/**/*.ts, src/services/**/*.ts
Metric: p95 response time in ms (lower is better)
Verify: npm run bench:api | grep "p95"
Guard: npm test
```

快速 30 分钟冲刺变体：

```
/autoresearch
Iterations: 10
Goal: API response time under 100ms (p95)
Scope: src/api/**/*.ts, src/services/**/*.ts
Metric: p95 response time in ms (lower is better)
Verify: npm run bench:api | grep "p95"
```

### 消除 TypeScript `any` 类型

```
/autoresearch
Iterations: 25
Goal: Eliminate all TypeScript `any` types
Scope: src/**/*.ts
Metric: count of `any` occurrences (lower is better)
Verify: grep -r ":\s*any" src/ --include="*.ts" | wc -l
```

### 减少代码行数（重构）

```
/autoresearch
Iterations: 20
Goal: Reduce lines of code in src/services/ by 30% while keeping all tests green
Metric: LOC count (lower is better)
Verify: npm test && find src/services -name "*.ts" | xargs wc -l | tail -1
```

### Lighthouse 性能分数

```
/autoresearch
Goal: Lighthouse performance score 95+
Scope: src/components/**/*.tsx, src/app/**/*.tsx
Metric: Lighthouse performance score (higher is better)
Verify: npx lighthouse http://localhost:3000 --output=json --quiet | jq '.categories.performance.score * 100'
Guard: npx playwright test
```

---

## Python & Django

### 提高 pytest 覆盖率

```
/autoresearch
Iterations: 30
Goal: Increase pytest coverage from 68% to 90%
Scope: tests/**/*.py, app/**/*.py
Metric: coverage % (higher is better)
Verify: pytest --cov=app --cov-report=term-missing 2>&1 | grep "TOTAL" | awk '{print $4}'
```

### 减少 Django N+1 查询

```
/autoresearch
Iterations: 15
Goal: Eliminate N+1 queries — reduce total DB queries per request
Scope: app/views/**/*.py, app/models/**/*.py
Metric: total query count per request (lower is better)
Verify: python manage.py test --settings=settings.test 2>&1 | grep "queries" | awk '{print $1}'
Guard: pytest
```

### 修复 mypy strict 错误

```
/autoresearch:fix --target "mypy app/ --strict"
Guard: pytest
Iterations: 25
```

### FastAPI 响应时间

```
/autoresearch
Iterations: 20
Goal: Reduce p95 response time to under 50ms
Scope: app/routers/**/*.py, app/services/**/*.py
Metric: p95 response time in ms (lower is better)
Verify: python scripts/bench_api.py | grep "p95"
Guard: pytest
```

### Flask 安全审计

```
/autoresearch:security
Scope: app/**/*.py, config/**/*.py
Focus: SQL injection, CSRF, session management, secret handling
Iterations: 15
```

---

## Go

### 提高测试覆盖率

```
/autoresearch
Iterations: 25
Goal: Increase test coverage to 85%
Scope: **/*.go
Metric: coverage % (higher is better)
Verify: go test ./... -coverprofile=cover.out && go tool cover -func=cover.out | grep "total:" | awk '{print $3}'
```

### 减少二进制大小

```
/autoresearch
Iterations: 10
Goal: Reduce compiled binary size
Scope: cmd/**/*.go, internal/**/*.go
Metric: binary size in MB (lower is better)
Verify: go build -o /tmp/bench ./cmd/server && ls -la /tmp/bench | awk '{print $5/1048576}'
Guard: go test ./...
```

### 修复 go vet + staticcheck 错误

```
/autoresearch:fix --target "go vet ./... && staticcheck ./..."
Guard: go test ./...
Iterations: 15
```

### 基准测试优化

```
/autoresearch
Iterations: 20
Goal: Improve hot-path benchmark by 2x
Scope: internal/parser/**/*.go
Metric: ns/op from benchmark (lower is better)
Verify: go test -bench=BenchmarkParse -benchmem ./internal/parser/ | grep "BenchmarkParse" | awk '{print $3}'
Guard: go test ./...
```

---

## Rust

### 提高测试覆盖率

```
/autoresearch
Iterations: 20
Goal: Increase test coverage to 80%
Scope: src/**/*.rs
Metric: coverage % (higher is better)
Verify: cargo tarpaulin --out Stdout 2>&1 | grep "coverage" | awk '{print $2}'
```

### 减少编译时间

```
/autoresearch
Iterations: 15
Goal: Reduce incremental compile time
Scope: src/**/*.rs, Cargo.toml
Metric: compile time in seconds (lower is better)
Verify: cargo build --timings 2>&1 | grep "Finished" | awk '{print $2}'
Guard: cargo test
```

### 修复 clippy 警告

```
/autoresearch:fix --target "cargo clippy -- -D warnings"
Guard: cargo test
Iterations: 20
```

### Criterion 基准测试优化

```
/autoresearch
Iterations: 25
Goal: Reduce p95 request handling time
Scope: src/handlers/**/*.rs
Metric: ns/iter from criterion (lower is better)
Verify: cargo bench -- --output-format bencher 2>&1 | grep "bench:" | awk '{print $5}'
Guard: cargo test
```

---

## 销售与潜在客户生成

### 冷邮件优化

```
/autoresearch
Iterations: 15
Goal: Improve cold email reply rate prediction score
Scope: content/email-templates/*.md
Metric: readability score + personalization token count (higher is better)
Verify: node scripts/score-email-template.js
```

Claude 迭代主题行、开场钩子、CTA、个性化变量——保留得分更高的变更。

### 销售演示文稿优化

```
/autoresearch
Iterations: 10
Goal: Reduce slide count while maintaining all key points
Scope: content/sales-deck/*.md
Metric: slide count (lower is better), constraint: key-points-checklist.md must all be present
Verify: node scripts/check-deck-coverage.js && wc -l content/sales-deck/*.md
```

### 异议处理文档

```
/autoresearch
Iterations: 20
Goal: Cover all 20 common objections with responses under 50 words each
Scope: content/objection-responses.md
Metric: objections covered + avg word count per response (more covered + fewer words = better)
Verify: node scripts/score-objections.js
```

### 潜在客户磁石优化

```
/autoresearch
Iterations: 20
Goal: Improve lead magnet download page conversion score
Scope: content/lead-magnets/**/*.md, content/landing-pages/lead-magnet.md
Metric: conversion checklist score (higher is better)
Verify: node scripts/lead-magnet-score.js
```

Claude 迭代标题、价值主张、表单字段、社会证明、紧迫性元素——每次迭代一项变更。

### LinkedIn 外联序列

```
/autoresearch
Iterations: 25
Goal: Improve LinkedIn outreach sequence — personalization, hook quality, CTA clarity
Scope: content/outreach/linkedin-sequence/*.md
Metric: sequence quality score (higher is better)
Verify: node scripts/outreach-scorer.js --platform linkedin
```

### 潜在客户评分模型优化

```
/autoresearch
Iterations: 15
Goal: Improve lead scoring accuracy — reduce false positive rate
Scope: scripts/lead-scoring/*.py
Metric: false positive rate (lower is better)
Verify: python scripts/evaluate-lead-scoring.py | grep "false_positive_rate"
Guard: python -m pytest tests/scoring/
```

### 发布销售提案

```
/autoresearch:ship --type sales
Target: proposals/enterprise-q1.md
```

检查清单：客户名称正确，定价最新，CTA 清晰，案例研究最新，品牌一致。

### 生成销售场景

```
/autoresearch:scenario --domain business --depth deep
Scenario: Enterprise customer evaluates our SaaS during procurement with 5 stakeholders
Iterations: 30
```

---

## SEO 与内容营销

### 博客 SEO 分数优化

```
/autoresearch
Goal: Maximize SEO score for target keywords
Scope: content/blog/*.md
Metric: SEO score from audit tool (higher is better)
Verify: node scripts/seo-score.js --file content/blog/target-post.md
```

Claude 调整标题、关键词密度、meta 描述、内链——每次迭代一项变更。无限制地整夜运行，或有界运行：

```
/autoresearch
Iterations: 25
Goal: Maximize SEO score for target keywords
Scope: content/blog/*.md
Metric: SEO score from audit tool (higher is better)
Verify: node scripts/seo-score.js --file content/blog/target-post.md
```

### 内容深度分数

```
/autoresearch
Iterations: 15
Goal: Maximize Flesch readability + keyword density for "AI automation"
Scope: content/landing-pages/ai-automation.md
Metric: readability_score * 0.7 + keyword_density_score * 0.3 (higher is better)
Verify: node scripts/content-score.js content/landing-pages/ai-automation.md
```

### 批量 Meta 描述

```
/autoresearch
Iterations: 20
Goal: Ensure all blog posts have meta descriptions under 160 chars with target keyword
Scope: content/blog/*.md
Metric: posts meeting criteria (higher is better)
Verify: node scripts/meta-description-audit.js
```

### 发布博客内容

```
/autoresearch:ship
Target: content/blog/my-new-post.md
Type: content
```

### 内容场景

```
/autoresearch:scenario --domain product --format use-cases --depth deep
Scenario: Researcher evaluates autonomous iteration techniques across ML, DevOps, and content
Iterations: 30
```

---

## 市场营销与增长

### 邮件活动点击率

```
/autoresearch
Iterations: 20
Goal: Optimize 7-day nurture sequence for clarity and CTA strength
Scope: content/email-sequences/onboarding/*.md
Metric: avg readability + CTA score per email (higher is better)
Verify: node scripts/score-email-sequence.js onboarding
```

### 落地页转化率优化

```
/autoresearch
Iterations: 15
Goal: Maximize landing page quality score — clear CTA, social proof, urgency, mobile-friendly
Scope: content/landing-pages/product-launch.md
Metric: CRO checklist score (higher is better)
Verify: node scripts/cro-score.js content/landing-pages/product-launch.md
```

### 广告文案变体

```
/autoresearch
Iterations: 25
Goal: Generate and refine 20 ad copy variants, each under 90 chars with power words
Scope: content/ads/facebook-q1.md
Metric: variants meeting criteria (higher is better)
Verify: node scripts/validate-ad-copy.js
```

### Google Ads 标题

```
/autoresearch
Iterations: 30
Goal: Generate 50 ad headline variants (max 30 chars) with power words + CTA
Scope: content/ads/google-search/*.md
Metric: headlines meeting char limit + power word + CTA criteria (higher is better)
Verify: node scripts/google-ads-validator.js --type headlines
```

### 发布邮件活动

```
/autoresearch:ship
Target: content/emails/product-launch-campaign.md
Type: content
```

### 发布活动素材

```
/autoresearch:ship --type sales
Target: content/campaigns/q1-growth-push/
```

---

## 网络爬虫与数据采集

### 提高爬虫成功率

```
/autoresearch
Iterations: 25
Goal: Increase scraper success rate from 85% to 99%
Scope: scrapers/**/*.py
Metric: success rate % (higher is better)
Verify: python scripts/scraper-test.py --sample 100 | grep "success_rate"
Guard: python -m pytest tests/scrapers/
```

Claude 逐一迭代：重试逻辑、选择器鲁棒性、超时处理、速率限制。

### 减少每页爬取时间

```
/autoresearch
Iterations: 20
Goal: Reduce average scrape time from 3s to under 1s per page
Scope: scrapers/**/*.py
Metric: avg time per page in seconds (lower is better)
Verify: python scripts/scraper-bench.py | grep "avg_time"
Guard: python -m pytest tests/scrapers/
```

### 调试爬虫失败

```
/autoresearch:debug
Scope: scrapers/**/*.py
Symptom: Scraper fails on paginated results after page 5 with 403 errors
Iterations: 10
```

### 爬虫边缘案例探索

```
/autoresearch:scenario --domain software --focus edge-cases
Scenario: Web scraper encounters anti-bot measures, dynamic content, and rate limiting
Iterations: 25
```

探索：验证码、IP 封锁、JavaScript 渲染、无限滚动、登录墙、A/B 测试变体、地理封锁、Cookie 同意弹窗。

### 提高数据提取准确性

```
/autoresearch
Iterations: 20
Goal: Increase structured data extraction accuracy to 98%
Scope: scrapers/extractors/**/*.py
Metric: extraction accuracy % (higher is better)
Verify: python scripts/extraction-accuracy.py --ground-truth fixtures/expected.json | grep "accuracy"
Guard: python -m pytest tests/extractors/
```

---

## 研究与分析

### 研究论文可读性

```
/autoresearch
Iterations: 20
Goal: Improve research paper Flesch readability score to 60+
Scope: papers/draft/**/*.md
Metric: Flesch readability score (higher is better)
Verify: python scripts/readability.py papers/draft/ | grep "flesch_score"
```

### 发布研究论文

```
/autoresearch:ship --type research
Target: papers/final/autonomous-iteration-patterns.pdf
```

检查清单：摘要存在，引用格式正确，数据来源已链接，方法论完整，图表已标注，结论回应假设，致谢已包含。

### 文献综述结构（PRISMA）

```
/autoresearch
Iterations: 15
Goal: Ensure all literature review sections follow PRISMA checklist
Scope: papers/lit-review/**/*.md
Metric: PRISMA checklist compliance % (higher is better)
Verify: python scripts/prisma-check.py | grep "compliance"
```

### 数据分析报告质量

```
/autoresearch
Iterations: 20
Goal: Ensure all analysis reports have methodology, data sources, visualizations, and conclusions
Scope: reports/analysis/**/*.md
Metric: report completeness score (higher is better)
Verify: python scripts/report-audit.py | grep "completeness"
```

### 研究场景探索

```
/autoresearch:scenario --domain product --format use-cases --depth deep
Scenario: Researcher evaluates autonomous iteration techniques across ML, DevOps, and content
Iterations: 30
```

---

## DevOps 与基础设施

### 减少 Docker 镜像大小

```
/autoresearch
Iterations: 10
Goal: Reduce Docker image size and build time
Scope: Dockerfile, .dockerignore
Metric: image size in MB (lower is better)
Verify: docker build -t bench . 2>&1 && docker images bench --format "{{.Size}}"
```

### 优化 Docker 构建时间

```
/autoresearch
Goal: Reduce Docker build time from 180s to under 60s
Scope: Dockerfile, .dockerignore
Verify: docker build --no-cache . 2>&1 | tail -1 | grep -oP '[\d.]+'
Iterations: 10
```

Claude 每次迭代针对一项优化：层顺序、多阶段构建、.dockerignore 规则、apt-get 清理、构建参数缓存。

### Kubernetes 部署优化

```
/autoresearch
Goal: Reduce pod startup time from 45s to under 15s
Scope: k8s/deployment.yaml, k8s/service.yaml, k8s/configmap.yaml
Verify: kubectl rollout status deployment/app --timeout=60s 2>&1 | grep -oP '\d+(?=s)'
Guard: kubectl get pods | grep -c 'Running'
Iterations: 10
```

跨越 `deployment.yaml` + `service.yaml` + `configmap.yaml` 的变更，当它们服务于同一目的时（例如"添加资源限制"触及 deployment + configmap），视为一个原子变更。

### 优化 CI/CD 流水线时长

```
/autoresearch
Goal: Reduce CI/CD pipeline from 12 minutes to under 5 minutes
Scope: .github/workflows/*.yml, Dockerfile, docker-compose.yml
Verify: gh run list --limit 1 --json durationMs --jq '.[0].durationMs / 60000'
Guard: docker compose up -d && sleep 5 && curl -sf http://localhost:3000/health
Iterations: 15
```

DevOps 中多文件变更很常见。规则：**相同意图 = 一次变更**，即使跨文件也如此。

**示例迭代：**
```bash
# 迭代 1：启用 Docker 层缓存（Dockerfile + CI workflow — 同一意图）
# 文件：Dockerfile, .github/workflows/ci.yml
git add Dockerfile .github/workflows/ci.yml
git commit -m "experiment(ci): enable Docker layer caching in build step"
# 验证：流水线时间从 12min 降至 9min ✓ 保留

# 迭代 2：并行化测试矩阵（仅 CI workflow）
# 文件：.github/workflows/ci.yml
git add .github/workflows/ci.yml
git commit -m "experiment(ci): split tests into 3 parallel matrix jobs"
# 验证：9min → 6min ✓ 保留

# 迭代 3：切换到精简基础镜像（Dockerfile + compose — 同一意图）
# 文件：Dockerfile, docker-compose.yml
git add Dockerfile docker-compose.yml
git commit -m "experiment(ci): switch node:20 to node:20-slim base image"
# 验证：6min → 5.2min ✓ 保留
```

| 一次变更（可以） | 两次变更（拆分为独立迭代） |
|-----------------|---------------------------------------------|
| 在 Dockerfile + compose + nginx 中修改端口 | 修改端口并添加新服务 |
| 在 Dockerfile + CI + package.json 中更新 Node 版本 | 更新 Node 并切换包管理器 |
| 在 CI workflow + Dockerfile 中添加缓存 | 添加缓存并并行化测试 |

### CI/CD 流水线速度

```
/autoresearch
Iterations: 15
Goal: Reduce CI pipeline duration from 12min to under 5min
Scope: .github/workflows/*.yml
Metric: pipeline duration in seconds (lower is better)
Verify: node scripts/estimate-ci-time.js
```

### 修复 CI/CD 失败

```
/autoresearch:fix
Target: gh run view --log-failed
Scope: .github/workflows/*.yml
```

### Terraform/IaC 安全合规

```
/autoresearch
Iterations: 20
Goal: Pass all tfsec security checks + reduce resource count
Scope: infra/*.tf
Metric: tfsec violations (lower is better)
Verify: tfsec . --format json | jq '.results | length'
```

### 基础设施安全审计

```
/autoresearch:security
Scope: infra/*.tf, .github/workflows/*.yml, Dockerfile
Focus: exposed secrets, container privileges, network policies
Iterations: 15
```

### 发布部署

```
/autoresearch:ship --type deployment --monitor 10
```

运行就绪检查清单，部署，然后监控 10 分钟。在错误峰值时触发自动回滚。

### DevOps 流水线的 CLI 调用

从命令行调用 autoresearch 用于 DevOps 工作流：

```bash
# 交互模式——Claude 引导优化
claude "/autoresearch
Goal: Reduce CI/CD pipeline from 12min to 5min
Scope: .github/workflows/*.yml, Dockerfile, docker-compose.yml
Verify: gh run list --limit 1 --json durationMs --jq '.[0].durationMs / 60000'
Iterations: 15"

# 非交互（CI/CD 模式）——无头运行
claude --print "/autoresearch
Goal: Reduce Docker build time
Scope: Dockerfile
Verify: docker build . 2>&1 | grep -oP 'total [\d.]+s' | grep -oP '[\d.]+'
Iterations: 10"

# 带 guard 防止破坏部署
claude "/autoresearch
Goal: Optimize Kubernetes resource usage
Scope: k8s/*.yaml
Verify: kubectl top pods -n prod --no-headers | awk '{sum+=\$3} END {print sum}'
Guard: kubectl rollout status deployment/app -n prod --timeout=60s
Iterations: 10"
```

### DevOps 实验的错误处理

DevOps 变更可能以代码变更不会有的方式失败——破坏部署、无法访问的服务、资源耗尽：

```bash
# 带超时的验证（防止停滞部署挂起）
timeout 120 kubectl rollout status deployment/app --timeout=90s 2>&1 \
  | grep -oP '\d+(?=s)' || echo "999"
# → 超时时返回 999，触发丢弃

# 带重试的健康检查（服务可能需要时间启动）
verify_with_retry() {
  for i in 1 2 3; do
    if curl -sf http://localhost:3000/health > /dev/null 2>&1; then
      return 0
    fi
    sleep 5
  done
  return 1  # 3 次重试后失败
}

# Guard：确保部署没有破坏生产
guard_production() {
  # 检查 pod 状态
  kubectl get pods -n prod | grep -v Running | grep -v Completed | grep -c . && return 1
  # 检查端点健康
  curl -sf "https://api.example.com/health" > /dev/null || return 1
  return 0
}
```

**常见 DevOps 失败模式及恢复：**

| 失败 | 检测 | 恢复 |
|---------|-----------|----------|
| 部署超时 | `kubectl rollout status` 非零退出 | `safe_revert()` 恢复之前的 YAML |
| OOM 被杀 | Pod 状态 = OOMKilled | 回滚资源变更，尝试更小的增量 |
| 健康检查失败 | `curl -f` 返回非零 | 回滚部署：`kubectl rollout undo` |
| 构建缓存未命中 | 构建时间激增 | 回滚 Dockerfile 变更，尝试不同的层策略 |
| 端口冲突 | 容器启动失败 | 回滚 compose + 应用配置中的端口变更 |

### 定义复杂流水线变更的指标

DevOps 指标通常需要复合测量：

```bash
# 流水线时长（分钟）
gh run list --limit 1 --json durationMs --jq '.[0].durationMs / 60000'

# Docker 镜像大小（MB）
docker images myapp:latest --format '{{.Size}}' | grep -oP '[\d.]+'

# 部署滚动时间（秒）
kubectl rollout status deployment/app 2>&1 | grep -oP '\d+(?= seconds)'

# 资源利用率（所有 pod 的平均 CPU）
kubectl top pods --no-headers | awk '{sum+=$3} END {print sum/NR}'

# 成本估算（计算小时）
kubectl get pods -o json | jq '[.items[].spec.containers[].resources.requests.cpu // "100m"] | map(rtrimstr("m") | tonumber) | add / 1000'
```

### 生产环境回滚

```bash
# Autoresearch 通过 safe_revert() 自动处理回滚：
# 1. 代码变更在验证前提交（阶段 4）
# 2. 如果验证失败，git revert 恢复之前的状态（阶段 6）
# 3. 对于 Kubernetes，在 safe_revert 中添加显式回滚：

# 在你的 Guard 命令中，组合代码检查 + 部署检查：
Guard: kubectl rollout status deployment/app --timeout=60s && curl -sf http://api.example.com/health

# 如果 guard 失败：
# 1. safe_revert() 回滚 git 提交（YAML 文件恢复）
# 2. kubectl apply -f k8s/ 重新应用已回滚的配置
# 3. kubectl rollout status 确认回滚成功

# 对于关键生产系统，添加部署前快照：
# Verify: kubectl apply -f k8s/ && kubectl rollout status deployment/app && curl -sf http://api.example.com/health | jq '.responseTime'
```

---

## 数据科学与机器学习

### Python 机器学习训练损失

```
/autoresearch
Goal: Reduce validation loss (val_bpb)
Scope: train.py, model.py
Metric: val_bpb (lower is better)
Verify: uv run train.py --epochs 1 2>&1 | grep "val_bpb" | tail -1 | awk '{print $NF}'
```

### 优化机器学习模型准确率

```
/autoresearch
Goal: Improve classification accuracy from 85% to 95%
Scope: model.py, config.yaml, data/augmentation.py
Verify: python train.py --eval-only 2>&1 | grep 'val_accuracy' | awk '{print $NF}'
Guard: python -m pytest tests/test_model.py -q
Noise: high
Min-Delta: 0.5
Iterations: 25
```

代理每次迭代针对一个超参数或架构变更：学习率、批大小、层数、Dropout 率、优化器、数据增强策略。每次实验在验证前提交，使得准确率下降时可以基于 git 回滚。

**示例迭代：**
```bash
# 迭代 1：提高学习率
# model.py: lr = 0.001 → lr = 0.01
git commit -m "experiment(model): increase learning rate from 0.001 to 0.01"
# 验证：accuracy = 87.2% (+2.2%) → 保留

# 迭代 2：添加数据增强
# data/augmentation.py: 添加随机翻转 + 旋转
git commit -m "experiment(data): add random flip and rotation augmentation"
# 验证：accuracy = 89.1% (+1.9%) → 保留

# 迭代 3：尝试更大的批大小
# config.yaml: batch_size = 32 → 128
git commit -m "experiment(config): increase batch size from 32 to 128"
# 验证：accuracy = 88.5% (-0.6%) → 丢弃（已回滚）
```

### SQL 查询优化

```
/autoresearch
Iterations: 15
Goal: Reduce total query execution time for dashboard queries
Scope: queries/dashboard/*.sql
Metric: total execution time in ms (lower is better)
Verify: psql -f scripts/bench-queries.sql | grep "total_ms"
```

### 数据管道质量

```
/autoresearch
Iterations: 20
Goal: Increase data validation pass rate from 85% to 99%
Scope: scripts/validators/*.py
Metric: validation pass rate % (higher is better)
Verify: python scripts/run_validations.py | grep "pass_rate"
```

---

## 设计与无障碍性

### WCAG 2.1 AA 合规性

```
/autoresearch
Iterations: 25
Goal: Reach WCAG 2.1 AA compliance — zero axe violations
Scope: src/components/**/*.tsx
Metric: axe violation count (lower is better)
Verify: npx playwright test a11y.spec.ts | grep "violations"
```

### 颜色对比度和设计令牌

```
/autoresearch
Iterations: 20
Goal: Replace all hardcoded colors/spacing with design tokens
Scope: src/**/*.tsx, src/**/*.css
Metric: hardcoded values count (lower is better)
Verify: grep -rE "#[0-9a-fA-F]{3,6}|px\b" src/ --include="*.tsx" --include="*.css" | wc -l
```

### 发布设计素材

```
/autoresearch:ship
Target: design/tokens/v2/
Type: content
```

---

## 人力资源与人员管理

### 职位描述清晰度

```
/autoresearch
Iterations: 15
Goal: Improve job descriptions — bias-free language, clear requirements, inclusive tone
Scope: content/job-descriptions/*.md
Metric: inclusivity score from textio-style checker (higher is better)
Verify: node scripts/jd-inclusivity-score.js
```

### 入职文档可读性

```
/autoresearch
Iterations: 10
Goal: Reduce average reading level of HR policies to grade 8
Scope: content/policies/*.md
Metric: Flesch-Kincaid grade level (lower is better)
Verify: node scripts/readability.js content/policies/
```

### 招聘场景

```
/autoresearch:scenario --domain business --depth deep
Scenario: Candidate moves through interview process from application to offer
Iterations: 30
```

### 面试题库

```
/autoresearch
Iterations: 20
Goal: Ensure all questions are behavioral (STAR format) + cover all competencies
Scope: content/interview-questions.md
Metric: STAR-format compliance % + competency coverage % (higher is better)
Verify: node scripts/interview-quality.js
```

---

## 运营

### 运维手册准确性与简洁性

```
/autoresearch
Iterations: 15
Goal: Reduce average runbook steps while maintaining completeness
Scope: docs/runbooks/*.md
Metric: avg steps per runbook (lower is better), constraint: all checklist items preserved
Verify: node scripts/runbook-audit.js
```

### SLA 合规文档

```
/autoresearch
Iterations: 10
Goal: Standardize all SOPs to template format with <100 words per step
Scope: docs/sops/*.md
Metric: template compliance % + avg words per step (higher compliance + lower words = better)
Verify: node scripts/sop-score.js
```

### 事故响应手册

```
/autoresearch
Iterations: 20
Goal: Ensure all playbooks have decision trees, escalation paths, rollback steps
Scope: docs/incident-playbooks/*.md
Metric: completeness checklist score (higher is better)
Verify: node scripts/playbook-completeness.js
```

---

## 文档与知识管理

### 为未知代码库生成文档

```
/autoresearch:learn --mode init --depth deep
Scope: src/**
```

Claude 探索代码库，检测项目类型（Web 应用、库、CLI、API），生成所有相关文档（架构、代码标准、概述、摘要），验证引用，并迭代修复任何幻觉的代码引用。仅在检测到 Dockerfile/CI 配置时才创建 deployment-guide.md。

### 重大重构后更新文档

```
/autoresearch:learn --mode update
Iterations: 3
```

使用 git-diff 范围确定优先变更区域。并行读取现有文档，动态更新所有 `docs/*.md`（无硬编码列表——也能捕获自定义文档）。验证修复循环确保更新后的引用有效。

### 检查文档健康状况

```
/autoresearch:learn --mode check
```

只读诊断：过时间隙（最后代码提交与最后文档提交之间的天数差）、验证警告、包含代码行数的文件清单、覆盖率评估。不修改任何文件。

---

## 与 MCP 服务器结合使用

Claude Code 支持 MCP（模型上下文协议）服务器。与 autoresearch 结合使用时，可以实现实时数据驱动的迭代循环。

### 数据库感知的查询优化

使用 PostgreSQL MCP 服务器对真实查询性能进行迭代——无需模拟数据：

```
/autoresearch
Goal: Optimize slow dashboard queries — reduce p95 query time
Scope: queries/dashboard/*.sql
Metric: avg query time in ms (lower is better)
Verify: Use MCP postgres tool to run EXPLAIN ANALYZE on each query, sum total costs
```

Claude 修改查询，通过 MCP 在实时数据库上运行 EXPLAIN ANALYZE，保留改进。每次迭代在真实数据上测试，而非合成基准。

### 分析驱动的内容优化

使用 Google Analytics 或 Plausible MCP 服务器：

```
/autoresearch
Goal: Improve blog post structure based on engagement metrics
Scope: content/blog/*.md
Metric: avg time on page for modified posts (higher is better)
Verify: Use MCP analytics tool to fetch page metrics, compare against baseline
```

### CRM 驱动的邮件模板优化

使用 HubSpot 或 Salesforce MCP 服务器：

```
/autoresearch
Goal: Optimize email templates based on actual open/reply rates
Scope: content/email-templates/*.md
Metric: avg open rate from CRM data (higher is better)
Verify: Use MCP CRM tool to pull latest campaign metrics for template variants
```

### 按用例推荐的 MCP 服务器

| MCP 服务器 | 用例 | 指标来源 |
|---|---|---|
| **PostgreSQL** | 查询优化、数据验证 | 查询执行时间、行数 |
| **GitHub** | 问题分类、PR 质量、CI 状态 | 问题计数、检查通过率 |
| **Puppeteer/Playwright** | 视觉回归测试、性能 | Lighthouse 分数、截图差异 |
| **Sentry** | 错误减少 | 错误数量、无崩溃率 |
| **Cloudflare** | 边缘性能 | 缓存命中率、TTFB |
| **Stripe** | 支付流程优化 | 结账完成率 |
| **Slack** | 通知质量、告警调优 | 消息投递、响应时间 |

---

## CI/CD 集成

在 GitHub Actions 流水线中自主运行 autoresearch。

### PR 上的安全审计

```yaml
# .github/workflows/security-audit.yml
name: Security Audit
on:
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * 1'  # 每周一凌晨 2 点

jobs:
  security-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Security Audit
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

### 主分支上的覆盖率门控

```yaml
# .github/workflows/coverage-gate.yml
name: Coverage Gate
on:
  push:
    branches: [main]

jobs:
  coverage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - name: Run autoresearch coverage sprint
        run: claude -p "/autoresearch --iterations 10 --goal 'Keep coverage above 85%' --verify 'npm test -- --coverage | grep All files' --fail-below 85"
```

### 夜间改进循环

```yaml
# .github/workflows/nightly-optimize.yml
name: Nightly Optimization
on:
  schedule:
    - cron: '0 3 * * *'  # 每天凌晨 3 点

jobs:
  optimize:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - name: Run overnight loop
        run: |
          claude -p "/autoresearch
          Iterations: 50
          Goal: Improve test coverage and reduce bundle size
          Scope: src/**/*.ts
          Verify: npm test -- --coverage | grep 'All files'
          Guard: npm run build"
      - name: Create PR with improvements
        run: claude -p "/autoresearch:ship --type code-pr --auto"
```

---

## 自定义验证脚本

当验证需要快速且机械化时，循环效果最佳。脚本必须输出可解析的数字并干净地退出。

### JavaScript 模板

```javascript
// scripts/score-example.js — 自定义评分模板
const fs = require('fs');
const file = process.argv[2];
const content = fs.readFileSync(file, 'utf-8');

// 你的评分逻辑
const score = content.split('\n').filter(l => l.startsWith('- ')).length;

// 输出必须是单行上的单个数字，便于解析
console.log(`SCORE: ${score}`);
process.exit(score > 0 ? 0 : 1);
```

### Python 模板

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

使用方法：

```
/autoresearch
Verify: python scripts/verify-coverage.py | grep "coverage"
```

### 基于 LLM 的内容质量评分器

使用快速、低成本的模型（Haiku）对内容进行评分：

```javascript
// scripts/content-quality-scorer.js
const Anthropic = require('@anthropic-ai/sdk');
const fs = require('fs');

const content = fs.readFileSync(process.argv[2], 'utf-8');
const client = new Anthropic();

async function score() {
  const msg = await client.messages.create({
    model: 'claude-haiku-4-5-20251001',
    max_tokens: 100,
    messages: [{
      role: 'user',
      content: `Score this content 0-100 for clarity, engagement, and SEO. Return ONLY a number.\n\n${content}`
    }]
  });
  const score = parseInt(msg.content[0].text.trim());
  console.log(`SCORE: ${score}`);
  process.exit(0);
}
score();
```

```
/autoresearch
Goal: All blog posts score 80+ on AI-assessed quality
Scope: content/blog/*.md
Metric: quality score from Haiku (higher is better)
Verify: node scripts/content-quality-scorer.js content/blog/latest.md
```

### 好的验证脚本规则

| 规则 | 原因 |
|------|-----|
| 在 10 秒内运行完成 | 快速 = 更多迭代 = 更多实验 |
| 输出单个可解析数字 | Claude 需要机械地提取指标 |
| 退出码 0 = 成功，非零 = 崩溃 | 清晰的通过/失败信号 |
| 无需人工判断 | 代理必须能够自主决策 |
| 确定性（相同输入 = 相同输出） | 非确定性指标会破坏反馈循环 |

---

## 领域适配参考

| 领域 | 指标 | 范围 | 验证命令 | Guard |
|--------|--------|-------|----------------|-------|
| Node.js/TS 后端 | 覆盖率 % | `src/**/*.ts` | `npm test -- --coverage` | — |
| Python 后端 | pytest 覆盖率 % | `app/**/*.py` | `pytest --cov=app` | `mypy app/` |
| Go 后端 | 测试覆盖率 % | `**/*.go` | `go test ./... -cover` | `go vet ./...` |
| Rust 后端 | 测试覆盖率 % | `src/**/*.rs` | `cargo tarpaulin` | `cargo clippy` |
| 前端 UI | Lighthouse 分数 | `src/components/**` | `npx lighthouse` | `npm test` |
| 机器学习训练 | val_bpb / loss | `train.py` | `uv run train.py` | — |
| 博客/内容 | 可读性分数 | `content/*.md` | 自定义脚本 | — |
| 性能 | 基准时间（ms） | 目标文件 | `npm run bench` | `npm test` |
| 网络爬虫 | 成功率 % | `scrapers/**/*.py` | 自定义测试脚本 | `pytest tests/scrapers/` |
| 安全 | OWASP + STRIDE | API/认证/中间件 | `/autoresearch:security` | — |

---

*相关：[chains-and-combinations.md](./chains-and-combinations.md) · [getting-started.md](./getting-started.md) · [autoresearch.md](./autoresearch.md)*
