# 報表模組

以下以 **R** 表示實際路徑前綴 `/accountings/reports/show`。

| 入口 | 路徑 | 同組分頁 |
| --- | --- | --- |
| 損益表 | R/income/income | formal_income |
| 資產負債表 | R/balance/balance | balance_analysis |
| 現金流量表 | R/cashflow/cash_flow_statement | cash_flow_in_and_out |
| 財報分析包 | /reports/packages | 年份、企業背景、去識別 |
| 損益分析 | R/income_analysis/is_bar | is_pie、contact_ranks |
| 標籤對象分析 | R/tag_contact_analysis/tag_contact_income | tag_analyses、tag_contact_cash_flow_statement |
| 金流分析 | R/cashflow_analysis/expected_journals | cash_status_accounts、cash_status_subjects |
| 餘額分析 | R/detail/account_balance_is | account_balance_bs、account_balance_accounts |
| 扣繳列表 | R/operational/withholding | 日期類型篩選 |
| 預算規劃 | /reports/budgets/edit | /reports/budgets、/reports/budgets/items |

## 財務三表與顯示控制

損益表以年度為範圍，1–12 月、總計，摘要列有營業毛利、營業損益、稅前、稅後、綜合損益。資產負債表可更換截至日，顯示資產、負債、權益與百分比、資產總計及負債權益總計。畫面提示百分比可能因四捨五入合計不到 100%。經營現金流量表按月及合計，觀察到收款、付款及籌融資等分組；同組另有金流收支表。

三表畫面各有簡明／細項、顯示設定、列印及下載。實際測損益表細項與顯示設定，選項為顯示報表表頭、垂直格線、項目代碼、隱藏零餘額項目。當時格線及項目代碼已勾選。路由觀察列印為 PDF、下載為 CSV，部分報表 URL 有日期段。空帳仍呈現小計與總計，月份欄位保留。

實測跨月收款依憑證日期認列十一月收入 95，實際現金流在十二月。三表同一時點合計為 1,510。含稅聯合篩選、逾期預測及預算分攤請見 [test-results.md](test-results.md)。資產負債要含期初，損益依憑證認列期間，現金流依實際資金變動日期，正負號與分組需再用原站樣本對照。

## 分析與專項

- 損益分析含月長條圖、圓餅圖、對象損益比較；長條圖例與表格列為收入、成本、費用、營業損益。
- 標籤對象分析同時提供標籤、對象、年度，連動三種報表（損益、綜合損益、經營現金流量）。多標籤選擇是交集還是聯集及無標籤行為待查。
- 金流預估欄為本月、後續各月、遠期、未輸入、已逾期、合計；列預計收款、預計付款、差額，另提供圖表。近遠期分桶、逾期基準日與結清排除要以邊界日驗證。
- 損益餘額分析有起迄日、下載、會計項目、借方、貸方、淨變動、項目／營收合計。另有資產負債及資金帳戶餘額分析。
- 扣繳列表可從收付、繳款或憑證日期切換並下載。欄位含交易一般欄、姓名、ID、證號別、代碼、國家、所得、扣繳、二代健保、調整金額、稅款與健保繳款日及備註。建議權限與匯出應按敏感欄位另驗收。
- 預算規劃為 Beta。按年度、科目、設定方式、今年目標、12 個月編排；有平均／自訂、下載、預算報表與項目管理。年目標平均分攤的尾差及儲存時機待查。

## 財報分析包

選年度 → 選填 500 字企業摘要 → 選擇是否隱藏公司名稱與實際年份 → 下載 Markdown。頁面說明當年只取到前月月底，包內含月度三表。遮罩占位分別為 `[COMPANY]` 和 `20XX年`。只觀察到表單和說明。驗收應檢查日期截止、三表行列、檔名及檔內所有位置的遮罩一致。
