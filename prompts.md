# Prompts

Twenty-nine targets for long Gemini 4 Neon runs. Each one is the TASK line of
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
- **Leave a guard.** Every fix ships with a cheap count test (e.g. 0 storage calls per key, 1 observer for N rows) so the bug can't quietly return.
- **Counts beat ms — and save the worst frame.** Counts match on any box; p95 hides one 3-second freeze per 100 actions, so record max too and include one whale-sized record in the seed.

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

## Running app & long shifts

Prompts 1–10 measure opening a fresh page once. These catch lag that only shows
up while typing, sitting idle, running for hours, or using multiple windows.

### 11. Write fewer bytes locally
The local twin of #1 (`NBR`). Also catches tiny sync calls and 0-byte lock stalls.
```
Wrap every local store in a counter first: IndexedDB, localStorage, sessionStorage (reads and writes), Service Worker Cache Storage, BroadcastChannel/postMessage, navigator.locks, plus JSON.stringify/structuredClone over 10 KB. Replay a scripted <main user flow> (cache hits, typing, submit, window blur/focus, reload) on seeded prod-sized data. Build a scoreboard per caller: logical bytes written (re-saving a 2 MB blob 10x = 20 MB), call count, and main-thread blocked ms, split by trigger (idle, keystroke, submit, blur, open). Target: 80% fewer local bytes, 0 bytes while idle, and 0 sync storage calls or >5 ms serialize/lock waits on keystrokes, submit, or blur. For each stored item, name who reads it after reload; if nobody (or reload can refetch it from the server), delete it instead of shrinking it. Never drop <NEVER_LOSE list>. One small PR per fix, tagged "NLW", with before/after bytes, calls, and a count test guard. Don't stop until you hit the target or prove the rest is needed.
```

### 12. Do nothing when nothing happens
```
Open <main screen> on a seeded stack, let it settle, then record three 60-second windows: hands-off idle (visible), tab hidden, and a casual pointer sweep over <lists/grids> without clicking. Count every wake-up by caller: timers, rAF, listeners, observers, renders, DOM scans/reflows, storage writes, and started/aborted fetches. Target: 0 renders, 0 storage writes, 0 polling/DOM scans, and <1% CPU while idle; hidden tab runs only <one heartbeat>; 0 aborted fetch storms or full-list re-renders on hover. Replace polling with events; N rows share 1 listener/observer, not N. Verify a real <live update> still arrives on time. One small PR per fix, tagged "NIZ", with before/after counts and a count test guard. Don't stop until you hit the target or prove a hard floor.
```

### 13. Typing & clicks never lag
```
Build a repeatable benchmark on a heavy seeded <main screen> (<N> rows, <M> items, plus one whale-sized item) at 4x CPU slowdown. Replay 200 rapid keystrokes in <main input> plus <next 4 hot actions>. Record per action: input-to-paint p95 and worst single frame (max), components rendered, forced layouts, elements restyled, and storage/network calls. Target: p95 <16 ms (max <50 ms) on typing, p95 <50 ms on hot clicks, 0 forced layouts, 0 storage/network calls per key, only the input re-renders. Kill unmemoized subtrees, hot regex/layout reads, and full-tree CSS recalcs (root :has(), optimizeLegibility). Never debounce visible typing echo. One small PR per fix, tagged "NKP", with before/after ms and counts. Don't stop until you hit the target or prove a hard floor.
```

### 14. Hour 4 & multiple windows as fast as minute 1
```
Open <2-3> real windows the way users open them (<pop-outs / tabs> sharing one profile and main thread). Script 1 work cycle of <main user flow> (switch <items>, submit, receive live updates, switch focus) and run 20–200 cycles with no reload. Force GC early (warm) and at the end; record JS heap, browser RSS, DOM/detached nodes, live listeners, timers, observers, cache entries, storage keys, unrevoked blob: URLs, and action p95 + max vs a 1-window control. Target: final cycle within 1.2x of warm across every line, 0 leaked blob: URLs, and 3-window typing/idle within 1.2x–1.5x of 1 window. Cap every Map, cache, and storage prefix; stop cross-window blur/storage/lock thrash. One small PR per fix, tagged "NH4", with before/after growth per cycle. Don't stop until every line is flat or proven bounded.
```

