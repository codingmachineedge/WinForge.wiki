# System Monitor, Services, Tasks & Events · 系統監察、服務、排程與事件

Four of WinForge's "built-in MMC replacements" live on one page of the wiki because they share a philosophy: **everything happens inside WinForge — no redirect to `taskmgr`, `services.msc`, `taskschd.msc` or `eventvwr.msc`.** Each module is a thin, bilingual WinUI 3 surface over a small managed/PowerShell service that does the real work — reading live counters, driving the `*-Service` cmdlets, calling `Start/Enable/Disable-ScheduledTask`, or wrapping `Get-WinEvent`.

粵語：呢一頁集合咗四個「內建管理工具」——**系統監察**、**服務**、**排程工作**同**事件檢視器**。全部喺 WinForge 入面做哂，唔使彈去 Windows 嗰啲 `.msc`。

![Live system monitor with per-process CPU and memory](shots/monitor.png)

---

## 1. System Monitor · 系統監察

A Process-Explorer-style live monitor. It refreshes **every second** (a `DispatcherTimer` at `TimeSpan.FromSeconds(1)`), draws four headline gauges, and lists the busiest processes with one-click priority, affinity, efficiency-mode and end-task controls.

> **Source:** `Pages/SystemMonitorModule.xaml.cs`, `Services/SystemMonitor.cs`

### Headline gauges · 概覽

The top of the page shows four live readouts, each recomputed on every tick:

| Gauge | 標籤 | What it reads | How it's measured |
|---|---|---|---|
| **CPU** | CPU | Total CPU busy % | `GetSystemTimes` kernel/user/idle **deltas** (P/Invoke), clamped 0–100 |
| **Memory** | 記憶體 | Used % + `used / total` bytes | `GlobalMemoryStatusEx` (`dwMemoryLoad`, `ullTotalPhys`, `ullAvailPhys`) |
| **Network** | 網絡 | Live ↓ down / ↑ up per second | `NetworkInterface` IPv4 byte-count deltas across all "Up" non-loopback/non-tunnel NICs |
| **Uptime** | 運行時間 | `Xd Yh Zm` since boot | `Environment.TickCount64` |

The CPU and Memory gauges drive an animated bar (`CpuBar.Width = 188 × cpu/100`, `RamBar.Width = 208 × memPct/100`). Byte values everywhere are formatted by `SystemMonitor.Bytes()` into B / KB / MB / GB / TB.

> Note: the monitor is intentionally pure managed code + P/Invoke (no GPU or per-disk counters) — the four gauges above are CPU, memory, network and uptime.

### Process list · 程序清單

The list shows the **top 14 processes** (`TopN = 14`), each row carrying:

- **Process · 程序** — `p.ProcessName`
- **CPU** — per-process share of one second of total CPU capacity, derived from `TotalProcessorTime` deltas divided by elapsed time × core count, clamped 0–100
- **Memory · 記憶體** — working set (`p.WorkingSet64`)

**Sort by · 排序** lets you flip between **Memory · 記憶體** (default) and **CPU**. Sorting happens in the service (`OrderByDescending` on the chosen key, with the other key as tie-breaker) and the bound collection is **reconciled in place** — rows are inserted/moved/removed rather than rebuilt, so an open context menu survives the next refresh.

### Per-process actions · 每個程序嘅操作

Each row has a **priority button** that opens a `MenuFlyout`, plus an end-task button.

**Priority class · 優先權** (sets `Process.PriorityClass`):

| Menu item | 中文 | `ProcessPriorityClass` |
|---|---|---|
| High | 高 | `High` |
| Above normal | 高於正常 | `AboveNormal` |
| Normal | 正常 | `Normal` |
| Below normal | 低於正常 | `BelowNormal` |
| Idle (low) | 閒置（低） | `Idle` |

**Efficiency mode · 效率模式** (the same Win11 "EcoQoS" Task Manager shows):
- **Efficiency mode: on · 效率模式：開** and **off · 關**
- Implemented via `SetProcessInformation` with `PROCESS_POWER_THROTTLING_STATE` (`PT_EXECUTION_SPEED` throttle) **plus** `SetPriorityClass` to Idle/Normal, opened with `PROCESS_SET_INFORMATION` rights. Verified against the MS Learn EcoQoS docs; requires Windows 11 (build 22000+) and silently returns `false` where unsupported or denied.

