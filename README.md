# opencode-search-plugin-configurator

**English** · [简体中文](./README.zh-CN.md)

[![Live Demo](https://img.shields.io/badge/Live-GitHub%20Pages-266A4A.svg?style=flat-square)](https://lilixxs.github.io/opencode-search-plugin-configurator/)
[![Upstream Plugin](https://img.shields.io/badge/Upstream-opencode--search--plugin%20v4.8.0-1A1918.svg?style=flat-square)](https://github.com/guotree/opencode-search-plugin)
[![License: MIT](https://img.shields.io/badge/License-MIT-D97757.svg?style=flat-square)](./LICENSE)
[![Zero Build](https://img.shields.io/badge/Build-Single%20HTML%20File-5F5950.svg?style=flat-square)](./index.html)

**A visual, zero-dependency web configurator for [guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin) (v4.8.0).**  
Click options on the left, catch mistakes with real-time validation, and copy ready-to-paste configs on the right for **OpenChamber**, **OpenCode (V1 & V2)**, or the **CLI**.

> **Live Online Configurator:** **[https://lilixxs.github.io/opencode-search-plugin-configurator/](https://lilixxs.github.io/opencode-search-plugin-configurator/)**

![opencode-search-plugin-configurator English UI preview](./assets/preview-en.png)

---

## Quick Start (3 Steps)

```mermaid
flowchart LR
    A["1. Pick a Preset or Providers<br/>(Zero-Key / CN / Global / Custom)"] --> B["2. Tune Params & Live Check<br/>(Conflicts, bounds & regex)"]
    B --> C["3. Copy & Paste<br/>(OpenChamber / OpenCode / CLI)"]
```

1. **Use Online**: Open **[GitHub Pages](https://lilixxs.github.io/opencode-search-plugin-configurator/)** directly in your browser.
2. **Use Locally**: Download `index.html` and double-click it — no Node.js, no bundler, no install needed.
3. **Edit Existing Config**: Click **Import JSON** in the top-right to paste an existing `opencode.json(c)`, OpenChamber `{ package, options }`, or raw `{ enable, disable }` block and continue editing visually.

---

## Features at a Glance

### Left Panel — Visual Configuration Builder

| Section | What It Does |
| :--- | :--- |
| **Smart Presets** | One-click starter profiles: **Zero-Key Starter** (`osp-anysearch`, `osp-keenable`, `osp-youcom`), **China Dev Stack**, **Global Research**, and **Reset**. Any manual change automatically switches the badge to **Custom**. |
| **01 · Source & Version Pinning** | Choose **npm** (recommended immutable package), **GitHub** (`github:guotree/opencode-search-plugin`), or **Local File** (standalone `.ts` path). Supports version/tag pinning (`@4.8.0` / `#v4.8.0`) and links straight to the upstream repo. |
| **02 · Search Routing** | Configure `websearch.provider`: `random` (session-scoped with automatic HTTP 429 fallback), **Fixed Provider** (pin one `osp-*` ID), `false` (disable web search), or **Omit Field** (keep host prompt). |
| **03 · Provider Pool (25 Services)** | Filter all 25 `osp-*` providers with **No Filter**, **Blacklist (`disable`)**, **Whitelist (`enable`)**, or **Combined (`enable - disable`, where `disable` wins on overlap)**. Includes keyword search, category pills (**All 25**, **No-Key 3**, **API Key 22**, **Experimental 2**, **Modified**), and bulk select/clear actions. |
| **Per-Provider Env Vars & Keys** | Click any provider row to expand its dedicated parameters: optional/required API key (`OSP_*_API_KEY` with show/hide toggle), provider-specific options (counts, depth, engine, freshness, region, lens, truncation caps), and common `<PREFIX>_CACHE_TTL` (default `600000` ms) / `<PREFIX>_TIMEOUT` (default `25000` ms, `60000` ms for Jina full-page mode). |

### Right Panel — Live Output & Real-Time Validation

| Tab / Area | What You Get |
| :--- | :--- |
| **OpenChamber** | Defaults to **options-only** JSON (ready to paste straight into OpenChamber's plugin options field; uncheck for `{ package, options }`). Below it, a **synced Environment Variables panel** generates `.env` / `bash` / `PowerShell` exports with an OpenChamber General Settings tip and its own Copy button. |
| **OpenCode (V2 & V1)** | Switch seamlessly between **OpenCode V2** (`plugins` array with `{ package, options }` objects) and **OpenCode V1** (`plugin` array with `[package, options]` tuples + compatibility notice). Includes optional JSONC comments and the synced Environment Variables panel below. |
| **CLI** | Standalone terminal commands (`opencode plugin add / check / update / list / remove`, `opencode api get "/api/websearch/provider"`, or local `.ts` directory instructions), independent of config file tabs. |
| **Live Validation Dock** | Continuously checks for empty pools, `enable`/`disable` overlaps, excluded pinned providers, invalid SemVer/paths, out-of-range integers, malformed regex patterns, and provider-specific caveats (e.g., `KAGI_LENS` overriding `KAGI_RECENT`, `PERPLEXITY_MAX_RESULTS > 20` requiring `search_type=people`, `ZHIPU_ENGINE` count rounding, `YUANBAO_SITE` 5-domain cap, `ANYSEARCH_TAG` param warnings). |

### UI & Experience

- **Swiss International Style × Claude Code Palette**: Sharp `0px` corners, `1px` grid lines, warm parchment Light mode (`#FAF8F5`) and charcoal Dark mode (`#191817`) with terracotta (`#D97757`) accents.
- **Bilingual & Responsive**: Instant **English / 简体中文** switching, Light/Dark mode persistence, desktop split-screen, and mobile/tablet view switcher.

---

## Supported Providers (v4.8.0)

- **No-Key / Free Anonymous Tier (3)**: `osp-anysearch`, `osp-keenable`, `osp-youcom`
- **API Key Required (20)**: `osp-bocha`, `osp-brave`, `osp-context-dev`, `osp-deepseek`, `osp-doubao`, `osp-jina`, `osp-kagi`, `osp-linkup`, `osp-metaso`, `osp-moonshot`, `osp-moonshot-cn`, `osp-ollama`, `osp-perplexity`, `osp-querit`, `osp-serpapi`, `osp-serper`, `osp-stepfun`, `osp-yuanbao`, `osp-zai`, `osp-zhipu`
- **Experimental Coding Plan MCP (2)**: `osp-zai-coding`, `osp-zhipu-coding`

---

## Links & License

- **Upstream Plugin**: [guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)
- **Agent Maintenance Guide**: [AGENTS.md](./AGENTS.md)
- **Contributing Guide**: [CONTRIBUTING.md](./CONTRIBUTING.md)
- **License**: [MIT License](./LICENSE)
