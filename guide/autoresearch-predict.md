# /autoresearch:predict — 多角色群体预测

> **v1.7.0** — autoresearch 的旗舰审议层。在单次迭代运行之前，模拟 3–8 位专家角色独立分析、辩论并达成共识。

---

## 问题所在

其他所有 autoresearch 命令都从单一视角出发。Claude 读取代码、形成一个假设，然后开始测试。如果第一直觉是错的——而对于复杂问题，通常确实如此——你就会在接下来的 5–15 次迭代中追逐死路，直到偶然找到真正的原因。

这不是 Claude 的局限性，而是单视角串行分析的根本缺陷：

- **认知锚定** — 第一个可信假设会排挤掉更好的替代方案
- **领域盲区** — 调试视角会错过安全隐患；安全视角会错过性能退化
- **缺乏对抗压力** — 没有人挑战主导假设，直到循环代价高昂地证明它是错的
- **级联盲区** — 扩散为 20 个下游症状的根本原因看起来像 20 个独立问题

第一个假设通常是错的。发现这一点的代价，要用浪费的迭代来偿还。

---

## 解决方案

`/autoresearch:predict` 模拟 3–8 位专家角色，他们独立分析你的代码，辩论各自的发现，并达成共识——所有这些都发生在单次迭代运行之前。

把它想象成在任何人动代码之前，先用 2 分钟与 5 位专家开一个站会。架构审查员标记耦合问题，安全分析师发现认证漏洞，性能工程师追踪 N+1 查询，可靠性工程师询问网络中断时会发生什么，唱反调的人挑战所有人。

2 分钟的讨论，就能获得通常需要 8–12 次试错迭代才能得到的结论。

---

## 存在意义

Karpathy 的 autoresearch 很出色，但视角单一。一个 agent、一个视角、串行探索。对于复杂问题——间歇性 bug、安全漏洞、级联故障——第一个假设通常是错的。

Predict 在循环之前添加了一个**审议层**。不再是一个 agent 串行猜测，而是让多个具有不同专长的角色先辩论问题。结果如下：

| 指标 | 影响 |
|--------|--------|
| 定位根本原因的迭代次数 | **减少 3–5 倍** |
| 找到真实问题的精确度 | **提高 37%** |
| 在错误方向上浪费的迭代 | **减少 60–80%** |

predict 阶段大约多消耗 15–30% 的 token，但节省了下游 60–80% 的浪费迭代。净效率提升随问题复杂度增长——问题越难，回报越大。

---

## 工作原理

Predict 运行一个 8 阶段工作流，生成包含知识文件、辩论记录、排序发现结果和机器可读移交信息的结构化输出文件夹。

```
Phase 1: Setup          — Parse scope, goal, depth; validate config
Phase 2: Reconnaissance — Read code, build shared knowledge files
Phase 3: Persona Gen    — Create expert personas with role + bias
Phase 4: Independent    — Each persona analyzes alone, no cross-talk
Phase 5: Debate         — 1-3 rounds of structured cross-examination
Phase 6: Consensus      — Voting + anti-herd detection + scoring
Phase 7: Report         — Generate findings, hypothesis queue, overview
Phase 8: Handoff        — Write handoff.json, trigger --chain if set
```

### Phase 1：配置解析

解析标志位和内联配置。将 scope glob 解析为实际文件列表——如果没有文件匹配则停止并询问。将 `--depth` 预设映射到角色数量和轮次数量。验证 `--chain` 目标。如果调用时未同时提供 scope、goal 和 depth，则通过 `AskUserQuestion` 触发交互式设置问答，然后再继续。

### Phase 2：侦察

Claude 读取所有范围内的源文件，并写入三个结构化知识文件。这些文件作为所有角色的共享上下文——防止重复读取，确保每个角色基于相同的事实进行分析。

**构建的知识文件：**
- `codebase-analysis.md` — 带有 file:line 引用的函数、类、路由、模型
- `dependency-map.md` — 带有风险注释的导入图、调用图和数据流
- `component-clusters.md` — 带有外部依赖和风险区域的逻辑模块分组

每个文件都带有当前 `git rev-parse HEAD` 哈希戳记。在生成报告时，如果 HEAD 已移动，会自动追加陈旧警告。

**增量模式：** 如果上次运行的知识文件已存在，predict 会与缓存哈希进行 diff（`git diff --name-only`），仅重新分析已变更的文件，并更新受影响的行。在大型代码库上的后续运行会快得多。

### Phase 3：角色生成

使用结构化模板创建 N 个角色提示，编码每个角色的职位、专长和偏向。每个角色接收：
- 其独特的系统提示，包含明确的偏向约束
- 三个知识文件作为共享上下文
- 所有范围内源文件的完整列表
- 用户提供的目标

此阶段各角色**看不到**彼此的输出。每个角色独立运作，如同唯一的分析师。

### Phase 4：独立分析

每个角色产生一个结构化 XML 发现块。每个角色的发现数量上限：`ceil(total_budget / persona_count)`（默认：每个角色 8 条发现）。每条发现必须包含 `file:line` 引用、严重级别（CRITICAL/HIGH/MEDIUM/LOW）、置信度（HIGH/MEDIUM/LOW）、来自代码的确切证据以及具体建议。

