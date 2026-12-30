> **Project:** Presco Hospital Billing
> 
> 
> **Release:** P0 MVP
> 
> **Backend:** Laravel
> 
> **Database:** MySQL
> 
> **Frontend:** Laravel Blade, HTML, CSS, JavaScript
> 
> **Document type:** Architecture, ERD, Workflow and UI Diagrams
> 
> **Status:** Proposed design — subject to requirement validation
> 

---

## Table of Contents

---

# 1. System Architecture

The application follows a Laravel modular monolith architecture.

All major modules run inside one Laravel application but are separated logically for maintainability.

```mermaid
flowchart TD
    A["Hospital Employee"] --> B["Web Browser"]
    B --> C["Laravel Blade UI"]

    C --> D["Laravel Application"]

    D --> E["Authentication"]
    D --> F["Authorization and Access Control"]
    D --> G["Patient Management"]
    D --> H["Encounter Management"]
    D --> I["Billing Engine"]
    D --> J["Payment Management"]
    D --> K["Resource Management"]
    D --> L["Reports and Audit"]

    E --> M[("MySQL Database")]
    F --> M
    G --> M
    H --> M
    I --> M
    J --> M
    K --> M
    L --> M

    D --> N["Email Service"]
    D --> O["PDF / Print Generation"]
```

### Explanation

- The employee interacts with the system through a browser.
- Blade renders the user interface.
- Laravel handles validation, business rules and database operations.
- MySQL stores hospital, patient, billing and audit information.
- Email service sends account activation and password recovery messages.
- PDF and print generation handles invoices, receipts and other documents.

---

# 2. Hospital Organization Hierarchy

A hospital can contain multiple branches, and every branch can contain multiple desks.

```mermaid
flowchart TD
    H["Hospital"]

    H --> B1["Branch A"]
    H --> B2["Branch B"]

    B1 --> D1["Registration Desk"]
    B1 --> D2["Billing Desk"]
    B1 --> D3["Cashier Desk"]

    B2 --> D4["Registration Desk"]
    B2 --> D5["Billing Desk"]
    B2 --> D6["Cashier Desk"]

    D1 --> U1["Assigned Employees"]
    D2 --> U2["Assigned Employees"]
    D3 --> U3["Assigned Employees"]
    D4 --> U4["Assigned Employees"]
    D5 --> U5["Assigned Employees"]
    D6 --> U6["Assigned Employees"]
```

### Important rules

1. One hospital can have multiple branches.
2. One branch can have multiple desks.
3. An employee belongs to exactly one hospital.
4. An employee can be assigned to multiple branches within that hospital.
5. Desk access is assigned separately from branch access.
6. A transaction must record the actual branch and desk where it was performed.

---

# 3. User Access and Authorization

The system uses role-based access control combined with branch and desk restrictions.

```mermaid
flowchart TD
    A["Employee Login"] --> B["Identify Employee"]
    B --> C["Load Assigned Roles"]
    C --> D["Load Branch Assignments"]
    D --> E["Load Desk Assignments"]

    E --> F["Check Requested Action"]

    F --> G{"Role Permission Valid?"}

    G -->|No| X["Access Denied"]
    G -->|Yes| H{"Branch Assigned?"}

    H -->|No| X
    H -->|Yes| I{"Desk Assigned?"}

    I -->|No| X
    I -->|Yes| J["Allow Action"]
```

### Authorization model

```mermaid
flowchart TD
    U["User"] --> R["Role Assignment"]
    U --> B["Branch Assignment"]
    U --> D["Desk Assignment"]

    R --> P["Predefined Permissions"]
    B --> BS["Branch Scope"]
    D --> DS["Desk Scope"]

    P --> A["Authorization Decision"]
    BS --> A
    DS --> A

    A --> X["Allow or Deny"]
```

### Predefined roles

- Hospital Administrator
- Registration / Front Desk
- Billing Executive
- Cashier
- Billing Supervisor
- Insurance / Corporate Desk
- Accounts / Finance
- Auditor / Read Only

> Role assignment, branch assignment and desk assignment are separate concepts. The exact mapping of Branch Administrator authority to the predefined roles must be finalized before implementation.
> 

---

# 4. Authentication and Session Management

## 4.1 Login workflow

```mermaid
flowchart TD
    A["Open Login Page"] --> B{"Select Login Method"}

    B -->|Username| C["Enter Username and Password"]
    B -->|Email| D["Enter Email and Password"]

    C --> E["Validate Credentials"]
    D --> E

    E --> F{"Credentials Valid?"}

    F -->|No| G["Show Login Error"]
    G --> A

    F -->|Yes| H["Check Account Status"]

    H --> I{"Account Active?"}

    I -->|No| J["Block Login"]
    I -->|Yes| K["Check Existing Session"]

    K --> L{"Another Device Active?"}

    L -->|Yes| M["Ask for Session Termination Confirmation"]
    L -->|No| N["Create New Session"]

    M --> O{"Confirmed?"}
    O -->|No| P["Keep Existing Session"]
    O -->|Yes| Q["Terminate Existing Session"]

    Q --> N
    N --> R["Load Branch and Desk Access"]
    R --> S["Open Dashboard"]
```

