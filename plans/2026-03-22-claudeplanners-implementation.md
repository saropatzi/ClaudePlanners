# ClaudePlanners Plugin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Claude Code plugin for template-based plan creation with three commands (`/plan`, `/plan-review`, `/plan-refine`), two configurable agents (plan-creator, plan-reviewer), and per-repo configuration.

**Architecture:** A Claude Code plugin with three user-invokable skills. The `/plan` orchestrator drives Q&A, dispatches a plan-creator agent to produce drafts from templates, and a plan-reviewer agent for automated validation. Per-repo config via `planners.yml` and prompt/template overrides via `.planners/` directory.

**Tech Stack:** Claude Code plugin (`.claude-plugin/plugin.json`), Markdown skills with YAML frontmatter, Agent tool for subagent dispatch.

**Spec:** `docs/superpowers/specs/2026-03-22-claudeplanners-design.md`

---

## File Structure

```
ClaudePlanners/
├── .claude-plugin/
│   └── plugin.json                         # plugin metadata
├── .gitignore
├── LICENSE
├── README.md                               # full documentation
├── skills/
│   ├── plan/
│   │   ├── SKILL.md                        # orchestrator skill (/plan)
│   │   ├── agents/
│   │   │   ├── plan-creator.md             # creates plans from templates
│   │   │   └── plan-reviewer.md            # validates plans
│   │   └── templates/
│   │       └── default.md                  # ralphex-style default template
│   ├── plan-review/
│   │   └── SKILL.md                        # /plan-review skill
│   └── plan-refine/
│       └── SKILL.md                        # /plan-refine skill
```

---

### Task 1: Plugin Scaffold [non-TDD]

**Files:**
- Create: `.claude-plugin/plugin.json`
- Create: `.gitignore`
- Create: `LICENSE`

- [ ] **Step 1: Create plugin.json**

```json
{
  "name": "ClaudePlanners",
  "version": "1.0.0",
  "description": "Template-based plan creation with interactive refinement",
  "author": { "name": "saropatzi" },
  "license": "MIT"
}
```

- [ ] **Step 2: Create .gitignore**

```
# OS
.DS_Store
Thumbs.db

# Editor
*.swp
*.swo
*~
.idea/
.vscode/
```

- [ ] **Step 3: Create LICENSE**

MIT license, copyright 2026 saropatzi.

- [ ] **Step 4: Commit**

```bash
git add .claude-plugin/plugin.json .gitignore LICENSE
git commit -m "feat: scaffold plugin with metadata and license"
```

---

### Task 2: Default Template [non-TDD]

**Files:**
- Create: `skills/plan/templates/default.md`

- [ ] **Step 1: Write the default template**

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

- [ ] **Step 2: Commit**

```bash
git add skills/plan/templates/default.md
git commit -m "feat: add default plan template (ralphex-style)"
```

---

### Task 3: Plan-Creator Agent [non-TDD]

**Files:**
- Create: `skills/plan/agents/plan-creator.md`

- [ ] **Step 1: Write the plan-creator agent prompt**

The agent receives: template, Q&A answers, chosen approach, codebase exploration findings. It produces a plan draft following the template structure.

Key responsibilities in the prompt:
- Follow the template's section structure for output
- For each task: determine TDD (logic/behavior) vs non-TDD (setup/config/docs/migrations/rename/documentation)
- Include file structure mapping if plan touches >3 files (brief if <=3)
- TDD guidance: TDD for tasks adding/modifying behavior. Non-TDD for scaffolding, migrations, config/wiring, prompt/template changes, file rename/move, documentation. Tests always mandatory where applicable regardless of TDD/non-TDD.
- Note: the orchestrator handles Q&A and template gap analysis. The plan-creator receives the answers, not the questions.
- Aim for 3-7 reasonably-sized tasks
- Each task must include tests where applicable
- Validate against YAGNI before drafting
- Output format: markdown following the template sections, with checkbox tasks

Frontmatter:
```yaml
---
name: plan-creator
description: Creates implementation plans from templates based on Q&A answers and codebase exploration
model: opus
---
```

- [ ] **Step 2: Commit**

```bash
git add skills/plan/agents/plan-creator.md
git commit -m "feat: add plan-creator agent prompt"
```

---

### Task 4: Plan-Reviewer Agent [non-TDD]

**Files:**
- Create: `skills/plan/agents/plan-reviewer.md`

- [ ] **Step 1: Write the plan-reviewer agent prompt**

Single agent covering all validation:
- **Completeness** — missing tasks? empty sections?
- **Consistency** — tasks that contradict each other? circular dependencies?
- **Scope** — project too large? independent subsystems that should be separate plans? If so, suggest decomposition.
- **Feasibility** — unrealistic tasks? unverified assumptions?
- **YAGNI** — superfluous tasks? gold plating?

Output format: YAML findings (same pattern as ClaudeReviewers agents):
```yaml
findings:
  - section: Implementation Steps
    issue: Task 3 depends on Task 5 which hasn't been defined yet
    severity: major
    fix: Reorder tasks or add missing dependency
```

