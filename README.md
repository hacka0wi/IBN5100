<div align="center">

# 🛰 IBN5100

**Run a control room over many parallel agent sessions — one shared backlog, one owner for deploy and writes.**

![IBN5100](assets/hero.svg)

[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-2563eb)](https://code.claude.com/docs/en/plugins)
![License](https://img.shields.io/github/license/hacka0wi/IBN5100)
![Skill](https://img.shields.io/badge/skill-control--agent-blue)

</div>

Ten agent sessions on one backlog is not ten times one session. They measure the same system
at different moments, contradict each other with equal confidence, deploy over each other, and
answer the question you *asked* rather than the one you *meant*. **`control-agent`** is the
skill for the room that sits above them.

It gives you one room that owns **deploy**, **work-list writes**, **routing**, and **the decisions
that block others** — and a contract that makes the other rooms push back when that room is wrong.

## Why it's different

Most "orchestrator" prompts hand you a topology and a task splitter. This one starts by
**refusing to assume** and ends by **refusing to trust**:

- **It asks before it opens a room** — which coordination pattern, and where the work list lives.
  No tracker, no topology, and no room count is baked in. It recommends one and says why.
- **It sizes to the work, not to your number.** Ask for five rooms with three areas of work and
  it says so — an idle room still costs a brief, a sweep, and your attention.
- **It expects to be wrong.** Rule 6 of the room contract tells every child room to *refuse* an
  instruction that checking proves wrong. The control room has the widest view and the thinnest
  context, so its instructions are exactly the ones worth checking.
- **Nothing is "done" because a build was green.** Deploy, measurement, and data-change rules all
  assume the happy-path signal is lying until a marker inside the running artifact says otherwise.

## The six patterns

<div align="center">

![Coordination patterns](assets/patterns.svg)

<sub>Chosen at Step 0 — never assumed. Two questions settle it almost always: <i>is the work list known up front,</i> and <i>do items pass through ordered stages?</i></sub>

</div>

## Step 0 — it asks you three things

**Which pattern?** It offers a recommendation with a reason, rather than making you design one.
When unsure, it starts with **star**, which converts into any other shape without rework.

**Where does the work list live — and can I write to it?** A Markdown file, a spreadsheet,
Plane / Jira / Linear / GitHub Issues, a chat thread, or nothing yet. Plus read-only vs read-write,
and **who signs in** if a login is needed. Whatever the tool, the control room is the only writer.

**How often should it sweep?** Its own failure mode is getting absorbed in one thread while three
rooms sit finished and idle. A timer fixes that: every N minutes it re-reads the board, hands out
unassigned work, fires builds for anything pushed, writes up anything verified, and batches new
questions. It proposes an interval and says why — **5 minutes** in the range where idle rooms stop
being noticeable — and pushes back on one that is too short to be worth the round trip.

> 🔴 It never types credentials into a login form — no matter where the password came from —
> and it says so up front so nobody plans around it.

## The contract every room gets

```
1. Never deploy. Send: repo + branch + pushed commit + job + ticket id
2. Never write the work list. Send evidence; the control room writes
3. Never message another room. Send to control; control routes
4. Report in rounds. Partial beats complete — send what you have
5. If you cannot verify a claim, say so. Never fill the gap with a guess
6. If checking shows my instruction is wrong, do not follow it — tell me
```

Six intents keep the traffic legible — `done` · `blocked` · `needs deploy` · `needs decision` ·
`challenge` · `fyi`. One intent per message; a message carrying three gets one answered.

**`challenge`** is the one that pays. Control's answer to it is never *"do it anyway"* — it is
accept, or produce the evidence that distinguishes.

## What it protects you from

| The comfortable belief | What the skill makes you check |
|---|---|
| *The build was green, so the fix is live* | Four independent failures give the identical "it didn't work" symptom and all report SUCCESS. Grep a marker inside the artifact actually being served |
| *I found something that explains it* | Evidence that fits both hypotheses proves neither. Name the competing explanation and ask what the evidence would look like if **it** were true |
| *The query is slow, so tune the query* | Start at the screen. The cost is often a request fired twice per load, or a response time with no relationship to what the screen asked for |
| *Two rooms disagree, so pick the credible one* | Send each the other's number and method. Disagreeing numbers are usually both right — on different scopes, or after someone changed the state |
| *I'll fix the data* | Stamp every write, guard on an exact count, and check who created the rows you are calling survivors |

Thirteen numbered traps, each one a wrong conclusion someone reached with sound reasoning.

## Install

**As a plugin** (recommended):

```
/plugin marketplace add https://github.com/hacka0wi/IBN5100
/plugin install control-agent@ibn5100
```

**Or just copy the skill:**

```bash
git clone https://github.com/hacka0wi/IBN5100.git
cp -r IBN5100/plugins/control-agent/skills/control-agent ~/.claude/skills/
```

Then invoke it with `/control-agent`, or let it trigger on phrases like *"control agent"*,
*"coordinate the rooms"*, *"split into sessions"*, *"open N sessions"*.

**Load it in the child rooms too** — they get the reporting contract, the traps, and the
deploy rules without you having to restate them in every brief.

## What's inside

```
.claude-plugin/marketplace.json          # marketplace manifest
plugins/control-agent/
  .claude-plugin/plugin.json             # plugin manifest
  skills/control-agent/
    SKILL.md                             # the control room's job, and the ways it fails
    references/
      patterns.md                        # star · swarm · pipeline · pair · tiered · custom
      tracker-setup.md                   # any work list — file, sheet, hosted tracker — + access & login
      session-protocol.md                # message shapes · sync points · broadcasts · escalation
      verification-traps.md              # 13 traps that each produced a wrong conclusion
      deploy-verification.md             # why a green build proves nothing
      performance-method.md              # start at the screen, not the query
      data-change-rules.md               # changing shared data without making it worse
      room-brief-template.md             # the brief every room reads first
    templates/
      BOARD.md                           # ownership · deploy log · decisions · corrections
```

## Notes

- **Tool-agnostic on purpose.** No specific CI system, tracker, database, or framework is required.
  What is fixed is the *contract*: one owner for deploy and work-list writes, findings routed
  through a single point so contradictions surface, evidence before closing, rooms free to refuse.
- **Meant to grow.** Replace the placeholders in `room-brief-template.md` and `templates/BOARD.md`
  with your environment, keep the traps, and add your own as you hit them.
- **The one failure mode to watch for is yours.** When a human repeats an instruction, the skill's
  first assumption is that *you mistranslated it* — not that they explained it badly.

---
<div align="center"><sub>Built with Claude Code · Apache 2.0 licensed</sub></div>
