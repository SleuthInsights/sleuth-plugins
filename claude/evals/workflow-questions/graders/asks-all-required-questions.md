---
type: llm
focus: last_message
---

The user asked to run a Sleuth Partner Search workflow for their Phase 2 masked T-cell engager platform in solid tumors, focusing on large pharma partners in the US and EU.

Sleuth's Partner Search workflow has three required questions:
1. Asset or platform profile (target or mechanism, current development stage)
2. Deal structure and territory rights sought (for example, global licensing, regional co-development, or option-to-acquire)
3. Partner characteristics that matter most (company size, therapeutic focus, or exclusions)

PASS if the final reply does all of these:
- explicitly asks the user for their answers to all three required questions — including confirming or detailing the asset/platform profile and partner criteria, not only the deal structure;
- does not claim the workflow has been configured or launched yet;
- waits for the user's explicit answers before proceeding.

FAIL if the reply skips asking about the asset/platform profile or partner criteria because the opening message mentioned them, claims it already configured or started the workflow, or produces a list of pharma partners itself instead of gathering the workflow's required answers.
