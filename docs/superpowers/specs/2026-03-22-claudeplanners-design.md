# ClaudePlanners Plugin — Design Spec

## Overview

A Claude Code plugin for template-based plan creation with interactive refinement. Inspired by ralphex plan creation, combining the best elements of ralphex and superpowers planning workflows. Creates implementation plans through codebase exploration, structured Q&A, and iterative refinement.

**Repository:** git@github.com:saropatzi/ClaudePlanners.git

## Plugin Structure

```
ClaudePlanners/
├── .claude-plugin/
│   └── plugin.json
├── README.md
├── LICENSE
├── .gitignore
├── skills/
│   ├── plan/
│   │   ├── SKILL.md                    # orchestrator (/plan)
│   │   ├── agents/
│   │   │   ├── plan-creator.md         # agent that creates the plan
│   │   │   └── plan-reviewer.md        # agent that validates the plan
│   │   └── templates/
│   │       └── default.md              # ralphex-style default template
│   ├── plan-review/
│   │   └── SKILL.md                    # /plan-review
│   └── plan-refine/
│       └── SKILL.md                    # /plan-refine
```

### plugin.json

```json
{
  "name": "ClaudePlanners",
  "version": "1.0.0",
  "description": "Template-based plan creation with interactive refinement",
  "author": { "name": "saropatzi" },
  "license": "MIT"
}
```

## Installation

```bash
# From GitHub
claude plugin add git@github.com:saropatzi/ClaudePlanners.git

# From local path (for development/testing)
claude plugin add /path/to/ClaudePlanners
```

## Commands

### `/plan` — Create a Plan From Scratch

**Flags:**

| Flag | Default | Description |
|---|---|---|
| `--template <file>` | — | Path to custom template |
| `--dir <path>` | `plans/` | Output directory |

**Flow:**

```
1. INIT
   ├── Read planners.yml (if exists) → merge with defaults
   ├── Determine template (see Template Override section for precedence)
   ├── Read template to understand its sections
   └── Determine plan_dir (CLI flag > planners.yml > default=plans/)

2. EXPLORE
   └── Launch Agent (Explore subagent type) to explore the codebase
       - Focus on files relevant to the user's stated scope (from step 1 or initial message)
       - Discover: file structure, patterns, dependencies, conventions
       - Produce a concise context summary (not a full file listing)
       - For large repos: limit exploration to directories related to the scope

3. Q&A
   ├── 5 base questions (scope, constraints, testing, approach, title)
   ├── Follow-up on base questions if answers are incomplete
   └── Additional questions derived from template sections not covered by the 5 base questions

4. APPROACHES
   └── Propose 2-3 approaches with trade-offs and recommendation.
       Present to user interactively. User selects one, or provides
       a different direction via free-form input.

5. DRAFT
   └── Launch plan-creator agent with:
       - template, Q&A answers, chosen approach, exploration findings
       - For each task: indicate TDD or non-TDD
       - File structure mapping if plan touches >3 files
       - Note on file mapping: for plans touching 3 or fewer files, this step
         is not particularly relevant and can be brief

6. REVIEW (automatic, loop max 3 iterations)
   └── Launch plan-reviewer agent
       - Completeness, consistency, scope, feasibility, YAGNI
       - Scope check: if project should be decomposed into sub-projects,
         suggest decomposition to user
       - If issues → plan-creator fixes → reviewer re-verifies

7. PRESENT
   └── Show draft to user

8. TASK REVIEW (optional)
   ├── "Review dei task? (completa / task specifici / skip)"
   ├── If review → task by task: verification criteria, files, TDD
   └── If skip → proceed

9. SAVE
   └── Save to plans/YYYY-MM-DD-<slug>.md
```

### `/plan-review <path>` — Review an Existing Plan

Interactive section-by-section review of an existing plan, or automatic review via agent.

**Arguments:**
- `<path>` — path to the plan file. If omitted, uses the most recent plan in `plan_dir` by filesystem modification time, then confirms with user: "Working on `<path>`, correct?"
- Error if no plan found in `plan_dir`.

**Flags:**

| Flag | Description |
|---|---|
| `--auto` | Launch only the reviewer agent (no interaction) |

**Default flow (interactive):**
1. Determine the plan (argument > fallback with confirmation)
2. Explore the codebase (Agent tool)
3. Read the plan and identify sections
4. For each section: show content, compare with current codebase, ask if the user wants to modify anything
5. Apply requested changes
6. Save updated plan

