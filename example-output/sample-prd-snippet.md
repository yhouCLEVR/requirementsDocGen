# Sample PRD Snippet — Task Manager App

> This is a condensed excerpt showing what each stage produces.
> Run `/prd` to generate a full PRD for your own product.

---

## Precheck 1 Output (excerpt)

```yaml
stage: precheck-1
status: validated
validation_failures: []

product_name: "TeamTask"
vision: "TeamTask helps remote engineering teams track work and stay aligned by providing a shared task board with Slack notifications and time tracking. Unlike generic to-do apps, it is built for async teams who need audit trails and time estimates."

user_classes:
  - id: UC-001
    name: Developer
    description: Creates, updates, and completes tasks; logs time
  - id: UC-002
    name: Team Lead
    description: Manages projects, assigns tasks, reviews reports
  - id: UC-003
    name: Admin
    description: Manages workspace settings, billing, and user access

user_stories:
  - id: US-001
    user_class: UC-001
    as_a: Developer
    i_want: to create a task with a title, description, and due date
    so_that: my team knows what I am working on and when it is due
    priority: must
  - id: US-002
    user_class: UC-001
    as_a: Developer
    i_want: to log time against a task in hours and minutes
    so_that: the team lead can see accurate time estimates vs actuals
    priority: must

functional_requirements:
  - id: FR-001
    title: Create Task
    description: "A developer can create a task with title (required), description (optional), due date (optional), and assignee (optional, defaults to self)"
    user_stories: [US-001]
    priority: must
  - id: FR-002
    title: Log Time Entry
    description: "A developer can add a time entry to any task they are assigned to, specifying hours (0–24) and an optional note"
    user_stories: [US-002]
    priority: must

non_functional_requirements:
  - id: NFR-001
    category: performance
    description: "Task list page loads all visible tasks"
    measure: "p95 response time < 500ms for lists up to 500 items"
    priority: must
  - id: NFR-002
    category: security
    description: "All API endpoints require a valid session token"
    measure: "401 returned on every unauthenticated request, verified by automated test"
    priority: must
```

---

## Precheck 4 Output (excerpt)

```yaml
stage: precheck-4
status: validated
validation_failures: []

relationship_map: |
  User ||--o{ Task : "creates"
  User ||--o{ TimeEntry : "logs"
  Task ||--o{ TimeEntry : "has"
  Task }o--|| Project : "belongs to"
  Project ||--o{ Task : "contains"
  Task }|--|{ Tag : "tagged with"
  TaskTag ||--|{ Task : "junction"
  TaskTag ||--|{ Tag : "junction"

entities:
  - name: User
    table: users
    primary_key: {field: id, type: uuid, strategy: uuid_v4}
    soft_delete: true
    audit_fields: [created_at, updated_at]
    attributes:
      - name: email
        type: string
        constraints: [unique, not_null, max_255, valid_email]
        required: true
        indexed: true
      - name: display_name
        type: string
        constraints: [not_null, max_100]
        required: true
        indexed: false
      - name: role
        type: enum
        constraints: [not_null, values: [developer, lead, admin]]
        required: true
        indexed: true
```

---

## Break 3 (scope gate) example

```
## Break 3 — Scope Confirmation

### Requirements Summary
| ID     | Title                     | Priority | User Stories |
|--------|---------------------------|----------|-------------|
| FR-001 | Create Task               | must     | US-001      |
| FR-002 | Log Time Entry            | must     | US-002      |
| FR-003 | Assign Task to User       | must     | US-003      |
| FR-004 | Send Slack Notification   | should   | US-007      |
| FR-005 | Export Time Report (CSV)  | could    | US-012      |

### Inferred Out-of-Scope (Won't list)
- Mobile app: no mobile-specific UI mentioned; web-only assumed
- Billing/payments: admin role described but no payment flow mentioned
- Gantt / calendar view: not referenced in any user story

### 3 Questions Before Proceeding
1. Should Slack notifications be sent on task creation only, or also on status changes and due-date reminders?
2. Is the time tracking per-task per-day (one entry per day) or freeform (multiple entries per day per task)?
3. Should team leads be able to edit or delete tasks created by developers, or only their own?
```

---

## Precheck 9 Output (excerpt)

```yaml
stage: precheck-9
status: validated
validation_failures: []

constraints:
  - id: CON-001
    category: auth
    rule: "Each user has exactly one active session at a time; new login invalidates all prior sessions"
    enforcement: "server-side — store session token in sessions table; on login, delete all existing rows for user_id before inserting new"
    affected_requirements: [FR-015]
    affected_entities: [User, Session]

  - id: CON-007
    category: state_transition
    rule: "A completed task cannot transition back to draft status"
    enforcement: "server-side validation on PATCH /tasks/:id — reject status=draft if current status=completed with 422 and message"
    affected_requirements: [FR-008]
    affected_entities: [Task]

state_transition_graphs:
  - entity: Task
    field: status
    transitions:
      - from: draft     to: active     condition: "user activates task"      allowed: true
      - from: active    to: completed  condition: "user marks complete"       allowed: true
      - from: active    to: draft      condition: "user moves back to draft"  allowed: true
      - from: completed to: active     condition: "user reopens"              allowed: true
      - from: completed to: draft      condition: any                         allowed: false
        rejection_message: "Completed tasks cannot be reverted to draft. Reopen the task first."

edge_cases:
  - id: EC-004
    category: concurrency
    scenario: "Two users submit edits to the same task simultaneously"
    trigger: "PATCH /tasks/:id arrives while another PATCH for same ID is in-flight"
    expected_behavior: "Last write wins; no silent data loss — both writes complete, second overwrites first"
    user_facing_message: ""
    affected_pages: [PAGE-005]
    affected_requirements: [FR-003]
```

---

## Final PRD — Section 10 excerpt (Implementation Notes for Claude)

### 10.1 Critical Constraints — Never Violate
- **CON-001**: One active session per user. Invalidate all prior sessions on new login.
- **CON-007**: `completed` → `draft` transition is forbidden. Return 422 with rejection message.
- **CON-012**: A developer can only log time on tasks assigned to them. Enforce at API layer, not just UI.

### 10.2 Recommended Implementation Order
1. Database schema + migrations for all entities in Section 4
2. Auth: registration, login, session management, logout (CON-001)
3. FR-001 through FR-005 (core task CRUD) with acceptance criteria tests
4. FR-006 through FR-010 (time tracking)
5. Page scaffolding: routing, access control middleware, shared components
6. Slack integration (should-priority, after core flows stable)
7. Edge case enforcement (Section 8) and constraint validation (Section 7)

### 10.3 Ambiguities — Ask Before Implementing
- Exact copy for all email notification templates (structure defined, copy not)
- Default pagination page size (constraint says "paginate lists > 50 items" but exact size unspecified — suggest 25)
- Slack OAuth app credentials (integration required but credentials are environment-specific)
