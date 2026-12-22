# 8. Testing: proving it works, and keeps working

**Plain words:** for each feature, think of the different situations and write a test case for
each. When a new feature is added, the old ones must still work. Re running old tests to check that
is called regression testing.

**Applies when:** always once others use the app. For a private prototype, a short manual checklist
is enough.

**Check for**
- Tests exist and a single command runs them. They pass now.
- The main flows of this product have tests: sign up and sign in, the core action, payment (in test
  mode), and the authorization rule (user B cannot read user A's data).
- Each feature has more than the happy path: a wrong input, an empty input, a repeat.
- Tests run again on every change, so old features are protected (links to CI/CD, area 9).
- A bug that was fixed gets a test so it cannot return.
- A written manual test list for things not automated, run before each release.
- Tests use test data and test keys, never live data.

**Common failures:** no tests at all; tests the AI wrote that only check the page loads; tests that
are skipped or deleted to make a change pass.

**Minimum bar:** automated tests for the core action, the authorization rule and the money flow;
one command to run them; a manual list for the rest.
**Can wait:** high coverage numbers, browser tests for every screen.
**Static site with no accounts or data:** a manual checklist only (pages open, links and images
work, looks right on a phone). No automated suite needed.

**How to verify:** find the test folder and the test command and run it if dependencies are already
installed. Report the real result, including failures. If you could not run them, say Unknown, not
OK. Never edit a test just to make it pass.

**Ask the owner:** "If one thing in the app broke tomorrow, which would hurt you most?" Test that
first.
