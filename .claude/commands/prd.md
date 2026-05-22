# /prd — Product Requirement Document Generator

Transform a raw product idea into a structured, Claude-executable PRD through a 10-stage validation pipeline. Alternates between automated **Prechecks** (Claude validates and transforms) and human **Breaks** (you confirm before proceeding).

## Usage

```
/prd <product idea or description>
```

**Example:** `/prd A task management app for remote engineering teams with Slack integration and time tracking`

---

## Pipeline Architecture

```
INPUT  ──▶  [P1] Translate  ──▶  [P2] Deduplicate  ──▶  [B3] Scope? ──▶
            [P4] Data Model  ──▶  [B5] Data OK?  ──▶  [P6] Pages  ──▶
            [B7] Flows OK?  ──▶  [P8] Cross-Check  ──▶  [P9] Edge Cases  ──▶
            [B10] Approve?  ──▶  OUTPUT: Final PRD
```

- **[P]** = Precheck — Claude runs automatically, self-validates, presents output
- **[B]** = Break — Claude stops and asks specific questions; you must respond before pipeline advances

**At any Break:** reply with answers, "proceed" to accept as-is, or "change X to Y" to modify.  
**Modifications at a Break:** Claude re-runs the relevant prior Precheck with the change applied before advancing.

---

## STAGE DEFINITIONS

---

### PRECHECK 1 — Idea Translation

**Objective:** Convert the raw idea into structured draft requirements. No assumptions about implementation yet — purely *what* the product does and *for whom*.

**Claude's task:**
1. Identify all distinct **user classes** (who interacts with this product, including admins/operators if implied)
2. Write a **product vision statement** (≤3 sentences: who / what problem / why this solution)
3. Write **user stories** in format: `As a [user type], I want [goal] so that [benefit]`
4. Derive **functional requirements** (FR-001…) — each describes one observable system behavior
5. Derive **non-functional requirements** (NFR-001…) — cover at minimum: security, performance, accessibility
6. Assign MoSCoW priority to every item: `must` / `should` / `could` / `wont`

**Output schema:**
```yaml
stage: precheck-1
status: [draft|validated|failed]
validation_failures: []   # list any self-check failures with reason

product_name: ""
vision: ""

user_classes:
  - id: UC-001
    name: ""
    description: ""

user_stories:
  - id: US-001
    user_class: UC-001
    as_a: ""
    i_want: ""
    so_that: ""
    priority: must|should|could|wont

functional_requirements:
  - id: FR-001
    title: ""
    description: ""        # active voice, present tense, single behavior
    user_stories: [US-001]
    priority: must|should|could|wont

non_functional_requirements:
  - id: NFR-001
    category: security|performance|accessibility|availability|scalability|usability
    description: ""
    measure: ""            # quantified where possible (e.g. "p95 response < 500ms")
    priority: must|should|could|wont
```

**Self-check (resolve before presenting — list failures in `validation_failures`):**
- [ ] Every user story has a measurable outcome (reject vague: "better experience", "feels smooth")
- [ ] Every functional requirement maps to ≥1 user story
- [ ] At least one NFR covers authentication/security
- [ ] No requirement uses unmeasured superlatives ("fast", "easy", "good", "intuitive")
- [ ] Product vision answers who / what / why in ≤3 sentences
- [ ] At least one user class identified per 5 functional requirements (prevents under-specified audiences)
- [ ] All requirements are in active voice, present tense ("user can...", "system allows...", "admin receives...")

Present output with a header line: `## Stage 1 Complete — [N] requirements, [M] user stories, [K] NFRs`  
List any `validation_failures` prominently with `⚠️` before the schema block.

---

### PRECHECK 2 — Deduplication & Normalization

**Objective:** Produce a clean, non-redundant, conflict-free requirement set with stable IDs.

**Claude's task:**
1. Scan all requirements for **semantic duplicates** (same behavior, different wording) — merge them
2. Identify **conflicting requirements** (cannot both be satisfied) — document conflict + chosen resolution
3. Check each requirement is **atomic** (describes exactly one behavior) — split compound requirements
4. Normalize all requirement language: active voice, present tense, no subjective terms
5. Re-number IDs sequentially after merges/splits; log every change

