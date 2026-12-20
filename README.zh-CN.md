# opencode-search-plugin-configurator

[English](./README.md) · **简体中文**

[![在线体验](https://img.shields.io/badge/Live-GitHub%20Pages-266A4A.svg?style=flat-square)](https://lilixxs.github.io/opencode-search-plugin-configurator/)
[![源插件项目](https://img.shields.io/badge/Upstream-opencode--search--plugin%20v4.8.0-1A1918.svg?style=flat-square)](https://github.com/guotree/opencode-search-plugin)
[![MIT 协议](https://img.shields.io/badge/License-MIT-D97757.svg?style=flat-square)](./LICENSE)
[![单文件零依赖](https://img.shields.io/badge/Build-Single%20HTML%20File-5F5950.svg?style=flat-square)](./index.html)

专为 **[guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)**（`v4.8.0`）打造的零依赖可视化配置器。

左侧点选配置并实时防呆校验，右侧直接生成可复制粘贴的 **OpenChamber**、**OpenCode（V1 / V2）** 与 **CLI** 配置。

> **在线地址：** **[https://lilixxs.github.io/opencode-search-plugin-configurator/](https://lilixxs.github.io/opencode-search-plugin-configurator/)**

![opencode-search-plugin-configurator 中文界面预览](./assets/preview-zh.png)

---

## 快速上手

```mermaid
flowchart LR
    A["1. 选预设或勾选搜索源<br/>(免 Key / 国内 / 国际 / 自定义)"] --> B["2. 调参数并自动校验<br/>(冲突、越界、格式实时提示)"]
    B --> C["3. 一键复制粘贴<br/>(OpenChamber / OpenCode / CLI)"]
```

1. **直接在线用** — 打开 **[GitHub Pages 在线版](https://lilixxs.github.io/opencode-search-plugin-configurator/)** 即可开始配置。
2. **本地离线用** — 下载 `index.html` 双击用浏览器打开，无需 Node.js，无需构建。
3. **导入已有配置** — 点击右上角 **导入 JSON**，贴入现有的 `opencode.json(c)`、OpenChamber 插件条目 `{ package, options }` 或纯 `{ enable, disable }` 对象即可反向载入继续编辑。

---

## 功能说明

### 快捷预设

无需从零勾选，内置常见场景模板：

- **免 Key 起步**：启用 3 个免密钥服务（`osp-anysearch`、`osp-keenable`、`osp-youcom`）并开启 `random` 路由。
- **国内开发者**：预选 DeepSeek、Doubao、Bocha、Zhipu、Yuanbao、Moonshot CN 并配置常用默认值。
- **国际深度检索**：预选 Brave、Perplexity、Kagi、Jina、Linkup 便于深度资料检索。
- **自动切回「自定义」**：选中预设后，只要手动修改任意选项即自动切换为 **自定义**；点击 **重置默认** 可一键恢复初始状态。

### 01 · 安装来源与版本锁定

按使用习惯选择插件包的加载方式：

- **npm（推荐）**：不可变发布包，支持填写 SemVer 版本号锁定（如 `opencode-search-plugin@4.8.0`）。
- **GitHub**：指向 `github:guotree/opencode-search-plugin`，支持锁定 Git Tag（如 `#v4.8.0`）。
- **本地文件**：指定单个独立的 `.ts` 插件文件路径（如 `./plugins/brave-search.ts`）。
- **源项目直达**：标题栏内置跳转链接，随时查看原仓库文档与更新。

### 02 · 搜索路由策略（`websearch.provider`）

跳过 OpenCode 首次搜索的选择弹窗，灵活控制多源调度：

- **`random`**：会话内随机选择可用搜索源，遇到 HTTP `429` 限流时自动回退切换。
- **固定单一**：锁定指定 `osp-*` 服务 ID，请求失败时不自动切换。
- **`false`**：完全关闭联网搜索。
- **不输出字段**：不写入 `websearch.provider`，保留宿主默认交互提示。

### 03 · 25 个搜索源与专属参数

统一管理源项目 `v4.8.0` 全部 **25** 个 `osp-*` 服务：

- **四种过滤模式**：支持 **不过滤**、**黑名单（`disable`）**、**白名单（`enable`）** 以及 **组合模式（`enable - disable`）**，重叠项自动以 `disable` 优先。
- **搜索与分类筛选**：支持按名称、ID、环境变量名检索，并提供 **全部（25）**、**免 Key（3）**、**需 Key（22）**、**实验性（2）**、**已改参数** 筛选标签及一键全选/清空。
- **行内展开专属参数**：点击任意搜索源即可展开配置：
  - **API Key**（`OSP_*_API_KEY`），支持密文/明文切换。
  - **服务独有参数**：结果条数、推理深度、引擎档位、时效筛选、国家/语言码、Kagi Lens、站点过滤及单条截断码点数（`*_CONTENT_CHARS`）。
  - **通用控制项**：`<PREFIX>_CACHE_TTL`（默认 `600000` ms）与 `<PREFIX>_TIMEOUT`（默认 `25000` ms，Jina 开启整页抓取时为 `60000` ms）。

### 右侧面板 — 三套实时输出模式

左侧任意改动都会实时同步到右侧预览：

- **OpenChamber**：
  - 默认勾选 **仅输出 options 对象**，可直接粘贴至 OpenChamber 插件配置栏（取消勾选则输出完整 `{ package, options }`）。
  - 下方 **同步展示环境变量配置**，支持 `.env` / `bash` / `PowerShell` 格式切换与独立复制，并提示可在 OpenChamber 通用设置界面中录入。
- **OpenCode（V2 / V1）**：
  - 一键切换 **OpenCode V2**（`plugins` 数组 + `{ package, options }` 对象）与 **OpenCode V1**（`plugin` 数组 + `[package, options]` 元组，并显示 V2 插件 API 兼容提示）。
  - 支持 JSONC 注释开关，下方同步生成环境变量。
- **CLI**：
  - 独立于配置文件的终端命令集，涵盖 `opencode plugin add / check / update / list / remove`、`opencode api get "/api/websearch/provider"` 及本地 `.ts` 文件复制路径。

### 实时防呆校验

底部校验面板持续检查配置合法性，并直观展示最终生效的候选池标签：

- **候选池与路由校验**：检测候选池为空、`enable`/`disable` 重叠冲突、固定路由目标被排除，以及实验性 Coding Plan 提示。
- **格式与边界校验**：校验 SemVer 版本号、本地路径后缀、整数上下限、ISO 国家码与日期范围正则。
- **跨字段联动规则**：
  - 设置 `KAGI_LENS` 时提示 `KAGI_RECENT` 将被忽略。
  - 非 `people` 模式下限制 `PERPLEXITY_MAX_RESULTS <= 20`（`people` 模式支持至 `50`）。
  - 提示 `ZHIPU_ENGINE` 在 `search_pro_sogou` / `search_pro_quark` 下的条数取整或忽略行为。
  - 校验 `YUANBAO_SITE` 不含 `http(s)://` 且排除域名不超过 5 个，并对需要必填参数的 `ANYSEARCH_TAG`（`code.doc`、`finance.*`）发出警告。
  - 开启 `JINA_INCLUDE_CONTENT` 时建议提高 `JINA_TIMEOUT` 至 `60000` ms。

### 界面与交互体验

- **瑞士国际主义风格 × Claude Code 配色**：统一 `0px` 锐利直角与 `1px` 结构分割线，提供暖纸浅色（`#FAF8F5`）与炭黑深色（`#191817`）双主题，搭配赤陶橙（`#D97757`）强调色。
- **双语与响应式**：支持 **简体中文 / English** 一键切换、深浅色本地记忆、桌面端双栏吸顶及移动端/窄屏切换栏。

---

## 支持的 25 个搜索源（`v4.8.0`）

- **免 Key 开箱即用（3 个）**：`osp-anysearch`、`osp-keenable`、`osp-youcom`
- **需配置 API Key（20 个）**：`osp-bocha`、`osp-brave`、`osp-context-dev`、`osp-deepseek`、`osp-doubao`、`osp-jina`、`osp-kagi`、`osp-linkup`、`osp-metaso`、`osp-moonshot`、`osp-moonshot-cn`、`osp-ollama`、`osp-perplexity`、`osp-querit`、`osp-serpapi`、`osp-serper`、`osp-stepfun`、`osp-yuanbao`、`osp-zai`、`osp-zhipu`
- **实验性 Coding Plan MCP（2 个）**：`osp-zai-coding`、`osp-zhipu-coding`

---

## 相关链接与协议

- **源插件项目**：[guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)
- **Agent 维护文档**：[AGENTS.md](./AGENTS.md)
- **参与贡献指南**：[CONTRIBUTING.md](./CONTRIBUTING.md)
- **开源协议**：[MIT License](./LICENSE)