---
title: AgentHarness 类
tags:
  - component
  - implementation
---

# 🏛️ AgentHarness 类

如果说 [[核心概念/AgentHarness]] 描述了系统的设计哲学，那么本文将带你直接深入代码的战壕。`AgentHarness` 是位于 `packages/agent/src/harness/agent-harness.ts` 的一个巨大的门面类 (Facade Class)，是外部世界与 Agent 核心互动的**唯一安全入口**。本文基于其完整 1064 行实现，逐一拆解每一个内部状态、每一个方法和每一条事件流。

## 📍 源码位置与概览
`packages/agent/src/harness/agent-harness.ts`（1064 行）

这个类通过**三段泛型参数**实现了"对外稳定，对内灵活"的类型化设计：

```typescript
class AgentHarness<
    TSkill extends Skill = Skill,                       // 技能的具体类型
    TPromptTemplate extends PromptTemplate = PromptTemplate, // 模板的具体类型
    TTool extends AgentTool = AgentTool                  // 工具的具体类型
>
```

应用层可以在不修改核心代码的前提下，通过声明合并，把自己的领域类型注入到 Harness 中。

## 🧠 核心内部状态 (Private State)

为了实现其承诺的并发控制与多层隔离，Harness 的实例维护了**23 个内部状态字段**，按功能可分为 6 组：

```typescript
class AgentHarness {
    // === 1. 基础设施引用 (4 项) ===
    readonly env: ExecutionEnv;             // 跨平台的环境接口 (文件系统、Shell执行器)
    private session: Session;              // 对话树的持久化层引用
    private phase: AgentHarnessPhase;      // 状态机指针 (idle, turn, compaction, branch_summary, retry)
    private handlers: Map<string, Set<AgentHarnessHandler>>; // Hook 系统的监听器注册表 (key 含 "*" 通配)

    // === 2. 活配置 (Live Config, 6 项) ===
    private model: Model<any>;             // 当前大模型实例
    private thinkingLevel: ThinkingLevel;  // 思考等级 (off, minimal, low, medium, high, xhigh)
    private systemPrompt: string | ((ctx) => string | Promise<string>); // 系统提示词 (支持动态生成函数)
    private streamOptions: AgentHarnessStreamOptions;  // 底层网络流配置
    private getApiKeyAndHeaders?: (model) => Promise<{apiKey, headers?} | undefined>; // 动态 API Key 解析
    private resources: AgentHarnessResources;  // 技能 + 模板池

    // === 3. 工具池 (2 项) ===
    private tools: Map<string, TTool>;     // 完整工具池 (name → tool)
    private activeToolNames: string[];     // 当前被勾选激活的工具名称

    // === 4. 并发缓冲队列 (5 项) ===
    private pendingSessionWrites: PendingSessionWrite[]; // 忙碌时的挂起修改 (9 种 Entry 类型)
    private steerQueue: UserMessage[];     // 转向队列
    private steeringQueueMode: QueueMode;  // "all" | "one-at-a-time"
    private followUpQueue: UserMessage[];  // 后续队列
    private followUpQueueMode: QueueMode;  // "all" | "one-at-a-time"
    private nextTurnQueue: AgentMessage[]; // 强制预备队列 (无 mode 概念)

    // === 5. 运行态控制 (2 项) ===
    private runAbortController?: AbortController; // 供 abort() 随时切断底层网络的开关
    private runPromise?: Promise<void>;    // 用于 waitForIdle() 的锁
}
```

> [!info] 为什么 `runPromise` 是"门闩"而不是"信号量"？
> 它并不是为了互斥访问，而是为了**让外部可以 await**。当 `prompt()` 进入时它被 `new Promise(resolve => finish = resolve)` 创建，`finally` 块调用 `finish()`。`waitForIdle()` 仅仅是 `await this.runPromise`。这种"deferred promise" 模式比加锁更加优雅。

## 🔍 核心工作流：一场史诗级的 `executeTurn` 源码级拆解

当 UI 调用 `harness.prompt("帮我重构这段代码")` 时，系统到底发生了什么？真正的魔法发生在私有的 `executeTurn` 函数中。

### 阶段 1：组装与拦截

1. **清空预备队列**：如果 `nextTurnQueue` 里有消息（例如：系统强制插入了一段先决条件），它们会被取出，并**放置在用户的 prompt 之前**。
   ```typescript
   if (this.nextTurnQueue.length > 0) {
       const queuedMessages = this.nextTurnQueue.splice(0);
       messages = [...queuedMessages, messages[0]!];
   }
   ```
