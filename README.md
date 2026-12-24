<p align="center">
  <img src="assets/banner.svg" width="640" height="210" alt="Zoo-Elephant-Goldfish: organise what your AI remembers">
</p>

# Zoo-Elephant-Goldfish

A way to organise what your AI assistant remembers. It is for anyone who works with AI across several topics: engineers, product and project managers, team leads and others.

Re-explaining everything in each chat wastes time. Loading everything into every chat buries what matters. Zoo-Elephant-Goldfish (ZEG) is a context engineering model: it sorts context by **how widely it applies and how long it is kept**, so the AI loads only what the current work needs.

## Built on progressive disclosure

The logic behind the model and its skills is **progressive disclosure**, a core principle of context engineering: show the AI context when the work needs it, not all at once.

1. **Start broad.** The agent reads the workspace pair, which applies to everything and says where topics live.
2. **Open one topic.** It then reads the files of the topic in hand, and leaves the other topics alone.
3. **Add the session.** Your request brings the rest, and it is not saved.

Each level stays small because detail lives one step further in. When choosing where something goes, put it at the narrowest level that still reaches everyone who needs it.

## The model

| Level | Scope | What it covers |
|---|---|---|
| 🦓 **Zoo** | The whole workspace | Instructions, facts, agents, skills, docs and tooling reused across topics |
| 🐘 **Elephant** | One topic, remembered | Instructions and facts for that topic: goals, owners, stakeholders, deliverables |
| 🐠 **Goldfish** | One session, forgotten | The request in the chat; nothing saved to disk |

### For engineers

A topic is a repository and a session is a pull request.

- 🦓 **Zoo:** your workspace folder, with the coding standards and skills every repository shares.
- 🐘 **Elephant:** a repository, such as `vulnerabilities-mitigation`, with how to build and test it and who owns it.
- 🐠 **Goldfish:** the pull request that upgrades one dependency. The AI reads the Zoo, then this Elephant. When the pull request is done, you keep what is worth keeping and let the rest go.

### For non-engineers

A topic is an initiative and a session is a task.

- 🦓 **Zoo:** your workspace folder, with the team's writing style and report templates.
- 🐘 **Elephant:** an initiative, such as `framework-measurement`, with its goals, stakeholders and deliverables.
- 🐠 **Goldfish:** the task of drafting this month's status update. The AI reads the Zoo, then this Elephant. When the update is sent, you keep any decision or change of plan and let the rest go.

## Two files at each level

The workspace and every topic each have the same pair:

| File | Holds | Workspace example | Topic example |
|---|---|---|---|
| `AGENTS.md` | **Instructions:** how the agent must behave at this level | "Be clear, succinct and unambiguous." | "Tailor each deliverable to each stakeholder." |
| `README.md` | **Facts:** the context of this level and how it is organised | "This workspace belongs to Robin Vale." | "The stakeholders are Sam and Alex Reed, who are brothers." |

## Where does something go?

First pick the level:

- Needed once: **Goldfish**. Leave it in the chat.
- Repeats within a topic: **Elephant**.
- Repeats across topics: **Zoo**.

Then pick the file: `AGENTS.md` for how to behave, `README.md` for what is true.

Before closing a session, move anything worth keeping up to the Elephant or the Zoo.

## Principles

- **Generic.** You name your own topics and sessions. There are no profession presets.
- **Structure is required, content is yours.** The workspace and every topic have both files. Skills explain and propose, change files only after you agree, and report a file you decline.
- **The model stays out of your files.** They say workspace, topic and session, not Zoo, Elephant or Goldfish.
- **Vendor-neutral.** Instructions live in `AGENTS.md`, facts in `README.md`, and skills use the open `SKILL.md` format.
- **The Goldfish leaves nothing on disk.** Forgetting is deliberate.

## Skills

| Skill | What it does |
|---|---|
| [`zeg-scaffold`](skills/zeg-scaffold/SKILL.md) | Set up a workspace, reusing instruction files you already have |
| [`zeg-add-topic`](skills/zeg-add-topic/SKILL.md) | Add one Elephant to an existing Zoo |
| [`zeg-sustain`](skills/zeg-sustain/SKILL.md) | Place new context at the right level as the workspace grows |
| [`zeg-audit`](skills/zeg-audit/SKILL.md) | Report a bloated Zoo, stale Elephants, and misplaced or duplicated content |
| [`zeg-close-session`](skills/zeg-close-session/SKILL.md) | Propose what to keep from a session, and let the rest go |

## Install

Each skill is a folder, `skills/<name>/`, holding a `SKILL.md` file. To use one:

- **If your agent supports skills:** copy the folder into the location it reads skills from.
- **If it only reads `AGENTS.md`:** copy the folder into your workspace and add a line to `AGENTS.md` telling the agent when to read that `SKILL.md`.

## How ZEG differs from EGM

ZEG is inspired by Google's Elephant-Goldfish Model (EGM): see [egm.dev](https://egm.dev) and [its repository](https://github.com/google/elephant-goldfish-model).

The two answer different questions:

- **EGM splits roles.** An elephant with full context drafts, and goldfish with none review.
- **ZEG splits scope.** It decides how long, and how widely, each piece of context is kept.

ZEG does not extend EGM and shares no code with it. It is an independent project: not a Google product, and not endorsed or supported by Google.

The ZEG artwork is drawn from scratch as a nod to the EGM logo: an elephant and a goldfish, here standing on the Zoo. It is not Google's logo and implies no endorsement.

## Licence

[Apache 2.0](LICENSE). See [NOTICE](NOTICE).

The only official source is [github.com/RPMXH/zoo-elephant-goldfish](https://github.com/RPMXH/zoo-elephant-goldfish). Copies elsewhere are not maintained or checked here, so install the skills from this repository. To report a problem or suggest a change, [open an issue](https://github.com/RPMXH/zoo-elephant-goldfish/issues).
