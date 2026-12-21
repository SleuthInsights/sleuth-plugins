---
name: sleuth-mcp
description: >-
  Run biopharma and biotech research with the Sleuth tools: check what Sleuth
  can do and remaining credits, create research projects, ask natural-language
  questions, follow long-running runs and approval steps, read and enrich
  datasets with researched columns, upload spreadsheets or context documents,
  retrieve artifacts (tables, insights, and HTML canvas visuals), and walk new
  users through onboarding. On
  accounts that include them, also search Sleuth's research library, look up
  structured company, drug, indication, trial, and deal data, and build
  downloadable datasets. Use when the user mentions Sleuth, or asks for
  biopharma research such as competitive landscapes, pipelines, clinical
  trials, indications, deals/M&A, or sell-side and scientific reports while
  the Sleuth tools are connected. For guided workflows (partner searches,
  competitive benchmarks, landscape maps), use sleuth-workflows.
---

# Sleuth MCP

## What Sleuth is

Sleuth is a **biopharma decision-intelligence** platform. Strategy, BD, and CI teams turn strategic questions into evidence-backed answers using:

- A curated industry knowledge base (companies, drugs, indications, trials, deals, patents, publications)
- An AI research engine that produces **datasets** (tables) and **artifacts** (tables, insights, text, and HTML canvas visuals)
- Guided workflows, spreadsheet enrichment, curated research search, and a structured-data dataset builder
- Available in Sleuth Studio (web), through the Sleuth API, and through this MCP server

Research and dataset enrichment runs are **asynchronous** — they often take **minutes**. Never block on one call forever; chain bounded waits.

## Getting started & what Sleuth can do

- When the user asks what Sleuth can do, how to get started, whether the connection works, or how many credits remain, call **`get_started`** first. Present the credit balance (when metered) and the four capability groups (**Doc search**, **Explore**, **Analyze**, **Workflows**) with their example prompts.
- Call **`get_sleuth_capabilities`** for the detailed feature and tool catalog, or when the user asks about a feature they can't find. Mention `not_enabled` features only as available by contacting Sleuth.
- For guided workflows such as partner searches, competitive benchmarks, and landscape maps, follow the **`sleuth-workflows`** skill.

## What this MCP server is

Sleuth hosts this MCP server. Each tool makes one call to Sleuth as the signed-in user (or with the configured Sleuth API key). The server stores no credentials.

Which tools you see depends on the account. Every account sees the project, research, dataset (including spreadsheet upload and column enrichment), artifact, document, onboarding, and discovery tools. Some accounts also include guided workflows, the research library, structured data lookups, the dataset builder, and search inside uploaded files; see **Tools that depend on account access**.

## Auth modes & identity

The credential determines whose projects you see and whether approval gates surface:

| Credential | Runs as | Projects | Plan/schema gates |
|------------|---------|----------|-------------------|
| **Sign-in** (no key configured) | The signed-in Sleuth user | That user's projects | Follow the user's Studio auto-approve settings — gates **may surface** |
| **Personal Sleuth API key** | The key's owner | That user's projects | Follow the user's Studio auto-approve settings — gates **may surface** |
| **Organization Sleuth API key** | Shared organization account | The organization's shared projects | **Auto-approved** — gates never surface |

When a gate surfaces, the project status is `awaiting_plan_approval` or `awaiting_schema_approval`. Resume with `send_message` using `action=approve_plan` / `approve_schema`, or `reject_plan` / `reject_schema` with optional `feedback`.

## New users and onboarding

Call `get_onboarding_status` when the user says they're new to Sleuth or asks to onboard, or **immediately** in the same conversation whenever any normal tool reports `onboarding_required` (the user doesn't need to know a special prompt). Follow only the returned `current_step` and `next_action`:

| `next_action` | Step | What to do |
|---------------|------|------------|
| `ready` | — | Carry on with the user's request (if `requires_oauth_refresh=true`, have them reconnect Sleuth first) |
| `choose_access_request_path` | `access_request` | Offer both the Studio form (`studio_url`) and this conversation. Only if they choose the conversation, collect what `submit_onboarding_access_request` needs |
| `await_approval` | `pending_review` | Tell the user an administrator must approve their access request, and stop; there is nothing to poll |
| `accept_policies` | `policies` | Show the exact policy names, versions, and URLs from `state.policies`, ask the user to review and explicitly accept both, then call `accept_onboarding_policies(..., accepted=true)` |
| `join_workspace` | `workspace` | Show the returned workspace details, get explicit confirmation, then call `join_onboarding_workspace(workspace_id)`. Never guess an ID |
| `create_workspace` | `new_workspace` | Show the proposed workspace profile, ask for `website` or `correction` only when needed, get explicit confirmation, then call `create_onboarding_workspace` |
| `refresh_oauth` | any | Ask the user to reconnect Sleuth (refresh OAuth) before using normal tools, then call `get_onboarding_status` again to resume. Preserve this instruction while `requires_oauth_refresh=true` |
| `collect_preferences` | `role`, `work_style`, `use_cases`, `setup`, `mcp_setup` | Ask and confirm with the user, then call `save_onboarding_role`, `save_onboarding_work_style`, `save_onboarding_use_cases`, `save_onboarding_usage_mode` (`studio`, `mcp`, or `both`), or `complete_mcp_setup` (once they confirm MCP works) |
| `invite_or_complete` | `invite` | Ask which teammate emails to invite, show the full list, and get explicit confirmation before `send_onboarding_invites(emails)` (pass `[]` only if they explicitly skip). Then confirm completion and call `complete_onboarding(skipped_invites=...)` (`true` only when no invites were sent) |
| `not_eligible` | — | Tell the user their account can't be set up this way and suggest support@sleuthinsights.com |

- An access request needs the user's name, company, and country, plus a company website (work email) or LinkedIn profile (personal email).
- Reuse values the status already returned; ask only for what's missing. Confirm every value before saving, and never infer consent or invent answers, websites, corrections, or option/use-case IDs.
- After each step, call `get_onboarding_status` again and follow the new `next_action`. Studio (`studio_url`) remains available as a fallback.
- Users who are already set up can use the other tools directly; don't check onboarding first unless they ask.

## Typical happy path (research project)

```
1. create_project(name)
2. Optional: upload_document (context file) or upload_seed_dataset + confirm_seed_dataset (spreadsheet)
3. send_message(project_id, message="<research question>")
4. Immediately call wait_for_update(project_id, timeout_seconds=180)
   and chain while next_action is poll
5. Handle any user_action_required gate (clarification, plan/schema approval, or continue_in_studio)
6. list_datasets / get_dataset (paginate); optional add_columns + wait_for_add_columns to enrich rows
7. list_artifacts / get_artifact (tables, insights, HTML canvas); list_run_files → read_run_file (UTF-8 / PDF text ≤256 KiB) or download_run_file (browser link)
8. Optional follow-up: send_message on the same project_id
```

Standalone factual questions within an existing project can use `send_message`'s quick-response path. Direct structured-data and research-library search tools remain available when no project context or persistence is needed.

## Project lifecycle

Use `user_action_required` and `next_action` alongside `status`:

| Status | `next_action` | Agent action |
|--------|---------------|--------------|
| `idle` | `poll` / ready | `send_message` with a question |
| `processing` / `executing` | `poll` | Chain `wait_for_update` — runs can take minutes |
| `awaiting_plan_approval` | `approve_or_reject_plan` | Surface plan via `get_project` / `get_messages` → wait for user → `send_message` with `action=approve_plan` or `reject_plan` + `feedback` |
| `awaiting_schema_approval` | `approve_or_reject_schema` | Surface schema → wait for user → `send_message` with `action=approve_schema` or `reject_schema` + `feedback` |
| `awaiting_clarification` | `answer_clarification` | Read question via `get_messages` → wait for user → `send_message` with the answer |
| `awaiting_studio_action` | `continue_in_studio` | Tell the user this confirmation must be completed in Sleuth Studio (never send generic plan/schema actions for it) |
| `complete` | `view_outputs` | Read datasets and artifacts |
| `failed` | `inspect_error` | Report error; start a new project or revise the question |
| `cancelled` | `none` | Stop or start over |

