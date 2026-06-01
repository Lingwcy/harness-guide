---
title: Harness 子系统
tags:
  - component
  - subsystem
  - skills
  - templates
---

# 🧩 Harness 子系统 (Subsystems)

为了维持 `AgentHarness` 主类的代码边界与轻量化，许多复杂的高级逻辑（如管理长上下文、历史溯源、动态提示词生成、技能加载、模板渲染）被剥离出来，形成了独立的子系统。它们通常位于 `src/harness/` 目录下的独立模块中，由 Harness 在相应的生命周期节点按需调用。

## 1. 历史压缩引擎 (Compaction Engine)
**位置**: `src/harness/compaction/compaction.ts` (332 行)

当大语言模型面对几十轮、长达上万 Token 的上下文时，它不仅会变得迟钝，API 的计费也会随之爆炸。更糟糕的是，如果超出了模型的最大 Context Window，对话将直接报错崩溃。

> [!info] 为什么不能直接截断数组？
> 你不能简单地通过 `messages.slice(-5)` 来保留最后 5 轮对话。因为早期的对话中可能包含极其关键的信息（例如："系统的密码是 1234"、"不要使用 rm 命令"）。如果盲目丢弃，模型会产生失忆。

历史压缩引擎提供了一种极其优雅的"无损降级"机制。

### 🔪 智能切割点算法 (`findCutPoint`)

这是引擎最核心的算法。它的任务是：从长长的历史中，找到一刀切下去最合适的那个"节点"。
1. **反向计算预算**：算法接收一个 `keepRecentTokens`（例如，无论如何要保留最近的 20,000 个 Token 原汁原味）。它会从最新的对话往前推算，直到累计 Token 达到阈值。
2. **寻找"安全地带"**：算法绝不会在刚刚好达到预算的地方切断。它会继续往前找，直到遇到一个完美的**回合边界 (Turn Boundary)**。
   *   它不会把一个漫长的 Assistant 推理流从中间切断。
   *   它绝不允许把一次 `ToolCall` 和其对应的 `ToolResult` 强行拆散。
3. **输出切割点**：返回 `CutPointResult`，指明哪条记录将被作为新时代的开端。

### 📝 LLM 摘要化重塑 (`generateSummary`)

确定了切割点后，引擎会将那些"即将被丢弃"的古老对话，全盘发给大模型本身。
它注入了一个硬编码的极强指令 `SUMMARIZATION_SYSTEM_PROMPT`，强迫模型按照极其严苛的 Markdown 格式输出摘要：
*   **Goal**: 用户当初的最终目的是什么？
*   **Progress (Done/In Progress/Blocked)**: 任务推进到了哪一步？
*   **Key Decisions**: 那些曾经犯过的错和做出的关键架构决策。

### 💾 虚拟节点固化

生成的摘要不会凭空消失。Harness 会在 Session 数据库的切割点之前，插入一个特殊的虚拟节点：`CompactionEntry`。
在未来向模型发送请求时，底层转换器（`convertToLlm`）会识别到这个条目，并将其转换成一条隐形的 `User Message` 悄悄放在开头。

### 📊 Token 估算的 3 种数据源

`estimateContextTokens(messages)` 用三种策略估算 tokens（按优先级降序）：

1. **从 provider usage 反推**：找到最后一条成功的 `assistant` 消息，使用其 `usage.totalTokens`（或 `input + output + cacheRead + cacheWrite`）作为锚点，再加此后所有新消息的估算。
2. **逐消息 4 字符/token 启发式**：字符串内容除以 4，图像固定 4800 chars。
3. **工具调用合并估算**：toolCall 的 `name + JSON.stringify(arguments)` 总长度除以 4。

> [!tip] 优先级最高的"Provider 自报"
> 因为大模型自己报告的 token 计数比启发式更准，所以只要历史里有至少一条 `usage` 字段，算法就**不再**使用启发式。这是减少 token 误判的关键。

### 📁 FileOps 收集

压缩过程还会从所有 assistant 消息的 toolCall 中提取"文件操作记录"：

```typescript
extractFileOpsFromMessage(message, fileOps) {
    // 扫描 message.content 里的所有 toolCall 块
    // 如果 toolCall.name === "read"  → fileOps.read.add(path)
    // 如果 toolCall.name === "write" → fileOps.written.add(path)
    // 如果 toolCall.name === "edit"  → fileOps.edited.add(path)
}
```

