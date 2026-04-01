# 链式组合 — 多命令流水线

autoresearch 的真正威力来自于将命令链接在一起。每个命令的输出作为下一个命令的输入。单次 `debug` 运行可以发现 bug；将其与 `fix` 链接可以自动修复它们。添加 `ship` 则会部署结果。整个过程中上下文得以保留——无需在步骤之间复制粘贴结果。

---

## 快速参考表

| 链式组合 | 适用场景 |
|-------|-------------|
| `plan → loop` | 开始一项新的指标改进 |
| `debug → fix` | 已知 bug，需要定位并修复 |
| `predict → debug` | 间歇性故障、复合问题 |
| `predict → security` | 部署前安全审查 |
| `scenario → debug` | 功能可用但需要边缘案例覆盖 |
| `security → fix → security` | 加固、修复、验证修复 |
| `loop → ship` | 优化完成，准备部署 |
| `scenario → loop` | 发现用例，然后进行优化 |
| `debug → fix → ship` | 生产问题：定位、修复、部署 |
| `plan → loop → security → ship` | 完整功能生命周期 |
| `scenario → security` | 从用户场景进行威胁建模 |
| `fix → loop → ship` | 修复阻塞项，然后改进，然后部署 |
| `predict → scenario,debug,fix,ship` | 完整质量流水线 |
| `learn → security` | 新代码库：先文档化，再审计 |
| `learn → predict` | 文档化，然后进行多专家分析 |
| `learn:check → learn:update` | 先检查健康状况，过时则更新 |
| `learn → scenario` | 文档化，然后压测边缘案例 |
| `reason → predict` | 收敛设计，然后进行多专家验证 |
| `reason → plan,fix` | 辩论方案，然后规划并实施 |
| `reason → scenario` | 收敛设计，然后压测边缘案例 |
| `predict → reason` | 识别问题，然后辩论解决方案 |
| `scenario → reason` | 发现边缘案例，然后辩论如何处理 |
| `reason → debug,fix,ship` | 完整主观流水线：辩论 → 验证 → 修复 → 部署 |

---

## 详细流水线指南

### Debug → Fix 流水线

**适用场景：** 某些东西坏了，你希望找到它并修复它。

**完整配置：**

```
# 步骤 1：找出所有 bug（15 次调查迭代）
/autoresearch:debug
Scope: src/**/*.ts
Symptom: Multiple test failures after dependency upgrade
Iterations: 15

# 步骤 2：修复所有发现的问题（30 次修复迭代）
/autoresearch:fix --from-debug
Guard: npm test
Iterations: 30
```

**快捷方式（从 debug 自动过渡到 fix）：**

```
/autoresearch:debug --fix
Scope: src/**/*.ts
Iterations: 30
```

**执行过程：**
1. Debug 阶段扫描代码库，运行测试/lint/类型检查，用科学方法调查每个失败
2. 每次迭代测试一个假设——已确认的 bug 记录到 findings
3. Fix 阶段读取 findings，按严重程度和级联影响排序修复
4. 每次修复迭代应用一个修复，运行 guard，保留或回滚
5. 持续直到所有 findings 得到解决或迭代次数耗尽

**时间估计：** 15 次 debug + 30 次 fix 迭代 ~ 对典型项目约 45 分钟

---

### Scenario → Debug → Fix 流水线

**适用场景：** 你想发现边缘案例，然后在其中找 bug，再修复它们。

**完整配置：**

```
# 步骤 1：发现边缘案例（25 次迭代）
/autoresearch:scenario --domain software --focus edge-cases
Scenario: User uploads files through the drag-and-drop interface
Iterations: 25

# 步骤 2：在发现的场景中寻找 bug（15 次迭代）
/autoresearch:debug
Scope: src/upload/**/*.ts
Symptom: Edge cases from scenario exploration — concurrent uploads, large files, network interruptions
Iterations: 15

# 步骤 3：修复发现的问题（20 次迭代）
/autoresearch:fix --from-debug
Guard: npm test
Iterations: 20
```

**执行过程：**
1. 场景探索器映射功能空间——正常路径、失败模式、边缘案例、滥用案例
2. 发现结果显示具体风险区域（例如："上传停滞时无超时机制"）
3. Debug 阶段将场景发现作为有针对性的症状提示，跳过通用扫描
4. Fix 阶段按级联安全顺序进行修复

