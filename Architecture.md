# Architecture

**Language / 語言 / 语言:** [English](#english) · [繁體中文](#繁體中文) · [简体中文](#简体中文)

---

## English

### Stack overview

```mermaid
flowchart TB
    subgraph Desktop["Desktop app (Tauri v2, Rust shell)"]
        UI["Frontend<br/>Svelte 5 + TypeScript + Tailwind v4"]
        Rust["Rust IPC layer<br/>(main.rs)"]
    end
    Engine["Python engine sidecar<br/>engine_sidecar.py"]
    YTDLP["yt-dlp"]
    FFMPEG["ffmpeg (bundled, GPLv3)"]
    AI["AI Orchestrator<br/>(OpenRouter, multi-model)"]

    UI -- "Tauri commands" --> Rust
    Rust -- "spawns per operation<br/>stdio newline-JSON" --> Engine
    Engine --> YTDLP
    Engine --> FFMPEG
    UI -. "optional, user-confirmed" .-> AI
    AI -- "plan --> execute via" --> Rust
```

- **Frontend**: Svelte 5 + TypeScript + Tailwind CSS v4. Talks to the backend only through a small `api.ts` abstraction — a `TauriApi` implementation (real IPC) and a `MockApi` implementation (browser fallback with fake data, used when there's no Tauri host — e.g. during frontend-only dev).
- **Rust shell (Tauri v2)**: owns the window, native menus, and file dialogs; exposes a handful of `#[tauri::command]` functions the frontend calls. It does not implement any download/convert logic itself — it spawns the Python engine as a subprocess per operation and pipes JSON messages over stdio. Every command that does real work runs as `async fn` wrapped in `tauri::async_runtime::spawn_blocking`, so a long-running download, conversion, or AI-planning call never blocks the window's main thread (an earlier version blocked it, causing the OS to report the app as "Not Responding" — fixed in v4.1.1).
- **Python engine sidecar**: a single well-defined newline-delimited JSON-RPC protocol. One process is spawned per operation (a download, a batch convert, etc.) rather than one long-lived daemon — simpler lifecycle, no persistent state to corrupt, and a crash only kills one operation instead of the whole engine.
- **yt-dlp**: does the actual site-specific extraction/downloading.
- **ffmpeg**: bundled alongside the packaged app for format conversion and remuxing; invoked as a subprocess, not linked into the binary — see [FAQ](FAQ#licensing) for why that matters for licensing.
- **AI Orchestrator** (optional, off by default until you add an API key): a small pipeline of separate OpenRouter models — PLANNER drafts a plan, EXECUTOR turns it into concrete engine calls, a deterministic (non-AI) safety guard checks the calls against an allowlist, CHECKER reviews the result, and only after **you click Confirm** does anything touch the filesystem. A SUMMARIZER explains what happened afterward. No step in this pipeline can execute a file operation before your explicit confirmation.
- **Alternate frontends** (`web_app.py`, `cli.py`, `tui/`, added v4.1.0/v4.1.0/v4.3.0 respectively): none of them talk to yt-dlp/ffmpeg directly — all three drive the exact same `engine/` package as the desktop app. `tui/` (interactive terminal UI, built with [Textual](https://textual.textualize.io)) runs downloads/conversions on a background worker thread and marshals every UI update back through `call_from_thread`, mirroring the Rust shell's own async/`spawn_blocking` pattern above.

### Branches and releases

Development happens on a single `main` branch. Each release is a git tag (`v3.0.0`, `v4.0.0`, `v4.1.0`, …) with a matching [GitHub Release](https://github.com/SpaceSquare640/Multimedia_Downloader/releases) that carries the installers. V3 (pure Python: tkinter GUI + Flask web app) and V4 (Tauri + Svelte + Python sidecar) are very different architectures; the older generation stays available through its tag rather than a live branch — to get a specific version's source, check out its tag, e.g. `git checkout v3.0.0`.

Repo documentation (`README.md`, `CHANGELOG.md`, GitHub Release descriptions) is English-only starting from v4.2.3; this wiki and the app's own UI stay available in English, 繁體中文, and 简体中文.

### i18n

All user-facing strings live in `locales/{en,zh_tw,zh_cn}.json` (184 keys each) and are loaded by both the Python engine (for log/error messages) and the Svelte frontend, with a fallback chain: requested language → English → raw key (so a missing translation never crashes the UI, it just shows the key).

### Packaging

`packaging/engine_sidecar.spec` builds the Python engine with PyInstaller in **onedir** mode (not onefile) — onefile's self-extracting startup cost is paid on every spawn, which matters here since a fresh sidecar process starts per operation. Official builds are produced by `.github/workflows/release.yml`: PyInstaller → stage a static ffmpeg per OS → `tauri build`, producing installers for Windows (NSIS `.exe` / MSI), macOS (`.dmg`), and Linux (`.deb` / `.rpm` / `.AppImage`), all with the engine and ffmpeg bundled inside (no separate install steps for the end user). Pushing a `vX.Y.Z` tag triggers the whole pipeline automatically.

A separate workflow, `.github/workflows/ci.yml`, runs the Python test suite, `svelte-check`, and `cargo check`/`clippy` on every push/PR to `main` — independent of the release pipeline, so a regression is caught before it can reach a tagged release.

---

## 繁體中文

### 技術架構

```mermaid
flowchart TB
    subgraph Desktop["桌面 App（Tauri v2，Rust 外殼）"]
        UI["前端<br/>Svelte 5 + TypeScript + Tailwind v4"]
        Rust["Rust IPC 層<br/>(main.rs)"]
    end
    Engine["Python 引擎 sidecar<br/>engine_sidecar.py"]
    YTDLP["yt-dlp"]
    FFMPEG["ffmpeg（內建，GPLv3）"]
    AI["AI 協調器<br/>(OpenRouter，多模型)"]

    UI -- "Tauri commands" --> Rust
    Rust -- "每次操作各自產生<br/>stdio 換行 JSON" --> Engine
    Engine --> YTDLP
    Engine --> FFMPEG
    UI -. "選用，需使用者確認" .-> AI
    AI -- "產生計畫 --> 透過此執行" --> Rust
```

- **前端**：Svelte 5 + TypeScript + Tailwind CSS v4。僅透過小型 `api.ts` 抽象層與後端溝通——`TauriApi`（真正 IPC）與 `MockApi`（無 Tauri 主機時的瀏覽器備援，用假資料，例如純前端開發時）。
- **Rust 外殼（Tauri v2）**：負責視窗、原生選單、檔案對話框；提供少量 `#[tauri::command]` 函式給前端呼叫。本身不實作任何下載/轉換邏輯——每次操作都會產生一個 Python 引擎子行程，透過 stdio 傳遞 JSON 訊息。真正做事的指令都是 `async fn`，包在 `tauri::async_runtime::spawn_blocking` 裡執行，所以長時間的下載、轉換或 AI 規劃呼叫都不會卡住視窗的主執行緒（舊版本會卡住，導致作業系統顯示「沒有回應」——已在 v4.1.1 修復）。
- **Python 引擎 sidecar**：單一明確定義的換行分隔 JSON-RPC 協定。每次操作（一次下載、一次批次轉換等）都產生一個新行程，而非單一長駐 daemon——生命週期較簡單、沒有需要擔心的持久狀態，且一次當機只影響一個操作，不會拖垮整個引擎。
- **yt-dlp**：實際負責各網站的特定擷取/下載邏輯。
- **ffmpeg**：與封裝好的 app 一起內建，用於格式轉換與重新封裝；以子行程方式呼叫，並未連結進執行檔本身——授權相關原因見 [FAQ](FAQ#licensing-授權)。
- **AI 協調器**（選用，預設關閉，需自行加入 API Key）：由多個獨立 OpenRouter 模型組成的小型流水線——PLANNER 起草計畫、EXECUTOR 轉成具體引擎呼叫、一個確定性（非 AI）安全守門機制依白名單檢查呼叫內容、CHECKER 審查結果，**唯有你按下「確認」後**才會真正動到檔案系統。事後由 SUMMARIZER 說明發生了什麼。此流水線中沒有任何一步能在你明確確認前執行檔案操作。
- **其他前端**（`web_app.py`、`cli.py`、`tui/`，分別於 v4.1.0／v4.1.0／v4.3.0 加入）：三者都不會直接呼叫 yt-dlp/ffmpeg——全部驅動跟桌面版完全相同的 `engine/` 模組。`tui/`（互動式終端介面，用 [Textual](https://textual.textualize.io) 建置）在背景執行緒跑下載/轉換，並透過 `call_from_thread` 把每次畫面更新送回主執行緒，呼應上面 Rust 外殼自己的 async/`spawn_blocking` 模式。

### 分支與發布

開發都在單一 `main` branch 上進行。每個發布版本是一個 git tag（`v3.0.0`、`v4.0.0`、`v4.1.0`……），並對應一個附上安裝檔的 [GitHub Release](https://github.com/SpaceSquare640/Multimedia_Downloader/releases)。V3（純 Python：tkinter GUI + Flask 網頁版）與 V4（Tauri + Svelte + Python sidecar）架構差異很大；舊世代透過它的 tag 保存，而非保留一條活的 branch——要取得某個版本的原始碼，checkout 對應的 tag 即可，例如 `git checkout v3.0.0`。

Repo 文件（`README.md`、`CHANGELOG.md`、GitHub Release 說明）從 v4.2.3 起改為僅英文；這個 wiki 與 App 本身的介面仍維持英文、繁體中文、简体中文三語。

### 多語系

所有面向使用者的字串都放在 `locales/{en,zh_tw,zh_cn}.json`（各 184 個 key），由 Python 引擎（日誌/錯誤訊息）與 Svelte 前端共同載入，並有備援鏈：請求語言 → 英文 → 原始 key（缺少翻譯時不會讓 UI 當掉，只會顯示 key 本身）。

### 封裝

`packaging/engine_sidecar.spec` 以 PyInstaller **onedir** 模式（非 onefile）建置 Python 引擎——onefile 每次啟動都要付出自解壓縮的成本，而這裡每次操作都會啟動一個新的 sidecar 行程，因此格外在意這點。正式安裝檔由 `.github/workflows/release.yml` 產出：PyInstaller → 依平台準備靜態 ffmpeg → `tauri build`，產出 Windows（NSIS `.exe` / MSI）、macOS（`.dmg`）、Linux（`.deb` / `.rpm` / `.AppImage`）安裝檔，皆已內建引擎與 ffmpeg（終端使用者不需要另外安裝任何東西）。推送 `vX.Y.Z` tag 即會自動觸發整條流程。

另有獨立的 `.github/workflows/ci.yml`，會在每次 push/PR 到 `main` 時跑 Python 測試套件、`svelte-check`、`cargo check`／`clippy`——跟發布流程分開，讓問題在進到正式發布前就先被攔下來。

---

## 简体中文

### 技术架构

```mermaid
flowchart TB
    subgraph Desktop["桌面 App（Tauri v2，Rust 外壳）"]
        UI["前端<br/>Svelte 5 + TypeScript + Tailwind v4"]
        Rust["Rust IPC 层<br/>(main.rs)"]
    end
    Engine["Python 引擎 sidecar<br/>engine_sidecar.py"]
    YTDLP["yt-dlp"]
    FFMPEG["ffmpeg（内置，GPLv3）"]
    AI["AI 协调器<br/>(OpenRouter，多模型)"]

    UI -- "Tauri commands" --> Rust
    Rust -- "每次操作各自生成<br/>stdio 换行 JSON" --> Engine
    Engine --> YTDLP
    Engine --> FFMPEG
    UI -. "可选，需用户确认" .-> AI
    AI -- "生成计划 --> 通过此执行" --> Rust
```

- **前端**：Svelte 5 + TypeScript + Tailwind CSS v4。仅通过小型 `api.ts` 抽象层与后端通信——`TauriApi`（真正 IPC）与 `MockApi`（无 Tauri 主机时的浏览器备用方案，用假数据，例如纯前端开发时）。
- **Rust 外壳（Tauri v2）**：负责窗口、原生菜单、文件对话框；提供少量 `#[tauri::command]` 函数给前端调用。本身不实现任何下载/转换逻辑——每次操作都会生成一个 Python 引擎子进程，通过 stdio 传递 JSON 消息。真正做事的指令都是 `async fn`，包在 `tauri::async_runtime::spawn_blocking` 里执行，所以长时间的下载、转换或 AI 规划调用都不会卡住窗口的主线程（旧版本会卡住，导致操作系统显示「未响应」——已在 v4.1.1 修复）。
- **Python 引擎 sidecar**：单一明确定义的换行分隔 JSON-RPC 协议。每次操作（一次下载、一次批量转换等）都生成一个新进程，而非单一长驻 daemon——生命周期更简单、没有需要担心的持久状态，且一次崩溃只影响一个操作，不会拖垮整个引擎。
- **yt-dlp**：实际负责各网站的特定提取/下载逻辑。
- **ffmpeg**：与打包好的 app 一起内置，用于格式转换与重新封装；以子进程方式调用，并未链接进可执行文件本身——许可证相关原因见 [FAQ](FAQ#licensing-许可证)。
- **AI 协调器**（可选，默认关闭，需自行添加 API Key）：由多个独立 OpenRouter 模型组成的小型流水线——PLANNER 起草计划、EXECUTOR 转成具体引擎调用、一个确定性（非 AI）安全守门机制依白名单检查调用内容、CHECKER 审查结果，**只有你点击「确认」后**才会真正动到文件系统。事后由 SUMMARIZER 说明发生了什么。此流水线中没有任何一步能在你明确确认前执行文件操作。
- **其他前端**（`web_app.py`、`cli.py`、`tui/`，分别于 v4.1.0／v4.1.0／v4.3.0 加入）：三者都不会直接调用 yt-dlp/ffmpeg——全部驱动跟桌面版完全相同的 `engine/` 模块。`tui/`（交互式终端界面，用 [Textual](https://textual.textualize.io) 构建）在后台线程运行下载/转换，并通过 `call_from_thread` 把每次界面更新送回主线程，呼应上面 Rust 外壳自己的 async/`spawn_blocking` 模式。

### 分支与发布

开发都在单一 `main` 分支上进行。每个发布版本是一个 git tag（`v3.0.0`、`v4.0.0`、`v4.1.0`……），并对应一个附上安装包的 [GitHub Release](https://github.com/SpaceSquare640/Multimedia_Downloader/releases)。V3（纯 Python：tkinter GUI + Flask 网页版）与 V4（Tauri + Svelte + Python sidecar）架构差异很大；旧世代通过它的 tag 保存，而非保留一条活的分支——要获取某个版本的源代码，checkout 对应的 tag 即可，例如 `git checkout v3.0.0`。

Repo 文档（`README.md`、`CHANGELOG.md`、GitHub Release 说明）从 v4.2.3 起改为仅英文；这个 wiki 与 App 本身的界面仍维持英文、繁體中文、简体中文三语。

### 多语言

所有面向用户的字符串都放在 `locales/{en,zh_tw,zh_cn}.json`（各 184 个 key），由 Python 引擎（日志/错误消息）与 Svelte 前端共同加载，并有回退链：请求语言 → 英文 → 原始 key（缺少翻译时不会让 UI 崩溃，只会显示 key 本身）。

### 打包

`packaging/engine_sidecar.spec` 以 PyInstaller **onedir** 模式（非 onefile）构建 Python 引擎——onefile 每次启动都要付出自解压的成本，而这里每次操作都会启动一个新的 sidecar 进程，因此格外在意这点。正式安装包由 `.github/workflows/release.yml` 产出：PyInstaller → 按平台准备静态 ffmpeg → `tauri build`，产出 Windows（NSIS `.exe` / MSI）、macOS（`.dmg`）、Linux（`.deb` / `.rpm` / `.AppImage`）安装包，均已内置引擎与 ffmpeg（终端用户不需要另外安装任何东西）。推送 `vX.Y.Z` tag 即会自动触发整条流程。

另有独立的 `.github/workflows/ci.yml`，会在每次 push/PR 到 `main` 时运行 Python 测试套件、`svelte-check`、`cargo check`／`clippy`——与发布流程分开，让问题在进入正式发布前就先被拦下来。
