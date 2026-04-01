# Ship 工作流 —— /autoresearch:ship

通用发布工作流，将 autoresearch 循环原则应用于最后一英里 —— 将任何内容从"完成"推向"已部署/已发布/已交付"。适用于代码、内容、营销、销售、研究、设计，或任何需要到达受众的工件。

**核心思路：** 发布具有通用模式，与领域无关。识别 → 清单 → 准备 → 试运行 → 发布 → 验证 → 记录。

## 触发条件

- 用户调用 `/autoresearch:ship`
- 用户说"发布它"、"部署这个"、"发布这个"、"上线"、"推向生产"

## 循环支持

适用于有界模式进行迭代预发布准备：

```
# 自动准备循环后发布
/autoresearch:ship

# 有界准备 — 发布前迭代 N 次
/autoresearch:ship
Iterations: 10

# 发布特定工件
/autoresearch:ship
Target: src/features/auth/**
Destination: production
```

## 前提条件：交互式设置（未提供 flags 时调用）

**关键 —— 阻塞性前提条件：** 如果 `/autoresearch:ship` 在没有 `--type` 或目标的情况下调用，你**必须**先扫描已暂存的变更、打开的 PR 和最近提交，然后使用 `AskUserQuestion` 收集用户输入，**再**进入任何阶段。不要跳过此步骤。

**单次批量调用 —— 3 个问题一起问：**

你**必须**在一次调用中向 `AskUserQuestion` 传入所有 3 个问题：

| # | 标题 | 问题 | 选项（来自上下文扫描） |
|---|------|------|---------------------|
| 1 | `What` | "What are you shipping?" | "Code PR", "Release / version tag", "Deployment to production", "Blog post / documentation" |
| 2 | `Mode` | "How should I ship it?" | "Full workflow (checklist → dry-run → ship → verify)", "Dry-run only (validate without shipping)", "Checklist only (just check readiness)", "Auto-approve (ship if checklist passes)" |
| 3 | `Monitor` | "Post-ship monitoring?" | "No monitoring", "5 minutes", "10 minutes", "30 minutes" |

**重要：** 始终在一次调用中提问 —— 绝不一次一个。

如果提供了 `--type`、`--dry-run`、`--auto` 或 `--checklist-only` flags，则跳过交互式设置，直接进入。

## 架构

```
/autoresearch:ship
  ├── 第 1 阶段：识别（我们在发布什么？）
  ├── 第 2 阶段：清单（当前状态是什么？）
  ├── 第 3 阶段：检查清单（领域特定的预发布门控）
  ├── 第 4 阶段：准备（autoresearch 循环直到检查清单通过）
  ├── 第 5 阶段：试运行（模拟发布操作）
  ├── 第 6 阶段：发布（执行实际交付）
  ├── 第 7 阶段：验证（发布后健康检查）
  └── 第 8 阶段：记录（记录发布）
```

## 第 1 阶段：识别 —— 我们在发布什么？

从上下文自动检测发布类型，或询问用户。

**检测算法：**
```
FUNCTION detectShipmentType(context):
  # 首先检查明确的用户输入
  IF user specifies type → USE IT

  # 从上下文自动检测
  IF git diff has staged changes OR user mentions "deploy/release/merge":
    IF has Dockerfile/k8s/deploy configs → "deployment"
    IF has open PR or branch changes → "code-pr"
    ELSE → "code-release"

  IF context mentions "blog/article/post" OR target files are *.md in content/:
    → "content"

  IF context mentions "email/campaign/newsletter":
    → "marketing-email"

  IF context mentions "landing page/ad/social":
    → "marketing-campaign"

  IF context mentions "deck/proposal/pitch/quote":
    → "sales"

  IF context mentions "paper/report/analysis/findings":
    → "research"

  IF context mentions "assets/mockup/design/figma":
    → "design"

  # 默认：询问用户
  → ASK "What are you shipping? (code/content/marketing/sales/research/design/other)"
```

**输出：** `✓ Phase 1: Identified shipment — [type]: [brief description]`

## 第 2 阶段：清单 —— 当前状态评估

