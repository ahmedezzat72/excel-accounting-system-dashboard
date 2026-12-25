# Excel Accounting System & Dashboard

A practical sample-data accounting system built in Microsoft Excel: linked sales, expenses and treasury inputs feed branch and category summaries, KPIs, charts and reconciliation checks.

> **SAMPLE data only.** Every name and figure is fictional. No employer or client data is included. Each workbook is a standalone sample with its own independent figures, so totals are not meant to tie from one workbook to another.

## Included workbooks

### Excel Accounting System & Dashboard

[`workbooks/Excel-Accounting-System-Dashboard-SAMPLE.xlsx`](workbooks/Excel-Accounting-System-Dashboard-SAMPLE.xlsx)

- Sales, expenses and treasury input sheets
- Branch, channel and expense-category summaries built with `SUMIFS`
- KPI cells and chart
- Dropdown validation for branch, channel, expense category, treasury description and In/Out type, so a typing error cannot silently break a summary
- One month setting in `Settings` drives the dashboard month
- Check cell proving branch and category summaries tie to the input totals

Sample month (2 branches): sales EGP 3,003,160 · expenses EGP 2,610,185 · operating result EGP 392,975 (13.1%) · treasury closing EGP 346,460.

![Excel accounting system dashboard](screenshots/excel-accounting-system-dashboard.png)

### Inventory Movement & Variance Analysis

[`workbooks/Inventory-Movement-Variance-Analysis-SAMPLE.xlsx`](workbooks/Inventory-Movement-Variance-Analysis-SAMPLE.xlsx)

- Receipts and issues movement log with In/Out dropdown
- Automatic item balances (`SUMIFS` from the movement log)
- Physical count versus system quantity, with valued variances
- Status flags in priority order: `NEGATIVE — CHECK` for an impossible negative balance, then `VARIANCE`, `LOW STOCK` and `OK`
- Largest-variance summary (`INDEX`/`MATCH`/`LARGE`) and chart

In the sample, the Physical Count column is formula-generated from the system balance plus a small sample variance so the flags can be seen working; in real use, type the counted quantities there after the stocktake. This is also explained in the workbook's `Guide_Notes`.

Sample month: 25 items tracked · 70 movements logged · stock value (physical) EGP 929,450 · total variance value EGP −9,749 · 6 items with variance, 4 low-stock items.

![Inventory movement and variance analysis](screenshots/inventory-variance-analysis.png)

## How to use

1. Download a workbook and open it in Microsoft Excel. Formulas calculate on open.
2. Start with the `Guide_Notes` sheet in each file.
3. Type only in the yellow cells. Blue cells are formulas; do not type over them.

## Workbook conventions

- Yellow cells are inputs. Blue cells are formulas.
- Practical formulas are used where they fit the job: `SUMIFS` for summaries, `INDEX`/`MATCH` for the largest variances, `COUNTIF` for flags — no unnecessary complexity.
- Controls and checks are built into the file rather than added after the report.
- For a new month, copy the file, clear the yellow input rows, update the month setting and dates, and set opening balances to last month's closing balances.

## Sample data

[`sample-data/transactions-sample.csv`](sample-data/transactions-sample.csv) is a three-row illustrative extract of a sales/expense transaction layout. It is not an import file for the workbooks, and its figures are independent of the workbook sample month.

## About the author

Ahmed Ezzat Ahmed is an accountant in Cairo, Egypt, specializing in financial reporting, revenue reconciliation and Excel accounting systems for restaurants and small businesses.

- Portfolio: https://ahmedezzat72.github.io/
- LinkedIn: https://www.linkedin.com/in/ahmedezzat72/

These files are published as portfolio samples. Please contact the author before reusing or redistributing them commercially.
