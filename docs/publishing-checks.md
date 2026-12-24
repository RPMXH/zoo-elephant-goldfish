# Publishing checks

Two checks run on 24 December 2026, before this repository was made public. Each covered every file on every branch and the full git history.

## No copying from the Elephant-Goldfish Model

Compared with [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) at commit `b60338c` (22 December 2026, 367 files, including code, docs, agent and skill text, and artwork).

**Method:** both sets of files were lowercased and split into words. Any run of eight words in a row found in both is a match.

| File | Matches | Why |
|---|---:|---|
| `LICENSE` | All | The standard Apache 2.0 text, which both projects use unchanged |
| `README.md` | 2 | Both are the link to that repository in the credit |
| Every other file, including all five skills | 0 | |

No logo or artwork is copied: this repository has no images. The credit says ZEG is inspired by that model, does not extend it, shares no code with it, and is not a Google product or endorsed by Google.

**Result:** passed.

## No leaked names or content

**Method:** every file, and every line ever added in the history, was searched for employer, team, project, tool and ticket names, for person names, and for ticket-style identifiers. The examples were then read by hand to confirm they are invented.

**Result:** passed. The only real name is the copyright holder in `NOTICE`. All example names (people, topics, repositories) are invented.

These checks are not legal advice.
