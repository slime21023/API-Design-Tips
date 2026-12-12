[← 上一篇：03. 結構模式](./03-structure.md) | [回到目錄](../README.md) | [下一篇：05. 演進模式 →](./05-evolution.md)

# 04. 品質模式（Quality Patterns）

**Quality Patterns** 對應 ADDR 流程的 **Refine（精煉品質與演進）** 階段。當 API 的基本功能與資料結構定型後，決定它能否在真實生產環境穩定運作的關鍵，正是**效能控制、資料量管理、錯誤回報、安全性與治理機制**。

本章分為兩大區塊：
- **Part A：資料傳輸與效能優化**（避免過大回應與過度請求）
- **Part B：安全性、錯誤處理與治理**（確保可觀測性與防濫用）

---

## Part A：資料傳輸與效能優化

### 1. Pagination（分頁）

- **核心問題**：當集合資源（如所有商品、歷史訂單）達數萬筆以上時，單次回傳全部資料會耗盡頻寬、記憶體並導致逾時。
- **設計解法**：強制所有集合端點支援分頁，並依據使用場景選擇適當策略：

| 分頁策略 | 參數範例 | 優點 | 缺點與適用場景 |
| :--- | :--- | :--- | :--- |
| **Offset-Based** | `offset=20&limit=10` | 實作簡單、支援跳頁 | 深分頁效能差、資料變動時會漏筆或重複（僅適合小型管理後台） |
| **Cursor-Based**（推薦） | `pageSize=20&pageToken=eyJ...` | 效能穩定、資料增刪不重複 | 不支援任意跳頁（適合大型資料集、無限滾動與外部 API） |

- **TypeSpec 範例**：利用 TypeSpec 泛型模板（Template）定義全站通用的 Cursor-Based 分頁結構。

```typespec
import "@typespec/http";

using TypeSpec.Http;

/** 通用分頁中繼資料 */
model PageInfo {
  nextPageToken?: string;
  pageSize: int32;
  hasMore: boolean;
}

/** 通用分頁回應泛型模板 */
model PagedResponse<T> {
  items: T[];
  pageInfo: PageInfo;
}

model ProductSummary {
  id: string;
  name: string;
  price: numeric;
}

@route("/products")
interface ProductCatalog {
  @get
  listProducts(
    @query @minValue(1) @maxValue(100) pageSize?: int32 = 20,
    @query pageToken?: string,
    @query category?: string,
  ): PagedResponse<ProductSummary>;
}
```

- **適用場景與權衡 (Trade-offs)**：
  - 務必設定合理的 `pageSize` 預設值（如 `20`）與上限（如 `100`），防止呼叫端要求一次撈取百萬筆資料。

---

### 2. Wish List 與 Wish Template（欄位篩選）

- **核心問題**：不同客戶端（例如手機 App 列表頁 vs 網頁詳情頁）對同一資源所需的欄位不同，回傳完整物件會浪費頻寬（Over-fetching）。
- **設計解法**：
  - **`Wish List`**：讓客戶端透過 Query Parameter 明確指定想要的欄位清單（如 `?fields=id,name,price`）。
  - **`Wish Template`**：由客戶端傳入「範例模板」或預定義的視圖名稱（如 `?view=compact` / `?view=full`），兼顧彈性與後端查詢優化。
- **TypeSpec 範例**：

```typespec
import "@typespec/http";

using TypeSpec.Http;

@route("/orders/{orderId}")
interface OrderQuery {
  @get
  getOrder(
    @path orderId: string,
    /** Wish List：指定回傳欄位（逗號分隔） */
    @query fields?: string[],
    /** Wish Template：預定義視圖層級 */
    @query view?: "compact" | "detailed" = "compact",
  ): Record<unknown>;
}
```

- **適用場景與權衡 (Trade-offs)**：
  - **優點**：大幅減少行動端流量與序列化成本。
  - **代價**：自由度高的 `Wish List` 會增加後端欄位白名單驗證與快取鍵（Cache Key）複雜度；多數團隊會優先採用預定義的 `view`（`Wish Template` 變體）。

---

### 3. Conditional Request（條件請求）

- **核心問題**：客戶端重複輪詢（Polling）未變更的資源會浪費頻寬，或在多人同時更新同一筆訂單時發生「遺失更新（Lost Update）」覆蓋衝突。
- **設計解法**：使用 HTTP 內建的驗證器標頭 `ETag` 搭配 `If-None-Match`（快取驗證）與 `If-Match`（樂觀鎖併發控制）。
- **TypeSpec 範例**：

