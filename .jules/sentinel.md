## 2024-08-03 - [High] Cross-Site Scripting (XSS) via .innerHTML
**Vulnerability:** The vanilla JavaScript frontend uses `.innerHTML` to render user-supplied content (`titulo` and `descricao`) directly without encoding, leading to Stored XSS vulnerabilities.
**Learning:** In applications not using modern frontend frameworks (which usually auto-escape by default), relying on template literals injected directly via `.innerHTML` requires manual HTML escaping.
**Prevention:** Always escape user input when generating HTML on the frontend before injecting it into the DOM, or use text-only manipulation APIs like `textContent` when possible.

## 2026-08-15 - [Medium] Information Leakage via Express Error Handler
**Vulnerability:** The global Express error handler leaked internal error messages (`err.message`) for 500-level HTTP responses. This allowed malicious actors to potentially infer backend implementation details or identify other vulnerabilities.
**Learning:** In Express, simply setting a 500 status code is not enough to mask the error details if the raw exception message is passed back in the JSON payload.
**Prevention:** Explicitly check the HTTP status code (e.g., `status >= 500`) in global error handlers and overwrite the `message` property with a safe, generic response like 'Erro interno do servidor'.
