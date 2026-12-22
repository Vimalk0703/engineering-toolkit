# 2. Authorization: what may this user see and do?

**Plain words:** after login, deciding what each person can read and change. Customer A must never
open customer B's order. A staff member must not reach the owner's settings.

**Applies when:** there is more than one user, or more than one role. It is the most common serious
hole in AI built apps.

**Check for**
- A list of roles (for example customer, staff, owner) and what each may do.
- The check happens on the server or in database rules (row level security), on every read and
  write. Hiding a button is not a check.
- Records are fetched by "id AND owner", not by id alone. Try changing an id in the address bar or
  request.
- Admin pages and admin APIs check the role on the server.
- File and image storage has the same rules as the data.
- Database tables are not readable with the public key unless that is intended.

**Common failures:** `/orders/123` returns anyone's order; row level security switched off; an
admin page protected only by not linking to it; a "role" field the user can edit themselves.

**Minimum bar:** every private read and write checks ownership or role on the server or database.
**Can wait:** fine grained permissions, audit history of who changed what.

**How to verify:** read each data route and each database policy. Best proof is a test with two
accounts where the second tries to read the first one's record and is refused. Without that test,
report OK only for what the code or policy clearly enforces.

**Ask the owner:** "Are there things only you should see, and things each customer should see only
for themselves?"
