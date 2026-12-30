# Privacy Policy, Health Disclaimer & Terms of Service
**Last Updated:** December 30, 2026

**Application:** Apnea Stopwatch ("the Application", "the App", "we", "us", "our")  

## 1. ⚠️ CRITICAL HEALTH & SAFETY WARNING (APNEA & BREATH TRAINING RISKS)
**PLEASE READ CAREFULLY BEFORE USING THIS APPLICATION.**

The Apnea, O2 (Oxygen Tolerance), and CO2 (Carbon Dioxide Tolerance) training features provided in this Application involve voluntary breath-holding, which inherently carries **severe physiological risks**, including but not limited to:
* **Hypoxia** (oxygen deprivation) and **Hypercapnia** (elevated carbon dioxide levels)
* **Blackout / Loss of Consciousness** (Syncope)
* **Loss of Motor Control (LMC / "Samba")**
* **Shallow Water Blackout (Drowning)**
* **Cardiac arrhythmia, dizziness, disorientation, and physical trauma caused by falling during a blackout**

### MANDATORY SAFETY RULES:
1. **NEVER PRACTICE IN WATER OR NEAR WATER:** Never use this Application in a swimming pool, bathtub, ocean, lake, or any body of water without direct, professional, certified in-water safety supervision. Practicing breath-holding in water without proper safety supervision can lead to sudden drowning and death.
2. **SAFE PHYSICAL ENVIRONMENT:** Always perform dry-land breath-hold exercises in a safe, controlled environment while seated or lying down on a soft surface (such as a bed or floor mat) where you cannot fall or strike sharp objects if you lose consciousness.
3. **NEVER PRACTICE ALONE:** You should always perform apnea training under the direct supervision of a trained spotter or safety partner who is aware of your activity and trained in first aid.
4. **DO NOT USE WHILE OPERATING MACHINERY:** Never use this Application while driving, cycling, operating machinery, or engaging in any activity where sudden dizziness or loss of consciousness could cause injury or death.

## 2. MEDICAL & FITNESS ESTIMATION DISCLAIMER (NOT MEDICAL ADVICE)
1. This Application is strictly an informational, educational, activity-logging, and timing utility tool. It is **NOT a medical device**, nor does it provide medical, diagnostic, therapeutic, or clinical health advice.
2. Any **calorie burn estimates** (calculated from standard Compendium MET values and the Mifflin-St Jeor equation using optional user-entered age, height, and weight), **daily/weekly sleep–activity balance charts**, **estimated fat-equivalent values**, and **general public-health reference percentages** (such as World Health Organization general adult guidelines of 150–300 min/week moderate aerobic activity and strength training) are **approximate informational estimates only**. They are not personalized medical prescriptions or clinical assessments.
3. You must consult a qualified physician or healthcare professional before beginning any breath-holding, hypoxic, hypercapnic, or intensive athletic training, especially if you have pre-existing cardiovascular conditions, respiratory issues, epilepsy, hypertension, or are pregnant.
4. If you experience dizziness, chest pain, tingling, shortness of breath, or any abnormal symptoms, stop immediately and seek medical attention.

## 3. VOLUNTARY ASSUMPTION OF RISK
By downloading, installing, or using this Application, you explicitly acknowledge and agree that:
* You are participating in breath-holding and athletic training **entirely at your own risk**.
* You understand the severe risks involved (including physical injury, permanent disability, and death).
* You voluntarily and freely assume all risks associated with the use of the Application, whether known or unknown.

## 4. NO WARRANTY & "AS IS" DISCLAIMER
The Application, including its timer accuracy, interval calculations, vibration cues, dynamic visual indicators, and wake-lock features, is provided on an **"AS IS"** and **"AS AVAILABLE"** basis without warranties of any kind, either express or implied.

The developer does **NOT** warrant or guarantee that:
* The Application will be uninterrupted, bug-free, or completely accurate in its timing, vibration, or audio delivery.
* Hardware-level constraints (e.g., battery saver modes, operating system process killing, hardware vibration latency) will not cause intervals to lag or fail.
* The Application is suitable for any particular fitness level or medical purpose.

## 5. LIMITATION OF LIABILITY & INDEMNIFICATION
**TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW:**

1. **LIMITATION OF LIABILITY:** IN NO EVENT SHALL THE DEVELOPER, CREATORS, OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, PUNITIVE, OR EXEMPLARY DAMAGES, INCLUDING BUT NOT LIMITED TO PERSONAL INJURY, ILLNESS, BODILY HARM, WRONGFUL DEATH, LOSS OF CONSCIOUSNESS, MEDICAL EXPENSES, PROPERTY DAMAGE, OR DATA LOSS ARISING OUT OF OR IN CONNECTION WITH YOUR USE OR INABILITY TO USE THE APPLICATION, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.
2. **INDEMNIFICATION:** You agree to defend, indemnify, and hold harmless the developer and creators from and against any and all claims, liabilities, damages, losses, costs, or expenses (including legal fees) arising out of or related to:
   * Your violation of these terms or safety guidelines.
   * Your use or misuse of the Application or any breath-hold training routines.
   * Any bodily injury, medical emergency, or death resulting from your practice of breath-hold exercises.

