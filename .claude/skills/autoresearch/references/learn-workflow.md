# 学习工作流 —— /autoresearch:learn

自主代码库文档引擎。侦察代码库结构，学习模式和架构，生成/更新全面文档 —— 然后验证并迭代改善，直到文档准确反映代码库现实。

**核心思路：** 侦察 → 生成 → 验证 → 修复 → 重复，直到文档与代码库现实匹配。

## 触发条件

- 用户调用 `/autoresearch:learn`
- 用户说"学习此代码库"、"生成文档"、"记录此项目"、"创建文档"、"更新文档"、"检查文档健康"、"文档状态"
- 用户想要理解或记录不熟悉的代码库

## 循环支持

```
# 默认 —— 自动检测模式并学习
/autoresearch:learn

# 特定模式
/autoresearch:learn --mode update

# 验证-修复循环的有界迭代
/autoresearch:learn
Iterations: 5

# 范围限定学习
/autoresearch:learn --scope src/api/**

# 选择性单文档更新
/autoresearch:learn --mode update --file system-architecture.md
```

## 前置条件：交互式设置（无标志调用时）

**关键 —— 阻塞性前置条件：** 如果在没有 `--mode` 或足够内联上下文的情况下调用，你必须使用 `AskUserQuestion` 在进入第 1 阶段之前收集配置。

**工具可用性：** `AskUserQuestion` 可能是延迟工具。如果调用失败，先使用 `ToolSearch` 获取 schema，然后重试。永远不要因为工具问题而跳过设置。

### 预扫描（提问前）

检测项目状态以获取智能默认值：
1. `docs/` 是否存在？有多少个 .md 文件？`ls docs/*.md 2>/dev/null | wc -l`
2. 项目类型指标：`ls package.json Cargo.toml go.mod pyproject.toml *.sln 2>/dev/null`
3. 过时情况：`git log -1 --format='%ci' -- docs/ 2>/dev/null` vs `git log -1 --format='%ci' 2>/dev/null`
4. 规模：`find . -type f -not -path './.git/*' -not -path '*/node_modules/*' | wc -l`

### 问题（单次 AskUserQuestion 调用 —— 4 个问题）

| # | 标题 | 问题 | 选项（来自预扫描） |
|---|--------|----------|------------------------|
| 1 | `Mode` | "执行什么文档操作？" | "Init —— 从零开始学习代码库，生成所有文档（推荐）"（如果 0 个文档）、"Update —— 学习更改的内容，刷新文档（推荐）"（如果文档存在）、"Check —— 只读健康评估"、"Summarize —— 快速代码库摘要" |
| 2 | `Scope` | "我应该学习代码库的哪些部分？" | 检测到的顶级目录作为 globs + "全部（整个代码库）" |
| 3 | `Depth` | "文档应该有多全面？" | "快速 —— 仅概述 + 摘要"、"标准 —— 所有核心文档（推荐）"、"深度 —— 全面，包含部署、设计、API 参考" |
| 4 | `Launch` | "准备好开始学习了吗？" | "启动"、"编辑配置"、"取消" |

**跳过条件：** 如果用户提供了 `--mode` + `--scope` 或 `--depth` → 完全跳过设置。

**状态感知默认值：**
- `docs/` 有 0 个文件 → 默认 Mode = Init
- `docs/` 有文件 → 默认 Mode = Update
- 用户说"检查"/"健康" → Mode = Check
- 用户说"摘要"/"总结" → Mode = Summarize

**取消处理：** 如果用户选择"取消" → 退出："`/autoresearch:learn` 学习已取消。准备好后运行 `/autoresearch:learn`。"

## 架构

```
/autoresearch:learn
  ├── 第 1 阶段：侦察 —— 并行代码库侦察
  ├── 第 2 阶段：分析 —— 结构检测 + 项目类型分类
  ├── 第 3 阶段：映射 —— 动态文档发现 + 差距分析
  ├── 第 4 阶段：生成 —— 使用结构化提示生成 docs-manager
  ├── 第 5 阶段：验证 —— 机械验证（引用、链接、完整性）
  ├── 第 6 阶段：修复 —— 使用验证反馈重新生成失败的文档（循环）
  ├── 第 7 阶段：最终化 —— 大小检查、清单、git diff 摘要
  └── 第 8 阶段：记录 —— 将结果记录到 learn-results.tsv
```

