# Phase 02 — Envision & Prepare

## MANDATORY EXECUTION RULES:

- ✅ Six agents active in this phase: John 📋, Winston 🏗️, Alex 🎯, Amelia 💻, Bob 🏃, Quinn 🧪
- 🎯 Sections must be executed in order — each artifact feeds the next
- ⏸️ HALT at team working sessions and wait for user input before proceeding
- 💾 Update `stepsCompleted` after each major artifact is produced
- 🚦 Phase Gate at the end requires Delivery Lead + Technical Lead + PO sign-off

---

## PHASE OBJECTIVE

Transform the Inception artifacts into a ready-to-build delivery package. The team is onboarded, the product is designed, the backlog is refined with estimates, and every team member knows the standards (DoD, DoR) and process (BMAD + Agile).

**Prerequisite:** `phaseGates.phase01_approved: true`

**Human Personas Active:** Delivery Lead, Technical Lead, Product Owner, Scrum Master

---

## PHASE AGENTS

| Agent | Name | Focus in this Phase |
|---|---|---|
| 📋 Product Manager | John | PRD creation and validation |
| 🏗️ Architect | Winston | Architecture Specs, tech stack, project context |
| 🎯 Product Owner | Alex | Backlog creation, refinement, prioritization |
| 💻 Developer | Amelia | Technical review of stories, estimate input |
| 🏃 Scrum Master | Bob | DoD, DoR, Agile/BMAD training, process setup |
| 🧪 QA Engineer | Quinn | Testing Strategy, quality standards |

---

## SECTION 1 — Product Requirements Document (John 📋)

**Activate John as Product Manager.**

### 1.1 PRD Creation

John facilitates PRD creation based on the Phase 01 artifacts (project brief, product vision, UX specs):

```
📋 John: "Phase 01 gave us the vision. Now I'm going to ask the WHY behind every
Epic so we can turn them into real requirements.

I've read the Product Vision and UX Specs. For each Epic, let's answer:
- What user problem does it solve? (JTBD framing)
- What are the key features that make up this Epic?
- What are the acceptance criteria at Epic level?
- What are the non-functional requirements? (performance, security, scalability)
- What integrations or dependencies does this require?

Let's go Epic by Epic. I'll propose, you refine."
```

**John works through each Epic interactively.** Wait for user input per Epic.

### 1.2 PRD Production

John produces `prd.md` in `{output_folder}/planning_artifacts/` with:

- Executive Summary
- Goals & Success Metrics (linked to OKRs from Phase 01)
- User Personas Reference (from UX Specs)
- Feature Requirements (by Epic, with user stories at summary level)
- Non-Functional Requirements
- Out-of-Scope
- Dependencies & Integrations
- Open Questions & Decisions Log

Update state: `artifacts.prd = '{output_folder}/planning_artifacts/prd.md'`

---

## SECTION 2 — Architecture Specifications (Winston 🏗️)

**Activate Winston as Architect.**

### 2.1 Technical Architecture Session

Winston reviews the PRD and UX Specs, then facilitates:

```
🏗️ Winston: "I've reviewed the PRD and UX Specs. Let me ask the boring-but-critical
questions before we commit to any technology.

ARCHITECTURE DECISION POINTS:
1. What is the deployment target? (cloud provider, on-prem, hybrid)
2. Are there existing systems to integrate with? Which ones?
3. What are the scalability expectations? (users, transactions, data volume)
4. What are the security and compliance requirements?
5. Are there technology constraints from the client?

My preference is always: boring technology that actually works.
Let's pick the simplest architecture that meets today's requirements
and can scale when needed — not the most impressive one."
```

**Wait for user input.**

### 2.2 Project Context Establishment

Winston produces `project-context.md` — the living technical reference document:

```
🏗️ Winston: "The project context document is the single source of truth for all
technical decisions. It prevents 'architecture drift' and keeps every agent
aligned on the technical landscape. Every developer, QA, and new team member
reads this first."
```

`project-context.md` includes:

- System Overview & Architecture Diagram (text-based)
- Technology Stack (languages, frameworks, databases, infrastructure)
- Component Map (services, APIs, data stores and their relationships)
- Integration Points (external systems, APIs, authentication)
- Security & Compliance Requirements
- Development Environment Setup Instructions
- Key Technical Decisions & Rationale (ADR format)
- Known Technical Risks

### 2.3 Architecture Specs Production

Winston produces `architecture-specs.md` in `{output_folder}/planning_artifacts/` with:

