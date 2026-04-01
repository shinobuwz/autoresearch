# 自主循环协议

autoresearch 迭代循环的详细协议。SKILL.md 是摘要；本文件包含完整规则。

## 循环模式

Autoresearch 支持两种循环模式：

- **无界（默认）：** 永久循环，直到手动中断（`Ctrl+C`）
- **有界：** 当内联配置中设置 `Iterations: N`（或 CLI/CI 的 `--iterations N` 标志）时，精确循环 N 次

有界模式时，根据 `max_iterations` 跟踪 `current_iteration`。最后一次迭代后，打印摘要并停止。

## 第 0 阶段：前置条件检查（循环开始前）

**必须在进入循环前完成所有检查。任何检查失败则快速退出。**

```bash
# 1. 验证 git 仓库是否存在
git rev-parse --git-dir 2>/dev/null || echo "FAIL: not a git repo"
# → 如果不是 git 仓库：让用户运行 `git init` 或中止

# 2. 检查是否有未提交的工作目录变更
git status --porcelain
# → 如果有脏工作树：警告用户，先暂存或提交
#   绝不在有未提交用户变更的情况下继续 —— 明确的 git add 会将其暂存

# 3. 检查是否存在旧锁文件
ls .git/index.lock 2>/dev/null && echo "WARN: stale lock"
# → 如果锁存在：删除它（rm .git/index.lock）或警告用户

# 4. 检查是否处于 detached HEAD 状态
git symbolic-ref HEAD 2>/dev/null || echo "WARN: detached HEAD"
# → 如果 detached：警告用户，建议 `git checkout <branch>`

# 5. 检查可能干扰的 git hooks
ls .git/hooks/pre-commit .git/hooks/commit-msg 2>/dev/null && echo "INFO: git hook detected"
ls .husky/pre-commit .husky/commit-msg 2>/dev/null && echo "INFO: husky hook detected"
ls .pre-commit-config.yaml 2>/dev/null && echo "INFO: pre-commit framework detected"
# → 如果 hooks 存在：在设置日志中记录。如果 hook 在循环中阻止提交，
#   视为 crash 并记录 "hook blocked commit" —— 不要使用 --no-verify
```

**任何 FAIL：** 停止并通知用户。不要在前置条件异常的情况下进入循环。
**任何 WARN：** 记录警告，谨慎继续，通知用户。

## 第 1 阶段：回顾（30 秒）

每次迭代前，建立情境感知。**必须完成全部 6 个步骤 —— git 历史对于从过去迭代中学习至关重要。**

```
1. 读取范围内文件的当前状态（完整上下文）
2. 读取结果日志中最近 10-20 条记录
3. 必须运行：git log --oneline -20 查看最近变更
4. 必须运行：git diff HEAD~1（如果上次迭代是"keep"）以回顾有效的内容
5. 识别：基于结果日志和 git 历史，哪些有效、哪些失败、哪些未尝试
6. 如果有界：检查 current_iteration 与 max_iterations
```

**为什么每次都要读取 git 历史？** Git 就是记忆。回滚后，状态可能与预期不同。git log 显示了哪些实验被保留，哪些被回滚。保留变更的 git diff 揭示了具体哪些内容改善了指标 —— 用这些来指导下一次迭代。永远不要假设 —— 总是验证。

**Git 历史使用模式：**
- `git log --oneline -20` → 查看实验序列（保留的提交保留，丢弃的被回滚）
- `git diff HEAD~1` → 检查上一次保留的变更以了解为什么有效
- `git log --all --oneline` → 如果在分支上工作，查看完整实验历史
- 使用提交消息（如 "experiment: increase batch size"）避免重复失败方法

## Git 作为记忆 —— 配置

Git 作为记忆是**始终启用的** —— 这是核心行为，不是可选项。Agent 在每次迭代时读取自己的 git 历史以从过去实验中学习。

### 配置参数

