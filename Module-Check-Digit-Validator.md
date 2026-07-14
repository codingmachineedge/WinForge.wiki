# Check Digit Validator · 檢查碼驗證器

> **Native C++ utility slice · 原生 C++ utility slice:** functional and accessibility evidence passes; the parity ledger remains **in progress** solely because fresh visual capture is `capture-blocked`. · 功能同無障礙證據已通過；只因最新視覺擷取係 `capture-blocked`，對等清單仍然如實標示**進行中**。

`checkdigit`, `luhn`, and `module.checkdigit` all open the native C++/WinRT page. Validation runs directly in standard C++ and does not host the CLR, start a managed process, call a network service, or create file, registry, clipboard, persistence, elevation, or secret-handling side effects.

`checkdigit`、`luhn` 同 `module.checkdigit` 全部會開原生 C++/WinRT 頁面。驗證直接喺標準 C++ 執行，唔會 host CLR、啟動受控 process、呼叫網絡服務，亦冇檔案、registry、clipboard、persistence、提升權限或機密處理副作用。

## Supported identifiers · 支援識別碼

| Scheme · 格式 | Native behavior · 原生行為 |
|---|---|
| Luhn | Validates the checksum and identifies Visa, American Express, Mastercard, or Discover only inside the supported official ranges. · 驗 checksum，只喺支援嘅官方 range 內識別 Visa、American Express、Mastercard 或 Discover。 |
| ISBN-10 | Supports the terminal `X` check symbol. · 支援尾位 `X` 檢查符號。 |
| ISBN-13 | Requires the registered `978` or `979` ISBN prefix before checksum evaluation. · checksum 前先要求已登記 `978` 或 `979` ISBN prefix。 |
| EAN-13 | Validates a 13-digit product code independently from ISBN classification. · 獨立驗證 13 位商品碼，唔會混同 ISBN。 |
| UPC-A | Validates a 12-digit UPC and reports the expected check digit. · 驗證 12 位 UPC 並列出應有檢查碼。 |
| IBAN | Applies the country registry shape first, then bounded incremental MOD97-10. · 先驗國家 registry 格式，再用有界增量 MOD97-10。 |

The page distinguishes malformed input from a well-formed but invalid identifier and displays the expected check value. Scheme, input, status, and detail survive language changes. The picker and input expose localized accessible names; result changes raise a polite live-region notification. Empty or malformed input clears both visible and UI Automation detail so assistive technology cannot announce a stale result.

頁面會分開格式錯誤同格式正確但無效嘅識別碼，亦會顯示應有檢查值。轉語言時格式、輸入、狀態同 detail 都會保留。選擇器同輸入框有本地化無障礙名稱；結果更新會觸發 polite live-region 通知。空白或格式錯誤輸入會同時清除畫面同 UI Automation detail，避免輔助技術讀出舊結果。

## Standards gates · 標準閘門

