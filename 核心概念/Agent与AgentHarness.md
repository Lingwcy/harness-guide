---
title: Agent 与 AgentHarness 的关系
tags:
  - core-concept
  - comparison
---

# 🪶 vs 🚗 Agent (轻量级) vs AgentHarness (编排器)

`packages/agent/src/agent.ts` 暴露了一个独立的 `Agent` 类，约 400 行，比 `AgentHarness` 轻得多。本文档阐述两者的关系与适用场景。

## 🪛 一张图看懂

```mermaid
graph TD
    subgraph "AgentHarness (完整版, 1000+ 行)"
        A1[AgentHarness] --> B1[Session / JSONL 持久化]
        A1 --> C1[PendingSessionWrites 队列]
        A1 --> D1[Phase 状态机 idle/turn/...]
        A1 --> E1[21 种 Hook + 9 种 PendingWrite]
        A1 --> F1[Live Config + TurnSnapshot]
        A1 --> G1[Skills / Templates / Resources]
    end

    subgraph "Agent (轻量版, 400 行)"
        A2[Agent] --> B2[MutableAgentState]
        A2 --> C2[PendingMessageQueue 类]
        A2 --> D2[无 Phase, 仅 activeRun]
        A2 --> E2[仅 11 种 AgentEvent]
        A2 --> F2[state.tools/messages]
        A2 --> G2[无 Skills, 无 Resources]
    end

    H[runAgentLoop/runAgentLoopContinue] --> A1
    H --> A2
```

## 📋 详细对比表

| 维度 | `AgentHarness` | `Agent` |
|---|---|---|
| **位置** | `src/harness/agent-harness.ts` | `src/agent.ts` |
| **行数** | 1064 | ~400 |
| **持久化** | 完整的 Session / JSONL | 无（纯内存 `MutableAgentState`） |
| **状态机** | 5 个 Phase | 仅一个 `activeRun?: ActiveRun` 标记 |
| **挂起写入** | 9 种 PendingSessionWrite | 无（直接修改 state） |
| **事件系统** | 21 种 AgentHarnessEvent + Result 类型化 | 11 种 AgentEvent（扁平） |
| **队列** | Steer/Follow-up/NextTurn 三种独立 | Steer/Follow-up 两种（无 NextTurn） |
| **配置管理** | 活配置 + TurnSnapshot 双重隔离 | 直接 mutable state（GETTER/SETTER 浅拷贝） |
| **工具定义** | 引用外部 `tools: Map` | 直接持有 `state.tools: AgentTool[]` |
| **abort 语义** | `Promise<AbortResult>` 返回清空的 steer/followUp | `abort(): void` 静默 |
| **错误处理** | 9 种 `AgentHarnessErrorCode` | 透传底层异常 |
| **nextTurnQueue** | ✅ | ❌ |
| **Resources** | ✅ | ❌ |
| **StreamOptions Patch** | ✅ (含 headers/metadata 增删语义) | ❌ |
| **Compact / NavigateTree** | ✅ | ❌ |
| **waitForIdle()** | ✅ | ❌（仅 `signal` getter） |

## 🪶 `Agent` 的核心抽象：`PendingMessageQueue`

`Agent` 把队列逻辑提取成了一个**类**，而不是像 `AgentHarness` 那样散落在三个数组里：

```typescript
class PendingMessageQueue {
    private messages: AgentMessage[] = [];
    public mode: QueueMode;

    constructor(mode: QueueMode) { this.mode = mode; }

    enqueue(message: AgentMessage): void { this.messages.push(message); }
    hasItems(): boolean { return this.messages.length > 0; }

    drain(): AgentMessage[] {
        if (this.mode === "all") {
            const drained = this.messages.slice();
            this.messages = [];
            return drained;
        }
        // "one-at-a-time"
        const first = this.messages[0];
        if (!first) return [];
        this.messages = this.messages.slice(1);
        return [first];
    }

    clear(): void { this.messages = []; }
}
```

`steer()` / `followUp()` 只是 `enqueue` 的语义包装：
```typescript
steer(message)    { this.steeringQueue.enqueue(message); }
followUp(message) { this.followUpQueue.enqueue(message); }
clearAllQueues()  { this.clearSteeringQueue(); this.clearFollowUpQueue(); }
hasQueuedMessages() { return this.steeringQueue.hasItems() || this.followUpQueue.hasItems(); }
```