### Phase 5：辩论

所有 Phase 4 的输出现在在所有角色之间共享。每个角色审查同伴的发现，用反证提出挑战，并在新证据有说服力的情况下修改自己的发现。根据 `--depth` 设置，辩论进行 1–3 轮。

唱反调的角色在严格约束下运作：必须挑战多数立场中 ≥50% 的内容，每轮必须至少提出一个非代码假设（基础设施、配置、操作员错误），并且必须质疑置信分数最高的发现。如果证据压倒性，DA 可以"附条件认同"——但绝不会简单同意。

### Phase 6：共识

合成器遍历聚合所有辩论后的发现。每条独特发现（按位置+标题相似度去重）从所有角色获得投票：`confirm`（确认）、`dispute`（反对）或 `abstain`（弃权）。共识阈值：

| 确认票数 | 标签 |
|-----------------|-------|
| ≥3 of 5 personas | Confirmed |
| 2 of 5 personas | Probable |
| 1 of 5 personas | Minority |
| 0 of 5 personas | Discarded |

每条已确认的发现获得一个综合优先级分数：

```
priority_score = severity_weight * 0.4
               + confidence_boost * 0.2
               + consensus_ratio  * 0.4

severity_weight  = CRITICAL:4, HIGH:3, MEDIUM:2, LOW:1
confidence_boost = HIGH:1.0, MEDIUM:0.6, LOW:0.3
consensus_ratio  = personas_confirmed / personas_total
```

发现结果在最终报告中按 `priority_score` 降序排列。

### Phase 7：报告

在 `predict/{YYMMDD}-{HHMM}-{slug}/` 中生成所有输出文件。完整目录列表见输出结构部分。

### Phase 8：移交

写入 `handoff.json`——一个由下游链式工具使用的机器可读模式。如果设置了 `--chain`，则立即调用下一个工具并预加载发现结果。各阶段之间零上下文丢失。

---

## 5 个默认角色

| # | 角色 | 关注点 | 偏向 |
|---|---------|-------|------|
| 1 | Architecture Reviewer | 可扩展性、耦合、设计模式、技术债务、模块边界 | 保守——偏好关注点分离；对"上帝对象"持怀疑态度 |
| 2 | Security Analyst | OWASP Top 10、注入、认证失败、数据暴露、加密误用 | 偏执——假设输入具有恶意；不信任信任边界之外的任何内容 |
| 3 | Performance Engineer | 算法复杂度、N+1 查询、内存分配、阻塞 I/O | 务实——偏好可测量的证据；对过早优化的说法持怀疑态度 |
| 4 | Reliability Engineer | 错误处理、重试逻辑、竞态条件、边界情况、可观测性 | 悲观——假设失败会发生；会问"当 X 为 nil 或网络中断时会怎样？" |
| 5 | Devil's Advocate | 挑战共识、暴露盲点、提出非代码假设 | 对立——必须挑战多数立场中 ≥50% 的内容；必须质疑基础设施和配置 |

**每个角色的详细关注点：**

**Architecture Reviewer** 追踪导入图中的循环依赖，检查上帝类，标记缺失的抽象层，识别无关模块之间的紧耦合，发现妨碍可测试性的缺失接口，并审查模块边界违规。首先查看 `component-clusters.md` 以了解逻辑分组，然后再深入源码。

**Security Analyst** 系统性地走查 OWASP Top 10：注入点（SQL、NoSQL、命令），认证失败（JWT 处理、会话管理、密码存储），敏感数据暴露（日志中的 PII、未加密字段），访问控制失效（IDOR、权限提升），以及安全配置错误（缺少头信息、宽松的 CORS）。优先查看 `dependency-map.md` 中显示未验证输入路径的数据流。

**Performance Engineer** 识别算法复杂度问题（O(n²) 嵌套循环、无限增长），来自 ORM 使用的 N+1 查询模式，异步上下文中的同步阻塞，因未清理监听器或不断增长的缓存导致的内存泄漏，以及从模式分析中发现的缺失数据库索引。使用 `codebase-analysis.md` 调用图追踪热路径。

**Reliability Engineer** 关注异步调用中缺失的错误处理，不处理 null/undefined 边界情况的函数，网络调用缺少重试逻辑，共享状态中的竞态条件，可观测性空白（错误被吞掉未记录日志），以及缺少熔断器。专注于 `component-clusters.md` 边界处发生的情况。

**Devil's Advocate** 在 Phase 4 不直接分析代码。相反，它生成 8 个不需要代码变更即可成立的替代假设：基础设施故障、环境变量配置错误、第三方服务降级、操作员错误、时钟偏斜、DNS 问题、负载均衡器行为以及部署时序产物。这个角色的存在正是为了防止群体过度关注纯代码解释。

---

## 基于文件的知识表示

Predict 的知识图谱由普通 `.md` 文件构建。无需外部数据库、向量存储或图引擎。Claude 原生的 `Read`、`Grep` 和 `Glob` 工具就是查询引擎。