这些 `readFiles` 与 `modifiedFiles` 列表会作为 `CompactionDetails` 存储在 `compaction.details` 中，未来可以用来在 LLM 摘要中显式提及"你读过哪些文件"。

### 🪝 Hook 注入点

| Hook | 用途 |
|---|---|
| `session_before_compact` | 取消压缩 / 提供自己的摘要结果 |
| `session_compact` | 通知应用层"压缩已完成" |

> [!warning] `fromHook: true` 的意义
> 如果压缩是 Hook 提供的（不是 LLM 生成的），`CompactionEntry.fromHook` 会被设为 `true`，并且**不会再合并之前的 FileOps**。这是为了防止 Hook 提供的"人造摘要"污染文件操作记录。

---

## 2. 分支时光机 (Branch Summarization)
**位置**: `src/harness/compaction/branch-summarization.ts`

这个功能让 Agent 的对话历史拥有了类似 Git 版本控制的能力。

### 🧬 分支摘要算法的魔法

当调用 `navigateTree(targetId, { summarize: true })` 时：
1. **LCA (最近公共祖先) 寻路**：算法会对比当前所处的叶子节点（分支 1 的尽头）和你点击的目标节点（节点 A），在图论上找到它们的最近公共祖先（LCA）。
2. **废弃物回收**：算法将从 LCA 一路向下直到分支 1 尽头的所有对话、以及在这个过程中 Agent **涉及修改过的所有文件路径 (FileOperations)** 收集起来。
3. **经验总结**：发送给 LLM，要求其写出一份"失败复盘报告"。
4. **经验注入**：系统会在你新开的**节点 A** 之后，插入一个 `branch_summary` 节点。
   
这样，当 Agent 在新分支上重新思考时，它第一眼看到的就是："*系统警告：你曾在此处的另一条时间线上探索过。你尝试了修改这 3 个文件并使用了正则，结果失败了。请吸取教训，更换策略。*"

### 🔍 `collectEntriesForBranchSummary` 的细节

```typescript
async function collectEntriesForBranchSummary(session, oldLeafId, targetId) {
    if (!oldLeafId) return { entries: [], commonAncestorId: null };
    const oldPath = new Set((await session.getBranch(oldLeafId)).map(e => e.id));
    const targetPath = await session.getBranch(targetId);
    let commonAncestorId = null;
    for (let i = targetPath.length - 1; i >= 0; i--) {
        if (oldPath.has(targetPath[i].id)) { commonAncestorId = targetPath[i].id; break; }
    }
    const entries = [];
    let current = oldLeafId;
    while (current && current !== commonAncestorId) {
        const entry = await session.getEntry(current);
        if (!entry) throw new SessionError("invalid_session", ...);
        entries.push(entry);
        current = entry.parentId;
    }
    entries.reverse();  // 恢复时间正序
    return { entries, commonAncestorId };
}
```

### 🪝 Hook 注入点

| Hook | 用途 |
|---|---|
| `session_before_tree` | 取消导航 / 提供自己的摘要 / 自定义 instructions |
| `session_tree` | 通知应用层"分支已切换" |

---

## 3. Skills (技能体系)
**位置**: `src/harness/skills.ts` (约 400 行)

> [!warning] 重要：不要把 Skills 和 Tools 混为一谈
> - **Tool (工具)** 是提供给模型调用的函数能力（例如"读取文件"、"执行命令行"）。
> - **Skill (技能)** 是**经验的打包**。它本质上是一段封装好的、高质量的 Markdown 指令，外加它所依赖的元数据（`name/description/filePath`）。

### 📋 Skill 数据结构

```typescript
interface Skill {
    name: string;             // 稳定标识
    description: string;      // 模型可见的简介
    content: string;          // 完整指令内容
    filePath: string;         // 绝对路径（用于显示与相对路径解析）
    disableModelInvocation?: boolean;  // 排除在系统提示词的 `<available_skills>` 列表外
}
```

### 📂 Skill 加载 (`loadSkills`)

