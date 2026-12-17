Read in Russian: [bug_reports.ru.md](bug_reports.ru.md)

# Bug Report Templates

## Table of Contents

1. [Universal Bug Report Template](#1-universal-bug-report-template)
2. [Severity vs. Priority](#2-severity-vs-priority)
    - [Severity](#severity)    
    - [Priority](#priority)    
3. [Universal Bug Report (UI / Functional Defect)](#3-universal-bug-report-ui--functional-defect)
4. [API / Backend Bug Report](#4-api--backend-bug-report)
5. [Mobile Application Bug Report (iOS / Android)](#5-mobile-application-bug-report-ios--android)
6. [Production / Regression Bug Report (Hotfix)](#6-production--regression-bug-report-hotfix)
7. [Additional Recommendations for Writing Bug Reports](#7-additional-recommendations-for-writing-bug-reports)
    - [7.1. Write Clear and Informative Titles](#71-write-clear-and-informative-titles)    
    - [7.2. Steps to Reproduce Must Be Precise](#72-steps-to-reproduce-must-be-precise)    
    - [7.3. Actual Result and Expected Result Must Be Different](#73-actual-result-and-expected-result-must-be-different)    
    - [7.4. Include Reproducibility](#74-include-reproducibility)    
    - [7.5. Attach Relevant Evidence](#75-attach-relevant-evidence)    
    - [7.6. Avoid Sensitive Information](#76-avoid-sensitive-information)    
    - [7.7. Describe Business Impact](#77-describe-business-impact)    
    - [7.8. Include a Workaround When Available](#78-include-a-workaround-when-available)    
8. [Bug Report Quality Checklist](#8-bug-report-quality-checklist)

## 1. Universal Bug Report Template

A bug report (defect report) is a document that describes an issue found during testing. Its purpose is to help developers understand, reproduce, investigate, and fix the defect.

A good bug report should be clear, concise, reproducible, and supported by relevant evidence.

### Recommended Fields

|Field|Description|
|---|---|
|**ID**|Unique defect identifier|
|**Title / Summary**|Short description of the issue, including the affected component and observed behavior|
|**Environment**|Test or production environment, application version, OS, browser, device, and configuration|
|**Severity**|Indicates how seriously the defect affects the system|
|**Priority**|Indicates how urgently the defect should be fixed|
|**Preconditions**|Conditions required before reproducing the issue|
|**Steps to Reproduce**|Exact sequence of actions required to reproduce the defect|
|**Actual Result (AR)**|What actually happens|
|**Expected Result (ER)**|What should happen according to the requirements|
|**Reproducibility**|How consistently the defect can be reproduced|
|**Impact**|Effect on users, business processes, or system functionality|
|**Attachments / Evidence**|Screenshots, screen recordings, logs, request/response data, etc.|
|**Workaround**|Alternative way to complete the operation, if available|
|**References**|Related requirement, User Story, test case, task, or release|
|**Status**|New, Open, In Progress, Fixed, Retest, Closed, Reopened, etc.|

---
## 2. Severity vs. Priority

Severity and Priority are different concepts and should not be confused.

### Severity

Severity describes how seriously a defect affects the application, system, or business functionality.

|Severity|Description|Example|
|---|---|---|
|**Blocker**|The system or a critical business function is completely unavailable. Testing or further work may be blocked.|Application cannot start; users cannot complete any transactions|
|**Critical**|A critical feature is unavailable, or the defect causes significant data loss, security issues, or major business disruption.|Unauthorized access to another user's payment information|
|**Major**|Important functionality does not work correctly, but a workaround may exist.|Users cannot complete checkout using a particular payment method|
|**Minor**|A non-critical feature behaves incorrectly, but the main functionality remains available.|Incorrect sorting of items in a secondary list|
|**Trivial**|A minor visual or textual issue with negligible functional impact.|Typo in a tooltip|

### Priority

Priority describes how urgently a defect should be fixed.

|Priority|Description|Example|
|---|---|---|
|**Highest / P0**|Requires immediate attention.|Production outage or critical security vulnerability|
|**High / P1**|Should be fixed as soon as possible, usually in the current release cycle.|Major functionality unavailable to a significant group of users|
|**Medium / P2**|Should be fixed in a planned development cycle.|Incorrect behavior in a secondary feature|
|**Low / P3**|Can be fixed later when resources are available.|Minor visual inconsistency|

**Important:**

- Severity is primarily determined by the impact of the defect.
- Priority is determined by business needs, urgency, risks, and release plans.
- A defect with low Severity may have high Priority if it affects an important business deadline.
- A defect with high Severity may receive a lower Priority in exceptional cases, depending on business decisions.

Severity and Priority scales may differ between companies and projects.

---

## 3. Universal Bug Report (UI / Functional Defect)

**Focus:** Reporting functional and interface defects in web and desktop applications.

### Example: Checkout Button Remains Disabled After Removing an Unavailable Product

- **ID:** `BUG-001`
- **Title:** `[Cart] Checkout button remains disabled after removing an unavailable product`
- **Severity:** Major
- **Priority:** High
- **Environment:**
    - Environment: `Stage`    
    - Application version: `v2.14.3`    
    - Browser: Chrome `131.0`    
    - OS: macOS `15.1`    
    - Screen resolution: `1440 × 900`    
    - User role: Pro account    
- **Preconditions:**
    - The user is authenticated.    
    - The shopping cart contains two products:    
        - Product A — available.        
        - Product B — unavailable (`Out of stock`).        
- **Steps to Reproduce:**
    1. Open the `/cart` page.    
    2. Click the remove icon next to Product B.    
    3. Wait for the cart total to be recalculated.    
- **Actual Result (AR):**
    - Product B is removed from the cart.    
    - The cart total is recalculated correctly.    
    - However, the "Checkout" button remains disabled (greyed out).    
    - The button becomes enabled only after manually refreshing the page (`F5`).    
- **Expected Result (ER):**
    - After the only unavailable product is removed, the "Checkout" button should become enabled automatically.    
    - The user should be able to proceed to checkout without refreshing the page.    
- **Reproducibility:** 5/5 attempts (100%).
- **Attachments / Diagnostics:**
    - Screen recording: `cart_btn_bug.mp4`.    
    - Browser Console and Network tab screenshots.    
    - No JavaScript errors found in the browser console.    
    - Request `DELETE /api/v1/cart/items/45` returned `200 OK`.   
- **Workaround:** Manually refresh the page.
- **References:** Related checkout functionality requirement and regression test case, if available.

---
## 4. API / Backend Bug Report

**Focus:** Providing developers with technical information required to investigate backend issues: HTTP requests, payloads, response codes, logs, timestamps, and trace identifiers.

### Example: Internal Server Error During a Partial Refund Request

- **ID:** `BUG-002`
- **Title:** `[API][Payments] POST /api/v1/refunds returns 500 Internal Server Error when processing a partial refund`
- **Severity:** Critical
- **Priority:** High
- **Environment:**
    - Environment: `Test`    
    - Service: `billing-service:1.8.2`    
    - Timestamp: `2026-12-14 06:12:44 UTC`    
    - Endpoint: `/api/v1/refunds`    
    - HTTP method: `POST`    
- **Preconditions:**
    - Payment `pay_99812` exists.    
    - Original payment amount is `1500 RUB`.    
    - Payment status is `succeeded`.    
    - The payment is eligible for a partial refund.    
    - No previous refund has been created for the requested amount.    
- **Test Data:**
    - Payment ID: `pay_99812`    
    - Refund amount: `500 RUB`    
    - Currency: `RUB`    

**Request**
```
curl -X POST "https://api-test.example.com/api/v1/refunds" \
  -H "Authorization: Bearer <REDACTED_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "payment_id": "pay_99812",
    "amount": 500,
    "currency": "RUB"
  }'
```
- **Actual Result (AR):**
    - The API returns `500 Internal Server Error`.    
    - Response body:   

```
{
  "error": "unexpected_error",
  "trace_id": "8f91c2b04a1e"
}
```
- The refund is not created.
- The original payment remains in the `succeeded` state.
- **Expected Result (ER):**
    - The API successfully processes the partial refund.    
    - The response status is `201 Created`, according to the API contract.    
    - The response contains a refund object with:    
        - A unique refund ID.        
        - The original payment ID.        
        - The refund amount of `500 RUB`.        
        - The appropriate refund status.        
    - The original payment remains correctly associated with the refund.    
- **Reproducibility:** 5/5 attempts (100%).
- **Logs / Tracing:**
    - Trace ID: `8f91c2b04a1e`.    
    - Kibana / Grafana log reference.    
    - Error found in logs: `NullPointerException at RefundService.java:142`.   
- **Attachments:** Sanitized request and response, relevant log excerpts, and monitoring screenshots.
- **References:** Payment and refund API documentation.

**Important API Bug Report Guidelines:**

Always include, when available:
- HTTP method and endpoint.
- Request headers.
- Request payload.
- Response status code and response body.
- Timestamp with timezone.
- `trace_id`, `request_id`, or correlation ID.
- Relevant service and build versions.
- Logs and monitoring references.

---
## 5. Mobile Application Bug Report (iOS / Android)

**Focus:** Reporting defects related to mobile devices, operating systems, permissions, network conditions, application lifecycle, and crashes.

### Example: Application Crashes When Opening the Photo Gallery with Limited Photo Access

- **ID:** `BUG-003`
- **Title:** `[iOS][Profile] Application crashes when opening the photo gallery with limited photo access`
- **Severity:** Critical
- **Priority:** High
- **Environment:**
    - Device: iPhone 15.    
    - OS: iOS `18.1`.    
    - Additional device: iPhone 12, iOS `17.6`.    
    - Application version: `4.9.0`.    
    - Build: `412`.    
    - Distribution: TestFlight.    
    - Network: Wi-Fi.    
    - User state: Authenticated.    
- **Preconditions:**
    - The application is installed.    
    - The user is authenticated.    
    - Photo library permission is set to `Limited Access`.    
    - Zero or one photo is selected in the system permission settings.    
- **Steps to Reproduce:**
    1. Navigate to `Profile → Edit Profile → Change Avatar`.    
    2. Select `Choose from Gallery`.    
- **Actual Result (AR):**
    - The application immediately crashes.    
    - The system photo picker does not appear.    
    - The user is returned to the device home screen.    
- **Expected Result (ER):**
    - The system photo picker opens successfully, allowing the user to select an available photo.    
    - Alternatively, the application displays an appropriate prompt explaining how to grant additional photo access, if required by the implementation.    
    - The application does not crash.    
- **Reproducibility:** 5/5 attempts on both tested devices.
- **Attachments / Diagnostics:**
    - Screen recording: `ios_avatar_crash.mp4`.    
    - Crash log: `App-2026-12-14.ips`.    
    - Firebase Crashlytics event link.   
    - Device and OS information.    
- **References:** Profile and avatar upload requirements.

**Additional Mobile Diagnostics:**

Depending on the platform, useful diagnostic information includes:

|Platform|Useful Diagnostics|
|---|---|
|Android|Logcat logs, Android bug reports, crash reports, ANR traces|
|iOS|`.ips` crash logs, Xcode device logs, MetricKit diagnostics|
|Both|Firebase Crashlytics reports, screen recordings, network logs|

**Comment:** Always specify the exact permission state. `Limited Access`, `Denied`, and `Full Access` are different permission states and should be tested separately when relevant.

---

## 6. Production / Regression Bug Report (Hotfix)

**Focus:** Reporting critical production issues, identifying regressions, documenting business impact, and providing information needed for urgent investigation and hotfix delivery.

### Example: SMS Verification Codes Are Not Delivered After a New Release

- **ID:** `BUG-004`
- **Title:** `[PROD][Regression][Authentication] SMS verification codes are not delivered after release v3.22.0`
- **Severity:** Blocker
- **Priority:** Highest / P0
- **Environment:**
    - Environment: Production.    
    - Current version: `v3.22.0`.    
    - Last known working version: `v3.21.4`.    
    - Affected functionality: Phone number authentication.    
    - Affected platform: Application login.    
    - First observed: `2026-12-14 05:30 UTC`.    
- **Business Impact:**
    - New users and logged-out users cannot authenticate using their phone numbers.    
    - Approximately `35%` of login attempts are affected, based on the available monitoring data.    
    - Email authentication continues to work.   
    - The issue prevents affected users from accessing the application.    
- **Regression Information:**
    - The issue appeared after deployment of release `v3.22.0`.    
    - The same functionality worked correctly in `v3.21.4`.    
- **Preconditions:**
    - The production application is available.    
    - The user is logged out.    
    - The user has access to a valid phone number.    
- **Steps to Reproduce:**
    1. Open the production login page `/login`.    
    2. Enter a valid phone number.    
    3. Click `Get Verification Code`.    
    4. Wait for the SMS message.    
    5. Repeat the test using different mobile operators, if authorized and available.    
- **Actual Result (AR):**
    - The countdown timer starts.    
    - The `POST /auth/otp` request returns `200 OK`.    
    - No SMS verification code is delivered to the phone.    
    - The issue is reproduced with three different mobile operators.    
- **Expected Result (ER):**
    - An SMS containing a four-digit verification code is sent to the specified phone number.    
    - The message is delivered within the expected delivery time of 5–15 seconds.    
    - The user can enter the code and successfully authenticate.    
- **Reproducibility:** 3/3 attempts across three mobile operators.
- **Diagnostics:**
    - SMS provider monitoring shows no outgoing requests from the `sms-worker` gateway after `05:30 UTC`.    
    - Relevant application and gateway logs should be attached.    
    - Deployment timestamp and release information should be included.    
- **Workaround:**
    - Email authentication remains available.    
- **Attachments / References:**
    - Production monitoring dashboard.    
    - SMS provider logs.    
    - Deployment record for `v3.22.0`.    
    - Authentication regression test cases.    

**Important Production Bug Report Guidelines:**

For production issues, always document:
- Number or percentage of affected users, if known.
- Affected business functionality.
- First observed time and timezone.
- Last known working version.
- Release or configuration change after which the issue appeared.
- Available workaround.
- Monitoring and logging evidence.
- Whether the issue is ongoing or intermittent.

---
## 7. Additional Recommendations for Writing Bug Reports

### 7.1. Write Clear and Informative Titles

A good title should answer three questions:
1. Where does the issue occur?
2. What action or condition triggers it?
3. What is the incorrect behavior?

**Poor example:**
`Checkout button doesn't work`

**Good example:**
`[Cart] Checkout button remains disabled after removing an unavailable product`

**A useful title format is:**
`[Component][Platform][Feature] Brief description of the incorrect behavior`

### 7.2. Steps to Reproduce Must Be Precise

**Poor example:**
1. Open the application.
2. Try to make a payment.
3. An error appears.

**Good example:**
1. Log in using a valid test account.
2. Add Product A to the shopping cart.
3. Open the cart page.
4. Select a payment method.
5. Click `Pay`.
6. Observe the response.

Each step should describe one clear action.

### 7.3. Actual Result and Expected Result Must Be Different

**Actual Result (AR)** describes what happened during testing.

**Expected Result (ER)** describes what should happen according to the requirements, specifications, or accepted business behavior.

Do not repeat the same text in both fields.

### 7.4. Include Reproducibility

Reproducibility helps developers understand whether the issue is consistent or intermittent.
Examples:

|Reproducibility|Description|
|---|---|
|5/5 attempts|Reproduced in every attempt|
|3/10 attempts|Intermittent issue|
|1/10 attempts|Rarely reproduced|
|Once|Observed once; further reproduction is required|
|Not reproducible|The issue could not be reproduced during investigation|

When possible, specify the exact number of attempts and the conditions under which the issue occurs.

### 7.5. Attach Relevant Evidence

Depending on the defect type, useful evidence may include:
- Screenshots.
- Screen recordings.
- Browser Console logs.
- Network requests and responses.
- HAR files.
- API request and response payloads.
- Server logs.
- Crash reports.
- Device logs.
- Database query results, when access is authorized.
- Monitoring dashboard links.
- Trace IDs and correlation IDs.

Evidence should help reproduce or investigate the issue rather than simply duplicate the report.

### 7.6. Avoid Sensitive Information

Never include the following in bug reports unless an approved secure process explicitly requires it:
- Passwords.
- Authentication tokens.
- API keys.
- Full payment card details.
- CVV codes.
- Unnecessary personal information.
- Production user credentials.

Use test accounts and sanitized data whenever possible.

### 7.7. Describe Business Impact

For significant defects, explain how the issue affects users or business operations.

For example:
- Users cannot complete purchases.
- Payments are processed twice.
- Users cannot access their accounts.
- Personal data may be exposed.
- A key business process is unavailable.

This information helps the team assign an appropriate priority.

### 7.8. Include a Workaround When Available

A workaround is an alternative way to complete an operation while the defect remains unresolved.

Examples:
- Refresh the page.
- Use another payment method.
- Authenticate using email instead of a phone number.
- Use a supported browser.

A workaround does not mean the defect is fixed.

---

## 8. Bug Report Quality Checklist

Before submitting a bug report, verify that:
- The title clearly describes the issue.
- The affected component or feature is specified.
- The environment and application version are provided.
- Severity and Priority are assigned.
- Preconditions are described.
- Test data is specified without exposing sensitive information.
- Steps to reproduce are clear and sequential.
- Actual Result describes the observed behavior.
- Expected Result describes the correct behavior.
- Reproducibility is specified, if known.
- Business or user impact is described when relevant.
- Relevant screenshots, recordings, or logs are attached.
- API defects include request and response details when applicable.
- Mobile defects include device and OS information when applicable.
- Production defects include release and impact information when applicable.
- A workaround is documented, if available.
- Related requirements or test cases are referenced, if available.
- No passwords, tokens, or other secrets are exposed.
