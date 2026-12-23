---
name: zeg-scaffold
description: Set up a Zoo-Elephant-Goldfish workspace, in an empty folder or around existing instruction files. Use when the user wants to organise what their AI assistant remembers, or asks to start using ZEG.
---

# Scaffold a ZEG workspace

Three levels of context:

- **Zoo:** instructions, facts and resources shared by every topic. Lives in the workspace folder.
- **Elephant:** one topic that is remembered. Lives in that topic's folder.
- **Goldfish:** one session. Lives only in the chat; never save it to a file.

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

- Propose, then wait. Create or change a file only after the user agrees to that file. The structure is required; the content is the user's.
- Never overwrite an existing file.
- Use the user's own words and folder names. Do not impose a profession.

## File trees

Show the user's own workspace as a tree when you propose and again when you report. Show only folders, `AGENTS.md` and `README.md`, and mark each file **new**, **edit**, **unchanged** or **missing**. This example is an illustration: use the user's real folder names and layout.

```text
my-workspace/
├── AGENTS.md          new
├── README.md          edit
├── vulnerabilities-mitigation/
│   ├── AGENTS.md      new
│   └── README.md      new
└── framework-measurement/
    ├── AGENTS.md      missing
    └── README.md      unchanged
```

## Steps

1. **Look first.** List the folder. Read any `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` and the `README.md` of the workspace and of each folder that may be a topic.
2. **Ask, one question at a time**, skipping what the files already answer:
   - What is a topic for you? For example, a repository or an initiative.
   - What is a session? For example, a pull request or a task.
   - Which topics are active now?
   - How should the agent behave everywhere, and in particular topics?
   - What facts hold everywhere, such as who the workspace belongs to?
3. **Propose** before writing:
   - The workspace `AGENTS.md`: behaviour that applies everywhere, including to read a topic's `AGENTS.md` and `README.md` before working on it.
   - The workspace `README.md`: who the workspace belongs to, where topics live and what they are.
   - For each topic, an `AGENTS.md`: how to behave on that topic.
   - For each topic, a `README.md`: goal, owners, stakeholders, deliverables.
   - Leave unknowns out; do not invent them.
   - If any `zeg-` skills are installed in the workspace, a short list in the workspace `AGENTS.md` saying when to use each. Name only installed skills, and nowhere else.
4. **Handle existing files.** For each line, show the level (Zoo or Elephant) and the file (`AGENTS.md` or `README.md`) you propose. Merge only what the user accepts, and keep the rest where it is. If the user's tool reads a file other than `AGENTS.md`, propose a short file beside each `AGENTS.md` pointing to it.
5. **Write** only the accepted files and edits.
6. **Report** what was written, what was left unchanged, and any missing file.
