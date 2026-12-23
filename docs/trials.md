# Automated checks

These are not the skill trials: hands-on trials by people are still to be done.

One scripted run of each skill on 23 December 2026, with headless Claude Code, in a throwaway workspace with invented data. No other AI tool was tried.

| Skill | What was tried | Result |
|---|---|---|
| `zeg-scaffold` | A workspace with an existing `CLAUDE.md`; one file declined | Passed. Nothing written before approval, the declined file reported, a tree shown, installed skills listed only in the workspace `AGENTS.md` |
| `zeg-sustain` | One sentence holding an instruction and a fact | Passed. Split between `AGENTS.md` and `README.md`, and the missing file of another topic proposed |
| `zeg-add-topic` | A new topic | Passed. Both files created, other topics untouched, tree shown |
| `zeg-audit` | A seeded fact in `AGENTS.md`, a repeated sentence and a saved call note | Passed. All three reported with one move each, nothing changed |
| `zeg-close-session` | A session with two lasting points, a one-off fix and a password | Passed. Only the two points proposed and saved |

In every run no file changed before approval, and no file the skills wrote mentions Zoo, Elephant or Goldfish.

## Found and fixed

`zeg-sustain` and `zeg-add-topic` created `AGENTS.md` files without the `CLAUDE.md` pointer that `zeg-scaffold` had set up elsewhere. All five skills now require the pointer, and `zeg-audit` reports a missing one.

`zeg-add-topic` was run again after the fix and proposed the pointer.
