---
name: ado-pipeline-triage
description: Diagnose failed Azure DevOps pipeline or build runs with the official remote Azure DevOps MCP tools. Use when a pipeline is red, a build failed, or the user asks why a run failed.
---

# Triage an Azure DevOps pipeline failure

Use the connected `azure-devops` server. **Pass the organization name as context on every tool call.** Collect project, pipeline or definition, and run or build ID. Ask if they are missing.

Documented tools (confirm with `list tools`): `pipelines_build`, `pipelines_build_log`, `pipelines_definition`, `pipelines_run`, `pipelines_artifact`, and `pipelines_write` (write is for queueing or updating runs; do not use it unless asked).

Examples: `pipelines_run` `action: "get"` or `"list"`; `pipelines_build` `action: "get_status"`, `"list"`, or `"get_changes"`; `pipelines_build_log` `action: "list"` then `"get_content"`; `pipelines_definition` `action: "list"` to find a pipeline.

## Hard rules

- Read the failing log before explaining the failure.
- Do not queue, cancel, retry, or rerun a pipeline unless the user explicitly asked (`pipelines_write` actions such as `run_pipeline` or `update_build_stage`).
- Redact secrets in logs. Tell the user if a secret may have leaked.
- Do not assume an organization or project name.

## Workflow

1. Locate the failing run with `pipelines_run` or `pipelines_build`.
2. Get status and associated commits or work items (`get_status`, `get_changes`).
3. List logs, then fetch the failing log content.
4. Identify the first real error (job, stage, task, and line). Quote a short redacted snippet.
5. Explain the likely cause and a concrete fix. If the YAML or a related work item would help, fetch it only as needed.
6. Report: what failed, where, why, and what to try next. If logs expired or permissions block access, say so.

If sign-in fails, remind the user that the remote server requires Microsoft Entra sign-in and an Entra-backed organization.