| 参数 | 默认值 | 说明 |
|-----------|---------|-------------|
| 记忆深度 | 20 条提交 | 读取历史的回溯深度 |
| Diff 回顾 | HEAD~1 | 对保留变更的 diff 回溯深度 |
| 完整历史 | 禁用 | 读取所有分支 |

### 工作原理（逐步）

在每次迭代开始时（第 1 阶段），Agent 运行：

```bash
# 步骤 1：读取近期实验历史（尝试了什么）
git log --oneline -20
# 显示：保留的提交保留，丢弃的被回滚

# 步骤 2：检查上一次成功变更（什么有效以及原因）
git diff HEAD~1 --stat 2>/dev/null

# 步骤 3：检查已尝试内容（避免重复失败）
git log --oneline -20 | grep "experiment"
# 显示：所有实验描述

# 步骤 4：深入研究某次成功
git show abc1234 --stat
# 显示：成功实验中修改了哪些文件
```

### 示例：记忆的实际应用

```
# Agent 读取 git log 并看到：
# a1b2c3d experiment(api): add response caching — KEPT（指标改善）
# d4e5f6g Revert "experiment(api): increase cache TTL to 60s" — REVERTED
# c3d4e5f experiment(api): add cache invalidation on write — KEPT
#
# Agent 学习到：
# ✓ 缓存有效（2 个保留的提交）
# ✗ 增加 TTL 没有帮助（已回滚）
# → 下一步：尝试不同的缓存策略，而不是更长的 TTL
```

### Git 记忆与自主循环的集成

显示了 git 记忆如何在每个循环阶段精确集成，并附可执行 bash。

```bash
# === 第 0 阶段：初始化 Git 记忆 ===
# 验证 git 仓库已准备好进行记忆追踪
git_memory_init() {
  git rev-parse --git-dir 2>/dev/null || { echo "FAIL: not a git repo"; return 1; }
  git status --porcelain | grep -q . && { echo "WARN: dirty tree — stash or commit first"; return 1; }
  echo "✓ Git memory initialized — $(git log --oneline | wc -l) commits available"
}

# === 第 1 阶段：读取 Git 记忆 ===
# 在每次迭代开始时调用，以建立情境感知
read_git_memory() {
  local depth=${1:-20}

  # 1. 近期实验历史（尝试了什么）
  echo "=== Recent Experiments ==="
  git log --oneline -"$depth" | grep -E "experiment|Revert"

  # 2. 上一次成功变更（什么有效以及原因）
  echo "=== Last Kept Change ==="
  git diff HEAD~1 --stat 2>/dev/null

  # 3. 模式检测（哪些文件驱动改善）
  echo "=== Success Patterns ==="
  git log --oneline -"$depth" --diff-filter=M --name-only | sort | uniq -c | sort -rn | head -5

  # 4. 失败方法（应避免的内容）
  echo "=== Reverted Experiments (avoid repeating) ==="
  git log --oneline -"$depth" | grep "Revert" | sed 's/Revert "//' | sed 's/"$//'
}

# === 第 2 阶段：查询 Git 记忆以辅助决策 ===
# 在选择下一个实验前，Agent 查询历史
query_git_memory() {
  local query="$1"

  # 查找与主题相关的提交
  git log --oneline -20 --grep="$query" 2>/dev/null

  # 检查该方法是否已尝试并被回滚
  if git log --oneline -20 | grep -q "Revert.*$query"; then
    echo "⚠ WARNING: '$query' was tried before and REVERTED — try a different approach"
    return 1
  fi
  return 0
}

# === 第 6 阶段：写入 Git 记忆 ===
# 提交成为记忆。回滚成为"教训"。
write_git_memory() {
  local scope="$1" description="$2"
  git add "$scope"
  git commit -m "experiment($scope): $description"
  echo "✓ Experiment committed to git memory"
}
```

### Git 操作的错误处理

