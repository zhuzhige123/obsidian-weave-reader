# Weave Reader

[![downloads](https://img.shields.io/github/downloads/zhuzhige123/obsidian-weave-reader/total)](https://github.com/zhuzhige123/obsidian-weave-reader/releases)[![release](https://img.shields.io/github/v/release/zhuzhige123/obsidian-weave-reader?display_name=tag&label=release)](https://github.com/zhuzhige123/obsidian-weave-reader/releases)[![license](https://img.shields.io/github/license/zhuzhige123/obsidian-weave-reader)](./LICENSE)[![Obsidian Plugin](https://img.shields.io/badge/Obsidian-Plugin-blue?logo=obsidian&logoColor=white)](https://obsidian.md/plugins?search=weave%20reader)[![stars](https://img.shields.io/github/stars/zhuzhige123/obsidian-weave-reader)](https://github.com/zhuzhige123/obsidian-weave-reader/stargazers)

**Weave Reader** 把阅读嵌进 Obsidian 的知识工作流：在库内沉浸阅读多格式电子书，摘录与想法可写入 Markdown、Canvas、Excalidraw 或 Weave 记忆体系，并保留书籍锚点以便笔记与原文互相跳转。排版可跟随 Obsidian；摘录与书目数据落在库文件中，而不是锁进封闭阅读 App。

**文档语言：** [简体中文](#中文文档) · [English](#english-documentation) · [繁體中文](./README.zh-TW.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Русский](./README.ru.md) · [العربية](./README.ar.md)

> **QQ 群**：967974195 · **教程视频**：[哔哩哔哩](https://space.bilibili.com/33138636) · [小红书](https://www.xiaohongshu.com/user/profile/5c9ad1ae000000001102ca65) · **教程文档**：[官网教程](https://obsidian-weave.xyz/#tutorials-reader) · **开发者邮箱**：tutaoyuan8@outlook.com

![Weave Reader — 在书页之间编织思想网络](./assets/readme/01-book-atmosphere.png)

![Weave Reader — 核心功能：从阅读、标记到关联思想](./assets/readme/02-core-features.png)

![Weave Reader — 编织文本之间的思想网络](./assets/readme/03-thought-network.png)

![Weave Reader — 轻量阅读工作台](./assets/readme/04-reading-workbench.png)

![Weave 插件系列 — Review / Reader / Incremental Reading](./assets/readme/05-series-trinity.png)

---

## 中文文档

### 插件概述

| 概念 | 说明 |
|------|------|
| **书架** | 导入、封面、进度、搜索筛选、阅读状态；内容区主页 |
| **摘录** | 高亮、想法与笔记写入 Markdown / Canvas / Excalidraw / 牌组，并带书籍锚点 |
| **溯源** | 在书中段落与摘录笔记之间互相跳转 |

---

### 基础体验与高级支持

日常阅读、书架、**内容区主页（书架 / 笔记）**、书架书单、书架多视图（详情信息 / 横幅卡片 / 仅看封面）、摘录、**Canvas 脑图摘录**、**书籍数据页模板**、标注块正文回显、**双向溯源**、**自动记住上次阅读位置**，以及 **Note Definitions** 正文兼容均**免费可用**。高级支持解锁主页统计、摘录时间线、**Excalidraw 脑图摘录**、番茄计时、段落阅读尺、正文仓库双链、阅读器 AI 快捷指令等进阶能力。

| 类别 | 能力 | 基础体验 | 高级支持 |
| --- | --- | :---: | :---: |
| **平台** | 全平台（桌面 / 移动端） | ✅ | ✅ |
| | 多语言界面（简中、繁中、English、日本語、한국어、Русский、Deutsch、Español、Français、العربية；其它语言后续支持）与应用内使用教程 | ✅ | ✅ |
| **格式与阅读** | 在阅读器内阅读 **EPUB / TXT / FB2 / FBZ / MOBI / AZW3 / CBZ**；书架可编目 **PDF**（用 Obsidian 原生打开） | ✅ | ✅ |
| | 目录跳转、双页阅读、单页连续滚动等多种模式 | ✅ | ✅ |
| | 阅读排版：跟随 Obsidian、自定义正文字体与字号、出版商样式 | ✅ | ✅ |
| | 阅读进度持久化、书架进度；自动记住上次阅读位置（本地缓存，与接着读钉点分开） | ✅ | ✅ |
| **书架** | 我的书架：导入、封面、进度、搜索筛选、阅读状态 | ✅ | ✅ |
| | 内容区书架主页（书架 / 笔记） | ✅ | ✅ |
| | 主页「统计」页（最爱书、画像、完成足迹、阅读足迹与活动热力等；**首次使用起 3 天试用**） | 🔒 | ✅ |
| | 书架多视图（跟随位置 / 阅读月历 / 详情信息）、摘录统计 | ✅ | ✅ |
| | 书架书单（含设为主页） | ✅ | ✅ |
| | 横幅卡片视图（横向封面、阅读状态与进度） | ✅ | ✅ |
| | 仅看封面视图（纯封面书墙） | ✅ | ✅ |
| **标注与摘录** | 五种高亮色、想法（`---div---`）、摘录与标注块正文回显 | ✅ | ✅ |
| | 下划线 / 删除线 / 波浪线等样式标注 | ✅ | ✅ |
| | 插画级荧光笔笔触（水彩填色与浓淡；经典矩形始终免费；**首次使用起 3 天试用**） | 🔒 | ✅ |
| | 自动摘录（插入笔记 / 复制剪贴板） | ✅ | ✅ |
| | 截图摘录（可翻页续截） | ✅ | ✅ |
| | 摘录笔记汇总卡片列表（筛选、排序、定位原文） | ✅ | ✅ |
| | 摘录笔记时间线（**当前书**，按日浏览；**首次使用起 3 天试用**） | 🔒 | ✅ |
| | 摘录批量选择、导出、删除 | ✅ | ✅ |
| | 双向溯源（锚点跳转、笔记 ↔ 原书定位显示） | ✅ | ✅ |
| | 脚注浮窗预览 | ✅ | ✅ |
| | 行内摘录回显（颜色 emoji + 溯源链接在正文回显高亮） | 🔒 | ✅ |
| | 全书架摘录时间线（跨书按日回顾、跳转原文） | 🔒 | ✅ |
| | Note Definitions 兼容（正文点线标注与单击浮窗；需安装 [Note Definitions](https://github.com/dominiclet/obsidian-note-definitions)） | ✅ | ✅ |
| | 正文仓库双链（按笔记文件名与别名匹配正文用词并点亮、单击打开） | 🔒 | ✅ |
| **导航** | 当前页书签、书签目录与书签列表跳转 | ✅ | ✅ |
| | 参考阅读点（手动记录 / 更新 / 跳转） | ✅ | ✅ |
| | 阅读进度刻度条（刻度条 / 隐式线、章节节点、接着读标记；**首次使用起 3 天试用**） | 🔒 | ✅ |
| | 侧边高亮标记（本章；**首次使用起 3 天试用**） | 🔒 | ✅ |
| | 目录侧栏全书地图密度条 | 🔒 | ✅ |
| | 目录章节标记（重要 / 疑问 / 已掌握等） | 🔒 | ✅ |
| | 阅读计划（生成 Weave 重要日程任务） | 🔒 | ✅ |
| **进阶阅读** | 常规阅读透光渐变 | 🔒 | ✅ |
| | 段落阅读尺（原书版式按段聚焦） | 🔒 | ✅ |
| | 段落阅读模式（抽出式；拟定弃用）、沉浸式全屏 | 🔒 | ✅ |
| | 剩余阅读时长估算（本章 / 全书） | 🔒 | ✅ |
| | 生词标注（正文标注、双击查词、加入 Weave 生词本） | 🔒 | ✅ |
| | 番茄专注计时（按真实阅读时长累计，阅读器内显示番茄统计） | 🔒 | ✅ |
| **导出与 API** | 书籍数据页模板（自定义每本书数据页布局） | ✅ | ✅ |
| | 导出笔记模板与内置预设 | ✅ | ✅ |
| | 导出当前章正文为 Markdown | ✅ | ✅ |
| | Canvas 脑图摘录（按书绑定 Canvas、自动写入节点；与 Excalidraw 互斥） | ✅ | ✅ |
| | Excalidraw 脑图摘录（按书绑定绘图、自动卡片节点、正文回显；需安装 [Obsidian Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin)；**一年后降为基础功能**） | 🔒 | ✅ |
| | 公开 API（当前章 / 指定 TOC 小节正文、本章或全书摘录笔记等） | ✅ | ✅ |
| | 高级 Markdown 导出（章节正文高亮 + 批注脚注；全书 / 本章摘录笔记） | 🔒 | ✅ |
| | 打包迁移本书（书籍副本 + Markdown 打包；正文 / 附件） | 🔒 | ✅ |
| **阅读器 AI** | 阅读器 AI 快捷指令（选区菜单 → Weave AI：章节出题、选区解析 / 对照翻译、自定义指令；需 Weave Review AI） | 🔒 | ✅ |
| **暂不考虑**（基于产品哲学，实用价值与协作思维的最优解） | 插件内置 AI 引擎 | 解释：请用阅读器 AI 快捷指令衔接 Weave Review，或经公开 API 配合其它 AI 插件 | ❌ |
| | 听书 / 朗读 | 解释：与「阅读—摘录—笔记」理念冲突；可用系统选区朗读如豆包、导出当前章 MD，或其它插件经公开 API 朗读 | ❌ |
| | 把书架进度绑到溯源翻页自动更新 | 解释：溯源跳转易误更新书架进度；书架进度请用手动书签式记录。换书再打开的「上次阅读位置」已用本地缓存单独记住 | ❌ |
| | 更重的分析仪表盘 | 解释：高级支持下的主页统计已覆盖常用回顾；不做仪表盘式堆砌，复杂指标可用 Dataview 等自建 | ❌ |
| | PDF 阅读与摘录 | 解释：书架可导入 PDF，并用 Obsidian 原生打开；正文阅读与摘录交给 Obsidian 或更专业插件，推荐 [Pdf++](https://github.com/RyotaUshio/obsidian-pdf-plus) | ❌ |

> 图例：✅ 已包含 · 🔒 需启用高级支持 · ❌ 暂不考虑  
> 标注「首次使用起 3 天试用」的 🔒 能力：自首次真正使用起算，试用期内可不激活高级支持即可体验。

- **启用高级支持**：在阅读器设置中使用**阅读器独立激活码**；若已安装并激活 **Weave Review**，可继承授权。亦可使用 [Weave 系列激活码](https://obsidian-weave.xyz/#pricing)。条款见 [PREMIUM_TERMS.md](./PREMIUM_TERMS.md)。
- **制卡 / 增量阅读**：不单独占用阅读器高级支持许可，但需安装 Weave Review（如适用）。
- **阅读器 AI 快捷指令**：需启用阅读器高级支持（或继承 Weave Review 授权），并安装 Weave Review、自行配置 API Key；入口在阅读器，Weave AI 对话仍属 Review 侧高级支持。
- **Excalidraw 脑图摘录**：需安装并启用 [Obsidian Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin)；当前属高级支持，**一年后降为基础功能**。**Canvas 脑图摘录仍免费**；同一时间只启用 Canvas 或 Excalidraw 其一。

### 与 Weave 系列

系列共三款插件，围绕 **读 → 记 → 排 → 复习**：

| 插件 | 职责 |
|------|------|
| **Weave Reader**（本插件） | 库内多格式阅读、摘录、书籍锚点 |
| **Weave Review** | 记忆牌组、制卡、FSRS 复习、考试 |
| **Weave Incremental Reading** | 阅读点、专题、日历调度、续读 |

| 需要… | 安装 |
|-------|------|
| 仅库内阅读与摘录 | 本插件 |
| 制卡与间隔复习 | 本插件 + Weave Review |
| 阅读队列 / 日历 | Weave Incremental Reading（EPUB 章节续读再加本插件） |
| 完整闭环 | 三款都装 |

详见：[与 Weave 协同](https://obsidian-weave.xyz/tutorials.html#reader-weave-integration)。

---

### 安装指南

#### 方式一：社区插件（推荐）

1. 打开 **设置 → 社区插件 → 浏览**
2. 搜索 **Weave Reader**，安装并启用

#### 方式二：手动安装

1. 从 [GitHub Releases](https://github.com/zhuzhige123/obsidian-weave-reader/releases) 下载与 `manifest.json` 版本一致的：
   - `main.js`
   - `manifest.json`
   - `styles.css`
2. 复制到 `.obsidian/plugins/weave-epub-reader/`
3. 重启 Obsidian 并启用 **Weave Reader**

| 项目 | 要求 |
|------|------|
| Obsidian | **≥ 1.8.7** |
| 平台 | 桌面端与移动端 |

---

### 快速上手

1. 启用插件后打开**书架**，从 Vault 导入或打开图书。
2. 新建或打开 Markdown，把光标放在插入位置；启用**自动摘录**，选中文本创建高亮 / 摘录 / 书签。
3. 点击正文高亮跳转到来源笔记；在摘录旁点书籍图标回到书中对应位置。
4. 阅读器菜单 → **帮助** → **使用教程** 查看插件内精简教程。

更细步骤：[教程入口](https://obsidian-weave.xyz/tutorials.html#reader-welcome)。

---

### 数据与隐私

**建议同步（Vault）**：图书、Markdown 摘录、Canvas、Excalidraw 绘图、Weave Review 牌组数据，以及默认 `Weave Reader/` 下的书籍数据页、封面与导出模板；若仍有残留机读态，也可一并同步 `.weave-epub-reader/library-state.json`。

**通常本地（插件目录）**：阅读缓存、索引、Canvas / Excalidraw 绑定、参考阅读点、自动上次阅读位置等。多端优先同步 Vault。

- 阅读、渲染、摘录与回链**默认本地**，不主动上传 Vault 内容。
- **高级支持激活**可能访问许可证服务，见 [PRIVACY.md](./PRIVACY.md)。
- 经 **Weave Review** 使用 AI 时调用你配置的第三方服务；**阅读器本身不提供 AI**。

详见：[设置与同步](https://obsidian-weave.xyz/tutorials.html#reader-settings-sync)。

---

### 常见问题

#### 1. 如何正确做阅读摘录？

摘录须保存在你选择的 Markdown、Canvas、Excalidraw 或牌组文件中；阅读器据此回显正文高亮。未按此保存的选区只会短暂闪一下。Canvas 脑图摘录免费；Excalidraw 脑图摘录需安装 Excalidraw 插件，并启用高级支持（一年后降为基础功能）。

#### 2. 必须安装 Weave Review 吗？

**不必。** 单独即可阅读、管理书架并完成摘录与正文回显。安装 **Weave Review** 后可额外衔接制卡复习、增量阅读、**阅读器 AI 快捷指令**与授权继承。

#### 3. 是否集成 AI？

不内置 AI 引擎。启用阅读器高级支持、安装 **Weave Review** 并配置 API Key 后，可用选区菜单中的**阅读器 AI 快捷指令**（章节出题、选区解析 / 对照翻译、自定义指令）。亦可复制 / 导出章节，或用公开 API 配合其它 AI 插件。

#### 4. 摘录能否全平台同步？

**支持。** 数据在 Vault 内，随 Obsidian Sync / iCloud / 网盘库同步。优先同步 Vault，而非插件缓存。

#### 5. 是否支持导出笔记？

**支持。** 数据在库内可直接编辑。免费：导出当前章正文。高级支持：高级 Markdown 导出（高亮 + 批注脚注；摘录笔记）、打包迁移本书。

#### 6. 为何付费？订阅还是买断？

高级支持用于**持续开发**；基础阅读与摘录免费。采用**买断制**（见 [PREMIUM_TERMS.md](./PREMIUM_TERMS.md)），亦可购买 [系列激活码](https://obsidian-weave.xyz/#pricing)。

#### 7. 如何改字体、字号或背景？

默认跟随 Obsidian；可在排版设置中自定义正文字体与字号。背景随当前主题变化。

更多见官网：[常见问题](https://obsidian-weave.xyz/tutorials.html#reader-faq)。邮箱：tutaoyuan8@outlook.com。

---

### 许可证与作者

源码基于 [GPL-3.0-or-later](LICENSE) 发布。

- 作者：**Rabbit (zhuzhige)**
- GitHub：https://github.com/zhuzhige123
- 邮箱：tutaoyuan8@outlook.com

---

## English Documentation

**Weave Reader** embeds reading into Obsidian’s knowledge workflow: immerse yourself in multi-format ebooks inside your vault; excerpts and thoughts can go into Markdown, Canvas, Excalidraw, or the Weave memory system, with book anchors so notes and source text jump to each other. Typography can follow Obsidian; excerpt and bookshelf data live in your vault files—not locked inside a closed reading app.

> **QQ group**: 967974195 · **Tutorial videos**: [Bilibili](https://space.bilibili.com/33138636) · [Xiaohongshu](https://www.xiaohongshu.com/user/profile/5c9ad1ae000000001102ca65) · **Docs**: [Tutorials](https://obsidian-weave.xyz/#tutorials-reader) · **Email**: tutaoyuan8@outlook.com

![Weave Reader — Between pages, weave your network of ideas](./assets/readme/en-01-book-atmosphere.png)

![Weave Reader — From reading to thought records](./assets/readme/en-02-reading-to-thoughts.png)

![Weave Reader — Weave a network of ideas across texts](./assets/readme/en-03-thought-network.png)

![Weave Reader — Lightweight reading workspace](./assets/readme/en-04-reading-workspace.png)

![Weave Plugin Series — Review / Reader / Incremental Reading](./assets/readme/en-05-series-trinity.png)

### Overview

| Concept | Meaning |
|---------|---------|
| **Bookshelf** | Import, covers, progress, search/filter, reading status; main-area homepage |
| **Excerpt** | Highlights, thoughts, and notes saved into Markdown / Canvas / Excalidraw / decks with book anchors |
| **Trace** | Jump between the book passage and the note that holds the excerpt |

---

### Essential experience and Premium support

Daily reading, bookshelf, the **main-area homepage (Shelf / Notes)**, bookshelf playlists, multiple bookshelf views (detail cards / banner cards / covers-only), excerpts, **Canvas mind-map excerpts**, **book data page templates**, callout-block in-body echo, **two-way tracing**, **auto last-reading position**, and **Note Definitions** body compatibility are **free**. Premium unlocks homepage Stats, excerpt timelines, **Excalidraw mind-map excerpts**, focus timer, paragraph reading ruler, body vault wikilinks, Reader AI shortcuts, and other advanced tools.

| Category | Capability | Essential | Premium |
| --- | --- | :---: | :---: |
| **Platform** | All platforms (desktop / mobile) | ✅ | ✅ |
| | Multilingual UI (Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Russian, German, Spanish, French, Arabic; more languages planned) and in-app tutorial | ✅ | ✅ |
| **Formats & reading** | Read **EPUB / TXT / FB2 / FBZ / MOBI / AZW3 / CBZ** in the reader; catalog **PDF** on the bookshelf (opens with Obsidian’s native viewer) | ✅ | ✅ |
| | TOC jump, dual-page reading, single-page continuous scroll, and other modes | ✅ | ✅ |
| | Reading typography: follow Obsidian, custom body font and size, publisher styles | ✅ | ✅ |
| | Reading progress persistence, bookshelf progress; auto last-reading position (local cache, separate from the resume pin) | ✅ | ✅ |
| **Bookshelf** | My bookshelf: import, covers, progress, search/filter, reading status | ✅ | ✅ |
| | Main-area bookshelf homepage (Shelf / Notes) | ✅ | ✅ |
| | Homepage Stats tab (favorite book, profile, finished timeline, reading footprint, activity heatmap; **3-day trial from first use**) | 🔒 | ✅ |
| | Bookshelf multiple views (follow location / reading calendar / detail cards), excerpt stats | ✅ | ✅ |
| | Bookshelf playlists (including set as home) | ✅ | ✅ |
| | Banner-card view (horizontal covers with status and progress) | ✅ | ✅ |
| | Covers-only view (cover wall) | ✅ | ✅ |
| **Annotations & excerpts** | Five highlight colors, thoughts (`---div---`), excerpts, and callout-block in-body echo | ✅ | ✅ |
| | Underline / strikethrough / wavy underline styling | ✅ | ✅ |
| | Illustration marker stroke (watercolor fill + intensity; classic rectangles stay free; **3-day trial from first use**) | 🔒 | ✅ |
| | Auto excerpt (insert into notes / copy to clipboard) | ✅ | ✅ |
| | Screenshot excerpts (can continue across pages) | ✅ | ✅ |
| | Excerpt card list (filter, sort, jump to source) | ✅ | ✅ |
| | Excerpt timeline (**current book**, browse by day; **3-day trial from first use**) | 🔒 | ✅ |
| | Excerpt batch select, export, delete | ✅ | ✅ |
| | Two-way tracing (anchor jumps, notes ↔ book location display) | ✅ | ✅ |
| | Footnote hover preview | ✅ | ✅ |
| | Inline excerpt echo (color emoji + source link paints highlights in the body) | 🔒 | ✅ |
| | Library-wide excerpt timeline (cross-book daily review, jump to source) | 🔒 | ✅ |
| | Note Definitions compatibility (dotted body marks and click popovers; requires [Note Definitions](https://github.com/dominiclet/obsidian-note-definitions)) | ✅ | ✅ |
| | Body vault wikilinks (match vault note names / aliases in chapter text, highlight, and open on click) | 🔒 | ✅ |
| **Navigation** | Current-page bookmarks, bookmark folder, and bookmark list navigation | ✅ | ✅ |
| | Reading reference points (record / update / jump) | ✅ | ✅ |
| | Reading progress scale (dock / hairline, chapter nodes, resume pin; **3-day trial from first use**) | 🔒 | ✅ |
| | Chapter side highlight markers (**3-day trial from first use**) | 🔒 | ✅ |
| | TOC sidebar book map density bar | 🔒 | ✅ |
| | TOC chapter marks (important / question / mastered, etc.) | 🔒 | ✅ |
| | Reading plan (dated tasks for Weave Important Schedule) | 🔒 | ✅ |
| **Advanced reading** | Reading background glow | 🔒 | ✅ |
| | Paragraph reading ruler (in-layout focus) | 🔒 | ✅ |
| | Paragraph reading mode (extract-style; planned deprecation), immersive fullscreen | 🔒 | ✅ |
| | Remaining reading time estimate (chapter / book) | 🔒 | ✅ |
| | Vocabulary marking (in-text marks, double-click lookup, add to Weave vocabulary) | 🔒 | ✅ |
| | Pomodoro focus timer (accumulate real reading time; tomato stats in the reader) | 🔒 | ✅ |
| **Export & API** | Book data page templates (customize each book’s data-page layout) | ✅ | ✅ |
| | Excerpt export templates and built-in presets | ✅ | ✅ |
| | Export current chapter body to Markdown | ✅ | ✅ |
| | Canvas mind-map excerpts (per-book Canvas binding and automatic nodes; mutually exclusive with Excalidraw) | ✅ | ✅ |
| | Excalidraw mind-map excerpts (per-book drawing binding, automatic card nodes, in-body echo; requires [Obsidian Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin); **reclassified as a core feature after one year**) | 🔒 | ✅ |
| | Public API (current chapter / TOC section body, chapter or whole-book excerpt notes, etc.) | ✅ | ✅ |
| | Advanced Markdown export (chapter text with highlights + annotation footnotes; whole-book / chapter excerpt notes) | 🔒 | ✅ |
| | Pack book for migration (book copy + Markdown pack; Content / Attachments) | 🔒 | ✅ |
| **Reader AI** | Reader AI shortcuts (selection menu → Weave AI: chapter quiz, selection explain / translate, custom prompts; requires Weave Review AI) | 🔒 | ✅ |
| **Not planned** (optimal trade-off of product philosophy, practical value, and collaborative design) | Built-in AI in the plugin | Note: use Reader AI shortcuts with Weave Review, or the public API with other AI plugins | ❌ |
| | Listen / read aloud | Note: conflicts with the read → excerpt → note philosophy; use system selection TTS (e.g. Doubao), export the chapter as Markdown, or have another plugin read via the public API | ❌ |
| | Auto-updating bookshelf progress from source-link jumps | Note: tracing jumps often mis-update shelf progress; keep shelf progress manual/bookmark-style. Separate auto last-reading position already restores where you left off after switching books | ❌ |
| | Heavier analytics dashboards | Note: Premium homepage Stats already cover common reviews; no dashboard pile-on—build richer metrics with Dataview when needed | ❌ |
| | PDF reading & excerpting | Note: the bookshelf can import PDFs and open them with Obsidian; leave body reading/excerpting to Obsidian or a dedicated plugin such as [Pdf++](https://github.com/RyotaUshio/obsidian-pdf-plus) | ❌ |

> Legend: ✅ included · 🔒 requires Premium support · ❌ not planned  
> Rows marked **3-day trial from first use** under 🔒 can be tried without Premium activation; the clock starts on first real use.

- **Enable Premium support**: Reader standalone activation code in reader settings; if an activated **Weave Review** is installed, authorization can be inherited. Reader Premium is also included in the [Weave series activation code](https://obsidian-weave.xyz/#pricing). Terms: [PREMIUM_TERMS.md](./PREMIUM_TERMS.md).
- **Card making / incremental reading**: do not consume a separate reader Premium license, but require Weave Review where applicable.
- **Reader AI shortcuts**: require Reader Premium (or an inherited Weave Review license), plus Weave Review with your own API key; entry is in the reader, while Weave AI chat remains Premium on the Review side.
- **Excalidraw mind-map excerpts**: require [Obsidian Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) installed and enabled; currently Premium, **reclassified as a core feature after one year**. **Canvas mind-map excerpts remain free**; only one of Canvas or Excalidraw is active at a time.

### Weave family

Exactly three Weave plugins, composing **read → capture → schedule → review**:

| Plugin | Responsibility |
|--------|----------------|
| **Weave Reader** (this plugin) | In-vault multi-format reading, excerpts, book anchors |
| **Weave Review** | Memory decks, card-making, FSRS review, exams |
| **Weave Incremental Reading** | Reading points, topics, calendar scheduling, resume |

| Need… | Install |
|-------|---------|
| Library reading & excerpts only | This plugin |
| Cards and spaced review | This plugin + Weave Review |
| Reading queue / calendar | Weave Incremental Reading (+ this plugin for EPUB chapter resume) |
| Full loop | All three |

See: [Weave integration](https://obsidian-weave.xyz/tutorials.html#reader-weave-integration).

---

### Installation

#### Option 1: Community plugins (recommended)

1. Open **Settings → Community plugins → Browse**
2. Search for **Weave Reader**, install, and enable

#### Option 2: Manual installation

1. Download a [GitHub release](https://github.com/zhuzhige123/obsidian-weave-reader/releases) matching `manifest.json`:
   - `main.js`
   - `manifest.json`
   - `styles.css`
2. Copy into `.obsidian/plugins/weave-epub-reader/`
3. Restart Obsidian and enable **Weave Reader**

| Item | Requirement |
|------|-------------|
| Obsidian | **≥ 1.8.7** |
| Platforms | Desktop and mobile |

---

### Quick start

1. Enable the plugin, open the **bookshelf**, then import or open a book from your vault.
2. Create or open a Markdown file and place the cursor where excerpts should go; turn on **Auto excerpt**. Select text to create highlights, excerpts, or bookmarks.
3. Click a highlight in the book to jump to its source note; in the Markdown / Canvas / Excalidraw that holds the excerpt, click the book icon (or the card’s source link) to return to the passage.
4. Reader menu → **Help** → **Tutorial** for the in-app guide.

More detail: [Intro tutorials](https://obsidian-weave.xyz/tutorials.html#reader-welcome).

---

### Data and privacy

**Good to sync (in the vault)**: book files, Markdown excerpts, Canvas, Excalidraw drawings, Weave Review deck data, and the default `Weave Reader/` folder (book data pages, covers, export templates); also sync residual `.weave-epub-reader/library-state.json` if present.

**Usually local (plugin folder)**: reader cache, indexes, Canvas / Excalidraw bindings, reference reading points, and auto last-reading positions. Prefer syncing vault content across devices.

- Reading, rendering, excerpting, and backlinks are **local by default**; vault content is not uploaded proactively.
- **Premium activation** may contact the license service. See [PRIVACY.md](./PRIVACY.md).
- AI via **Weave Review** uses third-party services you configure; **the reader itself does not provide AI**.

See: [Settings & sync](https://obsidian-weave.xyz/tutorials.html#reader-settings-sync).

---

### FAQ

#### 1. How do I capture reading excerpts correctly?

Excerpts must be stored in Markdown, Canvas, Excalidraw, or Weave deck files you choose. The reader aggregates those source links and renders highlights in the book. Selections that are not saved this way only flash briefly. Canvas mind-map excerpts are free; Excalidraw mind-map excerpts require the Excalidraw plugin and Premium (reclassified as a core feature after one year).

#### 2. Do I need Weave Review?

**No.** You can read, manage the bookshelf, and capture excerpts with in-body rendering alone. Installing **Weave Review** adds spaced-repetition cards, incremental-reading calendar hooks, **Reader AI shortcuts**, and license inheritance.

#### 3. Does the reader integrate AI?

No built-in AI engine. With Reader Premium enabled, **Weave Review** installed, and a configured API key, use **Reader AI shortcuts** from the selection menu (chapter quiz, selection explain / translate, custom prompts). You can also copy/export chapters or use the public API with other AI plugins.

#### 4. Can excerpts sync across platforms?

**Yes**—they live in vault files and follow Obsidian Sync / iCloud / cloud-synced vaults. Prefer syncing vault content, not plugin-folder cache.

#### 5. Can I export my notes?

**Yes.** Data stays in your vault. Free: export the current chapter body. Premium: advanced Markdown export (highlights + annotation footnotes; excerpt notes), and pack book for migration.

#### 6. Why is Premium paid? Subscription or buy-once?

Premium **funds ongoing development**. Essential reading/excerpt flow is free. Premium is **buy-once** (see [PREMIUM_TERMS.md](./PREMIUM_TERMS.md)), also available via the [series code](https://obsidian-weave.xyz/#pricing).

#### 7. How do I change font, size, or background?

Typography defaults to Obsidian; enable custom body font/size in the reader menu. Background follows the active Obsidian theme.

More: [FAQ](https://obsidian-weave.xyz/tutorials.html#reader-faq). Email: tutaoyuan8@outlook.com.

---

### License and author

Source code is released under [GPL-3.0-or-later](LICENSE).

- Author: **Rabbit (zhuzhige)**
- GitHub: https://github.com/zhuzhige123
- Email: tutaoyuan8@outlook.com
