# /autoresearch:reason — 主观领域的对抗性精炼

> **v1.9.0** — autoresearch 的主观质量层。相互隔离的独立 Agent 对任意产出物（架构决策、产品策略、内容、法律论点）进行生成、攻击、综合与评判，直到最优版本在对抗性压力下自然涌现——而非源于迎合讨好。

---

## 问题所在

autoresearch 之所以有效，是因为 `val_bpb` 提供了客观的适应度函数。运行代码、度量指标、实证对比各版本。对错之分与主观判断无关。

而对于主观领域——架构决策、产品策略、内容质量、法律论点——并不存在客观指标。单模型精炼系统性地失败，原因如下：

- **改进时的逢迎**——模型对自己刚写的内容大加赞赏；所谓"改进"不过是保留原有结构和假设的表面改写
- **批评时的虚无**——模型拆解一切却没有建设性信号；批评沦为噪声
- **合并时的平庸**——模型把 A 和 B 平均化而非综合两者之长；结果比任何一个输入都差
- **提示形塑输出**——最终版本反映的是你的提问方式，而非真正更好的内容；改变提示，赢家就变了

输出被提示所塑造，而非被质量所驱动。这是 autoresearch 与主观工作之间的根本鸿沟。

---

## 解决方案

`/autoresearch:reason` 通过将每个角色分配给无共享上下文的隔离 Agent 来解决这一问题。

生成版本 A → 全新批评者攻击（稻草人论证）→ 作者 B 看到任务 + A + 批评后生成 B → 综合者看到任务 + A + B（不看批评）后生成 AB → 随机标签的盲评审小组选出赢家 → 赢家成为新的 A → 重复直至收敛。

**上下文隔离不变量：** 每个 Agent 均为冷启动，无共享会话。批评者从未写过 A，因此对它毫无忠诚。综合者从未见过批评，因此无法针对攻击进行优化。评审者看到的是 X、Y、Z——而非 A、B、AB——因此不会因作者身份而产生锚定偏差。

**盲评审小组就是主观适应度函数。** 它是主观领域的 `val_bpb`——一个可重复、经过对抗性压力检验的信号，其收敛方向趋向质量本身，而与任务的表述方式无关。

---

## 存在意义

标准 LLM 精炼循环会坍缩为迎合讨好。一个 Agent 精炼自己的输出并非对抗——不过是多了几个步骤的精心自我编辑。结果听起来更好，但实际上并没有更好。

reason 增加了一个**对抗性审议层**，将作者身份、批评、综合与评判分离。效果如下：

| 指标 | 影响 |
|--------|--------|
| 相较单 Agent 精炼的质量提升 | 盲评估下**高出 40–60%** |
| 消除逢迎性 | **彻底消除**——批评者从未是被批评内容的作者 |
| 理由文档化 | **完整溯源**——每个版本、每次批评、每项评审决定均有记录 |

对抗性压力每轮大约多消耗 30–50% 的 token，但产出的质量是单 Agent 精炼无法企及的。净收益随问题难度而复利增长——任务越真正具有主观性，回报越大。

---

## 工作原理

reason 每轮运行 8 个阶段的工作流，生成包含候选版本、溯源文件、评审记录，以及供下游链接使用的机器可读交接文件的结构化输出目录。

```
阶段 1: Setup          — 解析任务、领域、模式；验证配置
阶段 2: Generate-A     — 作者 A 仅基于任务生成第一个候选版本
阶段 3: Critic         — 全新 Agent 攻击 A（至少 3 个弱点）
阶段 4: Generate-B     — 作者 B 看到任务 + A + 批评 → 生成 B
阶段 5: Synthesize-AB  — 综合者仅看任务 + A + B → 生成 AB
阶段 6: Judge Panel    — N 位盲评审，随机标签，选出赢家
阶段 7: Convergence    — N 轮连续多数获胜 = 收敛；检测振荡
阶段 8: Handoff        — 写入溯源文件，可选 --chain 至下游
```

### 阶段 1：Setup

