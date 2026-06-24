# More Utilities · 更多工具

WinForge bundles a cluster of smaller, self-contained convenience tools that don't fit any one category but each do something genuinely useful — and, like everything else in the suite, each one acts on the real system rather than bouncing you out to Windows. This page covers seven of them: **OneDrive Files-On-Demand**, **Time & Unit Tools**, the **Settings & Control Panel hub**, **PowerToys Extras**, **Native Utilities**, the **App Uninstaller**, and the **Startup Apps** manager.

呢頁集合咗七個細而實用嘅工具：OneDrive 檔案隨選、時間與單位工具、設定與控制台總匯、PowerToys 額外工具、原生工具、應用程式解除安裝同開機程式管理員。每一個都係直接改真實系統 — 唔會將你彈返去 Windows 設定。

![OneDrive Files-On-Demand control in WinForge](shots/onedrive.png)

> **Safety · 安全** — Several tools here perform real, sometimes irreversible actions: dehydrating OneDrive files, uninstalling apps (deep uninstall deletes per-user data), logging off other users, unpairing Bluetooth, and forgetting Wi-Fi networks. A few entries (HKLM startup, listing inbound SMB sessions, logging off other sessions) need **administrator · 管理員** rights — WinForge tells you when it does and never silently fails.

---

## 1. OneDrive · OneDrive Files-On-Demand

In-app control over **OneDrive Files-On-Demand** — pin items to keep them always on the PC, or "free space" to make them online-only — without ever opening File Explorer or the OneDrive UI. Implemented in [`OneDriveModule.xaml.cs`](../blob/main/Pages/OneDriveModule.xaml.cs) over [`OneDriveService.cs`](../blob/main/Services/OneDriveService.cs).

由應用程式內控制 OneDrive 檔案隨選，唔使開檔案總管或者 OneDrive 介面。

### What it does · 功能

- **Pick a folder · 揀資料夾** — On load it auto-detects your OneDrive root from the `%OneDrive%`, `%OneDriveConsumer%` or `%OneDriveCommercial%` environment variables, falling back to `%UserProfile%\OneDrive`. You can browse into subfolders (double-tap) or pick any folder with the folder picker.
- **Per-item state · 每項狀態** — Each row shows whether the item is **Always local · 永遠本機** (pinned), **Online-only · 只在雲端** (dehydrated), or plain **On-demand · 隨選**, colour-coded green / caution / neutral. State is read straight from the Cloud-Files placeholder attributes.
- **Pin (always local) · 釘選（永遠本機）** — runs `attrib +P -U` on the selection (recursive `/S /D` on folders).
- **Free space (online-only) · 釋放空間（只在雲端）** — runs `attrib +U -P` to dehydrate the selection.
- **Pause / Resume sync · 暫停／回復同步** — `OneDrive.exe /shutdown` to pause, `OneDrive.exe /background` to resume. The exe is located under `%LocalAppData%`, `%ProgramFiles%` or `%ProgramFiles(x86)%`.
- **Auto-free threshold · 自動釋放年期** — set "auto-free after N days" (0 = off). Writes the DWORD `ConfigStorageSenseCloudContentDehydrationThreshold` under `HKCU\…\StorageSense\Parameters\StoragePolicy`; 0 deletes the value.

### Placeholder attributes used · 用到嘅佔位屬性

| Attribute | Hex | Meaning |
|-----------|-----|---------|
| `FILE_ATTRIBUTE_PINNED` | `0x00080000` | +P — always-local (pinned) |
| `FILE_ATTRIBUTE_UNPINNED` | `0x00100000` | +U — online-only (dehydrated) |
| `FILE_ATTRIBUTE_RECALL_ON_DATA_ACCESS` | `0x00400000` | placeholder (content not local) |
| `FILE_ATTRIBUTE_OFFLINE` | `0x00001000` | offline / not materialised |

Bulk operations report **"X succeeded, Y failed"** so a single locked file never aborts the batch.

> **Safety · 安全** — "Free space" dehydrates files to online-only; the local copy is removed and the file must re-download on next open. Nothing is deleted from the cloud, but offline access is lost until re-pinned.

---

## 2. Time & Unit Tools · 時間與單位工具

