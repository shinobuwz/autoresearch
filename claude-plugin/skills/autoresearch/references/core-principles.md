# 核心原则 —— 源自 Karpathy 的 Autoresearch

从 autoresearch 提炼的 7 条通用原则，适用于任何自主工作。

## 1. 约束即赋能

自主性因刻意约束而成功，而非尽管有约束才成功。

| Autoresearch | 泛化形式 |
|--------------|---------|
| 630 行代码库 | 受限范围，适配 Agent 上下文 |
| 5 分钟时间预算 | 固定的迭代成本 |
| 单一指标（val_bpb） | 唯一的机械化成功标准 |

**原因：** 约束让 Agent 充满信心（完整理解全部上下文）、验证简单（无歧义）、迭代快速（低成本 = 快速反馈循环）。

**应用：** 开始前确定：哪些文件在范围内？唯一指标是什么？每次迭代的时间预算是多少？

## 2. 策略与战术分离

人类设定方向，Agent 执行迭代。

| 策略（人类） | 战术（Agent） |
|------------|-------------|
| "提高页面加载速度" | "懒加载图片，按路由拆分代码" |
| "提高测试覆盖率" | "为未覆盖的边缘案例添加测试" |
| "重构 Auth 模块" | "提取中间件，简化处理器" |

**原因：** 人类理解"为什么"，Agent 处理"怎么做"。混合这两个角色既浪费人类创造力，也浪费 Agent 的迭代速度。

**应用：** 从用户（或 program.md）获取清晰方向，然后自主迭代实现。

## 3. 指标必须机械化

如果无法用命令验证，就无法自主迭代。

- 测试通过/失败（exit code 0）
- 基准时间（毫秒）
- 覆盖率百分比
- Lighthouse 分数
- 文件大小（字节）
- 代码行数

**反模式：** "看起来更好"、"可能改进了"、"感觉更清晰" → 这些会**杀死**自主循环，因为没有决策函数。

**应用：** 在开始前定义用于提取指标的 `grep` 命令（或等效命令）。

### ML 精度指标 —— 完整配置

```
/autoresearch
Goal: Improve model accuracy from 85% to 95%
Scope: model.py, config.yaml, data/preprocessing.py
Metric: validation accuracy (higher is better)
Verify: python train.py --eval-only 2>&1 | grep 'val_accuracy' | awk '{print $2}'
Guard: python -c "import torch; m=torch.load('model.pt'); assert m is not None"
Iterations: 20
```

**ML 的 Python 指标提取模式：**

```bash
# 分类准确率
python train.py --eval 2>&1 | grep 'accuracy' | awk '{print $NF}'

# 验证损失（越低越好）
python train.py 2>&1 | grep 'val_loss' | tail -1 | awk '{print $NF}'

# F1 分数
python evaluate.py --metric f1 2>&1 | grep 'f1_score' | awk '{print $2}'

# BLEU 分数（NLP）
python evaluate.py 2>&1 | grep 'BLEU' | grep -oP '[\d.]+'

# 自定义指标提取脚本
python -c "
import json
with open('eval_results.json') as f:
    results = json.load(f)
print(results['accuracy'])
"
```

**ML 验证的错误处理：**

```bash
# 包装带超时和错误处理的 verify 命令
timeout 300 python train.py --eval-only 2>&1 | grep 'val_accuracy' | awk '{print $2}' || echo "0.0"
# → 超时/崩溃时返回 0.0，而不是挂起循环

# 验证指标是否为有效数字
METRIC=$(python train.py --eval 2>&1 | grep 'accuracy' | awk '{print $NF}')
echo "$METRIC" | grep -qP '^\d+\.?\d*$' || { echo "WARN: metric '$METRIC' is not a number"; METRIC="0.0"; }
```

**以编程方式集成自定义指标：**

