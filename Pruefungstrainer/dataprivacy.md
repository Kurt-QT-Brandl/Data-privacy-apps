# Prüfungstrainer

## Privacy Policy

**Last updated: December 9, 2026**

This document is published at [github.com/Kurt-QT-Brandl/Data-privacy-apps/Pruefungstrainer/dataprivacy.md](https://github.com/Kurt-QT-Brandl/Data-privacy-apps/blob/main/Pruefungstrainer/dataprivacy.md). A German version is available at [datenschutz-DE.md](https://github.com/Kurt-QT-Brandl/Data-privacy-apps/blob/main/Pruefungstrainer/datenschutz-DE.md).

This Privacy Policy describes how the Android app **Prüfungstrainer** (package name `com.curtisapps.testexam`, the "App") handles information, in accordance with the requirements of the Google Play [User Data policy](https://support.google.com/googleplay/android-developer/answer/9859455) and related Google Play Console policy topics.

## 1. Controller

The developer and person responsible for this App is:

**Curtis Apps**
Email: [curtis.qt.apps@gmail.com](mailto:curtis.qt.apps@gmail.com)

For any question, request, or concern regarding privacy or this policy, please contact the email address above.

## 2. Summary (TL;DR)

Prüfungstrainer is a **local-first, offline study app** for practicing multiple-choice exams. In short:

- The App does **not** request the `INTERNET` permission. It is technically incapable of sending data to the internet, to the developer, or to any server, because Android enforces this permission for any network socket access and it is not present in the App's manifest.
- There is **no user account, no sign-up, and no login**.
- There are **no advertisements**, **no analytics SDKs**, **no crash-reporting SDKs**, **no tracking libraries**, and **no third-party data-sharing integrations** built into the App.
- All of your data (exam catalogs, questions, knowledge bases, exam results, learning progress, settings) is stored **exclusively on your device**, in a local database.
- The App only reads files that **you** pick for import through Android's system file picker. It has no general access to your device storage.
- The App is distributed through Google Play, which independently collects certain limited technical/diagnostic information under its own privacy policy (see Section 8).

## 3. Data Stored Locally On Your Device

Prüfungstrainer uses a local database (Room/SQLite) and local app preferences (Android SharedPreferences) stored in the App's private storage area on your device. This includes:

- **Exam catalogs**: name and the exam settings per catalog (number of questions, time limit, pass percentage)
- **Questions**: question text, answer options, correct answer, explanation, and topic, as taken from the files you import
- **Knowledge bases**: knowledge entries you import or edit in the App, shown as feedback when you answer a question incorrectly
- **Exam history and learning progress**: started and finished exams, the answers you gave, scores and timestamps, and how often each question was answered correctly
- **App settings**: the selected theme (dark, light, or follow system)

None of this data is transmitted anywhere by the App itself. It exists only in the App's local storage on your device, until you delete it (via the in-app delete and reset functions, clearing the App's storage in Android system settings, or uninstalling the App).

### Android system backup

Like most Android apps, Prüfungstrainer's local database and preferences are eligible for Android's built-in **Auto Backup / cloud backup** system, which — if enabled on your device — can back up this data to **your own Google Account** (Google Drive) so it can be restored if you reinstall the App or set up a new device. This backup process is performed by the Android operating system and Google, not by the App's developer; the developer has no access to these backups. You can disable this in your device's system backup settings. Google's handling of such backups is governed by [Google's Privacy Policy](https://policies.google.com/privacy).

## 4. Importing Questions and Knowledge Bases

- You can import questions from CSV files and knowledge bases from Markdown files. You choose the file yourself through Android's **system file picker** (Storage Access Framework); the App only receives read access to that single file.
- The file is read locally by the App, its content is stored in the local database, and it is not uploaded anywhere.
- The App ships with a bundled sample catalog, which is also loaded locally.

## 5. App Permissions and Why They Are Needed

The App does **not** request any permission that concerns your data or your device: no internet access, no storage access, and no access to your contacts, camera, microphone, location, SMS, or call logs.

| Permission | Purpose |
|---|---|
| `com.curtisapps.testexam.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Added automatically by Android's AndroidX library. It can only be used by the App itself and prevents other apps from receiving the App's internal messages. It grants no access to any data or feature of your device. |

## 6. Advertising, Analytics, and Third-Party SDKs

Prüfungstrainer contains **no advertising SDKs**, **no analytics/telemetry SDKs** (e.g. no Firebase Analytics, no Google Analytics), **no crash-reporting SDKs** (e.g. no Crashlytics), and **no social-media or marketing SDKs**. The App only uses standard Android libraries (AndroidX, Jetpack Compose, Room, Kotlin Coroutines), which do not transmit data to third parties.

We do not sell, rent, or trade your personal data to anyone, because we never receive it in the first place.

## 7. Children's Privacy

Prüfungstrainer is a general-purpose exam preparation tool not directed at children. It does not knowingly collect any personal information from children, and since the App collects no data on the developer's side at all, there is no server-side data of any kind — from children or otherwise — for the developer to hold.

## 8. Google Play Distribution

The App is distributed via the Google Play Store. Google independently collects certain limited technical information in connection with distribution and operation of the Play Store itself (e.g. install/uninstall counts, basic device compatibility data, and — via Android's built-in Play Vitals system — automatically generated crash/ANR (App Not Responding) diagnostic reports). This collection is performed by Google as the store operator, independent of any code added by the developer, and is governed by [Google's Privacy Policy](https://policies.google.com/privacy) and [Google Play's Data Safety](https://support.google.com/googleplay/answer/11416267) framework, not by this policy.

## 9. Your Rights

Because Prüfungstrainer does not transmit your personal data to the developer or any server, the developer holds no copy of your data against which to exercise access, rectification, deletion, restriction, or portability requests — all of your data resides solely on your device, under your direct control at all times. In practice, you exercise these rights yourself, directly in the App or your device settings:

- **Access**: all stored catalogs, questions, knowledge entries, results, and your learning progress can be viewed in the App. Imported questions and knowledge bases come from your own files, which remain in your possession.
- **Rectification**: edit catalog names, exam settings, and knowledge entries directly in the App, or re-import a corrected file.
- **Erasure**: delete catalogs or reset learning progress in the App, clear the App's storage via Android Settings → Apps → Prüfungstrainer → Storage → Clear data, or uninstall the App.
- **Objection / Restriction**: simply stop using the App or individual features at any time.

If you believe your data protection rights have been affected in a way connected to this App, you may contact the developer at the email in Section 1, or lodge a complaint with your local data protection supervisory authority (in Germany, e.g. your state's `Landesbeauftragte(r) für Datenschutz`).

## 10. Data Security

Since your data never leaves your device, the primary safeguard is the security of your own device and its operating system, plus Android's app sandboxing, which keeps Prüfungstrainer's private storage inaccessible to other apps without root access. We recommend protecting your device with a screen lock and keeping its operating system up to date.

## 11. Changes to This Policy

This Privacy Policy may be updated from time to time, for example if new features are added that change how data is handled. The "Last updated" date at the top of this document will reflect the most recent revision. Continued use of the App after changes take effect constitutes acceptance of the revised policy.

## 12. Contact

Questions about this Privacy Policy or the App's data practices can be sent to: **[curtis.qt.apps@gmail.com](mailto:curtis.qt.apps@gmail.com)**