A live world-clock board, a timezone converter and an offline unit converter, all driven purely by the OS's own time-zone data — **no network**. See [`TimeUnitModule.xaml.cs`](../blob/main/Pages/TimeUnitModule.xaml.cs), [`TimeZoneService.cs`](../blob/main/Services/TimeZoneService.cs) and [`UnitConvertService.cs`](../blob/main/Services/UnitConvertService.cs).

即時世界時鐘、時區換算同離線單位轉換，全部用 Windows 自己嘅時區資料，唔使上網。

![World clock, timezone converter and unit converter](shots/time.png)

### World clock · 世界時鐘

- A ticking board (updates every second) of city cards, each showing display name, **UTC offset**, a `· DST · 夏令` badge when daylight saving is active, and the local time/date in `Consolas`.
- **Add city · 加城市** from any system time zone; remove a card with its × button. The top card always shows **this PC's time zone · 呢部電腦嘅時區**.
- Default board: **Honolulu, Los Angeles, New York, London, Berlin/Paris, Hong Kong/Beijing, Tokyo, Sydney** (filtered to zones the OS actually has).

### Timezone converter · 時區換算

Pick a date/time, a **From** zone and a **To** zone; the result is computed with `TimeZoneInfo.ConvertTimeBySystemTimeZoneId`, DST-aware, and shows both offsets. A **Now · 而家** button snaps the inputs to the current moment.

### Unit converter · 單位換算

Linear conversion via base-unit factors (temperature uses an explicit affine transform). Every unit is bilingual. Categories:

| Category · 分類 | Units |
|------------------|-------|
| **Length · 長度** | mm, cm, m, km, in, ft, yd, mi, nautical mile |
| **Mass / Weight · 質量／重量** | mg, g, kg, t, oz, lb, stone, **catty (斤)** |
| **Temperature · 溫度** | °C, °F, K |
| **Data size · 資料大小** | B, KB, MB, GB, TB, KiB, MiB, GiB |
| **Speed · 速度** | m/s, km/h, mph, knot, ft/s |
| **Area · 面積** | m², km², ft², acre, hectare |
| **Volume · 體積** | mL, L, m³, tsp, tbsp, cup, gallon (US), gallon (UK) |

---

## 3. Settings & Control Panel · 設定與控制台

A two-mode hub for *everything* configuration-related. From [`SettingsHubModule.xaml.cs`](../blob/main/Pages/SettingsHubModule.xaml.cs) over [`SettingsHubCatalog.cs`](../blob/main/Catalog/SettingsHubCatalog.cs).

設定相關嘅雙模式總匯。

![Settings & Control Panel hub](shots/settingshub.png)

### Two modes · 兩種模式

1. **Change here (in-app) · 喺度改（應用內）** — the app's own live tweak catalog, grouped into categories. Each setting is rendered with a `TweakCard` that **reads its current value before showing it**, so toggles reflect real system state. Categories are lazy-built when you expand them. A search box filters across the whole catalog (up to 300 hits).
2. **Open in Windows · 喺 Windows 打開** — a curated, searchable launcher for every common Windows settings surface that has no in-app equivalent.

### Launcher catalog · 啟動器目錄

Each entry shows its real command in `Consolas` and opens it via `Process.Start`:

| Kind · 種類 | Launch mechanism | Example command |
|-------------|------------------|-----------------|
| **Settings** | `ms-settings:` URI (shell-executed) | `ms-settings:display` |
| **ControlApplet** | `control.exe /name <CanonicalName>` | `control /name Microsoft.Personalization` |
| **Cpl** | `control.exe <file.cpl>` | `control ncpa.cpl` |

Entries are heuristically bucketed into groups — **System · 系統, Devices · 裝置, Network · 網絡, Personalization · 個人化, Apps · 應用程式, Accounts · 帳戶, Time & Language · 時間與語言, Gaming · 遊戲, Accessibility · 協助工具, Privacy & Security · 私隱與安全, Update & Recovery · 更新與復原, Control Panel · 控制台, Other · 其他**. The catalog covers the full set of modern `ms-settings:` pages plus 54 classic Control Panel applets / `.cpl` files. See also [[Module-Productivity]] for the productivity-focused modules.

---

## 4. PowerToys Extras · PowerToys 額外工具

Four native, in-app PowerToys-style utilities, no redirects. From [`PowerToysExtrasModule.xaml.cs`](../blob/main/Pages/PowerToysExtrasModule.xaml.cs).

四個原生、應用程式內嘅 PowerToys 式工具。

![PowerToys Extras — image resizer, OCR, always-on-top, paste plain text](shots/powertoys.png)

