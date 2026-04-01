# 场景：移动推送通知

> 探索推送通知投递中的失败模式：定向推送、排程、退订合规、速率限制、深度链接以及跨平台一致性。

---

## 命令

```
/autoresearch:scenario --domain product --depth standard --focus scale
Scenario: App sends push notifications to users — targeting by segments, scheduling delivery windows, handling opt-outs, deep linking into specific screens, and managing cross-platform delivery (iOS/Android)
Iterations: 25
```

---

## 探索内容

推送通知是移动应用中优先级最高的沟通渠道——每一条都会打扰用户的日常。发送太多，用户会完全禁用通知（或卸载应用）。发送定向不精准的通知，互动率下降。未能尊重退订则违反平台政策（以及潜在的法规）。而打开了错误界面的深度链接会破坏信任。

**关键维度权重：**
- **Scale（规模）** — 向 500 万台设备发送、投递速率限制、提供商速率限制（APNs/FCM）
- **Temporal（时序）** — 时区感知投递、免打扰时段、定时与触发式通知
- **Data variation（数据变体）** — 通知内容截断、表情渲染、RTL 文本、动态个性化
- **Permission（权限）** — 退订粒度、GDPR 同意、iOS 临时通知、Android 频道管理
- **Error（错误）** — 设备令牌过期、APNs 证书无效、FCM 配额超限

---

## 生成的示例情景

### 情景 #1 — 用户本地时间凌晨 3:00 收到通知
**维度：** Temporal | **严重程度：** High

**前提条件：**
- 营销团队将促销推送安排在东部时间上午 10:00
- 应用在 24 个时区都有用户
- 通知系统使用服务器时间，而非用户的本地时区

**情景：**
东京用户（UTC+9）在午夜 12:00 收到通知。火奴鲁鲁用户（UTC-10）在凌晨 5:00 收到。两者都不是合适的投递时间。

**预期结果：**
系统在每个用户的"活跃时段"窗口内投递通知（默认上午 8:00 至晚上 9:00 本地时间）。窗口外的用户在其下一个活跃窗口开始时收到通知。

**失败信号：**
用户在凌晨 3:00 被促销推送吵醒。通知退订激增。1 星应用评论提到"深夜垃圾通知"。

**缓解措施：**
- 存储用户时区（来自设备语言或 IP 地理定位）
- 免打扰时段执行：将窗口外的通知排队，在窗口开启时投递
- 允许用户在应用设置中自定义免打扰时段
- 营销团队在排程 UI 中看到"投递将在 24 小时内跨时区错开"

---

### 情景 #2 — 过期的 APNs 设备令牌导致静默投递失败
**维度：** Error | **严重程度：** High

**前提条件：**
- 用户 2 周前重装了应用（生成了新的设备令牌）
- 后端仍持有旧的设备令牌
- 无令牌刷新机制运行

**情景：**
推送发送到旧令牌。APNs 返回错误 410（设备令牌不再有效）。后端不处理错误响应。后续推送继续静默失败。用户疑惑为什么收不到通知。

**预期结果：**
后端处理 APNs 反馈。令牌标记为无效。用户下次打开应用时，注册新令牌。用新令牌重试通知成功。

**失败信号：**
用户从未收到通知。支持工单："我启用了通知但收不到任何推送。"调查发现 15% 的令牌数据库已过时。

**缓解措施：**
- 处理 APNs 反馈服务响应：立即移除/更新无效令牌
- 每次应用启动时刷新令牌（客户端向后端发送当前令牌）
- 每周过时令牌清理作业：ping 令牌，移除无响应的
- 监控仪表板：按平台追踪投递率，超过 5% 的下降时告警

---

### 情景 #3 — 用户退订营销通知但仍收到促销推送
**维度：** Permission | **严重程度：** Critical

**前提条件：**
- 用户在应用设置中禁用了"营销通知"
- 用户保留了"订单更新"已启用
- 营销团队向"所有启用通知的用户"发送活动

**情景：**
定向查询不按通知类别偏好过滤——仅按 OS 级别通知权限过滤。用户尽管明确退订了营销，仍收到促销推送。

**预期结果：**
推送定向尊重类别级别的退订，而不仅仅是 OS 级别权限。活动系统强制执行："营销分组：排除 marketing_opt_out = true 的用户。"

**失败信号：**
明确退订的用户收到营销推送。提交 GDPR 投诉（在欧盟市场）。应用商店评论被标记。信任受损。

**缓解措施：**
- 服务器端存储类别级别退订（不仅仅是客户端）
- 活动定向系统强制执行类别过滤器作为预发送必选检查
- 审计日志：每条发送的通知记录检查了哪些同意类别
- 预发送验证报告："定向 50 万用户。5 万人因营销退订被排除。"

---

### 情景 #4 — 应用更新后深度链接打开错误界面
**维度：** State transition | **严重程度：** Medium

**前提条件：**
- 通知包含深度链接：`myapp://product/12345`
- 应用 v2.0 重组了导航——产品界面从 `/product/:id` 移到 `/shop/product/:id`
- 用户收到通知时尚未更新应用

