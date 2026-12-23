# Sleuth Insights for Claude

Sleuth Insights is a research platform for biopharma and biotech teams. Use this
plugin to research drug pipelines, clinical trials, competitive landscapes,
licensing deals, and patents from Claude. It lets Claude run Sleuth research
for you: it checks what your account can do and how
many credits remain, creates research projects, sends your questions to
Sleuth's research engine, follows long-running runs through clarification and
approval steps, uploads spreadsheets as datasets, adds researched columns to
datasets, and reads back datasets, artifacts (tables, insights, and HTML canvas
visuals), and documents with sources.
Depending on your Sleuth plan, Claude can also run guided workflows (such as
partner searches, competitive benchmarks, and landscape maps), search Sleuth's
research library, look up structured data on companies, drugs, indications,
clinical trials, and deals, and build downloadable tables from that data.

The plugin has two parts:

- **The Sleuth connector**, a remote MCP server hosted by Sleuth Insights at
  mcp.sleuthapi.com. It gives Claude the Sleuth tools.
- **Two Sleuth skills** (`sleuth-mcp` and `sleuth-workflows`), which teach
  Claude how to use those tools well: how to word a research question, ask
  every required workflow question before configuring, wait for runs that take
  several minutes, stop and ask for your decision at approval gates and
  checkpoints, import only the spreadsheet sheets you choose, enrich datasets
  with researched columns, and read large datasets a page at a time.

## Requirements

You need a Sleuth account. If you're new to Sleuth, sign in when you connect
and Claude walks you through setup in the conversation: requesting access
(either in the conversation or on a Sleuth Studio form), accepting policies,
joining or creating a workspace, saving preferences, inviting teammates if you
wish, and finishing onboarding. Unless your organization already uses Sleuth,
Sleuth reviews access requests before research tools become available. After
joining or creating a workspace, Claude asks you to reconnect Sleuth so your
account permissions refresh. Sleuth Studio remains available as a fallback for
any setup step.

Some features depend on your Sleuth plan:

- **Guided workflows:** run structured multi-step analyses (such as partner
  searches, competitive benchmarks, and landscape maps), handle checkpoints in
  the conversation, and read, download, or pin the files a run produces.
- **Research library:** search news, scientific and clinical literature,
  regulatory documents, company filings, patents, broker research, and company
  presentations and transcripts with natural-language or Boolean queries and
  date ranges; list the newest documents; and query passages from a single
  broker research report.
- **Research library downloads:** links to Sleuth-hosted files and to
  publishers' pages. Broker research downloads need download access or a Team
  or Enterprise plan.
- **Structured data lookups:** companies, drugs, indications, clinical trials,
  deals, and how they relate.
- **Dataset builder:** build a table from Sleuth's structured drug or deal data
  by filters, save it to your Sleuth account, and download it as CSV (complete
  builds up to 2,000 rows — or any complete build on accounts without a download
  cap — include a CSV link right away).
- **Search inside uploaded files:** find passages in documents you've uploaded
  to a project.

Claude only sees the tools your account includes. Ask "What can Sleuth do?" to
see your credit balance and enabled capabilities. If a feature you need isn't
enabled for your account, contact support@sleuthinsights.com.

## Set up

**Claude (web, desktop, mobile) and Cowork.** Add the plugin from the
directory. Then open the plugin's **Connectors** tab, connect **sleuth**, and
sign in with your Sleuth account when the Sleuth sign-in page opens. On Team
and Enterprise plans, an Owner adds the connector for the organization first,
and each member then connects with their own Sleuth account.

**Claude Code.** A plugin you add on claude.ai also appears in Claude Code.
Run `/mcp`, select the **sleuth** server, and complete the browser sign-in.

You stay signed in as yourself: Claude sees only the projects your Sleuth
account can see, and runs follow your Sleuth approval settings.

## Try it

- "What can Sleuth do for my account, and how many credits do I have left?"
- "Use Sleuth to map the competitive landscape for HER2-directed antibody-drug
  conjugates that are approved or in Phase 3, with sponsor, stage, and the key
  trial for each."
- "Upload my asset-list spreadsheet to a new Sleuth project, let me pick which
  sheet to import, and add columns for each asset's latest trial phase and
  strategic fit."
- "Show five of my Sleuth projects and tell me where each one stands."
- "In my Sleuth project on GLP-1 obesity drugs, show the first 20 rows of the
  dataset and summarize which sponsors lead."
- "Run a Sleuth partner search workflow for a masked T-cell engager platform."
  (Needs guided workflows.)
- "Search Sleuth's research library for sell-side views on HER2-directed ADCs
  from 2026, and summarize them with the broker and date for each." (Needs
  research library access.)
- "Build a Sleuth dataset of PD-1 drugs in Phase 3 or later." (Needs the
  dataset builder.)

Research, workflow, and column-enrichment runs often take several minutes.
Claude checks progress for you and tells you when results are ready, or when
Sleuth needs an answer or an approval before continuing. Unless you tell Claude
otherwise, it shows you any proposed plan, schema, workflow summary, or
checkpoint and waits for your decision.

## What Claude can do with Sleuth

Most Sleuth tools only read data: checking what Sleuth can do, remaining
credits, and server health; listing and reading projects, messages, datasets,
dataset versions, artifacts, pinned artifacts, documents, and workflow runs;
waiting for a project, column-enrichment, dataset-builder, or workflow run to make progress;
exporting a project; checking onboarding status; and, if your plan includes
them, searching the research library, looking up structured data, listing,
reading, and downloading run files, and downloading a built dataset. Depending on your tool
permission settings, Claude can run these without asking each time.

