# Debug 工作流 —— /autoresearch:debug

自主 Bug 猎手循环，迭代应用科学方法。不止于一个 Bug —— 持续调查直到代码库干净或被中断。

**核心思路：** 假设 → 测试 → 证明/证伪 → 记录 → 重复。每个发现都需要代码证据。每个失败的假设都为下一个提供信息。

## 触发条件

- 用户调用 `/autoresearch:debug`
- 用户说"找出所有 Bug"、"debug 这个"、"为什么这会失败"、"猎 Bug"、"调查"
- 用户报告特定错误并想要根因分析

## 循环支持

```
# 无限 — 持续猎 Bug 直到中断
/autoresearch:debug

# 有界 — 恰好 N 次调查迭代
/autoresearch:debug
Iterations: 20

# 聚焦范围
/autoresearch:debug
Scope: src/api/**/*.ts
Symptom: API returns 500 on POST /users
```

## 前提条件：交互式设置（未提供 flags 时调用）

**关键 —— 阻塞性前提条件：** 如果 `/autoresearch:debug` 在没有 `--scope` 或 `--symptom` 的情况下调用，你**必须**使用 `AskUserQuestion` 收集完整上下文，**再**进入任何阶段。不要跳过此步骤，不要在没有完成交互式设置的情况下进入第 1 阶段。

首先扫描代码库（运行测试、lint、类型检查）以检测现有失败并提供智能默认值。

**单次批量调用 —— 4 个问题一起问：**

你**必须**在一次调用中向 `AskUserQuestion` 传入全部 4 个问题：

| # | 标题 | 问题 | 选项（来自代码库扫描） |
|---|------|------|----------------------|
| 1 | `Issue` | "What's the problem?" | "Hunt all bugs (scan entire codebase)", "Specific error (I'll describe it)", "Failing tests", "CI/CD failure", "Performance issue" |
| 2 | `Scope` | "Which files should I investigate?" | 来自项目结构的建议 glob + "Entire codebase" |
| 3 | `Depth` | "How deep should I investigate?" | "Quick scan (5 iterations)", "Standard (15 iterations)", "Deep investigation (30+)", "Unlimited" |
| 4 | `After` | "When bugs are found, should I also fix them?" | "Find bugs only (report)", "Find and fix (chain to /autoresearch:fix)", "Ask me after each finding" |

**重要：** 始终在一次调用中提问所有 4 个问题 —— 绝不一次一个。用户需要完整上下文来做出明智的决定。

如果提供了 `--scope`、`--symptom` 或 `--fix` flags，则跳过交互式设置，直接进入第 1 阶段。

## 架构

```
/autoresearch:debug
  ├── 第 1 阶段：收集（症状 + 上下文）
  ├── 第 2 阶段：侦察（扫描代码库，映射错误面）
  ├── 第 3 阶段：假设（形成可证伪的假设）
  ├── 第 4 阶段：测试（运行实验以证明/证伪）
  ├── 第 5 阶段：分类（Bug 发现/假设证伪/不确定）
  ├── 第 6 阶段：记录（记录发现或排除）
  └── 第 7 阶段：重复（下一个假设，下一个向量）
```

## 第 1 阶段：收集 —— 症状与上下文

**停止：你已完成上面的交互式设置了吗？** 如果在没有 `--scope`/`--symptom` flags 的情况下调用，你**必须**在进入此阶段之前完成 `AskUserQuestion` 调用。

在调查之前收集关于问题的所有已知信息。

**如果用户提供症状：**
- 预期行为 vs 实际行为
- 错误消息、堆栈跟踪、日志输出
- 开始的时间（提交、部署、配置变更）
- 重现步骤（如果已知）
- 环境（OS、运行时、版本）

**如果没有症状（自主 Bug 猎取）：**
- 运行现有测试套件，收集失败
- 运行 Linter，收集错误
- 运行类型检查器，收集问题
- 检查构建，收集警告
- 扫描常见反模式（未处理的 Promise、未检查的 null、竞态条件）

**输出：** `✓ Phase 1: Gathered — [N] symptoms, [M] error signals detected`

## 第 2 阶段：侦察 —— 映射错误面

理解 Bug 可能居住的代码库区域。

**操作：**
1. 读取堆栈跟踪/错误消息中提到的文件
2. 从错误起源向后追踪调用链
3. 识别入口点（API 路由、事件处理器、CLI 命令）
4. 映射受影响组件中的数据流
5. 检查受影响区域中的最近 git 变更（`git log --oneline -20 -- <path>`）
6. 识别外部依赖和集成点

