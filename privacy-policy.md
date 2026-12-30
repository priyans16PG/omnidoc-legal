# OmniDoc Privacy Policy

**Effective Date:** December 27, 2026  
**Application:** OmniDoc (Android)  
**Support & Privacy Contact:** `priyansgupta17@gmail.com`

---

## 1. Zero-Backend, Local-First Architecture
OmniDoc is built on a **zero-backend architecture**. The developer does **not** operate any proprietary cloud storage servers, analytics trackers, advertising SDKs, or remote crash-telemetry backends.
- Your documents, annotations, spreadsheets, notes, OCR text, and search indexes stay **exclusively on your Android device** and, when you sign in, inside your **own Google Drive** under the `OmniDoc Backup/` folder.

## 2. Information OmniDoc Accesses & How It Is Used
### 2.1 Google Account Profile Information
When you authenticate via Android Credential Manager / Google Sign-In, OmniDoc accesses:
- Display name, email address, and profile photo URL.
- **Purpose:** Used strictly on-device to show the signed-in account, isolate local encrypted files per Google account, and prevent cross-account data mixing.

### 2.2 Google Drive (`drive.file` Scope Only)
OmniDoc requests **only** the least-privilege scope:
- `https://www.googleapis.com/auth/drive.file`

This restricts OmniDoc exclusively to files and folders **created or explicitly opened by you** within `OmniDoc Backup/`. OmniDoc cannot view, list, or modify unrelated files in your Google Drive.

### 2.3 On-Device Files & Document Processing
- Files imported via Storage Access Framework (SAF) or Android Share/View intents are copied into OmniDoc's private sandbox (`filesDir/omnidoc/`).
- Document scanning (`ML Kit Document Scanner`) and offline OCR (`ML Kit Text Recognition`) run **100% locally on-device**.

## 3. Google API Services User Data Policy (Limited Use)
OmniDoc's use and transfer to any other app of information received from Google APIs will adhere to the **Google API Services User Data Policy**, including the **Limited Use** requirements.
- OmniDoc does **not** sell, rent, or transfer Google user data to third parties.
- OmniDoc does **not** use Google user data for advertising, profiling, or training AI/ML models.

## 4. Security & Encryption
- **File Encryption at Rest:** Google Tink `StreamingAead` (`AES256_GCM_HKDF_4KB`) with hardware-backed Android Keystore master keys.
- **Encrypted Database:** Room + SQLCipher (`4.6.x`) with Keystore-wrapped passphrase.
- **Transport Security:** HTTPS/TLS enforced (`android:usesCleartextTraffic="false"`), Authorization headers validated strictly against trusted Google API hosts.
- **Device & Screen Protections:** `android:allowBackup="false"`, optional Biometric App Lock (`BiometricPrompt`), and optional `FLAG_SECURE` screenshot blocking.

## 5. Data Retention, Deletion & Permission Revocation
- **Local Data:** Retained on-device until you delete individual files or tap **Account & Sync → Disconnect Drive & Erase Local Data**, which immediately crypto-shreds encryption keys, wipes the local database/FTS5 index, and deletes cached files.
- **Cloud Backups:** Retained in your own Google Drive under `OmniDoc Backup/` until you delete them from Google Drive.
- **Revoke Access:** You can revoke OmniDoc's Google Drive permission anytime at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

## 6. Children's Privacy
OmniDoc is a general-audience productivity application and does not knowingly collect personal information from children under 13 (or the applicable age of digital consent in your jurisdiction).

## 7. Changes to This Policy
Updates to this Privacy Policy will be published at this URL and inside the OmniDoc app (`Account & Sync → About & Legal → Privacy Policy`) with a revised Effective Date.