```typespec
import "@typespec/http";

using TypeSpec.Http;

model Product {
  id: string;
  name: string;
  price: numeric;
}

@route("/products/{productId}")
interface ConditionalProductApi {
  /** 讀取快取驗證：若 ETag 未變，回傳 304 Not Modified */
  @get
  getProduct(
    @path productId: string,
    @header("If-None-Match") ifNoneMatch?: string,
  ):
    | {
        @statusCode statusCode: 200;
        @header("ETag") etag: string;
        @header("Cache-Control") cacheControl: string;
        @body product: Product;
      }
    | {
        @statusCode statusCode: 304;
      };

  /** 樂觀鎖更新：若 ETag 不符，回傳 412 Precondition Failed */
  @patch
  updateProduct(
    @path productId: string,
    @header("If-Match") ifMatch: string,
    @body patch: { price?: numeric; name?: string },
  ):
    | Product
    | {
        @statusCode statusCode: 412;
      };
}
```

- **適用場景與權衡 (Trade-offs)**：
  - 極度適合 `Master Data Holder` 與 `Reference Data Holder`（如商品主檔），能讓 CDN 與瀏覽器大幅降低伺服器負載。

---

### 4. Request Bundle（批次請求）

- **核心問題**：在後端整合（`Backend Integration`）或高延遲網路環境中，對 50 筆商品逐一發送 HTTP 請求會產生嚴重的往返延遲（Round-trip Overhead）。
- **設計解法**：提供專屬的批次端點，允許在單一 HTTP 請求中封裝多筆子請求，並在回應中回報各筆的成功或失敗狀態（部分成功常使用 `207 Multi-Status` 或結構化結果陣列）。
- **TypeSpec 範例**：

```typespec
import "@typespec/http";

using TypeSpec.Http;

model StockUpdateItem {
  productId: string;
  delta: int32;
}

model BatchItemResult {
  productId: string;
  status: "succeeded" | "failed";
  errorMessage?: string;
}

@route("/products/batch-stock-updates")
interface BatchProductApi {
  @post
  updateStocks(
    @body request: {
      @minItems(1) @maxItems(100) items: StockUpdateItem[];
    },
  ): {
    results: BatchItemResult[];
  };
}
```

- **適用場景與權衡 (Trade-offs)**：
  - 務必限制單次批次上限（如 `@maxItems(100)`），並明確定義交易語意（全部成功或允許部分成功）。

---

### 5. Embedded Entity vs. Linked Information Holder（內嵌 vs 關聯連結）

- **核心問題**：當訂單（`Order`）關聯到顧客（`Customer`）與商品（`Product`）時，回應中應該直接塞入完整的顧客資料，還是只給一個連結讓呼叫端另外查？
- **設計解法**：
  - **`Embedded Entity`（內嵌實體）**：直接將子實體的完整或摘要資料嵌入回應中，減少請求次數（適合強關聯、高頻同屏顯示的資料）。
  - **`Linked Information Holder`（連結資源）**：僅回傳 ID 與 `Link Element`，由客戶端按需抓取（適合體積大、獨立快取或權限不同的關聯資源）。
- **TypeSpec 範例**：在訂單中內嵌 `OrderItem`（生命週期綁定），而對 `Customer` 採用連結參照。

```typespec
model OrderWithMixedRelations {
  id: string;
  /** Embedded Entity：訂單明細與訂單高度綁定，直接內嵌 */
  items: {
    productId: string;
    productName: string;
    quantity: int32;
  }[];
  /** Linked Information Holder：顧客資料獨立管理，提供 ID 與連結 */
  customer: {
    id: string;
    href: url;
  };
}
```

---

## Part B：安全性、錯誤處理與治理

### 6. Error Report（標準化錯誤回報）

- **核心問題**：若每個端點各自回傳不同格式的錯誤（有的回傳純字串、有的回傳 `{ err: "..." }`，甚至直接洩漏資料庫 Stack Trace），客戶端將無法統一處理錯誤，更會造成資安外洩。
- **設計解法**：
  - 正確使用標準 HTTP 狀態碼區分客戶端錯誤（`4xx`）與伺服器錯誤（`5xx`）。
  - 全站採用一致的錯誤模型（可對齊 **RFC 9457 Problem Details** 或統一結構），包含機器可讀的 `errorCode`、人類可讀的 `message`、欄位級 `details` 與除錯用 `traceId`。
- **TypeSpec 範例**：使用 `@error` 裝飾器定義可重用的標準錯誤模型。

```typespec
import "@typespec/http";

using TypeSpec.Http;

model FieldError {
  field: string;
  reason: string;
}

/** Error Report：全站統一錯誤結構 */
@error
model ApiError {
  @statusCode statusCode: 400 | 401 | 403 | 404 | 409 | 422 | 429 | 500;
  errorCode: string;
  message: string;
  traceId: string;
  details?: FieldError[];
}

@route("/orders")
interface OrderErrorExample {
  @get
  @route("/{orderId}")
  getOrder(@path orderId: string): { id: string } | ApiError;
}
```