### Image Resizer · 圖片縮放

Bulk-resize pictures with WinRT imaging (`Windows.Graphics.Imaging`), always preserving aspect ratio.

- Add images (`.jpg .jpeg .png .bmp .gif .tif .tiff .webp`), pick an output folder (defaults to `Pictures\WinForge Resized`).
- **Size presets · 尺寸預設**: Small (854×480), Medium (1366×768), **Large (1920×1080, default)**, Phone (1080×1920), Thumbnail (256×256) — or set your own max width/height.
- **Shrink only (never enlarge) · 只縮唔放** checkbox, JPEG quality (1–100), filename suffix.
- Resizes the whole batch with a live `i/total — filename` progress line and a "X done, Y failed" summary.

### Text Extractor (OCR) · 文字擷取（OCR）

On-screen OCR via `Windows.Media.Ocr`. **Extract from screen** captures the virtual screen, recognises the text, drops it in the result box **and auto-copies it to the clipboard**. Pick an OCR language if more than one pack is installed; a hint tells you when none is found.

### Always On Top · 視窗置頂

Lists open windows; **Pin on top · 釘喺最上** flips a window to `HWND_TOPMOST` via `SetWindowPos`, with a per-row toggle (`On top ✓ · 置頂中 ✓`), a live pinned count, and **Un-pin all · 全部取消置頂**.

### Paste as Plain Text · 純文字貼上

- **Strip the clipboard now · 立即淨化剪貼簿** — replaces the current clipboard contents with their plain-text equivalent.
- **Global hotkey · 全域熱鍵 (Ctrl + Shift + V)** — a toggle that installs a low-level keyboard hook so pressing the hotkey anywhere strips the clipboard then pastes as plain text. Works app-wide while WinForge is running.

---

## 5. Native Utilities · 原生工具

A suite of in-app tools, each built straight on a documented Win32 API (System32 DLL P/Invoke) — no external tools, no redirects. From [`NativeUtilitiesModule.xaml.cs`](../blob/main/Pages/NativeUtilitiesModule.xaml.cs) over [`NativeUtilitiesService.cs`](../blob/main/Services/NativeUtilitiesService.cs). The page is a Pivot; each tab loads on first view.

每個工具都直接建喺有文件記載嘅 Win32 API 之上。

![Native Utilities — Wi-Fi, SMB, brightness, certificates, Bluetooth and more](shots/native.png)

### Tools & their APIs · 工具同 API

