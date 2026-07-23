# Roadmap

**Language / 語言 / 语言:** [English](#english) · [繁體中文](#繁體中文) · [简体中文](#简体中文)

---

## English

This is the public-facing summary. Nothing here is a promise of a ship date — it reflects current intent and may shift. See the [CHANGELOG](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/CHANGELOG.md) for full technical detail on every release, or the [Releases page](https://github.com/SpaceSquare640/Multimedia_Downloader/releases) for downloads.

### Shipped

- **v4.2.2** — Confirm-before-clear for the Run Log, a language icon in the header, and a CI test/lint gate that now runs on every push to `main`.
- **v4.2.1** — Fixed the language dropdown showing raw codes (`en`/`zh_tw`/`zh_cn`) instead of names ([#4](https://github.com/SpaceSquare640/Multimedia_Downloader/issues/4)).
- **v4.2.0** — Added an in-app **User Manual** panel (book icon in the header), available in all three languages.
- **v4.1.1** — Fixed the desktop app freezing / showing "Not Responding" during long downloads, conversions, or AI planning.
- **v4.1.0** — Added a real, deployable **web version** (Flask + Server-Sent Events, driving the same engine as the desktop app) and **Android support via Termux** (CLI or web UI). Fixed the v4.0.0 AI Assistant runtime error (two OpenRouter model slugs had been delisted upstream; swapped for current free models).
- **v4.0.0** — Initial V4 release: Tauri + Svelte desktop app with an AI Assistant.

### v5.0 (later)

- Native iOS/iPadOS/Android apps, complementing (not replacing) the web version.

### Not currently planned

- Merging the V3.0 and V4.x codebases — they're intentionally separate (see [Architecture](Architecture#branches-and-releases)).

---

## 繁體中文

這是對外公開的摘要版本。這裡的內容不是發布日期的承諾——僅反映目前的規劃方向，可能會調整。完整技術細節見 [CHANGELOG](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/CHANGELOG.md)，下載請至 [Releases 頁面](https://github.com/SpaceSquare640/Multimedia_Downloader/releases)。

### 已推出

- **v4.2.2** — 運行日誌的「清空」加了二次確認、頁首語言選單加了圖示，並新增了一個每次 push 到 `main` 都會跑的 CI 測試/檢查關卡。
- **v4.2.1** — 修復語言下拉選單顯示原始代碼（`en`/`zh_tw`/`zh_cn`）而非名稱的問題（[#4](https://github.com/SpaceSquare640/Multimedia_Downloader/issues/4)）。
- **v4.2.0** — 新增 App 內建的**使用手冊**面板（頁首書本圖示），支援三語。
- **v4.1.1** — 修復桌面版在長時間下載、轉換或 AI 規劃時容易凍結／顯示「沒有回應」的問題。
- **v4.1.0** — 新增正式可部署的**網頁版**（Flask + Server-Sent Events，驅動與桌面版相同的引擎）與**透過 Termux 的 Android 支援**（CLI 或 Web 版）。修復 v4.0.0 的 AI 助手運行時錯誤（兩個 OpenRouter 模型 slug 被上游下架，已換成現行免費模型）。
- **v4.0.0** — V4 初版：Tauri + Svelte 桌面 App，含 AI 助手。

### v5.0（更之後）

- 原生 iOS/iPadOS/Android App，作為網頁版的補充（而非取代）。

### 目前沒有計畫

- 合併 V3.0 與 V4.x 的程式碼——兩者刻意分開維護（見 [Architecture](Architecture#分支與發布)）。

---

## 简体中文

这是对外公开的摘要版本。这里的内容不是发布日期的承诺——仅反映目前的规划方向，可能会调整。完整技术细节见 [CHANGELOG](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/CHANGELOG.md)，下载请至 [Releases 页面](https://github.com/SpaceSquare640/Multimedia_Downloader/releases)。

### 已发布

- **v4.2.2** — 运行日志的「清空」加了二次确认、页首语言选单加了图标，并新增了一个每次 push 到 `main` 都会运行的 CI 测试/检查关卡。
- **v4.2.1** — 修复语言下拉菜单显示原始代码（`en`/`zh_tw`/`zh_cn`）而非名称的问题（[#4](https://github.com/SpaceSquare640/Multimedia_Downloader/issues/4)）。
- **v4.2.0** — 新增 App 内置的**使用手册**面板（页首书本图标），支持三语。
- **v4.1.1** — 修复桌面版在长时间下载、转换或 AI 规划时容易冻结／显示「未响应」的问题。
- **v4.1.0** — 新增正式可部署的**网页版**（Flask + Server-Sent Events，驱动与桌面版相同的引擎）与**通过 Termux 的 Android 支持**（CLI 或 Web 版）。修复 v4.0.0 的 AI 助手运行时错误（两个 OpenRouter 模型 slug 被上游下架，已换成现行免费模型）。
- **v4.0.0** — V4 初版：Tauri + Svelte 桌面 App，含 AI 助手。

### v5.0（更之后）

- 原生 iOS/iPadOS/Android App，作为网页版的补充（而非取代）。

### 目前没有计划

- 合并 V3.0 与 V4.x 的代码——两者刻意分开维护（见 [Architecture](Architecture#分支与发布)）。
