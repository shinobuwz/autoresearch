# 场景：实时聊天消息

> 探索基于 WebSocket 的聊天中的失败模式：消息投递、输入指示器、已读回执、在线状态检测以及断线重连处理。

---

## 命令

```
/autoresearch:scenario --domain software --depth deep --focus concurrent
Scenario: User sends messages in a real-time chat application with typing indicators, read receipts, and online presence
Iterations: 35
```

---

## 探索内容

实时聊天是并发问题的高危领域。多个客户端同时连接、消息必须按顺序到达、在线状态可能在毫秒内切换，以及断线重连逻辑必须从网络中断中优雅恢复。

**关键维度权重：**
- **Concurrent（并发）** — 两个用户同时输入、跨客户端的消息排序
- **Recovery（恢复）** — 网络断线后重连、消息重放、间隙检测
- **Temporal（时序）** — 输入指示器超时、在线状态心跳过期、消息投递延迟
- **Scale（规模）** — 500 名成员的群聊、消息扇出、在线状态广播风暴
- **Edge case（边缘案例）** — 空消息、恰好在字符限制处的消息、纯表情消息

---

## 生成的示例情景

### 情景 #1 — 网络分区期间的消息排序
**维度：** Concurrent | **严重程度：** Critical

**前提条件：**
- 用户 A 和用户 B 在进行 1:1 对话
- 用户 A 的连接中断 3 秒后重连

**情景：**
用户 A 在离线时发送了消息 M1、M2、M3（本地排队）。用户 B 在同一窗口期间发送了 M4。用户 A 重连——四条消息必须在两个客户端以正确的因果顺序到达。

**预期结果：**
消息在两个客户端以因果顺序显示（M1、M4、M2、M3 或类似基于时间戳的顺序）。无重复。

**失败信号：**
消息乱序显示、出现重复，或重连后消息完全丢失。

**缓解措施：**
- 向量时钟或 Lamport 时间戳用于因果排序
- 带服务器分配序列号的客户端消息队列
- 通过客户端生成的消息 ID（UUID）去重

---

### 情景 #2 — 关闭标签页后输入指示器残留
**维度：** Temporal | **严重程度：** Medium

**前提条件：**
- 用户 A 开始在与用户 B 的聊天中输入
- 输入指示器事件已发送到服务器

**情景：**
用户 A 在未发送消息的情况下关闭了浏览器标签页。WebSocket `close` 事件触发，但不能保证在 TCP 连接断开前传播。

**预期结果：**
用户 B 看到"用户 A 正在输入..."在 5 秒内消失（基于超时的回退）。

**失败信号：**
"用户 A 正在输入..."永久持续。用户 B 看到已离开用户的幽灵输入指示器。

**缓解措施：**
- 服务器端输入超时（5 秒），如果无刷新则自动清除
- 客户端 `beforeunload` 发送显式停止输入事件
- 在线状态心跳清除过时的输入指示器

---

### 情景 #3 — 200 名成员群聊中的已读回执
**维度：** Scale | **严重程度：** High

**前提条件：**
- 200 名活跃成员的群聊
- 用户 A 发送了一条消息

**情景：**
所有 200 名成员在 10 秒内打开聊天。每个人触发一个已读回执事件。服务器必须扇出 200 × 199 = 39,800 条回执通知。

**预期结果：**
已读回执被批处理并以可接受的延迟（<2 秒）投递。无消息队列积压。

**失败信号：**
WebSocket 连接超时，已读回执投递延迟 >10 秒，或因未批处理扇出导致服务器 OOM。

**缓解措施：**
- 批处理已读回执（每 2 秒聚合，发送摘要）
- 将已读回执扇出限制为"N 人已读"计数而非个人通知
- 仅在用户请求时延迟加载个人已读列表

---

### 情景 #4 — 重连时有 500 条未读消息
**维度：** Recovery | **严重程度：** High

**前提条件：**
- 用户已离线 6 小时
- 跨 15 个对话累积了 500 条消息

**情景：**
用户打开应用。客户端必须同步 500 条消息，更新所有对话预览，重新计算未读数，并恢复滚动位置——不冻结 UI。

