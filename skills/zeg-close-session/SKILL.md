---
name: zeg-close-session
description: Close a work session in a Zoo-Elephant-Goldfish workspace by proposing what to keep and letting the rest go. Use when the user says they are done, is wrapping up, or asks to close the session.
---

# Close a Goldfish session

The session itself is forgotten. Only lasting knowledge moves up.

Each level that has files has two:

- `AGENTS.md`: **instructions**, how the agent must behave at that level.
- `README.md`: **facts**, the context of that level and how it is organised.

## Required structure

- The workspace and every topic each have both `AGENTS.md` and `README.md`. Folder names, locations and headings are the user's choice.
- If one of the pair has nothing to hold yet, propose a short file: a title and one line saying what belongs there.
- If the user declines one file, write the other if accepted, and report the gap.
- If the user's tool needs a pointer file to read `AGENTS.md` (such as `CLAUDE.md`), every `AGENTS.md` has one beside it. Propose it together with any new `AGENTS.md`.
- Files you create or edit never say "Zoo", "Elephant" or "Goldfish". Write "workspace", "topic" and "session".

## Ground rules

- Never save a session log, summary or transcript.
- Write only items the user accepts, into the `AGENTS.md` or `README.md` of the workspace or a topic. If the file does not exist, propose the pair.
- Keeping nothing is a normal result.

## Steps

1. Review the session for things that will still matter next time: decisions, changed goals or owners, new constraints, corrections to how you work.
2. Drop one-off details, and anything the files already say or the work itself records.
3. List what is left. For each item give the text, the level (Elephant or Zoo) and the file: `AGENTS.md` for how to behave, `README.md` for facts. Never propose passwords, keys or other secrets.
4. Ask which to keep. The user may accept, edit or reject each.
5. Write the accepted items, replacing outdated text rather than adding a second version.
6. Report what was saved, and any missing file. Say that the rest was not saved.
