[← 上一篇：00. ADDR 設計流程](./00-addr-process.md) | [回到目錄](../README.md) | [下一篇：02. 職責模式 →](./02-responsibilities.md)

# 01. 基礎模式（Foundation Patterns）

**Foundation Patterns** 對應 ADDR 流程的 **Align（對齊目標）** 階段，處理的是最高層次的架構決策：**這支 API 要給誰用？屬於哪種整合情境？以及如何正式描述這份契約？**

這些基礎決定會直接影響後續的安全性強度、文件精細度與版本相容性承諾。

---

## 模式總覽

| 分類 | Pattern | 核心焦點 |
| :--- | :--- | :--- |
| **API 可見性** | `Public API` | 面向外部未知開發者，強調穩定性、自助文件與嚴格治理 |
| **API 可見性** | `Community API` | 面向受控的合作夥伴或特定生態系，兼顧彈性與信任邊界 |
| **API 可見性** | `Solution-Internal API` | 僅供單一系統內部微服務或前內部團隊使用，迭代最快速 |
| **整合方向** | `Frontend Integration` | 服務 UI（Web / Mobile），重視低延遲、精簡資料與聚合 |
| **整合方向** | `Backend Integration` | 系統對系統（S2S），重視高吞吐、批次處理與嚴格契約 |
| **契約描述** | `API Description` | 以機器可讀的規格（如 TypeSpec → OpenAPI）作為唯一契約來源 |

---

## 一、API 可見性（API Visibility）

### Public API / Community API / Solution-Internal API

- **核心問題**：如果沒有明確界定 API 的曝光範圍與使用者群體，團隊很容易陷入兩難——對內部 API 過度設計治理流程，或對外部 API 輕率進行破壞性變更。
- **設計解法**：根據呼叫端與提供端的組織邊界，明確將每支 API 歸類為以下三者之一，並在契約與閘道（API Gateway）層級套用對應規則：

| 比較維度 | `Public API`（公開） | `Community API`（合作夥伴） | `Solution-Internal API`（系統內部） |
| :--- | :--- | :--- | :--- |
| **目標受眾** | 任何外部開發者（未知客戶端） | 簽約夥伴、特定 B2B 客戶 | 同組織或同系統內的服務／團隊 |
| **安全認證** | OAuth 2.0 / API Key + 嚴格限流 | mTLS / OAuth 2.0 Client Credentials | 內網隔離 + Service Mesh / 內部 Token |
| **向後相容要求** | 極高（需長期版本承諾與棄用期） | 高（可與夥伴協調升級時程） | 中（可透過共同部署同步更新） |
| **文件與 SDK** | 必須完備且自助化 | 完整文件 + 整合指南 | 簡潔清晰、可由 TypeSpec 自動生成 |

- **TypeSpec 範例**：透過不同的 `namespace`、`@server` 與 `@useAuth` 明確區分不同可見性的服務邊界。

```typespec
import "@typespec/http";

using TypeSpec.Http;

/** Public API：對外公開的商品目錄查詢服務 */
@service(#{ title: "Shop Public Catalog API" })
@server("https://api.shop.example.com/public", "Public Production")
@useAuth(ApiKeyAuth<ApiKeyLocation.header, "X-API-Key">)
namespace ShopPublicApi {
  @get
  @route("/products")
  op listProducts(): string[];
}

/** Solution-Internal API：僅供內部結帳服務呼叫的庫存保留端點 */
@service(#{ title: "Inventory Internal API" })
@server("https://inventory.internal.shop.local", "Internal Cluster")
@useAuth(BearerAuth)
namespace InventoryInternalApi {
  @post
  @route("/reservations")
  op reserveStock(@body req: { productId: string; quantity: int32 }): {
    @statusCode statusCode: 204;
  };
}
```

- **適用場景與權衡 (Trade-offs)**：
  - 避免把 `Solution-Internal API` 直接暴露到公網成為 `Public API`，兩者的資料粒度與安全假設完全不同。
  - 若內部能力需要對外開放，建議透過 **API Gateway** 或專屬的 **Facade / Edge API** 重新塑形契約。

---

## 二、整合方向（Integration Types）

### Frontend Integration vs. Backend Integration

