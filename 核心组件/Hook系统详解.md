---
title: Hook 系统详解
tags:
  - component
  - hooks
  - extensibility
---

# 🪝 Hook 系统详解 (21 种 AgentHarnessEvent)

> [!info] 本文是 [[核心概念/钩子与事件]] 与 [[参考资料/钩子设计]] 的补充，主要从 `agent-harness.ts` 实际实现的视角，逐一拆解 **21 个 Hook 事件的字段、触发点、返回值类型、reducer 语义**。

`AgentHarness` 暴露了 21 种类型化 Hook 事件 + 1 个全局 `subscribe` 旁路。每一种都对应一个明确的工程意图。

## 🗂 21 种 Hook 全景

```mermaid
graph LR
    subgraph "回合生命周期"
        BAS[before_agent_start] --> A
        AR1[context]
        BPR[before_provider_request]
        BPP[before_provider_payload]
        APR2[after_provider_response]
    end
    subgraph "工具执行"
        TC[tool_call] --> TR[tool_result]
    end
    subgraph "持久化与导航"
        SBC[session_before_compact] --> SC[session_compact]
        SBT[session_before_tree] --> ST[session_tree]
    end
    subgraph "活配置变更 (无返回值)"
        MU[model_update]
        TLU[thinking_level_update]
        RU[resources_update]
        TU[tools_update]
    end
    subgraph "同步协调 (无返回值)"
        QU[queue_update]
        SP[save_point]
        AB[abort]
        ST2[settled]
    end

    A((register / dispatch))
```

## 📋 详细字段与语义

### 1. `before_agent_start` (转换链 + 可短路)

| 维度 | 内容 |
|---|---|
| 触发点 | `executeTurn` 阶段 1 末尾，nextTurn 注入后、第一次 LLM 请求前 |
| 入参 | `prompt: string`, `images?`, `systemPrompt: string`, `resources: AgentHarnessResources` |
| 期望返回 | `{ messages?: AgentMessage[]; systemPrompt?: string }` |
| Reducer | **Patch 累加**：所有 handler 的 `messages` 数组按顺序 concat 到用户输入之后；`systemPrompt` 以后注册者覆盖前者 |
| 不可短路 | 是 (积累型) |

> [!example] 用法
> 1. 上下文注入插件：读取当前目录树，附加 `messages: [{ role: "user", content: "CWD: ...", ... }]`。
> 2. A/B 测试插件：随机挑选 prompt 模板，覆盖 `systemPrompt`。

### 2. `context` (转换链)

| 维度 | 内容 |
|---|---|
| 触发点 | 每次 LLM 请求前，在 `convertToLlm` 之前 |
| 入参 | `messages: AgentMessage[]` |
| 期望返回 | `{ messages: AgentMessage[] }` |
| Reducer | **转换链**：链上每个 handler 看到的都是上一个 handler 的输出 |
| 不可短路 | 是 |

> [!example] 用法
> 1. 上下文窗口管理：超出 token 限制时剪掉旧消息。
> 2. 隐私脱敏：扫描 `messages`，把所有 email 替换成 `[REDACTED]`。

### 3. `before_provider_request` (链式 patch)

| 维度 | 内容 |
|---|---|
| 触发点 | 每次 LLM 请求前，在 `streamSimple` 调用前 |
| 入参 | `model: Model<any>`, `sessionId: string`, `streamOptions: AgentHarnessStreamOptions` |
| 期望返回 | `{ streamOptions?: AgentHarnessStreamOptionsPatch }` |
| Reducer | **链式 patch**：`applyStreamOptionsPatch` 会按注册顺序合并 patches |
| 不可短路 | 是 |

