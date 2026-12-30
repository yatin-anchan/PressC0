# Product Requirements Document (PRD) — P0 MVP

| Document field | Details |
| --- | --- |
| Product | Presco Hospital Billing |
| Version | 1.0 - P0 MVP |
| Status | Draft for review and approval |
| Technology | Laravel + MySQL |
| UI architecture | Laravel Blade, server-rendered |
| Deployment | Local development environment |
| Currency | INR (₹) |
| Primary objective | Deliver a functional hospital billing workflow with reliable financial records, access control and auditability |

---

# 1. Product Overview

## 1.1 Purpose

Presco Hospital Billing is a hospital billing management system intended to manage patient registration, OPD and IPD billing, resource allocation, payments, advances, refunds, payer balances and financial reporting.

The system must provide a connected workflow between:

- Registration and front desk.
- Billing department.
- Cash counter.
- IPD billing desk.
- Insurance and corporate desk.
- Accounts and finance.
- Hospital administration.

The application must support the complete billing lifecycle, from patient registration to invoice generation, payment collection, settlement and financial closure.

## 1.2 Product Objectives

1. Maintain a centralized patient and encounter record.
2. Support OPD, IPD and emergency billing.
3. Maintain configurable hospital, branch and desk access.
4. Prevent unauthorized access to financial and patient records.
5. Maintain accurate invoices, receipts, deposits and outstanding balances.
6. Prevent duplicate financial postings.
7. Support concurrent resource allocation without allocating the same resource twice.
8. Maintain a comprehensive audit trail.
9. Generate accurate financial reports and printable documents.

## 1.3 P0 Success Criteria

The P0 application is accepted when:

- All mandatory workflows operate end to end.
- Financial calculations reconcile correctly.
- Users cannot access unauthorized hospitals, branches or desks.
- Duplicate posting and allocation are prevented.
- Resource allocation is concurrency-safe.
- Posted financial documents cannot be silently modified.
- Reports reconcile with their underlying transactions.
- The application can be installed and demonstrated using synthetic data.

---

# 2. Scope

## 2.1 Included in P0

| Module | Included functionality |
| --- | --- |
| Authentication | Login, activation, password recovery, sessions |
| User management | Account creation, bulk import, roles, assignments, deactivation and deletion |
| Organization management | Hospitals, branches and desks |
| Patient management | Registration, search and duplicate detection |
| Encounter management | OPD, IPD and emergency |
| Master management | Departments, doctors, wards, beds, services, tariffs and payers |
| Resource allocation | Bed, ward capacity and doctor scheduling |
| OPD billing | Drafts, service charges, invoices and collections |
| IPD billing | Running bill, deposits, charge capture and final bill |
| Package billing | Package inclusions, exclusions and extra charges |
| Payments | Cash, UPI, card, bank transfer, cheque and split payments |
| Advances | Deposit collection, allocation and refunds |
| Credit | Authorized patient and payer outstanding |
| Corrections | Credit notes, reversals and refunds |
| Counter management | Opening, closing and reconciliation |
| Reporting | Billing, collection, outstanding, advance and audit reports |
| Printing | Invoices, receipts, estimates and correction documents |
| Audit | User actions and financial transaction history |

## 2.2 Excluded from P0

The following are outside the initial MVP:

- Automated insurer adjudication.
- NHCX claims submission.
- Full general ledger accounting.
- Clinical EMR functionality.
- Real payment gateway integration.
- Advanced TPA claims automation.
- Sophisticated recurring charge automation.
- Advanced financial analytics.
- Complex external system integrations.

Local simulated events and prototype payer billing are included where required.

---

# 3. Organization and Access Hierarchy

## 3.1 Organization Structure

The system must support multiple independent hospitals.

Each hospital can contain multiple branches, and each branch can contain multiple desks.

```mermaid
flowchart TD
    A[Presco Billing Platform]
    A --> H1[Hospital A]
    A --> H2[Hospital B]

    H1 --> B1[Branch A1]
    H1 --> B2[Branch A2]

    B1 --> D1[Registration Desk]
    B1 --> D2[Billing Desk]
    B1 --> D3[Cash Counter]

    B2 --> D4[IPD Billing Desk]
    B2 --> D5[Cash Counter]
```

## 3.2 Hospital Isolation

- Every employee account belongs to exactly one hospital.
- A user cannot access another hospital's data.
- Every business record must carry the relevant hospital scope.
- Cross-hospital access must be denied at the backend.
- Hiding information in the UI is not sufficient authorization.
- Direct URL and API access must also enforce isolation.

## 3.3 Branch Assignment

- A user may be assigned to multiple branches within their hospital.
- Access is restricted to explicitly assigned branches.
- Branch access is independent of employee role.
- Users can switch between authorized branches without logging out.
- The backend must validate the active branch for every relevant request.

## 3.4 Desk Assignment

