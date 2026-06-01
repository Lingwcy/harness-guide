---
title: AgentHarness (编排器)
tags:
  - core-concept
  - orchestration
---

# 🕹️ AgentHarness (编排器)

如果说 `AgentLoop` 是驱动 AI 思考的引擎，那么 `AgentHarness` 就是整辆汽车的车身。它是系统中最核心的**编排层 (Orchestration Layer)**，也是外部应用（如 UI 或 CLI）与 Agent 交互的唯一安全入口。在现代的 AI Agent 架构中，直接与大模型交互的代码往往只占 20%，而剩下的 80% 代码都在处理状态管理、并发控制、错误恢复以及与宿主环境（如终端或浏览器）的集成，这 80% 的工作就是由 `AgentHarness` 完成的。

## 🎯 核心设计哲学

`AgentHarness` 的设计旨在解决现代 Agent 工程中的几个关键痛点：

> [!abstract] 1. 业务逻辑与执行逻辑的隔离
> 外部调用者（UI/CLI）不应去关心 Token 是如何流式的、API 请求失败如何重试、对话树分支如何切换，或者什么时候应该把 `ToolCall` 转换为特定的 JSON 格式。UI 只需要知道：“我传给 Agent 一句话，它最终给我一个结果，并在中间过程通知我进度”。Harness 提供了一个极其简单的接口，如 `harness.prompt("Hello")`，并在底层处理了所有复杂的生命周期和状态转换。

> [!abstract] 2. 协调并发变更与状态一致性
> LLM 思考一次可能耗时几十秒。如果在这几十秒内，用户在 UI 上点击了“切换到 Claude 3.5 模型”，或者“关闭联网搜索工具”，系统不能立刻应用这些修改，否则会导致当前正在进行的（基于 GPT-4 和全工具集的）思考过程崩溃，或者导致生成的历史记录产生逻辑断层。Harness 必须在不破坏当前思考过程的前提下，将用户的意图记录下来，并在下一次安全的时候（即所谓的回合保存点）应用。

## 🏗️ 架构管辖范围

`AgentHarness` 就像一个严密的沙盒，管理着 Agent 运行所需的所有外围设施。

```mermaid
mindmap
  root((AgentHarness))
    运行时配置 Live Config
      选择的模型 Model (如 GPT-4o)
      思考级别 ThinkingLevel (如 low, high)
      注册的工具 Tools (工具池)
      激活的工具 ActiveTools (当前可用)
      系统提示词 System Prompt
      StreamOptions (网络层配置)
    会话与持久化 Session
      持久化队列 Pending Writes
      当前分支指针 Leaf ID
      Append-only 日志 SessionTreeEntry
    扩展机制 Hooks
      拦截钩子 on: 21 种 AgentHarnessEvent
      订阅观察者 subscribe: 全局旁路
      类型安全映射 AgentHarnessEventResultMap
    并发控制 Queues
      转向队列 Steer Queue (打断当前任务)
      后续队列 Follow-up Queue (排队等候)
      强制预备队列 Next Turn (系统级插入)
    生命周期 Phases
      idle / turn / compaction / branch_summary / retry
    资源 Resources
      Skills (技能模板)
      Prompt Templates (指令模板)
```

## 🧅 运行时配置的双重身份：活配置 vs 快照

在 Harness 中，配置具有“活配置 (Live Config)”和“快照 (Snapshot)”的双重身份。

*   **活配置 (Live Config)**：Harness 始终在内存中维护着应用程序期望的最新状态。当你调用 `harness.setModel(newModel)` 时，活配置会立刻更新。这意味着无论何时你调用 `harness.getModel()`，你得到的总是 UI 上显示的那个最新模型。
*   **回合快照 (Turn Snapshot)**：然而，为了保证执行引擎 `AgentLoop` 的绝对稳定，每次调用 `prompt` 启动新的回合时，Harness 会对当前的“活配置”进行一次浅拷贝，生成 `TurnSnapshot`（在 `agent-harness.ts` 中由 `createTurnState()` 构造）。在整个这个回合（可能包含好几次大模型请求和工具调用）中，引擎只认这个快照。这种设计被称为**快照隔离 (Snapshot Isolation)**，它优雅地解决了并发修改的问题。

