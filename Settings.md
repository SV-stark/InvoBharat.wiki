# Settings

Configure InvoBharat to suit your business needs.

## 🏢 Business Profile

This is the most important section. See [[Getting Started#Initial-Setup]] for details on setting up your Name, GSTIN, Logo, and Signature.
*   **Real-time Formatting**: Phone numbers, PAN, and GSTIN fields feature auto-masking to prevent entry errors.
*   **Auto-State Mapping**: Entering your GSTIN will automatically set the Business State for you.

## 🔢 Invoice Sequences & Prefixes

InvoBharat allows you to manage multiple invoice sequences and series prefixes (e.g. `INV-` vs `SRV-`).
*   **Active Series**: Select the active prefix when creating a new invoice. The next sequence number will automatically increment when the invoice is saved.
*   **Configuration**: Add new prefixes and update starting sequence numbers under **Settings** > **Invoice Style** (on Desktop) or **Settings** > **General** (on Mobile).

## 📬 Email (SMTP) Configuration

You can send invoices directly from InvoBharat using your email provider's SMTP protocol.
*   **Setup**: Enter your **SMTP Host** (e.g. `smtp.gmail.com`), **Port** (e.g., `587` or `465`), **Secure switch**, **Email**, and **Username**.
*   **App Passwords**: For security, you must generate and use a 16-character App Password (Gmail / Microsoft) instead of your regular password.
*   **Availability**: Managed under the dedicated **Email Settings** tab in the desktop Settings panel or the **Email** tab on mobile.

## 📄 PDF Invoice Layouts
*   **Style**: Choose between `Modern`, `Professional`, `Minimal`, `Classic`, `Corporate`, or `Creative`.
    *   *Theme Color Branding*: The `Professional` and `Minimal` templates automatically apply your profile's custom theme color (`themeColor` from profile configuration) to headers, dividers, borders, and text accents.
*   **HSN Summary**: Toggle the **HSN-wise tax summary table** in the PDF footer ON or OFF. When enabled, it groups items by HSN code and breaks down CGST, SGST, and IGST rates and amounts per HSN/SAC code.

## 🎨 Appearance
*   **Theme Mode**: Switch between **Light** and **Dark** mode. InvoBharat respects your system preference by default.

## 💾 Backup & Restore

Your data is stored locally on your device. To prevent data loss (e.g., if you format your PC), you must take regular backups.

### How to Backup
1.  Go to **Settings** > **Backup** (or **My Data** on desktop).
2.  Click **Create Backup**.
3.  Save the `.db` or `.zip` file to a safe location (e.g., Google Drive, External Hard Drive).

### How to Restore
1.  Go to **Settings** > **Backup** (or **My Data** on desktop).
2.  Click **Restore**.
3.  Select a previously created backup file.
4.  **Warning**: This will replace your current data with the backup data.

### 🔄 Automated Backups
InvoBharat features an **AutoBackupService** that manages automated background backups.
*   **Frequency**: Choose between Daily, Weekly, or Monthly background auto-backups.
*   **Retention**: Configure automatic cleanup of old backup files to conserve disk space.

---
**Next**: Technical details in the [[Developer Guide]].
