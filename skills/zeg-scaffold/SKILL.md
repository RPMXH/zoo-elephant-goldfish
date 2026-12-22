---
name: zeg-scaffold
description: Set up a Zoo-Elephant-Goldfish workspace, in an empty folder or around existing instruction files. Use when the user wants to organise what their AI assistant remembers, or asks to start using ZEG.
---

# Scaffold a ZEG workspace

Three levels of context:

- **Zoo:** rules and resources shared by every topic. Lives in the workspace `AGENTS.md`.
- **Elephant:** one topic that is remembered. Lives in that topic's `README.md`.
- **Goldfish:** one session. Lives only in the chat; never save it to a file.

## Ground rules

- Propose, then wait. Create or change a file only after the user agrees to that file.
- Never overwrite an existing file.
- Use the user's own words and folder names. Do not impose a structure or a profession.

## Steps

1. **Look first.** List the folder. Read any `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` and top-level READMEs.
2. **Ask, one question at a time**, skipping what the files already answer:
   - What is a topic for you? For example, a repository or an initiative.
   - What is a session? For example, a pull request or a task.
   - Which topics are active now?
   - Which rules apply to all of them?
3. **Propose** before writing:
   - The Zoo `AGENTS.md`: shared rules, where topics live, and the instruction to read a topic's README before working on it.
   - One `README.md` per topic: goal, owners, stakeholders, deliverables, topic rules. Leave unknowns out; do not invent them.
4. **Handle existing files.** Show which lines you would treat as Zoo and which as Elephant. Merge only what the user accepts, and keep the rest where it is. If the user's tool reads a file other than `AGENTS.md`, propose a short line there pointing to it.
5. **Write** only the accepted files and edits.
6. **Report** what was written and what was left unchanged.