## 4.2 Token lifecycle

```mermaid
sequenceDiagram
    actor User
    participant UI as Browser
    participant API as Laravel Backend
    participant DB as MySQL

    User->>UI: Enter login credentials
    UI->>API: Submit credentials
    API->>DB: Validate user and account status
    DB-->>API: User details

    API->>DB: Check active session
    DB-->>API: Session status

    API->>DB: Create session and refresh token record
    API-->>UI: Access token + refresh token

    UI->>API: Request protected resource
    API->>API: Validate access token
    API-->>UI: Protected response

    Note over UI,API: Access token expires after 15 minutes

    UI->>API: Request token refresh
    API->>DB: Validate refresh token
    API->>DB: Rotate refresh token
    DB-->>API: Updated session

    API-->>UI: New access and refresh tokens

    User->>UI: Logout
    UI->>API: Logout request
    API->>DB: Revoke refresh token
    API-->>UI: Logout successful
```

### Token policy

| Token | Lifetime | Storage / handling |
| --- | --- | --- |
| Access token | 15 minutes | Secure client-side handling |
| Refresh token | 7 days | Hashed in database |
| Refresh token rotation | Every refresh | Previous token invalidated |

Additional rules:

- Refresh token reuse must be detected.
- Logout revokes the refresh token.
- Account deactivation must prevent further authenticated activity.
- Password reset revokes existing sessions.
- Only one active device session is allowed per employee.

---

# 5. Patient Registration and Encounter

A patient is a person. An encounter represents a particular hospital visit or admission.

One patient can have multiple encounters.

```mermaid
flowchart TD
    A["Patient Arrives"] --> B["Search Existing Patient"]

    B --> C{"Patient Found?"}

    C -->|Yes| D["Open Patient Profile"]
    C -->|No| E["Register New Patient"]

    E --> F["Save Patient Details"]
    F --> D

    D --> G["Create New Encounter"]

    G --> H{"Encounter Type"}

    H -->|OPD| I["Create OPD Encounter"]
    H -->|IPD| J["Create IPD Encounter"]
    H -->|Emergency| K["Create Emergency Encounter"]

    I --> L["Continue to OPD Workflow"]
    J --> M["Continue to IPD Workflow"]
    K --> N["Continue to Emergency Workflow"]
```

### Core relationship

```mermaid
erDiagram
    HOSPITALS ||--o{ PATIENTS : registers
    PATIENTS ||--o{ ENCOUNTERS : has
    BRANCHES ||--o{ ENCOUNTERS : handles
    USERS ||--o{ ENCOUNTERS : creates

    HOSPITALS {
        bigint id PK
        string name
        string hospital_code
    }

    PATIENTS {
        bigint id PK
        bigint hospital_id FK
        string patient_number
        string full_name
        date date_of_birth
        string gender
        string mobile
    }

    ENCOUNTERS {
        bigint id PK
        bigint patient_id FK
        bigint branch_id FK
        bigint created_by FK
        string encounter_number
        string encounter_type
        string status
        datetime opened_at
        datetime closed_at
    }
```

---

# 6. OPD Workflow

OPD means Outpatient Department. The patient visits the hospital without being admitted as an inpatient.

```mermaid
flowchart TD
    A["Patient Arrives"] --> B["Patient Registration / Search"]
    B --> C["Create OPD Encounter"]

    C --> D["Select Department"]
    D --> E["Select Doctor"]

    E --> F["Add Consultation / Services"]
    F --> G["Calculate Charges"]

    G --> H["Apply Authorized Discount"]
    H --> I["Generate Invoice"]

    I --> J["Collect Payment"]

    J --> K{"Payment Complete?"}

    K -->|Yes| L["Generate Receipt"]
    K -->|No| M["Check Credit Eligibility"]

    M --> N{"Credit Authorized?"}

    N -->|Yes| O["Record Outstanding Liability"]
    N -->|No| P["Keep Invoice Outstanding"]

    L --> Q["Print Documents"]
    O --> Q
    P --> Q

    Q --> R["Complete OPD Visit"]
```

### OPD screen sequence

1. Patient search or registration.
2. Encounter creation.
3. Department and doctor selection.
4. Service selection.
5. Charge calculation.
6. Invoice preview.
7. Payment collection.
8. Receipt generation.
9. Print or download.