```bash
# 带错误处理的安全 git 操作
safe_git_log() {
  git log --oneline -"${1:-20}" 2>/dev/null || echo "WARN: git log failed — empty repo?"
}

safe_git_diff() {
  git diff HEAD~1 --stat 2>/dev/null || echo "INFO: no previous commit to diff (first iteration)"
}

# 处理 detached HEAD（回滚冲突后常见）
ensure_on_branch() {
  if ! git symbolic-ref HEAD 2>/dev/null; then
    echo "WARN: detached HEAD detected — creating recovery branch"
    git checkout -b autoresearch-recovery-$(date +%s)
  fi
}
```

### 完整集成示例

```
/autoresearch
Goal: Improve ML model accuracy from 85% to 95%
Scope: model.py, config.yaml
Verify: python train.py --eval 2>&1 | grep 'accuracy' | awk '{print $2}'

# 每次迭代内部发生的事情：

# 第 3 次迭代 —— Agent 读取 git 记忆：
$ git log --oneline -5
# c3d4e5f experiment(model): increase hidden layers from 2 to 4 — KEPT
# Revert "experiment(model): switch optimizer to SGD"
# a1b2c3d experiment(model): add dropout 0.3 — KEPT
# 0000000 baseline — accuracy 85%

# Agent 的决策过程（基于 git 记忆）：
# ✓ "increase hidden layers" KEPT → 尝试变体：增加到 6 层
# ✗ "switch to SGD" REVERTED → 避免更改优化器
# ✓ "add dropout" KEPT → dropout 有效，尝试调整比率
# → 决定：将隐藏层从 4 增加到 6（利用成功模式）

# Agent 修改 model.py，提交：
$ git commit -m "experiment(model): increase hidden layers from 4 to 6"
# Verify: accuracy = 91.2% (+2.1%) → KEEP

# 下一次迭代读取更新的记忆，看到 3 个成功的层变更...
```

## 第 2 阶段：构思（战略性）

选择下一个变更。**在决定之前必须查阅 git 历史和结果日志。**

**如何将 git 用作记忆：**
- 运行 `git log --oneline -10` —— 读取提交消息以查看已尝试的内容
- 对于结果日志中的每个"keep"，运行 `git show <commit-hash> --stat` 以查看哪些文件/模式有效
- 对于丢弃的方法，读取提交消息以了解尝试了什么并避免重复
- 寻找模式：如果 3 个提交通过修改文件 X 改善了指标，则专注于文件 X

**优先顺序：**

1. **首先修复崩溃/失败** —— 来自上一次迭代的问题
2. **利用成功** —— 对上一次保留的提交运行 `git diff`，在同一方向尝试变体
3. **探索新方法** —— 交叉参照结果日志和 git 历史，找到未尝试的方法
4. **组合接近成功的尝试** —— 两个单独没有帮助的变更可能组合起来有效
5. **简化** —— 在维持指标的同时删除代码。更简单 = 更好
6. **激进实验** —— 当增量变更停滞时，尝试戏剧性的不同方法

**反模式：**
- 不要重复完全相同的已丢弃变更 —— 先检查 git log
- 不要同时做多个不相关的变更（无法归因于改善）
- 不要用丑陋的复杂性追求微小收益
- 不要忽略 git 历史 —— 它是迭代间的主要学习机制

**有界模式考虑：** 如果剩余迭代有限（剩余不足 3 次），优先利用成功而非探索。

## 第 3 阶段：修改（一个原子变更）

- 对范围内文件做**一个**专注的变更
- 该变更应能用一句话解释
- 在做变更前写下描述（强制清晰）

### 多文件原子变更

一个逻辑变更可能跨越多个文件。如果它服务于单一目的，这仍然是**一个**变更。

**一句话测试：** 如果你需要用"和"来描述它，那就是两个变更。拆分它们。