> [!CAUTION]
> **切勿在 `500 Internal Server Error` 回應中暴露內部細節**（例如 SQL 語法錯誤、堆疊追蹤、內部主機名稱）。請將詳細日誌寫入後端監控系統，並在 API 回應中僅提供泛用訊息與 `traceId` 供追蹤查詢。

---

### 7. API Key 與認證授權（Authentication & Authorization）

- **核心問題**：未經識別與授權的呼叫端可能竊取敏感資料、竄改訂單或耗盡系統資源。
- **設計解法**：
  - 強制全站使用 **HTTPS (TLS)** 加密傳輸。
  - 依據場景選擇認證方式：對外夥伴或伺服器識別常用 `API Key`（搭配權限範圍與輪替機制），使用者層級存取應採用 **OAuth 2.0 / OpenID Connect（Bearer JWT）**，並落實最小權限原則（RBAC / ABAC）。
- **TypeSpec 範例**：以 `@useAuth` 明確宣告端點所需的認證機制。

```typespec
import "@typespec/http";

using TypeSpec.Http;

alias PartnerApiKey = ApiKeyAuth<ApiKeyLocation.header, "X-API-Key">;
alias UserBearerToken = BearerAuth;

/** 支援兩種認證方式之一 */
@useAuth(UserBearerToken | PartnerApiKey)
@route("/orders")
interface AuthenticatedOrders {
  @get
  listOrders(): string[];
}
```

---

### 8. Rate Limit、Rate Plan 與 SLA（限流與服務治理）

- **核心問題**：單一異常或惡意客戶端的高頻請求可能拖垮整體服務，影響其他正常使用者的可用性。
- **設計解法**：
  - **`Rate Limit`（速率限制）**：限制單位時間內的請求次數，透過回應標頭告知剩餘配額，超額時回傳 `429 Too Many Requests` 與 `Retry-After`。
  - **`Rate Plan`（分級配額方案）**：依客戶方案（如 Free / Pro / Enterprise）配置不同限流與吞吐額度。
  - **`Service Level Agreement (SLA)`**：以契約明確定義可用性（如 99.9%）、延遲目標（P99 < 300ms）與支援承諾。
- **TypeSpec 範例**：將限流標頭封裝為共用 Model，透過 `...` 展開套用至各端點回應。

```typespec
import "@typespec/http";

using TypeSpec.Http;

/** 速率限制標準回應標頭 */
model RateLimitHeaders {
  @header("X-RateLimit-Limit") limit: int32;
  @header("X-RateLimit-Remaining") remaining: int32;
  @header("X-RateLimit-Reset") resetTimestamp: int64;
}

@error
model TooManyRequestsError {
  @statusCode statusCode: 429;
  @header("Retry-After") retryAfterSeconds: int32;
  ...RateLimitHeaders;
  errorCode: "RATE_LIMIT_EXCEEDED";
  message: string;
}
```

---

### 9. Context Representation（上下文傳遞）

- **核心問題**：分散式追蹤、多語系切換（i18n）、多租戶隔離（Multi-tenancy）等橫切關注點（Cross-Cutting Concerns），若混入每個業務請求 Body 會讓資料模型變得極度雜亂。
- **設計解法**：將執行環境上下文統一抽離至 HTTP Headers（`Context Representation`），由 API Gateway 或中介軟體（Middleware）一致解析與傳遞。
- **TypeSpec 範例**：

```typespec
import "@typespec/http";

using TypeSpec.Http;

/** 共用請求上下文標頭 */
model RequestContext {
  @header("X-Correlation-Id") correlationId?: string;
  @header("Accept-Language") acceptLanguage?: string = "zh-TW";
  @header("X-Tenant-Id") tenantId: string;
}

@route("/products")
interface ContextAwareProducts {
  @get
  listProducts(...RequestContext): string[];
}
```

---

## 本章設計檢核表

- [ ] 所有集合查詢皆已實作分頁（優先 Cursor-Based）並設定 `pageSize` 上限？
- [ ] 高頻讀取的資源是否已加上 `ETag` 與 `Cache-Control`（`Conditional Request`）？
- [ ] 是否定義了全站統一的 `@error` 模型（含 `errorCode` 與 `traceId`）且不洩漏內部實作？
- [ ] 所有受保護端點皆已宣告 `@useAuth` 與速率限制（`429` + `Retry-After`）？
- [ ] 追蹤 ID、語系、租戶等橫切資訊是否統一透過 `Context Representation`（Headers）傳遞？

---

[← 上一篇：03. 結構模式](./03-structure.md) | [回到目錄](../README.md) | [下一篇：05. 演進模式 →](./05-evolution.md)
