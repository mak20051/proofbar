# Worked Examples

Concrete applications of the proof bar. Each shows the **weak proof** (what a lazy agent submits) vs. the **strong proof** (what a skeptical reviewer accepts).

---

## Example 1 — A web app feature: "user can save a note"

**Weak proof:** "I clicked Save and it worked." / "The server returned 200."

**Strong proof:**
1. `browser_exec` → navigate to the app, open a new note, type text.
2. Click **Save**.
3. **Wait on the observable end state** — poll until the "Saved" indicator appears (not `sleep 3`).
4. **Verify the side effect** — `js()` to read the DOM for the saved note's id, OR check the network log for the POST to `/api/notes`, OR query the DB for the row.
5. **Test persistence** — reload the page, confirm the note is still there.
6. **Capture evidence** — screenshot showing the note + saved state, plus the network/DB proof.

---

## Example 2 — A CLI tool: "the `--dry-run` flag doesn't write files"

**Weak proof:** "I ran `tool --dry-run` and it exited 0."

**Strong proof:**
1. `terminal` → run `tool --dry-run` against a temp dir.
2. Show the **stdout** — the dry-run report listing what *would* change.
3. **Verify the side effect (absence)** — `search_files` / `read_file` to confirm **no** files were actually created or modified in the target dir.
4. Run the same command **without** `--dry-run` and confirm files *do* change — proving the flag is what gates the write, not a coincidence.
5. Capture both transcripts side by side.

---

## Example 3 — A config change / restart: "the new port is live"

**Weak proof:** "I restarted the server and it's running."

**Strong proof:**
1. `terminal` → confirm the **fresh** process is up (new PID, new start time — not a stale one).
2. Hit the **new** port's health endpoint and show the response.
3. Confirm the **old** port is no longer serving (connection refused) — proves the change actually took effect, not that both are running.
4. Check the config file / env var that drives the port is the value you set.
5. Capture the health-check output.

---

## Example 4 — A desktop app: "the keyboard shortcut opens a new session"

**Weak proof:** "I pressed the shortcut and a window appeared."

**Strong proof:**
1. `computer_use` → capture the app, note the current state (no session open).
2. Press the registered chord (e.g. `Meta+KeyN`).
3. **Wait on the observable end state** — poll the AX tree until a new-session element appears.
4. **Verify the side effect** — read the AX tree / DOM for the new session's id, or check the app's log for the session-created event.
5. **Test persistence** — switch away and back; confirm the session is still there.
6. Capture a screenshot showing the new session open.

---

## Example 5 — A data pipeline / script: "the ETL produced correct output"

**Weak proof:** "The script ran and printed 'done'."

**Strong proof:**
1. `terminal` → run the ETL against a **known small input**.
2. **Verify the output file** — `read_file` the result and check it against the expected transformation (row count, values, schema).
3. **Check the edge path** — feed an empty input and a malformed row; confirm the script handles both (empty output, clear error) without crashing.
4. **Verify idempotency / persistence** — run it twice; confirm the second run doesn't duplicate or corrupt.
5. Capture the input, output, and any error logs.

---

## Example 6 — A database migration: "the schema change applied cleanly"

**Weak proof:** "I ran the migration and it said 'done'."

**Strong proof:**
1. `terminal` → run the migration against a **copy** of the DB (never the live one first).
2. **Verify the schema** — query the DB for the new table/column/index and show it exists.
3. **Verify the data** — confirm existing rows survived and any backfill produced the expected values.
4. **Test the rollback** — run the down-migration and confirm the schema returns to the prior state.
5. **Check the edge path** — run the migration twice; confirm it's idempotent (no duplicate columns/errors).
6. Capture the migration output and the schema queries.

---

## Example 7 — An API endpoint: "POST /api/notes returns 201 and persists"

**Weak proof:** "I hit the endpoint and got a 201."

**Strong proof:**
1. `terminal` → `curl` the endpoint with a known payload.
2. **Verify the response body** — show the returned object has the expected id and fields (not just the status code).
3. **Verify the side effect** — query the DB / list endpoint to confirm the record actually persisted.
4. **Check the edge paths** — send an empty body (expect 400), a malformed payload (expect 422), and an unauthorized request (expect 401).
5. **Test persistence** — re-fetch the record after a moment; confirm it's still there.
6. Capture the request, response, and the DB/list confirmation.

---

## Example 8 — A scheduled job / cron: "the job ran and did its work"

**Weak proof:** "The cron fired and the log shows it ran."

**Strong proof:**
1. `terminal` → trigger the job manually (or wait for the schedule) with a known input.
2. **Verify the side effect** — check the output file, DB row, or notification that the job was *supposed* to produce.
3. **Check the edge path** — run it with no input / empty queue; confirm it handles the empty case without erroring.
4. **Verify idempotency** — run it twice; confirm it doesn't double-send or double-write.
5. **Test the schedule** — confirm the cron entry is correct and the job actually fires on time (not just that it *can* run).
6. Capture the job log and the side-effect proof.

---

## Common thread

Every strong proof answers three questions a reviewer would ask:

1. **Did you drive the real path?** (not a mock, not an internal handler)
2. **What observable result proves it?** (side effect, not just "no error")
3. **Did you check the edge/persistence path?** (not just the sunny day)
