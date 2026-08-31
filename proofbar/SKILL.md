---
name: verify-system
description: Verify code and running systems with a proof bar.
version: 0.1.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [verification, testing, proof, checklist, qa]
    related_skills: [dogfood, requesting-code-review, pstack-validate]
---

# Verify System

Drive a running app or codebase to a standard of proof a skeptical reviewer would accept — not "look, it opens." Adapted from the Atlas verification-skill methodology (poteto/verification-skill-example) and generalized to Hermes tools. The point is process predictability: the same checklist runs every time so the agent doesn't forget or miss a path.

## When to Use

- User asks to "verify," "test," "check it works," "prove it," "make sure it runs," or "confirm nothing is broken."
- After building/editing code, before declaring it done.
- After a deploy, a config change, or a system restart — confirm the running system actually reflects the change.
- Before shipping, merging, or handing off work.
- **Don't use for:** exploratory QA hunting for new bugs (use `dogfood`); pre-commit security review (use `requesting-code-review`); deciding whether an idea is worth building (use `pstack-validate`).

## Prerequisites

- The thing to verify must be reachable: a running dev server / app, or a codebase on disk.
- Know the expected behavior — what "correct" looks like. If you don't, ask before verifying.
- For a running app, pick the right driver: `computer_use` (desktop app), `browser_exec` / `drive_preview` (web app), or `terminal` (CLI / server).

## The Proof Bar

Do NOT submit "it opens" or "it ran without error" as proof. A proof must:

1. **Exercise the real user path** — drive the actual UI/CLI the way a user would, not internal handlers.
2. **Show the observable result** a skeptical reviewer would accept — the trigger AND the stable end state in the same run.
3. **Verify side effects, not just pixels** — DOM attributes, clipboard, network/RPC log, file contents, DB state, or a reload / switch-away round trip.
4. **Run against a fresh build** — evidence against a stale bundle is not evidence. Rebuild/restart first.

## Procedure

### Phase 1 — Establish the baseline

1. **State what "correct" is.** Write down the acceptance criteria before touching anything. Each must be checkable.
2. **Confirm the build is fresh.** Rebuild, restart, or reload the thing under test. Note the version/commit you're verifying.
3. **Run a health check first.** For a server: hit its health endpoint. For a desktop app: confirm it's running and responsive. For code: confirm it builds/imports.

### Phase 2 — Code verification (does it run?)

Run these in order; each is a gate. Stop and fix before moving on.

- [ ] **Build / compile** succeeds (no errors, no new warnings).
- [ ] **Tests** pass — run the project's test command. If none exist, say so explicitly rather than skipping silently.
- [ ] **Lint / type-check** passes (if the project has it).
- [ ] **Entry point runs** — the actual command a user runs starts without crashing.
- [ ] **Smoke the happy path** — the primary feature works end to end.
- [ ] **Exercise the edge paths** the change can affect: success / cancel / error / empty / persistence. Don't just test the sunny path.

### Phase 3 — Running-system verification (does it behave?)

Drive the live system through the user-visible path:

- [ ] **Navigate the real path** — click/type through the UI the way a user would, or run the CLI commands a user would.
- [ ] **Wait on observable end states**, not fixed sleeps. Poll for the state you expect (element appears, status changes, file written) with a timeout.
- [ ] **Check side effects** — after the action, verify the downstream effect: a row in the DB, a file on disk, a network request logged, a value in the DOM, clipboard contents.
- [ ] **Test persistence** — reload / switch away and back; confirm state survived.
- [ ] **Capture evidence** — a screenshot, a log excerpt, a file diff, or a terminal transcript that shows the trigger and the end state together.

### Phase 4 — The "did I miss anything" sweep

Walk this checklist before declaring done. If any box is unchecked, either verify it or explicitly state why it's out of scope.

- [ ] Every acceptance criterion from Phase 1 is met and evidenced.
- [ ] Both happy path AND at least one failure/edge path exercised.
- [ ] Side effects verified (not just UI pixels / exit code 0).
- [ ] Persistence / reload behavior checked where relevant.
- [ ] The exact thing the user asked about is what got verified (not a proxy).
- [ ] Numbers/claims in my report are double-checked against real output — no fabricated results.
- [ ] If something couldn't be verified, it's reported as a blocker, not papered over.

## Pitfalls

- **"It ran without error" is not proof.** A command exiting 0 proves nothing about behavior. Show the output.
- **Fixed sleeps lie.** Streaming/async is non-deterministic. Wait on the observable end state, not `sleep 3`.
- **Stale build.** Verifying an old bundle wastes the whole run. Rebuild first.
- **Testing the sunny path only.** The bug is usually in the cancel/error/empty path.
- **Fabricating evidence.** If a tool fails or a network call blocks, say so and try an alternative. Never invent output.
- **Verifying a proxy.** Confirming "the server started" when the user asked "does the payment flow work" misses the point. Verify the exact thing asked.
- **Class-selector fragility.** Prefer ARIA labels, `data-*` attributes, and stable refs over brittle CSS classes when driving a UI.

## Verification

The skill worked if: every acceptance criterion is either evidenced by real tool output or explicitly marked out of scope, and the final report shows the trigger + end state for the user path, not just "it works."

## Deliverable — the report (required)

The point of this skill is to **minimize human verification in the loop**. A human stops re-checking the agent only when they can trust it at a glance. So every verification MUST end with a standardized report, filled from `templates/report.md`:

- **Evidence table** — every check is PASS/FAIL with the command/file/output that proves it. No "looks good."
- **"Not verified / gaps" list** — mandatory and honest. An empty list means "I verified everything"; a human trusts that *because* the list is always filled honestly when there are gaps.
- **Spot-check commands** — the 2–3 commands a human would run to independently confirm the headline result, so their review is a 30-second skim, not a re-test.

**The trust rule:** one fabricated PASS destroys trust permanently — the human re-verifies everything forever. Never invent evidence; report gaps honestly instead.

## Worked Examples

For concrete weak-vs-strong proof comparisons across web apps, CLIs, config changes, desktop apps, and data pipelines, read `references/examples.md`.
