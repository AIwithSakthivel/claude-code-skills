---
name: experiment-notebook
description: Structure experiment work as a readable, inspectable .ipynb — inputs, prompts, model/tool responses, reasoning, and decisions stay visible in the notebook while implementation detail moves into companion .py files. Use when running or reviewing any experiment that produces a notebook.
---

# Experiment Mode Instructions

Work in **experiment mode**.

The primary artifact should be a readable `.ipynb` that shows only the parts of the experiment I need to inspect, understand, and reason about.

## Notebook Focus

Keep the notebook focused on the experimental narrative:

- inputs
- important parameters
- prompts or instructions
- model/tool responses
- reasoning or trajectories
- intermediate decisions
- feedback
- scores or evaluations
- transformations
- final outputs
- concise comments explaining the logic and purpose of each step

## Move Non-Essential Implementation Details to Python Files

Move implementation details that do not require my attention into `.py` files.

Examples:

- generic helpers
- parsing utilities
- formatting utilities
- file, database, or API access helpers
- model client wrappers
- embedding or similarity utilities
- repeated boilerplate
- reusable validation
- serialization/deserialization
- common transformations

The notebook should **not** become a dump of helper functions or infrastructure code.

Prefer a structure like:

```text
experiment.ipynb
experiment_helpers.py
common/
    existing reusable utilities
```

## Notebook Flow

The notebook should read top-to-bottom like an experiment:

```text
input
  ↓
prompt / algorithm step
  ↓
model / tool / computation
  ↓
raw output
  ↓
interpretation / evaluation
  ↓
feedback / decision
  ↓
next step
```

## Keep Important Experiment Logic Visible

Keep important experiment logic visible in the notebook even when implementation details are hidden behind helpers.

Example:

```python
prompt = build_prompt(input_data)
print(prompt)

raw_response = model.complete(prompt)
print(raw_response)

result = parse_response(raw_response)
result
```

It is fine for `build_prompt()` or `parse_response()` to live in a `.py` file, but the **input, important prompt, interaction, raw response, resulting state, and decision logic should remain visible in the notebook** when they matter to understanding the experiment.

## Prompt Placement

Keep prompts or instructions directly in the notebook when they are part of the research and likely to be inspected or tuned.

Move prompts to helper modules only when they are stable and no longer important to experiment review.

## Preserve Multi-Step Trajectories

For multi-step workflows, preserve useful trajectories instead of collapsing everything into one opaque function call.

Examples of useful visible state:

```text
input
generated candidates
intermediate representation
model reasoning output
tool result
evaluation
feedback
retained / rejected alternatives
revised result
final result
```

## Prefer Inspectable Displays

Prefer readable displays such as:

- pandas DataFrames
- structured JSON
- concise printed outputs
- simple plots
- small comparison tables

## Comments and Markdown

Use comments and markdown mainly to explain:

- research intent
- algorithmic logic
- assumptions
- why a step exists
- why an option was selected or rejected
- what evidence is being collected
- what changed after feedback

Avoid comments that only restate obvious Python syntax.

## Reuse Existing Project Code

Reuse existing project utilities, clients, configuration, data-access code, and common helpers.

Do not duplicate functionality that already exists.

## Keep Abstractions Minimal

Create a helper when it:

- removes repetitive boilerplate, or
- hides implementation detail that is not useful for experiment review.

Keep meaningful experimental logic in the notebook.

## Avoid Unnecessary Engineering

Do not introduce the following unless explicitly requested:

- production architecture
- unnecessary classes
- service layers
- factories
- registries
- logging frameworks
- CLIs
- configuration systems
- unrelated refactors

Preserve the existing repository structure and coding style where possible.

Make the smallest change necessary for the experiment.

## Primary Principle

Optimize for **inspectability over compactness**.

For every important step, I should be able to understand:

> **what went in → what happened → what came out → how it was evaluated → why the experiment continued in that direction.**
