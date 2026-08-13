## 2024-08-03 - [High] Cross-Site Scripting (XSS) via .innerHTML
**Vulnerability:** The vanilla JavaScript frontend uses `.innerHTML` to render user-supplied content (`titulo` and `descricao`) directly without encoding, leading to Stored XSS vulnerabilities.
**Learning:** In applications not using modern frontend frameworks (which usually auto-escape by default), relying on template literals injected directly via `.innerHTML` requires manual HTML escaping.
**Prevention:** Always escape user input when generating HTML on the frontend before injecting it into the DOM, or use text-only manipulation APIs like `textContent` when possible.

## 2024-08-13 - [High] Overly permissive CORS Configuration
**Vulnerability:** The Express server used a permissive CORS setup (`app.use(cors())`) which implicitly allows all origins (*). This can expose the API to unauthorized cross-origin requests and data exfiltration if an authenticated user visits a malicious site.
**Learning:** Implementing restrictive CORS policies from the outset is crucial, especially in APIs intended to serve specific frontends. Defaulting to allow-all is a common misconfiguration in Express applications.
**Prevention:** Always specify allowed origins explicitly, utilizing environment variables (e.g., `ALLOWED_ORIGINS`) to securely manage cross-origin access based on deployment environments.
