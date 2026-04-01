# /autoresearch:learn — 代码库文档引擎

自主文档引擎。侦察你的代码库，学习其结构和模式，生成或刷新全面的文档，然后验证并迭代修复，直到文档与实际情况匹配。

---

## 工作原理

每次运行遵循 8 阶段流水线：

```
Scout → Analyze → Map → Generate → Validate → Fix → Finalize → Log
```

1. **Scout** — 并行侦察整个代码库（文件、代码行数、依赖项、monorepo 检测）
2. **Analyze** — 分类项目类型（Web 应用、CLI、API、库），检测技术栈，计算陈旧度差距
3. **Map** — 发现现有文档，识别缺口，决定创建或更新什么
4. **Generate** — 生成携带所有已收集上下文的 `docs-manager` Agent 来编写或刷新文档
5. **Validate** — 机械检查：损坏的引用、无效链接、错误的配置键、过大的文件
6. **Fix** — 重新运行 `docs-manager` 仅针对失败的检查（最多 3 次迭代）
7. **Finalize** — Git diff 摘要、文件清单、大小合规报告
8. **Log** — 将结果追加到 `learn-results.tsv` + 写入 `summary.md`

生成的文档直接落入 `docs/`。`learn/` 目录仅作为审计追踪。

---

## 4 种模式

| 模式 | 执行内容 | 何时使用 |
|------|-------------|-------------|
| `init` | 从零侦察，创建所有核心文档 + 条件文档 | 新项目，还没有文档 |
| `update` | 读取现有文档，识别变更内容，刷新内容 | 文档存在但可能已陈旧 |
| `check` | 只读健康审计——不写入文件 | 发布前、快速状态检查 |
| `summarize` | 仅创建/更新 `codebase-summary.md` | 新人入职、快速了解项目 |

自动检测：若 `docs/` 中有 0 个文件 → 默认使用 `init`。若文档存在 → 默认使用 `update`。

---

## 交互式设置

不带标志运行 `/autoresearch:learn` 时，Claude 会先进行快速预扫描（统计现有文档数量、检查 git 陈旧度、检测项目类型），然后在单个提示中提出 4 个问题：

| # | 问题 | 选项 |
|---|----------|---------|
| 1 | 要执行什么文档操作？ | Init / Update / Check / Summarize（根据状态预选推荐项） |
| 2 | 代码库的哪些部分？ | 检测到的顶层目录作为 glob + "全部" |
| 3 | 需要多全面？ | Quick（仅概览）/ Standard（所有核心文档）/ Deep（+ 部署、设计、API 参考） |
| 4 | 准备好开始了吗？ | 启动 / 编辑配置 / 取消 |

若提供了 `--mode` 加至少一个其他标志，则完全跳过设置，Claude 立即开始。

---

## 标志

| 标志 | 用途 | 默认值 |
|------|---------|---------|
| `--mode <mode>` | init、update、check、summarize | 从 docs/ 状态自动检测 |
| `--scope <glob>` | 将代码库学习限制于特定目录 | 全部 |
| `--depth <level>` | quick、standard、deep | standard |
| `--file <name>` | 选择性更新——针对单个文档文件 | 所有文档 |
| `--scan` | 在 summarize 模式下强制全新侦察 | false |
| `--topics <list>` | 将 summarize 聚焦于特定主题 | 所有主题 |
| `--no-fix` | 接受第一次生成的文档，跳过验证修复循环 | false |
| `--format <type>` | 输出格式：`markdown`（默认）、`html`、`json`、`rst` | markdown |

---

## 示例

### 1. 交互式（无参数）

```
/autoresearch:learn
```

Claude 预扫描，然后提出 4 个问题。最少可行用法——直接运行并回答提示即可。

---

### 2. 为新项目初始化文档

```
/autoresearch:learn --mode init
```

侦察整个代码库，创建 `docs/project-overview-pdr.md`、`docs/codebase-summary.md`、`docs/code-standards.md`、`docs/system-architecture.md` 和 `README.md`。若检测到 Dockerfile/CI，条件性地添加 `docs/deployment-guide.md`；若检测到前端，添加 `docs/design-guidelines.md`；若检测到里程碑追踪，添加 `docs/project-roadmap.md`。

### 3. Sprint 后刷新文档

```
/autoresearch:learn --mode update
```

并行读取现有文档，根据近期 git 变更识别陈旧章节，在保留自定义结构的同时更新内容。