---

# 7. IPD Workflow

IPD means Inpatient Department. The patient is admitted to the hospital.

```mermaid
flowchart TD
    A["Patient Arrives"] --> B["Patient Registration / Search"]
    B --> C["Create IPD Encounter"]

    C --> D["Select Ward"]
    D --> E["Select Room / Bed"]

    E --> F["Check Bed Availability"]

    F --> G{"Bed Available?"}

    G -->|No| H["Show Unavailable / Locked Bed"]
    H --> E

    G -->|Yes| I["Acquire Temporary Lock"]

    I --> J["Confirm Admission"]

    J --> K["Create Bed Stay"]
    K --> L["Mark Bed Occupied"]

    L --> M["Capture Hospital Charges"]

    M --> N["Consultation / Procedures / Medicines / Services"]
    N --> O["Update Running Bill"]

    O --> P{"Discharge Initiated?"}

    P -->|No| M
    P -->|Yes| Q["Review Charges"]

    Q --> R["Calculate Final Bill"]
    R --> S["Collect Payment / Record Outstanding"]
    S --> T["Generate Final Invoice and Receipt"]
    T --> U["Discharge Patient"]
    U --> V["Release Bed"]
```

### IPD billing components

- Admission charges.
- Bed and room charges.
- Doctor consultation.
- Nursing and other service charges.
- Procedures.
- Package charges.
- Other authorized hospital charges.
- Advances and deposits.
- Final settlement.

> The exact charge-capture sources and any automatic recurring charge rules must be validated against the approved requirements.
> 

---

# 8. Billing and Invoice Lifecycle

The billing system must distinguish between a draft, a posted invoice and a financial adjustment.

```mermaid
stateDiagram-v2
    [*] --> Draft

    Draft --> Draft: Add or edit bill items
    Draft --> Cancelled: Cancel with reason
    Draft --> Posted: Validate and post

    Posted --> PartiallyPaid: Partial payment
    Posted --> Paid: Full payment
    Posted --> Outstanding: No payment

    PartiallyPaid --> Paid: Remaining payment
    PartiallyPaid --> Outstanding: Balance remains

    Outstanding --> PartiallyPaid: Payment received
    Outstanding --> Paid: Full settlement

    Paid --> AdjustmentPending: Correction requested
    Outstanding --> AdjustmentPending: Correction requested
    PartiallyPaid --> AdjustmentPending: Correction requested

    AdjustmentPending --> Adjusted: Authorized adjustment
    AdjustmentPending --> Posted: Adjustment rejected

    Cancelled --> [*]
```

### Invoice posting sequence

```mermaid
sequenceDiagram
    actor Employee
    participant UI as Billing UI
    participant Billing as Billing Service
    participant DB as MySQL
    participant Audit as Audit Service

    Employee->>UI: Submit invoice
    UI->>Billing: Post invoice request

    Billing->>Billing: Validate bill items
    Billing->>Billing: Calculate totals

    Billing->>DB: Begin database transaction
    Billing->>DB: Lock relevant records
    Billing->>DB: Create invoice
    Billing->>DB: Create invoice lines
    Billing->>DB: Create patient/payer liabilities
    Billing->>DB: Save document sequence

    Billing->>Audit: Record invoice posting
    Billing->>DB: Commit transaction

    Billing-->>UI: Invoice number and totals
    UI-->>Employee: Show posted invoice
```

### Important financial rules

- A posted invoice must not be silently edited.
- Corrections must use an authorized adjustment, reversal or credit note process.
- Invoice numbers must be unique within the defined document sequence scope.
- The invoice total must reconcile with its line items, discounts and taxes.
- Outstanding amounts should be derived from liabilities and financial allocations rather than manually overwritten balances.

---

# 9. Payment and Allocation

A receipt records money collected. A payment allocation records which liability that money settles.

These are different concepts.

```mermaid
flowchart TD
    A["Posted Invoice"] --> B["Create Liability"]

    B --> C["Patient Liability"]
    B --> D["Payer / Corporate Liability"]

    E["Collect Money"] --> F["Create Receipt"]

    F --> G["Select Payment Mode"]
    G --> H["Cash / Card / UPI / Other"]

    H --> I["Payment Allocation"]

    I --> J["Allocate to Patient Liability"]
    I --> K["Allocate to Payer Liability"]

    J --> L["Update Derived Outstanding"]
    K --> L

    L --> M{"Liability Settled?"}

    M -->|Yes| N["Mark Paid"]
    M -->|No| O["Mark Partially Paid / Outstanding"]
```

### Split payment example

Suppose the invoice total is ₹10,000.

- Cash: ₹2,000
- UPI: ₹3,000
- Card: ₹5,000

