[← 上一篇：附錄 02. 參考資源](./02-api-references.md) | [回到目錄](../README.md)

# 附錄 03. API 設計實戰演練題庫

閱讀完設計模式後，最能將知識內化為設計直覺的方法，是透過**刻意練習（Deliberate Practice）**——挑選特定規模與痛點的系統題目，走過完整的 **ADDR 流程** 並用 **TypeSpec** 產出規格契約。

本附錄整理六道由淺入深的系統設計演練題目，每一題都對應特定的核心能力與 MAP 模式。

---

## 練習路線圖總覽

| 階段 | 題目 | 核心訓練目標 | 對應重點章節 |
| :--- | :--- | :--- | :--- |
| **第一階段：入門基礎** | 1. 短網址服務（URL Shortener） | HTTP 語意、狀態碼精準運用、限流與快取 | [01](../docs/01-foundations.md)、[02](../docs/02-responsibilities.md)、[04](../docs/04-quality.md) |
| **第一階段：入門基礎** | 2. 專案任務追蹤系統（Mini GitHub Issues） | 資源階層、Cursor 分頁、篩選、內嵌 vs 連結、錯誤格式 | [02](../docs/02-responsibilities.md)、[03](../docs/03-structure.md)、[04](../docs/04-quality.md) |
| **第二階段：進階核心** | 3. 訂票／座位預約系統（Ticket Booking） | 狀態機轉換、併發衝突（`409` / `412`）、樂觀鎖 `ETag` | [02](../docs/02-responsibilities.md)、[04](../docs/04-quality.md) |
| **第二階段：進階核心** | 4. 電商結帳與訂單系統（Mini E-Commerce） | 冪等性（`Idempotency-Key`）、試算端點、金額與時間型別 | [02](../docs/02-responsibilities.md)、[03](../docs/03-structure.md)、[04](../docs/04-quality.md) |
| **第二階段：進階核心** | 5. 非同步報表匯出服務（Async Job Processing） | `202 Accepted` 非同步長任務、輪詢／Webhook、批次處理 | [02](../docs/02-responsibilities.md)、[04](../docs/04-quality.md) |
| **第三階段：實戰強化** | 6. 迷你支付／通知閘道（Mini Stripe） | `Public API` 治理、多租戶上下文、版本控制與優雅棄用 | [01](../docs/01-foundations.md)、[04](../docs/04-quality.md)、[05](../docs/05-evolution.md) |

---

## 第一階段：入門基礎（資源建模、HTTP 語意、分頁與錯誤處理）

### 1. 短網址服務（URL Shortener，如 Bitly）
- **為什麼適合練習**：領域模型極度單純，沒有複雜的資料表關聯，能將注意力 100% 集中在 HTTP 語意與防護細節。
- **建議設計的關鍵能力**：
  - 建立短網址（支援系統生成或自訂別名）、跳轉原始網址、查詢點擊統計、停用／刪除短網址。
- **重點鍛鍊模式**：
  - **狀態碼精準運用**：`201 Created`、`301 Moved Permanently` vs `302 Found`（對統計與瀏覽器快取的影響）、`404 Not Found` vs `410 Gone`（已過期連結）。
  - **`Id Element` 與衝突處理**：自訂短碼重複時回傳 `409 Conflict`。
  - **`Rate Limit` 與 `Conditional Request`**：防範惡意刷短碼與快取驗證。

### 2. 專案任務追蹤系統（Mini GitHub Issues / Trello）
- **為什麼適合練習**：最貼近日常 CRUD 以上的真實業務，涵蓋資源階層、大量集合查詢與表單驗證。
- **建議設計的關鍵能力**：
  - 專案下的任務列表查詢（支援狀態、標籤、關鍵字篩選與排序）、建立／更新任務、指派人員、新增留言。
- **重點鍛鍊模式**：
  - **資源邊界**：決定 `/projects/{id}/issues` 與 `/issues/{id}/comments` 的路徑層級，避免出現超過三層的冗長路徑。
  - **`Pagination` 與 `Wish List`**：實作 Cursor-Based 分頁（`pageSize` / `pageToken`）與視圖／欄位裁切。
  - **`Embedded Entity` vs `Linked Information Holder`**：回傳任務列表時，指派人（User）與專案（Project）應內嵌摘要還是僅回傳 ID 與連結？
  - **`Error Report`**：設計包含欄位級 `details` 的驗證錯誤回應（`400` / `422`）。