**时间估计：** 25 + 15 + 20 次迭代 ~ 60 分钟

---

### Plan → Loop → Ship 流水线

**适用场景：** 从零开始启动一项新的改进计划。

**完整配置：**

```
# 步骤 1：确定正确的配置
/autoresearch:plan
Goal: Improve API response times across all endpoints

# 步骤 2：运行循环（plan 向导给出精确配置）
/autoresearch
Iterations: 50
Goal: Reduce p95 API response time to under 100ms
Scope: src/api/**/*.ts
Metric: p95 latency in ms (lower is better)
Verify: npm run bench:api | grep "p95"
Guard: npm test

# 步骤 3：发布改进成果
/autoresearch:ship --type code-pr --auto
```

**执行过程：**
1. Plan 向导检测你的技术栈，建议 scope/metric/verify 命令，运行 dry-run 确认基线
2. Loop 进行迭代——每次实验尝试一项改变，测量指标，改善则保留，否则回滚
3. Ship 工作流验证就绪状态（测试、类型、lint、构建），结合循环历史上下文创建 PR

**时间估计：** Plan（交互式，约 5 分钟）+ 50 次迭代（时间不定）+ Ship（5 分钟）

---

### Security → Fix → Ship 流水线

**适用场景：** 发布前安全加固。

**完整配置：**

```
# 步骤 1：发现漏洞（15 次迭代）
/autoresearch:security
Scope: src/**/*.ts
Iterations: 15

# 步骤 2：自动修复 Critical 和 High 级别发现（20 次迭代）
/autoresearch:fix --from-debug
Guard: npm test
Iterations: 20

# 步骤 3：重新审计确认修复（10 次迭代）
/autoresearch:security --diff
Iterations: 10

# 步骤 4：干净后发布
/autoresearch:ship --type code-release
```

**快捷方式（组合：审计 + 自动修复 + CI 门控）：**

```
/autoresearch:security --fix --fail-on critical
Iterations: 25
```

**执行过程：**
1. 安全审计构建 STRIDE 威胁模型，遍历 OWASP Top 10，记录每个发现及代码证据
2. Fix 阶段读取安全发现，按严重程度排序（Critical 优先），逐一修复
3. 重新审计（`--diff`）只检查自上次审计以来修改的文件——确认补丁已生效
4. Ship 工作流在部署前运行最终就绪检查

**时间估计：** 15 + 20 + 10 次迭代 + ship ~ 75 分钟

---

### 完整开发生命周期

**适用场景：** 从构思到发布构建一个功能。

**完整配置：**

```
# 1. 探索场景和边缘案例
/autoresearch:scenario --domain software --depth deep
Scenario: New payment processing feature with multiple providers
Iterations: 30

# 2. 规划改进方案
/autoresearch:plan
Goal: Implement payment processing with 95%+ test coverage

# 3. 以测试覆盖率为指标迭代构建
/autoresearch
Iterations: 50
Goal: Increase payment module test coverage to 95%
Scope: src/payments/**/*.ts, src/payments/**/*.test.ts
Metric: coverage % (higher is better)
Verify: npm test -- --coverage --collectCoverageFrom='src/payments/**' | grep "All files"

# 4. 审计支付代码的安全性
/autoresearch:security
Scope: src/payments/**/*.ts
Focus: Payment processing, PCI DSS, data encryption
Iterations: 15

# 5. 修复安全发现
/autoresearch:fix --from-debug
Guard: npm test
Iterations: 20

# 6. 发布
/autoresearch:ship --type code-pr
```

**执行过程：**
1. 场景探索器在编写一行代码之前就映射完整功能空间
2. Plan 向导根据场景发现生成精确的循环配置
3. Loop 迭代构建功能，每次提交提高覆盖率
4. 安全审计针对支付特定威胁（PCI DSS、加密、注入）验证实现
5. Fix 以测试为 guard 解决任何发现，防止回归
6. Ship 将所有内容打包成附带完整上下文的 PR

**时间估计：** 30 + 50 + 15 + 20 次迭代 + plan/ship 开销 ~ 3-4 小时

---

### Predict → Debug 流水线（v1.7.0 新增）

**适用场景：** 间歇性故障、"在我机器上能跑"的 bug、复合问题。

**完整配置：**

```
/autoresearch:predict --chain debug
Scope: src/auth/**
Goal: Investigate intermittent 500 errors
```

