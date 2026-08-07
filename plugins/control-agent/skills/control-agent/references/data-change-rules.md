# Changing shared data

Rules for repairing data in a live shared database — and for the near-misses that would have made it worse.

---

## Before touching anything

**Read the prior migration's own notes first.** Notes from a previous effort routinely answer questions a team will otherwise spend a day re-deriving: which tables were intentionally cleared and reloaded, which must never be touched because the source has no replacement, the code mappings everyone is reverse-engineering, and which questions were left unresolved last time — that last one is often exactly why the thing is still broken.

**Check whether the table is shared.** A table may hold rows for several applications, separated only by an owner or module column. Analysis that skips that filter counts other systems' rows as yours, and every conclusion built on it is wrong.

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

**Two common ways the baseline — not the work — is wrong:**

- A "duplicate business keys must not increase" guard blocks a correct restore, because the duplicates are legitimate (same code, different owning unit). **The key was missing a column.**
- A row-count guard set from "rows currently present," where those rows turn out to be another ticket's insert.

⇒ **Confirm the key identifies a row 1:1 before making it a guard.** Group by the candidate key and count duplicates first.

⇒ **Guards that must always hold:** primary identifier uniqueness, exact affected-row count, and the metric the work is supposed to move. Anything else is a hypothesis, not a guard.

---

## Restoring from backup

**Verify the backup is what its name claims.**

Backup tables accumulate with similar names: a full snapshot and a per-ticket backup of a few dozen rows can sit side by side. Rooms mix them up and then instruct each other using the wrong table's row count or column list.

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

**Inserting when the answer was re-point creates duplicates at scale.** Compare match rates on the identifier **and** on the business key, separately. Zero identifier collisions with heavy business-key collisions means the rows were re-keyed, not deleted — and a bulk insert would duplicate every one of them.

---

## Filling in missing values

**A derivation must produce different answers for different rows.** A rule covering "100% of rows" may simply return a constant. Validate against rows that already hold the answer — if the rule disagrees with any of them, the rule is wrong.

**Prefer a source that means the right thing over one with better coverage.** A foreign key covering 5% is better than a date-based guess covering 100% — and mixing them is fine, as long as you report the split and stop when they conflict.

**Filling data does not stop it recurring.** If the write path never set the value, tomorrow's rows are empty again. Fix the write path in the same round, and say in the ticket that old rows remain unfixed.

---

## Killing a stuck session

- Match on **id + serial + host + statement id** together. Ids are reused instantly
- A read-only statement with no transaction is safe to kill — no rollback
- The kill command often returns an error even on success. **Verify by re-querying, not by the return code**
- Prefer killing work nobody is waiting for. If the caller timed out long ago, it is orphaned
- After killing, check for others still running

---

## Recovering across systems

If the data belongs to another team's application:

- **Take a copy out of the database** and verify it reads back — row counts *and* column counts, both matching the source. A backup script that silently drops an unsupported column type produces a file that looks complete and is missing a primary field
- **Checking that a file exists is not verification.** A crashed write leaves a non-empty file that a later run will skip
- **Do not restore on their behalf** if their identifiers use a scheme yours cannot interpret. Hand them the copy and the analysis
- **Distinguish "their live data" from "an import that landed once."** Uniform creation timestamp and no creator = imported set, not daily-accumulated operations. Urgency differs enormously
