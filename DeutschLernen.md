# Privacy Policy for DeutschLernen
**Last Updated:** December 28, 2026

Thank you for choosing **DeutschLernen** ("we", "our", or "us"). We are committed to respecting and protecting your privacy. This Privacy Policy explains how our Android mobile application (package ID `com.anatoliys.deutschlernen`) and web application (`https://ein-deutsch-lernen.web.app`) collect, use, protect, and delete information when you use our services.

## 1. Overview and Core Principles
**DeutschLernen is designed with privacy-first principles.** The app is a free, ad-free educational language learning platform designed to help users learn German across CEFR levels B1 and B2 (Goethe / telc / DTB).
- You can use core reference materials without registering an account.
- We do **not** sell, rent, or trade your personal information.
- We do **not** display third-party advertisements or integrate ad-tracking SDKs.
- All data transmitted over the network is encrypted in transit using **HTTPS / TLS**.

## 2. Information We Collect and How It Is Used

### A. Optional Google Sign-In (Firebase Authentication)
You can browse vocabulary, strong verbs, grammar guides, and exam prep materials without creating an account. If you choose to **Sign in with Google**, Google Firebase Authentication processes your Google account identifier (UID), display name, email address, and profile photo URL strictly to authenticate your session and synchronize your personal spaced-repetition progress across your devices.

### B. Learning Progress, Cloud Sync, and Local Preferences
- **Local Device Storage (`localStorage`):** Your app preferences (selected UI language: English, German, Ukrainian, Russian, Turkish, or Portuguese; dark/light theme; exam level: B1 or B2; daily plan preset), offline caches of educational materials, and your optional personal Gemini API key are stored **locally on your device** (administrator accounts may optionally synchronize settings across their own devices).
- **Personal Cloud Progress (Google Cloud Firestore):** When you are signed in with Google, your word and grammar spaced-repetition history (`word_survey_history`, `grammar_survey_history`), verb-case history (`verb_case_history`), saved favorite sentences (`favorite_sentences`), daily practice progress (`daily_practice`), and selected AI model preference are stored in Google Cloud Firestore scoped strictly to your authenticated user ID (`/users/{userId}`). Firebase security rules prevent any other user from reading or modifying your personal progress.
- **Operational Crash Telemetry (`app_error_events`):** If the app encounters an unexpected crash or unhandled runtime error, a daily-deduplicated technical error report (error name/message, stack trace, page URL, browser/WebView user agent, and app version — no personal email or study history) is sent to our backend `reportAppError` Cloud Function to help diagnose bugs.
- **Shared Educational Content:** When signed in, vocabulary items or pregenerated AI practice exercises you voluntarily save are added to the shared study catalog so learners can study from them. Shared catalog items do not publicly display your name, email address, or profile photo.

### C. Audio, Text-to-Speech (TTS), and Microphone Usage (`RECORD_AUDIO`)
- **Text-to-Speech (TTS):** DeutschLernen uses on-device / operating system TTS engines to pronounce German words, phrases, dialogues, and example sentences.
- **Microphone / Speech Recognition (`android.permission.RECORD_AUDIO`):** If you tap the optional voice **Dictation** button during Exam Practice, the app requests the runtime `RECORD_AUDIO` permission and uses your device's native Speech Recognition service (`android.speech.RecognitionService`) solely to transcribe your spoken input into text in real time.
  - Microphone access is **never** activated in the background.
  - DeutschLernen **does not record, store, or upload raw voice or audio files** to our servers.

### D. Optional Photos and AI Practice (Bring-Your-Own Gemini API Key)
In the optional **AI Studio / Exam Practice** features (e.g., *Bildbeschreibung* picture description, dialogue practice, email/letter writing, or AI word enrichment), you may voluntarily enter text or pick/capture an image using the system photo picker. When you supply your own Google Gemini API key and trigger an AI request, that prompt text or selected image is transmitted directly over HTTPS from your device to the Google Gemini API (`generativelanguage.googleapis.com`) to generate educational feedback. Your personal photos are never stored on our servers; only generated text study examples may be cached in Cloud Firestore for learners.