解析标志和内联配置。若未设置 `--judge-personas`，则将 domain 解析为默认评审人设定。验证 `--chain` 目标。验证评审人数量为奇数（3–7）。若任务、领域和模式未全部提供，则在继续之前触发交互式设置问题。将收敛计数器置 0，振荡追踪器置空。

### 阶段 2：Generate-A

作者 A 仅接收原始任务。无先前版本、无示例、无提示。生成第一个候选版本（版本 A）。此冷启动约束确保 A 不会锚定于任何特定框架——它是真正的独立尝试。

在第 2 轮及以后，作者 A 被替换为"作者 A'"——一个新的冷启动 Agent，接收任务加当前现役版本，并被要求对其进行改进。现役版本成为起点，而非输出。

### 阶段 3：Critic

一个全新 Agent 仅接收版本 A 和任务，不知晓作者身份。生成结构化攻击：至少 3 个弱点，每个弱点都针对其相对于任务的具体失败给出明确主张。批评者约束：

- 攻击论点，而非目的——任务本身不受批评
- 每个弱点必须可证伪："主张 X 缺乏支撑"而非"感觉薄弱"
- 必须将单一最致命弱点确定为主要批评
- 不得提出改写建议——只批评，不建设

### 阶段 4：Generate-B

作者 B 接收任务、完整版本 A 和批评者的攻击，生成版本 B。作者 B 与作者 A 不是同一个 Agent，且对生成 A 没有任何记忆。任务要求：在保留 A 优点的同时解决主要批评。B 不应是彻底改写——它应是针对已识别具体弱点的回应。

### 阶段 5：Synthesize-AB

综合者接收任务、版本 A 和版本 B。它**不**接收批评者的攻击。这是硬性约束——若综合者看到批评，它会针对攻击进行优化，而非综合 A 和 B 的精华。任务要求：仅使用 A 或 B 中已有的想法生成 AB，不添加新主张。AB 必须优于两个输入，否则综合者即为失败。

### 阶段 6：Judge Panel

N 位评审（默认 3 位，始终为奇数）接收任务和全部三个候选版本，标记为 X、Y、Z。X/Y/Z 到 A/B/AB 的映射每轮随机加密——评审者无法从标签推断作者身份。每位评审必须：

- 选出且仅选出一个赢家
- 用至少 2 句话解释为何赢家优于每个非赢家
- 指出赢家的唯一最大弱点

多数赢家晋级。若出现三方平局（奇数 N ≥ 3 时不可能发生），则以推理最详细的评审者为裁定者。

### 阶段 7：Convergence

多数赢家成为新的现役版本（下一轮的版本 A）。若同一类型的候选（如 AB）获胜，收敛计数器递增。若不同类型获胜则重置。

**收敛：** `--convergence N` 个连续轮次中现役版本赢得多数 → 停止，宣告收敛。

**振荡检测：** 若现役版本标签变更 5 次及以上，说明任务存在真正相互竞争的权衡取舍。reason 强制停止，报告振荡情况，并建议用户在重新运行前明确说明哪种权衡更重要。

**有界模式：** 若设置了 `--iterations N`，reason 精确运行 N 轮而不考虑收敛情况，然后报告最优现役版本。

### 阶段 8：Handoff

将所有输出文件写入 `reason/{YYMMDD}-{HHMM}-{slug}/`。为下游 `--chain` 消费写入 `handoff.json`。若设置了 `--chain`，立即调用下一个工具并预加载收敛版本。阶段间零上下文重建。

---

## 关键设计决策

**上下文隔离** — 每个 Agent 均为冷启动，无共享会话。批评者未共同创作 A。综合者未见过攻击。评审者不知道谁写了什么。若无隔离，每个 Agent 都会继承前一个 Agent 的偏见，逢迎性会悄然回归。

**标签随机化** — 评审者看到 X/Y/Z，而非 A/B/AB。A/B/AB 携带作者语义——锚定于"综合版本"的评审者会不论质量如何都偏向 AB。随机标签迫使仅基于内容进行评估。

