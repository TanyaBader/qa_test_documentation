# Practical QA Scenarios: Browser DevTools & Charles Proxy

🌐 [Читать на русском](devtools_charles_scenarios.ru.md)

Hands-on QA scenarios for inspecting HTTP traffic, headers, error payloads, and negative edge cases using **Browser DevTools** (Network, Console, Application) and **Charles Proxy** (Breakpoints, Map Local, Rewrite, Throttling).

## 1. Inspecting Requests, Headers & Payloads (DevTools Network)

### Scenario DT-01: Verify Auth Token & Headers on Mutating Requests
- **Goal:** Confirm that an authenticated action (`PATCH` / `DELETE` / form submit) sends required headers (`Content-Type`, `Accept`, `Authorization` or `Cookie`) and a valid token.
- **How to check:**
  1. Open **DevTools → Network**, filter by `Fetch/XHR`, and perform the action in the UI.
  2. Select the request and inspect **Headers** (*Request Headers* and *Response Headers*) and **Payload**.
- **What to look for:**
  - Missing `Authorization` / `Cookie` or stale token leading to `401 Unauthorized` or `403 Forbidden`.
  - Mismatched `Content-Type` (e.g., sending JSON without `application/json`).
  - Correlation / request IDs in response headers for backend log lookup.

### Scenario DT-02: Correlate UI Error Banner with API Response & Console
- **Goal:** Distinguish a frontend rendering bug from a backend validation or server error.
- **How to check:**
  1. Reproduce the failure in the UI while **Network** and **Console** tabs are open.
  2. Check the failing API request status (`400`, `404`, `422`, `500`, `502`, `503`) and **Response** JSON body.
  3. Check **Console** for uncaught JavaScript exceptions or JSON parse errors (`SyntaxError: Unexpected token ...`).
- **What to look for:**
  - API returns `200`/`201` with valid data, yet UI displays an error -> frontend bug.
  - API returns `500` without clear error structure or leaks stack traces -> backend defect.

## 2. Negative & Edge-Case Testing with Charles Proxy

### Scenario CH-01: Simulate `500` / `503` Server Error via Breakpoints or Map Local
- **Goal:** Verify how the client handles backend failures, retry behavior, and user-facing error messages.
- **How to check:**
  1. Enable Charles recording and set a **Breakpoint** on the target API endpoint (or use **Tools → Map Local** with a mock error JSON/status).
  2. Trigger the action in the app, intercept the response in Charles, edit the HTTP status code to `500` or `503` (and optionally adjust the response body), then click **Execute**.
- **Expected behavior:**
  - App shows a clear, non-technical error message and does not get stuck in an infinite spinner.
  - User input is preserved where appropriate instead of being wiped out.

### Scenario CH-02: Test Empty / Missing Fields & Boundary Values via Breakpoints / Rewrite
- **Goal:** Check client & server resilience when responses return empty arrays, `null`, unexpected types, or missing fields.
- **How to check:**
  1. Intercept the response in Charles using **Breakpoints**.
  2. Modify a key field (e.g., `items: []`, `totalPrice: null`, or remove an optional/required field) and forward the response.
- **Expected behavior:**
  - Empty lists show an empty-state message rather than crashing the screen.
  - Missing/null fields do not cause `TypeError` in the UI.

### Scenario CH-03: Modify Request Headers / Body & Test Slow Network (Throttling)
- **Goal:** Verify authorization enforcement, field validation bypass attempts, and loading states under slow connections.
- **How to check:**
  1. Use **Breakpoints** on the **Request** phase to alter a header (e.g., strip `Authorization` or change `Accept-Language`) or payload field before it reaches the server.
  2. Enable **Proxy → Throttle Setting** (e.g., 3G/high latency) to observe loading indicators, button double-click protection, and timeouts.
- **Expected behavior:**
  - Unauthorized or tampered requests are rejected cleanly (`401`/`403`/`400`/`422`).
  - Submit buttons are disabled or debounced while a request is in flight so duplicate records are not created.

## 3. Quick Bug Report Checklist for Network/Proxy Findings
- Exact URL, HTTP method, and timestamp (UTC).
- Sanitized **Request Headers** and **Request Payload**.
- HTTP status code, **Response Headers**, and sanitized **Response Body**.
- Whether reproduced in DevTools only, via Charles modification, or under throttling.