```mermaid
flowchart TD
    A["Invoice ₹10,000"] --> B["Receipt ₹10,000"]

    B --> C["Cash ₹2,000"]
    B --> D["UPI ₹3,000"]
    B --> E["Card ₹5,000"]

    C --> F["Payment Allocation"]
    D --> F
    E --> F

    F --> G["Liability Settled ₹10,000"]
```

### Advance / deposit handling

```mermaid
flowchart TD
    A["Patient Pays Advance"] --> B["Create Advance Receipt"]
    B --> C["Store Unallocated Amount"]

    C --> D["Future Invoice Created"]
    D --> E["Apply Advance"]

    E --> F["Create Payment Allocation"]
    F --> G["Reduce Outstanding Liability"]
```

> Do not count the same money twice. A receipt records collection, while an allocation records application of that collection.
> 

---

# 10. Refund and Credit Note Workflow

A refund and a credit note are not the same operation.

- A credit note reduces the amount owed.
- A refund returns money to the patient or payer.

```mermaid
flowchart TD
    A["Correction / Refund Request"] --> B["Select Invoice"]

    B --> C["Enter Reason"]
    C --> D["Select Bill Items / Amount"]

    D --> E["Submit Request"]

    E --> F["Supervisor / Authorized Approval"]

    F --> G{"Approved?"}

    G -->|No| H["Reject Request"]
    G -->|Yes| I{"Correction Type"}

    I -->|Reduce Invoice Liability| J["Create Credit Note"]
    I -->|Return Collected Money| K["Create Refund"]

    J --> L["Update Derived Liability"]
    K --> M["Record Refund Payment"]

    L --> N["Audit Record"]
    M --> N

    N --> O["Generate Supporting Document"]
```

### Example: Extra medicine added by mistake

```mermaid
sequenceDiagram
    actor Pharmacist
    actor Supervisor
    participant Billing
    participant DB as MySQL

    Pharmacist->>Billing: Report incorrect medicine charge
    Billing->>DB: Retrieve posted invoice

    Pharmacist->>Billing: Request correction with reason
    Billing->>Supervisor: Send adjustment request

    Supervisor->>Billing: Review request
    Supervisor->>Billing: Approve correction

    Billing->>DB: Create credit note / reversal record
    Billing->>DB: Update derived liability
    Billing->>DB: Record audit event

    Billing-->>Pharmacist: Show corrected financial position
```

> The original posted invoice should remain traceable. The system should preserve the original transaction and record the correction as a separate financial event.
> 

---

# 11. Resource Allocation and Locking

Resources such as beds must not be allocated to two patients at the same time.

A temporary lock prevents two employees from simultaneously allocating the same resource.

```mermaid
flowchart TD
    A["Employee Selects Bed"] --> B["Check Current Availability"]

    B --> C{"Available?"}

    C -->|No| D["Show Unavailable"]
    C -->|Yes| E["Attempt Atomic Lock"]

    E --> F{"Lock Acquired?"}

    F -->|No| D
    F -->|Yes| G["Show Temporary Reservation"]

    G --> H["Employee Completes Admission"]

    H --> I{"Admission Successful?"}

    I -->|Yes| J["Convert to Official Bed Allocation"]
    I -->|No| K["Release Temporary Lock"]

    G --> L{"5 Minutes Expired?"}

    L -->|Yes| M["Expire Lock"]
    L -->|No| H

    J --> N["Bed Occupied"]
    K --> O["Bed Available"]
    M --> O
```

### Locking rules

1. The backend must acquire the lock atomically.
2. The database must prevent duplicate active allocations.
3. A temporary lock expires after five minutes of inactivity.
4. Active work may renew the lock.
5. Successful admission converts the temporary lock into an official allocation.
6. Cancellation releases the lock.
7. Availability must be checked again before final allocation.

> A database transaction should not remain open while an employee is filling out a form. Use a persisted temporary lock with expiry and atomic acquisition.
> 

---

# 12. Desk Switching and Draft Management

An employee can switch between authorized desks without logging out.

However, an unfinished transaction must retain its original desk context.

```mermaid
flowchart TD
    A["Employee Working at Desk A"] --> B["Starts Billing Draft"]

    B --> C["Employee Selects Desk B"]

    C --> D{"Unfinished Draft Exists?"}

    D -->|No| E["Switch to Desk B"]
    D -->|Yes| F["Show Warning"]

    F --> G{"Confirm Desk Switch?"}

    G -->|No| H["Remain at Desk A"]
    G -->|Yes| I["Preserve Draft Under Desk A"]

    I --> J["Switch to Desk B"]

    J --> K["Employee Continues Work at Desk B"]
```

### Draft rules

