[← 上一篇：02. 職責模式](./02-responsibilities.md) | [回到目錄](../README.md) | [下一篇：04. 品質模式 →](./04-quality.md)

# 03. 結構模式（Structure Patterns）

**Structure Patterns** 對應 ADDR 流程的 **Design（設計結構與契約）** 階段。決定好端點與操作後，下一步就是設計**請求與回應的訊息結構（Message Representation）**。

良好的結構設計能讓資料既容易解析、又具備長期擴充彈性，避免因早期設計過於扁平或過度嵌套，導致未來被迫進行破壞性變更。

---

## 模式總覽

| 分類 | Pattern | 核心用途 |
| :--- | :--- | :--- |
| **資料階層** | `Atomic Parameter` | 單一不可再分的純量值（如 `string`、`int32`、`boolean`） |
| **資料階層** | `Atomic Parameter List` | 同型別或扁平的純量參數集合（常見於 Query Parameters） |
| **資料階層** | `Parameter Tree` | 具層級關係的巢狀物件結構（JSON API 的核心主力） |
| **資料階層** | `Parameter Forest` | 多棵獨立 `Parameter Tree` 組成的集合（如列表回應或批次請求） |
| **特殊語意元素** | `Id Element` | 唯一識別資源的鍵值設計 |
| **特殊語意元素** | `Metadata Element` | 描述資料本身的中繼資訊（時間戳記、版本、總筆數等） |
| **特殊語意元素** | `Link Element` | 指向相關資源或下一步動作的超連結（HATEOAS / 導覽） |

---

## 一、資料階層模式（Parameter Hierarchy）

### 1. Atomic Parameter 與 Atomic Parameter List

- **核心問題**：對於簡單的查詢條件、路徑參數或輕量請求，過度包裝成複雜物件只會增加解析與傳輸負擔。
- **設計解法**：
  - **`Atomic Parameter`**：單一基本型別參數（如 `productId: string`）。
  - **`Atomic Parameter List`**：一組扁平的純量參數或純量陣列（如多條件篩選的 Query Parameters）。
- **TypeSpec 範例**：

```typespec
import "@typespec/http";

using TypeSpec.Http;

@route("/products")
interface ProductSearch {
  /** Atomic Parameter (@path) 與 Atomic Parameter List (@query) */
  @get
  searchProducts(
    @query category?: string,
    @query minPrice?: numeric,
    @query maxPrice?: numeric,
    @query tags?: string[],
  ): ProductSummary[];
}

model ProductSummary {
  id: string;
  name: string;
  price: numeric;
}
```

- **適用場景與權衡 (Trade-offs)**：
  - 適合 `GET` 查詢條件與簡單識別碼；一旦欄位之間出現群組語意（例如「收件地址」包含國別、城市、郵遞區號），就應升級為 `Parameter Tree`。

---

### 2. Parameter Tree（參數樹）

- **核心問題**：真實業務實體往往包含階層化的子概念（如訂單包含顧客、收件地址、多筆商品明細），扁平欄位（如 `shipping_city`、`shipping_zip`）很快會變得難以閱讀與重用。
- **設計解法**：將相關屬性分組為巢狀物件（`model`），形成樹狀結構，並透過 TypeSpec 的 `model` 組合與共用型別維持一致性。
- **TypeSpec 範例**：

```typespec
/** 共用子結構：金額（避免浮點數誤差與幣別遺漏） */
model Money {
  amount: numeric;
  currency: "TWD" | "USD" | "JPY";
}

/** 共用子結構：地址 */
model Address {
  countryCode: string;
  city: string;
  postalCode: string;
  street: string;
}

/** 訂單明細節點 */
model OrderItem {
  productId: string;
  productName: string;
  quantity: int32;
  unitPrice: Money;
}

/** Parameter Tree：具清晰階層的訂單模型 */
model Order {
  id: string;
  status: "pending" | "paid" | "shipped" | "cancelled";
  shippingAddress: Address;
  items: OrderItem[];
  totalAmount: Money;
}
```

- **適用場景與權衡 (Trade-offs)**：
  - **優點**：結構語意明確、易於在多個端點重用（如 `Money`、`Address`），且擴充子欄位不會汙染頂層命名空間。
  - **注意**：巢狀層級建議控制在 **3～4 層以內**，過深的樹狀結構會讓序列化與前端存取變得繁瑣。

---

### 3. Parameter Forest（參數森林）

