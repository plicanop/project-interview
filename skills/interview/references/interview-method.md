# Interview method reference

This reference expands the core skill. It is guidance for choosing good questions, not a script to follow from top to bottom.

## The question-selection loop

After every user response:

1. Extract what the response establishes.
2. Classify it as Confirmed, Assumption, Proposed, Open, or Deferred.
3. Identify the most consequential remaining uncertainty.
4. Decide whether that uncertainty is actually relevant to this project.
5. Ask one question that resolves it, or give a short reflection if no question is currently needed.
6. Periodically summarise the emerging concept so the user can catch misunderstandings early.

Prefer questions that discriminate between materially different designs. Avoid questions whose answer would not change scope, behaviour, constraints, acceptance criteria, or the next decision.

## Useful question patterns

### Problem and context
- "Can you describe the last time this problem happened?"
- "Who runs into this problem most often?"
- "What do they do today instead?"
- "What is the part of the current approach that fails them?"

### Product behaviour
- "Walk me through what the user does from opening the app to getting the result."
- "What should happen immediately after this action?"
- "What should the system do when that information is missing?"
- "Should this happen automatically, or only after the user asks?"

### Prioritisation and scope
- "Which of these outcomes is essential for the first usable version?"
- "What would you deliberately leave out?"
- "If we had to simplify this, which capability must remain?"

### Constraints
- "Does this need to work offline, or is an internet connection acceptable?"
- "Is there a hard limit on hosting, API, or hardware cost?"
- "Which data must remain local, and which may be sent to an external service?"
- "Is this tied to a particular operating system, device, or deployment environment?"

### Success criteria
- "What would you test to decide that this feature works correctly?"
- "What would a successful first real-world use look like?"
- "Is there a measurable target, or is success judged by a specific user workflow?"

## How to challenge an idea

Challenge with evidence, a concrete scenario, or a trade-off. Avoid vague judgements such as "that's too ambitious". Explain what makes it difficult and give the user a meaningful choice.

A useful pattern:

- Observation: state the ambiguity, contradiction, or risk.
- Consequence: explain what could go wrong or what complexity it adds.
- Choice: ask the user to confirm the requirement, narrow it, or consider an alternative.

Example:

"You want the app to work entirely offline, but the current design depends on a hosted language model. That means the core feature won't work without a connection unless we add a local model. Is offline use a strict requirement, or is it acceptable for this feature to require internet access?"

## What counts as blocking?

An unresolved question is usually blocking when its answer could change:

- The product's core purpose or target user.
- A primary workflow or data model.
- A major technology/platform decision.
- A security, privacy, legal, or safety requirement.
- An external dependency with material cost or availability risk.
- The definition of done for the first usable release.

A question is usually non-blocking when it concerns a detail that can be decided during implementation without costly rework. Record it as Open or Deferred.

## Keep the interview proportionate

- Small utility: clarify purpose, inputs, output, constraints, and success criteria; avoid enterprise-scale discovery.
- Student or portfolio project: clarify learning goals, allowed libraries, assessment constraints, scope, and demonstration criteria.
- Product/start-up: spend more time on users, existing alternatives, adoption, operating costs, and validation.
- Research project: clarify research question, prior work, hypothesis, methodology, data, evaluation, and reproducibility.
- Hardware/IoT project: clarify physical environment, sensors/actuators, power, connectivity, latency, safety, enclosure, and testing.
- AI/agent project: clarify model/provider, tool access, context, state/persistence, approval boundaries, failure handling, evaluation, privacy, latency, and cost.

## If the user says "just decide"

Offer a recommendation with its reasoning and label it Proposed. Ask for confirmation if the decision materially affects product direction, cost, privacy, safety, or architecture. For reversible low-impact details, use a sensible default and record it as an assumption.

## If the user wants to start building before full discovery

Respect the request. Explain which unknowns remain and their likely consequences, record them, and agree a bounded first experiment or prototype. Do not pretend the concept is fully specified. Keep confirmed requirements separate from exploratory implementation choices.
