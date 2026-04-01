# Reason 工作流 — /autoresearch:reason

隔离式多智能体对抗性精炼，适用于主观领域。通过反复轮次对输出进行生成、批判、综合与评判，直至收敛——产生一系列有文档化决策依据的候选版本演进谱系。

**核心思路：** 生成-A → 批评者攻击 A → 基于任务+A+批评生成-B → 综合 AB → 盲评小组选出赢家 → 赢家成为新的 A → 重复，直至收敛。每个智能体均以冷启动方式独立运行，无共享会话——防止顺从性偏见。评判者收到随机化的候选标签，必须进行比较评估而非单独称赞。

## 触发条件

- 用户调用 `/autoresearch:reason`
- 用户说"对此进行推理"、"对抗性精炼"、"辩论并收敛"、"迭代论证"、"多智能体批评"、"盲评"
- 用户希望对主观质量进行有文档化依据的改进（架构提案、论证质量、内容打磨、设计决策、研究假设）
- 通过 `--chain reason` 从其他 autoresearch 工具链接而来

## 循环支持

```
# 无限制 — 持续精炼直至收敛或被中断
/autoresearch:reason

# 有界 — 恰好执行 N 轮精炼
/autoresearch:reason
Iterations: 10

# 带任务的调用
/autoresearch:reason
Task: 我们是否应该为订单管理系统使用事件溯源？
Domain: software
```

## 前提条件：交互式设置（在没有完整上下文时调用）

**关键 — 阻塞性前提条件：** 如果调用 `/autoresearch:reason` 时未提供任务、领域和模式全部三项，则在进入阶段 1 之前，**必须**使用 `AskUserQuestion` 收集上下文。**不得跳过此步骤。**

**工具可用性：** `AskUserQuestion` 可能是延迟加载工具。如果调用失败，请先用 `ToolSearch` 获取 schema，再重试。

**自适应问题选择规则：**
- 完全没有输入 → 提问全部 5 个问题
- 提供了任务但没有领域 → 提问第 2、3、4、5 个问题
- 提供了任务 + 领域但没有收敛/模式 → 提问第 3、4、5 个问题
- 任务 + 领域 + 模式 + 收敛全部提供 → 完全跳过设置

将所有选定问题批量放入**一次** `AskUserQuestion` 调用中：

| # | 标题 | 问题 | 何时提问 | 选项 |
|---|------|------|----------|------|
| 1 | `Task` | "需要推理什么？（一个问题、提案、设计、论点或主张）" | 未提供任务时 | 开放文本 |
| 2 | `Domain` | "这属于哪个领域？" | 未提供 `--domain` 时 | "软件架构"、"产品策略"、"商业决策"、"安全方案"、"研究假设"、"内容/写作"、"其他" |
| 3 | `Mode` | "采用哪种精炼模式？" | 未提供 `--mode` 时 | "收敛模式（默认）— 赢家连续赢 N 次时停止"、"创意模式 — 持续探索，从不自动停止"、"辩论模式 — 纯论证质量，不做综合" |
| 4 | `Judges` | "需要多少位盲评人？" | 未提供 `--judges` 时 | "3 位评判者（默认）"、"5 位评判者（全面）"、"7 位评判者（深度）" |
| 5 | `Chain` | "收敛后链接到其他工具？" | 未提供 `--chain` 时 | "debug"、"plan"、"fix"、"scenario"、"predict"、"ship"、"learn"、"不链接 — 仅报告" |

**完全跳过设置的条件：** 任务 + 领域 + 模式均通过内联方式或标志提供。直接进入阶段 1。

## 内联上下文解析

按以下顺序解析（标志优先）：

1. **标志优先：** `--iterations`、`--judges`、`--convergence`、`--mode`、`--domain`、`--chain`、`--judge-personas`、`--no-synthesis`、`--temperature`
2. **YAML 配置块：** `Task:`、`Domain:`、`Mode:`、`Iterations:`、`Judges:`、`Chain:`、`Convergence:`
3. **剩余文本：** 如果未匹配到标志，则视为任务描述

## 架构

```
/autoresearch:reason
  ├── 阶段 1：设置 — 交互式门控 + 配置验证
  ├── 阶段 2：生成-A — 作者-A 产生第一个候选
  ├── 阶段 3：批评者 — 对 A 进行对抗性攻击（强制找出弱点）
  ├── 阶段 4：生成-B — 作者-B 看到任务+A+批评后产生 B
  ├── 阶段 5：综合-AB — 综合者基于任务+A+B 产生 AB
  ├── 阶段 6：评判小组 — N 位盲评人选出赢家（随机标签）
  ├── 阶段 7：收敛检查 — 若现任赢家连续赢 N 轮则停止
  └── 阶段 8：交接 — 写出谱系文件，可选 --chain
```