2. **触发 `before_agent_start` 钩子**：这是 `Hook` 链上的"倒数第二步"，插件可以最后修改 systemPrompt、追加隐藏的上下文：
   ```typescript
   const beforeResult = await this.emitHook({
       type: "before_agent_start",
       prompt: text,
       images: options?.images,
       systemPrompt: turnState.systemPrompt,
       resources: turnState.resources,
   });
   if (beforeResult?.messages) messages = [...messages, ...beforeResult.messages];
   ```

### 阶段 2：准备隔离沙箱

3. **接管中断权**：初始化一个全新的 `AbortController` 并赋值给 `this.runAbortController`。从这一刻起，`harness.abort()` 就能精准切断即将发生的网络请求。
4. **构建闭包锁**：创建 `getTurnState` 闭包函数。无论底层的 `AgentLoop` 循环跑了多久，它获取配置的唯一途径就是调用这个函数，而这个函数只会返回一开始被"快照"的 `TurnSnapshot`。

### 阶段 3：映射回调与点火

由于 `AgentLoop` 只是一个纯函数库，它不懂什么是 Hook。Harness 使用了**适配器模式 (Adapter)**，将自身的 Hook 系统伪装成 `AgentLoopConfig` 需要的回调函数：

```typescript
private createLoopConfig(getTurnState, setTurnState): AgentLoopConfig {
    return {
        model: getTurnState().model,  // 使用隔离快照中的模型
        reasoning: getTurnState().thinkingLevel === "off" ? undefined : getTurnState().thinkingLevel,
        convertToLlm,  // 来自 messages.ts，统一处理 CustomMessage → 标准 LLM 消息

        // 转换链：把底层 context 转换请求映射给上层的 "context" 钩子
        transformContext: async (messages) => {
            const result = await this.emitHook({ type: "context", messages: [...messages] });
            return result?.messages ?? messages;
        },

        // 早期退出：把底层拦截工具的需求，映射给上层的 "tool_call" 钩子
        beforeToolCall: async ({ toolCall, args }) => {
            const result = await this.emitHook({
                type: "tool_call",
                toolCallId: toolCall.id,
                toolName: toolCall.name,
                input: args as Record<string, unknown>,
            });
            return result ? { block: result.block, reason: result.reason } : undefined;
        },

        // 补丁累加：把底层工具结果修正需求，映射给上层的 "tool_result" 钩子
        afterToolCall: async ({ toolCall, args, result, isError }) => {
            const patch = await this.emitHook({
                type: "tool_result",
                toolCallId: toolCall.id,
                toolName: toolCall.name,
                input: args as Record<string, unknown>,
                content: result.content,
                details: result.details,
                isError,
            });
            return patch
                ? { content: patch.content, details: patch.details, isError: patch.isError, terminate: patch.terminate }
                : undefined;
        },

        // 保存点 + 新快照生成
        prepareNextTurn: async () => {
            await this.flushPendingSessionWrites();
            const nextTurnState = await this.createTurnState();
            setTurnState(nextTurnState);
            return {
                context: this.createContext(nextTurnState),
                model: nextTurnState.model,
                thinkingLevel: nextTurnState.thinkingLevel,
            };
        },

        // 三级队列的 drain 回调 (实际消费由 Harness 内部 `drainQueuedMessages` 实现)
        getSteeringMessages: async () => this.drainQueuedMessages(this.steerQueue, this.steeringQueueMode),
        getFollowUpMessages: async () => this.drainQueuedMessages(this.followUpQueue, this.followUpQueueMode),
    };
}
```

### 阶段 4：流函数注入（最精妙的部分）

`createStreamFn(getTurnState)` 是 Harness 与 Provider 之间的桥梁。它在每次 LLM 请求被发出前做了 3 件事：

```typescript
private createStreamFn(getTurnState): StreamFn {
    return async (model, context, streamOptions) => {
        const turnState = getTurnState();
        const auth = await this.getApiKeyAndHeaders?.(model);  // 动态 API key
        const snapshotOptions = {
            ...turnState.streamOptions,
            headers: mergeHeaders(turnState.streamOptions.headers, auth?.headers),
        };
        // 给钩子最后一次机会修改请求参数 (transport, headers, timeoutMs 等)
        const requestOptions = await this.emitBeforeProviderRequest(model, turnState.sessionId, snapshotOptions);
        return streamSimple(model, context, {
            // ...转发给底层 stream
            onPayload: async (payload) => await this.emitBeforeProviderPayload(model, payload),
            onResponse: async (response) => {
                await this.emitOwn(
                    { type: "after_provider_response", status: response.status, headers: ... },
                    streamOptions?.signal,
                );
            },
            // ...
            apiKey: auth?.apiKey,
        });
    };
}
```

