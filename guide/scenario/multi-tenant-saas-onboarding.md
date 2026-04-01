# 场景：多租户 SaaS 入驻

> 探索租户配置、用户邀请、角色分配、账单设置以及 SaaS 入驻流程中的数据隔离失败模式。

---

## 命令

```
/autoresearch:scenario --domain software --depth standard
Scenario: New organization signs up for SaaS platform, invites team members, configures roles, and activates a billing plan
Iterations: 25
```

---

## 探索内容

SaaS 入驻是权限、数据隔离和状态机 bug 集中的地方。单个租户创建流程触及认证、账单、邮件投递、角色配置和数据库配置——每个环节都有自己的失败模式，相互交互时会产生复合影响。

**关键维度权重：**
- **Permission（权限）** — 租户隔离破坏、角色配置错误、跨租户数据泄漏
- **Data variation（数据变体）** — 含特殊字符的组织名称、国际账单地址、大小写混合的邮箱
- **State transition（状态转换）** — 不完整的入驻恢复、试用期中途降级、入驻期间删除组织
- **Integration（集成）** — 计划激活时支付提供商超时、邀请时邮件服务不可用
- **Edge case（边缘案例）** — 单用户组织、邀请现有用户、自我邀请、邀请到所有者自己的邮箱

---

## 生成的示例情景

### 情景 #1 — 通过共享缓存的跨租户数据泄漏
**维度：** Permission | **严重程度：** Critical

**前提条件：**
- 租户 A 和租户 B 在同一基础设施分片上
- 应用使用带租户前缀键的共享 Redis 缓存

**情景：**
当租户 A 的组织 slug 为 `acme` 时，发生缓存键冲突，缓存键构造为 `acme:users`——但在高负载下键构造中的 bug 丢弃了租户前缀，将租户 B 的用户列表返回给租户 A 的管理员。

**预期结果：**
缓存键始终以租户为范围。无论负载条件如何，都不会返回跨租户数据。

**失败信号：**
管理员仪表板显示来自其他组织的用户。API 响应包含带有外部租户 ID 的记录。

**缓解措施：**
- 每个缓存键中强制包含租户 ID（在 ORM/查询层强制执行，而非应用代码）
- 数据库中的行级安全作为纵深防御
- 自动集成测试：创建两个租户并断言零数据重叠

---

### 情景 #2 — 组织删除后接受邀请
**维度：** State transition | **严重程度：** High

**前提条件：**
- 组织所有者邀请了 user@example.com
- 邀请邮件已投递

**情景：**
在被邀请者点击链接之前，组织所有者删除了该组织。被邀请者 2 小时后点击"接受邀请"。

**预期结果：**
邀请页面显示清晰消息："此组织不再存在。"不创建账户。不产生孤立用户记录。

**失败信号：**
用户被创建但附加到已删除的组织。仪表板加载出现 500 错误。孤立账单记录。

**缓解措施：**
- 在接受邀请时（不只是发送时）验证组织是否存在
- 组织删除时级联到待处理邀请（标记为已撤销）
- 对组织进行软删除，30 天宽限期，并为被邀请者提供清晰的 UI

---

### 情景 #3 — 支付提供商中断期间的计划激活
**维度：** Integration | **严重程度：** High

**前提条件：**
- 新组织完成注册并选择"专业版"计划
- Stripe/支付提供商正在遭受服务降级

**情景：**
向 Stripe 的计划激活 API 调用在 30 秒后超时。用户看到加载动画，刷新并重试——可能创建重复订阅。

**预期结果：**
幂等的计划激活：第一次调用使用幂等键创建订阅。重试返回相同的订阅。用户看到清晰的"处理中"状态而非错误。

**失败信号：**
创建了重复订阅。用户被双重收费。或组织卡在"待处理"状态，无法重试。

**缓解措施：**
- 所有支付 API 调用使用幂等键（组织 ID + 计划 ID + 时间戳窗口）
- 带 webhook 确认的异步计划激活
- "待激活" UI 状态，带手动重试按钮和支持链接

---

### 情景 #4 — 含 SQL 特殊字符的组织名称
**维度：** Data variation | **严重程度：** Medium

**前提条件：**
- 用户在注册时创建组织

