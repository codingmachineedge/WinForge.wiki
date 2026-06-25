# Reactor Realism Log · 反應堆寫實度日誌

The **Reactor** module (`feature/reactor-hyper`) is an incrementally-built, physically-faithful
Westinghouse 4-loop PWR simulation. Each entry below is one realism enhancement, researched and
implemented one run at a time. Newest first.

反應堆模組（`feature/reactor-hyper`）是逐步建構、貼近物理的西屋四迴路壓水式反應堆模擬。下列每條為一項
寫實度改進，每次研究並實作一項。最新在上。

---

## 2026-06-25 — Three-element SG feedwater level control + shrink/swell · 三元蒸發器給水水位控制連縮脹反應

**Commit:** [`c00fbc5`](https://github.com/codingmachineedge/WinForge/commit/c00fbc5) on `feature/reactor-hyper`

### What it models · 模擬內容

A real steam-generator (SG) narrow-range (NR) level transmitter measures the height of the **two-phase
swell**, not pure liquid inventory. So on a load **increase** (more steaming, falling SG pressure) the
voids expand and the indicated level momentarily **swells up** even though mass is draining; on a load
**rejection** it **shrinks**. A level-only controller reacts backwards to that — which is exactly why the
real plant uses **three-element control** (level + steam flow + feed flow) above ~18 % power.

This run replaces the old crude algebraic level target with:

- **True integrating inventory** — SG level is now the time-integral of (feedwater − steam flow), because
  an SG *is* an integrator. Three-element control only makes physical sense against an integrating plant.
- **Three-element controller** — a master level-PI, **steam-flow feedforward** (feed tracks steam demand
  promptly, before the level error develops), and a **feed-reg-valve** first-order inner lag (~4 s stroke).
- **Single-element fallback** — below 18 % power (hysteresis back to 16 %) the dP-based steam/feed flow
  signals (∝ √dP, only ~1 % of span at 10 % flow) are too noisy, so control falls back to **level-only**
  on the low-load valve, with bumpless transfer.
- **Shrink/swell** — the indicated NR level carries a washed-out void transient: a high-pass of steam flow
  (12 s relaxation, clamped ±15 % NR). The **gauge and the 17 % low-low reactor-trip + AFW** both act on
  this **indicated** level, like real transmitters — so a load-rejection shrink can genuinely challenge the
  trip setpoint, the classic spurious-trip path the three-element scheme exists to tame.

真實蒸汽發生器窄域水位變送器量度的是**兩相膨脹**高度，而非純液體存量。故升載（蒸汽增加、壓力下降）時空泡
膨脹，指示水位短暫**脹升**，即使質量正在流失；甩載時則**縮降**。純水位控制器會反向動作——這正是真實電廠在
約 18 % 功率以上採用**三元控制**（水位＋蒸汽流量＋給水流量）的原因。本次以下列取代舊有粗略代數目標：真正
**積分式存量**（水位 = ∫(給水−蒸汽)）、**三元控制器**（主水位 PI＋蒸汽流量前饋＋給水調節閥內環延遲）、
18 % 以下的**單元（純水位）後備**控制（差壓流量訊號低功率不可靠），以及**縮脹效應**（指示窄域水位帶經高通
濾波的空泡暫態，12 秒鬆弛、±15 %）。儀表與 17 % 低低跳脫＋輔助給水均依此**指示**水位動作，與真實變送器一致。

### Key quantitative facts / setpoints · 關鍵量化數據／設定點

| Parameter · 參數 | Value · 數值 |
|---|---|
| NR level program setpoint · 窄域水位程式設定點 | 33 % NR (low power) → 50 % NR (HFP) |
| Single↔three-element transfer · 單元↔三元切換 | 18 % power (16 % hysteresis) |
| Low-low SG level reactor trip + AFW · 蒸發器低低水位跳脫＋輔助給水 | 17 % NR (on **indicated** level) |
| Feed-reg-valve stroke lag · 給水調節閥行程延遲 | ~4 s (first-order) |
| Steam-flow transmitter lag · 蒸汽流量變送器延遲 | ~1 s |
| Shrink/swell washout time constant · 縮脹washout 時常數 | 12 s |
| Shrink/swell magnitude clamp · 縮脹幅度限值 | ±15 % NR |
| Master level-PI gains · 主水位 PI 增益 | Kp 0.020 /%, Ki 0.004 /%·s |
| AFW floor on feed loss · 失水時輔助給水下限 | 0.15 (≈ decay-heat duty) |

### New operator controls · 新增操作員控制

- **Feedwater AUTO · 給水自動** toggle (default **ON**) — the three-element controller regulates level to
  the program setpoint. Turn it **off** to hand `Feedwater flow` back to the manual slider.
- The SG-level gauge now reads **indicated** NR level (inventory + shrink/swell), so swell/shrink transients
  are visible during load changes and trips.

### Screenshots · 截圖

Skipped this run — the build targets `net11.0` and the matching .NET runtime is not installed in the
scheduled-run environment, so the app could not be launched to capture the reactor panel. The change is
verified by a clean `dotnet build` (0 errors). · 本次略過：建置目標為 `net11.0`，排程環境未安裝對應 .NET
執行階段，無法啟動程式截取面板。改動已以乾淨建置（0 錯誤）驗證。

---

_Part of the [[Home]] · WinForge wiki. The reactor lives on `feature/reactor-hyper`._