## 第 1 阶段：侦察 —— 并行代码库侦察

**模式特定：**
- **Init / Update / Summarize（带 `--scan`）：** 执行完整侦察
- **Check：** 完全跳过（只读模式 —— 跳到第 2 阶段）
- **Summarize（不带 `--scan`）：** 跳过（仅使用现有文档 —— 跳到第 3 阶段）

**步骤：**

1. 扫描代码库，计算每个目录的文件数/LOC
2. **排除列表：** `.claude`、`.opencode`、`.git`、`node_modules`、`__pycache__`、`secrets`、`vendor`、`dist`、`build`、`.next`、`.nuxt`、`coverage`、`generated`、`*.min.js`、`.cache`、`.tmp`
   - **测试目录（`tests`、`__tests__`）不被排除** —— 侦察应扫描测试结构（文件模式、框架、fixtures）以生成 testing-guide.md。侦察读取测试元数据，而不是单个测试逻辑。
3. **规模感知：**
   - 计算总文件数：`find . -type f -not -path './.git/*' -not -path '*/node_modules/*' | wc -l`
   - 如果 >5000 个文件：增加侦察并行度，为报告添加摘要步骤
   - 如果 >10000 个文件：警告用户，建议使用 `--scope` 限定范围
4. 激活 `ck:scout` 技能以进行并行代码库探索
5. **侦察验证：** 侦察返回后，验证报告包含有意义的数据。如果所有侦察都返回空/最小内容：停止 → 警告："侦察发现最少代码。验证项目是否有源文件，或使用 `--scope` 调整范围。"
6. **Monorepo 检测：** 检查 package.json 中的 `workspaces`、`lerna.json`、`pnpm-workspace.yaml`、带 `[workspace]` 的 `Cargo.toml`。如果检测到 → 在上下文中注意工作区结构。
7. 合并侦察报告。估计 token 数量：`total_report_lines × 5`。如果 >100K 估计 tokens → 在传递下游之前汇总合并的报告。

**输出：** `✓ 第 1 阶段：侦察 —— 分析了 [N] 个文件，[M] 个目录，[K] LOC`

## 第 2 阶段：分析 —— 结构检测 + 分类

1. 从侦察报告中检测**项目类型**：库、web 应用、CLI 工具、API 服务器、基础设施、monorepo
2. 检测**技术栈**：语言、框架、构建工具、测试运行器
3. 检测**现有文档结构：** `ls docs/*.md 2>/dev/null`
4. 计算**过时差距：**
   - 最后代码提交：`git log -1 --format='%ci' -- $(git ls-files '*.ts' '*.js' '*.py' '*.go' '*.rs' '*.java' '*.rb' | head -1) 2>/dev/null`
   - 最后文档提交：`git log -1 --format='%ci' -- docs/ 2>/dev/null`
   - 两者之间的天数差距

**模式特定行为：**
- **Init：** 项目类型决定要创建哪些文档（第 3 阶段）
- **Update：** 过时情况 + 更改区域决定更新优先级
- **Check：** 过时情况 + 验证 = 健康报告（第 5 阶段输出报告，然后停止）
- **Summarize：** 项目类型塑造摘要章节

**输出：** `✓ 第 2 阶段：分析 —— [type] 项目，[N] 个现有文档，过时：[X] 天`

## 第 3 阶段：映射 —— 动态文档发现 + 差距分析

### Init 模式 —— 确定要创建的文档

**始终创建：**
- `docs/project-overview-pdr.md` —— 项目概述和 PDR
- `docs/codebase-summary.md` —— 带文件清单的代码库摘要
- `docs/code-standards.md` —— 代码库结构和代码标准
- `docs/system-architecture.md` —— 系统架构
- 根目录的 `README.md`（创建或更新，最多 300 行）

