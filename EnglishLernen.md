# Privacy Policy for EnglishLernen
**Last Updated:** December 6, 2026

Thank you for choosing **EnglishLernen** ("we", "our", or "us"). We are committed to respecting and protecting your privacy. This Privacy Policy explains how our mobile and web application (*EnglishLernen*, package ID `com.anatoliys.englishlernen`) handles information when you use our services.

## 1. Overview and Core Principle
**EnglishLernen is designed with privacy-first principles.** The app is a free, ad-free educational language learning platform designed to help users master English for Cambridge B1 Preliminary and B2 First exams. We do **not** sell, rent, or trade your personal information, and we do **not** display third-party advertisements.

## 2. Information We Collect and How It Is Used

### A. Optional Google Sign-In (Firebase Authentication)
You can browse vocabulary, grammar rules, irregular verbs, and practice features without creating an account. If you choose to **Sign in with Google**, Firebase Authentication processes your Google account identifier (UID), display name, email address, and profile photo strictly to authenticate you and synchronize your personal spaced-repetition progress across your devices.

### B. Learning Progress and Local Preferences
- **Local Storage:** Your app preferences (such as selected interface language: English, Russian, Ukrainian, or German; exam level: B1 or B2), offline caches of educational materials, and your optional personal Gemini API key are stored **locally on your device**.
- **Cloud Sync (Cloud Firestore):** When you are signed in with Google, your word and grammar spaced-repetition progress is stored in Google Cloud Firestore scoped strictly to your authenticated user ID (`users/{userId}`). Shared educational content (vocabulary, grammar rules, irregular verbs, and pregenerated study examples) is also loaded from Cloud Firestore.

### C. Audio, Text-to-Speech (TTS), and Microphone Dictation
- **Text-to-Speech (TTS):** EnglishLernen uses on-device / operating system TTS engines to pronounce English words, phrases, and example sentences.
- **Microphone / Speech Recognition:** If you tap the optional **Dictation** button in Exam Practice, the app uses the device's native Speech Recognition service (`RECORD_AUDIO` permission) solely to transcribe your spoken input into text in real time. EnglishLernen **does not record, save, or transmit raw audio files** to our servers.

### D. Optional Photos and AI Practice (Google Gemini API)
In the optional **AI Practice** section (e.g., Speaking Part 2 picture description or Writing task analysis), you may voluntarily pick or capture an image or enter text. If you provide your own Google Gemini API key, that text or image is sent directly from your device to the Google Gemini API to generate study feedback and is not stored on our servers.

## 3. Device Permissions
The Android application may request the following permissions:
- **`INTERNET`**: Required to load educational content from Cloud Firestore, sign in with Google, and communicate with the optional Gemini API.
- **`RECORD_AUDIO`**: Optional runtime permission requested only when you actively use voice dictation for exam practice.
- **Photo / Camera Picker (system picker):** Used only when you voluntarily select or take a photo for an AI Exam Practice exercise.

The app does **not** access your location, contacts, call logs, SMS, or device files outside what you explicitly select.

## 4. Third-Party Services and Analytics
- **Google Firebase (Authentication & Cloud Firestore):** Used for optional Google Sign-In and syncing educational content and learning progress.
- **Google Gemini API (Optional):** Used only if you supply your own API key and trigger AI-assisted practice features.
- **No Third-Party Advertising:** EnglishLernen does not display third-party ads and does not integrate ad-network tracking SDKs (e.g., AdMob, Unity Ads, Meta Audience Network).
- **No Behavioral Tracking:** We do not track your activity across third-party apps or websites.

## 5. Children's Privacy (COPPA / GDPR)
Our application is intended for a general audience (students, professionals, and language learners). We do not knowingly collect personally identifiable information from children under the age of 13 (or under 16 in the European Union). If you believe a child has provided personal information through Google Sign-In, please contact us so that we can promptly delete it.

## 6. Data Security, Retention, and Deletion
- **Local Data:** You can erase all locally stored preferences, caches, and API keys at any time by clearing the app's storage in Android settings or uninstalling the app.
- **Synced Cloud Data:** Your synced learning progress in Cloud Firestore is protected by Firebase security rules so only your authenticated account can read or modify it. You may sign out at any time, or contact us to request deletion of your synced account progress data.

## 7. Your Rights (GDPR & CCPA Compliance)
Depending on your jurisdiction (such as the European Economic Area under GDPR or California under CCPA), you have the right to access, correct, export, or request deletion of any personal data associated with your signed-in account. To exercise these rights, please contact the developer below.

## 8. Changes to This Privacy Policy
We may update this Privacy Policy periodically to reflect changes in legal requirements or application features. Any updates will be posted on this page with an updated "Last Updated" date.

## 9. Contact Us
If you have any questions, feedback, or data deletion requests regarding this Privacy Policy or EnglishLernen, please reach out to us:

- **Developer:** Anatoliy Strelnyk