## 3. Device Permissions
The Android application requests only the permissions required for user-initiated features:
- **`android.permission.INTERNET`**: Required to load and sync educational content via Cloud Firestore, authenticate with Google Sign-In, and communicate with the optional Google Gemini API over HTTPS.
- **`android.permission.RECORD_AUDIO` (Optional runtime permission)**: Requested only when you actively tap the microphone dictation control for speech-to-text transcription. You can deny or revoke this permission at any time in Android Settings without losing access to the rest of the app.
- **System Photo / Media Picker**: Invoked only when you voluntarily select an image for an AI picture-description exercise (no broad background storage access is requested).

The app does **not** access your GPS location, contacts, call logs, calendar, SMS, or background microphone.

## 4. Third-Party Service Providers
- **Google Firebase (Authentication, Cloud Firestore, Hosting):** Provides secure Google Sign-In, cloud database storage, and web hosting (`https://firebase.google.com/support/privacy`).
- **Google Gemini API (Optional, Bring-Your-Own-Key):** Processes user-initiated AI study prompts directly under Google's API Terms and Privacy Policy (`https://policies.google.com/privacy`).
- **No Advertising or Cross-App Tracking:** Zero ad networks (no AdMob, Unity Ads, or Meta Audience Network) and zero cross-app behavioral tracking.

## 5. Children's Privacy (COPPA / GDPR)
DeutschLernen is intended for a general educational audience (students, professionals, and adult language learners). We do not knowingly collect personally identifiable information from children under 13 (or under 16 in the European Economic Area). If you believe a child has signed in and provided personal information without parental consent, please contact us so we can delete the account immediately.

## 6. Account Deletion, Data Retention, and Security
All network communication is encrypted in transit via HTTPS/TLS, and personal Firestore documents are isolated per user UID via server-side Firebase Security Rules.

### A. Instant Self-Service Account & Cloud Data Deletion (In-App & Web)
You can permanently delete your account and all associated personal cloud data at any time — either directly inside the **DeutschLernen** Android app or on the web at `https://ein-deutsch-lernen.web.app` (without needing the mobile app installed):
1. Sign in with your Google account.
2. Open the **Account Menu** (tap your profile icon in the top-right corner).
3. Tap **Delete Account & Data** and tap **Confirm Delete**.

**What happens immediately upon confirmation:**
- **Deleted Immediately:** All personal study progress and settings documents under `/users/{userId}` in Cloud Firestore (`word_survey_history`, `grammar_survey_history`, `verb_case_history`, `favorite_sentences`, `daily_practice`, `en_word_survey_history`, `en_grammar_survey_history`, `en_favorite_sentences`, `en_daily_practice`, and personal `settings`), your Firebase Authentication user record (UID, email, display name, profile photo link), and your user-scoped local caches are permanently deleted, and you are automatically signed out.
- **What Is Retained:** Any non-personal vocabulary entries or pregenerated study examples previously contributed to the shared educational catalog remain available as anonymous study material (containing no personal identifiers such as your name or email).

### B. Local Data Removal & Manual Deletion Requests
- **Local Storage Only:** You can clear locally stored preferences, caches, and any local Gemini API key at any time via the in-app **Gemini API Key** dialog, by clearing app/browser storage in your device settings, or by uninstalling the app.
- **Manual Request Without App Access:** If you are unable to sign in and want us to delete your account record manually, submit a request via our support channel below including the email address or User ID (UID) associated with your sign-in. Manual requests are processed within 14 days.

## 7. Your Privacy Rights (GDPR & CCPA)
Depending on your jurisdiction (including the European Economic Area/UK under GDPR and California under CCPA), you have the right to access, rectify, export, or erase your personal data. You can exercise your right to erasure immediately at any time using the **Delete Account & Data** button in the Account Menu, or by contacting us below.

## 8. Changes to This Privacy Policy
We may update this Privacy Policy periodically to reflect changes in legal requirements or application features. Any updates will be published on this page with an updated "Last Updated" date.

## 9. Contact Us
If you have any questions, feedback, or account/data deletion requests regarding this Privacy Policy or DeutschLernen, please contact:
- **Developer:** Anatoliy Strelnyk
- **Email:** anatoly.strelnick@gmail.com
- **Support & Deletion Requests:** https://github.com/astrelnick/PrivacyPolicy/issues