**有条件创建（基于第 2 阶段的项目信号）：**
- `docs/deployment-guide.md` —— 如果检测到 Dockerfile、CI 配置（`.github/workflows`、`.gitlab-ci.yml`）、部署脚本或云配置
- `docs/design-guidelines.md` —— 如果检测到 UI 组件、CSS/样式文件或前端框架
- `docs/project-roadmap.md` —— 如果项目有里程碑、问题或 TODO 跟踪
- `docs/api-reference.md` —— 如果检测到 API 路由、控制器、解析器或 OpenAPI/Swagger 规范。包括带方法、路径、描述、请求/响应形状的端点目录
- `docs/testing-guide.md` —— 如果检测到测试目录（`tests/`、`__tests__/`、`spec/`）、测试配置（jest.config、vitest.config、pytest.ini）或 CI 测试步骤。记录测试策略、如何运行测试、覆盖率预期、fixture 模式
- `docs/configuration-guide.md` —— 如果检测到 `.env.example`、`config/` 目录、功能标志或环境特定配置。记录所有环境变量、配置键及其用途
- `docs/changelog.md` —— 使用约定提交解析从 `git log --oneline --no-merges -50` 生成。按类型分组（feat、fix、docs、refactor）。仅在 init 时；update 模式追加新条目

### Update 模式 —— 并行读取现有文档

**你（主 agent）必须生成读取器** —— 子 agent 不能生成子 agent。

1. 动态发现文档：`ls docs/*.md 2>/dev/null`
2. **过滤：** 仅 `*.md` 文件 —— 跳过二进制文件（.pdf、.png、.drawio）
3. 计数 + LOC：`wc -l docs/*.md 2>/dev/null | sort -rn`
4. **按数量的策略：**
   - **0 个文件：** 通过 AskUserQuestion 警告："未发现文档。切换到 init 模式？[是/取消]"。如果是 → 作为 init 重新启动。如果取消 → 停止。
   - **1-3 个文件：** 跳过并行读取，docs-manager 直接读取
   - **4-6 个文件：** 生成 2-3 个 `Explore` agent
   - **7+ 个文件：** 生成 4-5 个 `Explore` agent（最多 5 个）
5. **上下文预算：** 如果总文档 LOC >5000 → 在 docs-manager 提示中警告摘要
6. 按 LOC 分配（较大文件获得专用 agent）
7. **Explore agent 输出契约：**
   ```
   "读取这些 markdown 文档。对于每个文件，以完全以下格式返回：
   ## {filename}
   **Purpose:** 一行摘要
   **Key sections:** 主要标题的项目符号列表
   **Needs update:** 基于内容可能过时或不完整的区域

   Files: {list}"
   ```
8. 将 Explore 结果合并到上下文中

**选择性更新：** 如果提供了 `--file <name>` → 仅限于该单个文件，跳过并行读取。

### Check 模式 —— 仅清单

1. 列出所有文档及 LOC：`wc -l docs/*.md 2>/dev/null | sort -rn`
2. 获取每个文件的最后修改日期：`stat -f '%Sm' -t '%Y-%m-%d' docs/*.md 2>/dev/null`（macOS）或 `stat -c '%y' docs/*.md 2>/dev/null`（Linux）
3. 报告哪些标准文档类型存在 vs 缺少（信息性，不是规范性）
4. → 直接进入第 5 阶段进行验证（跳过第 4 阶段）

### Summarize 模式 —— 读取摘要上下文

1. 如果存在读取 `docs/codebase-summary.md`（如果缺少则创建）
2. 如果带 `--scan` 标志：使用第 1 阶段的合并侦察报告
3. 如果没有 `--scan`：仅读取现有 `docs/*.md` 以获取交叉引用上下文
4. 如果提供了 `--topics <list>`：专注于这些主题

**输出：** `✓ 第 3 阶段：映射 —— 要创建/更新的 [N] 个文档，识别了 [M] 个差距`

## 第 4 阶段：生成 —— 生成 docs-manager Agent