Never approve, revise, reject, or answer a clarification without the user's explicit input unless they already delegated it.

**Note:** Project and workflow completion status is `complete` (not `completed`). Onboarding and `add_columns` use `completed`.

## Polling rules

- Immediately call **`wait_for_update`** after every accepted `send_message` (question or action).
- Budget: default and hard max **180 seconds** (3 minutes) per call; larger values are clamped. **Chain** calls while `next_action` is `poll`.
- `wait_for_update` returns early when status or in-flight progress changes (`status_changed`, `progress_changed`, `waited_seconds`), and returns immediately (`waited_seconds: 0`) if the baseline already requires user action or is terminal.
- Surface changed status/progress as you go, and present any `user_action_required=true` state immediately.
- On timeout or temporarily unreachable errors: retry the poll; do not assume the run failed.

## Writing research messages

- Send the user's question as they asked it. Keep their scope and columns; don't add columns, filters, geographies, or time windows they didn't ask for.
- If more detail would help (geography, time window, inclusion criteria, extra columns), suggest it in your reply and still send the question as asked. The user can add it at plan review or in a follow-up.
- One clear ask per message; use follow-ups on the **same** `project_id` to refine.
- Write research messages in English.

## Datasets, spreadsheets, and column enrichment

**Reading datasets**

- `list_datasets` → `get_dataset` with pagination (`row_offset` / `row_limit`).
- Defaults protect context: `row_limit=50` (max 2000), `include_csv=false`, `compact=true`.
- Row cells are keyed by readable column names. With `compact=true`, each row lists its distinct source URLs once in `row.sources` and each cell's `source_refs` index into that list. Pass `compact=false` only when you need full per-cell source lists.
- Full file: `download_dataset_csv` (can be large — prefer pagination unless the user wants the full CSV).
- Datasets are versioned; use `list_dataset_versions` / `version` when needed.

**Uploading a spreadsheet as a dataset (seed dataset)**

1. Call `upload_seed_dataset(project_id, filename, content_base64)` with a CSV or XLSX file (max **10 MB** decoded).
2. Present **every** returned sheet name, row count, column count, and columns to the user.
3. Wait for explicit confirmation of which sheets to import (and any optional titles), then call `confirm_seed_dataset(project_id, upload_id, selections)` within **15 minutes** (if the upload ID expires, upload the file again). Never select all sheets automatically or infer confirmation.

**Adding researched columns (`add_columns`)**

Use after an Explore pull, generated dataset, or spreadsheet import when the user wants row-by-row researched enrichment. It consumes credits and creates a new dataset version when completed.

- Put independent columns that can be researched together into one grouped call: `add_columns(project_id, dataset_id, groups)`. A column that depends on another new column belongs in a separate call after the first run settles.
- Each group has `name` (plus optional `description`, `purpose`) and one or more `columns` (`name`, `data_type`, `description`, optional `purpose`, `context`, `enum_values`, `required`, `autonomy`).
- Supported `data_type` values: `string`, `number`, `integer`, `date`, `currency`, `boolean`, `url`, `tags`, `list[string]`, `list[integer]`, `enum`, `multi-enum`, `categorical`. `enum`, `multi-enum`, and `categorical` require `enum_values` (`enum` and `multi-enum` enforce them; `categorical` uses them as a guide). Use `autonomy="manual"` (default, requires `description`) unless Sleuth should infer the rubric (`autonomy="autopilot"`).
- Immediately call `wait_for_add_columns(project_id, dataset_id, manifest_id, timeout_seconds=180)` and chain while `status` is `pending` or `active`, surfacing `completed_rows` of `total_rows` whenever `progress_changed=true`.
- Terminal statuses are `completed`, `failed`, `cancelled`. A `completed` result includes a compact 50-row `dataset` slice (use `get_dataset` to page further). On `failed` or `cancelled`, report the status without claiming the columns landed.

## Artifacts, pins, exports, and documents