**情景：**
用户输入组织名称：`O'Reilly & Associates — "The Best" <script>alert(1)</script>`。此名称流经：数据库插入、页面标题、邮件主题行、PDF 发票和 API JSON 响应。

**预期结果：**
名称在数据库中原样存储。在每个输出上下文中正确转义（UI 中 HTML 转义、API 中 JSON 转义、邮件主题中消毒、PDF 中消毒）。

**失败信号：**
仪表板中 XSS、邮件主题损坏、PDF 格式错误或插入时 SQL 错误。

**缓解措施：**
- 输入：允许所有 Unicode，只拒绝控制字符
- 输出：上下文感知的转义（HTML、JSON、邮件、PDF）
- 永远不在 SQL 构造中使用组织名称——始终使用参数化查询

---

### 情景 #5 — 自我邀请循环
**维度：** Edge case | **严重程度：** Low

**前提条件：**
- 组织所有者（owner@example.com）处于入驻流程的"邀请团队"步骤

**情景：**
所有者在邀请表单中输入了自己的邮箱地址并点击"发送"。

**预期结果：**
系统检测到自我邀请并显示内联验证："您已经是此组织的成员。"不发送邮件。不产生重复成员记录。

**失败信号：**
所有者收到邀请加入自己组织的邮件。点击后创建重复成员资格或显示 409 Conflict 错误页面。

**缓解措施：**
- 客户端验证：将邀请邮箱与当前用户的邮箱进行比较
- 服务器端守卫：如果邮箱与任何现有成员匹配则拒绝邀请
- 在插入前按邮箱 + 组织 ID 进行去重

---

### 情景 #6 — 活跃入驻期间试用过期
**维度：** Temporal | **严重程度：** Medium

**前提条件：**
- 组织 14 天前以 14 天免费试用注册
- 所有者仍在配置角色，尚未邀请任何人

**情景：**
试用在 UTC 午夜到期。所有者在 UTC 晚上 11:59 正在积极使用"邀请团队"页面。午夜时，试用到期——进行中的会话会被中断吗？

**预期结果：**
当前会话优雅地继续。所有者看到非阻塞横幅："您的试用已结束。升级以继续使用。"核心入驻操作在 24 小时内仍可用（宽限期）。

**失败信号：**
所有者在会话中途立即被锁定。未保存的邀请草稿丢失。或试用到期无声地用通用 403 阻止 API 调用。

**缓解措施：**
- 试用到期后的宽限期（24-48 小时）用于完成入驻
- 带升级 CTA 的非阻塞 UI 横幅，而非硬锁
- 到期前邮件序列（3 天前、1 天前、当天）

---

## 链式组合

### scenario → security
```bash
# 租户隔离是安全关键问题
/autoresearch:security
Scope: src/tenants/**, src/auth/**, src/billing/**
Focus: Cross-tenant data access, row-level security, invitation token security
Iterations: 15
```

### scenario → debug → fix
```bash
# 寻找场景探索发现的 bug
/autoresearch:debug
Scope: src/onboarding/**, src/tenants/**
Symptom: State transition bugs — incomplete onboarding, stale invitations, orphaned records
Iterations: 15

/autoresearch:fix --from-debug
Guard: npm test
Iterations: 20
```

### predict → scenario
```bash
/autoresearch:predict --chain scenario,security,fix
Scope: src/tenants/**, src/auth/**
Goal: Verify tenant isolation and onboarding resilience before launch
```

---

## 技巧

**始终以 `--domain security` 作为后续步骤运行。** 多租户 bug 本质上是安全 bug——任何数据泄漏都是 P0 事件。先运行场景以获得广度，然后进行安全审计以获得深度。

**聚焦于 permission + state transition 维度。** 最危险的 SaaS 入驻 bug 不是崩溃——而是来自损坏的租户边界的无声数据泄漏，以及允许不可能转换的状态机（已删除组织中的活跃用户）。

**使用对抗性组织名称进行测试。** 在测试夹具中包含 `'; DROP TABLE orgs; --`、`<img src=x onerror=alert(1)>` 和 Unicode RTL 字符。这些可以发现跨每个输出上下文的转义 bug。

---

<div align="center">

**[场景指南](README.md)** | **[场景命令参考](../autoresearch-scenario.md)** | **[链式组合](../chains-and-combinations.md)**

</div>
