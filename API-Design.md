# API Design

> 以下只將已完成的路由列為 **Existing API**。尚未實作的契約明確標示為「規劃中」，避免消費端誤用。

## API 風格

- .NET 10 ASP.NET Core API。
- 目前使用 **MVC Controller**（`WordController` + `MapControllers()`），而不是原規劃的 Minimal API。
- Core 負責分析與抽取契約；API 層負責 multipart、輸入驗證、DI 與 HTTP 錯誤映射。

## Existing API：影像抽取

### `POST /api/Word/extract`

**Content-Type:** `multipart/form-data`

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `image` | File | 必填的圖片檔案 |
| `mode` | ExtractMode | 選填，預設 `All`；`MarkedOnly` 目前不支援 |

**已記錄的驗證規則**

- 未上傳檔案：`400 Bad Request`。
- 大於 **10 MB**：`413 Payload Too Large`。
- 不支援的媒體型別或未附 Content-Type：`415 Unsupported Media Type`。
- 允許的類型：JPEG、PNG、WebP、HEIC、HEIF（依 TODO；此處指目前宣告的 MIME 驗證規則）。
- 驗證在讀取上傳串流及 Base64 編碼**之前**執行。

**成功回應概念**（TODO 記錄之 `ExtractWordsResponse`）：

```json
{
  "words": ["蓬勃", "躊躇"]
}
```

上述為示意資料，不代表任何特定圖片的實際抽取結果。允許回傳空陣列，仍視為成功。

**錯誤處理**

| 情況 | HTTP |
| --- | --- |
| `RateLimited` | 429 |
| `ProviderOverloaded` | 503 |
| `Timeout` | 504 |
| `InvalidResponse` | 502 |
| `Unknown` | 500 |
| 未支援的 `MarkedOnly` 模式 | 501 |

錯誤回應使用 `ProblemDetails`；AI provider 的錯誤 body 在日誌中有限長度記錄，不直接回傳給呼叫端。

### 呼叫範例

```bash
curl -X POST "https://<your-api-host>/api/Word/extract"   -F "image=@page.jpg"   -F "mode=All"
```

`<your-api-host>` 是示意佔位文字，並非已部署網址。實際 enum 欄位的繫結格式請以目前 API 的 `.http` 範例及程式碼驗證。

## Planned API：批次單字分析

Core 已定義 `AnalyzeWordsCommand`、`BatchWordAnalysisResult` 及 `WordAnalysisItemResult`；**HTTP route、request/response 對外 JSON 格式尚未在目前 TODO 中定案**，因此此處不預先指定 endpoint 路徑。

待決定的契約要點：

- 要如何傳入多個單字，如何對應每筆成功／失敗。
- 是否使用 SSE 作進度回報（原 TODO 建議，但未定案）。
- HTTP 邊界上的取消、逾時、部分成功回應語意。
- API 回傳 DTO 是否移到規劃中的 `LunaChinese.Shared`。

請將具體實作與契約確認工作放到 Issues，完成後再更新本頁。

## 設定與安全

- Gemini `ApiKey` 以 user-secrets（開發）或部署環境變數提供。
- TODO 記錄正式部署前需提供 `Gemini__Model`、`Gemini__ApiKey`、`ConnectionStrings__Postgres`。
- 不在 Wiki 記錄任何實際憑證或私密上傳內容。
