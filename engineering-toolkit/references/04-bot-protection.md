# 4. Bot protection: stopping automated abuse

**Plain words:** programs, not people, can create fake accounts, send spam through your forms and
burn the services you pay for (AI calls, emails, SMS).

**Applies when:** there is any public form, sign up, or an endpoint that costs money per call.
Applies strongly to apps that call a paid AI API.

**Check for**
- Rate limits on sign up, sign in, password reset, contact forms and any costly endpoint (per IP and
  per account).
- A bot check (Cloudflare Turnstile, hCaptcha, reCAPTCHA or the host's own) on public forms that
  create data or send messages.
- Email verification before an account can do anything costly.
- A spending cap or budget alert at each paid provider (AI, email, SMS).
- Paid AI or email calls go through your server, never straight from the browser with your key.
- Per user usage limits on expensive features.

**Common failures:** an open endpoint that calls a paid AI model for anyone; unlimited sign ups;
a contact form that can be used to send spam.

**Minimum bar:** rate limit on auth and costly endpoints, a bot check on public write forms, a
spending cap at paid providers.
**Can wait:** advanced bot scoring, a web application firewall with custom rules.

**How to verify:** read the routes for a limiter and the forms for a bot check that is verified on
the server. Spending caps live in provider dashboards: mark Unknown and tell the owner where to look.

**Ask the owner:** "Which actions in your app cost you money each time someone uses them?"