- Users are normally assigned to specific desks.
- Authorized supervisors may grant additional desk access.
- Branch membership does not automatically grant access to every desk.
- Users can switch between their authorized desks inside the application.
- Every transaction records the actual branch and desk used.

## 3.5 Administrative Authority

Two administrative authority levels are required:

| Authority | Scope |
| --- | --- |
| Hospital Administrator | All branches and desks within their hospital |
| Branch Administrator | Assigned branch only |

A Branch Administrator cannot manage or view another branch outside their authorized scope.

Both authority levels may create, deactivate, reactivate and soft-delete employee accounts within their permitted scope.

---

# 4. User Management and Roles

## 4.1 Fixed Roles

P0 uses the following predefined roles:

1. Hospital Administrator.
2. Branch Administrator
3. Registration / Front Desk.
4. Billing Executive.
5. Cashier.
6. Billing Supervisor.
7. Insurance / Corporate Desk.
8. Accounts / Finance.
9. Auditor / Read Only.

Role permissions are predefined. P0 does not support custom roles or permission customization.

## 4.2 Multiple Roles

- An employee has one primary role.
- An employee may have additional approved roles.
- Effective permissions are combined from assigned roles.
- Role assignment is audited.
- Role assignment does not automatically grant branch or desk access.

## 4.3 Account Creation

Only authorized administrators can create accounts.

Account creation supports:

- Individual employee creation.
- Bulk employee creation through Excel or CSV.

Bulk import workflow:

```mermaid
flowchart TD
    A[Upload Excel or CSV]
    B[Validate file and columns]
    C[Show import preview]
    D[Separate valid and invalid records]
    E[Administrator selects valid records]
    F[Confirm import]
    G[Create employee accounts]
    H[Send activation emails]
    A --> B --> C --> D --> E --> F --> G --> H
```

Invalid rows must show meaningful validation errors. Valid records may be imported without requiring every invalid row to be corrected.

Suggested import fields, pending final confirmation:

- Employee ID.
- Full name.
- Email.
- Mobile number.
- Primary role.
- Additional roles.
- Branch assignment.
- Desk assignment.
- Department.

## 4.4 Username Generation

Username format:

`{HOSPITAL_CODE}-EMP{EMPLOYEE_ID}`

Example:

`PRESCO01-EMP1025`

Rules:

- Hospital code must be unique.
- Employee ID must be unique within the hospital.
- Generated username must not conflict with an existing username.
- Username cannot be reused after account deletion.

## 4.5 Account Activation

When an administrator creates an account:

1. Generate an eight-character alphanumeric activation PIN.
2. Store the PIN securely as a hash.
3. Send username and PIN to the registered employee email.
4. Employee enters username and PIN.
5. Employee creates their password.
6. Account becomes active.

Activation PIN rules:

- Valid for six hours.
- Single-use.
- Invalidated immediately after successful activation.
- Rate-limited against repeated attempts.
- Expired PINs cannot activate an account.
- A newly generated PIN starts a new six-hour validity period.

## 4.6 Email Delivery

Email dispatch must use background processing.

Delivery states:

- Pending.
- Processing.
- Sent.
- Failed.
- Retry Pending.

The Sent status means the email provider accepted the message; it does not guarantee that the recipient received or read it.

Failed messages support automatic and manual retries.

Retrying an email must not create another employee account.

Email retry and PIN regeneration are separate operations. Retrying an expired activation email must not revive the expired PIN.

## 4.7 Password Policy

Minimum password requirements:

- Twelve characters.
- At least one uppercase letter.
- At least one lowercase letter.
- At least one number.
- At least one special character.

The system should also reject common or compromised passwords where a suitable checking mechanism is available.

Passwords must be securely hashed. Plaintext passwords must never be stored or displayed.

## 4.8 Password Recovery

Two recovery methods are supported:

1. Employee self-service email OTP.
2. Administrator-assisted reset.

Rules:

- OTP is single-use.
- OTP is time-limited.
- OTP attempts are rate-limited.
- Administrators cannot view or directly set an employee password.
- Successful password reset revokes existing refresh sessions.
- Recovery does not automatically change employee roles or location assignments.

## 4.9 Login

Login has two separate tabs:

- Username.
- Email.

Each tab accepts only its respective identifier and password.

Authentication must verify:

- Credentials.
- Account status.
- Account activation.
- Session validity.
- Backend authorization.

---

# 5. Account Status and Employee Lifecycle

## 5.1 Account Deactivation

Deactivation is immediate.

When an account is deactivated:

- Login is denied.
- Existing refresh sessions are revoked.
- Existing access tokens are rejected through server-side validation.
- Subsequent requests are denied.
- Historical records remain intact.
- Actor, timestamp and reason are recorded.

## 5.2 Reactivation

An authorized administrator can reactivate a deactivated employee.

