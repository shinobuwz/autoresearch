# 安全工作流 —— /autoresearch:security

使用 autoresearch 循环迭代发现、验证和报告漏洞的自主安全审计。将 STRIDE 威胁建模、OWASP Top 10 扫描和红队对抗性分析组合到单个自主循环中。

**输出：** 包含威胁模型、发现、缓解措施和迭代日志的按严重程度排序的安全报告。

## 触发条件

- 用户调用 `/autoresearch:security`
- 用户说"安全审计"、"运行安全扫描"、"对此代码库进行威胁建模"、"查找漏洞"
- 用户说"红队此应用"、"OWASP 审计"、"STRIDE 分析"

## 循环支持

支持无界和有界模式：

```
# 无限 —— 持续查找漏洞直到中断
/autoresearch:security

# 有界 —— 精确运行 N 次安全扫描迭代
/autoresearch:security
Iterations: 10

# 带目标范围
/autoresearch:security
Scope: src/api/**/*.ts, src/middleware/**/*.ts
Focus: authentication and authorization flows
```

## 前置条件：交互式设置（无标志调用时）

**关键 —— 阻塞性前置条件：** 如果 `/autoresearch:security` 在没有 `--diff`、scope 或 focus 的情况下调用，你必须先扫描代码库，然后使用 `AskUserQuestion` 在进入任何阶段之前收集用户输入。不要跳过此步骤。

**单次批量调用 —— 一次性提出全部 3 个问题：**

你必须在**一次**调用中使用 `AskUserQuestion` 提出全部 3 个问题：

| # | 标题 | 问题 | 选项（来自代码库扫描） |
|---|--------|----------|------------------------------|
| 1 | `Scope` | "我应该审计什么？" | "整个代码库（全面）"、"仅 API 路由 + 中间件"、"认证 + 授权"、"仅面向外部的代码" |
| 2 | `Depth` | "需要多彻底？" | "快速扫描（5 次迭代）"、"标准审计（15 次迭代）"、"深度审计（30+ 次迭代）"、"无限" |
| 3 | `Action` | "对已确认的漏洞应该做什么？" | "仅报告（只读）"、"报告 + 自动修复严重/高危"、"报告 + CI 门控（严重时失败）" |

**重要：** 始终在单次调用中询问所有问题 —— 永远不要一次一个。

如果内联提供了标志，跳过交互式设置，直接继续。

## 架构

```
┌─────────────────────────────────────────────────────────────┐
│                  设置阶段（一次）                              │
│                                                             │
│  1. 扫描代码库 → 识别技术栈、框架、API                         │
│  2. 映射资产 → 数据存储、认证、外部服务                         │
│  3. 识别信任边界 → 客户端/服务端、API/DB                       │
│  4. 生成 STRIDE 威胁模型                                      │
│  5. 构建攻击面地图                                            │
│  6. 创建 security-audit-results.tsv 日志                     │
│  7. 建立基线（计算已知问题）                                   │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                  自主循环                                     │
│                                                             │
│  每次迭代：从威胁模型中选取一个攻击向量，尝试发现/验证漏洞，     │
│  记录结果，继续下一个向量。                                    │
│                                                             │
│  LOOP（无限或 N 次）：                                        │
│    1. 回顾：威胁模型 + 过去发现 + 结果日志                     │
│    2. 选取：选择下一个未测试的攻击向量                         │
│    3. 分析：深入目标代码以分析该向量                           │
│    4. 验证：构建证据（代码路径、输入、输出）                    │
│    5. 分类：严重程度 + OWASP 类别 + STRIDE 类别               │
│    6. 记录：追加到结果日志                                     │
│    7. 重复                                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 设置阶段 —— 威胁模型生成

### 步骤 1：代码库侦察

扫描项目以构建上下文：

```
读取：
  - package.json / requirements.txt / go.mod（依赖）
  - .env.example / 配置文件（secrets 处理）
  - Dockerfile / docker-compose.yml（基础设施）
  - API 路由文件（攻击面）
  - 认证/中间件文件（信任边界）
  - 数据库 schemas/模型（数据资产）
  - CI/CD 配置（供应链）
