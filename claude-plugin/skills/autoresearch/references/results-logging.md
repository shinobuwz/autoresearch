# 结果日志协议

在结构化日志中追踪每次迭代。支持模式识别，防止重复失败的实验。

## 设置与初始化

Autoresearch 在第 0 阶段（基线）自动创建日志。Agent 在初始化期间运行这些命令：

```bash
# 1. 创建日志文件，包含指标方向和表头
echo "# metric_direction: higher_is_better" > autoresearch-results.tsv
echo -e "iteration\tcommit\tmetric\tdelta\tguard\tstatus\tdescription" >> autoresearch-results.tsv

# 2. 添加到 .gitignore（日志是本地文件，不提交）
echo "autoresearch-results.tsv" >> .gitignore

# 3. 运行 verify 命令以建立基线指标
BASELINE=$(npx jest --coverage 2>&1 | grep 'All files' | awk '{print $4}')

# 4. 将基线记录为迭代 0
COMMIT=$(git rev-parse --short HEAD)
echo -e "0\t${COMMIT}\t${BASELINE}\t0.0\tpass\tbaseline\tinitial state — coverage ${BASELINE}%" >> autoresearch-results.tsv
```

## 日志函数

在每次迭代的 keep/discard/crash 决策后，在第 7 阶段调用：

```bash
# 函数：log_iteration
log_iteration() {
  local iteration=$1 commit=$2 metric=$3 delta=$4 guard=$5 status=$6 description=$7
  echo -e "${iteration}\t${commit}\t${metric}\t${delta}\t${guard}\t${status}\t${description}" \
    >> autoresearch-results.tsv
}

# 用法示例：
log_iteration 1 "b2c3d4e" "87.1" "+1.9" "pass" "keep" "add tests for auth middleware"
log_iteration 2 "-" "86.5" "-0.6" "-" "discard" "refactor test helpers (broke 2 tests)"
log_iteration 3 "-" "0.0" "0.0" "-" "crash" "add integration tests (DB connection failed)"
log_iteration 4 "-" "-" "-" "-" "no-op" "attempted to modify read-only config"
log_iteration 5 "-" "-" "-" "-" "hook-blocked" "pre-commit lint rejected formatting"
```

## 读取与使用日志

```bash
# 第 1 阶段（回顾）：读取最近条目以进行模式识别
tail -20 autoresearch-results.tsv

# 统计结果以追踪进度
KEEPS=$(grep -c 'keep' autoresearch-results.tsv || echo 0)
DISCARDS=$(grep -c 'discard' autoresearch-results.tsv || echo 0)
CRASHES=$(grep -c 'crash' autoresearch-results.tsv || echo 0)

# 检测卡住状态：连续 5 次丢弃触发恢复
LAST_5=$(tail -5 autoresearch-results.tsv | awk -F'\t' '{print $6}')
# 如果全是 "discard" → 触发"卡住时"协议（重新读取所有文件，尝试激进变更）

# 模式识别：哪些文件变更会成功？
# 交叉参照 "keep" 行与 git log 以找到成功模式
grep 'keep' autoresearch-results.tsv | awk -F'\t' '{print $7}'
# → 显示所有成功变更的描述
```

## 与 Autoresearch 循环的集成

日志在循环生命周期中的位置：

```
第 0 阶段（设置）：    → 创建日志文件，记录基线（迭代 0）
第 1 阶段（回顾）：    → 读取最近 10-20 条日志条目以进行模式识别
第 3-6 阶段（循环）：  → 修改、提交、验证、决策
第 7 阶段（日志）：    → 在 keep/discard/crash 决策后追加新行
第 8 阶段（重复）：    → 返回第 1 阶段（读取更新的日志）
```

完整端到端示例：

```
/autoresearch
Goal: Increase test coverage from 72% to 90%
Scope: src/**/*.ts
Verify: npx jest --coverage 2>&1 | grep 'All files' | awk '{print $4}'
Guard: npm run typecheck

# 内部生命周期：
# 1. Agent 创建基线为 72.0 的 autoresearch-results.tsv
# 2. Agent 读取日志（除基线外为空）→ 决定第一个实验
# 3. Agent 修改代码，提交，运行 verify → 获得 74.5
# 4. Agent 追加："1  b2c3d4e  74.5  +2.5  pass  keep  add auth middleware tests"
# 5. 下一次迭代：Agent 读取日志，发现 auth 测试有效 → 尝试类似模式
# 6. 继续直到覆盖率达到 90% 或迭代耗尽
```

## 日志格式（TSV）

在工作目录中创建 `autoresearch-results.tsv`（加入 .gitignore）：

```tsv
iteration	commit	metric	delta	guard	status	description
```

### 列说明

| 列 | 类型 | 说明 |
|----|------|------|
| iteration | int | 从 0（基线）开始的顺序计数器 |
| commit | string | 短 git 哈希（7 个字符），回滚时为 "-" |
| metric | float | 来自验证的测量值 |
| delta | float | 与前一最佳值的变化（"越低越好"时负值 = 改进） |
| guard | enum | `pass`、`fail` 或 `-`（未配置 guard） |
| status | enum | `baseline`、`keep`、`keep (reworked)`、`discard`、`crash`、`no-op`、`hook-blocked` |
| description | string | 一句话描述尝试了什么 |

### 示例

```tsv
iteration	commit	metric	delta	guard	status	description
0	a1b2c3d	85.2	0.0	pass	baseline	initial state — test coverage 85.2%
1	b2c3d4e	87.1	+1.9	pass	keep	add tests for auth middleware edge cases
2	-	86.5	-0.6	-	discard	refactor test helpers (broke 2 tests)
3	-	0.0	0.0	-	crash	add integration tests (DB connection failed)
4	-	88.9	+1.8	fail	discard	inline hot-path functions (guard: 3 tests broke)
5	c3d4e5f	88.3	+1.2	pass	keep	add tests for error handling in API routes
6	d4e5f6g	89.0	+0.7	pass	keep	add boundary value tests for validators
```

**注意：** 当 guard 失败时，指标可能已改善，但变更仍被丢弃。guard 列使这一情况在日志中可见，以便 Agent 学习哪些优化方式容易导致回归。

## 日志管理

- 在设置时创建（迭代 0 = 基线）
- 每次迭代后追加（包括崩溃）
- 不要将此文件提交到 git（加入 .gitignore）
- 在每次迭代开始时读取最近 10-20 条条目以获取上下文
- 用于检测模式：哪类变更趋于成功？

## 摘要报告

每 10 次迭代（或有界模式下循环完成时），打印简短摘要：

```
=== Autoresearch Progress (iteration 20) ===
Baseline: 85.2% → Current best: 92.1% (+6.9%)
Keeps: 8 | Discards: 10 | Crashes: 2
Last 5: keep, discard, discard, keep, keep
```

## 指标方向

在设置时阐明越低还是越高越好：
- **越低越好：** val_bpb、响应时间（ms）、包大小（KB）、错误数
- **越高越好：** 测试覆盖率（%）、lighthouse 分数、吞吐量（req/s）

将方向记录为结果日志第一行的注释：
```
# metric_direction: higher_is_better
```
