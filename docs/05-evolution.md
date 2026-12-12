[← 上一篇：04. 品質模式](./04-quality.md) | [回到目錄](../README.md) | [下一篇：附錄 01. TypeSpec →](../appendices/01-typespec.md)

# 05. 演進模式（Evolution Patterns）

**Evolution Patterns** 對應 ADDR 流程的 **Refine（精煉品質與演進）** 階段。API 一旦上線並被外部客戶端依賴，**「如何持續演進而不破壞既有整合」**就成為最具挑戰性的長期課題。

本章說明兩大核心主題：
1. **如何標示版本**（Version Identification）
2. **如何管理版本生命週期與退場**（Lifecycle & Compatibility Guarantees）

---

## 一、先釐清：什麼是破壞性變更（Breaking Change）？

在選擇版本策略前，團隊必須對「何時才需要升級主版本」建立一致標準：

| 變更類型 | 範例 | 是否為 Breaking Change |
| :--- | :--- | :---: |
| **新增選填請求欄位** | 在 `CreateOrderRequest` 新增 `couponCode?: string` | ❌ 相容 |
| **新增回應欄位** | 在 `Order` 回應新增 `loyaltyPoints: int32` | ❌ 相容（前提：客戶端忽略未知欄位） |
| **新增端點或操作** | 新增 `GET /orders/{orderId}/invoice` | ❌ 相容 |
| **新增必填請求欄位** | 在 `CreateOrderRequest` 新增必填 `taxId: string` | ✅ **破壞性變更** |
| **刪除或重命名欄位** | 將 `totalAmount` 改名為 `grandTotal` | ✅ **破壞性變更** |
| **改變欄位型別或語意** | 將 `price: string` 改為 `price: { amount, currency }` | ✅ **破壞性變更** |
| **收緊驗證規則或移除 Enum 值** | 移除 `status` 中的 `"pending"` | ✅ **破壞性變更** |

---

## 二、版本標示模式（Version Identification）

### 1. Version Identifier（版本識別碼）

- **核心問題**：當同一個 API 需要同時提供多個版本時，客戶端要如何明確告知伺服器它想呼叫哪一個版本？
- **設計解法**：常見有三種傳遞位置，應在全系統內固定選用一種，切勿混用：

| 策略 | 範例 | 優點 | 缺點 |
| :--- | :--- | :--- | :--- |
| **URL Path**（最常見） | `/v1/orders`、`/v2/orders` | 直覺、易於快取與路由、瀏覽器可直接測試 | 版本變動會改變資源 URI |
| **HTTP Header** | `X-API-Version: 2026-01-01` 或 `Accept: application/vnd.shop.v2+json` | URI 保持純淨、支援細粒度資源版本 | 可見性較低、除錯與快取設定稍複雜 |
| **Query Parameter** | `/orders?api-version=2.0` | 實作簡單、易於路由 | 容易與業務查詢參數混淆 |

### 2. Semantic Versioning（語意化版本）

- **核心問題**：單純的版本代號（如 `v1`、`v2`）無法細膩表達「這次更新只是修 Bug、新增相容功能，還是會破壞現有整合」。
- **設計解法**：採用 **`MAJOR.MINOR.PATCH`**（主版本.次版本.修訂號）：
  - **MAJOR**：不相容的破壞性變更（通常體現在 URL `/v1` → `/v2`）。
  - **MINOR**：向後相容的新增功能（不影響舊客戶端）。
  - **PATCH**：向後相容的錯誤修正。

### TypeSpec 範例：使用 `@typespec/versioning` 管理跨版本演進

TypeSpec 內建官方 `@typespec/versioning` 函式庫，能在同一份程式碼中精準記錄每個欄位或端點在哪個版本新增、移除或改名，並自動編譯出對應版本的 OpenAPI 規格：

```typespec
import "@typespec/http";
import "@typespec/versioning";

using TypeSpec.Http;
using TypeSpec.Versioning;

enum Versions {
  v1: "1.0.0",
  v2: "2.0.0",
}

@service(#{ title: "E-Commerce Order API" })
@versioned(Versions)
@route("/v{version}/orders")
namespace ShopOrders {
  model Order {
    id: string;

    /** v1 名稱為 amount，v2 重新命名為 totalAmount（破壞性變更） */
    @renamedFrom(Versions.v2, "amount")
    totalAmount: numeric;

    /** v2 起新增選填幣別欄位 */
    @added(Versions.v2)
    currency?: string;

    /** v2 起移除舊版折扣碼字串 */
    @removed(Versions.v2)
    legacyDiscountCode?: string;
  }

  @get
  @route("/{orderId}")
  op getOrder(@path orderId: string): Order;
}
```

