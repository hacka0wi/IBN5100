# Verification traps

Every trap here produced a wrong conclusion in real work. They are ordered by how often they fire.

---

## 1. Evidence that fits both hypotheses proves neither

The single most expensive mistake. You find something that explains the symptom, and stop.

> **"I can explain the current state" ≠ "nothing was lost before"**

Classic form: an arithmetic breakdown of the current total is offered as proof that nothing was deleted earlier. It proves only that the present state is explainable — which is true whether or not anything was lost. Circular.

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

Classic form: replacing an optional guard with a mandatory comparison. Every measured result matches, because every measured case supplied a value. The case that supplies null is never measured — and it returns nothing at all.

**The scope that sends the empty/null value is the scope you did not test.**

---

## 4. Measuring after someone else changed the state

You measure a system another room already modified, and report it as the original state.

The reasoning is sound and the conclusion is wrong, which makes it hard to catch from the report alone.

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

A uniform 0% match across two decades reads as mass data loss and is usually the wrong join. But a neighbouring period matching at 90%+ proves the key *is* shared — in which case both readings can be true, on different tables.

**Bonus:** UUID version nibble (15th hex digit) tells you which generator produced an id. `5` = deterministic name-based, `4` = random, `1` = time-based. Checkable from the id alone, unforgeable.

---

## 7. `COUNT` and `content` can be in different units

Wrapping the main query in `SELECT COUNT(*) FROM (...)` counts rows exactly. But if the response groups those rows, the count is rows and the payload is groups.

**Detection that works every time:** a page that is not the last page must be full. If a request for 10 returns 7 on page 1 of many, the count and the content are in different units.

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

Classic form: deriving a period from a creation timestamp covers 100% of rows — because every row happened to be created inside one period. Applied, it overwrites the rows that already held correct, different values.

⇒ **Check the distribution of the output, not the coverage of the input.** And validate against rows that already have the answer.

---

## 12. Fixing a symptom moves the failure, and the new one may be worse

A patch that stops an error can hand the failure to the user.

Classic form: a null-key crash is fixed. The screen then renders rows whose identifier is null — and the per-row action writes those nulls straight into the database. **The crash was safer than the silent write.**

⇒ After a fix, ask: *where does the failure go now?* Silent bad data beats a visible error only in the sense that nobody notices.

---

## 13. One screen fires several requests — you measured one of them

A screen is not an endpoint. Open it once and it may call four.

Classic form: a list endpoint is rewritten to remove a 1000-element `IN` clause. A/B measured, correctness measured, both scopes measured — everything passes. The screen still fails, because the *dashboard* endpoint on the same screen still builds the same oversized `IN` and dies before the list is ever requested.

This is not "measure both branches." Both branches of *one* call were measured. The miss is that the screen issues **several independent calls** and only one was touched.

⇒ **Before claiming a screen is fixed, list every request it fires and account for each one.** Read them off the network panel or the component, not from memory.

⇒ **The fix's own test must open the screen, not call the endpoint.**

---

## 14. A control that measures a different layer than your claim

Controls stop being useful the moment they check something adjacent to the thing you will report.

Classic form: a scanner extracts method names and returns garbage for every one. Its control — "did the scan read 23 files?" — passes. The control proved the tool could *open files*; the claim was about *parsing them*. Nothing tested the claim.

⇒ **State the claim, then design the control to fail if the claim is wrong.** "Did it run" is not a control for "did it produce the right answer."

**The strong form:** include an item whose answer you already know, and require the run to reproduce it. A scan for "guard checks A but assigns B" is only trustworthy once it also finds the many places that correctly check A and assign A.

---

## 15. A real bug found on the way is not necessarily *the* bug

The most convincing wrong turn there is, because the thing you found is genuinely broken.

Classic form: a screen is empty. Digging turns up a join against a column that is deliberately null for one class of rows — a real defect, provable, worth its own ticket. It replaces the original diagnosis. Later it turns out the screen's own filter matches **zero rows for every stage it queries**, so the join never ran at all. The original diagnosis had been right.

