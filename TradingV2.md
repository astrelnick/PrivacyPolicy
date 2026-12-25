# Privacy Policy for TradingV2
**Last Updated:** December 25, 2026

Thank you for choosing **TradingV2** ("we", "our", or "us"). We are committed to respecting and protecting your privacy and financial data. This Privacy Policy explains how our Android mobile application (package ID `com.anatoliys.tradingv2`) and web application (`https://my-trading-v2.cloud.run`) collect, use, protect, and delete information when you use our services.

## 1. Overview and Core Principles
**TradingV2 is designed with privacy-first and security-first principles.** It is a private, owner-gated portfolio analytics and market intelligence application for authorized personal and family use. It is **not** a public brokerage, trading execution platform, or financial advisory service.
- Access is strictly **owner-gated**: only the owner and accounts explicitly approved by the owner in the **Access Queue** can view or manage portfolio data.
- We do **not** sell, rent, or trade your personal or financial information.
- We do **not** display third-party advertisements or integrate ad-tracking or cross-app analytics SDKs.
- All network traffic is **HTTPS / TLS only** — cleartext HTTP communication is disabled at the Android OS level (`cleartextTrafficPermitted="false"`).
- No device data is backed up to cloud backups or transferred between devices (`allowBackup="false"` and strict `data_extraction_rules`).

## 2. Information We Collect and How It Is Used

### A. Google Sign-In & Owner-Gated Access Queue
TradingV2 uses **Google Sign-In** (native Android Google Sign-In via Firebase Authentication on mobile, and Google Identity Services on the web) to verify your identity:
- When you sign in, the connected server verifies your Google ID token and processes your **email address**, **display name** (optional), and **profile photo URL** (optional).
- Your email and profile are used solely to authenticate your session, enforce role-based permissions (`owner`, `editor`, or `viewer`), and display pending access requests to the owner.
- Unknown Google accounts are placed into a **pending approval queue** and receive no access to portfolio data unless explicitly approved by the owner.

### B. Portfolio, Order Book, and Simulation Data
- Portfolio positions, transaction entries in the Order Book, historical market prices, and simulation parameters created by approved `owner` or `editor` users are stored exclusively on the selected server backend:
  - **Home Server (Minikube via Tailscale):** private WireGuard tailnet endpoint controlled by the owner (not exposed to the public internet).
  - **Cloud Server (Google Cloud Run):** owner-managed HTTPS instance backed by a private, IAM-restricted Google Cloud Storage bucket with public access prevention enabled.
- TradingV2 does **not** connect to banks, collect payment cards, store brokerage credentials, or execute real-money trades.

### C. Environment Selection, Local Preferences, and Encrypted Session Storage
The Android app keeps only minimal data locally on your device:
- **Encrypted Session Tokens (per environment):** Stored inside Android Keystore-backed encrypted storage (`SecureStorage`), isolated separately between **Home** and **Cloud** environments. Session tokens expire after 24 hours, are cleared immediately on sign-out, and are automatically wiped if the server returns `401 Unauthorized`.
- **Environment Preferences:** Stored in app-private storage (`localStorage`) — whether to automatically probe **Home** first or always use **Cloud**, and the user-configured `https://` Home server URL. Non-HTTPS URLs are rejected.

### D. Biometric App Lock & Screen Security
- **Biometric / Device Credential Lock:** App unlock is performed strictly by the Android operating system (`BiometricPrompt`, with automatic re-lock after returning from the background). TradingV2 **never** reads, stores, or transmits your fingerprint, face, or device PIN data.
- **Screen Capture Protection (`FLAG_SECURE`):** Screenshots, screen recording, and recent-apps preview thumbnails are blocked at the window level to protect displayed financial information.

### E. Security Audit Logging & Owner Alerts
To protect financial data from unauthorized access and brute-force attempts, the connected server records authentication and access-control events:
- Timestamp, environment label, event type (e.g., login success, pending request, failed login, invalid token, rate limit), email address (when available), client IP address, truncated user-agent string, and Tailscale user identity (when accessed over Tailscale).
- Per-IP rate limiting protects login endpoints from automated abuse.
- Suspicious activity (new access requests, approved logins from a previously unseen IP address, or repeated failed/blocked attempts) triggers private security alert notifications delivered solely to the owner via a dedicated Telegram bot channel.