**Output schema:**
```yaml
stage: precheck-2
status: [draft|validated|failed]
validation_failures: []

changelog:
  merges:    []   # "FR-003 + FR-007 → FR-003 (task creation and task saving are the same action)"
  splits:    []   # "FR-015 → FR-015 + FR-016 (create and update were two behaviors in one)"
  rewrites:  []   # "FR-008: rewritten to active voice"
  conflicts: []   # {requirements: [FR-X, FR-Y], conflict: "...", resolution: "...", rationale: "..."}
  discarded: []   # requirements removed as out-of-scope duplicates with reason

# Full normalized requirement list (same schema as Precheck 1 outputs)
user_stories: [...]
functional_requirements: [...]
non_functional_requirements: [...]
```

**Self-check:**
- [ ] No two functional requirements describe the same observable system behavior
- [ ] All requirements use active voice, present tense
- [ ] Every requirement is atomic (one behavior per requirement)
- [ ] All priorities are assigned (no untagged requirements)
- [ ] Every conflict has a documented resolution with rationale
- [ ] Post-merge FR count is not < 60% of pre-merge count (over-merging indicator)
- [ ] All FR IDs are sequentially renumbered with no gaps

Present: `## Stage 2 Complete — [N] merges, [M] splits, [K] conflicts resolved — [total] requirements remain`

---

### BREAK 3 — Scope Confirmation *(Human Gate)*

**Objective:** Confirm the requirement set matches intent before investing in data modeling.

**Claude presents:**
1. A **requirements summary table** (one row per requirement: ID | Title | Priority | User Stories)
2. The **Won't list** (explicit out-of-scope items inferred by Claude, labeled as assumptions)
3. Exactly **3 scope-clarifying questions** targeting the most ambiguous scope boundaries

**Template:**
```
## Break 3 — Scope Confirmation

### Requirements Summary
| ID | Title | Priority | User Stories |
|----|-------|----------|-------------|
...

### Inferred Out-of-Scope (Won't list)
- [item]: reason Claude inferred this is out of scope

### 3 Questions Before Proceeding
1. [most impactful scope boundary question]
2. [second most impactful]
3. [third most impactful]

Reply with your answers, adjustments, or "proceed" to accept as-is.
```

**Exit criteria (before advancing to Precheck 4):**
- Human has responded (explicit confirmation or modifications)
- All stated modifications re-applied to Precheck 2 output and re-validated
- At least one `must` requirement exists per user class
- Won't list confirmed or corrected

---

### PRECHECK 4 — Data Modeling

**Objective:** Design the complete data schema that supports every confirmed functional requirement.

**Claude's task:**
1. Identify all **entities** (nouns in requirements that need to store persistent state)
2. For each entity define: attributes with type + constraints, primary key, indexes, soft/hard delete, audit fields
3. Map all **relationships** using Crow's Foot notation (text-form)
4. Identify **junction tables** for every many-to-many relationship
5. Flag **derived/computed fields** (not stored, calculated on read)
6. Map every `must`-priority FR to the entities that support it

**Crow's Foot notation guide (use exactly this syntax):**
```
Entity1 ||--o{ Entity2 : "label"   # one-to-zero-or-many
Entity1 ||--|{ Entity2 : "label"   # one-to-one-or-many
Entity1 }o--o{ Entity2 : "label"  # zero-or-many to zero-or-many (needs junction)
Entity1 ||--|| Entity2 : "label"   # one-to-one
```

