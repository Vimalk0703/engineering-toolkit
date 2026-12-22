# 6. Payment handling: more than collecting money

**Plain words:** taking a payment is the easy part. Failed payments, the same payment recorded
twice, refunds and subscription cancellations all need handling too.

**Applies when:** the product takes money, or the user has asked for payments in what is being
built or planned now. If it takes no money, mark Not needed and move on. Mark Applies later only
when payments are a future idea that is not part of the current build or plan.

**Check for**
- A payment provider's hosted checkout or official components (Stripe, Razorpay, Paddle and the
  like). The app never sees or stores card numbers.
- The secret key is on the server only. Test keys in development, live keys only in production.
- The app trusts the provider's webhook, not the browser redirect, to mark an order paid. The
  webhook signature is verified.
- Webhooks can arrive twice or out of order: handling is idempotent (store the event id, ignore
  repeats).
- Duplicate transactions: an idempotency key on charge creation; the pay button cannot fire twice.
- Failed and abandoned payments: the order stays unpaid, the user is told and can retry.
- Refunds: a path exists (even manual), and access is removed or adjusted afterwards.
- Subscriptions: cancel, failed renewal, grace period, plan change, and what the user keeps.
- Prices and amounts are set on the server, never taken from the browser.
- A record that matches each order to the provider's payment id.

**Common failures:** marking paid from the success page; no webhook; amount sent from the browser;
no way to cancel a subscription.

**Minimum bar before taking real money:** hosted checkout, server side amount, verified idempotent
webhook, failed payment path, a refund path, cancel for subscriptions.
**Can wait:** invoices, coupons, multi currency.

**How to verify:** read the checkout and webhook code. Test only in the provider's test mode with
its published test cards. Never run a live charge or refund. Tax and legal duties are outside this
skill: say so.

**Ask the owner:** "One time payment or subscription? What should happen when a payment fails?"
