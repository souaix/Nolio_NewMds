# Nolio 產品規格與實測紀錄

這個儲存庫整理 Nolio 開發用的功能規格、操作流程、實測結果和合成測試資料。

| 範圍 | 建議閱讀順序 |
| --- | --- |
| 鼎新 A1 進銷存 | [結構](nolio_erp/structure.md) → [模組索引](nolio_erp/catalog.md) → [核心實測](nolio_erp/test-results.md) |
| 藍途記帳 | [結構](structure.md) → [模組索引](catalog.md) → [實測](test-results.md) → [覆蓋矩陣](validation-matrix.md) |

## 進銷存接手順序

1. 從 [主資料](nolio_erp/master-data.md)、[採購入庫](nolio_erp/purchasing.md)、[訂單出庫](nolio_erp/sales.md) 和 [收付款](nolio_erp/settlements.md) 確認單據關聯。
2. 依 [跨倉調撥](nolio_erp/warehouse-transfer.md)、[庫存增減](nolio_erp/inventory-adjustment.md)、[盤點](nolio_erp/stocktake.md)、[組合與拆解](nolio_erp/assembly-disassembly.md) 的實測案例建立驗收條件。
3. 用 [庫存對帳](nolio_erp/inventory.md) 比對各倉數量、異動方向，以及月成本計價前後的金額。

以各模組標記的實測範圍為準。實測紀錄保留存單回讀、報表證據及待驗證情境。藍途的合成匯入樣本可從 [匯入案例](test-results.md#匯入的重複錯誤列與外部格式) 下載。