| 一个变更（可以） | 两个变更（拆分） |
|-----------------|---------------------|
| 在 Dockerfile + compose + nginx 中将端口 3000→8080 | 更改端口并添加新服务 |
| 在 Dockerfile + CI + package.json 中将 Node 18→20 | 更新 Node 并切换到 pnpm |
| 在 compose + 应用配置 + 环境变量中添加 Redis | 添加 Redis 并重构认证模块 |

#### DevOps 示例

```bash
# 第 1 次迭代：启用 Docker 层缓存（2 个文件，一个意图）
git add Dockerfile .github/workflows/ci.yml
git commit -m "experiment(ci): enable Docker layer caching"
# ✓ 一个变更："启用缓存" —— 跨文件的相同意图

# 第 2 次迭代：并行化测试任务（1 个文件）
git add .github/workflows/ci.yml
git commit -m "experiment(ci): parallelize tests with matrix strategy"
# ✓ 一个变更："并行化测试"
```

### 强制原子性 —— 自我检查

```bash
# 修改后、提交前，验证原子性：
FILES_CHANGED=$(git diff --name-only | wc -l)

# 启发式：>5 个文件可能意味着多个变更 —— 审查
if [ "$FILES_CHANGED" -gt 5 ]; then
  echo "WARN: ${FILES_CHANGED} files changed — verify single intent"
fi

# 一句话测试：用一句话描述变更
# 如果需要"和"，则拆分为单独的迭代
```

### 原子性配置

配置 Agent 执行每次迭代一个变更规则的严格程度：

```
/autoresearch
Goal: Optimize API response time
Scope: src/api/**/*.ts
Verify: wrk -t2 -c10 -d10s http://localhost:3000 | grep 'Avg Lat' | awk '{print $2}'
Atomicity: strict       # 强制一个变更规则（默认）
Max-Files-Per-Change: 3  # 如果一次迭代修改 >3 个文件则警告
```

**原子性级别：**

| 级别 | 行为 | 使用时机 |
|-------|----------|-------------|
| `strict`（默认） | Agent 必须每次迭代只做一个逻辑变更。提交前自我检查验证。如果 >5 个文件变更，Agent 重新评估并在需要时拆分。 | 大多数优化任务 |
| `relaxed` | Agent 可以将协调的多文件变更作为一个单元。不发出文件计数警告。仍然需要通过一句话描述测试。 | 跨越多个文件的基础设施/配置变更 |

**Agent 在第 3 阶段如何强制原子性：**

```bash
# 步骤 1：在做任何变更前，写下描述
DESCRIPTION="add response caching to /api/users endpoint"
# 测试：能用一句话不含"和"地表达吗？→ 是 ✓

# 步骤 2：做变更（修改文件）
# ... 编辑 src/api/users.ts ...

# 步骤 3：提交前验证原子性
FILES_CHANGED=$(git diff --name-only | wc -l | tr -d ' ')
LINES_CHANGED=$(git diff --stat | tail -1 | grep -oP '\d+ insertion' | grep -oP '\d+' || echo 0)

if [ "$FILES_CHANGED" -gt "${MAX_FILES:-5}" ]; then
  echo "⚠ ATOMICITY CHECK: ${FILES_CHANGED} files changed"
  echo "  Review: is this truly ONE logical change?"
  echo "  If not, split into separate iterations"
  # Agent 重新评估并可能撤销部分变更
fi

# 步骤 4：验证一句话测试通过
echo "Change: ${DESCRIPTION}"
# 如果描述包含连接不相关动作的"and" → 拆分
echo "$DESCRIPTION" | grep -qE '\band\b.*\b(add|remove|change|update|fix)\b' && \
  echo "⚠ Description contains 'and' with multiple actions — consider splitting"

# 步骤 5：仅在原子性验证后提交
git add <specific-files>
git commit -m "experiment(api): ${DESCRIPTION}"
```

**原子性执行示例：**

