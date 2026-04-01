# 场景指南

将 `/autoresearch:scenario` 应用于特定领域和用例的真实端到端演练。每个指南包含命令配置、跨 12 个探索维度生成的示例情景、链式模式以及特定领域的技巧。

完整命令参考，请参见 [autoresearch-scenario.md](../autoresearch-scenario.md)。

---

## 指南列表

| # | 指南 | 领域 | 深度 | 关键维度 |
|---|-------|--------|-------|----------------|
| 1 | [实时聊天消息](real-time-chat-messaging.md) | software | deep | concurrent, recovery, temporal |
| 2 | [多租户 SaaS 入驻](multi-tenant-saas-onboarding.md) | software | standard | permission, data variation, state transition |
| 3 | [CI/CD 流水线部署](cicd-pipeline-deployment.md) | software | deep | recovery, error, state transition |
| 4 | [医疗预约排程](healthcare-appointment-scheduling.md) | business | deep | temporal, permission, concurrent |
| 5 | [社交媒体内容审核](social-media-content-moderation.md) | product | standard | edge case, abuse, scale |
| 6 | [物联网固件更新](iot-firmware-updates.md) | software | deep | recovery, error, scale |
| 7 | [文档协作](document-collaboration.md) | software | deep | concurrent, state transition, permission |
| 8 | [跨境电汇](cross-border-wire-transfers.md) | security | deep | abuse, permission, integration |
| 9 | [搜索自动补全](search-autocomplete.md) | software | standard | edge case, scale, data variation |
| 10 | [移动推送通知](mobile-push-notifications.md) | product | standard | scale, temporal, data variation |
| 11 | [对抗性架构决策](adversarial-architecture-decisions.md) | software | deep | integration, state transition, edge case |

---

## 如何使用这些指南

每个指南都是一个可以适配到你自己项目的独立示例：

1. **阅读场景** — 了解探索什么以及为什么
2. **复制命令** — 根据你的代码库调整 scope 和迭代次数
3. **审查示例情景** — 了解 autoresearch:scenario 能发现什么
4. **跟随链式组合** — 每个指南建议后续步骤（debug、fix、security、ship、learn）

## 快速选择

| 我在构建… | 从这里开始 |
|-----------------|------------|
| 实时功能（聊天、协作、实时更新） | [实时聊天](real-time-chat-messaging.md) 或 [文档协作](document-collaboration.md) |
| 多租户平台 | [SaaS 入驻](multi-tenant-saas-onboarding.md) |
| DevOps / 部署自动化 | [CI/CD 流水线](cicd-pipeline-deployment.md) |
| 受监管系统（医疗、金融） | [医疗排程](healthcare-appointment-scheduling.md) 或 [电汇转账](cross-border-wire-transfers.md) |
| 含用户生成内容的消费产品 | [内容审核](social-media-content-moderation.md) |
| 硬件/嵌入式系统 | [物联网固件更新](iot-firmware-updates.md) |
| 搜索功能 | [搜索自动补全](search-autocomplete.md) |
| 移动通知 | [推送通知](mobile-push-notifications.md) |
| 架构或设计决策 | [对抗性架构决策](adversarial-architecture-decisions.md) |

---

<div align="center">

**[指南索引](../README.md)** | **[场景命令参考](../autoresearch-scenario.md)** | **[链式组合](../chains-and-combinations.md)**

</div>
