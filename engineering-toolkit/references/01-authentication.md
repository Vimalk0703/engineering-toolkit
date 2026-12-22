# 1. Authentication: who is this user?

**Plain words:** proving a person is who they say they are. Sign up, sign in, sign out, password
reset, login links and their expiry all live here.

**Applies when:** anything is private to a person, or any action must be tied to a person. Not
needed for a public brochure site with no accounts.

**Check for**
- A real auth provider or library (Supabase Auth, Clerk, Auth0, Firebase Auth, NextAuth and the
  like), not hand written password code.
- Every flow exists and works: sign up, sign in, sign out, forgot or reset password, email
  verification where used.
- Login links, reset links and one time codes expire and work only once.
- Passwords are never stored or logged as plain text. Minimum length is enforced.
- Sessions end on sign out and expire on their own. Cookies holding sessions are HttpOnly and Secure.
- Wrong password and unknown email give the same message, so the form does not reveal who has an
  account.

**Common failures in AI built apps:** a login screen that only hides pages in the browser while the
data is still open; no reset flow; links that never expire; a password stored as typed.

**Minimum bar:** a known provider, sign in, sign out, reset, expiring links.
**Can wait:** social login, two factor (unless admin or money accounts), single sign on.

**How to verify:** read the auth setup; try the flows locally or on a preview with a test account;
request a reset link twice and try the old one. Provider dashboard settings (link expiry, email
confirmation) are Unknown unless the user shows them.

**Ask the owner:** "Who can create an account: anyone, or only people you invite?"