**情景：**
v1.9 上的用户点击通知。深度链接有效（旧路由）。用户更新到 v2.0，收到另一条相同格式深度链接的通知。这次路由不匹配——应用打开主页，没有任何上下文。

**预期结果：**
深度链接处理器包含路由迁移：旧路由重定向到新路由。`/product/12345` 在 v2.0+ 上自动解析为 `/shop/product/12345`。

**失败信号：**
用户点击通知，进入主页，与通知内容无任何关联。用户再次点击通知——同样的结果。更新后深度链接通知的互动率下降 40%。

**缓解措施：**
- 带向后兼容别名的深度链接路由注册表
- 通过服务器端重定向解析的 Universal Links / App Links（可以不发布应用版本更新）
- 回退：如果深度链接路由未找到，在 webview 中显示通知内容或搜索引用的实体

---

### 情景 #5 — 500 万设备活动耗尽 FCM 配额
**维度：** Scale | **严重程度：** High

**前提条件：**
- 活动定向 500 万 Android 用户
- FCM（Firebase 云消息服务）每个项目有速率限制
- 活动在上午 10:00 触发，500 万条消息同时排队

**情景：**
50 万条消息后 FCM 返回 HTTP 429（配额超限）。后端立即重试，再次触及配额。重试循环消耗资源。450 万用户在预期窗口内未收到通知。

**预期结果：**
后端实现速率限制发送：每批 10 万条，间隔 10 秒。FCM 429 响应触发带抖动的指数退避。进度仪表板显示："250 万 / 500 万已投递（50%）。速率受限——预计完成：45 分钟。"

**失败信号：**
活动仅向目标受众的 10% 发送。重试风暴导致后端不稳定。其他推送通知（事务性、实时告警）也因营销活动积压而延迟。

**缓解措施：**
- 带可配置吞吐量（条/秒）的速率限制发送队列
- 优先级通道：事务性通知绕过营销活动队列
- FCM/APNs 配额监控，活动前进行容量检查
- 错开投递：将 500 万次发送分布在 1-2 小时内而非突发

---

### 情景 #6 — iOS 与 Android 上通知内容截断方式不同
**维度：** Data variation | **严重程度：** Low

**前提条件：**
- 营销撰写通知："Flash sale! 50% off all electronics, home appliances, and outdoor gear — today only, ends at midnight! Use code SAVE50 at checkout."
- iOS 截断约 178 个字符（展开视图显示完整文本）
- Android 折叠状态截断约 65 个字符

**情景：**
Android 用户看到："Flash sale! 50% off all electronics, home appliances, and ou..."——促销码和紧迫性被截断。iOS 折叠视图显示更多但仍丢失了促销码。iOS 上的点击率是 Android 的 3 倍，因为 iOS 用户看到足够的上下文来行动。

**预期结果：**
通知内容使用平台感知格式化。关键信息（促销码、CTA）出现在前 60 个字符中。使用平台特定字段：Android 展开视图的 `bigText`，iOS 副标题的 `subtitle`。

**失败信号：**
同一活动 Android 互动率明显低于 iOS。A/B 测试显示文案在 iOS 上表现良好——问题是截断，而非内容质量。

**缓解措施：**
- 平台特定通知模板：短标题 + 展开正文
- Lint 规则：促销码和 CTA 必须出现在前 60 个字符中
- 活动构建器中的预览工具，并排显示 iOS 和 Android 渲染效果
- 使用结构化通知字段（`title`、`subtitle`、`body`、`bigText`）而非单一消息字符串

---

## 链式组合

### scenario → debug
```bash
/autoresearch:debug
Scope: src/notifications/**, src/push/**
Symptom: Delivery failures — stale tokens, timezone mismatches, deep link routing, quota exhaustion
Iterations: 15
```

### scenario → security
```bash
# 审计通知系统的同意合规和数据隐私
/autoresearch:security
Scope: src/notifications/**, src/consent/**, src/targeting/**
Focus: GDPR consent enforcement, opt-out compliance, notification content injection, token security
Iterations: 10
```

### predict → scenario
```bash
/autoresearch:predict --chain scenario,debug,fix
Scope: src/notifications/**
Goal: Ensure push notification system handles scale, compliance, and cross-platform edge cases
```

---

## 技巧

**使用真实的设备令牌生命周期进行测试。** 令牌刷新、应用重装、OS 更新和设备迁移都会影响投递。运行专用场景：`/autoresearch:scenario --depth shallow --focus error`，场景为 `Push notification device token lifecycle — registration, refresh, expiry, and cross-device migration`。

**同意不是可选项。** GDPR、CCPA 和平台政策（Apple ATT、Android 通知频道）都强制要求同意。使用 `--domain security` 进行专注于同意合规的后续运行：任何在没有适当同意的情况下发送的通知都是监管风险。

**监控投递率，而非仅发送率。** 100% 发送率配合 60% 投递率意味着 40% 的受众不可见。追踪：已发送 → 已投递 → 已打开 → 已操作。运行 `/autoresearch`，指标为"通知投递率 %"，以迭代改进。

---

<div align="center">

**[场景指南](README.md)** | **[场景命令参考](../autoresearch-scenario.md)** | **[链式组合](../chains-and-combinations.md)**

</div>
