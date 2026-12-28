# Privacy Policy for PicturePuzzle
**Last Updated:** December 28, 2026

Thank you for choosing **PicturePuzzle** ("we", "our", or "us"). We are committed to respecting and protecting the privacy of children, parents, and all users. This Privacy Policy explains how our mobile and web application (*PicturePuzzle*) handles information when you use the app.

## 1. Overview and Core Principle
**PicturePuzzle is designed with privacy-first and family-safe principles.** The app is an offline-capable jigsaw puzzle game for kids and families featuring built-in illustrations and photographs, optional custom photo puzzles, gentle synthesized audio, and adjustable difficulty levels.

We do **not** collect, store, transmit, sell, rent, or share any personally identifiable information (PII).

## 2. Information We Do NOT Collect
- **No Personal Information:** We do **not** collect your name, email address, phone number, address, contacts, financial information, or device advertising IDs. No account registration or login is required.
- **No Analytics or Behavioral Tracking:** We do **not** use third-party analytics, crash-reporting trackers, or behavioral tracking SDKs.
- **No Third-Party Advertising:** PicturePuzzle contains **no advertisements** and does not integrate ad network SDKs (such as Google AdMob, Unity Ads, or Meta Audience Network).
- **No Location or Microphone Access:** The app does not access your GPS location, camera stream, microphone, contacts, call logs, or SMS.

## 3. How Local Data and Custom Photos Are Handled

### A. Locally Stored Preferences (`localStorage`)
To save you from having to reconfigure the app every time you play, PicturePuzzle stores simple, non-personal gameplay preferences **exclusively on your local device** using internal browser/app storage (`localStorage`):
- Background melody toggle (On / Off)
- Snap sound effects toggle (On / Off)
- Background guide visibility toggle (On / Off)
- Selected puzzle piece count / difficulty level
- Selected gallery category tab and last chosen built-in picture

This data never leaves your device and is never uploaded to any server.

### B. Custom Local Photos ("Try with My Photo")
PicturePuzzle lets you optionally choose an image from your device to turn into a jigsaw puzzle using your operating system's standard photo/file picker:
- **100% On-Device Processing:** The selected image is loaded temporarily in your device's local memory (RAM) solely to slice and display puzzle pieces on your screen.
- **Never Uploaded or Shared:** Your photos are **never** uploaded, transmitted over the internet, saved to any external server, or shared with third parties.
- **No Permanent Copy:** PicturePuzzle does not copy or permanently store your custom photos; the temporary reference is automatically cleared when you select another picture or close the app.

### C. Offline Synthesized Audio
All background melodies and sound effects are generated locally on your device using the Web Audio API. No external audio servers are contacted, and no microphone access is requested.

## 4. Device Permissions
PicturePuzzle requests only the minimal platform permissions required to run:
- **`android.permission.INTERNET`**: Standard WebView runtime permission included by the Capacitor Android framework. The app works fully offline with its bundled puzzle pictures and synthesized audio and does not transmit user data.
- **System Photo/File Picker (User-Initiated Only):** Accessed only if and when you explicitly tap **"Try with My Photo"** to choose a single image from your device. The app does not browse or scan your photo library in the background.

## 5. Children's Privacy (COPPA, GDPR & Google Play Families Policy)
PicturePuzzle is designed to be safe for children and families of all ages:
- We do **not** knowingly collect, use, or disclose any personal information from children under the age of 13 (or under 16 in the European Economic Area) or from any other user.
- The app contains **no third-party ads**, **no social media integrations**, **no chat features**, and **no external tracking**.
- Parents and guardians can let children play offline with complete peace of mind.

## 6. Data Security and Deletion
Because all preferences remain strictly on your device, you have full control over your data at all times:
- You can reset all locally stored preferences by clearing app storage in your Android settings (`Settings > Apps > PicturePuzzle > Storage > Clear Data`) or clearing site data in your web browser.
- Uninstalling the application permanently deletes all locally stored preferences.

## 7. Your Rights (GDPR & CCPA Compliance)
Depending on your jurisdiction (such as the European Economic Area under GDPR or California under CCPA), you have rights regarding your personal data. Because PicturePuzzle does not collect, process, or store personal data on remote servers, we hold no personal data to access, rectify, export, or erase. You maintain full ownership and control over all local settings on your device.

## 8. Changes to This Privacy Policy
We may update this Privacy Policy from time to time to reflect changes in legal requirements or app features. Any updates will be posted on this page with an updated "Last Updated" date.

## 9. Contact Us
If you have any questions, feedback, or concerns regarding this Privacy Policy or the PicturePuzzle application, please contact the developer:

- **Developer:** Anatoliy Strelnyk
- **Email:** anatoly.strelnick@gmail.com
- **Support & Deletion Requests:** https://github.com/astrelnick/PrivacyPolicy/issues
