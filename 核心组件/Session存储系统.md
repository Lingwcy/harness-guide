---
title: Session 存储系统
tags:
  - component
  - session
  - persistence
---

# 🌲 Session 存储系统 (Session / SessionTreeEntry / Repo)

> [!info] 本文是 [[底层基建/对话树与持久化引擎]] 的代码级补充，深入 `session/session.ts`、`session/jsonl-storage.ts` 与 `session/jsonl-repo.ts` 的实现细节。

Session 是 Agent 的"事实之源 (Single Source of Truth)"。所有对话消息、配置变更、压缩记录、分支切换、标签——一切都以**不可变的追加日志 (Append-only Log)** 形式存在。

## 🧬 SessionTreeEntry：10 种 Entry 类型

整个对话树由 10 种 Entry 构成，它们共享一个基础接口：

```typescript
interface SessionTreeEntryBase {
    type: string;           // 区分 entry 类型的判别字段
    id: string;             // 唯一 ID (8 字符 UUIDv7 前缀)
    parentId: string | null; // 父节点 ID，根节点为 null
    timestamp: string;      // ISO 8601 字符串
}
```

### 完整类型清单

| 类型 | 关键字段 | 语义 | 谁会写它 |
|---|---|---|---|
| `message` | `message: AgentMessage` | 对话中的一条消息 | Harness 通过 `session.appendMessage()` |
| `thinking_level_change` | `thinkingLevel: string` | 切换推理深度 | `setThinkingLevel()` |
| `model_change` | `provider, modelId` | 切换大模型 | `setModel()` |
| `active_tools_change` | `activeToolNames: string[]` | 切换激活工具集 | `setTools()` / `setActiveTools()` |
| `compaction` | `summary, firstKeptEntryId, tokensBefore, details?, fromHook?` | 历史压缩产物 | `compact()` |
| `branch_summary` | `fromId, summary, details?, fromHook?` | 分支导航复盘 | `navigateTree()` |
| `custom` | `customType, data?` | 应用自定义事件 | `session.appendCustomEntry()` |
| `custom_message` | `customType, content, display, details?` | 自定义消息（可显示给 LLM） | `session.appendCustomMessageEntry()` |
| `label` | `targetId, label?` | 给某条 entry 打标签 | `session.appendLabel()` |
| `session_info` | `name?` | 会话命名（保留旧字段名 `session_info`） | `appendSessionName()` |
| `leaf` | `targetId: string\|null` | 显式记录当前分支指针 | `setLeafId()` |

> [!note] `session_info` 的历史命名
> Entry 类型 `session_info` 在数据库里叫这个老名字（"会话信息"），但写入它的 API 是 `appendSessionName`。这是为了向后兼容老版本的 JSONL 文件。

## 🔄 `buildSessionContext`：从树到上下文的归约算法

每次 Harness 启动新回合时，都会调用 `session.buildContext()` 重建当前上下文。**这是整个系统的"宇宙归约器"**。

```typescript
function buildSessionContext(pathEntries: SessionTreeEntry[]): SessionContext {
    let thinkingLevel = "off";
    let model: { provider, modelId } | null = null;
    let activeToolNames: string[] | null = null;
    let compaction: CompactionEntry | null = null;

    for (const entry of pathEntries) {
        // 第一遍：扫描配置状态变更
        if (entry.type === "thinking_level_change")   thinkingLevel = entry.thinkingLevel;
        else if (entry.type === "model_change")        model = { provider, modelId };
        else if (entry.type === "message" && entry.message.role === "assistant")
                                                       model = { provider: ..., modelId: ... };
        else if (entry.type === "active_tools_change") activeToolNames = [...entry.activeToolNames];
        else if (entry.type === "compaction")          compaction = entry;
    }
    // 第二遍：构建消息数组
    // 如果有 compaction：从 compaction 节点之后按 "compaction + firstKept" 重组
    // 否则：把所有 message/custom_message/branch_summary entry 转成 AgentMessage
}
```

> [!warning] 模型推断的两条路径
> 1. 显式：`model_change` entry 显式记录了某次切换。
> 2. 隐式：最后一条成功的 `assistant` 消息也可以被用来推断当前模型（因为 assistant 消息本身就携带了 provider/model 字段）。
>
> 这意味着即使历史日志里**没有** `model_change`，只要 assistant 消息存在，系统也能正确恢复。

## 🧮 消息数组的特殊装配规则

```typescript
if (compaction) {
    messages.push(createCompactionSummaryMessage(...));  // 1. 先放 compaction 摘要
    const compactionIdx = ...;
    let foundFirstKept = false;
    for (let i = 0; i < compactionIdx; i++) {
        if (entry.id === compaction.firstKeptEntryId) foundFirstKept = true;
        if (foundFirstKept) appendMessage(entry);  // 2. 从 firstKept 到 compaction 之前
    }
    for (let i = compactionIdx + 1; i < pathEntries.length; i++) {
        appendMessage(pathEntries[i]!);  // 3. compaction 之后的所有消息
    }
} else {
    for (const entry of pathEntries) appendMessage(entry);
}
```