- Username and employee ID remain unchanged.
- Existing role and location assignments are retained unless explicitly modified.
- Previous sessions are not restored.
- The employee must authenticate again.
- Reactivation is audited.

## 5.3 Soft Deletion

Soft deletion is different from deactivation.

- The account is hidden from normal employee lists.
- The employee cannot authenticate.
- Historical financial and audit references are retained.
- Username and employee ID cannot be reused.
- Deletion requires a reason.
- Employees cannot delete their own account.
- Branch Administrators are restricted to their assigned branch.
- Hospital Administrators are restricted to their hospital.

P0 does not provide normal reactivation of soft-deleted accounts.

---

# 6. Authentication and Session Management

## 6.1 Token Configuration

| Token | Validity |
| --- | --- |
| Access token | 15 minutes |
| Refresh token | 7 days |

Refresh tokens must be securely hashed when stored.

## 6.2 Refresh Rotation

- A successful refresh generates a new token pair.
- The previous refresh token is invalidated.
- Reuse of an invalidated refresh token must be detected and handled.
- Logout revokes the active refresh session.

## 6.3 Single Active Device

Each employee can have only one active device session.

- A new login cannot silently replace an existing session.
- The employee must explicitly confirm termination of the previous session.
- An abandoned or failed new login must not terminate the old session.
- Session creation and termination must be race-safe.

## 6.4 Device Recovery

If the employee cannot access the previous device, recovery can happen through:

- Email OTP self-service recovery.
- Administrator-assisted session termination.

Both methods must be audited.

## 6.5 Inactivity Policy

P0 does not introduce an additional inactivity timeout.

A session remains valid until:

- Logout.
- Explicit session revocation.
- Account deactivation.
- Refresh-token expiry.

This is an accepted P0 security limitation and should be reviewed before production deployment.

## 6.6 Logout

Logout terminates the current session and revokes its refresh token.

---

# 7. Desk Switching and Draft Management

## 7.1 Branch and Desk Switching

- Users can switch branches through an in-application branch selector.
- Users can switch between their authorized desks.
- Switching does not require logout.
- Every transaction records its actual active branch and desk.

## 7.2 Switching With an Unfinished Transaction

If an employee tries to switch desks while a transaction is unfinished:

1. Display a warning.
2. Ask for confirmation.
3. If confirmed, preserve the transaction as a draft.
4. The draft remains associated with its original desk.

## 7.3 Draft Ownership

- Only the employee who created a draft can access and cancel it.
- Drafts are restricted to their original desk.
- Drafts do not expire automatically.
- An employee may maintain multiple unfinished drafts at the same desk.
- Each draft has an independent identifier and audit history.
- Drafts are excluded from posted financial reports.

## 7.4 Draft Cancellation

Only the creator can cancel an unfinished draft.

Cancellation requires a reason and must be audited.

Cancelled drafts remain in the historical record and cannot be resumed.

If the creator's account is deactivated or soft-deleted, the draft remains untouched. No other employee or administrator can cancel it under the current P0 decision.

## 7.5 Draft Resource Behaviour

Drafts do not reserve beds, ward capacity or doctor appointment slots.

Resource availability must be checked again when the employee begins the actual allocation process.

---

# 8. Patient Registration and Encounter Management

## 8.1 Patient Registration

The system must support:

- New patient registration.
- Existing patient search.
- Patient demographic updates where authorized.
- Duplicate patient detection.
- Multiple encounters for one patient.

Search criteria:

- UHID.
- Patient name.
- Mobile number.
- Encounter ID.

Patient information includes:

- System-generated UHID.
- Name.
- Date of birth or age.
- Gender.
- Mobile.
- Address.
- Payer/category.
- Emergency contact, where required.

Patient merging must not happen without authorization.

## 8.2 Encounter Types

P0 supports:

- OPD.
- IPD.
- Emergency.

An encounter contains:

- Encounter number.
- Patient.
- Visit/admission type.
- Date and time.
- Department.
- Consultant.
- Payer.
- Tariff.
- Ward and bed for IPD.
- Status.
- Admission and discharge times.

## 8.3 Encounter Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Registered
    Registered --> Active
    Active --> DischargeInitiated: IPD discharge initiated
    DischargeInitiated --> FinalBillReady
    FinalBillReady --> FinanciallySettled
    FinalBillReady --> AuthorizedOutstanding
    FinanciallySettled --> FinanciallyClosed
    AuthorizedOutstanding --> FinanciallyClosed
    Active --> Closed: OPD completion
