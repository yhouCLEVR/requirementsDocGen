# Product Requirement Document
## OfficeSpot

**Version:** 1.0
**Date:** 2026-05-20
**Pipeline Status:** All 10 stages passed
**Requirements Coverage:** 10/10 must requirements fully covered

---

## 1. PRODUCT OVERVIEW

### 1.1 Vision Statement

OfficeSpot enables employees to reserve a desk before coming into the office, guaranteeing a confirmed place to work on arrival. Office managers gain a real-time view of daily and time-based occupancy to support planning such as catering. Authentication is fully passwordless: employees receive a one-time magic link to their company email, with no separate account registration required.

### 1.2 User Classes

| ID | Class | Description | Primary Goals |
|----|-------|-------------|---------------|
| UC-001 | Employee | Any company employee who books desk spots for themselves or on behalf of colleagues | Find and reserve a desk; view who else is in office; manage own bookings |
| UC-002 | Office Manager | Manages the physical spot inventory, sets office closures, and monitors occupancy | Keep the bookable desk list accurate; plan catering from attendance data |
| UC-003 | IT Admin | Maintains the employee roster; onboards new hires; deactivates leavers; assigns roles | Ensure only current employees can access the system |

### 1.3 Scope

**In Scope (Must):**
- Passwordless employee login via magic link
- Spot availability browsing with occupant names visible to all employees
- Time-range desk booking with 30-minute increments, auto-confirmed if spot is free
- Booking a spot on behalf of a colleague
- Email notifications to both booker and occupant on confirmation and cancellation
- Employee booking history with cancel capability for both booker and occupant
- Shared office attendance view — who is in office on any day, past or future
- Office manager spot inventory management
- Office manager closure day management with automatic booking cancellation cascade
- IT admin employee roster management (individual and bulk CSV import)

**In Scope (Should):**
- Day-of booking reminder email at 8:00 AM to the occupant

