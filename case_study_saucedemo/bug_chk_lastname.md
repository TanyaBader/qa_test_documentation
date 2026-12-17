🌐 [Читать на русском](bug_chk_lastname.ru.md)

| Field | Value |
| :--- | :--- |
| **ID** | `CHK-LASTNAME` |
| **Project** | Swag Labs (`saucedemo.com`) |
| **Module / Section** | Checkout / Your Information |
| **Environment Type** | Web (Production) |
| **Author** | `@TanyaBader` |
| **Date Reported** | 2026-12-15 |
| **Status** | `New` |

### Summary / Title
`[Checkout] Typing into the Last Name field overwrites First Name and blocks checkout completion`

### Severity / Priority
- **Severity:** `Blocker` / `Critical` (completely blocks the core checkout flow and prevents placing an order)
- **Priority:** `Highest`

### Environment
- **URL:** `https://www.saucedemo.com/checkout-step-one.html`
- **Test Account:** `problem_user` (password: `secret_sauce`)
- **Browser:** Google Chrome (latest version, 64-bit)
- **OS:** Windows 11 / macOS

### Preconditions
1. The user `problem_user` is logged in.
2. At least one item is in the cart, and the checkout information form (`/checkout-step-one.html`) is open.

### Steps to Reproduce
1. Enter `Ivan` into the **First Name** field.
2. Click the **Last Name** field and type `Petrov`.
3. Enter `101000` into the **Zip/Postal Code** field.
4. Click **Continue**.

### Expected Result (ER)
Each input retains its respective value (`First Name = Ivan`, `Last Name = Petrov`, `Zip/Postal Code = 101000`), and the user advances to the checkout overview step (`/checkout-step-two.html`).

### Actual Result (AR)
Characters typed into the **Last Name** field overwrite the **First Name** field instead, leaving **Last Name** empty. Clicking **Continue** triggers the validation error `Error: Last Name is required`, preventing progression to the next step.
- **Reproducibility:** `Always (100%)` - reproduces on every form submission attempt.
- **Comparison with Baseline:** Under `standard_user`, all fields work independently and checkout proceeds normally.

### Diagnostics & Notes
- **Console & Network:** No network requests are triggered on input (client-side validation), and no errors appear in *DevTools → Console*.
- **Root Cause Hypothesis:** Misconfigured `onChange` handler / state binding on the **Last Name** input component, causing it to update `firstName` state instead of `lastName`.
- **Business Impact:** Affected users cannot complete step one of checkout or finalize any purchase.

### Attachments
- ![Last Name input overwriting First Name with validation error](images/checkout_lastname_bug.png)
