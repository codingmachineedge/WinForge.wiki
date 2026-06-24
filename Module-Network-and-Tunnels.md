# Network & Tunnels · 網絡與隧道

WinForge bundles four real networking modules into one control surface: a **Cloudflare & Tunnel** console driving the `cloudflared` and `warp-cli` CLIs, a **VPN & Mesh** panel that wraps NordVPN, Tailscale, the built-in Windows VPN client and WireGuard, a TCPView-style **Connections** inspector built directly on `iphlpapi.dll`, and a native **Hosts Editor**. Everything runs in-app — no redirect to Settings, Notepad, or a browser — and every action genuinely changes the system.

呢一版集合咗四個真正會改動系統嘅網絡模組：用 `cloudflared` / `warp-cli` 嘅 **Cloudflare 與 Tunnel** 控制台、包住 NordVPN / Tailscale / Windows 內置 VPN / WireGuard 嘅 **VPN 與網狀網** 面板、直接行 `iphlpapi.dll` 嘅 **連線檢視器**，同埋一個原生 **hosts 編輯器**。全部喺 app 內完成，唔會跳去設定或記事本。

![Cloudflare & Tunnel console — cloudflared and warp-cli wrapped in-app](shots/cloudflare.png)

> **Safety · 安全** — This page covers admin-only and destructive operations: installing/removing Windows services, importing WireGuard tunnels, dropping live TCP sockets, ending processes, and overwriting the system `hosts` file. WinForge surfaces a clear elevation hint when a step is denied; relaunch as administrator when prompted. Long-running commands (tunnel `run`, quick tunnels, the DoH proxy) intentionally open in a visible terminal so you can watch and stop them.

---

## At a glance · 一覽

| Module · 模組 | Source page | Backs onto | What it touches |
|---|---|---|---|
| **Cloudflare & Tunnel** | `Pages/CloudflareModule.xaml.cs` | `cloudflared`, `warp-cli` | Named/quick tunnels, DNS route, Access, DoH, WARP |
| **VPN & Mesh** | `Pages/VpnMeshModule.xaml.cs` | NordVPN, Tailscale, Windows VPN, WireGuard | Connect/disconnect, Meshnet, exit nodes, Serve/Funnel, profiles, `.conf` import |
| **Connections** | `Pages/ConnectionsModule.xaml.cs` | `iphlpapi.dll` | Live TCP/UDP sockets, drop connection, end process |
| **Hosts Editor** | `Pages/HostsEditorModule.xaml.cs` | `%SystemRoot%\System32\drivers\etc\hosts` | Block/redirect domains, backup, flush DNS |

All four are *defensive*: the wrapper services (`CloudflareService`, `TailscaleService`, `NordVpnService`, `WireGuardService`, `WindowsVpnService`, `ConnectionsService`, `HostsService`) never throw — failures come back as bilingual messages in an InfoBar, and a missing engine shows a one-click **auto-install (winget)** prompt instead of an error.

---

## Cloudflare & Tunnel · Cloudflare 與 Tunnel

Run `cloudflared` from inside WinForge — named tunnels, free quick tunnels, DNS routing, Cloudflare Access, a DNS-over-HTTPS proxy and WARP — without ever touching a terminal yourself for the short commands. Quick commands capture their text output into the in-page console; long-running ones (`tunnel run`, the quick tunnel, the DoH proxy, Access binds) open in **Windows Terminal** (falling back to `cmd.exe /k`) so they stay visible.

喺 WinForge 直接用 `cloudflared`：具名 tunnel、免費快速 tunnel、DNS 路由、Cloudflare Access、DoH 代理同 WARP。短指令擷取輸出；長跑指令會喺終端機開出嚟。

### Engine detection · 引擎偵測

On load the page runs `cloudflared --version`. If it is not found, an InfoBar offers **Install cloudflared automatically** via winget package `Cloudflare.cloudflared` — no restart needed. A parallel `warp-cli --version` check governs the WARP operations.

### Quick actions · 快速操作

The top strip exposes five one-tap buttons (`CloudflareModule.BuildQuickActions`):

| Button · 按鈕 | Command |
|---|---|
| **Version · 版本** | `cloudflared --version` |
| **List tunnels · 列出 tunnel** | `cloudflared tunnel list` |
| **Login · 登入** | `cloudflared tunnel login` (opens in terminal) |
| **WARP status · WARP 狀態** | `warp-cli status` |
| **Update · 更新** | `cloudflared update` |