**执行过程：**
1. 5 个角色独立分析 auth 代码（架构审查员、安全分析师、性能工程师、可靠性工程师、魔鬼代言人）
2. 辩论阶段：每个角色提出假设并提供支持证据
3. 共识：带排名的假设队列（例如连接池 60%、竞态条件 25%、基础设施 15%）
4. Debug 循环按优先级顺序测试假设——2-4 次迭代找到根本原因，而非 10 次以上

**没有 predict：** Claude 猜测 → 测试 → 错误 → 再猜测 → 10 次迭代才找到根本原因。
**有 predict：** 5 位专家辩论 → 带排名的假设 → debug 按顺序测试 → 2-3 次迭代找到根本原因。

**时间估计：** Predict 阶段（约 5 分钟）+ 5-10 次 debug 迭代 ~ 总计 20 分钟

---

### Predict → Security 流水线（v1.7.0 新增）

**适用场景：** 部署前安全审查、合规审计。

**完整配置：**

```
/autoresearch:predict --adversarial --chain security
Scope: src/api/**, src/auth/**
Goal: Security audit before production deploy
```

**执行过程：**
1. 对抗性角色集：红队攻击者发现漏洞，蓝队防御者验证防御，内部威胁检查权限提升，供应链分析师审计依赖，法官评估证据质量
2. 辩论揭示多步攻击链，而不仅仅是单个漏洞
3. 攻击向量按可利用性排名
4. 安全审计从预排名的向量开始，而非顺序遍历 OWASP 清单

**没有 predict：** 单个代理遍历 OWASP 清单 → 发现单个漏洞。
**有 predict：** 5 个对抗性角色发现多步攻击链 → 安全以代码证据逐一验证。

**时间估计：** Predict 阶段（约 5 分钟）+ 15 次 security 迭代 ~ 35 分钟

---

### 完整 Predict 流水线（v1.7.0 新增）

**适用场景：** 新功能发布、重大版本、零上下文丢失的质量流水线。

**完整配置：**

```
/autoresearch:predict --chain scenario,debug,security,fix,ship
Scope: src/**
Goal: Full quality pipeline before release
```

**执行过程：**
1. **Predict** — 多视角分析，发现结果排名，识别风险区域
2. **Scenario** — 从 predict 发现生成边缘案例和失败模式
3. **Debug** — 利用发现作为有针对性的提示，在识别出的风险区域中寻找 bug
4. **Security** — 审计来自 predict 对抗性分析的攻击向量
5. **Fix** — 修复所有发现，按级联感知排序（根本原因在下游效应之前）
6. **Ship** — 在所有前序阶段信息指导下自信部署

**时间估计：** 完整流水线 ~ 对中型代码库约 2-3 小时

---

### Learn 流水线

文档是基础——先了解代码库，然后链接到专门命令。

**Learn → Security：**

```
/autoresearch:learn --mode init --depth deep
/autoresearch:security
Iterations: 15
```

第一轮：生成综合文档。第二轮：安全审计使用文档作为上下文，更快找到盲点。

**Learn → Predict → Debug：**

```
/autoresearch:learn --mode update
/autoresearch:predict --chain debug
```

更新文档，然后从多个专家角度预测问题，然后调试最可能的问题。

**Check → Update（条件性）：**

```
/autoresearch:learn --mode check
# 如果报告显示"过期"或"需要关注"：
/autoresearch:learn --mode update
```

在进行完整更新周期之前做轻量级健康检查。当文档已经是最新的时候节省时间。

---

### Reason → Predict → Fix 流水线

**适用场景：** 需要实证验证的主观设计决策。

**完整配置：**

```
# 步骤 1：对抗性地完善架构提案
/autoresearch:reason --chain predict,fix
Task: Design the caching strategy for our high-traffic API
Domain: software
Iterations: 6
```

**执行过程：**
1. **Reason**（6 轮）：生成、批评并综合缓存方案。盲审法官收敛到最强的设计。
2. **Predict**（自动）：5 位专家角色独立压测收敛后的设计。可能发现法官遗漏的问题。
3. **Fix**（自动）：为 predict 确认的任何问题实施修复。

**核心原则：** Reason 的盲审法官是主观适应度函数——在没有指标时决定什么是"最好的"。Predict 的专家角色然后进行实证验证。如果 predict 推翻了 reason 的共识，实证证据获胜。

