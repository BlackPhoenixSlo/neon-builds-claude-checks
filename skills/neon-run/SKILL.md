---
name: neon-run
description: Gemini 4 Neon builds, Claude rechecks. Launch one or two long Neon runs (own thread, max thinking, own git worktree) on a measurable target, then an hourly Claude watcher spawns one verifier per PR that re-measures the claim and merges only what is CONFIRMED. Use when the user says "neon", "run neon", "Gemini does it and Claude checks", or picks a speed / size / test-cleanup target for a long autonomous run.
---

# Neon run: Neon works, Claude rechecks

Neon writes PRs; it never merges. The launching Claude thread is the only
merger, and it merges a PR only after a separate Claude verifier re-measured it.

Why two models: Neon is bold and tireless on long optimisation runs, but its
claimed numbers are often optimistic and it sometimes cuts something that was
load-bearing. A fresh verifier that reproduces the number and hunts for what
was lost catches both.

## 0. Project config (fill once, keep in this file)

- HEAVY_BOX: where builds, benches, browsers and full test suites run
  (`ssh <host>`, or "local" if the laptop can take it).
- FULL_SUITE: the one command that runs the whole test suite.
- RELATED_TESTS: the command that runs only tests touching changed files
  (e.g. `vitest related --run <files>`, `pytest <file>`).
- INVARIANTS: behaviours no PR may break (see brief-template.md, APP RULES).
- NEVER_DELETE: test areas a cleanup run may not touch (verifier-rules.md).
- The tool names below are T3 Code's (`t3_thread_launch`, `schedule_task`,
  `t3_thread_send`). Any harness that can start a Gemini thread in a worktree,
  message it, and run a prompt on a timer works the same way.

## 1. Pick the run

- One hard numeric target per run ("50% fewer bytes on the wire", "5x faster
  page open", "suite wall time halved"). No target, no run.
- At most 2 Neon runs at once (merge conflicts + quota).
- Each run gets a short TAG (3 letters, e.g. NBR, NJS); every PR title and body
  carries it.
- Before writing the brief: `git log --first-parent --since=10.days origin/main`
  for earlier PRs on the same target, and list them as "already done, don't redo".
- Ready-made targets: [prompts.md](../../prompts.md).

## 2. Launch (one new thread per run)

`t3_thread_launch`:
- title `Neon <n>: <target> (<TAG>)`
- modelSelection `{instanceId:"antigravity", model:"gemini-4-neon", options:{thought_level:"xhigh"}}`
- runtimeMode `full-access`, workspaceStrategy
  `{type:"worktree", baseRef:"origin/main", startFromOrigin:true}`
- message = [brief-template.md](brief-template.md) with the slots filled. The
  brief must stand alone: Neon sees nothing else.

Then create `.scratch/neon-<runs>/watch.md` (thread ids, launch time, "PRs
seen") and copy [verifier-rules.md](verifier-rules.md) next to it.

Don't send the Neon thread anything off-topic during the run (it stops early).
Only send it review findings and rule corrections.

## 3. Watcher (hourly, bound to the launching thread)

`schedule_task` bound to the current thread, every 60 min. The prompt is the
steps below with the thread ids filled in.

1. Read each Neon thread. Correct anything off-rules: heavy work on the wrong
   machine, touching prod or real third-party services, broad `pkill`, merging
   itself. Status completed with no FINAL REPORT means the stream closed
   mid-run → send "continue the task from where you stopped".
2. New PRs, and PRs with a new head (`gh pr list --search "<TAG> in:title"`):
   spawn one verifier subagent per PR, all in one message. Its brief:
   - read `.scratch/neon-<runs>/verifier-rules.md`;
   - re-measure the PR's claim on HEAVY_BOX;
   - run RELATED_TESTS;
   - review the diff against the repo's review rules;
   - check the measured / inferred labels in the PR body.

   Give the verifier the PR, not your opinion of it. Re-checks after a fix: give
   it the old head and the new head (`git range-diff`) and the exact items you
   asked for.
3. CONFIRMED and mergeable → `gh pr merge N --merge --match-head-commit <full sha>`
   (the sha the verifier tested, so a late push can't slip in unverified).
   FIX or NOT CONFIRMED → send the findings (file:line plus the change) to the
   owning thread. A one-line fix may be made directly on the PR branch.
   After every ~4 merges, run FULL_SUITE once on a clean checkout of main.
   Red → find the PR, then fix or revert it.
4. Append one tick to watch.md every run (PRs seen, verdicts, what was sent).
5. Done when every thread gave its FINAL REPORT and every TAG PR is merged or
   closed. Then append a final tick, report in 2 sentences (target
   before → after, measured) and delete the watcher.
   Don't deploy from here: ship the batch through your normal release path.

## Gotchas (all hit in real runs)

- No per-PR full suite: it queues up and stalls everything. Related tests per
  PR, one batched full suite per ~4 merges.
- A verifier can end its turn while still waiting on a bench or a suite.
  Resume that same agent; don't spawn a new one.
- Red tests in a batch suite on a loaded box are often load flakes: rerun the
  file alone before blaming a PR.
- Merged PRs break each other's tests (one moves code another test greps for).
  The batch suite is what catches it; fix those yourself in a small PR.
- Benchmarks from two runs on a busy box lie. Interleave main, PR, PR, main and
  take the median.
- A risky runtime feature (new cache or resize path) ships behind a kill switch
  and goes to the lowest-stakes environment first.
- Test-deletion runs: every deleted test needs a mutation-proof row in the PR
  body. The verifier spot-checks the riskiest 3 or more.