> [!tip] `firstKeptEntryId` 的妙用
> 压缩可能发生在一个**还没结束的回合**中间（split turn）。`firstKeptEntryId` 指明"压缩后仍然保留的最近一条 entry"。`buildSessionContext` 严格按顺序拼接，确保**被压缩的旧消息以 summary 形式放在最前，紧跟 firstKept 之后到 compaction 之间的消息，最后是 compaction 之后的新消息**。

## 📂 SessionStorage 接口

```typescript
interface SessionStorage<TMetadata extends SessionMetadata = SessionMetadata> {
    getMetadata(): Promise<TMetadata>;
    getLeafId(): Promise<string | null>;
    setLeafId(leafId: string | null): Promise<void>;  // 切换当前分支指针
    createEntryId(): Promise<string>;                  // 生成 8 字符 UUIDv7
    appendEntry(entry: SessionTreeEntry): Promise<void>;
    getEntry(id: string): Promise<SessionTreeEntry | undefined>;
    findEntries<TType>(type: TType): Promise<...>;    // 按类型查询
    getLabel(id: string): Promise<string | undefined>;
    getPathToRoot(leafId: string | null): Promise<SessionTreeEntry[]>;  // 关键：返回叶→根的链
    getEntries(): Promise<SessionTreeEntry[]>;       // 返回所有 entry（顺序为写入顺序）
}
```

`getPathToRoot(leafId)` 是整个 Session 系统的核心算法：从 leafId 出发，沿 `parentId` 链一直回溯到根，返回**倒序**的 entry 数组（最新在前）。这就是 `buildContext` 所需的"时间线"。

## 💾 JSONL 存储实现 (`JsonlSessionStorage`)

### 文件结构

```jsonl
{"type":"session","version":3,"id":"...","timestamp":"...","cwd":"...","parentSession":"..."}
{"type":"message","id":"abc","parentId":null,"timestamp":"...","message":{...}}
{"type":"model_change","id":"def","parentId":"abc","timestamp":"...","provider":"openai","modelId":"gpt-4o"}
{"type":"message","id":"ghi","parentId":"def","timestamp":"...","message":{...}}
...
{"type":"leaf","id":"xyz","parentId":"ghi","timestamp":"...","targetId":"ghi"}
```

> [!info] Header 在第一行
> Header 必须是文件第一行，包含 session 级别元数据（id, timestamp, cwd, parentSession）。其余每行都是一个 entry。

### 关键算法：`getPathToRoot`

```typescript
async getPathToRoot(leafId: string | null): Promise<SessionTreeEntry[]> {
    const byId = this.byId;  // id → entry 的 Map
    const path: SessionTreeEntry[] = [];
    let currentId = leafId;
    while (currentId !== null) {
        const entry = byId.get(currentId);
        if (!entry) break;
        path.push(entry);
        currentId = entry.parentId;
    }
    return path;  // 倒序：[leaf, parent, grandparent, ..., root]
}
```

> [!tip] 为什么 O(N) 算法却很快？
> `byId` Map 在 `JsonlSessionStorage` 构造时一次性建立。`getPathToRoot` 实际上是 O(深度)，对于几百轮的对话来说就是几十次哈希查找。

### 关键算法：`setLeafId` + 自动 leaf entry

```typescript
async setLeafId(leafId: string | null): Promise<void> {
    this.currentLeafId = leafId;
    await this.appendEntry({
        type: "leaf",
        id: await this.createEntryId(),
        parentId: this.lastEntryId,  // 永远指向最后一条 entry
        timestamp: new Date().toISOString(),
        targetId: leafId,
    });
}
```

> [!warning] `setLeafId` 会写入一个 `leaf` entry
> 这不是简单的"内存赋值"！每次切换分支都会**在数据库里留痕**。这保证了崩溃后可以从最后一条 `leaf` entry 准确恢复当前分支指针。

### 关键算法：`createEntryId` 8 字符冲突避免

```typescript
function generateEntryId(byId: { has(id: string): boolean }): string {
    for (let i = 0; i < 100; i++) {
        const id = uuidv7().slice(0, 8);
        if (!byId.has(id)) return id;
    }
    return uuidv7();
}
```

只取 UUIDv7 的前 8 个字符 = 32 位熵。100 次重试仍冲突的概率约为 $100/2^{32} \approx 2.3 \times 10^{-8}$。**完全够用**。

## 📚 SessionRepo：会话仓库

```typescript
interface SessionRepo<TMetadata, TCreateOptions, TListOptions> {
    create(options: TCreateOptions): Promise<Session<TMetadata>>;
    open(metadata: TMetadata): Promise<Session<TMetadata>>;
    list(options?: TListOptions): Promise<TMetadata[]>;     // 列出所有 session
    delete(metadata: TMetadata): Promise<void>;
    fork(source: TMetadata, options: SessionForkOptions & TCreateOptions): Promise<Session<TMetadata>>;
}
```

