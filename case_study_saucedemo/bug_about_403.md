🌐 [Читать на русском](bug_about_403.ru.md)

| Field | Value |
| :--- | :--- |
| **ID** | `ABOUT-403` |
| **Project** | Swag Labs (`saucedemo.com`) |
| **Module / Section** | Navigation / Burger Menu → About |
| **Environment Type** | Web (Production) |
| **Author** | `@TanyaBader` |
| **Date Reported** | 2025-12-17 |
| **Status** | `New` |

### Summary / Title
`[Navigation][About] User problem_user receives a 403 Forbidden error when navigating to the About section`

### Severity / Priority
- **Severity:** `Minor` / `Medium` (informational page; the core checkout flow is not blocked)
- **Priority:** `Low` / `Medium`

### Environment
- **URL:** `https://www.saucedemo.com/`
- **Test Account:** `problem_user` (password: `secret_sauce`)
- **Browsers (consistently reproducible):**
  - Google Chrome `143.0.7499.170` (64-bit)
  - Mozilla Firefox `146.0.1` (64-bit)
- **OS:** Windows 11 Pro `23H2` / macOS Sonoma `14.6.1`

### Preconditions
The user `problem_user` is authenticated and currently on the inventory page (`/inventory.html`).

### Steps to Reproduce
1. Click the burger menu icon in the top-left corner.
2. Select **About** from the side navigation drawer.

### Expected Result (ER)
The company/product informational page (`https://saucelabs.com/`) opens with a `200 OK` status, matching the behavior for `standard_user`.

### Actual Result (AR)
A **403 Forbidden** error page is displayed (access to the requested resource is denied).
- **Reproducibility:** `Always (100%)` - reproduces on every attempt.
- **Comparison with Baseline:** Under the `standard_user` account, clicking **About** navigates to the target page without errors.

### Diagnostics & Notes
- **Network Behavior:** The browser address bar and *DevTools → Network* tab show navigation to a URL returning HTTP `403 Forbidden` instead of redirecting to `https://saucelabs.com/`.
- **Root Cause Hypothesis:** For the `problem_user` role, the **About** menu item appears to point to a restricted or misconfigured endpoint (`href`), or server-side routing/access control rules reject the request.
- **User Impact:** The menu item remains enabled and clickable but leads to a raw server error page instead of product information, negatively affecting user experience.

### Attachments
- ![Inventory page with the burger menu open](images/about_403_menu.png)
- ![403 Forbidden error page after clicking About](images/about_403_error.png)