- **Artifacts & run files:** `list_artifacts` → `get_artifact` for full artifact payloads (tables, text insights, and HTML canvas visuals). HTML canvas artifacts and other run outputs can also appear via `list_run_files` → `read_run_file` (UTF-8 files and PDF text up to 256 KiB / 50 pages directly through MCP), `download_run_file` (5-minute browser download link for files over 256 KiB, unsupported formats, or explicit user download requests — never fetch browser download links programmatically), or `pin_run_file`. Legacy `visual` SVG artifacts are deprecated — only call `get_artifact_svg` if an older project explicitly lists an `artifact_type: "visual"` artifact with an SVG path; on current artifacts it returns a processing error (use `get_artifact` instead).
- **Pinned artifacts:** `list_pinned_artifacts(project_id)` lists pinned items; `unpin_artifact(project_id, pin_id)` removes one (confirm first).
- **Export:** Prefer paginated dataset/artifact tools first. `export_project` is a heavy snapshot (datasets are capped at ~10k rows each).
- **Documents:** Upload ≤10 MB via `upload_document` (base64). `get_document` download URLs expire quickly — refetch when needed. `search_documents(project_id, query, document_ids?, top_k)` (some accounts) searches inside a project's uploaded files (`top_k` 1–50); a newly uploaded file may return nothing until indexing finishes.

## Tools that depend on account access

These tools appear only when the user's Sleuth account includes the feature:

| Feature | Tools |
|---------|-------|
| Guided workflows | `list_workflows`, `get_workflow`, `upload_workflow_file`, `configure_workflow`, `run_workflow`, `get_workflow_run`, `wait_for_workflow_run`, `resolve_workflow_checkpoint`, `cancel_workflow_run`, `list_run_files`, `read_run_file`, `download_run_file`, `pin_run_file` (see **`sleuth-workflows`**) |
| Research library | `search_research_documents`, `list_recent_research_documents`, `query_research_document`, `download_research_document` (broker downloads also need download access or a Team/Enterprise plan) |
| Structured data lookups | `search_companies`, `search_drugs`, `search_indications`, `get_drug_details`, `find_drug_related_items`, `find_company_related_assets`, `find_indication_related_items`, `get_clinical_trial_by_code`, `search_clinical_trials`, `get_clinical_trial_attributes`, `find_drugs_by_target`, `find_drugs_by_mechanism_of_action`, `find_drugs_by_modality`, `find_drugs_by_therapeutic_area` |
| Dataset builder | `explore_get_filters`, `explore_search_filter_values`, `explore_build_dataset`, `explore_download_dataset` |
| Search inside uploaded files | `search_documents` |

Tools the account lacks are omitted from the tool list, and calling one fails with insufficient permissions. When a feature is missing or denied:

- Tell the user the feature isn't enabled for their Sleuth account, and they can contact support@sleuthinsights.com for access.
- Never infer or disclose a user's role from tools or capabilities, and never suggest upgrading or buying a plan.
- Don't retry the call or guess at results. Where it fits, offer a research project (`create_project`, then `send_message`) instead.

## Research library (some accounts)

Search Sleuth's curated document corpora directly without starting a research run.

| Category | Covers |
|----------|--------|
| `news` | News and press releases |
| `scientific-literature` | Scientific and clinical literature, conference abstracts, and preprints |
| `regulatory` | Regulatory documents and guidelines |
| `company-filings` | Company filings and financial reports |
| `patents` | Patents and related legal documents |
| `broker-research` | Sell-side research and market intelligence |
| `company-presentations` | Company presentations and call transcripts |
| `other-documents` | Other third-party documents |

- **`search_research_documents`** accepts **exactly one** search input:
  - `query`: one natural-language query;
  - `boolean_query`: Boolean text compiled to a structured expression (case-insensitive `AND` / `OR`, parentheses to override AND-before-OR precedence, and double-quoted phrases like `(TL1A OR DR3) AND (UC OR "ulcerative colitis")`, up to 20 terms and 5 levels; quoted phrases require exact literal phrase evidence without alias or MeSH expansion);
  - `terms`: up to 6 legacy flat Boolean terms (`{text, op?}` with `AND` / `OR`, standard AND-before-OR precedence); or
  - `expression`: nested `AND` / `OR` groups (`{operator, children}` and `{text, literal?}` leaves, up to 20 leaves and 5 levels — e.g. `(A OR B) AND (C OR D)`; set `literal: true` on a leaf to require exact phrase evidence).
  - Optional: `categories` (omit to search every permitted category), `date_range` (`{from: {year, month?}, to: {year, month?}}`, inclusive), `top_k` (1–100, start with 10–20), and `max_chars` (200–8000, default 2000) to bound passage size.
