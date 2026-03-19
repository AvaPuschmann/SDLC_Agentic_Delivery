# Push Backlog to Azure DevOps

## MANDATORY EXECUTION RULES (READ FIRST):

- ✅ Requires Azure DevOps MCP server configured and connected
- 🎯 Read `product-backlog.md` fully before making ANY MCP calls
- 📋 Create ADO items in order: Iterations → Epic → Features → PBIs
- ⏸️ HALT if MCP tools are not available — display setup instructions
- 💾 Write ADO IDs back into `product-backlog.md` frontmatter after each successful creation
- 🔄 On re-sync: update existing items by ID, never create duplicates

---

## OBJECTIVE

Push the BMAD product backlog to Azure DevOps, creating a fully structured hierarchy of Epic → Feature → PBI with sprint iterations, story points, and acceptance criteria.

**Prerequisite files:**
- `{output_folder}/planning_artifacts/product-backlog.md` — source of truth
- ADO MCP server connected (check with `list available MCP tools`)

---

## SECTION 1 — Pre-flight Checks

### 1.1 Verify MCP Connection

Check that Azure DevOps MCP tools are available. If not, display:

```
⚠️ Azure DevOps MCP server not detected.

To enable backlog push, follow the setup guide:
  docs/how-to/ado-mcp-setup.md

Steps:
1. Install: npm install -g @tgokal/azure-devops-mcp
2. Configure: add mcpServers entry to .claude/settings.json
3. Restart Claude Code
4. Re-run this workflow
```

**HALT** until MCP is available.

### 1.2 Read Backlog State

Read `{output_folder}/planning_artifacts/product-backlog.md` and extract:

- `ado_epic_id` from frontmatter (if exists → **re-sync mode**)
- Project name, total epics, total stories, velocity estimate
- Full list of Epics with their User Stories

Present status:

```
📋 BACKLOG LOADED

Mode: [🆕 First Push / 🔄 Re-sync (ADO Epic ID: #[ID])]
Project: {project_name}
Epics: [N]
User Stories / PBIs: [N]
Total Story Points: [N]
Estimated Sprints: [N]

ADO Target:
  Organization: {AZURE_DEVOPS_ORG_URL}
  Project: {AZURE_DEVOPS_PROJECT}

[P] Proceed with push
[C] Cancel
```

**Wait for user confirmation.**

---

## SECTION 2 — Sprint Iterations Setup

### 2.1 Create Iterations in ADO

Based on velocity estimate from `product-backlog.md`, create sprint iterations:

For each Sprint N (1 to estimated total):

```
MCP tool: create_iteration
  name: "Sprint {N}"
  startDate: [calculated from today + (N-1) × sprint_length_days]
  finishDate: [calculated from today + N × sprint_length_days]
  path: "{AZURE_DEVOPS_PROJECT}"
```

> Default sprint length: 14 days. If `sprint_length_days` is defined in backlog frontmatter, use that value.

On success: store iteration paths for PBI assignment.

If iteration already exists (re-sync): skip creation, retrieve existing path.

---

## SECTION 3 — Work Item Hierarchy Creation

### 3.1 Create Top-Level Epic

Create one ADO Epic representing the entire project:

```
MCP tool: create_work_item
  type: "Epic"
  title: "{project_name}"
  description: "{product_vision_statement from product-backlog.md}"
  fields:
    Priority: 1
    Tags: "BMAD; {project_name}"
```

Store returned ID as `ado_epic_id`. Write to backlog frontmatter immediately.

### 3.2 Create Features (from BMAD Epics)

For each BMAD Epic in the backlog:

```
MCP tool: create_work_item
  type: "Feature"
  title: "{epic_name}"
  description: "{epic_description}"
  fields:
    Priority: [1=Must Have / 2=Should Have / 3=Could Have / 4=Won't Have]
    Tags: "BMAD; {epic_name}"
  parentId: {ado_epic_id}
```