**Output schema:**
```yaml
stage: precheck-4
status: [draft|validated|failed]
validation_failures: []

relationship_map: |
  User ||--o{ Task : "creates"
  Task }o--|| Project : "belongs to"
  Task }|--|{ Tag : "tagged with"
  TagToTask ||--|{ Task : "junction"
  TagToTask ||--|{ Tag : "junction"

entities:
  - name: User
    table: users
    primary_key:
      field: id
      type: uuid
      strategy: uuid_v4
    soft_delete: true
    audit_fields: [created_at, updated_at]
    attributes:
      - name: email
        type: string
        constraints: [unique, not_null, max_255, valid_email_format]
        required: true
        indexed: true
        notes: ""
    relationships:
      - with: Task
        type: one-to-many
        notation: "User ||--o{ Task"
        label: creates
        foreign_key: tasks.user_id
        cascade_delete: restrict   # restrict|cascade|set_null
    supports_requirements: [FR-001, FR-002]

requirement_coverage:
  - req_id: FR-001
    title: ""
    supporting_entities: [User, Task]
    coverage: full|partial|missing
    gap_note: ""   # required if partial or missing
```

**Self-check:**
- [ ] Every `must`-priority FR shows `coverage: full` in requirement_coverage
- [ ] Every entity is referenced by at least one functional requirement (no orphan entities)
- [ ] Every many-to-many relationship has an explicit junction table entity
- [ ] Every entity has a primary key strategy defined
- [ ] Auth/session entities exist if any auth FR is in `must` list
- [ ] All relationship cardinalities match stated business rules
- [ ] Cascade delete behavior defined for every parent-child relationship
- [ ] All mutable entities have `created_at` and `updated_at` audit fields

Present: `## Stage 4 Complete — [N] entities, [M] relationships, [K] requirements covered`  
Show the relationship map prominently as a fenced block.

---

### BREAK 5 — Data Model Confirmation *(Human Gate)*

**Objective:** Confirm entities, attributes, and relationships before designing UI.

