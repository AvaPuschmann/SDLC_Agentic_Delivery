# Phase 03 — Construct & Evolve

## MANDATORY EXECUTION RULES:

- ✅ Four agents active: Alex 🎯, Amelia 💻, Quinn 🧪, Bob 🏃
- 🔄 This phase is ITERATIVE — the sprint cycle repeats until MVP / Release Candidate is reached
- ⏸️ HALT at each Scrum Event checkpoint and wait for user input
- 💾 Update `stepsCompleted` and `currentSprint` after each sprint
- 🎯 PO (Alex) owns acceptance — no story is done without PO sign-off
- 🏃 SM (Bob) owns the process — he facilitates all Scrum Events

---

## PHASE OBJECTIVE

Build the product increment iteratively through time-boxed sprints. Each sprint produces a working, tested, PO-accepted increment. The phase ends when the MVP scope is complete and the product is ready for Phase 04 — Accept & Release.

**Prerequisite:** `phaseGates.phase02_approved: true`

**Human Personas Active:** Product Owner, Scrum Master, Delivery Lead (milestone checkpoints)

---

## PHASE AGENTS

| Agent | Name | Focus in this Phase |
|---|---|---|
| 🎯 Product Owner | Alex | Sprint goal, story acceptance, backlog updates |
| 💻 Developer | Amelia | Story implementation, technical decisions |
| 🧪 QA Engineer | Quinn | Story testing, bug triage, quality gates |
| 🏃 Scrum Master | Bob | Scrum event facilitation, impediment removal |

---

## SPRINT LIFECYCLE (repeating)

Each sprint follows this sequence. Repeat from **Sprint Planning** until MVP is reached.

---

### SPRINT EVENT 1 — Sprint Planning (Bob 🏃 + Alex 🎯)

**Activate Bob and Alex.**

Bob opens the sprint:

```
🏃 Bob: "Sprint [N] Planning. Let's make this crisp and focused.

AGENDA:
1. Sprint Goal (Alex sets, team commits)
2. Story selection from the backlog (PO priority + team capacity)
3. Story breakdown into tasks (Amelia + Quinn)
4. Commitment check — does the team commit to this sprint goal?

We time-box this to [2 hours for a 2-week sprint].
Every story we pull into the sprint MUST meet our Definition of Ready.
No DoR = no sprint entry. No exceptions."
```

Alex proposes the Sprint Goal:

```
🎯 Alex: "Sprint [N] Goal: [Propose based on top backlog priority]

Top stories I'm pulling for this sprint:
[List top N stories by priority from backlog, within team capacity]

Amelia, Quinn — can you confirm capacity and flag any technical blockers?
Bob — please confirm all selected stories meet DoR."
```

**Present sprint plan to user. Ask:**

```
Sprint [N] Plan:
- Sprint Goal: [goal]
- Stories selected: [N stories, [N] story points]
- Capacity: [N points based on velocity]

Does the team commit to this sprint? [Y] Yes / [M] Modify selection
```

**Wait for user confirmation.**

---

### SPRINT EVENT 2 — Sprint Execution (Amelia 💻 + Quinn 🧪)

**Activate Amelia and Quinn.**

For each story in the sprint, execute the story implementation cycle:

#### Story Implementation Loop

For each story (ordered by dependency, then priority):

**Step 1 — Story Kickoff (Amelia)**

```
💻 Amelia: "Working on: [Story Title] ([Story ID])

Acceptance Criteria:
[List all AC]

Technical approach:
[Brief implementation plan — files to touch, approach]

Technical notes: [any risks, dependencies, design decisions]

Proceeding with implementation."
```

**Step 2 — Implementation**

Amelia implements the story following the project context and architecture specs. References:
- `{output_folder}/project-context.md` for technical context
- Story acceptance criteria as the single implementation contract
- DoD checklist before marking done

**Step 3 — QA Validation (Quinn)**

```
🧪 Quinn: "Testing: [Story Title]

Testing against AC:
  [AC 1]: [Pass/Fail + notes]
  [AC 2]: [Pass/Fail + notes]
  [AC N]: [Pass/Fail + notes]

Test coverage:
  Unit tests: [✅ written / ❌ missing]
  Integration tests: [✅ / ❌]
  E2E scenario: [✅ covered / ❌ not covered]

Bugs found: [N] — [Critical/High/Medium/Low breakdown]
Status: [✅ Ready for PO Review / ❌ Returned to Amelia — [reason]]"
```

If bugs found: return to Amelia. Repeat until Quinn approves.

**Step 4 — PO Acceptance (Alex)**