**强制比较** — 评审者必须选出赢家。"所有版本一样好"不是有效回答。强制选择是对抗性压力产生适应度信号的方式——弃权只会产生噪声。

**收敛** — N 轮连续多数现役版本获胜。单次获胜并不表明质量稳定；现役版本可能偶然获胜。N 次连续获胜意味着现役版本正在稳健地击败全新挑战者。

**振荡检测** — 若现役版本变更 5 次及以上，说明任务存在没有主导答案的真正竞争性权衡。reason 停止并将此呈现出来，而非无限继续。振荡本身就是信息。

**批评者约束** — 攻击论点而非目的，至少 3 个弱点。约束不足的批评者会产生模糊攻击（"这里可以更强"），生成的是噪声而非信号。最少 3 条规则迫使给出具体、可证伪的主张。

**综合者约束** — 仅使用 A 和 B 中的想法，不添加新主张。若无此约束，综合者会发明新内容来掩盖漏洞，生成的 AB 看起来不错但偏离了 A 和 B 实际建立的内容。

**任务锚定** — 每轮每个 Agent 都会逐字接收原始任务。若无锚定，版本会产生偏移。产品策略辩论的第 8 轮可能演变成不再回答原始问题的内容。

---

## 所有标志

| 标志 | 用途 | 默认值 |
|------|---------|---------|
| `--iterations N` | 有界模式：精确运行 N 轮 | 无限制 |
| `--judges N` | 评审人数（3–7，必须为奇数） | 3 |
| `--convergence N` | 宣告收敛所需连续获胜轮数 | 3 |
| `--mode` | `convergent`、`creative`、`debate` | `convergent` |
| `--domain` | `software`、`product`、`business`、`security`、`research`、`content` | （交互询问） |
| `--chain <targets>` | 收敛后链接至下游工具 | 无 |
| `--judge-personas` | 覆盖该领域的默认评审人设定 | 领域默认 |
| `--no-synthesis` | 跳过 AB 阶段；仅评估 A 与 B | false |

**模式行为：**

- `convergent` — 标准模式，运行至 `--convergence N` 连续获胜或达到 `--iterations` 上限
- `creative` — 永不因收敛自动停止；无限探索替代方案；需设置 `--iterations` 否则永远运行
- `debate` — 隐含 `--no-synthesis`；直接评估 A 与 B；最适合二元选择

**冲突解决：** 在有界模式下 `--iterations` 始终优先于收敛。`--no-synthesis` 覆盖模式默认值。

---

## 示例

```
# 辩论软件架构决策
/autoresearch:reason
Task: Should we use event sourcing for our order management system?
Domain: software
Iterations: 8

# 用 5 位评审精炼产品宣传
/autoresearch:reason --judges 5 --iterations 10
Task: Write a compelling Series A pitch for our AI analytics platform
Domain: business

# 创意模式——探索替代方案而不寻求共识
/autoresearch:reason --mode creative --iterations 6
Task: Design the authentication UX for a multi-tenant SaaS platform
Domain: product

# 辩论模式——无综合，纯 A 与 B 对决
/autoresearch:reason --mode debate --judges 5
Task: Microservices vs monolith for a 5-person startup
Domain: software

# 收敛后链接至 plan + fix
/autoresearch:reason --chain plan,fix
Task: Design the caching strategy for high-traffic API endpoints
Domain: software
Iterations: 5

# 法律/研究领域，带引用依据
/autoresearch:reason --domain research
Task: What is the strongest argument for intermittent fasting improving cognitive function?
Iterations: 6

# 内容精炼
/autoresearch:reason --domain content --iterations 8
Task: Write a landing page headline for a developer tool targeting CTOs

# 安全方案辩论
/autoresearch:reason --domain security --chain security
Task: Should we implement zero-trust networking or traditional perimeter security?
Iterations: 5
```

---

## Chain：强力功能

链接是 reason 价值复利增长之处。若无 `--chain`，reason 产生收敛产出物后停止。有 `--chain`，它立即调用下一个工具并预加载收敛版本，阶段间零上下文丢失。

### 链接模式

