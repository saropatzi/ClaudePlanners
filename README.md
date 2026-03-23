# ClaudePlanners

A Claude Code plugin for template-based plan creation with interactive refinement. Inspired by ralphex plan creation, ClaudePlanners combines structured Q&A, codebase exploration, and iterative agent review to produce high-quality implementation plans.

---

## Installation

**From GitHub:**

```bash
claude plugin add git@github.com:saropatzi/ClaudePlanners.git
```

**From a local path (development or testing):**

```bash
claude plugin add /path/to/ClaudePlanners
```

---

## Quick Start

```
/mplan
```

The orchestrator will explore your codebase, ask you five structured questions one at a time, propose implementation approaches, generate a draft plan via the plan-creator agent, run it through automated review, and save the final plan to `plans/YYYY-MM-DD-<slug>.md`.

---

## Commands

### `/mplan` — Create a plan from scratch

**Flags:**

| Flag | Default | Description |
|---|---|---|
| `--template <file>` | built-in default | Path to a custom template file |
| `--dir <path>` | `plans/` | Output directory for the saved plan |

**Flow:**

1. **INIT** — Read `planners.yml` if present and merge with defaults. Determine the template (see Template Precedence below) and the output directory (`--dir` > `planners.yml` > `plans/`).

2. **EXPLORE** — Launch a codebase exploration subagent. The agent discovers file structure, patterns, dependencies, and conventions relevant to the stated scope. It produces a concise context summary (not a full file listing). For large repositories, exploration is scoped to directories related to the task.

3. **Q&A** — Ask five base questions one at a time. Follow up if answers are incomplete or if the template has sections requiring additional information (see Q&A Structure below).

4. **APPROACHES** — Propose two or three implementation approaches with trade-offs and a recommendation. Present them interactively. The user selects one or provides a different direction via free-form input.

5. **DRAFT** — Launch the plan-creator agent with the template, Q&A answers, chosen approach, and exploration findings. The agent assigns a TDD or non-TDD indication to each task and includes a file structure mapping when the plan touches more than three files.

6. **REVIEW** — Launch the plan-reviewer agent automatically. If the reviewer finds issues, the plan-creator fixes them and the reviewer re-verifies. Maximum three iterations.

7. **PRESENT** — Show the draft to the user.

8. **TASK REVIEW (optional)** — Prompt: "Review tasks? (all / specific numbers / skip)". If the user proceeds, each selected task is reviewed for verification criteria, files involved, and TDD indication. After the task review, the complete plan is shown for final approval.

9. **SAVE** — Save to `plans/YYYY-MM-DD-<slug>.md` (or the configured directory).

---

### `/mplan-review <path>` — Review an existing plan

Section-by-section content review of an existing plan. This command reviews the plan's sections (Overview, Context, approach, etc.) against the current state of the codebase, not individual tasks.

**Arguments:**
- `<path>` — path to the plan file. If omitted, the most recent plan in `plan_dir` is used and the user confirms: "Working on `<path>`, correct?". Error if no plan is found.

**Flags:**

| Flag | Description |
|---|---|
| `--auto` | Skip interaction; run only the reviewer agent |

**Default flow (interactive):**

1. Determine the plan (argument, or fallback with confirmation).
2. Explore the codebase.
3. Read the plan and identify its sections.
4. For each section: display the content, compare it with the current codebase, and ask the user whether anything should be changed.
5. Apply requested changes.
6. Save the updated plan.

**`--auto` flow:**

1. Determine the plan.
2. Explore the codebase.
3. Launch the plan-reviewer agent (same review criteria as `/mplan` step 6).
4. Show the result to the user.
5. If issues remain, fix and re-verify (loop, maximum three iterations).

**Interactive vs auto — when to use each:**

Use the default interactive mode when you want to walk through the plan section by section with human judgment at each step — useful when you know specific sections have drifted or when you want fine-grained control over what changes. Use `--auto` when you want a fully automated consistency and completeness pass without interaction, for example in a CI-like workflow or when you simply want a quick sanity check.

