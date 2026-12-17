# Test Cases - Swag Labs (SauceDemo)

🌐 [Читать на русском](test-cases.ru.md)

Detailed test cases covering critical end-to-end, negative, validation, calculation, and access-control scenarios for `https://www.saucedemo.com/`.

## Table of Contents
- [TC-01: End-to-End Purchase Flow (Happy Path)](#tc-01-end-to-end-purchase-flow-happy-path)
- [TC-02: Negative Login - Locked Out User](#tc-02-negative-login--locked-out-user)
- [TC-03: Checkout Form Validation - Empty Required Fields](#tc-03-checkout-form-validation--empty-required-fields)
- [TC-04: Order Total & Tax Calculation Accuracy](#tc-04-order-total--tax-calculation-accuracy)
- [TC-05: Route Protection - Unauthenticated Access to Inventory](#tc-05-route-protection--unauthenticated-access-to-inventory)

---

### TC-01: End-to-End Purchase Flow (Happy Path)
- **Priority:** `Critical`
- **Test Type:** Functional / E2E
- **Preconditions:**
  1. User `standard_user` is logged in (`/inventory.html`).
  2. The shopping cart is empty.
- **Steps:**
  1. Click **Add to cart** on `Sauce Labs Backpack` (`$29.99`).
  2. Click the shopping cart icon in the top-right corner (`/cart.html`).
  3. Verify the item name and price, then click **Checkout**.
  4. Enter `First Name = Ivan`, `Last Name = Petrov`, `Zip/Postal Code = 101000`, and click **Continue**.
  5. On the overview page (`/checkout-step-two.html`), click **Finish**.
- **Expected Result:**
  - The user reaches `/checkout-complete.html`.
  - The confirmation message `Thank you for your order!` is displayed.
  - The shopping cart badge counter disappears (cart is reset to 0 items).

---

### TC-02: Negative Login - Locked Out User
- **Priority:** `High`
- **Test Type:** Negative / Authentication
- **Preconditions:**
  1. User is on the login page (`https://www.saucedemo.com/`).
  2. No active session exists.
- **Steps:**
  1. Enter `Username = locked_out_user`.
  2. Enter `Password = secret_sauce`.
  3. Click **Login**.
- **Expected Result:**
  - Authentication is denied; the user remains on the login page (`/`).
  - An error banner appears with the exact message: `Epic sadface: Sorry, this user has been locked out.`
  - Both input fields highlight with an error indicator (`error_icon`).

---

### TC-03: Checkout Form Validation - Empty Required Fields
- **Priority:** `High`
- **Test Type:** Field Validation / Negative
- **Preconditions:**
  1. User `standard_user` is logged in with at least 1 item in the cart.
  2. User is on `/checkout-step-one.html`.
- **Steps:**
  1. Leave **First Name**, **Last Name**, and **Zip/Postal Code** empty and click **Continue**.
  2. Enter `First Name = Ivan`, leave **Last Name** and **Zip/Postal Code** empty, and click **Continue**.
  3. Enter `Last Name = Petrov`, leave **Zip/Postal Code** empty, and click **Continue**.
- **Expected Result:**
  - Step 1 displays: `Error: First Name is required`.
  - Step 2 displays: `Error: Last Name is required`.
  - Step 3 displays: `Error: Postal Code is required`.
  - Form submission is blocked until all three fields are populated.

---

### TC-04: Order Total & Tax Calculation Accuracy
- **Priority:** `High`
- **Test Type:** Business Logic / Calculations
- **Preconditions:**
  1. User `standard_user` is logged in (`/inventory.html`).
  2. Cart is empty.
- **Steps:**
  1. Add `Sauce Labs Backpack` (`$29.99`) and `Sauce Labs Bike Light` (`$9.99`) to the cart.
  2. Navigate to `/cart.html` → click **Checkout**.
  3. Fill in valid customer information (`Ivan`, `Petrov`, `101000`) and click **Continue**.
  4. Inspect the **Price Total** summary on `/checkout-step-two.html`.
- **Expected Result:**
  - **Item total** equals `$39.98` (`29.99 + 9.99`).
  - **Tax** (8%) equals `$3.20` (`39.98 * 0.08 = 3.1984`, rounded to 2 decimal places).
  - **Total** equals `$43.18` (`39.98 + 3.20`).

---

### TC-05: Route Protection - Unauthenticated Access to Inventory
- **Priority:** `High`
- **Test Type:** Security / Access Control
- **Preconditions:**
  1. User is logged out (no `session-username` cookie in browser storage).
- **Steps:**
  1. Enter `https://www.saucedemo.com/inventory.html` directly into the browser address bar and press `Enter`.
- **Expected Result:**
  - Access to the catalog is denied.
  - The application immediately redirects the user to the login page (`https://www.saucedemo.com/`).
  - The error message `Epic sadface: You can only access '/inventory.html' when you are logged in.` is displayed.
