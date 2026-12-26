# Using Project Interview

Project Interview is meant to be a continuing project-discovery and project-alignment workflow, not a one-time questionnaire.

## Start a new project

Invoke the skill and describe the idea in your own words. You do not need to prepare a formal brief first.

The agent should:

1. Read the relevant project instructions and check whether project records already exist.
2. Understand the problem before jumping to a technical solution.
3. Ask one meaningful question at a time.
4. Use your answers to choose the next question.
5. Clarify important scope, workflow, constraints, and success criteria.
6. Summarise the concept and ask you to confirm it.
7. Write project records only after you approve the concept.

You can answer briefly, change your mind, or ask the agent to explain a technical trade-off. The interview should follow the project rather than force you through a fixed checklist.

## Resume an interview

Use the `resume` intent when discovery was interrupted or when open questions remain. The agent should read `PROJECT.md`, `TASKS.md`, and `DECISIONS.md` before asking anything, then continue from the most important unresolved point.

## Review a project

Use `review` when the project has changed or when you want to check whether the documentation still describes what you intend to build. The agent should identify mismatches and ask before changing confirmed requirements.

## Sync project records

Use `sync` after a meaningful development session or a change in direction. The agent should compare the records with the actual codebase and update only what is supported by completed work or confirmed decisions.

A task should not be marked complete merely because code was written. Its stated acceptance conditions should be checked.

## Find the next task

Use `next` when you want to continue development. The agent should read the project records, inspect the current repository state, identify blockers, and recommend one actionable next step.

## The three project records

### `PROJECT.md`

This is the durable description of the agreed product. It should answer:

- What problem are we solving, and for whom?
- What are we building?
- What does the main workflow look like?
- What is essential, optional, and explicitly out of scope?
- Which constraints materially affect the design?
- How will we know the project works?
- Which assumptions and open questions remain?

It is not a daily progress log.

### `TASKS.md`

This is the current development hand-off. It should show:

- Development phases and actionable tasks.
- What is complete, in progress, or blocked.
- Dependencies and verification status.
- The next recommended task.

If the project already uses an issue tracker or another task system, the agent should ask before creating a competing plan. `TASKS.md` can instead act as a short pointer to that system.

### `DECISIONS.md`

This is a concise record of consequential decisions. For each decision, record the date, context, decision, and relevant trade-offs or consequences. Do not fill it with trivial implementation details.

## Status labels

The skill uses these labels to avoid confusing proposals with decisions:

- **Confirmed** — explicitly agreed by the user.
- **Proposed** — suggested by the agent but not yet accepted.
- **Assumption** — a provisional belief that still needs validation.
- **Open** — an unanswered question.
- **Deferred** — intentionally postponed.

## User control

The agent can recommend and challenge, but the user owns product decisions. It should not silently turn suggestions into requirements, mark a concept as agreed without confirmation, or change a confirmed direction just because implementation becomes inconvenient.

Review the file changes before accepting them, especially in an existing project with prior documentation or local modifications.
