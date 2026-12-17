# Case Study: Investigating `502 Bad Gateway` API Error & Network Logs on Checkout

🌐 [Читать на русском](README.ru.md)

Investigating a checkout failure across HTTP status codes, headers (`X-Request-Id`, `Content-Type`), response payloads, client console logs, and `cURL` reproduction, documented in bug report `BUG-102`.
## Incident Context

Clicking **Place Order** on the checkout screen displays *"Unable to complete order. Please try again later"*, and no order is created.
## Network & Client Log Findings

1. **DevTools → Network (`Fetch/XHR`):**
   - Request: `POST /api/v1/checkout/orders`
   - Request Headers:
     - `Content-Type: application/json`
     - `Authorization: Bearer <REDACTED_TOKEN>`
     - `Idempotency-Key: 9f4c2b1e-7a0d-4c8b-9e12-34567890abcd`
   - Response Status: `502 Bad Gateway` (elapsed time: ~`10.4s`)
   - Response Headers:
     - `Content-Type: application/json`
     - `X-Request-Id: req-884210-checkout`
   - Response Body:
```json
     {
       "error": "UPSTREAM_TIMEOUT",
       "message": "Payment/pricing upstream did not respond in time",
       "requestId": "req-884210-checkout"
     }
```
2. **DevTools → Console:**
   - No uncaught JavaScript exceptions; the UI handled the `502` response cleanly with an error banner, though the submit button was not locked during slow/failed requests.
3. **`cURL` Isolation Check:**
```bash
	curl -i -X POST "[https://example-shop.test/api/v1/checkout/orders
	(https://example-shop.test/api/v1/checkout/orders)" \
	-H "Content-Type: application/json" \
	-H "Authorization: Bearer <REDACTED_TOKEN>" \
	-H "Idempotency-Key: 9f4c2b1e-7a0d-4c8b-9e12-34567890abcd" \
	-d '{"cartId":"cart-551","deliveryMethod":"courier"}'
```
## QA Takeaways from Logs

- **Backend / Integration Finding:** An upstream service timed out, causing the gateway to return `502 Bad Gateway` with `X-Request-Id: req-884210-checkout` for backend log correlation.
- **Client UX Observation:** Disabling the submit button while a request is in flight prevents accidental duplicate clicks during slow network responses.
## Bug Report: `BUG-102`

| **Field**         | **Value**                                         |
| ----------------- | ------------------------------------------------- |
| **ID**            | `BUG-102`                                         |
| **Project**       | Online Store Web                                  |
| **Module / Area** | Cart & Checkout                                   |
| **Environment**   | Chrome 131 / Windows 11, Staging / Production API |
| **Author**        | TanyaBader                                        |
| **Date Found**    | `16.12.2026`                                      |
| **Status**        | Open                                              |

- **Summary:** `POST /api/v1/checkout/orders` returns `502 Bad Gateway` (`UPSTREAM_TIMEOUT`) during order placement.
- **Severity:** Critical
- **Priority:** High
- **Preconditions:**
    - User is authenticated;    
    - Cart contains at least one available item.    
- **Steps to Reproduce:**
    1. Open the cart with an item added.    
    2. Click **Place Order**.    
    3. Inspect the API response in **DevTools → Network** and the UI state.    
- **Expected Result:** `POST /api/v1/checkout/orders` returns `200`/`201`, creates the order, and navigates to the order confirmation screen.
- **Actual Result:** `POST /api/v1/checkout/orders` returns `502 Bad Gateway` (`UPSTREAM_TIMEOUT`, `X-Request-Id: req-884210-checkout`) after ~10 seconds; no order is created.
- **Reproducibility:** Intermittent under upstream load (reproducible via `cURL` and UI).
### Attachments & Network Artifacts

- **Request / Response:** `POST /api/v1/checkout/orders` → `502 Bad Gateway`, `requestId: req-884210-checkout`.
- **Reproduction Command:** Sanitized `cURL` command above with `<REDACTED_TOKEN>`.