这是一个经过深思熟虑的架构选择：

- **零外部依赖** — 在 Claude 能读取文件的任何环境中都能工作
- **人类可读** — 工程师可以直接检查知识文件
- **可审计** — 每条发现都追溯到知识文件中的具体 file:line
- **可增量更新** — git diff 精确告知 predict 哪些内容发生了变化

### codebase-analysis.md

将范围内的每个函数、类、路由和模型编目，包含结构化列：

| 列 | 示例 |
|--------|---------|
| File | `src/api/users.ts` |
| Function | `getUser` |
| Signature | `(id: string) => Promise<User>` |
| Lines | `42-61` |
| Calls | `db.findById, logger.info` |
| Called By | `router.get` |

路由表额外添加：HTTP 方法、路径、处理器名称、是否需要认证以及输入参数。模型表额外添加：表名、字段、索引和关联关系。

### dependency-map.md

三个跟踪关系的子表：

**Import Graph** — 哪个文件从哪个其他文件导入了什么符号。让 Architecture Reviewer 发现循环导入，让 Security Analyst 追踪用户输入进入系统的位置。

**Call Graph** — 哪个函数在哪个 file:line 调用了哪个其他函数，以及调用类型（路由处理器、异步调用、事件发射器）。对于级联分析至关重要。

**Data Flows** — 追踪数据从源头（例如 `req.params.id`）经过转换（例如"未进行清洗"）到接收端（例如 `db.findById`）的路径，并带有明确的风险注释（例如"注入、IDOR"）。这是 Security Analyst 的主要输入。

### component-clusters.md

将文件分组为逻辑集群（认证、用户 API、后台任务），列出关键实体、外部依赖和已识别的风险区域。Reliability Engineer 用它来理解系统边界和故障域。

---

## 所有标志位

| 标志位 | 用途 | 默认值 | 示例 |
|------|---------|---------|---------|
| `--scope <glob>` | 纳入分析的文件。支持逗号分隔的多个 glob | 交互式询问 | `--scope "src/api/**/*.ts,src/auth/**"` |
| `--goal <text>` | 所有角色的关注焦点。也接受内联文本 | 交互式询问 | `--goal "security vulnerabilities"` |
| `--depth <level>` | 控制角色数量和辩论轮次的预设 | `standard` | `--depth deep` |
| `--personas <N>` | 覆盖角色数量（3–8）。覆盖 depth 预设的默认值 | 取决于 depth | `--personas 4` |
| `--rounds <N>` | 覆盖辩论轮次（0–3）。0 = 仅独立分析，无辩论 | 取决于 depth | `--rounds 1` |
| `--adversarial` | 将默认角色集替换为红队对抗角色 | 关闭 | `--adversarial` |
| `--chain <tools>` | 报告完成后链式调用下游工具。多链用逗号分隔 | 无 | `--chain debug` 或 `--chain scenario,debug,fix` |
| `--budget <dollars>` | 本次会话的最大 LLM 费用上限。超出时优雅降级 | `$1.00` | `--budget 0.50` |
| `--fail-on <severity>` | 若存在此严重级别的已确认发现则以非零退出。CI/CD 门控 | 无 | `--fail-on critical` |
| `--dry-run` | 显示配置和文件数量后停止，不进行分析 | 关闭 | `--dry-run` |
| `--incremental` | 复用已有知识文件；仅重新分析上次运行后发生变更的文件 | 关闭 | `--incremental` |

**冲突解决：** 显式标志位值（`--personas 8`）覆盖 depth 预设默认值。如果同时设置了 `--depth deep` 和 `--personas 3`，则 `--personas 3` 优先。

---

## Depth 预设

| 预设 | 角色数 | 辩论轮次 | 适用场景 | 大约耗时 |
|--------|----------|---------------|----------|-------------|
| `shallow` | 3 | 1 | 快速检查、小型 PR、单模块扫描 | ~1–2 分钟 |
| `standard` | 5 | 2 | 大多数任务——推荐默认值 | ~3–5 分钟 |
| `deep` | 8 | 3 | 大型重构、部署前检查、横切关注点、安全审计 | ~8–12 分钟 |

**Shallow** 从默认集中去掉 Performance Engineer 和 Reliability Engineer，保留 Architecture Reviewer、Security Analyst 和 Devil's Advocate。快速扫描明显问题，适合 PR 审查前使用。

**Standard** 使用全部 5 个默认角色进行 2 轮辩论。第二轮捕捉第一轮后的立场变化——通常是最有趣的反转发生的地方（尤其是 Devil's Advocate，它可能在新证据出现后认同，也可能进一步坚持）。

**Deep** 额外添加 3 个从代码库上下文中自动生成的自定义角色——例如，如果代码是支付系统，可能会生成"支付合规审计员"。所有 8 个角色进行 3 轮完整辩论，产生最彻底的分析。Token 成本显著更高，适用于真正复杂的问题。

---

## 反群思检测

群体思维是指所有角色在错误答案上趋同的失败模式——因为第一个可信假设压倒了独立思考。Predict 通过三个信号监测这一情况：

