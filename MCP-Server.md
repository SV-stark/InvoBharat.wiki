# MCP Server (`invobharat-mcp`)

Starting in **v1.3.0**, InvoBharat includes a standalone, read-write **Model Context Protocol (MCP)** stdio server (`invobharat-mcp.exe`) so AI assistants such as **Antigravity**, **Claude Desktop**, **Cursor**, and **Codex** can interact directly with your local InvoBharat SQLite database.

## 📦 Installation Location

On Windows, the InvoBharat installer (`InvoBharat_Setup.exe`) installs `invobharat-mcp.exe` (and its bundled `lib/sqlite3.dll`) directly into your InvoBharat installation folder:

```text
C:\Users\<YourUser>\AppData\Local\Programs\InvoBharat\invobharat-mcp.exe
```

To build it from source:

```bash
dart build cli --target bin/invobharat_mcp.dart -o build/mcp_bundle
```

## ⚙️ Client Configuration

Add `invobharat` to your MCP client's `mcpServers` config:

```json
{
  "mcpServers": {
    "invobharat": {
      "command": "C:\\Users\\<YourUser>\\AppData\\Local\\Programs\\InvoBharat\\invobharat-mcp.exe"
    }
  }
}
```

### Database Path Resolution
By default, `invobharat-mcp` auto-discovers `db.sqlite` in standard Windows/Linux AppData/Support directories. You can also specify it explicitly:
- CLI flag: `--db "C:\path\to\db.sqlite"`
- Environment variable: `INVOBHARAT_DB_PATH`

## 🛠️ Available Tools

### Read & Analytics
| Tool | Description |
| :--- | :--- |
| `list_profiles` | List all configured business profiles, GSTINs, and invoice series. |
| `list_clients` | List or search clients by name or GSTIN. |
| `list_invoices` | List invoices with computed taxable value, grand total, TDS, and balance due. |
| `get_invoice_details` | Fetch full invoice metadata, line items, and payment/TDS history. |
| `get_tds_26as_summary` | Client-wise TDS deducted summary filtered by Financial Year (`FY YYYY-YY`). |
| `get_gst_summary` | GSTR output tax summary (Taxable, CGST, SGST, IGST, Cess). |

### Write
| Tool | Description |
| :--- | :--- |
| `upsert_client` | Create a new client or update an existing client record. |
| `create_draft_invoice` | Create a new **Draft** invoice with line items and auto-increment the profile's invoice sequence. |
| `record_payment` | Record a payment and optional `tdsDeducted` against an invoice. |
