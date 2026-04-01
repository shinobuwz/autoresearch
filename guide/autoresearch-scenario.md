# /autoresearch:scenario — 场景探索器

自主场景探索引擎。接收一个种子场景，沿 12 个维度系统性地生成各类情境——发现人工分析持续遗漏的边缘案例、失败模式、安全威胁和用户旅程变体。无论是构建测试套件、规划功能、建模威胁还是绘制用户旅程，`:scenario` 都能将一句话转化为全面的情境地图，并迭代直至达到你指定的深度。

---

## 工作原理

每次迭代遵循固定流水线：

```
种子分析 → 分解为 12 个维度 → 每次迭代生成一个情境
     → 分类（维度 + 严重性）→ 展开上下文 → 记录 → 重复
```

1. **种子分析** — 解析你的场景，提取参与者、动作、系统和约束
2. **维度选择** — 为本次迭代选择探索最少的维度（均衡覆盖）
3. **情境生成** — 在该维度内生成一个具体情境
4. **分类** — 标记维度、严重性（low/medium/high/critical）和领域优先级
5. **展开** — 添加前置条件、预期结果、失败信号和缓解说明
6. **记录** — 附带完整元数据追加至 `scenario-results.md`
7. **重复** — 持续至达到 `Iterations` 数量

这种逐一生成的方式确保在所有维度上实现全面覆盖，而不是聚集在最显而易见的案例周围。

---

## 12 个探索维度

| # | 维度 | 探索内容 |
|---|-----------|-----------------|
| 1 | **Happy path** | 正常、成功的流程，使用预期输入和条件 |
| 2 | **Error** | 预期的失败模式——网络超时、验证失败、404 |
| 3 | **Edge case** | 边界条件：空输入、最大值、零数量、精确限制 |
| 4 | **Abuse** | 恶意或非预期使用——注入、欺骗、重放攻击、爬取 |
| 5 | **Scale** | 高并发与大数据——10k 并发用户、5GB 文件上传、数据库满载 |
| 6 | **Concurrent** | 竞态条件、并行访问、乐观锁失败、重复提交 |
| 7 | **Temporal** | 时序与调度——流程进行中 token 过期、夏令时切换、延迟后重试 |
| 8 | **Data variation** | 不同格式、编码、语言、字符集、null 值、类型强制转换 |
| 9 | **Permission** | 访问控制与角色——未授权访问、权限提升、scope 不匹配 |
| 10 | **Integration** | 第三方交互——支付网关超时、OAuth 提供商宕机、webhook 失败 |
| 11 | **Recovery** | 崩溃恢复、重试逻辑、幂等性、部分失败回滚 |
| 12 | **State transition** | 状态机边缘案例——无效转换、重新进入、并发状态变更 |

维度采用均衡轮转采样。若使用 `--focus`，该维度族获得加权采样（与其余维度 60/40 分配）。

---

## 5 个支持领域

每个领域调整维度优先级权重和输出词汇：

| 领域 | 定制优先级 |
|--------|-------------------|
| `software` | Edge case、concurrent、integration、error、recovery——面向测试的语言 |
| `product` | Happy path、data variation、permission、temporal——用户故事语言 |
| `business` | Happy path、error、scale、temporal、permission——流程和利益相关者语言 |
| `security` | Abuse、permission、integration、temporal、state transition——威胁建模语言 |
| `marketing` | Happy path、data variation、error、scale——受众细分和渠道语言 |

若未指定领域，`:scenario` 从上下文推断（代码文件 → software，用户画像 → product，流程名词 → business）。

---

## 所有标志

| 标志 | 用途 |
|------|---------|
| `--domain <type>` | software、product、business、security、marketing |
| `--depth <level>` | shallow（10 次迭代）、standard（25 次）、deep（50+） |
| `--scope <glob>` | 将场景生成限定于特定文件或功能 |
| `--format <type>` | use-cases、user-stories、test-scenarios、threat-scenarios |
| `--focus <area>` | edge-cases、failures、security、scale——向此族加权采样 |

---

## 深度预设

| 预设 | 迭代次数 | 覆盖维度 | 最适用于 |
|--------|-----------|-------------------|----------|
| `shallow` | 10 | 约 5–6 个维度 | PR 前快速扫描、有时限的评审 |
| `standard` | 25 | 全部 12 个维度 | 大多数功能和 API（推荐默认） |
| `deep` | 50+ | 全部 12 个维度，多轮次 | 关键路径、安全审计、发布准备 |

对于 `deep`，明确设置 `Iterations: 50` 或更高。Claude 将持续运行直至达到数量。

---

## 输出格式

