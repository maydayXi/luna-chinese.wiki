# Database Design

> 來源：2026-10-26 TODO 記錄的 `EfCoreAnalysisCache` 與資料庫配置。

## 環境與技術

| 環境 | Provider | 說明 |
| --- | --- | --- |
| Development | SQLite | 本地執行與測試時使用 |
| Production | Neon PostgreSQL | 由 Npgsql／EF Core 存取 |

原 TODO 記載：已產生 PostgreSQL migration `20260913120430_Initial` 並套用至 Neon；應以實際 migration 與部署設定確認當前 schema。

## 快取資料結構

```mermaid
erDiagram
    Analyses ||--o{ Aliases : "CanonicalKey"
    Analyses {
        string CanonicalKey PK
        string ContentJson
        datetime CreatedAtUtc
    }
    Aliases {
        string Alias PK
        string CanonicalKey FK
    }
```

### `Analyses`

- `CanonicalKey`：主要快取鍵。
- `ContentJson`：序列化後的 `WordAnalysis`；讀取頻率高，未規劃直接查詢內部屬性。
- `CreatedAtUtc`：建立時間。

### `Aliases`

- `Alias`：使用者可能輸入的詞形（含繁體／簡體對應鍵）。
- `CanonicalKey`：指向 `Analyses` 的外鍵；TODO 記錄採 cascade delete。

## 寫入與查詢策略

### Key 正規化（`WordCacheKey`）

- Unicode NFC 正規化。
- 全形 ASCII 轉半形；全形空白一併處理。
- 去除字首字尾空白，將內部連續空白收斂為單一空白。
- **刻意不把繁體轉簡體、也不將簡體轉繁體**，避免多對一詞形造成語義／字形資訊損失。

### `SetAsync`

對 `Word`、`TraditionalWord`、`SimplifiedWord` 分別建立正規化 alias，去重後寫入。採 **first-writer-wins**：既有對應關係不覆寫。原 TODO 記錄先使用 `AnyAsync` 作快路徑，再捕捉唯一鍵競爭導致的 `DbUpdateException` 並清理 ChangeTracker。

### `GetManyAsync`

以「**呼叫端傳入的 key**」為回傳字典 key，而不是 canonical key；成功查得的 `ContentJson` 反序列化後回傳。反序列化失敗的列會略過。

## 序列化與測試

- JSON 讀寫統一使用 `System.Text.Json` 的 `JsonSerializerDefaults.Web`。
- 快取整合測試使用 **SQLite `:memory:`**，而非 EF Core InMemory provider，以保留關聯／唯一鍵等真實資料庫行為。
- 已有 alias 查詢、序列化及併發 first-writer-wins 相關測試（依 TODO 記錄）。

## 連線與機密資訊

- `LunaChineseDbContextFactory` 的設計期連線使用 `LUNA_CHINESE_DB_CONNECTION` 環境變數（依 TODO）。
- Runtime 選擇 SQLite／PostgreSQL；正式環境使用環境變數提供連線設定。
- **切勿在 Wiki、Issue 或 Commit 中放入實際 connection string、密碼或 API key。**

> 注意：TODO 指出 Development 在啟動時使用 `EnsureCreated()`，非 Development 使用 `Migrate()`。這是目前紀錄的實作方式，不代表建議將兩者混用於同一資料庫；修改時請先檢查遷移策略。
