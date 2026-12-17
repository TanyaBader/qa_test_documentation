# QA Test Documentation

🌐 [Читать на русском](README.ru.md)

Practical QA documentation templates and a live case study: testing cheat sheets by discipline, test cases across functional, security, API, mobile, and performance scenarios, bug report templates, and a hands-on audit of Swag Labs (`saucedemo.com`).

## Repository Structure & Templates

| File (EN) | File (RU) | What's Inside |
| :--- | :--- | :--- |
| [`testing_cheat_sheets.md`](testing_cheat_sheets.md) | [`testing_cheat_sheets.ru.md`](testing_cheat_sheets.ru.md) | Quick check ideas for functional, security, UI/UX, API, performance, localization, smoke, regression, mobile, and cross-browser testing |
| [`test_cases.md`](test_cases.md) | [`test_cases.ru.md`](test_cases.ru.md) | Structured test case examples: boundary values, authorization/IDOR, API idempotency, mobile interruptions, and load/performance SLAs |
| [`bug_reports.md`](bug_reports.md) | [`bug_reports.ru.md`](bug_reports.ru.md) | Bug report templates for UI/functional issues, API/backend errors (`cURL` + `trace_id`), mobile crashes, and production regressions |
| [`devtools_charles_scenarios.md`](devtools_charles_scenarios.md) | [`devtools_charles_scenarios.ru.md`](devtools_charles_scenarios.ru.md) | Practical QA scenarios for inspecting HTTP traffic, headers, console/API errors, and simulating negative edge cases in Browser DevTools and Charles Proxy |

## Live Case Study: Swag Labs (`saucedemo.com`)

A practical testing package in [`case_study_saucedemo/`](case_study_saucedemo/) covering core shopping flows, negative scenarios, validation, and three distinct defects found during exploratory and functional checks:

| Artifact | EN | RU | Notes |
| :--- | :---: | :---: | :--- |
| **Checklist** | [`checklist.md`](case_study_saucedemo/checklist.md) | [`checklist.ru.md`](case_study_saucedemo/checklist.ru.md) | 16 checks (`13 Pass / 3 Fail`) linked to bug IDs |
| **Test Cases** | [`test_cases.md`](case_study_saucedemo/test_cases.md) | [`test_cases.ru.md`](case_study_saucedemo/test_cases.ru.md) | 5 detailed cases: E2E checkout, locked user, validation, tax math, route guard |
| **Bug `ABOUT-403`** | [`bug_about_403.md`](case_study_saucedemo/bug_about_403.md) | [`bug_about_403.ru.md`](case_study_saucedemo/bug_about_403.ru.md) | `403 Forbidden` when opening **About** under `problem_user` |
| **Bug `CART-ADD-ERR`** | [`bug_cart_add_err.md`](case_study_saucedemo/bug_cart_add_err.md) | [`bug_cart_add_err.ru.md`](case_study_saucedemo/bug_cart_add_err.ru.md) | `Uncaught Error: Failed to add item to the cart` in browser console |
| **Bug `CHK-LASTNAME`** | [`bug_chk_lastname.md`](case_study_saucedemo/bug_chk_lastname.md) | [`bug_chk_lastname.ru.md`](case_study_saucedemo/bug_chk_lastname.ru.md) | Typing in **Last Name** overwrites **First Name** and blocks checkout |

## Live Case Study: Traffic Testing with Charles Proxy (`shop.tastycoffee.ru`)

A practical traffic inspection and modification case study in [`case_study_charles_tastycoffee/`](case_study_charles_tastycoffee/) ([EN](case_study_charles_tastycoffee/README.md) / [RU](case_study_charles_tastycoffee/README.ru.md)) demonstrating core **Charles Proxy** features with video recordings:

| Scenario / Artifact | Feature | What Was Tested |
| :--- | :--- | :--- |
| **Feature Reference** | Filtering, `.chls` Logs, SSL Proxying, Map Local/Remote, Breakpoints, Rewrite, Throttling | Quick reference table on Charles Proxy capabilities and QA usage |
| **Title Modification** | **Breakpoints** | Live response interception: changed product title (*"Руанда Кигали"* → *"КофеКофеКофеКофеКофе"*) to verify UI rendering |
| **Asset Substitution** | **Map Local** | Served a local image file instead of the server's product image response |
| **Price Tampering** | **Rewrite** | Rule-based automatic replacement of product price (`649` RUB → `1` RUB) in response body |
| **Slow Connection** | **Throttling** | Simulated `56 kbps Modem` network speed to verify page load degradation and image loading behavior |

## Live Case Study: Mobile Crash & Log Analysis (`Android Logcat`) 
A practical mobile crash investigation in [`case_study_mobile_logs/`](case_study_mobile_logs/) ([EN](case_study_mobile_logs/README.md) / [RU](case_study_mobile_logs/README.ru.md)) covering log levels, Logcat filter recipes, stack trace analysis (`NullPointerException`), and bug report `BUG-101` for an online banking app.

## Live Case Study: API `502 Bad Gateway` & Network Log Analysis

An API and network troubleshooting case study in [`case_study_api_502_checkout/`](case_study_api_502_checkout/) ([EN](case_study_api_502_checkout/README.md) / [RU](case_study_api_502_checkout/README.ru.md)) covering `POST /api/v1/checkout/orders` headers, `X-Request-Id` log correlation, `cURL` reproduction, and bug report `BUG-102`.

## How to Use This Repository
- **Start with a cheat sheet** before exploratory testing, regression, or a new feature to pick relevant risk areas fast.
- **Use the case study as a reference** to see how checklists, test cases, and factual bug reports connect in practice.
- **Keep bug reports factual** - separate observed behavior (`Actual Result`) from root-cause hypotheses and never include real tokens or secrets.
