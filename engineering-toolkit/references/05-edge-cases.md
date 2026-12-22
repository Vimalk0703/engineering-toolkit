# 5. Edge cases: what happens outside the flow you expected

**Plain words:** real users do not follow the happy path. The internet drops while a form is
submitting. Someone clicks the same button twice. A field is left empty or gets a very long text.

**Applies when:** always.

**Check for**, on each main flow of this product
- Double click or double submit: the button disables while working, and the server refuses a
  duplicate (an idempotency key or a unique rule), so there is one order, not two.
- Network failure mid submit: the user sees a clear message, their typed data is kept, retry is safe.
- Empty, very long, wrong type and unexpected language or emoji input.
- Back button, refresh and a second tab during a multi step flow.
- An expired session in the middle of a task.
- Empty states (no data yet), loading states and error states exist on each screen.
- Two people editing or buying the same thing at once (last item in stock).
- Time zones and dates around midnight when the product deals with bookings or deadlines.
- A third party service (payment, email, AI) is slow or down: timeouts and a fallback message.
- Things that break without any form: a missing image or file, a dead link, a page that does not
  fit a phone screen, placeholder contact details left in.

**Common failures:** duplicate records from a double click; a blank screen on error; a spinner that
never ends; lost form data.

**Minimum bar:** double submit handled on the money or data creating flows; clear error and loading
states; retry is safe.
**Can wait:** offline mode, rare concurrency cases for low traffic apps.

**How to verify:** list the product's three to five main flows first, then walk each one against
the list above in the code. Where possible write a test for the double submit case.

**Ask the owner:** "Which one action would hurt most if it happened twice or half happened?"
