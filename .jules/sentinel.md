## 2026-04-25 - SQL Injection in Analytics Functions
**Vulnerability:** SQL injection via f-strings in SQLite `datetime()` function calls.
**Learning:** Even with type hinting (e.g., `hours: int`), using f-strings for SQL query construction is dangerous. If the function is called from elsewhere without type checking or if a malicious string is passed, it leads to SQL injection. SQLite's `datetime()` doesn't allow standard parameterization for the interval string (e.g., `'? hours'`), requiring safe string concatenation within the SQL itself.
**Prevention:** Always use parameterized queries (`?` placeholders). For dynamic intervals in SQLite, use `||` concatenation like `datetime('now', '-' || ? || ' hours')`.

## 2026-04-25 - Insecure CORS Wildcard with Credentials
**Vulnerability:** CORS configuration allowing both wildcard origins (`*`) and credentials (`allow_credentials=True`).
**Learning:** Browsers reject CORS requests where `Access-Control-Allow-Origin` is `*` and `Access-Control-Allow-Credentials` is `true`. However, if an application blindly reflects the `Origin` header while allowing credentials, it becomes vulnerable to CSRF. FastAPI's `CORSMiddleware` might not always block this at startup, so manual validation is safer.
**Prevention:** Always dynamically set `allow_credentials=False` if the allowed origins include `*`.
