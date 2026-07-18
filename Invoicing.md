# Invoicing Guide

Creating professional invoices is the core feature of InvoBharat. This guide covers how to create, manage, and print invoices.

## 🧾 Creating a New Invoice

1.  Navigate to the **Invoices** tab from the sidebar.
2.  Click the **+ New Invoice** button.

### Step 1: Client Selection
*   **Select Client**: Choose an existing client from the dropdown.
*   **Add New**: If it's a new client, click the "+" icon to add them instantly (See [[Client Management]]).
*   **Auto-Fill**: Once selected, the client's Address and GSTIN are automatically populated.
*   **Smart Masking**: As you type GSTINs or PANs, they are automatically formatted and validated in real-time.
*   **Auto-State Mapping**: Entering a valid GSTIN automatically populates the **State** field based on the state code prefix.
*   **Auto-PAN Extraction**: Typing or entering a GSTIN automatically extracts the client's PAN and populates the PAN field instantly.
*   **Place of Supply**: Verified automatically. If Client State != Business State, **IGST** is applied. Otherwise, **CGST + SGST** is applied.

### Step 2: Invoice Details
*   **Series Prefix Selection**: Select your desired prefix (e.g. `INV-` vs `SRV-`) from the dropdown. The **Invoice Number** field will auto-fill with the next sequence for that prefix.
*   **Invoice #**: Auto-filled but remains fully customizable. Saving the invoice automatically increments the selected series sequence.
*   **Date**: Defaults to today.
*   **Due Date**: Set a payment deadline.
*   **Transport / Compliance Details**: Enter **E-Way Bill Number**, **Vehicle Number**, and **E-Invoice IRN** (Invoice Reference Number) if required for compliance. These details will render in the top metadata section of the PDF.

### Step 3: Adding Items
*   **Add Item**: Select products/services from your Inventory or type a new one manually.
*   **Quantity & Price**: Enter the specific quantity and rate.
*   **Discount**: Apply a discount percentage or fixed amount per item if needed.
*   **Tax**: Select the tax slab (e.g., 18% or 28%). The system automatically splits this into SGST/CGST or keeps it as IGST based on the client.

### Step 4: Notes and Terms
*   **Notes**: Add a personal note (e.g., "Thanks for your business!").
*   **Terms**: Payment terms (e.g., "Payment due within 7 days").

### Step 5: Save & Actions
Click **Save**. You will be redirected to the Invoice Preview.
*   **Indian Numbering**: All amounts are displayed in the Indian numbering system (**Lakh/Crore**).
*   **Amount in Words**: Legally standard "Rupees and Paise Only" format is auto-generated for the PDF.
*   **UPI QR Codes**: Generates a dynamic, scannable UPI QR code in the bottom section of the invoice for instant payments.
*   **HSN Summary**: Displays a clean HSN-wise tax summary table (if toggled on in Settings) listing taxable amounts, SGST/CGST/IGST rates, and tax totals per HSN/SAC code in the PDF footer.

## 🖨️ Invoice Actions

Once saved, you can:
*   **Print**: Send directly to your printer.
*   **PDF**: Save as a High-Quality PDF.
*   **Email Invoice**: Send directly via SMTP configuration (or Windows/Linux Share sheets).
*   **E-Invoice Export**: Export a compliant v1.1 NIC GST E-Invoice payload in JSON format. Available from the Material Detail screen and Windows Fluent Dashboard Quick Actions. The exporter automatically resolves state codes, extracts pincodes, and maps standard unit codes.
*   **Duplicate**: Create a copy of this invoice (uses the default series prefix and next sequence).
*   **Cancel**: Mark the invoice as void without deleting the record (good for audit trails).
*   **Mark as Paid/Unpaid**: Track payment status and record partial payments.

## 🔄 Recurring Invoices
For clients you bill regularly (e.g., monthly retainers):
1.  Go to **Recurring Invoices** tab.
2.  Create a profile similar to a normal invoice.
3.  Set the **Frequency** (Monthly, Quarterly, Annually).
4.  InvoBharat will remind you or auto-generate these invoices. Sequence increments are handled automatically using your active series prefix.

---
**Next**: Learn about [[Estimates]].
