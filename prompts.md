# Prompts

Ten targets for long Gemini 4 Neon runs. Each one is the TASK line of
[brief-template.md](skills/neon-run/brief-template.md); the template adds the
machine rules, app rules and ship rules around it. Swap the `<...>` slots for
your app. Pick a 3-letter TAG per run.

Rules that make them work:

- **Measure first.** Every prompt starts by building the benchmark.
- **One hard number.** "Faster" gets you a 5% PR. "5x" gets you a fight.
- **Small PRs.** One fix each, with a measured before/after, so a verifier can
  confirm or reject them one at a time.
- **"Don't stop until..."** Otherwise the run ends after the first easy win.
- **Say nothing off-topic mid-run.** It takes any message as a reason to stop.

## From the video

Ideas from Theo's ["I think I'm addicted to Neon"](https://youtu.be/fpjDwg-1ATA).
The video describes its prompts rather than showing them; these are rewrites.

### 1. Cut bytes sent to the browser
```
Measure real bytes over the wire first (server→client HTTP + WebSocket/SSE, desktop + phone sessions, compressed and uncompressed). Map every network path and build a scoreboard sorted by bytes. Target: 50% fewer total wire bytes. Kill payload the UI hides or never reads, duplicate streams, oversized JSON, uncompressed responses. One small PR per fix, tagged "NBR", each with a measured before/after. Don't stop until 50% or you've proven the rest is irreducible.
```

### 2. Make the main screen open faster
```
First build a repeatable benchmark for opening <the screen users open most>, desktop + phone, on a seeded local stack. Then find everything taking >20 ms and fight it lower. Target: 5x faster. Be bold: try radical changes, measure each one, keep only what wins. Don't stop until you hit the target or prove a hard floor.
```

### 3. Delete useless tests
```
Audit the test suites for tests that don't protect behaviour: they restate the implementation, duplicate another test, or only test mocks. Delete them in themed PRs tagged "NDT". For every deleted test, put a row in the PR body: the mutation it caught and the remaining test that still catches it (prove it by applying the mutation). Never delete tests guarding <NEVER_DELETE list> or tests that arrived with a bug fix. Test files only, no runner changes. The suite must stay green.
```

### 4. Split one huge PR
```
Break this PR into small, independently mergeable PRs in dependency order; each green on its own.
```

### 5. Use Neon's working code as proof
For when Neon's branch works but you wouldn't merge it as written. Give this
one to Claude.
```
Branch X proves this speedup is possible. Reimplement the same wins cleaner and more reliably; match or beat its measured numbers.
```

## Extras

### 6. Page code size
```
Measure the JS shipped per route (build output plus real transfer, desktop and phone) for <your 2-3 hottest routes>. Target: 50% less JS on them. Split code not needed for the first screen, drop dead or heavy dependencies, lazy-load modals and drawers (preload on idle so the first click isn't slower). One small PR per fix, tagged "NJS", each with before/after KB. Don't stop until you hit the target or prove a floor.
```

### 7. Slow database queries
```
Log every query slower than 5 ms during a seeded session of <main user flow>. Fix with indexes, batching or removing N+1s until none exceed 5 ms. One PR per fix, tagged "NDB", with the query's before/after time and plan.
```

### 8. Cold start
```
Measure server cold start and the first <key API call> after a deploy. Target: 3x faster. Defer or lazy-load whatever the first request doesn't need. One PR per fix, tagged "NCS", measured before/after.
```

### 9. Third-party API calls on the hot path
Often the biggest one: your own code is rarely the slow part.
```
Map every call to <external API> made when a user opens <main screen>: which call, when, how often, and whether the first screen needs it. Target: half the calls, and first paint not waiting on any call the screen doesn't show. Remove, cache, merge or parallelize the rest. Stay under the API's rate limit: no new prefetch fan-out. Measure against a mock, never the real API. One small PR per fix, tagged "NOC", each with a before/after call count and time. Don't stop until you hit the target or prove the rest are needed.
```

### 10. Test suite speed
```
Measure full-suite wall time on <HEAVY_BOX> (3 runs, idle box). Target: 50% faster with the same pass counts and no test dropped. Parallelize, reuse fixtures and servers, cut real sleeps. One PR per fix, tagged "NTS", each measured A/B against main on the same box in the same hour.
```