```

### 步骤 2：资产识别

列举每个具有安全相关性的资产：

| 资产类型 | 示例 | 优先级 |
|------------|----------|----------|
| **数据存储** | 数据库、Redis、文件存储、cookies、localStorage | 严重 |
| **认证** | 登录、OAuth、JWT、sessions、API keys | 严重 |
| **API 端点** | REST 路由、GraphQL 解析器、webhooks | 高 |
| **外部服务** | 支付 API、邮件提供商、CDN、分析 | 高 |
| **用户输入面** | 表单、URL 参数、headers、文件上传 | 高 |
| **配置** | 环境变量、功能标志、CORS 设置 | 中 |
| **静态资产** | 公共文件、上传内容、生成文件 | 低 |

### 步骤 3：信任边界映射

识别信任级别变化的地方：

```
信任边界：
  ├── 浏览器 ←→ 服务器（客户端 vs 服务端）
  ├── 服务器 ←→ 数据库（应用 vs 数据层）
  ├── 服务器 ←→ 外部 API（内部 vs 第三方）
  ├── 公共路由 ←→ 认证路由
  ├── 用户角色 ←→ 管理员角色（权限级别）
  ├── CI/CD ←→ 生产（部署边界）
  └── 容器 ←→ 主机（基础设施边界）
