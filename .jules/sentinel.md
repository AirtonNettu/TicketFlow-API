## 2024-08-03 - [High] Cross-Site Scripting (XSS) via .innerHTML
**Vulnerability:** The vanilla JavaScript frontend uses `.innerHTML` to render user-supplied content (`titulo` and `descricao`) directly without encoding, leading to Stored XSS vulnerabilities.
**Learning:** In applications not using modern frontend frameworks (which usually auto-escape by default), relying on template literals injected directly via `.innerHTML` requires manual HTML escaping.
**Prevention:** Always escape user input when generating HTML on the frontend before injecting it into the DOM, or use text-only manipulation APIs like `textContent` when possible.
## 2026-08-09 - [Medium] Information Exposure in Global Error Handler
**Vulnerability:** The global Express error handler (`src/middlewares/errorHandler.js`) was configured to leak internal error messages (e.g. `err.message`) in JSON responses for 500-level HTTP statuses, potentially exposing sensitive information such as file paths or stack traces.
**Learning:** Returning unmasked error messages directly from the Error object when the server encounters an internal failure is a common source of information disclosure. Error handlers must selectively differentiate between client-facing 400 errors (which should be explicit) and internal 500 errors (which should be masked).
**Prevention:** Mask all 500-level errors with a generic message (e.g., "Erro interno do servidor") to prevent internal application context from leaking to clients.
