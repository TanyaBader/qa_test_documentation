# Functional & Smoke Checklist - Swag Labs (SauceDemo)

🌐 [Читать на русском](checklist.ru.md)

**Target URL:** `https://www.saucedemo.com/`  
**Environment:** Chrome `143.0` (64-bit), Windows 11 / macOS  
**Test Accounts:** `standard_user` (baseline), `locked_out_user`, `problem_user`, `error_user`  
**Related Bug Reports:** [`bug_about_403.md`](bug_about_403.md) , [`bug_chk_lastname.md`](bug_chk_lastname.md) , [`bug_cart_add_err.md`](bug_cart_add_err.md)

## Summary
- **Total Checks:** 16
- **Passed:** 13
- **Failed:** 3 (`ABOUT-403`, `CART-ADD-ERR`, `CHK-LASTNAME`)

---

## 1. Authentication & Access Control

| ID | Check Description | Account | Status | Bug ID |
| :--- | :--- | :--- | :---: | :---: |
| `CHK-01` | Successful login with valid credentials | `standard_user` | `Pass` | - |
| `CHK-02` | Locked user cannot log in and sees a clear error message | `locked_out_user` | `Pass` | - |
| `CHK-03` | Login fails with invalid password / empty required fields | Any | `Pass` | - |
| `CHK-04` | Direct access to `/inventory.html` without session redirects to login | Guest | `Pass` | - |

## 2. Inventory & Product Catalog

| ID | Check Description | Account | Status | Bug ID |
| :--- | :--- | :--- | :---: | :---: |
| `CHK-05` | Product list renders titles, descriptions, prices, and Add buttons | `standard_user` | `Pass` | - |
| `CHK-06` | Catalog sorting works (Name A–Z / Z–A, Price Low–High / High–Low) | `standard_user` | `Pass` | - |
| `CHK-07` | Product details page opens on title/image click and returns via Back | `standard_user` | `Pass` | - |

## 3. Shopping Cart

| ID | Check Description | Account | Status | Bug ID |
| :--- | :--- | :--- | :---: | :---: |
| `CHK-08` | Adding an item updates cart badge counter and switches button to Remove | `standard_user` | `Pass` | - |
| `CHK-09` | Adding specific catalog items (e.g., Fleece Jacket) adds item without JS errors | `error_user` | `Fail` | [`CART-ADD-ERR`](bug_cart_add_err.md) |
| `CHK-10` | Removing an item from catalog or `/cart.html` updates cart state and badge | `standard_user` | `Pass` | - |
| `CHK-11` | Cart contents persist across page reload (`F5`) during active session | `standard_user` | `Pass` | - |

## 4. Checkout Flow

| ID | Check Description | Account | Status | Bug ID |
| :--- | :--- | :--- | :---: | :---: |
| `CHK-12` | Validation triggers when First Name, Last Name, or Zip Code is empty | `standard_user` | `Pass` | - |
| `CHK-13` | First Name and Last Name inputs store values independently | `problem_user` | `Fail` | [`CHK-LASTNAME`](bug_chk_lastname.md) |
| `CHK-14` | Overview step (`/checkout-step-two.html`) calculates Item Total, Tax, and Total accurately | `standard_user` | `Pass` | - |
| `CHK-15` | Order completion displays confirmation screen and resets cart badge | `standard_user` | `Pass` | - |

## 5. Navigation & Session Management

| ID | Check Description | Account | Status | Bug ID |
| :--- | :--- | :--- | :---: | :---: |
| `CHK-16` | Burger menu **About** link opens company page (`200 OK`) | `problem_user` | `Fail` | [`ABOUT-403`](bug_about_403.md) |
