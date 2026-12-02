# Commercializer in Claude

Add Commercializer as a connector in Claude (claude.ai, the desktop app and the mobile apps) and Claude can read the
registers for your company, keep findings and run workflows.

## Before you start

- A Commercializer account ([commercializer.ai](https://commercializer.ai)) — Free Sandbox includes 25 daily MCP reads with no card required, and no company setup is needed.
- A Claude plan that can add custom connectors (Free allows one; Pro, Max, Team and Enterprise more). On Team and
  Enterprise an owner adds it for the organisation first; see [For a team](#for-a-team).

## Connect

1. In claude.ai or the desktop app, open **Customize** in the sidebar, then **Connectors**.
2. Press **+ Add** and choose **Add custom connector**.
3. **Name:** `Commercializer`. **MCP server URL:** `https://commercializer.ai/mcp`. **Continue**.
4. Claude detects Commercializer's sign-in (**Sign in now**, **Use Claude's published identity**); leave them, and
   press **Add**.
5. On the connector's page, press **Connect**.

## Sign in

Claude opens commercializer.ai. Sign in, choose the workspace it reaches and press **Allow Claude**. You are back in
Claude with Commercializer connected. Connectors you add on claude.ai appear in the desktop and mobile apps too.

## Check it works

In a new chat, ask:

> What does Commercializer hold about our company?

Claude calls `recalls_find` (or `resolve` + `company_footprint`) and answers with verifiable `[read dr_…]` citations.

## Use it

- Ask in plain words; Claude chooses the tools and asks before each one runs. On the connector's page under
  **Customize → Connectors**, set **Read-only tools** to **Always allow** to stop the questions for the 25 reads.
- In a **Project**, add the instruction *Use Commercializer for anything about our company, competitors or the
  registers; cite every read.* to make it the default.
- With **Research** on, Claude can run several register reads in one go and write a cited report.

## For a team

On Team and Enterprise, an owner adds the connector once for the organisation with the same URL; each member then
connects it from their own **Customize → Connectors** and signs in to Commercializer as themselves.

## Disconnect

In Claude: **Customize → Connectors → Commercializer → Disconnect** (or remove it from the **…** menu). In Commercializer: the **MCP** page,
**Disconnect** beside Claude.

## Troubleshooting

- **The tools do not show in a chat:** check Commercializer is on in the tools menu under the message box.
- **The sign-in page says the workspace cannot be connected:** you are a viewer in it; ask an owner or admin for a member
  role, or choose another workspace.
- More in [Troubleshooting](troubleshooting.md).
