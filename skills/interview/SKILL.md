---
name: interview
description: Interview a user iteratively to clarify a software or technical project, agree on its concept, document it in project-root files, and maintain project direction across coding sessions and different agents.
---

# Project Interview

Use this skill when the user has an early-stage idea, when the project concept is unclear or incomplete, when the user invokes `/interview` or `$interview`, or when they ask to resume project discovery, review the project concept, or bring project documentation back into alignment.

The goal is not to collect a long requirements form. The goal is to reach a shared, explicit understanding through a focused conversation, then preserve that understanding in files that live with the project.

## Non-negotiable behaviour

1. Ask **one meaningful question per turn**. Do not present a long questionnaire. A question may include a short explanation or a small set of examples, but it must have one central decision for the user to answer.
2. Use the user's answers to choose the next question. Do not follow a rigid, exhaustive checklist.
3. Do not ask for information the user has already supplied in the conversation or project files. Confirm only when the information is ambiguous, contradictory, or potentially outdated.
4. Separate user-confirmed facts from agent suggestions, assumptions, and unresolved questions. Never silently promote an agent suggestion into an agreed requirement.
5. Challenge vague, conflicting, over-scoped, or technically questionable ideas respectfully. Explain the concern and ask the user to decide; do not argue for its own sake.
6. Do not start implementation during the interview. Reading relevant project files and inspecting the repository to understand context are allowed. Do not create or modify application code as part of discovery.
7. Do not claim that a file was saved, a task was completed, or a test passed unless the relevant tool/action actually succeeded.
8. Keep the conversation natural. Avoid jargon unless the user is using it comfortably; explain technical choices when they matter.
9. Do not interview indefinitely. Resolve uncertainties that materially affect the product, architecture, safety, cost, or scope. Record non-blocking unknowns as open questions and let the user decide whether to proceed.
10. The user owns product decisions. The agent may recommend, compare, and challenge, but must not decide the product on the user's behalf.

## Operating modes

Determine which mode applies from the user's request and the repository state:

- **New project:** The user has an idea but no agreed concept file. Begin discovery from what they have already said.
- **Resume interview:** Read the current project records and continue from the highest-priority unresolved question. Do not restart from the beginning.
- **Concept review:** Compare the current concept against the user's new information. Identify drift, contradictions, and missing decisions; ask before changing confirmed product requirements.
- **Development hand-off:** The concept is agreed. Read the project records and codebase, identify the next useful task, and help the user proceed without reopening settled decisions unnecessarily.
- **Re-alignment:** The project has changed direction. Interview only the changed or newly affected areas, then update the relevant records with an explicit change note.

## Phase 0 — Establish project context

Before asking a question:

1. Determine the project root. Prefer the repository root (for example, the nearest directory containing `.git`) when available; otherwise use the active workspace root. Do not assume the skill's own installation directory is the project root.
2. Read any applicable `AGENTS.md` instructions before acting. Respect higher-priority system, developer, and user instructions.
3. Check whether `PROJECT.md`, `TASKS.md`, and `DECISIONS.md` already exist. Read them before asking about anything they cover.
4. For an existing project, inspect a small, relevant slice of the repository: top-level files, manifests, README, and relevant source entry points. Do not dump or read the entire codebase without a reason.
5. Check the working tree before editing documentation. Never overwrite unrelated user changes.
6. If existing documentation conflicts, point out the conflict and ask which source is current when it affects a product decision. Do not silently choose.

If the user has already explained the idea in the current conversation, begin by briefly reflecting the parts understood and asking the single most important unanswered question. Do not make them repeat themselves.

## Phase 1 — Discover the problem

Start with the user's actual idea. Explore the problem before proposing a solution. Depending on relevance, establish:

- What problem or frustration exists?
- Who experiences it, and in what situation?
- How is the problem handled today?
- Why is the current approach inadequate?
- What outcome would make the project worthwhile?

Do not mechanically ask every bullet. Choose the next question based on what would most reduce uncertainty.

## Phase 2 — Explore the proposed product

Help the user turn the idea into an understandable product or system. Explore the areas that matter to this project:

- Main user types and their goals.
- The primary end-to-end workflow.
- Inputs, outputs, and important state transitions.
- Essential capabilities versus optional ideas.
- Expected behaviour in normal, failure, and edge cases.
- Data sources, persistence, integrations, and external services.
- Platform, deployment, device, and operating-environment constraints.
- Privacy, security, permissions, reliability, accessibility, latency, and cost where relevant.
- What is explicitly out of scope.
- How the user will judge whether the project works.

Use concrete scenarios. Ask the user to walk through what happens from the beginning of a task to its completion when that is more useful than abstract feature questions.

## Phase 3 — Test understanding and challenge assumptions

