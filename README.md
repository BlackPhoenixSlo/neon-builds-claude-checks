# Neon builds, Claude checks

A Claude Code skill for running long, autonomous **Gemini 4 Neon** optimisation
runs safely: Neon opens the PRs, a separate **Claude** verifier re-measures
every claim, and only confirmed PRs get merged.

Plus [twenty-nine prompts](prompts.md) to point it at: wire bytes, page-open time,
bundle size, slow queries, cold start, third-party calls, test-suite speed,
deleting useless tests — plus running-app lag (local storage writes, idle work,
typing frames, 4-hour/multi-window soak, DB query counts, extra state copies,
live-event bursts, decoded media RAM, and real-user telemetry hunts).

## Why two models

Neon will grind on one number for hours and try things other models won't. It
also reports wins that don't reproduce and occasionally removes something that
mattered. On one production web app, a day of runs (dozens of PRs) went like this:

- Confirmed and merged: SSE traffic −56% bytes, main-screen payload −14%,
  a slow test group 4.3x faster, a route's JS −32 KB gzipped.
- Rejected by the verifier: a "speedup" that measured 19% slower, a "byte
  saving" that saved zero bytes, a slimmed API response that would have hidden
  a button, a code-split that dropped a keypress in 9 of 32 trials, and test
  "cleanup" PRs that deleted the only tests guarding payment limits.

None of the rejected ones looked wrong in the PR description.

## How it works

```
you ── target + number ──▶ Claude (orchestrator)
                              │ launches, in its own worktree
                              ▼
                        Gemini 4 Neon ──▶ PRs tagged e.g. "NBR" (never merges)
                              ▲                    │
              findings (FIX)  │                    ▼  hourly
                              └──── Claude verifier per PR:
                                    re-measure · related tests · diff review
                                    CONFIRMED ─▶ merge at the tested sha
```

After every ~4 merges the full test suite runs once on main, because confirmed
PRs can still break each other.

## Install

```sh
git clone https://github.com/BlackPhoenixSlo/neon-builds-claude-checks
cp -r neon-builds-claude-checks/skills/neon-run <your-repo>/.claude/skills/
```

Then open `SKILL.md`, fill section 0 (heavy box, test commands, invariants,
never-delete list), and tell Claude: **"run neon: 50% fewer bytes on the wire"**.

## Needs

- Claude Code (orchestrator + verifiers).
- Gemini 4 Neon, via a Google AI plan. Neon is in Pro; Ultra only buys more
  usage, which long runs do eat.
- A harness that can start a Gemini thread in a git worktree, message it, and
  run a prompt hourly. The skill is written for
  [T3 Code](https://github.com/pingdotgg/t3code) with Antigravity linked; the
  three tool names are easy to swap.
- `gh` CLI, and somewhere to run builds and benches that isn't your laptop.

## Files

- [skills/neon-run/SKILL.md](skills/neon-run/SKILL.md): pick, launch, watch, merge.
- [skills/neon-run/brief-template.md](skills/neon-run/brief-template.md): what Neon is told.
- [skills/neon-run/verifier-rules.md](skills/neon-run/verifier-rules.md): how a PR gets confirmed or rejected.
- [prompts.md](prompts.md): twenty-nine targets.

MIT.