### 15. Count DB queries & write locks, not just slow ones
Catches what #7 (`NDB`, >5 ms) misses: thousands of tiny 0.3 ms auth lookups and 0-row write locks.
```
Log every SQL statement (reads too, however fast), every BEGIN/COMMIT, and every write lock during a seeded concurrent session of <main user flow> + static/media hits + 60 s idle. Scoreboard: statements per request by route, statements per idle minute, write-lock wait ms, and write transactions changing 0 rows. Target: 70% fewer statements, <=1 lookup per request for auth/session/role checks, 0 DB hits on static/media routes, and 0 write locks when 0 rows change. Preserve instant permission and revocation freshness. One small PR per fix, tagged "NSQ", with before/after counts. Don't stop until you hit the target or prove the rest is needed.
```

### 16. One copy of each fact
```
List every piece of client state and every place it lives (memory cache, IndexedDB, localStorage, outbox, server). For each copy answer: who reads it, and what does the user lose if it vanishes in a crash? Target: every fact lives in at most 2 places (server + one client copy); delete the extra mirrors and the sync/lock code between them. OK to lose on crash: <OK_TO_LOSE list>. Never lose: <NEVER_LOSE list>. One PR per deleted copy, tagged "NDC", net lines must go down; PR body names the copy, what it protected, and a test that reload still recovers. Don't stop until you hit the target or prove each extra copy is needed.
```

### 17. Live-update bursts
```
Build a repeatable benchmark pushing a burst of <20-50> WS/SSE/push events per sec across active and background <entities>, plus a disconnect/reconnect storm, into an open <main screen>. Scoreboard per event type: main-thread ms per event, renders per event, subscriber calls, frame drops, and event-to-paint latency. Target: <=1 batched UI commit per animation frame, <2 ms main-thread cost per event, and 0 renders in the active view from off-screen or inactive <entities>. Coalesce bursts, scope subscriptions to the visible entity, and stop reconnects from refetching unchanged data. Must not drop, reorder, or delay visible updates past 1 frame. One small PR per fix, tagged "NRT", with before/after counts. Don't stop until you hit the target or prove a hard floor.
```

### 18. Decoded images & GPU RAM
Catches what #1 (`NBR`) and JS heap miss: compressed 100 KB images decoding into 48 MB GPU bitmaps, hidden video decoders, and heavy blur layers.
```
Build a browser benchmark opening your heaviest media/list <screens> and measuring renderer + GPU process RSS (MB), decoded image pixel bloat (naturalWidth*naturalHeight vs rendered physical pixels accounting for DPR), active off-screen video/GIF decoders, and compositor layer count. Target: 60% less renderer + GPU process RAM, 0 images decoded >2x their rendered physical pixel size, and 0 off-screen videos or animations decoding while hidden. Serve right-sized thumbnails, pause or unload off-screen media, and cut gratuitous backdrop-filter/will-change layers without degrading retina crispness. One small PR per fix, tagged "NMP", with before/after MB and counts. Don't stop until you hit the target or prove a hard floor.
```

## Closing the loop

### 19. Fix what real users actually hit
If your app does not collect field telemetry yet, add a lightweight reporter
first: long frames >100 ms with script name, session age, open-window count,
RAM, and basic device/network facts.
```
Read an exported, anonymized real-user telemetry dump (long frames with script names, slow inputs, high-RAM or multi-window sessions, slow routes, reconnect bursts — never live prod directly). Build a scoreboard ranked by users hit x worst p95/max delay, split by low-end machines, long sessions, and multi-window users. For each of the top <5-10> culprits, first reproduce it on a seeded local stack with a failing regression guard, then fix it in one small PR tagged "NRU" with measured local before/after and the exact prod metric expected to drop after deploy. Don't stop until the top <N> culprits are fixed or proven to be external/hardware floors.
```

## Background work

