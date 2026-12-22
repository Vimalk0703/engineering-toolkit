# 7. Performance: latency and throughput

**Plain words:** **latency** is how long one request takes to get its response. **Throughput** is
how many requests the app can handle in one second. Slow pages lose users; low throughput falls
over on a busy day.

**Applies when:** always a little, more as traffic grows. Match effort to expected users. Do not
load test an app with ten users.

**Check for**
- An expected load from the owner: how many users, and any spike (a launch, a sale, a class at 6 pm).
- The slowest steps are known: database queries, calls to an AI model or other outside services,
  large images.
- Lists are paginated; queries do not fetch whole tables; frequent filters have indexes; no query
  inside a loop (the N plus 1 pattern).
- Slow outside calls have timeouts, and long AI responses stream or show progress.
- Images are sized and compressed; static files are cached by the host or a CDN.
- Hosting and database plan limits are known (connections, function time limits, rate limits).
- A way to see latency in production (host analytics or monitoring).

**Common failures:** loading every record on one page; an AI call with no timeout holding a request
open; huge images; a free tier limit hit on launch day.

**Minimum bar:** main pages feel quick on a phone connection, lists paginate, outside calls time out,
plan limits are known.
**Can wait:** load testing, caching layers, background queues (until there is a real need).

**How to verify:** read queries and outside calls. Measure only what you can run locally and say it
is a local number. Do not state production latency or throughput figures you did not measure.

**Ask the owner:** "How many people do you expect in the first month, and is there a busy moment?"