- A draft belongs to its creator and original desk.
- Switching desks does not transfer draft ownership.
- Multiple drafts are allowed.
- A draft can be cancelled only by its creator.
- Cancellation requires a reason and audit record.
- A cancelled draft cannot be resumed.
- No automatic draft expiry is applied in P0.
- If the creator is deactivated or soft-deleted, the draft remains preserved under the current policy.

---

# 13. Database ERD — Organization and Users

This diagram describes the hospital, branch, desk, employee and role relationships.

```mermaid
erDiagram
    HOSPITALS ||--o{ BRANCHES : contains
    BRANCHES ||--o{ DESKS : contains
    HOSPITALS ||--o{ USERS : employs

    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned

    USERS ||--o{ USER_BRANCHES : assigned
    BRANCHES ||--o{ USER_BRANCHES : includes

    USERS ||--o{ USER_DESKS : assigned
    DESKS ||--o{ USER_DESKS : includes

    USERS ||--o{ USER_SESSIONS : owns

    HOSPITALS {
        bigint id PK
        string name
        string hospital_code UK
        string status
    }

    BRANCHES {
        bigint id PK
        bigint hospital_id FK
        string branch_code
        string name
        string status
    }

    DESKS {
        bigint id PK
        bigint branch_id FK
        string desk_code
        string name
        string status
    }

    USERS {
        bigint id PK
        bigint hospital_id FK
        string employee_id
        string username UK
        string email
        string password_hash
        string status
    }

    ROLES {
        bigint id PK
        string name UK
        string description
    }

    USER_ROLES {
        bigint id PK
        bigint user_id FK
        bigint role_id FK
    }

    USER_BRANCHES {
        bigint id PK
        bigint user_id FK
        bigint branch_id FK
    }

    USER_DESKS {
        bigint id PK
        bigint user_id FK
        bigint desk_id FK
    }

    USER_SESSIONS {
        bigint id PK
        bigint user_id FK
        string refresh_token_hash
        datetime expires_at
        datetime revoked_at
    }
```

### Database constraints

- `hospital_code` must be unique.
- Employee ID must be unique within a hospital.
- Username must be globally unique if global username login is retained.
- A user must not be assigned to a branch belonging to another hospital.
- A desk assignment must belong to an authorized branch in the same hospital.
- Duplicate user-role and user-branch assignments must be prevented.

---

# 14. Database ERD — Patients and Encounters

```mermaid
erDiagram
    HOSPITALS ||--o{ PATIENTS : registers
    PATIENTS ||--o{ ENCOUNTERS : has

    BRANCHES ||--o{ ENCOUNTERS : handles
    USERS ||--o{ ENCOUNTERS : creates

    ENCOUNTERS ||--o| OPD_DETAILS : contains
    ENCOUNTERS ||--o| IPD_DETAILS : contains

    DEPARTMENTS ||--o{ OPD_DETAILS : serves
    DOCTORS ||--o{ OPD_DETAILS : attends

    PATIENTS {
        bigint id PK
        bigint hospital_id FK
        string patient_number
        string full_name
        date date_of_birth
        string gender
        string mobile
    }

    ENCOUNTERS {
        bigint id PK
        bigint patient_id FK
        bigint branch_id FK
        bigint created_by FK
        string encounter_number
        string encounter_type
        string status
        datetime opened_at
        datetime closed_at
    }

    OPD_DETAILS {
        bigint id PK
        bigint encounter_id FK
        bigint department_id FK
        bigint doctor_id FK
    }

    IPD_DETAILS {
        bigint id PK
        bigint encounter_id FK
        datetime admitted_at
        datetime discharged_at
        string admission_status
    }

    DEPARTMENTS {
        bigint id PK
        bigint hospital_id FK
        string name
        string status
    }

    DOCTORS {
        bigint id PK
        bigint hospital_id FK
        bigint department_id FK
        string name
        string registration_number
    }
```

### Relationship explanation

- One patient can have many encounters.
- Every encounter belongs to one patient.
- An encounter belongs to a branch.
- OPD and IPD details extend the common encounter record.
- A patient should not be duplicated simply because they visit another branch of the same hospital.

---

# 15. Database ERD — Hospital Resources

