# User Manual

**Language / 語言 / 语言:** [English](#english) · [繁體中文](#繁體中文) · [简体中文](#简体中文)

---

## English

A full feature-by-feature walkthrough. For install steps, see the [Installation Guide](Installation-Guide); for a quick in-app reference, click the book icon in the desktop app's header. This page goes deeper than either.

### Downloading video & audio

1. Open the **Video Download** or **Music Download** tab (desktop/web) — or the **Download** tab in the [terminal UI](#terminal-ui-tui).
2. Paste one or more URLs, one per line. Batches run sequentially; each item's progress and status show live.
3. Pick a **format** (container for video, codec for audio) and, for video, a **quality** preset.
4. Choose a **save location**. Leave it blank in the web version to use the server-side default download folder.
5. Click **Start Download**. Click **Stop** at any time — the current item finishes, then the batch halts.

Supports 500+ sites via [yt-dlp](https://github.com/yt-dlp/yt-dlp): YouTube, Facebook, Instagram, TikTok, BiliBili, Twitter, SoundCloud, Twitch, Vimeo, and more — anything yt-dlp itself supports.

### Converting files

1. Open the **Convert** tab.
2. Add one or more local files (desktop: drag-and-drop or the file picker; web/TUI: paste path(s), one per line).
3. Choose the **target format**.
4. Choose a **save location**.
5. Click **Start Convert**.

Conversion runs on ffmpeg. The desktop and web builds bundle it — nothing to install. The CLI and terminal UI expect `ffmpeg` on your `PATH` (or point at a specific binary via `cli.py convert --ffmpeg <path>` / the TUI's Advanced (ffmpeg) field).

### Cookie-gated platforms

Some platforms (Douyin, private TikTok/Instagram, and similar) require an authenticated session to download from:

- **Browser-direct (easiest)** — pick the browser you're currently logged into from the dropdown. yt-dlp reads that browser's cookies for you; no export step needed. Close the browser first if the read fails (some browsers lock their cookie database while running).
- **Manual cookies.txt** — export a Netscape-format `cookies.txt` with a browser extension (*Get cookies.txt LOCALLY* for Chrome/Edge/Brave, *cookies.txt* for Firefox) and point the app at the file. This takes priority over the browser picker if both are set.

If a download still fails with an age-gate or login-required error after trying both, the cookies may have expired — log into the site again and re-export/re-select.

### Run Log

- **Search** filters visible lines by substring; **level** filters by info/ok/warn/err.
- **Auto-scroll** keeps the view pinned to the newest line; toggle it off to read back through history without fighting the scroll.
- **Export** saves everything currently logged (not just the filtered view) to a timestamped `.txt` file.
- **Clear** now asks for confirmation first (since v4.2.2) — export first if you might need the history later, since clearing can't be undone.

### AI Assistant (desktop & web only — not in the CLI or terminal UI)

1. Click **✨ AI Assistant** (or press `Ctrl`/`Cmd`+`K`).
2. First time only: open **Settings** and paste your own [OpenRouter](https://openrouter.ai/keys) API key — free tier is enough. It's stored only in this browser/device's local storage, never bundled, never sent anywhere but OpenRouter.
3. Describe a task in plain language — e.g. *"Download https://youtube.com/watch?v=... as mp4"* or *"Convert every .mov in D:\videos to mp4"*.
4. Review the generated plan. **Nothing runs yet.**
5. Click **Confirm** to execute, **Regenerate** for a different plan, or **Cancel**.

Under the hood: a **planner** model drafts the plan, an **executor** model turns it into concrete engine calls, a deterministic (non-AI) **safety guard** checks every call against an allowlist before it can run, a **checker** model reviews the result, and a **summarizer** explains what happened afterward — but no step in this pipeline can touch your filesystem before you explicitly click Confirm.

### Language & appearance

Desktop/web: switch languages from the header dropdown (English / 繁體中文 / 简体中文) — takes effect immediately, no restart. Click the sun/moon icon to cycle Light → Dark → System theme.

Terminal UI: language is set once at launch via `--lang` (see below) rather than switchable mid-session; press `d` to toggle light/dark.

### Terminal UI (TUI)

Added in **v4.3.0** — a full interactive terminal interface (built with [Textual](https://textual.textualize.io)), for keyboard-driven use or working over SSH:

```bash
pip install -r requirements-tui.txt   # yt-dlp + textual (ffmpeg must be on PATH)
python -m tui                         # or: python -m tui --lang zh_tw / zh_cn
```

- Three tabs: **Download**, **Convert**, **Log** — the same functionality as their desktop counterparts, described above (no AI Assistant tab — see the CLI comparison below).
- `d` toggles light/dark, `q` quits.
- Download supports both the browser cookie picker and a manual cookies.txt path, same as desktop.
- The Log tab's Clear button asks for confirmation, same as desktop (v4.2.2's fix applies here too).

### Command-line (non-interactive)

For scripting or one-shot invocations, [`cli.py`](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/cli.py) wraps the same engine with plain arguments — no interface to navigate at all:

```bash
python cli.py download "https://youtu.be/XXXX" -o ~/downloads -f mp4 -q 720p
python cli.py download URL1 URL2 --audio --audio-format mp3
python cli.py convert clip.mkv movie.mov -o ~/out -f mp4
python cli.py formats
```

Runs anywhere Python + ffmpeg do, including [Termux](#android-termux) on Android.

### Web version

The same UI can run as a standalone web app (`web_app.py`, Flask + Server-Sent Events) driving the real engine — see [Run as a web app](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/README.md#run-as-a-web-app-v41) in the README. It's single-user (one operation at a time); downloaded/converted files land in a server-side folder retrievable via a `/files/<name>` link.

### Android (Termux)

The desktop app itself can't run on Android, but the Python engine can, via [Termux](https://termux.dev) — as the CLI above or the web UI in your phone's browser. Full guide: [termux/README.md](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/termux/README.md).

### Troubleshooting

- **"ffmpeg not found"** — desktop/web bundle it, so this shouldn't happen there; on the CLI/TUI, install ffmpeg and make sure it's on `PATH` (or pass an explicit path).
- **Download fails immediately with an age-gate or "sign in" error** — see [Cookie-gated platforms](#cookie-gated-platforms) above.
- **AI Assistant errors on plan generation** — check your OpenRouter API key is valid and has remaining free-tier quota; see the [FAQ](FAQ#known-issues) for past known issues (all fixed by v4.2.1).
- Still stuck? Check the [FAQ](FAQ) first, then [open an issue](https://github.com/SpaceSquare640/Multimedia_Downloader/issues) with your OS, app version, and the Run Log's output.

---

## 繁體中文

完整的逐項功能說明。安裝步驟請見 [Installation Guide](Installation-Guide)；桌面版頁首的書本圖示則是簡短的內建快速參考。這一頁的內容比兩者都更深入。

### 下載影片與音訊

1. 開啟「影片下載」或「音樂下載」分頁（桌面版/網頁版）——或[終端機介面](#終端機介面tui)裡的「下載」分頁。
2. 貼上一個或多個網址，每行一個。批次會依序執行，每一項的進度與狀態即時顯示。
3. 選擇**格式**（影片為容器格式、音訊為編碼格式），影片模式下再選**畫質**。
4. 選擇**存放位置**。網頁版留空則使用伺服器端預設下載資料夾。
5. 點擊**開始下載**。隨時可點**停止**——目前項目會先完成，批次才會停止。

透過 [yt-dlp](https://github.com/yt-dlp/yt-dlp) 支援 500+ 平台：YouTube、Facebook、Instagram、TikTok、BiliBili、Twitter、SoundCloud、Twitch、Vimeo 等——只要是 yt-dlp 支援的網站都可以。

### 轉換檔案

1. 開啟「轉換」分頁。
2. 加入一個或多個本機檔案（桌面版：拖放或檔案選擇器；網頁版/終端機介面：貼上路徑，每行一個）。
3. 選擇**目標格式**。
4. 選擇**存放位置**。
5. 點擊**開始轉換**。

轉換使用 ffmpeg。桌面版與網頁版都已內建，不需另外安裝。CLI 與終端機介面則需要 `ffmpeg` 在 `PATH` 上（或用 `cli.py convert --ffmpeg <路徑>`／終端機介面的「進階（ffmpeg）」欄位指定特定執行檔）。

### 需登入的平台

部分平台（抖音、私人 TikTok/Instagram 等）下載時需要已登入的連線狀態：

- **直接讀取瀏覽器（最簡單）**——從下拉選單選擇你目前已登入的瀏覽器，yt-dlp 會自動讀取該瀏覽器的 Cookie，不需要額外匯出。若讀取失敗，先關閉該瀏覽器再試（有些瀏覽器執行中會鎖住 Cookie 資料庫）。
- **手動 cookies.txt**——用瀏覽器擴充功能（Chrome/Edge/Brave 用「Get cookies.txt LOCALLY」，Firefox 用「cookies.txt」）匯出 Netscape 格式的 `cookies.txt`，再指定給 app。兩者都有設定時，這個方式優先於瀏覽器選單。

如果兩種方法都試過仍出現需要登入或年齡驗證的錯誤，可能是 Cookie 已過期——重新登入該網站後再匯出/選擇一次。

### 運行日誌

- **搜尋**依子字串篩選目前顯示的行；**等級**依 info/ok/warn/err 篩選。
- **自動捲動**會讓畫面固定在最新一行；關閉後可以回頭查看歷史紀錄而不會被捲動打斷。
- **匯出**會把目前記錄的全部內容（不只是篩選後看到的）存成一個帶時間戳記的 `.txt` 檔。
- **清空**現在會先詢問確認（自 v4.2.2 起）——如果之後可能還需要查看紀錄，請先匯出，因為清空後無法復原。

### AI 助手（僅限桌面版與網頁版——CLI 與終端機介面沒有這個功能）

1. 點擊 **✨ AI 助手**（或按 `Ctrl`/`Cmd`+`K`）。
2. 第一次使用時：到「設定」貼上你自己的 [OpenRouter](https://openrouter.ai/keys) API Key——免費額度就夠用。只存於這個瀏覽器/裝置的本機儲存空間，不會被打包、也不會傳送給 OpenRouter 以外的任何人。
3. 用自然語言描述任務——例如「下載 https://youtube.com/watch?v=... 存成 mp4」或「把 D:\videos 裡所有 .mov 轉成 mp4」。
4. 檢查產生的計畫。**目前還不會執行任何動作。**
5. 點擊**確認**執行、**重新產生**換一個計畫，或**取消**。

背後運作：**規劃**模型起草計畫，**執行**模型轉成具體的引擎呼叫，一個確定性（非 AI）**安全守門**機制會在每個呼叫執行前依白名單檢查，**檢查**模型審查結果，事後由**摘要**模型說明發生了什麼——但這整條流水線中，沒有任何一步能在你明確按下「確認」之前動到你的檔案系統。

### 語言與外觀

桌面版/網頁版：在頁首下拉選單切換語言（English／繁體中文／简体中文）——立即生效，不需重啟。點擊太陽/月亮圖示可依序切換 亮色 → 暗色 → 跟隨系統 主題。

終端機介面：語言在啟動時透過 `--lang` 決定一次（見下方），啟動後無法切換；按 `d` 可切換亮/暗主題。

### 終端機介面（TUI）

**v4.3.0** 新增——用 [Textual](https://textual.textualize.io) 建置的完整互動式終端介面，適合鍵盤操作或透過 SSH 遠端使用：

```bash
pip install -r requirements-tui.txt   # yt-dlp + textual（ffmpeg 需在 PATH 上）
python -m tui                         # 或：python -m tui --lang zh_tw / zh_cn
```

- 三個分頁：**下載**、**轉換**、**日誌**——功能跟桌面版對應分頁一致（上方已說明），沒有 AI 助手分頁（見下方跟 CLI 的比較）。
- `d` 切換亮/暗主題，`q` 離開。
- 下載分頁同時支援瀏覽器 Cookie 選單與手動 cookies.txt 路徑，跟桌面版一樣。
- 日誌分頁的「清空」按鈕會先詢問確認，跟桌面版一樣（v4.2.2 的修復同樣適用於這裡）。

### 命令列（非互動式）

適合寫腳本或單次呼叫，[`cli.py`](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/cli.py) 用純參數包裝同一套引擎——完全沒有介面可操作：

```bash
python cli.py download "https://youtu.be/XXXX" -o ~/downloads -f mp4 -q 720p
python cli.py download URL1 URL2 --audio --audio-format mp3
python cli.py convert clip.mkv movie.mov -o ~/out -f mp4
python cli.py formats
```

只要有 Python + ffmpeg 的地方都能跑，包括 Android 上的 [Termux](#androidtermux)。

### 網頁版

同一套 UI 可以獨立部署成網頁版（`web_app.py`，Flask + Server-Sent Events），驅動真正的引擎——見 README 的[以網頁版執行](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/README.md#run-as-a-web-app-v41)。屬於單使用者模式（同一時間只跑一個操作）；下載/轉換完的檔案會放在伺服器端資料夾，可透過 `/files/<name>` 連結取得。

### Android（Termux）

桌面版本身無法在 Android 上執行，但 Python 引擎可以透過 [Termux](https://termux.dev)——用上面的 CLI，或手機瀏覽器裡的網頁版。完整指南：[termux/README.md](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/termux/README.md)。

### 疑難排解

- **「找不到 ffmpeg」**——桌面版/網頁版都已內建，理論上不會出現；CLI/終端機介面則需要自行安裝 ffmpeg 並確保在 `PATH` 上（或指定明確路徑）。
- **下載一開始就失敗，出現年齡驗證或「請登入」錯誤**——見上方的[需登入的平台](#需登入的平台)。
- **AI 助手產生計畫時出錯**——確認你的 OpenRouter API Key 有效且免費額度尚未用完；過去的已知問題見 [FAQ](FAQ#已知問題)（皆已於 v4.2.1 前修復）。
- 還是卡住？先查 [FAQ](FAQ)，再附上你的作業系統、App 版本、運行日誌內容，[開一個 Issue](https://github.com/SpaceSquare640/Multimedia_Downloader/issues)。

---

## 简体中文

完整的逐项功能说明。安装步骤请见 [Installation Guide](Installation-Guide)；桌面版页首的书本图标则是简短的内置快速参考。这一页的内容比两者都更深入。

### 下载视频与音频

1. 打开「视频下载」或「音乐下载」标签页（桌面版/网页版）——或[终端界面](#终端界面tui)里的「下载」标签页。
2. 粘贴一个或多个网址，每行一个。批量任务会依序执行，每一项的进度与状态实时显示。
3. 选择**格式**（视频为容器格式、音频为编码格式），视频模式下再选**画质**。
4. 选择**存放位置**。网页版留空则使用服务器端默认下载文件夹。
5. 点击**开始下载**。随时可点**停止**——当前项目会先完成，批量任务才会停止。

通过 [yt-dlp](https://github.com/yt-dlp/yt-dlp) 支持 500+ 平台：YouTube、Facebook、Instagram、TikTok、BiliBili、Twitter、SoundCloud、Twitch、Vimeo 等——只要是 yt-dlp 支持的网站都可以。

### 转换文件

1. 打开「转换」标签页。
2. 添加一个或多个本地文件（桌面版：拖放或文件选择器；网页版/终端界面：粘贴路径，每行一个）。
3. 选择**目标格式**。
4. 选择**存放位置**。
5. 点击**开始转换**。

转换使用 ffmpeg。桌面版与网页版都已内置，不需另外安装。CLI 与终端界面则需要 `ffmpeg` 在 `PATH` 上（或用 `cli.py convert --ffmpeg <路径>`／终端界面的「高级（ffmpeg）」字段指定特定可执行文件）。

### 需登录的平台

部分平台（抖音、私人 TikTok/Instagram 等）下载时需要已登录的会话状态：

- **直接读取浏览器（最简单）**——从下拉菜单选择你当前已登录的浏览器，yt-dlp 会自动读取该浏览器的 Cookie，不需要额外导出。若读取失败，先关闭该浏览器再试（有些浏览器运行中会锁定 Cookie 数据库）。
- **手动 cookies.txt**——用浏览器扩展（Chrome/Edge/Brave 用「Get cookies.txt LOCALLY」，Firefox 用「cookies.txt」）导出 Netscape 格式的 `cookies.txt`，再指定给 app。两者都有设置时，这个方式优先于浏览器菜单。

如果两种方法都试过仍出现需要登录或年龄验证的错误，可能是 Cookie 已过期——重新登录该网站后再导出/选择一次。

### 运行日志

- **搜索**按子字符串筛选当前显示的行；**级别**按 info/ok/warn/err 筛选。
- **自动滚动**会让画面固定在最新一行；关闭后可以回头查看历史记录而不会被滚动打断。
- **导出**会把当前记录的全部内容（不只是筛选后看到的）保存成一个带时间戳的 `.txt` 文件。
- **清空**现在会先询问确认（自 v4.2.2 起）——如果之后可能还需要查看记录，请先导出，因为清空后无法恢复。

### AI 助手（仅限桌面版与网页版——CLI 与终端界面没有这个功能）

1. 点击 **✨ AI 助手**（或按 `Ctrl`/`Cmd`+`K`）。
2. 第一次使用时：到「设置」粘贴你自己的 [OpenRouter](https://openrouter.ai/keys) API Key——免费额度就够用。仅保存于这个浏览器/设备的本机存储空间，不会被打包、也不会发送给 OpenRouter 以外的任何人。
3. 用自然语言描述任务——例如「下载 https://youtube.com/watch?v=... 保存为 mp4」或「把 D:\videos 里所有 .mov 转成 mp4」。
4. 检查生成的计划。**目前还不会执行任何操作。**
5. 点击**确认**执行、**重新生成**换一个计划，或**取消**。

背后运作：**规划**模型起草计划，**执行**模型转成具体的引擎调用，一个确定性（非 AI）**安全守门**机制会在每个调用执行前依白名单检查，**检查**模型审查结果，事后由**摘要**模型说明发生了什么——但这整条流水线中，没有任何一步能在你明确点击「确认」之前动到你的文件系统。

### 语言与外观

桌面版/网页版：在页首下拉菜单切换语言（English／繁體中文／简体中文）——立即生效，不需重启。点击太阳/月亮图标可依序切换 浅色 → 深色 → 跟随系统 主题。

终端界面：语言在启动时通过 `--lang` 决定一次（见下方），启动后无法切换；按 `d` 可切换浅/深色主题。

### 终端界面（TUI）

**v4.3.0** 新增——用 [Textual](https://textual.textualize.io) 构建的完整交互式终端界面，适合键盘操作或通过 SSH 远程使用：

```bash
pip install -r requirements-tui.txt   # yt-dlp + textual（ffmpeg 需在 PATH 上）
python -m tui                         # 或：python -m tui --lang zh_tw / zh_cn
```

- 三个标签页：**下载**、**转换**、**日志**——功能跟桌面版对应标签页一致（上方已说明），没有 AI 助手标签页（见下方跟 CLI 的比较）。
- `d` 切换浅/深色主题，`q` 退出。
- 下载标签页同时支持浏览器 Cookie 菜单与手动 cookies.txt 路径，跟桌面版一样。
- 日志标签页的「清空」按钮会先询问确认，跟桌面版一样（v4.2.2 的修复同样适用于这里）。

### 命令行（非交互式）

适合写脚本或单次调用，[`cli.py`](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/cli.py) 用纯参数包装同一套引擎——完全没有界面可操作：

```bash
python cli.py download "https://youtu.be/XXXX" -o ~/downloads -f mp4 -q 720p
python cli.py download URL1 URL2 --audio --audio-format mp3
python cli.py convert clip.mkv movie.mov -o ~/out -f mp4
python cli.py formats
```

只要有 Python + ffmpeg 的地方都能运行，包括 Android 上的 [Termux](#androidtermux)。

### 网页版

同一套 UI 可以独立部署成网页版（`web_app.py`，Flask + Server-Sent Events），驱动真正的引擎——见 README 的[以网页版运行](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/README.md#run-as-a-web-app-v41)。属于单用户模式（同一时间只运行一个操作）；下载/转换完的文件会放在服务器端文件夹，可通过 `/files/<name>` 链接获取。

### Android（Termux）

桌面版本身无法在 Android 上运行，但 Python 引擎可以通过 [Termux](https://termux.dev)——用上面的 CLI，或手机浏览器里的网页版。完整指南：[termux/README.md](https://github.com/SpaceSquare640/Multimedia_Downloader/blob/main/termux/README.md)。

### 疑难排解

- **「找不到 ffmpeg」**——桌面版/网页版都已内置，理论上不会出现；CLI/终端界面则需要自行安装 ffmpeg 并确保在 `PATH` 上（或指定明确路径）。
- **下载一开始就失败，出现年龄验证或「请登录」错误**——见上方的[需登录的平台](#需登录的平台)。
- **AI 助手生成计划时出错**——确认你的 OpenRouter API Key 有效且免费额度尚未用完；过去的已知问题见 [FAQ](FAQ#已知问题)（均已于 v4.2.1 前修复）。
- 还是卡住？先查 [FAQ](FAQ)，再附上你的操作系统、App 版本、运行日志内容，[开一个 Issue](https://github.com/SpaceSquare640/Multimedia_Downloader/issues)。
