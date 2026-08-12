---
name: agent-harness-construction
description: Design and improve an AI agent's actions, tools, and result formats to raise task success.
origin: ECC
---

# Agent Harness Construction

Use this skill when you need to improve how an agent plans, uses tools, recovers from errors, and finishes tasks.

## Core Model

An agent's results depend on four things:

1. The actions it can take.
2. The results it can see.
3. How it recovers from errors.
4. How well it uses its context space.

Improve the weakest part first.

## Design the Action Space

Use tools with clear, stable names.

Make each tool do one clear job. Give it a small input schema with only needed fields.

Return the same result shape each time. Do not change field names based on the result.

Avoid one large catch-all tool unless the work cannot be split in a useful way.

Good tool names:

- `read_file`
- `search_code`
- `create_draft`
- `deploy_preview`

Avoid vague names:

- `do_task`
- `manage`
- `run_action`

## Choose Tool Size

Use a small tool for risky actions, such as:

- Deployments
- Data moves
- Permission changes
- Deletion
- Payments

Use a medium tool for common work, such as reading, editing, and searching.

Use a large tool only when many small calls would waste too much time. A large tool must still report each important step it took.

## Design Tool Results

Every tool result should include:

```json
{
  "status": "success | warning | error",
  "summary": "One short sentence about what happened.",
  "next_actions": ["A safe next step the agent can take."],
  "artifacts": ["file paths, record IDs, URLs, or other outputs"]
}
```

Rules:

- Use `success` when the requested work is done.
- Use `warning` when work is partly done or needs review.
- Use `error` when the tool could not safely finish.
- Keep `summary` short and plain.
- Return an empty list for `next_actions` or `artifacts` when there are none.
- Do not hide partial work. List any files or IDs that were created before a failure.

## Error Recovery Contract

Every error result must include:

1. A likely cause.
2. A safe retry step.
3. A clear stop rule.

Example:

```json
{
  "status": "error",
  "summary": "Could not publish the draft because the account token expired.",
  "next_actions": [
    "Refresh the account token, then retry publish_draft once."
  ],
  "artifacts": ["draft_482"],
  "stop_condition": "Stop after one retry if the token is still invalid."
}
```

Do not tell an agent to retry forever. Do not retry risky actions unless the tool says the action is safe to repeat.

## Manage Context Space

1. Keep the system prompt short and stable.
2. Put large guides in skills or files that load only when needed.
3. Link to long files instead of pasting them into every prompt.
4. Save key facts at the end of a work phase, such as research, planning, editing, or testing.
5. Do not compact in the middle of a risky action or before recording its result.

Keep only facts needed for the current task and the next safe step.

## Pick an Agent Pattern

- **ReAct:** Best for tasks where the agent must explore and choose a path.
- **Function calling:** Best for fixed steps with clear inputs and outputs.
- **Hybrid:** Usually best. Let the agent plan freely, then use typed tools for real actions.

## Concrete Example

For a task that updates a website page:

1. Use `search_code` to find the page file.
2. Use `read_file` to inspect it.
3. Use `edit_file` with the exact change.
4. Use `run_tests` to check the change.
5. If tests fail, return the failing test name, the likely cause, and one safe retry step.

Do not use one tool called `update_website` that searches, edits, tests, and deploys without showing what happened.

## Benchmark

Track these measures:

- Task completion rate
- Retry count per task
- pass@1, the share of tasks solved on the first try
- pass@3, the share of tasks solved within three tries
- Cost per successful task

Test the same task set before and after a harness change. Keep task inputs and success rules the same.

## Common Mistakes

- Too many tools that do nearly the same thing.
- Tool results that hide what changed.
- Errors with no cause or next step.
- Retries with no limit.
- Risky tools that can repeat an action by mistake.
- Large guides pasted into every prompt.
- No clear success check for the task.