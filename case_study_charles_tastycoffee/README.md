# Case Study: Traffic Interception & Testing with Charles Proxy (Tasty Coffee)

🌐 [Читать на русском](README.ru.md)

Hands-on demonstration of **Charles Proxy** traffic inspection and modification features tested against the [Tasty Coffee](https://shop.tastycoffee.ru/) e-commerce store.

## Charles Proxy Feature Reference

| Sniffer Feature | Purpose | How QA Uses It |
| :--- | :--- | :--- |
| **Request Filtering** | Displays only target network requests and hides noise | Quickly locate a specific API call;<br> filter out analytics and system traffic;<br> simplify debugging |
| **Session Logging** | Saves captured network traffic to a `.chls` file for later inspection | Attach traffic logs to bug reports;<br> share reproducible sessions with developers;<br> analyze issues post-test |
| **SSL Proxying (HTTPS)** | Decrypts HTTPS traffic for inspection | Inspect request/response payloads;<br> verify `headers` and `body`;<br> validate data transmission |
| **Map Local** | Serves a local file instead of the server response | Test UI rendering with custom payloads;<br> mock server errors or replace media assets |
| **Map Remote** | Redirects requests to another URL or environment | Point a production frontend to a staging API without rebuilding |
| **Breakpoints** | Pauses requests or responses for manual on-the-fly editing | Test negative and boundary scenarios;<br> tamper with payloads live;<br> observe client error handling |
| **Rewrite** | Automatically modifies headers, URLs, or bodies using rules | Apply repeatable data transformations;<br> test edge cases without manual interception |
| **Throttling** | Simulates slow or unstable network conditions | Verify app behavior on poor connections;<br> test loading states, timeouts, and graceful degradation |

---

## Practical Scenarios on `shop.tastycoffee.ru`

### 1. Breakpoints - Live Response Interception & Editing
- **Goal:** Verify how the product card handles longer product titles without modifying backend data.
- **Action:** Intercepted the server response and changed the coffee title from *"Руанда Кигали"* to *"КофеКофеКофеКофеКофе"*.
- **Result:** The UI rendered the modified title cleanly without layout breakage.
- **Video Demo:** [Watch on Google Drive](https://drive.google.com/file/d/1LzwsucRZWabSMLm29YaQkqRsmXa-SOkW/view?usp=drive_link)

### 2. Map Local - Replacing Server Response with a Local File
- **Goal:** Test asset substitution by serving a local image instead of the remote product photo.
- **Action:** Configured a **Map Local** rule mapping the coffee product image URL to a local cat image file.
- **Result:** The browser rendered the local image inside the product card.
- **Video Demo:** [Watch on Google Drive](https://drive.google.com/file/d/1P1oP3oMw4eAbU5e9VLiACguSOFQ78zkz/view?usp=drive_link)

### 3. Rewrite - Rule-Based Automatic Payload Modification
- **Goal:** Automate price substitution in server responses to test boundary values and UI updates without manual breakpoints.
- **Action:** Created a **Rewrite** rule automatically replacing the coffee price from `649` RUB to `1` RUB in the response body.
- **Result:** The displayed product price automatically changed to `1` RUB upon page reload.
- **Video Demo:** [Watch on Google Drive](https://drive.google.com/file/d/1zuOH6yQF6-qvzzSzgcdXF79qK4ByMMQn/view?usp=drive_link)

### 4. Throttling - Simulating Slow Network Conditions
- **Goal:** Evaluate page load behavior and image rendering under severe bandwidth constraints.
- **Action:** Enabled **Throttling** (`56 kbps Modem` preset) and loaded the store page.
- **Result:** Page load time increased significantly, and product images failed to load/render within the session.
- **Video Demo:** [Watch on Google Drive](https://drive.google.com/file/d/1oNMsxZUtulyOmzxt5tYIiGDAnPKmY-q4/view?usp=drive_link)
