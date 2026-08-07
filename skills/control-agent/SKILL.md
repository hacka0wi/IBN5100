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

Two questions, asked together. **Do not assume either answer.**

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

Record the answers in the board file so nobody re-asks. Whatever the tool: **control is the only writer.**

---

## The one failure mode that matters

> **You will translate the human's instruction into the shape you already understand, and keep doing it while they repeat themselves.**

Real example: the human said *"this screen is the reference for how to shape the query"* and pointed at a working screen. It was restated **six times over seven hours** in increasingly literal terms — ending with *"you're all just sitting there staring at queries going round and round."* Every restatement was translated into "go measure the query harder." Rooms produced excellent measurements of the wrong thing all afternoon.

**Rule: when the human repeats an instruction, assume you mistranslated it — not that they explained it badly.** By the third restatement, stop and ask them to describe the *outcome* they expect, not the task.

**Corollary:** your instruction to a room becomes the shape of everything they return. Ask for a measurement, get numbers. Ask "what is this screen for," get understanding. Rooms optimize toward the question, so the question is the whole job.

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

**Rule 6 is the one that pays.** In one day it caught: a "fix" that would have broken 13 join sites, a formula that would have fabricated 1,131 rows, an API that does not exist on the target screen, and a component that was not on the screen at all. Four rooms, four saves, one afternoon — **all from rooms refusing an instruction from the control room.**

Say it explicitly and reward it loudly when it happens, or rooms will quietly comply.

---

## Routing: the job you actually do

You are the only one who sees two rooms disagree. That is your highest-value moment.

**When two rooms report conflicting numbers, do not pick one.** Send each room the other's number and method, and ask *what measurement would distinguish them*. Numbers that disagree are usually both correct on different scopes, at different times, or after someone else changed the state.

**Anti-pattern that cost hours:** taking the larger/scarier number to the human because it seemed more urgent. Wrong twice in one day: once the "smaller" room was right, once both were right about different tables.

**Before quoting one room's number to another room, say where it came from.** Numbers detached from their source get applied to the wrong object — a column count from table A used to instruct someone working on table B.

**Announce every state change.** If room A writes data or deploys, room B measuring the same system is now measuring A's work and will report it as the pre-existing state. This happened twice in one day. Broadcast writes; do not assume anyone will notice.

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

**Give the tradeoff, not the technical detail.** "Screen shows duplicates" vs "screen shows nothing" — they can answer that. "Should we re-point 6,511 UUIDs" — they cannot.

**When you deliver a decision that turns out to rest on a wrong number, go back immediately.** Do not wait for the next natural moment. A decision made on bad data is worse than no decision, and the human will act on it.

**Never act on an unanswered ultimatum.** Announcing "if you don't answer in 5 minutes I'll do X" and then doing X is not consent — it is you deciding while appearing to ask.

---

## Keeping rooms moving

**Idle rooms are your fault, not theirs.** Rooms finish assignments and stop. If you are deep in one thread, other rooms sit silent and you will not notice. Sweep periodically: who reported last, and how long ago?

**Never let a room block on something you can route around.** One room waited three hours for a credential while three other rooms held live sessions that could do the same work. Before accepting a blocker, ask: *does any other room already have what this one is waiting for?*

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
