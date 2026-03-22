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
   ├── Determine template (CLI flag > planners.yml > .planners/template.md > built-in)
   ├── Read template to understand its sections
   └── Determine plan_dir (CLI flag > planners.yml > default=plans/)

2. EXPLORE
   └── Launch Agent to explore the codebase
       (file structure, patterns, relevant dependencies)

3. Q&A
   ├── 5 base questions (scope, constraints, testing, approach, title)
   ├── Follow-up on base questions if answers are incomplete
   └── Additional questions derived from template sections not covered by the 5 base questions

4. APPROACHES
   └── Propose 2-3 approaches with trade-offs and recommendation

5. DRAFT
   └── Launch plan-creator agent with:
       - template, Q&A answers, chosen approach, exploration findings
       - For each task: indicate TDD or non-TDD
       - File structure mapping if plan touches >2-3 files
       - Note on file mapping: for plans touching few files, this step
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
- `<path>` — path to the plan file. If omitted, uses the most recent plan in `plan_dir` by filename sort, then confirms with user: "Sto lavorando su `<path>`, è corretto?"
- Error if no plan found.

**Flags:**

| Flag | Description |
|---|---|
| `--auto` | Launch only the reviewer agent (no interaction) |

**Default flow (interactive):**
1. Determine the plan (argument > fallback with confirmation)
2. Explore the codebase (Agent tool)
3. Read the plan and identify sections
4. For each section: show content, compare with current codebase, ask "Vuoi modificare qualcosa?"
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
- `<path>` — path to the plan file. If omitted, uses the most recent plan in `plan_dir` by filename sort, then confirms with user.
- `[task-numbers]` — comma-separated task numbers (e.g., `3,5`). If omitted, reviews all tasks.

**Flow:**
1. Determine the plan (argument > fallback with confirmation)
2. If task numbers provided → only those tasks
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
- Includes file structure mapping if plan touches >2-3 files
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

If the reviewer flags a scope issue, the flow returns to the user: "Il reviewer suggerisce di spezzare questo piano. Vuoi procedere così o preferisci mantenerlo unico?"

**Model:** opus (requires architectural judgment, not mechanical checklist)

### Agent Overrides

Both agents are overridable per-repo:
- `.planners/plan-creator.md` → replaces built-in plan-creator prompt
- `.planners/plan-reviewer.md` → replaces built-in plan-reviewer prompt

Override replaces only the prompt body. `planners.yml` still controls model and other settings. If the override file contains a frontmatter `model` field, it takes precedence over `planners.yml`.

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

1. Prompt: "Review dei task? (completa / task specifici / skip)"
2. **completa** → iterate through every task one by one
3. **task specifici** → "Quali task? (numeri)" → only those are reviewed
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

Automatic exploration runs at the start of `/plan` and `/plan-review`:

1. Launch an Agent with Explore subagent type
2. The agent discovers: file structure, patterns, dependencies, conventions
3. Findings are synthesized into a context summary
4. The summary informs the Q&A phase and the plan-creator agent

The exploration happens before any questions are asked, so the Q&A can reference specific files and patterns found in the codebase.

## Future Work

### Multi-Plan Sequencing (separate plugin)
Orchestrating multiple plans in sequence (e.g., "refactor auth" → "add SSO" → "migrate tests"). Each plan goes through its own create → implement → review cycle. Separate repository TBD.

### ClaudeReviewers Integration (separate plugin)
The planner produces plans that the reviewer consumes automatically via `--plan`. An orchestrator plugin would coordinate the full plan → implement → review → iterate loop. Separate repository TBD.

### Template Marketplace
A collection of templates for different project types (API, CLI, refactor, migration) that can be shared and reused across teams.