## 3. Device Permissions
The Android application requests only the permissions required for its core functionality:
- **`android.permission.INTERNET`**: Required to communicate over HTTPS with your selected Home or Cloud server and Google Sign-In.
- **`android.permission.ACCESS_NETWORK_STATE`**: Used to detect network availability and prompt before switching from an unreachable Home server to Cloud.
- **`android.permission.USE_BIOMETRIC`**: Used strictly for on-device app locking via Android `BiometricPrompt`.

The app does **not** access your GPS location, camera, microphone, contacts, call logs, calendar, SMS, or external storage files.

## 4. Third-Party Service Providers
- **Google Identity & Firebase Authentication:** Provides secure Google Sign-In verification (`https://policies.google.com/privacy`, `https://firebase.google.com/support/privacy`).
- **Google Cloud Run & Google Cloud Storage:** Hosts the private Cloud backend and encrypted, IAM-restricted Parquet/JSON data bucket when Cloud mode is used (`https://cloud.google.com/terms/cloud-privacy-notice`).
- **Tailscale (Optional, Home Mode Only):** Provides an encrypted, private WireGuard peer-to-peer connection to the owner's local Home server when Home mode is used (`https://tailscale.com/privacy-policy`).
- **Yahoo Finance & Finnhub (Server-Side Public Market Feeds):** The backend fetches public stock prices and FX rates (`USDEUR=X`). No user emails, names, or personal identifiers are ever sent to market data providers.
- **Telegram Bot API (Owner Security Alerts Only):** Sends automated security alerts (new access requests, new-IP logins, rate-limit events) exclusively to the owner's private chat. No portfolio balances or order book contents are included in alert messages.
- **No Advertising or Cross-App Tracking:** Zero ad networks (no AdMob, Unity Ads, or Meta Audience Network) and zero third-party behavioral analytics or crash-tracking SDKs.

## 5. Children's Privacy (COPPA / GDPR)
TradingV2 is intended strictly for authorized adult users (personal and family finance tracking) and is not directed to children under 13 (or under 16 in the European Economic Area). We do not knowingly collect personally identifiable information from children. If you believe a child has signed in and submitted an access request without parental consent, please contact us so we can delete the record immediately.

## 6. Account Deletion, Data Retention, and Security
All network communication is encrypted in transit via HTTPS/TLS with hardened security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Cache-Control: no-store` on `/api/`). Access decisions are enforced server-side on every request using HMAC-SHA256 signed session tokens and strict default-deny guards.

### A. Instant Local Data & Session Removal
- **Sign Out:** Tapping **Sign Out** inside the app immediately invalidates your local session, removes the encrypted session token from Android Keystore storage, and signs out of Google Sign-In on the device.
- **Clear All Device Data:** You can permanently remove all locally stored preferences and cached data at any time via Android Settings (`Settings > Apps > TradingV2 > Storage > Clear Data`) or by uninstalling the app.

### B. Server-Side Access Revocation & Manual Deletion Requests
- **Immediate Revocation:** The owner can revoke any member's access immediately in the in-app **Access Queue**, which blocks all future API requests from that account.
- **Permanent Account & Profile Deletion:** Because access control is managed separately per environment (Home and Cloud), approved or pending users may request permanent deletion of their account entry, profile details, and associated known-IP security metadata at any time via the contact channel below, specifying the Google email address used to sign in. Deletion requests are processed within **14 days**.

## 7. Your Privacy Rights (GDPR & CCPA)
Depending on your jurisdiction (including the European Economic Area/UK under GDPR and California under CCPA), you have the right to access, rectify, export, or erase your personal data, or object to processing. You can exercise these rights at any time by contacting us below.

## 8. Changes to This Privacy Policy
We may update this Privacy Policy periodically to reflect changes in legal requirements or application features. Any updates will be published on this page with an updated "Last Updated" date.

## 9. Contact Us
If you have any questions, feedback, or account/data deletion requests regarding this Privacy Policy or TradingV2, please contact:
- **Developer:** Anatoliy Strelnyk
- **Email:** anatoly.strelnick@gmail.com
- **Support & Deletion Requests:** https://github.com/astrelnick/PrivacyPolicy/issues
