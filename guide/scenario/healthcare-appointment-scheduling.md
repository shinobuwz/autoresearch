# 场景：医疗预约排程

> 探索患者预约、取消、保险核验、提供者可用性以及符合 HIPAA 的数据处理中的失败模式。

---

## 命令

```
/autoresearch:scenario --domain business --depth deep
Scenario: Patient books a medical appointment through an online portal — selects provider, picks available slot, verifies insurance, receives confirmation, with cancellation and rescheduling
Iterations: 35
```

---

## 探索内容

医疗排程处于时序约束（提供者可用性、保险窗口）、监管要求（HIPAA、知情同意）和人命关天的结果（错过预约 = 延误护理）的交汇处。这里的 bug 不仅是 UX 烦恼——它们可能影响患者结果并触发合规违规。

**关键维度权重：**
- **Temporal（时序）** — 预约冲突、保险预授权过期、缺席窗口、时区不匹配
- **Permission（权限）** — HIPAA 数据访问、患者知情同意工作流、提供者访问范围
- **Concurrent（并发）** — 双重预订、同时选择时段、候补名单竞态条件
- **Integration（集成）** — 保险 API 超时、EHR 同步失败、远程医疗平台不可用
- **State transition（状态转换）** — 签到后取消、保险预授权期间改期、缺席撤销

---

## 生成的示例情景

### 情景 #1 — 同时选择时段导致双重预订
**维度：** Concurrent | **严重程度：** Critical

**前提条件：**
- 史密斯医生周二下午 2:00 只剩一个名额
- 患者 A 和患者 B 都在屏幕上看到该名额可用

**情景：**
两名患者在 2 秒内都点击了"立即预约"。两个请求都到达服务器。没有适当的锁定，两个预约都为同一时段创建。

**预期结果：**
第一个请求成功。第二个收到："该时段刚被预约。以下是附近的可用时间。"没有双重预订持久化。

**失败信号：**
两名患者都收到确认邮件。提供者日历在下午 2:00 显示两名患者。前台在签到时发现冲突。

**缓解措施：**
- 预约时段的乐观锁定（版本列、CAS 操作）
- 结账流程中的 5 分钟 TTL 时段预留
- 签到后验证作业，在 60 秒内检测和解决冲突

---

### 情景 #2 — 预约前保险预授权过期
**维度：** Temporal | **严重程度：** High

**前提条件：**
- 专科预约需要保险预授权
- 预授权已批准，有效期 30 天
- 预约安排在第 28 天

**情景：**
提供者因紧急情况改期到第 35 天。预授权现已过期。患者就诊时保险索赔将被拒绝。

**预期结果：**
系统在改期时检测预授权过期风险。告警："警告：保险预授权将于 [日期] 到期。改期超过此日期需要新的预授权。"阻止排程或标记为人工审核。

**失败信号：**
预约在没有有效预授权的情况下进行。保险拒绝索赔。患者收到意外的 3,000 美元以上账单。

**缓解措施：**
- 在预约和改期时检查预授权过期
- 过期前 7 天自动触发预授权续期
- 患者通知："您的保险授权将于 [日期] 到期——如需改期请联系我们"

---

### 情景 #3 — 预约确认邮件中的患者数据暴露
**维度：** Permission | **严重程度：** Critical

**前提条件：**
- 患者预约了精神科医生
- 确认邮件模板包含提供者专科和预约类型

**情景：**
邮件发送到患者的家庭共享邮箱。主题行写道："预约已确认——约翰逊医生，精神科，抑郁症随访。"家庭成员看到了邮件。

**预期结果：**
邮件包含最少的 PHI："预约已确认——[日期] [时间]。"不含提供者专科、诊断或预约类型。患者可以在隐私设置中选择接收详细邮件。

**失败信号：**
通过邮件披露违反 HIPAA。患者的心理健康治疗暴露给未经授权的个人。

**缓解措施：**
- 默认使用最少披露邮件模板（仅日期 + 时间）
- 患者在沟通偏好中控制详细程度
- HIPAA 合规审查所有出站通信模板
- 完整预约详情使用安全患者门户（不通过邮件）

---

### 情景 #4 — 远程医疗预约中的时区不匹配
**维度：** Data variation | **严重程度：** Medium

**前提条件：**
- 患者在美国东部时间（UTC-5），提供者在太平洋时间（UTC-8）
- 患者预约了"下午 3:00"的远程医疗预约