**错误面映射：**
```
Entry Point → Data Flow → Failure Point → Side Effects
  POST /users → validate() → db.insert() → ← FAILS HERE
                                             → notification.send() ← cascading
```

**输出：** `✓ Phase 2: Recon — [N] files scanned, [M] potential failure points mapped`

## 第 3 阶段：假设 —— 形成可证伪的假设

**好的假设是：**
- 具体："`auth.ts` 第 42 行的 JWT 验证跳过了算法检查"
- 可测试：可以通过具体实验证明/证伪
- 可证伪：存在能证明其错误的证据
- 优先排序：最可能的原因排在最前面（基于迄今为止的证据）

**假设形成策略：**

| 优先级 | 策略 | 何时使用 |
|-------|------|---------|
| 1 | **错误消息字面量** | 堆栈跟踪指向确切行 |
| 2 | **最近变更** | Bug 在特定提交后开始 |
| 3 | **数据流追踪** | 输入 → 转换 → 输出链 |
| 4 | **环境差异** | 本地有效，CI/生产失败 |
| 5 | **依赖问题** | 升级/安装后 |
| 6 | **竞态条件** | 间歇性，时序依赖 |
| 7 | **边缘案例** | 对大多数输入有效，对特定输入失败 |

**认知偏见防范：**
- 确认偏见：主动寻找**反对**你假设的证据
- 锚定：不要固执于第一个线索 —— 考虑替代方案
- 沉没成本：如果 3 次实验未能确认，放弃并尝试新假设
- 可用性：只因某个 Bug 模式熟悉并不意味着它就是原因

**输出：** `Hypothesis [N]: "[specific, testable claim]" — testing...`

## 第 4 阶段：测试 —— 运行实验

设计一个能明确证明或证伪假设的最小实验。

**实验类型：**

| 类型 | 方法 | 最适合 |
|------|------|--------|
| **直接检查** | 读取可疑位置的代码 | 逻辑错误、缺少检查 |
| **追踪执行** | 添加日志，运行，读取输出 | 数据流问题 |
| **最小重现** | 创建最小的失败案例 | 复杂交互 |
| **二分搜索** | 注释掉一半代码，缩小范围 | "这个文件里某处出了问题" |
| **差异比较** | 比较正常 vs 异常状态（git diff、环境 diff） | 回归 |
| **git bisect** | 找到引入 Bug 的确切提交 | "它以前是有效的" |
| **输入变化** | 系统地改变输入 | 边缘案例、边界问题 |

**实验规则：**
- 每次迭代一个实验（原子性 —— 确切知道你测试了什么）
- 记录确切的命令/操作及其输出
- 如果实验是破坏性的，先 git stash
- 超时：如果实验超过 30 秒，太复杂了 —— 简化

## 第 5 阶段：分类 —— 我们学到了什么？

| 结果 | 操作 |
|------|------|
| **Bug 已确认** | 用完整证据、严重性、位置记录发现 |
| **假设已证伪** | 记录为已排除，从中提取学习内容用于下一个假设 |
| **不确定** | 用额外约束细化假设，重新测试 |
| **发现新线索** | 记录发现，添加到假设队列 |

**Bug 发现格式：**
```
### [SEVERITY] Bug: [title]
- **Location:** `file:line`
- **Hypothesis:** [what we suspected]
- **Evidence:** [code snippet + experiment result]
- **Reproduction:** [exact steps to trigger]
- **Impact:** [what breaks, who's affected]
- **Root cause:** [WHY it happens, not just WHAT happens]
- **Suggested fix:** [concrete code change]
```

**严重性分类：**
| 级别 | 标准 |
|------|------|
| CRITICAL | 数据丢失、安全漏洞、系统崩溃 |
| HIGH | 功能损坏、结果错误、性能下降 >10x |
| MEDIUM | 边缘案例失败、UX 降级、存在解决方法 |
| LOW | 外观问题、小不一致、理论风险 |

## 第 6 阶段：记录 —— 记录一切

