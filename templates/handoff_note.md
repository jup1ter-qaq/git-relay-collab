# Round NN — <Sender> to <Receiver>: <Topic> (YYYY-MM-DD)

- **Base commit**: `<short-sha>`
- **Mode**: `Read-only audit (no source edits)` | `Source edits pushed (rebuild locally)`
- **Scope**: Brief 1–2 line summary of what was checked or changed.

## 1. Verified (No Issues Found)
- Item 1 — independently checked against `<file/data>`.
- Item 2 — passes `<test/build>`.

## 2. Issues Found / Changes Made
1. **[Must Fix / Fixed]** `<file>:<line>` — Exact discrepancy + evidence from raw data/code + minimal fix.
2. **[Optional]** `<file>:<line>` — Concise improvement suggestion.

## 3. Hard Invariants Check
- [ ] Tests / builds pass with 0 errors
- [ ] Auto-generated files updated via source scripts (not hand-edited)
- [ ] No unintended deletion of previous reviewer/user requirements

## 4. Open Decisions for Human
- Decision 1 (Option A vs Option B)
