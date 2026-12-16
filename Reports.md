# Reports

InvoBharat provides powerful reporting tools to help you analyze your earnings, outstanding payments, and prepare for tax filing.

## 📥 GSTR-1 & GSTR-3B CSV Exports

For Indian businesses, GST compliance is simplified. InvoBharat exports your invoice data into standardized CSV spreadsheets ready for the GST Offline Tool and tax portals.

### GSTR-1 (Detailed Sales Report)
The GSTR-1 export prepares details of your outward supplies.
*   **Automatic Type Detection**: The export automatically adds a **Type** column, categorizing transactions as:
    *   `B2B`: If the client has a registered **GSTIN**.
    *   `B2C`: If the client does not have a GSTIN.
*   **HSN Details**: The export generates columns for **HSN Details** (HSN/SAC codes) and **HSN Description** for your items. This satisfies the GSTR-1 HSN Summary reporting requirement.
*   **Tax Splits**: Fully separates taxable values, CGST, SGST, IGST, and cess amounts.

### GSTR-3B (Summary Report)
A summarized report to help you quickly calculate your monthly tax liabilities.
*   Shows total taxable value and split tax values (CGST, SGST, IGST) grouped by tax rates.

### How to Export:
1.  Navigate to **Dashboard** > **Quick Actions** (or **Reports**).
2.  Click **Export GSTR CSV**.
3.  Select the desired period (e.g. Current Quarter, Custom Date Range).
4.  Choose the export directory and click **Export**.

---

## 📥 GSTR-1 JSON Import (Data Migration)

To migrate from other billing/accounting software or historical records, you can import invoices directly using standard GSTR-1 JSON files (the exact format generated for upload to the GST Portal).

### Supported Transactions:
*   **B2B Invoices**: Business-to-Business registered supplies (`b2b` section). Creates standard client profile and invoice entries.
*   **Credit & Debit Notes**: Registered note adjustments (`cdnr` section) are automatically mapped to Credit/Debit note invoice types.
*   **B2CL (Large Consumer)**: Business-to-Large Consumer transactions (`b2cl` section) are mapped as B2C invoice entries.

### How to Import:
1.  On the **Dashboard** (mobile/desktop), click **Import GSTR-1 JSON** under Quick Actions.
2.  Choose one or more `.json` files in the file picker.
3.  Click Open/Select. The app parses the schemas, automatically resolves places of supply, maps GSTIN digits to Indian state names, links items, and imports invoices into your database.
4.  A popup summary will show the successfully imported count and any parse errors.

---

## 🕒 Aging Report

The **Aging Report** is critical for maintaining cash flow. It shows you which clients owe you money and for how long.
1.  Navigate to **Reports** > **Aging**.
2.  The report categorizes receivables into buckets:
    *   **0-30 Days**: Recent invoices.
    *   **31-60 Days**: Overdue by a month.
    *   **61-90 Days**: Overdue by two months.
    *   **90+ Days**: Critically overdue.
3.  Use this to prioritize which clients to follow up with.

---

## 💳 Payment History & TDS (Form 26AS)

Tracks all incoming payments and TDS deductions linked to invoices.
*   **Quick TDS Presets**: One-click **1% (194C Ind)**, **2% (194C Co)**, and **10% (194J)** presets in payment dialogs.
*   **TDS Summary (26AS)**: Navigate to **Reports** > **TDS Summary (26AS)** to view client-wise TDS credits by Financial Year and export a Form 26AS reconciliation CSV.

---

## 🧾 TallyPrime XML & GSTR-1 Portal JSON

*   **GSTR-1 Portal JSON**: Export GST Offline Tool / Portal compliant JSON (`b2b`, `b2cl`, `b2cs`, `cdnr`, `cdnur`, `exp`, `hsn`, and `doc_issue` for cancelled invoices).
*   **Tally XML Export**: Export balanced TallyPrime / Tally.ERP 9 XML vouchers (`Sales`, `Credit Note`, `Debit Note`, `Output UTGST`, `Output GST Cess`, and `Round Off`).

---

## 📋 Audit Logs

The system tracks all critical actions for security and transparency. For a detailed guide on how to read and use these, see the [[Audit Logs]] page.
*   Invoice creation and deletions.
*   Profile modifications.
*   System-wide configuration changes.

---
**Next**: Configuring [[Settings]].