```mermaid
erDiagram
    BRANCHES ||--o{ WARDS : contains
    WARDS ||--o{ ROOMS : contains
    ROOMS ||--o{ BEDS : contains

    ENCOUNTERS ||--o{ BED_STAYS : has
    BEDS ||--o{ BED_STAYS : allocated

    BEDS ||--o{ RESOURCE_LOCKS : protected_by
    USERS ||--o{ RESOURCE_LOCKS : acquires

    WARDS {
        bigint id PK
        bigint branch_id FK
        string name
        string status
    }

    ROOMS {
        bigint id PK
        bigint ward_id FK
        string room_number
        string room_type
    }

    BEDS {
        bigint id PK
        bigint room_id FK
        string bed_number
        string status
    }

    BED_STAYS {
        bigint id PK
        bigint bed_id FK
        bigint encounter_id FK
        datetime admitted_at
        datetime released_at
        string status
    }

    RESOURCE_LOCKS {
        bigint id PK
        string resource_type
        bigint resource_id
        bigint user_id FK
        string lock_token
        datetime expires_at
        datetime released_at
    }
```

> **Implementation note:** A polymorphic `resource_type` and `resource_id` pair cannot have a normal foreign key to every resource table. The final lock implementation must use an appropriate database-enforced uniqueness strategy or dedicated resource lock records. The diagram is conceptual.
> 

### Bed occupancy rule

A bed is occupied when an active bed stay exists. Avoid using a manually updated bed status as the only source of truth for occupancy.

---

# 16. Database ERD — Billing and Payments

```mermaid
erDiagram
    ENCOUNTERS ||--o{ BILLING_DRAFTS : has
    BILLING_DRAFTS ||--o{ BILLING_DRAFT_LINES : contains

    ENCOUNTERS ||--o{ INVOICES : generates
    INVOICES ||--|{ INVOICE_LINES : contains

    INVOICES ||--|{ INVOICE_LIABILITIES : creates

    INVOICES ||--o{ RECEIPTS : may_receive
    RECEIPTS ||--|{ RECEIPT_MODES : uses

    RECEIPTS ||--o{ PAYMENT_ALLOCATIONS : allocated
    INVOICE_LIABILITIES ||--o{ PAYMENT_ALLOCATIONS : settled_by

    INVOICES ||--o{ CREDIT_NOTES : adjusted_by
    INVOICES ||--o{ REFUNDS : refunded_by

    ENCOUNTERS {
        bigint id PK
        string encounter_number
    }

    BILLING_DRAFTS {
        bigint id PK
        bigint encounter_id FK
        bigint created_by FK
        bigint branch_id FK
        bigint desk_id FK
        string status
    }

    BILLING_DRAFT_LINES {
        bigint id PK
        bigint billing_draft_id FK
        string description
        decimal quantity
        decimal unit_price
        decimal line_total
    }

    INVOICES {
        bigint id PK
        bigint encounter_id FK
        string invoice_number UK
        decimal subtotal
        decimal discount_total
        decimal tax_total
        decimal grand_total
        string status
        datetime posted_at
    }

    INVOICE_LINES {
        bigint id PK
        bigint invoice_id FK
        bigint service_id FK
        string description
        decimal quantity
        decimal unit_price
        decimal discount
        decimal tax
        decimal line_total
    }

    INVOICE_LIABILITIES {
        bigint id PK
        bigint invoice_id FK
        string liable_party_type
        bigint liable_party_id
        decimal amount
    }

    RECEIPTS {
        bigint id PK
        bigint invoice_id FK
        string receipt_number UK
        decimal amount
        string status
        datetime collected_at
    }

    RECEIPT_MODES {
        bigint id PK
        bigint receipt_id FK
        string payment_mode
        decimal amount
        string reference_number
    }

    PAYMENT_ALLOCATIONS {
        bigint id PK
        bigint receipt_id FK
        bigint invoice_liability_id FK
        decimal allocated_amount
    }

    CREDIT_NOTES {
        bigint id PK
        bigint invoice_id FK
        string credit_note_number
        decimal amount
        string reason
        string status
    }

    REFUNDS {
        bigint id PK
        bigint invoice_id FK
        string refund_number
        decimal amount
        string refund_mode
        string reason
        string status
    }
```

### Billing data rules

1. An invoice can contain multiple invoice lines.
2. An invoice can create multiple liabilities, such as patient and corporate payer liabilities.
3. A receipt can contain multiple payment modes.
4. A receipt can be allocated across multiple liabilities.
5. A liability can receive multiple allocations.
6. Credit notes and refunds must be separately traceable.
7. Draft billing records are not posted invoices.
8. Posted invoices must not be overwritten to hide historical changes.

---

# 17. Database ERD — Audit and Documents

