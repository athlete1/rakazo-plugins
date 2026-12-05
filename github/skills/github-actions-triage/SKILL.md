---
name: github-actions-triage
description: Diagnose failing GitHub Actions workflow runs with the official GitHub MCP tools. Use when CI is red, a check failed on a pull request, or the user asks why a workflow or job failed.
---

# Triage a GitHub Actions failure

Use the connected GitHub MCP server. Tool names below match GitHub's official MCP server documentation.

## Hard rules

- Read the failing job logs before explaining the failure. Do not guess from the check name alone.
- Do not cancel, rerun, or dispatch workflows unless the user explicitly asked. That requires `actions_run_trigger`.
- Do not paste secrets that appear in logs. Redact tokens, connection strings, and keys, and tell the user if a secret may have leaked.
- Stay on the failing run, job, and step. Mention flaky vs deterministic only when the logs support it.

## Workflow

1. Identify `owner`, `repo`, and the failed run or pull request.
2. If you started from a PR, call `pull_request_read` with `method: "get_check_runs"` and `method: "get_status"` to see which checks failed.
3. List context:
   - `actions_list` with `method: "list_workflows"` for workflow files.
   - `actions_list` with `method: "list_workflow_runs"` for recent runs (`resource_id` can be a workflow ID or file name such as `ci.yml`, or omitted to list the repo's runs). Use `workflow_runs_filter` when you need to narrow by branch or status.
   - `actions_list` with `method: "list_workflow_jobs"` for the jobs in the failing run (`resource_id` is the run ID).
   - `actions_get` with `method: "get_workflow_run"` or `method: "get_workflow_job"` for details.
4. Get logs with `get_job_logs`. Prefer `failed_only: true` and the `run_id` for all failed jobs, or a specific `job_id`. Set `return_content` when you need the log text, and `tail_lines` to focus on the end of a long log.
5. Find the first real error, not just the last cancelled or skipped step. Quote a short, redacted snippet and the workflow file, job, and step names.
6. Explain the likely cause and a concrete fix (test assertion, compile error, missing permission, bad secret *name*, timeout, or infrastructure). If the workflow YAML would help, read it with `get_file_contents`.
7. If artifacts would help, use `actions_list` with `method: "list_workflow_run_artifacts"`. Do not download large artifacts unless needed.

Report: what failed, where, why you think it failed, and what to try next. If logs are missing or expired, say so and use the run metadata you do have.

If the server is not connected, ask the user to sign in under Integrations and enable **Use in this bot**.
