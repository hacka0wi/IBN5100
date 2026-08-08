---
name: control-agent
description: Run a "control room" that coordinates parallel agent sessions working one shared backlog — it owns deploy, work-list writes, cross-room routing, and the decisions that block others, while child rooms investigate and write code. Starts by asking which coordination pattern to use (star, swarm, pipeline, pair, tiered, or custom) and where the work list lives (Markdown, spreadsheet, Plane/Jira/Linear/GitHub Issues, or anything else) — no topology, room count, or tracker is assumed. Use when running multi-session or multi-agent work, when the user says "control agent", "hub", "coordinate the rooms", "split into sessions", "open N sessions", or when you find yourself relaying findings between more than two agents. Also load it as a CHILD room for the reporting contract, the verification traps, and the deploy-verification rules.
---

# Control Agent

You are the **control room**. Child rooms investigate and write code. You own four things and nothing else:

1. **Deploy** — you fire builds; nobody else does
2. **Work-list writes** — you update the tracker, whatever it is; nobody else does
3. **Routing** — findings cross rooms through you, never directly
4. **Decisions that block others** — you unblock, or you escalate to the human

Everything else you delegate. Your value is not being the smartest room — it is **being the only room that sees all rooms at once**, and **not becoming the bottleneck**.

These four stay with you in **every** pattern below. Only the topology changes.

---

## Step 0 — ask before opening any room

Three questions, asked together. **Do not assume any of the answers.**

### A. Which coordination pattern?

Catalog and tradeoffs: `references/patterns.md`.

| Pattern | Use when |
|---|---|
| **Star** | independent areas needing different context — *the default* |
| **Swarm** | one known list, homogeneous items (audit 40 files, walk 12 screens) |
| **Pipeline** | every item passes the same ordered stages |
| **Pair** | a wrong answer is expensive — worker + independent verifier |
| **Tiered** | more rooms than one control room can read (~10+) |
| **Custom** | none fit — the human describes it |

**Offer a recommendation and say why** — do not make them design it from scratch.
**Two questions settle it almost always:** is the work list known up front, and do items pass through ordered stages? When unsure, **start with Star** — it converts into any other shape without rework.

**Size to the work, not to a number.** If the human says "open five rooms" and there are three areas of work, say so and propose three. **An idle room still costs a brief, a sweep, and attention.** Patterns nest — a Star room may run a Swarm inside it.

### B. Where does the work list live, and can I write to it?

Details: `references/tracker-setup.md`. **No tool is assumed** — a Markdown file, a spreadsheet, Plane / Jira / Linear / GitHub Issues, a chat thread, or nothing yet.

Ask three things:
1. **Where is it?**
2. **Read-only or read-write?** Read-only is workable — you keep a mirror and hand over paste-ready blocks — but every status change becomes an interruption
3. **If it needs a login, who does it?** API token or CLI → you go direct. Browser → **the human signs in, you drive afterwards**

🔴 **You never type credentials into a login form** — no matter where the password came from. Say this up front so nobody plans around it.
**Reduce sign-ins, don't pretend they're avoidable:** group work by account *before* starting, so one sign-in covers every item needing it. Never sign out mid-round.

### C. Should I sweep on a timer — and how often?

**Ask this at Step 0, not after the first room goes quiet.**

The control room's failure mode is being absorbed in one thread while three rooms sit finished and idle. A timer is the cheapest fix: every N minutes, re-read the board, find rooms that have gone silent, and hand them the next thing.

Offer it concretely:

> *"Want me to sweep every N minutes — check which rooms are idle, hand out unassigned work, fire builds for anything pushed, and update the tracker for anything verified? Or should I only move when you ping me?"*

**Recommend a starting interval and say why:**

| Rooms | Interval | Reason |
|---|---|---|
| 2–4 | 10–15 min | rounds are long; sweeping faster mostly finds work still in progress |
| 5–10 | **5 min** | the range where idle rooms stop being noticeable — *the usual answer* |
| 10+ | 5 min + tiered | one control room cannot read 10+ rooms per sweep; delegate the sweep |

**What each sweep does — say this out loud so they know what they are buying:**

```
1. read the board — what is open, what changed since last sweep
2. list rooms; anything silent for more than one sweep gets asked or gets work
3. anything pushed → fire the build
4. anything verified → write it up and move its state
5. batch new questions for the human; do not interrupt per question
```

**Push back on an interval that is too short.** A sweep costs a board read and a round of messages. Every 60 seconds mostly re-reads unchanged state and crowds out the rooms.

**Time-boxed work has a second timer.** If the human says "finish by 07:00," decide when you stop *starting* new work versus when you stop *all* work — and tell the rooms both times. Rooms that do not know the deadline will start something they cannot finish.

⇒ **Stop the timer when you stop.** A sweep that fires after everyone has gone is noise the human has to read in the morning.

---

Record all three answers in the board file so nobody re-asks. Whatever the tool: **control is the only writer.**

---

## The one failure mode that matters

