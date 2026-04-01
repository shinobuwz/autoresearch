# /autoresearch:ship — 发布工作流

通过 8 个阶段发布任何内容：**Identify → Inventory → Checklist → Prepare → Dry-run → Ship → Verify → Log**。无论你是在推送代码、部署基础设施、发送营销邮件还是发表研究论文，`:ship` 都提供一个结构化的、类型感知的流程，捕获手动发布时会遗漏的问题——并在出现问题时为你提供回滚路径。

---

## 工作原理

运行 `/autoresearch:ship` 时，它经历 8 个结构化阶段：

| 阶段 | 发生的事情 |
|-------|-------------|
| **1. Identify** | 检测你要发布的内容（自动或通过 `--type`） |
| **2. Inventory** | 枚举所有制品、依赖项和目标 |
| **3. Checklist** | 生成特定类型的就绪检查清单 |
| **4. Prepare** | 运行发布前任务（构建、lint、版本号递增等） |
| **5. Dry-run** | 模拟发布操作而不实际执行 |
| **6. Ship** | 执行实际的发布操作 |
| **7. Verify** | 确认成功交付 |
| **8. Log** | 记录发布事件，包含时间戳和制品详情 |

---

## 自动检测

未指定 `--type` 时，`:ship` 检查上下文来检测你要发布的内容：

- **Git 状态** — 未提交的变更、分支名称、已开启的 PR
- **目标文件** — `.md` → 内容，`.pdf`/`.pptx` → 销售或设计，Dockerfile → 部署
- **目录结构** — `content/`、`campaigns/`、`decks/`、`papers/`
- **CI 配置** — 工作流文件的存在、`deploy` 脚本
- **对话上下文** — 你最近说了什么

若无法以足够的置信度确定类型，它会提出一个澄清问题。

---

## 9 种支持的类型

| 类型 | 发布操作 |
|------|-------------|
| `code-pr` | 创建带完整描述、审阅者和标签的 PR |
| `code-release` | Git 标签 + 带变更日志的 GitHub release |
| `deployment` | CI/CD 触发、kubectl apply 或部署分支推送 |
| `content` | 通过 CMS 发布或合并内容分支 |
| `marketing-email` | 通过 ESP（SendGrid、Mailchimp 等）发送 |
| `marketing-campaign` | 激活广告、启动落地页、通知各渠道 |
| `sales` | 发送提案邮件、与潜在客户共享 deck 链接 |
| `research` | 上传预印本、提交论文、发布报告 |
| `design` | 导出资产、上传到共享云盘、通知利益相关者 |

---

## 所有标志

| 标志 | 用途 |
|------|---------|
| `--dry-run` | 验证而不执行发布操作 |
| `--auto` | 若未发现阻断项则自动批准检查清单 |
| `--force` | 跳过非关键警告（阻断项始终强制执行） |
| `--rollback` | 撤销上次发布操作 |
| `--monitor N` | 发布后监控 N 分钟 |
| `--type <type>` | 用明确类型覆盖自动检测 |
| `--checklist-only` | 生成就绪检查清单而不发布 |

---

## 示例

### 1. 自动检测并发布（交互式）

```
/autoresearch:ship
```

Claude 检查上下文，若需要则提出一个澄清问题，运行完整的 8 阶段流水线。

---

### 2. 自动批准发布代码 PR

```
/autoresearch:ship --auto
```

生成 PR 描述，运行检查清单，若无阻断项则自动批准，创建 PR。无需确认提示。

---

### 3. 发布代码 release

```
/autoresearch:ship --type code-release
```

验证版本号递增，从上次标签以来的提交生成变更日志，创建 git 标签，发布 GitHub release。

---

### 4. 模拟运行部署

```
/autoresearch:ship --type deployment --dry-run
```

执行全部 8 个阶段但在第 6 阶段前停止。输出会发生什么——哪个 CI 工作流会触发、哪个环境、哪些制品会部署。适合演练生产部署。

---

### 5. 发布并进行部署后监控

```
/autoresearch:ship --type deployment --monitor 10
```

执行部署，然后监控 10 分钟——观察错误率、响应时间或部署状态。报告异常。用于希望在离开前获得目视确认的生产部署。

---

### 6. 仅生成检查清单

```
/autoresearch:ship --checklist-only
```

生成特定类型的就绪检查清单，并对你的当前状态进行评分。适合在不承诺发布的情况下进行发布前健全性检查。输出包括：总项数、阻断项、警告、是否就绪结论。

---

### 7. 发布博客文章（content 类型）

```
/autoresearch:ship --type content
Target: content/blog/2026-q1-retrospective.md
```

检查 front-matter、验证链接、确认发布日期、验证 SEO 元数据，然后通过 CMS 合并或发布。

---

### 8. 发送营销邮件

```
/autoresearch:ship --type marketing-email
Target: campaigns/march-launch/email-final.html
```

验证 HTML 渲染效果、检查退订链接、确认发送列表、预览主题行，然后通过已配置的 ESP 触发发送。

---

### 9. 启动营销活动

```
/autoresearch:ship --type marketing-campaign
Target: campaigns/spring-sale/
```

激活广告组，检查落地页状态，通知相关 Slack 频道，并记录活动启动时间和制品 URL。

---

### 10. 发送销售提案或 deck

```
/autoresearch:ship --type sales
Target: decks/q1-enterprise-proposal.pdf
```

确认潜在客户信息为最新，检查文件格式，生成分享链接，起草外发邮件，并记录发送情况。