```

### 步骤 4：STRIDE 威胁模型

对于每个资产 + 信任边界组合，使用 STRIDE 分析威胁：

| 威胁 | 问题 | 示例发现 |
|--------|----------|------------------|
| **S**poofing（欺骗） | 攻击者能冒充用户/服务吗？ | 弱认证、缺少 CSRF、伪造 JWT |
| **T**ampering（篡改） | 数据能在传输或静止时被修改吗？ | 缺少输入验证、SQL 注入、原型污染 |
| **R**epudiation（否认） | 操作可以在没有证据的情况下被否认吗？ | 缺少审计日志、未签名交易 |
| **I**nformation Disclosure（信息泄露） | 敏感数据能泄露吗？ | 错误消息暴露内部信息、日志中的 PII、debug 端点 |
| **D**enial of Service（拒绝服务） | 服务能被中断吗？ | 缺少速率限制、regex DoS、资源耗尽 |
| **E**levation of Privilege（权限提升） | 用户能获得未授权访问吗？ | IDOR、访问控制失效、路径遍历 |

将威胁模型作为结构化表格输出到安全报告中。

### 步骤 5：攻击面地图

生成显示以下内容的攻击面地图：

```
攻击面：
  ├── 入口点
  │   ├── GET /api/users/:id          → IDOR 风险（用户枚举）
  │   ├── POST /api/auth/login        → 暴力破解、凭证填充
  │   ├── POST /api/upload            → 文件上传、路径遍历
  │   ├── WebSocket /ws               → 认证绕过、注入
  │   └── Webhook /api/webhooks/*     → 签名验证
  ├── 数据流
  │   ├── 用户输入 → 数据库查询       → 注入风险
  │   ├── JWT → 路由处理器            → Token 验证
  │   └── 文件上传 → 存储             → 恶意文件执行
  └── 滥用路径
      ├── 速率限制绕过 → 账户接管
      ├── IDOR 链 → 数据泄露
      └── SSRF → 内部服务访问
```

### 步骤 6：基线

在循环开始前计算现有安全问题：
- 运行任何现有的安全 linting（`npm audit`、`eslint-plugin-security`、`bandit` 等）
- 将问题数量作为基线指标
- 记录在结果日志中作为迭代 #0

## 安全循环

### 迭代协议

每次迭代遵循 autoresearch 模式，但针对安全性进行了调整：

#### 第 1 阶段：回顾（选择攻击向量）

选择下一个要测试的向量的优先顺序：

1. **尚未测试的严重 STRIDE 威胁**
2. **尚未覆盖的 OWASP Top 10 类别**
3. **来自面地图的高严重性攻击路径**
4. **依赖漏洞**（供应链）
5. **配置弱点**（headers、CORS、CSP）
6. **业务逻辑缺陷**（竞态条件、状态操纵）
7. **信息泄露**（错误处理、debug 模式）

在结果日志中跟踪覆盖率。目标是全面覆盖。

#### 第 2 阶段：分析（深入研究）

对于选定的向量：
1. 读取所有相关代码文件
2. 从入口点到数据存储跟踪数据流
3. 识别缺少的验证、清理或访问检查
4. 查找已知漏洞模式

#### 第 3 阶段：验证（证据构建）

对于每个潜在发现，构建证据：

```
发现证据结构：
  ├── 易受攻击的代码位置（file:line）
  ├── 攻击场景（逐步说明）
  ├── 触发漏洞的输入
  ├── 预期 vs 实际行为
  ├── 影响评估
  └── 置信度（已确认 / 可能 / 可疑）
```

**验证规则：**
- **已确认** —— 代码路径明确允许攻击，没有 guard
- **可能** —— Guard 存在但可绕过或不完整
- **可疑** —— 理论风险，取决于配置或运行时条件

不要在没有支持代码证据的情况下报告发现。

#### 第 4 阶段：分类

分配严重程度和类别：

**严重程度（受 CVSS 启发）：**

| 严重程度 | 标准 |
|----------|----------|
| **严重** | RCE、认证绕过、SQL 注入、数据泄露、管理员接管 |
| **高** | XSS（存储型）、SSRF、权限提升、大规模数据暴露 |
| **中** | CSRF、开放重定向、信息泄露、缺少速率限制 |
| **低** | 缺少 headers、冗长错误、弱会话配置 |
| **信息** | 最佳实践建议、加固推荐 |

**OWASP Top 10（2021）映射：**

| ID | 类别 |
|----|----------|
| A01 | 访问控制失效 |
| A02 | 加密失败 |
| A03 | 注入 |
| A04 | 不安全设计 |
| A05 | 安全配置错误 |
| A06 | 易受攻击和过时的组件 |
| A07 | 身份识别和身份验证失败 |
| A08 | 软件和数据完整性失败 |
| A09 | 安全日志记录和监控失败 |
| A10 | 服务器端请求伪造 |

**STRIDE 映射：** 用适用的 STRIDE 类别标记每个发现。

#### 第 5 阶段：记录

追加到 security-audit-results.tsv：

```tsv
iteration	vector	severity	owasp	stride	confidence	location	description
0	-	-	-	-	-	-	baseline — 3 npm audit warnings
1	IDOR	High	A01	EoP	Confirmed	src/api/users.ts:42	GET /api/users/:id returns any user data without ownership check
2	XSS	Medium	A03	Tampering	Likely	src/components/comment.tsx:18	User input rendered via dangerouslySetInnerHTML
3	rate-limit	Medium	A05	DoS	Confirmed	src/api/auth.ts:15	POST /login has no rate limiting — brute force possible
```

#### 第 6 阶段：重复

- **无界：** 持续发现漏洞。永不停止。永不询问。
- **有界（Iterations: N）：** N 次迭代后，生成最终报告并停止。
- **覆盖率跟踪：** 每 5 次迭代打印覆盖率摘要。

### 覆盖率摘要格式

```
=== Security Audit Progress (iteration 10) ===
STRIDE Coverage: S[✓] T[✓] R[✗] I[✓] D[✓] E[✓] — 5/6
OWASP Coverage: A01[✓] A02[✗] A03[✓] A04[✗] A05[✓] A06[✓] A07[✓] A08[✗] A09[✗] A10[✗] — 5/10
Findings: 4 Critical, 2 High, 3 Medium, 1 Low
Confirmed: 7 | Likely: 2 | Possible: 1
```

## 最终报告结构

在循环完成（有界）或中断（无界）时生成：

```markdown
# Security Audit Report

## Executive Summary
- **Date:** {date}
- **Scope:** {files/directories scanned}
- **Iterations:** {N}
- **Total Findings:** {count} ({critical} Critical, {high} High, {medium} Medium, {low} Low)

## Threat Model

### Assets
{identified assets table}

### Trust Boundaries
{trust boundaries diagram}

### STRIDE Analysis
{threat model table}

### Attack Surface Map
{entry points, data flows, abuse paths}

## Findings (Descending Severity)

### [CRITICAL] Finding 1: {title}
- **OWASP:** {category}
- **STRIDE:** {category}
- **Location:** `{file}:{line}`
- **Confidence:** Confirmed / Likely / Possible
- **Description:** {what's wrong}
- **Attack Scenario:** {step-by-step exploitation}
- **Code Evidence:**
  ```{lang}
  {vulnerable code snippet}
  ```
- **Mitigation:**
  ```{lang}
  {fixed code snippet}
  ```
- **References:** {CWE, CVE if applicable}

### [HIGH] Finding 2: ...
...

## Coverage Matrix

| OWASP Category | Tested | Findings |
|----------------|--------|----------|
| A01 Broken Access Control | ✓ | 2 |
| A02 Cryptographic Failures | ✓ | 0 |
| ... | ... | ... |

| STRIDE Category | Tested | Findings |
|-----------------|--------|----------|
| Spoofing | ✓ | 1 |
| Tampering | ✓ | 2 |
| ... | ... | ... |

## Dependency Audit
{npm audit / pip audit / go vulnerabilities}

## Security Headers Check
{CSP, HSTS, X-Frame-Options, etc.}

## Recommendations (Priority Order)
1. {Critical fix 1}
2. {Critical fix 2}
...

## Iteration Log
{full TSV content}
```

## OWASP 检查参考

对每个 OWASP 类别要执行的详细检查：

### A01 —— 访问控制失效
- [ ] 所有参数化路由上的 IDOR（`:id`、`:slug`）
- [ ] 受保护路由上缺少授权中间件
- [ ] 水平权限提升（用户 A 访问用户 B 的数据）
- [ ] 垂直权限提升（用户访问管理员功能）
- [ ] 文件操作上的目录遍历
- [ ] CORS 配置错误，允许未授权来源
- [ ] 缺少函数级访问控制

### A02 —— 加密失败
- [ ] 明文敏感数据（密码、tokens、PII）
- [ ] 弱哈希算法（MD5、SHA1 用于密码）
- [ ] 源代码中硬编码的 secrets/API keys
- [ ] 缺少静止/传输中的加密
- [ ] 安全 tokens 的弱随机数生成
- [ ] 暴露的 .env 文件或带 secrets 的配置

### A03 —— 注入
- [ ] 数据库查询中的 SQL/NoSQL 注入
- [ ] shell 执行中的命令注入（exec、spawn）
- [ ] XSS（存储型、反射型、DOM 型）
- [ ] 模板注入（SSTI）
- [ ] LDAP 注入
- [ ] 文件操作中的路径注入
- [ ] Header 注入（CRLF）

### A04 —— 不安全设计
- [ ] 敏感端点缺少速率限制
- [ ] 登录失败后没有账户锁定
- [ ] 可预测的资源标识符
- [ ] 关键操作中的竞态条件
- [ ] 状态更改操作缺少 CSRF 保护
- [ ] 设计中的不安全直接对象引用

### A05 —— 安全配置错误
- [ ] 生产环境中启用了 debug 模式
- [ ] 默认凭证 / 管理员页面暴露
- [ ] 详细错误消息暴露内部信息
- [ ] 缺少安全 headers（CSP、HSTS、X-Content-Type-Options）
- [ ] 启用了不必要的 HTTP 方法
- [ ] 启用了目录列表
- [ ] 错误响应中的堆栈跟踪

### A06 —— 易受攻击和过时的组件
- [ ] 依赖中的已知 CVE（npm audit、pip audit）
- [ ] 有安全补丁的过时框架
- [ ] 未维护的依赖
- [ ] 具有已知原型污染的依赖

### A07 —— 身份识别和认证失败
- [ ] 弱密码策略
- [ ] 管理员缺少多因素认证
- [ ] 会话固定漏洞
- [ ] JWT 漏洞（none 算法、弱密钥、无过期）
- [ ] 不安全的密码重置流程
- [ ] 注销/密码更改时缺少会话失效

### A08 —— 软件和数据完整性失败
- [ ] CI/CD 流水线缺少完整性检查
- [ ] 未签名或未验证的更新/依赖
- [ ] 不安全的反序列化
- [ ] 外部脚本缺少 CSP 或 SRI
- [ ] 未签名的 webhooks / API 回调

### A09 —— 安全日志记录和监控失败
- [ ] 安全事件缺少审计日志
- [ ] 没有记录失败的认证尝试
- [ ] 日志中的敏感数据（密码、tokens）
- [ ] 缺少对可疑活动的告警
- [ ] 日志注入漏洞

### A10 —— 服务器端请求伪造（SSRF）
- [ ] 服务端请求中未验证的 URL
- [ ] DNS 重绑定漏洞
- [ ] 外部服务调用缺少允许列表
- [ ] 没有验证的代理/重定向端点

## 红队对抗性视角

针对安全上下文改编自 plan 红队工作流：

### 安全对手（主要）
**心态：** "我是一个试图入侵此系统的黑客"
- 重点：认证绕过、注入、数据暴露、权限提升
- 方法：将每个输入追踪到其终点，查找缺少的 guard
- 优先级：可利用的发现 vs 理论风险

### 供应链攻击者
**心态：** "我在危害依赖或构建流水线"
- 重点：依赖漏洞、CI/CD 弱点、未签名的工件
- 方法：审计依赖树，检查域名抢注，验证完整性
- 优先级：已知 CVE 的依赖，构建流水线访问

### 内部威胁
**心态：** "我是一个恶意员工或被入侵的账户"
- 重点：权限提升、数据泄露、访问控制漏洞
- 方法：检查低权限用户能访问什么，查找横向移动
- 优先级：管理员绕过、批量数据导出、缺少审计跟踪

### 基础设施攻击者
**心态：** "我在攻击部署，而不是代码"
- 重点：容器逃逸、暴露的服务、网络隔离
- 方法：检查 Docker 配置、K8s 清单、暴露端口、环境变量
- 优先级：环境中的 secrets、权限过于宽松的配置

## Strix 启发的模式

从 Strix（AI 驱动的安全测试平台）中学习：

### 概念验证验证
永远不要在没有证据的情况下报告发现。对于每个漏洞：
1. 识别确切的代码路径
2. 构建具体的利用输入
3. 通过漏洞追踪执行
4. 显示影响（泄露的数据、获得的访问等）

### 多 Agent 攻击协作
每次迭代应该建立在先前发现的基础上：
- 第 1 次迭代发现开放端点 → 第 2 次迭代与 IDOR 链接
- 第 3 次迭代发现缺少速率限制 → 第 4 次迭代测试暴力破解可行性
- 发现复合。每次迭代读取过去发现以寻找链接机会。

### 动态分析验证
在可能的情况下，建议或构建验证命令：
```bash
# 测试缺少的速率限制
for i in {1..100}; do curl -s -o /dev/null -w "%{http_code}" https://app/api/login; done

# 测试 IDOR
curl -H "Authorization: Bearer USER_A_TOKEN" https://app/api/users/USER_B_ID

# 测试 XSS
curl https://app/search?q=%3Cscript%3Ealert(1)%3C/script%3E
```

### 综合漏洞类别（来自 Strix）
- **访问控制** —— IDOR、权限提升、认证绕过
- **注入攻击** —— SQL、NoSQL、命令注入
- **服务端** —— SSRF、XXE、反序列化缺陷
- **客户端** —— XSS、原型污染、DOM 漏洞
- **业务逻辑** —— 竞态条件、工作流操纵
- **认证** —— JWT 漏洞、会话管理
- **基础设施** —— 错误配置、暴露的服务

## 循环指标

安全审计使用**覆盖率 + 发现数量**综合指标：

```
metric = (owasp_categories_tested / 10) * 50 + (stride_categories_tested / 6) * 30 + min(finding_count, 20)
```

- **方向：** 越高越好（更多覆盖率 + 更多发现 = 更彻底）
- **理论最大值：** 50 + 30 + 20 = 100
- **基线：** 0（尚未测试任何内容）

这激励循环在深入任何一个类别之前先覆盖所有类别。

## 标志与模式

### `--diff` —— 增量模式（v1.0.3）

仅审计自上次审计以来更改的文件。读取最近的 `security/` 子文件夹以确定已测试的内容。

```
/autoresearch:security --diff
```

**工作原理：**

1. 按文件夹名称中的时间戳找到最新的 `security/*/overview.md`
2. 从该文件夹解析 `findings.md` 以获取先前测试的文件
3. 运行 `git diff --name-only {last_audit_commit}..HEAD` 以查找更改的文件
4. 将当前审计范围仅限于这些更改的文件
5. 在最终报告中，将发现标记为：
   - **新** —— 在更改的文件中发现，不在之前的审计中
   - **已修复** —— 在之前的审计中，不再出现在更改的代码中
   - **重复出现** —— 从之前的审计仍然存在（未更改）

如果没有先前的审计文件夹，`--diff` 回退到完整审计并显示警告。

### `--fail-on` —— 严重程度阈值门控（v1.0.3）

如果发现达到或超过严重程度阈值，以非零代码退出。为 CI/CD 阻塞设计。

```
/autoresearch:security --fail-on critical
/autoresearch:security --fail-on high
/autoresearch:security --fail-on medium
```

| 标志值 | 阻塞于 |
|------------|-----------|
| `critical` | 任何严重发现 |
| `high` | 任何严重或高危发现 |
| `medium` | 任何严重、高危或中等发现 |

**行为：**
- 正常运行完整审计
- 生成报告后，根据阈值检查发现
- 如果阈值达到：打印 `SECURITY GATE FAILED: {N} findings at {severity} or above` 并以非零退出
- 如果阈值未达到：打印 `SECURITY GATE PASSED` 并以 0 退出

**CI/CD 用法：**
```bash
# 在 GitHub Actions 或 CI 脚本中
claude -p "/autoresearch:security --fail-on critical --iterations 10"
# 如果有任何严重发现，退出代码 1 → 阻塞流水线
```

### `--fix` —— 自动修复模式

完成审计后，切换到标准 autoresearch modify→verify 循环以修复已确认的发现。使用安全审计报告作为其目标。

```
/autoresearch:security --fix