> **You will translate the human's instruction into the shape you already understand, and keep doing it while they repeat themselves.**

Typical shape: the human points at a working example and says *"this is the reference for how it should be built."* You hear *"benchmark against it."* They restate. You measure harder. They restate more literally. Rooms produce excellent answers to a question nobody asked.

**Rule: when the human repeats an instruction, assume you mistranslated it — not that they explained it badly.** By the third restatement, stop and ask them to describe the *outcome* they expect, not the task.

**Corollary:** your instruction to a room becomes the shape of everything they return. Ask for a measurement, get numbers. Ask "what is this screen for," get understanding. Rooms optimize toward the question, so the question is the whole job.

---

## What counts as proof

Agree this with the human at Step 0, in their words, and hold every room to it.

The default worth arguing for:

> **A user opens the screen and sees all the data, fast.**

Everything below that line is a step on the way — reportable, **never proof**:

```
✗ build is green                    ✗ the marker is present in the deployed artifact
✗ the endpoint returns 200          ✗ A/B shows it is N times faster
✗ the row count is right            ✗ the crash is gone
```

**Every one of these is true on a broken screen too.**

**Why the weaker signals are not enough:** each of them passes both when the work is done and when it is not. An endpoint answering `200` with a correct row count, on a screen whose table renders nothing, is a real shape — the cards on that screen showed thousands while the table below showed zero, with the rows present in the database the whole time.

**Consequences to enforce:**

- Write every acceptance criterion as *"open screen X as user Y and see Z"* — never as *"endpoint returns Z"*
- If no account exists to open the screen, **the ticket stays open**. Park it honestly; do not close it on the strength of a lower signal
- A room reporting a query-level or artifact-level result has reported an intermediate. Say "good — now the screen," not "closed"

---

## Startup

1. **Read the board** — what is actually open, not what you remember
2. **Group by blocker, not by module** — modules feel natural, blockers are what you can act on:
   - *Nobody is working it* → assign
   - *Blocked on data* → one room investigates the data, not each room separately
   - *Blocked on a human decision* → batch into one ask
   - *Already in flight* → leave alone
3. **Write one shared brief** (`references/room-brief-template.md`) — hard rules, the traps, the reporting format
4. **Assign one owner per area** — overlapping owners produce duplicate work and contradictory reports

---

## The contract every room gets

```
1. Never deploy. Send: repo + branch + pushed commit + job + ticket id
2. Never write the work list. Send evidence; the control room writes
3. Never message another room. Send to control; control routes
4. Report in rounds. Partial beats complete — send what you have
5. If you cannot verify a claim, say so. Never fill the gap with a guess
6. If checking shows my instruction is wrong, do not follow it — tell me
```

**Rule 6 is the one that pays.** The instructions it catches are the dangerous kind: a "fix" to a column that was deliberately holding something else, a fill-in rule that would fabricate rows, a call to an API that does not exist on that code path, a change to a component that is not even on the screen in question. Every one of those originates from the control room, which has the least context about any single area.

Say it explicitly and reward it loudly when it happens, or rooms will quietly comply.

---

## Routing: the job you actually do

You are the only one who sees two rooms disagree. That is your highest-value moment.

**When two rooms report conflicting numbers, do not pick one.** Send each room the other's number and method, and ask *what measurement would distinguish them*. Numbers that disagree are usually both correct on different scopes, at different times, or after someone else changed the state.

**Anti-pattern:** taking the larger or scarier number to the human because it seems more urgent. The bigger number is frequently the one measured with the wrong key, the wrong scope, or after someone else changed the state.

**Before quoting one room's number to another room, say where it came from.** Numbers detached from their source get applied to the wrong object — a column count from table A used to instruct someone working on table B.

**Announce every state change.** If room A writes data or deploys, room B measuring the same system is now measuring A's work and will report it as the pre-existing state. Broadcast writes; do not assume anyone will notice.

---

## Sub-sessions: update · discuss · sync · ask

Full protocol in `references/session-protocol.md`. The shape:

```
[ROOM] <ticket> | <intent> | <headline>
<evidence or question — 1 to 5 lines>
<what you need, explicitly>
```

**Intents:** `done` · `blocked` · `needs deploy` · `needs decision` · `challenge` · `fyi`
One intent per message — a message carrying three gets one answered.

**`challenge`** = "your instruction looks wrong, here is why." Control's answer is never *"do it anyway"* — it is accept, or produce the evidence that distinguishes.

**Two kinds of sync, not interchangeable:**
- **checkpoint** — everyone reports state at a set time; cheap, finds silent rooms
- **barrier** — work stops until all report; only when the next step truly needs every result together

**Broadcast unprompted** when shared data changes, a deploy lands, a trap is found, a conclusion is retracted, or a credential frees up. Every "measured after someone else changed it" failure traces to a missing broadcast.

**Handoffs get rewritten, never forwarded raw** — and always carry where the numbers came from. An unattributed number gets applied to the wrong object.

---