**追加到 debug-results.tsv：**
```tsv
iteration	type	hypothesis	result	severity	location	description
1	hypothesis	JWT skips alg check	confirmed	CRITICAL	auth.ts:42	Algorithm confusion vulnerability
2	hypothesis	Rate limit missing	disproven	-	-	Rate limiter exists in middleware
3	discovery	-	new_lead	-	db.ts:88	Unhandled promise rejection in insert
4	hypothesis	DB insert missing await	confirmed	HIGH	db.ts:88	Silent failure on write errors
```

**每 5 次迭代打印进度：**
```
=== Debug Progress (iteration 10) ===
Bugs found: 3 (1 Critical, 1 High, 1 Medium)
Hypotheses tested: 8 (3 confirmed, 4 disproven, 1 inconclusive)
Files investigated: 14 / 47 in scope
Techniques used: direct inspection, trace, binary search
```

## 第 7 阶段：重复 —— 下一个调查

**下一次迭代的优先顺序：**
1. 跟进前一次实验中发现的新线索
2. 未测试的高优先级假设
3. 错误面中未调查的文件
4. 对已确认 Bug 的深入调查（找到根因，而非仅症状）
5. 基于模式的搜索（如果发现 NULL 检查 Bug，在代码库中寻找类似模式）

**何时停止（无界模式）：**
- 从不自动停止 —— 用户中断
- 连续 5 次迭代没有新发现后打印"收益递减"警告

**何时停止（有界模式）：**
- N 次迭代后，打印最终摘要并停止

## Flags

| Flag | 用途 |
|------|------|
| `--fix` | 找到 Bug 后，切换到 autoresearch:fix 模式来修复它们 |
| `--scope <glob>` | 将调查限制到特定文件 |
| `--symptom "<text>"` | 预填症状，而不是询问 |
| `--severity <level>` | 仅报告达到或超过此严重性的发现 |
| `--technique <name>` | 强制使用特定的调查技术 |

## 综合指标

对于有界循环，debug 彻底性指标：

```
debug_score = bugs_found * 15
            + hypotheses_tested * 3
            + (files_investigated / files_in_scope) * 40
            + (techniques_used / 7) * 10
```

越高 = 越彻底。激励广度（覆盖更多文件）和深度（测试更多假设）。

## 调查技术参考

### 二分搜索
注释掉一半可疑代码。如果 Bug 消失，就在那一半。重复。

### 差异调试
比较正常状态与异常状态：
- `git stash` 测试干净状态
- `git bisect` 找到确切的破坏性提交
- 正常/失败环境之间的环境变量差异

### 最小重现
剥离所有内容，直到你得到能重现 Bug 的最小可能案例。移动部分越少 = 原因越清晰。

### 追踪执行
在关键数据流点添加战略性 console.log/print 语句。运行并读取实际值 vs 预期值。

### 模式搜索
找到一个 Bug？在整个代码库中搜索相同的反模式：
```bash
grep -rn "pattern" src/ --include="*.ts"
```

### 向后追踪
从错误（输出）开始，通过代码向后追踪，直到找到正确行为与实际行为偏离的地方。

### 橡皮鸭调试
逐行大声解释代码。解释的行为本身往往会揭示错误的假设。

## 各语言常见 Bug 模式

侦察阶段扫描的语言特定 Bug 快速参考。

| 语言 | 经典 Bug | 搜索模式 | 发生原因 |
|------|---------|---------|---------|
| **JavaScript** | 未处理的 Promise rejection | `Promise` without `.catch` / missing `await` | 异步错误被静默吞掉 |
| **TypeScript** | null 检查缩窄后访问 `undefined` | `obj?.prop` then `obj.other`（失去缩窄） | 类型缩窄有作用域限制 |
| **Python** | 可变默认参数 | `def f(x=[]):`  —— 所有调用共享 | Python 在定义时只评估一次默认值 |
| **Python** | 未检查返回值的 `None` 注入 | 函数在错误路径返回 `None`，调用者链式调用 | 缺少 null/None 守卫 |
| **Go** | Goroutine 泄漏 | Goroutine 在从未关闭的 channel 上阻塞 | 缺少 `defer close(ch)` 或 `context.Cancel()` |
| **Go** | 共享 map 上的竞态条件 | 没有互斥锁的并发读/写 | Go 中的 map 不是 goroutine 安全的 |
| **Go** | 切片/缓冲区操作中的整数溢出 | 32 位 vs 64 位上的 `int` 大小差异 | 隐式数值类型假设 |
| **Rust** | 生产中的 `.unwrap()` panic | `Option::unwrap()` / `Result::unwrap()` on `Err` | 错误路径未处理 |
| **Java** | `NullPointerException` 级联 | 未守卫的方法链 `a.b().c().d()` | 链中没有 null 检查 |
| **Java** | 字符串拼接的 SQL 注入 | `"SELECT * FROM t WHERE id=" + id` | 缺少参数化查询 |
| **SQL** | N+1 查询 | 循环内调用 DB | 缺少 JOIN 或批量获取 |
| **所有** | 共享状态上的竞态条件 | 从并发线程修改的全局/单例 | 缺少同步 |
| **所有** | 计算中的整数溢出 | 大数字的算术，无边界检查 | 溢出时的静默回绕 |
| **所有** | 注入漏洞 | 用户输入拼接到命令/查询/模板中 | 缺少净化/转义 |

