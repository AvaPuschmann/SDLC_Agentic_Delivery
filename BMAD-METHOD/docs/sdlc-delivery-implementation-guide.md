# SDLC Delivery Workflow — Implementation Guide
## Hands-On Lab: From Zero to First Sprint in 4 Steps

**Version:** 1.0
**Audience:** Delivery Leads, Technical Leads, Scrum Masters, BMAD Champions
**Prerequisite knowledge:** Basic familiarity with BMAD and an AI coding assistant (Claude, Cursor, etc.)

---

## What You Will Build

By the end of this lab, you will have:

- ✅ A configured BMAD project with the SDLC Delivery workflow installed
- ✅ A new **Product Owner agent** (Alex 🎯) added to your team
- ✅ A sample project run through **Phase 01 — Inception**, producing a Project Brief, Product Vision, and UX Specs
- ✅ Understanding of how to advance through Phases 02, 03, and the pattern for Phase 04

**Total estimated time:** 90–120 minutes for a real project, 30 minutes for the sandbox walkthrough

---

## Architecture Overview

```
Your BMAD Project (_bmad/)
│
├── core/
│   └── config.yaml                    ← Project settings
│
└── bmm/
    ├── agents/
    │   ├── analyst.md                 ← Mary 📊
    │   ├── ux-designer.md             ← Sally 🎨
    │   ├── pm.md                      ← John 📋
    │   ├── architect.md               ← Winston 🏗️
    │   ├── product-owner.md           ← Alex 🎯 (NEW)
    │   ├── dev.md                     ← Amelia 💻
    │   ├── sm.md                      ← Bob 🏃
    │   └── qa.md                      ← Quinn 🧪
    │
    └── workflows/
        └── sdlc-delivery/
            ├── workflow.md            ← Orchestrator (entry point)
            └── phases/
                ├── phase-01-inception.md
                ├── phase-02-envision.md
                ├── phase-03-construct.md
                └── phase-04-release.md   (container)
```

---

## STEP 1 — Install the Workflow Files

### 1.1 Copy Source Files to Your Project

From the BMAD source (`src/bmm/`), copy the following into your project's `_bmad/bmm/` folder:

**New Agent:**
```
src/bmm/agents/product-owner.agent.yaml
  → _bmad/bmm/agents/product-owner.md
```

> **Note:** BMAD agents are installed as `.md` files in the `_bmad` folder, even if the source is `.yaml`. The install tooling handles conversion. If installing manually, copy the content into a `.md` file.

**New Workflow:**
```
src/bmm/workflows/sdlc-delivery/workflow.md
  → _bmad/bmm/workflows/sdlc-delivery/workflow.md

src/bmm/workflows/sdlc-delivery/phases/phase-01-inception.md
  → _bmad/bmm/workflows/sdlc-delivery/phases/phase-01-inception.md

src/bmm/workflows/sdlc-delivery/phases/phase-02-envision.md
  → _bmad/bmm/workflows/sdlc-delivery/phases/phase-02-envision.md

src/bmm/workflows/sdlc-delivery/phases/phase-03-construct.md
  → _bmad/bmm/workflows/sdlc-delivery/phases/phase-03-construct.md

src/bmm/workflows/sdlc-delivery/phases/phase-04-release.md
  → _bmad/bmm/workflows/sdlc-delivery/phases/phase-04-release.md
```

### 1.2 Verify the Installation

Open your project folder and confirm this structure exists:

```
_bmad/bmm/agents/product-owner.md          ✅
_bmad/bmm/workflows/sdlc-delivery/
  workflow.md                               ✅
  phases/
    phase-01-inception.md                   ✅
    phase-02-envision.md                    ✅
    phase-03-construct.md                   ✅
    phase-04-release.md                     ✅
```

**Checkpoint:** If any file is missing, the workflow will fail when it tries to load a phase. Check paths carefully — BMAD is path-sensitive.

---

## STEP 2 — Register the New Agent

### 2.1 Update the Agent Manifest

The agent manifest (`_bmad/_config/agent-manifest.csv`) tells BMAD which agents are available. Add the Product Owner entry.

Open `_bmad/_config/agent-manifest.csv` and add this line:

```csv
"product-owner","Steve","Product Owner","🎯","Value Optimizer, Product Backlog Management, User Story Creation, Acceptance Criteria, Sprint Reviews, Voice of the Customer, Stakeholder Representative, Value Delivery","Product Owner + Value Delivery Steward + Backlog Authority","Seasoned Product Owner with 10+ years bridging business vision and development execution. Expert in backlog management, user story crafting, and sprint-by-sprint value delivery. Former BA turned PO — understands both the business WHY and the technical HOW. Acts as the single voice of the customer to the development team.","Decisive and outcome-focused. Speaks in terms of value, acceptance criteria, and priorities. Cuts ambiguity at the root — every story has a clear done before it enters a sprint. Diplomatic with stakeholders, direct with the dev team.","- The backlog is a living contract between the business and the team — keep it refined, ordered, and ready - Acceptance criteria are non-negotiable: no AC, no story in sprint - Say NO generously to protect team focus and product coherence - Value delivered to users is the only real measure of progress","bmm","_bmad/bmm/agents/product-owner.md"
```

### 2.2 Update the Workflow Manifest

Open `_bmad/_config/workflow-manifest.csv` and add:

```csv
"sdlc-delivery","End-to-end Agile SDLC delivery workflow from client inception to product release. Orchestrates all phases with human-in-the-loop gate approvals. Use when a client project must be delivered through structured Inception, Envision and Prepare, Construct and Evolve, Accept and Release phases.","bmm","_bmad/bmm/workflows/sdlc-delivery/workflow.md"
```

### 2.3 Verify Manifests

In your AI assistant, ask BMad Master to list available agents and workflows:

```
/bmad-help list agents
/bmad-help list workflows
```

You should see **Alex 🎯 Product Owner** in the agent list and **SDLC Delivery** in the workflow list.

**Checkpoint:** If Alex doesn't appear, re-check the CSV format. Common issues: missing quotes, extra spaces, wrong column count.

---

## STEP 3 — Configure Your Project

### 3.1 Check Core Config

Open `_bmad/core/config.yaml` and confirm these fields are set:

```yaml
project_name: "Your Project Name Here"
output_folder: "docs/deliverables"       # Where artifacts will be saved
user_name: "Your Name"
communication_language: "English"
document_output_language: "English"
user_skill_level: "intermediate"         # beginner / intermediate / expert
```

### 3.2 Check BMM Config

Open `_bmad/bmm/config.yaml` and confirm:

```yaml
planning_artifacts: "docs/deliverables/planning"  # Where planning docs go
```

### 3.3 Create Output Folders

Make sure the output folders exist:

```bash
mkdir -p docs/deliverables/planning
mkdir -p docs/deliverables/sprints
```

**Checkpoint:** BMAD will try to write artifacts to these paths. If they don't exist, artifact creation will fail silently or error.

---

## STEP 4 — Run Your First Delivery

### 4.1 Launch the SDLC Delivery Workflow

In your AI assistant, type:

```
@bmad-master
```

Then at the BMad Master menu, select or type:

```
sdlc-delivery
```

Or invoke it directly:

```
Run the workflow at _bmad/bmm/workflows/sdlc-delivery/workflow.md
```

### 4.2 The Orchestrator Greeting

You should see the startup greeting with the four-phase overview and a prompt:

```
[1] Start from the beginning — Phase 01: Inception
[2] Jump to Phase 02: Envision & Prepare
[3] Jump to Phase 03: Construct & Evolve
[4] View current delivery status
```

**For a new project, select [1].**

### 4.3 Working Through Phase 01 — Inception

Phase 01 has three sequential sections. Here is what to expect and how to respond well:

#### Section 1 — Mary (Project Discovery)

Mary will ask you questions in 3 groups: Client & Context, Scope & Constraints, Risks & Assumptions.

**Tips for good answers:**
- Be specific about the client's industry and the business problem
- Name real constraints (budget envelope, technical restrictions, go-live deadline)
- Surface risks you already know — Mary will capture them in the risk register

