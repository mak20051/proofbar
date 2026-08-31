# Verification Report

Fill this out at the end of every verification. Its purpose is to make human review a **30-second skim**, not a re-test. A human should be able to trust the report without re-running anything.

---

## Verification Report — <what was verified>

**Date / build verified:** <version, commit, or build id>
**What "correct" means:** <the acceptance criteria, restated>

### Evidence table

| # | Check | Result | Evidence (command / file / output) |
|---|-------|--------|-------------------------------------|
| 1 | Build / compile | PASS / FAIL | `...` |
| 2 | Tests | PASS / FAIL | `...` |
| 3 | Lint / type-check | PASS / FAIL | `...` |
| 4 | Entry point runs | PASS / FAIL | `...` |
| 5 | Happy path | PASS / FAIL | `...` |
| 6 | Edge: cancel | PASS / FAIL | `...` |
| 7 | Edge: error | PASS / FAIL | `...` |
| 8 | Edge: empty | PASS / FAIL | `...` |
| 9 | Persistence / reload | PASS / FAIL | `...` |
| 10 | Side effect verified | PASS / FAIL | `...` |

### Not verified / gaps

- [ ] <item> — <why: blocker, out of scope, needs human decision>

### How to spot-check (only if the human wants to)

The 2–3 commands a human would run to independently confirm the headline result:
```
<command 1>
<command 2>
```

---

## Rules for filling this out

1. **Every row is PASS or FAIL with evidence.** No "looks good" or "seems fine." If you can't produce evidence, it goes in "Not verified," not in the table.
2. **The "Not verified" list is mandatory and honest.** An empty list means "I verified everything." A human trusts that *because* the list is always filled honestly when there are gaps.
3. **Never fabricate evidence.** If a tool failed or a network call blocked, say so and try an alternative. A fabricated PASS destroys trust permanently — one lie and the human re-verifies everything forever.
4. **The spot-check section is short.** If the human has to run more than a few commands to trust you, the report failed its job.
5. **Numbers are double-checked against real output.** No mental math, no inferred counts — read them back from the tool result.