**关键：** 通过 Task 工具生成 `docs-manager` agent，附带所有收集的上下文。不要等待用户输入。

**模式特定：**
- **Init：** 创建第 3 阶段确定的所有文档
- **Update：** 更新所有发现的 `docs/*.md` + 用户的自定义文档
- **Check：** 跳过（只读 —— 跳到第 5 阶段）
- **Summarize：** 仅创建/更新 `docs/codebase-summary.md`

### 预生成

确保目标目录存在：`mkdir -p docs/`

### docs-manager 提示模板

在 agent 提示中包含以下所有内容：

1. **合并的侦察报告**（如果估计 >100K tokens 则汇总）
2. **文档读取结果**（来自第 3 阶段 Explore agent —— 仅 Update 模式）
3. **Git-diff 提示**（来自第 1 阶段 —— 仅 Update 模式）
4. **项目类型 + 技术栈**（来自第 2 阶段）
5. **Monorepo 结构**（如果在第 1 阶段检测到）
6. **文件列表：** 要创建/更新的所有文档的显式列表
7. **约束：** 每个文档文件必须保持在 `{docs.maxLoc}` 行以下（默认：800）
8. **约束：** README 必须保持在 300 行以下
9. **指令（Init）：** "根据检测到的项目类型调整文档内容。不要生成通用样板。"
10. **指令（Update）：** "保留用户的自定义文档结构和内容。更新信息，不要重组。"
11. **指令（Mermaid）：** "在 `system-architecture.md` 中包含 Mermaid 图表 —— 至少：组件关系图、数据流图和服务依赖图。使用 \`\`\`mermaid 代码块。对于 API 项目，添加请求流图。对于前端，添加组件层次结构。"
12. **指令（依赖）：** "在 `codebase-summary.md` 中，包含 **Key Dependencies** 章节，列出前 10-15 个依赖，包括：包名、版本、用途（一行）以及是运行时还是开发依赖。从 package.json/requirements.txt/Cargo.toml 中解析。"
13. **指令（交叉引用）：** "在相关文档之间添加'另见'链接。示例：system-architecture.md 应链接到 api-reference.md 以获取端点详情，code-standards.md 应链接到 testing-guide.md 以获取测试模式。使用相对 markdown 链接：`[API Reference](api-reference.md)`。"
14. **指令（格式）：** 如果设置了 `--format` 标志，以指定格式而非 Markdown 输出。目前支持：`markdown`（默认）。计划中：`confluence`、`rst`、`html`。

### 附加请求传递

```
<additional_requests>
  $ARGUMENTS（已去除标志）
</additional_requests>
```

**输出：** `✓ 第 4 阶段：生成 —— [N] 个文档已创建/更新`

## 第 5 阶段：验证 —— 机械验证

### 生成后清单

1. 列出文件：`ls docs/*.md 2>/dev/null`
2. 与预期文件（来自第 3 阶段映射）比较
3. 标记：缺少预期文件、意外的新文件（信息性）

### 脚本验证

1. 检查脚本是否存在：`[ -f "$HOME/.claude/scripts/validate-docs.cjs" ]`
2. 如果存在：运行 `node $HOME/.claude/scripts/validate-docs.cjs docs/`
3. 执行的检查：代码引用是否存在、内部链接是否解析、配置键是否真实、markdown 语法是否有效
4. 显示验证报告（列出警告）
5. 如果脚本缺失：跳过并注意"未找到验证脚本 —— 跳过脚本验证"

### 大小检查

1. `wc -l docs/*.md README.md 2>/dev/null | sort -rn`
2. 使用会话上下文中的 `docs.maxLoc`（默认：800）
3. 标记超过限制的文件，附带 delta（例如 "system-architecture.md: 923 lines, 123 over limit"）

### 计算指标

```
validation_score = (docs_passing_all_checks / total_docs) × 100
```

**决策：**
- 100% → 跳过第 6 阶段，进入第 7 阶段
- <100% → 进入第 6 阶段（修复循环）
- 设置了 `--no-fix` 标志 → 接受当前状态，进入第 7 阶段

