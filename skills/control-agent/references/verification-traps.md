# Verification traps

Every trap here produced a wrong conclusion in real work. They are ordered by how often they fire.

---

## 1. Evidence that fits both hypotheses proves neither

The single most expensive mistake. You find something that explains the symptom, and stop.

> **"I can explain the current state" ≠ "nothing was lost before"**

Real case: `49 + 6,224 + 43 = 6,274` was used to prove no data had been deleted. It proved only that the current total was explainable — which is true whether or not anything was deleted earlier. Circular.

**Test:** name the competing hypothesis, then ask *what would this evidence look like if the other one were true?* If the answer is "the same," you have not tested anything.

**What good evidence looks like:** same pod, same driver, same database, same row, same statement — one variable different. Two endpoints differing only in how they bound an output parameter: one returns 201, one returns 500. That distinguishes.

---

## 2. Zero rows always looks fast, and always "matches"

A query returning nothing is quick, and two queries returning nothing agree perfectly.

- Perf measured on an empty scope means nothing
- `MINUS` on empty sets proves nothing
- "Old and new produce identical results" on a scope that returns 0 rows proves nothing

**Before measuring anything, confirm the scope has data.** If the screen is empty, stop and report "no data to measure" — do not tune a query that returns nothing.

---

## 3. Results proven on one scope do not hold on another

A change validated where a filter has a value can break where it is null.

Real case: replacing an optional guard with a mandatory comparison. Every measured result matched — because every measured case passed a value. The case that passes null was never measured, and would have returned zero rows for an entire ministry.

**The scope that sends the empty/null value is the scope you did not test.**

---

## 4. Measuring after someone else changed the state

You measure a system another room already modified, and report it as the original state.

Happened twice in one day. Both times the reasoning was sound and the conclusion was wrong.

**Before analyzing shared state, ask what changed recently.** The control room must broadcast every write — see `data-change-rules.md` for stamping writes so they can be identified afterward.

---

## 5. Timestamps get copied

`CREATED_DATE` survives migration and restore-from-backup. Rows inserted today can carry timestamps from years ago.

⇒ **Never use a timestamp to determine when a row was written.** Use an explicit marker column you control.

Also: `ORA_ROWSCN` is too coarse without `ROWDEPENDENCIES`. Statistics tables get gathered and lose the evidence.

---

## 6. Same column name, different key space

Two columns with the same name may hold identifiers from different generators.

**How to tell them apart:** break the match rate down **by year/partition**.
- Fails uniformly across all periods → the key is wrong
- Fails only in one period → data really is missing there

Real case: 0% match across 19 years read as mass data loss. It was the wrong join. But the neighbouring year matching at 91.9% proved the key *was* shared — so it was both, on different tables.

**Bonus:** UUID version nibble (15th hex digit) tells you which generator produced an id. `5` = deterministic name-based, `4` = random, `1` = time-based. Checkable from the id alone, unforgeable.

---

## 7. `COUNT` and `content` can be in different units

Wrapping the main query in `SELECT COUNT(*) FROM (...)` counts rows exactly. But if the response groups those rows, the count is rows and the payload is groups.

**Detection that works every time:** a page that is not the last page must be full. If `size=10` returns 7 items on page 1 of 17, the count and the content disagree.

**And fixing the count alone does not fix it** — if pagination slices raw rows before grouping, pages will never be full regardless of what the count says.

---

## 8. Shell and tooling lie quietly

| Trap | Effect |
|---|---|
| `grep -c` on a binary | counts **lines**, not occurrences. Minified bundles and class files are one line |
| `grep -c` returning 0 | exits **1**. Scripts read that as failure and skip |
| `strings` on `.class` (macOS) | reads it as Mach-O, returns nothing. Use `javap` |
| Non-ASCII pattern through `kubectl exec` | stream errors. **Use ASCII markers only** |
| `${PIPESTATUS[0]}` in zsh | empty. zsh uses `$pipestatus` |
| `mvn test` with no compilable tests | prints **BUILD SUCCESS** with zero tests run |

⇒ **If someone reports tests passed, ask for the `Tests run:` line.** No line, no tests.

---

## 9. Reading the DOM before the request returns

You get the component's default state, not the rendered result — then report "the screen shows the wrong thing."

**Wait for the request to complete before reading the DOM.** And count rendered rows; do not trust the total shown in the paginator — it may be hardcoded, or the page-change may not even fire a request.

---

## 10. Counting from the working copy when rooms share it

Another room checks out a branch and your file count changes under you. You conclude your own change is incomplete.

⇒ **Count markers from `git show <commit>:<file>` or from the deployed artifact. Never from the working tree.**

---

## 11. A derivation that returns one value for every row is not a derivation

A formula covering "100% of rows" may simply be answering the same constant every time.

Real case: deriving fiscal year from creation date covered 100% of rows — because every row was created inside one fiscal year. It would have overwritten 329 rows that already held correct, different values.

⇒ **Check the distribution of the output, not the coverage of the input.** And validate against rows that already have the answer.

---

## 12. Fixing a symptom moves the failure, and the new one may be worse

A patch that stops an error can hand the failure to the user.

Real case: a null-key crash was fixed. The screen then rendered rows whose identifier was null — and the row action wrote those nulls straight into the database. **The crash was safer than the silent write.**

⇒ After a fix, ask: *where does the failure go now?* Silent bad data beats a visible error only in the sense that nobody notices.

---

## 13. Measure the right thing before deciding what to fix

- **Bytes read is not time.** A table can be 60% of all reads and 3% of the time
- **Estimates are not actuals.** Use actual-row plans, not optimizer guesses
- **Sort by total elapsed, not per-execution.** A 4-second query called 111 times outranks a 60-second query called once
- **Runaway sessions poison everything.** Check for long-running sessions before measuring; one 35-minute session turned a 26-second query into 5+ minutes
- **Alternate old/new within one round.** First-run costs made one variant look 7.3× slower than it was
- **Numbers captured from the real application** (real bind values, real user request) beat anything you construct by hand
- **`None` in a bind capture is ambiguous** — it means "null" or "not captured." Guessing wrong measures a different query than the one users run