### 4. 发布前快速健康检查

```
/autoresearch:learn --mode check
```

只读。返回带有陈旧状态、文件大小、验证警告和核心文档类型覆盖情况的健康报告。不修改任何文件。

### 5. 仅生成代码库摘要

```
/autoresearch:learn --mode summarize
```

创建或刷新 `docs/codebase-summary.md`。适合为新团队成员入职或分享项目快照。

### 6. 将学习范围限定于一个模块

```
/autoresearch:learn --mode update --scope src/api/**
```

仅侦察并更新 API 模块的文档。当某个子系统发生了重大变更而你不想重新处理整个代码库时使用。

### 7. 更新单个文档

```
/autoresearch:learn --mode update --file system-architecture.md
```

精确针对一个文件。读取当前内容，重新侦察相关代码，仅更新该文档。当架构发生变化但其他一切都是最新的时，这是最快的路径。

### 8. 含部署覆盖的深度文档

```
/autoresearch:learn --mode init --depth deep
```

无论自动检测信号如何，生成所有核心文档加上 `deployment-guide.md`、`design-guidelines.md` 和 `project-roadmap.md`。在重大发布或交接前使用。

### 9. 基于 diff 的有针对性更新

```
/autoresearch:learn --mode update
```

在 `update` 模式下运行时，Claude 自动将现有文档与当前代码库进行 diff，只重新生成陈旧的章节。没有相关代码变更的文件被完全跳过，使更新更快、更精准。

### 10. 以不同格式生成文档

```
/autoresearch:learn --mode init --format rst
```

以 reStructuredText 而非 Markdown 输出文档。支持 `markdown`、`html`、`json` 和 `rst`。适用于使用 Sphinx 或其他非 Markdown 文档系统的项目。

### 11. 跳过修复循环进行快速处理

```
/autoresearch:learn --mode update --no-fix
```

接受第一次生成的文档而不运行验证修复循环。更快，但可能留下损坏的引用。适合你计划手动审阅的探索性更新。

### 12. 聚焦于特定主题的摘要

```
/autoresearch:learn --mode summarize --scan --topics "authentication, payments, rate-limiting"
```

强制全新侦察，然后生成限定于这些主题的摘要。适合向新贡献者解释特定子系统。

---

## 输出——learn/ 目录结构

```
learn/{YYMMDD}-{HHMM}-{slug}/
├── learn-results.tsv      # 迭代日志——每次运行一行
├── summary.md             # 学习内容的执行摘要
├── validation-report.md   # 带警告的最新验证输出
└── scout-context.md       # 合并的侦察报告供参考
```

生成和更新的文档直接进入 `docs/`——而不是这里。`learn/` 目录是审计追踪。

---

## 综合指标——Learn Score

每次运行后，Claude 计算单一 learn score：

```
learn_score = (validation_score × 0.5)
            + (docs_coverage × 0.3)
            + (size_compliance × 0.2)

其中：
  validation_score = passing_docs / total_docs × 100
  docs_coverage    = existing_core_docs / expected_core_docs × 100
  size_compliance  = docs_under_limit / total_docs × 100
```

| 分数 | 评级 |
|-------|--------|
| 90–100 | 优秀——文档全面且有效 |
| 70–89 | 良好——存在小缺口或警告 |
| <70 | 需要改进——存在重大缺口或验证失败 |

分数被记录到 `learn-results.tsv`，便于随时间追踪文档健康状况。

---

## 条件文档（v1.8.1）

除 5 个核心文档外，learn 自动检测信号，并在相关时生成额外文档：

| 条件文档 | 检测信号 |
|----------------|-----------------|
| `docs/api-reference.md` | API 路由、控制器、解析器、OpenAPI/Swagger 规格 |
| `docs/testing-guide.md` | 测试目录、测试配置文件、CI 测试步骤 |
| `docs/configuration-guide.md` | `.env.example`、`config/` 目录、功能标志 |
| `docs/changelog.md` | Git 历史（`git log --oneline --no-merges -50`） |
| `docs/deployment-guide.md` | Dockerfile、CI 配置、部署脚本 |
| `docs/design-guidelines.md` | 前端组件、CSS/样式框架 |
| `docs/project-roadmap.md` | 里程碑追踪、TODO 文件、issue 引用 |

### 架构图

