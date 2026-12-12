[← 上一篇：05. 演進模式](../docs/05-evolution.md) | [回到目錄](../README.md) | [下一篇：附錄 02. 參考資源 →](./02-api-references.md)

# 附錄 01. OpenAPI 開發工具：TypeSpec

在實踐 **API-First（Design-First）** 與 **ADDR 設計流程** 時，最常遇到的阻力不是觀念本身，而是**「手寫與維護數千行 OpenAPI YAML 太痛苦」**。

**TypeSpec**（由 Microsoft 主導開源）是專為描述 API 契約而設計的領域特定語言（DSL）。它借鏡 TypeScript 的簡潔語法與型別系統，能以極少的程式碼撰寫高可讀、可重用的 API 規格，並透過 Emitter 自動編譯為標準 **OpenAPI 3.0 / 3.1**、JSON Schema 或 Protobuf。

---

## 一、為什麼選擇 TypeSpec？

| 比較項目 | 手寫 OpenAPI YAML | 使用 TypeSpec 編譯產出 OpenAPI |
| :--- | :--- | :--- |
| **可讀性與篇幅** | 冗長、縮排易錯、大量重複 `$ref` | 類 TypeScript 語法，篇幅通常減少 **60%～80%** |
| **重用與抽象能力** | 僅能靠 `$ref` 與 `allOf`，難以表達泛型 | 原生支援 **泛型模板（Templates）**（如 `PagedResponse<T>`）與 `...` 展開 |
| **錯誤檢查** | 多數拼字或型別錯誤要到 lint / runtime 才發現 | 編輯器即時型別檢查、自動補全與重構（VS Code 擴充套件） |
| **跨版本維護** | 需複製多份 YAML 或手動比對差異 | 內建 `@typespec/versioning`，單一來源編譯出多版本 OpenAPI |

---

## 二、快速開始與專案結構

### 1. 環境安裝與初始化

需要 Node.js 18+，透過官方 CLI 快速建立專案：

```bash
# 安裝 TypeSpec 編譯器
npm install -g @typespec/compiler

# 互動式初始化專案（選擇 Generic REST API 範本）
tsp init

# 安裝相依套件並編譯為 OpenAPI 3.0
npm install
tsp compile .
```

### 2. 推薦的專案目錄結構

當 API 規模成長時，建議依「共用元件」與「業務領域」拆分檔案，由 `main.tsp` 統一匯出：

```text
my-shop-api/
├── package.json
├── tspconfig.yaml            # 編譯器與 Emitter 設定（如輸出路徑、OpenAPI 版本）
├── main.tsp                  # 服務入口：@service、@server、@versioned 與匯入各模組
├── common/
│   ├── pagination.tsp        # Quality Pattern：PagedResponse<T> 泛型模板
│   ├── errors.tsp            # Quality Pattern：標準化 @error 模型
│   └── metadata.tsp          # Structure Pattern：Money、AuditMetadata、Link
└── routes/
    ├── products.tsp          # Master Data Holder：商品端點
    └── orders.tsp            # Operational Data Holder：訂單端點
```

### 3. `tspconfig.yaml` 設定範例

```yaml
emit:
  - "@typespec/openapi3"
options:
  "@typespec/openapi3":
    emitter-output-dir: "{output-dir}/openapi"
    file-type: yaml
    openapi-versions:
      - "3.0.0"
```

---

## 三、核心語法與裝飾器速查表

### 1. 常用語法結構

| 語法 | 用途 | 範例 |
| :--- | :--- | :--- |
| `namespace` | 組織服務與邏輯分組 | `namespace ShopApi;` |
| `model` | 定義資料結構（DTO / Payload） | `model Order { id: string; }` |
| `model Foo<T>` | 定義泛型模板（重用分頁、包絡結構） | `model PagedResponse<T> { items: T[]; }` |
| `...Model` | 展開合併既有模型欄位或標頭 | `model Res { ...RateLimitHeaders; }` |
| `interface` | 將同一資源的相關操作分組 | `@route("/orders") interface Orders { ... }` |
| `op` | 定義單一 API 操作與輸入／輸出型別 | `@get op getOrder(@path id: string): Order;` |
| `scalar` | 定義具備語意的純量型別 | `scalar OrderId extends string;` |

### 2. 常用 HTTP 與安全裝飾器（`@typespec/http`）