- Every result includes `url` (`null` when no approved public link exists, including restricted broker reports; company presentations use the company's own IR page/PDF when indexed; aggregator URLs are suppressed) and `citation`:
  - `citation.type == "external"` → cite `citation.url`.
  - `citation.type == "library"` → tell the user no public link is available, cite `citation.label` (`Sleuth Knowledge Graph`), and never invent a URL.
  - Passages may contain HTML markup; strip it when quoting.
- **`list_recent_research_documents(category, time_window?, limit)`** lists the newest uploads in one category (`day`, `week`, `month`, or omitted for latest regardless of age).
- **`query_research_document(category, document_id, query, top_k?, max_chars?)`** queries passages inside one `broker-research` report (`max_chars` 200–8000, default 2000). Other categories don't support it; quote their search passages instead.
- **`download_research_document(category, document_id, source_url?)`** returns one download link per call. Pass the search hit's `url` as `source_url` for external sources. `download_type` is `signed` (expires after `expires_in_seconds`, ~1 hour) or `source` (publisher's page). Requests are rate limited — if a retry delay is returned, wait before trying again. Call only when the user asks for the file, present the link, and never claim you downloaded, inspected, or bundled it.
- Cite title, broker (when present), publication date, and page; quote briefly from returned passages.

## Structured data lookups (some accounts)

Quick factual answers from Sleuth's knowledge base, returned immediately.

1. Resolve names to Sleuth entity IDs first: `search_companies`, `search_drugs` (primary name or synonym), `search_indications`.
2. Pass those IDs to `get_drug_details`, `find_drug_related_items` (narrow with `relation_type`), `find_company_related_assets`, or `find_indication_related_items`.
3. Trials: `get_clinical_trial_by_code` (e.g. `NCT01234567`), `search_clinical_trials` (`title`, `keywords`, `acronym`, `condition`, `location` — criteria combine with AND; a single value can use OR), and `get_clinical_trial_attributes`.
4. Browse drugs by attribute: `find_drugs_by_target`, `find_drugs_by_mechanism_of_action`, `find_drugs_by_modality`, `find_drugs_by_therapeutic_area`. Take modality and therapeutic-area names from a `find_drug_related_items` result rather than guessing.

