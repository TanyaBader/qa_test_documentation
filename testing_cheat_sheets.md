Read in Russian: [testing_cheat_sheets.ru.md](testing_cheat_sheets.ru.md)

# QA Testing Cheat Sheets

A practical reference guide covering software testing types, techniques, and common testing scenarios.

## Table of Contents

1. [Functional Testing](#1-functional-testing)
2. [Security Testing](#2-security-testing)
3. [UI Testing](#3-ui-testing)
4. [API Testing](#4-api-testing)
5. [Integration Testing](#5-integration-testing)
6. [Performance Testing](#6-performance-testing)
7. [Localization Testing](#7-localization-testing)
8. [Smoke Testing](#8-smoke-testing)
9. [Regression Testing](#9-regression-testing)
10. [Retesting (Confirmation Testing)](#10-retesting-confirmation-testing)
11. [Mobile Testing](#11-mobile-testing)
12. [Cross-Browser Testing](#12-cross-browser-testing)
13. [Compatibility Testing](#13-compatibility-testing)
14. [Exploratory Testing](#14-exploratory-testing)
15. [Database Testing](#15-database-testing)
16. [Reliability and Recovery Testing](#16-reliability-and-recovery-testing)
17. [Usability Testing](#17-usability-testing)
18. [Accessibility Testing](#18-accessibility-testing)
19. [Installation and Upgrade Testing](#19-installation-and-upgrade-testing)
20. [End-to-End (E2E) Testing](#20-end-to-end-e2e-testing)
21. [Acceptance Testing (UAT)](#21-acceptance-testing-uat)
22. [Test Design Techniques](#22-test-design-techniques)

---

## 1. Functional Testing

**Purpose:** Verify that the application behaves according to functional requirements and business rules.

- **Positive Testing:** Verify that valid inputs and expected user actions produce correct results (`happy path`).
- **Negative Testing:** Enter invalid, unexpected, or missing data and verify that the application handles it correctly.
- **Boundary Value Analysis:** Test minimum and maximum values, values immediately below and above boundaries.
- **Input Validation:** Check empty fields, maximum string length, zero, negative numbers, special characters, emojis, leading/trailing spaces.
- **State Transitions:** Test repeated submissions, double-clicks, browser Back button, page refresh during an operation, and action cancellation.
- **Business Logic:** Verify calculations, discounts, permissions, restrictions, and business rules.
- **Data Persistence:** Verify that changes are saved in the database and remain correct after refreshing or reopening the application.
- **Sorting and Filtering:** Check ascending/descending order, multiple filters, empty results, and combinations of filters.
- **Error Handling:** Verify that errors are handled gracefully and users receive meaningful messages.

## 2. Security Testing

**Purpose:** Identify vulnerabilities, unauthorized access, data leaks, and attempts to bypass business logic.

- **Authentication:** Test login, password policies, brute-force protection, account lockout, password recovery, and multi-factor authentication.
- **Authorization:** Verify that users can access only resources and actions permitted by their roles.
- **IDOR / BOLA:** Change resource identifiers in URLs or API requests to check whether users can access other users' data.
- **Session Management:** Check token expiration, logout, session invalidation, simultaneous sessions, and session timeout.
- **Injection Attacks:** Test SQL injection and other injection vulnerabilities using safe test payloads.
- **Cross-Site Scripting (XSS):** Check whether user input is properly escaped and cannot execute unintended scripts.
- **CSRF:** Verify protection against unauthorized actions performed through an authenticated user's browser.
- **SSRF:** Check whether server-side requests can be manipulated to access unauthorized internal resources.
- **Data Protection:** Verify HTTPS, secure cookie attributes, password hashing, and the absence of secrets or sensitive data in logs and URLs.
- **Business Logic Security:** Try negative prices, duplicate coupon usage, unauthorized discounts, and client-side price manipulation.
- **Security Headers:** Check relevant HTTP security headers, including Content-Security-Policy and Strict-Transport-Security.
- **OWASP Top 10:** Use the OWASP Top 10 as a reference for common web application security risks.

## 3. UI Testing

**Purpose:** Verify that interface elements are displayed correctly and behave according to design and requirements.

- **Layout and Alignment:** Check element positioning, spacing, alignment, and consistency.
- **Responsive Layout:** Test mobile (320–375px), tablet (768–1024px), and desktop (1440px+) screen sizes.
- **Text Overflow:** Test long names, headings, translations, and large text values.
- **Interactive States:** Check `hover`, `focus`, `active`, `disabled`, and selected states.
- **Loading States:** Verify spinners, skeleton screens, progress indicators, and loading messages.
- **Forms:** Check placeholders, labels, validation messages, required fields, and error highlighting.
- **Navigation:** Verify links, buttons, menus, breadcrumbs, and navigation between pages.
- **Modal Windows:** Check opening, closing, keyboard interaction, focus handling, and background interaction.
- **Visual Consistency:** Compare the interface with approved designs and verify consistent typography, colors, and icons.
- **Error Messages:** Ensure that messages are clear, understandable, and displayed in the correct location.

## 4. API Testing

**Purpose:** Verify API endpoints, HTTP methods, response codes, data structures, and error handling without relying on the user interface.

- **HTTP Methods:** Check correct behavior of `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`.
- **HTTP Status Codes:** Verify appropriate responses such as `200`, `201`, `202`, `204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, and `500`.
- **Request Validation:** Test missing parameters, invalid data types, empty values, malformed JSON, and unsupported `Content-Type`.
- **Response Validation:** Check response body, JSON structure, field types, required properties, and expected values.
- **Authentication and Authorization:** Test missing, invalid, and expired tokens, as well as insufficient permissions.
- **Headers:** Verify `Content-Type`, `Accept`, `Authorization`, and other required headers.
- **Pagination:** Test `limit`, `offset`, and cursor-based pagination, including empty pages and out-of-range values.
- **Filtering and Sorting:** Verify query parameters and combinations of filters.
- **Idempotency:** Check repeated requests, especially `PUT` and `DELETE`; verify that operations requiring duplicate protection use appropriate idempotency mechanisms.
- **Error Handling:** Verify meaningful error responses and correct status codes when dependencies fail.
- **Rate Limiting:** Check API behavior when request limits are exceeded.
- **API Versioning:** Verify compatibility between supported API versions.

## 5. Integration Testing

**Purpose:** Verify that different application components, services, and external systems interact correctly.

- **Service Communication:** Check data exchange between internal services and external APIs.
- **Data Consistency:** Verify that information transferred between components remains correct.
- **Authentication Between Services:** Check service credentials, tokens, and access permissions.
- **Error Propagation:** Verify how one component handles errors returned by another.
- **Timeout Handling:** Check behavior when an external service responds slowly or does not respond.
- **Retries:** Verify retry mechanisms and ensure that repeated operations do not create duplicate records.
- **Message Queues:** Check message delivery, processing, acknowledgment, and duplicate handling.
- **Webhooks:** Verify event delivery, payload structure, signatures, and retry behavior.
- **Third-Party Integrations:** Test payment gateways, email services, identity providers, and other external dependencies.

## 6. Performance Testing

**Purpose:** Evaluate application speed, responsiveness, scalability, and stability under different workloads.

- **Response Time:** Measure how long requests take to complete.
- **Latency:** Measure network and service response delays.
- **Percentiles:** Analyze `p50`, `p95`, and `p99` response times.
- **Throughput:** Measure the number of requests or transactions processed per second.
- **Load Testing:** Check system behavior under expected and peak workloads.
- **Stress Testing:** Increase workload beyond expected limits to identify system breaking points.
- **Spike Testing:** Verify system behavior during sudden increases or decreases in load.
- **Soak Testing:** Run sustained workloads over an extended period to identify resource leaks and degradation.
- **Resource Monitoring:** Track CPU, RAM, database connections, disk usage, and network activity.
- **Database Performance:** Check slow queries, missing indexes, locking, and N+1 query problems.
- **Scalability:** Verify whether the system can handle increasing workloads by adding resources.

## 7. Localization Testing

**Purpose:** Verify that the application works correctly for different languages, regions, currencies, and time zones.

- **Translations:** Check that all interface elements are translated and there are no untranslated keys or missing strings.
- **Character Encoding:** Verify UTF-8 support and the correct display of special characters.
- **Date Formats:** Check regional formats such as `DD.MM.YYYY` and `MM/DD/YYYY`.
- **Time Formats:** Verify 12-hour and 24-hour formats.
- **Number Formats:** Check decimal and thousands separators.
- **Currency:** Verify currency symbols, placement, precision, and conversion rules where applicable.
- **Time Zones:** Test events across different time zones and daylight saving time transitions.
- **Text Expansion:** Check whether longer translations break layouts or overlap interface elements.
- **Right-to-Left Languages:** Verify Arabic and Hebrew layouts, text direction, and element alignment.
- **Regional Rules:** Check locale-specific addresses, phone numbers, postal codes, and units of measurement.

## 8. Smoke Testing

**Purpose:** Perform a quick set of critical checks to determine whether a new build is stable enough for further testing.

- **Application Startup:** Verify that the application launches without crashes or blank screens.
- **Authentication:** Check login, logout, and other critical authentication flows.
- **Core Business Flow:** Verify the main user journey from beginning to end.
- **Navigation:** Check that critical pages and sections open correctly.
- **Data Operations:** Verify that essential data can be created, viewed, and updated.
- **Integrations:** Check availability of critical external services.
- **Payment Processing:** Verify the basic payment flow in a test environment, if applicable.
- **Logs and Console:** Check for critical exceptions and startup errors.

If a critical smoke test fails, the build should be reported as unstable and further testing may be blocked.

## 9. Regression Testing

**Purpose:** Verify that recent changes, new features, or bug fixes have not broken previously working functionality.

- **Direct Impact Areas:** Test screens, API endpoints, and components modified in the current release.
- **Related Modules:** Check components that use the same database tables, shared UI elements, cache, or authentication mechanisms.
- **Existing Data:** Verify that old accounts, saved settings, drafts, and unfinished transactions remain valid.
- **Permissions:** Ensure that existing access restrictions have not changed unexpectedly.
- **Historical Defects:** Retest scenarios related to previously discovered production bugs.
- **Background Processes:** Verify scheduled jobs, notifications, exports, and webhooks.
- **Integration Points:** Check that existing integrations still work after changes.
- **Critical User Journeys:** Run essential end-to-end scenarios to identify unexpected side effects.

## 10. Retesting (Confirmation Testing)

**Purpose:** Verify that a previously reported defect has been fixed.

- **Original Reproduction Steps:** Repeat the exact steps that previously caused the defect.
- **Expected Result:** Verify that actual behavior now matches the expected result.
- **Original Environment:** Reproduce the test in the same environment and configuration when possible.
- **Related Conditions:** Check relevant variations of the original scenario.
- **Defect Status:** Update the bug report according to the test result.
- **Failed Fix:** Reopen the defect if the issue still exists.

**Difference between Retesting and Regression Testing:**

- Retesting verifies that a specific defect has been fixed.
- Regression Testing checks whether existing functionality has been affected by changes.

## 11. Mobile Testing (iOS and Android)

**Purpose:** Verify application behavior across mobile devices, operating systems, network conditions, and device-specific features.

- **Interruptions:** Test incoming calls, SMS, notifications, alarms, and switching between foreground and background.
- **Network Conditions:** Switch between Wi-Fi and mobile data, enable airplane mode, and simulate slow or unstable connections.
- **Permissions:** Test camera, location, microphone, contacts, and notification permissions, including denial and later changes in system settings.
- **Application Lifecycle:** Check behavior after force closing, system termination, backgrounding, and reopening.
- **Memory Management:** Verify application stability under limited memory conditions.
- **Installation and Updates:** Test fresh installation, application updates, and reinstallations.
- **Screen Orientation:** Check portrait and landscape modes.
- **Device Features:** Verify notch handling, Dynamic Island, system navigation, and hardware buttons.
- **Push Notifications:** Check delivery, display, and navigation after tapping a notification.
- **Deep Links:** Test links in authenticated and unauthenticated states.
- **Offline Mode:** Verify available functionality when the device has no internet connection.
- **Battery Usage:** Check for excessive battery consumption during normal operation.

## 12. Cross-Browser Testing

**Purpose:** Verify that a web application works correctly in different browsers and browser versions.

- **Browser Engines:** Test Blink (Chrome, Edge), WebKit (Safari), and Gecko (Firefox).
- **CSS Compatibility:** Check Flexbox, Grid, `position: sticky`, shadows, fonts, SVGs, and custom scrollbars.
- **JavaScript Compatibility:** Verify date handling, event behavior, and supported browser APIs.
- **Forms:** Check autofill, validation, input types, and keyboard behavior.
- **Cookies:** Verify cookie behavior, including `SameSite` attributes.
- **Storage:** Check localStorage, sessionStorage, and browser storage restrictions.
- **Media:** Test video, audio, image loading, and file downloads.
- **Clipboard:** Check copy/paste functionality and browser permissions.
- **Browser Security Policies:** Verify that tracking protection and third-party cookie restrictions do not break critical functionality.
- **Responsive Behavior:** Check layout consistency across supported browsers and screen sizes.

## 13. Compatibility Testing

**Purpose:** Verify that an application works correctly across supported hardware, software, platforms, and configurations.

- **Operating Systems:** Check supported Windows, Linux, macOS, Android, and iOS versions.
- **Devices:** Test different screen sizes, resolutions, and hardware capabilities.
- **Browsers:** Verify compatibility with supported browser versions.
- **Hardware:** Check behavior with different processors, memory capacities, and peripheral devices where relevant.
- **File Formats:** Verify importing, exporting, uploading, and downloading supported file formats.
- **Backward Compatibility:** Check whether new versions work with older supported clients, APIs, and existing data.
- **Forward Compatibility:** Verify behavior with newer supported environments when required.
- **Configuration Compatibility:** Test different application settings and environment configurations.

## 14. Exploratory Testing

**Purpose:** Explore application behavior without relying entirely on predefined test cases. The tester learns the system, designs tests, and executes them simultaneously.

- **Feature Exploration:** Investigate unfamiliar modules and discover hidden functionality.
- **Hypothesis-Based Testing:** Form assumptions about potential defects and test them.
- **Session-Based Testing:** Perform time-boxed testing sessions with a specific objective.
- **Error Guessing:** Use experience and knowledge of common defects to identify potential problems.
- **Unexpected Sequences:** Test unusual combinations of actions, repeated operations, cancellations, and state changes.
- **Boundary Exploration:** Try unusual values, unexpected input combinations, and edge cases.
- **User Behavior:** Explore scenarios that real users might perform unintentionally.
- **Session Documentation:** Record tested areas, discovered defects, observations, and remaining risks.

## 15. Database Testing

**Purpose:** Verify data integrity, correctness, consistency, and reliability at the database level.

- **CRUD Operations:** Check Create, Read, Update, and Delete operations.
- **Data Integrity:** Verify primary keys, foreign keys, `NOT NULL`, `UNIQUE`, and `CHECK` constraints.
- **Relationships:** Check relationships between tables and the correctness of `JOIN` operations.
- **Data Consistency:** Verify that database values match API responses and application data.
- **Transactions:** Test `COMMIT`, `ROLLBACK`, and transaction atomicity.
- **Concurrent Access:** Check simultaneous updates by multiple users.
- **Data Validation:** Verify data types, allowed values, precision, and field constraints.
- **Stored Procedures and Triggers:** Check correct execution when applicable.
- **Database Migration:** Verify schema updates and data preservation during migrations.
- **Performance:** Identify slow queries, missing indexes, and inefficient database operations.
- **Data Deletion:** Verify cascading deletes and related data handling.

## 16. Reliability and Recovery Testing

**Purpose:** Verify that an application remains stable during failures and can recover without unacceptable data loss.

- **Crash Recovery:** Check application behavior after unexpected termination.
- **Network Recovery:** Verify recovery after temporary network disconnections.
- **Database Failure:** Check application behavior when the database becomes unavailable.
- **External Service Failure:** Verify graceful handling of unavailable dependencies.
- **Data Integrity:** Ensure that confirmed transactions are not lost or corrupted.
- **Duplicate Prevention:** Check that retrying failed operations does not create duplicate orders, payments, or records.
- **Backup and Restore:** Verify that backups can be created and restored successfully.
- **Failover:** Check whether the system switches to backup components when primary components fail.
- **Long-Term Stability:** Verify that the application does not gradually degrade during extended operation.

## 17. Usability Testing

**Purpose:** Evaluate how easy, intuitive, and efficient an application is for users.

- **Learnability:** Check whether new users can understand how to use the application.
- **Navigation:** Verify that users can find important functions without unnecessary effort.
- **Task Completion:** Check whether typical user tasks can be completed efficiently.
- **Feedback:** Ensure that the application clearly communicates successful actions, errors, and current states.
- **Error Prevention:** Verify warnings and confirmations before destructive or irreversible operations.
- **Consistency:** Check whether similar elements behave consistently throughout the application.
- **User Expectations:** Verify that interface behavior matches common user expectations.
- **User Satisfaction:** Collect feedback about difficulties and confusing workflows.

## 18. Accessibility Testing

**Purpose:** Verify that the application can be used by people with different abilities and assistive technologies.

- **Keyboard Navigation:** Check that all interactive elements can be accessed using the keyboard.
- **Focus Management:** Verify visible focus indicators and logical focus order.
- **Screen Readers:** Check compatibility with assistive technologies such as NVDA, VoiceOver, and TalkBack.
- **Semantic HTML:** Verify correct use of headings, labels, buttons, landmarks, and other semantic elements.
- **Alternative Text:** Check meaningful `alt` text for informative images.
- **Color Contrast:** Verify sufficient contrast between text and background.
- **Forms:** Ensure that inputs have accessible labels and understandable error messages.
- **Dynamic Content:** Check whether updates and validation messages are announced to assistive technologies.
- **Zoom and Text Scaling:** Verify usability at increased zoom levels and larger font sizes.
- **WCAG:** Use the Web Content Accessibility Guidelines as a reference for accessibility requirements.

## 19. Installation and Upgrade Testing

**Purpose:** Verify that software can be installed, updated, configured, and removed correctly.

- **Fresh Installation:** Check a clean installation on a supported environment.
- **Upgrade:** Verify updating from previous supported versions.
- **Insufficient Resources:** Test installation when disk space or memory is limited.
- **Interrupted Installation:** Check behavior when installation is interrupted.
- **Configuration:** Verify environment variables, configuration files, and default settings.
- **Data Preservation:** Ensure that user data and settings remain intact after an upgrade.
- **Rollback:** Verify recovery after an unsuccessful update, when supported.
- **Uninstallation:** Check complete and correct application removal.
- **Reinstallation:** Verify that reinstalling does not cause unexpected conflicts or data loss.

## 20. End-to-End (E2E) Testing

**Purpose:** Verify complete user workflows across all relevant application components and integrations.

- **Full User Journeys:** Test scenarios from the initial action to the final expected result.
- **Cross-Component Interaction:** Verify communication between UI, API, database, and external services.
- **Business Workflows:** Check complete processes such as registration, ordering, payment, and cancellation.
- **Data Consistency:** Verify that information remains correct throughout the workflow.
- **Authentication:** Test workflows with different user roles and access permissions.
- **Failure Scenarios:** Check behavior when an operation fails in the middle of a workflow.
- **State Persistence:** Verify that completed operations remain saved after reopening the application.

## 21. Acceptance Testing (UAT)

**Purpose:** Verify that the application meets business requirements and is suitable for real users.

- **Business Requirements:** Check whether implemented functionality meets agreed requirements.
- **User Scenarios:** Execute realistic scenarios based on actual business processes.
- **Acceptance Criteria:** Verify that each feature satisfies its defined acceptance criteria.
- **Business Rules:** Check calculations, restrictions, permissions, and expected workflows.
- **Stakeholder Validation:** Collect feedback from business representatives and end users.
- **Critical Defects:** Identify issues that prevent the product from being accepted.
- **Release Readiness:** Verify that the product is ready for its intended business use.

---

## 22. Test Design Techniques

**Purpose:** Apply systematic techniques to design effective test cases, reduce redundant checks, and improve test coverage.

### 22.1 Equivalence Partitioning

Divide input data into groups (equivalence classes) expected to produce similar behavior.

**Example:** An age field accepts values from 18 to 65.
- Invalid class: less than 18.
- Valid class: 18-65.
- Invalid class: greater than 65.

Test representative values from each class.

### 22.2 Boundary Value Analysis

Test values at and around the boundaries of allowed ranges.

**Example:** An age field accepts values from 18 to 65.
Test values:
- 17 - below minimum.
- 18 - minimum allowed.
- 19 - just above minimum.
- 64 - just below maximum.
- 65 - maximum allowed.
- 66 - above maximum.

### 22.3 Decision Table Testing

Use a table to test combinations of conditions and their expected outcomes.

**Example:** A user receives a discount if they are a premium member and their order exceeds a specified amount.
Check combinations of:
- Membership status.
- Order amount.
- Discount eligibility.

### 22.4 State Transition Testing

Verify system behavior when moving between different states.

**Example:** Order statuses:
`Created → Paid → Shipped → Delivered`
Check:
- Valid transitions.
- Invalid transitions.
- Repeated transitions.
- Transitions from unexpected states.
- Actions that are unavailable in certain states.

### 22.5 Pairwise Testing

Select test cases that cover every possible pair of parameter values at least once.

Useful when testing multiple parameters with many possible combinations.

**Example:** Test combinations of:
- Browser.
- Operating system.
- Language.
- User role.

Pairwise testing reduces the number of test cases while maintaining useful combination coverage. It does not guarantee detection of defects that require three or more specific conditions simultaneously.

### 22.6 Error Guessing

Use experience, domain knowledge, and common defect patterns to predict potential problems.

**Examples:**
- Empty input.
- Very long strings.
- Special characters.
- Repeated button clicks.
- Invalid dates.
- Negative values.
- Expired sessions.
- Unexpected navigation.

### 22.7 Cause-Effect Graphing

Identify relationships between input conditions (causes) and application outcomes (effects).

Use the resulting logical relationships to design test cases covering different combinations of conditions.

### 22.8 Use Case Testing

Derive test scenarios from user interactions and business workflows.

**Example:** User registration:
1. Open the registration page.
2. Enter valid information.
3. Submit the form.
4. Verify successful account creation.
5. Log in using the new credentials.

Also test alternative and exception flows.

---

## Additional Notes

### Important distinctions

|Concepts|Difference|
|---|---|
|Smoke vs. Sanity Testing|Smoke checks critical functionality of a build; Sanity focuses on a narrow area after a small change or fix.|
|Retesting vs. Regression Testing|Retesting confirms a specific fix; Regression checks whether existing functionality still works.|
|Functional vs. Non-Functional Testing|Functional checks what the system does; Non-Functional checks how well it works.|
|Verification vs. Validation|Verification checks whether the product meets specified requirements; Validation checks whether it meets user needs.|
|API vs. Integration Testing|API Testing checks API behavior and contracts; Integration Testing checks interactions between components.|
|UI vs. Usability Testing|UI Testing checks interface implementation; Usability Testing evaluates ease of use.|
|Load vs. Stress Testing|Load checks expected workloads; Stress checks behavior beyond expected limits.|

### Testing Classification

Testing can be classified using several independent criteria:

- **By test level:** Unit, Integration, System, Acceptance.
- **By test type:** Functional, Non-Functional.
- **By execution method:** Manual, Automated.
- **By knowledge of internal implementation:** Black Box, White Box, Grey Box.
- **By testing objective:** Smoke, Sanity, Regression, Retesting, Exploratory.

These classifications overlap. For example, regression testing can be both manual and automated, functional and non-functional testing can be performed at different test levels.