> [!warning] `headers/metadata` 的 `undefined = 删除` 语义
> 这一对字段使用 Patch 模式，允许 Hook 精准删除某 key 或整体清空（详见 [[核心概念/AgentHarness#🔌 网络层与流式选项 StreamOptions]]）。

### 4. `before_provider_payload` (转换链)

| 维度 | 内容 |
|---|---|
| 触发点 | 序列化 HTTP body 之后，发往 Provider 之前 |
| 入参 | `model: Model<any>`, `payload: unknown` |
| 期望返回 | `{ payload: unknown }` |
| Reducer | **转换链**：每个 handler 可以完全重写 payload |
| 不可短路 | 是 |

> [!example] 用法
> 1. 请求体审计：扫描 payload，把所有匹配 `sk-[a-z0-9]+` 的字符串替换成 `sk-***`。
> 2. 自定义模型：把 `model.id === "my-proxy"` 的请求重写到自己的代理服务器。

### 5. `after_provider_response` (只读，无返回值)

| 维度 | 内容 |
|---|---|
| 触发点 | Provider 返回 HTTP 响应后，无论成功失败 |
| 入参 | `status: number`, `headers: Record<string, string>` |
| 期望返回 | `undefined`（被忽略） |
| Reducer | 全部 handler 都执行，不收集结果 |
| 不可短路 | 否（语义上是纯观察） |

> [!example] 用法
> 1. RateLimit 监控：检查 `headers["x-ratelimit-remaining"]`，记录到监控系统。
> 2. 失败预警：连续 3 次 status >= 500，触发告警。

### 6. `tool_call` (早期退出)

| 维度 | 内容 |
|---|---|
| 触发点 | 工具参数校验通过之后、`tool.execute()` 之前 |
| 入参 | `toolCallId`, `toolName`, `input: Record<string, unknown>` |
| 期望返回 | `{ block?: boolean; reason?: string }` |
| Reducer | **早期退出**：返回 `block: true` 后所有后续 handler 全部跳过 |
| 不可短路 | 否（短路即熔断） |

> [!example] 用法
> 1. 黑名单：拦截任何 `bash` 工具带 `rm -rf` 的调用。
> 2. 配额检查：单个工具被调用超过 100 次时阻断。

### 7. `tool_result` (补丁累加)

| 维度 | 内容 |
|---|---|
| 触发点 | 工具执行完毕、写入 Session 之前 |
| 入参 | `toolCallId`, `toolName`, `input`, `content: (TextContent|ImageContent)[]`, `details: unknown`, `isError: boolean` |
| 期望返回 | `{ content?, details?, isError?, terminate? }` |
| Reducer | **补丁累加**：浅层按字段合并；`terminate: true` 表示该工具批次后 Agent 应停止 |
| 不可短路 | 是 |

> [!example] 用法
> 1. 错误提升：把工具返回的 `isError: false` 但内容含 `"ENOENT"` 的标记为 `isError: true`。
> 2. 敏感数据删除：在 `content` 中删除特定字段。
> 3. 早停信号：检测到工具返回的 `details.aborted === true` 时返回 `terminate: true`，让 Loop 优雅退出。

### 8. `session_before_compact` (可短路)

| 维度 | 内容 |
|---|---|
| 触发点 | `compact()` 进入 phase 后、调用 LLM 摘要前 |
| 入参 | `preparation: CompactionPreparation`, `branchEntries: SessionTreeEntry[]`, `customInstructions?`, `signal` |
| 期望返回 | `{ cancel?: boolean; compaction?: CompactResult }` |
| Reducer | **Patch 累加 + 可短路**：`cancel: true` 中止；`compaction` 提供则跳过 LLM |
| 不可短路 | 是（积累型） |

> [!example] 用法
> 1. 取消压缩：用户在大文件任务中点击"暂停优化"时返回 `cancel: true`。
> 2. 私有压缩：使用企业内网的 LLM 摘要服务，返回 `compaction: { ... }`。

### 9. `session_compact` (只读)

| 维度 | 内容 |
|---|---|
| 触发点 | `CompactionEntry` 写入 Session 之后 |
| 入参 | `compactionEntry: CompactionEntry`, `fromHook: boolean` |
| 期望返回 | `undefined` |
| Reducer | 全部执行 |
| 不可短路 | 否 |

> [!example] 用法
> 1. 压缩效果追踪：读取 `compactionEntry.tokensBefore` 与实际节省的 tokens 差。
> 2. 提醒用户：把压缩事件广播到 UI "已为您清理 30K tokens 上下文"。

### 10. `session_before_tree` (可短路)

| 维度 | 内容 |
|---|---|
| 触发点 | `navigateTree()` 找到 LCA 后、调用 LLM 摘要前 |
| 入参 | `preparation: TreePreparation`, `signal` |
| 期望返回 | `{ cancel?, summary?: { summary, details? }, customInstructions?, replaceInstructions?, label? }` |
| Reducer | **Patch 累加 + 可短路** |
| 不可短路 | 是 |

### 11. `session_tree` (只读)

| 维度 | 内容 |
|---|---|
| 触发点 | 分支指针已切换 + `BranchSummaryEntry` 已落盘 |
| 入参 | `newLeafId`, `oldLeafId`, `summaryEntry?`, `fromHook?` |
| 期望返回 | `undefined` |
| Reducer | 全部执行 |
| 不可短路 | 否 |

### 12. `model_update` (无返回值)

| 维度 | 内容 |
|---|---|
| 触发点 | `setModel()` 末尾 |
| 入参 | `model`, `previousModel: Model|undefined`, `source: "set"|"restore"` |
| 期望返回 | `undefined` |
| Reducer | 全部执行 |
| 不可短路 | 否 |

### 13. `thinking_level_update` (无返回值)

| 维度 | 内容 |
|---|---|
| 触发点 | `setThinkingLevel()` 末尾 |
| 入参 | `level`, `previousLevel` |
| 期望返回 | `undefined` |

### 14. `tools_update` (无返回值)

| 维度 | 内容 |
|---|---|
| 触发点 | `setTools()` / `setActiveTools()` 末尾 |
| 入参 | `toolNames`, `previousToolNames`, `activeToolNames`, `previousActiveToolNames`, `source` |
| 期望返回 | `undefined` |

### 15. `resources_update` (无返回值)

| 维度 | 内容 |
|---|---|
| 触发点 | `setResources()` 末尾 |
| 入参 | `resources`, `previousResources` |
| 期望返回 | `undefined` |

### 16. `queue_update` (无返回值)

| 维度 | 内容 |
|---|---|
| 触发点 | 任何 `steer/followUp/nextTurn` 之后，以及 `drainQueuedMessages` 之后 |
| 入参 | `steer: AgentMessage[]`, `followUp: AgentMessage[]`, `nextTurn: AgentMessage[]` |
| 期望返回 | `undefined` |
| Reducer | 全部执行 |
| 不可短路 | 否 |

> [!example] 用法
> 1. UI 队列指示器：实时显示"Steering: 2 messages"。
> 2. 审计：把队列变化写入操作日志。

### 17. `save_point` (无返回值)

| 维度 | 内容 |
|---|---|
| 触发点 | `turn_end` 事件处理后，Pending 写入已冲刷 |
| 入参 | `hadPendingMutations: boolean` |
| 期望返回 | `undefined` |
| Reducer | 全部执行 |
| 不可短路 | 否 |

> [!example] 用法
> 1. UI 同步信号：UI 可以安全地刷新所有面板。
> 2. 客户端同步：把状态推送给后端服务。

### 18. `abort` (无返回值)

| 维度 | 内容 |
|---|---|
| 触发点 | `abort()` 末尾 |
| 入参 | `clearedSteer: AgentMessage[]`, `clearedFollowUp: AgentMessage[]` |
| 期望返回 | `undefined` |
| Reducer | 全部执行 |
| 不可短路 | 否 |

### 19. `settled` (无返回值)

| 维度 | 内容 |
|---|---|
| 触发点 | `agent_end` 之后、phase 已置为 `idle` |
| 入参 | `nextTurnCount: number`（nextTurn 队列残留消息数） |
| 期望返回 | `undefined` |
| Reducer | 全部执行 |
| 不可短路 | 否 |

> [!example] 用法
> 1. 提示用户："本次回合已结束，是否提交您刚才 type 的 follow-up？"（根据 `nextTurnCount` 决定）。

## 🔬 三个发射器的实现差异

Harness 内部有 3 个 `emit*` 私有方法，对应不同的 reducer 策略：

```typescript
// 1. emitHook - 取最后一个有返回值的 handler 的结果
private async emitHook<TType>(event) {
    const handlers = this.getHandlers(event.type);
    let lastResult;
    for (const handler of handlers) {
        const result = await handler(event);
        if (result !== undefined) lastResult = result;  // 取最后一个
    }
    return lastResult;
}

// 2. emitBeforeProviderRequest - 链式应用 streamOptionsPatch
private async emitBeforeProviderRequest(model, sessionId, streamOptions) {
    let current = cloneStreamOptions(streamOptions);
    for (const handler of handlers) {
        const result = await handler({ ..., streamOptions: cloneStreamOptions(current) });
        if (result?.streamOptions) current = applyStreamOptionsPatch(current, result.streamOptions);
    }
    return current;
}

// 3. emitBeforeProviderPayload - 链式重写 payload
private async emitBeforeProviderPayload(model, payload) {
    let current = payload;
    for (const handler of handlers) {
        const result = await handler({ ..., payload: current });
        if (result !== undefined) current = result.payload;
    }
    return current;
}
```

> [!tip] 三个 reducer 模式
> | 模式 | 适用场景 | 优先级 |
> |---|---|---|
> | `emitHook` | 简单最后胜出 (用于大多数事件) | 后注册者覆盖前者 |
> | `emitBeforeProviderRequest` | 增量 patch (头/元数据) | patch 累加 |
> | `emitBeforeProviderPayload` | 完整重写 (payload 整体替换) | 后注册者完全覆盖 |
>
> 这种"为不同事件设计最合适 reducer"的设计哲学，**比强行套用一种 reducer** 更加务实。

## 🧪 错误处理与"勇往直前"策略

所有 `emit*` 内部都包裹了 `try-catch`：

```typescript
try {
    await handler(event);
} catch (error) {
    throw normalizeHookError(error);  // 归一化为 AgentHarnessError("hook", ...)
}
```

> [!danger] Hook 失败会让整个回合失败吗？
> **会**。`AgentHarnessError("hook", ...)` 会被冒泡到 `executeTurn` 的 `try-catch` 中，导致 `prompt()` reject。
> 但请注意：这意味着**状态变更可能已经发生**！例如 `setModel` 的 `emitOwn({ type: "model_update" })` 已经发完了，但**下游的监听器**抛错了，此时 `model_update` 已经发出。
> 这是"勇往直前"策略：在 Hook 失败后**不**回滚已应用的状态变更，因为监听器只被通知了状态变更，不应承担变更的"可逆性"。

## 🧷 Handler 注册表的数据结构

```typescript
private handlers = new Map<string, Set<AgentHarnessHandler>>();
```

- Key 是事件类型字符串，`"*"` 是 `subscribe` 的通配符。
- Value 是 `Set`，保证同一 handler 不会被重复注册。
- 注册返回的 `unsubscribe` 函数就是 `() => handlers.delete(handler)`。

## 🔁 事件触发的统一模式

```typescript
// 例子：queue_update 事件
private async emitQueueUpdate() {
    await this.emitOwn({
        type: "queue_update",
        steer: [...this.steerQueue],         // 复制后再发
        followUp: [...this.followUpQueue],
        nextTurn: [...this.nextTurnQueue],
    });
}
```

> [!tip] **为什么 emit 前要复制？**
> 因为 handler 是异步的，如果它读了 `steerQueue` 之后又调用 `steerQueue.push(...)`，会污染后续逻辑。复制（slice）保证了事件数据的"快照语义"。

---

> [!quote] 关键学习
> 21 种事件的设计展示了**接口设计的颗粒度**：不是把所有可能的注入点都做成一个超级 Hook（那样会让 reducer 模式难以设计），也不是过度细粒度（那样会让 hook 注册代码爆炸）。
> 它把"修改消息流"、"修改网络参数"、"修改工具执行"、"修改系统行为"四类完全不同的关注点彻底拆开，每一类都有最适合的 reducer 策略。