/autoresearch:security --fix
Iterations: 10
```

**工作原理：**

1. 运行完整安全审计（设置 + 循环 + 报告）
2. 筛选发现：仅**已确认**的**严重**和**高危**
3. 切换到 `/autoresearch:fix` 并带上发现上下文：
   - **目标：** 重新运行找到每个漏洞的安全检查
   - **范围：** 发现中引用的文件（file:line 位置）
   - 将筛选后的发现列表作为上下文传递，以便 fix 知道**修复什么**
   - Fix 每次迭代选取最高严重程度的未修复发现
4. 对于每次修复迭代：
   - 选取最高严重程度的未修复发现
   - 应用 `recommendations.md` 中的缓解措施
   - 提交修复
   - 重新验证：漏洞是否仍然存在？
   - 如果已修复 → 保留提交，在报告中将发现标记为"已修复"
   - 如果仍然易受攻击 → 回滚，尝试不同方法
   - 如果引入了新发现 → 立即回滚

**安全规则：**
- 永远不要自动修复低或信息发现（太主观）
- 永远不要修改测试文件（修复不得破坏现有测试）
- 每次修复后运行现有测试 —— 如果任何测试失败则回滚
- 每个发现最多 3 次修复尝试，然后跳过
- 用户可以将 `--fail-on` 与 `--fix` 组合使用以进行门控修复：先修复，然后门控

### 组合标志

可以组合标志：

```
# 增量审计 + 自动修复严重/高危 + 阻塞剩余严重问题
/autoresearch:security --diff --fix --fail-on critical
Iterations: 15

