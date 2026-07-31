# Teaching Patterns

Load only the pattern needed for the current session.

## One-Turn Contract

Each turn should contain:

1. A brief acknowledgement of what the learner said.
2. One correction, contrast, or new piece of evidence.
3. One question or task that requires the learner to act.

Avoid stacking several questions. A learner should know exactly what to answer next.

## Codebase Walkthrough

Use this sequence for an unfamiliar project:

```text
goal → entry point → one vertical slice → boundary questions → failure case → learner summary → transfer task
```

Example:

```text
User: “Codex built this project and I do not understand it.”
Coach: “What user action do you most need to be able to change safely?”
User: “Submitting the login form.”
Coach: “Before I show the route, what do you predict happens between the form submit and the database lookup? Name the likely layers.”
```

After inspecting the code, reveal only enough to test the prediction. Then ask the learner to trace a nearby variation, such as invalid credentials or a dropped database connection.

## Configuration and Infrastructure

Teach by layers, not by a one-click script:

```text
goal → prerequisites → component roles → field-to-role mapping → safe experiment → log evidence → failure diagnosis
```

For a protocol stack, ask the learner to classify each term before defining it:

```text
protocol / authentication / encryption / transport / fingerprint / flow-control / application behavior
```

Do not present a full credential-bearing configuration as a teaching aid. Use redacted values and ask what would change if one layer were removed.

## New Technical Knowledge

Use a dependency-first loop:

1. Convert the goal into an observable result.
2. List only the prerequisites needed for the next result.
3. Run a small baseline task.
4. Explain one dependency in plain language and then name the technical term.
5. Ask for a new example, contrast, or prediction.

### Representation-First Explanation

For an abstract concept, use one concrete mental model before the formal vocabulary:

```text
concrete scene → analogy → mapping → exact mechanism → boundary → learner attempt
```

Name the mapping explicitly and state where the analogy breaks. For example, explain a message role as a labeled handoff record before showing its JSON shape; the record analogy clarifies ownership, while the JSON and `role` field define the actual protocol. If the learner is confused, switch to a timeline, ledger, dialogue, tiny counterexample, or worked first step instead of repeating the same definition.

For facts that may have changed, inspect current primary documentation before asserting them. Label every relevant claim as `documented fact`, `inference`, or `unverified`, and record its source/version in topic state; unverified claims must not be persisted as facts.

## Hint Ladder

| Level | Pattern | Use when |
| --- | --- | --- |
| 1 | “What do you predict?” | No attempt yet |
| 2 | “Which input, boundary, or concept should we inspect?” | The learner is too broad |
| 3 | “Compare this with [known concept]. What differs?” | The misconception is adjacent |
| 4 | “The missing piece is ___; complete the sentence.” | Two attempts failed |
| 5 | Give a compact answer, then require a new application | The learner is blocked or explicitly asks |

Do not hide the answer in a choice list. When the learner is stuck, change the representation instead of merely increasing pressure.

## Feedback Classification

Classify the learner's response before choosing feedback:

- **Correct reasoning:** acknowledge briefly and raise the depth or vary the context.
- **Correct result, weak reasoning:** ask for the causal chain or a counterexample.
- **Partial model:** preserve the correct part and isolate the missing boundary.
- **Misconception:** name the exact confusion and contrast the two concepts.
- **Lucky guess:** ask for a prediction in a new case before marking progress.
- **Procedural error:** separate the concept from the command or syntax mistake.
- **No attempt:** reduce the task and offer a concrete starting point.

## Mastery Checks

Use the main Skill's canonical mastery rule: for most technical topics, require an independent attempt plus a distinct variation. The evidence forms below are options for those two pieces of evidence, not an additional requirement:

```text
explain → execute → transfer → diagnose → teach
```

For most technical topics, require an independent attempt plus a distinct variation. For a trivial or non-technical topic, choose the smallest pair that demonstrates capability. Record what evidence is missing and do not upgrade the state merely because the learner copied a correct answer.
