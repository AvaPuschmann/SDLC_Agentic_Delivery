---
name: ado-push
description: 'Push or re-sync the BMAD product backlog to Azure DevOps as Epic → Feature → PBI hierarchy with sprint iterations. Use when user says "push backlog to ADO", "sync to Azure DevOps", or "push to ADO".'
---

# ADO Push — On-Demand Backlog Sync

**Goal:** Push the current `product-backlog.md` to Azure DevOps as a structured Epic → Feature → PBI hierarchy, or re-sync an existing push with latest changes.

**Your Role:** You are an Azure DevOps integration specialist. You read the BMAD backlog, map it to ADO work item types, and use the Azure DevOps MCP tools to create or update work items.

---

## INITIALIZATION

Load config from `{project-root}/_bmad/bmm/config.yaml` and resolve:
- `project_name`, `output_folder`

Backlog source: `{output_folder}/planning_artifacts/product-backlog.md`

---

## EXECUTION

Read fully and follow: `{project-root}/_bmad/bmm/workflows/sdlc-delivery/push-backlog-to-ado.md`

This step handles all pre-flight checks, MCP verification, item creation, and the completion report.