- **核心問題**：前端（Web / App）與後端系統（微服務 / ERP / 第三方系統）對 API 的存取模式截然不同，強行共用同一套端點常導致過度擷取（Over-fetching）或過多往返請求（Chatty API）。
- **設計解法**：
  - **`Frontend Integration`（前端整合）**：以畫面與使用流程為導向（常搭配 BFF, Backend for Frontend），合併多次查詢、裁切多餘欄位、回傳友善的顯示資訊與使用者層級授權。
  - **`Backend Integration`（後端整合）**：以領域模型與資料完整性為導向，強調批次處理、非同步事件、冪等性與高可靠性。
- **TypeSpec 範例**：對比同一筆「訂單摘要」在前端 BFF 與後端系統整合上的契約差異。

```typespec
import "@typespec/http";

using TypeSpec.Http;

/** Frontend Integration：一次回傳前端訂單詳情頁所需的聚合視圖 */
model OrderDetailView {
  orderId: string;
  displayStatus: string;
  formattedTotal: string;
  itemSummaries: {
    productName: string;
    thumbnailUrl: url;
    quantity: int32;
  }[];
  canCancel: boolean;
}

/** Backend Integration：面向物流／帳務系統的完整正規化資料 */
model OrderFulfillmentRecord {
  orderId: string;
  customerId: string;
  statusCode: "PENDING" | "PAID" | "SHIPPED" | "CANCELLED";
  amountCents: int64;
  currencyCode: string;
  lineItems: {
    sku: string;
    warehouseId: string;
    quantity: int32;
  }[];
  createdAt: utcDateTime;
}
```

- **適用場景與權衡 (Trade-offs)**：
  - `Frontend Integration` 能大幅改善使用者體驗與行動網路效能，但端點會與特定 UI 耦合。
  - `Backend Integration` 重用性高、與 UI 解耦，但若直接給前端使用，前端往往需要串接多個端點自行組裝資料。

---

## 三、契約定義（API Description）

### API Description（API 規格描述）

- **核心問題**：若 API 介面僅存在於口頭溝通、過期的 Wiki 文件或後端程式碼實作中，呼叫端與提供端極易產生認知落差，且無法自動化驗證契約。
- **設計解法**：採用 **API-First（Design-First）** 策略，使用機器可讀的規格語言撰寫 `API Description`，作為開發、測試、Mock Server 與文件產出的單一真相來源（Single Source of Truth）。
- **TypeSpec 範例**：以簡潔的 TypeSpec 描述服務中繼資料、伺服器環境、文件註解與範例，再編譯為標準 OpenAPI 3.x。

```typespec
import "@typespec/http";
import "@typespec/openapi3";

using TypeSpec.Http;

/** 電商核心訂單服務 API */
@service(#{
  title: "E-Commerce Order Service",
})
@server("https://api.shop.example.com", "Production Server")
@server("https://sandbox.shop.example.com", "Sandbox Server")
namespace ShopService;

/** 顧客基本資料 */
model Customer {
  @doc("顧客唯一識別碼")
  id: string;

  @doc("顧客電子郵件")
  email: string;
}

@route("/customers")
interface Customers {
  @doc("依顧客 ID 取得基本資料")
  @get
  @route("/{customerId}")
  getCustomer(@path customerId: string): Customer;
}
```

> [!TIP]
> 相比直接手寫動輒數千行的 OpenAPI YAML，使用 **TypeSpec** 能享有型別檢查、泛型重用與模組化拆分優勢，並一鍵編譯為標準 OpenAPI 3.0 / 3.1。詳細語法與專案配置請參閱 [附錄 01：TypeSpec 開發指南](../appendices/01-typespec.md)。

- **適用場景與權衡 (Trade-offs)**：
  - **優點**：前後端可同步平行開發、支援自動化契約測試（Contract Testing）與客戶端 SDK 生成。
  - **代價**：團隊需建立「先更新規格、再實作程式」的審查紀律，避免規格與實作脫鉤。

---

## 本章設計檢核表

- [ ] 每支 API 皆已明確標示可見性（`Public` / `Community` / `Solution-Internal`）？
- [ ] 已區分前端聚合需求（`Frontend Integration`）與後端領域整合（`Backend Integration`）？
- [ ] 已建立機器可讀的 `API Description`（TypeSpec），並納入版本控制與 PR Review 流程？

---

[← 上一篇：00. ADDR 設計流程](./00-addr-process.md) | [回到目錄](../README.md) | [下一篇：02. 職責模式 →](./02-responsibilities.md)
