## 2026-04-25 - SQL Injection in Analytics Functions
**Vulnerability:** SQL injection via f-strings in SQLite `datetime()` function calls.
**Learning:** Even with type hinting (e.g., `hours: int`), using f-strings for SQL query construction is dangerous. If the function is called from elsewhere without type checking or if a malicious string is passed, it leads to SQL injection. SQLite's `datetime()` doesn't allow standard parameterization for the interval string (e.g., `'? hours'`), requiring safe string concatenation within the SQL itself.
**Prevention:** Always use parameterized queries (`?` placeholders). For dynamic intervals in SQLite, use `||` concatenation like `datetime('now', '-' || ? || ' hours')`.

## 2026-04-25 - Insecure CORS Wildcard with Credentials
**Vulnerability:** Wildcard CORS (`allow_origins=["*"]`) combined with `allow_credentials=True`.
**Learning:** This combination allows any website to make authenticated requests to the API on behalf of the user. While modern browsers prevent `Access-Control-Allow-Origin: *` when credentials are included, `CORSMiddleware` might inadvertently bypass this by reflecting the `Origin` header if not carefully configured.
**Prevention:** Dynamically force `allow_credentials = False` if the wildcard `*` is present in the `allowed_origins` configuration.