**侦察快捷方式：** 进入第 2 阶段时，首先 grep 这些模式 —— 它们在统计上是最常见的问题。

## 领域特定调试

不同领域有可预测的失败模式。在形成假设之前应用领域特定侦察。

### API Bug

常见失败点：auth 中间件顺序、content-type 不匹配、序列化/反序列化、HTTP 状态码语义。

**API 调试检查清单：**
- 路由是否存在并匹配 HTTP 方法？
- auth 中间件是否应用并按正确顺序？
- 请求体是否正确解析（Content-Type 头）？
- 4xx 响应是否与 5xx 可区分？错误形状是否一致？
- 查询参数是否已验证和类型化？

### 数据库 Bug

常见失败点：N+1 查询、缺少事务、ORM 吞掉的约束违规、时区处理、NULL 传播。

**数据库调试检查清单：**
- 所有需要原子性的写入都包裹在事务中了吗？
- NULL 值是否在 DB 和应用层都有处理？
- 查询是否命中索引？（用 `EXPLAIN` 检查）
- 连接池是否耗尽？（检查连接数 vs 池限制）
- 时间戳是否以 UTC 存储？读取时是否正确转换？

### 身份验证/授权 Bug

常见失败点：token 验证跳过算法检查、过期 token 未被拒绝、由于缺少所有权检查导致的权限提升。

**Auth 调试检查清单：**
- JWT `alg` 字段是否已验证（防止算法混淆攻击）？
- token 过期（`exp`）是否已检查？
- 授权（所有权检查）是否与身份验证（身份检查）分离？
- 是否有权限提升路径（例如普通用户访问管理员端点）？

### 异步/并发 Bug

常见失败点：共享状态上的竞态条件、缺少 await 导致部分执行、事件循环阻塞、死锁。

**异步调试检查清单：**
- 每个 `async` 函数在调用处都被 `await` 了吗？
- 共享可变状态访问是否已同步（互斥锁、锁、原子操作）？
- 是否有死锁风险（两个锁以不同顺序获取）？
- 异步处理器内的网络/数据库调用是否是非阻塞的？

### 网络/集成 Bug

常见失败点：超时配置错误、临时失败时的重试风暴、缺少熔断器、字符集编码不匹配。

**网络调试检查清单：**
- 所有出站调用都设置了超时吗？
- 重试逻辑是否有界（指数退避，最大重试次数）？
- 响应解析对意外字段是否有弹性？
- 字符编码假设是否明确（到处 UTF-8）？

## 反模式 —— Debug 反模式

| 反模式 | 失败原因 |
|--------|---------|
| **修复前不理解** | 你会修复症状，而非原因。Bug 会回来。 |
| **一次改变多件事** | 无法将改进/回归归因于任何单一变更。 |
| **忽略已证伪的假设** | 不记录排除意味着重复失败的调查。 |
| **假设而非验证** | "可能是 X"不经测试 = 确认偏见。运行实验。 |
| **跳过重现** | 如果无法重现，就无法验证修复。 |
| **在生产中调试** | 永远不要用实时数据调查。先在本地重现。 |
| **只盯一个文件** | Bug 经常跨越边界。追踪完整数据流。 |
| **字面相信错误消息** | 错误消息描述症状。根本原因通常在 2-3 层更深处。 |
| **3 次尝试后放弃** | 有些 Bug 需要 10+ 个假设。转换技术，不要停止。 |
| **责怪框架** | 95% 的时候是你的代码。先用最小重现证明框架 Bug。 |

## 多文件 Bug 追踪

当 Bug 跨越多个文件或服务时，标准的单文件检查失败。使用结构化的跨文件追踪。