扫描工件及其环境以了解就绪情况。

**各发布类型的清单检查：**

| 类型 | 清单检查 |
|------|---------|
| code-pr | 变更文件、测试状态、Lint 状态、PR 描述、审查状态 |
| code-release | 版本标签、变更日志、迁移状态、依赖审计 |
| deployment | 构建状态、环境变量、基础设施健康、回滚计划 |
| content | 字数、链接检查、图片存在、元数据/frontmatter |
| marketing-email | 主题行、预览文本、链接、退订、CAN-SPAM 合规 |
| marketing-campaign | 素材就绪、跟踪像素、UTM 参数、A/B 变体 |
| sales | 定价最新、品牌一致、联系信息、CTA 清晰 |
| research | 引用完整、方法记录、数据来源已链接 |
| design | 格式已导出、响应式变体、可访问性检查 |

**输出：** `✓ Phase 2: Inventory complete — [N] items assessed, [M] gaps found`

## 第 3 阶段：检查清单 —— 领域特定的预发布门控

根据发布类型生成机械化检查清单。每一项必须可验证（通过/失败）。

### 代码检查清单

**code-pr：**
- [ ] 所有测试通过（`npm test` / `pytest` / 语言特定的）
- [ ] Lint 干净（无错误，警告可接受）
- [ ] 类型检查通过（如适用）
- [ ] PR 描述解释了"为什么"
- [ ] diff 中没有密钥（`git diff --cached | grep -i "password\|secret\|api_key"`）
- [ ] 新代码中没有 TODO/FIXME（或记录为有意为之）
- [ ] 破坏性变更已记录（如有）
- [ ] 已指定审查者或审查已完成

**code-release：**
- [ ] 所有 code-pr 检查通过
- [ ] package.json/pyproject.toml/Cargo.toml 中版本已更新
- [ ] CHANGELOG 已用发布说明更新
- [ ] 迁移脚本已测试（如有 DB 变更）
- [ ] 依赖审计干净（`npm audit` / `pip audit`）
- [ ] 标签已创建并与版本匹配

**deployment：**
- [ ] 所有 code-release 检查通过
- [ ] CI 中构建成功
- [ ] 目标环境的环境变量已设置
- [ ] 健康检查端点响应
- [ ] 回滚计划已记录
- [ ] 监控/告警已配置
- [ ] 功能开关设置正确

### 内容检查清单

**content（博客/文档）：**
- [ ] 标题存在且具有描述性
- [ ] 没有失效链接（内部或外部）
- [ ] 图片有 alt 文本
- [ ] meta description 存在（≤160 个字符）
- [ ] 没有占位符文本（"Lorem ipsum"、"TODO"、"TBD"）
- [ ] 语法/拼写检查通过
- [ ] 发布日期已设置
- [ ] 作者归属存在

### 营销检查清单

**marketing-email：**
- [ ] 主题行存在（建议 ≤60 个字符）
- [ ] 预览文本已设置
- [ ] 所有链接有效且已跟踪（UTM 参数）
- [ ] 退订链接存在且有效
- [ ] 包含物理地址（CAN-SPAM）
- [ ] 移动端响应正常（测试渲染）
- [ ] 纯文本备用方案存在
- [ ] 发件人名称和回复地址已配置

**marketing-campaign：**
- [ ] 所有创意素材已完成
- [ ] 跟踪像素/UTM 参数已配置
- [ ] 目标受众已定义并分段
- [ ] 预算已分配并获批准
- [ ] 落地页已上线并测试
- [ ] A/B 测试变体已设置（如适用）
- [ ] 时间表已确认

### 销售检查清单

**sales（展示/提案）：**
- [ ] 公司/潜在客户名称全程正确
- [ ] 定价是最新且已获批准的
- [ ] 联系信息准确
- [ ] 品牌一致（Logo、颜色、字体）
- [ ] 竞争对手名称没有拼错
- [ ] CTA 清晰且可操作
- [ ] 附带的案例研究/推荐是最新的
- [ ] 文件格式合适（对外 PDF，对内可编辑）

### 研究检查清单