---

### `/mplan-refine <path> [task-numbers]` — Enrich specific tasks

Task-level enrichment of an existing plan. This command works at the individual task level, not at the section level. Use it to add verification criteria, file lists, and TDD indications to tasks after the plan has been created or reviewed.

**Arguments:**
- `<path>` — path to the plan file. If omitted, the most recent plan in `plan_dir` is used and the user confirms. Error if no plan is found.
- `[task-numbers]` — comma-separated task numbers (e.g., `3,5`). If omitted, all tasks are reviewed.

**Flow:**

1. Determine the plan (argument, or fallback with confirmation).
2. Explore the codebase.
3. Iterate over the selected tasks (all or specific numbers), one by one.
4. For each task: display the description and ask if the user wants to add or change:
   - Verification criteria ("after this task, what must be true?")
   - Files involved
   - TDD or non-TDD indication
   - Other modifications
5. Save the updated plan.

**When to use `/mplan-review` vs `/mplan-refine`:**

`/mplan-review` examines the plan's high-level sections — Overview, Context, Development Approach, Testing Strategy, and similar — comparing them against the codebase to check accuracy and completeness at the structural level. `/mplan-refine` goes one level deeper and focuses on individual tasks within the Implementation Steps, adding execution-time detail such as verification criteria, specific files, and TDD guidance. A typical workflow is: create with `/mplan`, do a section-level sanity check with `/mplan-review`, then enrich tasks for implementation with `/mplan-refine`.

---

## Agents

### plan-creator

**File:** `skills/mplan/agents/plan-creator.md`

**Model:** opus (architectural reasoning for task decomposition)

**Responsibilities:**
- Receives the template, Q&A answers, chosen approach, and codebase exploration findings.
- Reads template sections and produces a plan following that structure.
- Assigns each task an explicit TDD or non-TDD indication.
- Includes a file structure mapping when the plan touches more than three files.
- Derives additional Q&A questions from template sections when information is missing.

### plan-reviewer

**File:** `skills/mplan/agents/plan-reviewer.md`

**Model:** opus (requires architectural judgment, not a mechanical checklist)

**Responsibilities:**
- **Completeness** — are tasks missing? are sections empty?
- **Consistency** — do tasks contradict each other? are there circular dependencies?
- **Scope** — is the project too large? are there independent subsystems that should be separate plans?
- **Feasibility** — are tasks realistic? are there unverified assumptions?
- **YAGNI** — are there superfluous tasks or gold plating?

If the reviewer flags a scope issue, the flow returns to the user with a suggestion to decompose into sub-plans. The user can accept the decomposition or proceed with a single plan.

---

## Configuration

### `planners.yml`

Place this file in the project root. All fields are optional.

```yaml
template: docs/my-template.md        # default: built-in default.md
plan_dir: my-custom-plans             # default: plans/

agents:
  plan-creator:
    model: opus                       # default: opus
  plan-reviewer:
    model: opus                       # default: opus
```

### `.planners/` directory

Place per-repo overrides in a `.planners/` directory in the project root:

- `.planners/template.md` — replaces the built-in default template
- `.planners/plan-creator.md` — replaces the built-in plan-creator agent prompt
- `.planners/plan-reviewer.md` — replaces the built-in plan-reviewer agent prompt

Agent overrides replace only the prompt body. `planners.yml` still controls model and other settings unless the override file includes a `model` field in its frontmatter, in which case that value takes precedence.

### Merge priority

**Settings:** CLI flags > `planners.yml` > plugin defaults

**Template:** `--template` CLI flag > `planners.yml` template field > `.planners/template.md` > built-in default

**Agent model:** override file frontmatter `model` > `planners.yml` agents model > plugin default (opus)

---

## Templates

### How templates work

A template is any `.md` file with heading-based sections. No special metadata or format rules are required. The plan-creator reads the section headings and:

1. Uses them as the output structure for the generated plan.
2. Derives additional Q&A questions from sections not covered by the five base questions.
3. Fills each section with content based on the Q&A answers and codebase exploration findings.

The plan-creator adapts to whatever structure the template defines. Any markdown file with recognizable sections is a valid template.

### Default template structure

The built-in template (`skills/mplan/templates/default.md`) follows the ralphex-style structure:

```markdown
## Overview
Problem description and benefits of the solution.

## Context
Relevant files, existing patterns, dependencies.

## Development Approach
Methodology (TDD where applicable), workflow, constraints.

## Testing Strategy
Testing approach, expected coverage, types of tests.

## Implementation Steps
Tasks with checklists:
- [ ] Task 1: ... [TDD/non-TDD]
- [ ] Task 2: ... [TDD/non-TDD]

## Post-Completion
Manual post-implementation actions (deploy, config, communication).
```

### Custom templates

To use a custom template:

1. Create any `.md` file with heading-based sections.
2. Reference it via `--template <path>`, the `template:` field in `planners.yml`, or by placing it at `.planners/template.md`.

The plan-creator will adapt its output and Q&A to match your template's sections.

### Template precedence

`--template` CLI flag > `planners.yml` template field > `.planners/template.md` > built-in default

---

## TDD vs Non-TDD

The plan-creator assigns each task an explicit indication.

### TDD (default for logic and behavior)

Tasks that add or modify behavior. Cycle: write the test first, verify failure, implement, verify success, commit. This applies to features, business logic, parsing, validation, and any code with observable side effects.

### Non-TDD (default for setup and configuration)

- Scaffolding and boilerplate (plugin.json, .gitignore, directory structure)
- Database migrations
- Configuration and wiring (routes, middleware, manifests)
- Prompt and template modifications (.md files)
- File rename or move operations
- Documentation

**Tests are always mandatory where applicable.** The only difference is order: TDD writes the test first, non-TDD writes it after implementation (or omits it if there is nothing to test, such as a .gitignore file).

In the plan, each task is marked:

```markdown
- [ ] Task 1: Create plugin.json and .gitignore [non-TDD]
- [ ] Task 3: Implement flag parsing with mutual exclusivity validation [TDD]
```

The indication guides the executing agent but is not a rigid constraint.

---

## Q&A Structure

### Five base questions (always asked)

1. **Scope** — what do you want to build or change?
2. **Constraints** — technical, time, or compatibility limitations?
3. **Testing** — what testing approach should be used?
4. **Approach** — any implementation preferences?
5. **Title** — what should this plan be called?

### Follow-up questions

After the five base questions, the orchestrator may ask follow-up questions when:
- A base question answer is incomplete or ambiguous.
- The template has sections that require information not covered by the base questions.

Follow-up questions are derived by reading the template sections and identifying information gaps.

### Interaction model

Questions are asked one at a time. The orchestrator waits for the user's response before asking the next question. The user responds with free-form text. The orchestrator adapts to the user's language and responds in kind.

---

## Error Handling

**Missing template file:** If `--template`, `planners.yml`, or `.planners/template.md` points to a file that does not exist, the command errors with: "Template not found: `<path>`. Check the path in your --template flag or planners.yml."

**Missing plan_dir:** If the configured `plan_dir` does not exist, it is created automatically.

**Review loop exhaustion:** If the plan-reviewer still finds issues after three iterations, the current draft is presented to the user with a summary of the remaining issues: "The reviewer found issues that couldn't be resolved automatically: [list]. Please review and decide how to proceed."

**User cancellation:** If the user cancels mid-flow (for example, during Q&A), no plan file is saved and any partial state is discarded. The user can start over with `/mplan`.

**No plan found (`/mplan-review` or `/mplan-refine`):** If no plan exists in `plan_dir` and no path argument is provided, the command errors with: "No plan found in `<plan_dir>`. Create one with /mplan first, or specify a path."

---

## License

MIT
