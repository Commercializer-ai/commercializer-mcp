<p align="center"><img src="assets/logo.png" width="96" height="96" alt="Commercializer"></p>

<h1 align="center">Commercializer</h1>

<p align="center">Commercial strategy for medical device and life-science companies, read from the governed registers.<br>
Bring it into the AI assistant you already use.</p>

<p align="center">
<a href="https://vscode.dev/redirect/mcp/install?name=commercializer&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fcommercializer.ai%2Fmcp%22%7D"><img alt="Add to VS Code" src="https://img.shields.io/badge/Add_to-VS_Code-FF5B14?style=for-the-badge&logo=visualstudiocode&logoColor=white"></a>
<a href="https://cursor.com/en/install-mcp?name=commercializer&config=eyJ1cmwiOiJodHRwczovL2NvbW1lcmNpYWxpemVyLmFpL21jcCJ9"><img alt="Add to Cursor" src="https://img.shields.io/badge/Add_to-Cursor-FF5B14?style=for-the-badge&logo=cursor&logoColor=white"></a>
<a href="docs/claude-ai.md"><img alt="Add to Claude" src="https://img.shields.io/badge/Add_to-Claude-FF5B14?style=for-the-badge&logo=claude&logoColor=white"></a>
<a href="docs/chatgpt.md"><img alt="Add to ChatGPT" src="https://img.shields.io/badge/Add_to-ChatGPT-FF5B14?style=for-the-badge&logo=openai&logoColor=white"></a>
</p>

