# 为 Autoresearch 做贡献

感谢你希望让 autoresearch 变得更好。无论是修复错别字、添加示例、创建新子命令，还是改进循环协议——本指南都能帮你快速上手。

## 快速开始

Autoresearch 是由 Claude Code 从 `skills/` 和 `commands/` 目录中发现的 Markdown 文件。无需构建步骤，无需编译——编辑 `.md` 文件，调用 skill，即可看到你的更改生效。

```bash
# 1. 克隆仓库
git clone https://github.com/uditgoenka/autoresearch.git
cd autoresearch

# 2. 复制到本地 Claude Code（用于测试）
cp -r claude-plugin/skills/autoresearch ~/.claude/skills/autoresearch
cp -r claude-plugin/commands/autoresearch ~/.claude/commands/autoresearch
cp claude-plugin/commands/autoresearch.md ~/.claude/commands/autoresearch.md

# 3. 或使用符号链接进行实时编辑（推荐用于开发）
ln -s $(pwd)/claude-plugin/skills/autoresearch ~/.claude/skills/autoresearch
ln -s $(pwd)/claude-plugin/commands/autoresearch ~/.claude/commands/autoresearch
ln -s $(pwd)/claude-plugin/commands/autoresearch.md ~/.claude/commands/autoresearch.md
```

开发完成后，将符号链接替换为稳定副本：
```bash
rm ~/.claude/skills/autoresearch ~/.claude/commands/autoresearch ~/.claude/commands/autoresearch.md
cp -r claude-plugin/skills/autoresearch ~/.claude/skills/autoresearch
cp -r claude-plugin/commands/autoresearch ~/.claude/commands/autoresearch
cp claude-plugin/commands/autoresearch.md ~/.claude/commands/autoresearch.md
```

## 仓库结构

```
autoresearch/
├── README.md                                      ← 项目概述 + 快速上手
├── .gitignore                                     ← 排除本地 .claude/ 状态
├── .claude-plugin/
│   └── marketplace.json                           ← 插件市场清单（来源：./claude-plugin）
├── claude-plugin/                                 ← 分发包——用户安装的内容
│   ├── .claude-plugin/
│   │   └── plugin.json                            ← 插件元数据 + 版本
│   ├── commands/
│   │   ├── autoresearch.md                        ← 主 /autoresearch 命令
│   │   └── autoresearch/
│   │       ├── plan.md                            ← /autoresearch:plan 注册
│   │       ├── security.md                        ← /autoresearch:security 注册
│   │       ├── ship.md                            ← /autoresearch:ship 注册
│   │       ├── debug.md                           ← /autoresearch:debug 注册
│   │       ├── fix.md                             ← /autoresearch:fix 注册
│   │       ├── scenario.md                        ← /autoresearch:scenario 注册
│   │       ├── predict.md                         ← /autoresearch:predict 注册
│   │       └── learn.md                           ← /autoresearch:learn 注册
│   └── skills/
│       └── autoresearch/
│           ├── SKILL.md                           ← 主 skill（由 Claude Code 加载）
│           └── references/
│               ├── autonomous-loop-protocol.md    ← 8 阶段循环协议
│               ├── core-principles.md             ← 7 条通用原则
│               ├── plan-workflow.md               ← Plan 向导协议
│               ├── security-workflow.md           ← 安全审计协议
│               ├── ship-workflow.md               ← Ship 工作流协议
│               ├── debug-workflow.md              ← Debug 循环协议
│               ├── fix-workflow.md                ← Fix 循环协议
│               ├── scenario-workflow.md           ← 场景探索协议
│               ├── predict-workflow.md            ← 多角色群体预测工作流
│               ├── learn-workflow.md              ← Learn/文档引擎协议
│               └── results-logging.md             ← TSV 追踪格式
├── .claude/                                       ← 本地开发（gitignore，autoresearch 除外）
│   ├── commands/autoresearch/                     ← 命令的开发副本
│   └── skills/autoresearch/                       ← skill 的开发副本
├── guide/                                         ← 综合指南——每个命令一份
│   ├── README.md                                  ← 指南索引
│   ├── getting-started.md                         ← 安装、核心概念、FAQ
│   ├── autoresearch.md                            ← 自主循环
│   ├── autoresearch-plan.md                       ← 设置向导
│   ├── autoresearch-debug.md                      ← Bug 猎手
│   ├── autoresearch-fix.md                        ← 错误清除器
│   ├── autoresearch-security.md                   ← 安全审计器
│   ├── autoresearch-ship.md                       ← 发布工作流
│   ├── autoresearch-scenario.md                   ← 场景探索器
│   ├── autoresearch-predict.md                    ← 多角色群体预测
│   ├── autoresearch-learn.md                      ← 文档引擎
│   ├── chains-and-combinations.md                 ← 多命令流水线
│   ├── examples-by-domain.md                      ← 按领域划分的真实案例
│   ├── advanced-patterns.md                       ← Guards、MCP、CI/CD、FAQ
│   └── scenario/                                  ← 场景专用指南
│       └── README.md                              ← 场景指南索引
├── COMPARISON.md                                  ← 与其他方案的功能对比
├── CONTRIBUTING.md                                ← 你正在阅读此文件
├── LICENSE                                        ← MIT 许可证
└── scripts/
    ├── release.sh                                 ← 发布脚本（版本号升级 + PR + tag）
    └── release.md                                 ← 发布流程文档
```

