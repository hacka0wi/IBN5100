# Changing shared data

Rules from recovering ~83,000 rows across a live shared database, and from the near-misses that would have made it worse.

---

## Before touching anything

**Read the prior migration's own notes first.** A README from the previous effort answered questions the team spent a full day re-deriving: which tables were intentionally cleared and reloaded, which must never be touched because the source has no replacement, the stage-number mapping every room was reverse-engineering, and a note that a table's scope had been an unresolved question — which is why it was still broken.

**Check whether the table is shared.** One table held rows for four applications, separated by a module column. Analysis that skips the filter counts other systems' rows as yours. Every conclusion built on unfiltered counts was wrong.

**Look at what already exists before assuming it's a survivor.** Rows still present may have been written by a *later* ticket, not left over from before. A guard built on "existing rows = survivors" fires wrongly and rolls back correct work. **Check the creator/marker column of existing rows before basing a guard on their count.**

---

## Every write

1. **Stamp it.** `CREATED_BY` / `UPDATED_BY` = `TICKET-<id>`
   Timestamps are copied by migrations and restores — **only an explicit marker identifies your rows afterwards**
2. **Record before/after** in a side table, including primary keys — reversible for real, not in principle
3. **Guard on exact count.** Not "at most," not "about." Exact, or roll back
4. **Small batch first**, stop, get it reviewed, then the rest
5. **Verify with the same queries before and after**, and state what each must equal
6. **Never assume the row you insert is the row you counted** — verify by identifier

---

## Guards

A guard that fires wrongly is worse than no guard: it rolls back correct work and teaches people to disable guards.

**Two failed on the same day, both because the baseline was wrong, not the work:**

- A "duplicate business keys must not increase" guard blocked a correct restore — the duplicates were legitimate (same code, different owning unit). **The key was missing a column.**
- A row-count guard was set from "rows currently present," which turned out to be a different ticket's insert.

⇒ **Confirm the key identifies a row 1:1 before making it a guard.** Group by the candidate key and count duplicates first.

⇒ **Guards that must always hold:** primary identifier uniqueness, exact affected-row count, and the metric the work is supposed to move. Anything else is a hypothesis, not a guard.

---

## Restoring from backup

**Verify the backup is what its name claims.**

Real case: a table named like a snapshot held 22,613 rows and was treated as "the registry before deletion." It was — but a *sibling* table with a similar name was a per-ticket backup of 49 rows. Rooms mixed them up and instructed each other using the wrong table's column count.

**How to tell a real snapshot from a proposed dataset:**

| Real operational data | Generated / proposed set |
|---|---|
| Many distinct creators | One creator |
| Spread over months or years | One timestamp |
| Distribution resembles a neighbouring period | Uniform |

**Deleted ≠ recoverable ≠ should be restored.** Three cases needing three actions:

| Situation | Action |
|---|---|
| Rows deleted, backup has them, no replacement exists | Restore with original identifiers |
| Rows replaced by new ones under new identifiers | **Re-point the referrers — do not insert** |
| No copy anywhere | Ask the data owner. Say plainly it cannot be recovered |

**Inserting when the answer was re-point creates duplicates at scale.** One proposed bulk restore would have created 21,876 duplicate business keys — caught only because someone compared match rates on the identifier *and* the business key separately. Zero identifier collisions, 21,876 business-key collisions: the rows had been re-keyed, not deleted.

---

## Filling in missing values

**A derivation must produce different answers for different rows.** A rule covering "100% of rows" may simply return a constant. Validate against rows that already hold the answer — if the rule disagrees with any of them, the rule is wrong.

**Prefer a source that means the right thing over one with better coverage.** A foreign key covering 5% is better than a date-based guess covering 100% — and mixing them is fine, as long as you report the split and stop when they conflict.

**Filling data does not stop it recurring.** If the write path never set the value, tomorrow's rows are empty again. Fix the write path in the same round, and say in the ticket that old rows remain unfixed.

---

## Killing a stuck session

Precedent from one incident:

- Match on **id + serial + host + statement id** together. Ids are reused instantly
- A read-only statement with no transaction is safe to kill — no rollback
- The kill command often returns an error even on success. **Verify by re-querying, not by the return code**
- Prefer killing work nobody is waiting for. If the caller timed out long ago, it is orphaned
- After killing, check for others still running

---

## Recovering across systems

If the data belongs to another team's application:

- **Take a copy out of the database** and verify it reads back — row counts *and* column counts, both matching the source. A backup script that silently drops a column type produces a file that looks complete and is missing the item names
- **Checking that a file exists is not verification.** A crashed write leaves a non-empty file that a later run will skip
- **Do not restore on their behalf** if their identifiers use a scheme yours cannot interpret. Hand them the copy and the analysis
- **Distinguish "their live data" from "an import that landed once."** Uniform creation timestamp and no creator = imported set, not daily-accumulated operations. Urgency differs enormously