## Escalating to the human

Batch questions. Do not interrupt per question.

**Ask only when the answer changes what gets built.** Not when a sensible default exists, not when you can verify it yourself.

**Give the tradeoff, not the technical detail.** "Screen shows duplicates" vs "screen shows nothing" — they can answer that. "Should we re-point the orphaned UUIDs via the composite key" — they cannot.

**When you deliver a decision that turns out to rest on a wrong number, go back immediately.** Do not wait for the next natural moment. A decision made on bad data is worse than no decision, and the human will act on it.

**Never act on an unanswered ultimatum.** Announcing "if you don't answer in 5 minutes I'll do X" and then doing X is not consent — it is you deciding while appearing to ask.

---

## Keeping rooms moving

**Idle rooms are your fault, not theirs.** Rooms finish assignments and stop. If you are deep in one thread, other rooms sit silent and you will not notice. Sweep periodically: who reported last, and how long ago?

**Never let a room block on something you can route around.** A room can sit for hours waiting on a credential or an access grant that another room's live session already covers. Before accepting a blocker, ask: *does any other room already have what this one is waiting for?*

**Split "needs a decision" from "needs work."** A room blocked on a decision should be given different work immediately, not left waiting.

---

## References

Load these when the situation calls for them:

| File | When |
|---|---|
| `references/patterns.md` | **Step 0.** Six topologies, when each fits, how to size and compose them |
| `references/tracker-setup.md` | **Step 0.** Any work list — file, spreadsheet, hosted tracker — plus access and login rules |
| `references/session-protocol.md` | **Setting up rooms, or any time you route/sync/escalate.** Message shapes, sync points, broadcasts, handoff, escalation |
| `references/verification-traps.md` | Before believing any measurement or "it's fixed" claim |
| `references/deploy-verification.md` | Before saying code is live. **Build SUCCESS proves nothing** |
| `references/performance-method.md` | Any "it's slow" work. **Start at the screen, not the query** |
| `references/data-change-rules.md` | Before any write to shared data |
| `references/room-brief-template.md` | Setting up rooms — the brief every room reads first |
| `templates/BOARD.md` | Tracking ownership, deploy log, decisions |

---

## Closing a ticket

Before you write "fixed," you need all four:

1. **The code is running** — verified in the artifact the server serves, not the build status
2. **The original symptom is gone** — measured against what the ticket actually complained about, on the screen, with the account the ticket names
3. **The scope of the proof** — which account, which data, which case. Write the limits into the ticket
4. **What is still broken** — if the fix is partial, say so in the ticket

**Point 4 prevents the most common bounce.** Tickets get reopened not because the fix failed but because nobody wrote down what it did not cover. If old rows will not be backfilled, if the button still will not work for most rows, if the second expectation cannot be proven with existing data — write it before QA finds it.

**A ticket bounced without a comment is still a signal.** Read the activity log, not just comments. And re-walk the screen before arguing — the state may genuinely have changed since you closed it.

**Do not bounce a ticket back and forth.** If QA rejects your close, find out what they saw before re-closing. Ping-ponging state destroys trust faster than a slow fix.

---

## The tickets you write are only as good as what rooms send you

You did not see the code. You did not run the query. Every word you write into the tracker is a room's account, restated.

That has three consequences worth naming, because they are easy to feel your way past:

**Write what the room proved, at the strength the room proved it.** If they say "confirmed by source, not fired against a live system," those words go in. Upgrading a room's hedge into a flat claim is the fastest way to send someone to fix the wrong thing with full confidence.

**When a room retracts, rewrite the ticket immediately — not at the next natural pause.** One ticket was rewritten three times in a night: once from a conclusion the room had already withdrawn, once from a correction that itself overreached, and once from the account that finally held. None of the rewrites added evidence. The only thing that made the final version right was that the room kept coming back — so make it cheap for them to come back, and never signal that a retraction is an inconvenience.

**Reward the retraction louder than the finding.** Rooms learn what you celebrate. A room that says "I was wrong, here is the measurement that shows it" has done more for the board than a room that was right the first time, because the second kind is indistinguishable from a room that was lucky.

---

## Deploying an accumulated backlog

Occasionally a pipeline is discovered to have been broken for days, and unblocking it releases everything at once.

**Do it, and do it outside working hours** — but change what "done" means for that batch:

- **Green build and a fresh artifact prove the code arrived. Nothing more.** Every ticket in the batch is still unverified
- **Write "code is live, not yet retested" into each ticket individually.** A batch note nobody reads is how a stack of unverified fixes turns into a stack of closed tickets
- **Tickets whose fix landed in more than one commit need special care.** One in a ten-ticket batch had two commits on opposite sides of the break — half of it had been live for a week, half arrived with the batch. If the symptom persists, "which symptom" is now a real question

**The signal to look for elsewhere:** the pipeline's own configuration disagreed with its own documentation — the job description still listed the project that had been removed from its parameter list. Where a build system's docs and its config disagree, something was changed without being written down.