Output is captured and shown in an output pane (trimmed to the last 4000 characters for long dumps).

### Operations catalog · 操作目錄

Below the quick strip is the full, filterable catalog from `Catalog/CloudflareOperations.cs` — each rendered as a `TweakCard`. Many operations use **placeholders you edit to your own values**: `MYTUNNEL` (tunnel name), `app.example.com` (hostname), `http://localhost:8080` (local service).

**Basics · 基本**

| Operation · 操作 | Command |
|---|---|
| cloudflared version · 版本 | `cloudflared --version` |
| Update cloudflared · 更新 | `cloudflared update` |
| cloudflared help · 說明 | `cloudflared help` |

**Auth & named tunnels · 驗證同具名 tunnel**

| Operation · 操作 | Command | Note |
|---|---|---|
| Tunnel login · Tunnel 登入 | `cloudflared tunnel login` | Browser auth; creates `cert.pem` (terminal) |
| List tunnels · 列出 Tunnel | `cloudflared tunnel list` | |
| Create tunnel · 建立 Tunnel | `cloudflared tunnel create MYTUNNEL` | |
| Tunnel info · Tunnel 資料 | `cloudflared tunnel info MYTUNNEL` | |
| Tunnel token · Tunnel 權杖 | `cloudflared tunnel token MYTUNNEL` | Connector token |
| Route DNS to tunnel · DNS 路由 | `cloudflared tunnel route dns MYTUNNEL app.example.com` | |
| Route IP range · 路由 IP 範圍 | `cloudflared tunnel route ip add 10.0.0.0/24 MYTUNNEL` | WARP-to-Tunnel |
| List routed IPs · 列出已路由 IP | `cloudflared tunnel route ip list` | |
| Run tunnel · 執行 Tunnel | `cloudflared tunnel run MYTUNNEL` | Stays open (terminal) |
| Clean up tunnel · 清理 Tunnel | `cloudflared tunnel cleanup MYTUNNEL` | **destructive** |
| Delete tunnel · 刪除 Tunnel | `cloudflared tunnel delete MYTUNNEL` | **destructive** |

**Quick tunnel · 快速 Tunnel** — expose `http://localhost:8080` over a free `*.trycloudflare.com` URL with no account:
`cloudflared tunnel --url http://localhost:8080` (opens in terminal, stays open).

**Service · 服務** (both **require admin**)

| Operation · 操作 | Command |
|---|---|
| Install service · 安裝服務 | `cloudflared service install` |
| Uninstall service · 移除服務 | `cloudflared service uninstall` (destructive) |

**Cloudflare Access · 存取**

| Operation · 操作 | Command |
|---|---|
| Access login · 登入 | `cloudflared access login https://app.example.com` |
| Access curl · 已驗證請求 | `cloudflared access curl https://app.example.com` |
| Access TCP bind · TCP 綁定 | `cloudflared access tcp --hostname ssh.example.com --url localhost:2222` (stays open) |
| Access SSH config · SSH 設定 | `cloudflared access ssh-config --hostname ssh.example.com` |

**DNS over HTTPS · DoH** — run a local DoH proxy on port 5053 pointing at Cloudflare's resolver:
`cloudflared proxy-dns --port 5053 --upstream https://1.1.1.1/dns-query` (stays open).

**WARP (warp-cli) · WARP**

| Operation · 操作 | Command |
|---|---|
| WARP version · 版本 | `warp-cli --version` |
| WARP register · 註冊 | `warp-cli registration new` |
| WARP connect · 連線 | `warp-cli connect` |
| WARP disconnect · 斷線 | `warp-cli disconnect` |
| WARP status · 狀態 | `warp-cli status` |
| WARP settings · 設定 | `warp-cli settings` |
| WARP mode: WARP · 模式 | `warp-cli mode warp` (full encrypted tunnel) |
| WARP mode: DoH · 模式 | `warp-cli mode doh` (1.1.1.1 over HTTPS only) |
| WARP account · 帳戶 | `warp-cli account` |

---

## VPN & Mesh · VPN 與網狀網

![VPN & Mesh — NordVPN, Tailscale, Windows VPN and WireGuard in one panel](shots/vpn.png)