Connected, your assistant works directly with [Commercializer](https://commercializer.ai) with **zero company-profile lock** and **one full-access API key** (or browser sign-in). It reads 100 governed registers covering 367 published datasets (FDA clearances and approvals, EU and global registrations, MDR/IVDR/21 CFR clauses, recalls and adverse event reports, epidemiology, 51 medical taxonomies, registered trials, patents, Medicare and global reimbursement, hospitals, clinicians, public tenders, and SEC filings), cites every record it uses, exports CSV/JSONL/Parquet slices, keeps findings in shared workspace memory, sets daily or weekly watches, and runs 36 structured workflows.

Everything it does happens as you, in the workspace you choose, and is listed on the **MCP** page of your workspace under
its name, where you can disconnect it at any time.

- **The MCP server:** `https://commercializer.ai/mcp` (Streamable HTTP; sign in with OAuth 2.1, or use an API key).
- **Direct REST Data API:** `https://commercializer.ai/api/v1` (OpenAPI 3.1 at [`https://commercializer.ai/api/v1/openapi.json`](https://commercializer.ai/api/v1/openapi.json), sharing the exact same `czk_…` Bearer key and daily quota).
- **This repository:** [`github.com/Commercializer-ai/commercializer-mcp`](https://github.com/Commercializer-ai/commercializer-mcp), the plugin and a guide for every assistant.
- **The page:** [commercializer.ai/product/assistant](https://commercializer.ai/product/assistant).
- **Let the assistant set itself up:** give it [`https://commercializer.ai/mcp/llms.txt`](https://commercializer.ai/mcp/llms.txt). It says how to connect from
  each client, how to sign in, how to work the workspace and every tool.

## Connect your assistant

| Assistant | Fastest way | Full guide |
| --- | --- | --- |
| **ChatGPT** | Settings → Apps & Connectors → Create connector, URL `https://commercializer.ai/mcp`, OAuth | [ChatGPT](docs/chatgpt.md) |
| **Claude** (claude.ai, desktop, mobile) | Customize → Connectors → Add → Add custom connector | [Claude](docs/claude-ai.md) |
| **Claude Code** | `/plugin marketplace add Commercializer-ai/commercializer-mcp` | [Claude Code](docs/claude-code.md) |
| **GitHub Copilot** (VS Code, Copilot CLI, JetBrains, Visual Studio) | [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=commercializer&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fcommercializer.ai%2Fmcp%22%7D) or `copilot plugin marketplace add Commercializer-ai/commercializer-mcp` | [GitHub Copilot](docs/github-copilot.md) |
| **Copilot coding agent** (on github.com) | Repository settings → Copilot → MCP servers, with an API key | [Copilot coding agent](docs/copilot-coding-agent.md) |
| **Microsoft Copilot Studio** (agents for Microsoft 365 Copilot and Teams) | Tools → Add a tool → Model Context Protocol, OAuth dynamic discovery | [Copilot Studio](docs/microsoft-copilot-studio.md) |
| **Cursor** (editor and CLI) | [Add to Cursor](https://cursor.com/en/install-mcp?name=commercializer&config=eyJ1cmwiOiJodHRwczovL2NvbW1lcmNpYWxpemVyLmFpL21jcCJ9), or `cursor-agent mcp login commercializer` | [Cursor](docs/cursor.md) |
| **Codex** (CLI, IDE, app) | `codex mcp add commercializer --url https://commercializer.ai/mcp` | [Codex](docs/codex.md) |
| **Antigravity** (and Gemini CLI) | `serverUrl` in `mcp_config.json` | [Antigravity](docs/antigravity.md) |
| **Devin Desktop, Windsurf, Kiro, Zed, Goose and others** | the server URL, or `mcp-remote` for a stdio-only client | [Other clients](docs/other-clients.md) |
| **A script or your own code** | an API key as `Authorization: Bearer` | [API keys](docs/api-keys.md) |
| **Any assistant, on its own** | give it `https://commercializer.ai/mcp/llms.txt` | [For assistants](docs/agents.md) |

Signed in to Commercializer, the **MCP** page of your workspace walks the same steps for the assistant you pick and makes
an API key when you need one.

## The plugin

This repository is also a plugin: the server, a skill that teaches the assistant how to work the workspace (read before
stating a figure, cite every read, keep findings, use the tools, run workflows), and five skills you can call by name.

| Skill | What it does |
| --- | --- |
| `ask` | Hands a question to Commercializer's agent; the answer comes back with every record cited. |
| `tool` | Answers one question with a tool, every row with its sources. |
| `run` | Starts any of 36 workflows with explicit inputs and follows checkpoints with you. |
| `workspace` | Lists optional Canvas boards, kept workspace findings, active watches, and available workflows. |
| `setup` | Connects and checks it works. |

It follows the open [Agent Plugins](https://agent-plugins.org) format (`plugin.json`, `mcp.json`, `skills/`) that
ChatGPT, Codex, GitHub Copilot, VS Code and Cursor read, and carries a Claude Code manifest (`.claude-plugin/`) beside it.

```
Claude Code      /plugin marketplace add Commercializer-ai/commercializer-mcp
                 /plugin install commercializer@commercializer
Copilot CLI      copilot plugin marketplace add Commercializer-ai/commercializer-mcp
                 copilot plugin install commercializer@commercializer
VS Code          Command Palette → Chat: Install Plugin From Source → https://github.com/Commercializer-ai/commercializer-mcp
Codex            codex plugin marketplace add Commercializer-ai/commercializer-mcp
                 codex plugin add commercializer@commercializer
Cursor           Cursor Settings → Plugins → https://github.com/Commercializer-ai/commercializer-mcp
```

It is also listed in the [MCP Registry](https://registry.modelcontextprotocol.io) as `ai.commercializer/commercializer`.

## What it can do

[Every tool](docs/tools.md), with what it reads or changes. In short:

- **Read 100 registers (367 datasets), batch, export & score:** `resolve`, `company_footprint`, `company_profile`, `device_trace`,
  `graph_compare`, `lookup`, `trials_find`, `recalls_find`, `document_search`, `document_get`, `list_registers`,
  `read_register`, `batch_read`, `export_register` (CSV/JSONL/Parquet), `changes_since` (7 streams), and `run_wsp` (9 medtech risk models).
  Every answer starts with a `[read dr_…]` citation ID.
- **Workspace boards & shared memory:** `search`, `fetch`, `list_boards`, `get_board`, `recall_findings`, `keep_finding`,
  `forget_finding` — zero company-profile lock.
- **Answer one question with a lookup:** `list_tools`, `run_tool`, `get_tool_run`; 44 tools, from a US pathway and an FTO
  screen to open tenders, a trial landscape and active investors.
- **Run workflows and watches:** `list_workflows`, `start_workflow`, `get_workflow_run`, `answer_checkpoint`,
  `list_watches`, `start_watch`, `stop_watch`; 36 workflows across regulatory, commercial, evidence, innovation, capital and programme work.
- **Ask the agent:** `ask_agent`, `get_agent_answer`.

Try:

- *What clearances and recalls does our closest competitor hold, register by register?*
- *Which US pathway fits our device, and which predicates would we lean on?*
- *Run a market entry workflow for Germany and the UK on our lead product.*

## Privacy and control

- It works as you, in the one workspace you approved, and can do only what you can do there.
- Every read, finding and run it makes is marked with its name on the MCP page (`/assistants`) and in workspace memory.
- Disconnect an assistant or revoke a key on the MCP page; it stops at once.
- Workflow runs and research count against your workspace's plan, as the app's own do.

More in [Security and data](docs/security.md). Problems: [Troubleshooting](docs/troubleshooting.md).

## Support

[commercializer.ai/contact](https://commercializer.ai/contact) · hello@commercializer.ai ·
[Privacy](https://commercializer.ai/privacy) · [Terms](https://commercializer.ai/terms)