## 阶段 1：设置 — 配置

**停止：已完成上方的交互式设置了吗？** 在进入此阶段之前，请完成 `AskUserQuestion`。

解析并验证：
- `--iterations N`：有界模式 — 恰好运行 N 轮后停止（覆盖收敛设置）
- `--judges N`：评判者数量。默认：3。范围：3-7。奇数优先（保证多数票）
- `--convergence N`：现任赢家需连续赢的轮数。默认：3。范围：2-5
- `--mode`：convergent（默认）| creative | debate
  - `convergent`：现任赢家连赢 `--convergence` 轮后停止
  - `creative`：从不自动停止 — 生成多样化候选，无收敛门控
  - `debate`：无综合步骤，评判者直接评估 A 与 B
- `--domain`：影响评判者角色专业背景（software、product、business、security、research、content）
- `--chain`：验证目标。支持逗号分隔的多链接。已知目标：debug、plan、fix、security、scenario、predict、ship、learn
- `--no-synthesis`：跳过阶段 5，仅评判 A 与 B（等同于 `--mode debate`）
- `--judge-personas <list>`：用自定义列表覆盖默认评判者角色

创建输出目录：`reason/{YYMMDD}-{HHMM}-{slug}/`

初始化状态：
```
incumbent = null   （还没有赢家 — 第一轮没有现任）
round = 0
consecutive_wins = 0
lineage = []
```

**输出：** `✓ 阶段 1：设置 — 任务已定义，[N] 位评判者，收敛=[K]，模式=[mode]`

## 阶段 2：生成-A — 第一个候选

### 第 1 轮（无现任）

作者-A **仅**接收任务。无先前候选，无历史记录。冷启动上下文。

**作者-A 提示模板：**

```
Task: {task_description}
Domain: {domain}

对这个任务产生高质量的回应。要全面、具体、论证有力。
不要保留 — 这是你最好的尝试。

约束条件：
- 除非真正不确定，否则不使用模糊表达（"也许"、"可能"、"视情况"）
- 每个主张必须有推理或证据支撑
- 如果是设计/架构任务：明确指定组件、接口和权衡
- 如果是论证/决策任务：清晰陈述立场，然后捍卫它
- 长度：与任务深度相匹配 — 不人为过长或过短
```

**第 2 轮及以后（存在现任）**

作者-A 接收当前现任（上一轮的赢家）。作者-A 的角色是在现任基础上**构建和改进**，而不是复制。

```
Task: {task_description}
Domain: {domain}
当前最佳候选（不要逐字复制 — 在其基础上构建）：

---
{incumbent_text}
---

你的角色：改进这个候选。找出其弱点（如有相关批评上下文）
并产生能解决这些弱点的版本。你可以重组、扩展、精简或重构。
不要简单地换个说法。产生一个真正更好的版本。
```

**输出：** `✓ 阶段 2：生成-A — 候选 A 已产生（[word_count] 词）`

## 阶段 3：批评者 — 对抗性攻击

批评者**仅**接收候选 A。不提供任务描述以防止任务锚定。无现任历史。冷启动上下文。

**上下文隔离不变量：** 批评者**不得**看到前几轮、作者-B 的输出或评判记录。仅限全新上下文。

**批评者提示模板：**

```
你是一个对抗性批评者。你的任务是无情地攻击以下候选。

候选：
---
{candidate_A}
---

规则：
1. 找出最少 3 个不同的弱点（越多越好）
2. 每个弱点必须是具体的 — 引用或指出你攻击的确切主张、章节或推理
3. 弱点必须实质性 — 不是风格上的吹毛求疵，除非风格损害了理解
4. 不要提供修复方案 — 只攻击。作者-B 的角色是回应你的批评
5. 按影响程度评级每个弱点：FATAL（使论点无效）、MAJOR（重大缺口）、MINOR（可改进）
6. 最后用一句话"判决"总结整体最薄弱的点

输出格式：
WEAKNESS-1 [FATAL|MAJOR|MINOR]: {具体主张或章节} — {批评}
WEAKNESS-2 [FATAL|MAJOR|MINOR]: ...
...
WEAKNESS-N [FATAL|MAJOR|MINOR]: ...
VERDICT: {一句话总结最关键的弱点}
```