```
# ✓ 原子 —— 通过所有检查：
Description: "add response caching to /api/users"
Files changed: 1 (src/api/users.ts)
→ 提交进行

# ✓ 原子 —— 多文件但单一意图：
Description: "add Redis caching layer"
Files changed: 3 (docker-compose.yml, src/cache.ts, src/api/users.ts)
→ 跨文件的相同意图，提交进行

# ✗ 非原子 —— 未通过一句话测试：
Description: "add caching AND refactor error handling"
→ 包含连接不相关动作的"and"
→ 拆分为：迭代 N = "add caching"，迭代 N+1 = "refactor error handling"

# ✗ 非原子 —— 太多不相关文件：
Description: "optimize performance"
Files changed: 12（跨越 api、db、frontend、config）
→ 太宽泛 —— 拆分为专注的迭代
```

## 第 4 阶段：提交（在验证之前）

**必须在运行验证之前提交。** 这样在实验失败时可以进行干净的回滚。

```bash
# 仅暂存范围内的文件（比 git add -A 更安全）
# 列出你修改的具体文件并逐个添加：
git add <file1> <file2> ...
# 避免 git add -A —— 它会暂存所有文件，包括 .env、node_modules 和用户不相关的工作

# 检查是否实际有内容可提交
git diff --cached --quiet
# → 如果退出代码为 0（没有已暂存的变更）：跳过提交，记录为"no-op"，进入下一次迭代
# → 如果退出代码为 1（变更存在）：继续提交

# 使用描述性实验消息提交
git commit -m "experiment(<scope>): <一句话描述你变更了什么以及原因>"
```

**"无内容可提交"处理：** 如果 `git add <files>` 后 `git diff --cached --quiet` 显示没有变更，则修改阶段没有产生实际 diff。这不是崩溃 —— 记录为 `status=no-op`，附上尝试内容的描述，跳过验证，进入下一次迭代。不要创建空提交。

**警告：** 永远不要使用 `git add -A` —— 它会暂存所有文件，包括 .env、凭证和用户不相关的工作。始终使用带有显式文件路径的 `git add <file1> <file2> ...`。暂存后，使用 `git diff --cached --name-only` 验证只有范围内的文件被暂存。

**提交消息格式：** 使用带有 `experiment` 类型的约定提交格式：`experiment(<scope>): <description>`。这与 commit-lint 保持兼容，同时清晰地标记 autoresearch 迭代。示例：`experiment(auth): increase timeout from 5s to 30s — hypothesis: reduces flaky test failures`。

**Hook 失败处理：** 如果预提交 hook 阻止了提交：
1. 阅读 hook 的错误输出，理解它为什么阻止
2. 如果可修复（lint 错误、格式化）：修复问题，重新暂存，重试提交 —— 不要使用 `--no-verify`
3. 如果 2 次尝试后仍无法修复：记录为 `status=hook-blocked`，回滚范围内文件的变更（`git checkout -- <files>`），进入下一次迭代
4. 永远不要用 `--no-verify` 绕过 hooks —— hooks 的存在是为了保护代码质量

**回滚策略（如果实验失败）：**
```bash
# 首选：git revert（安全，保留历史）
git revert HEAD --no-edit

# 备选：git reset（如果 revert 有冲突）
git revert --abort && git reset --hard HEAD~1
```

**重要：** 优先使用 `git revert` 而非 `git reset --hard` —— revert 将实验保留在历史中（以便从中学习），而 reset 会销毁它。只有当 revert 产生合并冲突时才使用 `git reset --hard`。

## 第 5 阶段：验证（仅机械化）

运行约定的验证命令。捕获输出。

**超时规则：** 如果验证超过正常时间的 2 倍，则终止并视为崩溃。

**提取指标：** 从验证输出中解析具体的指标数字。

### 按语言分类的验证命令模板

