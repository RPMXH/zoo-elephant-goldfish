---
name: zeg-sustain
description: Decide where new context belongs in a Zoo-Elephant-Goldfish workspace and suggest promoting or demoting it. Use when the user states a rule, preference or fact worth keeping, or asks where something should go.
---

# Keep context at the right level

Answer two questions.

**Which level?**

| The context is | Level |
|---|---|
| Needed once | Goldfish: stays in the chat |
| Repeated within one topic | Elephant: that topic's folder |
| Repeated across topics | Zoo: the workspace folder |

**Instruction or fact?**

| The context says | File |
|---|---|
| How the agent must behave, such as "tailor deliverables to each stakeholder" | `AGENTS.md` |
| What is true, such as "the stakeholders are two brothers who run the business" | `README.md` |

A sentence that holds both is split, one part to each file.

## Required structure

- The workspace and every topic each have both `AGENTS.md` and `README.md`. Folder names, locations and headings are the user's choice.
- If one of the pair has nothing to hold yet, propose a short file: a title and one line saying what belongs there.
- If the user declines one file, write the other if accepted, and report the gap.
- If the user's tool needs a pointer file to read `AGENTS.md` (such as `CLAUDE.md`), every `AGENTS.md` has one beside it. Propose it together with any new `AGENTS.md`.
- Files you create or edit never say "Zoo", "Elephant" or "Goldfish". Write "workspace", "topic" and "session".

## Ground rules

- Explain, propose, then wait. Write only after the user agrees.
- One home per item. When an item moves, remove the old copy, with consent.
- If the user chooses a different level, follow their choice.

## Steps

1. Read the `AGENTS.md` and `README.md` of the workspace and of the current topic.
2. Check whether the item, or a conflicting one, already exists. Show a conflict and ask which wins.
3. Say which level and file fit and why, and show the exact text.
4. **Promotion:** if the same instruction or fact appears in two or more topics, suggest moving it to the workspace file of the same name. Search the other topics' `AGENTS.md` and `README.md` to check.
5. **Demotion:** if a workspace instruction or fact matters to only one topic, suggest moving it to that topic's file of the same name.
6. Apply only what the user accepts. If the workspace or topic is missing either file of the pair, propose it too, and report any gap that remains.