**情景：**
系统以 UTC 存储预约，但以查看者的本地时区显示。患者看到东部时间下午 3:00。提供者看到太平洋时间中午 12:00。日历邀请以 UTC 生成。患者手机自动转换为东部时间，但提醒邮件写"下午 3:00"没有时区——提供者将其解读为他们的本地时间，在太平洋时间下午 3:00（东部时间晚上 6:00）加入。

**预期结果：**
所有通信包含明确时区："东部时间下午 3:00 / 太平洋时间中午 12:00。"日历邀请（ICS）使用带正确 VTIMEZONE 的 UTC。提醒同时显示患者和提供者的时区。

**失败信号：**
患者在远程医疗室等待 3 小时。提供者标记为缺席。患者因时区 bug 被收取缺席费用。

**缓解措施：**
- 以 UTC 存储所有时间，显示时带明确时区标签
- 日历邀请为双方包含 VTIMEZONE
- 确认邮件："您的预约时间为东部时间下午 3:00（史密斯医生的太平洋时间中午 12:00）"

---

### 情景 #5 — 保险已计费后取消
**维度：** State transition | **严重程度：** High

**前提条件：**
- 患者完成了远程医疗预约
- 提供者在预约结束后 5 分钟内提交了保险索赔
- 保险已处理该索赔

**情景：**
患者 30 分钟后致电，称远程医疗会话在最后 15 分钟冻结，无法听到提供者声音。他们要求取消/重新预约。但保险索赔已提交。

**预期结果：**
系统将其处理为"部分完成"——允许重新预约，不会重复计费。原始索赔被修改或作废。患者不被收取两次费用。

**失败信号：**
患者为不完整和重新安排的预约都被收费。保险拒绝第二笔索赔，称为"重复服务"。

**缓解措施：**
- 已完成预约的"争议"工作流（与取消不同）
- 与保险交换所的索赔修改 API 集成
- 索赔提交前的宽限期（24 小时）

---

### 情景 #6 — 患者已在别处预约后的候补通知
**维度：** State transition | **严重程度：** Low

**前提条件：**
- 患者加入了史密斯医生的候补名单（3 周内无可用名额）
- 患者同时与琼斯医生预约

**情景：**
史密斯医生的一个名额开放。系统向患者发送候补通知。患者接受，没有意识到他们已有与琼斯医生冲突的预约。

**预期结果：**
候补名单接受时检查冲突："您同一天下午 2:00 已有与琼斯医生的预约。是否要取消那次预约并改约史密斯医生？"

**失败信号：**
患者在同一天最终有两个预约。错过一个被收取缺席费用。

**缓解措施：**
- 候补接受时的冲突检测
- 当患者预约类似预约时自动从候补名单移除
- 候补通知包含患者当天的现有预约时间表

---

## 链式组合

### scenario → security
```bash
# 对排程系统进行 HIPAA 合规审计
/autoresearch:security
Scope: src/appointments/**, src/patients/**, src/notifications/**
Focus: PHI exposure, access controls, audit logging, HIPAA compliance
Iterations: 20
```

### scenario → debug → fix
```bash
/autoresearch:debug
Scope: src/appointments/**, src/insurance/**
Symptom: Temporal and state transition bugs — pre-auth expiry, double-booking, timezone mismatches
Iterations: 15

/autoresearch:fix --from-debug
Guard: npm test
Iterations: 20
```

### predict → scenario（综合版）
```bash
/autoresearch:predict --chain scenario,security,fix,ship
Scope: src/appointments/**
Goal: Ensure appointment scheduling handles all edge cases and is HIPAA-compliant before launch
```

---

## 技巧

**使用 `--domain business` 而非 `--domain software` 运行。** 医疗排程 bug 是流程 bug，不仅仅是代码 bug。业务领域以利益相关者语言生成场景，直接映射到合规要求和流程文档。

**始终后续进行安全审计。** 任何处理 PHI（受保护健康信息）的系统都需要专注于数据访问、审计日志和通信模板的 `/autoresearch:security`。HIPAA 违规罚款为每次违规 100 至 50,000 美元。

**时区是头等公民。** 远程医疗使时区 bug 成为排程问题前五名。专门针对时区运行浅层场景：`/autoresearch:scenario --depth shallow --focus edge-cases`，场景为 `Telehealth appointment across timezones including DST transition`。

---

<div align="center">

**[场景指南](README.md)** | **[场景命令参考](../autoresearch-scenario.md)** | **[链式组合](../chains-and-combinations.md)**

</div>