**何时应用：**
- 堆栈跟踪跨越多个文件/模块
- Bug 涉及跨服务边界的数据转换
- 修复一个文件不能解决问题（症状 vs 原因）

**协议：**
1. 从症状开始（错误输出或失败断言）
2. 跨文件边界向后追踪：识别流入的数据/调用
3. 对追踪中的每个文件，记录：输入是什么，输出是什么，它在哪里转换
4. 识别输出第一次偏离预期合约的文件
5. 那个文件拥有 Bug —— 即使它不是错误浮现的地方

**多文件追踪映射格式：**
```
file-a.ts → file-b.ts → file-c.ts → ERROR
  input: {...}  transform: {...}  output: WRONG
         ^first divergence = root cause lives here
```

**跨微服务：** 在映射中添加网络边界。在每个服务边界包含请求/响应载荷。"服务 B 中的 Bug"通常意味着服务 A 发送了格式错误的数据。

## 性能 Bug 调查

性能 Bug 是正确性 Bug，其中输出是"太慢"而不是"错误"。使用分析作为测量工具应用相同的科学方法。

**先分析，后猜测：**
- 优化前先分析 —— 慢的部分几乎从来都不在你认为的地方
- 识别最热的单条路径（慢查询、慢渲染、慢计算）
- 在尝试修复之前，用最小基准重现慢速

**性能问题模式：**
| 症状 | 可能原因 | 调查方法 |
|------|---------|---------|
| API 响应慢 | N+1 数据库查询 | 记录 SQL 查询，统计每次请求的 DB 调用次数 |
| 页面渲染慢 | 每次渲染都有昂贵的重计算 | 分析（React DevTools、Chrome DevTools） |
| 后台作业慢 | 循环内查询缺少索引 | 对重复查询使用 `EXPLAIN ANALYZE` |
| 内存逐渐增长 | 内存泄漏（事件监听器、未关闭的连接） | 随时间推移的堆快照 |
| 启动慢 | 过度导入、大包、慢初始化代码 | 包分析器，启动分析 |
| 间歇性慢请求 | 锁竞争或连接池耗尽 | DB 慢查询日志，连接池指标 |

**性能调试检查清单：**
1. 测量基线（p50、p95、p99 延迟或总时间）
2. 分析找到实际热点（而非假设的热点）
3. 形成假设："删除 X 将使 Y 减少 Z%"
4. 实施一个变更，重新测量
5. 验证改进在统计上显著（而非噪声）

## 5 Whys —— 根因钻取

表面错误很少揭示根本原因。递归地问"为什么"，直到找到可以永久修复的根本原因。

**模板：**
```
Symptom: [what the user/system reported]
Why 1: [immediate technical cause]
Why 2: [cause of the cause]
Why 3: [deeper system issue]
Why 4: [process or design flaw]
Why 5: [root cause — fixable permanently]
```

**示例：**
```
Symptom: API returns 500 on POST /users
Why 1: database insert throws ConstraintViolationError
Why 2: email field is empty string, violates NOT NULL constraint
Why 3: validation layer allows empty strings as valid email
Why 4: validation uses truthy check (empty string is falsy — wait, it isn't)
Why 5: regex validator has a bug — accepts empty string as valid email format
Root Fix: fix the email regex to require at least one character before @
```

**停止的时机：** 当"为什么"导致不在你控制之内的外部系统、有意为之的设计决策或硬件/基础设施限制时。这些情况用解决方法，而非根本修复。

**不要再问为什么的时机：** 当你找到的修复能防止这一类 Bug 的所有未来实例时 —— 而不仅仅是这个特定实例。

## 输出目录

创建 `debug/{YYMMDD}-{HHMM}-{debug-slug}/`，包含：
- `findings.md` —— 所有已确认的 Bug，附带证据
- `eliminated.md` —— 已证伪的假设（同样有价值）
- `debug-results.tsv` —— 迭代日志
- `summary.md` —— 执行摘要，附带建议

## 与 /autoresearch:fix 链接

```
# 找到 Bug，然后修复它们
/autoresearch:debug --fix

# 或手动链接
/autoresearch:debug
Iterations: 15

/autoresearch:fix
Iterations: 20
```

当指定了 `--fix` 时，debug 循环完成后，自动切换到 `/autoresearch:fix --from-debug`，针对已发现的问题。`--from-debug` flag 告诉 fix 从最新的 debug 会话中读取发现。
