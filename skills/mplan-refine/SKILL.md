---
name: mplan-refine
description: Enrich specific tasks in an existing plan with verification criteria, files, and TDD indication. Use when user wants to refine plan tasks or invokes /mplan-refine.
allowed-tools: [Read, Glob, Grep, Bash, Agent, Edit, Write]
argument-hint: "<path> [task-numbers]"
---

# ClaudePlanners — Plan Refine

Enrich specific tasks in an existing plan with verification criteria, files involved, and TDD indication.

## Step 0: Parse Arguments

- First positional argument: plan path
- Remaining arguments: comma-separated task numbers (optional, e.g., `3,5`)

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
- This informs task enrichment with accurate file paths and verification criteria

## Step 3: Read Plan and Identify Tasks

Read the plan file. Parse the Implementation Steps section (or equivalent). Identify all tasks by number.

## Step 4: Review Tasks

- If task numbers provided: filter to those tasks only
- If no task numbers: review all tasks, one by one

For each task:
1. Show current task description
2. Ask if user wants to add or modify:
   - **Verification criteria** — "After this task, what must be true?" (e.g., "test X passes", "endpoint returns 200")
   - **Files involved** — specific file paths this task creates or modifies
   - **TDD/non-TDD change** — switch the indication if needed
   - **Other modifications** — scope, description, dependencies
3. If user says "next" or similar: move to next task without changes
4. Apply changes via Edit tool

## Step 5: Save

Write the updated plan file. Show summary of changes made.

## Adapt Language

Respond in the same language the user uses.