```mermaid
erDiagram
    HOSPITALS ||--o{ AUDIT_LOGS : owns
    USERS ||--o{ AUDIT_LOGS : performs

    HOSPITALS ||--o{ DOCUMENT_SEQUENCES : configures
    BRANCHES ||--o{ DOCUMENT_SEQUENCES : scopes

    USERS ||--o{ ACTIVATION_PINS : receives
    USERS ||--o{ PASSWORD_RESET_OTPS : receives
    USERS ||--o{ EMAIL_DELIVERY_LOGS : triggers

    HOSPITALS {
        bigint id PK
        string name
    }

    USERS {
        bigint id PK
        string username
    }

    AUDIT_LOGS {
        bigint id PK
        bigint hospital_id FK
        bigint user_id FK
        string action
        string entity_type
        bigint entity_id
        text reason
        json old_values
        json new_values
        datetime created_at
    }

    DOCUMENT_SEQUENCES {
        bigint id PK
        bigint hospital_id FK
        bigint branch_id FK
        string document_type
        string prefix
        bigint next_number
    }

    ACTIVATION_PINS {
        bigint id PK
        bigint user_id FK
        string pin_hash
        datetime expires_at
        datetime used_at
    }

    PASSWORD_RESET_OTPS {
        bigint id PK
        bigint user_id FK
        string otp_hash
        datetime expires_at
        datetime used_at
    }

    EMAIL_DELIVERY_LOGS {
        bigint id PK
        bigint user_id FK
        string email_type
        string status
        int retry_count
        datetime sent_at
    }
```

### Audit requirements

Audit important events such as:

- Login and logout.
- Account activation and deactivation.
- Role and access assignment changes.
- Patient registration and updates.
- Encounter creation and closure.
- Invoice posting.
- Payment collection.
- Credit notes and refunds.
- Resource allocation and release.
- Draft cancellation.
- Day-end closing.

Audit records should preserve who performed the action, what changed, when it happened and the reason where required.

---

# 18. Application Navigation Structure

```mermaid
flowchart TD
    A["Presco Hospital Billing"] --> B["Dashboard"]

    A --> C["Patient Management"]
    A --> D["Encounters"]
    A --> E["Billing"]
    A --> F["Payments"]
    A --> G["Hospital Masters"]
    A --> H["Reports"]
    A --> I["Administration"]

    C --> C1["Patient Search"]
    C --> C2["Register Patient"]
    C --> C3["Patient Profile"]

    D --> D1["OPD"]
    D --> D2["IPD"]
    D --> D3["Emergency"]

    E --> E1["OPD Billing"]
    E --> E2["IPD Running Bill"]
    E --> E3["Final Bill"]
    E --> E4["Invoice Search"]

    F --> F1["Collect Payment"]
    F --> F2["Advance / Deposit"]
    F --> F3["Refunds"]
    F --> F4["Credit Notes"]

    G --> G1["Departments"]
    G --> G2["Doctors"]
    G --> G3["Wards / Rooms / Beds"]
    G --> G4["Services / Tariffs"]
    G --> G5["Payers"]

    H --> H1["Daily Collection"]
    H --> H2["Outstanding"]
    H --> H3["Refund Report"]
    H --> H4["Day-End Report"]

    I --> I1["Employees"]
    I --> I2["Branches"]
    I --> I3["Desks"]
    I --> I4["Roles and Access"]
    I --> I5["Audit Logs"]
```

---

# 19. UI Workflow — OPD Patient Journey

```mermaid
flowchart TD
    A["Dashboard"] --> B["Patient Search"]

    B --> C["Patient Profile"]
    C --> D["Create OPD Encounter"]

    D --> E["Select Department"]
    E --> F["Select Doctor"]

    F --> G["Add Services"]
    G --> H["Review Bill"]

    H --> I["Confirm Invoice"]
    I --> J["Payment Screen"]

    J --> K["Select Payment Mode"]
    K --> L["Confirm Payment"]

    L --> M["Receipt Preview"]
    M --> N["Print Receipt"]

    N --> O["Encounter Summary"]
```

### Suggested screen structure

**Screen 1 — Patient Search**

- Search by patient number.
- Search by name.
- Search by mobile number.
- Register new patient.

**Screen 2 — Patient Profile**

- Patient details.
- Previous encounters.
- Current encounter status.
- Create encounter action.

**Screen 3 — OPD Encounter**

- Department.
- Doctor.
- Visit date.
- Encounter details.

**Screen 4 — Billing**

- Service list.
- Quantity.
- Rate.
- Discount.
- Tax.
- Total.

**Screen 5 — Payment**

- Amount payable.
- Payment mode.
- Split payment entries.
- Outstanding amount.

---

# 20. UI Workflow — IPD Patient Journey

```mermaid
flowchart TD
    A["Dashboard"] --> B["Patient Search / Registration"]

    B --> C["Create IPD Encounter"]
    C --> D["Admission Details"]

    D --> E["Ward Selection"]
    E --> F["Room Selection"]
    F --> G["Bed Selection"]

    G --> H["Confirm Bed Availability"]
    H --> I["Acquire Temporary Lock"]

    I --> J["Confirm Admission"]
    J --> K["IPD Patient Dashboard"]

    K --> L["Capture Charges"]
    L --> M["Running Bill"]

    M --> N["Discharge Review"]
    N --> O["Final Bill"]

    O --> P["Payment / Settlement"]
    P --> Q["Discharge Summary"]
```

