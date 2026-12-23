---
name: sleuth-workflows
description: >-
  Run Sleuth's guided biopharma workflows — such as partner searches,
  competitive benchmarks, and landscape maps — from discovery through required
  questions, step-by-step configuration, explicit launch confirmation, progress
  polling, checkpoint resolution, cancellation, and reading or exporting run
  files. Use
  when the user asks to run, configure, monitor, or cancel a Sleuth workflow,
  or asks for a partner search, competitive benchmark, or landscape map while
  Sleuth's workflow tools are connected.
---

# Sleuth Guided Workflows

## When to use this skill

Sleuth's guided workflows run structured, multi-step biopharma analyses (such as partner searches, competitive benchmarks, and landscape maps) and produce datasets, artifacts, and exportable run files in a new Sleuth project.

Workflow tools appear only on accounts with the Workflows feature. If `list_workflows` isn't available or fails with insufficient permissions, tell the user that guided workflows aren't enabled for their Sleuth account and they can contact Sleuth support for access (never suggest upgrading or buying a plan). Where it fits, offer a standard Sleuth research project (`create_project` + `send_message`, covered in `sleuth-mcp`) instead.

If the user explicitly asks for an ad-hoc Sleuth research project (for example, "Create a Sleuth project called…"), use `sleuth-mcp` rather than switching to a workflow.

## End-to-end flow

1. `list_workflows` → pick `workflow_id`
2. `get_workflow(workflow_id)` → read questions, fields, criteria, run modes, `version`, `system_version`
3. Ask the user EVERY `required=true` question explicitly (never infer answers); optional `upload_workflow_file` (max 25 MB) for context files
4. `configure_workflow` at `step="context"` (answers + files), then `step="parameters"` (fields, criteria, `run_mode`, optional outputs); repeat until `missing` is empty
5. Show the returned `summary` and wait for explicit confirmation
6. `run_workflow(workflow_id, configuration, summary)` → launch into a new project
7. Chain `wait_for_workflow_run(project_id, timeout_seconds=180, after_progress_revision=...)` while `next_action` is `poll`
8. Resolve any checkpoint via `resolve_workflow_checkpoint` ONLY after the user decides, then resume polling
9. On `complete`: read datasets/artifacts and `list_run_files` → `read_run_file` / `download_run_file` / `pin_run_file`

## Step 1: Discover and inspect

- Call **`list_workflows()`** to see every workflow enabled for the account. The response includes `recommendations_status` and per-workflow ranking metadata (`recommended`, `recommendation_rank`, `recommendation_reason`). A pending or failed recommendation status does **not** mean no workflow matches — review the listed workflows yourself.
- Call **`get_workflow(workflow_id)`** before configuring. Note the workflow's `version`, `system_version`, questions (especially those with `required=true`), fields, criteria, optional outputs, and allowed run modes. Use the exact IDs and run-mode values returned.

## Step 2: Ask every required question

- Explicitly present **every** question marked `required=true` and obtain the user's answer to each — **even when the user's earlier message appears to contain an answer**.
- Never invent, infer, guess, or silently populate required answers.
- If the user wants to include context files, upload each with **`upload_workflow_file(workflow_id, filename, content_base64, title?)`** (max **25 MB** decoded) and pass the returned file objects in `files` inside `configuration`.

## Step 3: Configure step by step

Call **`configure_workflow(workflow_id, configuration)`** using the same two steps as Sleuth Studio, passing `version` and `system_version` from `get_workflow`:

1. **`step="context"`** — send `answers` (keyed by question ID) and `files` only.
2. **`step="parameters"`** — under `parameters`, send `fields` (`{id, value}`), `criteria` (`{id, enabled?, weight_pct?, description?, reason?}`), `added_criteria` (`{name, description?, weight_pct?, reason?}`), `optional_outputs` (`{id, enabled}`), and `run_mode`.

Updates merge partially by ID: omitted values stay unchanged, and values for the wrong step are rejected. Keep calling `configure_workflow` until `missing` is empty.

When `missing` is empty, present the returned **`summary`** to the user and wait for their **explicit confirmation** before launching.

## Step 4: Launch

- Call **`run_workflow(workflow_id, configuration, summary, idempotency_key?)`** only after `missing` is empty and the user has explicitly confirmed the summary.
- Pass the canonical `configuration` unchanged and that exact reviewed `summary`.
- If `run_workflow` returns `status="unknown"` with `timed_out=true`, retry `run_workflow` with the returned `idempotency_key` so Sleuth doesn't start a duplicate run.

## Step 5: Poll and report progress

Immediately after launch (and after resolving any checkpoint), chain **`wait_for_workflow_run(project_id, timeout_seconds=180, after_progress_revision?)`** while `next_action` is `poll`. Use **`get_workflow_run(project_id)`** for a single status read.

- Each wait is capped at **180 seconds** and returns early when status or meaningful progress changes.
- Retain the last `progress_revision` from `progress` and pass it as `after_progress_revision` on the next call — work that finished while the user was away returns immediately instead of looking unchanged.
- Surface updates right away:
  - `status_changed`, `progress_changed`, `newly_completed_steps`
  - `completed_todos`, `recent_updates`, settled `build_status`
  - `percent_complete`, `current_step`, `sub_step`, elapsed time, `current_step_expected_seconds`, `expected_remaining_seconds`
  - Active dataset build counters when present: `datasets_complete` of `datasets_total`, `current_dataset`, `current_dataset_status`, and `current_wave` of `total_waves`
