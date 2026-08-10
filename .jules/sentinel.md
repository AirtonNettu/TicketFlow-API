## 2024-08-03 - [High] Cross-Site Scripting (XSS) via .innerHTML
**Vulnerability:** The vanilla JavaScript frontend uses `.innerHTML` to render user-supplied content (`titulo` and `descricao`) directly without encoding, leading to Stored XSS vulnerabilities.
**Learning:** In applications not using modern frontend frameworks (which usually auto-escape by default), relying on template literals injected directly via `.innerHTML` requires manual HTML escaping.
**Prevention:** Always escape user input when generating HTML on the frontend before injecting it into the DOM, or use text-only manipulation APIs like `textContent` when possible.

## 2024-08-10 - [High] Overly permissive CORS configuration
**Vulnerability:** The Express application was using `app.use(cors())` without any options, which allows all origins to make cross-origin requests, potentially leaking sensitive data.
**Learning:** By default, the `cors` middleware in Express allows all origins (`*`). This is a security risk in production environments where only trusted origins should be allowed to interact with the API.
**Prevention:** Always configure CORS with a specific list of allowed origins, ideally driven by environment variables (e.g., `ALLOWED_ORIGINS`), and validate the `origin` header against this list.