### 各文件说明

| 文件 | 用途 | 何时编辑 |
|------|---------|-------------|
| `SKILL.md` | 主入口点。子命令路由、设置阶段、循环伪代码、领域表。 | 添加子命令、更改激活触发器、更新循环行为时 |
| `references/autonomous-loop-protocol.md` | 包含各阶段规则的 8 阶段循环协议。 | 更改循环工作方式（审查、构想、修改、提交、验证、守卫、决策、记录）时 |
| `references/core-principles.md` | Karpathy autoresearch 的 7 条通用原则。 | 精炼原则或添加新原则时 |
| `references/plan-workflow.md` | `/autoresearch:plan` 向导协议。 | 更改规划流程、问题类型、指标建议时 |
| `references/security-workflow.md` | `/autoresearch:security` 审计协议。 | 添加 OWASP 检查、红队角色、报告结构时 |
| `references/ship-workflow.md` | `/autoresearch:ship` 发布工作流。 | 添加发布类型、检查清单、回滚操作时 |
| `references/debug-workflow.md` | `/autoresearch:debug` Bug 猎杀协议。 | 添加调查技术、Bug 模式、领域检查清单时 |
| `references/fix-workflow.md` | `/autoresearch:fix` 错误修复协议。 | 添加修复策略、反模式、特定语言模式时 |
| `references/scenario-workflow.md` | `/autoresearch:scenario` 场景探索。 | 添加领域、维度、输出格式时 |
| `references/predict-workflow.md` | `/autoresearch:predict` 多角色群体预测工作流（751 行）。 | 添加预测角色、置信度模型、输出格式时 |
| `references/learn-workflow.md` | `/autoresearch:learn` 文档引擎协议。 | 添加文档类型、验证检查、生成模板时 |
| `references/results-logging.md` | TSV 日志格式和报告规则。 | 更改日志列、摘要格式、报告间隔时 |
| `claude-plugin/commands/autoresearch/*.md` | 子命令注册文件。 | 添加新子命令时（创建 `/autoresearch:name` 斜杠命令） |
| `claude-plugin/.claude-plugin/plugin.json` | 插件元数据 + 版本。 | 版本号升级时（使用 `scripts/release.sh`） |
| `README.md` | 公开概述、命令表、快速上手。 | 添加功能、更新命令、记录变更时 |
| `guide/*.md` | 各命令指南、示例、高级模式。 | 添加场景、命令组合、领域示例时 |
| `guide/scenario/` | 场景专用指南和领域示例。 | 添加场景领域、边缘案例模式时 |
| `COMPARISON.md` | 与其他方案的功能对比。 | 更新子命令数量、向对比表添加新功能时 |

## 可贡献的内容

