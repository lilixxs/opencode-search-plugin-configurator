# opencode-search-configurator

**简体中文** · [English](#english)

[![License: MIT](https://img.shields.io/badge/License-MIT-D97757.svg?style=flat-square)](./LICENSE)
[![Upstream Plugin](https://img.shields.io/badge/Upstream-opencode--search--plugin%20v4.8.0-1A1918.svg?style=flat-square)](https://github.com/guotree/opencode-search-plugin)
[![Live Pages](https://img.shields.io/badge/Live-GitHub%20Pages-266A4A.svg?style=flat-square)](https://lilixxs.github.io/opencode-search-configurator/)
[![Zero Dependency](https://img.shields.io/badge/Build-Single%20HTML%20File-5F5950.svg?style=flat-square)](./index.html)

![opencode-search-configurator preview](./preview.jpg)

---

## 简体中文

### 这是什么？

这是为开源插件 **[guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)**（v4.8.0）打造的**可视化在线配置器**。

以前配置 25 个联网搜索源，得一边翻文档一边手敲 `opencode.jsonc` 和一堆环境变量，很容易写错字段名、撞上 `enable`/`disable` 冲突，或者踩中参数上限。现在**左边点一点，右边直接生成能用的配置**，一键复制到 **OpenChamber** 或 **OpenCode** 就能跑。

### 怎么用？（3 步搞定）

```mermaid
flowchart LR
    A["1. 选预设或点选搜索源<br/>(免 Key / 国内 / 国际 / 自定义)"] --> B["2. 调整参数并自动校验<br/>(冲突、范围、格式实时标红)"]
    B --> C["3. 一键复制粘贴<br/>(OpenChamber / OpenCode / CLI)"]
```

1. **直接打开**：把仓库里的 `index.html` 下载到本地，双击用浏览器打开即可（无需安装 Node.js 或任何依赖）。
2. **在线访问**：本仓库已配置 GitHub Actions 自动部署至 **[GitHub Pages 在线版](https://lilixxs.github.io/opencode-search-configurator/)**。
3. **反向导入**：如果手里已经有写好的 `opencode.json(c)` 或 OpenChamber 插件配置，点右上角 **导入 JSON** 贴进去就能可视化继续改。

### 核心能力一览

| 模块 | 你能直接用到什么 |
| :--- | :--- |
| **全量 25 个搜索源** | 完整覆盖源项目 v4.8.0 的 25 个 `osp-*` 服务，明确标出免 Key（AnySearch / Keenable / You.com）、需 Key 与实验性服务。 |
| **防呆实时校验** | 自动检查 `enable - disable` 重叠冲突、固定路由被排除、数字越界、日期/国家码格式，以及 Kagi/Perplexity/Zhipu/Yuanbao/Jina 的跨字段规则。 |
| **三套输出随切** | **OpenChamber**（默认仅输出 `options` + 下方同步生成环境变量与通用界面提示）、**OpenCode**（支持 V2 `plugins` 对象与 V1 `plugin` 元组）、**CLI**（独立安装/更新/诊断命令）。 |
| **顺手的界面体验** | 瑞士国际主义风格 × Claude Code 配色，支持中英双语、深浅色模式、一键预设（手动改动自动切回「自定义」）以及手机/窄屏自适应。 |

### 相关链接

- **源插件项目**：[guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)（所有 Provider 定义、环境变量与路由规则均以源仓库为准）
- **Agent 维护文档**：[AGENTS.md](./AGENTS.md)（包含设计 Token、架构约束与后续迭代规范）
- **参与贡献**：[CONTRIBUTING.md](./CONTRIBUTING.md)

---

## English

### What is this?

A **visual, zero-dependency web configurator** for **[guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)** (v4.8.0).

Instead of hand-editing `opencode.jsonc` and memorizing environment variables across 25 search providers, just click what you need on the left, let the live validator catch mistakes, and copy the ready-to-paste config on the right into **OpenChamber** or **OpenCode**.

### Quick Start (3 Steps)

```mermaid
flowchart LR
    A["1. Pick a Preset or Providers<br/>(Zero-Key / CN / Global / Custom)"] --> B["2. Tune Options & Live Check<br/>(Catches overlaps & invalid bounds)"]
    B --> C["3. Copy & Paste<br/>(OpenChamber / OpenCode / CLI)"]
```

1. **Run Locally**: Download `index.html` and double-click it in any modern browser — no Node.js, no bundler, no install step.
2. **Use Online**: Auto-deployed via GitHub Actions to **[GitHub Pages](https://lilixxs.github.io/opencode-search-configurator/)**.
3. **Import Existing Config**: Click **Import JSON** in the top bar to load an existing `opencode.json(c)` or OpenChamber snippet back into the UI.

### Highlights

| Area | What You Get |
| :--- | :--- |
| **All 25 Providers** | Grounded to upstream v4.8.0 (`osp-*` IDs), clearly tagged as **No-Key** (AnySearch, Keenable, You.com), **API Key**, or **Experimental**. |
| **Live Guardrails** | Real-time checks for `enable - disable` overlaps, excluded pinned providers, numeric/regex limits, and provider-specific caveats (Kagi, Perplexity, Zhipu, Yuanbao, Jina, AnySearch). |
| **Three Output Modes** | **OpenChamber** (`options`-only by default + synced Environment Variables panel below), **OpenCode** (both V2 `plugins` objects and V1 `plugin` tuples), and standalone **CLI** commands. |
| **Swiss × Claude Code UI** | Crisp `0px` Swiss grid aesthetics with Claude Code warm parchment & terracotta palette, Light/Dark mode, zh-CN/en-US switch, smart presets (auto-switches to *Custom* on manual edit), and responsive layout. |

### Links & License

- **Upstream Plugin**: [guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)
- **Agent Maintenance Guide**: [AGENTS.md](./AGENTS.md)
- **Contributing Guide**: [CONTRIBUTING.md](./CONTRIBUTING.md)
- **License**: Released under the [MIT License](./LICENSE).