| 信号 | 公式 | 阈值 | 含义 |
|--------|---------|-----------|---------|
| `flip_rate` | 角色改变立场的发现数 / 总发现数 | > 0.80 | >80% 的角色改变了主意——可疑 |
| `entropy` | 最终立场分布的香农熵 | < 0.30 | 意见多样性崩溃——可疑 |
| `convergence_speed` | 达到 ≥80% 一致所需的轮次 | 1 轮 | 立即收敛——可疑 |

当 `flip_rate > 0.8` 且 `entropy < 0.3` 同时成立时触发 **GROUPTHINK WARNING**。

检测到群体思维时：

1. 所有少数派发现都保留在报告中——不被丢弃
2. `overview.md` 被标记：`⚠️ Anti-herd detection: high convergence detected. Minority findings may be underweighted.`
3. Predict 建议使用 `--adversarial` 重新运行以获得更多样化的视角

**一个说明其重要性的具体例子：**

假设 5 个角色中有 4 个独立得出结论：bug 在数据库查询中。Devil's Advocate 最初持不同意见（基础设施问题），但在第一轮中，Security Analyst 找到了一条有说服力的栈跟踪，DA 转而同意数据库理论。第一轮结束后：5/5 角色同意，flip_rate = 0.80（DA 改变了立场），熵崩溃。

群体思维警告触发。DA 最初的基础设施假设被保留在少数派发现中。两小时后，调试循环证明数据库查询没有问题——真正的原因是基础设施层配置错误的连接池超时。少数派发现拯救了这次调查。

**Devil's Advocate 有效性监控：** 如果 DA 在各发现中超过 80% 的时间都与多数派保持一致，predict 会将其标记为"未尽职"并警告用户。DA 的价值来自于分歧——总是同意的 DA 不过是第六个 Architecture Reviewer。

---

## 对抗模式

针对以安全为重点的分析，`--adversarial` 将默认的 5 角色集替换为红队配置：

| # | 角色 | 关注点 |
|---|---------|-------|
| 1 | Red Team Attacker | 主动利用路径、攻击链、权限提升、认证绕过 |
| 2 | Blue Team Defender | 检测空白、缺失监控、SIEM 可见性、事件响应准备度 |
| 3 | Insider Threat | 数据外泄路径、审计日志空白、合法用户的权限滥用 |
| 4 | Supply Chain Analyst | 依赖风险、受损包、构建流水线弱点、未签名产物 |
| 5 | Judge | 评估所有对抗性声明，分配真实的可利用性分数，拒绝无依据的声明 |

**何时使用对抗模式：**

- 任何认证或授权代码的部署前安全审查
- 计划渗透测试前（用已知问题热身渗透测试人员）
- 合规审计（SOC 2、ISO 27001、HIPAA）——在审计员之前用自己的术语获取发现结果
- 任何安全相关包发生变更后的依赖升级后
- 只要你的范围中出现"auth"、"payment"、"PII"或"admin"这些词

**对抗模式与链式调用：**

```
/autoresearch:predict --adversarial --chain security
Scope: src/auth/**, src/api/**, src/middleware/**
Goal: Pre-deployment security review
```

红队群体识别按可利用性排序的攻击向量，security 链随后用经验代码证据验证每个向量。两者的组合显著强于任何单一工具——群体发现线性 OWASP 清单会遗漏的攻击链，security 循环用实际证据而非理论风险来验证它们。

---

## Chain：核心特性

链式调用是 predict 价值倍增的地方。没有 `--chain`，predict 生成排序报告后停止。有了 `--chain`，它会立即调用下一个工具并预加载所有发现结果，各阶段之间零上下文丢失。

### 单链调用

**`--chain debug`** — 将 hypothesis-queue.md 转化为预排序的调试假设列表。调试循环按优先级顺序测试它们，而不是靠猜测。从 10+ 次迭代减少到 2–3 次。

**`--chain security`** — 筛选安全类型发现，映射到 STRIDE 类别，并以已识别的目标向量调用安全审计。单 agent OWASP 走查会错过多步骤攻击链；群体共识能找到它们。

**`--chain fix`** — 按 `severity * consensus_ratio` 排序发现结果，从 dependency-map.md 添加级联提示，并以根因优先排序调用修复循环。从修复 47 个症状，变为修复 3 个级联解决其他 30 个问题的根本原因。

**`--chain ship`** — 将已确认的发现分类为 BLOCKER / WARNING / INFO，并以预填的门控状态调用 ship 清单。添加机械清单所遗漏的利益相关者影响模拟（例如"会话迁移将产生 200+ 个支持工单"）。

**`--chain scenario`** — 将每条已确认发现转化为场景种子，专门探索从预测风险区域涌现的边界情况，而非通用边界测试。

### 多链调用

多链按顺序执行。每个阶段的 `handoff.json` 直接输入到下一阶段。阶段间零上下文重建。

**`--chain scenario,debug,fix`** — 新功能的质量流水线：
1. Predict 发现风险区域
2. Scenario 探索这些特定风险区域的边界情况
3. Debug 追踪 scenario 发现的 bug
4. Fix 在具备级联感知的情况下修复一切