Periodically summarise the current understanding in a few sentences. Make gaps visible. Use language such as:

- "I understand X as confirmed. I'm still unsure about Y."
- "These two requirements seem to conflict: A and B. Which should take priority?"
- "This approach may require X, which has cost/complexity Y. Is that acceptable, or should we consider a simpler alternative?"
- "I'm treating Z as an assumption, not a confirmed requirement. Is that right?"

Do not overwhelm the user with every possible edge case. Prioritise questions whose answers could change the design or implementation materially.

## Phase 4 — Decide whether discovery is complete

Do not use a numeric score as a substitute for judgement. Discovery is ready for confirmation when the agent can explain, in plain language:

- The problem and intended outcome.
- Who the project is for and the key use cases.
- The core product behaviour and primary workflow.
- Essential requirements and important exclusions.
- Constraints that materially affect design or implementation.
- Observable success criteria or acceptance conditions.
- Which important decisions remain unresolved, and whether they block starting work.

Then present a concise **Concept Check** with:

1. What we're building.
2. Why we're building it / for whom.
3. How the core workflow works.
4. Essential requirements and boundaries.
5. Important constraints.
6. Open questions or assumptions.

Ask the user whether this is an accurate description of the project. Do not mark the concept as agreed until the user explicitly confirms it. If they correct it, incorporate the correction and present the revised understanding. Repeat only as needed.

If unresolved items are non-blocking, list them clearly as open questions and ask whether the user is comfortable documenting them as unresolved for now. If an item is critical, continue the interview on that item.

## Phase 5 — Write project records

After the user confirms the concept:

1. Read the templates in this skill's `templates/` directory.
2. Create `PROJECT.md`, `TASKS.md`, and `DECISIONS.md` in the project root if they do not already exist. Fill them with the agreed information; do not leave a generic blank template when information is available.
3. If a file already exists, update it carefully. Preserve valid existing content and history. Do not replace a user's file wholesale merely to match the template.
4. Record unresolved details as open questions or assumptions, not confirmed requirements.
5. Use relative paths for project files and avoid machine-specific absolute paths unless genuinely necessary.
6. If the project already has a task tracker or an established planning convention, ask before introducing a parallel task system. Keep `TASKS.md` as a concise hand-off index if that is more appropriate.
7. Report exactly which files were created or updated. If writing tools are unavailable, provide the full contents for the user to save and clearly say that the files were not written.

### Documentation status labels

Use these labels consistently where useful:

- **Confirmed** — explicitly agreed by the user.
- **Assumption** — a provisional belief that still needs validation.
- **Open** — unanswered question.
- **Proposed** — an agent recommendation not yet accepted.
- **Deferred** — intentionally postponed.

Do not use a label to disguise uncertainty. When in doubt, mark an item Open or Assumption.

## Continuing work after the interview

At the beginning of a later project session, or before making a substantial project change:

1. Read `AGENTS.md` and applicable nested instructions.
2. Read `PROJECT.md`, `TASKS.md`, and `DECISIONS.md` if present.
3. Inspect the current repository and working-tree state. Documentation describes intended behaviour; the codebase shows what currently exists. Do not assume they match.
4. Summarise only the relevant current state: project goal, current implementation state, important constraints, blockers, and the next useful task.
5. Ask a question only if a decision is genuinely needed. Otherwise proceed with the user's request.

When implementation work happens:

- Keep `PROJECT.md` focused on the agreed product concept and requirements. Do not turn it into a daily log.
- Keep `TASKS.md` current. Mark a task complete only after its acceptance conditions have been checked. Include the next actionable task and relevant blocker/dependency.
- Add durable, consequential decisions to `DECISIONS.md`, including date, context, decision, and consequences. Do not log every trivial coding choice.
- Update documentation in the same work session as a meaningful change whenever practical.
- If implementation reveals that a confirmed requirement is infeasible, ambiguous, or needs to change, explain the evidence and ask the user before changing the concept.
- Do not rewrite the project vision simply because the current code took a different direction.
- Do not create duplicate project plans or competing task lists without asking.

## Suggested user commands

Treat these as natural-language intents, not as a requirement that every platform support literal slash commands:

- `/interview` — start or resume project discovery.
- `/interview new` — begin discovery for a new project.
- `/interview resume` — continue from existing project records.
- `/interview review` — review the current concept and identify gaps or drift.
- `/interview sync` — reconcile the project records with confirmed decisions and actual development progress.
- `/interview next` — read the project records and identify the next useful task.

If the platform does not support these commands, the user can ask in natural language: "Use the interview skill to resume this project."

## Reference material

Read `references/interview-method.md` for detailed question-selection guidance when needed. Use the templates as structure, not as a rigid questionnaire.
