---
title: Agent 架构知识库
tags:
  - agent
  - architecture
  - documentation
  - obsidian
---

<div align="center">

# 📚 Agent 架构知识库

**一份基于 [Pi Agent](https://github.com/badlogic/pi-mono) 源码深度剖析的 AI Agent 架构教材**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Docs: 25](https://img.shields.io/badge/Docs-25-blue.svg)](学习路径指南.md)
[![Lines: 4000+](https://img.shields.io/badge/Lines-4000%2B-success.svg)]()
[![Markdown](https://img.shields.io/badge/Format-Obsidian_Flavored_Markdown-purple.svg)](学习路径指南.md)
[![Lang: ZH](https://img.shields.io/badge/Lang-中文-red.svg)](README.md)
[![Lang: EN](https://img.shields.io/badge/Lang-English-blue.svg)](README.en.md)

[📖 阅读教程](#-快速开始) · [🗂 文档目录](#-文档目录) · [🌍 English](README.en.md) · [📥 引用源码](#-关于参考代码)

</div>

---

## 🎯 这是什么？

这是一份**开源的、面向工程师的 AI Agent 架构深度教程**。

一本致力于探讨**如何构建健壮的、生产级的、支持高并发与长上下文的自主智能体 (Autonomous Agent)** 的高级架构教材。

教程基于对 [Pi Agent (`@earendil-works/pi-mono`)](https://github.com/badlogic/pi-mono) 项目的源码级剖析，提炼出 25 篇互相链接的深度文章，约 4000+ 行原创分析。

## 🌟 为什么需要这套架构？

在工程实践中，构建一个真实的 Agent 应用程序面临着巨大的挑战：

1. **执行流的不可预知性**：Agent 可能会连续调用十次工具，也可能在中间抛出各种网络异常。如何管理这种深度的异步操作流？
2. **状态与 UI 的并发冲突**：在 Agent 思考的几分钟里，用户可能会在 UI 上疯狂点击，修改系统提示词、切换大模型、或者直接按下了"停止"。系统如何保证正在执行的逻辑不崩溃？
3. **极端的扩展性要求**：不同的业务需要不同的安全拦截、不同的日志记录、不同的上下文补全策略。如何设计一个解耦的系统，让上层业务开发人员无需修改核心引擎就能插入复杂的业务逻辑？

本教程所讲解的 `AgentHarness` 与 `AgentLoop` 架构，正是为了彻底解决上述痛点而生。

## 🚀 快速开始

### 新手读者

如果你是第一次接触 Agent 架构，请从 **[[学习路径指南]]** 开始。它把全部内容拆成了 4 个阶段（建立直觉 → 防御机制 → 扩展魔法 → 源码实战），并配有 5 个结业挑战题。

### 经验丰富者

直接挑你最关心的章节阅读：

| 你的目标 | 推荐章节 |
|---|---|
| 基于这套架构开发应用 | [[核心概念/AgentHarness]] + [[核心概念/钩子与事件]] + [[核心组件/Harness子系统]] |
| 维护 / 借鉴此架构 | [[核心组件/AgentHarness类]] + [[核心组件/AgentLoop函数]] + [[核心组件/Hook系统详解]] |
| 理解持久化与崩溃恢复 | [[底层基建/对话树与持久化引擎]] + [[核心组件/Session存储系统]] + [[参考资料/持久化Harness]] |
| 理解测试策略 | [[底层基建/测试策略与模拟]] |

## 🗂 文档目录

```mermaid
graph TD
    subgraph 第一篇 思想与理论
        C1[核心概念/AgentHarness<br/>编排器]
        C2[核心概念/AgentLoop<br/>执行循环]
        C3[核心概念/Agent与AgentHarness<br/>轻量 vs 完整]
        C4[核心概念/状态模型<br/>洋葱式隔离]
        C5[核心概念/生命周期<br/>5 个 Phase]
        C6[核心概念/钩子与事件<br/>3 种 reducer]
    end
    subgraph 第二篇 工程落地
        M1[核心组件/核心类型]
        M2[核心组件/AgentHarness类<br/>1000+ 行拆解]
        M3[核心组件/AgentLoop函数]
        M4[核心组件/Hook系统详解<br/>21 种事件]
        M5[核心组件/Session存储系统]
        M6[核心组件/Harness子系统<br/>Skills/Templates/Compaction]
    end
    subgraph 第三篇 进阶设计
        R1[参考资料/AgentHarness生命周期]
        R2[参考资料/持久化Harness]
        R3[参考资料/钩子设计]
        R4[参考资料/可观测性]
    end
    subgraph 第四篇 核心驱动力
        I1[底层基建/跨平台环境沙箱]
        I2[底层基建/对话树与持久化引擎]
        I3[底层基建/测试策略与模拟]
    end

    C1 & C2 & C3 --> M2 & M3
    C4 & C5 & C6 --> M4
    M1 --> M2 & M3
    I1 & I2 --> M5
    I2 & I3 --> R1 & R2
```

> **提示**：本仓库的链接使用 Obsidian Wikilink 格式（`[[文件路径]]`），在 GitHub 上**部分**可以点击跳转，但建议用 Obsidian 阅读以获得完整体验（见下节）。

## 💎 如何阅读本教程

### 方式 1：在 GitHub 上直接浏览（推荐度：⭐⭐）

GitHub 会渲染大部分 Markdown，但你将**无法**点击 wikilink（`[[...]]`）跳转。

### 方式 2：用 Obsidian 打开本仓库（推荐度：⭐⭐⭐⭐⭐）

Obsidian 是阅读本教程的最佳工具：

1. 下载安装 [Obsidian](https://obsidian.md/)（免费）。
2. 打开 Obsidian → "Open folder as vault" → 选择本仓库根目录。
3. 启用第三方插件（可选）：**[[学习路径指南]]** 里已经标注了所需的 Obsidian 能力（wikilinks、callouts、mermaid、frontmatter），全部为原生支持。

你会获得：
- ✅ 完整的双向链接图谱
- ✅ Mermaid 图表渲染
- ✅ 文件夹侧边栏导航
- ✅ 全局搜索 / 反向链接
- ✅ 大纲视图 / 标签过滤

### 方式 3：使用其他 Markdown 编辑器

VS Code + Markdown All in One / Typora / MarkText 都能渲染本文档。**但 wikilink 需要安装扩展**。

## 📥 关于参考代码

> [!important] 本仓库**不包含**任何第三方源码
> `reference-code/` 目录被列入 `.gitignore`，**不会**随仓库发布。
>
> 本教程中所有引用的源码、行号、算法细节，均基于 [Pi Agent (`@earendil-works/pi-mono`)](https://github.com/badlogic/pi-mono) 项目。

如果你想边读边对照源码：

```bash
# 克隆上游项目
git clone https://github.com/badlogic/pi-mono.git

# 在本仓库本地创建 reference-code 软链接
ln -s ../pi-mono/packages reference-code/pi/packages
```

> [!note] 上游项目许可
> Pi Agent 项目本身采用其自己的开源许可（请查看上游 LICENSE）。本仓库的**所有** Markdown 文档、原创分析、图表与中文解读采用 [MIT License](LICENSE)。

## 🌐 多语言

- 🇨🇳 **中文**（主要）：[README.md](README.md) + 所有 25 篇教程
- 🇬🇧 **English**：[README.en.md](README.en.md) — 仅 README 翻译，文档正文为中文

> 欢迎贡献英文翻译！请参考 CONTRIBUTING 流程（待补充）。

## 🤝 贡献指南

非常欢迎 Pull Request！你可以：

- 修正错别字、术语不一致、错误的代码引用
- 补充缺失的概念（例如其他 Agent 框架的对比）
- 翻译为其他语言
- 增加新的图示 / 时序图

提交前请确保：
- 所有 wikilink 指向真实存在的文件
- Mermaid 图表语法正确（可在 obsidian 中预览）
- 保持现有目录结构

## 🛣 路线图

- [ ] 补充 `proxy.ts`（代理流函数）的详细文档
- [ ] 补充 `coding-agent` 子包的文档
- [ ] 英文翻译第一篇（核心概念）
- [ ] 与 LangGraph / AutoGen 等其他 Agent 框架的横向对比

## 📜 许可

本仓库的文档与原创分析采用 [MIT License](LICENSE)。引用的第三方源码版权归原作者所有。

## 🙏 致谢

- [Pi Agent](https://github.com/badlogic/pi-mono) — 本教程剖析的对象，其精妙设计是本教程存在的前提。
- [Obsidian](https://obsidian.md/) — 提供了本教程的"原生运行环境"。
- 所有为开源 Agent 框架贡献力量的工程师们。

---

<div align="center">

**⭐ 如果这份教程对你有帮助，请给一个 Star ⭐**

</div>
