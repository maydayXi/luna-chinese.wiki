# Development Log

> 本頁只記錄重要里程碑，不作為完整 `git log` 的複製品。內容來源為 2026-10-26 TODO；若與 GitHub 歷史有出入，以 Repository 版本記錄為準。

## 2026-08 至 2026-09：基礎建置

| 日期 | 里程碑 | 參考 |
| --- | --- | --- |
| 2026-08-29 | Core 分析流程、介面及模型逐步完成 | `eaaeb85`（文件同步） |
| 2026-09-07 | 建立 Core 測試專案 | [`4b7c7d4`](https://github.com/maydayXi/luna-chinese/commit/4b7c7d4) |
| 2026-09-09 | 完成 `WordCacheKey` 正規化，決定不在 key 層折疊繁簡 | [`38b0b80`](https://github.com/maydayXi/luna-chinese/commit/38b0b80) |
| 2026-09-11 | `EfCoreAnalysisCache` 主要功能完成 | [`011924b`](https://github.com/maydayXi/luna-chinese/commit/011924b) |
| 2026-09-13 | Infrastructure 快取層及 Neon migration 相關工作收尾 | [`5ddf2ac`](https://github.com/maydayXi/luna-chinese/commit/5ddf2ac) |
| 2026-09-14 | 在規劃中補列 Part A 影像抽取 | TODO 規劃更新 |

## 2026-10：影像抽取與錯誤處理

| 日期 | 里程碑 | 參考 |
| --- | --- | --- |
| 2026-10-25 | Gemini `All` 模式影像抽取及 endpoint 主體完成 | [`b5d3494`](https://github.com/maydayXi/luna-chinese/commit/b5d3494) |
| 2026-10-25 | Code review 修正、文件更新，`feat/word-analyze` 合併至 `main` | [PR #1](https://github.com/maydayXi/luna-chinese/pull/1) |
| 2026-10-25 | README 補上版本、架構、API 說明與協作規則 | [`a04fe0d`](https://github.com/maydayXi/luna-chinese/commit/a04fe0d) |
| 2026-10-26 | API 在 buffer 之前驗證圖片大小／型別 | [`f77ffa6`](https://github.com/maydayXi/luna-chinese/commit/f77ffa6) |
| 2026-10-26 | Gemini provider 5xx／timeout 映射及錯誤 body 記錄 | [`0e0465c`](https://github.com/maydayXi/luna-chinese/commit/0e0465c) |
| 2026-10-26 | 修正合併至 `main`，Part A `All` 模式階段完成 | [PR #7](https://github.com/maydayXi/luna-chinese/pull/7) / [`ea333a8`](https://github.com/maydayXi/luna-chinese/commit/ea333a8) |

## 下一個里程碑

**Part B：分析 AI Client。** 當 provider、結構化輸出、批次契約及測試完成後，更新 [[Roadmap]]、[[Architecture]]、[[API-Design]] 與 [[Technical-Decisions]]，並在此記錄完成的 PR。