Paged tools accept `offset` and return `next_offset` when more rows exist. Summarize large pages rather than listing everything. On `get_drug_details`, attributes include openable public source citations when available (falling back to the response's Sleuth Knowledge Graph citation when null). Relationship citations keep public links (PubMed, DOI, patents) and label Sleuth library sources as `"Sleuth research library"`. For deeper analysis or artifacts, start a research project instead.

## Dataset builder (some accounts)

Builds a filtered table directly from Sleuth's knowledge base and saves it to the user's Sleuth account.

1. Call `explore_get_filters` first to get supported anchors, columns, filters, fixed allowed values, and row limits. Supported anchors are **`drug`** (`companies`, `indications`, `therapeutic_area_roots`, `target_concepts`, `modality_concepts`, `phases`, `development_statuses`) and **`deal`** (`companies`, `indications`, `therapeutic_area_roots`, `organization_types`, `deal_types`, `deal_date`, and either `target_concepts` or `modality_concepts`, not both).
2. Resolve every searchable large-vocabulary term (company, indication, target, modality, therapeutic area) with `explore_search_filter_values(category, query, limit)` and pass the returned canonical value unchanged (ask if multiple values match; never invent IDs). For label-only deal filters (`organization_types`, `deal_types`), pass only an exact allowed label from `explore_get_filters` (e.g. `{"label": "Licensing"}`) with no `entity_guid`. Pass `deal_date` as a `{"gte": ..., "lte": ...}` range object (`YYYY`, `YYYY-MM`, or `YYYY-MM-DD`), not a list.
3. Call `explore_build_dataset(anchor, filters, title?, columns?, generate_anyway?, preview_rows?)`. It returns counts, columns, a short preview, a Studio link, `download`, and (whenever `truncated=true`) `row_cap_policy`. If the build exceeds the interactive row cap, offer to narrow filters or retry with `generate_anyway=true` only if the user agrees. When `oversized=true`, the complete result exceeds `editable_row_cap` and is download-only in Studio (up to the server safety ceiling reported by `truncation_row_limit`, normally 15,000 rows). If `explore_build_dataset` times out, do not rebuild — call `list_projects` first to check whether the project was created.
4. Handling downloads:
   - Non-truncated builds of **2,000 rows or fewer** (or any non-truncated build when `row_cap_policy.download_row_cap` is `null`) automatically include a 5-minute browser CSV link in `download` — present it without asking.
   - If `download.reason == "auto_download_link_failed"`, do not rebuild; call `explore_download_dataset(project_id, dataset_id)` to retry the user-facing link.
   - If `download.confirmation_required == true` (over the auto-download cap, truncated, or unknown size), show the preview and Studio link and ask before calling `explore_download_dataset`, unless the user's request already explicitly asked to download it.
   - **Never fetch CSV browser download links programmatically.** Use `explore_download_dataset` (`format="csv"` default; `"json"` only when explicitly requested) for a user-facing browser link; to read, analyze, or save the CSV yourself, call `download_dataset_csv(project_id, dataset_id)` instead.
5. To enrich the built dataset with researched columns, call `add_columns` on its `project_id` and `dataset_id`.

## Control actions

Via `send_message`, provide **exactly one** of `message` or `action`:

| Action | Effect |
|--------|--------|
| `cancel` | Stop an in-progress run |
| `approve_plan` | Resume a run paused at `awaiting_plan_approval` |
| `approve_schema` | Resume a run paused at `awaiting_schema_approval` |
| `reject_plan` | Request plan changes — pair with `feedback` describing what to change |
| `reject_schema` | Request schema changes — pair with `feedback` |

`feedback` is only accepted with `reject_plan` and `reject_schema`.

## Errors & download links

Most errors return a customer-safe message with a `Request ID` (share it if the user needs to contact Sleuth; never mention an internal team — say "Please contact Sleuth"). Certain coded errors return their own text or compact JSON:

| Signal | Meaning | What to do |
|--------|---------|------------|
| `onboarding_required` | Account hasn't finished setup | Call `get_onboarding_status` immediately and follow **New users and onboarding** |
| `Authorization failed for tool '…': insufficient permissions` / `RESEARCH_DOWNLOAD_REQUIRED` / `ACCESS_EXPIRED` | Feature or download not enabled, or access expired | Tell the user it isn't enabled (or access expired) and suggest support@sleuthinsights.com; don't retry |
| `CREDITS_EXHAUSTED` | Account is out of credits | Report the returned message and reset/access info; point to their workspace admin or support@sleuthinsights.com (never suggest buying) |
| `research_document_download_rate_limit_exceeded` / "Too many requests" (429) | Rate limit or org concurrency limit | Wait the returned retry delay (or briefly) and try again |
| "Authentication failed" (401) / "Not signed in to Sleuth" | Missing, bad, or expired session | Ask the user to reconnect Sleuth and sign in again |
| "The request conflicts with the current state" (409) | Usually a run already active on that project | Check `get_project` / `wait_for_update`; wait until terminal or gate — don't double-send or cancel |
| `SEED_UPLOAD_EXPIRED` / `ADD_COLUMNS_INVALID` / `RUN_FILE_NOT_READABLE` | Seed upload expired (>15 min), invalid column spec, or file exceeds `read_run_file` limits | Re-upload the spreadsheet for `SEED_UPLOAD_EXPIRED`; fix column inputs using returned `details`; fall back to `download_run_file` for `RUN_FILE_NOT_READABLE` |
| "Sleuth couldn't process this request" (400 / 422) | Invalid input, or `get_artifact_svg` called on a non-visual artifact | Fix inputs; for SVG errors, read the artifact with `get_artifact` (or check `list_run_files`) instead |
| "Sleuth did not respond in time" / "temporarily unreachable" | Transient timeout or network issue | Retry the poll or read; don't assume a run failed |
| "Sleuth couldn't complete this request" (5xx) | Server error | Retry once; if it persists, share the Request ID and say "Please contact Sleuth" |

When any tool returns a browser download URL, present it to the user as a link — never fetch browser download links programmatically (use `download_dataset_csv` for Explore CSVs and `read_run_file` for supported run files when you need the content yourself), and never claim you downloaded, inspected, or bundled the file unless your client actually fetched it. If your client environment cannot fetch a URL, describe that as a client-environment limitation, not a Sleuth storage failure.

## Tool map (quick)

| Goal | Tools |
|------|-------|
| Start / capabilities / health | `get_started`, `get_sleuth_capabilities`, `get_health` |
| Projects | `create_project`, `list_projects`, `get_project`, `update_project`, `delete_project` |
| Run research | `send_message`, `wait_for_update`, `get_messages` |
| Datasets & enrichment | `list_datasets`, `get_dataset`, `add_columns`, `wait_for_add_columns`, `list_dataset_versions`, `download_dataset_csv` |
| Spreadsheets in | `upload_seed_dataset`, `confirm_seed_dataset` |
| Artifacts, HTML canvas & pins | `list_artifacts`, `get_artifact`, `list_pinned_artifacts`, `unpin_artifact` (plus `list_run_files` / `read_run_file` / `download_run_file` for HTML canvas and run files; `get_artifact_svg` is legacy only) |
| Context files in | `upload_document`, `list_documents`, `get_document`, `delete_document`; `search_documents` (some accounts) |
| Bulk dump | `export_project` |
| Onboarding | `get_onboarding_status`, `submit_onboarding_access_request`, `accept_onboarding_policies`, `join_onboarding_workspace`, `create_onboarding_workspace`, `save_onboarding_role`, `save_onboarding_work_style`, `save_onboarding_use_cases`, `save_onboarding_usage_mode`, `complete_mcp_setup`, `send_onboarding_invites`, `complete_onboarding` |
| Guided workflows (some accounts) | 13 workflow and run-file tools — see **`sleuth-workflows`** |
| Research library (some accounts) | `search_research_documents`, `list_recent_research_documents`, `query_research_document`, `download_research_document` |
| Structured data (some accounts) | `search_companies`, `search_drugs`, `search_indications`, `get_drug_details`, `find_drug_related_items`, `find_company_related_assets`, `find_indication_related_items`, `get_clinical_trial_by_code`, `search_clinical_trials`, `get_clinical_trial_attributes`, `find_drugs_by_*` |
| Dataset builder (some accounts) | `explore_get_filters`, `explore_search_filter_values`, `explore_build_dataset`, `explore_download_dataset` |

## Don'ts

- Don't assume plan/schema gates will (or won't) surface — handle both.
- Don't approve, reject, revise, or answer a clarification without explicit user input.
- Don't select seed-dataset sheets automatically — show every sheet preview and wait for explicit picks.
- Don't put dependent columns in the same `add_columns` call, or claim columns landed after a `failed`/`cancelled` run.
- Don't call `export_project` first for large results, or load huge datasets with `include_csv=true`.
- Don't double-send `send_message` while a project is busy, or cancel an active run unless asked.
- Don't treat a single `wait_for_update` or `wait_for_add_columns` timeout as failure — chain calls.
- Don't accept policies, join/create workspaces, save onboarding answers, send invites, or complete onboarding without explicit confirmation.
- Don't call `explore_download_dataset` when `confirmation_required=true` (unless the user already asked for a download), or retry with `generate_anyway=true` without asking.
- Don't fetch browser download links programmatically (use `download_dataset_csv` for Explore CSVs and `read_run_file` for supported run files), don't invent URLs for `library` citations, and don't claim you downloaded/read a file when you only returned a link.
- Don't suggest upgrading or buying a plan, infer a user's role from tools, or mention internal teams.
