# Text to Binary · 文字轉二進位

> **Native C++ utility slice · 原生 C++ utility slice:** functional, accessibility, and documentation evidence passes. The parity ledger remains **in progress** solely because the required current native screenshot is `capture-blocked`. · 功能、無障礙同文件證據已通過；只因指定嘅最新原生截圖係 `capture-blocked`，對等清單仍然如實標示**進行中**。

`binarytext`, `textbinary`, and `module.binarytext` all open the native C++/WinRT page. Conversion runs locally in standard C++; it does not host the CLR, start a managed process, call a network service, or touch files, registry, persistence, elevation, or secrets.

`binarytext`、`textbinary` 同 `module.binarytext` 全部會開原生 C++/WinRT 頁面。轉換直接喺本機標準 C++ 執行，唔會 host CLR、啟動受控 process、呼叫網絡服務，亦唔會掂檔案、registry、持久化、提升權限或機密。

## What it converts · 轉換範圍

| Direction · 方向 | Native behavior · 原生行為 |
|---|---|
| Text → codes · 文字 → 數字碼 | Encodes the UTF-8 bytes of the supplied UTF-16 text as space-separated binary, decimal, octal, or uppercase two-digit hexadecimal values. Binary bytes are padded to eight bits. · 將輸入 UTF-16 文字嘅 UTF-8 位元組編碼成空格分隔嘅二進位、十進位、八進位或大楷兩位十六進位值；二進位每個位元組補足八位。 |
| Codes → text · 數字碼 → 文字 | Parses byte values back to UTF-16 with the managed UTF-8 replacement fallback. · 將位元組值解碼返 UTF-16，無效 UTF-8 會跟受控版用替代字元。 |

- Token separators are spaces, tabs, CR/LF, and commas. Each raw token also receives the same Unicode whitespace trimming as the managed reference. · token 分隔符係空格、tab、CR/LF 同逗號；每個 raw token 都會跟受控參考做同一套 Unicode 空白修剪。
- Matching `0b`, `0o`, and `0x` prefixes are accepted only for binary, octal, and hexadecimal respectively. · 只有相應嘅二進位、八進位同十六進位會接受配對 `0b`、`0o`、`0x` prefix。
- A malformed digit or a value above `255` fails the entire decode and leaves no partial output. · 數字格式錯誤或者大過 `255` 會令整次解碼失敗，唔會留低部分輸出。
- The decoder matches the managed fallback for valid continuation prefixes followed by a bad byte, semantically invalid UTF-8 lead ranges, truncated sequences, overlong encodings, surrogate bytes, and out-of-range scalars. The encoder replacement-encodes unpaired UTF-16 surrogates. · decoder 會跟受控版處理有效 continuation prefix 後面跟錯誤位元組、語義無效 UTF-8 lead range、截斷 sequence、overlong encoding、surrogate bytes 同超範圍 scalar；encoder 會將未配對 UTF-16 surrogate 編碼成替代字元。

## Native page contract · 原生頁面合約

| Automation ID | Control / contract · 控制項／合約 |
|---|---|
| `NativeBinaryTextBase` | Selected base picker; selection survives English, Cantonese, and bilingual rerender. · 已揀進位選擇器；轉英文、粵語或雙語後會保留。 |
| `NativeBinaryTextInput` / `NativeBinaryTextOutput` | Editable input and read-only output; input/output survive language rerender. · 可編輯輸入同只讀輸出；轉語言後會保留。 |
| `NativeBinaryTextEncode` / `NativeBinaryTextDecode` | Explicit conversion actions; invalid decoding clears stale output. · 明確轉換動作；無效解碼會清除舊輸出。 |
| `NativeBinaryTextSwap` | Moves output to input and clears output. · 將輸出搬去輸入並清空輸出。 |
| `NativeBinaryTextCopy` | The sole clipboard path. It runs only after explicit operator action and reports empty-output or clipboard failures in the polite caution-styled status region. · 唯一剪貼簿路徑；只會喺操作員明確撳掣後執行，空輸出或剪貼簿失敗會喺有 caution 樣式嘅 polite status region 報告。 |
| `NativeBinaryTextStatus` | Localized polite live-region status. · 本地化 polite live-region 狀態。 |

