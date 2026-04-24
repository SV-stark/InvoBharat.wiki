# Audit Logs 📝

InvoBharat maintains a comprehensive audit trail of all critical actions performed within the application. This feature is essential for financial transparency and compliance.

## 🔍 What is Tracked?

Every time a critical record is created, modified, or deleted, a log entry is generated. This includes:

*   **Invoices**: Creation, edits, status changes (Paid/Unpaid), and deletions.
*   **Clients**: Adding new clients or updating existing contact information.
*   **Business Profiles**: Changes to your business name, GSTIN, bank details, or logo.
*   **Settings**: Major configuration changes that affect how the app behaves.

## 📂 How to Access

1.  Navigate to the **Reports** or **Settings** section.
2.  Select the **Audit Logs** tab.
3.  You can view a chronological list of all actions performed in the system.

## 📊 Reading the Log

Each entry in the audit log contains the following information:

| Field | Description |
| :--- | :--- |
| **Timestamp** | The exact date and time the action occurred. |
| **Action Type** | E.g., `CREATE`, `UPDATE`, `DELETE`. |
| **Entity** | The type of data affected (e.g., `Invoice`, `Client`). |
| **Details** | A human-readable description of what changed. |
| **User/Profile** | Which business profile performed the action. |

## 🛡️ Security Note

Audit logs are stored locally on your device within the application database. They are included in your regular **Secure Backups**. While users can view logs, they cannot be edited or deleted individually through the UI, ensuring the integrity of the audit trail.

---
**Back to**: [[Reports]] or [[Home]].
