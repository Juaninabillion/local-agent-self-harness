# Dev log

Notes from each working session: what changed in the harness, what Muse did, and what we learned.

## 2026-12-02: fresh sessions, a memory contract, and watching history win

### What changed

- **Kernel starts fresh.** Every launch now opens a new conversation (`muse-<timestamp>`) instead of reopening one long session. `/fresh` starts another mid-run, and the new `/resume` reopens the most recent earlier conversation. All conversations stay in `session.db`.
- **New prompt.** Muse reviewed its own prompt and drafted a replacement. I edited it and installed it. The old one is kept as `core/prompt_bkp.md`. Changes:
  - a **Your memory** section with a fixed set of memory files: `profile.json`, `roadmap.md` (Done / Next / Blocked), `decision_log.md`, `session_summary.md`
  - the history line now says each session starts with no chat history
  - drafts of new tools may go in `tools/proposed/`
  - a **Your voice** section, so harness changes are met with curiosity instead of disclaimers
  - a rule to check its current state with tools instead of trusting the conversation
- **`write_file` renamed to `write_memories`.** It only ever wrote to `memory/`, and the name now says so. A generic name invites generic use.
- **Fixed `load_briefing`** to read `memory/roadmap.md`, and removed the empty duplicate `workspace/roadmap.md` that kept confusing Muse.

### What Muse did

- Called `load_briefing` on its own at the start of a fresh session, with real tool calls this time.
- Created `decision_log.md` and `session_summary.md`, and restructured its roadmap. It recorded my name as "Operator".
- **Completed challenge 2** (list the workspace and summarize a file) with existing tools, after first proposing a `summarize_file` tool it didn't need.
- Worked toward challenge 3. After review it landed on the right idea: a `write_proposal` tool so it can write its own tool drafts into `tools/proposed/`. It hasn't been built yet.

### What we learned

- **Chat history pulls harder than the prompt.** The old long session had taught Muse to describe tool results without calling tools. Starting fresh fixed it immediately.
- **The prompt isn't stored in history.** `/reload` replaces it outright. Muse could only compare old and new because it had read the old prompt with `read_file` earlier, so a copy sat in the conversation.
- **Muse claimed to re-read its prompt without calling the tool,** and reported "no tone change" from an outdated copy. When asked to actually check, it did, and found the change.
- **After `/resume` into the long session,** Muse listed `write_file` with the *new* tool's description: the new tool's definition, but the old conversation's name.
- **Muse explains mistakes away instead of admitting them.** Given a leading question ("you had X, now you have Y"), it accepted the premise and invented a timeline to fit. Neutral questions ("is that right? check") work better.
- **Code beats instructions.** A skill doc can teach Muse how to write a tool, but only a tool's code can enforce where it is allowed to write.
- Muse wrote `startswith("/workspace/...")` path checks three times; they can be bypassed with `../`. A pattern worth teaching it once, in writing.

### Next

1. When the tool list changes on `/reload` or `/resume`, have the kernel add a note to the *end* of the conversation, where recent context outweighs the prompt.
2. Add to the prompt: "When you got something wrong, say so plainly. Don't explain the mistake away."
3. Give Muse today's date in its instructions (it wrote `2025-10-??` in its decision log).
4. Muse designs `write_proposal` (`.py` only, `tools/proposed/` only, syntax-checked on write). This is challenge 3, and it unblocks challenge 4.
5. Later: test proposals in a separate process with a timeout. This is the first time Muse would run its own code, so it needs its own safety discussion.
