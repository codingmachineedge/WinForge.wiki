# Communications & Home Assistant · 通訊與家居助理

WinForge bundles two "reach out and touch things" modules: a **Communications** deep-link launcher that builds mailto / Outlook drafts and one-click protocol links for Discord, Teams, Telegram, Slack and Phone Link, and a **Home Assistant** client that talks to your HA instance over its documented REST API — rendering templates, running scenes, dimming lights, pushing phone notifications and more. Both are fully in-app: Communications never auto-sends anything (it only opens a draft / compose / dialer), and Home Assistant only acts when you click.

> 兩個「伸手出去」嘅模組：**通訊**深層連結啟動器（砌 mailto／Outlook 草稿，一撳開 Discord、Teams、Telegram、Slack、Phone Link），同埋一個用 REST API 控制 **Home Assistant** 嘅客戶端（跑範本、跑場景、校燈、推手機通知）。兩個都喺 app 內做：通訊永遠唔自動寄（只開草稿／撰寫／撥號），Home Assistant 淨係你撳先郁。

![Communications deep-link launcher and Home Assistant client](shots/comms.png)

---

## Part 1 · Communications · 通訊

The Communications module is a **deep-link launcher**, not a mail client. You fill in native in-app fields, click a button, and WinForge builds the correct URI (`mailto:`, `discord://`, `tg://`, `slack://`, `tel:`, `sms:`) or Outlook command line, then hands it to the registered handler via `ShellExecute`. The guiding rule, repeated all over the source: **everything opens a draft / compose / dialer — nothing is ever sent automatically.**

> 通訊模組係個**深層連結啟動器**，唔係 email client。你喺 app 入面填格、撳掣，WinForge 就砌好正確嘅 URI 或者 Outlook 命令列，再交畀已註冊嘅 handler。原則一句話：**全部只會開草稿／撰寫／撥號介面，永遠唔會自動寄出。**

The page header reads **`Communications · 通訊`**, and a result `InfoBar` at the bottom reports what was launched (or why it failed) after every action.

### How launching works · 點樣啟動

Two helpers in `CommunicationsService` do all the actual launching:

| Helper | What it does · 做啲乜 |
|---|---|
| `LaunchUri(uri)` | Starts a protocol URI through its registered handler (`Process.Start` with `UseShellExecute = true`). Returns a failure `TweakResult` if the string is empty or no handler is registered for the scheme. |
| `LaunchExe(exe, args)` | Starts an executable (i.e. `OUTLOOK.EXE`) with command-line arguments. |

`Enc(...)` is a thin wrapper over `Uri.EscapeDataString` used to URL-encode every query value, so subjects, bodies and message text survive special characters.

### Mail · 信件 (Outlook draft & `mailto:`)

The **Mail (Outlook draft & mailto:) · 信件（Outlook 草稿同 mailto:）** card has fields for **To · 收件人** (comma-separated), **Cc**, **Bcc**, **Subject · 主旨** and **Body · 內文**, plus three launch paths.

| Button | Action | Under the hood |
|---|---|---|
| **Open mailto: draft (default app) · 開 mailto: 草稿（預設 App）** | `OpenMailto(...)` | Builds an RFC 6068 `mailto:` URI via `BuildMailto` (subject/cc/bcc/body URL-encoded; `@` and `,` kept readable in the address list) and launches it in the **default** mail handler. Works with the new Outlook. |
| **New Outlook draft (classic) · 開 Outlook 草稿（傳統）** | `OutlookCompose(...)` | Runs `OUTLOOK.EXE /c ipm.note /m "<mailto query>"`. `/c ipm.note` forces a brand-new message; `/m` carries the recipients + encoded query. Classic Outlook only. |
| **New mail with attachment · 開附件郵件** | `OutlookAttach(...)` | Runs `OUTLOOK.EXE /a "<file>"` (optionally `/m "<to?subject&body>"`). `/a` attaches exactly one file that must exist on disk; classic Outlook only. |

