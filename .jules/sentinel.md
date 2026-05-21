## 2026-04-25 - SQL Injection in Analytics Functions

**Vulnerability:** SQL injection via f-strings in SQLite `datetime()` function calls.
**Learning:** Even with type hinting (e.g., `hours: int`), using f-strings for SQL query construction is dangerous. If the function is called from elsewhere without type checking or if a malicious string is passed, it leads to SQL injection. SQLite's `datetime()` doesn't allow standard parameterization for the interval string (e.g., `'? hours'`), requiring safe string concatenation within the SQL itself.
**Prevention:** Always use parameterized queries (`?` placeholders). For dynamic intervals in SQLite, use `||` concatenation like `datetime('now', '-' || ? || ' hours')`.

## 2026-04-25 - Insecure CORS and Missing Input Validation

**Vulnerability:** CORS configured with `allow_origins=["*"]` and `allow_credentials=True`, plus lack of input length limits on API endpoints.
**Learning:** FastAPI's `CORSMiddleware` allows setting both wildcard origins and credentials, but this is a security risk and often breaks in browsers. Additionally, missing `max_length` on Pydantic models and `Query`/`Path` parameters can lead to DoS.
**Prevention:** Dynamically disable `allow_credentials` if `*` is in `allowed_origins`. Always enforce `max_length` and range constraints (`gt`, `le`) on all user-controlled inputs.
