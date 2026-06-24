# Storage & Files · 儲存與檔案

WinForge bundles a complete in-app file-management workbench so you rarely have to reach for WinDirStat, PowerRename, or a third-party duplicate cleaner. Six modules cover **disk-usage analysis**, **drive health & disk images**, a **content-hash duplicate finder**, **bulk file operations**, **batch rename with live preview**, and a **font manager** — all written in pure C#, running off the UI thread, with no shelling out to other apps for the core work. Every module is fully bilingual (English + 粵語).

呢一頁講晒 WinForge 嘅檔案工具：磁碟分析、磁碟機總覽同磁碟映像、重複檔案搜尋、批次檔案操作、批次改名同字型管理。全部喺 app 入面做，刪除一律入回收筒，可以還原。

![Disk Analyser showing folder sizes with percentage bars](shots/disk.png)

> **Safety · 安全**
> The destructive actions on this page are designed to be reversible or guarded. **Deletes go to the Recycle Bin** (via `SHFileOperation` with `FOF_ALLOWUNDO`), not permanent erase. **Move / Flatten / Organise / Recycle** in Bulk Ops always show a confirmation dialog first. **Drive format / VHD creation and machine-wide font install need administrator rights.** Always check the preview/match count before you act. 刪除一律入回收筒，可以還原；移動、攤平、整理同回收前都有確認框；磁碟格式化、VHD 同全機字型安裝需要管理員權限。

---

## 1 · Disk Analyser · 磁碟分析

A pure-C# disk-usage analyser in the spirit of **WinDirStat / TreeSize**, but fully in-app and off-thread. Point it at a folder, and it shows the size of every immediate child with a proportional bar, a percentage of the total, and a human-readable size. Click a folder row to drill in; use **Up** to go back to the parent.

`DiskAnalyzerModule` + `DiskAnalyzer`：撳資料夾入去再睇，每個子項目都有大細、百分比同長條。

### Two scan modes · 兩種掃描模式

| Mode · 模式 | What it does | Source |
|---|---|---|
| **By folder · 按資料夾** | Sizes each immediate subfolder (recursive) plus loose files in the current folder, sorted largest first | `DiskAnalyzer.ByChild` |
| **Largest files · 最大檔案** | Walks the whole tree (`SearchOption.AllDirectories`) and returns the **top 200** biggest individual files | `DiskAnalyzer.LargestFiles(folder, 200, …)` |

### How it works · 點運作

- **`DirSize`** recurses through every subfolder, summing `FileInfo.Length`, and silently skips files/folders it can't read (access-denied or unreadable files are ignored rather than aborting the scan).
- Sizes render as proportional bars (max width **240px**), with each row's percentage computed against the total of the listing. The status line reports e.g. `42 items · 8.3 GB total`.
- Progress is streamed live: **By folder** shows `Sizing… <name>`, **Largest files** shows `Scanning… <count>` (it reports every 2,000 files enumerated).
- Folder rows get a folder glyph; file rows a document glyph. Only folder rows are clickable for drill-in.

### Recycle from the analyser · 喺分析器回收

Select any row and hit **Recycle selected · 回收選取**. It shows the file name + size in a confirmation dialog, then sends it to the Recycle Bin via `BulkFileOps.Recycle` and re-scans. Handy for nuking one giant file you just found.

---

## 2 · Drives · 磁碟機

![Drives overview with used/free bars per volume](shots/drives.png)

The **Drives · 磁碟機** module (`DrivesModule` + `DriveService`) gives an at-a-glance overview of every volume returned by `DriveInfo.GetDrives()`, plus disk-image mounting and VHD creation.

### Drive overview · 磁碟機總覽

Each ready drive shows:

- A type glyph (fixed disk, **CDRom**, **Removable**, or **Network**).
- Title: drive letter + volume label (`Local Disk · 本機磁碟` if unlabelled).
- Sub-line: `<Format> · <Type> · <used>% used`, e.g. `NTFS · Fixed · 67% used`.
- Free/total text: `120.4 GB free of 465.7 GB`.
- A **used-space bar** (track width 300px). The bar turns **critical red** (`SystemFillColorCriticalBrush`) when usage hits **≥ 90%**, otherwise it uses the accent colour.