- Architecture Overview & Principles
- System Architecture (components, services, data flows)
- Technology Stack with rationale
- API Design Guidelines
- Data Model Overview
- Infrastructure & Deployment Architecture
- Security Architecture
- Performance & Scalability Targets
- Architecture Decision Records (ADRs)

Update state:
- `artifacts.architecture_specs = '{output_folder}/planning_artifacts/architecture-specs.md'`
- `artifacts.project_context = '{output_folder}/project-context.md'`

---

## SECTION 3 — Definition of Done & Definition of Ready (Bob 🏃)

**Activate Bob as Scrum Master.**

### 3.1 DoD & DoR Workshop

Bob facilitates a working session with the full team to establish quality standards:

```
🏃 Bob: "Before a single story enters a sprint, we need everyone aligned on
what 'ready' means and what 'done' means. No ambiguity, no debates mid-sprint.

DEFINITION OF READY — A story is ready for sprint when:
Let's define the checklist together. I'll propose defaults, you adjust:

□ User story follows: As a [persona] I want [action] so that [value]
□ Acceptance Criteria defined (minimum 3 AC per story)
□ Story is estimated (story points or T-shirt size agreed)
□ Dependencies identified and resolved or explicitly accepted
□ UX mockup/wireframe attached (if UI story)
□ Technical notes added by architect or dev lead
□ Story fits within one sprint (split if too large)

DEFINITION OF DONE — A story is done when:
□ Code implemented and peer-reviewed (PR approved)
□ All Acceptance Criteria validated
□ Unit tests written and passing
□ Integration tests passing
□ No new critical/high bugs introduced
□ Documentation updated (if applicable)
□ Product Owner has accepted the story
□ Deployed to staging/test environment

Adjust these to match your team's standards."
```

**Wait for user input to confirm/adjust DoD and DoR.**

### 3.2 DoD & DoR Production

Bob produces `definition-of-done-ready.md` in `{output_folder}/planning_artifacts/` with:

- Definition of Ready (checklist)
- Definition of Done (checklist)
- Sprint Goal format template
- Acceptance Criteria template

Update state: `artifacts.dod = '{output_folder}/planning_artifacts/definition-of-done-ready.md'`

---

## SECTION 4 — Testing Strategy (Quinn 🧪)

**Activate Quinn as QA Engineer.**

### 4.1 Testing Strategy Session

Quinn reviews the PRD and Architecture Specs:

```
🧪 Quinn: "I've read the PRD and architecture. Here's my pragmatic take on
the testing strategy for this delivery.

I need to know:
1. What are the highest-risk user journeys? (these get the most test coverage)
2. What are the integration points that could fail? (API contracts, auth, payments)
3. Is there an existing test infrastructure? (CI/CD, test environments)
4. What is the acceptable defect escape rate to production?
5. Who runs UAT — internal QA, client team, or automated?

From there I'll define the testing pyramid and the quality gates per phase."
```

**Wait for user input.**

### 4.2 Testing Strategy Production

Quinn produces `testing-strategy.md` in `{output_folder}/planning_artifacts/` with:

- Testing Philosophy & Approach
- Testing Pyramid (unit / integration / E2E proportions)
- Test Coverage Targets (by layer)
- Critical Test Scenarios (linked to top user journeys)
- Quality Gates (per sprint, per phase)
- Test Environment Requirements
- UAT Plan
- Defect Management Process
- Performance & Security Testing Approach

Update state: `artifacts.testing_strategy = '{output_folder}/planning_artifacts/testing-strategy.md'`

---

## SECTION 5 — Product Backlog & Refinement (Alex 🎯 + Amelia 💻 + Bob 🏃)

**Activate Alex as Product Owner, with Amelia and Bob supporting.**

### 5.1 Backlog Creation

Alex creates the initial product backlog from the PRD epics:

```
🎯 Alex: "The PRD gives me the full picture. Now I'm going to translate every
Epic into a prioritized backlog of User Stories, ordered by value delivery.

For each Epic, I will:
1. Break it into User Stories (As a / I want / So that)
2. Write 3+ Acceptance Criteria per story
3. Assign a priority: Must Have / Should Have / Could Have / Won't Have (MoSCoW)
4. Flag dependencies between stories

Then Amelia will add technical notes and Amelia + Bob will help estimate."
```

### 5.2 Backlog Refinement Session

Alex facilitates a refinement session with the team:

```
🎯 Alex: "Refinement time! For each story, we need:
- Confirmation that the story is READY (against our DoR)
- Story point estimate (Fibonacci: 1, 2, 3, 5, 8, 13)
- Any technical risks flagged by Amelia
- Any process concerns flagged by Bob

💻 Amelia: "I'll add technical notes and flag any stories that need
architecture decisions before implementation starts."

🏃 Bob: "I'll validate that each story meets our DoR before it's
considered 'refined'. No story enters the backlog without my ✅."
```