> [!warning] 为什么 `getApiKeyAndHeaders` 是函数而不是字段？
> 因为像 GitHub Copilot 这类提供商会使用**短期 OAuth Token**，可能在工具执行的几分钟内就过期。`getApiKeyAndHeaders` 会在每次 LLM 请求前被调用，永远拿到最新鲜的 Token，且这个调用本身就是 async-aware 的。

### 阶段 5：失败料理与善后 (`finally` 块)

```typescript
} finally {
    try {
        // 1. 将大模型思考这几十秒期间，用户在 UI 上点击切换模型的动作（在 Pending 队列里），一次性安全地写入数据库。
        await this.flushPendingSessionWrites();
    } finally {
        // 2. 销毁打断控制器，防止内存泄漏
        this.runAbortController = undefined;
        // 3. 将系统的外层并发锁解除，允许下一次对话或历史压缩操作
        this.phase = "idle";
    }
}
```

## 🎬 入口方法：三种"开火方式"

```typescript
async prompt(text, options?): Promise<AssistantMessage>
async skill(name, additionalInstructions?): Promise<AssistantMessage>
async promptFromTemplate(name, args?): Promise<AssistantMessage>
```

三个方法的骨架**完全一致**：
1. `if (this.phase !== "idle") throw new AgentHarnessError("busy", ...)`
2. `this.phase = "turn"`
3. `const finishRunPromise = this.startRunPromise()` (创建锁)
4. `try { ... return await this.executeTurn(...) } catch { ... throw ... } finally { finishRunPromise() }`

它们**唯一的区别**在于如何从参数生成一个 `UserMessage` 字符串：
- `prompt`：直接用原文。
- `skill`：从 `resources.skills` 找到对应 skill，调用 `formatSkillInvocation(skill, additionalInstructions)` 包装成 `<skill name="..." location="...">...content...</skill>` 块。
- `promptFromTemplate`：从 `resources.promptTemplates` 找到对应模板，调用 `formatPromptTemplateInvocation(template, args)` 渲染占位符。

## 🚦 队列方法

```typescript
async steer(text, options?)    // 仅 busy 时允许，会 emit('queue_update')
async followUp(text, options?) // 仅 busy 时允许
async nextTurn(text, options?) // 永远允许 (idle 时也允许，体现"预备"语义)
```

调用任意一个之后，Harness 都会 `await this.emitQueueUpdate()`，让你能立刻在 UI 上看到队列长度的变化（"Steering: 1 message"）。

## 🛠 持久化操作：appendMessage、compact、navigateTree

### `appendMessage(message)`：智能入库
```typescript
async appendMessage(message: AgentMessage) {
    if (this.phase === "idle") {
        await this.session.appendMessage(message);
    } else {
        this.pendingSessionWrites.push({ type: "message", message });
    }
}
```
- Idle 时：立刻落盘。
- Busy 时：进入 Pending 队列，延后到 `turn_end` 时被 `flushPendingSessionWrites` 一并冲刷。

### `compact(customInstructions?)`：历史压缩

`compact()` 是 Harness 最复杂的 API 之一：
1. 切换 phase 到 `compaction`（任何 `prompt/compact/navigateTree` 都会被 busy 拒绝）。
2. 调用 `prepareCompaction(branchEntries, DEFAULT_COMPACTION_SETTINGS)` 分析当前分支，规划切割点 + 准备 FileOps。
3. 触发 `session_before_compact` 钩子，**允许 Hook 取消整个压缩 (`cancel: true`)** 或**直接提供自己的压缩结果 (`compaction: { summary, firstKeptEntryId, tokensBefore, details }`)**。
4. 如果没有钩子提供结果，调用 `compact(preparation, model, apiKey, headers, customInstructions, ...)` 让 LLM 自己生成摘要。
5. 写入 `CompactionEntry` 到 Session。
6. 触发 `session_compact` 事件。
7. **无论成败**，`finally` 中 `this.phase = "idle"`。