One panel controls four very different stacks by wrapping their command-line tools. Each section has its own **engine bar** that offers a one-click winget install when the tool is missing (`NordVPN.NordVPN`, `tailscale.tailscale`, `WireGuard.WireGuard`).

一個面板包住四套唔同嘅工具。每一段都有自己嘅引擎提示，搵唔到就一鍵 winget 安裝。

### NordVPN

Wraps `C:\Program Files\NordVPN\NordVPN.exe` (`NordVpnService`).

- **Connect · 連接** — quick-connect (`-c`) or to a chosen country by name (`-c -n "United States"`). The country picker is bilingual and includes Hong Kong (香港), Taiwan (台灣), Japan (日本), Singapore (新加坡) and more.
- **Disconnect · 斷開** — `-d`.
- **Connect group · 連接群組** — `-c -g <group>` for `P2P`, `Double_VPN`, `Onion_Over_VPN`, `Dedicated_IP`, `Obfuscated_Servers`.
- **Meshnet · 網狀網** — a toggle runs `set meshnet on|off`; **List Meshnet peers** runs `meshnet peer list`. (The service also exposes per-peer incoming allow/deny via `meshnet peer incoming allow|deny`.)

### Tailscale

Wraps `C:\Program Files\Tailscale\tailscale.exe` (`TailscaleService`). Status is parsed from `tailscale status --json`.

- **Up / Down · 連接 / 斷開** — `tailscale up` / `tailscale down`.
- **Status · 狀態**, **My IP · 我嘅 IP** (`ip -4`), **Ping · Ping** (`ping <host>`).
- **Mesh devices · 網狀網裝置** — a live list parsed from `status --json`: hostname, Tailscale IP, and a green/grey online dot. Your own machine is tagged "(this PC · 呢部機)".
- **Exit nodes · 出口節點** — a picker is auto-populated from peers advertising `ExitNodeOption`. **Use exit node** runs `set --exit-node=<ip> --exit-node-allow-lan-access`; **Clear** runs `set --exit-node=`. A checkbox **offers this PC as an exit node** via `set --advertise-exit-node` (approve it afterwards in the Tailscale admin console).
- **Serve / Funnel · 分享本機 port** — **Serve** (`serve --bg <port>`) shares a local HTTP port inside your tailnet over HTTPS; **Funnel** (`funnel --bg <port>`) exposes it to the public internet. **Share status** (`serve status`), **Stop Serve** (`serve reset`) and **Stop Funnel** (`funnel reset`) round it out.

> **Safety · 安全** — Funnel publishes a local port to the entire internet. Confirm the port is what you intend before clicking, and use **Stop Funnel** when finished.

### Windows VPN (built-in client) · Windows 內置 VPN

Wraps the PowerShell VPN cmdlets and `rasdial.exe` (`WindowsVpnService`) — no redirect to the Settings app.

- **Add a profile · 新增設定檔** — give a name and server address, pick a tunnel type, and WinForge runs `Add-VpnConnection` with `-AuthenticationMethod MSChapv2 -EncryptionLevel Optional`. Supported tunnel types: **Automatic · 自動**, **IKEv2**, **L2TP/IPsec**, **SSTP**, **PPTP**.
- **Profiles list · 設定檔** — populated from `Get-VpnConnection` (both `-AllUserConnection` and per-user), showing tunnel type, server address, connection status and a live connected dot.
- **Actions ▾** per row — **Connect** (`rasdial.exe "<name>"`), **Disconnect** (`rasdial.exe "<name>" /disconnect`), and **Remove** (`Remove-VpnConnection`, guarded by a confirmation dialog).

### WireGuard

Wraps the official `C:\Program Files\WireGuard\wireguard.exe` (`WireGuardService`).

- **Import .conf… · 匯入** — pick a `.conf` file and WinForge installs it as a tunnel service via `/installtunnelservice` (**needs admin**).
- **Tunnels · 隧道** — listed from `%ProgramData%\WireGuard\Configurations`, with a live "(active · 使用中)" status derived from the matching `WireGuardTunnel$<name>` Windows service.
- **Remove · 移除** — `/uninstalltunnelservice "<name>"` behind a confirmation dialog (**needs admin**).

> **Safety · 安全** — Importing or removing a WireGuard tunnel installs/uninstalls a Windows service, so these steps require administrator rights. Adding or connecting some Windows VPN profiles may also prompt for elevation.

---

## Connections inspector · 連線檢視器