There is also a **Jump to an Outlook folder on launch · 開 Outlook 時跳去資料夾** dropdown that runs `OUTLOOK.EXE /select outlook:<Folder>`. The folder list is `CommunicationsService.OutlookFolders`:

| Value | English | 粵語 |
|---|---|---|
| `Inbox` | Inbox | 收件匣 |
| `Calendar` | Calendar | 行事曆 |
| `Contacts` | Contacts | 連絡人 |
| `Tasks` | Tasks | 工作 |
| `Notes` | Notes | 記事 |
| `Drafts` | Drafts | 草稿 |

#### Classic Outlook detection · 偵測傳統 Outlook

The draft/attach/folder buttons require **classic** `OUTLOOK.EXE` (the new Outlook has no `/c` switch). On load, `ResolveOutlookExe()` tries to find it and an `InfoBar` reports the state:

- **Classic Outlook detected · 偵測到傳統 Outlook** — shows the resolved path.
- **Classic Outlook not found · 揾唔到傳統 Outlook** — tells you to use the `mailto:` button with the new Outlook.

Resolution order is: the `App Paths\OUTLOOK.EXE` registry key (checked under both `HKCU` and `HKLM`), then common Click-to-Run / MSI install locations under `Microsoft Office\root\Office16` (and `Office15` / `Office14`, plus the legacy non-`root` layout) across `ProgramFiles`, `ProgramFiles(x86)` and `ProgramW6432`.

### Discord

| Field / Button | Action | Deep link |
|---|---|---|
| **Server (guild) ID · Server（guild）ID** + **Channel ID (optional) · 頻道 ID（可選）** → **Open channel · 開頻道** | `DiscordChannel(guild, channel)` | `discord://-/channels/<guild>` or `discord://-/channels/<guild>/<channel>` |
| **DM channel ID · 私訊頻道 ID** → **Open DM · 開私訊** | `DiscordDm(id)` | `discord://-/channels/@me/<dmChannelId>` |
| **DMs home · 私訊主頁** | `DiscordDmHome()` | `discord://-/channels/@me` |

A server (guild) ID is required for **Open channel**; the channel ID is optional.

### Microsoft Teams

Teams uses HTTPS `teams.microsoft.com/l/...` deep links — they pre-fill the target but never auto-send.

| Field / Button | Action | Deep link |
|---|---|---|
| **Chat with (UPNs/emails) · 同邊個傾** (+ optional **Topic · 主題名**, **Pre-filled message · 預填訊息**) → **Start chat · 開傾偈** | `TeamsChat(users, topic, message)` | `https://teams.microsoft.com/l/chat/0/0?users=…&topicName=…&message=…` |
| **Call these users · 打俾佢哋** | `TeamsCall(users)` | `https://teams.microsoft.com/l/call/0/0?users=…` |
| **Open meeting form · 開會議表格** | `TeamsMeeting(subject, attendees, start, end, content)` | `https://teams.microsoft.com/l/meeting/new?subject=…&attendees=…&startTime=…&endTime=…` |

The meeting card has **Meeting subject**, **Attendees (emails)**, and separate **Start / End** date + time pickers. The page combines each date + time into an ISO-8601 string (`yyyy-MM-ddTHH:mm:sszzz`) before building the `l/meeting/new` link, so the Teams "New meeting" form opens pre-filled.

### Telegram

| Field / Button | Action | Deep link |
|---|---|---|
| **Share a URL · 分享 URL** + **Text · 文字** → **Share to Telegram · 分享去 Telegram** | `TelegramShare(url, text)` | `tg://msg_url?url=…&text=…` (URL + text) or `tg://msg?text=…` (text only) |
| **Open chat by @username · 開傾偈（@使用者名稱）** + **Post # · 貼文 #** → **Open chat · 開傾偈** | `TelegramResolve(username, post)` | `tg://resolve?domain=<username>[&post=<id>]` |