### `TurnSnapshot` 内部包含什么？
```typescript
interface AgentHarnessTurnState {
    messages: AgentMessage[];              // 来自 Session.buildContext() 的当前分支消息
    resources: AgentHarnessResources;      // 技能 + 模板副本
    streamOptions: AgentHarnessStreamOptions; // 浅拷贝的流配置
    sessionId: string;                     // 当前 session 标识
    systemPrompt: string;                  // 已解析的最终 system prompt
    model: Model<any>;                     // 模型引用
    thinkingLevel: ThinkingLevel;          // 推理深度
    tools: TTool[];                        // 工具池快照
    activeTools: TTool[];                  // 实际激活的工具（已过滤）
}
```

> [!tip] 活配置与快照的更新语义
> `setModel/setThinkingLevel/setActiveTools/setResources/setStreamOptions` 这五个 Setters 是“活配置”入口。它们**立刻**更新内存中的对应字段，并 `emit` 对应事件 (`model_update` / `thinking_level_update` / `tools_update` / `resources_update`)。如果当前 phase 不为 `idle`，写入 Session 的动作会被 `pendingSessionWrites` 队列暂存。
> 但要注意：`setStreamOptions` 和 `setSteeringMode` / `setFollowUpMode` 是**不会**写入 Session 的，因为它们只影响运行时网络层和消费行为，不属于可重放的历史事实。

## 🔌 网络层与流式选项 (`StreamOptions`)

`StreamOptions` 是 Harness 拥有的、唯一影响“大模型 HTTP 请求本身”的配置。它在 `createTurnState()` 时被浅拷贝进快照，并在每次 `emitBeforeProviderRequest` Hook 中允许再次以 `StreamOptionsPatch` 形式微调。

```typescript
interface AgentHarnessStreamOptions {
    transport?: Transport;        // 传输方式（HTTP/SSE/WebSocket）
    timeoutMs?: number;           // 单次请求超时
    maxRetries?: number;          // 最大重试次数
    maxRetryDelayMs?: number;     // 重试延迟上限
    headers?: Record<string, string>; // 附加请求头
    metadata?: Record<string, unknown>; // 提供商元数据
    cacheRetention?: SimpleStreamOptions["cacheRetention"]; // 缓存保留策略
}
```

> [!warning] Patch 的细粒度增删语义
> `AgentHarnessStreamOptionsPatch` 的 `headers` 与 `metadata` 字段使用了一种"undefined = 删除"的特殊语义：
> - 字段值为 `string` → 新增或覆盖。
> - 字段值为 `undefined` → **删除**该键。
> - 整个 `headers: undefined` → 清空所有 headers。
>
> 这种设计使得 Hook 可以在不破坏其它插件已注入的 headers 的前提下，精准移除一个特定的请求头（比如临时屏蔽某个调试用的 `X-Debug-Tag`）。

## 🚥 操作阶段 (Phases) 状态机

Harness 在任何给定的微秒内，都必定处于以下五个有限状态之一：

```typescript
type AgentHarnessPhase = "idle" | "turn" | "compaction" | "branch_summary" | "retry";
```

| Phase | 进入方式 | 在此 Phase 内的限制 |
|---|---|---|
| `idle` | 初始 / 任何阶段结束 | 接受所有公开 API |
| `turn` | `prompt / skill / promptFromTemplate` | 拒绝 `prompt/compact/navigateTree`；允许 `steer/followUp/nextTurn/setX` |
| `compaction` | `compact()` | 拒绝其它结构性操作；仅允许读 |
| `branch_summary` | `navigateTree()` | 同上 |
| `retry` | 内部使用，提示重试中 | 受保护 |