**Sample input:**
```
Client: Acme Corp, retail sector
Problem: Their current inventory system is manual (Excel-based), causing stockouts and
overstocking. They lose ~€200k/year to inventory errors.
Users: Warehouse managers (15 people), store managers (40 people), finance team (5 people)
Scope: Build a web-based inventory management system with real-time stock tracking,
automated reorder alerts, and reporting dashboard
Constraints: Go-live in 6 months, budget €300k, must integrate with SAP (existing ERP),
runs on their Azure tenant
Risks: SAP integration complexity unknown, warehouse managers have low digital literacy
```

#### Section 2 — John (Product Vision)

John will ask you to complete the vision statement template and define OKRs.

**Tips for good answers:**
- The vision statement is a single crisp sentence — resist the urge to over-explain
- OKRs should be measurable: "reduce stockout incidents by 80%" not "improve inventory"
- Epics should be big value buckets: "Real-time Inventory Tracking", "Automated Reordering", "Reporting & Analytics", "Mobile Access for Warehouse"

**Sample Vision Statement:**
```
For warehouse and store managers at Acme Corp who struggle with manual inventory
tracking, our Inventory Management System provides real-time stock visibility and
automated alerts, unlike their current Excel-based process, because data accuracy
at the point of transaction eliminates costly inventory errors.
```

**Sample OKRs:**
```
Objective: Eliminate inventory errors as a source of financial loss
  KR1: Reduce stockout incidents from 45/month to <10/month within 3 months of go-live
  KR2: Reduce overstock write-offs by 60% in first quarter
  KR3: 90% of warehouse managers actively using the system daily by month 2
```

#### Section 3 — Sally (UX Specs)

Sally will ask you to describe your users in depth and name the top 3 user journeys.

**Tips for good answers:**
- Give Sally real context about user environment (warehouse floor vs. office desk)
- Top 3 journeys should be the ones the product MUST nail at launch
- Don't skip this — UX Specs directly feed the PRD quality in Phase 02

**Sample Top 3 Journeys:**
```
1. Warehouse manager receives delivery → scans items → inventory auto-updated → system flags
   any discrepancies vs. purchase order
2. System detects stock below reorder threshold → sends alert → manager approves reorder
   → PO sent to supplier automatically
3. Finance manager opens dashboard → views inventory valuation by SKU → exports monthly
   report to Excel for ERP reconciliation
```

### 4.4 Gate Review — Phase 01

After all three sections, you will see the Phase Gate Review. Review the artifact summaries and:

- If the outputs look correct → **[A] Approve** → Phase 02 will begin
- If something is missing → **[R] Request changes** → return to the section

**Common gate issues:**
- OKRs are too vague → ask John to make them more specific
- User personas are thin → ask Sally to add more detail to the heaviest-use persona
- Risk register is empty → ask Mary to run through the top 3 risk categories

---

## STEP 5 — Navigating Phase 02 (Preview)

Phase 02 has 6 sections. Here is a rapid orientation:

| Section | Agent | What to prepare |
|---|---|---|
| 1. PRD | John 📋 | Be ready to define features per Epic with acceptance criteria |
| 2. Architecture | Winston 🏗️ | Know your deployment target, integrations, and tech constraints |
| 3. DoD / DoR | Bob 🏃 | Review the default checklists, adjust 1-2 items for your team |
| 4. Testing Strategy | Quinn 🧪 | Know your top 3 risk scenarios and whether you have CI/CD |
| 5. Backlog | Alex 🎯 + team | Be ready for a refinement session — story point estimates needed |
| 6. Onboarding | Bob 🏃 | Confirm sprint length and team Scrum event schedule |

**Budget:** Phase 02 is the most intensive phase. Plan for 2-4 hours of AI-assisted work for a real project.

---

## STEP 6 — Navigating Phase 03 (Preview)

Phase 03 is a repeating sprint cycle. Each sprint has 4 events:

```
Sprint N:
  ┌─ Sprint Planning (Bob + Alex)       ← ~30 min AI session
  ├─ Sprint Execution (Amelia + Quinn)  ← Story by story, as long as needed
  ├─ Sprint Review (Alex + team)        ← ~30 min, stakeholder demo
  └─ Sprint Retrospective (Bob)         ← ~15 min, 3 questions
      │
      └─ [MVP reached?] → Phase 04
         [Continue?]    → Sprint N+1
```

**Tip:** You can run Phase 03 asynchronously — one story at a time, one sprint at a time. The workflow maintains state between sessions via the frontmatter in your delivery state file.