```python
# verify_metric.py — 可复用的 autoresearch 验证脚本
import subprocess, sys, json

def extract_metric(command: str, pattern: str) -> float:
    """运行命令，用 pattern 提取指标，返回 float。"""
    try:
        result = subprocess.run(command, shell=True, capture_output=True, text=True, timeout=300)
        for line in result.stdout.split('\n'):
            if pattern in line:
                # 提取行中最后一个数字
                numbers = [float(x) for x in line.split() if x.replace('.','',1).isdigit()]
                if numbers:
                    return numbers[-1]
        return 0.0  # 未找到 pattern
    except subprocess.TimeoutExpired:
        return 0.0  # 超时 — 视为崩溃
    except Exception as e:
        print(f"WARN: metric extraction failed: {e}", file=sys.stderr)
        return 0.0

if __name__ == "__main__":
    # 用法：python verify_metric.py "python train.py --eval" "accuracy"
    metric = extract_metric(sys.argv[1], sys.argv[2])
    print(metric)
```

```
# 在 autoresearch 中使用：
/autoresearch
Verify: python verify_metric.py "python train.py --eval" "accuracy"
```

## 4. 验证必须快速

如果验证时间长于工作本身，激励就会错位。

| 快速（支持迭代） | 慢速（杀死迭代） |
|--------------|--------------|
| 单元测试（秒级） | 完整 E2E 套件（分钟级） |
| 类型检查（秒级） | 手动 QA（小时级） |
| Lint 检查（即时） | 代码审查（异步） |

**应用：** 使用能捕获真实问题的**最快**验证方式。将慢速验证留到循环结束后。

## 5. 迭代成本决定行为

- 廉价迭代 → 大胆探索，大量实验
- 昂贵迭代 → 保守，少量实验

Autoresearch：5 分钟成本 → 每晚 100 次实验。
软件：10 秒测试 → 每小时 360 次实验。

**应用：** 最小化迭代成本。使用快速测试、增量构建、针对性验证。节省的每一分钟 = 更多实验。

## 6. Git 作为记忆与审计追踪

每次成功的变更都会提交。这能实现：
- **因果追踪** —— 哪次变更驱动了改进？
- **叠加收益** —— 每次提交都建立在之前成功的基础上
- **模式学习** —— Agent 了解在本代码库中什么有效
- **人工审查** —— 研究人员检查 Agent 的决策序列

**应用：** 验证前提交，失败时回滚。Agent 读取自己的 git 历史来指导下一次实验。

**配置：**
```
/autoresearch
Git-Memory: enabled     # 默认 — 始终开启，每次迭代读取 git 历史
Memory-Depth: 20        # 回顾过去提交的数量（默认：20）
```

**Agent 每次迭代运行的关键命令：**
```bash
git log --oneline -20           # 查看实验序列（保留与回滚）
git diff HEAD~1                 # 检查上次保留的变更，了解其有效的原因
git show <hash> --stat          # 深入查看特定提交，了解哪些文件驱动了改进
```

**没有 Git Memory（Agent 没有历史 — 重复失败）：**
```
迭代 1：尝试增大批次大小 → OOM 崩溃 → 已回滚
迭代 5：尝试增大批次大小 → OOM 崩溃 → 重复！
迭代 9：尝试增大批次大小 → OOM 崩溃 → 浪费！
# 没有学习 — 3 次迭代因同一个失败想法而损失
```

**有 Git Memory（Agent 读取 git log — 学习并适应）：**
```
迭代 1：尝试增大批次大小 → OOM 崩溃 → git revert（保留在历史中）
迭代 2：git log 显示 "experiment: increase batch size — REVERTED"
         → Agent 尝试不同方法：减少模型层数 → 指标改善 → 保留
迭代 3：git diff HEAD~1 显示删除了哪些层
         → Agent 尝试再删除一层 → 指标改善 → 保留
# Agent 从历史中学习，利用成功，从不重复失败
```

## 7. 诚实的局限性

说明系统能做什么、不能做什么。不要过度销售。

Autoresearch 不能：改变分词器、替代人类方向、保证有意义的改进。

**应用：** 在设置时明确说明约束。如果 Agent 遇到无法解决的障碍（缺少权限、外部依赖、需要人类判断），清楚地说明，而不是猜测。

## 元原则

> 当你约束范围、阐明成功标准、机械化验证，并让 Agent 优化战术、人类优化策略时，自主性才能规模化。

这不是"去除人类"。这是将人类精力从执行重新分配到方向决策。人类通过专注于不可替代的创造性/战略性工作变得**更有价值**。
