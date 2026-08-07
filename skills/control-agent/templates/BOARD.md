# Board — `<date>`

Single source of truth for who owns what, what is deployed, and what has been decided.
**The control room maintains this. Rooms read it.**

---

## Rooms

| Room | Session id | Owns | Account held | Last report |
|---|---|---|---|---|
| `CONTROL` | — | deploy · tracker · routing | — | — |
| `<ROOM-A>` | `<id>` | `<tickets>` | `<account>` | `<time>` |

**One account per room.** Shared credentials mean serial sign-in and repeated interruptions to the human.
**Before asking the human for a credential, check whether another room already holds a live session that can do the work.**

---

## Tickets

| Ticket | Owner | State | Blocked on |
|---|---|---|---|
| `<id>` | `<room>` | in progress / needs deploy / needs decision / closed | `<what>` |

**Group by blocker when planning, not by module:**
- nobody working it → assign
- blocked on data → one room investigates, not each room separately
- blocked on a human decision → batch into one ask
- in flight → leave alone

---

## Deploy log

| Time | Repo | Branch | Commit | Version | Job/# | Result | Marker verified on server |
|---|---|---|---|---|---|---|---|
| `<t>` | `<repo>` | `<branch>` | `<sha>` | `<version>` | `<#>` | ✅/❌ | `<marker> = <n>` |

**Every row needs the last column filled before any ticket referencing it is closed.**
Green build ≠ code running — see `references/deploy-verification.md`.

**Always pass an explicit unique version.** Omitting it reuses the previous default and silently deploys nothing.

---

## Shared-state changes

| Time | What changed | Marker | Reverse with | Announced to |
|---|---|---|---|---|
| `<t>` | `<table>: <n> rows` | `<TICKET-id>` | `<table/statement>` | `<rooms>` |

🔴 **Announce every write.** A room measuring the same system afterwards will report your change as the pre-existing state — this has happened repeatedly.

---

## Measurement windows

| Time | Room | What | Deploy frozen? |
|---|---|---|---|

Perf measurement and deploys must not overlap. **Check for long-running sessions before opening a window.**

---

## Decided — do not re-ask

| Question | Answer | Decided by | When |
|---|---|---|---|

---

## Open questions for the human

| Question | Blocks | Asked | Answered |
|---|---|---|---|

**Batch these.** Only ask when the answer changes what gets built.
**Never act on an unanswered question because time passed.**

---

## Corrections issued

| What was reported | What was actually true | Who caught it |
|---|---|---|

Keep this visible. Most entries will be the control room's own errors — that is the point: it stops the same wrong number being re-used three rooms later.