![Connections — every live TCP/UDP socket and the process that owns it](shots/connections.png)

A TCPView-style live viewer for **every IPv4 TCP and UDP socket** and the process that owns it, built directly on `iphlpapi.dll` (`GetExtendedTcpTable` / `GetExtendedUdpTable`) — no `netstat` shell-out, no resource monitor.

TCPView 風格嘅即時檢視，列出每一條 IPv4 TCP/UDP 連線同擁有佢嘅程序，直接行 `iphlpapi.dll`。

### What you see · 顯示內容

| Column · 欄 | Detail |
|---|---|
| **Proto · 協定** | TCP or UDP |
| **Local address · 本機位址** | `addr:port` |
| **Remote address · 遠端位址** | `addr:port`, or `*:*` for listeners/UDP |
| **State · 狀態** | Decoded TCP state: `LISTENING`, `ESTABLISHED`, `CLOSE_WAIT`, `TIME_WAIT`, … |
| **Process · PID** | Owning process name and PID |

- **Filter · 篩選** — by process name, local/remote address, state, or PID.
- **Proto picker · 協定** — All · 全部 / TCP / UDP.
- **Auto · 自動** — a 2-second refresh toggle; rows reconcile in place (sorted by process, then proto, then local address) so the list does not flicker. The column header shows the live count ("… shown · 顯示 … 條").

### Actions · 操作

- **Drop connection · 切斷連線** — calls `SetTcpEntry` with `DELETE_TCB` to tear down a single TCP socket. Only shown for sockets that can actually be dropped (`ESTABLISHED` or `CLOSE_WAIT`). On success you get "Connection dropped · 已切斷連線"; a non-zero return explains it either already closed or that dropping needs administrator rights.
- **End process · 結束程序** — terminates the owning process (System / Idle, PID ≤ 4, are protected). Access-denied gives a clear "try running WinForge as admin · 試吓以管理員身分執行" hint.

> **Safety · 安全** — Dropping a TCP connection and ending a process both affect whatever app owns that socket; the connection drop in particular needs administrator rights to succeed against most sockets. WinForge guards PIDs 0 and 4 and tells you plainly when elevation is the blocker.

---

## Hosts Editor · hosts 編輯器

![Hosts Editor — edit, block, back up and flush, all in-app](shots/hosts.png)

A native editor for `C:\Windows\System32\drivers\etc\hosts` (`HostsService`) that replaces the old "open in Notepad" redirect. Edit the file in-app to block or redirect domains, back it up, save (admin) and flush the DNS cache.

喺 app 內直接編輯 hosts 檔，封鎖或重新導向域名，備份、儲存（管理員）同清 DNS。

- **Reload · 重新載入** — re-reads the file and reports the path plus the count of active (non-comment) entries.
- **Block · 封鎖** — type a domain (e.g. `ads.example.com`) and WinForge appends `0.0.0.0 ads.example.com`, skipping it if an active line already maps that domain. The change is staged in the editor — click **Save** to apply.
- **Backup · 備份** — copies the live file to `hosts.wtbak` next to it.
- **Save · 儲存** — writes the file. Without elevation this raises `UnauthorizedAccessException` and WinForge shows "Saving the hosts file needs administrator rights — relaunch WinForge as admin · 儲存 hosts 檔需要管理員權限".
- **Flush DNS · 清 DNS** — runs `ipconfig /flushdns` so your change takes effect immediately.

> **Note · 注意** — Browsers using DNS-over-HTTPS bypass the `hosts` file, so a blocked domain may still resolve inside such a browser even after a flush. WinForge states this directly in the header blurb.

> **Safety · 安全** — Saving overwrites the system `hosts` file and requires administrator rights. Use **Backup** first; a mistaken entry can break name resolution for the whole machine until corrected.

---

## Tips · 貼士

- Engine-missing bars never block you — they offer a one-click winget install and re-check automatically once it finishes.
- Cloudflare placeholders (`MYTUNNEL`, `app.example.com`, `http://localhost:8080`) are meant to be edited on the card before you run the command.
- For developer-facing sharing, Tailscale **Serve/Funnel** and Cloudflare **quick tunnel** overlap; quick tunnel needs no account, while Funnel needs your tailnet but gives a stable name. See also [[Module-Productivity]] for the dev-focused tooling that pairs with these.

---

_Part of [[Home]] · WinForge wiki._