### Suggested IPD dashboard

The IPD dashboard should display:

- Patient details.
- Admission number.
- Ward, room and bed.
- Admission date.
- Attending doctor.
- Running bill total.
- Advances received.
- Outstanding amount.
- Charge history.
- Discharge status.

---

# 21. UI Workflow — Day-End Closing

```mermaid
flowchart TD
    A["Cashier Opens Day-End Closing"] --> B["Select Branch and Desk"]

    B --> C["Retrieve Collection Records"]
    C --> D["Calculate Collection by Mode"]

    D --> E["Cash"]
    D --> F["Card"]
    D --> G["UPI"]
    D --> H["Other Modes"]

    E --> I["Expected Collection"]
    F --> I
    G --> I
    H --> I

    I --> J["Enter Actual Cash Count"]

    J --> K["Compare Expected and Actual"]

    K --> L{"Difference Exists?"}

    L -->|Yes| M["Enter Difference Reason"]
    L -->|No| N["Review Closing Summary"]

    M --> N
    N --> O["Submit Closing"]

    O --> P["Supervisor Review if Required"]
    P --> Q["Close Desk / Shift"]
    Q --> R["Generate Day-End Report"]
```

### Day-end closing should show

- Opening balance, if applicable.
- Total cash collection.
- Total card collection.
- Total UPI collection.
- Other payment modes.
- Refunds.
- Voids and reversals.
- Expected cash.
- Actual cash.
- Difference.
- Difference reason.
- Employee and desk details.

> The exact cash reconciliation formula and supervisor approval rules must be confirmed before implementation.
> 

---

# 22. Core Data Integrity Rules

The following rules must be enforced in the application and, where possible, at the database level.

| Area | Rule |
| --- | --- |
| Hospital | Hospital code must be unique. |
| Employee | Employee ID unique within hospital. |
| Username | Globally unique if used as a global login identifier. |
| Branch | Branch must belong to the user's hospital. |
| Desk | Desk must belong to an authorized branch. |
| Patient | Patient belongs to one hospital. |
| Encounter | Encounter belongs to one patient and one branch. |
| Invoice | Posted invoice must be immutable. |
| Invoice line | Line totals must reconcile with invoice totals. |
| Receipt | Receipt records collected money. |
| Allocation | Allocation cannot exceed the available receipt or liability balance. |
| Refund | Refund must reference an authorized financial transaction. |
| Credit note | Credit note must reference the invoice being adjusted. |
| Bed | Only one active allocation per bed at a time. |
| Draft | Draft ownership and original desk context must be preserved. |
| Audit | Important financial and administrative actions must be logged. |

---

# 23. Implementation Notes

## 23.1 Database transaction boundaries

Use database transactions for operations that must succeed or fail together, especially:

- Invoice posting.
- Receipt creation and payment allocation.
- Credit note posting.
- Refund processing.
- Bed allocation.
- Document number generation.
- User session creation and replacement.

## 23.2 Financial calculations

Use a consistent decimal precision for money. Do not use floating-point arithmetic for financial totals.

A typical invoice calculation is:

```
Subtotal = Sum of line amounts

Taxable Amount = Subtotal - Discount

Grand Total = Taxable Amount + Tax

Outstanding = Total Liability - Valid Payment Allocations - Valid Credits
```

The final calculation must also account for the approved tax and discount rules.

## 23.3 Database design principles

- Use foreign keys for normal relational relationships.
- Add indexes to frequently searched fields.
- Add unique constraints to identifiers.
- Use soft deletion only where historical references must remain.
- Never reuse employee IDs or usernames after soft deletion.
- Preserve financial history.
- Store audit events separately from mutable business records.
- Use database transactions for financial and resource allocation operations.
- Use server-side authorization for every protected action.

---

# 24. Design Status and Open Decisions

These diagrams represent the proposed P0 architecture. Before creating final migrations, validate the following:

1. Final mapping of Branch Administrator authority to the eight predefined roles.
2. Whether username uniqueness is global or hospital-scoped.
3. Exact invoice numbering scope: hospital or branch.
4. Final patient and payer liability rules.
5. Final tax and discount calculation rules.
6. Exact resource lock implementation for MySQL.
7. Day-end closing and approval rules.
8. Final handling of drafts when their creator is deactivated or deleted.
9. MySQL version and supported database constraints.
10. Final screen-level field requirements.

**Important:** Do not treat illustrative values, sample wireframes or conceptual ERD relationships as approved production requirements until they have been reviewed and confirmed.

---