Drives that aren't ready (empty optical drive, disconnected removable) show `<Type> · not ready · 未就緒` with no bar. **Refresh · 重新整理** re-reads everything.

### Disk images & VHDs · 磁碟映像同 VHD

| Action · 操作 | What it does | Backing command |
|---|---|---|
| **Mount image… · 掛載映像…** | Pick a `.iso` / `.vhd` / `.vhdx` / `.img` and mount it | `Mount-DiskImage -ImagePath …` |
| **Dismount image… · 卸載映像…** | Pick the same image and eject it | `Dismount-DiskImage -ImagePath …` |
| **Create VHD… · 建立 VHD…** | Save dialog → choose size (GB) and dynamic vs fixed | `New-VHD -Path … -SizeBytes <N>GB -Dynamic\|-Fixed` |

The **Create VHD** dialog offers a **Size (GB)** spinner (1 – 65,536 GB) and a **Dynamically expanding · 動態擴充** checkbox (on by default; unchecking it creates a fixed-size VHD). Paths are single-quote-escaped before being passed to PowerShell.

> **Safety · 安全**
> Mount/dismount/VHD all run through native cmdlets and **may require administrator rights**. If an operation fails while WinForge is not elevated, the result bar says e.g. *"Create VHD may need administrator rights · 建立 VHD可能需要管理員權限"* — relaunch as admin and retry. (This module does **not** format or wipe partitions; it only mounts images and creates new VHD files.)

---

## 3 · Duplicate Finder · 重複檔案搜尋

![Duplicate finder grouping byte-identical files](shots/duplicates.png)

`DuplicatesModule` + `DuplicateFinder` find **byte-identical** files and let you reclaim the wasted space — with **no false positives**, because matching is content-based, not name-based.

### Two-stage matching · 兩階段比對

1. **Group by size first** (cheap): only files that share an exact byte length are candidates. Zero-byte files are skipped.
2. **Hash only the candidates** with **SHA-256** (`SHA256.HashData` over the file stream). Files with an identical hash are grouped as true duplicates. Locked/unreadable files are skipped silently.

Because two different files can't share a SHA-256 hash in practice, every reported group is genuinely identical — safe to delete extras.

### The results table · 結果

- Groups are sorted by **most wasted space first** (`Size × (count − 1)`).
- Within each group, the **first file is the keeper** — labelled `Group N (keep) · 組 N（留）` — and the rest are flagged redundant.
- **Redundant copies are pre-checked** so you can reclaim space in one click while the original stays put.
- An optional **Subfolders · 子資料夾** checkbox controls recursive scanning.
- Status line: `12 groups · 28 redundant · 3.4 GB reclaimable · 可回收`. Hashing progress streams as `Hashing… <n>`.

### Reclaiming space · 回收空間

**Recycle checked · 回收已勾選** confirms the count, then sends the checked copies to the Recycle Bin and re-scans. Nothing is permanently deleted.

> **Safety · 安全**
> Only the copies you keep checked are touched, and they go to the Recycle Bin — restore from there if you change your mind. The keeper in each group is never pre-checked. 只有你勾選嘅副本會入回收筒，每組嘅「留」唔會預先勾選。

---

## 4 · Bulk File Ops · 批次檔案操作

![Bulk file ops matching files by pattern](shots/bulkops.png)

`BulkOpsModule` + `BulkFileOps` match a set of files by pattern, show a **live preview list with a running count**, and then apply one of five operations. Editing the pattern, switching match mode, or toggling **Subfolders** instantly re-computes the matches (`Recompute`).

### Match modes · 比對模式