**research（论文/报告）：**
- [ ] 摘要/执行摘要存在
- [ ] 所有引用格式正确
- [ ] 数据来源已链接且可访问
- [ ] 方法论部分完整
- [ ] 图表/图形已标注并引用
- [ ] 结论解决了所述假设
- [ ] 致谢已包含
- [ ] 没有占位符引用（"[citation needed]"）

### 设计检查清单

**design（素材/原型）：**
- [ ] 所有请求的格式已导出（PNG、SVG、PDF）
- [ ] 已提供响应式变体（移动、平板、桌面）
- [ ] 颜色对比度符合 WCAG AA（文本 4.5:1）
- [ ] 没有占位符图片或文本
- [ ] 源文件已整理并命名
- [ ] 遵循品牌指南
- [ ] 交接说明/规格已记录

**输出：** `✓ Phase 3: Checklist generated — [N] items, [P] passing, [F] failing`

## 第 4 阶段：准备 —— 迭代改进循环

应用 autoresearch 循环来修复失败的检查清单项目。

```
metric = count_passing_checklist_items / total_checklist_items * 100
direction = higher_is_better
target = 100（所有项目通过）

LOOP（直到全部通过或达到最大迭代次数）：
  1. 读取检查清单状态
  2. 选择优先级最高的失败项目
  3. 修复它（一次原子性变更）
  4. 重新运行检查清单验证
  5. 如果项目现在通过 → 保留，记录"fixed: [item]"
  6. 如果项目仍然失败 → 回滚，尝试不同方法
  7. 如果所有项目通过 → 退出循环，显示"ready to ship"
```

**修复的优先顺序：**
1. **阻塞项** —— 安全问题、构建失败、缺少关键内容
2. **必需项** —— 测试、Lint、链接、合规项目
3. **推荐项** —— 描述、文档、润色

**可自动修复的能力：**
- 运行测试套件并修复失败
- 自动修复 Lint 错误
- 添加缺少的 meta description
- 从 git log 生成变更日志条目
- 检查并修复失效链接
- 为图片添加 alt 文本（描述或提示用户）
- 格式化引用
- 导出缺少的设计格式

**需要人工输入的项目：**
- 定价审批
- 法务审查签字
- 品牌审批
- 战略决策（A/B 测试变体）
- → 标记这些项目并询问用户，不要阻塞在它们上

**输出：** `✓ Phase 4: Preparation complete — [N/N] checklist items passing`

## 第 5 阶段：试运行 —— 发布前模拟

在没有副作用的情况下执行发布操作的模拟。

| 类型 | 试运行操作 |
|------|-----------|
| code-pr | `gh pr create --draft` 或预览 PR diff |
| code-release | 本地创建标签（不推送），预览变更日志 |
| deployment | 构建 Docker 镜像，本地运行健康检查 |
| content | 预览渲染，检查所有链接可解析 |
| marketing-email | 向发件人自己的地址发送测试邮件 |
| marketing-campaign | 在广告平台预览，估计覆盖面 |
| sales | 预览 PDF 渲染，检查所有页面 |
| research | 导出为最终格式，检查分页 |
| design | 预览所有导出格式，检查尺寸 |

**试运行门控：**
- 向用户展示试运行结果
- `--auto` flag：如果没有错误则自动批准
- 默认：在继续之前询问用户"Ready to ship?"
- `--dry-run` flag：在此停止，不实际发布

**输出：** `✓ Phase 5: Dry-run complete — [result summary]`

## 第 6 阶段：发布 —— 执行交付

实际的发布操作，特定于领域。

| 类型 | 发布操作 |
|------|---------|
| code-pr | `gh pr create` 包含完整描述，请求审查者 |
| code-release | `git tag`、`git push --tags`，创建 GitHub release |
| deployment | `git push` 到部署分支，触发 CI/CD，或 `kubectl apply` |
| content | 通过 CMS API 发布，或提交到内容分支 |
| marketing-email | 通过 ESP API 发送（SendGrid、Mailchimp 等） |
| marketing-campaign | 在广告平台激活活动 |
| sales | 发送带附件的邮件，或分享链接 |
| research | 上传到仓库，提交到期刊/平台 |
| design | 上传到素材库，与利益相关者分享 |

