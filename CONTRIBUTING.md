# Contributing Guide / 参与贡献指南

**简体中文** · [English](#english)

[![Upstream Plugin](https://img.shields.io/badge/Sync%20With-opencode--search--plugin-1A1918.svg?style=flat-square)](https://github.com/guotree/opencode-search-plugin)
[![License: MIT](https://img.shields.io/badge/License-MIT-D97757.svg?style=flat-square)](./LICENSE)

---

## 简体中文

欢迎一起维护这个配置器！不管是同步上游新出的搜索源、修一个小 Bug，还是优化交互和文案，都非常欢迎提 Issue 或 PR。

### 贡献流程

```mermaid
flowchart LR
    A["1. Fork 仓库"] --> B["2. 对照源项目改 index.html<br/>(先看一眼 AGENTS.md)"]
    B --> C["3. 浏览器打开自测<br/>(中英 / 深浅 / 窄屏)"]
    C --> D["4. 提交 PR 说明改动"]
```

### 动手前只要记住这几条

本项目刻意保持**极简、零构建、单文件**，改代码时请遵守以下约定（完整技术细节见 [AGENTS.md](./AGENTS.md)）：

| 方面 | 具体要求（说人话版） |
| :--- | :--- |
| **一切以源项目为准** | 新增或修改 Provider、环境变量、默认值和校验规则，必须对照源仓库 **[guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)** 的 `README` 和 `package.json`，不要凭记忆瞎猜。 |
| **保持单文件可用** | 样式和脚本继续内联在 `index.html` 中，不要引入需要 `npm run build` 才能跑的框架或构建链，确保双击 HTML 就能直接打开。 |
| **守住设计风格** | 坚持瑞士国际主义网格 + Claude Code 暖纸/赤陶色（`#D97757`），所有组件保持 `0px` 锐利圆角和 `1px` 分割线，不要随便加阴影或圆角。 |
| **中英双语同步** | 界面上新增的任何文字，请同时补全 `I18N.zh` 和 `I18N.en`；新增的配置字段也要带齐中英文标签与提示。 |
| **交互与状态联动** | 任何新的手动配置项改动时，记得调用 `markCustomPreset()`，让顶部预设条自动切到「自定义」；禁止使用 `alert()` / `confirm()` / `prompt()`。 |

### 提交 PR 前快速自检

- [ ] 用浏览器直接打开 `index.html`，控制台无报错
- [ ] **浅色 / 深色模式** 以及 **中文 / 英文** 切换显示正常
- [ ] 窄屏（`<= 1024px`）下顶部预设条与「左侧配置 / 生成结果」切换正常，无横向滚动条
- [ ] 右侧 **OpenChamber**、**OpenCode（V2 / V1）**、**CLI** 三个标签页输出和复制按钮都工作正常
- [ ] 若同步了上游新版本，已同步更新 `PLUGIN_VER` 和 `README.md` 中的版本号

### 协议说明

向本仓库提交的代码和文档均默认遵循 [MIT License](./LICENSE) 开源协议。

---

## English

Contributions are warmly welcome — whether you're syncing a newly added search provider from upstream, fixing a validation edge case, or polishing the UI.

### Contribution Workflow

```mermaid
flowchart LR
    A["1. Fork Repo"] --> B["2. Edit index.html<br/>(Read AGENTS.md first)"]
    B --> C["3. Test Locally in Browser<br/>(i18n / Themes / Mobile)"]
    C --> D["4. Open a Pull Request"]
```

### Simple Rules to Keep in Mind

This project is intentionally **zero-build and single-file**. Before opening a PR, please follow these ground rules (see [AGENTS.md](./AGENTS.md) for full engineering details):

| Area | Guideline |
| :--- | :--- |
| **Upstream Is Source of Truth** | Every provider ID, env var, default value, and validation bound must match **[guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)** (`README` & `package.json`). |
| **Keep It Single-File** | Keep CSS and vanilla JS inline inside `index.html`. Do not introduce build steps or bundlers — double-clicking `index.html` must always work out of the box. |
| **Preserve the Design System** | Stick to the Swiss International grid + Claude Code palette (`#FAF8F5` / `#191817` / `#D97757`), `0px` sharp border-radius, and `1px` hairline borders. |
| **Bilingual Parity** | Add every new UI string to both `I18N.zh` and `I18N.en`, and include both `zh` and `en` labels/hints for provider fields. |
| **State & Sandbox Safety** | Call `markCustomPreset()` on any manual config mutation so the preset bar switches to *Custom*. Never use `alert()`, `confirm()`, or `prompt()`. |

### Pre-PR Checklist

- [ ] Opens cleanly in a browser with zero console errors
- [ ] Both **Light / Dark** themes and **zh-CN / en-US** languages look right
- [ ] Responsive view (`<= 1024px`) switches smoothly without horizontal overflow
- [ ] **OpenChamber**, **OpenCode (V2 & V1)**, and **CLI** tabs generate and copy valid output
- [ ] `PLUGIN_VER` and `README.md` are updated if syncing a new upstream release

### License

By contributing to this repository, you agree that your contributions will be licensed under the [MIT License](./LICENSE).
