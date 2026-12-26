# Installation and compatibility

This guide explains how to install Project Interview in an agent that supports the Agent Skills format. The exact discovery path and invocation syntax depend on the agent.

## 1. Install with the Skills CLI

For agents supported by the Skills CLI, the simplest option is:

```bash
npx skills add plicanop/project-interview --skill interview
```

The CLI downloads the repository skill and guides you through selecting an agent and installation scope where supported. Check the current CLI options rather than relying on an old list of supported agent identifiers:

```bash
npx skills add --help
```

CLI documentation: <https://www.skills.sh/docs/cli>

## 2. Manual installation

If the CLI does not support your agent, copy the complete `skills/interview/` directory into a skill-discovery directory documented by that agent. Keep the directory structure intact because the main instructions refer to supporting files under `references/` and `templates/`.

For example, after cloning this repository:

```bash
git clone --depth 1 https://github.com/plicanop/project-interview.git
```

Copy `skills/interview/` into the appropriate location for your agent. Do not copy only `SKILL.md`; the reference and template files are part of the package.

## 3. Known agent examples

These are examples of current documented conventions, not a guarantee that every agent version or interface behaves identically. Consult the host's own documentation if its paths or commands have changed.

### Codex

Codex supports Agent Skills. Common locations are:

- User-wide: `~/.agents/skills/interview/`
- Project-local: `.agents/skills/interview/`

Invoke the skill with:

```text
$interview
```

References:
- <https://learn.chatgpt.com/docs/build-skills>
- <https://learn.chatgpt.com/docs/customization/overview>

### OpenCode

OpenCode discovers skills from `.agents/skills/` as a compatibility location, as well as its own skill directories. A project-local installation can use:

```text
.agents/skills/interview/SKILL.md
```

A user-wide installation can use:

```text
~/.agents/skills/interview/SKILL.md
```

Mention the skill in the prompt using:

```text
@interview
```

Reference: <https://opencode.ai/docs/skills>

### Hermes Agent

Hermes has its own skill directory and supports installing skills from supported sources. Its user skill directory is:

```text
~/.hermes/skills/
```

After installing the complete skill directory there, it becomes available as a slash command in Hermes:

```text
/interview
```

For current installation methods, including URL- and source-based installation, see the Hermes documentation:

- <https://hermesagent.com/docs/user-guide/features/skills>
- <https://hermesagent.com/docs/guides/work-with-skills>

## 4. Other agents and model providers

For another agent, check whether it supports the Agent Skills format or can load a `SKILL.md` directory. If it can, install the full `skills/interview/` directory in its documented skill location and invoke it using that host's syntax.

The skill does not depend on the model provider. A host may use a hosted model, a local model, or an OpenAI-compatible API. What matters is whether the host can load the instructions and give the agent access to the project workspace and file-writing tools.

If an agent cannot load skill directories, the instructions can still be provided as a prompt or imported into that agent's equivalent workflow system, but this is a manual adaptation rather than a tested native installation.

## 5. Verify the installation

After installing:

1. Start a new agent session or reload skills if the host requires it.
2. Ask the agent to list or select its available skills, if the host provides that feature.
3. Invoke `interview` and ask it to begin a new project interview.
4. Confirm that it asks one useful question at a time.
5. Do not confirm the concept yet; verify that the agent does not create project records before you approve the concept.

If the skill is not detected, check the host's documented skill directory, ensure the folder is named `interview`, and verify that `SKILL.md` is directly inside that folder.
