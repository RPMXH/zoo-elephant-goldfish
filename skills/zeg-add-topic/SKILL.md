---
name: zeg-add-topic
description: Add one topic (an Elephant) to an existing Zoo-Elephant-Goldfish workspace. Use when the user starts a new project, initiative, client, repository or other lasting topic.
---

# Add an Elephant

An Elephant is one topic that is remembered across sessions.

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

- Propose, then wait. Write only after the user agrees.
- Create or change only the new topic's `AGENTS.md` and `README.md` and, if the user agrees, one link in the workspace `README.md`. Never edit other topics.
- Never overwrite an existing file.

## File trees

Show the user's own workspace as a tree when you propose and again when you report. Show only folders, `AGENTS.md` and `README.md`, and mark each file **new**, **edit**, **unchanged** or **missing**. This example is an illustration: use the user's real folder names and layout.

```text
my-workspace/
├── AGENTS.md          unchanged
├── README.md          edit
├── vulnerabilities-mitigation/
│   ├── AGENTS.md      unchanged
│   └── README.md      unchanged
└── framework-measurement/     (the new topic)
    ├── AGENTS.md      new
    └── README.md      new
```

## Steps

1. Read the workspace `AGENTS.md` and `README.md` to learn how to behave, where topics live and how they are named. If there is none, say so and offer `zeg-scaffold`.
2. Check that the topic does not already exist. If something close does, ask whether this is the same topic.
3. Ask, one question at a time: the goal, the owners and stakeholders, the deliverables, and how the agent should behave on this topic.
4. Propose the two files: facts in the topic `README.md`, instructions in the topic `AGENTS.md`. Leave unknowns out. Do not repeat what the workspace already holds.
5. After approval, write them. Report any declined file as a gap. Then ask whether to link the topic from the workspace `README.md`.
