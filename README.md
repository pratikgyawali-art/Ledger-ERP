# Ledgerline ERP

A single-page accounting, sales, inventory and manufacturing app built with plain HTML, CSS and JavaScript. No build step and no server.

## Run it

1. Rename `ledgerline-erp.html` to `index.html` (or keep the name).
2. Open it in a modern browser, or host it on GitHub Pages.
3. Open **System > Settings and Backup > Load sample data** to try every screen.

Data is saved in your browser (`localStorage`). Use the backup text in Settings to move data between browsers.

## What it does

| Area | Features |
|---|---|
| Accounting | Double-entry engine (unbalanced vouchers are rejected), Journal, Receipt, Payment, Contra, PDC cheques, cancellation by reversal, fiscal years with year-end closing and date lock |
| Sales | Quotation, Order, Delivery Note, Invoice with one-click conversion, partial or full Credit Notes, bill-wise settlement |
| Purchases | Purchase Invoice, partial or full Debit Notes |
| Inventory | Items, opening stock, weighted-average valuation, low-stock flag, excess, loss and adjustment |
| Manufacturing | Bill of Material (versioned), Production with wastage and costing |
| Reports | Trial Balance, Profit and Loss, Balance Sheet, Day Book, Ledger Statement, Cash Flow, Ageing, Party Balances, Sales and Purchase Book, VAT summary, Transaction Threshold, Profitability by customer and item |
| Documents | Printable invoices and documents with an editable layer before printing, PDF and HTML download |
| Export | CSV, Excel (.xlsx) and PDF for every report |
| Admin | Roles (Administrator, Accountant, Sales officer, Viewer), audit log, multiple companies, hotkeys (Alt + letter), voucher prefix settings, masters (Region, Courier, Department, Employee and more) |

Dashboard figures, registers and reports are all calculated from posted vouchers. Nothing is hard-coded.

## Limits

- No separate backend server. Roles are enforced inside the page, not by a server.
- Shared data and sign-in work only when the page is published as a Claude artifact. On GitHub Pages it runs as a single local user (Administrator).
- Not built yet: Annex 13 and the official VAT return format, Bank Reconciliation, Cost Sheet, approval workflow, Inventory Transfer and Assemble, Item Batch, Service Purchase, Export Detail.
- Item Group, Location, Unit, Price Level and Tax Scheme are stored as records but are not yet linked to items or prices.
- The Module Status page inside the app lists what is working, partial and missing.

## Tech

Vanilla JavaScript. Excel and PDF export load [SheetJS](https://cdnjs.com/libraries/xlsx), [jsPDF](https://cdnjs.com/libraries/jspdf) and [jsPDF-AutoTable](https://cdnjs.com/libraries/jspdf-autotable) from cdnjs. If they fail to load, CSV export still works.

## Before real use

Test with sample data first, check reports against your own records, and keep regular backups. Closing a fiscal year cannot be undone from the app.