A leading `@` on the username is stripped automatically. Either a URL or some text is required for sharing.

### Slack

Slack deep links need IDs, not human names — Team IDs look like `Txxxx`, channels `Cxxxx`, users `Uxxxx`.

| Field / Button | Action | Deep link |
|---|---|---|
| **Team ID (Txxxx)** + **Channel ID (Cxxxx)** → **Open channel · 開頻道** | `SlackChannel(team, channel)` | `slack://channel?team=…&id=…` |
| **Team ID** + **User ID (Uxxxx) for DM** → **Open DM · 開私訊** | `SlackDm(team, user)` | `slack://user?team=…&id=…` |
| **Focus workspace · 對焦 workspace** | `SlackOpen(team)` | `slack://open?team=…` |

Open channel and Open DM both require a Team ID plus the channel/user ID; Focus workspace needs only the Team ID.

### Phone Link · 電話連結 (`tel:` / `sms:`)

| Field / Button | Action | Deep link |
|---|---|---|
| **Phone number · 電話號碼** → **Call · 打電話** | `PhoneCall(number)` | `tel:<number>` (RFC 3966) — opens the dialer, never auto-dials |
| **Phone number** + **SMS text · SMS 文字** → **Text (SMS) · 傳 SMS** | `PhoneSms(number, body)` | `sms:<number>[?body=…]` — opens compose, never auto-sends |

Numbers are sanitised by `CleanNumber`, which keeps only digits and the characters `+`, `*`, `#`. These rely on the Windows **Phone Link** app (or another registered `tel:`/`sms:` handler) being installed.

### Pick the default mail / protocol handler · 揀預設 App

Windows blocks apps from silently changing the default handler. The **Open Default apps settings · 開「預設 App」設定** button is the one place the module deliberately opens a Settings page — it launches `ms-settings:defaultapps` so you can reassign the `mailto`, `discord`, `tg`, `msteams` and `slack` handlers yourself.

> **Safety · 安全**
> Communications never sends, dials, or texts on its own — every button opens a draft, compose window, or dialer that *you* then confirm. The `mailto:`-style buttons require a registered handler for each scheme; if none exists, the result bar reports "no handler for this scheme". The Outlook draft / attach / folder buttons only work with **classic** `OUTLOOK.EXE`. The `/a` attachment path requires a file that actually exists on disk.

---

## Part 2 · Home Assistant · 家居助理

The Home Assistant module is an in-app REST client for your own HA instance. It uses `HttpClient` with a **long-lived access token**, and the endpoints are verified against `developers.home-assistant.io/docs/api/rest`. There is no redirect — template rendering, config checks, restarts, history plots, scene runs, light/climate control, notifications, camera snapshots, calendars and the error log all run inside WinForge against the real `/api/...` endpoints.

> Home Assistant 模組係個 app 內 REST client。用 `HttpClient` 加一個 **long-lived access token**，所有 endpoint 都對返官方 REST 文件。冇 redirect — 跑範本、驗 config、重啟、畫歷史、跑場景、控制燈同冷氣、推通知、影鏡頭、睇日曆同錯誤記錄，全部喺 app 內對住真嘅 `/api/...` 做。

The page header reads **`Home Assistant · 家居助理`**. The body is a **Connection** card followed by a `Pivot` with nine tabs.

### Connection · 連線設定

Set your HA **base URL** and **long-lived token** once. `SaveConfig` trims the URL (stripping a trailing slash) and persists both via `SettingsStore` (keys `ha.baseUrl` and `ha.token`), so they survive restarts. The token box is a password field.

- **Save · 儲存** — `SaveCfg_Click` persists the config and echoes the normalised base URL.
- **Test · 測試** — `Test_Click` saves first, then `Ping()` (`GET /api/`) verifies the URL + token. Success shows **Connected · 連得到** with the `{"message":"API running."}` body; failure shows the HTTP status.

