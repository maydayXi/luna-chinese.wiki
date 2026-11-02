# Development Roadmap

> **狀態基準：2026-10-26 的 TODO 快照。** 此頁描述階段目標及完成條件；執行細項和最新狀態請參閱 [GitHub Issues](https://github.com/maydayXi/luna-chinese/issues)。

## 階段總覽

| 階段 | 依 TODO 記錄的現況 | 主要目標 |
| --- | --- | --- |
| Foundation / Core | ✅ 已完成 | 專案骨架、批次分析核心流程、快取 key 正規化、單元測試 |
| Infrastructure — Cache | ✅ 已完成 | EF Core 持久化、alias、first-writer-wins、SQLite／Neon、整合測試 |
| Part A — Image Extraction (`All`) | ✅ 已完成 | Gemini 抽取、HTTP endpoint、上傳驗證、錯誤映射、測試 |
| Part A — Hardening & `MarkedOnly` | 🟡 尚待完成 | Resilience、測試缺口、prompt 範圍決策與標記擷取 |
| Part B — Word Analysis AI Client | ⏳ 下一個主要階段 | 評估 provider、結構化輸出、批次分析 client、錯誤處理及測試 |
| Word Analysis API | ⏳ 尚未完成 | 分析 client/service DI、API endpoint、跨 HTTP 進度回報 |
| Shared / Web | ⏳ 未開始 | 共用 DTO（視需求）、Blazor WASM 學習介面 |
| Android | 🔭 後續規劃 | 原生 Kotlin App |
| Branding | 🔭 後續規劃 | 名稱評估、商標與 App Store 查重 |

## 近期開發順序（原 TODO 建議）

1. **Part B 分析 client**：先評估 AI provider，抽出可共用的 HTTP 錯誤碼映射；完成 client、結構化輸出與測試。
2. **Part A 補強**：Gemini client resilience、補測試缺口、決定 `All` prompt 是否支援課文頁。
3. **`MarkedOnly` 模式**：評估更適合辨識畫線／圈選的模型，以及同一抽取介面下的雙 provider 分流。
4. **進度回報**：決定 SSE／SignalR／輪詢方案；原清單偏向 SSE，但尚未定案。
5. **分析 API**：將分析 client 和 `IWordAnalysisService` 接入 DI，新增正式 endpoint。
6. **Shared → Web**：建立共用合約（如確有需要）及 Blazor WASM UI；包含掃描、`All`／`MarkedOnly`、pending 詞彙清單。
7. **Android 與品牌**：後續處理。

## 階段驗收方向

### Part B — AI Client

- 每個輸入詞對應一筆結果，`RequestedWord` 原樣回傳。
- AI 結果符合 `WordAnalysis`／`CharacterAnalysis`／`ExampleSentence` 的資料契約。
- 可分類處理 provider 回傳的錯誤、逾時與取消。
- 具備 mock `HttpMessageHandler` 的測試。

### Word Analysis API

- API 能使用已完成的 Core 批次流程。
- 確認進度傳輸設計及 API 契約。
- 符合現有 MVC Controller 寫法（目前不計畫改回 Minimal API）。

### Web MVP

- 手動輸入與圖片擷取的單字能加入 pending 清單。
- pending 清單支援去重、刪除及後續送分析。
- 顯示分析結果；繁簡、拼音及韓／英內容與後端契約一致。

## 相關追蹤

- [Open Issues](https://github.com/maydayXi/luna-chinese/issues?q=is%3Aissue+is%3Aopen)
- [Closed Issues](https://github.com/maydayXi/luna-chinese/issues?q=is%3Aissue+is%3Aclosed)

> 不建議在 Wiki 重複逐項勾選與 Issue 完全相同的任務。階段完成時更新此頁，任務完成時關閉對應 Issue。
