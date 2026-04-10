---
name: openspec-full-pipeline
description: Orchestrate a full change pipeline through specialized subagents (analyst for explore+propose, developer for apply+verify, analyst for archive). Use when the user wants to run the complete workflow via a single command.
license: MIT
compatibility: Requires openspec CLI, analyst and developer subagents.
metadata:
  author: openspec
  version: "1.0"
  generatedBy: "1.2.0"
---

Orchestrate a full OpenSpec pipeline: explore + propose + apply + verify + archive, using specialized subagents.

**Input**: The argument is a task description (what the user wants to build or fix). If no argument is provided, ask the user.

---

## Steps

### Step 0: Get Task Description

If no task description was provided with the command:
- Use the **AskUserQuestion tool** to ask: "What do you want to build or fix? Describe the change."
- Wait for the user's response before proceeding.

Store the task description for passing to the analyst.

### Step 1: Analyst -- Explore + Propose

Launch the `analyst` subagent to interactively explore the problem and create a change proposal.

```
Task(
  subagent_type: "analyst",
  description: "Explore and propose change",
  prompt: "You are in FULL PIPELINE mode. Your job is to:

1. EXPLORE: Investigate the codebase and have an interactive dialogue with the user about the following task:

<task>
{task_description}
</task>

To do this, load the skill `openspec-explore` using the Skill tool (name: `openspec-explore`) and follow its instructions.

Files in the `openspec/` directory are allowed to create and modify — this is specification work, not application code.

2. PROPOSE: Once the user confirms readiness to proceed, load the skill `openspec-propose` using the Skill tool (name: `openspec-propose`) and follow its instructions to create a complete change with all artifacts (proposal, design, specs, tasks).

Show the artifacts to the user and incorporate feedback.

When done, report back with:
- The change name that was created
- A summary of what was proposed
- The number of tasks created"
)
```

**After analyst returns:**

Display intermediate report:
```
## Stage 1 Complete: Explore + Propose

**Change:** <change-name>
**Artifacts created:** proposal.md, design.md, specs/, tasks.md
**Tasks:** N tasks defined

Proceeding to implementation...
```

**Error handling:** If the analyst reports a blocker or the user cancelled:
- Display the issue
- STOP the pipeline
- Message: "Pipeline paused at explore/propose stage. Resolve the issue and run `/opsx-full` again, or use individual commands (`/opsx-explore`, `/opsx-propose`) to continue manually."

### Step 2: Developer -- Apply + Verify

Launch the `developer` subagent to implement the tasks and verify with build/test.

```
Task(
  subagent_type: "developer",
  description: "Implement and verify change",
  prompt: "You are in FULL PIPELINE mode. Implement the OpenSpec change named '<change-name>'.

Your job:
1. Read your Memory Bank context (memory-bank + memory-bank-developer)
2. Obtain or retrieve build/test commands
3. Run baseline (build + test before changes)
4. Load the skill `openspec-apply-change` using the Skill tool (name: `openspec-apply-change`) for change `<change-name>` and implement all tasks following the skill's instructions
5. Run verify cycle (build + test after changes, compare with baseline)
6. Fix any new failures (up to 5 attempts)

Report back with:
- Number of tasks completed (N/M)
- Build result (pass/fail)
- Test result (pass/fail, new failures vs baseline)
- Any blockers encountered"
)
```

**After developer returns:**

Display intermediate report:
```
## Stage 2 Complete: Implement + Verify

**Change:** <change-name>
**Tasks:** N/M complete
**Build:** PASS/FAIL
**Tests:** PASS/FAIL (X new failures / only pre-existing)

Proceeding to archive...
```

**Error handling:** If the developer reports a blocker (build failure, exhausted fix attempts, unclear task):
- Display the issue and developer's report
- STOP the pipeline
- Message: "Pipeline paused at implementation stage. Progress: N/M tasks complete. Resolve the issue and run `/opsx-apply <change-name>` to continue implementation, or `/opsx-full` to restart the pipeline."

### Step 3: Archive

Archive the completed change directly (no subagent needed — this is a mechanical operation).

**3.1 Check completion:**

```bash
openspec status --change "<change-name>" --json
```

- If `isComplete: false` or tasks remain incomplete: display a warning and ask the user whether to proceed anyway.

**3.2 Check for delta specs:**

Look for `specs/` files in the change directory that contain a `-delta` suffix or are marked as deltas in their content. If any are found:

- Show a summary of the delta specs
- Ask: "These delta specs should be synced to the main specs directory. Proceed?"
- If confirmed: copy/merge delta spec files to the appropriate location in `specs/`

**3.3 Move change directory to archive:**

```bash
ARCHIVE_DATE=$(date +%Y-%m-%d)
mkdir -p openspec/changes/archive
mv "openspec/changes/<change-name>" "openspec/changes/archive/${ARCHIVE_DATE}-<change-name>"
```

**3.4 Confirm archive:**

Verify the move succeeded:

```bash
ls "openspec/changes/archive/${ARCHIVE_DATE}-<change-name>"
```

### Step 4: Final Report

Display a comprehensive summary of the entire pipeline run:

```
## Full Pipeline Complete

**Change:** <change-name>
**Stages:**
1. Explore + Propose -- DONE
2. Implement + Verify -- DONE (N/M tasks, build PASS, tests PASS)
3. Archive -- DONE

**Archived to:** openspec/changes/archive/YYYY-MM-DD-<change-name>/
**Specs:** Synced / No delta specs / Sync skipped

All stages completed successfully.
```

---

## Error Handling

The pipeline stops immediately when a subagent reports a blocker, or when a direct step fails. It does NOT attempt to continue to the next stage.

**Failure modes:**
- **Analyst blocked during explore/propose:** User cancelled, unclear requirements, or tool failure
- **Developer blocked during apply:** Build failure on baseline, unclear task, exhausted fix attempts
- **Archive step fails:** Archive target already exists, filesystem error, or user declined

**On any failure:**
- Display which stage failed and why
- Show what was completed so far
- Suggest manual commands to continue from the failed point
- Do NOT attempt to retry automatically

---

## Intermediate Reports

Between each stage, display a brief report summarizing what happened. This gives the user visibility into pipeline progress and an opportunity to intervene before the next stage begins.

The reports should be concise (5-10 lines) and include:
- Stage name and status
- Key metrics (tasks count, build/test results)
- What happens next

---

## Guardrails

- Always get task description before starting (ask if not provided)
- Pass the change name from analyst to developer to archive -- do not guess
- Stop on any blocker -- never skip a failed stage
- Display intermediate reports between stages
- Each subagent handles its own Memory Bank reads/writes
- The orchestrator does NOT read or write Memory Bank directly
- If the user interrupts between stages, respect the interruption and show current progress
