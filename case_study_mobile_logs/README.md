# Case Study: Mobile Log Analysis & Crash Debugging (Android Logcat)

🌐 [Читать на русском](README.ru.md)

Debugging a mobile banking app crash when opening last month's transaction history using **Android Logcat**, log level/tag/package filters, and a structured bug report (`BUG-101`).

## Overview

When opening the transaction history for the last month in the mobile banking app, the application crashes. Below is a breakdown of key log levels, steps to capture logs via **Android Logcat**, useful filters, and the documented bug report.

## Key Log Levels for Root-Cause Analysis

- **ERROR** - primary level for crash investigation: records critical errors that can cause application crashes.
- **WARN** - highlights potential issues (such as data or network anomalies) that may not crash the app directly.
- **INFO** - helps trace the sequence of actions before the crash (requesting history, handling API responses, etc.).
- **DEBUG** - useful for inspecting detailed runtime logic (data parsing, date handling, transaction filtering).

For crash analysis, **ERROR** and **WARN** help pinpoint the failure, while **INFO** and **DEBUG** help reconstruct the steps leading up to it.

## Capturing Logs with Android Logcat

**Basic steps:**
1. Connect a test device or emulator to the workstation.
2. Open Android Studio.
3. Launch the online banking app on the device.
4. Open the **Logcat** tab.
5. Clear existing logs before starting the test.
6. In the app, navigate to Transaction History and select **Last Month**.
7. Capture the moment the app crashes.
8. Copy the log output around the crash event.

## Useful Logcat Filters

- **By log level:** `level:ERROR`, `level:WARN`
- **By keywords:** `Exception`, `Fatal`, `Crash`, `NullPointerException`, `IndexOutOfBoundsException`
- **By tags (examples):** `TransactionHistory`, `HistoryFragment`, `BankApi`
- **By application package:** `package:com.bank.app`
- **Combined filter example:** `package:com.bank.app level:ERROR Exception`

---

## Bug Report: `BUG-101`

| Field             | Value                                         |
| :---------------- | :-------------------------------------------- |
| **ID**            | `BUG-101`                                     |
| **Project**       | Online Bank                                   |
| **Module / Area** | Transaction History                           |
| **Version**       | Android: `1.4.2`<br>iOS: `1.4.1`              |
| **Environment**   | Android / iOS<br>Environment Type: Production |
| **Author**        | TanyaBader                                    |
| **Date Found**    | `16.12.2026`                                  |
| **Status**        | Draft                                         |

- **Summary:** App crashes when opening transaction history for the last month on Android and iOS.
- **Criticality:** High
- **Severity:** Critical
- **Environment:**
  - OS: Android 14, iOS 17
  - Devices: Realme 9 Pro +, iPhone 16
  - App Version: Android `1.4.2`, iOS `1.4.1`
  - Build Type: Release
- **Preconditions:**
  - User is logged in to the app;
  - User has transactions within the last month.
- **Steps to Reproduce:**
  1. Open the online banking app.
  2. Log in with valid credentials.
  3. Go to **Transaction History**.
  4. Select the **Last Month** period.
- **Expected Result:** Transactions for the selected period (**Last Month**) are displayed.
- **Actual Result:** The application crashes after selecting **Last Month**.
- **Reproducibility:** 100% (reproduces on every attempt).

### Attachments & Log Snippet (Logcat, Android)

A similar crash is observed on iOS when selecting the same period.

```text
E/AndroidRuntime: FATAL EXCEPTION: main
E/AndroidRuntime: Process: com.bank.app, PID: 24567
E/AndroidRuntime: java.lang.NullPointerException: Attempt to invoke virtual method 'int java.util.List.size()' on a null object reference
E/AndroidRuntime: at com.bank.app.ui.history.HistoryViewModel.loadTransactions(HistoryViewModel.kt:78)
E/AndroidRuntime: at com.bank.app.ui.history.HistoryFragment.onViewCreated(HistoryFragment.kt:45)
````

**Notes:** Presumably, when loading last month's transaction history, the app receives `null` or an unhandled response/list from the API before calling `List.size()`, causing a crash. Reproducing across devices and platforms points to shared response/state handling logic.
