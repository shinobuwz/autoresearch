# 场景工作流 —— /autoresearch:scenario

场景驱动的用例生成器，从种子场景自主探索情况、边缘案例、失败模式和衍生场景。不止于显而易见的路径 —— 迭代发现可能出错的地方、缺失的内容以及没有人想到的情形。

**核心思路：** 种子场景输入 → 分解为维度 → 生成情况 → 分类（新/重复/变体）→ 展开边缘案例 → 记录 → 重复。每次迭代探索一个未探索的组合。

## 触发条件

- 用户调用 `/autoresearch:scenario`
- 用户说"探索场景"、"生成用例"、"可能出什么问题"、"压力测试这个功能"、"边缘案例"、"这可能以什么方式失败"
- 用户想要枚举某个功能、工作流或系统的情况

## 循环支持

```
# 无限 — 持续生成场景直到中断
/autoresearch:scenario

# 有界 — 恰好 N 次探索迭代
/autoresearch:scenario
Iterations: 25

# 聚焦范围
/autoresearch:scenario
Scenario: User attempts to checkout with multiple payment methods
Domain: software
Depth: deep
```

## 前提条件：交互式设置（未提供场景时调用）

**关键 —— 阻塞性前提条件：** 如果 `/autoresearch:scenario` 在没有场景描述的情况下调用，你**必须**使用 `AskUserQuestion` 收集上下文，**再**进入任何阶段。不要跳过此步骤，不要在没有完成交互式设置的情况下进入第 1 阶段。

**工具可用性：** `AskUserQuestion` 可能是延迟工具。如果调用失败或 schema 不可用，你**必须**先使用 `ToolSearch` 获取 `AskUserQuestion` schema，然后重试。**永远不要**因为工具获取问题而跳过交互式设置 —— 解决工具可用性问题，然后再提问。

问题数量自适应（4-8 个），取决于已提供的上下文：

**自适应问题选择规则：**
- 完全没有输入 → 提问全部 8 个问题
- 仅有模糊场景（≤5 个词或无动词/动作）→ 提问 2-8 个问题（跳过 1）
- 清晰场景（>5 个词且包含参与者 + 动作），无领域 → 提问 2、4、5、6、7 个问题（5 个）
- 清晰场景 + 领域（通过 `--domain` flag 或明确的领域关键词，如"API"、"auth"、"UX"）→ 提问 4、6、7、8（4 个问题）

**分类示例：**
- "checkout" → **模糊**（1 个词，无参与者，无动作）
- "API rate limiting" → **模糊**（无参与者，无动词）
- "User resets password" → **清晰**（参与者=User，动作=resets，对象=password）
- "Admin deploys to production with rollback" → **清晰 + 领域=software**（跳到 4 个问题）

你**必须**将选定的问题在一次 `AskUserQuestion` 调用中批量提出：

| # | 标题 | 问题 | 何时提问 | 选项 |
|---|------|------|---------|------|
| 1 | `Scenario` | "Describe the scenario you want to explore" | 如果未内联提供 | 自由文本输入 |
| 2 | `Domain` | "What domain is this scenario in?" | 如果从场景中不明显 | "Software/API (code paths, error handling)", "Product/UX (user journeys, accessibility)", "Business/Process (workflows, approvals, compliance)", "Security/Compliance (threats, access control, data)", "Marketing/Sales (campaigns, funnels, conversions)", "Custom (I'll describe)" |
| 3 | `Actors` | "Who are the key actors/users in this scenario?" | 如果场景中未提到参与者 | 从代码库/场景检测到的 + "End user", "Admin", "System/API", "External service", "Multiple (I'll list)" |
| 4 | `Goal` | "What's your primary goal for exploring this scenario?" | 如果意图不清楚 | "Find edge cases and boundary conditions", "Generate test scenarios (Given/When/Then)", "Explore all user journeys and paths", "Stress test — find what breaks under pressure", "Map failure modes and recovery paths", "All of the above" |
| 5 | `Constraints` | "Any constraints or boundaries I should respect?" | 如果未提到范围或限制 | "Technical limitations (infra, performance)", "Business rules (policies, SLAs)", "Regulatory/compliance requirements", "Time/resource constraints", "None — explore freely" |
| 6 | `Depth` | "How deep should I explore?" | 始终 | "Shallow scan (10 iterations — quick overview)", "Standard exploration (25 iterations — recommended)", "Deep investigation (50+ iterations — comprehensive)", "Unlimited — keep going until interrupted" |
| 7 | `Output` | "What output format is most useful?" | 如果领域没有使其明显 | "Use cases (Given/When/Then format)", "User stories (As a... I want... So that...)", "Test scenarios (input → expected → actual)", "Threat scenarios (attacker goal → vector → impact)", "Mixed — all applicable formats" |
| 8 | `Focus` | "Any specific area to stress test first?" | 如果场景范围广 | 场景分析中建议的区域 + "Happy path first, then edge cases", "Jump straight to failure modes", "Explore everything equally" |