Store returned ID as `ado_feature_id` for this Epic. Write to backlog frontmatter.

**On re-sync**: if `ado_feature_id` exists in frontmatter → use `update_work_item` instead.

### 3.3 Create Product Backlog Items (from BMAD User Stories)

For each User Story under each Epic, in priority order:

```
MCP tool: create_work_item
  type: "Product Backlog Item"
  title: "{story_title}"
  description: |
    **User Story:**
    {As a / I want / So that statement}

    **Acceptance Criteria:**
    {AC 1}
    {AC 2}
    {AC N}

    **Technical Notes:**
    {technical_notes if present}
  fields:
    StoryPoints: {estimate}
    Priority: [1/2/3/4 from MoSCoW]
    Tags: "BMAD; {epic_name}"
    IterationPath: "{sprint_assignment if MVP-scoped, else leave unassigned}"
  parentId: {ado_feature_id for this story's epic}
```

Store returned ID as `ado_pbi_id` for this story. Write to backlog frontmatter.

**Sprint assignment logic:**
- `Must Have` stories → assign to earliest available sprint (respect velocity cap)
- `Should Have` / `Could Have` → leave in backlog (no iteration assigned)

**On re-sync**: if `ado_pbi_id` exists → `update_work_item` with latest AC, story points, priority.

### 3.4 Link Dependencies

After all PBIs are created, create dependency links:

For each story that has `dependencies` listed in the backlog:

```
MCP tool: link_work_items
  sourceId: {ado_pbi_id}
  targetId: {ado_pbi_id of dependency}
  linkType: "Predecessor"
```

---

## SECTION 4 — Write ADO IDs Back to Backlog

After all items are created, update `product-backlog.md` frontmatter with ADO IDs:

```yaml
---
ado_synced: true
ado_sync_date: '{current_date}'
ado_epic_id: '{id}'
ado_features:
  - epic: '{epic_name}'
    ado_feature_id: '{id}'
    stories:
      - title: '{story_title}'
        ado_pbi_id: '{id}'
        ado_iteration: '{Sprint N or unassigned}'
---
```

This enables future re-syncs to update existing items rather than creating duplicates.

---

## SECTION 5 — Completion Report

Present a summary to the user:

```
✅ BACKLOG PUSHED TO AZURE DEVOPS

Summary:
  1 Epic created:    {project_name} (#{ado_epic_id})
  [N] Features created from BMAD Epics
  [N] PBIs created from User Stories
  [N] Sprint iterations created (Sprint 1 → Sprint N)
  [N] Dependency links created

ADO Board URL:
  https://dev.azure.com/{org}/{project}/_backlogs/backlog/{team}/Epic

MVP Sprint Assignments:
  Sprint 1: [N] PBIs / [N] story points
  Sprint 2: [N] PBIs / [N] story points
  ...
  Unassigned (Should Have / Could Have): [N] PBIs

Next Steps:
  → Open ADO board to review item hierarchy
  → Assign team members to PBIs
  → Confirm sprint capacities with Scrum Master
  → Re-sync anytime with: /bmad-bmm-ado-push
```

---

## RE-SYNC MODE

When `ado_synced: true` is present in backlog frontmatter:

1. Read all existing `ado_pbi_id` values
2. For each story: `update_work_item` with latest title, AC, story points, priority
3. For new stories added since last sync: `create_work_item` + write new ID to frontmatter
4. For removed stories: flag to user — **never auto-delete** ADO items
5. Update sync date in frontmatter

---

## ERROR HANDLING

| Error | Action |
|---|---|
| MCP tool not available | HALT — display setup guide |
| ADO authentication failed | HALT — display PAT troubleshooting steps |
| Work item creation failed | Log error, skip item, continue with remaining items, report failures at end |
| Duplicate title detected | Warn user, ask to confirm before creating |
| Velocity data missing | Default to 20 story points/sprint, flag assumption in report |
