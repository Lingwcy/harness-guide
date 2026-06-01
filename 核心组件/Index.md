---
title: 核心组件索引
tags:
  - components
---

# ⚙️ 第二篇：核心组件 (Core Components)

欢迎来到核心组件章节。在这里，我们将脱下理论的外衣，穿上工程师的工作服，直接跳进 `packages/agent` 的代码战壕。

本章节不再停留在"它为什么这么设计"，而是深入探讨"**它在代码里到底是怎么写出来的**"。我们将逐个拆解核心类的属性、循环的控制流，以及那些为了性能和健壮性而做出的精妙妥协。

## 🎯 本章学习目标

通过阅读本章的源码剖析，你将能够：
1. **掌握控制流向**：精准追踪一段 Prompt 从外部输入、经过层层拦截、到达大模型、再带着结果返回持久化层的每一行代码路径。
2. **洞悉并发艺术**：理解 `AgentLoop` 是如何利用 `Promise.all` 榨干工具执行的性能，同时又利用排序机制保证日志绝对一致性的。
3. **熟练运用类型**：学会利用 `CustomAgentMessages` 进行声明合并，编写出类型安全的自定义系统扩展。
4. **驾驭 21 种 Hook**：理解每一种事件如何映射到底层调用、何时短路、可以返回什么。

## 📂 核心代码地图 (The Code Map)

```mermaid
graph TD
    subgraph src/harness/
        H[agent-harness.ts 1064 行] -->|封装与管理| T2[harness/types.ts 833 行]
        H -->|调度| Sub[子系统模块]
        Sub --> Compaction(历史压缩)
        Sub --> Skills(技能加载)
        Sub --> Templates(模板加载)
        Sub --> Messages(消息转换)
        Sub --> SystemPrompt(系统提示词)
    end

    subgraph src/
        H ==>|实例化配置并调用| L[agent-loop.ts 742 行]
        L -->|遵循| T1[types.ts 418 行]
    end

    classDef main fill:#f9d0c4,stroke:#333,stroke-width:2px;
    class H,L main;
```

## 📑 本章文章清单

### 1. 结构与契约
一切从接口开始。
- **[[核心类型]]**: 探究贯穿全系统的 `AgentMessage` 和 `AgentLoopConfig`。看看一个支持多层级扩展的强类型系统是如何通过 TypeScript 的各种高级特性（如声明合并、泛型、分布式条件类型）编织出来的。

### 2. 两大核心实现
深入拆解主宰一切的两个文件：
- **[[AgentHarness类]]**: `src/harness/agent-harness.ts`。带你详读那长达千行的 `executeTurn` 函数，**23 个内部状态字段**、三种入口方法、三级队列、9 种 PendingSessionWrite、4 类 Provider Hook、3 个 queue 模式。
- **[[AgentLoop函数]]**: `src/agent-loop.ts`。直击灵魂的双层 `while` 循环，以及那个把碎片化流数据重新拼装成完整对象的复杂状态机。

### 3. Hook 系统：21 种事件的精确语义
- **[[Hook系统详解]]**: 完整剖析 `AgentHarness` 暴露的 21 种 Hook 事件 + 1 个 `subscribe` 旁路。每一种事件都标注了：触发点、字段、期望返回、reducer 模式（转换链 / 补丁累加 / 早期退出 / 只读）、可短路性。

### 4. Session 存储系统
- **[[Session存储系统]]**: 完整剖析 `Session` 类、`SessionStorage` 接口、`JsonlSessionStorage` 实现、`SessionRepo` 接口。`buildSessionContext` 的归约算法、10 种 Entry 类型、`getPathToRoot` 的 O(深度) 实现、8 字符 UUID 冲突避免策略。

### 5. 高级武器库
核心引擎之外，系统还配备了各种重火力武器：
- **[[Harness子系统]]**: 当你的历史记录超过了 128k Token 怎么办？`findCutPoint` 的切割算法、3 种 Token 估算策略。`navigateTree` 的 LCA 算法、Skills 的 `disableModelInvocation` 机制、Prompt Templates 的占位符替换、`formatSkillsForSystemPrompt` 的 XML 注入。

---

> [!warning] 源码阅读提示
> 本章节中会出现大量的伪代码和逻辑流程图。这并不是为了让你死记硬背代码，而是为了让你建立起对代码结构的**空间感**。当你在真实的 Debug 中迷失在长长的堆栈（Call Stack）里时，这种空间感能帮你瞬间定位问题所在。

## 🧭 推荐阅读顺序

```mermaid
graph LR
    A[核心类型] --> B[AgentLoop函数]
    A --> C[AgentHarness类]
    B --> C
    C --> D[Hook系统详解]
    C --> E[Session存储系统]
    C --> F[Harness子系统]
    D --> F
    E --> F
```

1. **[[核心类型]]** - 先理解全系统的类型骨架。
2. **[[AgentLoop函数]]** - 然后理解最纯粹的下层执行引擎。
3. **[[AgentHarness类]]** - 接着理解上层如何适配和编排。
4. **[[Hook系统详解]]** - 理解扩展机制的所有 21 个事件。
5. **[[Session存储系统]]** - 理解持久化与回放机制。
6. **[[Harness子系统]]** - 最后理解 compaction、skills、templates 这些子系统。

现在，让我们推开第一扇门，看看这座大厦的图纸：**[[核心类型]]**。