**`--auto` flow:**
1. Determine the plan
2. Explore the codebase
3. Launch plan-reviewer agent (same review as `/plan` step 6)
4. Show result to user
5. If issues → fix → re-verify (loop max 3)

### `/plan-refine <path> [task-numbers]` — Enrich Specific Tasks

**Arguments:**
- `<path>` — path to the plan file. If omitted, uses the most recent plan in `plan_dir` by filesystem modification time, then confirms with user.
- `[task-numbers]` — comma-separated task numbers (e.g., `3,5`). If omitted, reviews all tasks.

**Flow:**
1. Determine the plan (argument > fallback with confirmation)
2. Explore the codebase (Agent tool — same as `/plan` and `/plan-review`)
3. If task numbers provided → only those tasks
3. If no task numbers → all tasks, one by one
4. For each task: show description, ask if user wants to add:
   - Verification criteria ("after this task, what must be true?")
   - Files involved
   - Change TDD/non-TDD indication
   - Other modifications
5. Save updated plan

## Agents

### plan-creator

**File:** `skills/plan/agents/plan-creator.md`

**Responsibilities:**
- Receives template, Q&A answers, chosen approach, codebase exploration findings
- Reads template sections and produces a plan following that structure
- For each task: determines TDD (logic/behavior) vs non-TDD (setup/config/docs)
- Includes file structure mapping if plan touches >3 files
- Derives additional questions from template sections if needed

**Model:** opus (architectural reasoning for task decomposition)

### plan-reviewer

**File:** `skills/plan/agents/plan-reviewer.md`

**Responsibilities (single agent covering all):**
- **Completeness** — missing tasks? empty sections?
- **Consistency** — tasks that contradict each other? circular dependencies?
- **Scope** — project too large? independent subsystems that should be separate plans?
- **Feasibility** — unrealistic tasks? unverified assumptions?
- **YAGNI** — superfluous tasks? gold plating?

If the reviewer flags a scope issue, the flow returns to the user with the suggestion to decompose. The user can accept the decomposition or proceed with a single plan.

**Model:** opus (requires architectural judgment, not mechanical checklist)

### Agent Overrides

Both agents are overridable per-repo:
- `.planners/plan-creator.md` → replaces built-in plan-creator prompt
- `.planners/plan-reviewer.md` → replaces built-in plan-reviewer prompt

Override replaces only the prompt body. `planners.yml` still controls model and other settings. If the override file contains a frontmatter `model` field, it takes precedence over `planners.yml`.