**重要：** 你**必须**将所有选定的问题批量到一次 `AskUserQuestion` 调用中。**绝不**一次一个提问 —— 用户需要完整的上下文来共同做出明智的决定。如果 `AskUserQuestion` 每次调用只支持一个问题，则在一次调用中包含所有问题（带编号标题）。

## 架构

```
/autoresearch:scenario
  ├── 第 1 阶段：种子 —— 捕获、解析和分析场景
  ├── 第 2 阶段：分解 —— 分解为探索维度
  ├── 第 3 阶段：生成 —— 创建一个新情况
  ├── 第 4 阶段：分类 —— 新的？有价值？重复？
  ├── 第 5 阶段：展开 —— 推导边缘案例、假设情形、失败模式
  ├── 第 6 阶段：记录 —— 记录到 scenario-results.tsv
  └── 第 7 阶段：重复 —— 下一个未探索的维度/组合
```

## 内联上下文解析规则

当用户内联提供参数时，按此顺序解析（flags 优先于位置文本）：

1. **Flags 优先：** 提取 `--domain`、`--depth`、`--scope`、`--format`、`--focus`、`--iterations`（或 `Iterations:` 内联配置）
2. **场景文本：** 不是 flag 或 `Iterations:` 配置的所有内容都是场景描述
3. **`Scenario:` 前缀：** 如果文本以 `Scenario:` 开头，去掉前缀
4. **Flag 顺序无关紧要：** `--domain software User resets password` = `User resets password --domain software`
5. **冲突解决：** 如果设置了 `--depth shallow` 但也设置了 `Iterations: 50`，`Iterations:` 优先（明确的迭代次数覆盖深度预设）

**完全跳过设置的条件：** 场景文本是"清晰的"（>5 个词且有参与者+动作），并且至少提供了 `--domain` 或 `--depth`。直接进入第 1 阶段。

## 取消与中断处理

- 如果用户在任何 `AskUserQuestion` 响应中选择"取消" → 清晰退出，显示消息："Scenario exploration cancelled. Run `/autoresearch:scenario` again when ready."
- 如果用户只回答部分问题然后停止响应 → 将已回答的问题视为配置，在后续调用中询问剩余问题
- 如果在设置期间 Ctrl+C → 不保留状态，重新调用时清晰重启

## 第 1 阶段：种子 —— 捕获并分析场景

**停止：你已完成上面的交互式设置了吗？** 如果在没有场景/flags 的情况下调用，你**必须**在进入此阶段之前完成 `AskUserQuestion` 调用。

解析场景并建立结构化理解。

**从场景中提取：**
- 主要参与者及其角色
- 场景的目标/目的
- 前提条件（开始前必须为真的内容）
- 后置条件（预期结果）
- 涉及的系统组件
- 数据流和转换
- 外部依赖

**如果存在代码库上下文：**
- 读取场景中提到或相关的源文件
- 识别涉及的 API 路由、数据库模型、UI 组件
- 将技术实现映射到场景描述

**输出：** `✓ Phase 1: Seed analyzed — [N] actors, [M] components, [K] preconditions identified`

## 第 2 阶段：分解 —— 分解为探索维度

将场景映射到探索维度。每个维度代表一类需要生成的情况。

**场景维度：**

| 维度 | 描述 | 探索重点 |
|------|------|---------|
| **Happy path（正常路径）** | 正常成功流程 | 所有步骤按预期完成 |
| **Error path（错误路径）** | 预期的、已处理的失败 | 验证错误、业务规则违规 |
| **Edge case（边缘案例）** | 边界条件 | 最小/最大值、空输入、Unicode、大载荷 |
| **Abuse/misuse（滥用/误用）** | 对抗性或非预期行为 | 注入、权限提升、速率滥用 |
| **Scale（规模）** | 高量/负载场景 | 并发用户、大数据集、突发流量 |
| **Concurrent（并发）** | 竞态条件和排序 | 同步编辑、分布式锁、最终一致性 |
| **Temporal（时间）** | 时间依赖行为 | 超时、过期、调度、时区边缘案例 |
| **Data variation（数据变化）** | 不同的输入类型和格式 | Null、空、Unicode、特殊字符、最大长度 |
| **Permission（权限）** | 访问控制和授权 | 角色提升、共享资源、委托 |
| **Integration（集成）** | 外部系统交互 | API 失败、超时、格式错误的响应、版本不匹配 |
| **Recovery（恢复）** | 系统弹性 | 崩溃恢复、重试逻辑、失败后数据一致性 |
| **State transition（状态转换）** | 对象生命周期 | 无效状态转换、部分更新、回滚 |

