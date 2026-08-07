# Coordination patterns

Six shapes. Pick one at the start — **ask the human, do not assume** — then size it to the work.

Everything else in this skill (message intents, verification traps, deploy rules, escalation) applies to **all** patterns. Only the topology changes.

---

## Choosing

Two questions decide it almost every time:

**1. Is the work list known up front?**
- Known and homogeneous → **Swarm**
- Known and heterogeneous → **Star**
- Discovered as you go → **Star**, spawning rooms as scope appears

**2. Do items pass through ordered stages?**
- Yes, and each stage needs a different skill → **Pipeline**
- No → whatever question 1 said

Then adjust:
- Cost of a wrong answer is high → wrap in **Pair**
- More rooms than one control room can read → **Tiered**
- None of these fit → **Custom**

**When unsure, start with Star.** It degrades gracefully and converts into any other shape without rework.

---

## 1. Star — one control room, N workers

```
        ┌─────────┐
    ┌───│ CONTROL │───┐
    │   └────┬────┘   │
  ┌─▼─┐   ┌──▼──┐  ┌──▼──┐
  │ A │   │  B  │  │  C  │
  └───┘   └─────┘  └─────┘
```

**Use when** work splits into independent areas needing different context; findings in one area affect another; someone must own deploy and the tracker.

**Strengths** — contradictions between rooms are visible; shared-state changes announced once; the human is interrupted once.
**Weakness** — control becomes the bottleneck. Rooms go idle while control is deep in one thread.
**Size** — 3–10 rooms. Beyond that control cannot read everything; go Tiered.

**Watch for:** idle rooms (sweep on a timer), and control answering questions it should have delegated.

---

## 2. Swarm — N identical workers over a work list

```
   ┌──────────┐
   │  CONTROL │  splits list, merges results
   └────┬─────┘
   ┌────┼────┬────┐
 ┌─▼┐ ┌─▼┐ ┌─▼┐ ┌─▼┐
 │W1│ │W2│ │W3│ │W4│   same prompt, different slice
 └──┘ └──┘ └──┘ └──┘
```

**Use when** the list is known and items are independent: audit 40 files, walk 12 screens, check 200 endpoints.

**Strengths** — near-linear speedup; workers are interchangeable, so one dying costs one item.
**Weakness** — no worker sees the whole picture. Cross-item patterns are invisible until control merges.
**Size** — as many as the work list and your concurrency limit allow.

**Watch for:**
- **Identical prompts produce identical blind spots.** If the prompt frames the task wrongly, every worker is wrong the same way.
- **Ban the wrong frame explicitly.** Four workers asked to "understand these screens" returned four query analyses, because the previous instructions had established that frame. Adding *"do not mention query plans"* fixed it.
- Give each worker a **narrow output contract** — merging 40 free-form reports costs more than the work saved.

---

## 3. Pipeline — ordered stages, item-parallel

```
  item ─▶ [ FIND ] ─▶ [ VERIFY ] ─▶ [ FIX ] ─▶ done
  item ─▶ [ FIND ] ─▶ [ VERIFY ] ─▶ [ FIX ] ─▶ done
          (no barrier between stages)
```

**Use when** each item passes through the same ordered stages and stages need different skills.

**Strengths** — an item reaching stage 3 does not wait for another item still in stage 1. Wall-clock is the slowest single chain, not the sum of slowest-per-stage.
**Weakness** — a stage that throws drops that item; you need an explicit answer for partial failure.

🔴 **Do not put a barrier between stages** unless the next stage genuinely needs every prior result together — deduplicating across items, or deciding whether to continue at all. "I need to reshape the data first" is not a reason; do the reshaping inside a stage.

---

## 4. Pair — worker plus independent verifier

```
  ┌────────┐      ┌──────────┐
  │ WORKER │ ───▶ │ VERIFIER │  separate context, told to refute
  └────────┘      └──────────┘
```

**Use when** a wrong answer is expensive: data migrations, security changes, anything irreversible.

**Strengths** — catches plausible-but-wrong conclusions that a single room will confidently defend.
**Weakness** — roughly doubles cost. Reserve it for claims that matter.

**Rules that make it work:**
- The verifier gets the **claim and the evidence**, not the worker's reasoning
- The verifier's job is to **refute**, and to default to "unproven" when uncertain
- **Different lenses beat repetition** — correctness, security, "does it reproduce" — three identical skeptics share one blind spot
- The verifier must be allowed to say **"this evidence fits both hypotheses"** — the single highest-value verdict it can return

---

## 5. Tiered — control → leads → rooms

```
        ┌─────────┐
        │ CONTROL │        owns deploy · tracker · human
        └────┬────┘
      ┌──────┴──────┐
   ┌──▼───┐      ┌──▼───┐
   │LEAD 1│      │LEAD 2│  routes within its area
   └──┬───┘      └──┬───┘
  ┌───┼───┐     ┌───┼───┐
  A   B   C     D   E   F
```

**Use when** rooms exceed what one control room can read — roughly 10+ — and they cluster into areas with little cross-talk.

**Strengths** — control reads 3 reports instead of 15.
**Weakness** — two hops between leaf rooms; a lead that summarizes badly hides the detail control needed. **Contradictions inside one area may never reach control.**

**Non-negotiable:** deploy, tracker writes, and human escalation stay at control. If leads deploy, versions collide and nobody has the full log.
**Require leads to forward raw evidence, not just conclusions**, for anything a room flagged as surprising.

---

## 6. Custom

Describe it in three answers and write it into the brief:

1. **Who owns deploy, the tracker, and the human?** (These three should stay together. Splitting them is the most common way a custom shape fails.)
2. **Who may talk to whom?** Draw the arrows. Undrawn arrows are forbidden.
3. **Where do contradictions surface?** If nobody sees two rooms disagree, the shape has a hole.

---

## Composing

Patterns nest. A Star whose one room runs a Swarm is normal. A Pipeline whose verify stage is a Pair is normal.

**What does not compose:** two rooms that both deploy, or two rooms that both write the tracker. Those stay single-owner regardless of shape.

---

## Sizing

Size to the **work**, not to a number the human named.

- **Never** open rooms with nothing to do — an idle room still costs a sweep, a brief, and attention
- Better: **fewer rooms, each fully loaded**, plus a spare pattern ready when scope appears
- **One owner per area.** Overlapping owners produce duplicate work and contradictory reports
- **Concurrency has a real ceiling** — the platform's, and the shared systems you touch. Ten rooms measuring one database measure each other
- **Before opening a room to unblock another, check whether an existing room already holds what the blocked one needs.** One room waited three hours for a credential while three others had live sessions that could do the work
