---
name: commercializer
description: How to work a Commercializer workspace through its tools — read 100 governed registers (367 datasets) before stating any figure, cite every read, export CSV/JSONL/Parquet, keep findings in workspace memory, run 44 lookups, 36 workflows, watches, and risk scoring models, and ask the agent. Use whenever the Commercializer tools are available and the person asks about any medical device or life-science company, regulatory path, safety record, clinical evidence, patents, reimbursement, epidemiology, taxonomies, buyers, tenders, competitors, or funding.
---

# Commercializer

The Commercializer server connects directly to the person's workspace on commercializer.ai with full access across all
100 governed statutory registers (367 published datasets), 44 standalone lookups, 36 multi-step workflows, shared workspace memory, watches,
optional Canvas Studio boards, 9 medtech scoring models, and the research agent — with **zero company-profile lock**.
Every tool runs as the person, so what you read, keep, and start lands cleanly in their workspace under your assistant or key label.

## Rules

1. **Read before you state a figure.** Every register answer starts with `[read dr_…]`; cite that id beside the figure.
   Where the registers hold no answer, say so. Never invent a record, a clearance, a tender, a price, or a date.
2. **Resolve names first.** `resolve` with `kind: company` turns a company name into its canonical UUID; pass that UUID
   to `company_footprint`, `graph_compare`, `lookup`, `recalls_find`, and `trials_find` instead of free text.
3. **Read every market the question names.** The direct tools cover companies, devices, trials, and US recalls;
   `list_registers` lists all 100 registers (EU EUDAMED, Swissdamed, MDR/IVDR/21 CFR clauses, Canada, Australia, China, Japan PMDA/NDB/DPC, Korea MFDS, epidemiology, 51 medical taxonomies, tenders, Medicare,
   hospitals, patents, SEC filings) and `read_register` runs any one. Use `batch_read` to run up to 5 (Sandbox), 15 (Pro/Pro Max), or 25 (Enterprise) reads in parallel.
4. **Look before you read again.** `search` finds boards, kept findings, workflow runs, tool runs, and registry companies;
   `fetch` reads one result in full.
5. **Keep what is worth knowing next time** with `keep_finding`: one line naming the `[read dr_…]` sources that prove it.
   A finding without a source is refused. `forget_finding` drops one that no longer holds, with the reason.
6. **Export & track changes directly.** `export_register` exports up to 250 rows (Free Sandbox), 1,000 rows (Pro), 5,000 rows (Pro Max), or 25,000 rows (Enterprise) as CSV, JSONL, or Parquet via a signed 15-minute link. `changes_since` pulls incremental updates across 7 streams.
7. **One question with a ready answer is a tool.** `list_tools` shows all 44 lookups; `run_tool` runs any standalone with
   explicit inputs (optional `board`) and waits up to 45 seconds (`get_tool_run` if still running).
8. **Deliverables are workflows; ongoing signals are watches.** Use `list_workflows` + `start_workflow` (explicit inputs,
   no company profile required) and `start_watch` for daily or weekly monitoring.
9. **Hand complex synthesis to the agent** with `ask_agent` (`get_agent_answer` if still running).
10. **Write for the person.** Name records in plain English ("510(k) decisions", "recalls", "registered trials"), never a
    raw dataset id or internal table name.

## Sample responses

`recalls_find` (`{"product_code": "DXY", "limit": 2}`):

```json
{
  "read": "dr_czimhe76rx4z9hb3",
  "ok": true,
  "data": {
    "matched": 75,
    "records": [
      {
        "recall_number": "Z-1495-2022",
        "firm": "St. Jude Medical, Cardiac Rhythm Management Division",
        "product": "Merlin PCS 3650 programmer Model 3330 software",
        "product_code": "DXY",
        "root_cause": "Software design",
        "status": "Open, Classified",
        "initiated": "2022-06-17",
        "pma_numbers": ["P880086", "P140033", "P030035"]
      }
    ]
  }
}
```

`export_register` (`{"register": "device_authorizations_find", "arguments": {"product_code": "DXY", "limit": 5}, "format": "csv"}`):

```json
{
  "ok": true,
  "export_id": "exp_2dywu7qyonckn4hx",
  "register": "device_authorizations_find",
  "format": "csv",
  "rows": 5,
  "bytes": 1220,
  "download_url": "https://commercializer.ai/api/mcp/exports/eyJpZCI6…",
  "expires_at": "2026-12-01T15:26:02.521Z",
  "read": "dr_xcaoesdipjpeor8e"
}
```

## Which tool for what

| Need | Tool |
| --- | --- |
| Workspace boards, findings, runs, and companies | `search`, then `fetch` |
| Optional Canvas Studio boards | `list_boards`, `get_board` |
| Name → canonical ID; code or term links | `resolve`, `lookup` |
| One company across clearances, registrations, safety, trials | `company_footprint` |
| Listed company financials, filings, insiders | `company_profile` |
| Device predicates and clearance chain | `device_trace` |
| Two to five companies side by side | `graph_compare` |
| Registered trials; FDA recalls | `trials_find`, `recalls_find` |
| All 100 statutory registers & schemas | `list_registers`, `read_register`, `batch_read` |
| CSV, JSONL, or Parquet export; incremental changes | `export_register`, `changes_since` |
| 9 medtech risk & scoring models | `run_wsp` |
| Authorized document passages & pagination | `document_search`, `document_get`, `result_page` |
| Shared workspace memory | `recall_findings`, `keep_finding`, `forget_finding` |
| 44 standalone instant lookups | `list_tools`, `run_tool`, `get_tool_run` |
| 34 multi-step workflows | `list_workflows`, `start_workflow`, `get_workflow_run`, `get_workflow_step`, `answer_checkpoint`, `note_workflow_run`, `stop_workflow_step` |
| Daily/weekly register watches | `list_watches`, `start_watch`, `stop_watch` |
| Commercializer research agent | `ask_agent`, `get_agent_answer` |

## A typical turn

```
resolve kind=company text="Medtronic"     → canonical UUID
company_footprint company=<uuid>          → [read dr_…] clearances, registrations, recalls, trials
recalls_find product_code="DXY" limit=5   → [read dr_…]
keep_finding text="…" sources=[dr_…]      one cited takeaway saved to workspace memory
```

Answer in plain language with every `[read dr_…]` cited.
