# API keys

An API key lets a script, a CI job, the Copilot coding agent or any client that cannot open a browser use Commercializer
as you, in one workspace. It works on both the MCP server (`https://commercializer.ai/mcp`) and the Direct REST Data API (`https://commercializer.ai/api/v1`), sharing the same workspace daily read quota.

## Make a key

1. Open [commercializer.ai/assistants](https://commercializer.ai/assistants) (the **MCP** page of your workspace).
2. Enter an optional label (for example `Cursor`, `CI`, or `Laptop`) and press **Create API key**.
3. Copy it. It starts `czk_`, grants **full access** to all 39 MCP tools and all 8 Direct REST Data API endpoints (OpenAPI 3.1 at `https://commercializer.ai/api/v1/openapi.json`) with zero permission checkboxes and zero company-profile lock, and is **shown once**; only its last four characters are kept.

A key signs as the person who made it, in the workspace it was made in, with full workspace access. A viewer cannot make
one.

## Use it on the Direct REST Data API (`v1`)

Send the same `Authorization: Bearer $COMMERCIALIZER_KEY` header to `https://commercializer.ai/api/v1/*`:

```sh
# List all 100 curated registers admitted by your plan
curl https://commercializer.ai/api/v1/registers \
  -H "Authorization: Bearer $COMMERCIALIZER_KEY"

# Query any governed register directly (with [read dr_...] receipt)
curl -X POST https://commercializer.ai/api/v1/registers/global_device_registers_find \
  -H "Authorization: Bearer $COMMERCIALIZER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"register":"ch_swissdamed","limit":5}'
```

Available endpoints (documented at `https://commercializer.ai/api/v1/openapi.json`): `GET /api/v1/registers`, `POST /api/v1/registers/:name`, `POST /api/v1/registers/batch` (5 Sandbox / 15 Pro & Pro Max / 25 Enterprise), `POST /api/v1/query` (governed SQL, Pro+), `POST /api/v1/exports` (CSV/JSONL signed link), `GET /api/v1/changes`, and `POST /api/v1/wsp/:model`.

## Use it on the MCP server

Send it as a bearer token on every request:

```sh
curl https://commercializer.ai/mcp \
  -H "Authorization: Bearer $COMMERCIALIZER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

A tool call:

```sh
curl https://commercializer.ai/mcp \
  -H "Authorization: Bearer $COMMERCIALIZER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"recalls_find","arguments":{"initiated_from":"2026-01-01"}}}'
```

With the official MCP SDKs. In TypeScript, after `npm i @modelcontextprotocol/sdk`:

```ts
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

const client = new Client({ name: 'my-script', version: '1.0.0' });
await client.connect(new StreamableHTTPClientTransport(new URL('https://commercializer.ai/mcp'), {
  requestInit: { headers: { Authorization: `Bearer ${process.env.COMMERCIALIZER_KEY}` } },
}));
const regs = await client.callTool({ name: 'list_registers', arguments: {} });
```

In Python, after `pip install mcp`:

```python
import asyncio, os
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def main():
    headers = {"Authorization": f"Bearer {os.environ['COMMERCIALIZER_KEY']}"}
    async with streamablehttp_client("https://commercializer.ai/mcp", headers=headers) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            print(await session.call_tool("list_registers", {}))

asyncio.run(main())
```

## In each client

| Client | Where the key goes |
| --- | --- |
| Claude Code | `claude mcp add --transport http commercializer https://commercializer.ai/mcp --header "Authorization: Bearer …"` |
| VS Code / Copilot | `headers` in `mcp.json`, from a `promptString` input ([guide](github-copilot.md#with-an-api-key-instead)) |
| Copilot coding agent | a `COPILOT_MCP_` secret ([guide](copilot-coding-agent.md)) |
| Cursor | `headers` in `mcp.json` with `${env:…}` |
| Codex | `bearer_token_env_var` in `config.toml` |
| Antigravity | `headers` beside `serverUrl` |
| Copilot Studio | Authentication: API key, header `Authorization`, value `Bearer …` |

## Keep it safe

- Treat it as a password: keep it in a secret store or an environment variable, never in a repository.
- One key per place, so revoking one does not stop the others.
- Its reads, findings and runs are marked with its name on the **MCP** page; check what it did there.
- **Revoke** it on the **MCP** page; it stops at once. A key also stops if its maker leaves the workspace.