# CI 中的快速增量检查
/autoresearch:security --diff --fail-on high
Iterations: 5
```

**组合时的执行顺序：**
1. `--diff` 缩小范围
2. 安全审计运行（如果 `--diff`，则使用缩小的范围）
3. `--fix` 对已确认的严重/高危运行修复循环
4. `--fail-on` 检查剩余（未修复）发现与阈值

### CI/CD GitHub Action 模板

当 `/autoresearch:security` 检测到 `.github/workflows/` 目录时，它会提供生成安全工作流：

```
AskUserQuestion:
  question: "我看到你使用 GitHub Actions。是否希望我生成安全审计工作流？"
  header: "CI/CD"
  options:
    - label: "是，生成它（推荐）"
      description: "创建 .github/workflows/security-audit.yml"
    - label: "不，跳过"
      description: "不设置 CI/CD 继续"
```

**生成的工作流：** `.github/workflows/security-audit.yml`

```yaml
name: Security Audit

on:
  pull_request:
    branches: [main, master]
  schedule:
    - cron: '0 2 * * 1'  # 每周一凌晨 2 点 UTC

permissions:
  contents: read
  pull-requests: write

jobs:
  security-audit:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # 完整历史用于增量模式

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Install Autoresearch Skill
        run: |
          git clone https://github.com/uditgoenka/autoresearch.git /tmp/autoresearch
          cp -r /tmp/autoresearch/skills/autoresearch .claude/skills/autoresearch
          cp -r /tmp/autoresearch/commands/autoresearch .claude/commands/autoresearch
          cp /tmp/autoresearch/commands/autoresearch.md .claude/commands/autoresearch.md

      - name: Run Security Audit
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          # PR 用增量模式，计划任务用完整审计
          if [ "${{ github.event_name }}" = "pull_request" ]; then
            claude -p "/autoresearch:security --diff --fail-on critical --iterations 5"
          else
            claude -p "/autoresearch:security --fail-on high --iterations 15"
          fi

      - name: Upload Security Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: security-audit-report
          path: security/
          retention-days: 90

      - name: Comment PR with Summary
        if: github.event_name == 'pull_request' && always()
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const glob = require('glob');
            const overviews = glob.sync('security/*/overview.md');
            if (overviews.length > 0) {
              const latest = overviews.sort().pop();
              const content = fs.readFileSync(latest, 'utf-8');
              const summary = content.split('## Summary')[1]?.split('##')[0] || 'See full report in artifacts.';
              await github.rest.issues.createComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                issue_number: context.issue.number,
                body: `## 🔒 Security Audit Results\n\n${summary}\n\n> Full report available in workflow artifacts.`
              });
            }