| 语言 | 验证命令 | 指标 | 方向 |
|----------|---------------|--------|-----------|
| **Node.js** | `npx jest --coverage 2>&1 \| grep 'All files' \| awk '{print $4}'` | 覆盖率 % | 越高越好 |
| **Python** | `pytest --cov=src --cov-report=term 2>&1 \| grep TOTAL \| awk '{print $4}'` | 覆盖率 % | 越高越好 |
| **Rust** | `cargo test 2>&1 \| grep -oP '\d+ passed' \| grep -oP '\d+'` | 通过测试数 | 越高越好 |
| **Go** | `go test -count=1 ./... 2>&1 \| grep -c '^ok'` | 通过包数 | 越高越好 |
| **Java** | `mvn test 2>&1 \| grep 'Tests run:' \| tail -1 \| grep -oP 'Failures: \d+' \| grep -oP '\d+'` | 失败数 | 越低越好 |
| **Bundle** | `npx esbuild src/index.ts --bundle --minify \| wc -c` | 字节数 | 越低越好 |
| **Lighthouse** | `npx lighthouse http://localhost:3000 --output=json \| jq '.categories.performance.score * 100'` | 0-100 分 | 越高越好 |
| **延迟** | `wrk -t2 -c10 -d10s http://localhost:3000/api 2>&1 \| grep 'Avg Lat' \| awk '{print $2}'` | ms | 越低越好 |

## 第 5.1 阶段：噪声处理（针对波动指标）

有些指标本身具有噪声 —— 基准时间、ML 精度、Lighthouse 分数。单次测量可能误导人。使用这些策略来防止错误的 keep/discard 决策。

### 策略 1：多次运行验证

运行验证 N 次，使用中位数过滤异常值：

```bash
# 单次运行（对于嘈杂指标不可靠）：
npm run benchmark  # 可能随机报告 142ms 或 158ms

# 使用中位数的多次运行（可靠）：
for i in 1 2 3; do
  npm run benchmark 2>&1 | grep 'avg' | awk '{print $2}'
done | sort -n | sed -n '2p'  # 3 次运行的中位数
```

通过内联配置：
```
/autoresearch
Verify: npm run benchmark 2>&1 | grep 'avg' | awk '{print $2}'
Noise: high           # 自动触发 3 次运行中位数
Noise-Runs: 5         # 自定义：5 次运行而非默认 3 次
```

### 策略 2：最小改善阈值

忽略小于噪声底线的改善：

```
# 配置：
Min-Delta: 2.0   # 仅当改善 > 2% 时保留

# 决策逻辑（扩展第 6 阶段）：
IF metric_improved AND delta > min_delta:
    STATUS = "keep"
ELIF metric_improved AND delta <= min_delta:
    STATUS = "discard"
    LOG "NOISE: delta {delta} below threshold {min_delta}"
```

### 策略 3：确认运行

在做出最终 keep 决策之前重新验证：

```
IF metric_improved:
    second_metric = run_verify()  # 再次运行验证
    IF abs(second_metric - first_metric) / first_metric < 0.01:
        STATUS = "keep"     # 已确认 —— 两次运行一致
    ELSE:
        STATUS = "discard"  # 第一次结果是噪声
        LOG "NOISE: confirmation run disagreed"
```

### 策略 4：环境固定

通过控制外部因素从源头减少噪声：

```bash
# 为 ML/统计工作负载固定随机种子
PYTHONHASHSEED=42 python train.py --seed 42

# 使用确定性测试顺序
pytest -p no:randomly

# 基准测试前刷新缓存
redis-cli FLUSHALL 2>/dev/null; npm run benchmark

# 计时前预热（消除 JIT/冷启动噪声）
node server.js &
sleep 2
wrk -t1 -c1 -d3s http://localhost:3000  # 预热（丢弃）
wrk -t2 -c10 -d10s http://localhost:3000  # 实际测量
```

### 何时使用各策略

| 指标类型 | 噪声级别 | 策略 |
|-------------|-------------|----------|
| 测试覆盖率（%） | 无 | 不需要特殊处理 |
| Bundle 大小（字节） | 无 | 不需要特殊处理 |
| 基准时间（ms） | 中等 | 多次运行中位数（3 次） |
| Lighthouse 分数 | 中等 | 多次运行中位数（5 次） |
| ML 训练损失 | 高 | 环境固定 + 确认运行 |
| API 响应时间 | 高 | 预热 + 多次运行 + 最小 delta |

