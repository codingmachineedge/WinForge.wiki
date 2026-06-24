# Media & Capture · 媒體與擷取

WinForge bundles a full media workbench into one app: an **ffmpeg/ffprobe** front-end for converting, trimming, GIF-making and inspection; a desktop **screen recorder**; a **Capture Studio** for region recording, instant snips and OCR; a screen **colour picker**; a SAPI **read-aloud / voice** tool; and an **imaging & game** corner that flashes Raspberry Pi SD cards and runs a Minecraft world downloader. Everything runs **in-app, no redirects** — the toggles and buttons really drive ffmpeg, the Windows OCR engine, the SAPI synthesizer and raw disk I/O.
> 呢一頁將 WinForge 入面幾個媒體相關模組擺埋一齊講：用 ffmpeg 做轉檔／剪裁／GIF、螢幕錄影、擷取工作室（區域錄影＋截圖＋OCR）、螢幕取色、文字轉語音，同埋燒 SD 卡 / Minecraft 工具。全部喺 app 內做，唔會跳走。

![Media module — ffmpeg convert, trim, GIF, frame grab, plus ~60 advanced operations](shots/media.png)

> **Safety · 安全** — Some tools here touch real hardware and overwrite files. ffmpeg always runs with `-y` (it **overwrites the output without prompting**). The Raspberry Pi imager performs **raw disk writes that erase an entire drive** and requires administrator rights plus a typed confirmation. Read each section's callout before using.

---

## At a glance · 模組一覽

| Module · 模組 | What it does · 功能 | Engine · 引擎 |
|---|---|---|
| **Media · 媒體** | Convert / trim / GIF / frame / probe + ~60 catalog ops | `ffmpeg` + `ffprobe` |
| **Screen Recorder · 螢幕錄影** | Record the whole desktop to MP4 (H.264) | `ffmpeg` `gdigrab` |
| **Capture Studio · 擷取工作室** | Region record → MP4/GIF · snip → clipboard · OCR | `ffmpeg` + `Windows.Media.Ocr` + GDI |
| **Color Picker · 螢幕取色** | Grab any on-screen pixel, copy HEX/RGB/HSL | GDI `GetPixel` + low-level mouse hook |
| **Voice & Read-Aloud · 語音朗讀** | TTS playback + export to WAV | `System.Speech` (SAPI) |
| **Imaging & game tools · 燒錄與遊戲工具** | SD-card / Raspberry Pi imager + Minecraft world downloader | Raw `\\.\PhysicalDriveN` I/O · `java` / Maven |

All six share the same bilingual chrome — every label resolves through `Loc.I.Pick(en, zh)`, so the whole surface flips between **English** and **粵語** live with the language toggle.

---

## 1. Media · 媒體

The Media module (`MediaModule`) is a thin, friendly wrapper over **ffmpeg** and **ffprobe** for the file you select. It works whether or not WinForge is elevated, and Browse uses the Win32 file dialogs (`FileDialogs.OpenFileAsync` / `SaveFileAsync`).

### Engine detection & auto-install · 引擎偵測同自動安裝

If ffmpeg is not on `PATH`, the page shows a warning **InfoBar**:

- **ffmpeg not found · 搵唔到 ffmpeg** — with a one-click action button that runs `winget install Gyan.FFmpeg` (`EngineBars.AutoInstallButton("Gyan.FFmpeg", …)`), then re-scans (`MediaService.Rescan`) so the just-installed binary is found without restarting.

`MediaService` resolves `ffmpeg.exe` by walking each `PATH` entry, and finds `ffprobe.exe` as a sibling of ffmpeg before falling back to `PATH`.

### Picking files · 揀檔

- **Open… · 開啟…** — chooses the **Input** file. Accepted extensions: `.mp4 .mkv .mov .avi .webm .m4v .wmv .flv .mp3 .wav .flac .aac .m4a .ogg .opus`. As soon as you pick an input, the page auto-runs an `ffprobe` probe and shows the media info.
- **Save as… · 另存…** — chooses the **Output** file (`.mp4 .mp3 .gif .wav .webm .mkv .png`). Most quick actions auto-derive an output **beside the input** instead, so you rarely need this.