| Mode · 模式 | Pattern example | Behaviour |
|---|---|---|
| **Wildcard · 萬用字元** | `*.jpg` | Standard Windows wildcard via `Directory.EnumerateFiles` |
| **Regex · 正則** | `^IMG.*` | .NET regex against the **file name**, case-insensitive |
| **Extension · 副檔名** | `png` or `.png` | Exact extension match (leading dot optional) |

A **Source · 來源** folder is required; a **Target · 目標** folder is required for copy/move. **Subfolders · 包括子資料夾** makes matching recursive.

### Operations · 操作

| Button · 按鈕 | What it does | Confirm? |
|---|---|---|
| **Copy → target · 複製 → 目標** | Copies matched files into the target | No |
| **Move → target · 移動 → 目標** | Moves matched files into the target | Yes |
| **Recycle · 放入回收筒** | Sends matched files to the Recycle Bin | Yes |
| **Flatten · 攤平** | Moves matched files up into the source **root** (collapses the tree) | Yes |
| **Organise by type · 按類型整理** | Moves each file into a subfolder named after its uppercased extension (`JPG\`, `PDF\`, `_noext\`) | Yes |

### Collision-safe by design · 防撞名

- Copy/Move/Flatten/Organise all route destination names through a **`Unique()`** helper that appends ` (1)`, ` (2)`, … when a name already exists — **nothing gets silently overwritten**.
- **Recycle** uses the same reversible `SHFileOperation` path as the rest of the suite.
- Flatten skips files already in the root (counts them as done), so it's idempotent.
- Every operation reports `Copied: 14 ok, 0 failed · 成功 14，失敗 0` and refreshes the match list afterward.

> **Safety · 安全**
> Four of the five operations *move or delete* files, so each pops a confirmation dialog showing the count (`Move 14 file(s)? · 移動 14 個檔案？`) before proceeding. Recycle is reversible; Copy is the only non-destructive op. Always glance at the match count first. 移動／攤平／整理／回收前都會問你；只有複製唔會改動原檔。

---

## 5 · Batch Rename · 批次改名

![Batch rename with live preview and conflict highlighting](shots/rename.png)

A **PowerRename-style** batch renamer (`RenameModule` + `RenameEngine`), fully in-app. Pick a folder, type a find & replace, and watch a **live two-column preview** (old name → new name) update as you type — *before* anything is committed.

### Options · 選項

| Option · 選項 | Effect |
|---|---|
| **Regex · 正則** | Treats *Find* as a .NET regex (replacement supports `$1` groups); plain substring otherwise |
| **Case sensitive · 區分大小寫** | Matches case exactly (otherwise case-insensitive) |
| **Include extension · 包括副檔名** | Find/replace runs over the **whole** file name; off = name part only, extension preserved |

### Live preview & conflict detection · 預覽同衝突偵測

Each preview row is colour-coded:

- **Unchanged** rows are dimmed (tertiary text).
- **Changed** rows are semibold primary text.
- **Conflict** rows turn **critical red** and are excluded from the apply set.

A name is flagged a conflict when it would be **invalid** (contains characters from `Path.GetInvalidFileNameChars()` or is blank), **duplicate** within the batch (two files resolving to the same final name, case-insensitive), or would **collide with an existing file** not itself being renamed. The count line reads `9 to rename · 2 conflict(s) · 9 個要改 · 2 個衝突`, and **Apply rename** is disabled when there's nothing safe to rename.

### Safe two-phase apply · 兩階段安全套用

On **Apply rename · 套用改名**, conflicting and invalid targets are dropped, then the rename runs in **two phases via temporary `.wtmp` names** — every file is first moved to a unique GUID temp name, then to its final name. This avoids intra-batch collisions (e.g. swapping `a.txt` ⇄ `b.txt`). The result bar reports `9 renamed, 0 failed · 成功 9 個，失敗 0 個` and the list reloads.

> **Safety · 安全**
> Rename is the one operation here that is **not** routed through the Recycle Bin — files are moved in place. The live preview and conflict guard exist precisely so you commit only what you've verified. Conflicts and invalid names are never applied. 改名唔會經回收筒，靠住預覽同衝突偵測保護你；衝突同無效名唔會套用。

---

## 6 · Font Manager · 字型管理

The **Font Manager · 字型管理** module (`FontManagerModule` + `FontService`) installs, previews, and uninstalls fonts entirely in-app, replacing the old Settings redirect.

### Install · 安裝

**Install fonts… (.ttf/.otf) · 安裝字型…** opens a multi-select file picker accepting `.ttf`, `.otf`, `.ttc`, `.otc`, and `.fon`. For each file WinForge:

1. Reads the real **typographic family name** straight from the font's OpenType/TrueType **`name` table** (preferring nameID 16, then 1, then 4; handles `.ttc`/`.otc` collections), falling back to the file name if it can't parse.
2. Copies the file into the install location.
3. Writes a registry value `"<Face> (TrueType|OpenType)"` under the Fonts key.
4. Calls `AddFontResource` and **broadcasts `WM_FONTCHANGE`** so running apps notice the new font.

| Scope · 範圍 | Location | Registry | Admin? |
|---|---|---|---|
| **Per-user (default)** | `%LOCALAPPDATA%\Microsoft\Windows\Fonts` | `HKCU\…\Fonts` | **No UAC** |
| **Machine-wide · 全機安裝（管理員）** | `%WINDIR%\Fonts` | `HKLM\…\Fonts` | **Yes** |

Per-user install needs **no administrator rights** — that's the default. Ticking **Machine-wide (admin) · 全機安裝（管理員）** when WinForge isn't elevated produces a clear error telling you to relaunch as admin or uncheck the box. Existing filenames are never clobbered (a `_1`, `_2`… suffix is added). Results report e.g. `Installed 3 font(s) for your account: Inter, JetBrains Mono`.

### Preview & uninstall · 預覽同移除

- The list shows **only fonts you installed for your user account** (HKCU), sorted by face name, each with its **face name + Kind** (TrueType / OpenType) and full path.
- Each row renders a **live preview in the installed face itself**, using your custom **Preview text · 預覽文字** (default *"The quick brown fox… 香港字型測試"*). Editing the sample re-renders every row.
- **Uninstall · 移除** deletes the registry value, calls `RemoveFontResource`, deletes the file (or leaves it for the next reboot if it's in use), and re-broadcasts `WM_FONTCHANGE`. Locked or admin-only fonts report a friendly *"That font is locked or needs admin to remove · 嗰個字型被鎖住或者要管理員先移到"*.

> **Note · 注意**
> After installing, some already-running apps need a restart before the new font appears in their font pickers, even though WinForge broadcasts `WM_FONTCHANGE`. 裝完之後，有啲程式要重開先見到新字型。

---

## Module map · 模組對照

| Module · 模組 | Page | Service |
|---|---|---|
| Disk Analyser · 磁碟分析 | `DiskAnalyzerModule` | `DiskAnalyzer` |
| Drives · 磁碟機 | `DrivesModule` | `DriveService` |
| Duplicate Finder · 重複檔案搜尋 | `DuplicatesModule` | `DuplicateFinder` |
| Bulk File Ops · 批次檔案操作 | `BulkOpsModule` | `BulkFileOps` |
| Batch Rename · 批次改名 | `RenameModule` | `RenameEngine` |
| Font Manager · 字型管理 | `FontManagerModule` | `FontService` |

### Shared behaviours · 共通行為

- **Reversible deletes everywhere** — every "delete" in this suite is a Recycle-Bin send via `SHFileOperation` + `FOF_ALLOWUNDO`.
- **Off-thread scanning** — disk analysis and duplicate hashing run on `Task.Run` with `IProgress<>` so the UI never freezes.
- **Bilingual to the core** — every label, status line, dialog, and error toggles instantly between English and 粵語 via `Loc.I`.
- **Collision-safe writes** — copy/move/flatten/organise/font-install all de-duplicate destination names instead of overwriting.

For other handy tools that don't fit the Storage & Files bucket, see [[Module-Misc-Utilities]].

---
_Part of [[Home]] · WinForge wiki._