```

Reopening a closed encounter must use an authorized, audited workflow.

---

# 9. Master Management

All masters must support:

- List and search.
- Create.
- Edit.
- Activate and deactivate.
- Audit history.
- Dependency validation.

Referenced masters should be deactivated rather than physically deleted.

## 9.1 Master Categories

| Master | Important information |
| --- | --- |
| Hospital | Code, name, address and contact |
| Branch | Code, name and hospital |
| Desk / Counter | Code, name, branch and configuration |
| Department | Code, name and specialty |
| Doctor | Name, department, specialty and active status |
| Ward | Code, name and capacity |
| Room | Ward, category and configuration |
| Bed | Code, room, ward and availability |
| Service group | Code, name and category |
| Service | Code, name, unit, department and tax class |
| Tariff plan | Payer, category and effective dates |
| Tariff rate | Service, rate and context |
| Payer | Name, code and contact |
| Package | Price, inclusions, exclusions and validity |
| Payment mode | Cash, UPI, card and other modes |
| Discount policy | Threshold, reason and approval role |
| Tax class | Rate, basis and exemption |
| Numbering | Invoice, receipt, refund and credit-note sequences |

## 9.2 Tariff Management

Tariff selection must consider:

- Encounter type.
- Payer.
- Ward context.
- Service.
- Effective date.

The system must show the source of the selected rate.

If no applicable tariff exists, the system must not silently use zero. An authorized fallback or correction is required.

Historical invoices must retain their original rate and tax snapshots when masters change.

---

# 10. Resource Management and Allocation

## 10.1 Resources

The resource allocation module covers:

- Wards.
- Rooms.
- Beds.
- Doctors.
- Doctor appointment slots.

## 10.2 Bed and Ward Allocation

The system must maintain:

- Ward capacity.
- Room and bed mapping.
- Bed availability.
- Patient assignment.
- Admission and discharge association.
- Bed movement history.

A bed cannot be officially assigned to two active admissions at the same time.

Ward capacity must not be exceeded through ordinary allocation.

## 10.3 Doctor Scheduling

The system must maintain doctor availability and appointment scheduling.

Overlapping doctor bookings must be prevented according to the configured schedule and appointment rules.

## 10.4 Temporary Resource Locking

The agreed P0 behaviour is similar to temporary seat locking in a ticket-booking system.

When an employee begins allocating a resource:

1. The system acquires a temporary lock.
2. Other employees see the resource as temporarily unavailable.
3. The lock remains active while the first employee is actively completing the transaction.
4. The lock automatically renews while the transaction remains active.
5. Successful completion converts the temporary reservation into an official allocation.
6. Cancellation releases the lock immediately.
7. Abandoned or inactive locks expire after five minutes.

### Resource States

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> TemporarilyLocked: Employee selects resource
    TemporarilyLocked --> TemporarilyLocked: Active work renews lock
    TemporarilyLocked --> Allocated: Transaction succeeds
    TemporarilyLocked --> Available: Cancel or timeout
    Allocated --> Available: Valid discharge or release
```

### Locking Rules

- Initial lock duration is five minutes.
- Automatic renewal is enabled while the employee is actively working.
- A locked resource cannot be reserved by another employee.
- A resource becomes allocated only after successful transaction completion.
- A failed transaction must not leave an allocation behind.
- The system must not rely solely on frontend timers.
- Lock acquisition and expiry must be enforced atomically by the backend/database.

The precise lock-renewal heartbeat and failure-recovery implementation is a technical design responsibility, not a separate business workflow.

---

# 11. OPD Billing

## 11.1 OPD Billing Screen

The main billing workspace must include:

**Patient information**

- Patient.
- Encounter.
- Doctor.
- Department.
- Payer.
- Tariff.
- Bill date.
- Branch and counter.

**Service search**

- Service code.
- Service name.
- Category.
- Rate.
- Tax.
- Eligibility.

**Bill line items**

- Service.
- Quantity.
- Unit rate.
- Gross amount.
- Discount.
- Taxable value.
- Tax.
- Net amount.

**Totals**

- Gross.
- Discount.
- Tax.
- Rounding.
- Net invoice.
- Applied advance.
- Payments.
- Payer share.
- Balance.

## 11.2 OPD Workflow

