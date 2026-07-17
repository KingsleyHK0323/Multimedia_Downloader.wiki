# Roadmap

**Language / 語言 / 语言:** [English](#english) · [繁體中文](#繁體中文) · [简体中文](#简体中文)

---

## English

This is the public-facing summary. Nothing here is a promise of a ship date — it reflects current intent and may shift.

### v4.1 (current) — shipped

- ✅ **AI Assistant fixed** — the runtime error was caused by two OpenRouter model slugs being delisted upstream; they were swapped for current free models. The AI Assistant works on the packaged build again.
- ✅ **Real deployable web version** — a Flask + Server-Sent-Events backend (`web_app.py`) now runs the *same* UI as a standalone web app driving the real engine (real yt-dlp / ffmpeg, not the browser mock). It reuses the desktop's command/event protocol — only the transport changes. Also gives phone-browser access ahead of native mobile apps. See [Run as a web app](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/Version-4/README.md) in the README.

### v5.0 (later)

- Native iOS/iPadOS/Android apps, complementing (not replacing) the v4.1 web app.

### Not currently planned

- Merging the V3.0 and V4.0 codebases — they're intentionally separate (see [Architecture](Architecture#why-no-main-branch)).

---

## 繁體中文

這是對外公開的摘要版本。這裡的內容不是發布日期的承諾——僅反映目前的規劃方向，可能會調整。

### v4.1（目前版本）— 已推出

- ✅ **AI 助手已修復**——運行時錯誤的原因是兩個 OpenRouter 模型 slug 被上游下架，已換成現行免費模型。AI 助手在打包版上恢復正常。
- ✅ **正式可部署的網頁版**——Flask + Server-Sent-Events 後端（`web_app.py`）現在能以獨立網頁版執行**同一套** UI，驅動真正的引擎（真 yt-dlp / ffmpeg，非瀏覽器模擬）。它重用桌面版的指令/事件協定，只換傳輸層。也順帶讓手機瀏覽器可用，先於原生手機 App。見 README 的[以網頁版執行](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/Version-4/README.md)。

### v5.0（更之後）

- 原生 iOS/iPadOS/Android App，作為 v4.1 網頁版的補充（而非取代）。

### 目前沒有計畫

- 合併 V3.0 與 V4.0 的程式碼——兩者刻意分開維護（見 [Architecture](Architecture#為什麼沒有-main-branch)）。

---

## 简体中文

这是对外公开的摘要版本。这里的内容不是发布日期的承诺——仅反映目前的规划方向，可能会调整。

### v4.1（当前版本）— 已推出

- ✅ **AI 助手已修复**——运行时错误的原因是两个 OpenRouter 模型 slug 被上游下架，已换成现行免费模型。AI 助手在打包版上恢复正常。
- ✅ **正式可部署的网页版**——Flask + Server-Sent-Events 后端（`web_app.py`）现在能以独立网页版运行**同一套** UI，驱动真正的引擎（真 yt-dlp / ffmpeg，非浏览器模拟）。它复用桌面版的指令/事件协议，只换传输层。也顺带让手机浏览器可用，先于原生手机 App。见 README 的[以网页版运行](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/Version-4/README.md)。

### v5.0（更之后）

- 原生 iOS/iPadOS/Android App，作为 v4.1 网页版的补充（而非取代）。

### 目前没有计划

- 合并 V3.0 与 V4.0 的代码——两者刻意分开维护（见 [Architecture](Architecture#为什么没有-main-分支)）。