> [!tip] 抽象的好处
> 把 `drain()` / `clear()` 逻辑封装到类里，比 `AgentHarness` 的 `drainQueuedMessages(queue, mode)` 函数更加面向对象，也更容易在测试中独立验证。

## 🧠 `MutableAgentState` 的访问器设计

```typescript
function createMutableAgentState(initialState?): MutableAgentState {
    let tools = initialState?.tools?.slice() ?? [];
    let messages = initialState?.messages?.slice() ?? [];

    return {
        get tools() { return tools; },
        set tools(nextTools) { tools = nextTools.slice(); },  // 浅拷贝
        get messages() { return messages; },
        set messages(nextMessages) { messages = nextMessages.slice(); },  // 浅拷贝
        isStreaming: false,
        streamingMessage: undefined,
        pendingToolCalls: new Set<string>(),
        errorMessage: undefined,
    };
}
```

> [!warning] 为什么 setter 要浅拷贝？
> 防止外部代码长期持有 `state.tools` 引用时，Harness 内部更新了 `tools` 数组后，外部还指向旧版本。
> **这与 AgentHarness 的 TurnSnapshot 完全是两种思路**：
> - `Agent`：用访问器 setter 强制浅拷贝，保证外部永远看到的是拷贝。
> - `AgentHarness`：用快照隔离，保证执行循环看到的是 immutable 副本。

## 🔁 `ActiveRun` 的活跃运行追踪

`Agent` 用一个简单的 `ActiveRun` 对象追踪当前运行：

```typescript
type ActiveRun = {
    promise: Promise<void>;
    resolve: () => void;
    abortController: AbortController;
};
```

- `signal` getter 直接返回 `activeRun?.abortController.signal`。
- `abort()` 触发 abortController 的中断，并 resolve promise。

> [!info] 为什么不需要 runPromise 锁？
> 因为 `Agent` 没有跨多回合的 phase 状态机。它只需要追踪"当前 run"，而 `runPromise` 在 `agent_end` 时 resolve 即可。

## 🏗️ 何时用哪个？

### 选 `AgentHarness` 的场景
- ✅ 需要持久化（崩溃恢复）
- ✅ 需要 UI 友好的多 phase 状态机
- ✅ 需要 Skills / Templates / Resources
- ✅ 需要完整的配置管理 + 队列 + 21 种 Hook
- ✅ 需要 Compact / NavigateTree
- ✅ 多用户/多 session 并存

### 选 `Agent` 的场景
- ✅ **纯前端 / 浏览器** 部署（不需要 JSONL）
- ✅ **嵌入式 / 边缘 Worker**（每个调用独立的轻量实例）
- ✅ **单元测试**（不需要持久化副作用）
- ✅ **简单 CLI demo**（开箱即用，最小依赖）
- ✅ **状态变化由外部业务层管理**（比如 React/Vue 框架直接管理 state）

## 🔄 同源关系

两者都依赖同一个底层引擎：

```mermaid
graph LR
    A[AgentHarness] -->|createLoopConfig<br/>executeTurn| B[runAgentLoop]
    A2[Agent] -->|直接调用| B
    B -->|streamAssistantResponse| C[streamSimple]
```

> [!quote] 关键学习
> `AgentHarness` 是 `Agent` + 持久化 + 业务编排的"超集"。
> 但更准确地说，`AgentHarness` 把 `MutableAgentState` 替换成了**不可变快照**，把 `PendingMessageQueue` 散开成了 3 种语义队列，把直接的 setter 替换成了 5 套"立刻更新内存 + 挂起写入"模板。
> **这是软件工程中"抽象代价"的经典案例**：`AgentHarness` 体积大 2.5 倍，但获得了崩溃恢复、并发安全、配置可重放等能力。

## 📚 进一步阅读

- [[核心概念/AgentHarness]] — Harness 的完整设计哲学
- [[核心组件/AgentHarness类]] — Harness 的源码级拆解
- [[核心组件/AgentLoop函数]] — 两者共享的底层循环
- [[核心组件/核心类型]] — 类型系统的全景