- **參考標竿**：[GitHub REST API](https://docs.github.com/en/rest)

---

## 第二階段：進階核心（狀態機、冪等性、併發衝突與非同步）

### 3. 訂票／座位預約系統（Ticket Booking / Seat Reservation）
- **為什麼適合練習**：高併發與有限資源場景最容易暴露「把 API 寫成單純資料表 CRUD」的缺陷。
- **建議設計的關鍵能力**：
  - 查詢場次剩餘座位、暫時鎖定座位（保留 10 分鐘）、付款確認出票、主動釋放座位。
- **重點鍛鍊模式**：
  - **`State Transition Operation`**：以明確的領域動作端點（如 `POST /reservations/{id}/confirm`、`/cancel`）表達狀態機轉換，而非直接開放修改 `status` 欄位。
  - **併發與樂觀鎖**：座位已被搶走時回傳 `409 Conflict`；更新預約時透過 `ETag` + `If-Match` 防止覆蓋（`412 Precondition Failed`）。
  - **`Metadata Element`**：清楚表達鎖定到期時間（`expiresAt: utcDateTime`）。

### 4. 電商結帳與訂單系統（Mini E-Commerce）
- **為什麼適合練習**：綜合度最高，幾乎涵蓋所有結構與品質模式（亦為本指南各章節的主軸範例）。
- **建議設計的關鍵能力**：
  - 商品目錄查詢、結帳金額試算（含運費與優惠券）、建立訂單、取消訂單、查詢歷史訂單。
- **重點鍛鍊模式**：
  - **冪等性設計**：在 `POST /orders` 與付款端點強制使用 `Idempotency-Key`，避免網路逾時重試造成重複扣款。
  - **`Processing Resource` 與 `Computation Function`**：將結帳試算獨立為無副作用的處理型端點，不污染訂單資源。
  - **`Parameter Tree` 建模**：使用 `Money` 物件處理金額與幣別，避免浮點數誤差。
- **參考標竿**：[Shopify API](https://shopify.dev/docs/api)

### 5. 非同步報表匯出／媒體轉檔服務（Async Job Processing）
- **為什麼適合練習**：真實系統中許多耗時任務無法在單次 HTTP 請求內完成，必須熟悉非同步 API 契約設計。
- **建議設計的關鍵能力**：
  - 提交大量訂單匯出任務（CSV / PDF）、查詢任務進度、取得下載連結、取消排隊中的任務、批次觸發多筆匯出。
- **重點鍛鍊模式**：
  - **`Data Transfer Resource` 與 `202 Accepted`**：建立任務後立即回傳 `202 Accepted` 與 `Location: /export-jobs/{jobId}`，搭配輪詢狀態端點或 Webhook 回呼通知。
  - **`Request Bundle`**：設計批次請求上限（`@maxItems`）與部分失敗回報格式。

---

## 第三階段：實戰強化（對外開放、多租戶與版本演進）

### 6. 迷你支付／通知閘道（Mini Stripe / Notification Gateway）
- **為什麼適合練習**：強迫自己從 **`Public API` 提供者** 的視角思考開發者體驗（DX）、安全治理與長期演進。
- **建議設計的關鍵能力**：
  - 發起付款意圖（Payment Intent）或發送多通道通知（Email / SMS / Push）、查詢事件日誌、管理 Webhook 訂閱端點。
- **重點鍛鍊模式**：
  - **`Context Representation` 與安全治理**：透過 Headers 傳遞多租戶（`X-Tenant-Id`）、追蹤碼（`X-Correlation-Id`），搭配 `API Key` / `BearerAuth` 與分級 `Rate Plan`。
  - **`Evolution Patterns` 實戰**：刻意為此系統設計 `v1` 與 `v2`（例如將單一 `amount` 改為 `Money` 物件），並以 `@typespec/versioning` 撰寫跨版本規格與 `Deprecation` / `Sunset` 標頭。
- **參考標竿**：[Stripe API](https://docs.stripe.com/api)、[Twilio API](https://www.twilio.com/docs/usage/api)

---

## 刻意練習四步驟（不寫後端程式也能練）

每次任選一道題目，建議花 **1～2 小時** 依序完成以下循環：

1. **走一遍 ADDR（15 分鐘）**
   - 先釐清受眾與可見性（Align），再從使用者情境列出端點與操作職責（Define）。**切忌一開始就畫資料庫 ERD。**
2. **用 TypeSpec 寫出完整契約（40 分鐘）**
   - 撰寫 `main.tsp` 並執行 `tsp compile .`，強迫自己明確定義每個型別、分頁模板、認證方式與 `@error` 狀態碼。
3. **對照標竿與檢核表自我 Review（20 分鐘）**
   - 逐項核對 [README 快速檢核表](../README.md#快速設計檢核表quick-checklist)，並與 [附錄 02](./02-api-references.md) 中的真實業界 API 對照，找出遺漏的邊界情境（如冪等性、限流、併發衝突）。
4. **模擬一次「半年後的需求變更」（15 分鐘）**
   - 替自己出一個新需求（例如：列表需新增統計摘要、某欄位要從單一值改成陣列），檢驗原本的結構設計能否在不破壞舊客戶端的前提下順利演進。

---

[← 上一篇：附錄 02. 參考資源](./02-api-references.md) | [回到目錄](../README.md)