**输出：** `✓ 阶段 3：批评者 — 发现 [N] 个弱点（[fatal]，[major]，[minor]）`

## 阶段 4：生成-B — 挑战者候选

作者-B 接收任务、候选 A 以及批评。作者-B 的角色是通过学习批评来产生**更好的**候选，而不被告知"正确答案"是什么。

**上下文隔离不变量：** 作者-B **不**看到之前的轮次。仅持有任务 + A + 批评的全新上下文。

**作者-B 提示模板：**

```
Task: {task_description}
Domain: {domain}

以下是对这个任务的前一次尝试：
---
候选 A：
{candidate_A}
---

以下是对候选 A 的对抗性批评：
---
批评：
{critique}
---

你的角色：产生一个更好的候选（候选 B），解决批评中的弱点，
同时保留候选 A 做得好的地方。

约束条件：
- 至少解决批评中的 FATAL 和 MAJOR 弱点
- 不要简单地修补 A — 在批评揭示了更深层问题的地方重新思考结构和推理
- 不要明确引用批评（"正如批评所指出的..."）— 自然地整合改进
- 不要逐字复制 A — 你的候选必须有实质性的不同
- 每个主张必须有推理或证据支撑
- 避免过度修正：如果一个 MINOR 弱点只是风格性的，不要因此重组整个回应
```

**输出：** `✓ 阶段 4：生成-B — 候选 B 已产生（[word_count] 词）`

## 阶段 5：综合-AB — 合成候选

综合者接收任务以及 A 和 B 两个候选。它产生第三个候选（AB），通过结合两者的最佳元素使其优于任何一个。

**本阶段在以下情况跳过：** `--mode debate` 或 `--no-synthesis` 标志。

**上下文隔离不变量：** 综合者**不得**看到批评或评判历史。仅接收任务 + A + B。

**综合者提示模板：**

```
Task: {task_description}
Domain: {domain}

你有两个关于这个任务的候选回应：
---
候选 A：
{candidate_A}
---
候选 B：
{candidate_B}
---

你的角色：产生候选 AB — 一个优于 A 和 B 两者的综合。

约束条件：
1. 找出 A 在哪些方面优于 B（具体优势）
2. 找出 B 在哪些方面优于 A（具体优势）
3. 结合最强的元素 — 不要将其平均成平庸之作
4. 通过推理哪个立场有更好支撑来解决直接矛盾
5. 结果必须连贯 — 不是拼凑。应该读起来像一个统一的回应
6. 不要发明 A 或 B 都不支持的新主张 — 只从现有内容综合
7. 不要对矛盾含糊其辞 — 选一个立场并捍卫它

以 2-3 句内部独白（用[方括号]括起来）解释你从每个候选取了什么，
然后产生完整的综合候选。
```

**输出：** `✓ 阶段 5：综合-AB — 候选 AB 已产生（[word_count] 词）`

## 阶段 6：评判小组 — 盲评

N 位评判者使用随机标签评估候选。评判者永远不知道哪个标签对应哪个候选。

### 标签随机化协议

在派发评判者之前：
1. 生成候选 ID 的随机排列：例如 `shuffle([A, B, AB])` → `[AB, A, B]`
2. 分配显示标签：`X = AB`、`Y = A`、`Z = B`（示例 — 每轮重新洗牌）
3. 评判者只看到 X、Y、Z — 永远看不到 A、B、AB
4. 标签映射仅内部存储在 `reason-lineage.jsonl` 中 — 评估期间永远不向评判者透露
5. **原因：** 防止评判者锚定于"综合版本总是更好" — 强制进行真正的比较评估

### 按模式确定评判者数量

| `--judges` | 派发评判者数 | 多数票阈值 |
|-----------|------------|-----------|
| 3（默认） | 3 | ≥2 票 |
| 5 | 5 | ≥3 票 |
| 7 | 7 | ≥4 票 |

在 `--mode debate`（无 AB）模式下：评判者仅评估 X 与 Y（随机标签下的 A 与 B）。

### 评判者提示模板