`loadSkills(env, dirs)` 从一个或多个目录加载 skill：
1. 遍历每个目录。
2. 在第一层查找 `SKILL.md` 文件（如果找到则**只加载这一个**，递归停止）。
3. 否则把根目录下的所有 `.md` 文件当作 skill。
4. 递归遍历子目录。
5. 读取 `.gitignore / .ignore / .fdignore` 文件，过滤掉被 ignore 的文件。
6. 解析每个文件的 frontmatter（YAML），提取 `name / description / disable-model-invocation`。
7. 校验 `name` ≤ 64 字符，`description` ≤ 1024 字符。
8. 返回 `{ skills, diagnostics }`，所有解析失败都进 `diagnostics`，不抛出。

> [!info] `loadSourcedSkills`
> 应用层可以用 `loadSourcedSkills(env, [{path, source}, ...])` 加载带"来源标签"的 skill 集合。例如：
> - 内置 skill：source = "built-in"
> - 用户自定义：source = "user"
> - 项目级：source = "/path/to/project"
>
> 应用可以基于 source 决定 UI 上如何分组显示。

### 🎯 Skill 调用机制

当你调用 `harness.skill("CodeReviewer", additionalInstructions?)` 时：

```typescript
function formatSkillInvocation(skill, additionalInstructions?) {
    const skillBlock = `<skill name="${skill.name}" location="${skill.filePath}">
References are relative to ${dirnameEnvPath(skill.filePath)}.

${skill.content}
</skill>`;
    return additionalInstructions
        ? `${skillBlock}\n\n${additionalInstructions}`
        : skillBlock;
}
```

注意 `dirnameEnvPath(skill.filePath)` —— 这告诉模型"在这个 skill 内部提到的所有相对路径，都解析自这个绝对路径"。这是为了让 skill 的内容**与所在项目解耦**。

### 📜 System Prompt 中的 Skill 列表 (`formatSkillsForSystemPrompt`)

```typescript
function formatSkillsForSystemPrompt(skills: Skill[]): string {
    const visibleSkills = skills.filter(s => !s.disableModelInvocation);
    const lines = [
        "The following skills provide specialized instructions for specific tasks.",
        "Read the full skill file when the task matches its description.",
        "When a skill file references a relative path, resolve it against the skill directory...",
        "",
        "<available_skills>",
    ];
    for (const skill of visibleSkills) {
        lines.push("  <skill>");
        lines.push(`    <name>${escapeXml(skill.name)}</name>`);
        lines.push(`    <description>${escapeXml(skill.description)}</description>`);
        lines.push(`    <location>${escapeXml(skill.filePath)}</location>`);
        lines.push("  </skill>");
    }
    lines.push("</available_skills>");
    return lines.join("\n");
}
```

> [!important] `disableModelInvocation` 的语义
> 这个标志位让 skill 在 system prompt 的列表中**不出现**（模型不会主动调用它），但 `harness.skill("name")` 这种**显式调用**依然有效。这适合把"专家技能"藏起来，模型不知道，但你可以随时通过命令触发。

### 🪛 Skill 诊断（警告系统）

```typescript
type SkillDiagnosticCode =
    | "file_info_failed"  // 目录元信息查询失败
    | "list_failed"       // 目录列举失败
    | "read_failed"       // 文件读取失败
    | "parse_failed"      // YAML frontmatter 解析失败
    | "invalid_metadata"; // name/description 长度超限
```

诊断系统采用"尽力而为 (best-effort)"策略：所有问题都进 `diagnostics` 数组，**绝不抛出**。这是为了让应用层能在 UI 上展示"哪些 skill 没加载成功"而不会崩溃。

---

## 4. Prompt Templates (提示词模板库)
**位置**: `src/harness/prompt-templates.ts` (约 200 行)

这是用来减少重复劳动的快捷指令系统。如果你每天都需要检查代码风格，你不需要每次都手打长篇大论。

### 📋 PromptTemplate 数据结构

```typescript
interface PromptTemplate {
    name: string;            // 稳定标识（来自文件名去掉 .md）
    description?: string;    // 描述（来自 frontmatter.description 或第一行）
    content: string;         // 模板内容（含 {{占位符}}）
}
```

### 📂 加载规则

`loadPromptTemplates(env, paths)` 的加载规则与 Skills 不同：
- **目录输入**：加载该目录下**直接子项**的 `.md` 文件，**不递归**。
- **文件输入**：加载该 `.md` 文件。
- **Missing path**：跳过。
- **非 `.md` 文件**：跳过。

### 🎯 模板调用

`harness.promptFromTemplate("check_style", ["src/index.ts"])` 会：
1. 找到 `check_style.md`。
2. 调用 `formatPromptTemplateInvocation(template, ["src/index.ts"])` 渲染占位符。
3. 把它当作 User Message 启动新回合。

