## 2024-08-03 - [High] Cross-Site Scripting (XSS) via .innerHTML
**Vulnerability:** The vanilla JavaScript frontend uses `.innerHTML` to render user-supplied content (`titulo` and `descricao`) directly without encoding, leading to Stored XSS vulnerabilities.
**Learning:** In applications not using modern frontend frameworks (which usually auto-escape by default), relying on template literals injected directly via `.innerHTML` requires manual HTML escaping.
**Prevention:** Always escape user input when generating HTML on the frontend before injecting it into the DOM, or use text-only manipulation APIs like `textContent` when possible.

## 2026-08-14 - [High] Overly permissive CORS configuration
**Vulnerability:** The application was globally configured to allow Cross-Origin Resource Sharing (CORS) from any origin (`*`) using `app.use(cors())`. This could allow malicious websites to make cross-origin requests and read sensitive data if the user is authenticated, or perform authorized actions on behalf of the user.
**Learning:** Default configuration for many CORS middlewares like the `cors` package in Express is often overly permissive. It is essential to strictly limit allowed origins to only the known, trusted front-end URLs in production applications.
**Prevention:** Always configure the CORS middleware to check requests against a strict whitelist of allowed origins defined via environment variables (`ALLOWED_ORIGINS`).