**Model precedence:** override file frontmatter > `planners.yml` > plugin default (opus). Rationale: the override file is the most specific customization (written for a particular project's agent behavior), so its model choice should win. Same pattern as ClaudeReviewers.

## TDD vs Non-TDD Task Indication

The plan-creator assigns each task an explicit indication.

### TDD (default for logic/behavior)
Tasks that add or modify behavior. Cycle: write test → verify failure → implement → verify success → commit.

### Non-TDD (default for setup)
- Scaffolding/boilerplate (plugin.json, .gitignore, directory structure)
- DB migrations
- Configuration/wiring (routes, middleware, manifests)
- Prompt/template modifications (.md files)
- File rename/move
- Documentation

**Tests are always mandatory where applicable.** The difference is order: TDD writes the test first, non-TDD writes it after (or doesn't write one if there's nothing to test, like a .gitignore).

**In the plan, each task is marked:**
```markdown
- [ ] Task 1: Create plugin.json and .gitignore [non-TDD]
- [ ] Task 3: Implement flag parsing with mutual exclusivity validation [TDD]
```

The indication guides the executing agent but is not a rigid constraint.

## Per-Repo Configuration

### planners.yml (optional)

Placed in project root. Every field is optional.

```yaml
template: docs/my-template.md        # default: built-in default.md
plan_dir: my-custom-plans             # default: plans/

agents:
  plan-creator:
    model: opus                       # default: opus
  plan-reviewer:
    model: opus                       # default: opus
```

**Merge priority:** CLI flags > planners.yml > plugin defaults

### Template Override

Templates can be overridden in two ways:
- `.planners/template.md` in project root → replaces built-in template
- `template:` field in `planners.yml` → points to any file

**Precedence:** `--template` (CLI flag) > `planners.yml` template > `.planners/template.md` > built-in default.

### How Templates Work

A template is any `.md` file with heading-based sections. The plan-creator reads it and:
1. Uses the section structure as the output format for the plan
2. Derives additional Q&A questions from sections not covered by the 5 base questions
3. Fills each section with content based on the Q&A answers and codebase exploration

No special metadata or format rules are required — any markdown file with recognizable sections works. The plan-creator adapts to the template's structure.

## Default Template (ralphex-style)

The built-in template at `skills/plan/templates/default.md`:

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

## Task Review (Post-Draft)

After the draft is presented, the user can optionally review tasks in detail:

1. Prompt: "Review tasks? (all / specific numbers / skip)"
2. **all** → iterate through every task one by one
3. **specific numbers** → user provides task numbers → only those are reviewed
4. **skip** → proceed to save

For each task in review, the user can:
- Add verification criteria
- Specify files involved
- Change TDD/non-TDD indication
- Modify scope or description
- No changes → next task

After the task review, the complete plan is shown for final approval.

## Q&A Structure

### 5 Base Questions (always asked)

1. **Scope** — what do you want to build/change?
2. **Constraints** — technical, time, compatibility limitations?
3. **Testing** — what testing approach?
4. **Approach** — implementation preferences?
5. **Title** — what should we call this plan?

### Follow-up Questions

After the 5 base questions, the plan-creator may ask follow-up questions if:
- Base question answers are incomplete or ambiguous
- The template has sections that require information not covered by the base questions

Follow-up questions are derived by reading the template sections and identifying information gaps.

## Codebase Exploration

Automatic exploration runs at the start of `/plan`, `/plan-review`, and `/plan-refine`:

1. Launch an Agent with Explore subagent type
2. The agent discovers: file structure, patterns, dependencies, conventions
3. Findings are synthesized into a context summary
4. The summary informs the Q&A phase and the plan-creator agent

The exploration happens before any questions are asked, so the Q&A can reference specific files and patterns found in the codebase.

## Agent Invocation

All agents are invoked as subagents via the Claude Code `Agent` tool. The orchestrator (`/plan` SKILL.md) manages the flow:

- **Explore agent:** dispatched via `Agent` tool with `subagent_type: Explore`
- **plan-creator:** dispatched via `Agent` tool with the prompt from `plan-creator.md` (or override). The orchestrator passes template, Q&A answers, approach, and exploration findings as context in the prompt.
- **plan-reviewer:** dispatched via `Agent` tool with the prompt from `plan-reviewer.md` (or override). Receives the current draft as context.

**Creator-reviewer loop:** The orchestrator manages state between iterations. After the reviewer returns issues, the orchestrator sends the issues + current draft to the creator for fixes, then re-dispatches the reviewer. The orchestrator tracks iteration count (max 3).

**Configuration parsing:** `planners.yml` is read via the Read tool and parsed by the LLM in-context. No external YAML parser is needed.

## Q&A Interaction Model

Questions are asked **one at a time**, interactively. The orchestrator asks one question, waits for the user's response, then asks the next. The user responds with free-form text.

The 5 base questions are always asked in order. Follow-up questions are asked after the base questions if the orchestrator identifies information gaps from the template sections.

The orchestrator adapts to the user's language (responds in the same language the user uses).

## Error Handling

**Missing template file:** If `--template`, `planners.yml`, or `.planners/template.md` points to a file that doesn't exist, error with: "Template not found: `<path>`. Check the path in your --template flag or planners.yml."

**Missing plan_dir:** If `plan_dir` doesn't exist, create it automatically (like ClaudeReviewers creates `reviews/`).

**Review loop max iterations:** If the plan-reviewer still finds issues after 3 iterations, present the current draft to the user with the remaining issues: "The reviewer found issues that couldn't be resolved automatically: [list]. Please review and decide how to proceed."

**User cancellation:** If the user cancels mid-flow (e.g., during Q&A), no plan file is saved. Any partial state is lost. The user can start over with `/plan`.

**No plan found (plan-review/plan-refine):** If no plan exists in `plan_dir` and no path argument provided, error with: "No plan found in `<plan_dir>`. Create one with /plan first, or specify a path."

**Agent model configuration:** The `model` field in agent frontmatter and `planners.yml` is passed to the `Agent` tool's `model` parameter. If the runtime doesn't support per-agent model selection, the session model is used as fallback and a warning is logged.

## Future Work

### Multi-Plan Sequencing (separate plugin)
Orchestrating multiple plans in sequence (e.g., "refactor auth" → "add SSO" → "migrate tests"). Each plan goes through its own create → implement → review cycle. Separate repository TBD.

### ClaudeReviewers Integration (separate plugin)
The planner produces plans that the reviewer consumes automatically via `--plan`. An orchestrator plugin would coordinate the full plan → implement → review → iterate loop. Separate repository TBD.

### Template Marketplace
A collection of templates for different project types (API, CLI, refactor, migration) that can be shared and reused across teams.
