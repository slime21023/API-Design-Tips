[回到目錄](../README.md) | [下一篇：01. 基礎模式 →](./01-foundations.md)

# 00. ADDR 設計流程（導讀）

在深入探討各種 API 設計模式之前，最常見的困境不是「不知道有哪些工具」，而是**「面對一個全新需求時，該從哪裡開始下手？」**

**ADDR（Align – Define – Design – Refine）** 是由 James Higginbotham 提出、並與 *Patterns for API Design*（MAP）深度結合的 **API-First 設計方法論**。它提供一條清晰的決策路徑，將模糊的商業需求逐步收斂為嚴謹、可落地的 API 規格。

---

## ADDR 四階段總覽

```mermaid
flowchart TD
    A["Stage 1: Align（對齊目標）<br/>釐清商業目標、受眾與 API 可見性"] --> B["Stage 2: Define（定義邊界與職責）<br/>拆解使用情境、識別端點角色與操作"]
    B --> C["Stage 3: Design（設計結構與契約）<br/>以 TypeSpec 定義資料結構與介面規格"]
    C --> D["Stage 4: Refine（精煉品質與演進）<br/>加入分頁、錯誤處理、安全、限流與版本策略"]
    D -. 持續迭代與回饋 .-> A
```

| 階段 | 核心問題 | 主要產出 | 對應 MAP 模式章節 |
| :--- | :--- | :--- | :--- |
| **1. Align（對齊）** | 為什麼要做這支 API？誰會呼叫它？ | 業務目標、利害關係人共識、API 可見性定位 | [01. 基礎模式](./01-foundations.md) |
| **2. Define（定義）** | API 要提供哪些能力？邊界在哪裡？ | 資源清單、端點角色、操作與狀態轉換圖 | [02. 職責模式](./02-responsibilities.md) |
| **3. Design（設計）** | 請求與回應的資料長什麼樣子？ | TypeSpec 規格定義、OpenAPI 3.x 文件 | [03. 結構模式](./03-structure.md) & [附錄 01](../appendices/01-typespec.md) |
| **4. Refine（精煉）** | 大流量、錯誤、安全與未來改版怎麼辦？ | 效能優化、錯誤契約、安全治理與版本生命週期 | [04. 品質模式](./04-quality.md) & [05. 演進模式](./05-evolution.md) |

---

## 逐步實戰：以「電商訂單 API」走過 ADDR

為了讓後續章節的觀念彼此串連，以下用本指南統一的**電商訂單系統（E-Commerce API）**示範如何走過 ADDR 四個階段。

### Stage 1：Align（對齊目標與邊界）

在寫下任何一行端點路徑之前，先與產品、前端、後端及外部合作團隊對齊：

1. **商業目標**：提供安全且穩定的商品瀏覽與下單結帳能力，並開放給合作夥伴查詢訂單狀態。
2. **識別受眾與可見性**：
   - 網頁／App 前端呼叫 → 屬於 `Frontend Integration`。
   - 外部物流／合作夥伴呼叫 → 屬於 `Community API` 或 `Public API`，需要嚴格的認證與版本承諾。
   - 內部庫存與帳務微服務呼叫 → 屬於 `Solution-Internal API`。
3. **確定契約工具**：統一使用 **TypeSpec** 撰寫 `API Description`，作為前後端平行開發的單一真相來源（Single Source of Truth）。

> [!TIP]
> **Align 階段最常犯的錯**是直接跳進去討論 JSON 欄位或資料庫 Schema。如果沒先釐清這支 API 是「內部微服務用」還是「對外公開」，後續在向後相容性與安全設計上就會付出高昂的返工成本。

---

### Stage 2：Define（定義端點角色與操作職責）

透過使用者故事（User Stories）或 Event Storming，從業務流程中萃取出資源與操作，而非直接照抄資料庫表格：

- **業務活動 1**：顧客瀏覽商品目錄 → `Products` 屬於 **Master Data Holder**，提供 `Retrieval Operation`。
- **業務活動 2**：顧客建立訂單、查詢訂單、取消訂單 → `Orders` 屬於 **Operational Data Holder**，提供 `State Creation`、`Retrieval` 與 `State Transition` 操作。
- **業務活動 3**：系統計算含運費與折扣的結帳試算 → 屬於 **Processing Resource**，提供無副作用的 `Computation Function`。

---

### Stage 3：Design（設計資料結構與 TypeSpec 契約）

將 Stage 2 定義好的資源與操作轉化為具體的資料結構（Payload）與介面契約。在這個階段，我們專注於欄位語意、嵌套層級（`Parameter Tree`）與共用元素（`Id Element`、`Metadata Element`、`Link Element`）：

```typespec
import "@typespec/http";

using TypeSpec.Http;

@service(#{
  title: "E-Commerce Order API",
})
@server("https://api.shop.example.com", "Production")
namespace ShopApi;

/** 共用時間戳記與追蹤資訊 (Metadata Element) */
model AuditMetadata {
  createdAt: utcDateTime;
  updatedAt: utcDateTime;
}

/** 訂單核心模型 (Parameter Tree) */
model Order {
  id: string;
  customerId: string;
  status: "pending" | "paid" | "shipped" | "cancelled";
  totalAmount: numeric;
  currency: string;
  metadata: AuditMetadata;
}

@route("/orders")
interface Orders {
  /** 查詢單筆訂單 (Retrieval Operation) */
  @get
  @route("/{orderId}")
  getOrder(@path orderId: string): Order;

  /** 建立新訂單 (State Creation Operation) */
  @post
  createOrder(@body input: CreateOrderRequest): {
    @statusCode statusCode: 201;
    @body order: Order;
  };
}

model CreateOrderRequest {
  customerId: string;
  items: {
    productId: string;
    quantity: int32;
  }[];
}
```

---

### Stage 4：Refine（精煉品質、安全與演進）

骨架完成後，針對真實上線環境會面臨的非功能性需求（Non-Functional Requirements）進行精煉：

1. **大量資料處理**：商品與訂單列表加上 Cursor-Based `Pagination` 與條件篩選，避免單次回傳過大 Payload。
2. **效能與快取**：對商品查詢加上 `Conditional Request`（`ETag` / `If-None-Match`）。
3. **錯誤與防護**：統一加上 `@error` 格式（`Error Report`）、認證機制（`@useAuth`）與速率限制標頭（`Rate Limit`）。
4. **演進策略**：導入 `@versioned` 與 `Semantic Versioning`，並事先約定棄用通知與支援週期（如 `Two in Production`）。

> [!NOTE]
> ADDR 不是一次性的瀑布流程，而是**短週期迭代循環**。當你在 Refine 階段發現某個端點效能瓶頸或難以維護版本時，應回頭檢視 Define 階段的邊界切分是否過於粗粒度或細粒度。

---

## 本章設計檢核表

- [ ] 是否已明確寫下 API 的核心受眾與業務目標（Align）？
- [ ] 端點是依據「業務能力與操作職責」劃分，而非直接暴露資料庫 CRUD（Define）？
- [ ] 是否已產出可供團隊 Review 的 TypeSpec / OpenAPI 契約草稿（Design）？
- [ ] 是否已針對分頁、錯誤格式、認證、限流與版本控制完成審查（Refine）？

---

[回到目錄](../README.md) | [下一篇：01. 基礎模式 →](./01-foundations.md)