- **Stopping mid-run:** Sleuth cannot notify the user once your reply ends. If you end a reply while `next_action` is still `poll`, tell the user the run continues in Sleuth, name the current step and `expected_remaining_seconds` when present, and say they can send any message for an update or open the returned Sleuth Studio page.

## Step 6: Checkpoints, statuses, and cancellation

| Status | Meaning | What to do |
|--------|---------|------------|
| `queued` / `running` | In progress (`next_action=poll`) | Chain `wait_for_workflow_run` and surface progress |
| `needs_input` / `awaiting_checkpoint` | Waiting on user (`user_action_required=true`) | Stop polling and follow `next_action` below |
| `halted` | Blocked run | Surface the structured blocker and recovery guidance returned by Sleuth |
| `complete` | Every required step and output finished | Deliver datasets, artifacts, and run files |
| `failed` | Unrecoverable error | Report the error |
| `cancelled` | Stopped by user | Terminal; stop polling |

When `user_action_required=true`:

- **`next_action=ask_user_then_resolve_checkpoint`:** present the checkpoint's question, sanitized `subject`, options, and `allowed_actions`, then wait for the user's explicit response. Call **`resolve_workflow_checkpoint(project_id, ask_id, ...)`** with the exact `ask_id` from `get_workflow_run` / `wait_for_workflow_run`, providing **exactly one** of:
  - `answer`: for a clarification checkpoint; or
  - `action`: for any of the five blocking approvals (plan, schema, analysis plan, column cap, dataset write) — `approve`, `revise` (requires `feedback`), or `decline` (optional `reason`).
  - Immediately resume chained `wait_for_workflow_run` calls after resolution.
- **`next_action=continue_in_studio`:** share the returned Sleuth Studio page and explain that this step must be completed in Sleuth Studio.

**Cancelling:** call **`cancel_workflow_run(project_id)`** only when the user asks to stop a workflow run. It cancels both the workflow and any active dataset build.

## Step 7: Outputs and run files

A finished workflow lives in its `project_id`:

- Read datasets and artifacts with `list_datasets`, `get_dataset`, `list_artifacts`, and `get_artifact` (see `sleuth-mcp`).
- **`list_run_files(project_id)`** lists output files emitted by the run (including HTML canvas visuals and reports). Always pass an exact returned `path` to:
  - **`read_run_file(project_id, path)`** → reads UTF-8 files (Markdown, CSV, JSON, source code) up to **256 KiB** directly through MCP, or extracts up to 256 KiB of text from PDFs (up to 256 KiB and 50 pages, without OCR). Use this whenever you need to read, analyze, or summarize a supported run file yourself.
  - **`download_run_file(project_id, path)`** → returns a timed user-facing file export valid for **5 minutes**. Use this for files over 256 KiB, unsupported formats (such as XLSX spreadsheets or large HTML files), or explicit user export requests. Present the returned reference without opening it programmatically or claiming you saved or inspected the file.
  - **`pin_run_file(project_id, path)`** → pins the file to the project (list pins with `list_pinned_artifacts`; remove with `unpin_artifact`).

## Workflow error codes

| Code | What to do |
|------|------------|
| `WORKFLOW_MISSING_INPUTS` | Lists `missing` — ask the user for those inputs and call `configure_workflow` again |
| `WORKFLOW_STALE_VERSION` | Returns current `version` and `system_version` — re-read with `get_workflow` and reconfigure |
| `WORKFLOW_INVALID_INPUT` | Check exact IDs, run modes, and step boundaries from `get_workflow` |
| `WORKFLOW_RUN_IN_PROGRESS` / `WORKFLOW_RUN_REFUSED` / `WORKFLOW_IDEMPOTENCY_KEY_REUSED` | Report the returned message and inspect the existing run rather than retrying blindly |
| `RUN_FILE_NOT_READABLE` | File exceeds `read_run_file` limits or lacks extractable text — report the message and offer `download_run_file` instead |
| `CREDITS_EXHAUSTED` | Report the returned message and reset/access details; suggest contacting their workspace admin or Sleuth support (never suggest buying) |

## Tool map

| Goal | Tools |
|------|-------|
| Discover & configure | `list_workflows`, `get_workflow`, `upload_workflow_file`, `configure_workflow` |
| Launch & control | `run_workflow`, `cancel_workflow_run` |
| Poll & checkpoints | `get_workflow_run`, `wait_for_workflow_run`, `resolve_workflow_checkpoint` |
| Run files | `list_run_files`, `read_run_file`, `download_run_file`, `pin_run_file` |

## Don'ts

- Don't invent, infer, or skip any `required=true` question — ask every one explicitly even if the prompt hinted at the answer.
- Don't call `run_workflow` while `missing` is non-empty or before the user confirms the exact summary.
- Don't resolve a checkpoint without the user's explicit answer, approval, revision feedback, or decline.
- Don't cancel a workflow run unless the user asks.
- Don't open user-facing file export addresses programmatically (use `read_run_file` for supported files ≤256 KiB), and don't claim you saved, read, or bundled a run file when you only returned a file reference.
- Don't end a reply mid-run without telling the user the run continues in Sleuth, naming the current step and remaining time if available, and saying they can reply for an update or open the returned Sleuth Studio page.
- Don't suggest upgrading or buying a plan, infer a user's role from tools, or mention internal teams.
