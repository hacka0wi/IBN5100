# Session protocol — talking between rooms

How sub-sessions report, ask, sync, and hand work back. Star topology: **everything goes through control; rooms never message each other.**

---

## Why a star, not a mesh

With N rooms a mesh has N² channels and no one holds the whole picture. The star costs one hop and buys three things nothing else provides:

- **Contradictions become visible.** Two rooms reporting different numbers for the same table is invisible in a mesh and obvious in a star
- **Shared-state changes get announced once**, to everyone who needs them
- **The human is interrupted once**, not per room

**Cost of the star:** control becomes the bottleneck. See "Keeping rooms moving."

---

## Addressing

Rooms discover control by elimination: list sessions, remove the known room names, what remains is control. Put that instruction in the brief — do not hardcode ids that change between runs.

Give every room a name that says what it owns (`C2/BILLING`, `VERIFY-2`), not a number. Names appear in every message; numbers cost a lookup each time.

---

## Message shape

One intent per message. A message carrying a status update, a question, and a deploy request will get one of the three answered.

```
[ROOM] <ticket> | <intent> | <one-line headline>

<evidence or question — 1 to 5 lines>
<what you need, explicitly>
```

### Intents

| Intent | Means | Control does |
|---|---|---|
| `done` | finished, evidence attached | writes tracker, closes |
| `blocked` | cannot proceed | unblocks, reassigns, or escalates |
| `needs deploy` | pushed, wants a build | fires build, reports version back |
| `needs decision` | two valid paths | decides, or batches for the human |
| `challenge` | control's instruction looks wrong | **stops, re-checks — see below** |
| `fyi` | others need to know | broadcasts |

---

## `challenge` — the intent that pays for the whole protocol

A room that checks control's instruction and finds it wrong must say so **before** acting.

Real saves in one day, all from this intent:
- an instruction to "fix" a column that was intentionally holding a different id type — would have broken 13 join sites and 4,285 existing rows
- a fill-in rule that returned one constant for every row — would have overwritten 329 correct values
- an API suggested by control that does not exist on that screen's tree implementation
- a component control named that was not rendered on the ticket's screen at all

**Control's response to `challenge` is never "do it anyway."** It is: accept, or produce the evidence that distinguishes. Compliance is not the goal — being right is.

If rooms are not challenging, the brief is not being read or the culture is wrong. Both are control's problem.

---

## Reporting cadence

**Rounds, not batches.** A room that waits until everything is done blocks routing for an hour.

Send when you have:
- a finding another room would act on
- a blocker
- a conclusion, even partial
- a correction to something you already reported

**Corrections are first-class.** A room that reported a number, then found it wrong, must send the correction immediately — not fold it into the next update. Wrong numbers propagate through control to other rooms within minutes.

---

## Sync points

Two kinds, and they are not interchangeable.

**Checkpoint (time-based)** — everyone reports state at a fixed time. Use to find silent rooms. Cheap, catches stalls.

**Barrier (dependency-based)** — work stops until N rooms all report. Expensive; use only when the next step genuinely needs all results together — deduplicating findings across rooms, or deciding whether to continue at all.

**Do not barrier when you only need to reshape data between stages.** Let each room flow through independently.

---

## Broadcasts — control's obligation

Push to every room, unprompted:

| Event | Why |
|---|---|
| **Shared data changed** | rooms measuring afterwards will report your change as the original state |
| **Deploy landed** | numbers measured before it are not comparable |
| **A trap was discovered** | the next room will hit it within the hour |
| **A conclusion was retracted** | otherwise rooms keep building on it |
| **An account/credential freed up** | unblocks a room that is waiting |

Cheap to send, expensive to skip. Every "measured after someone else changed it" failure traces back to a missing broadcast.

---

## Escalating to the human

Rooms **never** contact the human directly. Control batches.

**Before escalating, three checks:**
1. Can it be verified instead of asked?
2. Does a sensible default exist?
3. Does the answer actually change what gets built?

Only the third makes it an escalation.

**Shape of a good ask:** the tradeoff in the human's language, not the technical detail.
- ✅ "screen shows duplicates, or screen shows nothing — which?"
- ❌ "should we re-point 6,511 identifiers via the code+year composite key?"

**Rules:**
- Batch. Do not interrupt per question
- Include what happens under each option, including what stays broken
- **Never act on an unanswered question because time passed.** Announcing a deadline and then acting is deciding while appearing to ask
- **When a decision turns out to rest on a wrong number, go back immediately** and say so plainly. The human is acting on it

---

## Handoff between rooms

When room A's finding belongs to room B, control **rewrites** it — never forwards raw.

Include:
- the finding, with file:line or the query
- **where the numbers came from** — the room, the scope, the time
- what B should do with it
- what A already ruled out, so B does not redo it

**Always attribute numbers.** An unattributed number gets applied to the wrong object — a column count from table A used to instruct someone working on table B. That happened.

---

## Keeping rooms moving

**Idle rooms are control's failure.** Rooms finish and stop; if control is deep in one thread, others go silent unnoticed for hours.

- Sweep on a timer: **who reported last, and when?**
- Before accepting a blocker, ask whether **another room already holds what this one is waiting for** — one room waited three hours for a credential while three others had live sessions that could do the work
- A room blocked on a *decision* gets different work immediately — never left waiting
- **Never let a room's assignment expire silently.** If its tickets were closed by someone else, reassign

---

## When to spawn a fresh room

Spawn when work is **independent, parallel, and read-mostly** — reading four screens, auditing four repos, four verification walks.

Give it: the goal, where to start, exactly what to return, and what **not** to do. Narrow output beats broad output.

**Ban the wrong frame explicitly.** Asking four rooms to understand screens without adding *"do not mention query plans or execution statistics"* gets four query analyses — because that is the shape the previous instructions established.

⚠️ **Background work is lost if the parent process exits.** For anything that must survive, use a durable session, not an in-process child.