If no issues: `findings: []`

Frontmatter:
```yaml
---
name: plan-reviewer
description: Validates plans for completeness, consistency, scope, feasibility, and YAGNI
model: opus
---
```

- [ ] **Step 2: Commit**

```bash
git add skills/plan/agents/plan-reviewer.md
git commit -m "feat: add plan-reviewer agent prompt"
```

---

### Task 5: Orchestrator Skill — `/plan` [non-TDD]

**Files:**
- Create: `skills/plan/SKILL.md`

- [ ] **Step 1: Write the orchestrator SKILL.md**

This is the core skill. It manages the entire flow:

Frontmatter:
```yaml
---
name: plan
description: Template-based plan creation with codebase exploration, structured Q&A, and iterative refinement. Use when user wants to create a plan or invokes /plan.
allowed-tools: [Read, Glob, Grep, Bash, Agent, Edit, Write]
argument-hint: [--template <file>] [--dir <path>]
---
```

The orchestrator must implement all 9 steps from the spec:

**Step 0: Parse Arguments**
- `--template <file>`: set TEMPLATE_PATH
- `--dir <path>`: set PLAN_DIR

**Step 1: INIT**
- Read `planners.yml` (if exists) via Read tool, parse in-context
- Determine template: CLI > planners.yml > `.planners/template.md` > built-in `skills/plan/templates/default.md`
- Verify template file exists, error if not: "Template not found: `<path>`. Check the path in your --template flag or planners.yml."
- Resolve agent model precedence: override file frontmatter > planners.yml > default (opus). Pass model to Agent tool when dispatching.
- Determine plan_dir: CLI > planners.yml > default `plans/`
- Read the template to understand its sections

**Step 2: EXPLORE**
- Launch Agent with `subagent_type: Explore`
- Prompt: "Explore the codebase. Focus on [user's scope if known]. Discover file structure, patterns, dependencies, conventions. Produce a concise context summary."
- Store exploration findings

**Step 3: Q&A**
- Ask 5 base questions one at a time, interactively:
  1. Scope — what do you want to build/change?
  2. Constraints — technical, time, compatibility limitations?
  3. Testing — what testing approach?
  4. Approach — implementation preferences?
  5. Title — what should we call this plan?
- After base questions: read template sections, identify gaps not covered by answers
- Ask follow-up questions for uncovered sections (one at a time)

**Step 4: APPROACHES**
- Based on Q&A answers and exploration, propose 2-3 approaches
- Present with trade-offs and recommendation
- Wait for user selection or free-form alternative

**Step 5: DRAFT**
- Read agent prompt from `.planners/plan-creator.md` if override exists, otherwise use built-in `skills/plan/agents/plan-creator.md`
- Launch plan-creator agent via Agent tool with resolved model (precedence: override frontmatter > planners.yml > opus)
- Prompt includes: template content, all Q&A answers, chosen approach, exploration findings
- Agent produces plan draft following template structure

**Step 6: REVIEW (automatic)**
- Read agent prompt from `.planners/plan-reviewer.md` if override exists, otherwise use built-in `skills/plan/agents/plan-reviewer.md`
- Launch plan-reviewer agent via Agent tool with resolved model
- Pass current draft as context
- If scope issue flagged: present decomposition suggestion to user. User can accept decomposition or proceed with single plan. Do NOT auto-fix scope issues via the creator.
- If other findings: send issues + draft to plan-creator for fixes, re-dispatch reviewer
- Max 3 iterations. If still issues after 3: show issues to user, ask how to proceed
- Track iteration count
- If model selection unsupported by runtime, use session model and log a warning

**Step 7: PRESENT**
- Show the reviewed draft to the user

**Step 8: TASK REVIEW (optional)**
- Ask: "Review tasks? (all / specific numbers / skip)"
- If all: iterate each task one by one, ask for additions (verification criteria, files, TDD change)
- If specific: ask which numbers, review only those
- If skip: proceed
- After task review: show the complete updated plan for final approval before saving

**Step 9: SAVE**
- Create plan_dir if it doesn't exist (Bash: mkdir -p)
- Generate filename: YYYY-MM-DD-<slug>.md (slug from title)
- Write plan file
- Output: "Plan saved to <path>"

**Cancellation:** If user cancels mid-flow (during Q&A, approach selection, or task review), do not save any file. Partial state is discarded.

**Adapt language:** Respond in the same language the user uses.

- [ ] **Step 2: Commit**

```bash
git add skills/plan/SKILL.md
git commit -m "feat: add orchestrator skill (/plan)"
```

---

### Task 6: Plan-Review Skill — `/plan-review` [non-TDD]

**Files:**
- Create: `skills/plan-review/SKILL.md`

- [ ] **Step 1: Write the plan-review SKILL.md**

Frontmatter:
```yaml
---
name: plan-review
description: Review an existing plan section-by-section, interactively or via automatic reviewer agent. Use when user wants to review a plan or invokes /plan-review.
allowed-tools: [Read, Glob, Grep, Bash, Agent, Edit, Write]
argument-hint: <path> [--auto]
---
```

