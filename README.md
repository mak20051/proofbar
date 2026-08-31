# Proofbar

**Verify code and running systems to a standard a skeptical reviewer would accept — not "look, it opens."**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Proofbar is a [Hermes Agent](https://hermes-agent.nousresearch.com/docs) skill that turns verification from a coin-flip into a repeatable discipline. It forces the agent to prove its work with real evidence, check the edge paths, and hand back a standardized report a human can trust at a glance — so you spend 30 seconds skimming instead of re-testing everything yourself.

> **Goal:** minimize human verification in the loop. A human stops re-checking the agent only when they can trust it at a glance.

## Why it exists

Smarter models are *more* confident, not *more* thorough. The failure mode of a weak model is obvious ("I couldn't run it"). The failure mode of a strong model is subtle: it confidently reports success, having verified only the sunny path, or having *inferred* the result instead of *observing* it.

Proofbar is the guardrail against confident fabrication. It's a **discipline lock** — the same checklist runs every time, regardless of how smart or how rushed the agent is.

## Use cases

Proofbar applies anywhere "did it actually work?" matters. Common scenarios:

| Scenario | What proofbar forces you to prove |
|----------|-----------------------------------|
| **After building/editing code** | It builds, tests pass, the entry point runs, and the edge paths (cancel/error/empty) behave — not just the sunny path. |
| **After a deploy or config change** | The *new* state is live (fresh PID, new port serving, old one dead) — not "the server is running." |
| **A web app feature** | The real user path works end to end, the side effect landed (DB row, network call, DOM state), and it survives a reload. |
| **A CLI tool / script** | The output is correct against known input, and flags like `--dry-run` actually gate writes. |
| **A data pipeline / ETL** | Output matches the expected transformation, and empty/malformed input is handled without crashing. |
| **A desktop app** | Keyboard shortcuts and UI flows work via the real path, with the side effect and persistence verified. |
| **Before shipping / merging / handoff** | Every acceptance criterion is evidenced or explicitly marked out of scope — nothing silently skipped. |

## The Proof Bar

Do NOT submit "it opens" or "it ran without error" as proof. A proof must:

1. **Exercise the real user path** — drive the actual UI/CLI the way a user would, not internal handlers.
2. **Show the observable result** a skeptical reviewer would accept — the trigger AND the stable end state in the same run.
3. **Verify side effects, not just pixels** — DOM attributes, clipboard, network/RPC log, file contents, DB state, or a reload / switch-away round trip.
4. **Run against a fresh build** — evidence against a stale bundle is not evidence.

## The 4-phase procedure

1. **Baseline** — state what "correct" is, confirm a fresh build, health-check first.
2. **Code verification** — build, tests, lint/type-check, entry point, happy path, edge paths (success/cancel/error/empty/persistence).
3. **Running-system verification** — drive the real path, wait on observable end states (not fixed sleeps), check side effects, test persistence, capture evidence.
4. **"Did I miss anything" sweep** — a final checklist that forces the agent to verify each box or explicitly mark it out of scope.

## The deliverable: a report a human can trust at a glance

The point is to **minimize human verification in the loop**. Every verification ends with a standardized report (`templates/report.md`):

- **Evidence table** — every check is PASS/FAIL with the command/file/output that proves it. No "looks good."
- **"Not verified / gaps" list** — mandatory and honest. An empty list means "I verified everything"; a human trusts that *because* the list is always filled honestly when there are gaps.
- **Spot-check commands** — the 2–3 commands a human would run to independently confirm the headline result.

**The trust rule:** one fabricated PASS destroys trust permanently. Never invent evidence; report gaps honestly instead.

## Installation

Copy the `proofbar/` skill directory into your Hermes skills folder:

```bash
# user-local skills
cp -r proofbar ~/.hermes/skills/software-development/
```

Then start a new session (the skill loader caches at session start).

## Usage

Ask naturally — the skill auto-triggers on "verify," "test," "check it works," "prove it," "make sure it runs," "confirm nothing is broken." Or invoke it explicitly: *"Use the proofbar skill on this."*

## Contents

```
proofbar/
├── SKILL.md                 # the proof bar, 4-phase procedure, report deliverable
├── references/
│   └── examples.md          # 8 weak-vs-strong proof examples (web, CLI, config, desktop, ETL, DB, API, cron)
└── templates/
    └── report.md            # the standardized verification report
```

## License

MIT

---

*Adapted from the Atlas verification-skill methodology (poteto/verification-skill-example), generalized to Hermes Agent tools.*
