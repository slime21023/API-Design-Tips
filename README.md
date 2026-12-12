# API Design Tips

> 以 ***Patterns for API Design***（Microservice API Patterns, MAP）與 **ADDR（Align-Define-Design-Refine）** 設計流程為核心，並統一採用 **TypeSpec** 描述規格的現代化 API 設計實戰指南。

---

## 為什麼需要這份指南？

設計良好的 API 不只是「把資料庫表格包成 REST 端點」，而是以**鬆耦合訊息交換（Loosely Coupled Message Exchanges** 為前提，在業務邊界、資料結構、傳輸效能、安全治理與長期演進之間做出有意識的架構決策。

本專案整理了業界經典的 API 設計模式語言，並透過貫穿全篇的**電商訂單系統（E-Commerce：`Products`、`Orders`、`Customers`）** TypeSpec 範例，協助你在設計階段就能產出清晰、可維護且可編譯為 OpenAPI 3.x 的 API 契約。

---

## 全景架構：ADDR 流程 × 五大模式分類

本指南以 **ADDR 四階段流程** 作為設計主軸，將每個階段的關鍵決策對應到 **MAP 五大模式分類**，並透過 **TypeSpec** 落地為正式規格：

```mermaid
flowchart LR
    subgraph ADDR["ADDR 設計流程 (導讀)"]
        A["1. Align<br/>對齊業務目標"] --> B["2. Define<br/>定義邊界與職責"]
        B --> C["3. Design<br/>設計結構與契約"]
        C --> D["4. Refine<br/>精煉品質與演進"]
    end

    A -.-> M1["01 Foundation Patterns<br/>可見性・整合方向・API 描述"]
    B -.-> M2["02 Responsibility Patterns<br/>端點角色・操作職責"]
    C -.-> M3["03 Structure Patterns<br/>參數階層・語意元素"]
    D -.-> M4["04 Quality Patterns<br/>分頁・篩選・安全・錯誤・限流"]
    D -.-> M5["05 Evolution Patterns<br/>版本識別・生命週期策略"]

    M1 & M2 & M3 & M4 & M5 ==> TS["附錄：TypeSpec<br/>編譯產出 OpenAPI 3.x"]
```

---

## 目錄索引

### 導讀（方法論）

| 章節 | 主題 | 核心解決的問題 |
| :--- | :--- | :--- |
| [00. ADDR 設計流程](./docs/00-addr-process.md) | **Align → Define → Design → Refine** | 如何從模糊的業務需求出發，有系統地推演出完整的 API 設計？ |

### 核心模式（Patterns for API Design）

| 章節 | 模式分類 | 涵蓋的核心 Patterns |
| :--- | :--- | :--- |
| [01. 基礎模式](./docs/01-foundations.md) | **Foundation Patterns** | `Public / Community / Solution-Internal API`、`Frontend / Backend Integration`、`API Description` |
| [02. 職責模式](./docs/02-responsibilities.md) | **Responsibility Patterns** | `Processing Resource`、`Information Holder Resource`（5 種子類型）、`Retrieval / State Creation / State Transition / Computation` |
| [03. 結構模式](./docs/03-structure.md) | **Structure Patterns** | `Atomic Parameter`、`Atomic Parameter List`、`Parameter Tree`、`Parameter Forest`、`Id / Metadata / Link Element` |
| [04. 品質模式](./docs/04-quality.md) | **Quality Patterns** | `Pagination`、`Wish List / Template`、`Conditional Request`、`Request Bundle`、`Embedded Entity / Linked Information Holder`、`Error Report`、`API Key`、`Rate Limit / Plan / SLA`、`Context Representation` |
| [05. 演進模式](./docs/05-evolution.md) | **Evolution Patterns** | `Version Identifier`、`Semantic Versioning`、`Experimental Preview`、`Two in Production`、`Limited / Eternal Lifetime Guarantee`、`Aggressive Obsolescence` |

### 附錄（工具實踐與參考資源）

| 附錄 | 主題 | 內容重點 |
| :--- | :--- | :--- |
| [附錄 01. TypeSpec 開發指南](./appendices/01-typespec.md) | **OpenAPI 開發工具：TypeSpec** | 環境建置、核心語法速查、專案目錄規劃與完整可編譯電商 API 範例 |
| [附錄 02. 優秀 API 設計參考資源](./appendices/02-api-references.md) | **實戰 API 與業界規範精選** | Stripe、GitHub、Shopify 等實戰 API 亮點解析、大廠 Style Guides 與核心 RFC 標準 |
| [附錄 03. API 設計實戰演練題庫](./appendices/03-design-exercises.md) | **三階段系統設計練習題** | 從短網址、任務系統到非同步任務與迷你支付閘道的刻意練習路線與演練步驟 |

---

## 快速設計檢核表（Quick Checklist）

在進行 API Design Review 前，可依序確認以下要點：

- [ ] **Align（邊界與受眾）**：已明確定義 API 可見性（對外公開、合作夥伴或內部服務）與整合方向（前端或後端）。
- [ ] **Define（端點與職責）**：每個端點皆有單一清晰的架構角色（資訊持有者或處理型資源），並正確對應操作語意與冪等性。
- [ ] **Design（結構與契約）**：使用一致的命名慣例、標準型別（如 ISO 8601 UTC 時間）、明確的 ID / Metadata / Link 結構，並以 TypeSpec 建立單一真相來源（Single Source of Truth）。
- [ ] **Refine（品質與防護）**：集合查詢皆支援分頁與篩選；具備標準化錯誤格式（`@error`）、認證授權、速率限制標頭與條件請求快取。
- [ ] **Evolution（演進與退場）**：從 v1 起即內建版本識別機制，明確區分破壞性變更與相容變更，並規劃棄用（Deprecation）時程。

---

## 參考資料

- **Olaf Zimmermann, Mirko Stocker, Daniel Lübke, Uwe Zdun, Cesare Pautasso** — *Patterns for API Design: Simplifying Integration with Loosely Coupled Message Exchanges*（Addison-Wesley, 2022）
- **James Higginbotham** — *Principles of Web API Design: Delivering Value with APIs and Microservices*（Addison-Wesley, 2021）
- **Microsoft TypeSpec** — [Official Documentation](https://typespec.io/)