`system-architecture.md` 现在自动包含 **Mermaid 图**——组件关系、数据流和依赖图以代码块形式渲染。无需手动绘图。

### 依赖文档

`codebase-summary.md` 现在包含**关键依赖项**章节，列出主要库/框架及其用途、版本和许可证。

### 交叉引用链接

所有生成的文档都包含相关文档之间的**"参见"**链接——例如，当 API 路由被记录时，`system-architecture.md` 链接到 `api-reference.md`；`testing-guide.md` 链接到 `code-standards.md` 以了解测试规范。

---

## 链接模式

### learn → security
先学习代码库，使安全审计拥有准确的上下文：

```bash
/autoresearch:learn --mode init
/autoresearch:security
```

### learn → predict
了解近期变更，然后预测新 bug 可能在哪里：

```bash
/autoresearch:learn --mode update
/autoresearch:predict --scope src/**
```

### check → update
使用 check 查看文档是否需要改进，然后仅在陈旧时更新：

```bash
/autoresearch:learn --mode check
# 若报告显示"Stale" →
/autoresearch:learn --mode update
```

### learn → ship
更新文档，然后开启包含变更的 PR：

```bash
/autoresearch:learn --mode update
/autoresearch:ship --type code-pr
```

### 完整质量流水线

```bash
/autoresearch:learn --mode init
/autoresearch:scenario --domain software
/autoresearch:security
/autoresearch:ship
```

---

## 技巧

**在大型代码库上运行 `update` 前先运行 `check`。** 健康报告显示哪些文档已陈旧以及陈旧了多少天——从那里使用 `--file` 缩小更新范围。

**在 monorepo 上使用 `--scope`。** 若代码库有超过 10,000 个文件，Claude 会发出警告。使用 `--scope packages/api/**` 或类似路径来避免上下文溢出。

**`--no-fix` 是为了速度，而非质量。** 验证修复循环捕获幻觉引用。仅对你计划手动审阅的探索性处理跳过它。

**`update` 保留你的结构。** Claude 在生成前读取现有文档——它更新内容，而非布局。你的自定义章节得以保留。

**`check` 是严格只读的。** 它从不写入任何文件。随时可以安全运行，包括在 CI 中。

---

## 反模式

| 反模式 | 为何错误 | 应该这样做 |
|---|---|---|
| 在没有文档的项目上运行 `update` | 无内容可更新 → 产生空 diff | 先使用 `init` |
| 使用 `check` 然后期望文件变更 | check 是只读的——它从不写入 | 需要变更时使用 `update` |
| 在有现有文档的项目上再次运行 `init` | 覆盖你的自定义内容 | 使用 `update` 保留现有工作 |
| 将 `init` 范围限定于单个子目录 | 核心文档需要完整代码库上下文 | 在 `update` 模式下使用 `--scope`，而非 `init` |
| 在 50k 文件的 monorepo 上跳过 `--scope` | 上下文溢出、token 浪费 | 将范围限定于你关心的包或模块 |

---

## 常见问题

**Q：`update` 与重新运行 `init` 有何不同？**
update 先读取现有文档，然后手术式地刷新陈旧章节，同时保留结构和自定义添加内容。init 从头生成并忽略现有内容。

**Q：什么算作"核心文档"？**
五个始终创建的文档：`project-overview-pdr.md`、`codebase-summary.md`、`code-standards.md`、`system-architecture.md` 和 `README.md`。部署指南、设计指南和路线图是条件性的。当检测到信号时会生成额外的条件文档——参见下方的"条件文档"。

**Q：为什么验证在修复循环后仍显示警告？**
某些问题需要人工判断——模糊的损坏引用、出现在多个位置的配置键。Claude 在 `summary.md` 中列出这些问题并提供建议，而不是猜测。

**Q：我可以在 CI 中运行 `:learn` 吗？**
可以。使用 `--mode check` 进行只读健康门控，或使用 `--mode update --no-fix` 进行快速自动刷新。`learn-results.tsv` 可解析用于 CI 报告。

**Q：若侦察发现很少的代码会怎样？**
Claude 会停止并警告你验证源文件是否存在，或使用 `--scope` 缩小范围。它不会从空扫描中生成文档。

---

<div align="center">

**[Guide Index](README.md)** | **[Chains & Combinations](chains-and-combinations.md)** | **[/autoresearch:scenario](autoresearch-scenario.md)**

</div>
