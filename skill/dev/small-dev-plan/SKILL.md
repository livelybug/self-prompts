---
name: small-dev-plan
description: Investigate a task and write an execution plan document. No coding.
disable-model-invocation: true
---

# Small dev plan

Investigate and plan only the task: implement requirements or fix bugs, from a GitHub issue or a request in the prompt. No coding — the only files you write are the plan document and its folder.

**Term**: Function covers function and method.

## Steps

1. **Read the task.** Identify the TASK-STORAGE:
   - GitHub issue provided → the plan goes on the issue page.
   - Otherwise → `./.implement-guide/` (create if missing), as a MD file named after the task.
2. **Run the red test cases.** Capture the actual error results — printed log lines, file content, or screenshots, only the part that reflects the test.
3. **Write the plan** to TASK-STORAGE, strictly following the template below.

Done when a new hire could follow the plan and make the changes themselves: every file path and function named, the behavior-before results captured output, not predicted.

## Template

```markdown
## Objective
Stating clearly the behavior and outcome before and after the change.

## Implementation Steps
1. Behavior
    * Behavior before: the captured error results from the red test cases.
    * Behavior after: the same test cases get correct results.
    * Save both error and correct results.
2. Analyse and identify the Key Changes. Mark the lines to be changed; and where to add new lines/functions.
    * New functions: full file path + functions — purpose
    * Modified functions: full file path + functions — what was changed
3. Reviewer easy readness: If the Key Changes can be chained, show how they are chained to implement the task. 

## Verification
- What command to run / where to click manually, and what error/correct result to expect.
```
