[← 上一篇：01. 基礎模式](./01-foundations.md) | [回到目錄](../README.md) | [下一篇：03. 結構模式 →](./03-structure.md)

# 02. 職責模式（Responsibility Patterns）

**Responsibility Patterns** 對應 ADDR 流程的 **Define（定義邊界與職責）** 階段。它協助我們回答兩個核心問題：
1. **這個端點（Endpoint）在架構中扮演什麼角色？**（Architectural Roles）
2. **這項操作（Operation）會對系統狀態造成什麼影響？**（Operation Responsibilities）

釐清職責能避免設計出「什麼都做」的龐大端點，或誤用 HTTP 方法導致快取失效與非預期副作用。

---

## 模式總覽

```mermaid
flowchart TD
    R["Responsibility Patterns"] --> AR["端點架構角色<br/>Architectural Roles"]
    R --> OR["操作職責<br/>Operation Responsibilities"]

    AR --> PR["Processing Resource<br/>處理型資源"]
    AR --> IHR["Information Holder Resource<br/>資訊持有型資源"]
    IHR --> IHR1["Master Data / Operational Data / Reference Data<br/>Link Lookup / Data Transfer"]

    OR --> O1["Retrieval Operation（查詢）"]
    OR --> O2["State Creation Operation（建立）"]
    OR --> O3["State Transition Operation（狀態轉換）"]
    OR --> O4["Computation Function（純運算）"]
```

---

## 一、端點架構角色（Architectural Roles）

### 1. Information Holder Resource（資訊持有型資源）

- **核心問題**：系統中的資料型態各有不同的變更頻率、生命週期與存取特性，若混為一談，會難以決定快取策略、權限控管與資料歸屬。
- **設計解法**：將以「提供與管理資料」為核心職責的端點定義為 `Information Holder Resource`，並依資料本質細分為五種子類型：

| 子類型 | 職責與特性 | 電商系統範例 |
| :--- | :--- | :--- |
| **`Master Data Holder`**（主資料） | 核心業務實體，變更頻率低、被廣泛參照 | `/products`（商品主檔）、`/customers`（顧客主檔） |
| **`Operational Data Holder`**（營運資料） | 業務流程產生的交易與動態狀態，變更頻繁 | `/orders`（訂單）、`/payments`（付款紀錄） |
| **`Reference Data Holder`**（參照資料） | 幾乎不變的代碼表、選項清單，適合長期快取 | `/countries`（國家代碼）、`/currencies`（幣別） |
| **`Link Lookup Resource`**（連結查詢） | 專門維護資源間關聯或導覽目錄的索引端點 | `/customers/{id}/order-links` |
| **`Data Transfer Resource`**（資料暫存交換） | 作為兩個系統間的非同步交換緩衝區（如批次上傳／匯出） | `/order-exports/{jobId}` |

- **TypeSpec 範例**：區分主資料（`Master Data Holder`）與營運資料（`Operational Data Holder`）的端點設計。

```typespec
import "@typespec/http";

using TypeSpec.Http;

/** Master Data Holder：商品主檔（適合搭配較長快取與 ETag） */
model Product {
  id: string;
  sku: string;
  name: string;
  price: numeric;
}

@route("/products")
interface ProductHolder {
  @get
  @route("/{productId}")
  getProduct(@path productId: string): Product;
}

/** Operational Data Holder：訂單交易資料（狀態隨流程持續演進） */
model Order {
  id: string;
  customerId: string;
  status: "pending" | "paid" | "shipped" | "cancelled";
  totalAmount: numeric;
}

@route("/orders")
interface OrderHolder {
  @get
  @route("/{orderId}")
  getOrder(@path orderId: string): Order;
}
```

- **適用場景與權衡 (Trade-offs)**：
  - 明確區分五種子類型後，架構師能立即判斷哪些資源適合 CDN 快取（`Reference` / `Master`），哪些需要嚴格一致性與稽核（`Operational`）。

---

### 2. Processing Resource（處理型資源）

- **核心問題**：並非所有業務能力都適合硬套成「對資料表做 CRUD」，例如結帳試算、驗證優惠券、觸發通知或派送任務。
- **設計解法**：將以「執行特定業務邏輯、動作或運算」為核心的端點設計為 `Processing Resource`，聚焦於輸入與處理結果，而非持久化的資源狀態。
- **TypeSpec 範例**：結帳價格試算端點（不寫入訂單，只負責運算折扣與運費）。

```typespec
import "@typespec/http";

using TypeSpec.Http;

model PricingQuoteRequest {
  items: { productId: string; quantity: int32 }[];
  couponCode?: string;
  shippingCountry: string;
}

model PricingQuoteResponse {
  subtotal: numeric;
  discount: numeric;
  shippingFee: numeric;
  grandTotal: numeric;
}

/** Processing Resource：專責結帳金額試算 */
@route("/pricing-calculator")
interface PricingProcessor {
  @post
  @route("/quote")
  calculateQuote(@body request: PricingQuoteRequest): PricingQuoteResponse;
}
```

