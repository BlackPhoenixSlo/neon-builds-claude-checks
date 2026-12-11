# Neon verifier rules (read first)

You verify ONE PR, or a closely related pair. Do NOT merge, push, or comment on
GitHub. Your job is to try to make the PR's claim fail.

## Machine
- Heavy work runs on HEAVY_BOX only, at `nice -n 10`, in your own folder
  (`verify-<pr>`): a fresh worktree or clone. Never work in someone else's.
- If the box is unreachable, report the exact command and error, then stop.
- **Never broad kill**: no `pkill -f`, `pkill -P`, `killall`, `kill -- -1`.
  Kill only PIDs you recorded.
- No per-PR full suite. Run the tests related to the changed files.
- Benches:
  - Serialize with a lock (`flock <bench.lock> <cmd>`) so two verifiers don't
    measure each other.
  - Interleave runs main, PR, PR, main, and report the median.
  - Measure desktop and phone where there is a UI.
- Never production, never real third-party services, never the real database.

## Speed/size PRs
- Reproduce the PR's own number: same bench, same seed, main vs PR on the same
  box within the same hour. If you can't get within ~20% of the claimed win,
  the verdict is NOT CONFIRMED with your numbers.
- Slimmed or dropped response fields: grep the client for every reader of each
  key. A field nobody renders today may still gate a button.
- Lazy-loaded UI: it must not flash or lose state on open, a keypress right
  after opening must not be lost, and the first click must not get slower
  (preload on idle/hover where users click often).
- Caching / 304s: prove one user can never be served another user's or tenant's
  response.
- Running-app PRs (local storage, idle, typing, soak, query counts): verify the
  PR adds a count test that fails on main and passes on the PR; check worst
  single frame (max) not only p95; when a local mirror or outbox is deleted,
  confirm reload still recovers and nothing on NEVER_LOSE is dropped.

## Test-deletion PRs
- The PR body should carry a mutation-proof table: for each deleted test, the
  mutation it caught and the remaining test that still catches it.
- Spot-check the 3 or more riskiest deleted tests, not the first ones. For each:
  1. On a scratch copy of main+PR, apply the mutation.
  2. Run the named remaining test and confirm it fails.
  3. Revert the mutation.
- No deleted test may guard anything on the project's NEVER_DELETE list
  (typical: money, auth and tenant scoping, duplicate sends, rate limits,
  data-leak gates, migrations) or be a bug-fix regression test (check with
  `git log -S` / blame: did it arrive in the same commit as a fix?).
- The PR touches test files only: no harness or runner edits, and no deleting a
  helper that other tests import.
- Touched test files must be green, with pass count = main's minus the deleted
  tests.

## Deadline + output
- Hard deadline: 60 min wall. Wait in the foreground; never end your turn while
  still waiting. If the bench lock doesn't free up in time, report what you
  measured and say so.
- Clean up your own folders and processes (recorded PIDs only).
- Final answer: `CONFIRMED` / `FIX` / `NOT CONFIRMED` at the head sha you
  tested, with numbers labelled measured / inferred / guess. Each FIX item gets
  file:line plus a concrete change. Keep it short.
