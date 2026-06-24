# Registry, Devices, Feature Flags & Doctors · 登錄、裝置、功能旗標與醫生

These four power-user modules let WinForge reach the deepest, most fragile parts of Windows 11 **without ever launching `regedit.exe`, `devmgmt.msc`, or a separate rescue tool** — everything happens inside the app, fully bilingual, with confirmation dialogs guarding anything destructive. The in-app **Registry Editor** browses and edits the live 64-bit hive; the **Devices** manager enables/disables PnP hardware; the **ViVeTool** module flips hidden Windows feature flags; and **System Doctors** runs eight guided rescue routines that genuinely repair common breakages.

> 呢四個模組係 WinForge 最深入 Windows 11 嘅地方：應用程式內登錄編輯器、裝置管理員、ViVeTool 隱藏功能旗標、同八位「系統醫生」。全部喺 app 內做、雙語、危險動作有確認框，唔會叫出 regedit、devmgmt.msc 或者外部工具。

![In-app Registry Editor browsing the live 64-bit hive](shots/regedit.png)

> **Safety · 安全** — Every module on this page can change or destroy system state. Registry edits to `HKLM`/`HKCR`, disabling a wrong device (display, disk, keyboard), `/fullreset` on the feature store, and take-ownership all need **administrator rights** and can leave Windows in a broken or unbootable state if misused. WinForge confirms destructive actions and surfaces an "Access denied — relaunch as administrator" hint, but it cannot undo a bad write for you. Make a restore point first.
>
> 本頁每個模組都會改動系統狀態。改 `HKLM`／`HKCR`、停用錯嘅裝置、對功能旗標 `/fullreset`、取得擁有權等都需要**管理員權限**，用錯可能令 Windows 壞掉甚至開唔到機。WinForge 會就危險動作彈確認框，但無法幫你還原一次錯誤寫入。請先建立還原點。

---

## 1. In-app Registry Editor · 登錄編輯器

A real registry browser and editor built into WinForge — **no redirect to `regedit.exe`**. It lazily walks the hive tree, lists values with their real types, and lets you create, edit and delete values, all bilingual.

`Pages/RegistryEditor.xaml.cs` · `Services/RegistryHelper.cs`

### Hives & the 64-bit view · 登錄檔根與 64-bit 檢視

The tree exposes four root hives, mapped to their familiar long names:

| Root · 根 | Long name | Enum (`RegRoot`) |
|---|---|---|
| **HKCU** | `HKEY_CURRENT_USER` | `RegRoot.HKCU` |
| **HKLM** | `HKEY_LOCAL_MACHINE` | `RegRoot.HKLM` |
| **HKCR** | `HKEY_CLASSES_ROOT` | `RegRoot.HKCR` |
| **HKU** | `HKEY_USERS` | `RegRoot.HKU` |

Every operation opens the base key with `RegistryView.Registry64` — **the 64-bit view, which is where real Windows 11 settings live** (no accidental WOW6432Node redirection). On launch the editor preloads a populated, useful key so values are visible immediately:

```
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
```

### Browsing · 瀏覽

- The tree is **lazy**: each node starts with `HasUnrealizedChildren = true` and only enumerates its subkeys (via `RegistryHelper.GetSubKeyNames`, sorted case-insensitively) when you expand it. This keeps `HKLM` browsable without freezing.
- Clicking a key loads its values into the right-hand list; the **path bar · 路徑列** shows the full `HKEY_…\Sub\Key` location.
- The unnamed default value is shown as **`(Default · 預設)`**.

### Value types & display · 值類型同顯示

Values are read with `RegistryValueOptions.DoNotExpandEnvironmentNames` (so `REG_EXPAND_SZ` shows the raw `%VAR%`, not the expanded path). Each row shows a friendly type label and formatted data:

| Kind | Type label · 類型 | How data is shown |
|---|---|---|
| `String` | `REG_SZ` | raw text |
| `ExpandString` | `REG_EXPAND_SZ` | raw text (unexpanded) |
| `DWord` | `REG_DWORD` | `0x00000001 (1)` — hex + decimal |
| `QWord` | `REG_QWORD` | `0x…16 (…)` — hex + decimal |
| `MultiString` | `REG_MULTI_SZ` | lines joined with ` | ` |
| `Binary` | `REG_BINARY` | space-separated hex bytes (`DE AD BE EF`) |

### Editing · 編輯（New / Edit / Delete / Refresh）

The toolbar exposes four actions, all bilingual:

- **New value · 新增值** — a dialog with a name box, a **Type** dropdown (`REG_SZ`, `REG_EXPAND_SZ`, `REG_DWORD`, `REG_QWORD`, `REG_MULTI_SZ`, `REG_BINARY`) and a data box. Numeric input accepts decimal or `0x…` hex; multi-string takes one value per line; binary takes hex pairs separated by spaces/commas/tabs.
- **Edit · 編輯** — re-edits the selected value in place using the same parser. The dialog header shows the value name and type.
- **Delete · 刪除** — confirms first (*"This cannot be undone · 呢個動作無法復原"*), then removes the value (the key itself is not deleted here).
- **Refresh · 重新整理** — re-reads the current key.

Writes go through `RegistryHelper.SetValue`, which calls `CreateSubKey(..., writable: true)` then `SetValue(name, value, kind)`. If Windows refuses the write, WinForge shows a precise bilingual hint:

> *Access denied — relaunch WinForge as administrator to edit this key. · 存取被拒 — 以管理員身分重開 WinForge 先可以改呢個機碼。*

> **Safety · 安全** — Most `HKLM` and `HKCR` writes require elevation, and a wrong `REG_DWORD` in places like `…\Session Manager` or boot/driver keys can prevent Windows from starting. Edit deliberately; the editor performs exactly the change you type, with no validation of whether the value is "safe".

---

## 2. Devices — enable / disable PnP hardware · 裝置管理員

An in-app device manager built on **`Get-PnpDevice`** — **no `devmgmt.msc` redirect**. It lists every present device, lets you filter, and enables or disables hardware, with confirmation on disable.

`Pages/DevicesModule.xaml.cs` · `Services/DeviceManager.cs`

### What it lists · 列出乜嘢

`DeviceManager.ListAsync()` runs:

```powershell
Get-PnpDevice -PresentOnly |
  Select-Object Class, FriendlyName, Status, InstanceId |
  Sort-Object Class, FriendlyName | ConvertTo-Json -Compress
```

Only **present** devices are shown. Each row (`DeviceInfo`) carries:

| Field | Meaning · 意思 |
|---|---|
| **Class** | device class (Bluetooth, Display, Net, AudioEndpoint…) |
| **FriendlyName** | human name (falls back to `InstanceId` if blank) |
| **Status** | `OK` when healthy (`IsOk`) |
| **InstanceId** | the stable id used for enable/disable |

### Filtering · 篩選

The filter box (placeholder *"Filter devices (e.g. Bluetooth, Audio)… · 篩選裝置…"*) matches live against both the **display name** and the **class**, and the count line reads *"N / M devices · N / M 個裝置"* so you can see how many matched.

### Enable / Disable · 啟用／停用

Each device row has an **Actions** menu (`MenuFlyout`):

| Action | Command run | Notes |
|---|---|---|
| **Enable · 啟用** | `Enable-PnpDevice -InstanceId '…' -Confirm:$false` | runs immediately |
| **Disable · 停用** | `Disable-PnpDevice -InstanceId '…' -Confirm:$false` | **always confirms first** |

The instance id is escaped (`'` → `''`) before being passed to PowerShell. After any action the list reloads so the new status shows up.