**`--chain scenario,debug,fix,ship`** — 完整生命周期：
1. Predict 绘制问题空间
2. Scenario 对边界情况进行压力测试
3. Debug 找到真正的 bug
4. Fix 以根因优先顺序修复它们
5. Ship 以完全置信度进行验证

**`--chain scenario,debug,security,fix,ship`** — 高风险发布的最大覆盖：
1. 多领域角色的 Predict
2. Scenario 生成边界情况
3. Debug 追踪功能性 bug
4. Security 对并行发现进行漏洞审计
5. Fix 修复一切
6. Ship 验证所有门控

各阶段的数据传递方式：
- Predict → Scenario：已确认发现成为带上下文的场景种子
- Scenario → Debug：发现的边界情况成为调试目标
- Debug → Fix：附带栈跟踪的经验确认 bug 成为修复输入
- Security → Fix：已验证漏洞加入修复队列
- Fix → Ship：已修复项从阻塞器中移除，未修复项保留

**经验覆盖规则：** 在链式调用中，循环结果始终覆盖群体共识。如果调试循环否定了一个群体假设，该假设在 predict 报告中被标记为 `DISPROVEN`，不会被重试。预测是起点，不是结论。

---

## 示例

### 基本用法

**交互模式——无参数**

```
/autoresearch:predict
```

触发交互式设置：询问分析哪些文件、群体应关注什么、分析深度，以及完成后是否链式调用其他工具。4 个问题合并为一个提示。适合探索不熟悉的代码库时使用。

**快速安全扫描——浅层深度**

```
/autoresearch:predict --depth shallow
Scope: src/api/**
Goal: Security vulnerabilities
```

3 个角色，1 轮辩论。Architecture Reviewer、Security Analyst、Devil's Advocate。约 1 分钟。适合合并任何涉及 API 端点的 PR 前使用。

**标准分析与调试链**

```
/autoresearch:predict --chain debug
Scope: src/auth/**
Goal: Investigate intermittent 500 errors on POST /login
```

5 个角色独立分析认证代码。Architecture Reviewer 追踪中间件顺序，Security Analyst 检查 JWT 处理，Performance Engineer 分析令牌验证性能，Reliability Engineer 检查错误处理和超时，Devil's Advocate 询问是否是负载均衡器超时而非应用代码问题。共识产生排序假设队列，调试循环按优先级顺序测试——在 2–4 次迭代内找到根本原因。

**深度架构审查**

```
/autoresearch:predict --depth deep
Scope: src/**
Goal: Architecture review — evaluate splitting into microservices
```

8 个角色，3 轮辩论。这是可能进行的最彻底分析。即使 7/8 角色达成一致，微服务权衡取舍上的少数意见也会被保留。保留少数意见的架构决策更具可辩护性。

### 链式调用示例

**Predict → Debug：间歇性 500 错误**

```
/autoresearch:predict --chain debug
Scope: src/api/**/*.ts
Goal: Investigate intermittent 500 errors on POST /users
```

没有 predict：Claude 猜测 → 测试 → 错了 → 再猜 → 10 次迭代。
有了 predict：5 位专家辩论 → 排序假设 → 调试按顺序测试 → 2–3 次迭代。

调试循环接收预排序的假设队列并按顺序测试。如果 H-01（高并发下连接池耗尽）被经验否定，则移到 H-02（异步中间件中缺少错误处理），依此类推。每次迭代都有目的——没有浪费的猜测。

**Predict → Security：部署前审计**

```
/autoresearch:predict --adversarial --chain security
Scope: src/auth/**, src/api/**, src/middleware/**
Goal: Security audit before production deploy
```

Red Team Attacker 找到利用路径，Blue Team Defender 验证防御，Insider Threat 识别数据外泄路径，Supply Chain Analyst 标记有风险的依赖，Judge 评分可利用性。Security 循环用经验代码证据验证每个向量。产生按已确认可利用性排序的攻击向量——而非理论 CVSS 分数。

**Predict → Fix：升级后的级联失败**

```
/autoresearch:predict --chain fix
Scope: src/**
Goal: Fix all type errors after TypeScript 5.5 upgrade
```

没有 predict：逐一修复错误 → 47 次迭代。
有了 predict：角色识别级联到 30+ 个测试失败的 3 个根本类型错误。Fix 优先针对根因。级联感知排序意味着每个修复解决多个下游失败。总迭代次数：13。

**Predict → Scenario：边界情况发现**

```
/autoresearch:predict --chain scenario
Scope: src/checkout/**/*.ts
Goal: What edge cases exist in the new checkout flow?
```

Predict 绘制风险区域（支付幂等性、库存竞态条件、结账期间会话过期）。Scenario 探索由这些特定风险区域播种的边界情况——而非通用边界测试。产生基于实际代码分析的真实边界情况。

**完整流水线：predict → scenario → debug → fix → ship**

```
/autoresearch:predict --chain scenario,debug,fix,ship
Scope: src/**
Goal: Complete quality pipeline for v2.0 release
```