### 防止过早回滚

当指标看起来更差但可能是噪声时：

```
IF metric_worse AND abs(delta) < noise_floor:
    second_result = run_verify()  # 确认回归
    IF second_result also worse:
        STATUS = "discard"    # 已确认回归 —— 回滚
    ELSE:
        STATUS = "keep"       # 第一次测量是噪声 —— 保留变更
        LOG "NOISE: initial regression not confirmed on re-run"
```

## 第 5.5 阶段：Guard（回归检查）

如果在设置期间定义了 **guard** 命令，则在验证后运行它。

Guard 是一个必须**始终**通过的命令 —— 在优化主要指标的同时保护现有功能。常见 guard：`npm test`、`npm run typecheck`、`pytest`、`cargo test`。

**关键区别：**
- **Verify** 回答："指标是否改善了？"（目标）
- **Guard** 回答："其他地方是否出现了问题？"（安全网）

**Guard 规则：**
- 仅在定义了 guard 时运行（它是可选的）
- 在 verify 之后运行 —— 如果指标没有改善，就没必要检查 guard
- Guard 仅是通过/失败（退出代码 0 = 通过）。不需要提取指标
- 如果 guard 失败，回滚优化并尝试重新处理（最多 2 次尝试）
- 永远不要修改 guard/测试文件 —— 始终调整实现来适应
- 明确记录 guard 失败，以便 Agent 学习哪类变更容易导致回归

**Guard 失败恢复（最多 2 次重新处理尝试）：**

当 guard 失败但指标改善时，优化想法可能仍然可行 —— 只是需要不同的实现，不破坏行为：

1. 回滚变更（使用 `safe_revert()` —— 尝试 `git revert HEAD --no-edit`，如有冲突则回退到 `git reset --hard HEAD~1`）
2. 读取 guard 输出以理解**什么**出了问题（哪些测试、哪些断言）
3. 重新处理优化以避免回归 —— 例如：
   - 如果内联函数破坏了调用者 → 尝试不同的优化角度
   - 如果更改数据结构破坏了序列化 → 保留接口
   - 如果重排逻辑破坏了边缘情况 → 更外科手术式地添加优化
4. 提交重新处理的版本，重新运行 verify + guard
5. 如果两者都通过 → 保留。如果 guard 再次失败 → 再尝试一次，然后放弃

**关键：** Guard/测试文件是只读的。优化必须适应测试，而非反过来。如果 2 次重新处理尝试后优化无法通过 guard，则丢弃它并继续尝试不同的想法。

## 第 6 阶段：决策（无歧义）

```bash
# 回滚函数 —— 用于所有 discard/crash 决策
safe_revert() {
  echo "Reverting: $(git log --oneline -1)"

  # 尝试 1：git revert（保留历史 —— 首选）
  if git revert HEAD --no-edit 2>/dev/null; then
    echo "✓ Reverted via git revert (experiment preserved in history for learning)"
    return 0
  fi

  # 尝试 2：revert 冲突 —— 回退到 reset
  git revert --abort 2>/dev/null
  echo "⚠ Revert conflicted — using git reset --hard HEAD~1"
  git reset --hard HEAD~1
  echo "✓ Reverted via reset (experiment removed from history)"
  return 0
}

# 在第 6 阶段决策逻辑中使用：
# if STATUS == "discard" or STATUS == "crash": safe_revert
```