Flow:

**Step 0: Parse Arguments**
- First positional argument: plan path
- `--auto`: set AUTO_MODE=true

**Step 1: Determine Plan**
- If path provided: use it, verify exists
- If not: find most recent file in plan_dir by filesystem modification time (use Bash: `ls -t <plan_dir>/*.md | head -1`)
- If found: ask user "Working on `<path>`, correct?"
  - Yes: proceed
  - No: ask for correct path
- If not found: error "No plan found in <plan_dir>. Create one with /plan first, or specify a path."

**Step 2: Explore Codebase**
- Launch Agent with `subagent_type: Explore` (same as /plan)

**Step 3: Read Plan**
- Read plan file, identify all sections (markdown headings)

**Step 4 (interactive — default):**
- For each section: show content summary, note any misalignment with current codebase, ask if user wants to modify
- Apply changes via Edit tool
- Save updated plan

**Step 4 (auto — `--auto` flag):**
- Read plan-reviewer agent prompt (or override from `.planners/plan-reviewer.md`)
- Read plan-creator agent prompt (or override from `.planners/plan-creator.md`)
- Launch plan-reviewer agent with plan + codebase context
- Show findings to user
- If issues: dispatch plan-creator agent to fix, then re-run plan-reviewer (loop max 3 iterations)
- Save updated plan

- [ ] **Step 2: Commit**

```bash
git add skills/plan-review/SKILL.md
git commit -m "feat: add plan-review skill (/plan-review)"
```

---

### Task 7: Plan-Refine Skill — `/plan-refine` [non-TDD]

**Files:**
- Create: `skills/plan-refine/SKILL.md`

- [ ] **Step 1: Write the plan-refine SKILL.md**

Frontmatter:
```yaml
---
name: plan-refine
description: Enrich specific tasks in an existing plan with verification criteria, files, and TDD indication. Use when user wants to refine plan tasks or invokes /plan-refine.
allowed-tools: [Read, Glob, Grep, Bash, Agent, Edit, Write]
argument-hint: <path> [task-numbers]
---
```

Flow:

**Step 0: Parse Arguments**
- First positional argument: plan path
- Remaining arguments: comma-separated task numbers (optional)

**Step 1: Determine Plan**
- Same logic as `/plan-review` (path > fallback with confirmation > error)

**Step 2: Explore Codebase**
- Launch Agent with `subagent_type: Explore`

**Step 3: Read Plan and Identify Tasks**
- Read plan file, parse Implementation Steps section, identify all tasks by number

**Step 4: Review Tasks**
- If task numbers provided: filter to those tasks only
- If no task numbers: all tasks
- For each task:
  - Show current description
  - Ask: "Add verification criteria? Files involved? Change TDD/non-TDD? Other modifications? (or 'next' to skip)"
  - Apply changes

**Step 5: Save**
- Write updated plan
- Show summary of changes made

- [ ] **Step 2: Commit**

```bash
git add skills/plan-refine/SKILL.md
git commit -m "feat: add plan-refine skill (/plan-refine)"
```

---

### Task 8: README.md [non-TDD]

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write README**

The README must cover (based on the spec):

1. **Title and description** — ClaudePlanners, template-based plan creation
2. **Installation** — from GitHub, from local path
3. **Quick Start** — basic `/plan` usage
4. **Commands:**
   - `/plan` with flags (--template, --dir), full flow explanation
   - `/plan-review <path>` with --auto flag, both interactive and auto flows
   - `/plan-refine <path> [task-numbers]`, enrichment options
   - Clear explanation of the difference between /plan-review (section-by-section content review) and /plan-refine (task-level detail enrichment)
5. **Agents** — plan-creator and plan-reviewer, responsibilities, model defaults
6. **Configuration:**
   - `planners.yml` with all fields (template, plan_dir, agents with model)
   - `.planners/` directory for template and agent prompt overrides
   - Merge/precedence rules
7. **Templates:**
   - How templates work (any .md with heading sections)
   - Default template structure
   - How to create custom templates
   - Precedence: CLI > planners.yml > .planners/template.md > built-in
8. **TDD vs Non-TDD** — what each means, when each is used, examples
9. **Q&A Structure** — 5 base questions, follow-up questions from template
10. **Error Handling** — missing template, missing plan, review loop exhaustion
11. **License** — MIT

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: add comprehensive README"
```

---

### Task 9: Test with Local Install [non-TDD]

- [ ] **Step 1: Install the plugin locally**

```bash
claude plugin add /c/Users/carru/Documents/ProgettiSviluppo/ClaudePlanners
```

- [ ] **Step 2: Verify `/plan` is available**

In a Claude Code session, invoke `/plan` to verify the skill loads and starts the Q&A flow.

- [ ] **Step 3: Verify `/plan-review` and `/plan-refine` are available**

Test both commands with a plan file created in step 2.

- [ ] **Step 4: Push to remote**

```bash
cd /c/Users/carru/Documents/ProgettiSviluppo/ClaudePlanners
git push origin main
```