| Tab · 分頁 | Win32 API · Win32 API | What it shows / does |
|-----------|------------------------|----------------------|
| **Saved Wi-Fi · 已儲存 Wi-Fi** | `wlanapi` — `WlanGetProfile` with `WLAN_PROFILE_GET_PLAINTEXT_KEY` | Lists saved profiles with their **plaintext passwords**; copy a password, or **forget** a network (`WlanDeleteProfile`) |
| **Nearby Wi-Fi · 附近 Wi-Fi** | `wlanapi` — `WlanScan` + `WlanGetAvailableNetworkList` | Visible networks with SSID, signal %, auth/cipher (e.g. WPA2-PSK · CCMP), and a `saved · 已儲存` badge |
| **SMB shares · SMB 共享** | `netapi32` — `NetShareEnum` (lvl 2) + `NetSessionEnum` (lvl 10) | Published shares (name/path/type) and inbound sessions (computer, user, active/idle seconds) |
| **Brightness · 亮度** | `dxva2` + `user32` — `Get/SetMonitorBrightness` | Per-monitor brightness sliders for **DDC/CI external displays** (internal laptop panels aren't controllable) |
| **User sessions · 使用者工作階段** | `wtsapi32` — `WTSEnumerateSessions` | Logged-on users with station & state; **log off / disconnect** others (`WTSLogoffSession` / `WTSDisconnectSession`); never lets you log off yourself |
| **Certificates · 憑證** | `crypt32` — `CertOpenSystemStore` | View certs in **Personal (My) · 個人**, **Trusted Roots (Root) · 受信任根** or **Intermediate (CA) · 中繼**; subject, issuer, thumbprint, validity (expired ones flagged red) |
| **Live counters · 即時計數** | `pdh` — English counter paths | Live `\PhysicalDisk(_Total)` % busy / read / write B/s and `\GPU Engine(*)` % utilisation, updating each second with a Live/Paused toggle |
| **Process modules · 程序模組** | `psapi` — `EnumProcessModulesEx` | Pick a process; lists every loaded DLL/EXE module with path and image size (Process Explorer-style) |
| **Bluetooth · 藍牙** | `bluetoothapis` — `BluetoothFindFirstDevice` | Paired devices with connected/paired/remembered status and last-seen time; **unpair** with `BluetoothRemoveDevice` |

> **Safety · 安全** — Saved-Wi-Fi shows real passwords in clear text, so be mindful of who's watching. Logging off or disconnecting other users, and listing inbound SMB sessions, need administrator rights — WinForge says so if it can't. Unpairing Bluetooth and forgetting Wi-Fi are immediate.

---

## 6. App Uninstaller · 應用程式解除安裝

Silent, per-row removal of Store/UWP apps (bloatware) — no Settings redirect. From [`AppUninstallerModule.xaml.cs`](../blob/main/Pages/AppUninstallerModule.xaml.cs) over [`UninstallManager.cs`](../blob/main/Services/UninstallManager.cs).

靜靜哋移除商店／UWP 應用程式（臃腫程式）。

![App Uninstaller listing Store/UWP apps with sizes](shots/uninstall.png)

- **Listing** via the `PackageManager` API (`FindPackagesForUser`) — rich metadata: logo, display name, publisher, version, package family name. **Frameworks and resource packages are excluded** so shared runtimes can't be removed.
- **On-disk size · 磁碟用量** is measured off the UI thread (install folder + `%LocalAppData%\Packages\<family>`) and streams into each row.
- **Filter · 篩選** by display name, package name or publisher (e.g. *Xbox, Bing, Clipchamp*).
- **Uninstall · 解除安裝** — `Remove-AppxPackage` for the current user.
- **Deep uninstall (clear leftovers) · 徹底解除安裝（清殘留）** — removes the package **then deletes** its per-user leftover data folder (`%LocalAppData%\Packages\<PackageFamilyName>`) and reports how much it freed.
- Both actions require a confirmation dialog. If a removal fails on a system app, WinForge suggests it may need administrator rights.

> **Safety · 安全** — Deep uninstall permanently deletes the app's per-user data. Apps can be reinstalled from the Microsoft Store, but their saved state/settings won't come back after a deep uninstall.

---

## 7. Startup Apps · 開機程式

An in-app replacement for Task Manager's Startup tab — list and enable/disable every login startup entry. From [`StartupModule.xaml.cs`](../blob/main/Pages/StartupModule.xaml.cs) over [`StartupManager.cs`](../blob/main/Services/StartupManager.cs).

取代工作管理員「啟動」分頁嘅應用程式內開機程式管理員。

![Startup Apps manager](shots/startup.png)

### What it reads · 讀取邊度

| Source · 來源 | Location | Toggle store |
|---------------|----------|--------------|
| **HKCU Run** | `HKCU\…\CurrentVersion\Run` | `StartupApproved\Run` |
| **HKLM Run** | `HKLM\…\CurrentVersion\Run` *(admin)* | `StartupApproved\Run` |
| **HKLM Run (32-bit)** | `HKLM\…\WOW6432Node\…\Run` *(admin)* | `StartupApproved\Run32` |
| **Startup folder** | per-user `Startup` folder | `StartupApproved\StartupFolder` |
| **Startup folder (all users)** | `CommonStartup` folder | `StartupApproved\StartupFolder` |

### Enable / disable · 啟用／停用

Toggling writes the Explorer **`StartupApproved`** binary blob (`byte[0]` even `0x02` = enabled, odd `0x03` = disabled) — exactly the mechanism Task Manager uses, so changes show up there too. Each row shows its command and an `Enabled · 已啟用` / `Disabled · 已停用` state.

> **Safety · 安全** — System-wide (HKLM) entries need administrator rights; toggling one without elevation raises a clear *"relaunch as administrator · 請以管理員身分重開"* message rather than failing silently. `StartupManager` also exposes WinForge's own **run-at-login** setting (HKCU Run, started `--minimized` to the tray).

---

## Related · 相關

- [[Module-Productivity]] — productivity-focused tools that complement these utilities.
- [[Module-Storage-and-Files]] — cleanup, disk and file tooling (pairs naturally with OneDrive space-freeing and the App Uninstaller's size readout).
- [[Home]] — the full module index.

---

_Part of [[Home]] · WinForge wiki._