```

**该模板生成一次** —— 初次创建后，它就是用户自己定制的文件。

### 历史比较

当 `security/` 中存在先前的审计时，当前运行会自动生成比较部分。

**检测：** 在设置时，扫描 `security/` 中按日期排序的现有审计文件夹。

**比较逻辑：**

```
对于当前审计中的每个发现：
  在先前审计的 findings.md 中搜索相同位置（file:line）或相同描述
  如果找到 → 标记为"重复出现"
  如果未找到 → 标记为"新"

对于先前审计中的每个发现：
  在当前审计发现中搜索相同位置或描述
  如果未找到 → 标记为"已修复"
```

## 错误恢复

| 错误 | 恢复 |
|-------|----------|
| 无法确定技术栈 | 询问用户框架/语言 |
| 找不到 API 路由 | 扫描所有带 HTTP 类模式的导出函数 |
| 依赖审计失败 | 跳过，在报告中记录，继续代码分析 |
| 代码太大无法放入上下文 | 专注于匹配攻击面的文件（API、认证、DB） |
| 疑似误报 | 标记为"可疑"置信度，包含注意事项 |

## 反模式

- **不要在没有代码证据的情况下报告理论风险** —— 每个发现都需要 file:line 引用
- **不要跳过类别** —— 循环应该目标是 100% OWASP + STRIDE 覆盖
- **不要自动修复漏洞** —— 仅报告，由用户决定修复什么
- **不要针对实时生产环境测试** —— 静态分析代码，建议动态测试
- **不要重复报告相同发现** —— 在记录前检查结果日志是否有重复
- **不要以数量换质量** —— 5 个已确认的严重 > 50 个理论低危

## 报告输出 —— 结构化文件夹

每次 `/autoresearch:security` 运行都在项目根目录的 `security/` 目录中创建一个专用文件夹（类似于 `/plan --hard` 创建 plan 目录）。

### 文件夹结构

```
{project_root}/
└── security/
    ├── 260315-0945-stride-owasp-full-audit/
    │   ├── overview.md                    ← 执行摘要 + 所有报告的链接
    │   ├── threat-model.md                ← STRIDE 威胁模型（资产、边界、威胁）
    │   ├── attack-surface-map.md          ← 入口点、数据流、滥用路径
    │   ├── findings.md                    ← 所有按严重程度排序的发现（严重 → 低）
    │   ├── owasp-coverage.md              ← OWASP Top 10 覆盖矩阵 + 每类别结果
    │   ├── dependency-audit.md            ← npm audit / pip audit / go vuln 结果
    │   ├── recommendations.md             ← 带代码片段的优先级缓解措施
    │   └── security-audit-results.tsv     ← 迭代日志（每个测试的向量）
    │
    ├── 260320-1430-auth-api-focused-audit/
    │   ├── overview.md
    │   ├── threat-model.md
    │   ├── ...
    │   └── security-audit-results.tsv
    │
    └── ...                                ← 每次审计运行一个子文件夹
