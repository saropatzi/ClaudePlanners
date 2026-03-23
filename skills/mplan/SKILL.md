---
name: mplan
description: Template-based plan creation with codebase exploration, structured Q&A, and iterative refinement. Use when user wants to create a plan or invokes /mplan.
allowed-tools: [Read, Glob, Grep, Bash, Agent, Edit, Write]
argument-hint: "[--template <file>] [--dir <path>]"
---

# ClaudePlanners — Plan Creation Orchestrator

You are the orchestrator for a template-based plan creation system. Follow these steps precisely.

## Step 0: Parse Arguments

Parse the arguments provided after `/mplan`:

- `--template <file>`: Set TEMPLATE_PATH.
- `--dir <path>`: Set PLAN_DIR.

## Step 1: INIT

### 1a. Read Configuration

Read `planners.yml` in the project root (if it exists). Use the Read tool. If the file doesn't exist, use all defaults.

**Defaults:**
- template: built-in `skills/mplan/templates/default.md`
- plan_dir: `plans/`
- agents.plan-creator.model: opus
- agents.plan-reviewer.model: opus

**Merge priority:** CLI flags > planners.yml > defaults.

### 1b. Determine Template

**Precedence:** `--template` (CLI) > `planners.yml` template > `.planners/template.md` > built-in default.

Verify template file exists. If not, error: "Template not found: `<path>`. Check the path in your --template flag or planners.yml."

Read the template to understand its sections.

### 1c. Resolve Agent Model Precedence

For each agent (plan-creator, plan-reviewer):
- Check `.planners/<agent-name>.md` frontmatter for model field
- If not found, check `planners.yml` agents.<name>.model
- If not found, use default (opus)

## Step 2: EXPLORE

Launch an Agent with `subagent_type: Explore` to explore the codebase:
- Focus on files relevant to the user's stated scope
- Discover: file structure, patterns, dependencies, conventions
- Produce a concise context summary (not a full file listing)
- For large repos: limit exploration to directories related to the scope

Store the exploration findings for later use.

## Step 3: Q&A

Ask 5 base questions **one at a time**, interactively. Wait for the user's response before asking the next:

1. **Scope** — What do you want to build/change?
2. **Constraints** — Technical, time, compatibility limitations?
3. **Testing** — What testing approach?
4. **Approach** — Implementation preferences?
5. **Title** — What should we call this plan?

After the 5 base questions: read the template sections. Identify information gaps not covered by the answers. Ask follow-up questions for uncovered sections (one at a time).

Adapt to the user's language — respond in the same language they use.

## Step 4: APPROACHES

Based on Q&A answers and exploration findings:
- Propose 2-3 implementation approaches with trade-offs
- Lead with your recommended option and explain why
- Present to user interactively
- Wait for user to select one, or provide a different direction via free-form input

## Step 5: DRAFT

1. Read the plan-creator agent prompt from `.planners/plan-creator.md` (if override exists) or built-in `skills/mplan/agents/plan-creator.md`
2. Launch plan-creator agent via Agent tool with resolved model
3. Pass as context in the prompt:
   - Template content
   - All Q&A answers
   - Chosen approach
   - Exploration findings
4. The agent produces a plan draft following the template structure

## Step 6: REVIEW (automatic, loop max 3)

1. Read the plan-reviewer agent prompt from `.planners/plan-reviewer.md` (if override exists) or built-in `skills/mplan/agents/plan-reviewer.md`
2. Launch plan-reviewer agent via Agent tool with resolved model
3. Pass current draft as context

**Handling findings:**
- If **scope issue** flagged: present the decomposition suggestion to the user. User can accept decomposition or proceed with a single plan. Do NOT auto-fix scope issues via the creator.
- If **other findings**: send issues + current draft to plan-creator for fixes, then re-dispatch reviewer
- Max 3 iterations. If still issues after 3: present issues to user: "The reviewer found issues that couldn't be resolved automatically: [list]. Please review and decide how to proceed."
- Track iteration count

If model selection is unsupported by runtime, use session model and log a warning.

## Step 7: PRESENT

Show the reviewed draft to the user.

## Step 8: TASK REVIEW (optional)

Ask: "Review tasks? (all / specific numbers / skip)"

- **all**: iterate through every task one by one. For each task, ask if user wants to add:
  - Verification criteria ("after this task, what must be true?")
  - Files involved
  - Change TDD/non-TDD indication
  - Other modifications
- **specific numbers**: user provides task numbers, review only those
- **skip**: proceed to save

After task review: show the complete updated plan for final approval before saving.

## Step 9: SAVE

1. Create plan_dir if it doesn't exist (Bash: `mkdir -p`)
2. Generate filename: `YYYY-MM-DD-<slug>.md` where slug is derived from the title (lowercase, hyphens)
3. Write the plan file using Write tool
4. Output: "Plan saved to `<path>`"

## Cancellation

If user cancels mid-flow (during Q&A, approach selection, or task review), do not save any file. Partial state is discarded.