> [!danger] Busy 保护 (Busy Protection)
> `prompt / compact / navigateTree / abort` 在 phase != `idle` 时会抛出 `AgentHarnessError("busy", ...)`。这是一种"硬性拒绝"，用以保护数据库 IO 和树状结构不会在不一致的时机被改动。

## 🛰 三级并发流控队列

为了在 Agent 忙碌时处理用户的并发输入，Harness 实现了一套**三级**排队机制。**这三种队列处理了完全不同的交互场景，且各自具有独立的消费模式 (`QueueMode`)**：

```typescript
type QueueMode = "all" | "one-at-a-time";
```

### A. Steer Queue (转向队列：即时打断与修正)
*   **场景**：Agent 正在疯狂地使用工具编写一个复杂的 Python 脚本。用户发现它走错了方向，立刻在输入框打字："等等，别用 Python，客户要求必须用 Go 语言实现"。
*   **机制**：这句话会被放入 `Steer Queue`。Agent 在完成当前正在执行的那个 Python 工具调用后，在发起下一次大模型 API 请求之前，Harness 会清空 Steer Queue，将这句话以 User Message 的形式"强行塞入"对话上下文中。
*   **消费模式** (`steeringMode`)：
  - `"all"`：每次 LLM 请求前把所有 steer 一次性灌入。
  - `"one-at-a-time"`：每次只取最旧的一条。

### B. Follow-up Queue (后续队列：排队等候)
*   **场景**：Agent 正在执行一个长达 5 分钟的"重构项目"任务。用户不想打断它，但想给它安排下一个任务："你重构完之后，记得帮我写一下单元测试"。
*   **机制**：这句话会被放入 `Follow-up Queue`。它不会打断当前的回合。只有当 Agent 认为"重构项目"这个任务彻底完成，原本准备结束运行（退出 Loop）时，Harness 会检查后续队列。
*   **消费模式** (`followUpMode`)：与 steer 相同，决定一次取一条还是全部。

### C. Next Turn Queue (强制预备队列：系统级插入)
*   **场景**：这是系统/插件级别的注入通道。例如：某个 Hook 决定"在用户下一句之前，强制附加一个隐藏的状态报告"。
*   **机制**：与 Steer/Follow-up 不同，nextTurn 的消息**不是**通过 Loop 的 drain 回调被消费，而是在 `executeTurn` 一开始、**拼接用户 prompt 之前**就被强制取出的。它拥有比用户输入更高的优先级。
*   **注意**：nextTurn 队列**没有** `QueueMode` 概念，每次会清空所有。

> [!tip] 三个队列的对比
> - **steer** = "我已经说完了，但你下一句话前先听我说。"
> - **followUp** = "你忙完再说。"
> - **nextTurn** = "下一句之前，我要在前面塞一句话。"

## 💾 持久化代理：Pending Session Writes 队列

Harness 自身并不负责读写磁盘，但它桥接着底层的 `Session` 对象。它充当了**持久化的守门员**。

Harness 保证了：任何改变状态的操作（哪怕只是改了一下大模型，或者修改了思考级别），最终都会被序列化为一个不可变的日志项（Entry）写入 Session。

```typescript
type PendingSessionWrite =
    | { type: "message"; message: AgentMessage }
    | { type: "model_change"; provider: string; modelId: string }
    | { type: "thinking_level_change"; thinkingLevel: string }
    | { type: "active_tools_change"; activeToolNames: string[] }
    | { type: "custom"; customType: string; data?: unknown }
    | { type: "custom_message"; customType: string; content: ...; display: boolean; details?: unknown }
    | { type: "label"; targetId: string; label: string | undefined }
    | { type: "session_info"; name?: string }
    | { type: "leaf"; targetId: string | null };
```

**这套 Pending 机制覆盖的 9 种 Entry 类型，本质上对应了 Session 的完整事件词汇表**。

