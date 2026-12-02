# Security and data

## What a connected assistant can do

- It works **as you**, in the **one workspace** you approved when you signed in (or the one a key was made in), with
  your role there. It can do nothing you cannot.
- It can read all 100 governed registers covering 367 published datasets (subject to your plan tier), query the Direct REST Data API (`https://commercializer.ai/api/v1`), export CSV/JSONL/Parquet slices, search optional
  Canvas Studio boards, keep and forget workspace findings with their sources, run 44 lookups and 36 workflows, manage
  watches, run 9 medtech risk scoring models, and ask Commercializer's agent — with **zero company-profile lock** and
  **one full-access API key** (no per-tool permission checkboxes).
- It cannot see your other workspaces, change members, plans, billing or settings, or read another organisation's data.
- Workflow runs, research reads and register access count against your workspace's plan, as the app's own do:
  - Buyer, global hospital/clinic, clinician/provider, payment, procurement notice, tender and direct SQL query registers require **Pro** (`$99/seat/mo`) or **Pro Max** (`$199/seat/mo`).
  - MCP and Direct REST API (`/api/v1/*`) share one unified per-workspace rate limit and daily read budget:
    - **Free Sandbox (`$0`):** `25` API/MCP reads/day (`85` registers) · `30` req/min · `5`/batch · `25` unique companies/day · `250`-row exports
    - **Pro (`$99/seat/mo`):** `1,000` API/MCP reads/day (all `100` registers + SQL) · `30` req/min · `15`/batch · `500` unique companies/day · `1,000`-row exports · `$25/seat/mo` compute pool
    - **Pro Max (`$199/seat/mo`):** `3,000` API/MCP reads/day (all `100` registers + SQL) · `60` req/min burst (`2×`) · `15`/batch · `1,500` unique companies/day · `5,000`-row exports · `$100/seat/mo` compute pool (`4×` Pro)
    - **Enterprise (Custom):** `10,000+` API/MCP reads/day · `60+` req/min · `25`/batch · `25,000+`-row exports · custom pools & sovereign vaults
  - `result_page` pagination is capped at `5` pages per cursor.

## What is kept

- **Who connected what:** each connected assistant or key, who connected it, when, and when it was last used.
- **What it did:** every register read it made (kept so a finding can cite it), every finding it kept and every run it
  started, each marked with its name. These show on the **MCP** page and on the profiles.
- **Credentials:** only a hash of each token and key. An access token lasts an hour; a refresh token thirty days and is
  replaced each time it is used. An API key lasts until revoked, and opens the MCP server (`/mcp`) and Direct REST Data API (`/api/v1/*`) alone: the web app's account, org, billing, and admin routes refuse it (`403 mcp_only`).
- Commercializer does not receive your conversation with the assistant: only the tool calls it makes, with their
  arguments.

## Your controls

- **Disconnect** an assistant or **Revoke** a key on the **MCP** page; it stops at once. Owners and admins can cut off
  any assistant in the workspace; members their own.
- Leaving a workspace ends every assistant and key you connected to it.
- A viewer cannot connect an assistant or make a key.

## Sign-in

OAuth 2.1 with PKCE (S256). Assistants register themselves or identify themselves with a client metadata document; the
consent page names the assistant, where it is asking from, the workspace it will reach and what it will be able to do.
A sign-in can only return to an address the assistant registered (`https`, a loopback address, or an app scheme).

Full terms: [Privacy](https://commercializer.ai/privacy) · [Terms](https://commercializer.ai/terms). Questions:
hello@commercializer.ai.