```
你是 {domain} 领域的专家评估者。

Task: {task_description}

以下是 {N} 个候选回应。标签是任意的 — 不要假设顺序意味着质量。
---
候选 X：
{candidate_X_text}

---
候选 Y：
{candidate_Y_text}

---
{if not debate mode}
候选 Z：
{candidate_Z_text}
{/if}
---

评估规则：
1. 你必须选出一个赢家。"平局"不可接受 — 若接近则强制排名
2. 评估标准：准确性/正确性、完整性、推理质量、实际适用性
3. 特定领域标准适用：{domain_criteria}
4. 你的推理必须引用候选中的具体文本（引用或指出）
5. 不要基于长度选择 — 越长不等于越好
6. 不要基于风格选择 — 实质内容获胜

输出格式：
WINNER: X | Y | Z
RUNNER-UP: X | Y | Z
REASONING: {2-4 句引用具体证据的陈述}
WINNING_STRENGTH: {赢家最强的单一元素}
RUNNER_UP_GAP: {阻止亚军获胜的具体差距}
```

### 领域标准注入

| 领域 | 标准 |
|------|------|
| `software` | 正确性、可行性、边缘情况覆盖、可维护性权衡 |
| `product` | 用户价值清晰度、可行性、优先级依据、指标 |
| `business` | ROI 推理、风险意识、利益相关者考量、可操作性 |
| `security` | 威胁覆盖、纵深防御、真实攻击场景有效性 |
| `research` | 假设清晰度、可证伪性、方法论可靠性、新颖性 |
| `content` | 清晰度、受众契合度、论点强度、事实准确性 |

### 计票

1. 将每位评判者的赢家票解码回 A/B/AB（使用标签映射）
2. 统计每个候选的票数
3. 多数获胜者成为 `round_winner`
4. 如果出现平局（仅在偶数 N 时可能 — 不建议偶数 N）：
   - 通过"亚军"第二选择票来决胜
   - 如果仍然平局：现任获胜（维持现状偏向 — 挑战者必须明确获胜）

### 推理汇总

收集每个候选的所有 `WINNING_STRENGTH` 和 `RUNNER_UP_GAP` 条目。用于：
- 下一轮作者-A 的上下文（赢家做得好的是什么？）
- 谱系文档
- 链接交接质量信号

**输出：** `✓ 阶段 6：评判小组 — 赢家：[A|B|AB]，票数 [N]-[M]-[K]，第 [R] 轮`

## 阶段 7：收敛检查

每轮评判后：

1. 更新 `consecutive_wins` 计数器：
   - 若 `round_winner` == `incumbent` → `consecutive_wins += 1`
   - 若 `round_winner` != `incumbent` → `consecutive_wins = 1`，更新 `incumbent = round_winner`

2. 按顺序检查停止条件：
   - **有界模式**（`--iterations N`）：若 `round >= N` → 停止
   - **收敛**（convergent 模式）：若 `consecutive_wins >= convergence_threshold` → 停止
   - **创意模式**：永不自动停止 — 仅在用户中断或 `--iterations N` 时停止
   - **最大振荡保护**：若现任更换了 5 次以上且没有连续获胜 → 停止并标记振荡

3. 若继续：以当前现任为基础，推进到阶段 2（生成-A）

### 收敛报告（停止时打印）

```
✓ 经过 [N] 轮后收敛
最终赢家：[A|B|AB]，第 [R] 轮，[consecutive_wins] 次连续获胜
评估的候选总数：[N*3，辩论模式下 N*2]
谱系：[每轮赢家的简要记录]
```

### 振荡检测

若赢家在没有连续获胜的情况下交替出现（例如轮次模式：A→B→A→B→A）：
- 5 次振荡后：`OSCILLATION WARNING` — 强制停止
- 在 overview.md 中记录：`⚠️ 收敛失败：检测到振荡。任务可能本质上模糊，或候选可能处于均等水平。`
- 在报告中呈现最后一轮的所有三个候选 — 作为"等效替代方案"展示

**输出：** `✓ 阶段 7：收敛 — [continuing|converged|oscillation_stop|bounded_stop]`

## 阶段 8：交接 — 输出文件和可选链接

### reason-lineage.jsonl

每轮追加一条记录（换行分隔的 JSON）：

