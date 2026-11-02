# System Architecture

> 以 2026-10-26 TODO 描述的實作為準；以下區分 **目前已有** 與 **未來規劃**，避免把計畫中的專案誤寫成既有組件。

## 系統組成

```mermaid
flowchart TD
    WEB["Blazor WebAssembly (規劃)"] --> API["LunaChinese.API (.NET 10)"]
    AND["Kotlin Android (規劃)"] --> API
    API --> CORE["LunaChinese.Core"]
    API --> INFRA["LunaChinese.Infrastructure"]
    INFRA --> CORE
    INFRA --> GEM["Gemini API — Part A"]
    INFRA -.-> AI["Analysis AI Provider — 待選定"]
    INFRA --> SQLITE["SQLite — Development"]
    INFRA --> NEON["Neon PostgreSQL — Production"]
    WEB -. "視需求共用 DTO" .-> SHARED["LunaChinese.Shared (規劃)"]
    API -. "視需求共用 DTO" .-> SHARED
```

## 目前的 Solution

| 專案 | 職責 | 現況 |
| --- | --- | --- |
| `LunaChinese.API` | HTTP 邊界、MVC Controller、DI、設定與上傳驗證 | 已建立 |
| `LunaChinese.Core` | 分析契約、領域模型、批次編排、快取 key | 已建立 |
| `LunaChinese.Infrastructure` | EF Core 快取、AI provider client | 已建立（快取與 Gemini 抽取 client） |
| `LunaChinese.Core.Test` | Core／Infrastructure／API 相關測試（依 TODO 記錄） | 已建立 |
| `LunaChinese.Shared` | API 與 Web 可能共用的 DTO | 尚未建立 |
| `LunaChinese.Web` | Blazor WebAssembly | 尚未建立 |
| `android/` | Android 專案目錄 | 目前僅 `.gitkeep` |

## 依賴原則

- `Core` 不依賴 Infrastructure、API 等外層。
- `Infrastructure` 依賴 `Core`，實作其中定義的介面。
- `API` 參考 `Core` 與 `Infrastructure`，負責組裝依賴與傳輸格式。
- 原始規劃稱為五專案架構；目前實際為 API、Core、Infrastructure 加上一個測試專案。**架構名稱與依賴圖以實際程式碼為準。**

## Part A：影像抽取

```mermaid
sequenceDiagram
    actor User
    participant API as WordController
    participant Client as IWordExtractionAiClient / GeminiAiClient
    participant Gemini as Gemini API
    User->>API: POST /api/Word/extract (image, mode)
    API->>API: 驗證檔案、大小、Content-Type
    API->>Client: ExtractionImage + ExtractMode
    Client->>Gemini: generateContent（All）
    Gemini-->>Client: JSON words
    Client-->>API: WordExtractionResult
    API-->>User: ExtractWordsResponse 或 ProblemDetails
```

`All` 模式已完成；`MarkedOnly` 目前不支援，走 `NotSupportedException`，由 API 映射為 501。未來預計評估另一個更適合辨識標記的 provider。

## Part B：批次分析

Core 已具備下列處理順序：

1. 清理／去重輸入詞彙，建立 cache key。
2. 批次查詢快取；命中項目回報 `FromCache = true`。
3. 將快取未命中詞以 **每批最多 10 個**送分析 client。
4. 成功項目寫入快取，失敗項目保留錯誤資訊。
5. 依原始請求順序組合結果，允許部分成功。

**尚缺：** 具體的 `IWordAnalysisAiClient` provider 實作、API 的分析 endpoint 及跨網路進度回報方案。

## 設計邊界

- Core 的 `ExtractionImage` 封裝 Base64 與 MediaType，不直接使用 `IFormFile`。
- API 處理 multipart、HTTP 回應碼與 provider credentials。
- 持久化快取可接受繁／簡不同輸入鍵查詢，但不能在 Core key 正規化時直接合併兩者。

參閱：[[Database-Design]]、[[API-Design]]、[[Technical-Decisions]]。