- **適用場景與權衡 (Trade-offs)**：
  - **優點**：避免為了符合純粹 REST 教條而創造無意義的假資源（如 `POST /quotes` 卻根本不存資料庫）。
  - **注意**：不要濫用 `Processing Resource` 把整個 API 寫回 RPC 風格（如 `/getOrder`、`/updateOrder`）；有明確狀態生命週期的實體仍應優先使用 `Information Holder Resource`。

---

## 二、操作職責（Operation Responsibilities）

每個端點上的操作，都應明確歸類為以下四種職責之一，以確保 **安全性（Safe）** 與 **冪等性（Idempotent）** 符合 HTTP 語意：

| 操作職責 | 說明 | 建議 HTTP 方法 | Safe（無副作用） | Idempotent（冪等） |
| :--- | :--- | :--- | :---: | :---: |
| **`Retrieval Operation`** | 讀取資料，不改變任何伺服器狀態 | `GET` | ✅ | ✅ |
| **`State Creation Operation`** | 建立新資源或新的業務實體 | `POST`（或由客戶端定 ID 的 `PUT`） | ❌ | 視實作（建議搭配 `Idempotency-Key`） |
| **`State Transition Operation`** | 修改現有資源狀態或觸發狀態機轉換 | `PUT` / `PATCH` / `DELETE` / `POST`（子動作） | ❌ | `PUT`/`DELETE` 必須冪等 |
| **`Computation Function`** | 依輸入計算並回傳結果，不改變伺服器狀態 | `GET`（參數少）或 `POST`（複雜輸入） | ✅ | ✅ |

### TypeSpec 範例：完整對照四種操作職責

```typespec
import "@typespec/http";

using TypeSpec.Http;

model CreateOrderInput {
  customerId: string;
  items: { productId: string; quantity: int32 }[];
}

model CancelOrderInput {
  reason: string;
}

model Order {
  id: string;
  status: "pending" | "paid" | "shipped" | "cancelled";
}

@route("/orders")
interface OrderOperations {
  /** 1. Retrieval Operation：安全且冪等，可被快取 */
  @get
  @route("/{orderId}")
  getOrder(@path orderId: string): Order;

  /** 2. State Creation Operation：建立新資源，回傳 201 Created 與 Location */
  @post
  createOrder(
    @header("Idempotency-Key") idempotencyKey: string,
    @body input: CreateOrderInput,
  ): {
    @statusCode statusCode: 201;
    @header location: string;
    @body order: Order;
  };

  /** 3. State Transition Operation：明確的領域狀態轉換動作 */
  @post
  @route("/{orderId}/cancel")
  cancelOrder(
    @path orderId: string,
    @body input: CancelOrderInput,
  ): Order;

  /** 4. Computation Function：純運算，不改變伺服器狀態 */
  @get
  @route("/{orderId}/estimated-delivery")
  estimateDelivery(
    @path orderId: string,
    @query postalCode: string,
  ): {
    estimatedDays: int32;
    estimatedDate: plainDate;
  };
}
```

> [!WARNING]
> **切勿讓 `GET` 產生狀態變更！** 網路爬蟲、代理伺服器或瀏覽器預載（Prefetch）都可能自動重送 `GET` 請求。任何會改變資料庫或觸發外部動作的操作，都絕不能設計為 `Retrieval Operation`。

> [!TIP]
> **關於 `State Transition Operation` 的 `PATCH` vs 子動作 `POST`**：
> - 單純更新欄位屬性（例如修改收件地址）→ 使用 `PATCH /orders/{orderId}`。
> - 涉及複雜業務規則與狀態機轉換（例如取消訂單、退款、出貨）→ 使用語意明確的子動作端點（如 `POST /orders/{orderId}/cancel`），可讀性與驗證邏輯都更清晰。

---

## 本章設計檢核表

- [ ] 每個端點是否都明確區分為 `Information Holder Resource` 或 `Processing Resource`？
- [ ] 所有 `Retrieval Operation` 與 `Computation Function` 是否保證無副作用（Safe）？
- [ ] `State Creation Operation` 是否正確回傳 `201 Created`（並考慮防重複提交的 `Idempotency-Key`）？
- [ ] 複雜的業務狀態轉換是否使用明確的語意動作，而非讓呼叫端直接改寫 `status` 欄位？

---

[← 上一篇：01. 基礎模式](./01-foundations.md) | [回到目錄](../README.md) | [下一篇：03. 結構模式 →](./03-structure.md)