> [!question] 深度思考题
> 为什么在 `AgentHarness` 中，不仅有针对消息的队列（如 Steer 队列），还有一个专门的 `PendingSessionWrites` 队列？两者有什么区别？
> 
> *解析：消息队列（Steer/Follow-up）是为了改变 **LLM 接下来要看到的上下文**；而 `PendingSessionWrites`（挂起写入队列）是为了解决 **系统自身的数据库写入锁** 问题。当 Harness 处于 Busy 状态时，为了不破坏当前历史树的时间线索引，所有非消息的元数据修改（如模型变更标记）都会被放入 Pending 队列，直到回合结束的"保存点"再一口气写入数据库。前者是对内的业务逻辑，后者是对外的 IO 控制。*

## 🪝 扩展机制：Hooks vs Subscribers

Harness 提供了**两种截然不同**的事件消费方式，它们的语义和类型保证有本质区别：

| 维度 | `on(type, handler)` | `subscribe(listener)` |
|---|---|---|
| 接收范围 | 单个事件类型 | 所有事件 (`*`) |
| 期望返回值 | 严格匹配 `AgentHarnessEventResultMap[type]` | 完全被忽略 (返回 `void`) |
| 能否影响流程 | ✅ 是 | ❌ 否 |
| 典型用途 | 安全拦截、上下文注入 | 日志、Trace 统计 |
| 错误语义 | 抛错会被包装为 `hook` code 的 `AgentHarnessError` | 同上 |

> [!warning] `subscribe` 接收的是事件原始副本
> `subscribe` 的 listener 看到的数据，永远是事件被发射时的**初始状态**。即使后面有 `on` 类型的 handler 修改了数据，subscribe 也不会被影响。这保证了"可观测系统看到的是真实历史"这一基本可信度原则。

## 🪂 关闭与中止：`abort()` 完整语义

调用 `harness.abort()` 是一门艺术，它必须保证破坏力降到最低：

```mermaid
sequenceDiagram
    participant User
    participant Harness
    participant Queue
    participant Loop
    participant Provider

    User->>Harness: abort()
    Activate 拦截
    Harness->>Queue: 清空 steer/followUp<br/>(保留消息用于回传)
    Harness->>Provider: runAbortController.abort()
    Provider-->>Loop: TCP 流被截断
    Loop->>Harness: 抛出 AbortError
    Harness->>Harness: emitRunFailure(aborted)
    Note over Harness: assistant message 被<br/>打上 stopReason:"aborted"
    Harness->>Harness: flushPendingSessionWrites
    Harness->>User: emit('abort', clearedSteer, clearedFollowUp)
    Harness->>User: return { clearedSteer, clearedFollowUp }
```

1. **阻断网络流**：Harness 首先触发挂载在当前运行回合上的 `runAbortController.abort()`。
2. **安全兜底**：底层的 `AgentLoop` 捕获到 Abort 异常，将其包装为一条合法的结束消息（`stopReason: "aborted"`），这条消息会作为 `assistant` MessageEntry 落盘，**不会丢失任何用户已经看到的字符**。
3. **清洗控制队列**：Harness 立刻清空 Steer 与 Follow-up 队列，但通过返回值把它们还给你。
4. **不遗漏的写入**：被挂起的 Pending Writes 依然会在 `finally` 清理阶段被一丝不苟地刷新到硬盘。
5. **等待真正停机**：`abort` 内部会 `await this.waitForIdle()`，确保 Provider 的 TCP 连接真的被释放了，才算完成。

## ⏱ `waitForIdle()` 与 `runPromise` 锁

Harness 内部维护了一个 `runPromise`，它在 `prompt/skill/promptFromTemplate` 入口通过 `startRunPromise()` 创建，直到 `finally` 块中 `finishRunPromise()` 才会被 `resolve`。

`waitForIdle()` 的本质就是 `await this.runPromise`。它保证了：
- 外部 UI 调用 `harness.abort()` 后，可以准确知道底层什么时候真的停下来了。
- 在执行 `compact()` 前，可以先等待任何正在飞行的回合先结束（虽然 `compact` 自己也会被 busy 拦截）。
- 多 Harness 并存的宿主应用可以实现"先全部停机再退出进程"的安全关闭。