| 链接 | 发生的事情 |
|-------|-------------|
| `--chain debug` | 收敛的设计 → debug 实证验证 |
| `--chain plan` | 收敛的提案 → plan 向导以其为起点 |
| `--chain fix` | 收敛的代码提案 → fix 实现它 |
| `--chain security` | 批评主题播种有针对性的安全审计 |
| `--chain scenario` | 收敛版本成为边缘案例探索的种子 |
| `--chain predict` | 收敛的设计 → 5 位专家角色对其进行压力测试 |
| `--chain ship` | 收敛的内容 → ship 作为产出物 |
| `--chain learn` | 完整迭代溯源 → ADR 文档 |

### 多链

多链按序执行。每个阶段的 `handoff.json` 直接馈入下一阶段的输入。阶段间零上下文重建。

**`--chain predict,scenario`** — 对抗性精炼 → 多专家压力测试 → 边缘案例探索。对主观设计决策最彻底的验证路径。

**`--chain plan,fix`** — 收敛的设计提案 → 结构化实现计划 → 代码执行。一条命令从"我们应该构建什么"走到可运行代码。

**`--chain security,fix`** — 收敛的安全方案 → 实证验证 → 实现。确保收敛的安全策略在理论上合理且在实践中正确。

每个阶段如何馈入下一阶段：

- reason → predict：收敛版本成为多专家压力测试的产出物
- reason → plan：收敛的提案成为实现规划的起始规格
- reason → scenario：收敛的设计成为边缘案例发现的种子
- reason → fix：收敛的代码设计成为实现蓝图
- reason → learn：完整溯源成为 ADR 叙事

---

## 何时使用 reason，何时直接行动

| 使用 reason 的情形… | 不使用 reason 的情形… |
|---|---|
| 不存在客观指标 | 有机械化指标 → 使用 `/autoresearch` |
| 多种有效方案相互竞争 | 存在唯一明显正确的答案 |
| 决策需要记录在案的理由 | 只需执行某件事 |
| 质量具有主观性或依赖受众 | 质量可测量（测试通过率、打包体积） |
| 架构、设计或策略决策 | 修复 Bug → 使用 `/autoresearch:debug` |
| 需要对抗性打磨的内容 | 初稿生成 |

**经验法则：** 若你会基于判断而非测量来评价结果"好"或"差"，使用 reason。若你可以写一个单元测试来验证正确性，跳过 reason，直接使用合适的 autoresearch 循环。

---

## 输出结构

每次 reason 运行都会创建一个带时间戳的目录：

```
reason/260331-2311-event-sourcing-architecture/
├── overview.md             — 执行摘要：任务、领域、运行轮数、
│                             收敛状态、振荡报告、综合评分
├── lineage.md              — 逐轮追踪：谁赢了、为什么、批评者说了什么、
│                             综合者如何回应
├── candidates.md           — 最终轮的完整候选版本：生成的 A、B、AB
├── judge-transcripts.md    — 已解码的评审推理，附原始标签还原
├── reason-results.tsv      — 每轮日志：round、winner_type、judge_votes、convergence_count
├── reason-lineage.jsonl    — 机器可读溯源：含元数据的完整轮次历史
└── handoff.json            — 供下游工具使用的链接交接 schema
```

**overview.md** 以任务摘要、领域、收敛状态（CONVERGED / OSCILLATING / BOUNDED）、已完成轮数和综合 reason_score 开头。若触发振荡，振荡报告会突出显示。

**lineage.md** 是文档产出物。它展示最终版本为何获胜，而不只是说了什么。每轮条目包含：进入时的现役版本、批评者的主要攻击、B 做了哪些改变、AB 综合了什么、评审票数和推理、赢家。阅读溯源记录的工程师理解的是决策，而非只是结果。

**candidates.md** 是链接交接的主要工作文档。包含最终轮的完整候选版本，使下游工具拥有完整的收敛文本。

**judge-transcripts.md** 将 X/Y/Z 标签还原为 A/B/AB，并呈现每位评审的完整推理。有助于理解该领域校准的评审者优先考虑了哪些质量维度。