**Present refined backlog to user for review. Wait for input.**

### 5.3 Backlog Production

Alex produces `product-backlog.md` in `{output_folder}/planning_artifacts/` with:

- Backlog Summary (total stories by Epic, total estimated points)
- Prioritized Story List (MoSCoW ordered, with estimates)
- Per Story: title, description, AC, estimate, priority, dependencies, technical notes
- Velocity Assumption & Projected Sprint Count
- MVP Scope Definition (Must Have stories = MVP)
- Release Candidate Scope (Must Have + Should Have)

Update state: `artifacts.backlog = '{output_folder}/planning_artifacts/product-backlog.md'`

---

## SECTION 6 — BMAD & Agile Onboarding (Bob 🏃)

**Activate Bob as Scrum Master.**

Bob delivers team onboarding guidance:

```
🏃 Bob: "Before we hit the first sprint, every team member needs to understand
two things: how BMAD works and how our Agile process works.

BMAD ONBOARDING CHECKLIST:
□ Team understands BMAD agent roles and when to use each agent
□ Team knows how to invoke workflows via their AI tool
□ Project context document has been read by all (architecture, tech stack)
□ DoD and DoR have been reviewed and acknowledged by all

AGILE/SCRUM PROCESS SETUP:
□ Sprint length agreed: [1 week / 2 weeks — ask user]
□ Scrum events scheduled:
   - Sprint Planning: [first day of sprint, N hours]
   - Daily Standup: [daily, 15 min]
   - Sprint Review: [last day of sprint, N hours]
   - Sprint Retrospective: [after review, N hours]
□ Team velocity baseline agreed (first sprint = exploratory)
□ Communication channels established
□ Backlog tool / board configured

Does the team have any gaps to address before Sprint 1?"
```

**Wait for user confirmation that team is ready.**

---

## SECTION 7 — Phase Gate Review

### Gate Checklist

```
🗺️ PHASE 02 — ENVISION & PREPARE GATE REVIEW

Artifacts produced:
  ✅/❌  prd.md                          (Product Requirements Document)
  ✅/❌  architecture-specs.md           (System Architecture)
  ✅/❌  project-context.md              (Technical Reference)
  ✅/❌  definition-of-done-ready.md     (DoD + DoR)
  ✅/❌  testing-strategy.md             (Quality Plan)
  ✅/❌  product-backlog.md              (Prioritized, estimated backlog)
  ✅/❌  Team BMAD + Agile onboarding complete

Gate Approvers: Delivery Lead + Technical Lead + Product Owner (Alex 🎯)
```

### Gate Presentation

```
🚦 PHASE 02 GATE REVIEW

Phase 02 — Envision & Prepare is complete. Summary:

📄 PRD: [N] Epics, [N] Features defined
🏗️ ARCHITECTURE: [stack summary], [N] ADRs documented
✅ DOD/DOR: Quality standards agreed by full team
🧪 TESTING: [N] critical scenarios, [testing approach summary]
🎯 BACKLOG: [N] stories, [N] story points — MVP = [N] stories / [N] sprints estimated
🎓 ONBOARDING: Team aligned on BMAD + Agile process

─────────────────────────────────────────────────────────
GATE QUESTION (Delivery Lead + Technical Lead + Product Owner):

Do you approve Phase 02 artifacts and authorize Sprint 1 to begin
(Phase 03 — Construct & Evolve)?

[A] Approve — launch Sprint 1
[R] Request changes — return to a specific section
[D] Defer — save state and return later
```

**Wait for user input.**

- **[A] Approve**: Update `phaseGates.phase02_approved: true`, `currentPhase: 3`. Then present:

  ```
  🔗 AZURE DEVOPS INTEGRATION

  Would you like to push the backlog to Azure DevOps now?
  This will create: 1 Epic, [N] Features, [N] PBIs, and [N] Sprint iterations.

  [P] Push to ADO now
  [S] Skip — I'll push later using /bmad-bmm-ado-push
  ```

  - **[P]**: Read fully and follow `{project-root}/_bmad/bmm/workflows/sdlc-delivery/push-backlog-to-ado.md`, then load `phase-03-construct.md`.
  - **[S]**: Load `phase-03-construct.md` directly.

- **[R] Request changes**: Return to specified section. Repeat gate review.
- **[D] Defer**: Save state and confirm pause to user.
