# 📚 Agent Architecture Knowledge Base

> **An in-depth architecture tutorial for AI Agents, derived from a source-code-level analysis of [Pi Agent](https://github.com/badlogic/pi-mono).**
>
> 🇨🇳 [中文版本](README.md) | English (this file)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Docs: 25](https://img.shields.io/badge/Docs-25-blue.svg)](学习路径指南.md)
[![Lines: 4000+](https://img.shields.io/badge/Lines-4000%2B-success.svg)]()
[![Markdown](https://img.shields.io/badge/Format-Obsidian_Flavored_Markdown-purple.svg)](学习路径指南.md)

> **Note**: The full body of the tutorial (25 articles) is currently **Chinese only**.
> This README provides an English overview. Translations of individual articles are welcome via Pull Request — see the [Contributing](#-contributing) section.

---

## 🎯 What is this?

This is an **open-source, engineer-oriented deep-dive tutorial on AI Agent architecture**.

It is not a simple API reference. It is an advanced architecture textbook dedicated to exploring **how to build robust, production-grade, concurrency-safe, long-context autonomous agents**.

The tutorial is built on a source-code-level analysis of the [Pi Agent (`@earendil-works/pi-mono`)](https://github.com/badlogic/pi-mono) project, distilling **25 interlinked in-depth articles** and **4000+ lines** of original analysis.

## 🌟 Why does this architecture matter?

In real engineering, building a production-grade Agent faces three huge challenges:

1. **Unpredictable execution flow** — An Agent might call tools 10 times in a row, or throw network exceptions in the middle. How do you manage this depth of asynchronous control flow?
2. **State vs. UI concurrency conflicts** — While the Agent thinks for several minutes, the user may click furiously, change the system prompt, switch models, or hit "Stop". How do you guarantee the in-flight logic doesn't crash, while still absorbing the user's intent?
3. **Extreme extensibility requirements** — Different businesses need different safety guards, logging, context completion policies. How do you design a decoupled system where application developers can insert complex business logic without modifying the core engine?

The `AgentHarness` and `AgentLoop` architecture dissected in this tutorial is built specifically to solve these pain points.

## 🚀 Quick Start

### Newcomers

If this is your first time exploring Agent architecture, start with **[[学习路径指南]]** (the Learning Path Guide). It breaks all content into 4 phases (Build intuition → Defense mechanisms → Extension magic → Source-code practice) and ends with 5 challenge questions.

### Experienced engineers

Jump straight to the chapter you care about most:

| Your goal | Recommended chapters |
|---|---|
| Build apps on top of this architecture | `核心概念/AgentHarness` + `核心概念/钩子与事件` + `核心组件/Harness子系统` |
| Maintain / borrow this architecture | `核心组件/AgentHarness类` + `核心组件/AgentLoop函数` + `核心组件/Hook系统详解` |
| Understand persistence and crash recovery | `底层基建/对话树与持久化引擎` + `核心组件/Session存储系统` + `参考资料/持久化Harness` |
| Understand testing strategy | `底层基建/测试策略与模拟` |

## 🗂 Document Map

```mermaid
graph TD
    subgraph Part 1 Concepts & Theory
        C1[核心概念/AgentHarness<br/>Orchestrator]
        C2[核心概念/AgentLoop<br/>Execution Loop]
        C3[核心概念/Agent与AgentHarness<br/>Lightweight vs Full]
        C4[核心概念/状态模型<br/>Onion Isolation]
        C5[核心概念/生命周期<br/>5 Phases]
        C6[核心概念/钩子与事件<br/>3 Reducers]
    end
    subgraph Part 2 Engineering
        M1[核心组件/核心类型]
        M2[核心组件/AgentHarness类<br/>1000+ line walkthrough]
        M3[核心组件/AgentLoop函数]
        M4[核心组件/Hook系统详解<br/>21 Events]
        M5[核心组件/Session存储系统]
        M6[核心组件/Harness子系统<br/>Skills/Templates/Compaction]
    end
    subgraph Part 3 Advanced
        R1[参考资料/AgentHarness生命周期]
        R2[参考资料/持久化Harness]
        R3[参考资料/钩子设计]
        R4[参考资料/可观测性]
    end
    subgraph Part 4 Infrastructure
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

> **Note**: Internal links in this repository use Obsidian Wikilink format (`[[file path]]`). On GitHub, **some** of them will be clickable, but for the full experience, we strongly recommend reading with Obsidian (see below).

## 💎 How to Read This Tutorial

### Option 1: Browse on GitHub directly (rating: ⭐⭐)

GitHub will render most Markdown, but you **cannot** click wikilinks (`[[...]]`) to navigate.

### Option 2: Open this repo in Obsidian (rating: ⭐⭐⭐⭐⭐) ⭐ Recommended

Obsidian is the best tool to read this tutorial:

1. Download and install [Obsidian](https://obsidian.md/) (free).
2. Open Obsidian → "Open folder as vault" → select this repository's root directory.
3. (Optional) Enable community plugins. The tutorial only uses Obsidian's native features (wikilinks, callouts, Mermaid, frontmatter).

You'll get:
- ✅ Full bidirectional link graph
- ✅ Mermaid diagram rendering
- ✅ Folder sidebar navigation
- ✅ Global search / backlinks
- ✅ Outline view / tag filtering

### Option 3: Use another Markdown editor

VS Code + Markdown All in One, Typora, or MarkText can all render this content. **But wikilinks require extensions**.

## 📥 About the Reference Source Code

> [!important] This repository does **NOT** include any third-party source code
> The `reference-code/` directory is listed in `.gitignore` and **will not** be published with this repository.
>
> All source code references, line numbers, and algorithm details in this tutorial are based on the [Pi Agent (`@earendil-works/pi-mono`)](https://github.com/badlogic/pi-mono) project.

If you want to cross-reference the source while reading:

```bash
# Clone the upstream project
git clone https://github.com/badlogic/pi-mono.git

# Create a local symlink in this repository
ln -s ../pi-mono/packages reference-code/pi/packages
```

> [!note] Upstream project license
> The Pi Agent project itself uses its own open-source license (see upstream `LICENSE`). All **Markdown documentation, original analysis, diagrams, and Chinese commentary** in this repository are released under the [MIT License](LICENSE).

## 🌐 Languages

- 🇨🇳 **Chinese (primary)**: [README.md](README.md) + all 25 tutorial articles
- 🇬🇧 **English**: [README.en.md](README.en.md) — README translation only; tutorial body is in Chinese

> Translations are welcome! Please see the Contributing section below.

## 🤝 Contributing

Pull Requests are very welcome! You can:

- Fix typos, terminology inconsistencies, incorrect code references
- Add missing concepts (e.g., comparisons with other Agent frameworks)
- Translate to other languages
- Add new diagrams / sequence charts

Before submitting, please ensure:
- All wikilinks point to real existing files
- Mermaid diagram syntax is correct (can be previewed in Obsidian)
- Existing directory structure is preserved

## 🛣 Roadmap

- [ ] Add detailed documentation for `proxy.ts` (proxy stream function)
- [ ] Add documentation for the `coding-agent` sub-package
- [ ] English translation of Part 1 (Core Concepts)
- [ ] Horizontal comparison with LangGraph / AutoGen / etc.

## 📜 License

The documentation and original analysis in this repository are released under the [MIT License](LICENSE). Referenced third-party source code remains the property of its original authors.

## 🙏 Acknowledgements

- [Pi Agent](https://github.com/badlogic/pi-mono) — The object of this tutorial; its ingenious design is the prerequisite for its existence.
- [Obsidian](https://obsidian.md/) — Provides the "native runtime" for this tutorial.
- All engineers contributing to open-source Agent frameworks.

---

⭐ **If this tutorial helps you, please give it a Star ⭐**