```mermaid
flowchart TD
    A[Search or register patient]
    B[Create OPD encounter]
    C[Select tariff]
    D[Add services]
    E[Validate charges and discounts]
    F[Preview bill]
    G[Post invoice]
    H[Collect payment]
    I[Print invoice and receipt]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

Rules:

- Draft bills can be edited.
- Posted invoices cannot be directly edited.
- Invoice number is generated during posting.
- Posting must happen exactly once.
- Reprinting must not create another payment or invoice.
- Rate and tax snapshots are retained.
- Incase of incorrect invoice generated and posted, one needs to be cancelled and created again. (Keeps Audit logs clean and avoids confusion)

---

# 12. IPD Billing and Discharge

## 12.1 IPD Workspace

The IPD billing workspace must show:

- Admission information.
- Ward and bed movements.
- Payer.
- Consultant.
- Length of stay.
- Package.
- Running total.
- Advances.
- Pending charges.
- Discharge status.

Tabs:

- Charge sheet.
- Packages.
- Deposits.
- Provisional bill.
- Final bill.
- Payments.
- Approvals.
- Audit.

## 12.2 Charge Capture

Charges may originate from:

- Manual billing entries.
- Laboratory.
- Radiology.
- Ward.
- Operation theatre.
- Pharmacy.

P0 uses simulated downstream events where required.

Every imported event must have a unique source and external reference to prevent duplicate charges.

Incorrect posted charges must be corrected through linked adjustment or reversal records.

## 12.3 Room Charges

- Record room and bed stay intervals.
- Generate room charges using a documented hospital-approved calculation rule.
- Preview charges before confirmation.
- Prevent duplicate room charges for the same stay period.
- Record ward and bed transfers.

The exact room-charge cutoff and rounding rule remains subject to hospital confirmation.

## 12.4 Final Bill and Discharge

```mermaid
flowchart TD
    A[Start financial discharge]
    B[Check all pending charges]
    C[Verify packages and exclusions]
    D[Verify discounts and payer liability]
    E[Verify advances and deposits]
    F[Resolve pending items]
    G[Preview final bill]
    H[Post final invoice]
    I[Apply deposits and collect patient share]
    J[Confirm payer settlement or authorized outstanding]
    K[Financial clearance]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K
```

Rules:

- Pending charges block finalization.
- An authorized supervisor may explicitly waive an unresolved item with a reason.
- Final invoice must be posted exactly once.
- Available deposits must be applied accurately.
- Unused deposits remain refundable.
- Financial clearance is separate from clinical discharge authorization.
- After closure, corrections must use linked adjustment documents.

---

# 13. Package Billing

The system must support:

- Package selection.
- Package price.
- Included services.
- Quantity limits.
- Date validity.
- Excluded services.
- Payer eligibility.
- Extra charge policy.

Included charges remain visible for audit but must not be billed twice.

Excluded or excess services may be charged separately at the applicable tariff.

Package rules must be snapshotted when selected.

Package cancellation and replacement rules require business-owner confirmation before implementation.

---

# 14. Payments, Deposits and Credit

## 14.1 Payment Modes

P0 supports:

- Cash.
- UPI.
- Card.
- Bank transfer.
- Cheque.
- Authorized credit.

External references are required where configured.

## 14.2 Payment Collection

Each receipt must contain:

- Unique receipt number.
- Patient.
- Encounter.
- Date and time.
- Payment mode.
- Amount.
- Reference.
- Branch.
- Counter.
- Operator.
- Status.

Split payments must remain individually reportable.

## 14.3 Advance Deposits

The system must support:

- Advance collection.
- Advance allocation.
- Partial allocation.
- Unapplied balance.
- Deposit refund.

A deposit receipt and its later allocation must never be counted as two collections.

## 14.4 Payer and Corporate Billing

The system must record:

- Payer.
- Policy or membership reference.
- Authorization reference.
- Approved amount.
- Patient co-payment.
- Payer share.
- Payer outstanding.

Patient and payer liabilities must be maintained separately.

A payer allocation is not a cash collection.

Unapproved credit must be blocked.

## 14.5 Credit and Receivables

The system must support authorized credit and outstanding balances.

Receivables must be tracked separately for:

- Patient.
- Corporate payer.
- Insurance payer.

Outstanding balances must be available for aging reports.

---

# 15. Refunds, Credit Notes and Reversals

## 15.1 Correction Principles

Posted financial records must never be silently overwritten.

Corrections must create separate linked transactions.

## 15.2 Credit Note

A credit note reduces the billed amount.

It must reference:

- Original invoice.
- Amount.
- Reason.
- Requestor.
- Approver.
- Posting date.

## 15.3 Refund

A refund reduces the amount actually collected.

It must reference the original receipt, deposit or eligible credit balance.

## 15.4 Maker-Checker

Sensitive actions require approval.

The person requesting an action cannot approve their own request.

Examples:

- Large discounts.
- Charge reversals.
- Credit notes.
- Refunds.
- Voids.
- Tariff exceptions.

## 15.5 Validation

The system must prevent:

- Over-refunds.
- Duplicate reversals.
- Unauthorized refunds.
- Refunds against amounts already allocated.
- Self-approval.
- Direct editing of posted invoices.

---

# 16. Financial Calculation Rules

All financial calculations must be performed by a centralized server-side calculation service.

Browser calculations are previews only.

## 16.1 Billing Formula

```markdown
Line Gross = Quantity × Approved Unit Rate

Discounted Amount = Line Gross − Approved Discount

Tax = Calculated according to configured tax class

Line Net = Discounted Amount + Tax