**维度优先顺序：**
1. 从 happy path 开始（基线理解）
2. 错误路径（最常见的真实世界问题）
3. 边缘案例（Bug 藏匿处）
4. 领域特定维度（安全 → 滥用，产品 → UX 等）

**输出：** `✓ Phase 2: Decomposed — [N] dimensions active, [M] exploration vectors identified`

## 第 3 阶段：生成 —— 创建一个新情况

选择优先级最高的未探索维度/组合，生成一个具体情况。

**情况格式：**
```markdown
### [DIMENSION] Situation: [descriptive title]

**Actors:** [who is involved]
**Precondition:** [what must be true]
**Trigger:** [what action initiates this]
**Flow:**
1. [step 1]
2. [step 2]
3. [step N]
**Expected outcome:** [what should happen]
**What could go wrong:** [potential failure points]
**Severity:** [Critical/High/Medium/Low — impact if this fails]
```

**生成策略：**

| 策略 | 何时使用 | 方法 |
|------|---------|------|
| **维度遍历** | 早期迭代 | 选择下一个未探索的维度，生成普通情况 |
| **组合** | 中期迭代 | 组合 2 个维度（例如边缘案例 + 并发） |
| **否定** | 卡住时 | 取 happy path 中的一步，否定它（"如果这失败了会怎样？"） |
| **放大** | 深度探索 | 取现有情况，将某个参数放大到极端 |
| **角色转换** | 覆盖空白 | 相同场景，不同参与者（管理员 vs 用户 vs 攻击者） |
| **时间转换** | 基础覆盖后 | 不同时间的相同场景（高峰负载、维护窗口、首次使用） |

**规则：**
- 每次迭代一个情况（原子性 —— 在生成更多之前评估）
- 必须具体且特定（不是模糊的"某些事情出错了"）
- 必须包含至少一个可验证的预期结果

## 第 4 阶段：分类 —— 评估并去重

在保留生成的情况之前，对其进行分类：

| 分类 | 标准 | 操作 |
|------|------|------|
| **新的** | 没有被任何现有情况覆盖 | 保留 —— 添加到场景中 |
| **变体** | 与现有情况类似但有意义地不同 | 保留 —— 作为子场景添加 |
| **重复** | 已被现有情况覆盖 | 丢弃 —— 记录为"duplicate of #N" |
| **超出范围** | 与种子场景不匹配 | 丢弃 —— 记录为"out of scope" |
| **低价值** | 技术上可能但不现实 | 丢弃 —— 记录为"low value" |

**去重检查：**
- 与所有之前生成的情况进行比较
- 检查语义相似性，而不仅仅是文本匹配
- 参与者不同但流程相同的情况是变体，而非新情况

## 第 5 阶段：展开 —— 边缘案例与压力测试

对每个**保留**的情况，推导额外场景：

**展开技术：**

| 技术 | 描述 | 示例 |
|------|------|------|
| **假设** | 改变一个变量 | "如果网络在事务中途断开会怎样？" |
| **边界** | 将值推到极限 | "如果数量 = 0？-1？MAX_INT？" |
| **中断** | 在流程中途注入失败 | "如果在第 3 步发生断电会怎样？" |
| **排序** | 改变顺序 | "如果第 2 步在第 1 步之前发生会怎样？" |
| **缺失数据** | 删除预期输入 | "如果必填字段为 null 会怎样？" |
| **陈旧数据** | 使用过时信息 | "如果缓存价格在 5 分钟前改变了会怎样？" |

**对每次展开：**
- 在父情况下生成子场景
- 标记严重性（Critical/High/Medium/Low）
- 如果映射到已知 Bug 模式则注明

## 第 6 阶段：记录 —— 记录一切

**追加到 scenario-results.tsv：**
```tsv
iteration	dimension	classification	severity	title	description	parent
1	happy_path	new	-	Successful checkout	User completes standard checkout flow	-
2	error_path	new	HIGH	Payment declined	Card rejected during checkout	-
3	edge_case	new	MEDIUM	Empty cart checkout	User clicks checkout with 0 items	-
4	edge_case	variant	LOW	Single-item cart	User checks out with exactly 1 item	#1
5	concurrent	new	CRITICAL	Double-submit	User clicks pay twice rapidly	-
6	abuse	new	CRITICAL	Price manipulation	User modifies price client-side	-
```