### 20. Background job load
Prompts 1–19 watch the user's screen. This one watches what runs when nobody is looking: schedulers, automations, sync loops.
```
Measure what the background jobs cost per hour on a seeded local stack (<N> busy accounts, <third-party API> mocked, LLM stubbed; never prod, the real <third-party API> or paid APIs). Per job and per timer: CPU seconds, event-loop lag, DB queries and write time, <third-party API> calls, LLM calls and tokens, and wake-ups that end doing nothing. Build a scoreboard sorted by cost. Target: half the CPU and half the <third-party API> calls the jobs use per hour, with <main user flow> no slower while they run. Cut no-op wake-ups, polling that could react to events, repeated reads of the same data, <third-party API> calls two jobs both make, and LLM calls whose output gets thrown away. Must not change what the jobs do: same <outputs> to the same <recipients> in the same time windows (diff the output log before/after on the same seed). No duplicate sends. Never throttle <user-triggered writes>. Keep <NEVER_BREAK invariants>. One small PR per fix, tagged "NAL", with before/after counts and a count test guard. Don't stop until you hit the target or prove the rest is needed.
```

## Repo and workspace

### 21. Smaller fresh checkouts
```
Build a repeatable measurement script first: create a fresh disposable git worktree of <default branch>, run the normal post-checkout setup, and list MB and file count per directory (tracked files, dependencies, build caches, venvs). Target: 90% smaller fresh checkout and zero duplicated dependency trees across worktrees. Audit every reference in code, tests, CI, scripts and docs before untracking or moving anything. Consider sparse checkout, binary compression or dedupe, and shared installs. Never rewrite git history or delete other worktrees. One small PR per fix, tagged "NWT", with before/after MB and file counts, plus a cheap CI size guard. Don't stop until you hit the target or prove the rest is irreducible.
```

## Agent work and cleanup

Prompts 22 and 25 produce a list before they change anything. Check that list
yourself before you let 25 close things.

### 22. Junk code
The 10% is a first guess; reset it from the first scoreboard.
```
Audit <source dirs> for junk an LLM left behind: try/catch that swallows errors, wrappers that only forward, fallbacks for cases that can't happen, duplicate helpers, unused exports/params/flags, dead branches, re-checks of already-typed data, copy-pasted blocks. Search the repo per pattern; have two skeptics check each hit. First output, no PRs yet: a scoreboard per pattern with hits, files, lines safely deletable, risk, and every real bug spotted alongside. Then delete in themed PRs tagged "NJC": net lines down, behaviour unchanged, related tests green, full suite green per batch. Real bugs get their own small PRs tagged "NJC BUG". Skip tests (prompt 3). Target: 10% fewer non-test lines, or prove the rest is needed.
```

### 23. Agent time-wasters
Agent logs can hold passwords and customer data, and Neon sends what it reads
to Google. To limit that, have a local script or Claude do the reading step and
hand Neon only the scoreboards.
```
Read 30 days of coding-agent history on this machine, read-only. Script first, no model on raw logs: per session pull every tool call with its duration, tool errors, hook denials, the same command retried, questions to the owner, and waits (test queue, busy machine, quota). Three scoreboards, each sorted by total minutes lost: (1) blocked or slowed for a silly reason, by cause; (2) waiting on compute, by cause, with how to use less; (3) slow tool calls, by command: count x median, and worst duration. Each row: 3 real examples, the rule/hook/skill/tool behind it, smallest fix. Never print secrets found in logs. Then fix: top 10 slow commands 10x faster or floor proven; top 15 silly blocks fixed or shown to be a wanted gate. Repo fixes are small PRs tagged "NAF" with before/after seconds. Fixes to global rules or hooks are a patch file for the owner to review, never applied by you.
```

### 24. Failures become evals
Run after 23; it needs that list.
```
Take the top recurring agent failures from the NAF list. For each, build a replay case: same repo commit, agent instructions, skills, hooks and task prompt, in a throwaway worktree, with a pass/fail check a script can run. First confirm each case still fails the way it did for real (2 of 3 runs). Then change only rules, skills, hooks and tool docs to raise the pass rate; rerun the whole set after every change so one fix can't break another case. Run each case at medium and high thinking level and report where medium is enough. Target: 10+ cases, pass rate from baseline to 90%+, none regressed. PRs tagged "NEV" with before/after pass counts.
```