Invoice Total = Sum of Line Net + Rounding Adjustment
```

## 16.2 Financial Rules

- Use MySQL DECIMAL for money.
- Never use binary floating-point for financial calculations.
- Define and document rounding precision.
- Preserve rate, discount and tax snapshots.
- Do not hard-code tax rates. must be configurable.
- Maintain separate patient and payer liabilities.
- Do not count deposits twice.
- Payments must never modify invoice gross.

## 16.3 Outstanding Balance

```
Outstanding =
Posted Invoice
− Posted Credit Notes
− Allocated Payments
− Allocated Deposits
+ Authorized Payment Reversals
```

Patient and payer balances must be calculated independently.

## 16.4 Available Advance

```
Available Advance =
Deposits Received
− Allocated Deposits
− Posted Deposit Refunds
+ Released Deposit Allocations
```

The system must not permit negative available advance or over-allocation.

---

# 17. Counter Management

## 17.1 Counter Opening

A cashier opens a shift by recording:

- Branch.
- Counter.
- Cashier.
- Opening date/time.
- Opening cash.

## 17.2 Counter Closing

Expected cash:

```
Expected Cash =
Opening Cash
+ Cash Receipts
+ Cash Advances
− Cash Refunds
− Authorized Cash Payouts
− Approved Handovers
```

The cashier records actual cash.

Any discrepancy must be captured and made available for supervisor reconciliation.

## 17.3 Closed Shift

- Closed shifts must not accept new postings.
- Non-cash modes must be reconciled separately.
- Reprinting an existing receipt must not create another payment.

---

# 18. Audit Trail

Every important operation must be recorded.

Audit fields should include:

- Actor.
- Timestamp.
- Hospital.
- Branch.
- Desk.
- Entity.
- Entity ID.
- Action.
- Old value, where applicable.
- New value, where applicable.
- Reason.
- Related business document.

Audit records must not be editable or deletable by ordinary users.

Important audited operations include:

- Login and logout.
- Account creation and changes.
- Role assignment.
- Branch and desk assignment.
- Account activation and deactivation.
- Resource locking and allocation.
- Draft creation and cancellation.
- Invoice posting.
- Payment collection.
- Deposit allocation.
- Refund.
- Credit note.
- Reversal.
- Counter opening and closing.
- Report export.
- Document reprinting.

---

# 19. Dashboard and Reports

## 19.1 Dashboard

Display:

- total OPD count
- total IPD count
- Emergency count that will convert to IPD
- Today's posted OPD billing.
- Today's posted IPD billing.
- Collections by payment mode.
- Open IPD encounters.
- Pending approvals.
- Patient outstanding.
- Payer outstanding.
- Unreconciled counters.

Dashboard figures must come from actual transaction data.

## 19.2 Required Reports

| Report | Required information |
| --- | --- |
| Daily Billing Register | Invoice, patient, encounter, gross, discount, tax, net and status |
| Collection Register | Receipt, cashier, counter, mode and amount |
| IPD Outstanding | Admission, charges, deposits and balances |
| Receivables Aging | Current, 1–30, 31–60, 61–90 and over 90 days |
| Advance Ledger | Deposits, allocations, refunds and closing balance |
| Discounts and Credit Notes | Amount, reason, requestor and approver |
| Refund Report | Original reference, amount and status |
| Service Revenue | Service, category, department and net billable amount |
| Counter Day-End | Opening, expected and actual cash, discrepancy |
| Audit Activity | Actor, operation, timestamp and business reference |

All reports must support appropriate date filters, scope filters, totals and drill-down.

CSV export must respect authorization and hospital/branch scope.

Reports must distinguish service date, invoice date, receipt date and posting date.

Drafts must not appear as posted financial activity.

---

# 20. Printable Documents

P0 must generate:

1. Estimate.
2. OPD invoice.
3. IPD running bill.
4. Final bill.
5. Deposit receipt.
6. Payment receipt.
7. Credit note.
8. Refund receipt.
9. Bill summary.
10. Settlement statement.

Documents must include the relevant hospital, patient, encounter, financial and transaction details.

Reprinted documents must be visibly marked as duplicate/reprints where appropriate.

A4 printing is required for P0. Thermal receipt support may be considered later.

---

# 21. Technical Architecture

## 21.1 Technology Stack

| Layer | Technology |
| --- | --- |
| Backend | Laravel |
| Language | PHP |
| Database | MySQL |
| Database engine | InnoDB |
| UI | Laravel Blade |
| Styling | Lightweight CSS/UI library |
| JavaScript | Optional UI enhancement |
| Authentication | Laravel-compatible authentication and token/session implementation |
| Testing | Laravel PHPUnit or Pest test suite |
| Version control | Git |

Exact Laravel, PHP and MySQL versions must be confirmed against the company's approved environment.

## 21.2 Application Structure

Recommended organization:

```
app/
├── Http/
│   ├── Controllers/
│   ├── Requests/
│   └── Middleware/
├── Models/
├── Policies/
├── Services/
│   ├── Authentication/
│   ├── Billing/
│   ├── Payments/
│   ├── Resources/
│   ├── Inventory/
│   ├── Reports/
│   └── Audit/
├── Jobs/
├── Events/
└── Notifications/