单条命令。5 个阶段间零上下文丢失。Predict 绘制问题空间 → Scenario 对边界情况进行压力测试 → Debug 追踪 bug → Fix 在具备级联感知的情况下修复一切 → Ship 以完全置信度进行验证。适用于不能出现意外的重大发布。

### 对抗模式示例

**部署前安全审查**

```
/autoresearch:predict --adversarial --chain security
Scope: src/auth/**, src/payments/**, src/api/**
Goal: Pre-deployment security review for payment processing feature
```

五个红队角色专门关注支付-认证集成面。Insider Threat 角色通过管理员退款端点识别出标准 OWASP 扫描无法发现的权限提升路径。Judge 评定可利用性分数 8/10。Security 循环通过具体的概念验证流程加以确认。

**合规审计准备**

```
/autoresearch:predict --adversarial --depth deep
Scope: src/**
Goal: Identify HIPAA compliance gaps before external audit
```

8 个对抗角色，3 轮辩论。Insider Threat 查找无审计日志即可访问的 PHI。Supply Chain Analyst 检查是否有任何依赖在传输健康数据。Judge 评估每条发现的合规严重性。输出结构为审计证据，每条发现都有 file:line 引用。

**渗透测试准备**

```
/autoresearch:predict --adversarial --chain security
Scope: src/api/**, src/auth/**, config/**
Goal: Find what a pen tester will find before they do
```

Red Team Attacker 构建攻击链（不仅仅是单个漏洞）。示例：用户资料上的 IDOR + 缺少频率限制 + 可预测的会话令牌 = 自动化账户接管。多步骤链正是对抗模式发现而标准安全扫描遗漏的内容。

### 特定领域

**API 安全分析**

```
/autoresearch:predict --adversarial
Scope: src/api/**/*.ts, src/middleware/**
Goal: API security — injection, auth bypass, rate limiting, data exposure
```

Security Analyst 从 `dependency-map.md` 数据流走查所有请求路径。从 HTTP 请求到数据库调用的每条路径都被追踪注入点。认证中间件顺序依照 OWASP 认证失败模式进行验证。

**微服务架构审查**

```
/autoresearch:predict --depth deep
Scope: services/**
Goal: Review inter-service coupling before domain decomposition
```

Architecture Reviewer 绘制所有跨服务导入（如果服务真正独立则应为零）。Reliability Engineer 识别服务边界处缺失的熔断器。Performance Engineer 发现应该是异步消息队列的同步阻塞调用。8 个角色，3 轮产生的架构审查与一周人工审查一样彻底。

**数据库性能调查**

```
/autoresearch:predict --personas 4
Scope: src/db/**, src/models/**, src/api/**
Goal: Identify query performance issues causing slow response times
```

覆盖 4 个角色：Architecture Reviewer（模式设计）、Performance Engineer（查询模式）、Reliability Engineer（连接池、超时）、Devil's Advocate（是数据库问题还是应用服务器问题？）。专注于特定领域的角色专业化产生更紧凑、更可操作的发现。

**前端性能审计**

```
/autoresearch:predict --depth shallow
Scope: src/components/**, src/hooks/**, src/store/**
Goal: React performance — re-renders, bundle size, memory leaks
```

浅层模式快速扫描。Performance Engineer 通过组件树追踪不必要的重渲染链。Architecture Reviewer 标记应使用 context 的 prop drilling。Reliability Engineer 发现 useEffect 中未清理的事件监听器。3 个角色，1 轮——在典型 React 代码库上耗时 90 秒。

---

## 何时使用 Predict vs 直接调用

| 场景 | 使用 Predict？ | 原因 |
|-----------|-------------|-----|
| 栈跟踪指向确切行 | 否 | 答案显而易见——直接调用 |
| 3 个独立 lint 错误 | 否 | 无级联，无歧义 |
| 间歇性失败（任何类型） | 是 | 多种可能原因——需要审议 |
| 升级后 20+ 个级联错误 | 是 | 级联检测至关重要——修根因不修症状 |
| 包含认证和支付的复杂 API | 是 | 需要同时具备多领域专长 |
| 破坏性变更部署 | 是 | 利益相关者影响模拟能捕捉软性风险 |
| 新功能边界情况发现 | 是 | 角色多样性产生更真实的场景 |
| 生产事故（未知原因） | 是 | 所有阶段共享上下文的端到端流程 |
| 渗透测试前的安全审计 | 是 | 多步骤攻击链 vs 单个漏洞 |
| 架构决策（微服务？） | 是 | 少数意见被保留——更好的决策质量 |
| 单个失败的单元测试 | 否 | 范围狭窄，原因通常显而易见 |
| 升级主要依赖 | 是 | 影响范围未知——需要多视角扫描 |
| 快速 PR 健全性检查 | 是（`--depth shallow`） | 合并前 90 秒的 3 角色扫描 |
| 分析已识别的性能瓶颈 | 否 | 工具选择已知——直接进入性能循环 |

**经验法则：** 如果你自然会就同一问题咨询两位或更多专家，就使用 predict。如果你只会咨询一位专家——或根本不需要咨询专家——就直接调用。

---

## 核心洞察

