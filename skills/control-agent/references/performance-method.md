# Performance: start at the screen

> **"Sometimes the screen pages ten rows but the query pulls sixteen thousand."**

Query measurements can be technically flawless and still answer nothing — because the query being measured was already shaped correctly, and the cost sits somewhere the database view cannot see.

**The order below is mandatory. Do not start at the query.**

---

## Order

### 1. Open the screen. Watch the network.
Hook `XHR.send` before navigating, then enter through the app's own menu so the hook survives.

This surfaces what a database view cannot:
- the same request fired twice per page load
- a dropdown re-fetched once per row instead of once per page
- opening one tab triggering several heavy queries
- page-change buttons that fire no request at all
- a total count hardcoded in the frontend

### 2. Is there data?
**No data → stop.** An empty query is fast and proves nothing. Report "nothing to measure" and say what data would be needed.

### 3. What does the screen ask for?
Read the actual request payload. Compare `pageSize` against rows the user sees, and against rows the backend touched.

**This ratio is the finding.** A screen that requests no page size, receives a handful of rows totalling a couple of kilobytes, and takes tens of seconds per endpoint is telling you that *time has no relationship to what the screen asked for.*

### 4. Now go to the query.
With the real bind values, from the real request. Sort by **total** elapsed time, not per-execution.

---

## What the screen is *for* decides the fix

Answer these before proposing anything:

1. Who uses it and what decision do they make here?
2. What sections exist, and what does each show?
3. What does the user do next?
4. **Which part must appear first, and which can wait?**
5. Does the screen still work without the slow part?

**Question 4 selects the fix.** Three screens, three different answers:

| What the screen is for | Fix |
|---|---|
| A decision screen — user presses submit | Render buttons and table first, load the summary numbers after |
| A register — user reviews 10 rows per page | Slice 10 at the source, build the tree for those 10 only |
| A table of contents — user finds their row and clicks through | Stop computing detail the screen never shows; add pagination |

**None of them was "make the query faster." None needed a summary table.**

All three were *"stop doing work the screen doesn't use"* — not *"do the same work faster."*

---

## Shapes that are wrong regardless of the query

**Fetch-everything-then-count-in-code**
```java
pageReq.setPageSize(Integer.MAX_VALUE);
List<Node> all = findByCondition(pageReq);   // builds the full tree
for (Node n : all) collectTotals(n, counts); // sums in application code
```
Signature: enormous read volume returning a handful of rows. Fix: aggregate in the database.

**Card and list sharing one query**
Forces every detail row to be fetched just to produce a total. Watch for a comment saying they were merged *to make the numbers agree* — the previous separate aggregate was wrong, so a correct new aggregate must be proven equal before switching back.

**Paginate after the heavy work**
Slicing after the per-row work is done saves nothing. Paginate the id list first, then do heavy work on that page only.

**N+1 at aggregate level**
Looping stages and firing one expensive rollup per stage. Three calls to produce three rows. Fix: one query grouped by stage.

**Duplicate fetch from a parent/child pair**
Parent loads data and passes it down; the child reloads the same thing on write. Identical parameters, byte-identical responses.
⇒ **Do not wrap it in deduplication before you know why it fires twice.** Have the child use what the parent already provided, and keep its own fetch for other contexts. Blanket dedupe hides the cause and it reappears elsewhere.

**Joining on a column that doesn't discriminate**
A "business key" that holds the same placeholder for the overwhelming majority of rows. Every row joins to one bucket, and the outer sum multiplies it.
⇒ Detection: a total that is implausible against a known real-world bound. Such totals can sit unnoticed for a long time when the query never finishes and the number is never rendered.

---

## Before proposing a summary/materialized table

**Exhaust the cheap fixes first.** Measurements that "prove" a summary table is needed have often measured a query that was already correct, while the real cost sat in duplicate fetches and fetch-everything patterns.

A summary table adds a write path, a staleness problem, and a reconciliation job. If you still want one, it must specify: who writes it, when (including on withdraw/edit), how a mismatch is detected, and how to fall back without a deploy.

---

## Reporting format

Four fields. **Numbers alone are rejected.**

| # | Field |
|---|---|
| 1 | **Rows the screen asked for vs rows the query touched** — the waste ratio |
| 2 | **Plan** — which step costs, which estimate is off, which table |
| 3 | **Code** — file:line; paginate before or after heavy work; card and list sharing a query? |
| 4 | **Choose one: fix the code / supply missing data / needs a summary table** — with reasoning |

**Also report cold vs warm separately.** Two screens can behave oppositely: one an order of magnitude faster warm (a first-execution cost), the other identical warm (genuinely heavy every time). **The fix differs completely** — the first needs the cold path avoided, the second needs less work done.