| 裝飾器 | 說明 |
| :--- | :--- |
| `@service(#{ title: "..." })` | 宣告 API 服務中繼資訊（對應 OpenAPI `info`） |
| `@server("https://...", "desc")` | 宣告伺服器 Base URL |
| `@route("/orders")` | 指定端點路徑（可套用於 `namespace`、`interface` 或 `op`） |
| `@get` / `@post` / `@put` / `@patch` / `@delete` | 指定 HTTP 方法 |
| `@path` / `@query` / `@header` / `@body` | 指定參數綁定位置 |
| `@statusCode` | 明確指定回應狀態碼（如 `201`、`204`、`304`、`429`） |
| `@error` | 標記模型為錯誤回應結構（搭配 Union Type `Order \| ApiError`） |
| `@useAuth(...)` | 宣告認證方式（`BearerAuth`、`ApiKeyAuth`、`OAuth2Auth`） |
| `@doc("...")` | 撰寫 API 文件說明（自動輸出為 OpenAPI `description`） |

---

## 四、整合範例：將五大模式落地為完整 `main.tsp`

以下範例整合了本指南的核心設計模式（`API Description`、`Information Holder`、`Parameter Tree`、`Pagination`、`Error Report`、`Rate Limit` 與 `Versioning`），可直接執行 `tsp compile .` 產出完整的 OpenAPI 3.0 規格：

<details>
<summary>點擊展開完整 <code>main.tsp</code> 範例</summary>

```typespec
import "@typespec/http";
import "@typespec/openapi3";
import "@typespec/versioning";

using TypeSpec.Http;
using TypeSpec.Versioning;

enum Versions {
  v1: "1.0.0",
  v2: "2.0.0",
}

@service(#{ title: "E-Commerce Order API" })
@server("https://api.shop.example.com", "Production")
@useAuth(BearerAuth)
@versioned(Versions)
@route("/v{version}")
namespace ShopApi;

// === Structure Patterns ===

scalar OrderId extends string;

model Money {
  amount: numeric;
  currency: "TWD" | "USD" | "JPY";
}

model AuditMetadata {
  createdAt: utcDateTime;
  updatedAt: utcDateTime;
}

model Order {
  id: OrderId;
  customerId: string;
  status: "pending" | "paid" | "shipped" | "cancelled";
  totalAmount: Money;
  metadata: AuditMetadata;
  @added(Versions.v2)
  note?: string;
}

// === Quality Patterns ===

model PagedResponse<T> {
  items: T[];
  pageInfo: {
    nextPageToken?: string;
    pageSize: int32;
    hasMore: boolean;
  };
}

model RateLimitHeaders {
  @header("X-RateLimit-Limit") limit: int32;
  @header("X-RateLimit-Remaining") remaining: int32;
}

@error
model ApiError {
  @statusCode statusCode: 400 | 401 | 403 | 404 | 422 | 429 | 500;
  errorCode: string;
  message: string;
  traceId: string;
}

// === Responsibility Patterns ===

@route("/orders")
interface Orders {
  /** Retrieval Operation + Pagination */
  @get
  listOrders(
    @query @minValue(1) @maxValue(100) pageSize?: int32 = 20,
    @query pageToken?: string,
    @query status?: "pending" | "paid" | "shipped" | "cancelled",
  ): {
    ...RateLimitHeaders;
    @body result: PagedResponse<Order>;
  } | ApiError;

  /** Retrieval Operation */
  @get
  @route("/{orderId}")
  getOrder(@path orderId: OrderId): Order | ApiError;

  /** State Creation Operation */
  @post
  createOrder(
    @header("Idempotency-Key") idempotencyKey: string,
    @body input: {
      customerId: string;
      items: { productId: string; quantity: int32 }[];
    },
  ): {
    @statusCode statusCode: 201;
    @header location: string;
    @body order: Order;
  } | ApiError;

  /** State Transition Operation */
  @post
  @route("/{orderId}/cancel")
  cancelOrder(
    @path orderId: OrderId,
    @body input: { reason: string },
  ): Order | ApiError;
}
```

</details>

---

## 五、常用 CLI 指令與團隊導入建議

```bash
# 編譯並產出 OpenAPI 文件
tsp compile .

# 監看檔案變更自動重新編譯（開發與 Review 時非常方便）
tsp compile . --watch

# 統一格式化所有 .tsp 檔案
tsp format "**/*.tsp"
```

> [!TIP]
> **CI/CD 整合建議**：
> 1. 將 `tsp compile .` 納入 Pull Request 檢查，確保規格零語法與型別錯誤。
> 2. 針對編譯產出的 OpenAPI YAML 搭配 **oasdiff** 等工具，自動偵測未升級主版本的破壞性變更（Breaking Changes）。
> 3. 以產出的 OpenAPI 規格驅動 Swagger UI / Scalar 文件頁與前端 TypeScript SDK 生成，真正落實單一真相來源。

---

[← 上一篇：05. 演進模式](../docs/05-evolution.md) | [回到目錄](../README.md) | [下一篇：附錄 02. 參考資源 →](./02-api-references.md)
