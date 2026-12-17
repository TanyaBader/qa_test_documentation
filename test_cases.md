Read in Russian: [test_cases.ru.md](test_cases.ru.md)

# Test Case Templates

## Table of Contents

1. [Universal Test Case Structure](#1-universal-test-case-structure)
2. [Functional Test Case (Functional Testing)](#2-functional-test-case-functional-testing)
3. [Security Test Case (Security Testing / IDOR)](#3-security-test-case-security-testing--idor)
4. [API Test Case (API Testing / Idempotency)](#4-api-test-case-api-testing--idempotency)
5. [Mobile Test Case (Mobile Testing / Lifecycle)](#5-mobile-test-case-mobile-testing--lifecycle)
6. [Performance Test Case (Performance Testing)](#6-performance-test-case-performance-testing)
7. [General Recommendations for Writing Test Cases](#7-general-recommendations-for-writing-test-cases)
8. [Test Case Quality Checklist](#8-test-case-quality-checklist)

## 1. Universal Test Case Structure

A test case should allow another tester to reproduce the test without requiring additional explanations.

### Recommended Fields

|Field|Description|
|---|---|
|**ID**|Unique test case identifier|
|**Title**|Briefly describes the behavior being tested|
|**Test Type**|Functional, Security, API, Mobile, Performance, etc.|
|**Priority**|Defines the execution priority of the test case|
|**Preconditions**|System state and data required before test execution|
|**Test Data**|Specific values used during testing|
|**Environment**|Application version, OS, browser, configuration, and other relevant conditions|
|**Steps**|Sequence of actions performed by the tester|
|**Expected Result**|The expected outcome of each step or scenario|
|**Postconditions**|Expected system state after test execution, if relevant|
|**Actual Result**|What actually happened during test execution|
|**Status**|Passed, Failed, Blocked, Not Run|
|**References**|Requirement ID, User Story, task, or documentation link|

---

## 2. Functional Test Case (Functional Testing)

**Focus:** Verifying business rules, calculation accuracy, and boundary value handling.

### TC-FUNC-042. Rejecting a Promo Code When the Order Amount Is Below the Minimum Threshold

- **Test Type:** Functional / Boundary Value Analysis
- **Priority:** High
- **Preconditions:**
    - The user is authenticated.
    - The shopping cart contains products.
    - The promo code `SALE10` is active.
    - The minimum order amount required to apply the promo code is `2,000 RUB`.
- **Test Data:**
    - Cart total: `1,999 RUB`.
    - Promo code: `SALE10`.
- **Steps:**
    1. Open the shopping cart.
    2. Enter the promo code `SALE10`.
    3. Click the "Apply" button.
- **Expected Result:**
    - The promo code is not applied.
    - No discount is granted.
    - The user receives a clear message stating that the minimum order amount is `2,000 RUB`.
    - The order total remains `1,999 RUB`.

### TC-FUNC-043. Applying a Promo Code When the Order Amount Meets the Minimum Threshold

- **Test Type:** Functional / Boundary Value Analysis
- **Priority:** High
- **Preconditions:**
    - The user is authenticated.
    - The promo code `SALE10` is active.
    - The minimum order amount required to apply the promo code is `2,000 RUB`.
- **Test Data:**
    - Cart total: `2,000 RUB`.
    - Promo code: `SALE10`.
    - Discount: `10%`.
- **Steps:**
    1. Open the shopping cart containing products worth `2,000 RUB`.
    2. Enter the promo code `SALE10`.
    3. Click the "Apply" button.
    4. Proceed to checkout.
- **Expected Result:**
    - The promo code is successfully applied.
    - The discount amount is `200 RUB`.
    - The final order total is `1,800 RUB` (assuming there are no additional fees).
    - The discount remains applied when proceeding to checkout.

### TC-FUNC-044. Applying a Promo Code When the Order Amount Exceeds the Minimum Threshold

- **Test Type:** Functional / Boundary Value Analysis
- **Priority:** Medium
- **Preconditions:**
    - The user is authenticated.
    - The promo code `SALE10` is active.
    - The minimum order amount is `2,000 RUB`.
- **Test Data:**
    - Cart total: `2,001 RUB`.
    - Promo code: `SALE10`.
- **Steps:**
    1. Open the shopping cart containing products worth `2,001 RUB`.
    2. Enter the promo code `SALE10`.
    3. Click the "Apply" button.
- **Expected Result:**
    - The promo code is successfully applied.
    - The discount is calculated according to the system's rounding rules.
    - The final order total is displayed correctly.

**Comment:** Three separate test cases provide better coverage of boundary values: below the threshold, at the threshold, and above the threshold. For more complex business rules, additional checks may include minimum and maximum discount amounts, promo code combinations, and rounding behavior.

---

## 3. Security Test Case (Security Testing / IDOR)

**Focus:** Verifying access control, protection of user data, and prevention of unauthorized access to other users' resources.

### TC-SEC-018. Preventing Access to Another User's Order by Its ID (IDOR)

- **Test Type:** Security / Authorization
- **Priority:** Critical
- **Preconditions:**
    - User A exists and owns an order.
    - User B exists and is a regular authenticated user.
    - User B does not have administrator privileges or access to User A's order.
    - User A's order has the ID `501`.
- **Test Data:**
    - User A: Order owner.
    - User B: Unauthorized user.
    - `order_id = 501`.
- **Environment:**
    - Test environment.
    - API endpoint: `/api/v1/orders/{order_id}`.
- **Steps:**
    1. Log in as User B.
    2. Obtain a valid authentication token for User B.
    3. Send a `GET /api/v1/orders/501` request using User B's token.
    4. Open `/orders/501` in the browser while authenticated as User B.
- **Expected Result:**
    - The API returns `403 Forbidden` or `404 Not Found`, according to the application's security policy.
    - The response does not contain the order owner's personal information, delivery address, order items, or payment information.
    - The UI displays an access-denied or not-found message.
    - No information about the other user's order is displayed.
    - User B cannot access the order.

**Additional Checks:**
- Verify access to another user's order through other available API methods.
- Verify attempts to modify or delete another user's order, if such operations are available.
- Verify that changing the order ID in the URL does not allow access to another user's data.
- Ensure that access-denied responses do not disclose sensitive information through error messages.

**Comment:** `403` and `404` should not be considered interchangeable without taking the project requirements into account. The expected status code must comply with the agreed API contract and security policy.

---

## 4. API Test Case (API Testing / Idempotency)

**Focus:** Verifying the HTTP method, endpoint, headers, request body, response status codes, response structure, and side effects.

### TC-API-109. Idempotent Payment Creation When Repeating a Request

- **Test Type:** API / Functional / Idempotency
- **Priority:** High
- **Preconditions:**
    - Order `ORD-900` exists.
    - The order status is `pending_payment`.
    - The order is eligible for payment.
    - The idempotency key `idem-777` has not been used before.
    - The payment service is available.
- **Test Data:**
    **HTTP Request:**
    ```
    POST /api/v1/payments
    Content-Type: application/json
    Authorization: Bearer <token>
    Idempotency-Key: idem-777
    ```
    **Request Body:**
    ```
    {
      "order_id": "ORD-900",
      "amount": 1500
    }
    ```
- **Steps:**
    1. Send a POST request to `/api/v1/payments` with the specified headers and request body.
    2. Save the returned `payment_id`.
    3. Send the identical POST request again using the same `Idempotency-Key`.
    4. Compare the responses from the first and second requests.
    5. Verify the number of payment records created for order `ORD-900` using an available method (for example, through the API or test database).
- **Expected Result:**
    - The first request successfully creates a payment and returns `201 Created`, according to the API contract.
    - The response contains a unique `payment_id`.
    - The second request does not create another payment.
    - The second response contains the same `payment_id` or returns the stored result of the first request, according to the API contract.
    - Only one payment record exists for this operation.
    - No duplicate charge occurs.

**Additional Idempotency Checks:**

|Scenario|Expected Result|
|---|---|
|Repeated request with the same key and the same request body|No duplicate payment is created|
|Repeated request with the same key but a different request body|The request is rejected according to the API contract|
|Simultaneous requests using the same key|No more than one payment is created|
|Repeated request after a network timeout|No duplicate charge occurs|
|New request with a different key|Processed as a separate operation, if allowed by business logic|

**Comment:** Verifying the number of database records is appropriate if the tester has access to the test database. Otherwise, the result can be checked through the API, transaction history, or payment service testing tools.

---

## 5. Mobile Test Case (Mobile Testing / Lifecycle)

**Focus:** Verifying the application lifecycle, interruption handling, network error handling, and state preservation.

### TC-MOB-031. Preserving Safely Storable Data When the App Is Minimized and Network Connectivity Is Lost

- **Test Type:** Mobile / Lifecycle / Network
- **Priority:** High
- **Preconditions:**
    - The application is installed on the test device.
    - The user is authenticated.
    - The user is on the checkout screen.
    - The delivery address and comment fields are partially filled in.
    - The order has not yet been created.
- **Test Data:**
    - Platform: iOS / Android.
    - Network: Wi-Fi or mobile data.
    - Delivery address: Test address.
    - Comment: `Deliver after 6 PM`.
- **Steps:**
    1. Open the checkout screen.
    2. Fill in the delivery address and comment fields.
    3. Minimize the application and leave it running in the background for 30 seconds.
    4. Return to the application.
    5. Verify that the entered data has been preserved.
    6. Enable Airplane Mode.
    7. Return to the application.
    8. Tap the order confirmation or payment button.
- **Expected Result:**
    - Safely storable fields are not cleared after returning to the application.
    - The application does not freeze or crash.
    - When there is no network connection, the user receives a clear error message.
    - The user is informed that the operation was not completed successfully.
    - After the failed request, the button becomes available for another attempt.
    - Retrying the operation does not create a duplicate order or trigger another charge.

**Additional Checks:**
- Incoming phone call or system notification.
- Screen locking and unlocking.
- Force-closing and relaunching the application.
- Switching between Wi-Fi and mobile data.
- Restoring network connectivity after an error.

**Important:** CVV and other sensitive payment data should not be treated as ordinary form fields that must be restored. Their handling must comply with security requirements and the payment solution's specifications.

**Comment:** Minimizing the application, receiving a phone call, losing network connectivity, and force-closing the application are different scenarios. For complete coverage, they should be documented as separate test cases.

---

## 6. Performance Test Case (Performance Testing)

**Focus:** Verifying system performance under a defined load profile, monitoring response times, error rates, and system stability.

### TC-PERF-014. Product Catalog Search Under Target and Peak Load

- **Test Type:** Performance / Load Testing / Spike Testing
- **Priority:** Medium
- **Preconditions:**
    - The test database contains `500,000` products.
    - Test data reflects a realistic distribution of product categories and attributes.
    - The test environment matches the agreed production environment configuration.
    - API, database, CPU, RAM, and network resource monitoring is enabled.
    - Target performance metrics have been defined.
- **Tested Endpoint:**
    ```
    GET /api/v1/catalog/search
    ```
- **Load Profile:**

| Parameter                   | Value      |
| --------------------------- | ---------- |
| Target load                 | 250 RPS    |
| Ramp-up time to target load | 3 minutes  |
| Target load duration        | 15 minutes |
| Peak load                   | 500 RPS    |
| Peak load duration          | 3 minutes  |
| Return to target load       | 250 RPS    |

- **Steps:**
    1. Start collecting API, database, CPU, and RAM metrics.
    2. Start the load test and gradually increase the load to `250 RPS` over 3 minutes.
    3. Maintain the load at `250 RPS` for 15 minutes.
    4. Increase the load to `500 RPS` for 3 minutes.
    5. Reduce the load back to `250 RPS`.
    6. Record response times, error rates, and resource consumption at each stage.
    7. Continue monitoring the system for the agreed recovery period after the load test ends.
- **Expected Result:**
    **Under the target load of 250 RPS:**
    - Response time `p95` is less than or equal to `300 ms`.
    - Response time `p99` is less than or equal to `700 ms`.
    - The percentage of `5xx` responses is below `0.1%`.
    - The system processes requests without critical errors or failures.
    **Under the peak load of 500 RPS:**
    - System behavior meets the agreed peak-load requirements.
    - No application crashes or uncontrolled resource exhaustion occur.
    - Acceptable error rates and response times are defined by project requirements.
    **After reducing the load:**
    - Response times return to target values within the defined recovery period.
    - CPU and RAM consumption return to their normal ranges.
    - No accumulation of idle or stuck database connections is observed.
    - No sustained increase in memory consumption indicating a potential memory leak is detected.

**Comment:** RPS values and response time thresholds should be justified by project requirements, expected user traffic, or previous measurements. Performance tests should be executed on an agreed test infrastructure, not on an arbitrarily selected configuration.

---

## 7. General Recommendations for Writing Test Cases

### 7.1. Priority and Severity Are Different Concepts

Priority and Severity should not be confused.

|Term|Meaning|Example|
|---|---|---|
|**Priority**|How urgently a test should be executed or an issue should be fixed|High, Medium, Low|
|**Severity**|How seriously a defect affects the system|Blocker, Critical, Major, Minor, Trivial|

Priority is commonly assigned to test cases or tasks, while Severity is assigned to defects.

### 7.2. One Test Case - One Main Check

If a test case covers several independent scenarios, it is better to split it into separate test cases.

For example, for a promo code:
- Order amount below the threshold.
- Order amount exactly at the threshold.
- Order amount above the threshold.

This makes test execution, result analysis, and defect reporting easier.

### 7.3. Expected Results Must Be Verifiable

Poor examples:
- The application works correctly.
- Data is displayed properly.
- The API returns a successful response.

Good examples:
- The API returns `200 OK`.
- The `status` field has the value `active`.
- The final order total is `1,800 RUB`.
- The response does not contain another user's personal data.

### 7.4. Test Data Must Be Specific

Whenever possible, specify:
- User and object IDs.
- Roles and access permissions.
- Field values.
- Valid and invalid input data.
- Boundary values.
- Object states before test execution.

### 7.5. Do Not Mix Different Testing Levels

For example:
- An API test verifies the API contract, response status, and data.
- A UI test verifies the display and user interaction with the interface.
- An integration test verifies interactions between multiple components.
- A performance test verifies system behavior under a defined load.

A single scenario may involve several testing levels, but it is important to understand exactly which component and behavior are being tested.

---

## 8. Test Case Quality Checklist

Before adding a test case to the test documentation, verify that:

- The test case has a unique ID.
- The title is concise and describes the purpose of the test.
- The test type is specified.
- The priority is specified.
- Preconditions are described in sufficient detail.
- Test data is specific and reproducible.
- Steps are listed in the correct order.
- Each step describes a clear action.
- Expected results are specific and verifiable.
- The test case does not contain unnecessary independent scenarios.
- Environment and application version are specified when relevant.
- Postconditions and related requirements are specified when relevant.