| 格式 | 输出结构 | 最适用于 |
|--------|----------------|---------|
| `use-cases` | 参与者 + 动作 + 结果 + 变体 | 功能设计、产品规划 |
| `user-stories` | "作为 [用户]，我想要…以便…" + 验收标准 | 敏捷待办列表、Sprint 规划 |
| `test-scenarios` | 前置条件 + 步骤 + 预期结果 + 通过/失败信号 | QA、自动化测试编写 |
| `threat-scenarios` | 威胁参与者 + 攻击向量 + 影响 + 缓解措施 | 安全审计、威胁建模 |

未指定时默认格式为 `use-cases`。

---

## 示例

### 1. 交互式（无参数）

```
/autoresearch:scenario
```

Claude 提出 4–8 个自适应问题——场景描述、领域、深度、关注点、输出格式。最少输入：直接运行命令并回答提示即可。

---

### 2. 完整结账场景（software 领域）

```
/autoresearch:scenario
Scenario: User completes checkout with multiple payment methods
Domain: software
Depth: standard
Iterations: 25
```

跨全部 12 个维度生成 25 个情境。涵盖：成功的分割付款、流程中卡被拒、库存减量上的竞态条件、同一购物车的并发结账、支付网关超时、重试时的幂等性等。

---

### 3. 快速边缘案例扫描

```
/autoresearch:scenario --depth shallow --focus edge-cases
Scenario: File upload feature
```

10 次迭代，加权侧重边缘案例：零字节文件、含 unicode 的文件名、恰好在大小限制处的文件、重复上传、中断的上传、伪装成允许类型的不支持 MIME 类型。

---

### 4. 安全聚焦的 OAuth 场景

```
/autoresearch:scenario --domain security
Scenario: OAuth2 login flow with third-party providers
Iterations: 30
```

加权 abuse、permission 和 temporal 维度。发现：回调上的 CSRF、state 参数篡改、登出后的 token 重放、重定向过程中提供商宕机、过期授权码重用、通过提供商配置错误进行 scope 提升。

---

### 5. 为 API 生成测试场景

```
/autoresearch:scenario --format test-scenarios --domain software
Scenario: REST API pagination with filtering and sorting
Iterations: 20
```

每次迭代输出：前置条件、请求参数、预期响应结构、预期状态码和通过/失败信号。可直接粘贴到测试文件或交给工程师。

---

### 6. API 分页边缘案例

```
/autoresearch:scenario --depth shallow --focus edge-cases --format test-scenarios
Scenario: Paginated list endpoint with cursor-based navigation
```

聚焦边界条件：cursor 指向已删除记录、page size 为 0、page size 超过最大值、过滤器在 cursor 链中途返回空页、页面间排序顺序翻转。

---

### 7. 文件上传边缘案例

```
/autoresearch:scenario --depth deep --focus edge-cases
Scenario: User uploads profile picture via drag-and-drop
Iterations: 40
```

深度扫描发现：内嵌 `<script>` 的 SVG、含 PII 的 EXIF 元数据、通过 MIME 检查但内容检测失败的文件、上传在 99% 时中断、上传中途关闭浏览器标签页、相同哈希的重复上传、两个会话的并发上传。

---

### 8. 支付处理场景

```
/autoresearch:scenario --domain software --depth deep --format test-scenarios
Scenario: User processes a refund for a partially-shipped order
Iterations: 35
```

涵盖：全额退款、部分退款、拒付后退款、退款到已过期卡、同一订单的并发退款请求、原始付款跨方式分割时的退款、重复退款 API 调用的幂等性。

---

### 9. 企业采购（business 领域）

```
/autoresearch:scenario --domain business --depth deep
Scenario: Employee submits expense report for multi-currency travel
Iterations: 30
```

商业语言输出，涵盖：审批人休假、提交时与报销日期的汇率转换差异、费用超出政策限额 $0.01、从移动端和桌面端重复提交、部分批准、部分付款处理后被拒。

---

### 10. 内容营销场景

```
/autoresearch:scenario --domain marketing --format use-cases
Scenario: Newsletter signup with lead magnet delivery
Iterations: 20
```

涵盖：双重确认流程、已有订阅者重新订阅、一次性邮件地址、通过客户端验证的无效邮件格式、邮件投递失败、打开前 lead magnet 链接已过期、来自受制裁国家的订阅者。

---

### 11. 招聘流程场景

```
/autoresearch:scenario --domain business --depth standard
Scenario: Candidate moves through multi-stage interview pipeline
Iterations: 25
```

涵盖：候选人同时申请两个职位、面试官存在利益冲突、背景调查完成前发出 offer letter、候选人口头接受后拒绝 offer、流程中合并重复候选人档案。

---

### 12. 网络爬虫边缘案例

```
/autoresearch:scenario --depth deep --focus edge-cases --domain software
Scenario: Scraper collects product listings from e-commerce site
Iterations: 40
```

涵盖：JavaScript 渲染内容、无限滚动分页、爬取过程中 session cookie 过期、带指数退避的限速、页面间 HTML 结构变化、缺少价格字段的商品列表、超过最大深度的重定向链、含不同查询字符串的重复 URL。

