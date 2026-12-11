Read AGENTS.md / CLAUDE.md first; its rules bind you.

TASK (<n>): <what to measure first, on which path>. Target: <hard number>. <What to cut/fix>. Measure on a seeded local stack with mocked third-party services, never production. One small PR per fix, title+body tagged "<TAG>", each with a measured before/after. Don't stop until you hit the target or prove the rest is irreducible.

Why: <real numbers or the reason, labelled measured/inferred>.

Already done on main (read these first, don't redo): <PR list from git log>. Bench to reuse/extend: <path>.

MACHINE: heavy work (app stacks, browsers, builds, full suites) only on <HEAVY_BOX>: `<how to get there>`, `nice -n 10`, your own folder under <scratch dir> (never touch other folders there). Full suite: `<FULL_SUITE>`. NEVER broad pkill/killall/pkill -f: kill only PIDs you recorded. Box unreachable → stop, report the exact command + error, never fall back to another machine.

APP RULES: <INVARIANTS, one line each. Examples: never send a user-visible message twice; background reads never change state; never touch prod or the real database; never call the real <third-party API>, use the mock; new flags default ON; check desktop + phone>.

SHIP: branch + PR per fix. Do NOT merge; the launching Claude thread verifies and merges. Label every claim measured / inferred / guess. Messages from the launching thread are review findings: fix them on the PR branch and push.

FINAL REPORT: 2 sentences max (<metric> before→after, measured; what's left), then PR URLs with each one's measured delta.
