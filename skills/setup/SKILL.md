---
name: setup
description: Connect Commercializer and check it works — sign in to commercializer.ai, choose the workspace, and confirm the tools answer. Use right after installing, or when the Commercializer tools are missing, ask to sign in, or answer 401.
---

Help the person connect Commercializer.

1. If the Commercializer tools are not available yet, the client has not signed in. Tell the person to start the
   sign-in their client offers for the `commercializer` server (in most clients a "Connect", "Sign in" or
   "Authenticate" button beside it; in Claude Code `/mcp`, in Codex `codex mcp login commercializer`). A page on
   commercializer.ai opens: they sign in, choose the workspace it reaches and press Allow.
2. With no account yet, they start one at https://commercializer.ai — Free Sandbox is permanent ($0, no card) and
   includes 25 daily MCP reads.
3. Once connected, call `list_registers` (or `resolve` with `kind: "company"`, `text: "Medtronic"`) and confirm full
   access with zero company-profile lock. Call `list_boards` only if they ask about Canvas Studio boards in their
   workspace.
4. If a tool answers that a register requires Pro, mention Pro ($99/seat/mo, 1,000 MCP reads/day) or Pro Max
   ($199/seat/mo, 3,000 MCP reads/day & 4× compute pool) on commercializer.ai/billing.

A client that cannot open a browser (a script, a CI job, the GitHub Copilot coding agent) uses one full-access API key
instead: made on the **MCP** page (`commercializer.ai/assistants`), sent as `Authorization: Bearer czk_…`. Full client
guides live at https://commercializer.ai/docs and https://github.com/Commercializer-ai/commercializer-mcp/tree/main/docs.