> [!tip] Hook 提供压缩结果的威力
> 如果一个企业希望使用"私有 LLM 摘要"或"基于规则的关键词提取"取代通用 LLM 摘要，只需要在 `session_before_compact` 钩子里返回 `{ compaction: { ... } }`，Harness 就**完全跳过**对 LLM 的调用，直接使用你提供的结果，并且仍然会发出 `session_compact` 事件，标记 `fromHook: true`。

### `navigateTree(targetId, options?)`：分支时光机

当你点击历史记录的某条消息说"从这里重新开始"：
1. phase 切到 `branch_summary`。
2. 找到目标 entry（必须是 user 消息，否则回退到它的 parent）。
3. 调用 `collectEntriesForBranchSummary(session, oldLeafId, targetId)` 找出从 LCA 到 oldLeaf 的所有 entry。
4. 触发 `session_before_tree` 钩子。
5. 如果用户传了 `summarize: true`，调用 `generateBranchSummary(entries, options)` 让 LLM 写复盘报告。
6. 调用 `session.moveTo(newLeafId, summary?)` 切换分支指针 + 写入 `branch_summary` entry。
7. 触发 `session_tree` 事件。
8. 返回 `{ cancelled, editorText, summaryEntry }`，其中 `editorText` 是被导航到的用户消息的内容（用于回填到 UI 输入框）。

## ⚙️ 活配置 Setters：活更新 + 挂起写入的 5 套模板

`setModel / setThinkingLevel / setTools / setActiveTools / setResources` 都遵循**同一个模板**：

```typescript
async setModel(model: Model<any>) {
    const previousModel = this.model;
    if (this.phase === "idle") {
        await this.session.appendModelChange(model.provider, model.id);
    } else {
        this.pendingSessionWrites.push({ type: "model_change", provider: model.provider, modelId: model.id });
    }
    this.model = model;  // 立刻更新活配置
    await this.emitOwn({ type: "model_update", model, previousModel, source: "set" });
}
```

**三步走**：
1. 决定是直接落盘（idle）还是挂起写入（busy）。
2. 立刻更新内存中的活配置。
3. 发出 `xxx_update` 事件给所有订阅者。

> [!tip] `setStreamOptions` / `setSteeringMode` / `setFollowUpMode` 是例外
> 这三个 Setter **不会**产生 Pending 写入，也不会发 update 事件。它们纯粹是"运行时网络层配置"或"队列消费行为"，不属于可重放的历史事实。

## 🛑 `abort()` 完整流程

```typescript
async abort(): Promise<AbortResult> {
    // 1. 复制并清空 steer/followUp 队列 (nextTurn 不清空)
    const clearedSteer = [...this.steerQueue];
    const clearedFollowUp = [...this.followUpQueue];
    this.steerQueue = [];
    this.followUpQueue = [];

    // 2. 触发网络层中断
    this.runAbortController?.abort();

    // 3. 三步错误累积 (emitQueueUpdate, waitForIdle, emit abort)
    const errors: Error[] = [];
    try { await this.emitQueueUpdate(); } catch (e) { errors.push(toError(e)); }
    try { await this.waitForIdle(); }   catch (e) { errors.push(toError(e)); }
    try { await this.emitOwn({ type: "abort", clearedSteer, clearedFollowUp }); }
                                                  catch (e) { errors.push(toError(e)); }
    if (errors.length > 0) {
        throw new AgentHarnessError("hook", "Abort completed with errors", aggregate(errors));
    }
    return { clearedSteer, clearedFollowUp };
}
```

> [!warning] `abort` 不会清空 `nextTurnQueue`
> 这是有意为之。`nextTurn` 的语义是"下一回合之前要插入的消息"，即便你在 turn 中途 abort 了它，下一次 `prompt` 启动时它依然有效。`steer` 和 `followUp` 的语义是"对当前回合而言的扰动"，abort 后它们就没有意义了。

## 🛰 Provider 层的 3 个细粒度 Hook

Harness 在与大模型 HTTP 层的边界上精心设计了 3 个 Hook，按调用顺序：

| 顺序 | Hook 名 | 触发时机 | 返回值语义 |
|---|---|---|---|
| 1 | `before_provider_request` | 每次 LLM 请求前 | 返回 `streamOptions` 增量 patch |
| 2 | `before_provider_payload` | 序列化 HTTP body 之后 | 返回**整个**新 payload |
| 3 | `after_provider_response` | 收到 HTTP 响应后 | 仅用于观察，不接受返回值 |