## 6. PRIVACY POLICY & DATA COLLECTION
We respect your personal privacy. We do **not** sell, rent, or trade your personal information, and we do **not** display third-party advertisements or integrate ad-tracking SDKs.

### A. Optional Google Sign-In & Cloud Sync (Firebase)
* You can use the stopwatch, apnea (O2/CO2), pull/push workout, gymnastics, plank, walking, running, and swimming log features without registering an account (data stays locally on your device).
* If you choose to **Sign in with Google**, Google Firebase Authentication processes your **UID, display name, email address, and profile photo URL** solely to authenticate your session and synchronize your personal training history across devices.
* When signed in, your **historical training and fitness activity data** are stored in **Google Cloud Firestore** strictly scoped to your user ID (`/users/{userId}`):
  * **`training_profile`:** Optional self-entered body and schedule parameters used solely for calorie estimates, daily balance bars, and timers (`age`, `heightCm`, `weightKg`, `sleepHoursPerDay`, preferred training days, default durations, and pace settings).
  * **`training_plans`:** Active and customized workout plans (e.g., Pull/Push multi-week program).
  * **`workout_sessions`:** Historical Pull/Push workout dates, status, total duration, and per-round reps/durations.
  * **`apnea_sessions`:** Historical CO2/O2 breath-hold session dates, mode, level, total duration, best hold, and per-lap target/actual durations.
  * **`activity_sessions`:** Historical Gymnastics, Plank, Walking, Running, and Swimming/Pool logs (dates, durations, status, and optional 4-part pool hour splits).
  * **`coach_adaptations`:** Optional AI Coach adjustment history generated at your request.
  * **`settings/gemini`:** Optional user-supplied Google Gemini API key and preferred model name if you choose to sync it across your own signed-in devices.
* Firebase Security Rules strictly restrict access so no other user can read or modify your `/users/{userId}` documents. Data is transmitted over **HTTPS/TLS** (encrypted in transit) and stored in Google Cloud Firestore (encrypted at rest by Google Cloud).

### B. Local Data Storage, Audio & Optional AI Coach (BYO Gemini Key)
* User preferences (interface language: English, Russian, Ukrainian, or German; timer mode, animation style, and workout/apnea durations), cached historical sessions, and your optional personal Google Gemini API key are stored **locally on your device** (`localStorage`) for offline use and fast startup.
* **Audio:** Mechanical button clicks, countdown tones, and optional voice prompts (TTS) are **playback-only**. The App **never** accesses your microphone or records audio.
* If you supply your own Gemini API key and use the optional **AI Coach**, your workout prompt/summary is sent directly over HTTPS from your device to Google's Gemini API (`generativelanguage.googleapis.com`) under Google's privacy policy (`https://policies.google.com/privacy`).
* **No Ads, No Data Selling:** We do **not** sell, rent, or trade your personal or fitness data to third parties, and we do **not** use advertising or cross-app tracking SDKs.
* **Data Retention & Deletion:** Uninstalling or clearing app/browser data permanently removes all locally stored settings and cached session history. To delete your cloud-synced account and all Firestore records (`/users/{userId}`), submit a deletion request via our contact email or GitHub Issues link below (processed within 14 days).

### C. Device Permissions
The Android Application requests only the minimal necessary permissions to function:
* **`android.permission.INTERNET`:** Required for optional Google Sign-In, Firestore cloud sync, and user-initiated AI Coach requests over HTTPS.
* **`android.permission.ACCESS_NETWORK_STATE`:** Used to check connectivity status for optional cloud sync.
* **`android.permission.WAKE_LOCK`:** Used solely to prevent the screen from turning off while a timer or workout session is active.

## 7. AGE RESTRICTION & TARGET AUDIENCE
This Application and its breath-hold training features are intended solely for individuals aged **18 years or older** (or the age of majority in your jurisdiction). Minors must not use the O2/CO2 training features without express parental consent and continuous adult supervision.

## 8. ACCEPTANCE OF TERMS
By installing, accessing, or using the Application, you signify your full agreement to this Privacy Policy, Health Disclaimer, and Terms of Service. If you do not agree with any part of these terms, do not install or use the Application.

## 9. CONTACT US
If you have questions, feedback, or concerns regarding this policy, testing, or the application, please reach out to the developer:

* **Developer:** Anatoliy Strelnyk
* **Email:** anatoly.strelnick@gmail.com
* **Support & Deletion Requests:** https://github.com/astrelnick/PrivacyPolicy/issues