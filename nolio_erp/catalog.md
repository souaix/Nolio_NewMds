# 鼎新 A1 功能索引

[系統結構與實測順序](structure.md) · [商品與進銷存對帳](inventory.md)

## 試用模組選擇頁

- 雲端進銷存、雲端電商訂單、雲端印單助手、雲端會計、快記帳、營業稅、商品標示管理、固定資產、掌客雲、出勤打卡。
- 租用中加值模組列有批號管理、多幣管理、價格管理、進貨費用分攤、專案部門標籤、多規格管理、物流好幫手、進階報表管理、進階匯入管理、出貨條碼檢查、立沖帳管理。這裡記錄入口及畫面標籤，可用範圍仍需逐項驗證。

## 雲端進銷存工作台

實際進入 `#/main/home`。側欄顯示首頁、儀表板、採購訂單、進銷存、組合拆解、價格管理、進貨費用分攤、專案部門標籤、多規格管理、帳款收付、資金帳務、金流服務、物流好幫手、訂貨幫手、進階報表管理、基本資料、共用設定、管理報表、期初開帳。

| 工作台捷徑 | 觀察到的路由 |
| --- | --- |
| 儀表板 | `#/main/dashboard/business` |
| 進階報表管理 | `#/main/advancedReport` |
| 客戶 | `#/main/basic/customer` |
| 廠商 | `#/main/basic/supplier` |
| 商品 | `#/main/basic/item` |
| 訂單 | `#/main/common/orders` |
| 出貨 | `#/main/common/sales` |
| 採購 | `#/main/common/purchase` |
| 進貨 | `#/main/common/receives` |
| 商品調撥 | `#/main/common/requisitions` |
| 庫存增減 | `#/main/common/adjusts` |
| 收款 | `#/main/receivable/receipts` |
| 付款 | `#/main/receivable/payments` |
| 進銷存報表 | `#/main/report/inventoryReport` |
| 財務報表 | `#/main/report/financialReport` |

核心流程、月成本計價、部分收付款及進貨／銷貨退回均有寫入與報表證據。請見 [實測索引](test-results.md)、[主資料](master-data.md)、[採購進貨](purchasing.md)、[訂單銷貨](sales.md)、[庫存](inventory.md) 與 [帳款沖帳](settlements.md)。

## 進銷存及組拆已存單模組

| 模組 | 工作台入口與路由 | 文件 |
| --- | --- | --- |
| 跨倉調撥 | 商品調撥 → 調撥單 `#/main/common/requisitions` | [跨倉調撥](warehouse-transfer.md) |
| 庫存增減 | 庫存增減 → 調整單 `#/main/common/adjusts` | [庫存增減](inventory-adjustment.md) |
| 盤點 | 進銷存 → 盤點精靈 `#/main/inventoryWizard/index` | [盤點](stocktake.md) |
| 組合與拆解 | 組合拆解 → 組成資料、組合單、拆解單 `#/main/common/itemRelationship`、`#/main/common/combination`、`#/main/common/dismantling` | [組合與拆解](assembly-disassembly.md) |
| 月成本 | 成本計價 `#/main/common/calculateCost` | [月成本和倉別對帳](inventory.md#續測多倉調撥增減盤點與組拆) |
| 庫存報表 | 進銷存報表 `#/main/report/inventoryReport` → 多倉庫存表、庫存異動明細帳 `#/main/report/stockTransactionList`、庫存彙總表 `#/main/report/stockSummary` | [報表回讀與各階段數字](inventory.md#續測多倉調撥增減盤點與組拆) |
