# Technical Decisions

> 記錄**已採用**的選擇、理由，以及**尚待確認**的事項。不是每個設計問題都要先做決定；尚未定案時應連結至 Issue。

## 已採用

| 主題 | 決策 | 背景／理由 | 狀態 |
| --- | --- | --- | --- |
| 後端 | `.NET 10`，Core／Infrastructure／API 分層 | 讓邏輯與外部 provider 隔離，利於後續 Web／Android 使用 | 已採用 |
| API 型式 | MVC Controller | 實際採 `WordController`、`MapControllers()`；取代原 Minimal API 計畫 | 已採用 |
| Development DB | SQLite | 本地開發；整合測試使用 SQLite `:memory:` | 已採用 |
| Production DB | Neon PostgreSQL | 透過 Npgsql／EF Core 儲存分析快取 | 已採用 |
| 快取內容 | `WordAnalysis` JSON + alias table | 主要讀取整份分析結果，不依內層欄位查詢 | 已採用 |
| 快取衝突 | First-writer-wins | 防止已存在的詞形映射被覆寫 | 已採用 |
| Key 正規化 | NFC、全形折疊、空白正規化；**不折疊繁簡** | 保持繁簡詞形資訊，跨變體改用 alias 映射 | 已採用 |
| 單字分析編排 | 未命中詞每批最多 10 個 | 降低逐詞呼叫 AI 次數 | 已完成 Core 流程 |
| 影像抽取 `All` | Gemini structured output（JSON schema） | 避免寬鬆解析 JSON 字串 | 已採用 |
| 上傳驗證 | API 邊界先檢查大小與媒體型別 | 避免無效檔案被讀進記憶體及送給 provider | 已採用 |

## 尚待決定

| 主題 | 原 TODO 的思考方向 | 後續應產出 |
| --- | --- | --- |
| Part B 分析 provider | 先實測 Gemini 是否適合純文字分析，不預先鎖定 Anthropic | provider 選型、structured output 設計 |
| `MarkedOnly` provider | Gemini 辨識標記品質不佳，考慮能力更強的模型 | 評測與兩 provider 分流策略 |
| `All` prompt 範圍 | 目前著重「課本編號生詞表」；是否擴展至課文頁 | 明確產品需求及測試樣本 |
| Resilience | `Microsoft.Extensions.Http.Resilience`，重試、jitter、斷路器、timeout | 可測試的重試／逾時策略 |
| 進度回報 | SSE／SignalR／輪詢；原 TODO 偏向 SSE | API 契約與前端整合方式 |
| `Shared` 專案 | API 與 Web 是否共用 DTO | 契約邊界和依賴設計 |
| 額外快取 | 可選 in-memory／`HybridCache` | 有性能需求後再評估 |
| Provider fallback | 暫不過早抽象 | 以實測結果決定是否導入 |
| 品牌名稱 | Onji／Hanro 等候選 | 商標、名稱與發音查核 |

## 維護方式

當某個待決定項目完成後，請記下：

1. **Decision**：最終採用什麼。
2. **Context**：需求和當時的限制。
3. **Alternatives**：評估過哪些方案。
4. **Consequences**：代價、限制與後續影響。
5. **References**：對應 Issue、PR 或 commit。

> 如果日後有大量、需要可追蹤提案流程的決策，可將此頁演進為獨立 ADR（Architecture Decision Record）頁面；目前先維持單頁即可。