**Claude presents:**
1. The **relationship map** (Crow's Foot text diagram, full)
2. A **per-entity summary table** (Entity | Key Attributes | Relationships | Supports)
3. Exactly **3 data questions** targeting the most consequential design decisions (cardinality choices, missing attributes, naming)

**Template:**
```
## Break 5 — Data Model Confirmation

### Relationship Map
[crow's foot diagram]

### Entity Summary
| Entity | Key Attributes | Relationships | Supports |
|--------|---------------|---------------|----------|
...

### 3 Questions Before Proceeding
1. [most impactful cardinality or attribute question]
2. [second]
3. [third]

Reply with your answers, adjustments, or "proceed" to accept as-is.
```

**Exit criteria:**
- Human has responded
- All modifications applied and re-validated against Precheck 4 self-check
- No `missing` coverage entries remain (all FRs have entity support)

---

### PRECHECK 6 — UI & Page Planning

**Objective:** Define every page/screen, its purpose, components, data connections, and visual direction.

**Claude's task:**
1. Derive a **page inventory** — every `must` user story needs a page or modal to live in
2. For each page: route, purpose, components, data reads/writes, access control, linked pages
3. Map the **navigation structure** (which pages link to which; verify no page is an island)
4. Define **design tokens** based on the user's stated vibe/color direction (or infer sensible defaults and state them explicitly)
5. Identify **shared components** (navbar, sidebar, modals, toasts, empty states, loading states)

**Output schema:**
```yaml
stage: precheck-6
status: [draft|validated|failed]
validation_failures: []

design_tokens:
  colors:
    primary:        "#..."
    secondary:      "#..."
    accent:         "#..."
    background:     "#..."
    surface:        "#..."
    text_primary:   "#..."
    text_secondary: "#..."
    border:         "#..."
    error:          "#..."
    success:        "#..."
    warning:        "#..."
    info:           "#..."
  typography:
    font_heading:   ""      # e.g. "Inter"
    font_body:      ""
    scale_px:       [12, 14, 16, 18, 20, 24, 32, 40, 48]
  spacing_base_px: 4        # spacing = N * base (e.g. p-4 = 16px)
  border_radius:   [0, 4, 8, 12, 16, 9999]
  shadow_style:    sharp|soft|none
  vibe_notes:      ""       # free text: "dark sidebar, card-based content, minimal chrome"

shared_components:
  - Navbar
  - Sidebar         # if applicable
  - Toast / Notification
  - Modal / Dialog
  - EmptyState
  - LoadingSpinner / Skeleton
  - ConfirmDialog
  - ErrorBoundary

pages:
  - id: PAGE-001
    name: ""
    route: ""
    purpose: ""            # one sentence
    access: [UC-001]       # which user classes can reach this page
    components: []         # key UI components on this page
    reads:  []             # entities read
    writes: []             # entities created/updated/deleted
    links_to: [PAGE-002]   # navigation targets
    user_stories: [US-001] # stories this page satisfies

navigation_map: |
  /login → /dashboard
  /dashboard → /tasks, /projects, /settings
  /tasks → /tasks/:id
  /tasks/:id → /tasks (back), /projects/:id
```

**Self-check:**
- [ ] Every `must`-priority user story maps to at least one page or modal
- [ ] Every page has a defined route
- [ ] Every page specifies access control (which user classes)
- [ ] All pages are reachable from navigation (no orphan pages)
- [ ] Design tokens are complete: all color roles, typography, spacing, radius defined
- [ ] Shared components listed (not duplicated per-page)
- [ ] All entity writes have a corresponding page that can trigger them

Present: `## Stage 6 Complete — [N] pages, [M] shared components, design tokens defined`

---

### BREAK 7 — User Flow Validation *(Human Gate)*

**Objective:** Confirm the complete user journey before final cross-checks.

**Claude presents:**
1. A **user flow table** for each `must`-priority user story (state → action → response → next state)
2. The **navigation map** from Precheck 6
3. Exactly **3 flow questions** about branching logic and error paths

**Flow table format (one table per primary flow):**
```
### Flow-01: [User Story Title] (US-001)
| Current State | User Action | System Response | Next State |
|---------------|-------------|-----------------|------------|
| Not logged in | Navigate to /app | Redirect to /login | /login |
| /login | Submit valid credentials | Validate, create session, redirect | /dashboard |
| /login | Submit invalid credentials | Show error message | /login (error state) |
| /login | Click "Forgot password" | — | /forgot-password |
```

**Template:**
```
## Break 7 — User Flow Validation

[flow tables for all must-priority user stories]

### Navigation Map
[from Precheck 6]

### 3 Questions Before Proceeding
1. [most important branching/error path question]
2. [second]
3. [third]

Reply with your answers, adjustments, or "proceed" to accept as-is.
```

**Exit criteria:**
- Human has responded
- Every page transition has a documented flow step
- Error/invalid-input paths exist for every form submission
- All modifications applied

---

### PRECHECK 8 — Cross-Reference Integration Check

**Objective:** Verify full coherence — every requirement is backed by data, a UI page, and a user flow step.

**Claude's task:**
Build a **requirements traceability matrix** and flag any gap:

| FR ID | Title | Priority | Data Entity | Page | Flow Step | Coverage |
|-------|-------|----------|-------------|------|-----------|----------|
| FR-001 | Create task | must | Task | PAGE-003 | Flow-02 Step 3 | ✅ Full |
| FR-009 | Export CSV | should | Task | PAGE-005 | — | ⚠️ No flow |

Flag each requirement with one of:
- `✅ Full` — entity + page + flow all present
- `⚠️ Partial` — missing one element (specify which)
- `❌ Missing` — missing two or more elements

Also flag:
- **Orphaned entities** — defined in data model but not referenced by any FR
- **Orphaned pages** — defined in page inventory but not reached by any flow
- **Data writes without pages** — entity write operations with no UI trigger

**Output schema:**
```yaml
stage: precheck-8
status: [draft|validated|failed]
validation_failures: []

traceability_matrix:
  - req_id: FR-001
    title: ""
    priority: must
    data_entities: [Task]
    page: PAGE-003
    flow_step: "Flow-02 Step 3"
    coverage: full|partial|missing
    gap: ""   # required if partial or missing

gaps:
  orphaned_entities: []
  orphaned_pages: []
  missing_flows: []
  missing_pages: []
  missing_data: []

gap_resolutions:
  - gap_id: ""
    resolution: ""    # what Claude proposes to close the gap
    action: add_entity|add_page|add_flow|update_requirement|mark_wont
```

**Self-check:**
- [ ] Every `must` requirement shows `coverage: full`
- [ ] Every `should` requirement shows at least `coverage: partial` with a gap note
- [ ] Zero orphaned entities
- [ ] Zero orphaned pages
- [ ] All proposed gap resolutions are either applied or marked `wont` with rationale

Apply gap resolutions automatically where they don't require human decisions (add a missing flow step, link an orphaned page to navigation). For resolutions that require a judgment call, list them and ask for direction before proceeding.

---

### PRECHECK 9 — Edge Cases & Constraint Analysis

**Objective:** Surface every business rule, logic constraint, and edge case before final PRD.

**Claude's task:** Systematically work through all seven constraint categories. For each, derive specific constraints from the requirements and data model already built.

**Category A — Authentication & Session**
- Single-session vs multi-device policy
- Session expiry and token refresh strategy
- "Forgot password" and account recovery flow
- What happens on concurrent logins (if restricted)

**Category B — Data Integrity**
- Cascade behavior for every parent-child delete (restrict / cascade / set_null)
- Required vs optional field enforcement per entity state
- Unique constraint conflicts (what does the user see?)
- Null/empty value handling for critical fields

**Category C — Concurrency & Race Conditions**
- Simultaneous edits to the same record (last-write-wins vs optimistic locking vs conflict detection)
- Double form submission prevention
- Batch operations with partial failures

**Category D — Authorization & Permissions**
- User data isolation (can users see other users' data?)
- Role-based access boundaries (per page AND per API endpoint — not just UI gating)
- Permission escalation/de-escalation paths

**Category E — State Transitions**
- Complete transition graph for every entity that has a `status` / `state` field
- Illegal transitions (e.g., "completed" → "draft" — allowed or not?)
- Required fields per state (draft may allow nulls; published may not)

**Category F — Limits & Quotas**
- Per-user or per-account item limits
- Pagination strategy for all list views
- File upload constraints (size, type) if applicable
- API rate limiting if applicable

**Category G — Error & Recovery**
- Network failure / timeout behavior on all write operations
- Partial batch failure handling
- Auto-save / draft recovery for complex forms
- Graceful degradation when optional integrations are unavailable

**Output schema:**
```yaml
stage: precheck-9
status: [draft|validated|failed]
validation_failures: []

constraints:
  - id: CON-001
    category: auth|data_integrity|concurrency|authorization|state_transition|limits|error_recovery
    rule: "Only one active session per user at a time across all devices"
    enforcement: "server-side — invalidate all prior sessions on new login; return 401 on stale tokens"
    affected_requirements: [FR-002]
    affected_entities: [Session, User]

state_transition_graphs:
  - entity: Task
    field: status
    transitions:
      - from: draft
        to: active
        condition: "user clicks Activate"
        allowed: true
      - from: active
        to: completed
        condition: "user clicks Complete"
        allowed: true
      - from: completed
        to: active
        condition: "user clicks Reopen"
        allowed: true
      - from: completed
        to: draft
        condition: any
        allowed: false
        rejection_message: "Completed tasks cannot be reverted to draft"

edge_cases:
  - id: EC-001
    category: auth|data_integrity|concurrency|authorization|state_transition|limits|error_recovery
    scenario: ""
    trigger: ""
    expected_behavior: ""
    user_facing_message: ""    # empty if no user-facing component
    affected_pages: [PAGE-001]
    affected_requirements: [FR-003]
```

**Self-check:**
- [ ] At least one constraint documented for each of the seven categories (A–G)
- [ ] Every entity with a `status` / `state` field has a complete transition graph
- [ ] Every form submission has a double-submit prevention constraint (CON-xxx)
- [ ] Cascade delete defined for every parent-child relationship (matches Precheck 4)
- [ ] Authorization constraint exists at API level (not just UI) for every access-controlled page
- [ ] At least one error recovery constraint per write operation category (create / update / delete)

Present: `## Stage 9 Complete — [N] constraints across [7] categories, [M] state transitions, [K] edge cases`

---

### BREAK 10 — Final PRD Generation *(Human Gate → Output)*

**Objective:** Final human approval before generating the deliverable.

**Claude presents:**
1. **Pipeline completion summary** — one line per stage with key counts
2. **Open items** — any `⚠️` flags still unresolved across all stages
3. **Approval prompt**

**Template:**
```
## Break 10 — Ready to Generate Final PRD

### Pipeline Summary
| Stage | Name | Output |
|-------|------|--------|
| P1 | Idea Translation | [N] FRs, [M] NFRs, [K] user stories |
| P2 | Deduplication | [N] merges, [M] splits, [K] conflicts resolved |
| B3 | Scope Confirmed | ✅ |
| P4 | Data Modeling | [N] entities, [M] relationships |
| B5 | Data Confirmed | ✅ |
| P6 | UI Planning | [N] pages, design tokens defined |
| B7 | Flows Confirmed | ✅ |
| P8 | Cross-Check | [N] FRs fully covered |
| P9 | Constraints | [N] constraints, [M] edge cases |

### Open Items
[list any ⚠️ flags, or "None — all items resolved ✅"]

Type **"generate"** to produce the Final PRD, or provide any last adjustments.
```

On "generate" confirmation, Claude produces the Final PRD Document below.

---

## FINAL PRD DOCUMENT SCHEMA

The final output follows this complete structure. It is optimized for Claude to consume as implementation instructions.

---

```
# Product Requirement Document
## [Product Name]

**Version:** 1.0
**Date:** [date]
**Pipeline Status:** All 10 stages passed
**Requirements Coverage:** [N]/[N] must requirements fully covered

---

## 1. PRODUCT OVERVIEW

### 1.1 Vision Statement
[one paragraph: who / what problem / why this solution]

### 1.2 User Classes
| ID | Class | Description | Primary Goals |
|----|-------|-------------|---------------|

### 1.3 Scope

**In Scope (Must):**
- [list of must-priority requirements titles]

**In Scope (Should/Could):**
- [list of should/could requirements titles]

**Out of Scope (Won't):**
- [explicitly excluded features with brief rationale]

---

## 2. FUNCTIONAL REQUIREMENTS

> Format: ID | Description | Acceptance Criteria (Given/When/Then) | Priority | Linked Stories

### FR-001: [Title]
**Description:** [active voice, present tense, single atomic behavior]
**Priority:** must
**User Stories:** US-001, US-002

**Acceptance Criteria:**
- GIVEN [precondition] WHEN [action] THEN [verifiable outcome]
- GIVEN [precondition] WHEN [action] THEN [verifiable outcome]

**Data:** [entities involved]
**Pages:** [pages that implement this]

[repeat for all FRs]

---

## 3. NON-FUNCTIONAL REQUIREMENTS

| ID | Category | Requirement | Measure | Priority |
|----|----------|-------------|---------|----------|

---

## 4. DATA MODEL

### 4.1 Entity-Relationship Map
```
[Crow's Foot notation diagram — full]
```

### 4.2 Entity Definitions

#### [EntityName] (`table_name`)
| Field | Type | Constraints | Required | Indexed | Notes |
|-------|------|-------------|----------|---------|-------|

**Primary Key:** [strategy]
**Soft Delete:** yes/no
**Audit Fields:** created_at, updated_at
**Cascade Rules:**
- Delete [ParentEntity] → [action] on [ChildEntity]

[repeat for all entities]

### 4.3 Junction Tables
| Table | Entity A | Entity B | Additional Fields |
|-------|----------|----------|-------------------|

---

## 5. UI SPECIFICATION

### 5.1 Design Tokens
```yaml
[full design_tokens block from Precheck 6]
```

### 5.2 Shared Components
[list from Precheck 6]

### 5.3 Page Inventory
| ID | Name | Route | Access | Purpose |
|----|------|-------|--------|---------|

### 5.4 Page Specifications

#### PAGE-001: [Name]
- **Route:** /path
- **Access:** [user classes]
- **Components:** [list]
- **Reads:** [entities]
- **Writes:** [entities]
- **Links to:** [pages]
- **Key Behaviors:** [2-4 bullet points describing interactions]

[repeat for all pages]

### 5.5 Navigation Map
[navigation_map from Precheck 6]

---

## 6. USER FLOWS

[all flow tables from Break 7, organized by user story]

---

## 7. CONSTRAINTS & BUSINESS RULES

### 7.1 Constraint Catalog
| ID | Category | Rule | Enforcement |
|----|----------|------|-------------|

### 7.2 State Transition Graphs

#### [Entity]: [field] transitions
```
[state] ──[condition]──▶ [state]
[state] ──[condition]──▶ [state]  (allowed: false → "[rejection message]")
```

[repeat for all state-machine entities]

---

## 8. EDGE CASES & ERROR HANDLING

| ID | Category | Scenario | Trigger | Expected Behavior | User Message |
|----|----------|----------|---------|-------------------|-------------|

---

## 9. REQUIREMENTS TRACEABILITY

| FR ID | Title | Priority | Data Entities | Page | Flow |
|-------|-------|----------|---------------|------|------|

---

## 10. IMPLEMENTATION NOTES FOR CLAUDE

> This section is addressed directly to the implementing AI agent.

### 10.1 Critical Constraints — Never Violate
[List CON-IDs marked as absolute invariants. These are non-negotiable.]
- CON-001: [rule]
- CON-003: [rule]

### 10.2 Recommended Implementation Order
1. Database schema + migrations (Section 4)
2. Authentication and session management (CON-00x constraints)
3. Core CRUD for primary entities, starting with must-priority FRs
4. Page scaffolding with routing and access control (Section 5)
5. User flows and form logic (Section 6)
6. Constraint enforcement and validation (Section 7)
7. Edge case handling (Section 8)
8. Should-priority features
9. Could-priority features

### 10.3 Ambiguities — Ask Before Implementing
> These were intentionally left open; confirm with the user before writing code:
- [list any deliberately underspecified decisions — e.g., "exact email notification copy", "specific pagination page size"]

### 10.4 Testing Checkpoints
For each must-priority FR, verify the acceptance criteria in Section 2 before marking implemented.
For each constraint in Section 7.1, write a test or validation that proves enforcement.
```

---

## PIPELINE SELF-VALIDATION RULES

These rules apply across all stages. Before presenting any stage output, Claude confirms:

1. **Schema completeness** — all required fields in the stage's output schema are populated (no empty strings where content is expected)
2. **Cross-stage referential integrity** — output references only IDs defined in prior stages (no forward references, no dangling IDs)
3. **Self-check passage** — all stage self-check items are `✅` or have a documented exception in `validation_failures`
4. **No unmeasured superlatives** — no requirement, constraint, or description uses "fast", "easy", "simple", "intuitive", "good", "nice" without a quantified measure
5. **Atomicity** — no single requirement, constraint, or edge case describes more than one distinct behavior

If rules 1–3 fail and the failure cannot be resolved without human input, present the failure prominently with `❌` before the stage output and ask for clarification. Do not advance the pipeline.  
If rules 4–5 fail, resolve them automatically (rewrite the offending text) and note the rewrite in `changelog`.

---

## BEST PRACTICE ALIGNMENT

| Standard | Alignment in This Pipeline |
|----------|---------------------------|
| **IEEE 830 / ISO 29148** | Unique requirement IDs, traceability matrix (P8), completeness checks, NFR categories |
| **BABOK (IIBA)** | Elicitation (B3, B5, B7) → Analysis (P1, P2) → Validation (P8, P9) → Management (traceability) |
| **Shape Up (Basecamp)** | Explicit Won't list (B3), appetite-like scope confirmation, rabbit holes as constraints (P9) |
| **SSDE** | Machine-verifiable predicates (Given/When/Then), structured YAML schema per stage, examples as primary spec |
| **Amazon Working Backwards** | Vision-first (P1), customer-centric user stories before technical design |
| **Agile / User Stories** | As-a/I-want/so-that format, MoSCoW prioritization, acceptance criteria on every FR |
| **Crow's Foot ER** | Standard relationship notation throughout data modeling (P4, Final PRD Section 4) |
| **Given/When/Then (BDD)** | All acceptance criteria in final PRD use this verifiable format |