### Check 模式：健康报告（然后停止）

如果模式是 `check`，输出健康报告并停止：

```
=== Documentation Health Report ===
Status: [Healthy | Needs attention | Stale]

Files: [N] docs found, [M] total LOC
Staleness: [Fresh (<7d) | Stale (7-30d) | Very stale (>30d)] — [X] days behind code

| File | LOC | Last Modified | Over Limit? | Valid? |
|------|-----|--------------|-------------|--------|
| ... | ... | ... | ... | ... |

Validation: [N] warnings
[list warnings if any]

Coverage: [list present vs missing standard doc types]

Recommendation: [action to take]
```

**check 报告后停止。** 不要继续进入第 6-8 阶段。

**输出：** `✓ 第 5 阶段：验证 —— [N]% 通过率，[M] 个警告`

## 第 6 阶段：修复 —— 验证-修复循环（AUTORESEARCH 核心）

**仅当 `validation_score < 100%` 且未设置 `--no-fix` 时进入。**

这是应用于文档的核心 autoresearch 迭代模式。

### 修复循环

```
FIX_ITERATION = 0
MAX_FIX_ITERATIONS = 3

LOOP:
  1. 收集验证失败：(file, issue_type, severity, details)
  2. 使用以下内容重新生成 docs-manager：
     - 原始生成上下文（来自第 4 阶段）
     - 带有要修复的特定问题的验证报告
     - 指令："仅修复下面标记的问题。不要重写整个文档。"
  3. 重新运行第 5 阶段验证检查
  4. FIX_ITERATION += 1
  5. 决策：
     - validation_score = 100% → 保留，进入第 7 阶段
     - validation_score 改善且 FIX_ITERATION < MAX → 重试（循环）
     - validation_score 未改善或 FIX_ITERATION >= MAX → 带警告接受，进入第 7 阶段
  6. 记录修复尝试到结果
```

### 按问题类型分类的修复策略

| 问题 | 修复策略 |
|-------|-------------|
| 损坏的代码引用 | grep 代码库以找到正确路径/名称，更新引用 |
| 损坏的内部链接 | 检查 docs/ 以找到正确文件名，修复链接 |
| 无效的配置键 | 搜索项目配置文件，更正键名 |
| 超大文件 | 拆分为专注的子文档或修剪冗余章节 |
| 缺少必需章节 | 从侦察上下文生成章节 |

**输出：** `✓ 第 6 阶段：修复 —— 在 [M] 次迭代中解决了 [N] 个问题` 或 `⚠ 第 6 阶段：3 次尝试后剩余 [N] 个警告`

## 第 7 阶段：最终化 —— 清单 + 摘要

1. **Git diff 摘要：** `git diff --stat docs/ README.md 2>/dev/null`
2. **报告：**
   - 创建的文件（新）
   - 更新的文件（更改）
   - 未更改的文件
   - 总文档数 + LOC
3. **大小合规：** 列出仍超出限制的文件
4. **Summarize 模式特殊处理：** 如果 `codebase-summary.md` 超过 `maxLoc` → 修剪到基本章节

**输出：** `✓ 第 7 阶段：最终化 —— [N] 个文件就绪`

## 第 8 阶段：记录 —— 记录结果

### 结果文件

追加到输出目录中的 `learn-results.tsv`：

```tsv
iteration	mode	docs_generated	docs_updated	validation_score	fix_iterations	learn_score	duration_s
1	init	7	0	100	1	95	45
2	update	0	5	85	2	78	62
```

### 每 5 次迭代进度报告（如果有界）

```
=== Learn Progress (iteration N) ===
Docs generated: [X] | Docs updated: [Y]
Validation score: [Z]% (target: 100%)
Fix iterations used: [A]/[B]
Coverage: [C]/[D] core docs present
Learn score: [S]
```

### 最终摘要（完成或迭代限制时）