### 高价值贡献

| 类型 | 示例 | 难度 |
|------|----------|-----------|
| **新领域示例** | 添加到 `guide/examples-by-domain.md` | 简单 |
| **验证脚本模板** | 常见指标的可复用脚本 | 简单 |
| **Bug 修复** | 循环边缘案例、错误行为 | 中等 |
| **新子命令** | `/autoresearch:refactor`、`/autoresearch:test` | 中等 |
| **新发布类型** | 为 `/autoresearch:ship` 添加额外检查清单类型 | 中等 |
| **OWASP/STRIDE 补充** | 为 `/autoresearch:security` 添加新安全检查 | 中等 |
| **新场景领域** | 为 `/autoresearch:scenario` 添加额外领域模板 | 中等 |
| **协议改进** | 更好的卡住检测、更智能的构想 | 困难 |
| **MCP 集成模式** | 数据库、API、分析验证示例 | 困难 |

### 低价值（请勿提交）

- 在没有功能性变更的情况下重新格式化或重构现有文件
- 添加解释显而易见内容的注释
- 更改命名约定或风格
- 仅含空白字符的更改

## 日常工作流

```bash
# 1. Fork 并克隆
gh repo fork uditgoenka/autoresearch --clone
cd autoresearch

# 2. 创建功能分支
git checkout -b feat/your-feature-name

# 3. 符号链接用于实时测试
ln -s $(pwd)/claude-plugin/skills/autoresearch ~/.claude/skills/autoresearch
ln -s $(pwd)/claude-plugin/commands/autoresearch ~/.claude/commands/autoresearch
ln -s $(pwd)/claude-plugin/commands/autoresearch.md ~/.claude/commands/autoresearch.md

# 4. 做出你的修改
# 编辑 skill 文件、引用文件、命令、文档等

# 5. 在 Claude Code 中测试（通过符号链接，修改实时生效）
# 在任意项目中打开 Claude Code 并调用相关命令

# 6. 以规范格式提交
git add -A
git commit -m "feat: add guard rework timeout after 60 seconds"

# 7. 推送并创建 PR
git push -u origin feat/your-feature-name
gh pr create --title "feat: your feature" --body "## Summary\n- What changed\n- Why"
```

## 提交消息规范

