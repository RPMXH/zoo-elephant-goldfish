---
name: zeg-audit
description: Report drift in a Zoo-Elephant-Goldfish workspace, such as a bloated Zoo, stale topics, misplaced or duplicated content and saved session notes. Use when the user asks for a health check or cleanup of their workspace context.
---

# Audit the workspace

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

- Report and suggest. Make no edits, moves or deletions unless the user agrees to that specific finding.
- Base each finding on something you read. If you cannot tell, ask instead of guessing.

## File trees

Show the user's own workspace as a tree at the top of the report. Show only folders, `AGENTS.md` and `README.md`, and mark each file **new**, **edit**, **unchanged** or **missing**. This example is an illustration: use the user's real folder names and layout.

```text
my-workspace/
├── AGENTS.md          unchanged
├── README.md          edit
├── vulnerabilities-mitigation/
│   ├── AGENTS.md      edit
│   └── README.md      unchanged
└── framework-measurement/
    ├── AGENTS.md      missing
    └── README.md      unchanged
```

## Steps

1. Read the workspace `AGENTS.md` and `README.md`, the files they point to, and every topic's `AGENTS.md` and `README.md`.
2. Look for:
   - **Bloated Zoo:** content that serves one topic, or so much text that the shared content is hard to find.
   - **Wrong file:** a fact in an `AGENTS.md`, or an instruction in a `README.md`.
   - **Missing file:** the workspace or a topic lacks `AGENTS.md` or `README.md`. Report it on every audit, even if declined before.
   - **Stale Elephant:** finished or abandoned goals, past dates, references to things that are gone. An old file alone is not stale.
   - **Duplicates:** the same instruction or fact in two or more places.
   - **Conflicts:** instructions or facts that contradict each other.
   - **Saved session notes:** notes about a single session kept as files.
   - **Missing pointer:** an `AGENTS.md` without the pointer file that other folders in the workspace have.
   - **Skill mentions:** a file names a skill that is not installed, or the skill list is anywhere but the workspace `AGENTS.md`.
3. Report each finding with the file, what you saw and **one** suggested move. Put conflicts first.
4. If there is nothing to report, say so and list what you read.
5. Ask which findings to act on.
