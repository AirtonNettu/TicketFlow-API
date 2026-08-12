## 2024-08-03 - [High] Cross-Site Scripting (XSS) via .innerHTML
**Vulnerability:** The vanilla JavaScript frontend uses `.innerHTML` to render user-supplied content (`titulo` and `descricao`) directly without encoding, leading to Stored XSS vulnerabilities.
**Learning:** In applications not using modern frontend frameworks (which usually auto-escape by default), relying on template literals injected directly via `.innerHTML` requires manual HTML escaping.
**Prevention:** Always escape user input when generating HTML on the frontend before injecting it into the DOM, or use text-only manipulation APIs like `textContent` when possible.

## 2026-08-12 - [High] Overly permissive CORS configuration
**Vulnerability:** The Express server used a default `app.use(cors())` configuration, which allows Cross-Origin Resource Sharing (CORS) requests from any origin by default, leading to potential data exposure to unauthorized domains.
**Learning:** Default configurations for security-sensitive middleware like CORS often fail open (permissive) rather than fail closed (restrictive). This codebase originally lacked environment-driven configuration for allowed origins.
**Prevention:** Always restrict allowed CORS origins using an environment variable (e.g., `ALLOWED_ORIGINS`) and strictly validate incoming requests against this list.