If WinForge is **not elevated**, a tip bar appears up front: *"Relaunch WinForge as administrator to enable/disable devices. · 以管理員身分重開 WinForge 先可以啟用／停用裝置。"* When an op fails without admin, the result message says it needs administrator rights rather than failing silently.

> **Safety · 安全** — Disabling is genuinely destructive. The confirmation dialog spells it out: *"Disabling the wrong device (display, disk, keyboard) can make the PC unusable until re-enabled. · 停用錯嘅裝置（顯示、磁碟、鍵盤）可能令部機用唔到，要重新啟用先得返。"* The default button on that dialog is **Cancel**, not Disable. If you disable your only input or boot device, you may need Safe Mode to recover.

---

## 3. ViVeTool — hidden Windows feature flags · 功能旗標

![ViVeTool feature-flag manager listing the live Feature Store](shots/vivetool.png)

This module wraps the real **`ViVeTool.exe`** (the `thebookisclosed.ViVeTool` / ViVe project) to read and flip Windows 11's hidden **Feature Store** — the gated, A/B-tested features Microsoft ships disabled. Everything runs in-app; there is no external Windows UI.

`Pages/ViveToolModule.xaml.cs` · `Services/ViveToolService.cs`

### Detection & install · 偵測同安裝

On open, `ViveToolService.IsAvailable()` locates `ViVeTool.exe` by checking `PATH` (via `where.exe`) and then bounded-depth searches the usual winget/manual install folders (LocalAppData, Program Files, ProgramData, `…\WinForge\tools`). If it's missing, an info bar offers a one-click **Install via winget · 用 winget 安裝** button, which runs:

```
winget install --id thebookisclosed.ViVeTool -e --accept-source-agreements --accept-package-agreements
```

### The live Feature Store (`/query`) · 本機 Feature Store

`QueryAsync()` runs `ViVeTool /query`, parses each `[Feature 12345678]` block into a `ViveFeature` (Id / **State** = Enabled·Disabled·Default / **Priority** / **Type** = Override·Experiment), and then **labels** known ids using a bundled bilingual dictionary (`ViveDictionary.ById`). The list sorts named features first, then by id, and the filter box matches **id, English name, 粵語 name, state, or type**.

> The dictionary is only a *label hint* — the live store is always the source of truth. IDs are never hard-coded as "real": a candidate id is only acted on if it actually exists in *your* build's store.

### Per-feature actions · 逐個功能動作

Each feature's **Actions** menu offers, after a confirm dialog that shows the id, resolved name, current state, and "requires admin + reboot":

| Action | ViVeTool command | Elevated |
|---|---|---|
| **Enable · 啟用** | `/enable /id:<id>` | yes |
| **Disable · 停用** | `/disable /id:<id>` | yes |
| **Reset to default · 重設為預設** | `/reset /id:<id>` | yes |

### Named toggles · 有名嘅切換

Instead of hunting raw ids, the **Named toggles · 有名嘅切換** panel exposes curated, human-named feature groups. Each toggle carries a *set* of candidate ids; at click time WinForge resolves them against the live store and **only acts on ids actually present on your build** (missing ones are listed and skipped). The bundled toggles are:

| Toggle · 切換 | 粵語 |
|---|---|
| File Explorer tabs | 檔案總管分頁 |
| New Start menu | 新版開始功能表 |
| Modern context menus | 新版右鍵選單 |
| Seconds in clock | 時鐘顯示秒 |
| Snap Layouts (updated) | 新版貼齊版面 |
| Energy Saver | 節能模式 |
| Taskbar 'End Task' | 工作列「結束工作」 |
| Click to Do / AI actions | Click to Do／AI 操作 |

Each toggle dialog offers **Enable** or **Reset to default**, and notes whether the feature is *shell-only* (a quick `explorer.exe` restart is enough) or *store-level* (needs a reboot).

### Global verbs (the "More" menu) · 全域動作（「更多」）

