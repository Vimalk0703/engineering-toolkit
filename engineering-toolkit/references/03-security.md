# 3. Security: protecting the app and its users' data

**Plain words:** making sure passwords, API keys and user data are not exposed, and the code has no
well known holes.

**Applies when:** always, for anything on the internet.

**Check for**
- No secrets in code, in the repository history, or in anything sent to the browser. Search for key
  patterns and names like `secret`, `token`, `api_key`, `password`. Report location only, never the
  value.
- `.env` files are in `.gitignore`; an `.env.example` with empty values exists.
- Keys that must stay private (payment secret key, database service key, AI provider key) are used
  only on the server.
- User input is validated on the server, queries use parameters (no string built SQL), and output
  shown to other users is escaped.
- HTTPS everywhere. Uploads are limited by type and size.
- Dependencies have no known serious vulnerabilities (the package manager's audit command).
- Errors shown to users do not leak stack traces or internal details.
- Personal data: collect only what is needed, and know where it is stored.

**Common failures:** an AI provider or payment secret key in front end code; a committed `.env`;
a database with open rules; debug mode left on.

**Minimum bar:** no exposed secrets, private keys on the server only, input validated on the server,
HTTPS.
**Can wait:** security headers tuning, formal penetration test (but say it is not done).

**How to verify:** search the workspace, read `.gitignore`, run the audit command if the tools are
installed (do not install new tools without asking). A leaked key must be rotated by the owner in
the provider dashboard; removing it from the file is not enough.

**Ask the owner:** "Has this code ever been shared publicly, for example a public GitHub repo?"