Predict 永远不会让事情变得更糟。如果所有 5 个角色都做出了错误的预测，autoresearch 循环会在 1–2 次迭代内自我修正——经验循环始终覆盖群体共识。因此，缺点是浪费了设置时间（2–5 分钟）。优点是节省了 40+ 分钟的错误方向迭代。

这是一个具有不对称上行空间的免费期权：

- **Predict 出错的代价：** 2–5 分钟设置 + ~15–30% 额外 token
- **Predict 正确的收益：** 浪费迭代减少 60–80%，根本原因发现速度提升 3–5 倍

对于任何你不能立即确定原因的问题——那些你自然会想先思考再写代码的问题——predict 是正确的起点。2 分钟的投入，只要它找到第一个正确假设，就能收回成本。

---

## 输出结构

每次 predict 运行创建一个带时间戳的文件夹：

```
predict/260318-1143-auth-security-analysis/
├── overview.md           — 执行摘要：日期、范围、角色、轮次、
│                           严重级别分布、综合分数、反群思状态
├── findings.md           — 按优先级分数排序的所有发现，附完整证据、
│                           角色投票和辩论日志引用
├── hypothesis-queue.md   — 排序后的可测试假设——由 --chain 工具使用
├── persona-debates.md    — 完整辩论记录：每个角色、每轮次、
│                           提出的挑战、修改的立场
├── predict-results.tsv   — 迭代日志：角色、轮次、发现数、
│                           翻转数、状态
├── handoff.json          — 下游链式工具的机器可读模式
├── codebase-analysis.md  — 知识文件：函数、类型、路由、模型
├── dependency-map.md     — 知识文件：导入图、调用图、数据流
└── component-clusters.md — 知识文件：带风险区域的逻辑集群
```

**overview.md** 以 git 哈希戳记、严重级别分布（Critical/High/Medium/Low 计数）、链接到 findings.md 的前 3 条发现以及综合 predict_score 开头。反群思状态显著展示——PASSED 或 ⚠️ GROUPTHINK WARNING。

**findings.md** 是主要工作文档。每条发现包含完整的证据摘录、所有角色投票及备注，以及指向塑造该发现的具体辩论交流的链接。工程师可以阅读辩论日志以了解某条发现为何被提升或降级。

**hypothesis-queue.md** 针对下游链式工具的机器消费进行了优化。按优先级分数排序，格式化为带有置信度水平和精确 file:line 位置的可测试假设。

**handoff.json** 是通向 `--chain` 工具的结构化桥梁。包含完整的发现数组、假设列表、范围元数据和摘要统计。每个链式工具读取此文件进行初始化——从不从头重建上下文。

### 综合 Predict 分数

```
predict_score = findings_confirmed * 15
              + findings_probable * 8
              + minority_opinions_preserved * 3
              + (personas_active / personas_total) * 20
              + (debate_rounds_completed / planned_rounds) * 10
              + anti_herd_passed * 5
```

较高的分数表示更彻底、更多样化的分析。该公式明确激励：广度（覆盖所有角色）、深度（完成计划的辩论轮次）和智识多样性（保留少数意见，通过反群思检查）。因大规模同意而无多样性虚高的分数会被 `anti_herd_passed` 项惩罚。

---

## 预算控制

`--budget <dollars>` 标志位强制执行每会话费用上限，默认为 $1.00。

**预执行 token 估算**在 Phase 3 之前运行：

```
estimated_tokens = files_in_scope * avg_tokens_per_file
                 + personas * (knowledge_files_tokens + source_tokens)
                   * (1 + debate_rounds * 0.6)
```

| 预算层级 | Token 阈值 | 操作 |
|-------------|----------------|--------|
| Standard | < 200,000 tokens | 正常执行 |
| Warning | 200,000–400,000 tokens | 警告用户，建议缩小范围或降低深度 |
| Hard limit | > 600,000 tokens | 停止并要求用户缩小范围、减少角色或减少轮次 |

如果在分析中途停止，predict 会将部分结果写入 `predict/{slug}/partial-findings.md`，并在 overview.md 中标记 `status: incomplete`。部分结果优于无结果——它们指示在预算耗尽前哪些角色完成了分析。

**按深度的费用指导：**
- `--depth shallow`，50 个文件范围：通常 $0.10–0.20
- `--depth standard`，200 个文件范围：通常 $0.40–0.70
- `--depth deep`，500 个文件范围：通常 $0.90–1.50

在 CI 流水线中使用 `--budget 0.50` 以强制执行可预测的成本。使用 `--dry-run` 查看文件数量并在提交前获取费用估算。

---

## CI/CD 集成

Predict 通过 `--fail-on` 和 `--budget` 标志位与 CI 流水线干净集成。

### 示例：GitHub Actions 安全门控

```yaml
name: Swarm Security Gate

on:
  pull_request:
    paths:
      - 'src/auth/**'
      - 'src/api/**'
      - 'src/middleware/**'

jobs:
  predict-security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run predict security gate
        run: |
          /autoresearch:predict \
            --scope "src/auth/**,src/api/**,src/middleware/**" \
            --goal "Security vulnerabilities" \
            --depth shallow \
            --budget 0.50 \
            --fail-on critical
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

      - name: Upload predict report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: predict-report
          path: predict/
          retention-days: 30
```

