# Where the work list lives

The control room is the **only writer** to the work list, whatever it is. That rule does not change with the tool — only the mechanics do.

**Ask the human at the start. Do not assume a tracker.**

---

## Ask these three

**1. Where is the work list?**
A file in the repo · a spreadsheet · a hosted tracker (Plane / Jira / Linear / GitHub Issues / Asana / Notion) · a chat thread · nothing yet.

**2. Can I read it, and can I write it?**
Read-only is workable — you keep a local mirror and hand the human a paste-ready block.
**Write access changes the whole rhythm**: without it, every status change becomes an interruption.

**3. If it needs a login, who does it?**
- API token / CLI already authenticated → you go directly
- Browser session the human opens → **they sign in, you drive afterwards**
- 🔴 **You never type credentials into a login form** — regardless of where the password came from. Not from a file, not from the tracker itself, not pasted in chat, not with explicit permission. Say so plainly at the start so nobody builds a plan around it.

**Reduce the number of sign-ins, not the fact of them.** The pain is being called back repeatedly, not signing in once. Group work by account *before* starting, so one sign-in covers every item needing that account, and hold the session open across items. **Never sign out mid-round.**

---

## Adapters

### File in the repo (`.md`, `.csv`)
**Best default when nothing exists.** Diffable, no auth, survives everything.
- One row per item: `id · title · owner · state · blocked-on · last update`
- Control commits changes; rooms read
- ✅ history for free · ❌ no notifications, no external visibility

### Spreadsheet (`.xlsx`)
Common when non-engineers own the list.
- Read the sheet, work from a local copy, write back in one pass
- 🔴 **Never hand-edit while someone else has it open** — last write wins and silently discards
- If it is shared/live, treat it as read-only and give the human a block to paste

### Hosted tracker with an API (Plane, Jira, Linear, GitHub Issues)
- Prefer the CLI/API over clicking. One call reads the whole board
- Learn the **state ids** once and record them in the board file — names change, ids do not
- 🔑 **State changes are often not comments.** A ticket bounced back may have no comment at all — **read the activity/history**, not just the comment list
- Attachments and description edits may be invisible to the API view you are using. If a ticket moved and you cannot see why, **open it in a browser before concluding nothing was said**

### Chat thread
Workable, lossy. Mirror to a file immediately — threads scroll away and cannot be queried.

### Nothing yet
Create the file version. Propose the columns, get one round of feedback, then keep it current. Do not wait for a tool decision to start tracking.

---

## Rules that hold for every adapter

**Control writes; rooms send evidence.** Ten rooms writing status produce ten formats and no history.

**Write the scope of the proof into the item.** Which account, which data, which case. A closed item without its limits will be reopened.

**Write what is still broken.** Partial fixes reopen more often than failed ones — not because the fix failed, but because nobody recorded what it did not cover.

**Mirror the board locally** and refresh before planning. Never plan against a mirror you have not refreshed — items move while you work.

**A state change without a comment is still a signal.** Something happened. Find out what before re-closing.

**Never bounce an item back and forth.** If your close was rejected, find out what they saw first. Ping-ponging state destroys trust faster than a slow fix.

---

## Recording the choice

Put it in the board file so rooms and future sessions do not re-ask:

```
Tracker : <tool + location/URL>
Access  : read-only | read-write · <API token | CLI | browser session>
Login   : not needed | human signs in per session (accounts: <list>)
IDs     : <state name → id, if the tool uses ids>
Writer  : CONTROL only
```
