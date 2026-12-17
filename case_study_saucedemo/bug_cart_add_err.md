🌐 [Читать на русском](bug_cart_add_err.ru.md)

| Field | Value |
| :--- | :--- |
| **ID** | `CART-ADD-ERR` |
| **Project** | Swag Labs (`saucedemo.com`) |
| **Module / Section** | Inventory / Cart |
| **Environment Type** | Web (Production) |
| **Author** | `@TanyaBader` |
| **Date Reported** | 2026-12-15 |
| **Status** | `New` |

### Summary / Title
`[Cart] Item is not added to cart and console throws Uncaught Error: Failed to add item to the cart`

### Severity / Priority
- **Severity:** `Major` / `High` (breaks adding items to the cart in the affected flow/account)
- **Priority:** `High`

### Environment
- **URL:** `https://www.saucedemo.com/inventory.html`
- **Test Account:** `error_user` (password: `secret_sauce`)
- **Browser:** Google Chrome (latest version, 64-bit)
- **OS:** Windows 11 / macOS

### Preconditions
The user is logged in and on the inventory page (`/inventory.html`) with an empty cart.

### Steps to Reproduce
1. Open *DevTools → Console*.
2. Click **Add to cart** on a product card.

### Expected Result (ER)
The item is added to the cart, the cart badge increments by `1`, the button switches to **Remove**, and no uncaught errors appear in the console.

### Actual Result (AR)
The item is not added to the cart (the cart badge does not update and the button state does not change). The console logs:
`index-_YRElQXA.js:573 Uncaught Error: Failed to add item to the cart.`
- **Reproducibility:** `Always (100%)` for the reproduced account/flow.

### Diagnostics & Notes
- **Stack Trace:** Thrown inside function `f` (`index-_YRElQXA.js:573:45811`) during the add-to-cart action.
- **Related Console Requests:** `POST` requests to `https://events.backtrace.io/api/summed-events/submit` and `unique-events/submit` return `401 (Unauthorized)` with placeholder `universe=UNIVERSE&token=TOKEN` parameters. These belong to error/event telemetry rather than cart logic itself, though the telemetry config is also worth checking.
- **Root Cause Hypothesis:** The add-to-cart handler throws an error before updating cart state and lacks proper error handling around the action.

### Attachments
- ![Console error Failed to add item to the cart](images/cart_add_error_console.png)