The selected paths live in `AppState.CurrentMediaInput` / `CurrentMediaOutput`, shared across the media-related pages.

### Quick conversions · 快速轉檔

One-tap buttons, each a real ffmpeg command. The output is written next to the input with a derived suffix:

| Button · 按鈕 | Output suffix | ffmpeg arguments |
|---|---|---|
| **To MP4 · 轉 MP4** | `.converted.mp4` | `-c:v libx264 -c:a aac -movflags +faststart` |
| **To WebM · 轉 WebM** | `.webm` | `-c:v libvpx-vp9 -b:v 0 -crf 32 -c:a libopus` |
| **To MKV · 轉 MKV** | `.mkv` | `-c copy` (remux, no re-encode) |
| **Extract MP3 · 抽 MP3** | `.mp3` | `-vn -c:a libmp3lame -q:a 2` |
| **Extract WAV · 抽 WAV** | `.wav` | `-vn -c:a pcm_s16le` |
| **GIF** | `.gif` | `-vf "fps=12,scale=480:-1:flags=lanczos"` |
| **Compress · 壓細** | `.compressed.mp4` | `-c:v libx264 -crf 28 -c:a aac` |
| **Mute · 靜音** | `.muted.mp4` | `-c:v copy -an` |
| **Normalize audio · 正規化音量** | `.norm.mp4` | `-af loudnorm -c:v copy` |
| **Info · 資訊** | — | `ffprobe -hide_banner -i {in}` |

Each run shows a live **Running ffmpeg…** spinner and then the trimmed tail of ffmpeg's output (last ~4000 chars) with a **✓ Done** / **✗ Failed** header.

### Trim · 剪裁

Two text boxes take **start** and **length** in `HH:MM:SS` (defaults `00:00:00` start, `00:00:10` length):

- **Trim (no re-encode) · 剪裁（唔重編碼）** — `-ss {start} -i {in} -t {dur} -c copy …` → `.trimmed<ext>`. Stream-copy, near-instant.
- **Trim (re-encode) · 剪裁（重編碼）** — `-ss {start} -i {in} -t {dur} -c:v libx264 -c:a aac -movflags +faststart …` → `.trimmed.mp4`. Frame-accurate.

### GIF / frame · GIF／畫格

- **Make GIF · 整 GIF** — uses the **fps** and **width** number boxes (defaults 12 fps · 480 px): `-vf "fps={fps},scale={w}:-1:flags=lanczos"` → `.gif`.
- **Grab frame · 擷取畫格** — `-ss {start} -i {in} -frames:v 1` → `.frame.png` (a single still at the trim-start time).

### Advanced operations · 進階操作 (~60)

Below the quick tools is a searchable list (filter box: **Filter operations… · 篩選操作…**) of **60** catalog operations from `MediaOperations`, each rendered as a `TweakCard`. They are grouped into six families of 12:

| Family · 類別 | Examples · 例子 |
|---|---|
| **Video · 影片** | To MP4 (H.264 / H.265), WebM VP9, MKV, MOV, AVI, remux-copy, faststart, CRF 23, bitrate 2 Mbps, constant 30 fps, downscale 720p |
| **Audio · 聲音** | Extract MP3 / AAC / WAV / FLAC / Opus / OGG, bitrate 192k, to mono, 44.1 kHz, loudnorm, +50 % volume, mute |
| **Edit · 編輯** | Trim first 30 s, start at 10 s, cut 5–15 s, scale 1080/720/480p, centre-crop square, rotate 90° CW/CCW, hflip, 2× speed, 30 fps |
| **Image/GIF · 圖／GIF** | Make GIF, HQ palette GIF, frame at 5 s/10 s, thumbnail, frames every 1 s, WebP, animated WebP, contact sheet, first frame, poster, small GIF |
| **Filters · 濾鏡** | Denoise (hqdn3d), sharpen (unsharp), fade in/out, brightness & contrast (eq), grayscale, deshake |
| **Probe · 檢視** | `-show_format`, `-show_streams`, duration, resolution, video codec, audio codec (all via ffprobe, output only) |