- Digit identifiers accept ASCII `0–9` only; Unicode lookalikes are malformed. Country and BBAN fields accept ASCII letters only, normalize lowercase ASCII to uppercase, and reject non-ASCII characters even when Unicode case-folding could resemble ASCII. · 數字識別碼只接受 ASCII `0–9`；Unicode 相似字元會當成格式錯誤。國家同 BBAN 欄位只接受 ASCII 字母，小寫 ASCII 會正規化做大寫；非 ASCII 字元即使 Unicode case-fold 後似 ASCII 都會拒絕。
- Discover labelling follows the [official Discover Global Network range summary](https://www.discoverglobalnetwork.com/downloads/IPP_VAR_Compliance.pdf): `60110000–60119999` and `64400000–65899999`, with 16–19-digit PANs. Adjacent `6590` and UnionPay-footnoted ranges are not mislabelled as Discover. · Discover 標籤跟[官方 Discover Global Network range summary](https://www.discoverglobalnetwork.com/downloads/IPP_VAR_Compliance.pdf)：`60110000–60119999` 同 `64400000–65899999`，PAN 長度 16–19 位；相鄰 `6590` 同標為 UnionPay 嘅 ranges 唔會被錯標 Discover。
- ISBN-13 accepts only the [International ISBN Agency](https://www.isbn-international.org/index.php/content/what-isbn/10) `978` or `979` prefixes. A checksum-valid product EAN is not silently classified as ISBN. · ISBN-13 只接受 [International ISBN Agency](https://www.isbn-international.org/index.php/content/what-isbn/10) 嘅 `978` 或 `979` prefix；checksum 正確嘅商品 EAN 唔會被錯當 ISBN。
- IBAN follows the [SWIFT ISO 13616 Registry, Release 102 (June 2026)](https://www.swift.com/swift-resource/9606/download?language=en) and the [official SWIFT IBAN standards page](https://www.swift.com/standards/data-standards/iban-international-bank-account-number): `[A-Z]{2}[0-9]{2}`, one of 89 registered prefixes, exact country length, and the registered BBAN numeric/letter/alphanumeric classes must pass before MOD97-10. · IBAN 跟 SWIFT ISO 13616 Registry Release 102 同官方標準頁：先通過 `[A-Z]{2}[0-9]{2}`、89 個已登記 prefix、逐國固定長度同 BBAN 數字／字母／字母數字類別，之後先做 MOD97-10。

Both implementations are compared exactly against the repository's independent **89-row** Release 102 fixture; duplicate or missing country rows fail the test rather than silently weakening coverage.

兩個實作都會同 repo 內獨立 **89 行** Release 102 fixture 逐行精確比較；重複或欠缺國家行會令測試失敗，唔會靜靜地削弱覆蓋。

## Verification · 驗證

| Evidence · 證據 | Result · 結果 |
|---|---:|
| Native Debug aggregate · 原生 Debug 總檢查 | **233 / 233** |
| Native Release aggregate · 原生 Release 總檢查 | **233 / 233** |
| Focused native Check Digit cases · 原生檢查碼專項 | **48 / 48** |
| Managed standards mirror · 受控標準鏡像 | **24 / 24** |
| Process-owned UI Automation · 自有 process UI Automation | **59 / 59** |

The focused suite covers every scheme, malformed and checksum-invalid inputs, official Discover boundaries, Unicode-confusable rejection, and the exact SWIFT fixture. UI Automation covers every alias and scheme, visible states, stale-detail cleanup, localized accessible names, live-region behavior, and language-state retention. The aggregate grew after the native Text to Binary slice added its own controls; those checks include explicit Copy and selected-base retention, while all pre-existing Package Manager and shell checks remain green.

專項套件涵蓋全部格式、格式錯誤同 checksum 無效輸入、官方 Discover 邊界、拒絕 Unicode 混淆字元，同精確 SWIFT fixture。UI Automation 涵蓋每個 alias 同格式、畫面狀態、清除舊 detail、本地化無障礙名稱、live-region 行為，同轉語言保留狀態。總數喺原生文字轉二進位 slice 加入自己嘅 controls 後增加；嗰批檢查包括明確 Copy 同已揀進位保留，而之前全部套件管理同 shell 檢查保持綠燈。

```powershell
dotnet run --project tests\CheckDigitCore.Tests\CheckDigitCore.Tests.csproj -c Release
```

## Visual evidence · 視覺證據

A fresh native `checkdigit` capture was attempted after final verification. The repository driver reported: `CopyFromScreen is unavailable and the PrintWindow fallback produced a blank or near-uniform WinUI client frame; graphics capture is unavailable in this desktop session.` It rejected the frame and retained no PNG. No stale, blank, synthetic, or managed image is substituted; this is `capture-blocked`, not a visual pass.

完成最後驗證後已經重新嘗試擷取原生 `checkdigit`。repo driver 回報：`CopyFromScreen is unavailable and the PrintWindow fallback produced a blank or near-uniform WinUI client frame; graphics capture is unavailable in this desktop session.` 佢拒絕咗個 frame，亦冇保留 PNG。冇用舊、空白、合成或受控版圖片頂替；狀態係 `capture-blocked`，唔係 visual pass。

- [Canonical feature reference](https://github.com/codingmachineedge/WinForge/blob/main/docs/wiki/features/encoding-ids-codes/checkdigit.md)
- [Native migration record](https://github.com/codingmachineedge/WinForge/blob/main/docs/Native-Cpp-Rewrite.md)
- [Machine-readable parity ledger](https://github.com/codingmachineedge/WinForge/blob/main/docs/cpp-port-parity.json)
- [[Native-Cpp-Rewrite]] · [[Screenshot-Workflow]]

_Part of [[Home]] · WinForge wiki._
