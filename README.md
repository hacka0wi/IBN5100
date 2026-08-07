# IBN5100

Agent skills for Claude Code, extracted from real multi-session work on a live enterprise codebase.

## Skills

### [`control-agent`](skills/control-agent/)

Run a **control room** that coordinates many parallel agent sessions working a shared backlog — owning deploy, tracker writes, cross-room routing, and the decisions that block others, while child rooms do investigation and code.

Load it when you are the control room, or when you are a child room and want the reporting contract and the verification rules.

It **asks before it assumes** — which coordination pattern to run, and where the work list lives. No topology, room count, or tracker is baked in.

```
skills/control-agent/
├── SKILL.md                            the control room's job, and the ways it fails
├── references/
│   ├── patterns.md                     star · swarm · pipeline · pair · tiered · custom
│   ├── tracker-setup.md                any work list — file, sheet, hosted tracker — + access & login
│   ├── session-protocol.md             message shapes · sync points · broadcasts · escalation
│   ├── verification-traps.md           13 traps that each produced a wrong conclusion
│   ├── deploy-verification.md          why a green build proves nothing
│   ├── performance-method.md           start at the screen, not the query
│   ├── data-change-rules.md            changing shared data without making it worse
│   └── room-brief-template.md          the brief every room reads first
└── templates/
    └── BOARD.md                        ownership · deploy log · decisions · corrections
```

### Step 0: it asks you two things

**Which pattern?** — `star` (independent areas, the default) · `swarm` (one known list, homogeneous items) · `pipeline` (ordered stages) · `pair` (worker + independent verifier) · `tiered` (10+ rooms) · `custom`. It recommends one and says why; it sizes to the actual work rather than to a room count you named.

**Where is the work list?** — a Markdown file, a spreadsheet, Plane / Jira / Linear / GitHub Issues, a chat thread, or nothing yet. Plus: read-only or read-write, and who signs in if a login is needed. Whatever the tool, the control room is the only writer.

---

## Why it is shaped this way

Coordinating parallel agent sessions fails in a small number of repeatable ways. Each reference file in the skill exists because one of them is expensive and none of them announce themselves.

**A green build proves a build ran — nothing more.** Four independent failures produce the identical "the fix didn't work" symptom, and the pipeline reports SUCCESS for all four: the job ignored the branch parameter, the version tag was reused, the image was built but never deployed, or the server never restarted. The only check that answers all of them is grepping a marker inside the artifact actually being served.

**Evidence that fits both hypotheses proves neither.** The most expensive mistake in the set, and the easiest to make under time pressure: you find something that explains the current state and stop, without asking what the evidence would look like if the competing explanation were true. If the answer is "the same," nothing has been tested.

**Performance work starts at the screen, not the query.** Query measurements can be flawless and answer nothing, because the query was already shaped correctly and the cost sits where the database cannot see it — a request fired twice per load, a dropdown re-fetched per row, a response time with no relationship to what the screen asked for. Different screens need different fixes, and "make the query faster" is rarely one of them.

**Rooms must be allowed to refuse the control room.** The control room has the broadest view and the least context about any single area, so its instructions are exactly the ones that need checking: a "fix" to a column deliberately holding something else, a fill-in rule that fabricates rows, a call to an API that does not exist on that code path, a change to a component that is not on the screen at all. A room that checks and pushes back is the highest-value rule in the skill.

---

## Install

```bash
git clone https://github.com/hacka0wi/IBN5100.git
cp -r IBN5100/skills/control-agent ~/.claude/skills/
```

Or per project, into `.claude/skills/`.

Then invoke by name (`/control-agent`), or let it trigger on phrases like "control agent", "coordinate the rooms", "split into sessions".

## Adapting it

The skill is deliberately tool-agnostic — no specific CI system, tracker, database, or framework is required. Topology and tracker are chosen at Step 0, not assumed. What is fixed is the *contract*: one owner for deploy and work-list writes, findings routed through a single point so contradictions surface, evidence before closing, and rooms empowered to push back.

Replace the placeholders in `references/room-brief-template.md` and `templates/BOARD.md` with your environment, keep the traps, and add your own as you find them. The traps section is meant to grow.

## License

Apache 2.0