database/
├── migrations/
├── seeders/
└── factories/

resources/
├── views/
├── css/
└── js/

routes/
├── web.php
└── api.php

tests/
├── Feature/
└── Unit/
```

The Inventory service directory is only a suggested structural placeholder if a pharmacy/inventory module is later approved. Inventory management itself is not established as a standalone P0 module in this PRD.

## 21.3 Backend Responsibilities

- Controllers coordinate requests.
- Form Requests validate input.
- Policies and middleware enforce authorization.
- Models represent database records.
- Services implement business rules.
- Database transactions protect financial and resource operations.
- Jobs handle background email dispatch.
- Audit services record important actions.

## 21.4 Database Rules

- Use foreign keys.
- Use indexes for common searches and filters.
- Use unique constraints for business identifiers.
- Use unique idempotency keys where required.
- Use DECIMAL for financial values.
- Store timestamps consistently.
- Maintain created_by and posted_by where relevant.
- Preserve historical transaction snapshots.

---

# 22. Database Entity Overview

The following is a conceptual starting point, not the final migration specification.

```mermaid
erDiagram
    HOSPITAL ||--o{ BRANCH : contains
    BRANCH ||--o{ DESK : contains
    HOSPITAL ||--o{ USER : owns

    USER ||--o{ USER_ROLE : has
    ROLE ||--o{ USER_ROLE : assigned
    USER ||--o{ USER_SCOPE : receives

    PATIENT ||--o{ ENCOUNTER : has
    ENCOUNTER ||--o{ INVOICE : generates
    ENCOUNTER ||--o{ ENCOUNTER_CHARGE : contains

    DEPARTMENT ||--o{ DOCTOR : includes
    WARD ||--o{ ROOM : contains
    ROOM ||--o{ BED : contains
    BED ||--o{ BED_STAY : assigned

    ENCOUNTER ||--o{ BED_STAY : records
    DOCTOR ||--o{ APPOINTMENT : scheduled

    INVOICE ||--o{ INVOICE_LINE : contains
    INVOICE ||--o{ LIABILITY : creates

    RECEIPT ||--o{ PAYMENT_MODE_LINE : contains
    RECEIPT ||--o{ PAYMENT_ALLOCATION : allocates
    LIABILITY ||--o{ PAYMENT_ALLOCATION : receives

    INVOICE ||--o{ CREDIT_NOTE : adjusted_by
    RECEIPT ||--o{ REFUND : refunded_by

    USER ||--o{ AUDIT_LOG : performs
    USER ||--o{ RESOURCE_LOCK : acquires
```

Additional entities will be required for packages, tariff rates, tax classes, counter shifts, document sequences, approvals, refresh sessions and draft records.

## 22.1 Resource Lock Data

A resource lock should conceptually contain:

- Resource type.
- Resource ID.
- Hospital ID.
- Branch ID.
- Lock owner.
- Associated transaction/draft reference.
- Lock acquisition timestamp.
- Lock expiry timestamp.
- Last activity/renewal timestamp.
- Lock status.

The database must enforce atomic lock acquisition and prevent conflicting active locks.

## 22.2 Important Constraints

Examples:

- One active bed allocation per bed.
- No overlapping confirmed bed stays for the same bed.
- No conflicting doctor appointment slots.
- One active device session per employee.
- Unique invoice number within the appropriate hospital/document scope.
- Unique receipt number within the appropriate hospital/document scope.
- No duplicate external charge event.
- No duplicate financial posting for the same idempotency key.

---

# 23. Security and Data Integrity

The application must implement:

- Password hashing.
- CSRF protection.
- Server-side validation.
- Server-side authorization.
- Parameterized ORM/database operations.
- Output escaping.
- Restricted exports.
- Hospital and branch scoping.
- Audit logging.
- Secure token handling.
- Session revocation.
- Database transactions.
- Idempotency protection.
- Resource locking.

All financial posting and correction operations must be atomic.

A failed operation must not leave partial financial records or orphan allocations.

Posted financial records must be corrected through linked transactions rather than direct edits.

---

# 24. Acceptance Criteria and Test Scenarios

| ID | Test scenario | Expected result |
| --- | --- | --- |
| P0-01 | Register a patient and create an OPD encounter | Patient and encounter are created correctly |
| P0-02 | Post a ₹900 invoice and collect ₹300 cash + ₹600 UPI | One invoice, one receipt with two modes and zero balance |
| P0-03 | Save and edit a draft | Draft remains excluded from posted reports |
| P0-04 | Post the same draft twice | Only one invoice and one posting |
| P0-05 | Add IPD room, lab and procedure charges | All charges are recorded correctly |
| P0-06 | Receive the same external charge event twice | Only one charge is created |
| P0-07 | Collect and apply an advance | Deposit and application are not double-counted |
| P0-08 | Apply a package | Included services are not double-billed |
| P0-09 | Attempt an unauthorized discount or refund | Operation is rejected |
| P0-10 | Attempt own approval | Approval is rejected |
| P0-11 | Post a credit note and refund available credit | Original invoice and receipt remain unchanged |
| P0-12 | Allocate patient and payer liabilities | Separate balances reconcile |
| P0-13 | Close a counter with a cash discrepancy | Discrepancy is recorded and available for reconciliation |
| P0-14 | Access another hospital's invoice directly | Access is denied |
| P0-15 | Deactivate an employee with an active session | Subsequent requests are rejected |
| P0-16 | Change a tariff after an invoice is posted | Historical invoice remains unchanged |
| P0-17 | Two employees attempt to allocate the same bed | Only one allocation succeeds; other employee sees unavailable status |
| P0-18 | Employee cancels a resource allocation | Temporary lock is released |
| P0-19 | Employee abandons a resource allocation | Lock expires after the configured inactivity period |
| P0-20 | Employee switches desks with an unfinished transaction | Warning is shown and draft is preserved |
| P0-21 | Another employee attempts to access a draft | Access is denied |
| P0-22 | Export a date-filtered billing report | Totals reconcile with invoices, receipts and adjustments |
| P0-23 | Attempt to allocate more advance than available | Operation is rejected |
| P0-24 | Two concurrent requests allocate the same receipt balance | No over-allocation or orphan records |

## 24.1 Resource Concurrency Test

A dedicated concurrency test must verify:

1. Employee A selects a bed.
2. The system acquires a temporary lock.
3. Employee B attempts to select the same bed.
4. Employee B sees the resource as temporarily unavailable.
5. Employee A completes the admission.
6. The lock becomes an official allocation.
7. Employee B cannot allocate the same bed.

Additional tests must cover cancellation, timeout, renewal, application failure and database deadlock recovery.

---

# 25. P0 Delivery Plan

| Phase | Deliverable |
| --- | --- |
| Phase 1 | Repository, environment, database and organization structure |
| Phase 2 | Authentication, roles, scopes and user administration |
| Phase 3 | Patient registration, encounters and master management |
| Phase 4 | OPD billing, invoices and payment collection |
| Phase 5 | IPD billing, deposits, packages and final bill |
| Phase 6 | Resource allocation and concurrency controls |
| Phase 7 | Refunds, reversals, approvals and counter reconciliation |
| Phase 8 | Dashboard, reports, printing and exports |
| Phase 9 | Automated tests, security review and handover |

Development should proceed through vertical workflows: route, authorization, validation, service logic, database transaction, UI and tests.

---

# 26. Open Decisions and Assumptions

The following items must be confirmed by the product owner or relevant hospital stakeholders. They must not be silently hard-coded.

| ID | Open decision | Required confirmation |
| --- | --- | --- |
| O-01 | Patient identifiers | Actual UHID format and uniqueness scope |
| O-02 | Tariff precedence | Exact priority when multiple tariff rules match |
| O-03 | Room charges | Bed cutoff, rounding and transfer calculation |
| O-04 | Discounts | Limits and approval thresholds |
| O-05 | Packages | Cancellation, replacement and exclusion rules |
| O-06 | Payer credit | Approval and outstanding settlement rules |
| O-07 | Taxes | Applicable classifications and rates |
| O-08 | Numbering | Invoice, receipt, refund and credit-note formats |
| O-09 | Printing | Final approved document layouts |
| O-10 | Corrections | Detailed approval and reversal rules |
| O-11 | Software versions | Approved Laravel, PHP and MySQL versions |
| O-12 | Branch Administrator | Mapping to the fixed role model |
| O-13 | Bulk import | Final employee import columns |
| O-14 | Draft ownership | Handling of inaccessible drafts after employee deletion/deactivation |
| O-15 | Resource locks | Exact renewal heartbeat and failure-recovery implementation |

---

# 27. Definition of Done

The P0 MVP is considered complete when:

- The application installs from documented instructions.
- Database migrations and seeders work on a fresh installation.
- Synthetic test data is available.
- All mandatory workflows function end to end.
- All financial balances reconcile.
- Hospital and branch access restrictions are enforced.
- Direct URL/API authorization tests pass.
- Duplicate posting is prevented.
- Resource concurrency tests pass.
- Audit history is maintained.
- Printable documents work.
- Reports and CSV exports reconcile.
- Automated tests pass.
- No critical placeholder screens or non-functional actions remain.
- README, ERD, permission matrix, user guide and test checklist are delivered.
- A complete demonstration can be performed from patient registration through financial reporting.

**P0 principle:** Correctness of financial transactions, authorization, resource allocation and audit history takes priority over visual complexity or additional features.