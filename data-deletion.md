# OmniDoc Data Safety & Account Deletion Guide

**Effective Date:** December 27, 2026  
**Support Contact:** `priyansgupta17@gmail.com`

---

## 1. Summary of Data Stored
- **Developer Servers:** **None.** OmniDoc stores zero user files, zero crash logs, and zero analytics on developer-controlled servers.
- **On-Device Storage:** Encrypted documents (`filesDir/omnidoc/`), thumbnails, encrypted SQLCipher database (`omnidoc.db`), and DataStore preferences (`android:allowBackup="false"`).
- **Your Google Drive:** Backed-up files and folders stored exclusively inside `OmniDoc Backup/` under your own Google Account.

## 2. How to Delete All Local Data In-App
1. Open **OmniDoc**.
2. Tap the **Account** tab (`Account & Sync`).
3. Tap **Disconnect Drive & Erase Local Data** and confirm.
4. OmniDoc immediately:
   - Cancels all pending WorkManager sync and eviction jobs.
   - Signs out of your local Google session.
   - Wipes the SQLCipher database and FTS5 search index.
   - Deletes all encrypted local files, temp files, and thumbnails.
   - Destroys the Android Keystore master key (`crypto-shredding`).

## 3. How to Delete Cloud Backups & Revoke Google Access
1. **Delete Cloud Files:** Open [drive.google.com](https://drive.google.com), locate the `OmniDoc Backup` folder, and delete it (then empty Drive Trash if desired).
2. **Revoke OAuth Permissions:** Visit [myaccount.google.com/permissions](https://myaccount.google.com/permissions), select **OmniDoc**, and click **Remove access**.

## 4. Partial Deletion (Individual Files)
You can move individual files to Trash in **Files / Home** and permanently delete them from **Account & Sync → Trash → Empty Trash**, which also moves the corresponding Drive backup item to Drive Trash on next sync.