---

## 三、生命週期與相容性保證策略（Lifecycle Strategies）

決定如何標示版本後，必須事先對呼叫端承諾「舊版本會活多久、何時退場」。*Patterns for API Design* 整理了五種經典的生命週期策略：

```mermaid
flowchart LR
    E["Experimental Preview<br/>實驗預覽期（無相容保證）"] --> GA["正式釋出 v1"]
    GA --> T["Two in Production<br/>同時維護 v1 與 v2"]
    T --> D["Deprecation 棄用公告<br/>(Deprecation / Sunset Header)"]
    D --> EOL["舊版 v1 正式下線"]
```

| Pattern | 核心做法 | 適用場景與權衡 |
| :--- | :--- | :--- |
| **`Experimental Preview`**（實驗預覽） | 明確標記為 Beta / Preview（如 `/beta/orders`），明言不保證向後相容 | 適合早期蒐集開發者回饋、快速試錯，避免未成熟設計被鎖死 |
| **`Two in Production`**（雙版本並行） | 生產環境最多同時維護兩個主版本（例如 `v1` 與 `v2`），發布 `v3` 時下線 `v1` | **最實務的平衡策略**：兼顧客戶端遷移緩衝期與後端維護成本 |
| **`Limited Lifetime Guarantee`**（有限生命週期保證） | 明確公告每個主版本的支援年限（如 18 個月）與確切下線日期（Sunset Date） | 適合 `Public API` 與 `Community API`，提供企業客戶可預測的升級排程 |
| **`Eternal Lifetime Guarantee`**（永久相容保證） | 承諾一旦釋出永不破壞相容性，只能透過擴充（Additive Changes）演進 | 適合基礎設施核心 API；維護成本極高，需極度克制早期設計 |
| **`Aggressive Obsolescence`**（積極淘汰） | 發布新版本後立即或極短時間內強制停用舊版 | **僅限 `Solution-Internal API`**（同團隊可控部署）；切勿用於對外公開 API |

---

## 四、優雅棄用實務（Graceful Deprecation）

當舊版端點或欄位進入淘汰期時，建議搭配標準 HTTP 標頭（**RFC 8594 `Sunset`** 與 **`Deprecation`**）主動通知客戶端，讓自動化監控在正式下線前就能偵測到警告：

```typespec
import "@typespec/http";

using TypeSpec.Http;

/** 棄用期回應標頭 */
model DeprecationHeaders {
  /** 標示此端點已進入棄用狀態 */
  @header("Deprecation") deprecation: "true";
  /** 預計正式停止服務的日期（HTTP-date 格式） */
  @header("Sunset") sunset: string;
  /** 指向遷移指南或新版端點的連結 */
  @header("Link") migrationLink: string;
}

@route("/v1/orders")
interface DeprecatedV1Orders {
  #deprecated "請改用 /v2/orders，本端點將於 2027-06-30 下線。"
  @get
  @route("/{orderId}")
  getOrder(@path orderId: string): {
    ...DeprecationHeaders;
    @body order: { id: string; amount: numeric };
  };
}
```

> [!TIP]
> **漸進式升級最佳實踐（Expand and Contract）**：
> 即使在同一個主版本內，遇到欄位重命名需求時，可先「新增新欄位（Expand）」並同時保留舊欄位一段時間，待確認所有呼叫端都完成遷移後，再於下一個主版本「移除舊欄位（Contract）」。

---

## 本章設計檢核表

- [ ] API 是否從第一版起就包含明確的 `Version Identifier`？
- [ ] 團隊是否對「破壞性變更 vs 相容變更」有共同認知，並透過 TypeSpec / OpenAPI Diff 工具在 CI 自動檢查？
- [ ] 是否已依據 API 可見性選定生命週期策略（例如對外採用 `Two in Production` + `Limited Lifetime Guarantee`）？
- [ ] 棄用端點時是否提供 `#deprecated` 註解、`Deprecation` / `Sunset` 標頭與清晰的遷移文件？

---

[← 上一篇：04. 品質模式](./04-quality.md) | [回到目錄](../README.md) | [下一篇：附錄 01. TypeSpec →](../appendices/01-typespec.md)