**Out of Scope (Won't):**
- Meeting room booking
- Payment processing or deposits
- SSO / SAML / OAuth (Google, Azure AD)
- Mobile native app (iOS / Android)
- Visitor or contractor booking
- Multi-office / multi-location support
- Equipment or preference tagging on spots
- Slack or Teams notifications
- Export or download of attendance data
- Waitlist management

---

## 2. FUNCTIONAL REQUIREMENTS

### FR-001: Employee Magic Link Authentication

**Description:** An employee authenticates by entering their company email address; the system validates it against the active roster, sends a one-time magic link valid for 15 minutes, and creates an 8-hour session on click.
**Priority:** must
**User Stories:** US-001
**Data:** Employee, MagicLinkToken, Session
**Pages:** PAGE-001, PAGE-002, PAGE-003

**Acceptance Criteria:**
- GIVEN a registered active employee submits their email on /login WHEN the form is submitted THEN a single-use MagicLinkToken (expiry = now + 15 min) is created, a magic link email is sent, and the browser navigates to /login/check-email
- GIVEN an employee clicks a valid, unused, non-expired magic link WHEN /auth/callback processes the token THEN the token is marked used, an 8-hour Session is created, and the employee is redirected to /
- GIVEN an employee clicks an expired or previously used magic link WHEN /auth/callback processes the token THEN no session is created and the page displays "This link has expired or was already used. Request a new one."
- GIVEN an email submitted on /login that is not in the active employee roster WHEN the form is submitted THEN no token is created and the page displays "Email not found. Contact IT to register."
- GIVEN a deactivated employee submits their email WHEN the form is submitted THEN no token is created and the page displays "Account deactivated. Contact IT."

---

### FR-002: Browse Available Spots and Occupant Names

**Description:** An authenticated employee selects a date and views all active spots; each spot shows its name, floor, section, and one of: "Available" (green), the booked_for employee's name (red), or "Closed" (gray) if the date is an office closure day.
**Priority:** must
**User Stories:** US-002, US-009
**Data:** Spot, Booking, OfficeClosureDate, Employee
**Pages:** PAGE-004 (Spot Grid tab)

**Acceptance Criteria:**
- GIVEN an authenticated employee loads / WHEN today's date is selected by default THEN all active spots are rendered with correct status within p95 < 500ms
- GIVEN the employee selects a different date WHEN the DatePicker updates THEN the spot grid refreshes to show booking state for that date
- GIVEN the selected date is an OfficeClosureDate WHEN the grid renders THEN all spots display as gray with an "Office closed" banner and no spots are clickable for booking
- GIVEN a spot has a confirmed booking on the selected date WHEN the grid renders THEN the spot card shows the booked_for employee's full name; the booked_by employee's identity is not displayed

---

### FR-003: Book a Spot

**Description:** An authenticated employee selects an available spot, specifies a 30-minute-increment time range and the employee the spot is for (defaulting to themselves), and confirms; the system auto-confirms atomically if the spot and the booked_for employee are both free for that time window.
**Priority:** must
**User Stories:** US-003
**Data:** Booking, Spot, Employee
**Pages:** PAGE-004 (BookingModal)

**Acceptance Criteria:**
- GIVEN an employee clicks an available spot WHEN the BookingModal opens THEN "Booking for" defaults to the authenticated employee; a time picker shows 30-min increments from 07:00 to 20:00
- GIVEN the employee confirms a valid booking WHEN the system processes it THEN it runs an atomic overlap check on (spot_id, date, start_time, end_time) and a one-booking-per-booked_for-per-date check; if both pass, the booking is confirmed and assigned a unique confirmation_number
- GIVEN two employees simultaneously book the same spot+date+overlapping time WHEN both requests arrive concurrently THEN exactly one succeeds; the other receives "This spot was just booked. Please choose another."
- GIVEN the employee selects a colleague in "Booking for" who already has a confirmed booking that date WHEN they confirm THEN the system rejects with "That colleague already has a booking for this date."
- GIVEN the employee selects themselves as "Booking for" and already has a booking that date WHEN they confirm THEN the system rejects with "You already have a booking for this date."
- GIVEN the selected spot's is_active becomes false between grid load and confirm WHEN the booking is submitted THEN the system rejects with "This spot is no longer available."

---

### FR-004: Booking Confirmation and Cancellation Emails

**Description:** The system sends transactional emails to both the booked_for and booked_by employees on booking confirmation and on any cancellation; if both employees are the same person, one email is sent.
**Priority:** must
**User Stories:** US-004, US-005
**Data:** Booking, Employee
**Pages:** PAGE-004 (trigger on confirm), PAGE-005 (trigger on cancel)

**Acceptance Criteria:**
- GIVEN a booking is successfully confirmed WHEN the booking record is created THEN the system sends a confirmation email to both booked_for and booked_by within 2 minutes containing: spot name, floor, date, time window (e.g., "09:00–12:00"), and confirmation number
- GIVEN a booking is cancelled by any authorized party WHEN the cancellation is committed THEN the system sends a cancellation notification to both booked_for and booked_by within 2 minutes; SMTP failure does not roll back the cancellation (logged for async retry)
- GIVEN booked_for and booked_by are the same employee WHEN either email is triggered THEN exactly one email is sent to that employee

---

### FR-005: Employee Cancel Booking

**Description:** An authenticated employee cancels a booking from their history if they are either the booked_for or the booked_by employee; cancellation is allowed at any time with no deadline.
**Priority:** must
**User Stories:** US-005
**Data:** Booking
**Pages:** PAGE-005

**Acceptance Criteria:**
- GIVEN an authenticated employee views /my-bookings WHEN the booking's date has not yet passed THEN a "Cancel" button is rendered regardless of how close to the booking time it is
- GIVEN the employee confirms cancellation in the ConfirmDialog WHEN the system processes it THEN booking.status is set to cancelled, cancelled_at is recorded, spot capacity for that window is released, and cancellation emails are sent to both parties
- GIVEN the booking's date has already passed WHEN the employee views it in history THEN no cancel action is available; the booking is read-only
- GIVEN an employee attempts to cancel a booking they are neither booked_for nor booked_by WHEN the API receives the request THEN it returns 403 Forbidden

---

### FR-006: Employee View Booking History

**Description:** An authenticated employee views a paginated list of all bookings where they are the booked_for or the booked_by employee, sorted by date descending.
**Priority:** must
**User Stories:** US-006
**Data:** Booking, Spot, Employee
**Pages:** PAGE-005

**Acceptance Criteria:**
- GIVEN an authenticated employee navigates to /my-bookings WHEN the page loads THEN the system returns a paginated list (25 rows per page) of all bookings where booked_for_employee_id = me OR booked_by_employee_id = me, sorted by date descending
- GIVEN a booking row in the list WHEN rendered THEN it displays: spot name, floor, date, time window, booked_for employee full name, status (upcoming / completed / cancelled), and confirmation number
- GIVEN the employee has no bookings WHEN the page loads THEN an empty state is shown: "Nothing booked yet. Go reserve a spot!"

---

### FR-007: Employee View Office Attendance

**Description:** All authenticated employees can view a named list of every employee with a confirmed booking on any selected date, including past dates.
**Priority:** must
**User Stories:** US-007
**Data:** Booking, Employee, Spot
**Pages:** PAGE-004 (Attendance tab)

**Acceptance Criteria:**
- GIVEN an authenticated employee clicks the "Attendance" tab WHEN the tab renders for the selected date THEN the system displays all employees with confirmed bookings on that date, each row showing: employee full name, spot name, floor, and time window
- GIVEN the selected date is in the past WHEN the tab renders THEN the list shows who was booked; no functional difference from future dates
- GIVEN no confirmed bookings exist for the selected date WHEN the tab renders THEN the empty state "Nobody booked for this day yet." is shown

---

### FR-008: Office Manager Manage Spot Inventory

**Description:** An office manager adds, edits, or deactivates spots; deactivating a spot cascades to cancel all future confirmed bookings on that spot with employee notifications, in a single DB transaction.
**Priority:** must
**User Stories:** US-010
**Data:** Spot, Booking
**Pages:** PAGE-006

**Acceptance Criteria:**
- GIVEN an office manager submits a new spot with name (required) and floor (required) WHEN the form is submitted THEN the spot is created as is_active=true and immediately appears in employee spot grids
- GIVEN an office manager submits edits to an existing spot's name, floor, or section WHEN saved THEN changes take effect immediately; existing bookings are not affected
- GIVEN an office manager clicks "Deactivate" on a spot with N upcoming confirmed bookings WHEN confirmed THEN a DB transaction sets is_active=false AND cancels those N bookings AND queues cancellation notifications; if the transaction fails, all changes roll back and the spot remains active
- GIVEN an office manager deactivates a spot with no upcoming confirmed bookings WHEN confirmed THEN is_active is set to false; no email side effects

---

### FR-009: Office Manager Set Office Closure Days

**Description:** An office manager marks specific dates as office-closed, blocking new bookings and batch-cancelling existing ones with notifications; removing a closure re-opens the date but does not restore cancelled bookings.
**Priority:** must
**User Stories:** US-011
**Data:** OfficeClosureDate, Booking
**Pages:** PAGE-007

**Acceptance Criteria:**
- GIVEN an office manager submits a closure date with optional reason WHEN the date has existing bookings THEN the system shows ConfirmDialog: "This will cancel [N] bookings on [Date]. Proceed?"; on confirm: creates OfficeClosureDate AND cancels all confirmed bookings for that date AND queues notifications; if transaction fails, all changes roll back
- GIVEN an office manager submits a closure for a date with no existing bookings WHEN confirmed THEN OfficeClosureDate is created; no email side effects
- GIVEN an office manager submits a closure for a date already in office_closure_dates WHEN submitted THEN the system rejects with "That date is already marked as closed."
- GIVEN an office manager removes a closure date WHEN confirmed THEN the OfficeClosureDate row is deleted; the date becomes bookable again; previously cancelled bookings remain cancelled

---

### FR-010: Booking Day-Of Reminder Email

**Description:** The system sends a reminder email to the booked_for employee at 8:00 AM on the morning of their booking.
**Priority:** should
**User Stories:** US-004
**Data:** Booking, Employee
**Pages:** — (server-side background job)

**Acceptance Criteria:**
- GIVEN an employee has a confirmed booking for today WHEN the server clock reaches 08:00 local time THEN a reminder email is sent to the booked_for employee containing: spot name, floor, and time window
- GIVEN the booking was cancelled before 08:00 AM WHEN the reminder job runs THEN no email is sent (only confirmed bookings are queried)

---

### FR-011: IT Admin Manage Employee Roster

**Description:** An IT admin adds employees individually or via CSV import, deactivates leavers (immediately invalidating all their sessions), and reactivates accounts.
**Priority:** must
**User Stories:** US-012
**Data:** Employee
**Pages:** PAGE-008

**Acceptance Criteria:**
- GIVEN an IT admin submits a new employee (full name, company email, department, role) with a unique email WHEN saved THEN the employee is created as is_active=true and can immediately request a magic link
- GIVEN an IT admin submits a new employee with an email that already exists WHEN saved THEN the system rejects with "This email is already registered."
- GIVEN an IT admin uploads a CSV with columns: name, email, department (max 500 rows) WHEN the import is confirmed THEN all rows with unique emails are created; duplicate email rows are skipped; a summary shows "X added, Y skipped"
- GIVEN an IT admin uploads a CSV exceeding 500 rows WHEN the file is selected THEN the system rejects with "File exceeds the 500-row limit. Split into smaller files and retry."
- GIVEN an IT admin deactivates an employee WHEN confirmed THEN is_active=false, all active sessions for that employee are deleted, and they cannot receive future magic links
- GIVEN an IT admin reactivates a previously deactivated employee WHEN confirmed THEN is_active=true; the employee can request a new magic link

---

## 3. NON-FUNCTIONAL REQUIREMENTS

| ID | Category | Requirement | Measure | Priority |
|----|----------|-------------|---------|----------|
| NFR-001 | security | Magic link tokens are single-use and expire in 15 minutes; session tokens expire in 8 hours; all data endpoints require a valid session token | 100% of protected endpoints return 401 on missing/invalid token (verified by automated test); zero successful logins via a reused or expired token | must |
| NFR-002 | performance | The spot availability calendar renders all spots and booking states for a given date | p95 response time < 500ms under 200 concurrent users on the availability endpoint | must |
| NFR-003 | accessibility | All pages meet WCAG 2.1 Level AA compliance | Zero violations per automated axe-core scan; minimum contrast ratio 4.5:1 for normal text; all interactive elements keyboard-navigable with ARIA labels | must |
| NFR-004 | availability | System remains operational during business hours | 99.5% uptime Monday–Friday 07:00–20:00 local office time, measured monthly | must |
| NFR-005 | security | All authenticated employees can view all booking details (occupant names, attendance list); individual booking management is scoped to own bookings only | An employee-role API request to cancel or access detailed booking data for a booking where they are neither booked_for nor booked_by returns 403 (verified by automated authorization test) | must |

---

## 4. DATA MODEL

### 4.1 Entity-Relationship Map

```
Employee ||--o{ Booking           : "is booked for"
Employee ||--o{ Booking           : "books on behalf of"
Employee ||--o{ MagicLinkToken    : "receives"
Employee ||--o{ Session           : "maintains"
Employee ||--o{ OfficeClosureDate : "creates"
Spot     ||--o{ Booking           : "hosts"
```

### 4.2 Entity Definitions

#### Employee (`employees`)

| Field | Type | Constraints | Required | Indexed | Notes |
|-------|------|-------------|----------|---------|-------|
| id | uuid | PK, not_null | yes | yes (PK) | uuid_v4 |
| full_name | varchar(255) | not_null | yes | no | |
| email | varchar(255) | unique, not_null, valid_email | yes | yes | Immutable after creation |
| department | varchar(100) | nullable | no | no | |
| role | enum | not_null; values: employee, office_manager, it_admin; default: employee | yes | yes | |
| is_active | boolean | not_null, default: true | yes | yes | |
| created_at | timestamp | not_null | yes | no | |
| updated_at | timestamp | not_null | yes | no | |

**Primary Key:** uuid_v4
**Soft Delete:** no — lifecycle managed via is_active flag
**Cascade Rules:**
- Deactivate Employee (is_active=false) → DELETE all rows in sessions where employee_id matches (immediate session invalidation)
- Hard delete Employee → restricted; deactivate first

---

#### Spot (`spots`)

| Field | Type | Constraints | Required | Indexed | Notes |
|-------|------|-------------|----------|---------|-------|
| id | uuid | PK, not_null | yes | yes (PK) | uuid_v4 |
| name | varchar(100) | not_null | yes | no | e.g. "D-14", "Window Desk 3" |
| floor | varchar(50) | not_null | yes | yes | |
| section | varchar(100) | nullable | no | no | e.g. "North Wing", "Open Plan" |
| is_active | boolean | not_null, default: true | yes | yes | |
| created_at | timestamp | not_null | yes | no | |
| updated_at | timestamp | not_null | yes | no | |

**Primary Key:** uuid_v4
**Soft Delete:** no — lifecycle managed via is_active flag
**Cascade Rules:**
- Deactivate Spot (is_active=false) → cancel all Bookings where spot_id matches AND date >= today AND status = confirmed (in same DB transaction)
- Hard delete Spot → restricted; deactivate first

---

#### Booking (`bookings`)

| Field | Type | Constraints | Required | Indexed | Notes |
|-------|------|-------------|----------|---------|-------|
| id | uuid | PK, not_null | yes | yes (PK) | uuid_v4 |
| booked_for_employee_id | uuid | FK → employees.id, not_null | yes | yes | Who the spot is reserved for (occupant) |
| booked_by_employee_id | uuid | FK → employees.id, not_null | yes | yes | Who created the booking |
| spot_id | uuid | FK → spots.id, not_null | yes | yes | |
| date | date | not_null | yes | yes | |
| start_time | time | not_null | yes | no | Must be on :00 or :30 boundary |
| end_time | time | not_null, > start_time | yes | no | Must be on :00 or :30 boundary |
| status | enum | not_null; values: confirmed, cancelled; default: confirmed | yes | yes | |
| confirmation_number | varchar(12) | unique, not_null | yes | yes | System-generated 8-char alphanumeric on insert |
| cancelled_at | timestamp | nullable | no | no | Set when status transitions to cancelled |
| created_at | timestamp | not_null | yes | no | |
| updated_at | timestamp | not_null | yes | no | |

**Primary Key:** uuid_v4
**Soft Delete:** no — status enum manages lifecycle
**Composite Indexes:**
- `(spot_id, date)` — overlap detection query
- `(booked_for_employee_id, date)` — one-per-day constraint enforcement
- `(date, status)` — attendance and occupancy queries

**Unique Partial Index:** `(booked_for_employee_id, date) WHERE status = 'confirmed'` — enforces CON-021

**Derived/Computed Fields (not stored):**
- `is_time_overlap(spot_id, date, start_time, end_time)` — confirms bookings with overlapping time window
- `lunch_headcount(date)` — count of confirmed bookings where start_time ≤ 12:00 AND end_time ≥ 13:00
- `peak_concurrent_occupancy(date)` — max simultaneous confirmed bookings at any point in the day

**Cascade Rules:**
- Parent Spot deactivated → cascade cancel future confirmed bookings (see Spot cascade)
- Parent Employee deactivated → historical bookings retained; upcoming bookings not auto-cancelled

---

#### MagicLinkToken (`magic_link_tokens`)

| Field | Type | Constraints | Required | Indexed | Notes |
|-------|------|-------------|----------|---------|-------|
| id | uuid | PK, not_null | yes | yes (PK) | uuid_v4 |
| employee_id | uuid | FK → employees.id, not_null | yes | yes | |
| token_hash | varchar(64) | unique, not_null | yes | yes | SHA-256 hash of raw token; raw token only ever in email |
| expires_at | timestamp | not_null | yes | no | created_at + 15 minutes |
| used_at | timestamp | nullable | no | no | Set on first use; null = unused |
| created_at | timestamp | not_null | yes | no | |

**Primary Key:** uuid_v4
**Soft Delete:** no — expired and used tokens purged by background job
**Cascade Rules:**
- Hard delete Employee → cascade delete all MagicLinkTokens for that employee

---

#### Session (`sessions`)

| Field | Type | Constraints | Required | Indexed | Notes |
|-------|------|-------------|----------|---------|-------|
| id | uuid | PK, not_null | yes | yes (PK) | uuid_v4 |
| employee_id | uuid | FK → employees.id, not_null | yes | yes | |
| session_token_hash | varchar(64) | unique, not_null | yes | yes | SHA-256 hash of raw bearer token sent to client |
| expires_at | timestamp | not_null | yes | no | created_at + 8 hours |
| created_at | timestamp | not_null | yes | no | |

**Primary Key:** uuid_v4
**Soft Delete:** no — expired sessions purged by background job
**Cascade Rules:**
- Deactivate Employee → immediately DELETE all Sessions for that employee
- Hard delete Employee → cascade delete all Sessions

---

#### OfficeClosureDate (`office_closure_dates`)

| Field | Type | Constraints | Required | Indexed | Notes |
|-------|------|-------------|----------|---------|-------|
| id | uuid | PK, not_null | yes | yes (PK) | uuid_v4 |
| date | date | unique, not_null | yes | yes | One closure row per calendar date |
| reason | varchar(500) | nullable | no | no | Included in cancellation notification emails |
| created_by | uuid | FK → employees.id, not_null | yes | no | Office manager who created the closure |
| created_at | timestamp | not_null | yes | no | |
| updated_at | timestamp | not_null | yes | no | |

**Primary Key:** uuid_v4
**Soft Delete:** no — deleting the row restores the date to bookable
**Cascade Rules:**
- Delete OfficeClosureDate → no cascade; previously cancelled bookings remain cancelled

### 4.3 Junction Tables

None — no many-to-many relationships exist in this data model.

---

## 5. UI SPECIFICATION

### 5.1 Design Tokens

```yaml
colors:
  primary:        "#2563EB"   # blue — primary actions, booking CTA
  secondary:      "#64748B"   # slate — nav, secondary elements
  accent:         "#10B981"   # emerald — available spot indicator
  background:     "#F8FAFC"
  surface:        "#FFFFFF"
  text_primary:   "#0F172A"
  text_secondary: "#475569"
  border:         "#E2E8F0"
  error:          "#EF4444"   # red — booked spot indicator
  success:        "#10B981"
  warning:        "#F59E0B"
  info:           "#3B82F6"

typography:
  font_heading: "Inter"
  font_body:    "Inter"
  scale_px:     [12, 14, 16, 18, 20, 24, 32, 40, 48]

spacing_base_px: 4
border_radius:   [0, 4, 8, 12, 16, 9999]
shadow_style:    soft

vibe_notes: >
  Clean corporate aesthetic; status colors drive the spot grid
  (emerald = available, red = booked with occupant name, gray = closed/inactive);
  card-based layout; minimal chrome; responsive — fully usable on a phone
  for day-of spot lookup without a native app.
```

### 5.2 Shared Components

- **Navbar** — logo, nav links (Home, My Bookings), role-gated links (Manage Spots, Manage Closures for UC-002; Employee Roster for UC-003), authenticated employee name, logout
- **DatePicker** — single-date selector; reused on home page, spot management, and closure management
- **SpotGrid** — grid of spot cards showing name, floor, status color, and occupant name (if booked); clickable only when available
- **AttendanceList** — tabular list of employees with confirmed bookings on a date; columns: name, spot, floor, time window
- **BookingModal** — dialog for confirming a booking; fields: spot (pre-filled), date (pre-filled), start time (30-min picker), end time (30-min picker), "Booking for" (employee autocomplete, defaults to self)
- **Toast** — success and error feedback; auto-dismisses after 4 seconds
- **EmptyState** — contextual message with optional CTA when a list has no items
- **LoadingSpinner / Skeleton** — skeleton loaders for SpotGrid and AttendanceList during data fetch
- **ConfirmDialog** — used for cancellations, deactivations, and closure confirmations; shows context-specific summary and impact count
- **ErrorBoundary** — catches render errors; shows fallback UI with "Reload page" CTA

### 5.3 Page Inventory

| ID | Name | Route | Access | Purpose |
|----|------|-------|--------|---------|
| PAGE-001 | Login | /login | Unauthenticated | Employee enters company email to request a magic link |
| PAGE-002 | Check Email | /login/check-email | Unauthenticated | Confirms magic link was sent; allows resend |
| PAGE-003 | Auth Callback | /auth/callback | Unauthenticated | Validates token, creates session, redirects to home |
| PAGE-004 | Home — Book & Attend | / | UC-001, UC-002, UC-003 | Spot grid + attendance list for any date; booking entry point |
| PAGE-005 | My Bookings | /my-bookings | UC-001, UC-002, UC-003 | Personal booking history; cancel upcoming bookings |
| PAGE-006 | Spot Management | /manage/spots | UC-002 | Add, edit, deactivate spots |
| PAGE-007 | Closure Days | /manage/closures | UC-002 | Set and remove office closure dates |
| PAGE-008 | Employee Roster | /admin/employees | UC-003 | Add, import, deactivate, reactivate employees |

### 5.4 Page Specifications

#### PAGE-001: Login
- **Route:** /login
- **Access:** Unauthenticated
- **Components:** Email input, "Send Link" button, inline error message
- **Reads:** —
- **Writes:** MagicLinkToken
- **Links to:** PAGE-002
- **Key Behaviors:**
  - Email validated for format client-side before submit
  - On success → navigate to /login/check-email
  - On rejected email → inline error, no navigation

#### PAGE-002: Check Email
- **Route:** /login/check-email
- **Access:** Unauthenticated
- **Components:** Confirmation message, "Resend link" action
- **Reads:** —
- **Writes:** MagicLinkToken (on resend)
- **Links to:** PAGE-001 (resend)
- **Key Behaviors:**
  - Resend issues a new independent token; prior unused tokens remain valid until they expire
  - No countdown timer shown

#### PAGE-003: Auth Callback
- **Route:** /auth/callback
- **Access:** Unauthenticated
- **Components:** LoadingSpinner, error message on failure
- **Reads:** MagicLinkToken
- **Writes:** Session
- **Links to:** PAGE-004 (success), PAGE-001 (failure)
- **Key Behaviors:**
  - Token extracted from URL query param
  - On valid token: mark used_at, create Session, redirect to /
  - On invalid/expired: show error with "Request a new link" CTA

#### PAGE-004: Home — Book & Attend
- **Route:** /
- **Access:** UC-001, UC-002, UC-003
- **Components:** DatePicker, tab selector (Spot Grid / Attendance), SpotGrid, AttendanceList, BookingModal, daily headcount badge, Toast
- **Reads:** Spot, Booking, OfficeClosureDate, Employee
- **Writes:** Booking (create via BookingModal)
- **Links to:** PAGE-005 (Navbar)
- **Key Behaviors:**
  - Default date is today; DatePicker allows any date (past and future)
  - Spot Grid tab: grid of all active spots with status colors and occupant names
  - Attendance tab: list of employees with bookings on selected date, including past dates
  - Daily headcount badge: total confirmed bookings for selected date
  - Clicking available spot opens BookingModal; clicking booked spot shows no action
  - Office closure dates: all spots grayed, "Office closed" banner, BookingModal disabled

#### PAGE-005: My Bookings
- **Route:** /my-bookings
- **Access:** UC-001, UC-002, UC-003
- **Components:** Paginated booking list (25/page), status badge, "Cancel" button, ConfirmDialog, Toast
- **Reads:** Booking, Spot, Employee
- **Writes:** Booking (status → cancelled)
- **Links to:** PAGE-004 (Navbar)
- **Key Behaviors:**
  - Shows all bookings where authenticated employee is booked_for OR booked_by; sorted date descending
  - Cancel button visible only on bookings where date ≥ today AND status = confirmed
  - ConfirmDialog shows spot name and date before committing
  - On cancel success: row status updates to "Cancelled" without full page reload

#### PAGE-006: Spot Management
- **Route:** /manage/spots
- **Access:** UC-002 only (403 at API middleware for other roles)
- **Components:** Spot list table, "Add Spot" button, edit / deactivate / reactivate actions per row, ConfirmDialog, form modal, Toast
- **Reads:** Spot, Booking (upcoming count on deactivation)
- **Writes:** Spot, Booking (cascade on deactivation)
- **Links to:** PAGE-004 (Navbar)
- **Key Behaviors:**
  - Deactivate ConfirmDialog shows upcoming booking count
  - Reactivate button shown on deactivated spots; no side effects
  - Name and floor required; section optional

#### PAGE-007: Closure Days
- **Route:** /manage/closures
- **Access:** UC-002 only
- **Components:** Closure date list, DatePicker, reason text input, "Add Closure" / "Remove" actions, ConfirmDialog, Toast
- **Reads:** OfficeClosureDate, Booking
- **Writes:** OfficeClosureDate, Booking (cascade cancellation)
- **Links to:** PAGE-004 (Navbar)
- **Key Behaviors:**
  - Add closure: ConfirmDialog shows affected booking count
  - Remove closure: ConfirmDialog clarifies previously cancelled bookings are not restored

#### PAGE-008: Employee Roster
- **Route:** /admin/employees
- **Access:** UC-003 only
- **Components:** Employee table with role and status badges, "Add Employee" button, "Import CSV" button, deactivate / reactivate actions, form modal, CSV import preview modal, Toast
- **Reads:** Employee
- **Writes:** Employee
- **Links to:** PAGE-004 (Navbar)
- **Key Behaviors:**
  - CSV import: preview rows before confirming; rows with duplicate emails flagged in preview
  - Deactivate ConfirmDialog notes sessions are invalidated immediately
  - Role dropdown: employee, office_manager, it_admin

### 5.5 Navigation Map

```
/login               → /login/check-email (on email submit)
/login/check-email   → /auth/callback (via email link)
/auth/callback       → / (valid token) | /login (invalid token)
/                    → /my-bookings
/                    → /manage/spots (UC-002 only)
/                    → /manage/closures (UC-002 only)
/                    → /admin/employees (UC-003 only)
/my-bookings         → /
/manage/spots        → /
/manage/closures     → /
/admin/employees     → /
```

---

## 6. USER FLOWS

### Flow-01: Magic Link Login (US-001)

| Current State | User Action | System Response | Next State |
|---|---|---|---|
| Unauthenticated | Navigate to any protected route | Redirect to /login | /login |
| /login | Enter company email → click "Send Link" | Validate roster; create MagicLinkToken; send email | /login/check-email |
| /login | Enter email not in active roster | Inline error: "Email not found. Contact IT to register." | /login (error) |
| /login | Enter email of deactivated account | Inline error: "Account deactivated. Contact IT." | /login (error) |
| /login/check-email | Click "Resend link" | Create new MagicLinkToken; send new email | /login/check-email (reset) |
| email client | Click valid, unused, non-expired link | Mark token used; create 8-hour Session; redirect | / |
| email client | Click expired or already-used link | Display: "This link has expired or was already used." + CTA | /login |
| / | 8-hour session expires | Next protected API call returns 401 → redirect | /login |

### Flow-02: Browse Available Spots (US-002, US-009)

| Current State | User Action | System Response | Next State |
|---|---|---|---|
| / | Page loads (today selected) | Fetch spots + bookings; render SpotGrid: green / red with name / gray | / (SpotGrid tab) |
| / | Select different date | Fetch for new date; re-render grid | / (grid updated) |
| / | Select office closure date | All spots gray; "Office closed" banner; booking disabled | / (closure state) |
| / | Click "Attendance" tab | Fetch confirmed bookings; render AttendanceList | / (Attendance tab) |
| / (Attendance tab) | Change date | Refetch attendance | / (Attendance updated) |

### Flow-03: Book a Spot — for self or colleague (US-003)

| Current State | User Action | System Response | Next State |
|---|---|---|---|
| / (available spot) | Click spot | Open BookingModal; "Booking for" = own name; 07:00–20:00 time picker in 30-min increments | BookingModal open |
| BookingModal | Change "Booking for" → type colleague name | Autocomplete from active employee list | BookingModal (colleague selected) |
| BookingModal | Select time range → click "Confirm" | Atomic overlap check + one-per-day check; if clear → confirmed; send emails; assign confirmation_number | / (success toast; SpotGrid refreshed) |
| BookingModal | Confirm — spot taken in race | 409: "This spot was just booked. Please choose another." | / (SpotGrid refreshed, modal closed) |
| BookingModal | Confirm — colleague already booked that day | 422: "That colleague already has a booking for this date." | BookingModal (error, stays open) |
| BookingModal | Confirm — self already booked that day | 422: "You already have a booking for this date." | BookingModal (error, stays open) |
| BookingModal | Click "Cancel" | Close modal; no write | / (unchanged) |

### Flow-04: Cancel a Booking (US-005)

| Current State | User Action | System Response | Next State |
|---|---|---|---|
| /my-bookings | Click "Cancel" on upcoming confirmed booking | ConfirmDialog: "Cancel booking at [Spot] on [Date] [Time]?" | ConfirmDialog open |
| ConfirmDialog | Click "Yes, cancel" | status=cancelled; cancelled_at set; spot window released; cancellation emails sent to both parties | /my-bookings (row → "Cancelled"; success toast) |
| ConfirmDialog | Click "Keep it" | Close dialog | /my-bookings (unchanged) |
| /my-bookings | View booking with past date | No cancel button rendered; read-only | /my-bookings |

### Flow-05: View Booking History (US-006)

| Current State | User Action | System Response | Next State |
|---|---|---|---|
| Authenticated | Click "My Bookings" in Navbar | Fetch bookings (booked_for=me OR booked_by=me), date desc, 25/page | /my-bookings |
| /my-bookings | Scroll / next page | Load next 25 | /my-bookings (appended) |
| /my-bookings | No bookings | EmptyState: "Nothing booked yet. Go reserve a spot!" | /my-bookings (empty) |

### Flow-06: View Office Attendance (US-007)

| Current State | User Action | System Response | Next State |
|---|---|---|---|
| / | Click "Attendance" tab | Fetch confirmed bookings for selected date; list: name, spot, floor, time window | / (Attendance tab) |
| / (Attendance tab) | Change date | Refetch for new date | / (Attendance updated) |
| / (Attendance tab) | Date has no bookings | EmptyState: "Nobody booked for this day yet." | / (empty) |

### Flow-07: Manage Spot Inventory (US-010)

| Current State | User Action | System Response | Next State |
|---|---|---|---|
| /manage/spots | Click "Add Spot" | Open form: name (required), floor (required), section (optional) | Modal open |
| Modal (add) | Submit valid data | Create spot; refresh list; toast | /manage/spots |
| Modal (add) | Submit with blank required field | Inline validation error | Modal (error) |
| /manage/spots | Click "Edit" | Open pre-filled modal | Modal open |
| Modal (edit) | Submit changes | Update spot; refresh list | /manage/spots |
| /manage/spots | Click "Deactivate" (N upcoming bookings) | ConfirmDialog: "Deactivating [Spot] will cancel [N] upcoming bookings. Continue?" | ConfirmDialog |
| ConfirmDialog | Confirm | DB transaction: is_active=false + cancel bookings + queue emails; refresh list | /manage/spots |
| ConfirmDialog | Cancel | Close dialog | /manage/spots (unchanged) |

### Flow-08: Set Office Closure Days (US-011)

| Current State | User Action | System Response | Next State |
|---|---|---|---|
| /manage/closures | Click "Add Closure" | Open modal: DatePicker + optional reason | Modal open |
| Modal | Select date with bookings → submit | ConfirmDialog: "This will cancel [N] bookings on [Date]. Proceed?" | ConfirmDialog |
| ConfirmDialog | Confirm | DB transaction: create closure + cancel bookings + queue emails; refresh list | /manage/closures |
| Modal | Select already-closed date → submit | Inline error: "That date is already marked as closed." | Modal (error) |
| /manage/closures | Click "Remove" on closure date | ConfirmDialog: "Remove closure? Prior cancelled bookings are not restored." → confirm → delete row | /manage/closures |

### Flow-09: Admin Manage Employee Roster (US-012)

| Current State | User Action | System Response | Next State |
|---|---|---|---|
| /admin/employees | Click "Add Employee" | Open form: full name, email, department, role | Modal open |
| Modal | Submit valid unique email | Create employee as is_active=true; close; refresh; toast | /admin/employees |
| Modal | Submit duplicate email | Inline error: "This email is already registered." | Modal (error) |
| /admin/employees | Click "Import CSV" | Open file picker | Import preview modal |
| Import modal | Select valid CSV ≤ 500 rows | Preview rows; flag duplicate emails in red | Import preview modal |
| Import modal | Confirm import | Create valid rows; skip duplicates; show "X added, Y skipped" | /admin/employees |
| Import modal | Upload CSV > 500 rows | Reject: "File exceeds the 500-row limit. Split into smaller files and retry." | Import modal (error) |
| /admin/employees | Click "Deactivate" | ConfirmDialog: "Deactivate [Name]? They lose access immediately." → confirm → is_active=false; DELETE sessions | /admin/employees |
| /admin/employees | Click "Reactivate" | Confirm → is_active=true | /admin/employees |

---

## 7. CONSTRAINTS & BUSINESS RULES

### 7.1 Constraint Catalog

| ID | Category | Rule | Enforcement |
|----|----------|------|-------------|
| CON-001 | auth | Magic link token is single-use and expires in 15 minutes | Server: set used_at on first use; reject if used_at is not null or expires_at < now; return 401 |
| CON-002 | auth | Sessions expire after 8 hours | Server: validate expires_at on every protected request; return 401; client redirects to /login |
| CON-003 | auth | Deactivating an employee immediately invalidates all their active sessions | Server: DELETE FROM sessions WHERE employee_id = :id in same transaction as is_active=false |
| CON-004 | auth | Deactivated employees cannot receive magic links | Server: check is_active=true before creating MagicLinkToken; return generic error |
| CON-005 | data_integrity | booking.end_time must be strictly greater than booking.start_time | DB constraint + API validation; 422 "End time must be after start time" |
| CON-006 | data_integrity | Booking times must fall within office hours: start ≥ 07:00, end ≤ 20:00 | API validation; 422 "Booking must be within office hours (7 AM – 8 PM)" |
| CON-007 | data_integrity | Bookings cannot be created for past dates | API: compare booking.date to server-side today; 422 "Cannot book a date in the past" |
| CON-008 | data_integrity | Bookings cannot be created for a date in office_closure_dates | API: check closure table before insert; 422 "The office is closed on that date" |
| CON-009 | data_integrity | Bookings can only reference spots where is_active = true | API: check spot status before insert; 422 "This spot is no longer available" |
| CON-010 | data_integrity | Employee email is immutable after creation | API: reject PATCH to email field; 422 "Email cannot be changed. Deactivate and re-register." |
| CON-011 | concurrency | Spot+date+time overlap check runs in a serializable DB transaction; exactly one concurrent booking wins | DB: SELECT … FOR UPDATE on overlapping confirmed bookings; losing request receives 409 |
| CON-012 | concurrency | "Confirm Booking" button disabled on first click; unique idempotency key per booking attempt | Client: disable on submit; Server: return cached result for duplicate idempotency key |
| CON-013 | concurrency | Spot deactivation cascade runs in a DB transaction; failure rolls back entirely | DB transaction: UPDATE spots + UPDATE bookings + email queue inserts; full rollback on error |
| CON-014 | authorization | Booking cancellation permitted only for booked_by OR booked_for employee, or an office manager | API: compare auth.employee_id to both FK fields and check role; 403 for all others |
| CON-015 | authorization | All /manage/* routes require office_manager or it_admin role | API route middleware; 403 before handler runs |
| CON-016 | authorization | All /admin/* routes require it_admin role | API route middleware; 403 for employee and office_manager roles |
| CON-017 | authorization | My Bookings API returns only bookings where booked_for = me OR booked_by = me | API: WHERE clause scoped to authenticated employee; no override accepted |
| CON-018 | state_transition | booking.status: confirmed → cancelled only; reverse not allowed | API: reject PATCH setting status=confirmed on cancelled booking; 422 "Cancelled bookings cannot be restored. Please make a new booking." |
| CON-019 | state_transition | Employee deactivation triggers session invalidation; reactivation does not auto-issue a session | Server: on deactivate DELETE sessions; on reactivate no action — employee must request magic link |
| CON-020 | state_transition | Deactivating a spot cancels all future confirmed bookings on that spot | DB transaction (see CON-013) |
| CON-021 | limits | Each booked_for employee may have at most one confirmed booking per calendar date | Unique partial index on (booked_for_employee_id, date) WHERE status = 'confirmed'; 422 on violation |
| CON-022 | limits | Booking start and end times must be on 30-minute boundaries (:00 or :30) | API validation; 422 "Times must be on the hour or half-hour" |
| CON-023 | limits | Bookings cannot be created more than 30 days in advance | API: booking.date ≤ today + 30 days; 422 "Bookings can only be made up to 30 days ahead" |
| CON-024 | limits | My Bookings paginates at 25 rows; Attendance list at 50 rows | API: enforce LIMIT + OFFSET; client renders pagination controls |
| CON-025 | limits | CSV import accepts a maximum of 500 rows per file | API: count rows before processing; 422 "File exceeds 500-row limit" |
| CON-026 | error_recovery | All write operations surface a visible error toast on failure; no silent failures | Client: every API call catch block triggers the Toast component |
| CON-027 | error_recovery | SMTP failure on magic link send returns user-visible error; no MagicLinkToken is persisted | Server: wrap email send before DB insert; on SMTP failure return 502 "Failed to send link — please try again" |
| CON-028 | error_recovery | Cancellation email SMTP failure does not roll back the cancellation; failure logged for async retry | Server: DB cancellation write and email dispatch are decoupled; DB commits first |
| CON-029 | error_recovery | Booking creation network timeout shows a recovery message directing employee to check My Bookings | Client timeout handler: "Request timed out. Check My Bookings to see if your booking was saved before trying again." |

### 7.2 State Transition Graphs

#### Booking.status
```
confirmed ──[booked_for / booked_by / manager cancels]──▶ cancelled
cancelled ──[any restore attempt]──▶ confirmed   NOT ALLOWED
           → 422 "Cancelled bookings cannot be restored. Please make a new booking."
```

#### Employee.is_active
```
true ──[IT admin deactivates]──▶ false   (all active sessions deleted immediately)
false ──[IT admin reactivates]──▶ true   (employee must request a new magic link)
```

#### Spot.is_active
```
true ──[office manager deactivates]──▶ false   (future confirmed bookings cascade-cancelled in transaction)
false ──[office manager reactivates]──▶ true   (no side effects; spot immediately bookable)
```

#### MagicLinkToken.used_at
```
null ──[employee clicks valid link]──▶ timestamp   (one-way; token permanently consumed)
null | timestamp ──[expires_at passes]──▶ rejected  (time-based check on every redemption attempt)
```

---

## 8. EDGE CASES & ERROR HANDLING

| ID | Category | Scenario | Trigger | Expected Behavior | User Message |
|----|----------|----------|---------|-------------------|-------------|
| EC-001 | auth | Employee clicks expired or already-used magic link | GET /auth/callback with stale token | Reject; no session created | "This link has expired or was already used. Request a new one." |
| EC-002 | auth | IT admin deactivates employee who has an active browser session | PATCH employee is_active=false | Sessions deleted; next API call returns 401 | "Your account has been deactivated. Contact IT." |
| EC-003 | data_integrity | Booking submitted with end_time ≤ start_time | POST /bookings with bad times | Reject 422 | "End time must be after start time." |
| EC-004 | concurrency | Two employees race to book the same spot+date+overlapping time | Two simultaneous POST /bookings | Serializable transaction ensures exactly one succeeds | "This spot was just booked. Please choose another." |
| EC-005 | concurrency | Office closure created for a date while employee is mid-booking for that date | Closure commits before booking POST | Booking insert fails CON-008 check | "The office is closed on that date." |
| EC-006 | concurrency | Spot deactivated while employee is in BookingModal for that spot | Deactivation commits before booking POST | Booking insert fails CON-009 check | "This spot is no longer available." |
| EC-007 | concurrency | Employee double-clicks "Confirm Booking" | Two near-simultaneous POSTs with same idempotency key | Server returns cached result of first; second is no-op | (Success toast shown once; no duplicate booking) |
| EC-008 | error_recovery | Cancellation email SMTP failure | Email service unavailable during cancel | Booking cancelled in DB; failure logged for async retry; not rolled back | (No user message — cancellation succeeded; email retry is background) |
| EC-009 | limits | CSV import file contains more than 500 rows | POST /admin/employees/import | Entire file rejected before processing | "File exceeds the 500-row limit. Split into smaller files and retry." |
| EC-010 | limits | Employee tries to book more than 30 days in advance | POST /bookings with far-future date | Rejected 422 | "Bookings can only be made up to 30 days ahead." |

---

## 9. REQUIREMENTS TRACEABILITY

| FR ID | Title | Priority | Data Entities | Page | Flow |
|-------|-------|----------|---------------|------|------|
| FR-001 | Employee Magic Link Authentication | must | Employee, MagicLinkToken, Session | PAGE-001, 002, 003 | Flow-01 |
| FR-002 | Browse Available Spots and Occupant Names | must | Spot, Booking, OfficeClosureDate, Employee | PAGE-004 | Flow-02 |
| FR-003 | Book a Spot | must | Booking, Spot, Employee | PAGE-004 | Flow-03 |
| FR-004 | Booking Confirmation and Cancellation Emails | must | Booking, Employee | PAGE-004 (trigger), PAGE-005 (trigger) | Flow-03 Step 3, Flow-04 Step 2 |
| FR-005 | Employee Cancel Booking | must | Booking | PAGE-005 | Flow-04 |
| FR-006 | Employee View Booking History | must | Booking, Spot, Employee | PAGE-005 | Flow-05 |
| FR-007 | Employee View Office Attendance | must | Booking, Employee, Spot | PAGE-004 | Flow-06 |
| FR-008 | Office Manager Manage Spot Inventory | must | Spot, Booking | PAGE-006 | Flow-07 |
| FR-009 | Office Manager Set Office Closure Days | must | OfficeClosureDate, Booking | PAGE-007 | Flow-08 |
| FR-010 | Booking Day-Of Reminder Email | should | Booking, Employee | — (background job) | — (scheduled; no UI flow) |
| FR-011 | IT Admin Manage Employee Roster | must | Employee | PAGE-008 | Flow-09 |

---

## 10. IMPLEMENTATION NOTES FOR CLAUDE

> This section is addressed directly to the implementing AI agent.

### 10.1 Critical Constraints — Never Violate

- **CON-001:** Magic link tokens are single-use. The moment a token is redeemed, set `used_at` before responding. Any subsequent use of that token must return 401, even if `expires_at` has not yet passed.
- **CON-011:** The spot booking overlap check must run in a **serializable transaction** (or equivalent pessimistic lock). Never check availability and then insert in two separate non-atomic operations — this is the exact race that causes double-bookings.
- **CON-013 / CON-020:** Spot deactivation and office closure creation each cascade-cancel bookings. The cancellations and the triggering action must be a **single DB transaction**. Email queue inserts may be outside the transaction if your stack requires it, but the booking cancellations and the spot/closure change must be atomic.
- **CON-014:** Booking cancellation authorization checks **both** `booked_for_employee_id` and `booked_by_employee_id`. Checking only one is a security bug — a third employee who booked nothing should receive 403.
- **CON-018:** There is no restore-booking operation. Reject any request that sets `status = confirmed` on a cancelled booking with 422.
- **CON-021:** Enforce the one-booking-per-booked_for-per-date rule with a **unique partial index** on `(booked_for_employee_id, date) WHERE status = 'confirmed'`, not application-level checks alone. Application checks fail under concurrent load.

### 10.2 Recommended Implementation Order

1. Database schema and migrations for all 6 tables — include all indexes, constraints, and the unique partial index from CON-021
2. Authentication: magic link token generation, email send, /auth/callback processing, 8-hour session creation, session validation middleware
3. Role-based authorization middleware for /manage/* (UC-002) and /admin/* (UC-003) route groups
4. Employee roster CRUD (PAGE-008) — needed to seed test data for all other features
5. Spot inventory basic CRUD (PAGE-006) — without deactivation cascade initially
6. Core booking: create with serializable overlap detection + one-per-day constraint (FR-003, CON-011, CON-021)
7. Booking confirmation and cancellation email dispatch (FR-004)
8. SpotGrid and AttendanceList read-only display (FR-002, FR-007)
9. My Bookings page with cancellation flow (FR-005, FR-006)
10. Spot deactivation cascade and office closure cascade (CON-013, CON-020)
11. IT Admin CSV bulk import (FR-011)
12. Day-of reminder scheduled background job (FR-010 — should priority; implement last)

### 10.3 Ambiguities — Ask Before Implementing

> These were intentionally left open. Confirm with the user before writing code that depends on them.

- **Office hours** (CON-006): Default assumed is 07:00–20:00. Confirm the actual office operating hours — this directly controls which time slots appear in the BookingModal picker.
- **Booking horizon** (CON-023): Default is 30 days ahead. Confirm whether a different window is expected (e.g., 14 days, or no limit at all).
- **Day-of reminder timezone** (FR-010): "8:00 AM" — confirm whether this means server local time, a fixed UTC offset, or per-employee timezone. Timezone-aware scheduling is significantly more complex than a fixed-time cron job.
- **Day-of reminder recipients** (FR-010): Specified as booked_for employee only. Confirm whether the booked_by employee (if different) should also receive the 8 AM reminder.
- **Employee deactivation and upcoming bookings**: Deactivating an employee does not auto-cancel their upcoming bookings in this spec — their booked spots remain reserved. Confirm this is correct, or whether deactivation should also cancel all future bookings for that employee.
- **Reactivated employee with old confirmed bookings**: If an employee was deactivated with active confirmed future bookings and those were not cancelled, they resurface in My Bookings on reactivation. Confirm this is acceptable.

### 10.4 Testing Checkpoints

For each must-priority FR, verify the acceptance criteria in Section 2 before marking it implemented.

Priority automated tests to write first — these cover the highest-risk paths:

- **Double-booking race condition** (CON-011): Send two concurrent POST /bookings for the same spot+date+overlapping time; assert exactly one booking record exists in the database
- **One-per-booked_for-per-day** (CON-021): Create two bookings for the same booked_for employee on the same date; assert the second is rejected with 422
- **Magic link single-use** (CON-001): Redeem a token; attempt to redeem the same token a second time; assert 401
- **Cancellation authorization** (CON-014): Employee C attempts to cancel a booking where neither booked_for nor booked_by is Employee C; assert 403
- **Spot deactivation atomicity** (CON-013): Deactivate a spot with 3 upcoming confirmed bookings; assert all 3 are cancelled and the spot is inactive in a single operation; simulate SMTP failure and assert no partial state (all 3 cancelled or none)
- **Role enforcement** (CON-015, CON-016): Employee-role session token requests GET /manage/spots and GET /admin/employees; assert 403 on both; office_manager token requests GET /admin/employees; assert 403
- **Office closure blocks booking** (CON-008): Create an OfficeClosureDate; attempt POST /bookings for that date; assert 422
