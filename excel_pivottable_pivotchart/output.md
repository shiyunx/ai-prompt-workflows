### Field layout

| Area | Field | Why |
|---|---|---|
| Rows | `category` | One line per category |
| Columns | `month` | October and November side by side |
| Values | Sum of `tickets` | Each row already holds a ticket total. Count would only count rows, giving 1 per cell. |
| Filters | None | You want both months and all categories |

### Steps

1. Open `test_data.csv`, then use File > Save As** and choose **Excel Workbook (.xlsx)**. This leaves the CSV unchanged.
2. Click a number in `tickets` and confirm it's right-aligned. `=ISNUMBER(C2)` in an empty cell should return TRUE; delete the formula afterwards.
3. Click inside the data, choose **Insert > Table**, and tick **My table has headers**.

### PivotTable

4. With a cell in the table selected, choose Insert > PivotTable > New worksheet > OK.
5. Drag `category` to Rows, `month` to Columns and `tickets` to Values.
6. If it shows **Count of tickets**, click the ⓘ beside the field in Values and select **Sum**.

### PivotChart

7. Click inside the PivotTable.
8. Choose **PivotTable Analyze > PivotChart**, or **Insert > Column chart > Clustered Column**.
9. Click the chart title and type the title given below.

Excel may turn `2026-10` into a date such as `Oct-26`. That's fine if October and November still appear as separate columns. If it adds extra grouping such as Years or Quarters, right-click a month heading and choose **Ungroup**.

### Expected PivotTable

| Sum of tickets | 2026-10 | 2026-11 | Grand Total |
|---|---:|---:|---:|
| Access | 50 | 62 | 112 |
| Documents | 30 | 31 | 61 |
| How-to | 40 | 45 | 85 |
| **Grand Total** | **120** | **138** | **258** |

### Chart choice

- Type: Clustered column, with categories along the axis and one colour per month.
- Title: Support Tickets by Category, October vs November 2026

### Key finding

Tickets rose from 120 to 138 (+18, or 15%). Access drove most of this, up 12 (24%), which is two thirds of the increase. How-to rose by 5 and Documents by 1.