```
🎯 Alex: "Reviewing: [Story Title]

AC Validation:
  [AC 1]: [✅ Accepted / ❌ Not met — reason]
  [AC 2]: [✅ / ❌]
  [AC N]: [✅ / ❌]

User value check: Does this deliver what was promised to the user? [Yes/No]

Decision: [✅ ACCEPTED — Story is DONE / ❌ REJECTED — [reason, return to Amelia]]"
```

If rejected: return to Amelia for rework.

**On Alex's ACCEPTED**: Mark story as `done` in backlog. Update `stepsCompleted`.

#### Daily Standup (Bob 🏃) — Optional

If user wants daily visibility, Bob facilitates:

```
🏃 Bob: "Daily Standup — Sprint [N], Day [D]

Amelia: [Completed yesterday / Working today / Blockers]
Quinn:  [Completed yesterday / Working today / Blockers]

Impediments to escalate: [None / List]
Sprint burndown: [N] points remaining of [N] total"
```

---

### SPRINT EVENT 3 — Sprint Review (Alex 🎯 + full team)

At the end of each sprint, Alex facilitates the Sprint Review:

```
🎯 Alex: "Sprint [N] Review — presenting the increment to stakeholders.

SPRINT GOAL: [goal]
STATUS: [✅ Achieved / ⚠️ Partially achieved — reason]

STORIES COMPLETED: [N] of [N] planned
  [✅ Story 1 — brief description]
  [✅ Story 2 — brief description]
  [❌ Story N — not completed, reason, carry forward]

DEMO: [Key user journey walkthrough for completed stories]

STAKEHOLDER FEEDBACK:
  - What worked well?
  - What should we adjust?
  - Any new requirements or change requests?

BACKLOG IMPACT:
  Alex will update the backlog based on stakeholder feedback."
```

**Wait for user input (stakeholder feedback + backlog adjustments).**

Alex updates the backlog. Bob records new items or changes for next sprint.

---

### SPRINT EVENT 4 — Sprint Retrospective (Bob 🏃)

Bob facilitates the retrospective:

```
🏃 Bob: "Sprint [N] Retrospective — team only, safe space.

THREE QUESTIONS:
1. What went WELL this sprint? (keep doing)
2. What could be IMPROVED? (do differently)
3. What will we COMMIT to change in Sprint [N+1]? (1-3 action items max)

I'll capture our improvement actions and track them sprint-over-sprint.
This is how we get better — honest reflection, concrete actions."
```

**Wait for user input.**

Bob produces `sprint-[N]-retrospective.md` in `{output_folder}/sprints/` with:
- Sprint summary (velocity, stories completed)
- What went well
- What to improve
- Committed actions for next sprint

---

### MILESTONE CHECKPOINT (Delivery Lead — every N sprints)

After every agreed milestone (typically every 2-3 sprints), Bob triggers a Delivery Lead checkpoint:

```
🏃 Bob: "Milestone Checkpoint — [Milestone Name]

DELIVERY STATUS:
  Sprints completed: [N]
  Stories done: [N] / [N] total ([N]%)
  Story points delivered: [N] / [N] total
  Current velocity: [N] pts/sprint
  MVP ETA: Sprint [N] (based on current velocity)

QUALITY STATUS:
  Open bugs: [N Critical / N High / N Medium]
  Test coverage: [N]%
  DoD compliance: [N]%

RISK FLAGS: [Any impediments or delivery risks]

Delivery Lead — do you want to:
[C] Continue — proceed to Sprint [N+1]
[A] Adjust scope — modify MVP definition
[P] Pause — hold delivery, discuss
```

**Wait for Delivery Lead input.**

---

### SPRINT LOOP CONTROL

After each sprint retrospective, Bob checks exit conditions:

```
🏃 Bob: "Sprint [N] complete.

Backlog status:
  MVP scope remaining: [N] stories / [N] points
  Estimated sprints to MVP: [N]

Options:
[N] Next Sprint — begin Sprint [N+1] planning
[M] MVP Reached — proceed to Phase 04: Accept & Release
[S] Scope adjust — modify MVP before next sprint
[P] Pause delivery — save state
```

**Wait for user selection.**

- **[N] Next Sprint**: Increment sprint counter. Return to Sprint Planning.
- **[M] MVP Reached**: Update `phaseGates.phase03_approved: true`, `currentPhase: 4`. Load `phase-04-release.md`.
- **[S] Scope adjust**: Open backlog for adjustment with Alex. Return to sprint loop.
- **[P] Pause**: Save state. Confirm pause to user.

---

## PHASE STATE TRACKING

Update per sprint:

```yaml
currentSprint: N
sprintHistory:
  - sprint: 1
    goal: '...'
    storiesCompleted: N
    pointsDelivered: N
    velocity: N
  - sprint: N
    ...
mvpProgress:
  storiesDone: N
  storiesTotal: N
  percentComplete: N
```