**CPU affinity… · CPU 親和性…** opens a `ContentDialog`:
- A checkbox grid (4 columns) of **CPU 0 … CPU N-1** for up to 64 logical cores (`CoreCount = min(64, ProcessorCount)`), pre-ticked from the process's current `ProcessorAffinity` mask.
- **Apply · 套用** writes the chosen bitmask back via `Process.ProcessorAffinity` (a zero mask is ignored — you can't pin a process to *no* cores).
- **All cores · 全部核心** resets to every core.
- **Cancel · 取消** leaves it unchanged.

**End task** calls `SystemMonitor.Kill(pid)` (`Process.Kill()`), then re-ticks immediately so the row disappears.

> **Safety · 安全**
> Setting a critical system process to **Idle** priority, pinning it to a single core, or **ending** it can make Windows sluggish or unstable until reboot. Efficiency mode and affinity changes are not persisted — they reset when the process restarts. Changing priority/affinity/efficiency on processes owned by *other* users (or by the system) needs WinForge to be **running as administrator**; otherwise the call silently fails. Ending the wrong process can cause unsaved-data loss.

---

## 2. Services · 服務

An in-app Services Manager that fully replaces the `services.msc` redirect: list, search, start / stop / restart, and change startup type.

![In-app Services manager with start/stop and startup-type controls](shots/services.png)

> **Source:** `Pages/ServicesModule.xaml.cs`, `Services/ServiceManager.cs`

### Listing · 清單

Services are enumerated with **CIM**, not the .NET `ServiceController`, so you also get the start mode and host PID:

```
Get-CimInstance Win32_Service |
  Select Name,DisplayName,State,StartMode,Status,ProcessId |
  Sort DisplayName | ConvertTo-Json
```

Each row (`ServiceInfo`) carries **Name**, **DisplayName · 顯示名稱**, **State**, **StartMode · 啟動類型**, **Status** and **ProcessId**; `IsRunning` is derived from `State == "Running"`.

- **Filter services… · 篩選服務…** — live `AutoSuggestBox` filtering on display name **or** service name (case-insensitive `Contains`).
- The count line shows **`shown / total` services · 個服務**, and a friendly empty-state ("No services match your filter · 冇服務符合你嘅篩選").
- **Refresh · 重新整理** re-runs the CIM query.

### Per-service actions · 每個服務嘅操作

The actions button opens a `MenuFlyout` driving the standard `*-Service` cmdlets:

| Action | 中文 | Glyph | Command |
|---|---|---|---|
| Start | 啟動 | `0xE768` | `Start-Service -Name '<n>'` |
| Stop | 停止 | `0xE71A` | `Stop-Service -Name '<n>' -Force` |
| Restart | 重啟 | `0xE72C` | `Restart-Service -Name '<n>' -Force` |

**Startup type · 啟動類型** (a submenu → `Set-Service -StartupType`):

| Item | 中文 | `-StartupType` value |
|---|---|---|
| Automatic | 自動 | `Automatic` |
| Manual | 手動 | `Manual` |
| Disabled | 停用 | `Disabled` |

After every action the list reloads and an `InfoBar` reports **Done · 完成** or **Failed · 失敗** with the cmdlet output. If a call fails *and* WinForge is not elevated, the bar shows a targeted hint: "*Start 'Display Name' needs administrator rights · 需要管理員權限*".

> **Safety · 安全**
> Most service control needs administrator rights — on launch, an un-elevated WinForge shows a tip: **"Relaunch WinForge as administrator to start/stop services · 以管理員身分重開 WinForge 先可以啟動／停止服務."** Setting a critical service (e.g. networking, audio, Windows Update infrastructure) to **Disabled** or **Stop**ping it can break Windows features or connectivity. `Stop`/`Restart` use `-Force`, which terminates dependent services too.

---

## 3. Scheduled Tasks · 排程工作

An in-app Task Scheduler — list, search, and run / stop / enable / disable tasks without `taskschd.msc`.

![In-app Scheduled Tasks manager](shots/tasks.png)

> **Source:** `Pages/ScheduledTasksModule.xaml.cs`, `Services/TaskSchedulerManager.cs`

### Listing · 清單

Tasks are listed with the Scheduler PowerShell module:

```
Get-ScheduledTask |
  Select TaskName,TaskPath,State,Author |
  Sort TaskPath,TaskName | ConvertTo-Json
```

Each `TaskInfo` row shows **TaskName · 工作名稱**, **TaskPath · 路徑**, **Author · 作者**, and a bilingual **State** badge:

| Raw state | 顯示 |
|---|---|
| Ready | 就緒 |
| Running | 執行中 |
| Disabled | 已停用 |
| Queued | 排隊中 |
| Unknown | 未知 |

`IsDisabled` is derived from `State == "Disabled"`; `Full` is `TaskPath + TaskName`.

- **Filter tasks (e.g. Appraiser, Consolidator)… · 篩選工作** — live filter on task name **or** path (case-insensitive). Those example names hint at the kind of telemetry/compatibility tasks people come here to disable.
- Count line: **`shown / total` tasks · 個工作**, with an empty-state.
- **Refresh · 重新整理** re-queries.

### Per-task actions · 每個工作嘅操作

The actions button opens a `MenuFlyout`. Each item passes both `-TaskName` and `-TaskPath` (single-quotes are escaped) so identically-named tasks in different folders are addressed precisely:

| Action | 中文 | Glyph | Command |
|---|---|---|---|
| Run | 執行 | `0xE768` | `Start-ScheduledTask` |
| Stop | 停止 | `0xE71A` | `Stop-ScheduledTask` |
| Enable | 啟用 | `0xE73E` | `Enable-ScheduledTask` |
| Disable | 停用 | `0xE711` | `Disable-ScheduledTask` |

As with Services, every action reloads the list and reports **Done · 完成** / **Failed · 失敗** in an `InfoBar`, with a "needs administrator rights · 需要管理員權限" hint when a non-elevated call fails.

> **Safety · 安全**
> On launch, an un-elevated WinForge shows: **"Relaunch WinForge as administrator to change protected tasks · 以管理員身分重開 WinForge 先可以改受保護嘅工作."** Many built-in maintenance tasks (defrag, restore points, Windows Update orchestration) are scheduled tasks — **disabling** them stops that maintenance from running. **Run**ning a task executes its action immediately, regardless of its normal trigger. Disabling is reversible (just **Enable** it again).

---

## 4. Event Viewer · 事件檢視器

An in-app Event Viewer that wraps `Get-WinEvent` — browse the **System / Application / Security / Setup** logs with a level filter and a full-message detail pane, replacing `eventvwr.msc`.

![In-app Event Viewer with log/level filters and detail pane](shots/events.png)

> **Source:** `Pages/EventViewerModule.xaml.cs`, `Services/EventLogService.cs`

### Choosing what to read · 揀睇咩

Three controls at the top build the query:

- **Log** — a combo of **System · Application · Security · Setup**.
- **Level · 層級** — a combo mapping to a `Get-WinEvent` level clause:

| Menu item | 中文 | Maps to | `Level=` |
|---|---|---|---|
| All levels | 所有層級 | `all` | (no clause) |
| Errors | 錯誤 | `error` | `1,2` (Critical + Error) |
| Warnings+ | 警告以上 | `warn` | `1,2,3` (+ Warning) |
| Information | 資訊 | `info` | `4` |

- **Count box** — how many events to pull (`-MaxEvents`, default 100).

These build a query like:

```
Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2,3} -MaxEvents 100
  | Select Time,Id,Level,Provider,Message | ConvertTo-Json -Depth 3
```

Changing any of the three (`Query_Changed`) re-runs the query against Windows.

### The list & detail pane · 清單同詳情

Each `EventRow` becomes a list row with columns **Time · 時間**, **Level · 層級**, **ID**, **Source · 來源** (provider) and the first line of the **Message · 訊息**. Levels are colour-coded:

- **Critical / Error** → red (`#E81123`)
- **Warning** → amber (`#B88A00`)
- everything else → the theme's secondary text brush

The message column header live-updates to **"Message — N shown · 訊息 — 顯示 N 條."** Selecting a row fills the **detail pane**: a header line of `Level · ID · Source · Time` plus the **complete, untruncated** message body.

### In-memory filter · 即時篩選

**Filter by provider, message or ID… · 用來源、訊息或 ID 篩選…** filters the already-fetched rows client-side (case-insensitive `Contains` across provider, full message, and the ID string) — no re-query, instant narrowing.

> **Safety · 安全**
> The Event Viewer is **read-only** — it never writes or clears logs. The one caveat is the **Security** log: it requires elevation, so on an empty result the module shows **"The Security log needs administrator rights — relaunch WinForge as admin · 安全記錄要管理員權限."**

---

## Why "in-app" matters · 點解要喺 app 入面做

All four modules deliberately avoid shelling out to the legacy MMC snap-ins. The benefits:

- **Bilingual everywhere** — every column, state, action and error is English + 粵語, which the `.msc` consoles never are.
- **One consistent surface** — same filter box, same `InfoBar` result pattern, same elevation hints across Services, Tasks and Events.
- **Honest about admin** — instead of a UAC wall mid-action, each page tells you up front when elevation is required, and explains *which* action failed and *why* when it does.

For low-level system surfaces that pair naturally with these, see **[[Module-Registry-and-Devices]]** (registry editor + device manager).

---

_Part of [[Home]] · WinForge wiki._