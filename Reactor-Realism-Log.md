# Reactor Realism Log · 反應堆寫實度日誌

The **Reactor** module (`feature/reactor-hyper`) is an incrementally-built, physically-faithful
Westinghouse 4-loop PWR simulation. Each entry below is one realism enhancement, researched and
implemented one run at a time. Newest first.

反應堆模組（`feature/reactor-hyper`）是逐步建構、貼近物理的西屋四迴路壓水式反應堆模擬。下列每條為一項
寫實度改進，每次研究並實作一項。最新在上。

---

## 2026-06-25 — Asymmetric Westinghouse f₁(ΔI) OTΔT penalty + CAOC out-of-band alarm · 非對稱西屋 f₁(ΔI) 超溫ΔT懲罰連 CAOC 超限警報

**Commit:** [`a4849aa`](https://github.com/codingmachineedge/WinForge/commit/a4849aa) on `feature/reactor-hyper` — refines the axial-flux work in [`bcac7a9`](https://github.com/codingmachineedge/WinForge/commit/bcac7a9) below.

### What it models · 模擬內容

The axial-flux entry below introduced the two-node ΔI/AO model and hooked an f₁(ΔI) penalty into the OTΔT
trip, but with a **symmetric ±5 % deadband placeholder** (the code comment flagged it as a stand-in). The
real Westinghouse **f₁(ΔI) is strongly asymmetric**, and the plant Technical Specifications constrain ΔI to
a power-dependent **CAOC target band**, not a fixed ±5 %. This run makes both real:

- **Asymmetric f₁(ΔI)** — the penalty deadband is now **−29 … +5 % ΔI**. A **bottom-peaked** core (negative
  ΔI) is tolerated over a wide range because the boiling margin is worst at the cooler core **inlet**; a
  **top-peaked** core (positive ΔI) is penalised with a **tight, steeper** leg because it pushes the
  DNB-limiting hot spot toward the saturated core **outlet**. Slopes: **0.015 ΔT₀ per %ΔI** on the negative
  leg, **0.025** on the positive leg (capped at 0.40 ΔT₀). This is the classic legacy 4-loop f₁ shape.
- **CAOC Technical-Specification target band (LCO 3.2.1 surrogate)** — ΔI is held near the all-rods-out
  equilibrium target **−5 % RTP**. The allowed half-width is **±5 % above 90 % power**, widening
  trapezoidally to **±15 % at 50 %** (axial xenon is easier to control at low flux), and the LCO is
  **inactive below 50 % RTP**.
- **`AFD OUT OF BAND` alarm · 軸向通量差超限** — a new annunciator asserts whenever, above 50 % power, ΔI
  leaves the power-dependent target band — the cue for the operator to restore axial shape before accruing
  Tech-Spec penalty minutes.

下方軸向通量條目已引入雙節點 ΔI/AO 模型並把 f₁(ΔI) 懲罰接入 OTΔT 跳脫，但只用**對稱 ±5 % 死區佔位**（代碼
註釋已標明屬暫代）。真實西屋 **f₁(ΔI) 高度非對稱**，技術規格亦以隨功率變化的 **CAOC 目標帶**約束 ΔI，而非固定
±5 %。本次將兩者做實：**非對稱 f₁(ΔI)** 死區改為 **−29 … +5 % ΔI**——下半尖峰（負 ΔI）因沸騰裕度最差處在較冷
的堆芯**入口**而可較大範圍容忍；上半尖峰（正 ΔI）因把偏離核沸騰熱點推向飽和的堆芯**出口**而以**又窄又陡**的支
懲罰；斜率負側 **0.015 ΔT₀／%ΔI**、正側 **0.025**（上限 0.40）。**CAOC 目標帶（LCO 3.2.1 代理）**：ΔI 維持於全
棒抽出平衡目標 **−5 % RTP**，90 % 功率以上半寬 **±5 %**，降到 50 % 時梯形擴至 **±15 %**，50 % 以下停用。新增
**AFD OUT OF BAND · 軸向通量差超限**警報：功率 50 % 以上 ΔI 一旦離開目標帶即報警，提示操作員恢復軸向形狀。

### Key quantitative facts / setpoints · 關鍵量化數據／設定點

| Parameter · 參數 | Value · 數值 |
|---|---|
| f₁(ΔI) deadband · f₁(ΔI) 死區 | **−29 … +5 % ΔI** (asymmetric · 非對稱) |
| f₁ negative-leg slope · 負側斜率 | 0.015 ΔT₀ per %ΔI |
| f₁ positive-leg slope · 正側斜率 | 0.025 ΔT₀ per %ΔI |
| f₁ penalty cap · 懲罰上限 | 0.40 ΔT₀ |
| CAOC target ΔI · CAOC 目標 ΔI | −5 % RTP |
| Band half-width ≥ 90 % power · ≥90% 功率半寬 | ±5 % RTP |
| Band half-width at 50 % power · 50% 功率半寬 | ±15 % RTP (trapezoidal · 梯形) |
| LCO active above · LCO 生效功率 | 50 % RTP |
| New annunciator · 新增警報 | `AFD OUT OF BAND` · 軸向通量差超限 |

### Screenshots · 截圖

Skipped this run — as in prior runs the scheduled environment cannot launch the WinForge GUI (no matching
.NET runtime installed), and the f₁(ΔI) penalty / CAOC alarm only manifest when ΔI is driven out of band.
Verified instead by a clean `dotnet build WinForge.sln -c Debug -p:Platform=x64` (0 errors). · 本次略過：排程
環境無法啟動 GUI（未安裝對應 .NET 執行階段），且 f₁(ΔI) 懲罰／CAOC 警報只在 ΔI 超出目標帶時顯現。改以乾淨建置
（0 錯誤）驗證。

---

## 2026-06-25 — Axial flux difference (ΔI / axial offset) + CAOC band + f₁(ΔI) OTΔT penalty · 軸向通量差（ΔI／軸向偏移）連 CAOC 目標帶及 OTΔT 之 f₁(ΔI) 懲罰

**Commit:** [`bcac7a9`](https://github.com/codingmachineedge/WinForge/commit/bcac7a9) on `feature/reactor-hyper`

### What it models · 模擬內容

A real PWR core does **not** burn uniformly top-to-bottom: the axial power shape skews with control-rod
insertion, xenon redistribution and burnup. The plant measures this with two stacked ex-core power-range
detectors and watches two derived signals — **Axial Offset (AO)** and **Axial Flux Difference (ΔI)** — and
the **OTΔT** anti-DNB reactor trip subtracts an **f₁(ΔI) penalty** when the flux skews too far, because an
axially-peaked core hits the DNB limit at a lower ΔT. Until this run the sim had **no axial dimension at
all** and its OTΔT setpoint was missing the f₁(ΔI) term.

This run adds a lumped **two-node (top / bottom) axial model**:

- **ΔI / AO from rod insertion** — the lead control bank (D) enters from the **top**, so insertion past its
  steady ~5 % HFP bite drives the shape **bottom-peaked** → AO and ΔI go **negative**. A stable first-order
  lag (τ = 4 s) keeps the prompt response smooth.
- **Axial xenon** — iodine/xenon are now split per node (production weighted by node power); the
  **top-minus-bottom Xe-135 difference** feeds a second shape term, so a rod/load change seeds the slow
  axial-xenon swing. The node **mean** is written back to the scalar poison, so the global xenon reactivity
  is **byte-for-byte unchanged** — only the new top/bottom *difference* drives the shape.
- **f₁(ΔI) penalty on OTΔT** — zero inside the **CAOC deadband (±5 % RTP)**, then reduces the allowable ΔT
  setpoint at **0.025 ΔT₀ per %ΔI** (capped at 0.40), exactly the Westinghouse functional form, so a skewed
  core challenges the OTΔT trip sooner.
- **New AFD gauge** — shows ΔI in % RTP and AO in %, with the CAOC operating band (green ±5 %, amber to
  ±15 %, red beyond) — the band where the operator must keep ΔI.

真實壓水堆堆芯上下並非均勻燃燒：軸向功率形狀隨控制棒插入、氙再分布同燃耗而偏斜。電廠以兩個上下疊放的堆外
功率量程探測器量度，監視**軸向偏移（AO）**同**軸向通量差（ΔI）**兩個訊號；當通量過度偏斜時，**OTΔT**防偏離核
沸騰跳脫會扣減一個 **f₁(ΔI) 懲罰**，因為軸向尖峰堆芯會在較低 ΔT 即達 DNB 極限。本次之前模擬**完全冇軸向維度**，
OTΔT 設定點亦缺 f₁(ΔI) 項。本次加入集總**雙節點（上／下）軸向模型**：控制棒 D 組由頂部進入，插入超過約 5 %
高功率咬入即令形狀**下半尖峰**，AO 同 ΔI 轉**負**，並經 4 秒一階滯後平滑；碘／氙按節點功率分拆，**上下 Xe-135
差**驅動第二形狀項，節點平均值寫返純量令全局氙毒反應性不變；OTΔT 在 **CAOC 死區 ±5 %RTP** 內無懲罰，之後以
**每 %ΔI 0.025 ΔT₀**（上限 0.40）扣減；新增軸向通量差儀表顯示 ΔI 同 AO 連 CAOC 目標帶。

### Key quantitative facts · 關鍵量化數據

| Quantity · 量 | Value · 數值 |
|---|---|
| AO definition | (P_top − P_bot) / (P_top + P_bot) × 100 % |
| ΔI definition | (P_top − P_bot) × 30 %RTP full-scale × power fraction |
| CAOC target deadband | ±5 % RTP (no OTΔT penalty inside) |
| f₁(ΔI) slope | 0.025 ΔT₀ per %ΔI beyond deadband (≈ 2.5 %ΔT₀/%ΔI), capped 0.40 |
| ΔT₀ (full-power ΔT) | 60 °F |
| Lead-bank D HFP bite | ~5 % inserted (neutral axial reference) |
| Axial lag τ | 4 s |
| Sanity: HFP rods at band | ΔI ≈ −0.6 %, no penalty (in deadband) |
| Sanity: bank D ~50 % in | ΔI ≈ −8 %, f₁ ≈ 0.085 → OTΔT setpoint −5 °F |

*Deadband edges, slope, full-scale and the target-AO line are COLR/cycle-specific in a real plant; the values
above are representative Westinghouse 4-loop figures. Real f₁(ΔI) is asymmetric (~−29/+5 %ΔI); a symmetric
±5 % band is used here for a clean CAOC demo.*

### Files · 檔案

`Services/ReactorSimService.cs` (two-node split in `StepKineticsAndThermal`, per-node I/Xe in `UpdateXenon`,
f₁(ΔI) in `BuildRps`), `Services/ReactorScenarios.cs` (`"afd"` gauge spec), `Pages/ReactorModule.xaml.cs`
(AFD gauge).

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