**预期结果：**
应用在 1 秒内显示带准确未读徽章的对话列表。用户点击进入时，消息按对话逐步加载。

**失败信号：**
应用在启动页面卡住、未读计数错误、消息加载顺序错误，或消息插入时滚动跳跃。

**缓解措施：**
- 分页同步：先获取对话摘要，按需获取消息
- 服务器端存储每个对话的最后读取游标
- 后台同步，首页结果上进行 UI 渲染

---

### 情景 #5 — 对已删除消息的表情回应
**维度：** State transition | **严重程度：** Medium

**前提条件：**
- 用户 A 在群聊中发送了一条消息
- 用户 B 的屏幕上可以看到该消息

**情景：**
用户 A 删除了消息。在删除事件到达用户 B 的客户端之前，用户 B 点击了该消息上的表情回应按钮。

**预期结果：**
回应请求失败并显示清晰错误（"消息不再存在"）。客户端从视图中移除消息并显示简短提示。

**失败信号：**
对已删除消息的回应成功，创建了孤立回应。或者因引用 nil 消息对象导致客户端崩溃。

**缓解措施：**
- 服务器端检查：拒绝对已删除消息的回应（409 Conflict）
- 带服务器拒绝回滚的乐观 UI
- 在用户操作队列之前处理实时删除事件

---

### 情景 #6 — 不稳定移动网络上的在线状态抖动
**维度：** Temporal | **严重程度：** Medium

**前提条件：**
- 用户使用间歇性连接的移动设备（如地铁）
- 连接每 5-15 秒断开并重连

**情景：**
每次重连触发一个"在线"在线状态事件。每次断开在心跳超时（10 秒）后触发"离线"。其他用户看到频繁的在线/离线/在线抖动。

**预期结果：**
在线状态系统对状态变更进行防抖——短暂中断不会呈现给联系人，用户显示为"在线"。

**失败信号：**
联系人反复看到"用户上线"/"用户离线"通知。在线状态徽章闪烁。

**缓解措施：**
- 对在线状态变更进行防抖（显示"离线"前有 30 秒宽限期）
- "离开"中间状态而非立即离线
- 在抖动检测窗口期间抑制在线状态通知

---

## 链式组合

### scenario → debug → fix
```bash
# 步骤 1：生成场景（已在上面完成）
# 步骤 2：在发现的风险区域中寻找 bug
/autoresearch:debug
Scope: src/chat/**, src/websocket/**
Symptom: Concurrency issues from scenario exploration — message ordering, reconnection, presence flapping
Iterations: 15

# 步骤 3：修复发现的问题
/autoresearch:fix --from-debug
Guard: npm test
Iterations: 20
```

### scenario → security
```bash
# 审计 WebSocket 端点的注入、认证绕过、速率限制
/autoresearch:security
Scope: src/chat/**, src/websocket/**, src/auth/**
Focus: WebSocket authentication, message injection, presence spoofing
Iterations: 15
```

### predict → scenario
```bash
# 先进行专家分析，然后探索边缘案例
/autoresearch:predict --chain scenario,debug,fix
Scope: src/chat/**
Goal: Ensure chat handles all concurrency edge cases before launch
```

---

## 技巧

**WebSocket 测试本质上是非确定性的。** 链接到 `/autoresearch:debug` 时，对任何基于延迟的指标设置 `Noise: high`——网络时序在运行之间会有所不同。

**对聊天聚焦于 `concurrent` 维度。** 实时系统中最高严重程度的 bug 几乎总是竞态条件。使用 `--focus concurrent` 将采样权重偏向这些情况。

**在线状态比消息传递更难。** 消息投递有众所周知的解决方案（队列、序列号）。在线状态没有标准——防抖阈值、心跳间隔和宽限期都需要调整。仅针对在线状态运行单独的浅层场景：`/autoresearch:scenario --depth shallow --focus temporal`，场景为 `User presence detection across web and mobile clients`。

---

<div align="center">

**[场景指南](README.md)** | **[场景命令参考](../autoresearch-scenario.md)** | **[链式组合](../chains-and-combinations.md)**

</div>
