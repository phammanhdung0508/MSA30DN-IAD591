## 2026-04-25 - SQL Injection in Analytics Functions
**Vulnerability:** SQL injection via f-strings in SQLite `datetime()` function calls.
**Learning:** Even with type hinting (e.g., `hours: int`), using f-strings for SQL query construction is dangerous. If the function is called from elsewhere without type checking or if a malicious string is passed, it leads to SQL injection. SQLite's `datetime()` doesn't allow standard parameterization for the interval string (e.g., `'? hours'`), requiring safe string concatenation within the SQL itself.
**Prevention:** Always use parameterized queries (`?` placeholders). For dynamic intervals in SQLite, use `||` concatenation like `datetime('now', '-' || ? || ' hours')`.
## 2026-04-25 - Insecure CORS Wildcard with Credentials
**Vulnerability:** FastAPI's `CORSMiddleware` was configured with `allow_origins=["*"]` and `allow_credentials=True`.
**Learning:** This is a security risk and is actually prohibited by browser CORS policies and Starlette's implementation. Using credentials with a wildcard origin allows any site to make authenticated requests to the API, which can lead to CSRF or data theft if sessions are managed via cookies/auth headers.
**Prevention:** Always dynamically disable `allow_credentials` if `* ` is present in the allowed origins list. Implement strict input validation (length limits, regex patterns) on all user-controlled identifiers and text fields to prevent DoS and injection.
