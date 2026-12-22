# 10. Monitoring and rollback: know when it breaks, and get back fast

**Plain words:** after the app is live, you need monitoring and alerts so you learn about a problem
right away, before users tell you. And you need a rollback plan: a way to return to the last
working version when a release goes wrong.

**Applies when:** the app is live for real users. Before launch, it is part of the launch bar.

**Check for**
- Error tracking that records failures with enough detail to debug (Sentry or the host's own).
- Logs are kept somewhere searchable and contain no passwords, keys or full personal data.
- An uptime check on the main page and one key API, from outside.
- Alerts reach a person (email or phone) for: site down, error spike, payment webhook failures,
  spending near a cap.
- Rollback: the host can redeploy the previous version in one step, and the owner knows how. It has
  been tried once.
- Database: automatic backups are on, and a restore has been tried. A rollback of code does not
  undo a database change, so risky schema changes are backward compatible.
- Each release is identifiable (a git commit or tag), so "the last working version" is known.
- A short written note: who gets alerted, where to look first, how to roll back.

**Common failures:** learning about an outage from a customer; no backups; a rollback that fails
because the database already changed; alerts sent to an inbox nobody reads.

**Minimum bar at launch:** error tracking, an uptime alert to a real person, one step rollback
known and tried, database backups on.
**Can wait:** dashboards, on call rotation, automated rollback.
**Static site with no accounts or data:** an uptime alert and knowing the host's one step rollback
are enough. No error tracking or database backups needed.

**How to verify:** look for monitoring libraries and config in the code. Alerts, backups and
rollback buttons live in dashboards: mark Unknown and give the owner the exact place to look. Do
not trigger a rollback or restore during a check.

**Ask the owner:** "If the app went down at night, how would you find out, and what would you do?"
