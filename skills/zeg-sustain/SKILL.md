---
name: zeg-sustain
description: Decide where new context belongs in a Zoo-Elephant-Goldfish workspace and suggest promoting or demoting rules. Use when the user states a rule, preference or fact worth keeping, or asks where something should go.
---

# Keep context at the right level

| The context is | Level | Where it goes |
|---|---|---|
| Needed once | Goldfish | Stays in the chat |
| Repeated within one topic | Elephant | That topic's `README.md` |
| Repeated across topics | Zoo | The workspace `AGENTS.md` |

## Ground rules

- Explain, propose, then wait. Write only after the user agrees.
- One home per rule. When a rule moves, remove the old copy, with consent.
- If the user chooses a different level, follow their choice.

## Steps

1. Read the Zoo file and the README of the current topic.
2. Check whether the rule, or a conflicting one, already exists. Show a conflict and ask which wins.
3. Say which level fits and why, and show the exact text and file.
4. **Promotion:** if the same rule appears in two or more Elephants, suggest moving it to the Zoo. Search the other topic READMEs to check.
5. **Demotion:** if a Zoo rule matters to only one topic, suggest moving it to that Elephant.
6. Apply only what the user accepts.
