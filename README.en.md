<div align="center">

# MiPatrimonio

**Your expenses, income, savings, and documents in one place. No accounts, no banks, and no need to leave your phone.**

![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Min SDK](https://img.shields.io/badge/minSdk-26%20(Android%208)-2ea44f?style=for-the-badge)

</div>

🌐 [Español](README.md) | English

---

## What is MiPatrimonio?

**MiPatrimonio** is an Android app for managing your personal finances simply and **privately**. It does not connect to your bank: you choose what to record, and everything is stored **on your own phone**.

It helps you understand where your money goes, organize pay slips and documents, track subscriptions and budgets, and save toward a specific goal—all with a dark, neon-inspired design.

## Download

- **APK (for sharing with friends):** `MiPatrimonio.apk` is built with a debug signature (suitable for installation and sharing, but not for the Play Store). You can build it yourself with `./gradlew assembleDebug` (see [Build](#build)), or download it from [Releases](../../releases) when available.
- Requires **Android 8.0 (API 26)** or later.

## Features

| | Feature | Description |
|---|---|---|
| 📊 | **Home / Overview** | Current-month available balance, income and expenses, breakdown by type (cash, card, subscription, income), projection, recent transactions, and alerts. Customizable dashboard (block order and visibility). |
| 💸 | **Transactions** | Record expenses and income (cash, card, subscription, salary/other), search, filter by type and tag, edit, and delete with undo. |
| 🧾 | **Receipt scanning (OCR)** | Reads the amount, date, and merchant from an image (on-device ML Kit). You review the data before saving; the image is encrypted. |
| 📄 | **Documents and pay slips** | Store encrypted PDFs (pay slips, invoices, warranties). Detects pay slips and offers to import income (confirmation required), and warns about upcoming expiration dates. |
| 📤 | **Sharing from other apps** | Accepts shared PDFs or images (for example, from a scanning app) and classifies them as receipts, pay slips, or other documents. |
| 💳 | **Cards (no sensitive details)** | Add cards using only the bank/name: **card numbers and CVVs are never stored**. Optional custom image stored in private app storage. |
| 🔁 | **Subscriptions and recurring expenses** | Set a schedule, advance reminders, annual cost, and automatic transaction creation. |
| 🎯 | **Savings plans** | Set a goal and monthly contribution, track deposits and withdrawals, prioritize plans, and estimate when you will reach your goal (ahead, on time, or behind schedule). Animated progress bar (respects “reduce animations”). |
| 📉 | **Budgets** | Set a monthly limit per category with alerts at 80% and 100% (once per month) and status bars. |
| 📈 | **Analysis** | Month-to-month comparisons, spending by category, fixed vs. variable expenses, and an end-of-month projection. |
| 👥 | **Shared expenses** | Split equally or by amount, track net balances and “who owes whom,” and settle balances with the effect reflected in available funds. |
| 💱 | **Multiple currencies** | EUR base currency, manual exchange rates, and totals converted to the base currency. |
| 📤 | **Exports and reports** | Export transactions to **CSV** or summaries to **PDF**, and generate a report for the previous month manually or with a reminder. |
| 🔐 | **Local backup** | Password-encrypted backup (`.mpbak`) and restore (replaces existing data). *Google Drive backup (T4.3) is postponed by project decision.* |
| 🧩 | **Widget and shortcut** | Glance widget showing available funds/expenses/income, with a shortcut to add an expense. |
| 🔔 | **Notifications** | Budget, savings, subscription, and document-expiration alerts; monthly report and optional nightly cash-expense reminder (including permission and reliability settings guidance). |
| ⚙️ | **Settings** | Notifications/reminders, exchange rates, exports and reports, backups, and Home customization. App lock is available (system biometrics/PIN/pattern). |

## Privacy and security

- **Your data stays on your phone** (Room/local storage). No proprietary servers or mandatory accounts.
- **No bank connection.** The app never accesses your bank.
- **No sensitive card data.** Card numbers, CVVs, and IBANs are not stored.
- Documents, receipts, and backups are **encrypted** (AES-GCM; local backups use password-based encryption).
- Backups and exports are **optional** and under your control. *Google Drive is not integrated (T4.3 postponed).*

## Technologies

| Area | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose (Material 3) |
| Navigation | Navigation Compose |
| Local database | Room (SQLite) |
| Preferences | DataStore |
| Dependency injection | Hilt |
| Receipt OCR | ML Kit Text Recognition (on-device) |
| Background tasks | WorkManager |
| Widget | Jetpack Glance |
| Local backup | ZIP + encryption (PBKDF2/AES-GCM) |
| Build | Android Gradle Plugin 9.5, Gradle 9.6, JDK 17 |

## Build

**Requirements**

- Recent Android Studio (or Gradle from the command line)
- **JDK 17**
- Android SDK with the required platform installed (the project uses a recent `compileSdk`; `minSdk 26`)

**Steps**

```bash
git clone https://github.com/Vikksxz/MiPatrimonio.git
cd MiPatrimonio
```

1. Open the folder in Android Studio and let Gradle sync.
2. Run on a device or emulator: `./gradlew installDebug` (or click **Run**).
3. Build a debug APK: `./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`.

**Optional signed release:** configure signing in `local.properties` (**do not upload it to the repository**) using `RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, and `RELEASE_KEY_PASSWORD`. Do not commit the `.jks` keystore file or passwords.

## Project status

- [x] Core: transactions, cards, Home/overview, app lock
- [x] Capture: encrypted documents, receipt OCR, sharing from other apps, tags/notes
- [x] Planning: savings, budgets, subscriptions/recurring expenses, notifications, analysis, nightly reminder
- [x] Extras: CSV/PDF export and monthly report, encrypted local backup, widget/shortcut, multiple currencies, shared expenses, dashboard, and document-expiration alerts
- [x] Polish (T4.9): Wallet/Settings reorganization, UI updates, ProGuard, and release preparation
- [ ] **Postponed:** Google Drive backup (T4.3)

## Contributing

Ideas and suggestions are welcome. Open an [issue](../../issues) to suggest improvements or report bugs.

## License

Not yet defined (a `LICENSE` file has not been added).

## Author

Made with care by **George**.
