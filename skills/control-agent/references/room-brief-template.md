# Room brief — template

Copy to `_wt/BRIEF.md`. Every room reads this before its own assignment file.
Replace `<...>`. Delete what does not apply — a brief nobody finishes is worse than a short one.

---

# Brief — `<goal>` (`<date>`)

## Goal
`<one sentence: what "done" means for this round>`

## Rooms
| Room | Owns |
|---|---|
| **`CONTROL`** | deploy · tracker writes · routing · decisions |
| `<ROOM-A>` | `<area>` |
| `<VERIFY>` | walks screens for other rooms |

---

## Hard rules

1. **`<environment>` only.** Never touch `<other env>`
2. **Never deploy.** Send `repo + branch + pushed commit + job + ticket id` to CONTROL
3. **Never write the tracker.** Send evidence; CONTROL writes
4. **Never message another room.** Send to CONTROL; CONTROL routes
5. **Announce before touching shared data or long-running queries.** CONTROL sequences
6. **Report in rounds.** Partial beats complete
7. 🔑 **If checking shows CONTROL's instruction is wrong, do not follow it — say so.**
   This is expected, not insubordination. It has prevented real damage every time it happened.

---

## Closing criteria

- **Performance:** measured **on the screen**, cold and warm reported separately, alternating variants within one round
- **"No data shown":** real rows visible, count matched against the database, **using the account the ticket names**
- **Always state the scope of the proof** — which account, which data, which case
- **Always state what is still broken** if the fix is partial

---

## Traps — read before measuring or claiming a fix

- **Zero rows is always fast and always "matches"** — an empty scope proves nothing
- **Confirm the scope has data before measuring.** No data → stop and report it
- **Alternate old/new within one round** — first-run cost can make whichever variant ran first look several times slower than it is
- **Check for long-running sessions first** — one stuck session can multiply every reading you take
- **Sort by total elapsed, not per-execution** — a few seconds × a hundred calls outranks a minute × one
- **Read the DOM only after the request returns** — before that you get default state
- **Count rendered rows** — paginator totals can be hardcoded, and page-change may fire no request
- **Evidence that fits both hypotheses proves neither** — name the alternative and test against it
- **`grep -c` on binaries counts lines, and exits 1 on zero** — use `grep -o | wc -l`
- **ASCII markers only** through container exec
- **`BUILD SUCCESS` with no tests compiled is not a passing test run** — show the `Tests run:` line
- **Count markers from the commit or the deployed artifact, never the working tree** — rooms share a checkout

## Deploy is not confirmed by a green build
Four independent layers produce "the fix didn't work," all reporting SUCCESS:
build ignored the branch · version tag reused · built but not deployed · deployed but no restart.
⇒ **Grep a marker inside the artifact the server actually serves.** Nothing else counts.
⇒ **Then exercise the real path** — code on the server is necessary, not sufficient.

## Data changes
Stamp every write with the ticket id · record before/after with keys · guard on exact count ·
small batch first · **never use timestamps to identify your rows** (migrations copy them).

---

## Reporting

```
[ROOM] <ticket> | done / blocked / needs deploy / needs decision
<1–3 lines of evidence, or the question>
deploy request: repo + branch + pushed commit + job + ticket id
```

**For performance work, four fields — numbers alone are rejected:**
1. rows the screen asked for **vs** rows the query touched
2. plan: costliest step, worst estimate error, which table
3. code: file:line — paginate before or after the heavy work?
4. choose one: **fix code / supply data / needs summary table** — with reasoning

---

## Decided — do not re-ask
| Question | Answer | When |
|---|---|---|
| `<...>` | `<...>` | `<...>` |