### 25. Close what's dead
```
List everything open and stale: PRs, issues, remote and local branches, worktrees, scheduled tasks. First output, change nothing: a table per kind with count, age, and a verdict per item (merged / superseded / abandoned / still live) with the proof (merge commit, newer PR, last commit date). Stop there until the owner OKs the table. Then close only the proven-dead: branches whose commits are in main (match squash merges by their PR), PRs superseded by a merged one (comment the link), clean worktrees with no unpushed work (never force). Anything with unmerged work and no newer PR stays, listed for the owner. Target: 0 merged branches left, every open PR under 7 days old or listed with a reason. Tag "NCU".
```

## Under load

### 26. Render blast radius
Prompt 13 owns input latency; this one owns render counts and component splits.
```
Build a render-profiler scoreboard on <main screen> with heavy seeded data (<N> rows, desktop + phone): components rendered and commit ms per interaction, for <main input> keystroke, list-search keystroke, row hover, incoming live update (active vs other <entity>), and opening <main modal>. Target: each interaction renders only its own subtree. Make the text input its own leaf, memoize list rows with stable props and callbacks, and stop parent updates from re-rendering siblings. Add a cheap render-count guard test per interaction that fails on base where base over-renders. One small PR per fix, tagged "NRB", with before/after counts. Don't stop until you hit the target or prove a floor.
```

### 27. Server contention and backpressure
```
Measure server contention on a seeded stack with <external API> mocked, while background jobs, bulk imports, a concurrent database write lock, and a slow or wedged upstream run alongside users opening <main screen> and bursts of media requests. Scoreboard: event-loop lag, wait time for a worker thread or connection, rejected requests, duplicate upstream fetches per cache key, and live-event queue depth, dropped events and oldest age. Target: user p95 within 1.2x of idle, 1 upstream fetch per cache key per account at a time, and 0 dropped events under burst (or prove clients recover them). Expose queue counts on an admin health endpoint without weakening auth. No big async rewrite unless this scoreboard proves thread wait dominates. One small PR per fix, tagged "NRL", with before/after numbers. Don't stop until you hit the target or prove a floor.
```

### 28. End-to-end submit latency
```
Benchmark the full path of <main user action, e.g. sending a message or saving a report>, in every variant users have (plain, with media, <others>), both idle and while background jobs run, with <external API> mocked. Measure each hop: click -> optimistic paint -> server ack -> live-update reconciliation, plus retry and failure recovery. Target: optimistic paint <16 ms, zero queueing behind background jobs, p95 server overhead <25 ms (excluding the mocked API's delay), and 0 double submits, 0 lost submits, 0 duplicates when the live update beats the server ack. Add guard tests for submit-under-load and live-update-before-ack. One small PR per fix, tagged "NSL", with before/after ms. Don't stop until you hit the target or prove a floor.
```

### 29. Clashing jobs and timers
Prompt 20 measures what background jobs cost; this one checks that they don't
trip over each other.
```
Run 7 virtual days on a seeded stack (2+ accounts sharing <entity> ids, <external API> mocked, LLM stubbed) through the real event -> scheduler -> job path, with a virtual clock. Replay the same seed with events in both orders, stall jobs before they take a lock and before they send, cross midnight and DST, retry and restart mid-job. Collide every pair of jobs that can act on the same <entity>, and each job against a human acting at the same moment. Scoreboard per clash: expected vs actual <outputs> in order, which job owned it, due-to-fire delay, lock and cooldown state. Target: 0 duplicates, lost outputs, stolen live locks, stale delayed fires, quiet-hour or pause violations, stuck jobs or cross-account leaks. Fix only coordination (lock owners, stale job tokens, ownership checks, cooldowns); never change intended timing or <NEVER_BREAK invariants>. Keep the smallest failing seed per bug as a deterministic, no-sleep guard test. One small PR per fix, tagged "NAC". Don't stop until every clash is clean.
```