将 `summary.md` 写入输出目录：
- 使用的模式、范围、深度
- 基线状态 → 最终状态
- 创建/更新的文档及一行描述
- 验证分数轨迹
- Learn score
- 剩余警告（如果有）
- 推荐的后续步骤

## 标志

| 标志 | 用途 | 默认值 |
|------|---------|---------|
| `--mode <mode>` | 操作：init、update、check、summarize | 从 docs/ 状态自动检测 |
| `--scope <glob>` | 将代码库学习限制到特定目录/文件 | 全部 |
| `--depth <level>` | 文档全面性：quick、standard、deep | standard |
| `--scan` | 在 summarize 模式中强制新鲜代码库侦察 | false |
| `--topics <list>` | 专注摘要于特定主题 | 全部 |
| `--file <name>` | 选择性更新 —— 目标单个文档文件 | 所有文档 |
| `--no-fix` | 跳过验证-修复循环（接受第一次尝试） | false |
| `--format <fmt>` | 输出格式：`markdown`（默认）。计划中：`confluence`、`rst`、`html` | markdown |

## 综合指标

```
learn_score = (validation_score% × 0.5)
            + (docs_coverage% × 0.3)
            + (size_compliance% × 0.2)

其中：
  validation_score = passing_docs / total_docs × 100
  docs_coverage = existing_core_docs / expected_core_docs × 100
  size_compliance = docs_under_limit / total_docs × 100
```

| 分数 | 评级 |
|-------|--------|
| 90-100 | 优秀 —— 文档全面且有效 |
| 70-89 | 良好 —— 有少量差距或警告 |
| <70 | 需要改进 —— 显著差距或验证失败 |

## 不要做的事 —— 反模式

| 反模式 | 为什么错 | 应该这样做 |
|---|---|---|
| 不先侦察就生成文档 | 产生与现实脱节的幻觉内容 | 始终侦察 → 学习实际结构 → 然后生成 |
| 硬编码预期文档文件列表 | 遗漏用户的自定义文档，文件重命名时出错 | 动态发现：运行时扫描 `docs/*.md` |
| 跳过对新生成文档的验证 | "新文档不会有错误"是错的 —— LLM 会幻觉引用 | 始终验证。Init 和 update 都运行第 5 阶段 |
| 无限重试验证-修复循环 | 3 次尝试后回报递减，浪费 tokens | 限制在 3 次重试，带警告接受 |
| 不限定范围就侦察整个 monorepo | 上下文溢出，大量 token 浪费 | 早期检测 monorepo，建议用户使用 `--scope` |
| 为库生成 deployment-guide.md | 不相关的文档侵蚀对所有生成内容的信任 | 仅在检测到项目信号时创建有条件的文档 |
| 在 update 时覆盖用户的自定义文档 | 破坏手动工作，违背信任 | 发现自定义文档，保留其结构，仅更新内容 |
| 在 check 模式下运行后修改文件 | Check 是严格只读的诊断 | 用 update 模式进行修改 |

## 输出目录

```
learn/{YYMMDD}-{HHMM}-{slug}/
├── learn-results.tsv     # 迭代日志（tsv）
├── summary.md            # 执行摘要
├── validation-report.md  # 最后的验证输出
└── scout-context.md      # 合并的侦察报告（参考）
```

**生成/更新的文档直接放入 `docs/`** —— 不放入 learn/ 输出文件夹。
**learn/ 是审计跟踪** —— 记录学习了什么、验证了什么和修复了什么。

## 链式模式

```bash
# 学习代码库，然后进行安全审计
/autoresearch:learn --mode init
/autoresearch:security

# 学习变更，然后预测问题
/autoresearch:learn --mode update
/autoresearch:predict --scope src/**

# 检查健康，如果过时则更新
/autoresearch:learn --mode check
# 如果报告显示"Stale" →
/autoresearch:learn --mode update

# 学习然后将文档作为 PR 发布
/autoresearch:learn --mode update
/autoresearch:ship --type code-pr

# 完整质量流水线
/autoresearch:learn --mode init
/autoresearch:scenario --domain software
/autoresearch:security
/autoresearch:ship
```
