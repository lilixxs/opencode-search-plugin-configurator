# opencode-search-plugin-configurator

[English](./README.md) · **简体中文**

[在线体验](https://lilixxs.github.io/opencode-search-plugin-configurator/)

[MIT 协议](./LICENSE)
[单文件零依赖](./index.html)

**专为 [guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)（v4.8.0）打造的零依赖可视化配置器。**

左边点选配置、实时防呆校验，右边直接生成可复制粘贴的 **OpenChamber**、**OpenCode（V1 / V2）** 与 **CLI** 配置。

> **在线地址：** [**https://lilixxs.github.io/opencode-search-plugin-configurator/**](https://lilixxs.github.io/opencode-search-plugin-configurator/)

![opencode-search-plugin-configurator 中文界面预览](./assets/preview-zh.png)

## 3 步快速上手

```mermaid
flowchart LR
    A["1. 选预设或勾选搜索源<br/>(免 Key / 国内 / 国际 / 自定义)"] --> B["2. 调参数并自动校验<br/>(冲突、越界、格式实时提示)"]
    B --> C["3. 一键复制粘贴<br/>(OpenChamber / OpenCode / CLI)"]

```

1. **直接在线用**：打开 [**GitHub Pages 在线版**](https://lilixxs.github.io/opencode-search-plugin-configurator/) 即可配置。

2. **本地离线用**：下载 `index.html` 双击用浏览器打开，无需 Node.js、无需构建。

3. **导入已有配置**：点击右上角 **导入 JSON**，贴入现有的 `opencode.json(c)`、OpenChamber 插件条目 `{ package, options }` 或纯 `{ enable, disable }` 即可反向载入继续编辑。

## 全功能说明

### 左侧面板 — 可视化配置区

| 模块 | 功能说明 | 
| ----- | ----- | 
| **全局快捷预设** | 一键切换 **免 Key 起步**（`osp-anysearch`、`osp-keenable`、`osp-youcom`）、**国内开发者**、**国际深度检索** 与 **重置默认**；选中预设后只要手动改动任意选项，自动切换为 **自定义** 状态。 | 
| **01 · 安装来源与版本锁定** | 支持 **npm**（推荐不可变包）、**GitHub**（`github:guotree/opencode-search-plugin`）与 **本地文件**（独立 `.ts` 路径）；支持版本号/Tag 锁定（`@4.8.0` / `#v4.8.0`），并内置直达源仓库的外链。 | 
| **02 · 搜索路由策略** | 可视化配置 `websearch.provider`：`random`（会话内随机选源，遇 429 自动回退）、**固定单一**（锁定指定 `osp-*` ID）、`false`（关闭联网搜索）或 **不输出字段**（保留宿主默认提示）。 | 
| **03 · Provider 候选池（25 个服务）** | 支持 **不过滤**、**黑名单（`disable`）**、**白名单（`enable`）** 以及 **组合模式（`enable - disable`，重叠项以 `disable` 优先）**；支持关键词搜索、分类筛选（**全部 25** / **免 Key 3** / **需 Key 22** / **实验性 2** / **已改参数**）以及批量操作。 | 
| **单 Provider 环境变量与密钥** | 点击任意 Provider 行即可展开专属配置：API Key 输入（`OSP_*_API_KEY`，支持明文/密文切换）、各服务独有参数（条数、深度、引擎、时效、区域、Lens、截断码点数等），以及通用 `<PREFIX>_CACHE_TTL`（默认 `600000` ms）与 `<PREFIX>_TIMEOUT`（默认 `25000` ms，Jina 开启整页抓取时为 `60000` ms）。 | 

### 右侧面板 — 实时输出与校验区

| 标签页 / 模块 | 功能说明 | 
| ----- | ----- | 
| **OpenChamber** | 默认勾选 **仅输出 options 对象**，可直接粘贴到 OpenChamber 插件配置栏（取消勾选则输出完整 `{ package, options }`）；下方 **同步生成环境变量块**，支持 `.env` / `bash` / `PowerShell` 切换、独立复制，并提示在 OpenChamber 通用设置界面中录入。 | 
| **OpenCode（V2 / V1）** | 支持一键切换 **OpenCode V2**（`plugins` 数组 + `{ package, options }` 对象）与 **OpenCode V1**（`plugin` 数组 + `[package, options]` 元组，并附带 V2 插件 API 兼容提示）；支持 JSONC 注释开关，下方同步显示环境变量。 | 
| **CLI** | 独立于配置文件的终端命令集，提供 `opencode plugin add / check / update / list / remove`、`opencode api get "/api/websearch/provider"` 或本地 `.ts` 放置路径说明。 | 
| **实时校验与生效摘要** | 实时检测候选池为空、`enable`/`disable` 冲突、固定路由被排除、版本号/路径格式、数字上下限、正则格式，以及跨字段规则（`KAGI_LENS` 覆盖 `KAGI_RECENT`、`PERPLEXITY_MAX_RESULTS > 20` 需 `people` 模式、`ZHIPU_ENGINE` 条数取整/忽略、`YUANBAO_SITE` 协议与 5 域名限制、`ANYSEARCH_TAG` 必填参数告警等），并直观展示最终生效的候选池标签。 | 

### 界面与交互体验

* **瑞士国际主义风格 × Claude Code 配色**：统一 `0px` 锐利直角与 `1px` 结构分割线，浅色暖纸（`#FAF8F5`）/ 深色炭黑（`#191817`）双主题搭配赤陶橙（`#D97757`）强调色。

* **双语与响应式**：支持 **简体中文 / English** 实时切换、深浅色本地记忆、桌面端双栏吸顶以及移动端/窄屏切换栏。

## 支持的 25 个搜索源（v4.8.0）

* **免 Key 开箱即用（3 个）**：`osp-anysearch`、`osp-keenable`、`osp-youcom`

* **需配置 API Key（20 个）**：`osp-bocha`、`osp-brave`、`osp-context-dev`、`osp-deepseek`、`osp-doubao`、`osp-jina`、`osp-kagi`、`osp-linkup`、`osp-metaso`、`osp-moonshot`、`osp-moonshot-cn`、`osp-ollama`、`osp-perplexity`、`osp-querit`、`osp-serpapi`、`osp-serper`、`osp-stepfun`、`osp-yuanbao`、`osp-zai`、`osp-zhipu`

* **实验性 Coding Plan MCP（2 个）**：`osp-zai-coding`、`osp-zhipu-coding`

## 相关链接与协议

* **源插件项目**：[guotree/opencode-search-plugin](https://github.com/guotree/opencode-search-plugin)

* **Agent 维护文档**：[AGENTS.md](./AGENTS.md)

* **参与贡献指南**：[CONTRIBUTING.md](./CONTRIBUTING.md)

* **开源协议**：[MIT License](./LICENSE)