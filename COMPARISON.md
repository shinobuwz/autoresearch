<div align="center">

# Karpathy 的 Autoresearch vs Claude Autoresearch

**原版 ML 研究循环 vs 通用自主改进引擎**

*一个 630 行 Python 训练脚本如何启发了基于 Claude Code 构建的领域无关 skill 系统*

</div>

---

## 起源故事

2026 年 3 月，**[Andrej Karpathy](https://github.com/karpathy)** 发布了 [autoresearch](https://github.com/karpathy/autoresearch)——一个 630 行的 Python 脚本，让 AI 智能体能够在一夜之间自主优化 GPT 语言模型。在 2 天内，单个智能体运行了 **700 次实验**，发现了 **20 项优化**，在已优化代码上实现了 **11% 的加速**。该仓库在不到一周内获得了 26,000 个 GitHub star。

**[Claude Autoresearch](https://github.com/uditgoenka/autoresearch)** 由 **[Udit Goenka](https://udit.co)** 创建，采用 Karpathy 的核心原则——约束、机械化指标、自主迭代——并将其泛化为一个包含 10 个命令的 **Claude Code skill 系统**，适用于**任何领域**：代码、内容、营销、销售、安全、DevOps、HR，或任何有可衡量数字的事物。

哲学相同，范围截然不同。

---

## 一览对比

| | **Karpathy 的 Autoresearch** | **Claude Autoresearch** |
|---|---|---|
| **本质** | 用于自主 ML 训练优化的 Python 脚本 | 用于自主改进任何可衡量事物的 Claude Code skill |
| **创建者** | Andrej Karpathy（前 Tesla AI、OpenAI） | Udit Goenka（AI 产品专家、创始人） |
| **发布时间** | 2026 年 3 月 | 2026 年 3 月 |
| **语言** | Python（PyTorch） | Markdown（Claude Code skill 系统） |
| **代码行数** | ~630（train.py） | ~5,000+（跨 skill 定义和引用文件） |
| **运行时** | Python + NVIDIA GPU + CUDA | Claude Code（任意 OS、任意项目、任意语言） |
| **领域** | 仅限 ML 模型训练 | 任何有可衡量指标的领域 |
| **指标** | val_bpb（验证集每字节比特数） | 任何你定义的机械化指标 |
| **范围** | 单文件（train.py） | 任意 glob 模式（例如 `src/**/*.ts`） |
| **命令数** | 1（运行脚本） | 10 个子命令 + 标志 |
| **设置方式** | 手动（编辑 program.md） | 交互式向导（`/autoresearch:plan`） |
| **硬件要求** | 需要 NVIDIA GPU（H100/A100/RTX） | 无特殊硬件——Claude Code 能运行即可 |
| **成本** | GPU 算力（H100 约 $2-5/小时） | 仅 Claude API token |
| **许可证** | MIT | MIT |

---

## 核心循环：相同基因，不同表达

两个项目实现了相同的基本模式——社区称之为**"Karpathy 循环"**：

```
智能体 + 约束范围 + 标量指标 + 快速验证 = 自主改进
```

### Karpathy 的循环

```
1. 智能体读取 train.py（630 行）
2. 智能体假设一个改进
3. 智能体修改 train.py
4. Git 提交
5. 训练恰好 5 分钟
6. 评估 val_bpb
7. 如有改进 → 保留。否则 → git reset。
8. 永远重复。
```

### Claude Autoresearch 循环

```
1. Claude 读取所有范围内文件 + git 历史 + 结果日志
2. Claude 选择下一个改动（基于历史规律）
3. Claude 做出一个专注的改动
4. Git 提交（在验证之前）
5. 运行机械化验证（任意命令）
6. 运行守卫命令（可选安全网）
7. 如有改进且守卫通过 → 保留。如变差 → git revert。如崩溃 → 修复或跳过。
8. 记录到 TSV。永远重复（或 N 次迭代）。
```

**循环的关键差异：**

| 方面 | Karpathy | Claude Autoresearch |
|--------|----------|---------------------|
| **范围读取** | 单文件（train.py） | 所有范围内文件 + git 历史 + 结果日志 |
| **历史感知** | 仅 Git log | Git log + TSV 结果日志 + 模式分析 |
| **验证方式** | 5 分钟训练运行（固定挂钟时间） | 任意 shell 命令（通常数秒） |
| **回滚** | `git reset`（破坏性，丢失历史） | `git revert`（保留失败实验于历史中） |
| **守卫** | 无 | 可选守卫命令防止回归 |
| **卡住检测** | 无 | 连续 5 次丢弃后自动升级策略 |
| **崩溃恢复** | 手动 | 自动修复（最多 3 次尝试），然后继续 |
| **噪声处理** | 无 | 多次运行取中位数、最小增量阈值 |
| **日志记录** | TSV（基础） | TSV（含增量、守卫状态和每 10 次迭代摘要） |

---

## 共同原则：7 条通用准则

两个项目建立在相同的哲学基础之上。Karpathy 在 ML 领域发现了它们；Claude Autoresearch 将它们应用于一切领域：

| # | 原则 | Karpathy 的表达 | Claude Autoresearch 的表达 |
|---|-----------|----------------------|--------------------------------|
| 1 | **约束 = 使能器** | 630 行文件、5 分钟预算、单一指标 | 用户定义范围（glob）、迭代预算、单一指标 |
| 2 | **战略 ≠ 战术** | 人类编写 program.md（做什么），智能体编写 train.py（怎么做） | 人类设定目标/指标（做什么），Claude 迭代（怎么做） |
| 3 | **机械化指标** | val_bpb——与词汇无关、基于压缩 | 任何输出数字的命令（`npm test --coverage`、`wc -l` 等） |
| 4 | **快速验证** | 5 分钟训练周期（约 12 次实验/小时） | 秒级验证命令（可达约 360 次实验/小时） |
| 5 | **迭代成本 → 行为** | 5 分钟成本允许大胆探索 | <30 秒成本允许更大胆的探索 |
| 6 | **Git 是记忆** | 实验分支、日期标签提交 | `experiment:` 前缀提交，`git revert` 保留历史，智能体每次迭代读取 `git log` + `git diff` |
| 7 | **诚实面对局限** | 无法更改 tokenizer，受限于单一架构 | 在设置时明确说明约束，遇到瓶颈时停止 |

---

## 泛化：从 ML 到一切

Karpathy 的第 7 个未解问题是：

> *"autoresearch 模式能否应用于软件工程（Bug 修复、重构）？它能用于非可微系统吗？哪些领域满足'标量指标 + 快速评估'的要求？"*

Claude Autoresearch 的回答：**全部都可以。**

### 领域对比

| 领域 | Karpathy 的 Autoresearch | Claude Autoresearch |
|--------|------------------------|---------------------|
| **ML 训练** | ✅ 主要且唯一领域 | ✅ 支持（通过 Python 验证命令） |
| **软件工程** | ❌ 不支持 | ✅ 测试覆盖率、包体积、类型错误、lint、代码行数 |
| **API 性能** | ❌ 不支持 | ✅ p95 延迟、吞吐量、错误率 |
| **前端** | ❌ 不支持 | ✅ Lighthouse 评分、Core Web Vitals、可访问性 |
| **安全** | ❌ 不支持 | ✅ 专用 `/autoresearch:security` 命令 |
| **内容/SEO** | ❌ 不支持 | ✅ 可读性、关键词密度、SEO 分数 |
| **销售/营销** | ❌ 不支持 | ✅ 邮件打开率、点击率、转化指标 |
| **DevOps** | ❌ 不支持 | ✅ 查询时间、部署成功率、正常运行时间 |
| **HR/运营** | ❌ 不支持 | ✅ 流程周期时间、错误率、SLA 合规性 |
| **数据科学** | ❌ 不支持（仅训练模型） | ✅ 准确率、F1、BLEU、自定义指标 |

### 指标对比

| | Karpathy | Claude Autoresearch |
|---|----------|---------------------|
| **指标数量** | 1（val_bpb） | 无限制（用户定义） |
| **方向** | 越低越好（固定） | 越高或越低（用户指定） |
| **守卫/安全** | 无 | 可选守卫命令 |
| **提取方式** | 内置于 prepare.py | `grep`、`awk`、`jq` 或自定义脚本 |
| **噪声处理** | 无 | 多次运行取中位数、最小增量阈值 |
| **示例** | `val_bpb: 1.26` | `coverage: 87.3%`、`p95_ms: 42`、`bundle_kb: 180` |

---

## 命令界面：1 vs 10

### Karpathy：一个脚本，一种方式

```bash
uv run train.py    # 就这些。完整的接口。
```

通过 `program.md`（智能体读取指令的 Markdown 文件）进行配置。无标志、无模式、无交互式设置。

### Claude Autoresearch：10 个专用命令

| 命令 | 功能说明 | Karpathy 等价物 |
|---------|-------------|---------------------|
| `/autoresearch` | 核心自主改进循环 | `uv run train.py`（最接近的对应） |
| `/autoresearch:plan` | 交互式向导：目标 → 范围、指标、验证 | 手动编辑 program.md |
| `/autoresearch:debug` | 使用科学方法的自主 Bug 猎杀 | ❌ 无对应 |
| `/autoresearch:fix` | 自主错误清除器，直到错误归零 | ❌ 无对应 |
| `/autoresearch:security` | STRIDE + OWASP 安全审计 + 红队角色 | ❌ 无对应 |
| `/autoresearch:ship` | 通用发布工作流（9 种发布类型） | ❌ 无对应 |
| `/autoresearch:scenario` | 场景探索器——12 个维度、5 个领域 | ❌ 无对应 |
| `/autoresearch:predict` | 多角色群体预测（5 位专家辩论） | ❌ 无对应（Karpathy 的愿景："ML 的 SETI@home"） |
| `/autoresearch:learn` | 自主文档引擎——探索、生成、验证、修复 | ❌ 无对应 |
| `/autoresearch:reason` | 对抗性精炼——针对主观领域的盲评裁判辩论 | ❌ 无对应（Karpathy 的 Q7："非可微系统"） |

### 命令链接（仅 Claude Autoresearch）

命令可以链接——每个命令的输出作为下一个命令的输入：

```
predict → scenario → debug → fix → ship     （完整质量流水线）
plan → loop → security → ship                 （功能生命周期）
debug → fix → ship                             （生产事故处理）
predict --adversarial → security → fix         （部署前加固）
learn → security → ship                        （文档 + 审计 + 发布）
reason → predict → fix                           （辩论 → 验证 → 实施）
reason → scenario,debug,fix                       （收敛 → 探索 → 测试 → 修复）
```

Karpathy 的 autoresearch 没有链接的概念——它是一个单一的连续循环。

---

## 设置体验

### Karpathy：手动，需要 ML 专业知识

```bash
# 1. 克隆
git clone https://github.com/karpathy/autoresearch
cd autoresearch

# 2. 安装依赖（需要 NVIDIA GPU + CUDA 12.8）
uv sync

# 3. 准备数据（约 2 分钟，下载 OpenWebText ~2GB）
uv run prepare.py

# 4. 编辑 program.md 填写你的指令
vim program.md

# 5. 运行（需要外部连接 Claude 或 GPT-4 等 AI 智能体）
uv run train.py
```

**需要：** NVIDIA GPU、CUDA 12.8+、Python 3.10+、PyTorch 2.9.1、下载数据集、外部 AI 智能体连接。

### Claude Autoresearch：交互式，零配置

```bash
# 1. 安装（在 Claude Code 中一条命令）
/plugin marketplace add uditgoenka/autoresearch
/plugin install autoresearch@autoresearch

# 2. 运行（Claude 会询问你的需求）
/autoresearch

# 或使用向导：
/autoresearch:plan
Goal: Increase test coverage to 90%
```

**需要：** Claude Code。就这些。无需 GPU、无需数据集、无需 Python、无需 CUDA。适用于任何 OS、任何项目、任何编程语言。

---

## 架构：脚本 vs Skill 系统

### Karpathy：单体 Python 脚本

```
autoresearch/
├── train.py          ← 唯一可修改的文件（630 行）
├── prepare.py        ← 固定：数据准备、tokenizer、评估
├── program.md        ← 给智能体的人类指令
├── pyproject.toml    ← 依赖
└── (git 分支)         ← 实验结果
```

**三个不可变组件：**
- `prepare.py` — 数据集、tokenizer、评估函数（永不修改）
- `train.py` — 模型架构、优化器、训练循环（智能体修改此文件）
- `program.md` — 高层策略（人类编写）

### Claude Autoresearch：模块化 Skill 系统

```
autoresearch/
├── claude-plugin/                          ← 分发包
│   ├── commands/
│   │   ├── autoresearch.md                 ← 主命令注册
│   │   └── autoresearch/
│   │       ├── plan.md                     ← /autoresearch:plan
│   │       ├── debug.md                    ← /autoresearch:debug
│   │       ├── fix.md                      ← /autoresearch:fix
│   │       ├── security.md                 ← /autoresearch:security
│   │       ├── ship.md                     ← /autoresearch:ship
│   │       ├── scenario.md                 ← /autoresearch:scenario
│   │       ├── predict.md                  ← /autoresearch:predict
│   │       ├── learn.md                    ← /autoresearch:learn
│   │       └── reason.md                   ← /autoresearch:reason
│   └── skills/
│       └── autoresearch/
│           ├── SKILL.md                    ← 核心 skill 定义
│           └── references/
│               ├── autonomous-loop-protocol.md  ← 8 阶段循环
│               ├── core-principles.md           ← 7 条通用原则
│               ├── plan-workflow.md
│               ├── debug-workflow.md
│               ├── fix-workflow.md
│               ├── security-workflow.md
│               ├── ship-workflow.md
│               ├── scenario-workflow.md
│               ├── predict-workflow.md
│               ├── learn-workflow.md
│               ├── reason-workflow.md              ← 对抗性精炼协议
│               └── results-logging.md
├── guide/                                  ← 综合指南
│   ├── getting-started.md
│   ├── autoresearch.md
│   ├── autoresearch-*.md                   ← 每个命令一份
│   ├── autoresearch-reason.md                 ← 对抗性精炼指南
│   ├── chains-and-combinations.md
│   ├── examples-by-domain.md
│   ├── advanced-patterns.md
│   └── scenario/                           ← 10 个真实场景演练
└── README.md
```

**关键架构差异：** Karpathy 的 autoresearch 就是那个脚本本身。Claude Autoresearch 是一个**协议**，告诉 Claude 如何行为——实际迭代通过 Claude Code 的原生工具（Read、Edit、Write、Bash、Git）完成。

---

## 逐项深度对比

### 核心循环

| 特性 | Karpathy | Claude Autoresearch |
|---------|----------|---------------------|
| 循环类型 | 无限（直到 Ctrl+C） | 无限 或 有界（`Iterations: N`） |
| 迭代成本 | 5 分钟（固定，GPU 限制） | 数秒到数分钟（取决于验证命令） |
| 实验/小时 | ~12 | 最多 ~360（使用快速验证） |
| 一夜实验数 | ~100 | 最多 ~2,880（10 秒验证周期） |
| 范围 | 单文件（train.py，630 行） | 任意文件模式（`src/**/*.ts`、`content/*.md` 等） |
| 多文件编辑 | ❌ 不允许 | ✅ 范围内的任意文件 |
| 修改方式 | 重写 train.py 的部分内容 | 通过 Claude Code 的 Edit 工具进行精准编辑 |
| 回滚机制 | `git reset`（破坏性，丢失历史） | `git revert`（保留失败实验于历史中） |
| 结果格式 | TSV（基础列） | TSV（迭代、提交、指标、增量、守卫、状态、描述） |
| 进度摘要 | ❌ 无 | ✅ 每 10 次迭代 + 最终摘要 |

### 验证与安全

| 特性 | Karpathy | Claude Autoresearch |
|---------|----------|---------------------|
| 验证命令 | 内置：训练 5 分钟，评估 val_bpb | 用户定义：任何输出数字的 shell 命令 |
| 守卫命令 | ❌ 无 | ✅ 可选安全网（例如 `npm test`） |
| 守卫恢复 | N/A | 重新优化以避免回归（最多 2 次尝试） |
| 崩溃恢复 | ❌ 手动（智能体可能继续在损坏代码上迭代） | ✅ 自动修复（最多 3 次尝试），然后跳过继续 |
| 噪声处理 | ❌ 无（每次实验单次评估） | ✅ 多次运行取中位数、最小增量阈值、确认运行 |
| 卡住检测 | ❌ 无 | ✅ 连续 5 次丢弃后自动升级 |
| 卡住策略 | N/A | 重新读取所有文件、组合接近成功的尝试、尝试激进变化 |
| 前置条件检查 | ❌ 无 | ✅ 干净 git 树、无陈旧锁、非 detached HEAD、已建立基准 |

### Git 集成

| 特性 | Karpathy | Claude Autoresearch |
|---------|----------|---------------------|
| 分支策略 | 实验分支（`autoresearch/mar5`） | 在当前分支上工作（无特殊分支） |
| 提交前缀 | 智能体自选消息 | `experiment:` 前缀 |
| 失败实验 | `git reset`——从分支中抹除 | `git revert`——保留于历史中供学习 |
| 历史读取 | 智能体读取 train.py（看到累积变化） | 智能体每次迭代读取 `git log --oneline -20` + `git diff HEAD~1` |
| 规律学习 | 隐式（通过代码状态） | 显式（读取结果日志 + git diff 以识别成功规律） |

### 交互式设置

| 特性 | Karpathy | Claude Autoresearch |
|---------|----------|---------------------|
| 设置向导 | ❌ 无——手动编辑 program.md | ✅ `/autoresearch:plan`——7 步交互式向导 |
| 代码库分析 | ❌ 无 | ✅ 检测技术栈、测试运行器、lint 工具、构建工具 |
| 指标建议 | ❌ 无 | ✅ 基于目标 + 检测到的工具链建议指标 |
| 验证空跑 | ❌ 无 | ✅ 运行验证命令，确认输出数字，记录基准 |
| 范围验证 | ❌ 无 | ✅ 确认 glob 能解析为文件，范围过宽时发出警告 |

### 专用工作流

| 工作流 | Karpathy | Claude Autoresearch |
|----------|----------|---------------------|
| **Bug 猎杀** | ❌ 不支持 | ✅ `/autoresearch:debug`——科学方法、7 种调查技术 |
| **错误修复** | ❌ 不支持 | ✅ `/autoresearch:fix`——迭代修复直到错误归零 |
| **安全审计** | ❌ 不支持 | ✅ `/autoresearch:security`——STRIDE + OWASP + 4 个红队角色 |
| **发布流程** | ❌ 不支持 | ✅ `/autoresearch:ship`——9 种发布类型（代码、内容、营销等） |
| **场景探索** | ❌ 不支持 | ✅ `/autoresearch:scenario`——12 个维度、5 个领域 |
| **多角色分析** | ❌ 不支持（Karpathy 的愿景） | ✅ `/autoresearch:predict`——5 位专家角色行动前辩论 |
| **文档生成** | ❌ 不支持 | ✅ `/autoresearch:learn`——探索、生成、验证、修复循环 |
| **命令链接** | ❌ 不支持 | ✅ `predict → debug → fix → ship` 等多种组合 |

### 平台与兼容性

| 特性 | Karpathy | Claude Autoresearch |
|---------|----------|---------------------|
| **操作系统** | Linux（主要）、macOS（通过 fork）、Windows（通过 fork） | 任何运行 Claude Code 的 OS（macOS、Linux、Windows） |
| **硬件** | 需要 NVIDIA GPU（H100/A100/RTX） | 无特殊硬件要求 |
| **是否需要 GPU** | ✅ 是（CUDA 12.8+） | ❌ 否 |
| **编程语言** | 仅 Python | 任意语言（TypeScript、Python、Go、Rust、Java、Ruby 等） |
| **依赖** | PyTorch 2.9.1、CUDA、numpy、tqdm | 仅需 Claude Code |
| **安装方式** | git clone + uv sync + 数据准备 | `/plugin marketplace add uditgoenka/autoresearch` |
| **成本模型** | GPU 算力（H100 约 $2-5/小时） | Claude API token |
| **离线可用** | ✅ 是（数据准备后） | ❌ 需要 Claude API |
| **CI/CD 集成** | ❌ 非为 CI 设计 | ✅ GitHub Actions、GitLab CI、pre-commit hooks |
| **MCP 服务器支持** | ❌ N/A | ✅ 任何已配置的 MCP 服务器（数据库、分析、API） |

---

## Claude Autoresearch 新增了什么（Karpathy 版本中没有的内置功能）

### 1. 交互式规划（`/autoresearch:plan`）
Karpathy 的设置需要手动编辑 `program.md`。Claude Autoresearch 引导你完成 7 个步骤：捕获目标 → 分析代码库 → 定义范围 → 定义指标 → 设置守卫 → 定义方向 → 验证命令（空跑）。每个关卡都是机械化的——范围必须能解析为文件，指标必须输出数字，验证必须通过空跑。

### 2. 守卫命令
Karpathy 的循环没有安全网。如果智能体改进了 val_bpb 但破坏了其他地方，没有任何检测机制。Claude Autoresearch 添加了 `Guard:`——一个必须始终通过的命令。指标改进但守卫失败？Claude 重新优化（最多 2 次尝试）。这使得在优化一个指标的同时不破坏另一个指标成为可能。

### 3. 有界迭代（`Iterations: N`）
Karpathy 的循环运行到被中断。Claude Autoresearch 支持有界运行：`Iterations: 25` 意味着"精确运行 25 次迭代，然后停止并打印摘要"。对于 CI/CD 集成和限时会话至关重要。

### 4. Bug 猎杀（`/autoresearch:debug`）
科学方法与 autoresearch 循环的结合。收集症状 → 侦察 → 假设 → 测试 → 分类 → 记录 → 重复。使用 7 种调查技术：二分查找、差异调试、最小复现、跟踪执行、模式搜索、逆向推导、橡皮鸭调试。可链接 `/autoresearch:fix` 自动修复发现的问题。

### 5. 错误清除（`/autoresearch:fix`）
接管损坏状态并迭代修复。自动检测损坏内容（测试、类型、lint、构建），优先级排序（拦截项优先），每次迭代修复一个问题，验证错误数减少，保留或回滚。错误计数降至零时自动停止。

### 6. 安全审计（`/autoresearch:security`）
STRIDE 威胁建模 + OWASP Top 10 扫描 + 4 个对抗性红队角色。默认只读（添加 `--fix` 以自动修复）。每个发现都需要代码证据（文件:行号 + 攻击场景）。支持 `--diff`（增量模式）、`--fail-on`（CI/CD 门控）和结构化报告输出。

### 7. 通用发布（`/autoresearch:ship`）
8 阶段工作流：识别 → 清点 → 检查清单 → 准备 → 空跑 → 发布 → 验证 → 记录。自动检测发布类型（代码 PR、部署、内容、营销邮件、销售演示、研究论文、设计资产）。每个检查清单项目均可机械化验证。

### 8. 场景探索（`/autoresearch:scenario`）
以一个种子场景为起点，跨 12 个维度生成情境：正常路径、错误、边缘案例、滥用、规模、并发、时序、数据变化、权限、集成、恢复、状态转换。5 种领域模式（软件、产品、业务、安全、营销）。输出结构化场景图。

### 9. 多角色预测（`/autoresearch:predict`）
5 位专家角色（架构师、安全分析师、性能工程师、可靠性工程师、魔鬼代言人）独立分析代码、辩论发现并达成共识。可直接链接到任何其他命令。这是 Karpathy 所述"ML 的 SETI@home"愿景的最接近实现——行动前获取多种视角。

### 10. 自主文档生成（`/autoresearch:learn`）
4 种模式文档引擎：init（从头创建）、update（刷新现有）、check（只读健康报告）、summarize（快速概览）。探索代码库、检测项目类型、生成带有 Mermaid 图表和交叉引用的文档，然后验证并迭代修复直到文档与现实相符。检测到信号时自动生成条件文档（API 参考、测试指南、配置指南、变更日志）。

### 11. 噪声处理
真实指标会波动（基准测试时间、Lighthouse 评分）。Claude Autoresearch 支持多次运行验证（运行验证 3-5 次，取中位数）、最小增量阈值（仅当改进超过噪声基线时才保留）和确认运行。

### 12. 崩溃恢复协议
| 故障类型 | Karpathy | Claude Autoresearch |
|---------|----------|---------------------|
| 语法错误 | 智能体可能继续在损坏代码上迭代 | 立即修复，不计为一次迭代 |
| 运行时错误 | 需要手动干预 | 自动修复（最多 3 次尝试），然后继续 |
| 资源耗尽 | 循环挂起 | 回滚，尝试更小变体 |
| 无限循环 | 循环无限挂起 | 超时后终止，回滚 |
| 外部依赖 | 循环失败 | 跳过、记录、尝试不同方案 |

### 13. 卡住升级
连续 5 次丢弃后，Claude 自动升级策略：
1. 从头重新读取所有范围内文件
2. 重新读取原始目标声明
3. 回顾整个结果日志寻找规律
4. 组合早期迭代中的 2-3 个成功改动
5. 尝试相反的方案
6. 尝试激进的架构变化

Karpathy 的循环没有卡住检测——它只是继续尝试。

### 14. CI/CD 集成
GitHub Actions、GitLab CI 和 pre-commit hook 示例，用于自动化夜间优化、PR 上的安全门控和自动修复工作流。Karpathy 的版本中均不存在这些。

### 15. MCP 服务器集成
Claude Autoresearch 可以在循环期间使用任何 MCP 服务器——数据库（PostgreSQL）、分析平台、外部 API、Puppeteer/Playwright、Slack、Stripe、Sentry、Cloudflare。这使得针对实时系统进行数据驱动的迭代成为可能。

---

## Karpathy 版本有而 Claude Autoresearch 没有的特性

| 特性 | 重要性说明 |
|---------|---------------|
| **真实 GPU 训练** | Karpathy 的循环实际训练神经网络。Claude Autoresearch 运行验证命令，但不直接训练模型（尽管可以通过 verify 调用训练脚本）。 |
| **模型架构优化** | Karpathy 的智能体修改注意力模式、优化器、学习率——真正的 ML 架构决策。Claude Autoresearch 是指标无关的，没有内置的 ML 知识。 |
| **经过验证的 ML 结果** | 700 次实验、20 项改进、11% 加速——可同行评审的 ML 结果。Claude Autoresearch 的结果取决于用户的领域和验证命令。 |
| **不可变评估** | val_bpb 评估在 prepare.py 中（智能体无法修改）。Claude Autoresearch 信任用户的验证命令——用户可能不小心创建了可被博弈的验证命令。 |
| **离线运行** | Karpathy 的循环在数据准备后完全离线运行。Claude Autoresearch 需要 Claude API。 |
| **GPU 加速训练** | 在 H100 上 5 分钟的训练周期产生真实的模型改进。Claude Autoresearch 不直接利用 GPU 算力。 |

---

## 哲学分歧

### Karpathy：极简、有主见、专注 ML

> *"一个 GPU，一个文件，一个指标"*

Karpathy 的设计是刻意极简的。这些约束不是限制——它们就是重点所在。通过将智能体限制在单个 630 行文件和单一指标，循环实现了：
- 完整上下文理解（智能体每次迭代读取所有可修改代码）
- 明确的成功标准（val_bpb 降低了，或者没有）
- 快速迭代（5 分钟周期，约 12 次实验/小时）
- 可迁移的结果（改进可叠加并迁移到更大模型）

代价：它只适用于单 GPU 上的 ML 训练优化。

### Claude Autoresearch：泛化、模块化、领域无关

> *"设定目标 → Claude 运行循环 → 你醒来看结果"*

Claude Autoresearch 的设计以 ML 特定深度换取通用广度。相同的 7 条原则适用，但范围、指标和验证是用户定义的——使其适用于任何领域。11 个子命令（包括核心循环）添加了 Karpathy 版本中不存在的专用工作流：

- **调试**和**修复**与优化根本不同——它们有不同的循环结构、不同的成功标准和不同的策略。
- **安全审计**是对抗性的——它需要威胁建模，而非指标改进。
- **场景探索**是发散性的——它生成可能性，而非改进。
- **多角色预测**是协作性的——它在行动前综合专家视角。

代价：它不直接训练模型或利用 GPU 算力。

---

## 何时使用哪个

| 场景 | 使用 |
|----------|-----|
| 优化神经网络训练 | **Karpathy 的**——专为此而生 |
| 提升 TypeScript 项目的测试覆盖率 | **Claude Autoresearch** |
| 降低 API 响应时间 | **Claude Autoresearch** |
| 查找并修复 Bug | **Claude Autoresearch**（`debug → fix`） |
| 部署前安全审计 | **Claude Autoresearch**（`security`） |
| 优化 GPT 模型的 val_bpb | **Karpathy 的** |
| 提升 Lighthouse 评分 | **Claude Autoresearch** |
| 探索某功能的边缘案例 | **Claude Autoresearch**（`scenario`） |
| 有把握地发布 PR | **Claude Autoresearch**（`ship`） |
| 行动前征求专家意见 | **Claude Autoresearch**（`predict`） |
| 生成或刷新项目文档 | **Claude Autoresearch**（`learn`） |
| 在 H100 上运行整夜 ML 实验 | **Karpathy 的** |
| 改进任意项目中的任意指标 | **Claude Autoresearch** |

---

## 社区与生态

### Karpathy 的生态
- 第一周内 **26,000+ GitHub star**
- 发布帖获得 **860 万 X 浏览量**
- Fork：autoresearch-mlx（Apple Silicon）、autoresearch-macos、autoresearch-win-rtx、autoresearch-rl
- 学术论文："Perpetual Self-Evaluating RL Agents"（arXiv:2603.07300）
- 行业采用：Shopify CEO 在 37 次实验中实现了 19% 的提升
- 媒体报道：Fortune、VentureBeat、The New Stack、Medium

### Claude Autoresearch 生态
- **Claude Code 插件市场** — 一条命令安装
- **10 个子命令**，配有综合指南
- **50+ 即用示例**，覆盖 12+ 个领域
- **CI/CD 模板**，适用于 GitHub Actions 和 GitLab CI
- **MCP 服务器集成**，连接数据库、分析和 API
- **链式模式**，用于多阶段质量流水线

---

## 总结

**Karpathy 的 autoresearch** 证明了自主迭代有效——一个 630 行脚本、一个指标、一个文件，以及让智能体运行的纪律。这是一个专注于 ML 训练的突破性演示。

**Claude Autoresearch** 接受了这个证明并追问：*如果这对一切都有效会怎样？* 它将这些原则泛化为一个包含 9 个专用命令的 skill 系统，具备交互式设置、守卫安全网、噪声处理、崩溃恢复和命令链接——全部在 Claude Code 中运行，适用于任何项目、任何语言、任何领域。

相同的哲学。相同的循环。截然不同的范围。

> *"当你约束范围、明确成功标准、机械化验证，并让智能体优化战术而人类优化战略时，自主性才能真正规模化。"*

---

<div align="center">

**[Claude Autoresearch](https://github.com/uditgoenka/autoresearch)** | **[Karpathy 的 Autoresearch](https://github.com/karpathy/autoresearch)** | **[指南](guide/)** | **[示例](guide/examples-by-domain.md)**

</div>