Every other action is gated by a `Guard(...)` check: if no base URL + token are set, it shows **Set the base URL and token first · 請先填 base URL 同權杖**. Result bodies longer than 600 characters are truncated with an ellipsis.

### Tabs at a glance · 分頁一覽

| Tab | Header | Endpoint(s) |
|---|---|---|
| Template | **Template · 範本** | `POST /api/template` |
| Config | **Config · 設定** | `POST /api/config/core/check_config`, restart & reload services |
| States | **States · 狀態** | `GET /api/states`, history, `POST /api/states/<id>` |
| Automation | **Automation · 自動化** | scenes, scripts, events, intents |
| Devices | **Lights & Climate · 燈與冷氣** | `light.*` / `climate.*` services |
| Notify | **Notify · 通知** | `notify.*` services |
| Camera | **Camera · 鏡頭** | `GET /api/camera_proxy/<id>` |
| Calendar | **Calendar · 日曆** | `GET /api/calendars` + events |
| Error log | **Error log · 錯誤記錄** | `GET /api/error_log` |

### Template · 範本

Render a Jinja template against live state. The box defaults to `{{ states('sun.sun') }}`. **Render · 渲染** posts `{"template":"..."}` to `POST /api/template` and prints the plain-text result (or `[HTTP <status>]` plus the error body on failure).

### Config · 設定 — check, restart, reload

The blurb is explicit: **validate the configuration before restarting — restart is only safe after a valid check.**

| Button | Action | Endpoint |
|---|---|---|
| **Check config · 驗證設定** | `CheckConfig()` | `POST /api/config/core/check_config` → shows **Config valid · 設定有效** only when the body contains `"valid"`, otherwise **Config invalid — do NOT restart · 設定無效 — 唔好重啟** |
| **Restart HA · 重啟 HA** | `Restart()` | `POST /api/services/homeassistant/restart` — behind a confirmation dialog |
| **Reload domain · 重載網域** | `ReloadDomain(domain)` | `POST /api/services/<domain>/reload` |
| **Reload entry · 重載整合** | `ReloadConfigEntry(id)` | `POST /api/services/homeassistant/reload_config_entry` with `{"entry_id":"..."}` |

The **Reload domain** dropdown lets you reload without a full restart, choosing from: `automation`, `scene`, `script`, `template`, `input_boolean`, `group`. **Reload entry** needs a `config_entry_id` typed in.

Restarting pops a **Restart Home Assistant? · 重啟 Home Assistant？** dialog warning that it restarts the whole instance and recommending a config check first.

### States · 狀態 — entities, history, set state

- **Load entities · 載入實體** — `States()` (`GET /api/states`) loads every entity id into a filterable box and reports the count.
- **24-hour history · 24 小時歷史 → Plot history · 畫走勢** — `History(id, 24)` calls `GET /api/history/period/<ISO start>?filter_entity_id=…&end_time=…&minimal_response`, parses the **numeric** states, and draws an in-app sparkline (a WinUI `Polyline`) with a `min … · max … · N pts` caption. Non-numeric entities report "No numeric history in the last 24h".
- **Set in-memory state · 寫自訂狀態 → Set · 設定** — `SetState(id, value, attrs)` does `POST /api/states/<entity_id>` with `{"state": …}` plus an optional **attributes** JSON object. The attributes box is validated with `IsValidJson` before sending.

### Automation · 自動化 — scenes, scripts, events, intents

| Control | Action | Endpoint |
|---|---|---|
| **Run scene · 跑場景** (pick from refreshed `scene.*` list) | `RunScene(id)` | `POST /api/services/scene/turn_on` with `{"entity_id":"scene.x"}` |
| **Run script · 跑腳本** (pick from `script.*` list) | `RunScript(id)` | `POST /api/services/script/<object_id>` |
| **Fire a custom event · 掟自訂事件 → Fire · 掟出** | `FireEvent(type, data)` | `POST /api/events/<event_type>` with optional JSON data |
| **Trigger an intent · 觸發意圖 → Handle · 觸發** | `HandleIntent(name, data)` | `POST /api/intent/handle` with `{"name":"<Intent>","data":{…}}` |

