# Native C++ Rewrite · 原生 C++ 重寫

> **Foundation milestone, not full parity · 呢個係基礎里程碑，唔係全功能對等**

WinForge now has a runnable, self-contained, unpackaged C++20/C++/WinRT WinUI 3 shell beside the shipping .NET 11 application. The managed application remains the behavioral oracle until every native parity row passes. Routes whose feature controls/services have not been ported render an explicit pending page and are never counted as completed features.

WinForge 而家喺發佈中 .NET 11 app 旁邊有一個可以執行、自包含、免封裝嘅 C++20／C++/WinRT WinUI 3 shell。每項原生對等清單通過之前，受控 app 仍然係功能行為基準。未移植 controls／services 嘅路線只會顯示明確 pending 頁，絕對唔會當成已完成功能。

## Corrected inventory · 修正後清單

| Surface · 介面 | Count · 數量 |
|---|---:|
| Registered records (Dashboard + modules) · 已登記記錄（Dashboard + 模組） | 319 |
| Runtime categories · 執行時分類 | 22 |
| Fixed routes · 固定路線 | **346** |
| Dynamic route families · 動態路線組 | **5** |
| Deep-link aliases · 深層連結別名 | **805** |
| Fixed routes at full native parity · 已完整原生對等固定路線 | **0 / 346** |
| Dynamic families at full native parity · 已完整原生對等動態組 | **0 / 5** |

The earlier 323-route smoke closeout covered a legacy subset. It omitted the 22 runtime category routes and Settings; its historical results remain valid only for that recorded subset.

之前 323-route 冒煙結案只覆蓋舊子集，漏咗 22 條執行時分類路線同 Settings；嗰批歷史結果只對佢記錄嘅子集有效。

## Foundation evidence · 基礎證據

- Debug and Release x64 native builds: **0 errors** · Debug 同 Release x64 原生建置：**0 errors**
- Native Debug and Release regressions: **208 / 208** in each configuration, including **48 focused Check Digit cases** while every earlier Package Manager and shell regression remains green · 原生 Debug 同 Release 回歸：每個 configuration 都係 **208 / 208**，包括 **48 個檢查碼專項案例**，而之前全部套件管理同 shell 回歸保持綠燈
- Managed Check Digit standards mirror: **24 / 24** · 受控檢查碼標準鏡像：**24 / 24**
- Elevated process-owned UI Automation shell smoke: **46 / 46**, including all six Check Digit schemes, accessibility cleanup, language-state retention, and exact Package Manager alias selection · 提權、自有 process UI Automation shell 冒煙：**46 / 46**，包括六個檢查碼格式、無障礙清理、轉語言保留狀態，同套件管理 alias 準確揀返檢視
- Catalog/ledger verifier: exact ids, aliases, counts, collision precedence, and UTF-8 bilingual labels pass · 目錄／清單驗證：精確 id、alias、數量、撞名優先次序同 UTF-8 雙語標籤全部通過
- Release PE audit: zero COM descriptor and no `coreclr`, `hostfxr`, or `mscoree` import · Release PE 審查：COM descriptor 係零，而且冇 `coreclr`、`hostfxr` 或 `mscoree` import

These checks prove the native shell foundation and its routing contract. They do **not** prove that the 346 managed features have been ported.

呢啲檢查證明原生 shell 基礎同 routing 合約，**唔代表** 346 項受控功能已經移植。

## Package Manager status · 套件管理狀態

Package Manager is now an honest **in-progress** native C++ port. All nine views and 11 Windows manager filters render. Discover, Updates, and Installed have read-only result queries; Sources is only a read-only command probe, and all raw configuration and diagnostics are deliberately withheld until manager-specific secret redaction is proven. Every mutation plus Bundles, Ignored, Setup bootstrap, Settings, and the real Operations coordinator remains gated. The singular `package-discover`, `package-updates`, and `package-installed` aliases now select their exact view end to end; plural compatibility aliases are covered by core tests.

套件管理而家係如實標示為**進行中**嘅原生 C++ 移植。全部九個檢視同 11 個 Windows manager 篩選都會顯示；Discover、Updates 同 Installed 有只讀結果查詢，Sources 只係只讀指令探測，逐管理器機密遮罩未證實之前會刻意隱藏全部原始設定同診斷。所有修改操作、Bundles、Ignored、Setup bootstrap、Settings 同真正 Operations 協調器仍然鎖住。三條單數 `package-*` alias 已經做過 end-to-end 驗證並準確揀返檢視；複數相容 alias 亦有核心測試覆蓋。

The complete 1,002-file Devolutions/UniGetUI `main` snapshot is pinned to commit `21116375c8299d1db38a3c3b4c2eb7e18bc97c4e` (2026-07-10, MIT). It is excluded from build and runtime inputs and remains exact provenance/behavior inventory only—not an embedded runtime, copied identity, or parity claim. · 完整 1,002 檔 Devolutions/UniGetUI `main` snapshot 固定到 commit `21116375c8299d1db38a3c3b4c2eb7e18bc97c4e`（2026-07-10，MIT），已排除喺建置同 runtime 輸入之外，只係精確來源／行為清單，唔係內嵌 runtime、複製身份或者對等聲稱。