```json
{
  "round": 1,
  "timestamp": "2026-03-31T14:22:00Z",
  "task_hash": "sha256_of_task_text",
  "candidate_A_words": 312,
  "candidate_B_words": 287,
  "candidate_AB_words": 298,
  "label_map": {"X": "AB", "Y": "A", "Z": "B"},
  "judge_votes": [
    {"judge": 1, "winner_label": "X", "winner_decoded": "AB", "runner_up": "Y"},
    {"judge": 2, "winner_label": "X", "winner_decoded": "AB", "runner_up": "Z"},
    {"judge": 3, "winner_label": "Y", "winner_decoded": "A", "runner_up": "X"}
  ],
  "round_winner": "AB",
  "vote_tally": {"A": 1, "B": 0, "AB": 2},
  "incumbent_before": "A",
  "incumbent_after": "AB",
  "consecutive_wins": 1,
  "critic_weaknesses": ["FATAL: no tradeoff analysis", "MAJOR: missing failure modes"],
  "winning_strength": "综合版本明确解决了可扩展性和一致性权衡",
  "runner_up_gap": "候选 A 缺乏具体的故障模式分析，尽管初始结构更强"
}
```

### handoff.json 结构

```json
{
  "version": "1.0",
  "tool": "reason",
  "generated_at": "2026-03-31T14:30:00Z",
  "task": "我们是否应该为订单管理系统使用事件溯源？",
  "domain": "software",
  "mode": "convergent",
  "summary": {
    "rounds_run": 6,
    "converged": true,
    "consecutive_wins": 3,
    "oscillation_detected": false,
    "final_winner": "AB",
    "reason_score": 187
  },
  "converged_candidate": {
    "text": "{赢家候选的完整文本}",
    "word_count": 312,
    "won_in_round": 6,
    "vote_margin": "3-0"
  },
  "lineage_path": "reason/{slug}/reason-lineage.jsonl",
  "critique_themes": [
    "缺少故障模式分析",
    "没有具体的回滚策略",
    "并发写入下的事件顺序假设"
  ],
  "quality_signals": {
    "critic_fatals_addressed": 3,
    "judge_consensus_final_round": 1.0,
    "quality_delta": 0.42
  }
}
```

### 链接转换

#### `--chain debug`

收敛候选（如果是技术性的：架构、设计、算法）成为 debug 循环的假设上下文。批评主题成为可疑区域。

```
/autoresearch:debug
Scope: {与任务领域相关的文件}
Symptom: 实现 {task} — 来自 reason 循环的权威设计
Context: {converged_candidate_text 截断至 500 字符}
Hypotheses:
  {critique_theme_1 如果可确定则映射到文件范围}
  {critique_theme_2}
```

#### `--chain plan`

收敛候选成为 autoresearch:plan 配置的基础。

```
/autoresearch:plan
Goal: {task_as_goal}
Context: 来自 {N} 轮对抗性精炼的推理设计：
{converged_candidate_text}
```

#### `--chain fix`

如果任务涉及现有代码或错误，收敛候选成为权威的修复目标描述。

```
/autoresearch:fix
Target: {task_description}
Scope: {与任务相关的文件 glob}
Fix-Rationale: {converged_candidate_text — 经过 N 轮后的权威方法}
```

#### `--chain security`

与安全关注点重叠的批评主题（威胁建模、认证、数据处理）作为安全审计焦点的种子。

```
/autoresearch:security
Scope: {与任务领域相关的文件}
Focus: 对抗性 reason 循环暴露的安全方面：
  {与安全相关的批评主题}
```

#### `--chain scenario`

收敛候选成为种子场景。批评主题成为要探索的明确维度。

```
/autoresearch:scenario
Scenario: {converged_candidate_text — 收敛的方案}
Domain: {domain}
Focus: {主要批评主题 — 例如"故障模式"、"并发"}
Depth: standard
```

#### `--chain predict`

收敛候选和谱系批评主题成为多角色群体分析的目标。

```
/autoresearch:predict
Scope: {与任务相关的文件 glob}
Goal: 验证并压力测试此设计：{converged_candidate_text 截断至 300 字符}
Depth: standard
```

#### `--chain ship`

收敛候选直接作为要发布的制品输入到 ship 工作流。

```
/autoresearch:ship
Target: {收敛候选作为内容制品或实现规范}
Type: {从领域自动检测}
```

#### `--chain learn`

完整的 reason 谱系（所有轮次、批评主题、候选演进）作为文档来源输入给 learn。

```
/autoresearch:learn
Mode: update
Context: 来自 {N} 轮的 Reason 谱系 — {task_description}
Source: reason/{slug}/reason-lineage.jsonl
```

### 多链接执行