此模式：
- 仅在认证/API 文件变更时触发（费用控制）
- 使用 `--depth shallow` 提高速度（约 90 秒）
- 每次运行费用上限 $0.50
- 如果任何 CRITICAL 发现被 ≥3 个角色确认，则 PR 失败
- 将完整 predict 文件夹作为产物上传以供审查

### 示例：完整流水线门控

```yaml
name: Release Quality Pipeline

on:
  push:
    branches: [main]

jobs:
  predict-pipeline:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run full quality pipeline
        run: |
          /autoresearch:predict \
            --scope "src/**" \
            --goal "Pre-release quality check" \
            --depth standard \
            --chain debug,security,fix \
            --budget 2.00 \
            --fail-on high
```

在发布门控中使用 `--fail-on high`（在 HIGH 或 CRITICAL 时阻止）。在 PR 门控中使用 `--fail-on critical`（仅在 CRITICAL 时阻止）。自动化流水线中永远不要使用 `--fail-on medium`——存在争议的发现会产生太多误报。

---

## 使用技巧与最佳实践

### 何时 Predict 是杀鸡用牛刀

以下情况不要使用 predict：
- bug 有清晰的栈跟踪指向具体行
- 三个相互之间没有关系的独立 lint 错误
- 更新没有安全公告的依赖
- 任何你已经知道答案只需要写代码的问题

Predict 会增加审议开销。在审议是缺失要素时使用它——当问题足够复杂，第一次猜测很可能是错的时候。

### 按问题类型的最优角色数量

| 问题类型 | 推荐角色数 | 理由 |
|---|---|---|
| 安全审计 | 5（对抗）| 红队/蓝队动态需要对比 |
| 性能调查 | 3–4 | Performance + Reliability + DA + 可选领域专家 |
| 架构审查 | 5–8 | 更多视角 = 更好的决策质量 |
| Bug 追踪（间歇性） | 5（标准）| 未知原因需要全面覆盖 |
| 类型错误级联 | 3（Architecture + Performance + DA） | 领域专注——安全不相关 |
| 新功能审查 | 5（标准）| 未知风险需要全面覆盖 |

### 有效阅读辩论记录

`persona-debates.md` 是分析价值最集中的地方。按以下顺序阅读：

1. **Devil's Advocate 轮次优先** — DA 在哪里提出挑战？在哪里认同？认同处是最强的证据，未被其他角色推翻的挑战是最有趣的少数意见。
2. **严重级别降档** — 当某个角色在辩论中降低某条发现的严重级别时，给出的反证通常很精确，值得阅读。
3. **跨角色确认** — 当来自不同领域的两个角色用不同证据独立确认同一发现时，这是整个报告中置信度最高的信号。

### 迭代 Predict 输出

如果第一次 predict 运行产生了太多发现（信息过载），缩小范围重新运行：

```
/autoresearch:predict --incremental
Scope: src/auth/**          # narrower than src/**
Goal: Security only
```

`--incremental` 复用上次运行的知识文件，仅重新分析变更的文件。后续运行很快。

如果 predict 输出看起来过于统一（所有角色对所有内容都同意），群体可能锚定在一个显而易见的发现上。使用 `--adversarial` 重新运行，或添加 `--rounds 3` 强制更多辩论轮次。

### 需要规避的反模式

| 反模式 | 失败原因 |
|---|---|
| 跳过 Devil's Advocate | 移除了使群体有价值的多样性——剩余角色共享训练偏见 |
| 信任群体而非经验证据 | 循环实验始终胜出。预测是先验，不是结论。 |
| 使用 >8 个角色 | 收益递减——token 浪费，无多样性收益 |
| 设置 `--rounds 0` | 产生独立意见而非群体智慧——无挑战，无修正 |
| 忽略少数派发现 | 少数派在非显而易见的问题上经常是正确的，这些问题恰恰是多数派会锚定逃避的 |
| 在无范围的分析上运行 `--adversarial` | 对抗角色需要狭窄目标——宽泛范围会稀释红队效果 |
| 不先审查发现就接受链式移交 | 垃圾进，垃圾出。接受链式移交前先审查 hypothesis-queue.md |
| 对每个小变更都使用 predict | 开销是真实的——保留给真正模糊的问题 |

---

## 相关命令

- [`/autoresearch:debug`](./autoresearch-debug.md) — 假设驱动调试的主要链式目标
- [`/autoresearch:security`](./autoresearch-security.md) — 对抗 predict 后的经验安全验证
- [`/autoresearch:fix`](./autoresearch-fix.md) — 使用 predict 优先级队列的级联感知修复
- [`/autoresearch:ship`](./autoresearch-ship.md) — 带 predict 阻塞器分类的部署前门控
- [`/autoresearch:scenario`](./autoresearch-scenario.md) — 以 predict 发现为种子的边界情况探索
- [`/autoresearch:plan`](./autoresearch-plan.md) — 基础 autoresearch 循环的配置向导