---

### 11. 发布研究论文

```
/autoresearch:ship --type research
Target: papers/latency-analysis-2026.pdf
```

验证引用，检查针对目标期刊的格式要求，上传至 arXiv 或机构存储库，并记录提交 ID。

---

### 12. 发布设计资产

```
/autoresearch:ship --type design
Target: assets/brand-refresh-v2/
```

以所需格式（PNG、SVG、PDF）导出，上传至共享云盘，通知设计利益相关者，并记录资产版本。

---

### 13. 回滚失败的部署

```
/autoresearch:ship --rollback
```

读取上次发布日志，识别回滚目标，并执行撤销操作——回退 git 标签、重新部署之前的版本或取消发布内容。

---

## 各类型检查清单示例

### code-pr
- [ ] 分支已与基础分支同步更新
- [ ] 所有 CI 检查通过
- [ ] 无合并冲突
- [ ] PR 描述说明了变更内容及原因
- [ ] 已为新行为添加或更新测试
- [ ] diff 中无 secret 或凭据

### code-release
- [ ] package.json / pyproject.toml 中版本号已递增
- [ ] CHANGELOG 已用发布说明更新
- [ ] main 上所有测试通过
- [ ] 无标记为本里程碑的未解决阻断问题
- [ ] GitHub release 草稿已创建并审阅

### deployment
- [ ] 构建制品存在且为最新
- [ ] 目标环境的环境变量已确认
- [ ] 数据库迁移已就绪（若需要）
- [ ] 回滚计划已记录在案
- [ ] 值班工程师已通知
- [ ] 监控仪表板已开启

### content
- [ ] Front-matter 完整（标题、日期、标签、描述）
- [ ] 所有内部链接有效
- [ ] 图片已优化且包含 alt 文本
- [ ] SEO 标题和 meta 描述存在
- [ ] 发布日期正确

### marketing-email
- [ ] 退订链接存在
- [ ] 已配置"发件人"名称和地址
- [ ] 主题行已进行 A/B 测试（若适用）
- [ ] HTML 在 Outlook、Gmail、Apple Mail 中渲染正常
- [ ] 发送列表已验证——生产列表中无测试地址

### sales
- [ ] 潜在客户姓名和公司拼写正确
- [ ] 定价为最新且已获批准
- [ ] 包含到期日期
- [ ] 邮件中已抄送正确联系人

---

## 链接模式

### loop → ship
优化指标，然后发布改进内容：

```bash
# 第 1 步：优化
/autoresearch
Goal: Reduce p95 API latency below 100ms
Verify: npm run bench:api | grep "p95"
Guard: npm test
Iterations: 20

# 第 2 步：发布
/autoresearch:ship --type code-pr --auto
```

---

### fix → ship
修复所有错误，然后部署：

```bash
# 第 1 步：修复
/autoresearch:fix
Iterations: 25

# 第 2 步：发布
/autoresearch:ship --type deployment --monitor 10
```

---

### security → fix → ship
加固后再发布：

```bash
# 第 1 步：审计
/autoresearch:security
Scope: src/**/*.ts
Iterations: 15

# 第 2 步：修复已确认的发现
/autoresearch:fix --from-security
Iterations: 20

# 第 3 步：部署
/autoresearch:ship --type deployment --dry-run
/autoresearch:ship --type deployment --monitor 15
```

---

### predict → ... → ship
多角色部署前风险模拟：

```bash
/autoresearch:predict --chain ship
Scope: src/**
Goal: Pre-deployment risk assessment
```

predict 角色在机械检查清单运行前模拟利益相关者影响。捕获软性风险，例如"此 session 迁移将产生 200 张支持工单"。

---

### 完整开发生命周期

```bash
/autoresearch:predict --chain scenario,debug,security,fix,ship
Scope: src/**
Goal: Complete quality pipeline for v2.0 release
```

单条命令：predict → scenario → debug → security → fix → ship。阶段间零上下文丢失。

---

## 发布后监控

设置 `--monitor N` 后，`:ship` 在发布后进入监控循环：

- 轮询可配置的健康端点或部署状态 URL
- 监测错误率相对于基线的峰值
- 检查响应时间 p95 是否低于发布前基线
- 每分钟报告一次，持续 N 分钟
- 若超出异常阈值，触发回滚建议

**推荐值：**
- 预发布环境部署：`--monitor 5`
- 生产部署：`--monitor 15`
- 高流量生产环境：`--monitor 30`

---

## 技巧

**以下情况使用 `--dry-run`：**
- 首次向生产环境发布
- 你更改了部署配置，希望在执行前验证
- 在利益相关者观看时演练高风险发布
- 你不确定哪种类型会被自动检测到

**以下情况使用 `--checklist-only`：**
- 你想要一个就绪评分而不承诺发布
- 你在发布评审会议中，希望看到实时检查清单
- 你遇到了阻断问题，想知道究竟还缺什么
- 在一次检查中审计多个制品的就绪情况

**谨慎使用 `--force`。** 它跳过警告但不跳过阻断项。若某项被标记为阻断项，请修复它。`--force` 用于已知安全的警告（例如团队已接受的过时 TODO 注释）。

**日志条目**写入工作目录中的 `ship-log.md`。每条条目包含：时间戳、类型、已发布制品、git hash、验证状态和监控摘要。

---

<div align="center">

**[Guide Index](README.md)** | **[Chains & Combinations](chains-and-combinations.md)** | **[/autoresearch:scenario](autoresearch-scenario.md)**

</div>