**每 5 次迭代打印进度：**
```
=== Scenario Progress (iteration 15) ===
Scenarios generated: 12 (8 new, 3 variants, 1 discarded)
Dimensions covered: 7/12 (58%)
Edge cases found: 18
Severity breakdown: 2 Critical, 4 High, 8 Medium, 4 Low
Coverage gaps: scale, temporal, recovery — unexplored
```

## 第 7 阶段：重复 —— 下一个探索向量

**下一次迭代的优先顺序：**
1. 预期严重性最高的未探索维度
2. 尚未组合测试的维度组合
3. 高严重性情况的展开
4. 尚未覆盖的领域特定模式
5. 进度摘要中识别的覆盖空白

**何时停止（无界模式）：**
- 从不自动停止 —— 用户中断
- 连续 5 次迭代没有新的独特情况后打印"收益递减"警告

**何时停止（有界模式）：**
- N 次迭代后，打印最终摘要并停止

## Flags

| Flag | 用途 |
|------|------|
| `--domain <type>` | 设置领域上下文（software、product、business、security、marketing） |
| `--depth <level>` | 设置探索深度（shallow=10、standard=25、deep=50+） |
| `--scope <glob>` | 限制到特定文件/功能以生成代码库感知内容 |
| `--format <type>` | 输出格式（use-cases、user-stories、test-scenarios、threat-scenarios、mixed） |
| `--focus <area>` | 优先特定维度（edge-cases、failures、security、scale） |

## 综合指标

对于有界循环，场景探索彻底性：

```
scenario_score = scenarios_generated * 10
              + edge_cases_found * 15
              + (dimensions_covered / total_dimensions) * 30
              + unique_actors_explored * 5
              + (high_severity_found * 3)
```

越高 = 越彻底。激励广度（覆盖维度）和深度（找到边缘案例）。

## 输出目录

创建 `scenario/{YYMMDD}-{HHMM}-{scenario-slug}/`，包含：
- `scenarios.md` —— 所有生成的场景按维度分组，包含完整情况格式
- `use-cases.md` —— 从场景推导的正式用例（Given/When/Then）
- `edge-cases.md` —— 边缘案例和失败模式，带严重性评级
- `scenario-results.tsv` —— 迭代日志
- `summary.md` —— 执行摘要，包含覆盖矩阵、维度热图、建议

## 领域特定模板

当指定（或检测到）领域时，加载领域特定的维度优先级：

### Software/API 领域
**优先维度：** error_path、edge_case、concurrent、integration、data_variation
**默认格式：** test-scenarios
**额外检查：** API 合约违规、向后兼容性、幂等性

### Product/UX 领域
**优先维度：** happy_path、error_path、permission、temporal、state_transition
**默认格式：** user-stories
**额外检查：** 可访问性、移动响应式、离线行为、入职

### Business/Process 领域
**优先维度：** happy_path、error_path、permission、temporal、recovery
**默认格式：** use-cases
**额外检查：** 审批链、SLA 违规、审计追踪、升级路径

### Security/Compliance 领域
**优先维度：** abuse、permission、data_variation、integration、concurrent
**默认格式：** threat-scenarios
**额外检查：** OWASP Top 10 映射、数据暴露、权限提升、注入向量

### Marketing/Sales 领域
**优先维度：** happy_path、data_variation、temporal、scale、state_transition
**默认格式：** user-stories
**额外检查：** A/B 测试干扰、归因边缘案例、漏斗流失、本地化

## 链接模式

```bash
# 探索场景，然后在这些区域寻找 Bug
/autoresearch:scenario
Iterations: 25

/autoresearch:debug --scope src/checkout/**
Symptom: edge cases from scenario exploration

# 探索，然后对薄弱点进行安全审计
/autoresearch:scenario --domain security
Iterations: 15

/autoresearch:security --scope src/auth/**

# 生成测试场景，然后用它们编写测试
/autoresearch:scenario --format test-scenarios --domain software
Iterations: 20

# 输出可以馈送到测试生成工作流中
```

## 反模式

| 反模式 | 失败原因 |
|--------|---------|
| **生成 50 个 happy path** | 没有价值 —— 一个 happy path 揭示了基线，然后探索什么会破坏它 |
| **停留在一个维度** | 缺少覆盖 —— 连续 3 次同维度迭代后强制维度轮换 |
| **模糊情况** | "某些不好的事情发生了"不是场景 —— 要求具体的触发器、流程和结果 |
| **跳过分类** | 重复项浪费迭代并在没有增加价值的情况下虚增指标 |
| **忽略领域上下文** | 安全场景需要以威胁为重点的维度，而不是以 UX 为重点的维度 |
| **抽象而不具体** | "用户可能遇到问题" —— 命名问题、触发器和影响 |