```

### 文件夹命名规范

```
security/{YYMMDD}-{HHMM}-{audit-type-slug}/
```

| 组件 | 来源 | 示例 |
|-----------|--------|---------|
| `YYMMDD` | 当前日期 | `260315` |
| `HHMM` | 当前时间（24 小时） | `0945` |
| `audit-type-slug` | 从范围/焦点推断 | `stride-owasp-full-audit` |

**Slug 生成规则：**
- 如果未指定范围/焦点 → `stride-owasp-full-audit`
- 如果范围与认证相关 → `auth-authorization-audit`
- 如果范围与 API 相关 → `api-security-audit`
- 如果范围与基础设施相关 → `infrastructure-security-audit`
- 如果用户提供焦点字符串 → 将其转为 kebab-case（例如 "payment flow" → `payment-flow-audit`）

### 创建协议

1. 在 `/autoresearch:security` **开始**时，创建文件夹：
   ```
   mkdir -p security/{YYMMDD}-{HHMM}-{slug}
   ```

2. 在**设置阶段**，写入：
   - `threat-model.md`（STRIDE 分析后）
   - `attack-surface-map.md`（面映射后）
   - `security-audit-results.tsv`（标题行 + 基线迭代）

3. 在**循环**中，追加到：
   - `security-audit-results.tsv`（每次迭代后）

4. 在**完成**时（有界循环结束或中断），写入：
   - `findings.md`（所有发现汇总）
   - `owasp-coverage.md`（覆盖矩阵）
   - `dependency-audit.md`（工具输出）
   - `recommendations.md`（优先级缓解措施）
   - `overview.md`（执行摘要 —— 最后写，链接到所有其他文件）

5. 向用户打印文件夹路径：
   ```
   Security audit complete. Report saved to:
   security/260315-0945-stride-owasp-full-audit/overview.md
   ```

### Gitignore

添加到 `.gitignore`（如果尚未存在）：
```
security-audit-results.tsv
```

`.tsv` 迭代日志是工作文件。`.md` 报告旨在提交和共享。