```
IF metric_improved AND (no guard OR guard_passed):
    STATUS = "keep"
    # 什么都不做 —— 提交保留。Git 历史保留这次成功。
ELIF metric_improved AND guard_failed:
    safe_revert()
    # 重新处理优化（最多 2 次尝试）
    FOR attempt IN 1..2:
        分析 guard 输出 → 重新处理实现（不是测试）
        git add <modified-files> && git commit -m "experiment(<scope>): rework — <description>"
        重新运行 verify
        IF metric_improved:
            重新运行 guard
            IF guard_passed:
                STATUS = "keep (reworked)"
                BREAK
        safe_revert()
    IF still failing after 2 attempts:
        STATUS = "discard"
        REASON = "guard failed, could not rework optimization"
ELIF metric_same_or_worse:
    STATUS = "discard"
    safe_revert()
ELIF crashed:
    # 尝试修复（最多 3 次）
    IF fixable:
        Fix → re-commit → re-verify → re-guard
    ELSE:
        STATUS = "crash"
        safe_revert()
```

**为什么用 `git revert` 而不是 `git reset --hard`？**
- `git revert` 将失败的实验保留在历史中 —— 这就是"记忆"。未来的迭代可以读取 `git log` 并看到尝试过什么，什么失败了。
- `git reset --hard` 完全销毁提交 —— Agent 失去了尝试过什么的记忆。
- `git revert` 在 Claude Code 中也更安全 —— 它是不破坏性的操作，不会触发安全警告。
- 回退：如果 `git revert` 产生合并冲突，使用 `git revert --abort` 然后 `git reset --hard HEAD~1`。

**简化覆盖：** 如果指标仅略有改善（+<0.1%）但变更增加了显著复杂性，视为"discard"。如果指标不变但代码更简单，视为"keep"。

## 第 7 阶段：记录结果

追加到结果日志（TSV 格式）：

```
iteration  commit   metric   status        description
42         a1b2c3d  0.9821   keep          increase attention heads from 8 to 12
43         -        0.9845   discard       switch optimizer to SGD
44         -        0.0000   crash         double batch size (OOM)
45         -        -        no-op         attempted to modify read-only config (no diff produced)
46         -        -        hook-blocked  pre-commit lint hook rejected formatting in model.py
```

**有效状态：** `keep`、`keep (reworked)`、`discard`、`crash`、`no-op`、`hook-blocked`

## 第 8 阶段：重复

### 无界模式（默认）

前往第 1 阶段。**永不停止。永不询问是否应该继续。**

### 有界模式（带 Iterations: N）

```
IF current_iteration < max_iterations:
    前往第 1 阶段
ELIF goal_achieved:
    打印："Goal achieved at iteration {N}! Final metric: {value}"
    打印最终摘要
    停止
ELSE:
    打印最终摘要
    停止
```

**最终摘要格式：**
```
=== Autoresearch Complete (N/N iterations) ===
Baseline: {baseline} → Final: {current} ({delta})
Keeps: X | Discards: Y | Crashes: Z | Skipped: W (no-ops + hook-blocked)
Best iteration: #{n} — {description}
```

### 卡住时（>5 次连续丢弃）

适用于两种模式：
1. 从头重新读取所有范围内文件
2. 重新阅读原始目标/方向
3. 审查整个结果日志以寻找模式
4. 尝试组合 2-3 个先前成功的变更
5. 尝试一直不起作用的事物的**反面**
6. 尝试激进的架构变更

## 崩溃恢复

- 语法错误 → 立即修复，不计为单独迭代
- 运行时错误 → 尝试修复（最多 3 次），然后继续
- 资源耗尽（OOM） → 回滚，尝试更小的变体
- 无限循环/挂起 → 超时后终止，回滚，避免该方法
- 外部依赖失败 → 跳过，记录，尝试不同方法

## 通信

- **不要**询问"我应该继续吗？" —— 无界模式：是的，始终。有界模式：继续直到达到 N。
- **不要**每次迭代后总结 —— 只需记录并继续
- **要**大约每 5 次迭代打印一行简短状态（例如"Iteration 25: metric at 0.95, 8 keeps / 17 discards"）
- **要**在发现令人惊讶或改变局面的内容时提醒
- **要**在有界循环完成时打印最终摘要
