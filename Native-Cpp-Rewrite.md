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
- Standard-C++ route/localization regressions: **21 / 21** · 標準 C++ 路線／本地化回歸：**21 / 21**
- Process-owned live UI Automation shell smoke: **20 / 20** · 自有 process 即時 UI Automation shell 冒煙：**20 / 20**
- Catalog/ledger verifier: exact ids, aliases, counts, collision precedence, and UTF-8 bilingual labels pass · 目錄／清單驗證：精確 id、alias、數量、撞名優先次序同 UTF-8 雙語標籤全部通過
- Release PE audit: zero COM descriptor and no `coreclr`, `hostfxr`, or `mscoree` import · Release PE 審查：COM descriptor 係零，而且冇 `coreclr`、`hostfxr` 或 `mscoree` import

These checks prove the native shell foundation and its routing contract. They do **not** prove that the 346 managed features have been ported.

呢啲檢查證明原生 shell 基礎同 routing 合約，**唔代表** 346 項受控功能已經移植。

## Package Manager status · 套件管理狀態

`module.packages` and its `#discover`, `#updates`, and `#installed` deep links resolve in the native shell, but the C++ controls, manager adapters, shared operation coordinator, bundles, scheduler, sources, settings, and history are still pending. The complete pinned UniGetUI source snapshot remains provenance and a behavior reference; it is not compiled, launched, or counted as a native port.

`module.packages` 同 `#discover`、`#updates`、`#installed` 深層連結已經可以喺原生 shell 解析，但 C++ controls、manager adapters、共用操作協調器、bundles、scheduler、sources、settings 同 history 仲未移植。完整固定嘅 UniGetUI source snapshot 只係來源證明同功能參考；唔會編譯、啟動或者當成原生移植完成。

## Screenshot disposition · 截圖處置

Fresh native Dashboard, All Apps, About, and Package Manager (`module.packages#updates`) capture attempts are `capture-blocked`. `CopyFromScreen` is unavailable in this desktop session and `PrintWindow(PW_RENDERFULLCONTENT)` returns a blank/near-uniform WinUI client frame. The repository driver rejects that frame and retains no PNG. UI Automation proves launch/behavior only, not visual appearance; no stale, synthetic, or managed screenshot was substituted.

最新原生 Dashboard、所有 app、About 同套件管理（`module.packages#updates`）擷取係 `capture-blocked`。呢個 desktop session 用唔到 `CopyFromScreen`，而 `PrintWindow(PW_RENDERFULLCONTENT)` 只回傳空白／接近單色 WinUI client frame。repo driver 會拒絕呢種圖，而且唔保留 PNG。UI Automation 只證明 launch／behavior，唔係視覺證據；冇用舊、合成或受控版截圖頂替。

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
- [[Architecture]] · [[Installation-and-Build]] · [[Module-Package-Manager]]

_Part of [[Home]] · WinForge wiki._
