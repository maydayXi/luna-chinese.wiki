# LUNA Chinese Wiki

> 以 AI 協助中文學習的應用程式；目前以 .NET 10 後端開發為主，規劃 Web 與 Android 用戶端。

**文件基準：** 2026-10-26 的開發 TODO（`main`，已合併 PR #1 與 PR #7）。本 Wiki 是設計與里程碑文件，不是最新程式碼狀態的即時查詢介面。實作與設定請以主 Repository 為準。

## 專案概覽

LUNA Chinese 的主要能力規劃為：

- **影像擷取單字（Part A）**：使用 AI 從課本影像擷取中文詞彙；`All` 模式已完成，`MarkedOnly` 尚待實作。
- **批次單字分析（Part B）**：提供拼音、繁簡體、韓文／英文解釋、漢字拆解、例句等；Core 的流程已完成，實際 AI client 與 HTTP API 尚待串接。
- **學習用戶端**：規劃 Blazor WebAssembly；後續另有原生 Kotlin Android App。

## 閱讀指南

| 頁面 | 用途 |
| --- | --- |
| [[Roadmap]] | 開發階段、現況、下一步與里程碑 |
| [[Architecture]] | 分層架構、專案組成與依賴關係 |
| [[Database-Design]] | 快取資料模型、正規化與資料庫環境 |
| [[API-Design]] | 現有 HTTP endpoint 與計畫中的 API |
| [[Technical-Decisions]] | 已確定的技術選擇及待決策問題 |
| [[Development-Log]] | 重大完成紀錄與重要 PR／commit |

## 開發工作在哪裡追蹤？

- **GitHub Issues**：具體開發任務、Bug、測試缺口、技術債；完成後關閉。
- **GitHub Milestones / Projects（選用）**：將 Issues 依 Part A／Part B／Web 等階段分類。
- **本 Wiki**：相對穩定的技術知識、跨階段規劃及重要決策。不在這裡複製全部 Issue checkbox。
- **主 Repository 的 `README.md`、`CLAUDE.md`**：啟動方式、開發慣例及需隨程式碼更新的資訊。

## 連結

- [Source Repository](https://github.com/maydayXi/luna-chinese)
- [Issues](https://github.com/maydayXi/luna-chinese/issues)
- [Pull Requests](https://github.com/maydayXi/luna-chinese/pulls)

> **文件維護原則：** 新增功能先開 Issue，實作透過分支與 PR；若改變 API 契約、架構或長期技術決策，合併時一併更新對應 Wiki 頁面。