| Verb · 動作 | What it does | Command / behaviour |
|---|---|---|
| **Scan available-but-disabled · 掃描可試但未開** | diffs the live store against the name dictionary to surface known experiments present but not enabled | filters the list to "N available to try" |
| **Last Known Good status · LKG 狀態** | read-only diagnostic | `ViVeTool /lkgstatus`, shown in a monospace pane |
| **Export profile… · 匯出設定檔** | save current config | `/export "<file>"` (`.json` / `.vto` / `.bin`) |
| **Import profile… · 匯入設定檔** | apply a saved config | `/import "<file>"` |
| **Restart Explorer · 重啟檔案總管** | apply shell-only flags | `taskkill /f /im explorer.exe & start explorer.exe` |
| **Reboot now · 立即重新開機** | apply store-level flags | `shutdown /r /t 0` |
| **Full reset · 完全重設** | wipe **every** custom flag | `/fullreset` — guarded |

After a successful flag change, WinForge offers (but never forces) the matching apply step — *Restart Explorer* for shell-only features, or *Reboot now* for store-level ones.

> **Safety · 安全** — `/fullreset` (**Full reset · 完全重設**) removes *every* custom feature configuration and returns the store to Windows defaults — all your prior toggles are wiped, it needs admin + reboot, and **cannot be undone**. The dialog's primary button is *Wipe everything*, but the default focus is **Cancel**. Feature flags are experimental by nature: enabling a half-finished experiment can break the shell until you reset it.

---

## 4. System Doctors — one-click repairs · 系統醫生

![System Doctors — eight guided rescue routines for Windows 11](shots/doctors.png)

Eight guided rescue routines for the things that routinely break on Windows 11. Each "doctor" is an expander card that **diagnoses first** (parsing real command output into a native bilingual list, not a raw dump) and then offers targeted **repair** buttons. Destructive buttons are tinted with the system *caution* colour.

`Pages/SystemDoctorsModule.xaml.cs` · `Services/SystemDoctors.cs`

If WinForge isn't elevated, a warning bar appears with a **Relaunch as admin · 以管理員身分重新啟動** button — several doctors (spooler, wake/sleep, fast startup, take-ownership) need elevation for full effect.

### The eight doctors · 八位醫生

| # | Doctor · 醫生 | Diagnose · 診斷 | Key repairs · 主要修復 |
|---|---|---|---|
| 1 | **Print Spooler & queue rescue · 列印多工與佇列救援** | list stuck jobs (`Win32_PrintJob`) | cancel a job · purge queue + restart spooler · restart spooler only |
| 2 | **Network / DNS doctor · 網絡 / DNS 醫生** | list adapters (`Get-NetAdapter`) | flush DNS · reset Winsock · reset TCP/IP · release+renew · bounce adapter · one-click repair |
| 3 | **Sleep / Wake doctor · 睡眠 / 喚醒醫生** | what blocks sleep · last wake · wake timers · wake-armed devices · fast-startup state | disarm a wake device · disable all wake timers · toggle fast startup · unlock Ultimate Performance |
| 4 | **Fix taskbar & Start · 修復工作列與開始** | — | clear IrisService cache, re-register shell packages, restart Explorer |
| 5 | **Search index governor · 搜尋索引管理** | service state + web-results state | pause/resume search · rebuild index · disable/enable web (Bing) results |
| 6 | **Explorer perf tuner · 檔案總管效能調校** | SeparateProcess + explorer count | separate-process ON/OFF · kill ghost Explorers |
| 7 | **Icon & thumbnail cache rebuilder · 圖示與縮圖快取重建** | — | rebuild icon cache · rebuild thumbnail cache |
| 8 | **Take ownership / reset permissions · 取得擁有權 / 重設權限** | — | take ownership + full control · undo (reset ACLs) |

### What each repair actually runs · 真正執行嘅指令

Every doctor runs real, verifiable commands. The notable ones:

