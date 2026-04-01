<div align="center">

# /autoresearch:security — 安全审计师

**By [Udit Goenka](https://udit.co)**

[![Version](https://img.shields.io/badge/version-1.8.1-blue.svg)](https://github.com/uditgoenka/autoresearch/releases)

</div>

---

综合安全审计，采用 STRIDE 威胁建模、OWASP Top 10，以及 4 个敌对角色的红队对抗分析。`/autoresearch:security` 不只是扫描已知 CVE 然后停止——它针对你的特定代码库构建完整的威胁模型，映射每一个信任边界，然后迭代地探测每个攻击向量，每个已确认的发现都需要代码证据。没有理论漏洞。每个发现都附带文件:行号引用、攻击场景和缓解方案。

---

## 工作原理——7 阶段架构

```
┌─────────────────────────────────────────────────────────────┐
│                    SETUP PHASE (once)                       │
│                                                             │
│  1. Codebase Recon      Tech stack, deps, configs, routes  │
│  2. Asset Identification  Data stores, auth, APIs, inputs  │
│  3. Trust Boundary Map  Browser↔Server, Public↔Auth,       │
│                         User↔Admin, Internal↔External       │
│  4. STRIDE Threat Model  6 threat categories × every asset │
│  5. Attack Surface Map  Entry points, data flows, abuse    │
│  6. Baseline            Run npm/pip/go audit + lint        │
├─────────────────────────────────────────────────────────────┤
│                    AUTONOMOUS LOOP                          │
│                                                             │
│  LOOP (FOREVER or N times):                                 │
│    1. Select untested attack vector from threat model       │
│    2. Deep-dive into target code                            │
│    3. Validate with code evidence (file:line + scenario)    │
│    4. Classify: severity + OWASP category + STRIDE tag      │
│    5. Log to security-audit-results.tsv                     │
│    6. Print STRIDE/OWASP coverage every 5 iterations        │
│    7. Repeat                                                │
├─────────────────────────────────────────────────────────────┤
│                    FINAL REPORT                             │
│                                                             │
│  Severity-ranked findings with code evidence + mitigations  │
│  STRIDE coverage matrix + OWASP coverage matrix            │
│  Prioritized remediation roadmap                            │
└─────────────────────────────────────────────────────────────┘
```

---

## STRIDE 威胁模型

STRIDE 是进行穷尽式威胁分类的框架。代码库中的每项资产都会针对全部六个威胁类别进行评估：

| 威胁 | 问题 | 示例发现 |
|--------|----------|------------------|
| **S**poofing（欺骗） | 攻击者能否冒充用户或服务？ | 弱身份验证、缺少 CSRF token、伪造 JWT、未签名 webhook |
| **T**ampering（篡改） | 数据能否在传输或存储中被修改？ | 缺少输入验证、SQL 注入、批量赋值、缺少 HMAC |
| **R**epudiation（抵赖） | 行为能否在无证据的情况下被否认？ | 缺少审计日志、未签名事务、无请求追踪 |
| **I**nfo Disclosure（信息泄露） | 敏感数据能否泄露给未授权方？ | 日志中的 PII、冗长错误消息、生产环境的调试端点 |
| **D**enial of Service（拒绝服务） | 服务能否被中断或降级？ | 缺少限速、正则表达式 ReDoS、无界文件上传、无超时 |
| **E**levation of Privilege（权限提升） | 用户能否获得超出其角色的访问权限？ | IDOR、损坏的访问控制、路径遍历、通过 API 进行权限提升 |

每个已确认的发现都被标记上 STRIDE 类别并记录到威胁模型中。每 5 次迭代报告一次覆盖情况。

---

## 4 个红队角色

每次迭代轮换对抗视角，确保没有任何攻击面仅从单一角度接近：

| 角色 | 思维方式 | 关注内容 |
|---------|---------|-------------------|
| **Security Adversary（安全对手）** | "我是一名从外部攻破该系统的黑客" | 身份验证绕过、注入攻击、数据暴露、会话劫持、XSS |
| **Supply Chain Attacker（供应链攻击者）** | "我正在攻陷依赖项或 CI/CD 流水线" | 依赖项中的已知 CVE、名称抢注、未签名制品、受损构建步骤 |
| **Insider Threat（内部威胁）** | "我是一名拥有合法访问权限的恶意员工" | 权限提升、横向访问其他用户数据、数据外泄路径 |
| **Infrastructure Attacker（基础设施攻击者）** | "我在攻击部署环境，而非代码" | 容器逃逸、暴露的服务、硬编码环境变量、网络分段漏洞 |

---

## 所有标志

| 标志 | 用途 |
|------|---------|
| `--diff` | 仅审计自上次审计以来变更的文件（增量模式——快速 PR 检查） |
| `--fix` | 审计完成后自动修复已确认的 Critical/High 发现 |
| `--fail-on <severity>` | CI/CD 门控时以非零退出（`critical`、`high`、`medium`） |

标志可自由组合：

```
/autoresearch:security --diff --fix --fail-on critical
```

执行顺序：`--diff` 缩小范围 → 审计运行 → `--fix` 修复 → `--fail-on` 对剩余发现进行门控。

---

## 必须提供代码证据

每个发现都必须包含代码证据。不记录理论漏洞。所需格式：

```markdown
### [CRITICAL] JWT Algorithm Confusion
- **OWASP:** A07 — Authentication Failures
- **STRIDE:** Spoofing
- **Location:** src/middleware/auth.ts:18
- **Confidence:** Confirmed
- **Attack Scenario:**
  1. Attacker crafts JWT with "alg": "none"
  2. Server accepts token without signature verification
  3. Attacker gains access as any user including admins
- **Code Evidence:**
  // Line 18 — no algorithm restriction
  const decoded = jwt.verify(token, process.env.JWT_SECRET);
- **Mitigation:**
  const decoded = jwt.verify(token, process.env.JWT_SECRET, {
    algorithms: ['HS256']
  });
```

---

## 示例

### 1. 完整审计——无限迭代

```
/autoresearch:security
```

运行至中断。构建威胁模型，然后迭代探测每个向量。最适合彻夜的全面扫描。

---

### 2. 有界审计

```
/autoresearch:security
Iterations: 10
```

精确 10 次安全扫描迭代。优先处理最高风险向量。

---

### 3. 聚焦身份验证流程

```
/autoresearch:security
Scope: src/api/**/*.ts, src/middleware/**/*.ts
Focus: authentication and authorization flows
Iterations: 15
```

缩小到与身份验证相关的代码。在登录、JWT、session 或权限逻辑变更后使用。

---

### 4. 增量模式——仅审计自上次审计以来变更的文件

```
/autoresearch:security --diff
```

与上次审计基线进行比较。仅检查自那时以来变更的文件。适合 PR 评审——快速、有针对性、不冗余。

---

### 5. 自动修复 Critical 和 High 发现

```
/autoresearch:security --fix
Iterations: 15
```

运行完整审计，然后将已确认的 Critical/High 发现交给 `/autoresearch:fix` 进行自动修复。

---

### 6. CI/CD 门控——在 Critical 时失败

```
/autoresearch:security --fail-on critical
Iterations: 10
```

若审计后仍有任何 Critical 发现则以非零退出码退出。自动阻止合并/部署。

---

### 7. Python / Flask 审计

```
/autoresearch:security
Scope: app/**/*.py, tests/**/*.py
Focus: Flask routes, SQLAlchemy models, auth decorators
Iterations: 15
```

检查通过 ORM 误用导致的 SQL 注入、缺少 `@login_required`、表单中的 CSRF 漏洞、不安全的反序列化，以及通过 `pip audit` 发现的依赖项 CVE。

---

### 8. Go 安全审计

```
/autoresearch:security
Scope: internal/**/*.go, cmd/**/*.go
Focus: HTTP handlers, authentication middleware, database layer
Iterations: 15
```

检查通过 `fmt.Sprintf` 在查询中导致的 SQL 注入、goroutine 泄漏、安全关键路径上未检查的错误返回、缺少输入验证，以及 `gosec` 发现。

---

### 9. 基础设施和 DevOps 审计

```
/autoresearch:security
Scope: Dockerfile, docker-compose.yml, .github/workflows/**/*.yml, k8s/**/*.yaml
Focus: container configuration, CI/CD pipeline security, secrets management
Iterations: 12
```

检查特权容器、env var 中的硬编码 secret、暴露的端口、缺少网络策略、未签名基础镜像、CI/CD secret 注入风险，以及过于宽泛的 IAM 角色。

---

### 10. 组合审计 + 修复 + 门控

```
/autoresearch:security --diff --fix --fail-on critical
Iterations: 15
```

对变更文件进行增量审计 → 自动修复 Critical/High → 对任何剩余 Critical 进行门控。一条命令完成完整的 PR 安全流水线。

---

### 11. 合规准备

```
/autoresearch:security
Iterations: 20
Focus: OWASP Top 10 coverage, audit logging, data protection
```

为合规文档最大化 OWASP 覆盖矩阵。20 次迭代确保调查了所有 10 个类别。

---

### 12. 快速发布前健全性检查

```
/autoresearch:security
Iterations: 5
```

5 次高优先级迭代，针对最关键的向量。不全面——在发布前捕获明显问题。

---

## 会话输出示例

```
> /autoresearch:security
> Iterations: 10

[Setup] Scanning codebase...
  Tech stack: Next.js 16, TypeScript, MongoDB, JWT auth
  Assets: 3 data stores, 14 API routes, 2 external services
  Trust boundaries: 4 identified
  STRIDE threats: 18 modeled
  Attack vectors: 22 mapped

[Iteration 1] Testing: IDOR on /api/users/:id
  → CONFIRMED HIGH (A01/EoP) — src/api/users.ts:42

[Iteration 2] Testing: JWT algorithm validation
  → CONFIRMED CRITICAL (A07/Spoofing) — src/middleware/auth.ts:18

[Iteration 3] Testing: Rate limiting on /api/auth/login
  → CONFIRMED MEDIUM (A04/DoS) — src/api/auth.ts:15

[Iteration 4] Testing: SQL injection in search endpoint
  → DISPROVEN — parameterized queries used correctly

[Iteration 5] Testing: PII exposure in error responses
  → CONFIRMED HIGH (A09/Info Disclosure) — src/api/errors.ts:31

[Iteration 6] Testing: CSRF protection on state-changing routes
  → CONFIRMED MEDIUM (A01/Tampering) — middleware missing on 3 routes

[Iteration 7] Testing: Dependency CVEs via npm audit
  → CONFIRMED HIGH (A06) — lodash@4.17.20 vulnerable to prototype pollution

[Iteration 8] Testing: Debug endpoints in production
  → CONFIRMED MEDIUM (A05/Info Disclosure) — /api/_debug enabled by env flag

[Iteration 9] Testing: Webhook signature validation
  → CONFIRMED HIGH (A08/Tampering) — signature not verified before processing

[Iteration 10] Testing: Path traversal on file download endpoint
  → DISPROVEN — path.resolve + allowlist used correctly

=== Security Audit Complete (10/10 iterations) ===
STRIDE Coverage: S[✓] T[✓] R[✗] I[✓] D[✓] E[✓] — 5/6
OWASP Coverage: A01[✓] A02[✗] A03[✓] A04[✓] A05[✓] A06[✓] A07[✓] A08[✓] A09[✓] A10[✗] — 8/10
Findings: 1 Critical, 4 High, 3 Medium, 0 Low
```

---

## 链接模式

### security → fix → security（重新审计）

修复已确认发现，然后重新审计以验证修复效果：

```
# 第 1 步：完整审计
/autoresearch:security
Iterations: 15

# 第 2 步：修复 Critical/High 发现
/autoresearch:fix --from-security
Iterations: 30

# 第 3 步：重新审计以确认修复
/autoresearch:security --diff
Iterations: 10
```

---

### predict → security

在审计前获取对抗性威胁情报：

```
# 第 1 步：关于攻击面的专家预测
/autoresearch:predict
Question: What are the most likely attack vectors for a Next.js app with JWT auth and MongoDB?
Personas: security-engineer, red-team-hacker, compliance-officer

# 第 2 步：基于这些预测的安全审计
/autoresearch:security
Focus: [vectors identified by predict]
Iterations: 15
```

---

### security → fix → ship

完整的发布前安全流水线：

```
# 1. 审计
/autoresearch:security --fail-on high
Iterations: 15

# 2. 修复所有 Critical/High
/autoresearch:fix --from-security
Iterations: 30

# 3. 干净发布
/autoresearch:ship --auto
```

---

## CI/CD 集成

### GitHub Actions——PR 门控 + 每周扫描

```yaml
# .github/workflows/security-audit.yml
name: Security Audit
on:
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 2 * * 1'  # Weekly Monday 2am

jobs:
  security-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # needed for --diff

      - name: Run Security Audit
        run: |
          if [ "${{ github.event_name }}" = "pull_request" ]; then
            claude -p "/autoresearch:security --diff --fail-on critical --iterations 5"
          else
            claude -p "/autoresearch:security --fail-on high --iterations 15"
          fi

      - name: Upload Security Report
        uses: actions/upload-artifact@v4
        with:
          name: security-report
          path: security/
          retention-days: 90
```

### GitHub Actions——合并后审计并自动修复

```yaml
# .github/workflows/security-remediate.yml
name: Security Remediation
on:
  push:
    branches: [main]

jobs:
  audit-and-fix:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Audit and auto-fix Critical/High
        run: |
          claude -p "/autoresearch:security --diff --fix --fail-on critical --iterations 10"
      - name: Commit fixes if any
        run: |
          git diff --quiet || (git add -A && git commit -m "fix: auto-remediate security findings")
```

### 何时运行

| 场景 | 建议 |
|----------|---------------|
| 重大发布前 | `/autoresearch:security` 加 `Iterations: 15` |
| 快速健全性检查 | `/autoresearch:security` 加 `Iterations: 5` |
| 彻夜全面审计 | `/autoresearch:security`（无限制） |
| CI/CD 门控 | `/autoresearch:security --fail-on critical --iterations 10` |
| PR 评审（变更文件） | `/autoresearch:security --diff --iterations 5` |
| 身份验证/API 变更后 | `/autoresearch:security --diff --fix` |
| 合规准备 | `/autoresearch:security` 加 `Iterations: 20` |

---

## 输出结构

每次安全会话创建一个结构化目录：

```
security/260318-1204-stride-owasp-full-audit/
├── overview.md                 执行摘要 + 所有报告的链接
├── threat-model.md             每项资产的 STRIDE 分析 + 信任边界
├── attack-surface-map.md       入口点、数据流、滥用路径
├── findings.md                 按严重性排名的所有发现，附代码证据
├── owasp-coverage.md           每个类别的 OWASP Top 10 覆盖矩阵
├── dependency-audit.md         npm/pip/go 审计结果 + CVE 详情
├── recommendations.md          附代码示例的优先修复路线图
└── security-audit-results.tsv  机器可读的迭代日志
```

`findings.md` 是主要交付物。所有其他报告提供上下文、覆盖率和路线图。TSV 支持跨审计的程序化处理和趋势追踪。

---

## OWASP Top 10 覆盖

每次迭代针对未覆盖的 OWASP 类别——审计追踪覆盖情况并优先处理缺口：

| ID | 类别 | 检查项 |
|----|----------|--------|
| A01 | Broken Access Control | IDOR、缺少认证中间件、权限提升、路径遍历 |
| A02 | Cryptographic Failures | 明文 secret、弱哈希算法、静态加密缺失 |
| A03 | Injection | SQL、NoSQL、命令、XSS、模板、LDAP 注入 |
| A04 | Insecure Design | 缺少限速、竞态条件、CSRF 漏洞、业务逻辑缺陷 |
| A05 | Security Misconfiguration | 调试模式开启、默认凭据、缺少安全响应头 |
| A06 | Vulnerable Components | npm/pip/go 依赖项中的已知 CVE、过时包 |
| A07 | Auth Failures | JWT 缺陷、session 固定、弱密码策略、MFA 损坏 |
| A08 | Data Integrity Failures | 未签名 webhook、不安全反序列化、未签名 CI/CD 制品 |
| A09 | Logging Failures | 缺少审计日志、日志中的敏感数据、无异常告警 |
| A10 | SSRF | 服务器端请求中的未验证 URL、DNS 重绑定、开放重定向 |

覆盖率以如下方式计算并报告：`(owasp_tested/10)*50 + (stride_tested/6)*30 + min(findings, 20)`。越高越彻底。理论最大值：100。

---

## 技巧

**对代码库进行首次审计时运行无限制模式。** 威胁模型设置是摊销成本——更多迭代意味着更好的 OWASP/STRIDE 覆盖，无需成比例增加额外设置成本。

**对所有 PR 检查使用 `--diff`。** 每次 PR 进行全量审计既昂贵又冗余。增量模式捕获变更中引入的新漏洞，而不重新审计已评审的代码。

**`--fail-on critical` 是 CI 门控的最低要求。** 绝不带未评审的 Critical 发现发布。对安全敏感服务（身份验证、支付、医疗）考虑使用 `--fail-on high`。

**`--fix` 后重新审计。** 自动修复会处理发现，但始终应跟进有针对性的重新审计（`--diff`）以验证修复没有引入新向量。

**单独查看 `dependency-audit.md`。** 依赖项中的 CVE 在此处追踪。若 CVE 无法立即修补（无可用修复），在 `recommendations.md` 中记录补偿性控制措施。

**对于不熟悉的威胁场景，与 predict 配对使用。** 在对新技术栈进行首次审计前，使用 security-engineer 和 red-team-hacker 角色运行 `/autoresearch:predict`。

**准确标记发现的严重性。** Critical 保留给具有直接影响的可利用漏洞（身份验证绕过、RCE、数据外泄）。不要为了避免修复而降级——`--fail-on` 门控依赖准确的严重性标记。

---

<div align="center">

**Built by [Udit Goenka](https://udit.co)** | [GitHub](https://github.com/uditgoenka/autoresearch) | [Follow @iuditg](https://x.com/iuditg)

</div>