```typescript
function formatPromptTemplateInvocation(template: PromptTemplate, args: string[]): string {
    // 占位符替换规则（简化）：
    // {{0}}, {{1}}, ... → args[0], args[1], ...
    // {{name}} → named arg
    return renderedText;
}
```

> [!info] 与 Skills 的关键差异
> | 维度 | Skills | Templates |
> |---|---|---|
> | 加载 | 递归遍历目录 | 仅目录直接子项 |
> | ignore 文件 | 支持 `.gitignore` | 不支持 |
> | 占位符 | 通过 `additionalInstructions` 追加 | 通过 `{{index}}` 替换 |
> | 调用结果 | 替换为特殊 XML 块 | 替换为纯文本 User Message |
> | 模型可见性 | 可在 system prompt 列出 | 永远只在被显式调用时出现 |

---

## 5. System Prompt 动态生成
**位置**: `src/harness/system-prompt.ts`

`formatSkillsForSystemPrompt` 把 skill 列表转成 XML 格式注入到 system prompt。

```typescript
// escapeXml 关键点
function escapeXml(value: string): string {
    return value
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&apos;");
}
```

> [!warning] XML 转义必不可少
> Skill 的 `name`/`description` 来自用户文件。如果不转义，攻击者可以构造恶意描述（如 `</description><script>...`）来污染 system prompt。

### 动态 System Prompt 函数

`AgentHarnessOptions.systemPrompt` 可以是字符串，也可以是函数：

```typescript
systemPrompt?: string | ((context: {
    env: ExecutionEnv;
    session: Session;
    model: Model<any>;
    thinkingLevel: ThinkingLevel;
    activeTools: TTool[];
    resources: AgentHarnessResources;
}) => string | Promise<string>);
```

这个函数在每次 `createTurnState()` 时被调用，所以可以**动态反映**当前的 tool 列表、resources、model 状态。

> [!tip] 注入 `<available_skills>` 的最佳位置
> 在你的动态 system prompt 函数中，把 `formatSkillsForSystemPrompt(resources.skills)` 拼接到你固定模板的末尾：
> ```typescript
> systemPrompt: ({ resources }) => `
>     You are a helpful coding assistant.
>     ${formatSkillsForSystemPrompt(resources.skills ?? [])}
> `
> ```
> 这样 LLM 既能稳定收到你的基础人设，又能动态感知当前可用的 skill 列表。

---

## 6. 自定义消息转换
**位置**: `src/harness/messages.ts`

`messages.ts` 是 `convertToLlm` 的标准实现，负责把 `AgentMessage[]` 翻译为 `Message[]`。详见 [[核心组件/核心类型#💬 消息系统 (Message System)]]。

### BashExecution 的特殊处理

```typescript
export function bashExecutionToText(msg: BashExecutionMessage): string {
    let text = `Ran \`${msg.command}\`\n`;
    if (msg.output) {
        text += `\`\`\`\n${msg.output}\n\`\`\``;
    } else {
        text += "(no output)";
    }
    if (msg.cancelled) {
        text += "\n\n(command cancelled)";
    } else if (msg.exitCode !== null && msg.exitCode !== undefined && msg.exitCode !== 0) {
        text += `\n\nCommand exited with code ${msg.exitCode}`;
    }
    if (msg.truncated && msg.fullOutputPath) {
        text += `\n\n[Output truncated. Full output: ${msg.fullOutputPath}]`;
    }
    return text;
}
```

> [!tip] `excludeFromContext` 的妙用
> 如果某次 Bash 执行产生了 100MB 的输出（被截断），并且你**不想**让 LLM 看到完整内容（只让它知道"有输出但已截断"），可以设置 `excludeFromContext: true`。`convertToLlm` 会**完全跳过**这个消息，连提示文本都不会发给 LLM。

---

> [!abstract] 关键学习
> Harness 的子系统设计展示了一个**优秀的"内核 vs 扩展"划分**：
> - **内核**（执行 / 队列 / 持久化）：核心不可修改。
> - **扩展点**（Skills / Templates / System Prompt / Hooks）：通过声明合并、文件加载、动态函数等方式灵活注入。
>
> 这种设计让"在 Pi 之上构建垂直应用"成为可能，而**永远不会**需要 fork 核心代码。
