# opencode-search-plugin-configurator

**English** · [简体中文](./README.zh-CN.md)

[![Live Demo](https://img.shields.io/badge/Live-GitHub%20Pages-266A4A.svg?style=flat-square)](https://lilixxs.github.io/opencode-search-plugin-configurator/)
[![Upstream Plugin](https://img.shields.io/badge/Upstream-opencode--search--plugin%20v4.8.0-1A1918.svg?style=flat-square)](https://github.com/guotree/opencode-search-plugin)
[![License: MIT](https://img.shields.io/badge/License-MIT-D97757.svg?style=flat-square)](./LICENSE)
[![Zero Build](https://img.shields.io/badge/Build-Single%20HTML%20File-5F5950.svg?style=flat-square)](./index.html)

A zero-dependency visual configurator for **[guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)** (`v4.8.0`).

Pick providers and options on the left, catch configuration mistakes in real time, and copy ready-to-paste output on the right for **OpenChamber**, **OpenCode (V1 & V2)**, or the **CLI**.

> **Live Demo:** **[https://lilixxs.github.io/opencode-search-plugin-configurator/](https://lilixxs.github.io/opencode-search-plugin-configurator/)**

![opencode-search-plugin-configurator English UI preview](./assets/preview-en.png)

---

## Quick Start

```mermaid
flowchart LR
    A["1. Pick a Preset or Providers<br/>(Zero-Key / CN / Global / Custom)"] --> B["2. Tune Params & Live Check<br/>(Conflicts, bounds & regex)"]
    B --> C["3. Copy & Paste<br/>(OpenChamber / OpenCode / CLI)"]
```

1. **Use Online** — Open **[GitHub Pages](https://lilixxs.github.io/opencode-search-plugin-configurator/)** directly in any modern browser.
2. **Use Offline** — Download `index.html` and double-click it; no Node.js, bundler, or install required.
3. **Import Existing Config** — Click **Import JSON** in the top bar to load an existing `opencode.json(c)`, OpenChamber `{ package, options }` entry, or raw `{ enable, disable }` block and continue editing visually.

---

## Features

### Smart Presets

Start from a curated template instead of building from scratch:

- **Zero-Key Starter**: Enables the 3 anonymous providers (`osp-anysearch`, `osp-keenable`, `osp-youcom`) in `random` mode.
- **China Dev Stack**: Pre-selects DeepSeek, Doubao, Bocha, Zhipu, Yuanbao, and Moonshot CN with practical defaults.
- **Global Research**: Pre-selects Brave, Perplexity, Kagi, Jina, and Linkup for deep web search.
- **Auto-Custom Tracking**: Any manual tweak after choosing a preset automatically switches the preset badge to **Custom**; click **Reset** anytime to restore defaults.

### 01 · Source & Version Pinning

Control how OpenCode resolves the plugin package:

- **npm (Recommended)**: Generates immutable package specifiers with optional SemVer pinning (e.g., `opencode-search-plugin@4.8.0`).
- **GitHub**: Targets `github:guotree/opencode-search-plugin` with optional Git tag pinning (e.g., `#v4.8.0`).
- **Local File**: Points to a standalone `.ts` plugin file path (e.g., `./plugins/brave-search.ts`).
- **Upstream Link**: Direct shortcut to the original `guotree/opencode-search-plugin` repository in the section header.

### 02 · Search Routing (`websearch.provider`)

Skip the first-search prompt and control fallback behavior:

- **`random`**: Picks an available provider per session and automatically fails over on HTTP `429` rate limits.
- **Fixed Provider**: Pins a single `osp-*` provider ID (no automatic fallback on failure).
- **`false`**: Completely disables web search.
- **Omit Field**: Leaves `websearch.provider` unset so the host uses its default interactive prompt.

### 03 · Provider Pool & Per-Service Parameters

Manage all **25** `osp-*` providers in one searchable list:

- **Four Filter Modes**: Switch between **No Filter**, **Blacklist (`disable`)**, **Whitelist (`enable`)**, and **Combined (`enable - disable`)** where `disable` takes precedence on overlap.
- **Quick Search & Category Filters**: Filter by name, ID, or env var, or narrow by **All (25)**, **No-Key (3)**, **API Key (22)**, **Experimental (2)**, and **Modified**, with bulk select/clear buttons.
- **Expandable Parameter Drawers**: Click any provider row to configure:
  - **API Key** (`OSP_*_API_KEY`) with show/hide masking toggle.
  - **Provider-Specific Options**: Result counts, search depth, engine tier, freshness/time range, region/language, Kagi Lens, domain filters, and truncation caps (`*_CONTENT_CHARS`).
  - **Common Controls**: `<PREFIX>_CACHE_TTL` (default `600000` ms) and `<PREFIX>_TIMEOUT` (default `25000` ms; `60000` ms when `JINA_INCLUDE_CONTENT=true`).

### Right Panel — Live Output Modes

Every change on the left updates the right panel immediately:

- **OpenChamber**:
  - Defaults to **options-only** JSON so you can paste directly into OpenChamber's plugin options field (uncheck to include `{ package, options }`).
  - Displays a **synced Environment Variables panel** right below with `.env` / `bash` / `PowerShell` formats, a dedicated Copy button, and a reminder to add env vars in OpenChamber's General Settings UI.
- **OpenCode (V2 & V1)**:
  - Toggle between **V2** (`plugins` array with `{ package, options }` objects) and **V1** (`plugin` array with `[package, options]` tuples plus a V2 plugin API compatibility notice).
  - Supports optional JSONC comments and shows the synced Environment Variables panel underneath.
- **CLI**:
  - Independent terminal command set (`opencode plugin add / check / update / list / remove`, `opencode api get "/api/websearch/provider"`, or local `.ts` directory copy instructions).

### Real-Time Validation Engine

The bottom validation dock continuously verifies your setup and previews the effective active pool:

- **Pool & Routing Checks**: Flags empty active pools, `enable`/`disable` overlaps, excluded pinned providers, and experimental Coding Plan notices.
- **Format & Range Checks**: Validates SemVer strings, local file paths, integer min/max bounds, ISO country codes, and freshness regexes.
- **Cross-Field Rules**:
  - Warns when `KAGI_LENS` causes `KAGI_RECENT` to be ignored.
  - Enforces `PERPLEXITY_MAX_RESULTS <= 20` unless `PERPLEXITY_SEARCH_TYPE=people` (up to `50`).
  - Notes `ZHIPU_COUNT` rounding/omission for `search_pro_sogou` and `search_pro_quark`.
  - Validates `YUANBAO_SITE` (no `http(s)://` prefix, max 5 excluded domains) and warns on `ANYSEARCH_TAG` values requiring extra params (`code.doc`, `finance.*`).
  - Suggests raising `JINA_TIMEOUT` to `60000` ms when `JINA_INCLUDE_CONTENT` is enabled.

### Interface & Experience

- **Swiss International Style × Claude Code Palette**: Sharp `0px` corners, `1px` structural grid lines, warm parchment Light mode (`#FAF8F5`) and charcoal Dark mode (`#191817`) with terracotta (`#D97757`) accents.
- **Bilingual & Responsive**: Instant **English / 简体中文** toggle, persistent Light/Dark theme, desktop sticky split-screen, and mobile/tablet tab switcher.

---

## Supported Providers (`v4.8.0`)

- **No-Key / Free Anonymous Tier (3)**: `osp-anysearch`, `osp-keenable`, `osp-youcom`
- **API Key Required (20)**: `osp-bocha`, `osp-brave`, `osp-context-dev`, `osp-deepseek`, `osp-doubao`, `osp-jina`, `osp-kagi`, `osp-linkup`, `osp-metaso`, `osp-moonshot`, `osp-moonshot-cn`, `osp-ollama`, `osp-perplexity`, `osp-querit`, `osp-serpapi`, `osp-serper`, `osp-stepfun`, `osp-yuanbao`, `osp-zai`, `osp-zhipu`
- **Experimental Coding Plan MCP (2)**: `osp-zai-coding`, `osp-zhipu-coding`

---

## Links & License

- **Upstream Plugin**: [guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)
- **Agent Maintenance Guide**: [AGENTS.md](./AGENTS.md)
- **Contributing Guide**: [CONTRIBUTING.md](./CONTRIBUTING.md)
- **License**: [MIT License](./LICENSE)
