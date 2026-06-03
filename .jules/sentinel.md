## 2026-04-25 - SQL Injection in Analytics Functions
**Vulnerability:** SQL injection via f-strings in SQLite `datetime()` function calls.
**Learning:** Even with type hinting (e.g., `hours: int`), using f-strings for SQL query construction is dangerous. If the function is called from elsewhere without type checking or if a malicious string is passed, it leads to SQL injection. SQLite's `datetime()` doesn't allow standard parameterization for the interval string (e.g., `'? hours'`), requiring safe string concatenation within the SQL itself.
**Prevention:** Always use parameterized queries (`?` placeholders). For dynamic intervals in SQLite, use `||` concatenation like `datetime('now', '-' || ? || ' hours')`.

## 2026-04-25 - Insecure CORS with Wildcard and Credentials
**Vulnerability:** Combining allow_origins=["*"] with allow_credentials=True in FastAPI/Starlette allows any origin to perform credentialed requests by reflecting the Origin header.
**Learning:** Middleware configurations that default to permissive wildcards can inadvertently expose sensitive data if credentials are also enabled. Browsers reject Access-Control-Allow-Origin: * when credentials are true, but reflecting the origin bypasses this check.
**Prevention:** Dynamically set allow_credentials=False if wildcards are present in the allowed origins list.
