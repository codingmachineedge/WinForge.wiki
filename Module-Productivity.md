# Productivity · 生產力

WinForge's **Productivity** group bundles eight in-app power-user tools that normally need PowerToys, SharpKeys, or a dozen separate utilities. Every tool runs *inside* WinForge with pure Win32/registry plumbing — no `ms-settings:` redirect, no external installer, and each one keeps working while the app sits in the system tray. Everything here is bilingual: English on the left, 粵語 on the right.

> 一站式生產力工具：全域熱鍵、文字展開、剪貼簿歷史、保持喚醒、右鍵選單編輯、視窗管理、環境變數、滑鼠同鍵盤重對應 — 全部喺 app 內運行，收入系統匣都繼續做嘢。

![Hotkey & Macro Runner](shots/hotkeys.png)

---

## Table of contents · 目錄

| Tool | 工具 | What it really does |
|------|------|---------------------|
| [Hotkey & macro runner](#hotkey--macro-runner--熱鍵與巨集) | 熱鍵與巨集 | Global chords that launch apps, run PowerShell, or type text |
| [Text expander](#text-expander--文字展開) | 文字展開 | Typed triggers replaced with snippets everywhere in Windows |
| [Clipboard](#clipboard--剪貼簿) | 剪貼簿 | Background history of text/images/files; QR, plain-text paste |
| [Awake](#awake--保持喚醒) | 保持喚醒 | Stop sleep / screen timeout, optionally on a timer |
| [Context-menu editor](#context-menu-editor--右鍵選單編輯器) | 右鍵選單編輯器 | Add/remove custom right-click verbs (per-user) |
| [Window manager](#window-manager--視窗管理) | 視窗管理 | Snap any window to halves/quarters/thirds, always-on-top |
| [Environment variables](#environment-variables--環境變數) | 環境變數 | View/add/edit/delete User & System vars; PATH list editor |
| [Mouse & pointer](#mouse--pointer--滑鼠與指標) | 滑鼠與指標 | Live native mouse tweaks via `SystemParametersInfo` |
| [Keyboard remapper](#keyboard-remapper--鍵盤重新對應) | 鍵盤重新對應 | Remap/disable keys via the HKLM Scancode Map |

---

## Hotkey & Macro Runner · 熱鍵與巨集

Register **global keyboard chords** (`Ctrl` / `Alt` / `Shift` / `Win` + a key) that fire from anywhere in Windows. Each chord runs one of three actions. Bindings are pumped on a dedicated background message thread, so they keep firing while WinForge is minimized to the tray.

> 登記全域組合鍵，喺任何地方都觸發到。每個組合鍵可以做三種動作之一。

### How a chord is built · 點樣砌一個組合鍵

1. **Modifiers · 修飾鍵** — tick any of **Ctrl / Alt / Shift / Win**. At least one is required.
2. **Key · 按鍵** — pick from the `PickableKeys` list (A–Z, 0–9, F1–F12, Space, Enter, Tab, Esc, Insert, Delete, Home, End, Page Up/Down, Print Screen, arrows).
3. **Action · 動作** — choose what it does (table below).
4. Optional **Name · 名稱**, then **Add hotkey · 加入熱鍵**.

The chord is rendered back as a human-readable label, e.g. `Ctrl + Alt + K`, via `HotkeyBinding.ChordText()`. Duplicate chords are rejected ("That chord is already used · 呢個組合鍵已經用咗").

### Action types · 動作種類

| Action (`MacroActionKind`) | 動作 | What runs |
|---|---|---|
| **Launch an app / file / URL** | 開啟程式／檔案／網址 | `Process.Start` with `UseShellExecute` — program, document, or URL, plus optional **Arguments · 參數**. A **Browse… · 瀏覽…** picker fills the target. |
| **Run a PowerShell snippet** | 執行 PowerShell 片段 | `powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "…"`, run hidden (`CreateNoWindow`). |
| **Type text (SendInput)** | 自動打字（SendInput） | Replays the text character-by-character via `SendInput` in Unicode mode (`\n` → Enter, `\t` → Tab). |

### Under the hood · 內部運作

- Chords are registered with the user32 **`RegisterHotKey`** API on a background STA thread named `WinForge-Hotkeys`; `WM_HOTKEY` messages are dispatched to the matching binding. `MOD_NOREPEAT` is added so a held key fires once.
- Add/remove/toggle posts a `WM_APP` reload to the pump so re-registration is instant.
- Each binding has an **Enabled** toggle; disabled bindings are skipped during registration.
- Bindings persist as JSON via `SettingsStore` under the key `hotkeymacro.bindings`, so they survive restarts.
- When a chord fires, an InfoBar shows **Triggered · 已觸發** with the last event text.

> **Safety · 安全**
> The "Run a PowerShell snippet" action executes with `-ExecutionPolicy Bypass`. Only bind scripts you wrote or trust — a global hotkey runs the snippet with your current user rights, no confirmation prompt.

---

## Text Expander · 文字展開

A typed-trigger expander, like PowerToys' but built into WinForge. Type a short **trigger** anywhere in Windows and it is instantly replaced with its **expansion** text. Toggle it on with **Expand typed triggers · 展開打字縮寫**.

> 喺 Windows 任何地方打縮寫，就會即刻換成你設定嘅片語。

### Snippets · 片語

| Field | 欄位 | Example |
|---|---|---|
| **Trigger** | 縮寫 | `;addr` |
| **Replacement text** | 展開後嘅文字 | your full mailing address |

Add with **Add snippet · 加入片語**; each snippet has its own enable/disable toggle. Duplicate triggers are rejected.

### How the replacement happens · 換字原理

- When enabled, WinForge installs a low-level **`WH_KEYBOARD_LL`** keyboard hook on a background thread (`WinForge-Expander`).
- It keeps a rolling 64-character buffer of typed characters (decoded with `ToUnicode`). Non-text keys (arrows, Enter, Tab) clear the current word; Backspace trims the buffer.
- When the buffer ends with a trigger, the expander **backspaces over the trigger** and types the expansion via `SendInput`, suppressing its own hook so it doesn't loop.

The status line tells you which mode you're in:

- **On** — *"typing a trigger replaces it with its snippet anywhere in Windows · 喺 Windows 任何地方打縮寫都會自動換成片語."*
- **Off** — *"install a low-level keyboard hook to watch for triggers · 開咗會裝低階鍵盤掛鈎監察縮寫."*

> **Safety · 安全**
> The expander is a system-wide keyboard hook — by design it sees keystrokes in every app while it is on. WinForge only matches them against your own local snippet list and stores nothing off-device; turn the switch **Off** to remove the hook entirely.

---

## Clipboard · 剪貼簿

![Clipboard manager](shots/clipboard.png)

A Win+V-style **clipboard history** that captures everything you copy — **text, images and copied files** — automatically, in the background. Click any entry to act on it. The monitor keeps capturing even when the window is closed to the tray.

> 你複製過嘅嘢 — 文字、圖片同檔案 — 自動留喺度。撳一下就可以複製返、貼為純文字、整 QR 碼，或者轉檔。

### What gets captured · 捕捉到啲咩

| Kind (`ClipKind`) | 種類 | Stored as |
|---|---|---|
| **Text** | 文字 | the text body (preview trimmed to 200 chars) |
| **Image** | 圖片 | saved as a PNG in `%LocalAppData%\WinForge\clipboard` |
| **Files** | 檔案 | the list of copied file paths |

History holds up to **200 items**; the oldest roll off (and their PNGs are deleted). It persists to `history.json` and reloads on launch.

### Per-item actions · 每項操作

| Button | 按鈕 | Applies to |
|---|---|---|
| **Copy back** | 複製返 | all kinds — puts the entry back on the clipboard |
| **Paste as plain text** | 貼為純文字 | text & files — strips rich formatting (`Clipboard.Flush`) |
| **Make QR code** | 整 QR 碼 | text & files — see below |
| **Save / format picker** | 儲存 | images — convert to **PNG / JPG / BMP / GIF**, saved to Pictures |
| **Convert** | 轉檔 | file items that are media — re-encode to **mp3 / wav / flac / m4a / mp4 / mkv / gif** via ffmpeg |
| **Delete** | 刪除 | remove a single entry |
| **Clear all** | 清除全部 | empty the visible history |

### QR codes · QR 碼

QR codes are generated **fully offline** with the `QRCoder` library (ECC level Q). The dialog (**QR code · QR 碼**) shows the code and lets you **Save PNG… · 儲存 PNG…** (to Pictures) or **Copy image · 複製圖片** to the clipboard. Payloads over ~2,900 characters are politely rejected.

### Media conversion · 媒體轉檔

If a copied file is audio/video (`.mp3 .wav .flac .m4a .aac .ogg .opus .wma .mp4 .mkv .mov .avi .webm .wmv .flv`), a format dropdown + **Convert · 轉檔** appears. It shells out to bundled **ffmpeg** (`-y -i "<in>" "<out>"`), writing `<name>-wt.<ext>` beside the source. If ffmpeg isn't present you get **ffmpeg not found · 搵唔到 ffmpeg**.

### Run on startup · 開機自動執行

The blue **Running in the background · 喺背景運行緊** bar carries a **Run on startup · 開機自動執行** toggle. When on, `StartupManager.SetSelfStartup(true)` writes an `HKCU\…\Run` value:

```
"<WinForge.exe>" --minimized
```

so WinForge launches at login straight to the tray and the clipboard monitor starts capturing immediately. Right-click the tray icon to **Quit**.

> **Safety · 安全**
> Clipboard history is stored locally only, under `%LocalAppData%\WinForge\clipboard`. Be aware it captures *everything* you copy — including passwords or tokens — until you **Delete** an entry or **Clear all**. Images are real files on disk; deleting an entry deletes its PNG.

See also [[Module-Misc-Utilities]] for the tray and startup-apps manager.

---

## Awake · 保持喚醒

![Keep awake](shots/awake.png)

A PowerToys-Awake-style switch that stops your PC sleeping or dimming while WinForge runs — ideal for long downloads, installs, or presentations.

> WinForge 開住嘅時候令電腦保持清醒 — 唔瞓、螢幕唔熄。下載、安裝、做簡報啱用。

### Controls · 控制項

| Control | 控制項 | Effect |
|---|---|---|
| **Keep the PC awake** | 保持電腦清醒 | master switch — calls `AwakeService.KeepAwake` (`SetThreadExecutionState`) |
| **Keep the screen on too** | 連螢幕都唔好熄 | also blocks the display timeout |
| **Auto-off after (minutes, 0 = never)** | 幾耐後自動關（分鐘，0 = 唔關） | optional countdown timer |

When a timer is set, the status line counts down live: **Awake — MM:SS left · 清醒中 — 仲有 MM:SS**, and the switch flips itself off when the timer runs out. With `0` it shows **Awake — until turned off · 清醒中 — 直到關閉為止**. When off, sleep & screen timeout simply **follow your power plan · 跟返你嘅電源計劃**. The keep-awake state persists across pages for the whole WinForge session.

---

## Context Menu Editor · 右鍵選單編輯器

![Context menu editor](shots/contextmenu.png)

Add your own **right-click commands** to Explorer and remove ones you created — applied instantly, **per-user only**. WinForge writes verbs under `HKCU\Software\Classes\…\shell`, so it **never touches the system HKLM/HKCR defaults**.

> 加自己嘅右鍵指令，又可以移除自己整嘅 — 只限本使用者、即時生效，唔會郁到系統預設。

### Scopes · 範圍

| Scope | 範圍 | Registry sub-path (under `HKCU\Software\Classes`) | Placeholder |
|---|---|---|---|
| All files | 所有檔案 | `*\shell` | `%1` |
| Folders | 資料夾 | `Directory\shell` | `%1` |
| Folder background | 資料夾空白處 | `Directory\Background\shell` | `%V` |
| Drives | 磁碟機 | `Drive\shell` | `%1` |

### Adding a verb · 加一個指令

Fill in:

- **Menu label · 選單文字** — e.g. *Open with Notepad*
- **Command · 指令** — e.g. `notepad.exe "%1"`. Use `%1` for the clicked file/folder, `%V` for a folder background.
- **Icon path (optional) · 圖示路徑（可選）** — e.g. `notepad.exe`. **Browse… · 瀏覽…** picks an `.exe` and auto-fills both command and icon.
- **Shift only · 淨係 Shift** — marks the verb `Extended` so it appears only in the Shift+right-click menu.

The new key is sanitised and prefixed `WT_` so WinForge can find and clean up its own verbs later.

### Quick presets · 快速範本

Two one-click presets land in **Folder background · 資料夾空白處**:

| Preset | Command |
|---|---|
| **Open PowerShell here · 喺呢度開 PowerShell** | `powershell.exe -NoExit -Command "Set-Location -LiteralPath '%V'"` |
| **Open Command Prompt here · 喺呢度開命令提示字元** | `cmd.exe /s /k pushd "%V"` |

The list shows every custom verb with its **Scope / Label / Command**, a live count (**Command — N custom · 指令 — N 個自訂**), and a per-row delete that removes the whole key tree.

> **Safety · 安全**
> All writes are under `HKCU` (current user) and are reversible from the list — WinForge never modifies system-wide context menus. Deleting a verb removes only the key WinForge created.

---

## Window Manager · 視窗管理

![Window manager](shots/windows.png)

A built-in FancyZones-lite. Pick any open top-level window on the left, then **snap** it to a zone — halves, quarters, thirds, maximise, centre, or pin always-on-top. Pure Win32 P/Invoke (`SetWindowPos` / `ShowWindow`), no external tool.

> 喺左邊揀一個開住嘅視窗，再貼去一個分區 — 一半、四分一、三分一、最大化、置中或者永遠置頂。

### The window list · 視窗清單

`WindowManager.List()` enumerates visible top-level windows, filtering out owned/dialog windows, tool windows (`WS_EX_TOOLWINDOW`), title-less windows, and WinForge itself. **Refresh · 重新整理** re-scans; a count shows **N windows · N 個視窗**.

### Snap zones · 分區

| Group | 組 | Buttons |
|---|---|---|
| **Halves · 一半** | | ◧ Left · 左 · ◨ Right · 右 · ⬒ Top · 上 · ⬓ Bottom · 下 |
| **Quarters · 四分一** | | ◰ Top-L 左上 · ◳ Top-R 右上 · ◱ Bot-L 左下 · ◲ Bot-R 右下 |
| **Thirds · 三分一** | | Left ⅓ 左 · Centre ⅓ 中 · Right ⅓ 右 |
| **Whole · 整個** | | Maximise 最大化 · Centre 置中 · Full area 全工作區 |

All geometry is computed against the monitor **work area** (`SPI_GETWORKAREA`, so the taskbar is respected). Snapping restores the window first (so a maximised window can be tiled), positions it, and brings it to the foreground. A success InfoBar reads **Snapped · 已貼齊**.

### Extras · 其他

- **Focus · 聚焦** — restore and bring the selected window forward.
- **On top / Normal · 置頂／正常** — toggle always-on-top via `HWND_TOPMOST` / `HWND_NOTOPMOST`.

---

## Environment Variables · 環境變數

![Environment variables editor](shots/envvars.png)

A PowerToys-style editor to **view, add, edit and delete** environment variables for both **User** and **System** scopes — no `rundll32 sysdm.cpl` detour.

> 檢視、新增、編輯同刪除環境變數。使用者變數唔使管理員；系統變數要 WinForge 以管理員身分執行。

### Scope · 範圍

| Scope | 範圍 | Rights |
|---|---|---|
| **User variables** | 使用者變數 | writable without admin (`EnvironmentVariableTarget.User`) |
| **System variables (admin)** | 系統變數（管理員） | needs WinForge running as administrator (`…Target.Machine`) |

Variables are listed alphabetically with a count (**Value — N · 值 — N 個**). **Set · 設定** creates or updates; the per-row bin deletes.

### Smart PATH editor · PATH 編輯器

When you **Edit** a semicolon-list variable (PATH, PATHEXT…) with two or more entries, WinForge opens a friendly **one-entry-per-row** dialog instead of an unwieldy single line:

- Reorder entries with **↑ / ↓** arrows.
- Remove an entry with the bin.
- **Add an entry…** by typing, or **Browse…** to pick a folder.
- **Save** rejoins them with `;` and writes back.

Simple (non-list) variables just load back into the inline Name/Value boxes for editing.

> **Safety · 安全**
> Writing **System variables** requires administrator rights — without elevation the save fails with *"System variables need administrator rights — relaunch WinForge as admin · 系統變數要管理員權限."* Editing PATH-style System variables can affect every program on the machine; double-check entries before saving.

---

## Mouse & Pointer · 滑鼠與指標

![Mouse & pointer settings](shots/mouse.png)

Native mouse settings that **apply instantly and persist** — no Settings app needed. Every control writes live via `SystemParametersInfo` with `SPIF_UPDATEINIFILE | SPIF_SENDWININICHANGE`, so the change sticks and other apps are notified.

> 原生滑鼠設定，即時生效又會記住 — 唔使開設定 app。

### Controls · 控制項

| Control | 控制項 | Backed by |
|---|---|---|
| **Swap primary & secondary buttons** | 交換左右鍵 | `SwapMouseButton` + `HKCU\Control Panel\Mouse\SwapMouseButtons` |
| **Pointer speed** (1–20, default 10) | 指標速度 | `SPI_SET/GETMOUSESPEED` |
| **Enhance pointer precision (acceleration)** | 增強指標精確度（加速） | `SPI_SET/GETMOUSE` — off gives 1:1 movement (gamers usually want this OFF) |
| **Double-click speed** (100–900 ms) | 雙擊速度 | `SetDoubleClickTime` + `…\Mouse\DoubleClickSpeed` |
| **Wheel scroll lines** (1–15) | 滾輪捲動行數 | `SPI_SET/GETWHEELSCROLLLINES` |
| **Hide pointer while typing** | 打字時隱藏指標 | `SPI_SET/GETMOUSEVANISH` |
| **Snap to the default button in dialogs** | 對話框自動跳去預設按鈕 | `SPI_SET/GETSNAPTODEFBUTTON` |

Each card reads the current OS value on load, so the toggles/sliders reflect your real system state.

---

## Keyboard Remapper · 鍵盤重新對應

![Keyboard remapper](shots/keyboard.png)

A SharpKeys-style remapper, built in. **Remap one key to another, or disable it entirely** by writing the Windows **Scancode Map**. No external tool, no redirect — but it needs **administrator** rights and a **reboot** to take effect.

> 將一個鍵改做另一個，或者完全停用佢。會寫入系統 Scancode Map — 需要管理員權限，重新開機先生效。

### Building a mapping · 砌一個對應

1. **From · 對應** — pick the source key.
2. **To** — pick a target key, **or** choose **✕ Disable key · ✕ 停用此鍵**.
3. **Add · 加入**. Only one mapping per source key is kept (a new one replaces the old). Mapping a key to itself is rejected.

Remappable keys (`KeyboardRemapper.Keys`, with their scancode words) include the keys most people actually want to move:

| Key | 鍵 | Scancode |
|---|---|---|
| Caps Lock | Caps Lock | `0x003A` |
| Left Ctrl / Alt / Shift | 左 Ctrl / Alt / Shift | `0x001D` / `0x0038` / `0x002A` |
| Left / Right Win | 左／右 Win | `0xE05B` / `0xE05C` |
| Menu (Apps) | 選單鍵 | `0xE05D` |
| Esc / Tab / Enter / Backspace | Esc / Tab / Enter / Backspace | `0x0001` / `0x000F` / `0x001C` / `0x000E` |
| Insert | Insert | `0xE052` |
| Scroll Lock / Num Lock | Scroll Lock / Num Lock | `0x0046` / `0x0045` |
| Print Screen | Print Screen | `0xE037` |

### Applying & clearing · 套用同清除

- **Apply (reboot) · 套用（重啟）** builds the `Scancode Map` `REG_BINARY` blob and writes it to `HKLM\SYSTEM\CurrentControlSet\Control\Keyboard Layout`. Confirmation: *"N mapping(s) written. Reboot for them to take effect · 已寫入 N 個對應。重新開機後生效."*
- **Clear all · 全部清除** deletes the value — *"All remaps removed. Reboot to restore default keys · 重新開機回復預設鍵."*

The current map is read back and shown on load, with a count (**N mapping(s) · N 個對應**), so you always see what's already in effect.

> **Safety · 安全**
> The Scancode Map lives in **HKLM** and applies to **all users at the OS level**. Without admin you get *"Writing the Scancode Map needs administrator rights — relaunch WinForge as admin."* Changes only take hold after a **reboot**; if you disable or misremap an essential key, use **Clear all** (as admin) and reboot to restore defaults.

---

## See also · 另見

- [[Module-Misc-Utilities]] — tray icon, run-on-startup, startup-apps manager and the rest of the convenience toolbox.
- [[Home]] — full module index.

---

_Part of [[Home]] · WinForge wiki._