These tools add data to your Sleuth account:

- Create a project, upload a context document, or upload a spreadsheet and
  confirm which sheets to import as datasets.
- Add researched columns to a dataset (consumes credits and creates a new
  dataset version).
- Build a structured-data dataset, upload a workflow context file, launch a
  guided workflow, or pin a workflow run file (if your plan includes them).

These tools change or delete existing data:

- Send a research message, answer a clarification, approve or reject a plan or
  schema, or cancel a project run.
- Rename or delete a project, delete a document, or unpin an artifact.
- Configure a guided workflow, resolve a workflow checkpoint, or cancel a
  workflow run (if your plan includes workflows).
- While you're setting up Sleuth: submit an access request, accept policies,
  join or create a workspace, save setup answers, send teammate invitations, or
  complete onboarding.

Claude asks for your confirmation before it uses tools that change or delete
existing data, before launching a workflow, and before importing spreadsheet
sheets.

## Data and privacy

The plugin itself runs no code on your computer. It has no hooks or scripts,
collects no telemetry, and doesn't read your files on its own. It contains only
the two Sleuth skills (instructions for Claude) and the address of the Sleuth
connector.

When you use the connector, Claude sends the following to Sleuth Insights,
Inc.:

- Your research questions, project names, and replies to clarification or
  approval requests.
- Spreadsheets you ask Claude to upload as seed datasets (CSV or XLSX, up to
  10 MB), the sheets you choose to import, and the column definitions you want
  Sleuth to research.
- Context documents you explicitly ask Claude to upload to a project (up to
  10 MB) or to a guided workflow (up to 25 MB).
- Your guided workflow answers, configuration parameters, and checkpoint
  decisions, if your plan includes workflows.
- Search terms, Boolean queries, date ranges, questions, and filters for the
  research library, structured data lookups, and the dataset builder, if your
  plan includes them.
- If you're new and set up your account in the conversation: your name,
  company, country, and company website or LinkedIn profile for an access
  request; your policy acceptance and workspace confirmation (including an
  optional website or correction); your job title, role description, work-style
  answers, main use cases, and where you plan to use Sleuth; and any teammate
  email addresses you explicitly confirm inviting. Claude confirms each step
  with you before sending it.
- Your sign-in token, so Sleuth can act as your account.

These go to two domains operated by Sleuth Insights, Inc.:

- mcp.sleuthapi.com, the Sleuth connector, which forwards each request to the
  Sleuth API.
- auth.sleuth.studio, the Sleuth sign-in service, used only when you connect.

Sleuth's research engine runs on Sleuth's own servers and draws on Sleuth's
biopharma knowledge base. Results come back to Claude through the same
connector. Some results include links that you open yourself:

- app.sleuth.studio: Sleuth Studio, to view projects, workflow runs, and built
  datasets, or to finish a step in Studio.
- public-api.sleuth.studio: CSV downloads of built datasets and downloads of
  workflow run files (links expire after five minutes).
- storage.googleapis.com (Google Cloud Storage): Sleuth-hosted research library
  files. Links expire after about an hour.
- Publishers' and companies' own sites, such as PubMed Central, DOI links,
  patent offices, or company investor-relations pages: research library
  documents that Sleuth doesn't host.

Nothing is fetched from these sites until you open a link. How Sleuth stores,
uses, and retains this data is covered by the [Sleuth Insights Privacy Policy](https://sleuthinsights.com/privacy-policy)
and the [Terms of Service](https://sleuthinsights.com/terms-of-service).

## Troubleshooting

- **The connector asks you to sign in again.** Sign-in sessions expire, and
  joining or creating a workspace during onboarding also requires reconnecting
  so your workspace permissions refresh. Reconnect from the plugin's
  **Connectors** tab, or run `/mcp` in Claude Code.
- **"This feature is unavailable or you don't have access" or "insufficient
  permissions".** Your Sleuth account may not have that feature enabled (such
  as guided workflows, the research library, broker research downloads, or the
  dataset builder), your access may have expired, or the project belongs to
  someone else. Contact support@sleuthinsights.com.
- **Claude asks you to finish setting up Sleuth.** Your account still has setup
  steps left. Follow Claude's prompts in the conversation, or open the Sleuth
  Studio link it gives you.
- **Your access request is pending.** Sleuth reviews new access requests from
  organizations that don't use Sleuth yet. You'll be able to use the research
  tools once it's approved.
- **Out of credits.** Ask Claude to check your remaining credits and reset date
  with `get_started`, or contact your Sleuth workspace administrator or
  support@sleuthinsights.com.
- **A research or workflow run seems stuck.** Long runs are normal, and Sleuth
  can't push notifications after Claude finishes replying. Send any message to
  ask Claude for an update, or open the Sleuth Studio link. If it's waiting at
  an approval gate or checkpoint, Sleuth needs your decision before continuing.
- **"The request conflicts with the current state."** A run is usually already
  in progress on that project. Wait for it to finish, or ask Claude to cancel
  it.
- **"Too many requests."** Download links are rate limited, and organizations
  have a cap on concurrent runs. Wait briefly and try again.
- **Need help with an error?** Many Sleuth error messages include a Request ID.
  Include it when emailing support@sleuthinsights.com.

## Support

- Connector setup guide: https://sleuthinsights.com/mcp-setup
- Help and FAQ: https://sleuthinsights.com/faq
- Email: support@sleuthinsights.com
- Security reports: security@sleuthinsights.com

## License

Copyright 2026 Sleuth Insights, Inc. Use of this plugin is governed by the
Sleuth Insights Terms of Service or your organization's agreement with Sleuth
Insights. See the LICENSE file for details.
