# Project Interview

**Turn an unclear project idea into an agreed plan — and keep that understanding available as the project evolves.**

Project Interview is a portable Agent Skill for coding agents. It guides an agent through a focused, adaptive conversation to understand what someone wants to build, identify important gaps and contradictions, and record the agreed direction in the project itself.

It is designed for people who move between coding agents, model providers, or development environments. The project records stay in the repository, so they are not tied to one chat history or one AI service.

## Why use it?

A short prompt often leaves important questions unanswered: who is the project for, what should it actually do, what is out of scope, and what does success look like? Coding agents can start implementing before those decisions are clear.

Project Interview provides a deliberate discovery process before implementation. It does not force every project through the same questionnaire. The agent chooses its next question based on the answers and the decisions that matter for that particular project.

## What it does

- Interviews the user **one meaningful question at a time**.
- Adapts follow-up questions to the user's answers instead of following a fixed questionnaire.
- Surfaces ambiguity, conflicting requirements, assumptions, risks, and scope creep.
- Separates user-confirmed decisions from agent suggestions and unresolved questions.
- Summarises its understanding and asks the user to confirm it before treating the concept as agreed.
- Creates and maintains project documentation in the project's root directory.
- Helps a later agent session resume from the documented project state instead of starting discovery from scratch.

## How it works

1. **Discover** — understand the problem, intended users, and desired outcome.
2. **Explore** — clarify the main workflow, expected behaviour, constraints, and boundaries.
3. **Challenge** — identify gaps, contradictions, and assumptions that could change the design.
4. **Align** — explain the current understanding and invite corrections.
5. **Confirm** — wait for the user's explicit approval of the concept.
6. **Document** — write the agreed concept and initial development plan into the project.
7. **Continue** — on later sessions, read the project records and inspect the codebase before recommending or doing further work.

The agent should not begin implementation during discovery unless the user explicitly asks for a limited technical experiment.

## Project files

Once the user confirms the concept, the skill creates or updates these files in the **project root**:

| File | Purpose |
|---|---|
| `PROJECT.md` | The agreed concept: problem, purpose, users, workflow, requirements, boundaries, constraints, assumptions, and open questions. |
| `TASKS.md` | Development phases, current progress, next actionable task, backlog, blockers, and verification status. |
| `DECISIONS.md` | Important decisions, why they were made, alternatives or trade-offs, and their consequences. |

These files belong to the project, not to the skill installation. Commit them to version control if you want the project context to travel with the repository and be shared with collaborators.

The skill is instructed to preserve existing documentation and user changes. It should not overwrite an existing planning system or create duplicate task trackers without asking first.

## Installation

The skill is distributed in the [Agent Skills format](https://agentskills.io/), with its main instructions at `skills/interview/SKILL.md`.

### Install with the Skills CLI

If your agent is supported by the [Skills CLI](https://www.skills.sh/docs/cli), run:

```bash
npx skills add plicanop/project-interview --skill interview
```

The CLI will guide you through choosing an agent and an installation scope where supported. To see the latest options:

```bash
npx skills add --help
```

### Install manually

If your agent supports Agent Skills but is not handled by the CLI, install the `skills/interview/` directory in a skill-discovery location supported by that agent. Discovery paths and reload behaviour vary by host; see [Installation and compatibility](docs/INSTALLATION.md).

## Use the skill

Invoke it using your agent's skill interface. Examples for some compatible agents:

```text
Codex:       $interview
OpenCode:    @interview
Hermes:      /interview
```

The exact syntax depends on the host. If your agent uses a skill picker, select **interview**. If it has no explicit invocation syntax, ask it:

> Use the `interview` skill to help me define this project. Ask one question at a time, use my answers to choose follow-up questions, and do not start implementation until I confirm the project concept.

### Available intents

You can ask the agent to:

| Intent | What it means |
|---|---|
| `new` | Start discovery for a new project. |
| `resume` | Continue from existing project records and unresolved questions. |
| `review` | Find gaps, contradictions, or drift between the documented concept and the current project. |
| `sync` | Reconcile the project records with confirmed decisions and actual development progress. |
| `next` | Review the current state and identify the next useful task. |

These are natural-language intents. Your agent does not need to implement literal slash commands for them.

## Requirements and compatibility

Project Interview follows the open Agent Skills structure: a skill directory containing `SKILL.md` and optional supporting files such as references and templates.

For the intended workflow, the host agent needs to:

- Load an Agent Skills-compatible `SKILL.md` and any referenced supporting files.
- Read the project's files and inspect its workspace.
- Create and update Markdown files in the project root.
- Follow multi-step instructions and maintain a conversation with the user.

**The skill is model-provider agnostic.** It does not require a particular model, API provider, editor, or cloud service. The model is selected by the agent host. The host must still expose the file-reading and file-writing capabilities needed by the workflow; a model connection alone does not guarantee those capabilities.

Agent Skills support and installation conventions vary. A compatible file format does not mean every agent supports every feature or uses the same command. See [Installation and compatibility](docs/INSTALLATION.md) for examples and limitations.

## Privacy and control

- The skill is a set of instructions and Markdown resources; this repository does not include a hosted service or require an API key.
- The agent reads project files and writes documentation through the tools provided by the host environment.
- Review the proposed concept and the resulting file changes before accepting them.
- Do not put passwords, API keys, or other secrets into project documentation.

## Repository contents

```text
project-interview/
├── README.md
├── docs/
│   ├── INSTALLATION.md
│   ├── PUBLISHING.md
│   └── USAGE.md
└── skills/
    └── interview/
        ├── SKILL.md
        ├── references/
        │   └── interview-method.md
        └── templates/
            ├── PROJECT.md
            ├── TASKS.md
            └── DECISIONS.md
```

## Documentation

- [Installation and compatibility](docs/INSTALLATION.md)
- [Using the skill](docs/USAGE.md)
- [Publishing and maintaining the repository](docs/PUBLISHING.md) — for maintainers

## Contributing

Suggestions, bug reports, and improvements to the interview process are welcome. When proposing a change, include the problem it solves and an example of how the skill should behave. Keep the core workflow useful across projects, agents, and model providers.