## Verification · 驗證

| Evidence · 證據 | Result · 結果 |
|---|---:|
| Native Debug aggregate · 原生 Debug 總檢查 | **233 / 233** |
| Native Release aggregate · 原生 Release 總檢查 | **233 / 233** |
| Focused native Text to Binary cases · 原生文字轉二進位專項 | **25 / 25** |
| Linked managed-reference regression · 連結嘅受控參考回歸 | **18 / 18** |
| Process-owned UI Automation · 自有 process UI Automation | **59 / 59** |

The native aggregate is 191 core route/package-manager checks plus 42 parser checks. The focused binary-text vectors include all four bases, prefixes, separators, Unicode trim handling, atomic rejection, malformed UTF-8 fallback boundaries, malformed UTF-16, and Unicode round trips. The linked managed suite is a reference regression rather than an automated native-vs-managed process comparison.

原生總檢查係 191 個 core route／package-manager 檢查加 42 個 parser 檢查。文字轉二進位專項 vector 涵蓋四個進位、prefix、分隔、Unicode trim、原子式拒絕、無效 UTF-8 fallback 邊界、錯誤 UTF-16 同 Unicode round trip。連結嘅受控套件係參考回歸，唔係自動原生對受控 process 比較。

The UI Automation smoke explicitly drives binary and hexadecimal conversions, Move output to input, Copy after decoded output, malformed-output clearing, localized accessibility names, selected-base/input/output retention across a language rerender, and every route alias. It is interaction evidence, not visual evidence.

UI Automation smoke 會明確操作二進位同十六進位轉換、將輸出搬去輸入、解碼輸出後嘅 Copy、無效輸出清空、本地化無障礙名稱、轉語言後保留已揀進位／輸入／輸出，同全部 route alias。佢係互動證據，唔係視覺證據。

```powershell
tests\native\WinForge.Core.Tests\bin\x64\Release\WinForge.Core.Tests.exe
dotnet run --project tests\BinaryTextCore.Tests\BinaryTextCore.Tests.csproj -c Release
powershell -ExecutionPolicy Bypass -File eng\native\Invoke-NativeShellSmoke.ps1
```

## Visual evidence · 視覺證據

The required 2026-07-13 native driver capture was retried after the final audit fixes with `driver.ps1 -Native -Page binarytext -WaitMs 5000 -Out …`. The exact blocker remains: `CopyFromScreen is unavailable and the PrintWindow fallback produced a blank or near-uniform WinUI client frame; graphics capture is unavailable in this desktop session.` The driver rejected the frame and retained no PNG. No blank, stale, synthetic, or managed screenshot was created, replaced, reused, or presented as native evidence. This page is `capture-blocked`, not visual-pass.

2026-07-13 最後 audit 修正後已經用 `driver.ps1 -Native -Page binarytext -WaitMs 5000 -Out …` 重新嘗試指定原生截圖。確實阻礙仍然係：`CopyFromScreen is unavailable and the PrintWindow fallback produced a blank or near-uniform WinUI client frame; graphics capture is unavailable in this desktop session.` driver 拒絕咗呢個 frame，亦冇保留 PNG。冇建立、替換、重用或者將空白、舊、合成或受控版截圖當成原生證據。呢頁係 `capture-blocked`，唔係 visual-pass。

- [Canonical feature reference](https://github.com/codingmachineedge/WinForge/blob/main/docs/wiki/features/markup-docs-symbols/binarytext.md)
- [Native migration record](https://github.com/codingmachineedge/WinForge/blob/main/docs/Native-Cpp-Rewrite.md)
- [Machine-readable parity ledger](https://github.com/codingmachineedge/WinForge/blob/main/docs/cpp-port-parity.json)
- [[Native-Cpp-Rewrite]] · [[Screenshot-Workflow]]

_Part of [[Home]] · WinForge wiki._