- **核心問題**：當單一請求或回應需要同時傳遞「多個同類實體」（如訂單列表）或「多組彼此獨立的聚合資料」（如儀表板資料）時，需要清楚的頂層容器結構。
- **設計解法**：以物件包覆多個 `Parameter Tree` 集合，而非直接將 JSON 頂層設為裸陣列（`Order[]`），以便未來無痛擴充中繼資料（如分頁資訊或摘要統計）。
- **TypeSpec 範例**：

```typespec
/** Parameter Forest：以物件包覆多棵樹，保留頂層擴充彈性 */
model OrderListResponse {
  items: Order[];
  summary: {
    totalOrders: int32;
    totalRevenue: Money;
  };
}
```

> [!TIP]
> **永遠優先回傳物件而非頂層陣列！** 若一開始回傳裸陣列 `Order[]`，日後想加上 `nextPageToken` 或 `totalCount` 時，就會直接構成破壞性變更（Breaking Change）。改用 `{ items: Order[], ... }` 包裝能徹底避免此問題。

---

## 二、語意化特殊元素（Special Representation Elements）

### 1. Id Element（識別元素）

- **核心問題**：識別碼若隨意混用整數自增 ID 與字串、或缺乏命名一致性，容易造成前端精度遺失（如 JS 超過 `2^53 - 1` 的 64-bit 整數）與跨系統追蹤困難。
- **設計解法**：
  - 優先使用**不可預測的字串型 ID**（如 UUIDv7、ULID 或帶前綴的識別碼 `ord_01J...`），兼具安全性、可讀性與跨語言相容性。
  - 在 TypeSpec 中透過自訂 `scalar` 強化型別語意，避免把 `CustomerId` 誤傳給 `OrderId`。

### 2. Metadata Element（中繼資料元素）

- **核心問題**：若將業務欄位（如 `status`、`totalAmount`）與系統管理欄位（如建立時間、更新者、樂觀鎖版本號）混在一起，模型會變得雜亂且難以統一治理。
- **設計解法**：將非核心業務的描述性資訊集中於獨立的 `metadata` 區塊（或透過 TypeSpec 泛型模板統一附加），並強制時間格式採用 **ISO 8601 UTC（`utcDateTime`）**。

### 3. Link Element（連結元素）

- **核心問題**：當資源之間存在關聯（例如訂單連結到顧客、發票或付款動作），若只回傳純 ID，客戶端必須硬編碼（Hardcode）URL 拼接規則，導致高度耦合。
- **設計解法**：在回應中嵌入標準化的 `links` 物件（`Link Element`），提供關聯資源 URI 或允許執行的下一步動作，降低客戶端對路徑規則的依賴。

### TypeSpec 綜合範例：Id + Metadata + Link Element

```typespec
import "@typespec/http";

using TypeSpec.Http;

/** Id Element：具備語意的識別碼型別 */
scalar OrderId extends string;
scalar CustomerId extends string;

/** Metadata Element：統一的稽核與版本中繼資料 */
model ResourceMetadata {
  createdAt: utcDateTime;
  updatedAt: utcDateTime;
  revision: int32;
}

/** Link Element：標準化超連結結構 */
model Link {
  href: url;
  method?: "GET" | "POST" | "DELETE";
}

/** 組合範例：結合三種語意元素的完整資源回應 */
model OrderResource {
  id: OrderId;
  customerId: CustomerId;
  status: "pending" | "paid" | "shipped" | "cancelled";
  totalAmount: Money;
  metadata: ResourceMetadata;
  links: {
    self: Link;
    customer: Link;
    cancel?: Link;
  };
}
```

- **適用場景與權衡 (Trade-offs)**：
  - `Id Element` 與 `Metadata Element` 幾乎適用於所有核心 API，投資報酬率最高。
  - `Link Element` 在多步驟流程（如結帳、審核狀態機）或分頁導覽（`next` / `prev`）極具價值；但在內部單純查詢 API 中可視團隊需求輕量化使用，避免過度設計完整 HATEOAS。

---

## 本章設計檢核表

- [ ] 集合型回應是否皆使用頂層物件（`Parameter Forest`）包覆，而非直接回傳裸陣列？
- [ ] 重複出現的概念（如 `Money`、`Address`、`ResourceMetadata`）是否已抽離為共用的 TypeSpec `model`？
- [ ] 所有時間欄位是否統一採用 `utcDateTime`（ISO 8601 UTC）？
- [ ] ID 欄位是否採用字串型別，避免 64-bit 整數在前端溢位或洩漏業務量級？
- [ ] 物件巢狀深度是否合理（建議不超過 3～4 層）？

---

[← 上一篇：02. 職責模式](./02-responsibilities.md) | [回到目錄](../README.md) | [下一篇：04. 品質模式 →](./04-quality.md)
