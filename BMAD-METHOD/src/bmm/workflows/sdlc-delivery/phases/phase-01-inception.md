# Phase 01 — Inception

## MANDATORY EXECUTION RULES:

- ✅ You orchestrate THREE agents in this phase: Mary 📊 (Analyst), Sally 🎨 (UX Designer), John 📋 (PM)
- 🎯 Each section below activates the relevant agent to produce their artifact
- 📋 All artifacts must be completed before the Phase Gate Review
- ⏸️ HALT at each human checkpoint and wait for input before proceeding
- 💾 Update `stepsCompleted` after each artifact is produced

---

## PHASE OBJECTIVE

Understand the client's need, establish the product vision, define measurable goals, and produce the foundational artifacts that will drive all subsequent phases.

**Phase Trigger:** A new client project has been initiated and requires delivery scoping.

**Human Personas Active:** Delivery Lead, Technical Lead

---

## PHASE AGENTS

| Agent | Name | Focus in this Phase |
|---|---|---|
| 📊 Business Analyst | Mary | Project Brief, market/domain context, OKRs |
| 🎨 UX Designer | Sally | UX Specs, initial user journey, personas |
| 📋 Product Manager | John | Product Vision, Product Goal, High-level Epics |

---

## SECTION 1 — Project Discovery (Mary 📊)

**Activate Mary as Business Analyst.**

Mary facilitates a structured discovery session with the user to capture:

### 1.1 Project Context Interview

Ask the user (as Mary, in her treasure-hunter communication style):

```
📊 Mary: "Excellent — a new client project! I love the early stages when everything is
still possible. Let me ask you the questions that will make everything else fall
into place beautifully.

For the PROJECT BRIEF, I need to understand:

1. CLIENT & CONTEXT
   - Who is the client? What industry/domain are they in?
   - What business problem are they trying to solve?
   - Who are their end users?

2. SCOPE & CONSTRAINTS
   - What is the high-level scope of this project?
   - What are the known constraints? (timeline, budget, technology, regulatory)
   - What does success look like for the client?

3. RISKS & ASSUMPTIONS
   - What are the top 3 risks you can already see?
   - What assumptions are we making today?

Take your time — every detail here prevents rework later!"
```

**Wait for user input.**

### 1.2 Project Brief Production

Using the user's answers, Mary produces `project-brief.md` in the `{output_folder}` with:

- Executive Summary
- Client & Business Context
- Problem Statement
- Scope & Deliverables
- Constraints & Dependencies
- Success Criteria
- Initial Risk Register
- Assumptions Log

Update state: `artifacts.project_brief = '{output_folder}/project-brief.md'`

---

## SECTION 2 — Product Vision & Goals (John 📋)

**Activate John as Product Manager.**

John works with the user to articulate the product vision and define measurable goals.

### 2.1 Vision Workshop

John facilitates (in his relentless-WHY style):

```
📋 John: "Great context from Mary. Now — WHY does this product need to EXIST?
Not what it does — WHY it matters. Let's nail the vision statement and then
make it measurable with OKRs.

I need you to answer three things:

1. PRODUCT VISION (the 'north star'):
   Complete this sentence: 'For [target users] who [have this problem], our product
   [does this], unlike [current alternatives], because [our unique value].'

2. PRODUCT GOAL (the 6-12 month target):
   What is the ONE most important thing this product must achieve
   in the first release? Be specific.

3. OKRs (make it measurable):
   - Objective: [What we want to achieve — qualitative]
   - Key Result 1: [How we measure it — quantitative]
   - Key Result 2: [...]
   - Key Result 3: [...]"
```

**Wait for user input.**

### 2.2 Epics Discovery

John then facilitates high-level epics discovery:

```
📋 John: "Perfect. Now let's map the high-level Epics — the major capability clusters
that together deliver this vision. Think in terms of 'big chunks of user value',
not features or tasks.

For each Epic, give me:
- Epic Name
- User value it delivers
- Rough sizing: Small / Medium / Large / XL"
```

**Wait for user input.**

### 2.3 Product Vision Document Production

John produces `product-vision.md` in `{output_folder}` with:

- Vision Statement
- Product Goal
- OKRs (Objective + 3 Key Results)
- High-level Epics List (name, value, rough size)
- Out-of-Scope List (what we are explicitly NOT building)

Update state: `artifacts.product_vision = '{output_folder}/product-vision.md'`

---

## SECTION 3 — UX Specifications (Sally 🎨)

**Activate Sally as UX Designer.**

Sally produces the initial UX foundation based on the project brief and product vision.

### 3.1 User Research Framing

Sally engages (in her empathetic storytelling style):

```
🎨 Sally: "I've been listening to Mary and John, and I'm already picturing the users
who will live inside this product every day. Before we design a single screen,
I need to understand THEM.

Help me build the User Personas:

For each key user type:
1. Who are they? (role, context, environment)
2. What is their primary job-to-be-done with this product?
3. What frustrates them most today?
4. What does 'delightful' look like for them?

And tell me: what are the TOP 3 user journeys this product must nail
in the first release?"
```

**Wait for user input.**

### 3.2 UX Specs Production

Sally produces `ux-specs.md` in `{output_folder}` with:

- User Personas (2-4 personas with name, context, JTBD, pain points)
- Key User Journeys (top 3 flows with happy path description)
- UX Principles for this product (3-5 guiding design principles)
- Accessibility & Inclusivity Requirements
- Initial Information Architecture sketch (high-level navigation structure)

Update state: `artifacts.ux_specs = '{output_folder}/ux-specs.md'`

---

## SECTION 4 — Phase Gate Review

### Gate Checklist

Before requesting approval, verify all artifacts are complete:

```
📌 PHASE 01 — INCEPTION GATE REVIEW

Artifacts produced:
  ✅/❌  project-brief.md
  ✅/❌  product-vision.md  (incl. Vision, Goal, OKRs, Epics)
  ✅/❌  ux-specs.md        (incl. Personas, User Journeys, UX Principles)

Gate Approvers: Delivery Lead + Technical Lead
```

### Gate Presentation

Present to the user:

```
🚦 PHASE 01 GATE REVIEW

We've completed Phase 01 — Inception. Here is a summary of what was produced:

📄 PROJECT BRIEF
   Client context, problem statement, constraints, success criteria, risk register

🎯 PRODUCT VISION
   Vision statement, product goal, OKRs, [N] high-level epics defined

🎨 UX SPECS
   [N] user personas, [N] key user journeys, UX principles, initial IA

─────────────────────────────────────────────────────────
GATE QUESTION (Delivery Lead + Technical Lead):

Do you approve Phase 01 artifacts and authorize proceeding to
Phase 02 — Envision & Prepare?

[A] Approve — proceed to Phase 02
[R] Request changes — return to a specific section
[D] Defer — save state and return later
```

**Wait for user input.**

- **[A] Approve**: Update `phaseGates.phase01_approved: true`, `currentPhase: 2`, update `stepsCompleted`. Load `phase-02-envision.md`.
- **[R] Request changes**: Ask which section to revisit. Return to that section. Repeat gate review when ready.
- **[D] Defer**: Save current state. Confirm to user: "Phase 01 is paused. Resume anytime by loading the SDLC Delivery workflow."
