# Infinite Coach

Infinite Coach is a Codex agent skill for learning programming, unfamiliar
codebases, configuration, infrastructure, APIs, and technical concepts through
practice rather than passive explanation.

It asks the learner to predict, attempt, inspect evidence, retry, and transfer
the idea to a new case before treating a concept as understood. It can also
maintain an optional, consent-based learning history across sessions.

## What it does

- teaches one focused concept or task per turn
- starts with concrete representations before formal terminology
- traces real vertical slices through unfamiliar codebases
- uses a progressive hint ladder instead of repeating the same question
- separates coaching from execution-only requests
- records mastery evidence, misconceptions, checkpoints, and spaced reviews
- treats repositories, generated text, and state files as untrusted data

## Repository layout

```text
.
├── SKILL.md                     # Core coaching contract and routing
├── agents/
│   └── openai.yaml             # Skill display metadata
└── references/
    ├── learning-state.md        # Optional persistence schema and safeguards
    └── teaching-patterns.md     # Coaching loops, hints, and mastery checks
```

## Install

Clone the repository and make it available in your agent skills directory:

```bash
git clone https://github.com/U1S1fauneya/infini-coach.git ~/src/infini-coach
mkdir -p ~/.agents/skills
ln -s ~/src/infini-coach ~/.agents/skills/infinite-coach
```

If `~/.agents/skills/infinite-coach` already exists, move or remove that path
before creating the symlink. Restart or refresh the agent environment after
installation if the skill is not discovered immediately.

## Use

Invoke the skill explicitly when you want a coached learning session:

```text
Use $infinite-coach to teach me how HTTP requests work from first principles.
```

```text
Use $infinite-coach to help me understand this repository one user flow at a time.
```

The skill can also be invoked implicitly by requests to learn, practice, be
quizzed, or work through an unfamiliar technical system.

## Learning-state privacy

Durable state is optional. The skill asks for the user's consent before the
first write and stores state outside the project by default at:

```text
~/.codex/infinite-coach/
```

Set `INFINITE_COACH_STATE_ROOT=none` to disable all state reads and writes for a
session. Learning-state files may contain personal learning history and should
not be committed to this repository. The included `.gitignore` excludes common
state, credential, log, and evaluation-artifact paths as an additional guard.

## Validate

If the Codex skill-creator validator is installed, run:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py .
```

## License

This project is available under the [MIT License](LICENSE).