`--chain scenario,debug,fix` 按顺序执行：
1. 收敛后写入 `handoff.json`
2. 用上方的链接转换启动 `scenario`
3. scenario 完成后，将 scenario 发现 + handoff.json 转换为 debug 上下文
4. debug 完成后，将 debug 发现转换为 fix 目标
5. 每个阶段的输出通过更新的 handoff.json 馈送给下一个

**实证优先规则：** 下游循环结果（debug、fix、security）**始终**覆盖 reason 共识。如果 debug 推翻了 reason 循环的设计结论，记录：`Reason 候选的主张 [X] 被实证 debug 循环推翻 — [证据]`。不要回退到 reason 共识。

## 输出文件

在 `reason/{YYMMDD}-{HHMM}-{slug}/` 下创建：

| 文件 | 描述 |
|------|------|
| `overview.md` | 执行摘要：任务、运行轮次、收敛结果、最终赢家、质量增量、振荡状态 |
| `lineage.md` | 人类可读的逐轮记录：谁赢了、票数统计、驱动变化的关键批评 |
| `candidates.md` | 最后一轮的完整候选 A、B、AB — 供人工审查 |
| `judge-transcripts.md` | 每轮的完整评判推理（已解码 — 评估后揭示标签） |
| `reason-results.tsv` | 每轮日志：轮次、赢家、票数、consecutive_wins、词数 |
| `reason-lineage.jsonl` | 机器可读的完整谱系（被 --chain 工具消费） |
| `handoff.json` | 链接交接结构 |

## 综合指标

```
reason_score = quality_delta * 30
             + rounds_survived * 5
             + judge_consensus_final_round * 20
             + critic_fatals_addressed * 15
             + (convergence_achieved ? 10 : 0)
             + (no_oscillation ? 5 : 0)

其中：
  quality_delta = (final_winner_word_count - A_round1_word_count) / A_round1_word_count
                  — 实质内容的标准化变化（不仅仅是长度）
                  — 上限为 1.0 以防止因填充内容而虚高
  judge_consensus_final_round = winning_votes / total_judges（0.0 到 1.0）
  critic_fatals_addressed = 在后续轮次中未再出现的 FATAL 弱点数量
```

越高 = 越彻底 + 收敛越果断。激励机制：相对初始候选的实质改进、果断的评判共识、批评响应性以及收敛优于振荡。

## 标志

| 标志 | 用途 | 示例 |
|------|------|------|
| `--iterations N` | 有界模式 — 恰好运行 N 轮 | `--iterations 10` |
| `--judges N` | 评判者数量（3-7，奇数优先） | `--judges 5` |
| `--convergence N` | 宣布收敛所需的连续获胜次数（2-5） | `--convergence 3` |
| `--mode <mode>` | convergent（默认）、creative、debate | `--mode creative` |
| `--domain <type>` | 评判者角色的领域 | `--domain software` |
| `--chain <targets>` | 链接到下游工具。逗号分隔支持多链接 | `--chain scenario,debug` |
| `--judge-personas <list>` | 覆盖默认评判者角色 | `--judge-personas "DBA,Frontend,PM"` |
| `--no-synthesis` | 跳过综合步骤（仅 A 与 B） | `--no-synthesis` |
| `--temperature low|high` | Low：强制果断获胜。High：允许更接近的票数 | `--temperature low` |

## 禁止事项 — 反模式

| 反模式 | 为什么会失败 |
|--------|------------|
| 让评判者看到候选标签（A/B/AB） | 评判者会偏向综合版本 — 随机化标签才是关键 |
| 将批评传递给综合者 | 综合者会产生稻草人式的修复，而不是真正的综合 — 只给它 A 和 B |
| 将先前的评判记录传递给作者-B | 作者-B 会锚定于评判者喜欢的内容，而不是修复批评弱点 |
| 使用偶数 N 的评判者 | 偶数评判者可能出现平局。优先选择 3、5、7 |
| 跳过收敛检查 | 没有收敛检测，创意模式会在简单任务上永远运行 |
| 相信 reason 循环优于实证测试 | 对抗性精炼产生更好的论点，不一定产生更好的代码 — 需要实证验证 |
| 设置 `--convergence 1` | 单次获胜不代表稳定的质量 — 使用 ≥2 |
| 未审查 candidates.md 就进行链接 | 链接交接质量取决于实际收敛文本 — 在信任下游之前先检查它 |
| 在 `--mode creative` 下不带 `--iterations` 运行无界模式 | 创意模式永不自动停止 — 除非有意运行到中断，否则始终搭配 `--iterations N` |