> [!example] 典型用法
> - **OAuth 代理插件**：`before_provider_request` 中检查 Token 是否过期，过期就调用 `setStreamOptions` 注入新的 headers。
> - **审计插件**：`after_provider_response` 中读取 status code 与 headers，判断是否触发了 RateLimit。
> - **请求体脱敏插件**：`before_provider_payload` 中扫描所有 user message 的文本，把 `sk-xxx` 替换成 `sk-***`。

## 🪝 `emitBeforeProviderRequest` 的迭代模型（细节）

这三个 Provider Hook 中，`emitBeforeProviderRequest` 的实现最特殊，它会**链式应用 patch**：

```typescript
private async emitBeforeProviderRequest(model, sessionId, streamOptions) {
    let current = cloneStreamOptions(streamOptions);
    const handlers = this.getHandlers("before_provider_request");
    if (!handlers) return current;
    for (const handler of handlers) {
        const result = await handler({ type: "before_provider_request", ..., streamOptions: cloneStreamOptions(current) });
        if (result?.streamOptions) {
            current = applyStreamOptionsPatch(current, result.streamOptions);
        }
    }
    return current;
}
```

注意 `applyStreamOptionsPatch` 使用 `Object.hasOwn` 来判断 patch 是否显式声明了某字段，使得 `headers: undefined` 和 "没声明 headers" 是不同的语义。

## 📡 事件订阅：subscribe vs on

```typescript
subscribe(listener: (event, signal?) => Promise<void> | void): () => void
on<TType>(type: TType, handler: (event) => ResultMap[TType]): () => void
```

- `subscribe` 内部的存储 key 是固定字符串 `"*"`。`emit` 时除了调用对应 `type` 的 handlers，**还会**调用 `*` 的 handlers。
- `on` 在注册时执行**类型级别**的强校验 (因为 `TType extends keyof AgentHarnessEventResultMap`)，所以无法注册到不存在的类型。

## 🔚 内部辅助函数

```typescript
function createUserMessage(text, images?): UserMessage
function createFailureMessage(model, error, aborted): AssistantMessage
function cloneStreamOptions(opts?): AgentHarnessStreamOptions  // 浅拷贝
function mergeHeaders(...sources): Record<string, string> | undefined  // 多源合并
function findDuplicateNames(names): string[]
function applyStreamOptionsPatch(base, patch): AgentHarnessStreamOptions
function normalizeHarnessError(error, fallbackCode): AgentHarnessError
function normalizeHookError(error): AgentHarnessError
```

`normalizeHarnessError` 是一段漂亮的错误归一化器：
```typescript
function normalizeHarnessError(error, fallbackCode) {
    if (error instanceof AgentHarnessError) return error;
    const cause = toError(error);
    if (cause instanceof SessionError)         return new AgentHarnessError("session", cause.message, cause);
    if (cause instanceof CompactionError)      return new AgentHarnessError("compaction", cause.message, cause);
    if (cause instanceof BranchSummaryError)   return new AgentHarnessError("branch_summary", cause.message, cause);
    return new AgentHarnessError(fallbackCode, cause.message, cause);
}
```

它确保了上层永远只会看到 `AgentHarnessError`，而不会因为 Session 层的 `SessionError` 穿透到 UI。

## 🛡 工具名校验的"三连校验"

在构造函数和 `setTools/setActiveTools` 中，Harness 都会执行：
```typescript
private validateUniqueNames(names, message) { ... }  // 不允许重名
private validateToolNames(toolNames, tools) {
    this.validateUniqueNames(toolNames, "Duplicate active tool name(s)");
    const missing = toolNames.filter((name) => !tools.has(name));
    if (missing.length > 0) throw new AgentHarnessError("invalid_argument", `Unknown tool(s): ${...}`);
}
```

> [!warning] `activeToolNames` 引用但未注册的工具是致命错误
> 不同于"运行时找不到工具"（那只是生成一条错误 toolResult），在**配置阶段**发现"激活了不存在的工具"会被立即抛出 `invalid_argument` 错误。这意味着应用层的"开关工具" UI 不能发出不一致的请求。

---

> [!tip] 阅读源码的最佳切入点
> 不要试图从头到尾读这 1000 行代码。
> 1. 先看 `constructor`，了解它有哪些工具和依赖。
> 2. 跳到 `createLoopConfig`，看它是怎么把自己装扮成底层的配置对象的。
> 3. 精读 `executeTurn` 的 `try...finally` 结构，体会其坚如磐石的防御性编程风格。
> 4. 最后看 `compact` / `navigateTree` / `abort`，体会三种"长时间操作的 IO 边界"如何用同一套 try/finally 模式处理。