The probe operations set `useProbe: true` and don't need an output file; everything else writes to the chosen output. Operations carry bilingual names, descriptions and keywords so the filter box matches either language.

---

## 2. Screen Recorder · 螢幕錄影

![Screen Recorder — full-desktop capture to MP4 with a live timer](shots/recorder.png)

`ScreenRecorderModule` records the **whole desktop** — including File Explorer and the Start menu, which **Xbox Game Bar can't capture** — to an MP4 (H.264). Video only for now.

**How it works · 點做:** the recorder wraps ffmpeg's `gdigrab`:

```
-y -f gdigrab -framerate {fps} -i desktop -c:v libx264 -preset ultrafast -pix_fmt yuv420p "<out>"
```

- **Frame rate (fps) · 幀率** — clamped to 5–60.
- **Save to · 存去** — defaults to a timestamped file in **My Videos** (`WinForge-yyyyMMdd-HHmmss.mp4`); **Change… · 更改…** opens a save dialog.
- **● Record · 開始錄影** starts; a red **REC mm:ss** dot + timer ticks live.
- **■ Stop · 停止** sends `q` on ffmpeg's stdin so the file finalises cleanly (not a kill), then surfaces **Saved** with the path. A fresh filename is prepared for the next take.

It shares the same **ffmpeg not found** auto-install bar as the Media module.

> **Safety · 安全** — The recorder captures everything visible on your desktop, including notifications and private windows. ffmpeg writes with `-y`, so an existing file at the target path is overwritten.

---

## 3. Capture Studio · 擷取工作室

![Capture Studio — region record, instant snip and OCR](shots/capture.png)

`CaptureStudioModule` is the most feature-dense capture surface. It combines three tools on one page, all in-app (`ffmpeg` + `Windows.Media.Ocr` + GDI), with a shared transparent region selector.

### The region selector · 區域選擇覆蓋層

Every "drag a rectangle" action calls `RegionSelector.PickRegion()` — a pure-Win32 layered, topmost, dimmed full-virtual-desktop overlay with a crosshair cursor and a bright-yellow live selection box. It works over Explorer/Start and across **every monitor**, returns the rectangle in **physical pixels**, and rounds width/height to even numbers (needed for `yuv420p`). **Esc or right-click cancels.**

### Region screen-record → MP4 / GIF · 區域螢幕錄影

Click **● Record region · 錄影區域**, drag a rectangle, and it records just that area:

```
-y -f gdigrab -framerate {fps} -offset_x {x} -offset_y {y} -video_size {w}x{h} -i desktop -c:v libx264 -preset ultrafast -pix_fmt yuv420p "<out>"
```

- **Frame rate (fps)** and a timestamped MP4 output (same My-Videos default + **Change…**).
- **Also make a GIF · 順手整 GIF** — on Stop, additionally builds a **high-quality two-pass GIF** (15 fps) using `palettegen=stats_mode=diff` then `paletteuse=dither=bayer:bayer_scale=3`, scaled to 720 px wide, into a `.gif` beside the MP4.
- **■ Stop · 停止** finishes ffmpeg gracefully (`q` on stdin) before any GIF pass.

### Instant snip → clipboard · 即時截圖

**Snip to clipboard · 截圖入剪貼簿** drags a rectangle and grabs it via GDI (`BitBlt` with `CAPTUREBLT`), encodes a PNG, and puts it **straight on the clipboard** (`Clipboard.SetContent` + `Clipboard.Flush`, so the image survives the temp file being deleted). A preview appears, and **Save as PNG… · 存做 PNG…** writes it to disk. Paste anywhere immediately.

### OCR — text from a region or image · OCR 認字

Powered by **`Windows.Media.Ocr`** (no external tool):