**安全护栏：**
- 确认目标（预发布 vs 生产，草稿 vs 发布）
- 记录采取的确切命令/操作
- 记录时间戳
- 捕获任何响应/确认 ID

**输出：** `✓ Phase 6: Shipped — [action taken] at [timestamp]`

## 第 7 阶段：验证 —— 发布后健康检查

确认发布确实已着陆且健康。

| 类型 | 验证 |
|------|------|
| code-pr | PR 已创建，CI 正在运行，链接可访问 |
| code-release | 标签可见，发布页面已发布，素材已附加 |
| deployment | 健康端点返回 200，日志中无错误峰值 |
| content | 页面加载，链接有效，出现在站点地图中 |
| marketing-email | 投递率 > 95%，无退件峰值 |
| marketing-campaign | 广告正在投放，落地页加载，跟踪触发 |
| sales | 邮件已送达，链接跟踪活跃 |
| research | 可通过 URL/DOI 访问，已正确索引 |
| design | 素材可下载，尺寸正确 |

**发布后监控（带 `--monitor N` flag）：**
```
FOR N minutes:
  每 60 秒检查一次健康指标
  IF 检测到异常 → 立即提醒用户
  将指标记录到发布日志
```

**输出：** `✓ Phase 7: Verified — [health status summary]`

## 第 8 阶段：记录 —— 记录发布

创建一个发布日志条目以供追溯。

**日志格式（追加到 `ship-log.tsv`）：**
```tsv
timestamp	type	target	checklist_score	dry_run	shipped	verified	duration	notes
2026-03-16T14:30:00Z	code-pr	#42	18/18	pass	pass	pass	4m32s	auth feature PR
```

**摘要输出：**
```
=== Ship Complete ===
Type: [shipment type]
Target: [where it went]
Checklist: [P/T] items passed
Duration: [total time]
Status: SHIPPED ✓
```

## Flags

| Flag | 用途 |
|------|------|
| `--dry-run` | 运行所有阶段，除实际发布外（在第 5 阶段停止） |
| `--auto` | 如果没有错误则自动批准试运行门控 |
| `--force` | 跳过非关键检查清单项目（仍强制执行阻塞项） |
| `--rollback` | 撤销上次发布操作（如果可逆） |
| `--monitor N` | 发布后监控 N 分钟 |
| `--type <type>` | 用明确的发布类型覆盖自动检测 |
| `--checklist-only` | 仅生成和评估检查清单（在第 3 阶段停止） |

## 综合指标

对于有界循环模式，发布就绪度指标：

```
ship_score = (checklist_passing / checklist_total) * 80
           + (dry_run_passed ? 15 : 0)
           + (no_blockers ? 5 : 0)
```

- **100** = 完全准备好发布
- **80-99** = 有少量次要项目准备好（可以带 `--force` 发布）
- **<80** = 未就绪，继续准备

## 回滚协议

如果指定了 `--rollback` 或发布后验证失败：

| 类型 | 回滚操作 |
|------|---------|
| code-pr | 关闭 PR：`gh pr close` |
| code-release | 删除标签：`git tag -d` + `git push --delete origin` |
| deployment | 回滚部署：`git revert` 或 `kubectl rollback` |
| content | 取消发布/恢复为草稿 |
| marketing-email | 无法回滚（标记为"已发送"） |
| marketing-campaign | 在广告平台暂停活动 |
| sales | 发送更正/跟进邮件 |
| research | 请求撤稿或更新 |
| design | 在素材库中恢复到之前的版本 |

**不可逆操作**（电子邮件、某些出版物）在第 6 阶段发布操作之前标记。

## 输出目录

创建 `ship/{YYMMDD}-{HHMM}-{ship-slug}/`，包含：
- `checklist.md` —— 完整检查清单，包含通过/失败状态
- `ship-log.tsv` —— 迭代日志（如果运行了准备循环）
- `summary.md` —— 最终发布报告