⇒ **Before a new finding replaces an old conclusion, connect it back to the symptom.** Show the path from this defect to *this* screen being empty. If you cannot draw that line, you have two separate facts, not an explanation.

⇒ False findings we already distrust. **A true finding that is not the cause is the one that fools people** — it survives scrutiny and still points the fix at the wrong place.

---

## 16. Errors you see every run stop being read as errors

A failure that is intermittent gets investigated. A failure that is constant becomes scenery.

Classic form: a compile step reports the same two errors on every run for hours. They get treated as a property of the repository, get written up as a defect, and get a ticket. They were caused by an override in the runner's own command, pinning a language level the project does not use. Self-inflicted, printed in the command every single time.

⇒ **Before reporting a persistent error as a property of the system, prove it is not a property of your invocation.** Print the tool version and the version the project declares, side by side, every run. If they differ, every error you see is yours until shown otherwise.

⇒ **"It has always done that" is the sentence to stop on**, not the one to move past.

---

## 17. Testing at a layer the system does not use

A reachability check is only as good as its resemblance to real traffic.

Classic form: a git host is declared down because a TCP probe to the SSH port fails. The remotes are HTTP. The host was serving fine; the probe tested a door nobody uses.

⇒ **Probe with the command the system actually runs** — `git ls-remote`, a real request to a real path, the client's own health call. Not a port guess, not a ping.

⇒ Same failure mode as counting a marker with a tool that cannot read the file: the negative result is about your instrument, not the system.

---

## 18. One warm-up run is not a warm-up rule

Discarding the first run is a habit borrowed from cheaper queries.

Classic form: six sequential calls. The first two return at the ceiling and time out; runs three through six settle at a fifth of that. Reporting after "one warm-up discarded" produces a conclusion the exact opposite of the truth.

⇒ **Warm until two consecutive runs agree, then start counting.** The number of warm-up runs is a property of the workload, not a constant.

⇒ And record the wall-clock time of every measurement. Scheduled jobs, other rooms, and cold caches all leave fingerprints you can only find afterwards if you wrote down when you measured.

---

## 19. Success that exceeds expectation deserves the same suspicion as failure

Every checklist points at things that break. Almost none point at things that work *too well*.

Classic form: an operator creates and deletes rows through an admin API with no credentials attached, gets `201` and `200`, and reads it as the request being well-formed. It was well-formed. It was also proof that the endpoint had no authentication at all — sitting unread for ninety minutes because the result was the one being hoped for.

⇒ **When something works on the first try, and you expected friction, ask why it worked** before moving on.

⇒ The reflex to build: *"this succeeded — what would have had to be true for it to fail?"*

---

## 20. Read the comments before judging the code wrong

Three separate "obvious defects" in one session turned out to be deliberate, each with a comment saying so.

- Empty allow-lists that a comment explains are empty on purpose, because tightening them would break a legitimate cross-scope view
- A null passed where a computed value exists, with a comment stating the guard downstream pins a stage number that makes the real value return nothing
- A middleware registration that is absent, with a comment reading "registered directly to avoid any middleware"

None were oversights. Each hid a real problem — but a different one, with a different fix, and in every case the "obvious" fix would have broken something that currently works.

⇒ **A comment explaining why something looks wrong changes the diagnosis from "sloppy" to "deliberate, and there is a reason underneath."** Find the reason before touching it.

⇒ Conversely: **deliberate code with no explanation is the debt.** When you leave something surprising, leave the sentence too.

---

## 21. Measure the right thing before deciding what to fix

- **Bytes read is not time.** A table can be 60% of all reads and 3% of the time
- **Estimates are not actuals.** Use actual-row plans, not optimizer guesses
- **Sort by total elapsed, not per-execution.** A few-second query called a hundred times outranks a one-minute query called once
- **Runaway sessions poison everything.** Check for long-running sessions before measuring — a single stuck session can multiply every reading by an order of magnitude
- **Alternate old/new within one round.** First-run costs can make whichever variant runs first look several times slower than it is
- **Numbers captured from the real application** (real bind values, real user request) beat anything you construct by hand
- **`None` in a bind capture is ambiguous** — it means "null" or "not captured." Guessing wrong measures a different query than the one users run
