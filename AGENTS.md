# AGENTS.md — opencode-search-plugin Visual Configurator

This repository contains a zero-dependency, single-file interactive web configurator for **[guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)** (currently grounded to **v4.8.0**, covering all 25 `osp-*` web search providers).

Use this document as the authoritative engineering context when extending, debugging, or updating the project with coding agents.

---

## 1. Project Goals & Scope

- **Purpose**: Provide a visual, real-time, validated configuration builder on the left and copy-paste-ready outputs on the right for **OpenChamber**, **OpenCode (V1 & V2)**, and **CLI** workflows.
- **Target Upstream Plugin**: `https://github.com/guotree/opencode-search-plugin` (`v4.8.0`, 25 providers).
- **Deployment Model**: Single self-contained `index.html` (inline CSS + inline vanilla JS, no bundler or runtime CDN dependencies required). Ready to open locally in any browser or host directly on GitHub Pages.

---

## 2. Repository Files

- `index.html` — Complete web application (styles, markup, i18n dictionary, 25-provider schema, live validator, JSON/JSONC/Env/CLI generators, JSON importer).
- `AGENTS.md` — Agent handoff specification, design tokens, and maintenance rules.

---

## 3. Design System (Swiss International Style × Claude Code)

Maintain strict visual consistency across all future changes:

- **Geometry**: Strict `border-radius: 0px !important;` on every component; `1px` structural hairline dividers; `3px` solid terracotta left accent bar on selected cards/callouts.
- **Light Mode (Default)**:
  - Canvas: `#FAF8F5` (warm parchment)
  - Surface: `#FFFFFF`
  - Subtle Surface: `#F3EFE8`
  - Primary Ink / Strong Rule: `#1A1918`
  - Hairline Border: `#E0D9CE`
  - Primary Accent: `#D97757` (Claude Code terracotta, hover `#C25E3E`, subtle `#F8E8E2`)
- **Dark Mode**:
  - Canvas: `#191817`
  - Surface: `#21201E`
  - Subtle Surface: `#2A2826`
  - Primary Ink: `#F3EFE8`
  - Hairline Border: `#36332F`
  - Primary Accent: `#D97757` (hover `#E6896A`, subtle `#3B251D`)
- **Typography**:
  - UI Sans: `Inter`, system Chinese fallbacks (`PingFang SC`, `Microsoft YaHei`, `Noto Sans SC`)
  - Code / IDs / Env Vars: `JetBrains Mono`, monospace fallback
- **Layout**:
  - Desktop (`> 1024px`): Asymmetric two-column split (`1.15fr` scrollable left builder / `0.85fr` sticky right live output).
  - Mobile / Tablet (`<= 1024px`): Stacked single-column with a `左侧配置 / 生成结果` (`Configure / Output`) view switcher directly beneath the preset bar.

---

## 4. Implemented Features & UX Decisions

All decisions below reflect explicit user requirements from the initial build and revision rounds—preserve them unless the user asks to change them:

1. **Top Masthead**:
   - Contains brand mark (`OS`), title, version badge (`v4.8.0 / OPENCHAMBER CONFIG`), `Import JSON`, Language toggle (`zh-CN` / `en-US`), and Light/Dark theme toggle.
   - **Intentionally omitted**: No Design System modal button in the top-right and no Download button in the output bar.
2. **Global Preset Strip**:
   - Positioned **above** the mobile left/right view switcher and split workspace because presets mutate both panes.
   - Includes `Custom` (`自定义`), `Zero-Key Starter`, `China Dev Stack`, `Global Research`, and `Reset`.
   - **Auto-Custom Behavior**: Selecting a preset highlights it; any subsequent manual edit to any configuration field or JSON import automatically switches the active preset indicator to `Custom` (`markCustomPreset()`).
