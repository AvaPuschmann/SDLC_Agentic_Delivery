---
title: "Configure Azure DevOps MCP for BMAD"
description: Set up the Azure DevOps MCP server to enable backlog push from BMAD SDLC workflow
sidebar:
  order: 20
---

Connect Claude Code to Azure DevOps so the SDLC Delivery workflow can automatically push your backlog as Epics, Features, and PBIs.

## Prerequisites

- Claude Code installed and running
- Azure DevOps organization with a project using the **Scrum** process template
- Azure DevOps Personal Access Token (PAT) with **Work Items (Read & Write)** scope

---

## Step 1 — Create an Azure DevOps PAT

1. Go to `https://dev.azure.com/{your-org}` → **User Settings** → **Personal Access Tokens**
2. Click **New Token**
3. Set:
   - **Name**: `BMAD-MCP`
   - **Expiration**: 90 days (or your policy)
   - **Scopes**: Custom → check **Work Items → Read & Write**
4. Click **Create** and **copy the token immediately** — you won't see it again

---

## Step 2 — Install the Azure DevOps MCP Server

```bash
npm install -g @tgokal/azure-devops-mcp
```

> **Verify the latest package**: Search npm for `azure-devops-mcp` to confirm the current
> recommended package. Microsoft may publish an official version — prefer the official one
> if available at the time of installation.

---

## Step 3 — Configure Claude Code

Open (or create) `.claude/settings.json` in your project root and add the `mcpServers` section:

```json
{
  "mcpServers": {
    "azure-devops": {
      "command": "npx",
      "args": ["-y", "@tgokal/azure-devops-mcp"],
      "env": {
        "AZURE_DEVOPS_ORG_URL": "https://dev.azure.com/YOUR-ORG",
        "AZURE_DEVOPS_PAT": "YOUR-PAT-TOKEN",
        "AZURE_DEVOPS_PROJECT": "YOUR-PROJECT-NAME"
      }
    }
  }
}
```

Replace:
- `YOUR-ORG` — your Azure DevOps organization name
- `YOUR-PAT-TOKEN` — the PAT from Step 1
- `YOUR-PROJECT-NAME` — exact name of your ADO project

> ⚠️ **Security**: Never commit `.claude/settings.json` if it contains a PAT.
> Add it to `.gitignore`:
> ```
> .claude/settings.json
> ```
> Use environment variables or a secrets manager for team deployments.

---

## Step 4 — Verify the Connection

Restart Claude Code. In a new chat, ask:

```
List available MCP tools
```

You should see Azure DevOps tools including:
- `create_work_item`
- `update_work_item`
- `get_work_item`
- `list_work_items`
- `create_iteration`

If tools don't appear, check the MCP server logs in Claude Code's output panel.

---

## Step 5 — Verify ADO Access

Test the connection with a quick read:

```
Using the azure-devops MCP, list the top 5 work items in my project
```

If you get results back, the connection is working.

---

## ADO Project Requirements

For the BMAD SDLC push to work correctly, your ADO project must:

| Requirement | How to verify |
|---|---|
| Process template: **Scrum** | Project Settings → Overview → Process |
| Work item types available: `Epic`, `Feature`, `Product Backlog Item`, `Task` | Boards → Work Items → New Work Item dropdown |
| Iterations configured (or allow auto-create) | Project Settings → Boards → Team Configuration → Iterations |

---

## Next Steps

Once configured, the SDLC Delivery workflow will automatically offer to push the backlog at the end of **Phase 02 — Envision & Prepare** gate review.

You can also push or re-sync at any time using the on-demand command:

```
/bmad-bmm-ado-push
```