---

## 快捷标志

这些标志将多步链压缩为单个命令：

| 标志 | 效果 |
|------|--------|
| `debug --fix` | Debug 阶段完成后自动过渡到 fix，无需手动步骤 |
| `security --fix` | 审计后立即自动修复 Critical/High 发现 |
| `fix --from-debug` | Fix 阶段读取之前的 debug 发现，而不重新扫描 |
| `predict --chain` | 将 predict 输出自动链接到指定的下一个命令 |
| `security --diff` | 只审计自上次安全运行以来更改的文件 |
| `security --fail-on critical` | 对 CI/CD 门控中的 critical 发现返回非零退出码 |

**组合标志：**

```bash
# 增量安全 + 自动修复 + CI 门控，一条命令完成
/autoresearch:security --diff --fix --fail-on critical --iterations 15

# 快速整夜完整流水线
/autoresearch:predict --chain scenario,debug,security,fix,ship

# 受控的 debug-then-fix 冲刺（共 45 次迭代）
/autoresearch:debug --fix
Iterations: 45
```

---

## 构建自定义链

以**每个命令产出什么**和**下一个命令消耗什么**来思考链式组合：

```
predict  →  带排名的发现、风险区域、假设队列
scenario →  边缘案例、失败模式、用例地图
debug    →  带文件:行号证据和严重程度评级的 bug 列表
security →  带 OWASP/STRIDE 标签的漏洞列表
fix      →  修复后的代码，经 guard 验证
loop     →  指标改进，已提交的变更
ship     →  PR/发布/部署制品
```

**设计规则：** 每个阶段的输出应该使下一个阶段的输入更精准。如果 debug 发现模糊，security 就没有足够的上下文来聚焦。如果 scenario 只映射正常路径，debug 就不知道该往哪里看。

**常见自定义链：**

```bash
# 爬虫加固：发现什么会损坏，然后修复它
/autoresearch:scenario --domain software --focus edge-cases
Scenario: Web scraper hits anti-bot measures and rate limits

/autoresearch:debug
Scope: scrapers/**/*.py
Symptom: Edge cases from scenario — CAPTCHAs, IP blocking, infinite scroll

/autoresearch:fix --from-debug
Guard: python -m pytest tests/scrapers/

# 内容流水线：优化然后发布
/autoresearch
Iterations: 25
Goal: Maximize SEO score for blog post

/autoresearch:ship
Target: content/blog/my-post.md
Type: content
```

---

## 链式决策流程图

```
                    开始
                      |
          +-----------+-----------+
          |           |           |
    有什么      需要边缘      从头
    坏了？       案例？      开始？
          |           |           |
        debug      scenario     plan
          |           |           |
         fix         debug      loop
          |           |           |
      （可选）        fix         |
         ship         |         ship
                     ship
                      |
          +-----------+-----------+
          |           |           |
    需要          部署前        完整
   安全？         审查？      流水线？
          |           |           |
       security    predict    predict
          |      --adversarial    |
          fix         |       scenario,
          |        security    debug,
       security       |       security,
       --diff         fix       fix,
          |           |         ship
         ship        ship
```

**快速决策指南：**

```
有东西坏了？               → debug → fix → ship
需要边缘案例？             → scenario → debug → fix
需要安全？                 → predict --adversarial → security → fix → ship
从头开始？                 → plan → loop → ship
完整流水线？               → predict → scenario,debug,security,fix,ship
生产事故？                 → predict --chain debug → fix → ship
合规审计？                 → security → fix → security --diff → ship
升级后损坏？               → predict --chain fix → ship
```

---

## 跨阶段上下文保留

链式组合的一个关键优势：上下文自动向前传递。

- `debug` 将发现写入 `debug-results.tsv` — `fix --from-debug` 读取它
- `predict` 将分析写入 `codebase-analysis.md` — 下游阶段读取它
- `security` 将审计写入 `security/` 文件夹 — `security --diff` 与之对比
- `ship` 读取完整的 git 历史，了解什么改变了，为什么改变

你永远不需要总结一个阶段的输出然后粘贴到下一个阶段。链式组合会自动完成。

---

*相关：[getting-started.md](./getting-started.md) · [autoresearch.md](./autoresearch.md) · [autoresearch-debug.md](./autoresearch-debug.md)*