---

## 自适应设置

当你运行 `:scenario` 但未提供完整上下文时，Claude 生成 4–8 个针对你所提供内容定制的问题：

**若你什么都不提供：**
1. 你想探索什么场景？
2. 最适合的领域是什么？（software / product / business / security / marketing）
3. 深度如何？（shallow = 快速扫描，standard = 彻底，deep = 穷尽）
4. 输出格式是什么？（use-cases / user-stories / test-scenarios / threat-scenarios）

**若你提供了场景但未指定领域：**
Claude 从关键词推断，然后请求确认并询问深度 + 格式。

**若你提供了领域 + 场景：**
Claude 询问深度、格式，以及是否聚焦于特定维度族。

**若你提供了所有信息：**
Claude 立即开始——不提任何问题。

问题集每次都全新生成，而非来自固定模板。问题会根据你的上下文中的模糊之处进行自适应。

---

## 链接模式

### scenario → debug
发现可能出错的地方，然后追踪 bug：

```bash
# 第 1 步：生成边缘案例地图
/autoresearch:scenario --domain software --focus edge-cases
Scenario: User resets password with expired token
Iterations: 15

# 第 2 步：在发现的风险区域追踪 bug
/autoresearch:debug --scope src/auth/**
Symptom: edge cases from scenario exploration
```

---

### scenario → debug → fix
完整的发现到修复流水线：

```bash
# 第 1 步：发现场景
/autoresearch:scenario --domain software
Scenario: User uploads files through drag-and-drop interface
Iterations: 25

# 第 2 步：在风险区域追踪 bug
/autoresearch:debug --scope src/uploads/**
Iterations: 15

# 第 3 步：修复发现的问题
/autoresearch:fix --from-debug
Guard: npm test
Iterations: 20
```

---

### scenario → security
从用户场景到威胁模型：

```bash
# 第 1 步：绘制用户场景
/autoresearch:scenario --domain software --format use-cases
Scenario: Admin user manages team permissions
Iterations: 20

# 第 2 步：对同一范围进行安全审计
/autoresearch:security --diff
Scope: src/admin/**, src/permissions/**
```

---

### predict → scenario
多角色预测馈入场景探索：

```bash
/autoresearch:predict --chain scenario,debug,fix
Scope: src/checkout/**
Goal: Ensure checkout handles all edge cases before launch
```

predict 识别高风险区域 → scenario 为每个风险区域生成 25 个情境 → debug 追踪 bug → fix 带级联感知地修复。

---

### scenario → ship
生成测试场景，验证覆盖率，然后发布：

```bash
/autoresearch:scenario --format test-scenarios --domain software --iterations 20
/autoresearch:ship --auto
```

---

## 输出结构

每次迭代向 `scenario-results.md` 追加一个块：

```markdown
## Scenario #12 — Concurrent checkout race condition
**Dimension:** Concurrent
**Severity:** High
**Domain:** software

**Preconditions:**
- Two sessions share the same cart ID
- Inventory count is exactly 1 for the item

**Situation:**
Both sessions click "Place Order" within 50ms of each other.

**Expected Outcome:**
One order succeeds; the other receives a 409 Conflict with a clear message.

**Failure Signal:**
Two orders created for the same inventory unit; oversell occurs.

**Mitigations:**
- Optimistic locking on inventory row
- Idempotency key on order creation endpoint
- Front-end disable of submit button post-click
```

`scenario-results.md` 顶部的摘要表在每次迭代后更新维度覆盖计数。

---

## 技巧

**先浅后深，聚焦要紧之处。** 先运行 `--depth shallow` 获取覆盖地图，再针对严重性最高的维度重新运行 `--depth deep --focus`。

**将 `--format test-scenarios` 与 `--scope` 结合使用。** 将范围限定于特定文件可生成直接与该代码契约和约束相关的场景，使输出对测试编写立即可行。

**对涉及身份验证、金钱或 PII 的任何内容使用 `--domain security`。** abuse 和 permission 维度权重更高，输出语言直接映射到你的安全团队能识别的威胁建模词汇。

**对于业务流程场景**，在场景描述中给 Claude 一个有代表性的正常路径演练。种子越丰富，生成的边缘案例越具体。

**场景输出自然馈入 debug。** `:scenario` 运行后，将严重性最高的情境复制到 `/autoresearch:debug` 的 `Symptom:` 字段中，精确在风险所在之处优先进行 bug 追踪。

**`--scope` 不是过滤——而是聚焦。** 当你设置 `--scope src/payments/**` 时，Claude 读取这些文件，将场景生成扎根于实际实现约束，生成在你的特定代码库中现实可能发生的情境，而非通用情境。

---

<div align="center">

**[Guide Index](README.md)** | **[Chains & Combinations](chains-and-combinations.md)** | **[/autoresearch:ship](autoresearch-ship.md)**

</div>