- **OCR a region · OCR 一個區域** — drag a rectangle; the on-screen text is recognised and copied to the clipboard.
- **OCR an image file… · OCR 一個圖檔…** — pick a `.png .jpg .jpeg .bmp .gif .tiff`; text is recognised and copied.

The engine prefers a **Traditional Chinese** recognizer, then Simplified, then your user-profile default. The page lists **Installed OCR languages · 已安裝 OCR 語言** and, if no `zh-*` recognizer is present, shows guidance:

> **No Chinese OCR recognizer · 未有中文 OCR 辨識器** — add the language in **Settings › Time & language › Language & region** (include the optional text-recognition feature). English and other installed languages still work.

> **Safety · 安全** — Snip and OCR copy whatever you select onto the clipboard and (for OCR file mode) read the image you choose. Region recording writes MP4/GIF with ffmpeg's `-y` overwrite.

---

## 4. Color Picker · 螢幕取色

![Color Picker — grab any on-screen pixel and copy HEX / RGB / HSL](shots/colorpicker.png)

`ColorPickerModule` is a PowerToys-style screen colour picker. Click **Pick from screen · 螢幕取色**, then click **anywhere** on screen to sample that pixel.

**How it works · 點做:** `ColorPickService` installs a global **low-level mouse hook** (`WH_MOUSE_LL`). While picking, it reads the pixel under the cursor live (`GetPixel` on the screen DC) and updates a preview swatch; a **left-click swallows the click** and locks the colour in; a **right-click cancels**.

For each picked colour it shows and lets you copy:

| Format | Example | Source |
|---|---|---|
| **HEX** | `#2D7D46` | `ColorPickService.Hex` |
| **RGB** | `rgb(45, 125, 70)` | — |
| **HSL** | `hsl(137, 47%, 33%)` | `ColorPickService.Hsl` |

- **Recent · 最近** — a swatch history (up to 16); click any swatch to re-load it, hover for its HEX.
- **Apply · 套用** — type a 6-digit hex (with or without `#`) to set the colour manually.
- Copy buttons place the text on the clipboard.

The hook is always released when picking ends or the page unloads, so it never lingers.

---

## 5. Voice & Read-Aloud · 語音朗讀

![Voice & Read-Aloud — SAPI text-to-speech with voice, speed and volume, plus WAV export](shots/voice.png)

`VoiceModule` reads any text aloud using the **built-in Windows SAPI engine** via `System.Speech` — 100 % in-app, no redirects.

- **Voice · 語音** — a dropdown of every installed, enabled voice (`GetInstalledVoices`), shown as e.g. *"Microsoft Zira (en-US, Female)"*. If none are found, a bar points you to **Settings → Time & language → Speech**.
- **Speed (-10 … +10) · 速度** — maps to `SpeechSynthesizer.Rate`.
- **Volume (0 … 100) · 音量** — maps to `SpeechSynthesizer.Volume`.

Actions:

| Button · 按鈕 | Behaviour · 行為 |
|---|---|
| **Play · 播放** | `SpeakAsync` to the default audio device; cancels any current playback first. |
| **Stop · 停止** | `SpeakAsyncCancelAll` + disposes the synthesizer. |
| **Export WAV… · 匯出 WAV…** | Renders the text to a `.wav` file on a background thread (`SetOutputToWaveFile` + blocking `Speak`). |

Button state tracks playback via the `SpeakingChanged` event, so Play/Export are disabled while speaking and Stop is enabled only then.

---

## 6. Imaging & game tools · 燒錄與遊戲工具

![Imaging & game tools — Raspberry Pi SD-card imager and Minecraft world downloader](shots/imaging.png)

`ImagingGameModule` has **two tabs**: a Raspberry Pi / SD-card imager and a Minecraft world downloader. Both run in-app.

### Tab 1 — Raspberry Pi Imager · 樹莓派燒錄

A raw SD-card writer (`ImagingService`) with heavy guard rails.