> [!danger] 死锁防范
> 如果你在一个事件监听器中（例如 `on('message_end', ...)`）调用了 `await harness.waitForIdle()`，**就会产生死锁**。你正在等待的事件本身就是 `runPromise` resolve 链上的一环。
> 未来计划引入的 `runWhenIdle()` 门面 API 将通过将回调排入 microtask 来规避这个问题。

## 🛡️ 错误类型层次与处理策略

整个 Harness 子系统采用**分层错误处理**：

| 层级 | 错误模型 | 典型错误 |
|---|---|---|
| I/O 层 (`FileSystem` / `Shell`) | `Result<T, FileError/ExecutionError>` | 不抛，统一返回错误 |
| 会话层 (`Session`) | 抛 `SessionError` | 数据库 / 树破坏 |
| 压缩层 | 抛 `CompactionError` / `BranchSummaryError` | 摘要失败 |
| Harness 层 | 抛 `AgentHarnessError` | 9 种 code：`busy` / `invalid_state` / `invalid_argument` / `session` / `hook` / `auth` / `compaction` / `branch_summary` / `unknown` |

> [!important] `Result` 模式与异常的分水岭
> `Result` 模式用于"预期可能失败"的系统调用（文件、Shell），让调用方必须处理错误。
> 异常用于"发生了就不应该继续"的事务（数据库写入、模型切换），强制把错误冒泡到 UI，让应用停机或显示明确的错误。

## 🏷 Resources：技能与指令模板

Harness 持有两个**独立的扩展资源池**：
- **Skills（技能）**：从 `SKILL.md` 加载的领域知识（`name/description/content/filePath`），可通过 `harness.skill("CodeReviewer")` 显式激活，会在 system prompt 中渲染为 XML 块。
- **Prompt Templates（模板）**：带占位符的指令（如 `{{file_path}}`），通过 `harness.promptFromTemplate("check_style", ["a.ts"])` 触发，会在执行 `executeTurn` 前将模板渲染并以 User Message 形式注入。

两者通过 `setResources()` 动态更新，会发出 `resources_update` 事件。

## 🧠 完整 API 速查

```typescript
class AgentHarness {
    // ===== 入口 API =====
    prompt(text, options?): Promise<AssistantMessage>          // 发起回合
    skill(name, additionalInstructions?): Promise<AssistantMessage>  // 启动技能
    promptFromTemplate(name, args?): Promise<AssistantMessage> // 模板启动

    // ===== 队列 API =====
    steer(text, options?): Promise<void>      // 立即打断
    followUp(text, options?): Promise<void>   // 排队等候
    nextTurn(text, options?): Promise<void>   // 预备插入
    setSteeringMode(mode), setFollowUpMode(mode)

    // ===== 活配置 Setters =====
    setModel(model), getModel()
    setThinkingLevel(level), getThinkingLevel()
    setTools(tools, activeToolNames?), setActiveTools(names)
    getTools(), getActiveTools()
    setResources(resources), getResources()
    setStreamOptions(opts), getStreamOptions()

    // ===== 持久化操作 =====
    appendMessage(message): Promise<void>     // 直接入库（idle 时）或挂起
    compact(customInstructions?): Promise<...>     // 历史压缩
    navigateTree(targetId, options?): Promise<...> // 分支跳转

    // ===== 生命周期控制 =====
    abort(): Promise<AbortResult>             // 安全中止
    waitForIdle(): Promise<void>              // 等待真正停机

    // ===== 事件订阅 =====
    subscribe(listener): () => void           // 全局观察者
    on(type, handler): () => void             // 类型化钩子
}
```

---

在下一节中，我们将掀开引擎盖，深入研究 Harness 驱动的核心引擎是如何处理流式数据和并发工具调用的：[[AgentLoop]]。如果想直接看 1000 行实现的拆解，跳到 [[核心组件/AgentHarness类]]。如果想了解背后的设计哲学，可以参考 [[参考资料/AgentHarness生命周期]]。