两种实现：
- `JsonlSessionRepo`：磁盘存储，每个 session 一个 `.jsonl` 文件，按 cwd 索引。
- `MemoryRepo`：内存存储，用于测试。

### `fork` 的语义

`fork(source, { entryId, position, id, cwd, parentSessionPath })` 创建一个新 session，新 session 的"根"指向 source 中某条 entry：

- `position: "before"`：根的 parentId 设为 entryId（表示从此 entry **之前**分叉）。
- `position: "at"`：根的 parentId 设为 entryId 的 parentId（表示从此 entry **所在位置**分叉）。
- `parentSessionPath`：记录父 session 的路径，方便 UI 显示"从 X 派生"。

## 🧪 Session 类：门面 API

`Session` 类是面向 Harness 的高层 API，**它只是 `SessionStorage` 的薄包装**：

```typescript
class Session<TMetadata> {
    private storage: SessionStorage<TMetadata>;
    getMetadata()    { return this.storage.getMetadata(); }
    getLeafId()      { return this.storage.getLeafId(); }
    getEntry(id)     { return this.storage.getEntry(id); }
    getBranch(fromId?) { return this.storage.getPathToRoot(fromId ?? await this.storage.getLeafId()); }
    buildContext()   { return buildSessionContext(await this.getBranch()); }
    
    // 写操作：每个都包装为 appendEntry，自动生成 id/parentId/timestamp
    async appendMessage(message)              { ... }
    async appendThinkingLevelChange(level)    { ... }
    async appendModelChange(provider, modelId){ ... }
    async appendActiveToolsChange(names)      { ... }
    async appendCompaction(...)               { ... }
    async appendCustomEntry(type, data?)      { ... }
    async appendCustomMessageEntry(...)       { ... }
    async appendLabel(targetId, label)        { ... }   // 会检查 targetId 存在
    async appendSessionName(name)             { ... }   // 自动 trim
    async moveTo(entryId, summary?) { ... }              // 切换 leaf + 可选写 branch_summary
}
```

> [!tip] `appendLabel` 的额外校验
> 它会先 `await this.storage.getEntry(targetId)`，如果不存在会抛 `SessionError("not_found", ...)`。这避免了在损坏的 entry 上挂标签。

> [!warning] `appendSessionName` 的 trim 行为
> 名字会**自动 trim 空白**。读取时也有 `entries[entries.length - 1]?.name?.trim() || undefined` 的兜底，所以全空白的名字会返回 undefined（"未命名"）。

## 🗃 SessionMetadata 类型

```typescript
interface SessionMetadata {
    id: string;
    createdAt: string;  // ISO 8601
}

interface JsonlSessionMetadata extends SessionMetadata {
    cwd: string;             // 工作目录
    path: string;            // 完整文件路径
    parentSessionPath?: string;  // 来源 session 路径
}
```

> [!note] `cwd` 是 session 级而不是 entry 级
> 这是因为整个 session 默认在同一目录下工作，只有 fork 时会继承 cwd。如果用户切换了工作目录，session 的 cwd **不会**自动更新；新目录的工具行为是工具自己负责的。

## 🔁 错误处理：5 种 `SessionErrorCode`

```typescript
type SessionErrorCode =
    | "not_found"        // 引用了不存在的 entry
    | "invalid_session"  // JSONL 文件格式破坏 / 缺 header / version 不支持
    | "invalid_entry"    // 单个 entry 字段缺失或类型错误
    | "invalid_fork_target"  // fork 的目标 entry 不存在
    | "storage"          // 底层文件 IO 错误
    | "unknown";
```

> [!danger] 损坏的 JSONL 文件怎么办？
> `parseHeaderLine` 和 `parseEntryLine` **严格**校验每一行。任何 JSON 解析失败或字段缺失都会抛 `SessionError`。`JsonlSessionStorage.open()` 没有"跳过坏行"的容错机制——这保证了**写入的纯洁性**。
> 提示：日志 ID 是 `uuidv7`，因此可以**部分恢复**：在恢复时找出最后一个 `leaf` entry，从那里开始截断重写。

---

## 📐 完整调用图

```mermaid
graph LR
    A[Harness.setModel] -->|appendModelChange| S[Session]
    S -->|appendEntry| SS[SessionStorage]
    SS -->|appendFile| J[JsonlSessionStorage]
    J -->|fs.appendFile| FS[(.jsonl)]
    
    A2[Harness.prompt] -->|buildContext| S
    S -->|getPathToRoot| SS
    SS -->|内存遍历| J
    J -->|buildSessionContext| CTX[SessionContext]
    CTX -->|messages, thinkingLevel, model, activeToolNames| A2
```

---

> [!quote] 关键学习
> Session 系统的设计完美演示了**Event Sourcing**：用追加日志代替原地修改，用归约算法代替查询。这种"日志即真相"的设计赋予了系统**时间机器**般的能力：可以从任意历史时刻重建状态，可以安全回滚，可以分叉出无限多的实验分支。