> **Safety · 安全** — **DANGER — raw disk write · 危險 — 原始磁碟寫入.** Writing an image **ERASES the entire selected disk**. The **system/boot disk is never offered** and is hard-refused even if forced. The write needs **administrator rights** (it offers to relaunch elevated) and a **typed disk-number confirmation**.

The flow:

1. **Choose the OS image (.img / .iso) · 揀 OS 映像** — also accepts `.bin .raw .wic`; the file size is shown.
2. **Choose the target SD card · 揀目標 SD 卡** — disks are enumerated via PowerShell (`Get-Disk` + `Get-Partition`), capturing model, size, bus type, removable/system/boot flags and the drive letters each disk hosts. By default **only removable, non-system, non-boot disks** are listed; **Show all disks (advanced) · 顯示全部磁碟** reveals fixed disks, with system disks tagged **⚠SYSTEM** and unwritable.
3. **Write image… · 燒錄映像** — checks the image fits, refuses system/boot disks, then opens a **confirmation dialog you can only accept by typing the disk number**. Under the hood it:
   - Locks + dismounts every hosted volume (`FSCTL_LOCK_VOLUME` / `FSCTL_DISMOUNT_VOLUME`),
   - Opens `\\.\PhysicalDriveN` with `FILE_FLAG_NO_BUFFERING | FILE_FLAG_WRITE_THROUGH`,
   - Re-verifies the device length at the metal (`IOCTL_DISK_GET_LENGTH_INFO`),
   - Streams the image in 4 MiB sector-aligned blocks with a live byte/percent progress bar,
   - Unlocks the volumes in a `finally`.

**Pre-seed Pi boot config (after flashing) · 預設樹莓派啟動設定** — after writing, re-insert the card; its FAT boot partition appears as a drive letter. `SeedBootConfig` can write, onto that partition:

| Option · 選項 | File written · 寫入嘅檔 |
|---|---|
| **Enable SSH · 開啟 SSH** | empty `ssh` file |
| **Wi-Fi (SSID / password / country) · Wi-Fi** | `wpa_supplicant.conf` (country defaults to `GB`) |
| **First user + password · 第一個使用者** | `userconf.txt` with a **SHA-512 crypt (`$6$`)** password hash |

### Tab 2 — Minecraft world downloader · Minecraft 世界下載

Integrates the local **`minecraft-world-downloader`** GitHub repo (`MinecraftService`) and runs it as a headless proxy.

**Engine — repo + JDK · 引擎:**
- **Locate repo… · 指定 repo…** — points at the repo folder (must contain `pom.xml`); WinForge also auto-searches common GitHub roots and the expected `…\Documents\GitHub\minecraft-world-downloader`.
- **Build jar · 建置 jar** — runs `mvn -q -DskipTests package` (with `JAVA_HOME` pointed at the located JDK) to produce `target\world-downloader.jar`, streaming the build log.
- **Install JDK · 安裝 JDK** — `winget install Microsoft.OpenJDK.21`. Java is located via `JAVA_HOME`, `PATH`, or common install roots (Adoptium / Microsoft / Oracle / Zulu).

**Run the downloader (proxy) · 執行下載器:** start a tracked `java -jar … --no-gui` process with:

| Field · 欄位 | Flag |
|---|---|
| **Server · 伺服器** | `-s` |
| **Local port · 本機 port** (default 25565) | `-l` |
| **World output · 世界輸出** | `-o` |
| **Extended render · 延伸視距** | `-r` (when > 0) |
| **Auto-open containers (experimental) · 自動開啟容器** | `--auto-open-containers` |

**Start · 開始** launches the proxy and streams stdout/stderr to a **live log**; then you connect Minecraft to `localhost:<port>` and the explored world is saved to the output folder. **Stop · 停止** kills the whole process tree. **Open folder · 開資料夾** opens the world output directory.

> **Safety · 安全** — Building runs Maven and installing the JDK runs winget; both download from the network. The proxy listens on a local port and writes world data to the folder you choose.

---

## Related · 相關

- [[Home]] — back to the WinForge wiki index.

---

_Part of [[Home]] · WinForge wiki._