3. **Left Configuration Panel**:
   - **`01` Source & Version Pinning**: Radio selection for `npm` (recommended), `GitHub`, or `Local File` (`.ts`), with version/tag/path input and a direct external link (`target="_blank"`) to `https://github.com/guotree/opencode-search-plugin`.
   - **`02` Search Routing (`websearch.provider`)**: `random`, Fixed Provider ID (dropdown with exclusion warning if filtered out), `false`, or Omit field.
   - **`03` Provider Pool & Parameters**:
     - Filter modes: `none`, `disable` (blacklist), `enable` (whitelist), `both` (`enable - disable` where `disable` wins on overlap).
     - Search box + category pills (`All 25`, `No-Key 3`, `API Key 22`, `Experimental 2`, `Modified`).
     - All 25 providers (`osp-anysearch` through `osp-zhipu-coding`) with inline expandable parameter drawers covering API key (`OSP_*_API_KEY`), provider-specific env vars, and common `<PREFIX>_CACHE_TTL` (default `600000`) / `<PREFIX>_TIMEOUT` (default `25000`, `60000` for Jina when `JINA_INCLUDE_CONTENT=true`).
4. **Right Live Output Panel**:
   - **`OpenChamber` Tab**:
     - Defaults to `optionsOnly: true` (outputs `{ "enable": ..., "disable": ... }` ready to paste directly into OpenChamber's plugin options field; uncheck for `{ "package", "options" }`).
     - Synchronously renders the **Environment Variables** block directly below with a tip pointing users to add environment variables in OpenChamber's General Settings UI, format switcher (`.env` / `bash / zsh` / `PowerShell`), defaults/key-placeholder toggles, and its own Copy button.
   - **`OpenCode` Tab**:
     - Segmented version toggle for **V2 (`plugins` array with `{ package, options }` object)** and **V1 (`plugin` array with `[package, options]` tuple + compatibility warning banner)**, optional JSONC comments, plus the synced Environment Variables panel below.
   - **`CLI` Tab**:
     - Independent terminal commands (`opencode plugin add/check/update/list/remove`, `opencode api get "/api/websearch/provider"`, or local `.ts` directory copy instructions when `Local File` is selected).
   - **Live Validation Dock**:
     - Real-time error/warning list and effective active pool pill strip.
     - Cross-field validation rules: empty pool error, `enable`/`disable` overlap warning, pinned provider excluded error, SemVer/path checks, numeric range checks, regex checks, `KAGI_LENS` overriding `KAGI_RECENT`, `PERPLEXITY_MAX_RESULTS > 20` requiring `search_type=people`, `ZHIPU_ENGINE` (`search_pro_quark` / `search_pro_sogou`) count caveats, `ANYSEARCH_TAG` (`code.doc`/`finance.*`) warning, `YUANBAO_SITE` protocol/5-domain cap, `JINA_INCLUDE_CONTENT` timeout hint.
5. **JSON / JSONC Importer**:
   - Parses full `opencode.json(c)` (both V2 `plugins` objects and V1 `plugin` tuples), OpenChamber `{ package, options }`, or raw `{ enable, disable }`.

---

## 5. Maintenance Guidelines for Future Agents

- **Updating Upstream Providers**:
  - Check `README.zh-CN.md` / `README.md` and `package.json` in `https://github.com/guotree/opencode-search-plugin`.
  - Update `PLUGIN_VER` and the `PROVIDERS` array in `index.html`.
  - Ensure every new field specifies `env`, `type` (`number` | `text` | `select` | `bool`), `def`, validation bounds/regex, and both `zh` and `en` labels/hints.
- **Code & Runtime Safety Rules**:
  - Keep `index.html` 100% self-contained without introducing external build tools unless explicitly requested.
  - Never use browser blocking dialogs (`alert`, `confirm`, `prompt`); use the built-in toast stack (`showToast`) or modal dialogs.
  - Always wrap `localStorage` access in `try/catch` and preserve the `document.execCommand('copy')` clipboard fallback.
  - Any new UI string must be added to both `I18N.zh` and `I18N.en`.
  - Any new user-editable configuration control must call `markCustomPreset()` on change/input so the preset bar stays accurate.
- **Verification**:
  - After editing `index.html`, verify: (1) zero console errors in light & dark mode, (2) both `zh-CN` and `en-US` translations render cleanly, (3) mobile viewport (`<= 1024px`) switcher and preset bar work without horizontal overflow, and (4) `OpenChamber`, `OpenCode` (V2 & V1), and `CLI` outputs update synchronously.
