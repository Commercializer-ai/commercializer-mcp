# Troubleshooting

## Signing in

| What you see | Why | What to do |
| --- | --- | --- |
| commercializer.ai says **This assistant could not be identified** | the assistant's registration expired or never finished | remove the server in the assistant and add it again |
| **The assistant asked to return somewhere it did not register** | the redirect changed since it registered | remove and add again |
| **No workspace you can edit** | you are a viewer in every workspace | ask for a member role, or start a workspace from that page |
| the browser ends on a `localhost` page that does not load | the assistant runs on another machine (SSH, cloud) | copy the page's full address and paste it where the assistant asks; or use an [API key](api-keys.md) |
| the assistant keeps asking to sign in | its refresh token was used twice or expired after thirty days unused | sign in again; if it repeats, tell us |

## Connecting

| What you see | Why | What to do |
| --- | --- | --- |
| **401** / "needs authentication" | not signed in, the token expired, or the assistant was disconnected | sign in again; check the **MCP** page that it is still listed |
| **405** on `GET /mcp` | the server answers `POST` only (optional SSE progress streams on `POST` with `Accept: text/event-stream`) | nothing: clients fall back to `POST`. A stdio-only client uses `mcp-remote` ([other clients](other-clients.md)) |
| **429** / "Too many calls in a minute" | the per-connection rate limit | wait a minute |
| no tools, no error (Antigravity) | the entry uses `url` or `httpUrl` | use `serverUrl` |
| the server failed at start and never retried (Claude Code) | it was down or unauthenticated at start | `/mcp` → **Reconnect** |

## Using it

| What you see | Why | What to do |
| --- | --- | --- |
| `Unknown tool get_profile` or `list_profiles` | your client or plugin cached an older v1.x tool list — company profiles were removed | reconnect/refresh the `commercializer` server in your client, start a fresh chat, and update `commercializer-mcp` to `v2.0.0`. No new API key is needed. |
| "Pro plan required for this register" | hospital, clinician, payment, or tender register requested from Free Sandbox | upgrade to **Pro** (`$99/seat/mo`) or **Pro Max** (`$199/seat/mo`) on `commercializer.ai/billing` |
| "This month's agent use is used" | workspace reached its monthly AI compute pool | upgrade from Pro (`$25/seat/mo`) to **Pro Max** (`$100/seat/mo`, 4× compute & 3,000 MCP reads/day) on Billing |
| `keep_finding` is refused | the finding names no source, or a figure is not grounded in the cited reads | cite the `[read dr_…]` ids returned by the register reads |
| a figure has no `[read …]` id | the assistant answered from its own knowledge | ask it to read the registers and cite |

## Still stuck

Write to hello@commercializer.ai with the assistant you use, the time it happened and what it showed. The **MCP** page
of your workspace lists each assistant's last reads, which helps us find it.