Normal-integrity live external-query evidence remains **blocked**: even an interactive scheduled task configured with `RunLevel=Limited` received an elevated token, and the verifier stopped at `candidate smoke token is still elevated` before executing a package query. The elevated 46/46 UI result is not substituted for this missing evidence. · 正常 integrity 即時外部查詢證據仍然**受阻**：即使互動式排程工作設為 `RunLevel=Limited`，仍然收到提權 token，verifier 喺執行套件查詢之前以 `candidate smoke token is still elevated` 停止；提權 46/46 UI 結果唔會頂替欠缺嘅證據。

## Check Digit Validator status · 檢查碼驗證器狀態

Check Digit Validator is the next real native utility slice. `checkdigit`, `luhn`, and `module.checkdigit` open a live standard-C++/C++/WinRT implementation of Luhn and card-brand detection, ISBN-10/13, EAN-13, UPC-A, and bounded incremental MOD97-10 IBAN validation. It distinguishes malformed input from a well-formed invalid identifier, reports the expected check value, preserves state across language changes, and exposes localized accessible names plus a polite live-region contract.

檢查碼驗證器係下一批真正原生 utility。`checkdigit`、`luhn` 同 `module.checkdigit` 會開即時標準 C++／C++/WinRT 實作，支援 Luhn 同卡種識別、ISBN-10／13、EAN-13、UPC-A，同有界增量 MOD97-10 IBAN 驗證。佢會分開格式錯誤同格式正確但無效嘅識別碼、列出應有檢查值、轉語言時保留狀態，亦提供本地化無障礙名稱同 polite live-region 合約。

The standards gate accepts only ASCII identifier characters, requires ISBN-13 prefix `978` or `979`, applies the official Discover `60110000–60119999` and `64400000–65899999` ranges for 16–19-digit PANs, and validates IBAN against all **89 exact SWIFT Release 102 registry rows** before checksum evaluation. The independent registry fixture is compared exactly with both the native and managed tables. Functional evidence passes, but the ledger remains **in progress** solely because current-session visual capture is blocked. See [[Module-Check-Digit-Validator]] for the standards links and test matrix.

標準閘門只接受 ASCII 識別碼字元、ISBN-13 必須用 `978` 或 `979` 開頭、Discover 只會按官方 `60110000–60119999` 同 `64400000–65899999` range 標示 16–19 位 PAN，IBAN 就會先對照 **SWIFT Release 102 全部 89 行精確 registry**，之後先驗 checksum。獨立 registry fixture 會同原生及受控表格逐行精確比較。功能證據已通過，但今次 session 視覺擷取受阻，所以 ledger 仍然如實標示**進行中**。標準連結同測試矩陣見 [[Module-Check-Digit-Validator]]。

## Screenshot disposition · 截圖處置

Fresh native Dashboard, All Apps, About, Package Manager (`module.packages#updates`), and Check Digit (`checkdigit`) capture attempts are `capture-blocked`. The exact current blocker is: `CopyFromScreen is unavailable and the PrintWindow fallback produced a blank or near-uniform WinUI client frame; graphics capture is unavailable in this desktop session.` The repository driver rejects that frame and retains no PNG. UI Automation proves launch/behavior only, not visual appearance; no stale, synthetic, or managed screenshot was substituted.

最新原生 Dashboard、所有 app、About、套件管理（`module.packages#updates`）同檢查碼（`checkdigit`）擷取係 `capture-blocked`。今次確實阻礙係：`CopyFromScreen is unavailable and the PrintWindow fallback produced a blank or near-uniform WinUI client frame; graphics capture is unavailable in this desktop session.` repo driver 會拒絕呢種圖，而且唔保留 PNG。UI Automation 只證明 launch／behavior，唔係視覺證據；冇用舊、合成或受控版截圖頂替。

## Build and verify · 建置同驗證

```powershell
powershell -ExecutionPolicy Bypass -File .agents\skills\run-winforge\driver.ps1 `
  -Native -Publish -Page dashboard -NoCapture
tests\native\WinForge.Core.Tests\bin\x64\Debug\WinForge.Core.Tests.exe
powershell -ExecutionPolicy Bypass -File eng\native\Test-NativeCatalogParity.ps1
powershell -ExecutionPolicy Bypass -File eng\native\Invoke-NativeShellSmoke.ps1
```

Cutover requires every route, control, service, companion, external launcher, updater, installer, protocol, test, document, wiki/Page mirror, and changed screenshot to pass, followed by a final no-CLR binary audit. The final implementation may not use C++/CLI, host the CLR, wrap/start the C# executable, or outsource behavior to a managed clone over IPC.

正式切換要求每條路線、control、service、companion、外部 launcher、updater、installer、protocol、測試、文件、wiki／Pages 鏡像同改過嘅截圖全部通過，再做最後 no-CLR binary 審查。最終實作唔可以用 C++/CLI、host CLR、包住／啟動 C# executable，亦唔可以用 IPC 將功能交畀受控 clone。

- [Canonical migration record](https://github.com/codingmachineedge/WinForge/blob/main/docs/Native-Cpp-Rewrite.md)
- [Machine-readable parity ledger](https://github.com/codingmachineedge/WinForge/blob/main/docs/cpp-port-parity.json)
- [[Architecture]] · [[Installation-and-Build]] · [[Module-Package-Manager]] · [[Module-Check-Digit-Validator]]

_Part of [[Home]] · WinForge wiki._
