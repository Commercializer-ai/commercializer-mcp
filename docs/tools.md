# The tools

Every tool runs as you, in the workspace you approved, with full access and zero company-profile lock. **Reads** change nothing. **Writes** add something (a finding, a
tool answer, a run, a watch, a question to the agent). **Removes** stop or drop something. Each tool tells your assistant which it is,
so the assistant can ask you first.

## Your workspace

| Tool | Kind | What it does |
| --- | --- | --- |
| `search` | Read | Finds boards, kept findings, workflow runs, tool runs, and registry companies matching a query. |
| `fetch` | Read | One `search` result in full: a Canvas board (`bd_…`), a kept finding with its sources, a tool run (`tr_…`), a workflow run, or a registry company's footprint (a cited register read). |
| `list_boards` | Read | Optional Canvas Studio boards in your workspace. |
| `get_board` | Read | One Canvas Studio board with its description, parameters, and wired nodes. |

## The registers

Every answer starts with `[read dr_…]`, the id to cite and to keep a finding from.

| Tool | Kind | What it reads |
| --- | --- | --- |
| `resolve` | Read | What a name refers to: a company's canonical identity (with its family), a device, a condition, a drug, a reaction, a specialty, a place or a time. |
| `company_footprint` | Read | One company across authorisations, registrations, safety and trials. |
| `company_profile` | Read | A listed company's identity, three years of financials, recent filings and insider trades. |
| `device_trace` | Read | A device by brand, product code or K/DEN/PMA number, and its predicate chain. |
| `graph_compare` | Read | A company against up to four others: shared product codes, review panels, paid clinicians, trials. |
| `lookup` | Read | From one thing to another along the built links: a company's rivals, its product codes, the clinicians it pays, the trials it runs. |
| `trials_find` | Read | Registered trials by condition, intervention, sponsor, status, phase, dates and sites. |
| `recalls_find` | Read | FDA device recalls with their 510(k) and PMA numbers. |
| `document_search` | Read | Passages from authorised document collections. |
| `document_get` | Read | A citable passage in full. |
| `result_page` | Read | The rest of a long answer, from the cursor it gave (up to 5 pages per cursor; narrow filters for broader queries). |
| `list_registers` | Read | All 100 governed registers (covering 367 published datasets) your workspace plan admits, by name: US/EU/CH/JP/KR/CA/AU/CN/IL/ZA/SEA device registrations, EU MDR/IVDR & 21 CFR statutory clauses, recalls & MAUDE safety reports, epidemiology & disease burden (IHME/WHO/CDC), 51 medical taxonomies (EMDN/ICD/CPT/LOINC/SNOMED), Japanese/UK/French/German/US reimbursement & procedure volumes, drugs/trials/ChEMBL, patents, scientific literature & SEC filings; plus global hospitals, procurement notices, public tenders, clinicians and direct SQL queries on Pro and Pro Max. Asked by name, their input schemas. |
| `read_register` | Read | Runs one register from `list_registers` with its arguments (subject to your workspace's daily API/MCP register read budget). |
| `batch_read` | Read | Runs up to 5 (Free Sandbox), 15 (Pro / Pro Max), or 25 (Enterprise) governed register reads in parallel inside one call. |
| `export_register` | Read | Exports up to 250 rows (Free Sandbox), 1,000 rows (Pro), 5,000 rows (Pro Max), or 25,000 rows (Enterprise) as CSV, JSONL, or Parquet via a signed 15-minute link. |
| `changes_since` | Read | Pulls incremental statutory updates since an ISO date across 7 feeds (recalls, clearances, warning letters, safety notices, SEC filings, tenders, coverage policies). |
| `run_wsp` | Read | Runs one of 9 specialized medtech scoring models (MAUDE hazards, 510(k) predicate fit, patent FTO, tender pricing, KOL matching, corporate families). |

## What is kept

| Tool | Kind | What it does |
| --- | --- | --- |
| `recall_findings` | Read | Findings kept in workspace memory that bear on a query; a finding the registers have revised since is marked stale. |
| `keep_finding` | Write | Keeps one finding in one line, citing the `[read dr_…]` reads that show it; shown in workspace memory with your assistant's name. |
| `forget_finding` | Remove | Drops a kept finding that no longer holds, with the reason; the record of it stays. |

## Tools

One question answered in a minute or two, the same answer as the Tools page on commercializer.ai. Each answer starts with
`[read dr_…]`, cites its sources and names the workflows that go deeper.

| Tool | Kind | What it does |
| --- | --- | --- |
| `list_tools` | Read | All 44 standalone lookups with their inputs and follow-up workflows; `category` narrows it to one kind; optional `board` prefills from a Canvas board. |
| `run_tool` | Write | Runs one standalone with explicit `inputs` (or optional `board`) and waits up to 45 seconds for the answer. Same inputs answered today come back at no cost. |
| `get_tool_run` | Read | A tool answer that was still running: running, failed with why, or done with its rows and sources. |

### The 44 tools

| Kind | Tools |
| --- | --- |
| Identity and registers | Product code finder · Device name finder · Company devices, every register · Your lists |
| Market access | Predicate finder · Regulation search · MDR class · 510(k) change test · Launching everywhere · US pathway · Filing checklist by market |
| Obligations | Post-market duties |
| Evidence | Standards cited · Question map · Evidence for a claim · Trial search · CROs and trial sites · Endpoints in use |
| Safety | Adverse events · Recalls in a code · Hazards in a code |
| Patents | Claim elements · Nearest patents · FTO screen · Patent status check · Patent whitespace |
| Demand and payment | Medicare payment · Open tenders · Who wins tenders · Who distributes in my market |
| Accounts | IVF labs · Who does the procedure |
| Rivals | Claims rivals can make · Clinicians a company pays · Who sells in my code · Rivals before revenue · Rival financials · Who owns it |
| Funding | Who's investing in my space · Is this fund still investing · Money without equity · Who to meet on a trip |
| Voice and need | Patient voices |
| Watch | New filings near me |

## Workflows and watches

| Tool | Kind | What it does |
| --- | --- | --- |
| `list_workflows` | Read | Workflows runnable in this workspace, with deliverables, steps, input fields, and plan access — no company profile required. |
| `start_workflow` | Write | Starts one with explicit `intake` inputs (optional `board`); counts against your plan. |
| `get_workflow_run` | Read | A run's state, each step's headline, and the question when a step waits. |
| `get_workflow_step` | Read | One saved step in full, with its sources. |
| `answer_checkpoint` | Write | Answers a step's question with your choice; changing an answer runs only the steps it affects. |
| `note_workflow_run` | Write | A note the run reads at its next question. |
| `stop_workflow_step` | Remove | Ends the running step with what it has. |
| `list_watches` | Read | Active daily or weekly watches in the workspace. |
| `start_watch` | Write | Monitors a company, FDA product code, patent, CPC class, tender, trial, fund, or workflow daily or weekly. |
| `stop_watch` | Remove | Stops a watch. |

### The 36 workflows

| Pack | Workflows |
| --- | --- |
| Regulatory | Add a product · Competitor regulatory footprint · Technology landscape · Launch readiness · Change assessment · Holdings and duties · Signal watch · Evidence bar · Clinical tier · Submission checklist · Safety burden · Similar patents · Portfolio reconciliation |
| Evidence | Clinical evidence mapper · Trial map · Rival claims |
| Commercial | Patent whitespace · Business model · Market entry · Market case · Clinician and KOL map · Market whitespace · Provider targeting · Lab targeting · Accounts and whitespace · Tender and bid watch |
| Capital | Raise plan · Competitor financial watch · Acquisition and partner screen · Ownership watch |
| Innovation | Patient voice · Recorded work · Need finding · Need sizing · Value proposition |
| Programme | Company analysis |

## The agent

| Tool | Kind | What it does |
| --- | --- | --- |
| `ask_agent` | Write | Asks Commercializer's own agent; it reads, keeps what it finds and answers within a minute or two. |
| `get_agent_answer` | Read | The answer, once it is done. |

## Prompts to start from

- *What does Commercializer hold about our company?*
- *What clearances and recalls does our closest competitor hold, register by register?*
- *Which US pathway fits our device, and which predicates would we lean on?*
- *Which public tenders are open for our device in France and Germany, and who usually wins them?*
- *Compare our regulatory footprint with our two closest competitors and keep what matters.*
- *Which trials are recruiting for our indication in Europe, and who sponsors them?*
- *Run a market entry workflow for Germany and the UK on our lead product.*
- *Set a weekly signal watch on our product code.*
