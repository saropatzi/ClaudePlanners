---
name: mplan-review
description: Review an existing plan section-by-section, interactively or via automatic reviewer agent. Use when user wants to review a plan or invokes /mplan-review.
allowed-tools: [Read, Glob, Grep, Bash, Agent, Edit, Write]
argument-hint: "<path> [--auto]"
---

# ClaudePlanners — Plan Review

Review an existing plan interactively (section by section) or automatically via the reviewer agent.

## Step 0: Parse Arguments

- First positional argument: plan path
- `--auto`: Set AUTO_MODE=true

## Step 1: Determine Plan

- If path provided: use it, verify it exists with Read tool
- If not provided: find most recent plan file by modification time:
  - Read `planners.yml` for `plan_dir` (default: `plans/`)
  - Run: `ls -t <plan_dir>/*.md | head -1` via Bash
  - If found: ask user "Working on `<path>`, correct?"
    - Yes: proceed
    - No: ask for correct path
  - If not found: error "No plan found in `<plan_dir>`. Create one with /mplan first, or specify a path."

## Step 2: Explore Codebase

Launch an Agent with `subagent_type: Explore` to explore the codebase:
- Discover: file structure, patterns, dependencies, conventions
- Produce a concise context summary
- This allows the review to compare plan sections against current codebase state

## Step 3: Read Plan

Read the plan file using Read tool. Identify all sections (markdown headings).

## Step 4: Review

### Interactive Mode (default)

For each section in the plan:
1. Show section content (summarized if long)
2. Compare with current codebase context — note any misalignment
3. Ask if user wants to modify anything
4. If yes: apply changes via Edit tool
5. If no: move to next section

After all sections reviewed, save updated plan.

### Auto Mode (`--auto` flag)

1. Read `planners.yml` for agent configuration
2. Read plan-reviewer agent prompt from `.planners/plan-reviewer.md` (if override exists) or built-in `skills/mplan/agents/plan-reviewer.md`
3. Read plan-creator agent prompt from `.planners/plan-creator.md` (if override exists) or built-in `skills/mplan/agents/plan-creator.md`
4. Launch plan-reviewer agent with plan content + codebase exploration context
5. Show findings to user
6. If issues found: dispatch plan-creator agent to fix, then re-run plan-reviewer (loop max 3 iterations)
7. Save updated plan

## Adapt Language

Respond in the same language the user uses.