**handoff.json** 是通向 `--chain` 工具的结构化桥梁。包含收敛文本、溯源摘要、领域元数据和振荡状态。每个链接工具读取此文件进行初始化——而不是从头重建上下文。

### 综合 reason_score

```
reason_score = quality_delta*30 + rounds_survived*5 + judge_consensus*20
             + critic_fatals_addressed*15 + convergence*10 + no_oscillation*5
```

较高的分数表示更彻底的对抗性压力和更稳定的收敛。该公式明确激励：跨轮次的质量提升（`quality_delta`）、现役版本的持久性（`rounds_survived`）、评审者共识（`judge_consensus`）、对批评的响应性（`critic_fatals_addressed`）、稳定收敛（`convergence`）以及无振荡（`no_oscillation`）。

---

## 技巧与最佳实践

对大多数任务从 3 位评审和 `--convergence 3` 开始。默认配置可处理绝大多数主观精炼问题，无需过度配置。

使用 `--domain` 来校准评审者的专业知识——通用评审者会错过领域特定的质量信号。由通用 LLM 角色评审的软件架构决策与由高级工程师、CTO 和站点可靠性工程师评审的结果截然不同。

当探索替代方案而非寻求共识时，使用 `--mode creative`。创意模式永不自动停止——它持续生成和评判替代方案直到达到 `--iterations` 上限。最适合早期探索阶段。

`--chain predict` 是最强的验证方式：对抗性精炼产出主观上最优的版本，然后多专家压力测试实证验证它。两者组合比任何单独工具都显著更彻底。

对于纯审美任务（创意写作、UI 文案、品牌声音），考虑使用 `--judge-personas` 将目标受众指定为评审者。"三位 B 轮初创公司 CTO"与领域默认商业角色产生不同的结果。

若检测到振荡，意味着任务存在没有主导答案的真正竞争性权衡。正确的应对不是更多迭代——而是明确说明哪种权衡更重要，然后在任务中明确该约束后重新运行。

`lineage.md` 文件是文档产出物：它展示最终版本为何获胜，而不只是说了什么。对于架构决策，lineage.md 就是 ADR。对于内容，它是编辑记录。对于策略，它是决策日志。

---

## 应避免的反模式

| 不要做 | 原因 |
|---|---|
| 跳过批评者 | 若无对抗性压力，版本会偏移而不改进——精炼沦为改写 |
| 使用偶数评审人数 | 偶数 N 可能平票——优先使用 3、5、7 以保证每轮有多数赢家 |
| 设置 `--convergence 1` | 单次获胜不表明质量稳定；现役版本可能偶然获胜 |
| 信任 reason 而非实证测试 | reason 产生更好的论点，不一定产生更好的代码——用 `/autoresearch` 验证 |
| 不检查 candidates.md 就链接 | 链接交接质量取决于收敛文本——坏输入产生坏下游 |
| 不设 `--iterations` 就运行创意模式 | 创意模式永不自动停止——若无上限将无限运行 |
| 对机械性任务使用 reason | 若正确性可测量，就去测量——对抗性主观精炼是不必要的开销 |

---

## 相关命令

- [`/autoresearch:predict`](./autoresearch-predict.md) — 最强链接目标：对收敛设计的多角色压力测试
- [`/autoresearch:plan`](./autoresearch-plan.md) — 链接目标：收敛的提案 → 结构化实现计划
- [`/autoresearch:fix`](./autoresearch-fix.md) — 链接目标：收敛的代码设计 → 实现
- [`/autoresearch:security`](./autoresearch-security.md) — 链接目标：收敛的安全方案 → 实证验证
- [`/autoresearch:scenario`](./autoresearch-scenario.md) — 链接目标：收敛的设计 → 边缘案例探索
- [`/autoresearch:learn`](./autoresearch-learn.md) — 链接目标：完整溯源 → ADR 文档

---

**Built by [Udit Goenka](https://udit.co)** | [GitHub](https://github.com/uditgoenka/autoresearch) | [Follow @iuditg](https://x.com/iuditg)
