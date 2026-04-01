# 安全審計報告 (Security Audit Report)

## 結論 (Conclusion)

經過對 "Remotely Save" 插件源代碼的詳細審查，**未發現明顯的後門或惡意代碼**。

該插件是一個開源的同步工具，主要功能是將 Obsidian 筆記同步到各種雲存儲服務。雖然它包含一些與開發者服務器通信的代碼（用於 "Pro" 功能驗證），但這看起來是合法的授權檢查，而非惡意行為。

## 詳細分析 (Detailed Analysis)

### 1. 數據流向與隱私 (Data Flow & Privacy)

*   **筆記內容 (Note Content)**: 所有的筆記內容、文件和附件都直接從用戶的設備發送到用戶配置的雲存儲服務（如 Dropbox, Google Drive, S3, OneDrive 等）。
    *   代碼審查證實，同步邏輯（`src/sync.ts`, `pro/src/sync.ts`）直接使用相應的存儲適配器（`fsDropbox.ts`, `fsS3.ts` 等）進行文件讀寫。
    *   **沒有發現**將筆記內容發送到開發者服務器或任何其他未授權第三方的代碼。
*   **加密 (Encryption)**: 插件支持端到端加密（OpenSSL 或 RClone 兼容），密鑰在本地生成和使用，未發現密鑰洩露的跡象。

### 2. "Pro" 功能與授權驗證 ("Pro" Features & Verification)

*   插件包含一個 `pro/` 目錄，用於支持一些高級存儲服務（如 Google Drive, OneDrive Full, Box 等）。
*   為了使用這些功能，插件會連接到 `PRO_WEBSITE` (通常是 `remotelysave.com`) 進行驗證。
*   **發送的數據**:
    *   插件會發送 "Remotely Save" 帳戶的授權碼（Auth Code）和刷新令牌（Refresh Token）到開發者服務器，以獲取 "Pro" 功能的訪問令牌。
    *   插件會發送插件版本號。
    *   插件**不會**發送您的雲存儲服務（如 Dropbox, Google Drive）的訪問令牌（Access Token）或密碼到開發者服務器。存儲服務的認證大多在本地直接與存儲提供商進行（例如 Dropbox, OneDrive），或者通過標準 OAuth 流程獲取令牌後僅在本地存儲。
*   **隱私考量**: 每次同步開始時，`pro/src/sync.ts` 會調用 `checkProRunnableAndFixInplace`，這會觸發對開發者服務器的請求以驗證授權。這意味著開發者服務器理論上可以知道用戶的 IP 地址和同步發生的時間。這通常用於許可證驗證，但在隱私極度敏感的場景下應予以注意。

### 3. 認證機制 (Authentication Mechanisms)

*   **Dropbox / OneDrive / Box 等**: 使用標準的 OAuth 流程。代碼顯示它使用 PKCE 或標準授權碼流程，直接與服務提供商的 API 端點（如 `api.dropboxapi.com`）通信。
*   **Google Drive**: 雖然是 "Pro" 功能，但代碼顯示它使用 Google 的官方 API 端點 (`googleapis.com`) 進行文件操作和令牌刷新。

### 4. 代碼結構與依賴 (Code Structure & Dependencies)

*   項目結構清晰，依賴項（`package.json`）多為標準的 AWS SDK, Azure SDK, Dropbox SDK 等，未發現可疑的混淆代碼或奇怪的依賴。
*   構建配置 (`webpack.config.js`, `esbuild.config.mjs`) 顯示一些敏感信息（如 Client ID/Secret）是在構建時注入的，這是客戶端應用的常見做法。

## 建議 (Recommendations)

*   **安全性**: 對於普通用戶，該插件是安全的。
*   **隱私性**: 如果您介意開發者知道您何時進行同步（僅限使用 Pro 功能時），請考慮這一點。對於使用標準功能（S3, WebDAV, Dropbox 等）的用戶，這些交互可能較少或不存在（取決於是否激活了 Pro 賬戶）。
*   **開源**: 由於代碼是開源的，社區的監督是其安全性的有力保證。

---
*審計時間: 2024年*
*審計員: Jules*