**1) Print Spooler · 列印多工**
- *Rescue (purge queue)* — `Stop-Service Spooler -Force` → delete everything under `…\System32\spool\PRINTERS\*` → `Start-Service Spooler`.
- *Cancel job* — removes the selected `Win32_PrintJob` via `Remove-CimInstance`.

**2) Network / DNS · 網絡**

| Button · 按鈕 | Command |
|---|---|
| Flush DNS · 清 DNS | `ipconfig /flushdns` |
| Reset Winsock · 重設 Winsock | `netsh winsock reset` |
| Reset TCP/IP · 重設 TCP/IP | `netsh int ip reset` |
| Release + renew · 釋放＋重續 | `ipconfig /release & ipconfig /renew` |
| Bounce adapter · 重啟介面卡 | `Disable-NetAdapter` → wait → `Enable-NetAdapter` |
| **Repair connection (all) · 修復連線（全部）** | flushdns + winsock reset + ip reset + release/renew + `netsh advfirewall reset` |

**3) Sleep / Wake · 睡眠／喚醒** — diagnostics use `powercfg /requests`, `/lastwake`, `/waketimers`, `/devicequery wake_armed`. Repairs include `powercfg /devicedisablewake "<device>"`, disabling RTC wake (`RTCWAKE 0` on AC + DC), toggling `HiberbootEnabled` (fast startup), and duplicating + activating the **Ultimate Performance** scheme (`powercfg -duplicatescheme e9a42b02-…` then `/setactive`).

**4) Fix taskbar & Start · 修復工作列與開始** — stops Explorer, deletes the `HKCU\…\IrisService` cache key, re-registers `ShellExperienceHost` and `StartMenuExperienceHost` appx packages, then relaunches Explorer. *(Your screen flashes; open apps keep running.)*

**5) Search · 搜尋** — pause/resume toggles the `WSearch` service; *Rebuild index* stops `WSearch`, deletes `Windows.edb`, resets `SetupCompletedSuccessfully`, restarts the service; *Disable web results* sets `HKCU\…\Policies\…\Explorer\DisableSearchBoxSuggestions = 1` and bounces Explorer.

**6) Explorer · 檔案總管** — *Separate process* writes `SeparateProcess` (DWORD) under `…\Explorer\Advanced`; *Kill ghost Explorers* restarts the shell once to clear orphaned `explorer.exe` instances.

**7) Caches · 快取** — *Rebuild icon cache* runs `ie4uinit.exe -show` and deletes `IconCache.db` + `iconcache*`; *Rebuild thumbnail cache* deletes `thumbcache_*.db`. Both bounce Explorer.

**8) Take ownership · 取得擁有權** — pick a file or folder (with a **recursive** checkbox, on by default):

| Button · 按鈕 | Command |
|---|---|
| Take ownership + full control · 取得擁有權＋完整控制 | `takeown /f "<path>" [/r /d y]` & `icacls "<path>" /grant "<you>":F [/t /c]` |
| **Undo — reset permissions · 還原 — 重設權限** | `icacls "<path>" /reset [/t /c]` |

Every doctor result shows a green/red **InfoBar**, and raw command output is available in a monospace, **copyable** *Output · 輸出* pane.

> **Safety · 安全** — The *destructive* doctors (purge spooler queue, repair connection, rebuild search index, fix taskbar & Start, take ownership) restart services, drop the shell, or rewrite ACLs — and several need admin. *Repair connection* resets Winsock, TCP/IP **and the firewall**, which will drop your current network session. *Take ownership* changes file permissions system-wide if pointed at a system folder recursively; use the **Undo — reset permissions** button to restore inherited ACLs. None of these can be silently reverted, so read the button label before clicking.

---

## See also · 另見

- [[Module-System-Monitor-and-Services]] — live process/service control and resource monitoring, the natural companion to these low-level tools.
- [[Home]] — the full WinForge module index.

---
_Part of [[Home]] · WinForge wiki._