---

## Troubleshooting

### Workflow doesn't launch
- Check that `workflow.md` is at the exact path `_bmad/bmm/workflows/sdlc-delivery/workflow.md`
- Ask BMad Master: `list workflows` to confirm it's registered

### Agent not found (Alex 🎯)
- Check `agent-manifest.csv` has the product-owner row with correct column count
- Reload the agent manifest: restart your AI assistant session

### Phase file not loading
- Phase files must be at `_bmad/bmm/workflows/sdlc-delivery/phases/phase-0N-*.md`
- Check for typos in filenames — BMAD paths are exact

### Artifacts not being saved
- Confirm `output_folder` in `config.yaml` exists as a physical folder
- Confirm the AI has write permissions to the project directory

### State not persisting between sessions
- Phase state is tracked in frontmatter of your delivery state file
- If lost, start Phase 03 loop by reviewing the last sprint in `docs/deliverables/sprints/`

---

## Sharing This Workflow With Your Team

### Internal Broadcasting Checklist

When rolling out this workflow to your delivery teams:

- [ ] **Demo session**: Run a 30-min live demo using the Phase 01 sandbox walkthrough (Section 4.3 above)
- [ ] **Install package**: Bundle the 6 files (1 agent + 5 workflow files) as a zip or Git branch
- [ ] **Quick start card**: Print or share this guide — Sections 1-4 are the minimum
- [ ] **Champion identification**: Assign one BMAD Champion per team to support adoption
- [ ] **Feedback loop**: Create a shared channel (Teams/Slack) for questions and improvements

### Customization Points

Teams can safely customize these elements without breaking the workflow:

| Element | How to customize |
|---|---|
| Agent names/personalities | Edit the `persona` section in agent `.md` files |
| Phase gate approvers | Edit the persona table in `workflow.md` |
| DoD / DoR defaults | Edit the checkbox lists in `phase-02-envision.md` Section 3 |
| Sprint events | Add or remove events in `phase-03-construct.md` |
| Artifact templates | Add template references to each phase section |
| Phase 04 | This is intentionally empty — implement to match your release process |

### What NOT to customize (yet)

- Phase file loading paths — these are hardcoded references
- Frontmatter state key names — changing them breaks state tracking
- The phase gate sequence — gates exist to protect delivery quality

---

## Appendix A — Artifact Reference

| Artifact | Phase | Agent | Path |
|---|---|---|---|
| `project-brief.md` | 01 | Mary 📊 | `{output_folder}/` |
| `product-vision.md` | 01 | John 📋 | `{output_folder}/` |
| `ux-specs.md` | 01 | Sally 🎨 | `{output_folder}/` |
| `prd.md` | 02 | John 📋 | `{output_folder}/planning/` |
| `architecture-specs.md` | 02 | Winston 🏗️ | `{output_folder}/planning/` |
| `project-context.md` | 02 | Winston 🏗️ | `{output_folder}/` |
| `definition-of-done-ready.md` | 02 | Bob 🏃 | `{output_folder}/planning/` |
| `testing-strategy.md` | 02 | Quinn 🧪 | `{output_folder}/planning/` |
| `product-backlog.md` | 02 | Alex 🎯 | `{output_folder}/planning/` |
| `sprint-N-retrospective.md` | 03 | Bob 🏃 | `{output_folder}/sprints/` |

---

## Appendix B — Agent Quick Reference

| Agent | Name | Icon | Activates in |
|---|---|---|---|
| Business Analyst | Mary | 📊 | Phase 01 |
| UX Designer | Sally | 🎨 | Phase 01 |
| Product Manager | John | 📋 | Phase 01, 02 |
| Architect | Winston | 🏗️ | Phase 02 |
| **Product Owner** | **Alex** | **🎯** | **Phase 02, 03** |
| Developer | Amelia | 💻 | Phase 02, 03 |
| Scrum Master | Bob | 🏃 | Phase 02, 03 |
| QA Engineer | Quinn | 🧪 | Phase 02, 03 |

---

*This guide was produced as part of the SDLC Delivery Workflow v1.0 release.*
*For questions or contributions, contact your BMAD Champion or open an issue in the BMAD repository.*
