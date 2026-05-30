## 2026-04-25 - SQL Injection in Analytics Functions
**Vulnerability:** SQL injection via f-strings in SQLite `datetime()` function calls.
**Learning:** Even with type hinting (e.g., `hours: int`), using f-strings for SQL query construction is dangerous. If the function is called from elsewhere without type checking or if a malicious string is passed, it leads to SQL injection. SQLite's `datetime()` doesn't allow standard parameterization for the interval string (e.g., `'? hours'`), requiring safe string concatenation within the SQL itself.
**Prevention:** Always use parameterized queries (`?` placeholders). For dynamic intervals in SQLite, use `||` concatenation like `datetime('now', '-' || ? || ' hours')`.

## 2026-04-25 - Insecure Wildcard CORS with Credentials
**Vulnerability:** Insecure CORS configuration allowing credentials while using a wildcard origin (`*`).
**Learning:** Browser security policies prevent credentialed requests (cookies, HTTP auth) when the server responds with `Access-Control-Allow-Origin: *`. Setting `allow_credentials=True` with wildcard origins is often a mistake and can be a security risk if it bypasses intended protections or fails silently.
**Prevention:** Dynamically disable credentials if the origin list includes `*`. Use `allow_credentials=False` in `CORSMiddleware` when `*` is present in `allow_origins`.
