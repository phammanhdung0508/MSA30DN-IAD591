## 2026-04-25 - SQL Injection in Analytics Functions
**Vulnerability:** SQL injection via f-strings in SQLite `datetime()` function calls.
**Learning:** Even with type hinting (e.g., `hours: int`), using f-strings for SQL query construction is dangerous. If the function is called from elsewhere without type checking or if a malicious string is passed, it leads to SQL injection. SQLite's `datetime()` doesn't allow standard parameterization for the interval string (e.g., `'? hours'`), requiring safe string concatenation within the SQL itself.
**Prevention:** Always use parameterized queries (`?` placeholders). For dynamic intervals in SQLite, use `||` concatenation like `datetime('now', '-' || ? || ' hours')`.

## 2026-04-25 - Insecure Wildcard CORS with Credentials
**Vulnerability:** Insecure CORS configuration allowing wildcard origins (`*`) while `allow_credentials` is set to `True`.
**Learning:** Modern browsers block requests where the Access-Control-Allow-Origin header is `*` and credentials are included. In FastAPI/Starlette, this configuration can lead to runtime errors or security bypasses if not handled dynamically.
**Prevention:** Always dynamically determine `allow_credentials`. If the allowed origins list contains `*`, `allow_credentials` must be forced to `False`. Use a dedicated environment variable (e.g., `CORS_ALLOW_CREDENTIALS`) for explicit control.