**Refresh · 重整** re-populates the scene and script pickers from `/api/states`. Event data and intent data are both validated as JSON before sending. (A generic `CallService(domain, service, jsonData)` helper backs the same `/api/services/<domain>/<service>` pattern.)

### Lights & Climate · 燈與冷氣

The **Light · 燈** picker is filled from the `light.*` domain. Sliders set **Brightness % · 光暗 %** and **Colour temp (K) · 色溫 (K)**.

| Button | Action | Endpoint / body |
|---|---|---|
| **Apply · 套用** | `SetLight(id, brightnessPct, colorTempK, rgb)` | `POST /api/services/light/turn_on` with `brightness_pct` (clamped 0–100) and `color_temp_kelvin` (clamped 2000–6500); RGB is also supported by the service |
| **Off · 熄** | `LightOff(id)` | `POST /api/services/light/turn_off` |

The **Thermostat · 冷氣** picker is filled from `climate.*`:

| Button | Action | Endpoint / body |
|---|---|---|
| **Set temp · 設溫度** | `SetThermostatTemp(id, t)` | `POST /api/services/climate/set_temperature` with `{"temperature":n}` (defaults to 21 if blank) |
| **Set mode · 設模式** | `SetHvacMode(id, mode)` | `POST /api/services/climate/set_hvac_mode` with `{"hvac_mode":"…"}` |

The HVAC mode dropdown (`HomeAssistantService.HvacModes`) offers: `off`, `heat`, `cool`, `heat_cool`, `auto`, `dry`, `fan_only`.

### Notify · 通知

- **Load targets · 載入目標** — `NotifyTargets()` reads `GET /api/services`, scans the `notify` domain, and lists every service as `notify.<name>` (e.g. `notify.notify`, `notify.mobile_app_*`).
- **Push notification · 推通知** — `Notify(target, title, message)` posts to `POST /api/services/notify/<target>` with `{"title":…,"message":…}` (title omitted if blank). A target and a non-empty message are required, so you can push a real notification straight to your phone.

### Camera · 鏡頭

- **Snapshot · 影一格** — `CameraSnapshot(id, tmp)` does `GET /api/camera_proxy/<entity>`, writes the current JPEG to a temp file, and shows it inline in the page. The camera picker is filled from the `camera.*` domain on demand.
- **Save… · 儲存…** — writes the last captured snapshot to a file you pick (`ha-snapshot-<timestamp>.jpg`). It warns **Take a snapshot first · 先影一格** if nothing has been captured yet.

### Calendar · 日曆

- **Load · 載入** — `Calendars()` (`GET /api/calendars`) lists your calendar entities.
- **Today · 今日** — `CalendarEvents(id, today, tomorrow)` queries `GET /api/calendars/<entity>?start=…&end=…` for the current day and lists each event's summary, start and end. Date-only and `dateTime` events are both handled.

### Error log · 錯誤記錄

- **Tail log · 睇 log** — `ErrorLog()` (`GET /api/error_log`) pulls the current session's `home-assistant.log` as plain text (showing "(log is empty)" when there's nothing).
- **Copy · 複製** — copies the log text to the Windows clipboard.

> **Safety · 安全**
> The Home Assistant module acts on your **real** smart home. **Restart HA** restarts the whole instance and is therefore gated behind a confirmation dialog — the UI insists you run **Check config** first and refuses to mark a config "valid" unless HA returns `"valid"`. Reloads, set-state, fired events and triggered intents all change live state immediately. The long-lived token is stored locally via `SettingsStore`; treat it like a password and revoke it in HA if your machine is compromised. All raw JSON inputs (attributes, event data, intent data) are validated before they are sent.

---

## Related · 相關

- [[Home]] — the WinForge wiki index and module map.

---
_Part of [[Home]] · WinForge wiki._