我们使用 [conventional commits](https://www.conventionalcommits.org/)：

| 前缀 | 使用时机 |
|--------|------|
| `feat:` | 新功能或新子命令 |
| `fix:` | 修复现有行为的 Bug |
| `docs:` | 仅文档更改 |
| `refactor:` | 不改变行为的重构 |
| `chore:` | 维护性工作（CI、配置、工具、版本号升级） |

## Pull Request 指南

1. **一个 PR = 一个功能。** 不要将无关更改捆绑在一起。
2. **从 `master` 分支创建。** 以 `master` 作为目标分支。
3. **标题要有描述性。** 使用 conventional commit 格式。
4. **写好 PR 正文。** 解释改动了什么、为什么改、如何测试。
5. **更新文档。** 如果你添加了功能，更新相关文档：
   - `SKILL.md` — 注册子命令、更新激活触发器
   - `README.md` — 命令表、快速决策指南、仓库结构、FAQ
   - `guide/` — 添加各命令指南或更新现有指南
   - `guide/scenario/` — 如果添加了新领域或模式，更新场景指南
   - `guide/examples-by-domain.md` — 为新功能添加即用示例
   - `COMPARISON.md` — 更新子命令数量和功能对比表
6. **不要升级版本号。** 维护者通过 `scripts/release.sh` 处理版本升级。
7. **保持文件专注。** 不要修改与你的更改无关的文件。

### PR 模板

```markdown
## Summary
- 改动了什么以及为什么

## Files Changed
| File | Change |
|------|--------|
| `references/fix-workflow.md` | Added Rust-specific fix strategies |
| `EXAMPLES.md` | Added Rust examples section |

## How to Test
1. Symlink skill to ~/.claude/skills/autoresearch
2. Run /autoresearch:fix in a Rust project
3. Verify Rust-specific strategies are applied
```

## 添加新子命令

添加类似 `/autoresearch:yourcommand` 的命令时，请遵循以下模式：

### 1. 创建引用文件

```
claude-plugin/skills/autoresearch/references/your-workflow.md
```

包含：完整协议、各阶段、规则、示例、标志、错误恢复、复合指标、输出目录结构。

### 2. 创建命令注册文件

```
claude-plugin/commands/autoresearch/yourcommand.md
```

这个轻量包装器告诉 Claude Code 加载 SKILL.md + 你的引用文件并执行工作流。

### 3. 在 SKILL.md 中注册

在子命令表中添加：
```markdown
| `/autoresearch:yourcommand` | 功能描述 |
```

添加完整子命令节，包含：
- `Load: references/your-workflow.md` 指令
- 编号阶段摘要
- 带标志的使用示例
- 关键行为和复合指标

在"激活时机"节中添加：
```markdown
- 用户调用 `/autoresearch:yourcommand` → 运行你的工作流
- 用户说"相关触发短语" → 运行你的工作流
```

添加到交互式设置门控表中。

### 4. 更新所有文档

| 文档 | 需要更新的内容 |
|-----|---------------|
| `README.md` | 命令表、快速决策指南、专用节、仓库结构、FAQ |
| `guide/` | 各命令指南、chains-and-combinations、examples-by-domain、advanced-patterns |
| `guide/scenario/` | 场景指南链接建议（如与场景工作流相关） |
| `COMPARISON.md` | 更新子命令数量和功能对比表 |
| `CONTRIBUTING.md` | 仓库结构树、"各文件说明"表 |

## 测试你的更改

没有自动化测试套件——autoresearch 是 Markdown 指令，不是代码。测试意味着实际使用：

1. **符号链接你的工作树**（见快速开始）
2. **在真实项目中打开 Claude Code**
3. **调用 skill**（`/autoresearch`、`/autoresearch:plan` 等）
4. **验证行为是否符合你的更改**
5. **尝试边缘案例** — 指标错误？范围匹配 0 个文件？守卫始终失败？

### 检查要点

- Claude 是否遵循了你更新的指令？
- 输出格式是否符合你的规范？
- 错误情况是否得到优雅处理？
- 是否保持了向后兼容性？（现有命令仍可正常工作）
- 交互式设置是否提出了正确的问题？

## 发布流程

维护者使用 `scripts/release.sh` 处理发布。完整文档见 `scripts/release.md`。

```bash
# 补丁发布（Bug 修复、文档更新）
./scripts/release.sh 1.7.1 --title "Fix scenario timeout"

# 次要版本发布（新功能、新命令）
./scripts/release.sh 1.7.0 --title "New Sub-Command Name"
```

该脚本：创建发布分支 → 升级 plugin.json + README badge → 暂停等待文档审查 → 提交 → 创建 PR → 等待合并确认 → 打 tag → 创建 GitHub release。

**贡献者无需升级版本号**——维护者在发布时处理。

## 须知

- **无需构建步骤。** 一切都是 Markdown。编辑 → 测试 → 提交。
- **SKILL.md 是入口点。** Claude Code 首先读取此文件。引用文件按需加载。
- **引用文件是懒加载的。** 仅在调用相关子命令时才加载，保持较低的上下文用量。
- **claude-plugin/commands/ 目录是必需的。** 没有它，子命令（`/autoresearch:plan` 等）将无法注册为斜杠命令。
- **插件系统。** 用户可以通过 `/plugin install` 安装——根目录下的 `.claude-plugin/marketplace.json` 指向 `./claude-plugin` 作为分发来源。
- **仓库遵循 MIT 许可证。** 你的贡献将使用相同的许可证。

## 获取帮助

- **有问题？** 提交 [issue](https://github.com/uditgoenka/autoresearch/issues)
- **有想法？** 提交带 `[Idea]` 前缀的 issue
- **报告 Bug？** 提交带复现步骤的 issue
- **讨论？** 在你的 PR 中 @ [@uditgoenka](https://github.com/uditgoenka)

感谢你的贡献！
