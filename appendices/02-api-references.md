[← 上一篇：附錄 01. TypeSpec](./01-typespec.md) | [回到目錄](../README.md) | [下一篇：附錄 03. 實戰演練題庫 →](./03-design-exercises.md)

# 附錄 02. 優秀 API 設計與實務參考資源

學習 API 設計最有效的方式之一，就是直接研讀**經過大規模生產環境考驗的真實 API** 與**大型科技公司的公開設計規範**。

本附錄精選業界公認的標竿實戰 API、大廠 Style Guides 與核心 RFC 標準，並標註各自對應本指南的 **MAP 設計模式亮點**，方便你在設計自家 API 時對照借鏡。

---

## 一、業界標竿實戰 API（Real-World APIs）

| API 服務 | 官方文件連結 | 值得借鏡的設計亮點（對應本書模式） |
| :--- | :--- | :--- |
| **Stripe API** | [Stripe API Reference](https://docs.stripe.com/api) | **公認的 RESTful 設計黃金標準**：帶前綴的 `Id Element`（`cus_`、`pi_`）、`Idempotency-Key` 冪等機制、Cursor-Based `Pagination`、`expand` 動態切換 `Embedded Entity` 與 `Linked Information Holder`、日期型 `Version Identifier` 與極具可讀性的 `Error Report`。 |
| **GitHub REST API** | [GitHub REST API Docs](https://docs.github.com/en/rest) | 經典的 `Conditional Request`（`ETag` / `If-None-Match`）、標準 `Link` Header 分頁、透明的 `X-RateLimit-*` 限流標頭，以及以 `X-GitHub-Api-Version` Header 實踐的 `Version Identifier`。 |
| **Shopify API** | [Shopify.dev API Docs](https://shopify.dev/docs/api) | **電商領域實戰標竿**：每季釋出固定版本的 `Limited Lifetime Guarantee`（支援 12 個月）、明確的 `Deprecation` 與 `Sunset` 標頭，以及完善的 Webhook 與大量資料批次處理設計。 |
| **PayPal REST API** | [PayPal REST APIs](https://developer.paypal.com/api/rest/) | 完整落實 `Link Element`（HATEOAS）導覽與狀態轉換動作、請求層級冪等鍵（`PayPal-Request-Id`），以及結構清晰的交易錯誤回報。 |
| **Cloudflare API** | [Cloudflare API Docs](https://developers.cloudflare.com/api/) | 全站高度一致的 `Parameter Forest` 回應包絡（`result`、`success`、`errors`、`messages`、`result_info`），以及細粒度的 API Token 最小權限授權設計。 |
| **Twilio API** | [Twilio REST API](https://www.twilio.com/docs/usage/api) | 清晰的資源階層設計、每種錯誤皆附帶獨立文件連結的 `Error Report`，以及高可靠性的非同步回呼（Webhook）簽章驗證實務。 |
| **Slack Web API** | [Slack Web API Methods](https://api.slack.com/web) | **務實的 `Processing Resource` 典範**：刻意採用 RPC 風格（如 `chat.postMessage`、`conversations.list`），非常適合用來對照「資源導向（REST）」與「動作導向（RPC）」在不同業務場景下的取捨。 |
| **LINE Messaging API** | [LINE Messaging API Reference](https://developers.line.biz/en/reference/messaging-api/) | 亞洲開發者高頻接觸的實戰 API，具備明確的 `X-Line-Retry-Key` 冪等防重送機制、清晰的速率限制規範與標準化 Webhook 事件結構。 |

> [!TIP]
> **研讀實戰 API 的建議方法**：
> 瀏覽上述 API 文件時，可以帶著本指南的清單去觀察它們如何回答這四個問題：
> 1. 它的列表查詢如何設計 **分頁與篩選**（`Pagination` / `Wish List`）？
> 2. 它的錯誤回應包含哪些欄位（`Error Report`）？
> 3. 它的寫入端點如何防止網路重試造成重複下單（`Idempotency`）？
> 4. 它如何處理破壞性變更與舊版退場（`Evolution Patterns`）？

---

## 二、大型科技公司官方 API 設計規範（Style Guides）

若你需要為團隊建立內部的 API 設計規範（API Governance），以下公開指南是最具參考價值的藍本：

| 組織 / 專案 | 連結 | 特色與涵蓋重點 |
| :--- | :--- | :--- |
| **Google API Improvement Proposals (AIP)** | [google.aip.dev](https://google.aip.dev/) | 業界最嚴謹、系統化的資源導向設計規範。涵蓋標準方法、自訂方法（Custom Methods）、分頁、過濾語法、長時間任務（LRO）與錯誤模型。 |
| **Microsoft REST API Guidelines** | [microsoft/api-guidelines](https://github.com/microsoft/api-guidelines) | 涵蓋 Azure 等大型雲端服務的實戰經驗（版本策略、非同步操作、回傳格式與一致性規範），也是 **TypeSpec** 誕生的設計基礎。 |
| **Zalando RESTful API Guidelines** | [opensource.zalando.com](https://opensource.zalando.com/restful-api-guidelines/) | 歐洲大型電商公開的極詳盡企業級規範，強制採用 RFC 9457 Problem Details，涵蓋命名、演化、安全性與事件驅動設計，極具實務參考價值。 |
| **Adidas API Guidelines** | [adidas.gitbook.io/api-guidelines](https://adidas.gitbook.io/api-guidelines/) | 篇幅精練、條理分明的現代化 API 設計與治理手冊，適合中小團隊快速導入參考。 |

---

## 三、核心標準、理論與開發工具

### 1. 本指南核心理論與書籍網站
- **[Microservice API Patterns (MAP)](https://microservice-api-patterns.org/)**：*Patterns for API Design* 原書作者群維護的官方模式網站，完整收錄所有模式的決策樹與關聯圖。
- **[API-University / API Stylebook](https://apistylebook.com/)**：依主題（如命名、分頁、版本、錯誤處理）橫向比較各大廠設計規範的索引網站。

### 2. 關鍵 IETF RFC 標準
- **[RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)**：HTTP 方法語意（Safe / Idempotent）、狀態碼與條件請求（`ETag` / `If-Match`）的權威定義。
- **[RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)**：HTTP API 標準化錯誤回應格式（`application/problem+json`，取代舊版 RFC 7807）。
- **[RFC 8594 — The Sunset HTTP Header Field](https://www.rfc-editor.org/rfc/rfc8594)**：宣告端點預計下線時間的標準 `Sunset` 回應標頭。

### 3. 規格語言與自動化檢查工具
- **[TypeSpec Official Documentation](https://typespec.io/)**：本指南採用的現代化 API-First 規格語言官方文件與線上 Playground。
- **[OpenAPI Specification](https://spec.openapis.org/oas/latest.html)**：RESTful API 描述規格的產業標準。
- **[Spectral (Stoplight)](https://docs.stoplight.io/docs/spectral)**：可自訂規則的 OpenAPI / AsyncAPI Linter，適合在 CI 中自動檢查團隊規範。
- **[oasdiff](https://github.com/oasdiff/oasdiff)**：比對前後版本 OpenAPI 規格差異並自動偵測 Breaking Changes 的 CLI 工具。

---

[← 上一篇：附錄 01. TypeSpec](./01-typespec.md) | [回到目錄](../README.md) | [下一篇：附錄 03. 實戰演練題庫 →](./03-design-exercises.md)
