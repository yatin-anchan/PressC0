# Presco Hospital Billing — Helper.md

## Database Design, Relationships, UI Reference & Visual Storytelling

| Property | Value |
| --- | --- |
| Project | Presco Hospital Billing |
| Document | Helper.md |
| Version | 1.0 |
| Scope | P0 MVP |
| Backend | Laravel |
| Database | MySQL 8+ (InnoDB) |
| Frontend | Laravel Blade |
| Styling | Bootstrap or lightweight CSS framework |
| Currency | INR (₹) |
| Architecture | Modular monolith |
| Document status | Proposed implementation reference |

---

# 1. Purpose of This Document

This document is the common implementation reference for the Presco Hospital Billing P0 MVP.

It explains:

- How the database should be structured.
- How database entities relate to each other.
- Which relationships must be enforced.
- How data should flow between modules.
- How application screens should be organized.
- How users should navigate through the application.
- What the UI should communicate at every stage of a transaction.
- How the frontend, backend and database should work together.

This document is not a replacement for the PRD. The PRD defines product requirements; this document translates those requirements into a proposed technical and UI design.

## 1.1 Core Design Principles

1. Financial data must be accurate and traceable.
2. Hospital data must remain isolated.
3. Authorization must be enforced on the backend.
4. Posted transactions must never be silently edited.
5. Every important operation must be auditable.
6. Database relationships must prevent invalid references.
7. Resource allocation must be concurrency-safe.
8. Drafts and posted transactions must remain separate.
9. UI calculations are previews; the backend is authoritative.
10. Screens should be optimized for hospital staff who perform repetitive operations throughout the day.

---

# 2. Proposed Application Architecture

Use a Laravel modular monolith rather than microservices.

```mermaid
flowchart TD
    U[Hospital Employee]
    UI[Laravel Blade UI]
    MW[Authentication and Authorization Middleware]
    C[Controllers]
    V[Form Request Validation]
    S[Business Services]
    DB[(MySQL Database)]
    Q[Laravel Queue]
    MAIL[Email Provider]
    AUD[Audit Logging]

    U --> UI
    UI --> MW
    MW --> C
    C --> V
    V --> S
    S --> DB
    S --> AUD
    S --> Q
    Q --> MAIL
```

## 2.1 Responsibility of Each Layer

| Layer | Responsibility |
| --- | --- |
| Blade Views | Display screens and collect input |
| Controllers | Receive requests and coordinate operations |
| Form Requests | Validate incoming data |
| Middleware | Authenticate and enforce request-level access |
| Policies | Authorize individual resources and actions |
| Models | Represent database entities and relationships |
| Services | Implement business rules |
| Jobs | Execute background tasks such as email delivery |
| Database | Persist business records and enforce constraints |
| Audit Service | Record important actions and changes |

## 2.2 Suggested Project Structure

```
app/
├── Enums/
│   ├── AccountStatus.php
│   ├── EncounterStatus.php
│   ├── InvoiceStatus.php
│   ├── PaymentStatus.php
│   └── ResourceLockStatus.php
│
├── Http/
│   ├── Controllers/
│   │   ├── Auth/
│   │   ├── DashboardController.php
│   │   ├── PatientController.php
│   │   ├── EncounterController.php
│   │   ├── OPDBillingController.php
│   │   ├── IPDBillingController.php
│   │   ├── ResourceController.php
│   │   ├── PaymentController.php
│   │   ├── RefundController.php
│   │   ├── ReportController.php
│   │   └── UserController.php
│   │
│   ├── Middleware/
│   └── Requests/
│
├── Models/
│
├── Policies/
│
├── Services/
│   ├── Authentication/
│   ├── Organization/
│   ├── Patient/
│   ├── Encounter/
│   ├── Billing/
│   ├── Resources/
│   ├── Payments/
│   ├── Adjustments/
│   ├── Reports/
│   └── Audit/
│
├── Jobs/
├── Notifications/
└── Exceptions/

database/
├── migrations/
├── factories/
└── seeders/

resources/
├── views/
│   ├── layouts/
│   ├── components/
│   ├── auth/
│   ├── dashboard/
│   ├── patients/
│   ├── encounters/
│   ├── billing/
│   ├── resources/
│   ├── payments/
│   ├── reports/
│   └── settings/
│
├── css/
└── js/

routes/
├── web.php
└── api.php

tests/
├── Feature/
└── Unit/
```

---

# 3. Database Design Conventions

## 3.1 Naming

Use:

- Singular model names: `Patient`, `Invoice`, `Encounter`.
- Plural snake_case table names: `patients`, `invoices`, `encounters`.
- Foreign keys: `{entity}_id`.
- Boolean fields: `is_active`, `is_primary`.
- Date fields: `_date`.
- Date-time fields: `_at`.
- Monetary values: `DECIMAL`.
- Status values: PHP enums or controlled string values.

## 3.2 Common Columns

Most business tables should contain:

```
id                  BIGINT UNSIGNED PRIMARY KEY
hospital_id         BIGINT UNSIGNED
created_at          TIMESTAMP
updated_at          TIMESTAMP
created_by          BIGINT UNSIGNED NULL
updated_by          BIGINT UNSIGNED NULL
```

Add these only where relevant:

```
posted_at
posted_by
deleted_at
status
reason
```

Not every table requires every column. For example, an audit event should be append-only, while a master record may use `is_active`.

## 3.3 Data Types

| Data | MySQL type |
| --- | --- |
| Primary key | BIGINT UNSIGNED |
| Foreign key | BIGINT UNSIGNED |
| Money | DECIMAL(12,2) |
| Quantity | DECIMAL(12,3) |
| Percentage | DECIMAL(7,4) |
| Date | DATE |
| Timestamp | DATETIME or TIMESTAMP |
| Status | VARCHAR |
| Long descriptions | TEXT |
| Boolean | BOOLEAN |

Never use FLOAT or DOUBLE for financial values.

## 3.4 Foreign Key Rules

- Use foreign keys for relational integrity.
- Use restrictive deletion for financial records.
- Prefer deactivation for referenced masters.
- Use soft deletion only where explicitly required.
- Avoid cascading deletion of invoices, receipts, audit records and encounters.
- Ensure all foreign key columns use compatible data types and indexes.

## 3.5 Multi-Hospital Isolation

Every hospital-owned business record must be scoped to its hospital.

Examples:

```
patients.hospital_id
encounters.hospital_id
invoices.hospital_id
receipts.hospital_id
wards.hospital_id
beds.hospital_id
```

Branch-specific records should also carry `branch_id` where appropriate.

Do not rely on frontend filters to enforce tenant isolation.

Every relevant query must enforce the authenticated user's hospital and branch scope.

---

# 4. Database Modules and Tables

## 4.1 Organization Management

### Table: hospitals

Stores independent hospital organizations.

| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| code | VARCHAR(30) | UNIQUE |
| name | VARCHAR(150) | NOT NULL |
| legal_name | VARCHAR(200) | NULL |
| address | TEXT | NULL |
| phone | VARCHAR(20) | NULL |
| email | VARCHAR(150) | NULL |
| timezone | VARCHAR(60) | NOT NULL |
| currency | CHAR(3) | DEFAULT INR |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP |  |
| updated_at | TIMESTAMP |  |

### Table: branches

| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| hospital_id | BIGINT | FK |
| code | VARCHAR(30) | UNIQUE within hospital |
| name | VARCHAR(150) | NOT NULL |
| address | TEXT | NULL |
| phone | VARCHAR(20) | NULL |
| is_active | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP |  |
| updated_at | TIMESTAMP |  |

Unique constraint:

```
UNIQUE(hospital_id, code)
```

### Table: desks

Represents a physical or logical work desk/counter.

| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| hospital_id | BIGINT | FK |
| branch_id | BIGINT | FK |
| code | VARCHAR(30) |  |
| name | VARCHAR(100) |  |
| desk_type | VARCHAR(50) |  |
| is_active | BOOLEAN |  |
| created_at | TIMESTAMP |  |
| updated_at | TIMESTAMP |  |

Unique constraint:

```
UNIQUE(branch_id, code)
```

---

## 4.2 User and Access Management

### Table: users

| Column | Type | Constraints |
| --- | --- | --- |
| id | BIGINT | PK |
| hospital_id | BIGINT | FK |
| employee_id | VARCHAR(50) | Unique within hospital |
| username | VARCHAR(100) | UNIQUE |
| name | VARCHAR(150) | NOT NULL |
| email | VARCHAR(150) |  |
| mobile | VARCHAR(20) | NULL |
| password | VARCHAR(255) | Hashed |
| status | VARCHAR(30) |  |
| activated_at | DATETIME | NULL |
| last_login_at | DATETIME | NULL |
| created_at | TIMESTAMP |  |
| updated_at | TIMESTAMP |  |
| deleted_at | DATETIME | NULL |

Suggested account statuses:

```
pending_activation
active
deactivated
soft_deleted
```

Use Laravel soft deletes for the soft-deletion workflow. Deactivation must remain a separate account status.

### Table: roles

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| code | VARCHAR(50) |
| name | VARCHAR(100) |
| description | TEXT |
| is_active | BOOLEAN |

Seed the eight predefined roles.

### Table: permissions

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| key | VARCHAR(100) UNIQUE |
| name | VARCHAR(150) |
| description | TEXT |

### Table: user_roles

Many-to-many mapping between users and roles.

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| user_id | BIGINT FK |
| role_id | BIGINT FK |
| is_primary | BOOLEAN |
| assigned_by | BIGINT FK |
| created_at | TIMESTAMP |

Constraints:

```
UNIQUE(user_id, role_id)
```

Ensure only one primary role per user through application validation and an appropriate database design.

### Table: role_permissions

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| role_id | BIGINT FK |
| permission_id | BIGINT FK |

Constraint:

```
UNIQUE(role_id, permission_id)
```

### Table: user_branch_scopes

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| user_id | BIGINT FK |
| branch_id | BIGINT FK |
| assigned_by | BIGINT FK |
| created_at | TIMESTAMP |

Constraint:

```
UNIQUE(user_id, branch_id)
```

### Table: user_desk_scopes

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| user_id | BIGINT FK |
| desk_id | BIGINT FK |
| assigned_by | BIGINT FK |
| created_at | TIMESTAMP |

Constraint:

```
UNIQUE(user_id, desk_id)
```

### Table: user_sessions

Tracks active device sessions.

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| user_id | BIGINT FK |
| refresh_token_hash | VARCHAR(255) |
| device_name | VARCHAR(150) NULL |
| ip_address | VARCHAR(45) NULL |
| user_agent | TEXT NULL |
| expires_at | DATETIME |
| revoked_at | DATETIME NULL |
| created_at | TIMESTAMP |

Enforce a single active session per employee with transactional application logic and a database-supported invariant.

### Table: activation_pins

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| user_id | BIGINT FK |
| pin_hash | VARCHAR(255) |
| expires_at | DATETIME |
| used_at | DATETIME NULL |
| created_at | TIMESTAMP |

Never store the activation PIN in plaintext.

### Table: password_reset_otps

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| user_id | BIGINT FK |
| otp_hash | VARCHAR(255) |
| expires_at | DATETIME |
| used_at | DATETIME NULL |
| created_at | TIMESTAMP |

### Table: email_delivery_logs

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| user_id | BIGINT FK NULL |
| email | VARCHAR(150) |
| email_type | VARCHAR(50) |
| status | VARCHAR(30) |
| attempts | INT |
| last_error | TEXT NULL |
| sent_at | DATETIME NULL |
| created_at | TIMESTAMP |

---

## 4.3 Patient and Encounter Management

### Table: patients

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| uhid | VARCHAR(50) |
| name | VARCHAR(150) |
| date_of_birth | DATE NULL |
| age | SMALLINT NULL |
| gender | VARCHAR(30) |
| mobile | VARCHAR(20) NULL |
| address | TEXT NULL |
| payer_id | BIGINT FK NULL |
| emergency_contact | VARCHAR(20) NULL |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

Constraint:

```
UNIQUE(hospital_id, uhid)
```

Patient search indexes:

```
INDEX(hospital_id, mobile)
INDEX(hospital_id, name)
INDEX(hospital_id, uhid)
```

### Table: encounters

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK |
| patient_id | BIGINT FK |
| encounter_number | VARCHAR(50) |
| encounter_type | VARCHAR(20) |
| department_id | BIGINT FK |
| doctor_id | BIGINT FK NULL |
| payer_id | BIGINT FK NULL |
| tariff_plan_id | BIGINT FK NULL |
| status | VARCHAR(30) |
| admitted_at | DATETIME NULL |
| discharged_at | DATETIME NULL |
| created_by | BIGINT FK |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

Encounter types:

```
OPD
IPD
EMERGENCY
```

Constraint:

```
UNIQUE(hospital_id, encounter_number)
```

### Table: patient_identifiers (optional extension)

Use only if the hospital needs additional identifier types beyond UHID.

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| patient_id | BIGINT FK |
| identifier_type | VARCHAR(50) |
| identifier_value | VARCHAR(100) |
| created_at | TIMESTAMP |

---

## 4.4 Department, Doctor and Resource Masters

### Table: departments

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| code | VARCHAR(30) |
| name | VARCHAR(150) |
| is_active | BOOLEAN |

### Table: doctors

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| department_id | BIGINT FK |
| employee_code | VARCHAR(50) |
| name | VARCHAR(150) |
| specialty | VARCHAR(150) |
| is_active | BOOLEAN |

### Table: wards

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK |
| code | VARCHAR(30) |
| name | VARCHAR(100) |
| configured_capacity | INT |
| is_active | BOOLEAN |

### Table: rooms

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| ward_id | BIGINT FK |
| room_number | VARCHAR(30) |
| category | VARCHAR(50) |
| is_active | BOOLEAN |

### Table: beds

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK |
| ward_id | BIGINT FK |
| room_id | BIGINT FK |
| bed_code | VARCHAR(50) |
| status | VARCHAR(30) |
| is_active | BOOLEAN |

Suggested bed states:

```
available
occupied
maintenance
inactive
```

The authoritative availability must be derived from current allocation and valid bed state, not merely from a UI label.

### Table: bed_stays

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| encounter_id | BIGINT FK |
| bed_id | BIGINT FK |
| started_at | DATETIME |
| ended_at | DATETIME NULL |
| assigned_by | BIGINT FK |
| released_by | BIGINT FK NULL |
| status | VARCHAR(30) |

A bed may have many historical stays, but it must not have overlapping active stays.

---

## 4.5 Doctor Scheduling

### Table: doctor_schedules

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| doctor_id | BIGINT FK |
| branch_id | BIGINT FK |
| day_of_week | TINYINT |
| start_time | TIME |
| end_time | TIME |
| slot_duration_minutes | SMALLINT |
| is_active | BOOLEAN |

### Table: appointments

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK |
| encounter_id | BIGINT FK NULL |
| patient_id | BIGINT FK |
| doctor_id | BIGINT FK |
| appointment_start | DATETIME |
| appointment_end | DATETIME |
| status | VARCHAR(30) |
| created_by | BIGINT FK |

Confirmed appointment conflicts must be checked transactionally.

---

## 4.6 Resource Locking

### Table: resource_locks

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK |
| resource_type | VARCHAR(50) |
| resource_id | BIGINT |
| user_id | BIGINT FK |
| transaction_reference | VARCHAR(100) NULL |
| lock_token | CHAR(36) |
| acquired_at | DATETIME |
| last_renewed_at | DATETIME |
| expires_at | DATETIME |
| released_at | DATETIME NULL |
| status | VARCHAR(30) |

Suggested states:

```
active
released
expired
converted
```

### Locking Rules

1. A resource can have only one active lock.
2. Initial expiry is five minutes after acquisition.
3. Active work renews the expiry.
4. A completed allocation converts the lock into an official allocation.
5. Cancellation releases the lock.
6. Expired locks can be replaced by a new valid acquisition.
7. The resource lock must be acquired atomically.
8. A lock must be associated with its authenticated owner.

Because MySQL cannot enforce a conventional unique constraint over only rows whose `status = active`, implement an atomic lock-acquisition design. One option is a dedicated resource lock slot keyed by resource type and resource ID, with a unique key and a transactionally updated owner/expiry. Another is a carefully designed locking transaction that serializes acquisition on the resource master row.

Do not rely on a check-then-insert sequence without locking.

The lock should not be held open as a database transaction for the full five-minute user interaction. Persist the temporary lock and use short transactions for acquire, renew, convert and release.

---

## 4.7 Service and Tariff Management

### Table: service_groups

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| code | VARCHAR(30) |
| name | VARCHAR(100) |
| category | VARCHAR(50) |
| is_active | BOOLEAN |

### Table: services

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| service_group_id | BIGINT FK |
| department_id | BIGINT FK NULL |
| code | VARCHAR(50) |
| name | VARCHAR(150) |
| unit | VARCHAR(30) |
| tax_class_id | BIGINT FK NULL |
| is_active | BOOLEAN |

### Table: tariff_plans

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| code | VARCHAR(50) |
| name | VARCHAR(150) |
| payer_id | BIGINT FK NULL |
| encounter_type | VARCHAR(30) NULL |
| effective_from | DATE |
| effective_to | DATE NULL |
| is_active | BOOLEAN |

### Table: tariff_rates

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| tariff_plan_id | BIGINT FK |
| service_id | BIGINT FK |
| ward_id | BIGINT FK NULL |
| rate | DECIMAL(12,2) |
| effective_from | DATE |
| effective_to | DATE NULL |
| is_active | BOOLEAN |

Overlapping tariff rules must be detected and prevented according to the approved tariff precedence rules.

### Table: tax_classes

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| code | VARCHAR(30) |
| name | VARCHAR(100) |
| percentage | DECIMAL(7,4) |
| tax_basis | VARCHAR(20) |
| effective_from | DATE |
| effective_to | DATE NULL |
| is_active | BOOLEAN |

### Table: payers

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| code | VARCHAR(50) |
| name | VARCHAR(150) |
| payer_type | VARCHAR(30) |
| contact | VARCHAR(150) NULL |
| credit_days | INT NULL |
| is_active | BOOLEAN |

---

## 4.8 Package Management

### Table: packages

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| code | VARCHAR(50) |
| name | VARCHAR(150) |
| price | DECIMAL(12,2) |
| valid_from | DATE |
| valid_to | DATE NULL |
| is_active | BOOLEAN |

### Table: package_items

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| package_id | BIGINT FK |
| service_id | BIGINT FK |
| included_quantity | DECIMAL(12,3) |
| item_type | VARCHAR(20) |
| extra_charge_policy | VARCHAR(50) |

Suggested item types:

```
included
excluded
```

### Table: encounter_packages

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| encounter_id | BIGINT FK |
| package_id | BIGINT FK |
| package_price_snapshot | DECIMAL(12,2) |
| rules_snapshot | JSON |
| selected_at | DATETIME |
| status | VARCHAR(30) |

Package rules must be snapshotted when applied so later master changes do not silently alter an existing encounter.

---

## 4.9 Drafts and Encounter Charges

### Table: billing_drafts

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK |
| desk_id | BIGINT FK |
| encounter_id | BIGINT FK |
| created_by | BIGINT FK |
| draft_number | VARCHAR(50) |
| draft_type | VARCHAR(30) |
| status | VARCHAR(30) |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |
| cancelled_at | DATETIME NULL |
| cancellation_reason | TEXT NULL |

Drafts have no automatic expiry.

### Table: billing_draft_lines

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| billing_draft_id | BIGINT FK |
| service_id | BIGINT FK NULL |
| description | VARCHAR(200) |
| quantity | DECIMAL(12,3) |
| unit_rate | DECIMAL(12,2) |
| discount_amount | DECIMAL(12,2) |
| tax_amount | DECIMAL(12,2) |
| line_total | DECIMAL(12,2) |

Drafts are not posted financial records.

### Table: encounter_charges

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| encounter_id | BIGINT FK |
| service_id | BIGINT FK NULL |
| source_type | VARCHAR(50) |
| source_reference | VARCHAR(100) NULL |
| description | VARCHAR(200) |
| quantity | DECIMAL(12,3) |
| unit_rate | DECIMAL(12,2) |
| discount_amount | DECIMAL(12,2) |
| tax_amount | DECIMAL(12,2) |
| net_amount | DECIMAL(12,2) |
| service_date | DATETIME |
| status | VARCHAR(30) |
| created_by | BIGINT FK |
| created_at | TIMESTAMP |

For externally ingested events, use a unique source/event reference within its hospital scope to prevent duplicate charge creation.

---

## 4.10 Invoices and Invoice Lines

### Table: invoices

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK |
| encounter_id | BIGINT FK |
| invoice_number | VARCHAR(50) |
| invoice_type | VARCHAR(30) |
| gross_amount | DECIMAL(12,2) |
| discount_amount | DECIMAL(12,2) |
| tax_amount | DECIMAL(12,2) |
| rounding_amount | DECIMAL(12,2) |
| net_amount | DECIMAL(12,2) |
| status | VARCHAR(30) |
| posted_at | DATETIME NULL |
| posted_by | BIGINT FK NULL |
| created_at | TIMESTAMP |

Constraint:

```
UNIQUE(hospital_id, invoice_number)
```

### Table: invoice_lines

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| invoice_id | BIGINT FK |
| encounter_charge_id | BIGINT FK NULL |
| service_id | BIGINT FK NULL |
| description_snapshot | VARCHAR(200) |
| quantity | DECIMAL(12,3) |
| rate_snapshot | DECIMAL(12,2) |
| discount_amount | DECIMAL(12,2) |
| taxable_amount | DECIMAL(12,2) |
| tax_percentage_snapshot | DECIMAL(7,4) |
| tax_amount | DECIMAL(12,2) |
| net_amount | DECIMAL(12,2) |

Store snapshots because the service name, tariff and tax classification may change after posting.

---

## 4.11 Patient and Payer Liabilities

### Table: invoice_liabilities

Represents the amount owed by each responsible party for an invoice.

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| invoice_id | BIGINT FK |
| responsible_type | VARCHAR(30) |
| payer_id | BIGINT FK NULL |
| responsible_name_snapshot | VARCHAR(150) |
| allocated_amount | DECIMAL(12,2) |
| created_at | TIMESTAMP |

Suggested responsible types:

```
patient
corporate
insurance
```

The total allocated liability must reconcile to the invoice net amount.

Outstanding should be derived from liability allocations, posted credit notes and payment allocations rather than manually maintained as an unrelated mutable total.

---

## 4.12 Payments and Advances

### Table: receipts

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK |
| desk_id | BIGINT FK |
| encounter_id | BIGINT FK |
| receipt_number | VARCHAR(50) |
| receipt_type | VARCHAR(30) |
| total_amount | DECIMAL(12,2) |
| status | VARCHAR(30) |
| received_by | BIGINT FK |
| received_at | DATETIME |

### Table: receipt_modes

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| receipt_id | BIGINT FK |
| payment_mode | VARCHAR(30) |
| amount | DECIMAL(12,2) |
| reference_number | VARCHAR(100) NULL |

One receipt can contain multiple payment modes.

### Table: payment_allocations

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| receipt_id | BIGINT FK |
| invoice_liability_id | BIGINT FK |
| allocated_amount | DECIMAL(12,2) |
| allocated_at | DATETIME |
| allocated_by | BIGINT FK |

Unallocated receipt value remains available as deposit/credit.

For safe allocation, lock the relevant receipt balance and liability balance within a short database transaction.

---

## 4.13 Refunds, Credit Notes and Adjustments

### Table: adjustment_requests

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| request_type | VARCHAR(50) |
| reference_type | VARCHAR(50) |
| reference_id | BIGINT |
| requested_amount | DECIMAL(12,2) |
| reason | TEXT |
| requested_by | BIGINT FK |
| approved_by | BIGINT FK NULL |
| status | VARCHAR(30) |
| approved_at | DATETIME NULL |

### Table: credit_notes

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| invoice_id | BIGINT FK |
| credit_note_number | VARCHAR(50) |
| amount | DECIMAL(12,2) |
| reason | TEXT |
| status | VARCHAR(30) |
| posted_by | BIGINT FK |
| posted_at | DATETIME |

### Table: refunds

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| receipt_id | BIGINT FK NULL |
| credit_note_id | BIGINT FK NULL |
| refund_number | VARCHAR(50) |
| amount | DECIMAL(12,2) |
| payment_mode | VARCHAR(30) |
| reason | TEXT |
| status | VARCHAR(30) |
| posted_by | BIGINT FK |
| posted_at | DATETIME |

Refunds must be linked to their source. A refund must not exceed the eligible unrefunded balance.

---

## 4.14 Counter Shifts

### Table: counter_shifts

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK |
| desk_id | BIGINT FK |
| cashier_id | BIGINT FK |
| opening_cash | DECIMAL(12,2) |
| expected_cash | DECIMAL(12,2) NULL |
| actual_cash | DECIMAL(12,2) NULL |
| discrepancy | DECIMAL(12,2) NULL |
| opened_at | DATETIME |
| closed_at | DATETIME NULL |
| status | VARCHAR(30) |

### Table: cash_movements

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| counter_shift_id | BIGINT FK |
| movement_type | VARCHAR(30) |
| amount | DECIMAL(12,2) |
| reference_type | VARCHAR(50) NULL |
| reference_id | BIGINT NULL |
| reason | TEXT NULL |
| created_by | BIGINT FK |
| created_at | TIMESTAMP |

---

## 4.15 Numbering

### Table: document_sequences

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK NULL |
| document_type | VARCHAR(50) |
| prefix | VARCHAR(30) |
| current_number | BIGINT |
| reset_period | VARCHAR(30) NULL |
| updated_at | TIMESTAMP |

Sequence allocation must be concurrency-safe.

Never reuse posted document numbers. Preserve gaps with an auditable reason if a number was reserved but not used.

---

## 4.16 Audit Logs

### Table: audit_logs

| Column | Type |
| --- | --- |
| id | BIGINT PK |
| hospital_id | BIGINT FK |
| branch_id | BIGINT FK NULL |
| desk_id | BIGINT FK NULL |
| user_id | BIGINT FK NULL |
| action | VARCHAR(100) |
| entity_type | VARCHAR(100) |
| entity_id | BIGINT NULL |
| old_values | JSON NULL |
| new_values | JSON NULL |
| reason | TEXT NULL |
| ip_address | VARCHAR(45) NULL |
| created_at | TIMESTAMP |

Audit records should be append-only for ordinary application users.

For important financial operations, write the audit event within the same transaction as the business operation wherever possible.

---

# 5. Entity Relationship Design

## 5.1 Organization and User Relationships

```mermaid
erDiagram
    HOSPITAL ||--o{ BRANCH : contains
    BRANCH ||--o{ DESK : contains
    HOSPITAL ||--o{ USER : owns

    USER ||--o{ USER_ROLE : assigned
    ROLE ||--o{ USER_ROLE : includes

    ROLE ||--o{ ROLE_PERMISSION : grants
    PERMISSION ||--o{ ROLE_PERMISSION : mapped

    USER ||--o{ USER_BRANCH_SCOPE : authorized
    BRANCH ||--o{ USER_BRANCH_SCOPE : assigned

    USER ||--o{ USER_DESK_SCOPE : authorized
    DESK ||--o{ USER_DESK_SCOPE : assigned

    USER ||--o{ USER_SESSION : owns
```

## 5.2 Patient and Encounter Relationships

```mermaid
erDiagram
    PATIENT ||--o{ ENCOUNTER : has
    HOSPITAL ||--o{ PATIENT : owns
    BRANCH ||--o{ ENCOUNTER : receives
    DEPARTMENT ||--o{ ENCOUNTER : handles
    DOCTOR ||--o{ ENCOUNTER : consults
    PAYER ||--o{ ENCOUNTER : covers

    ENCOUNTER ||--o{ BED_STAY : records
    BED ||--o{ BED_STAY : assigned
```

## 5.3 Billing Relationships

```mermaid
erDiagram
    ENCOUNTER ||--o{ ENCOUNTER_CHARGE : contains
    ENCOUNTER ||--o{ BILLING_DRAFT : has
    BILLING_DRAFT ||--o{ BILLING_DRAFT_LINE : contains

    ENCOUNTER ||--o{ INVOICE : generates
    INVOICE ||--|{ INVOICE_LINE : contains
    INVOICE ||--o{ INVOICE_LIABILITY : divides

    RECEIPT ||--|{ RECEIPT_MODE : contains
    RECEIPT ||--o{ PAYMENT_ALLOCATION : allocates
    INVOICE_LIABILITY ||--o{ PAYMENT_ALLOCATION : receives

    INVOICE ||--o{ CREDIT_NOTE : adjusted_by
    RECEIPT ||--o{ REFUND : refunded_by
```

## 5.4 Relationship Summary

| Parent | Child | Relationship |
| --- | --- | --- |
| Hospital | Branch | One-to-many |
| Branch | Desk | One-to-many |
| Hospital | User | One-to-many |
| User | Role | Many-to-many |
| Role | Permission | Many-to-many |
| User | Branch | Many-to-many |
| User | Desk | Many-to-many |
| Patient | Encounter | One-to-many |
| Encounter | Invoice | One-to-many |
| Encounter | Encounter Charge | One-to-many |
| Invoice | Invoice Line | One-to-many |
| Invoice | Invoice Liability | One-to-many |
| Receipt | Receipt Mode | One-to-many |
| Receipt | Payment Allocation | One-to-many |
| Invoice Liability | Payment Allocation | One-to-many |
| Ward | Room | One-to-many |
| Room | Bed | One-to-many |
| Bed | Bed Stay | One-to-many historically |
| Doctor | Appointment | One-to-many |
| Package | Package Item | One-to-many |

---

# 6. Important Database Integrity Rules

## 6.1 Invoice Posting

When an invoice is posted:

1. Start a database transaction.
2. Validate encounter and authorization.
3. Lock relevant charge records.
4. Validate that charges have not already been posted.
5. Recalculate amounts server-side.
6. Allocate the document number safely.
7. Create invoice.
8. Create invoice lines and snapshots.
9. Create liability allocations.
10. Mark the relevant charges as billed.
11. Write audit event.
12. Commit.

If any step fails, the entire transaction must roll back.

## 6.2 Payment Allocation

Never allocate more than:

- Available receipt balance.
- Outstanding liability balance.

Use row-level locks when updating available balances.

## 6.3 Resource Locking

The temporary resource lock must be separate from the official bed stay or appointment record.

A lock is not an allocation.

Do not keep a database transaction open while a user fills out a form.

Use short atomic transactions for:

- Lock acquisition.
- Lock renewal.
- Lock release.
- Lock conversion.

## 6.4 Idempotency

Operations that may be retried must use idempotency protection.

Examples:

- Invoice posting.
- Receipt creation.
- Payment allocation.
- External charge ingestion.
- Resource allocation confirmation.

A repeated request must return the existing result or a safe conflict response rather than create another financial record.

## 6.5 Deletion

Never cascade-delete financial records.

Historical invoice lines must remain readable even if the underlying service master is deactivated.

---

# 7. UI Design Philosophy

## 7.1 Design Objective

The application should look and behave like professional hospital operations software.

The primary user is a hospital employee who needs to complete a task accurately and quickly.

The UI must prioritize:

- Clarity.
- Speed.
- Predictability.
- Keyboard accessibility.
- Low cognitive load.
- Clear financial status.
- Strong validation feedback.

Avoid unnecessary animation, decorative cards and excessive whitespace in transaction-heavy screens.

## 7.2 Suggested Visual Direction

| Property | Recommendation |
| --- | --- |
| Primary color | Deep navy |
| Secondary color | Teal |
| Background | Light neutral grey |
| Surface | White |
| Success | Green |
| Warning | Amber |
| Error | Red |
| Typography | Inter or system sans-serif |
| Border radius | 6–10px |
| Navigation | Fixed sidebar |
| Header | Compact top bar |
| Layout | Responsive desktop-first |

Color must never be the only way to communicate a status. Always include text labels or icons.

## 7.3 Layout Reference

```
┌────────────────────────────────────────────────────────────────┐
│ LOGO     Presco Hospital       Branch ▼       Desk ▼    User ▼ │
├───────────────┬────────────────────────────────────────────────┤
│               │                                                │
│ Dashboard     │ Page Title                    Search / Actions │
│               │                                                │
│ Registration  │ ┌────────────┐ ┌────────────┐ ┌─────────────┐  │
│               │ │ Metric     │ │ Metric     │ │ Metric      │  │
│ Encounters    │ └────────────┘ └────────────┘ └─────────────┘  │
│               │                                                │
│ OPD Billing   │ Main Content / Work Area                       │
│               │                                                │
│ IPD Billing   │                                                │
│               │                                                │
│ Payments      │                                                │
│               │                                                │
│ Reports       │                                                │
│               │                                                │
│ Masters       │                                                │
│               │                                                │
│ Users         │                                                │
│               │                                                │
├───────────────┴────────────────────────────────────────────────┤
│ System status / Build information                              │
└────────────────────────────────────────────────────────────────┘
```

---

# 8. Navigation Structure

```mermaid
flowchart TD
    A[Login]
    B[Dashboard]
    C[Registration and Encounters]
    D[OPD Billing]
    E[IPD Billing]
    F[Payments and Advances]
    G[Adjustments and Refunds]
    H[Resource Management]
    I[Reports]
    J[Masters]
    K[Users and Settings]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    B --> G
    B --> H
    B --> I
    B --> J
    B --> K
```

## 8.1 Sidebar Navigation

Suggested navigation:

```markup
Dashboard

PATIENT OPERATIONS
  Patient Registration
  Patient Search
  Encounters

BILLING
  OPD Billing
  IPD Billing
  Estimates
  Final Bills

RESOURCES
  Wards and Beds
  Doctor Scheduling

FINANCE
  Receipts
  Advances
  Payer Receivables
  Refunds and Credit Notes
  Counter Management

REPORTS
  Billing Reports
  Collection Reports
  Outstanding Reports
  Audit Reports

ADMINISTRATION
  Masters
  Users and Roles
  Branches and Desks
  Settings
```

Only show navigation items the user is authorized to access. Still enforce authorization on every backend route.

---

# 9. Screen-by-Screen UI Reference

## 9.1 Login Screen

### Purpose

Allow employees to authenticate using their username or registered email.

### Layout

```
┌─────────────────────────────────────┐
│          PRESCO BILLING             │
│                                     │
│        Welcome Back                 │
│                                     │
│   [ Username ] [ Email ]            │
│                                     │
│   Username / Email                  │
│   ┌─────────────────────────────┐   │
│   │                             │   │
│   └─────────────────────────────┘   │
│                                     │
│   Password                          │
│   ┌─────────────────────────────┐   │
│   │                             │   │
│   └─────────────────────────────┘   │
│                                     │
│            [ Sign In ]              │
│                                     │
│       Forgot Password?              │
└─────────────────────────────────────┘
```

### UI Behaviour

- Username and Email are separate tabs.
- Switching tabs changes the identifier field.
- Show password visibility toggle.
- Show validation messages near fields.
- Never expose whether an unrelated account exists through an unsafe error message.

## 9.2 Dashboard

### Purpose

Give the employee an overview of the work relevant to their permissions.

### Suggested sections

- Today's billing.
- Today's collections.
- Active IPD admissions.
- Pending approvals.
- Outstanding balances.
- Counter status.
- Recent activity.

### Visual storytelling

The user logs in and immediately understands:

1. What is happening today?
2. What requires attention?
3. Which tasks are pending?
4. Where should they go next?

## 9.3 Patient Registration

### Layout

```
Patient Registration

Patient Search
[ UHID / Name / Mobile ] [ Search ]

--------------------------------------------

Patient Information

Full Name           Date of Birth
Gender              Mobile Number
Address             Payer Category
Emergency Contact

--------------------------------------------

[ Save Patient ]  [ Clear ]
```

### UI Behaviour

- Search existing patients before registration.
- Display possible duplicates.
- Do not silently merge patients.
- Generate UHID on successful creation.
- Show success confirmation and the patient reference.

## 9.4 Encounter Creation

### Layout

```
Create Encounter

Patient Information
Patient Name:
UHID:

Encounter Type
[ OPD ] [ IPD ] [ Emergency ]

Department:
Doctor:
Payer:
Tariff:

For IPD:
Ward:
Room:
Bed:

[ Create Encounter ]
```

### UI Behaviour

- Encounter type controls relevant fields.
- IPD requires the appropriate admission and resource workflow.
- OPD does not display irrelevant bed assignment fields.
- Resource availability is checked at the appropriate allocation stage.

## 9.5 OPD Billing Workspace

This is a high-frequency operational screen.

### Suggested layout

```
┌──────────────────────────────────────────────────────────────┐
│ OPD BILLING                                                  │
├──────────────────────────────────────────────────────────────┤
│ Patient: [Search Patient]     Encounter: [Select]            │
│ Doctor:  [Select]             Tariff:    [Select]            │
├──────────────────────────────────────────────────────────────┤
│ Service Search                                               │
│ [Search service code or name........................]        │
├──────────────────────────────────────────────────────────────┤
│ Service          Qty   Rate   Discount   Tax    Net          │
│ Consultation      1     600      0        0     600          │
│ Laboratory        1     400      0        0     400          │
├──────────────────────────────────────────────────────────────┤
│ Gross Amount                                      ₹1,000     │
│ Discount                                          ₹0         │
│ Tax                                               ₹0         │
│ Net Amount                                        ₹1,000     │
├──────────────────────────────────────────────────────────────┤
│ [Save Draft] [Preview] [Post Invoice]                        │
└──────────────────────────────────────────────────────────────┘
```

### UI Behaviour

- Search service by code or name.
- Add line items quickly.
- Allow draft editing.
- Show the source of the selected tariff.
- Display approval requirement for unauthorized discounts.
- Recalculate totals on the server before posting.
- Prevent duplicate invoice posting.

## 9.6 IPD Billing Workspace

### Suggested layout

```
IPD BILLING

Patient: Patient Name
UHID:    Patient Number
Admission: Date
Ward:    Ward Name
Bed:     Bed Number
Doctor:  Consultant

------------------------------------------------

[Charge Sheet] [Packages] [Deposits]
[Provisional Bill] [Final Bill] [Payments] [Audit]

------------------------------------------------

Running Charges

Room Charges
Laboratory
Radiology
Procedures
Other Services

------------------------------------------------

Gross Charges
Discounts
Tax
Net Charges
Available Deposit
Patient Balance
Payer Balance

------------------------------------------------

[Add Charge] [Preview Bill] [Final Bill]
```

### UI Behaviour

- Display the admission context.
- Display chronological charges.
- Clearly distinguish pending and posted charges.
- Show package inclusion status.
- Show deposits separately from collections.
- Block finalization while unresolved mandatory charges exist.

## 9.7 Ward and Bed Management

### Visual reference

```
WARD MANAGEMENT

Ward A                         Capacity: 20

┌─────────┬─────────┬─────────┬─────────┐
│ Bed 001 │ Bed 002 │ Bed 003 │ Bed 004 │
│ Occupied│Available│ Locked  │Occupied │
├─────────┼─────────┼─────────┼─────────┤
│ Bed 005 │ Bed 006 │ Bed 007 │ Bed 008 │
│Available│Occupied │Available│Occupied │
└─────────┴─────────┴─────────┴─────────┘

Legend:
Available | Temporarily Locked | Occupied | Maintenance
```

### UI Behaviour

- Show current resource state.
- A locked bed should visibly indicate that another employee is processing its allocation.
- Do not show another employee's sensitive transaction details.
- Refresh status from the backend.
- Never assume a bed is available based only on an old screen state.
- The backend must revalidate availability before confirming allocation.

## 9.8 Doctor Scheduling

### Suggested layout

```
DOCTOR SCHEDULING

Doctor: [Select]
Department: [Select]
Date: [Select]

Time          Status
09:00 AM      Available
09:30 AM      Booked
10:00 AM      Temporarily Locked
10:30 AM      Available
11:00 AM      Available

[Select Slot] [Confirm Appointment]
```

Appointment overlap must be checked by the backend.

## 9.9 Payments and Advances

### Suggested layout

```
PAYMENT COLLECTION

Patient:
Encounter:
Invoice:

Invoice Amount:       ₹9,000
Advance Available:    ₹2,000
Outstanding:          ₹7,000

Payment Mode:
[ Cash ] [ UPI ] [ Card ] [ Bank Transfer ]

Payment Amount:
[ ₹ ]

Reference:
[ ]

[Add Payment Mode]
[Collect Payment]
[Print Receipt]
```

For split payments, allow multiple payment lines.

The receipt must show the actual amount collected and each payment mode.

## 9.10 Refund and Credit Note

### Suggested layout

```
ADJUSTMENT REQUEST

Original Document:
Document Type:
Document Number:

Requested Amount:
Reason:

Supporting Reference:

[Submit for Approval]
```

Approvers should see:

- Original document.
- Original amount.
- Already refunded/adjusted amount.
- Remaining eligible amount.
- Requestor.
- Reason.
- Approval history.

## 9.11 Reports

Use filters above the report:

```
REPORTS

Report Type: [Collection Register]
Date From:   [Date]
Date To:     [Date]
Branch:      [Branch]
Counter:     [Counter]

[Generate Report] [Export CSV] [Print]

------------------------------------------------

Results Table

Receipt | Patient | Cashier | Mode | Amount | Status

------------------------------------------------

Total Collections
Cash:
UPI:
Card:
Other:
```

All displayed totals must be derived from real database records.

---

# 10. Visual Storytelling — End-to-End User Journeys

Visual storytelling describes what the user sees, what the user does and what the system does behind the scenes.

It is not merely a collection of screenshots.

## 10.1 Journey A — Patient Registration to OPD Payment

**Story:** A front-desk employee registers a patient, creates an encounter, and a billing employee posts the bill.

```mermaid
flowchart TD
    A[Front Desk Login]
    B[Dashboard]
    C[Search Patient]
    D{Patient Exists?}
    E[Register New Patient]
    F[Open Patient Profile]
    G[Create OPD Encounter]
    H[Billing Employee Opens Encounter]
    I[Add Services]
    J[Preview Invoice]
    K[Post Invoice]
    L[Cashier Collects Payment]
    M[Generate Receipt]

    A --> B --> C --> D
    D -->|No| E --> F
    D -->|Yes| F
    F --> G --> H --> I --> J --> K --> L --> M
```

### Data Changes

| Action | Database effect |
| --- | --- |
| Register patient | Insert `patients` |
| Create encounter | Insert `encounters` |
| Add draft items | Insert `billing_drafts` and `billing_draft_lines` |
| Post invoice | Insert `invoices` and `invoice_lines` |
| Create liabilities | Insert `invoice_liabilities` |
| Collect payment | Insert `receipts` and `receipt_modes` |
| Allocate payment | Insert `payment_allocations` |
| Audit actions | Insert `audit_logs` |

## 10.2 Journey B — IPD Admission and Bed Allocation

**Story:** An admission employee selects an available bed. Another employee cannot reserve that same bed while the first allocation is in progress.

```mermaid
sequenceDiagram
    participant A as Employee A
    participant UI as Application
    participant DB as MySQL
    participant B as Employee B

    A->>UI: Select available bed
    UI->>DB: Acquire resource lock
    DB-->>UI: Lock acquired
    UI-->>A: Bed temporarily reserved

    B->>UI: Select same bed
    UI->>DB: Attempt lock
    DB-->>UI: Resource already locked
    UI-->>B: Temporarily unavailable

    A->>UI: Confirm admission
    UI->>DB: Validate and convert lock
    DB-->>UI: Bed allocated
    UI-->>A: Admission confirmed

    B->>UI: Refresh availability
    UI-->>B: Bed occupied
```

## 10.3 Journey C — Desk Switching With an Unfinished Draft

```mermaid
flowchart TD
    A[Employee works at Desk A]
    B[Creates Draft]
    C[Attempts Desk Switch]
    D[Warning: Draft is unfinished]
    E{Confirm Switch?}
    F[Remain at Desk A]
    G[Save Draft and Switch]
    H[Draft remains associated with Desk A]
    I[Employee works at Desk B]

    A --> B --> C --> D --> E
    E -->|No| F
    E -->|Yes| G --> H --> I
```

A draft is not automatically transferred to the new desk.

Only its creator can access or cancel it, and it remains associated with the original desk.

## 10.4 Journey D — IPD Final Bill

```mermaid
flowchart TD
    A[Open IPD Encounter]
    B[Review Charge Sheet]
    C[Review Packages]
    D[Review Deposits]
    E[Check Pending Charges]
    F{All Required Items Resolved?}
    G[Resolve or Authorized Waiver]
    H[Preview Final Bill]
    I[Post Final Invoice]
    J[Apply Deposit]
    K[Collect Patient Share]
    L[Record Payer Outstanding]
    M[Financial Clearance]

    A --> B --> C --> D --> E --> F
    F -->|No| G --> E
    F -->|Yes| H --> I --> J --> K --> L --> M
```

---

# 11. UI State and Feedback Standards

Every important screen must clearly communicate its current state.

## 11.1 Common States

| State | UI feedback |
| --- | --- |
| Loading | Progress indicator |
| Empty | Clear explanation and next action |
| Success | Confirmation message |
| Validation error | Field-level error |
| Permission denied | Access denied message |
| Resource locked | Temporarily unavailable |
| Resource occupied | Already allocated |
| Pending approval | Approval status |
| Draft | Clearly marked as draft |
| Posted | Clearly marked as posted |
| Cancelled | Cancelled status and reason |
| Reversed | Reversal reference |

## 11.2 Avoid Ambiguous Statuses

Do not use a generic "Completed" status for unrelated business operations.

Distinguish:

- Invoice posted.
- Payment collected.
- Payment allocated.
- Encounter closed.
- Financially cleared.
- Resource allocated.
- Resource temporarily locked.

These represent different business states.

---

# 12. UI Components to Reuse

Build reusable Blade components.

| Component | Purpose |
| --- | --- |
| `app-sidebar` | Main navigation |
| `app-header` | Hospital, branch, desk and user context |
| `page-header` | Page title and actions |
| `status-badge` | Display business status |
| `data-table` | Standardized lists |
| `search-field` | Patient, invoice and service searches |
| `form-field` | Consistent inputs and validation |
| `money-display` | INR currency formatting |
| `confirmation-modal` | Destructive or sensitive actions |
| `approval-panel` | Maker-checker requests |
| `audit-timeline` | Transaction history |
| `empty-state` | Empty data feedback |
| `resource-card` | Bed or doctor-slot state |
| `document-preview` | Printable invoice/receipt |

Use server-side authorization to determine whether actions are available.

---

# 13. Important UI and Backend Separation

The UI must never be treated as the authority for business decisions.

| UI responsibility | Backend responsibility |
| --- | --- |
| Show available beds | Verify and acquire resource lock |
| Preview invoice total | Recalculate final invoice |
| Display payment balance | Verify allocation limits |
| Show role-specific actions | Enforce permissions |
| Display draft | Verify ownership and desk scope |
| Show branch selection | Validate branch scope |
| Display approval state | Validate approval rights |
| Show tariff | Resolve applicable tariff |

A user manipulating HTML, JavaScript or direct HTTP requests must not be able to bypass these rules.

---

# 14. Development Sequence

Implement the application in this order.

| Step | Module | Required foundation |
| --- | --- | --- |
| 1 | Organization structure | Hospitals, branches, desks |
| 2 | User and authentication | Users, roles, permissions, scopes |
| 3 | Masters | Departments, doctors, wards, beds, services, tariffs |
| 4 | Patient management | Patients and encounters |
| 5 | OPD billing | Drafts, charges and invoices |
| 6 | Payments | Receipts, allocations and deposits |
| 7 | IPD billing | Bed stays, charges and final bills |
| 8 | Resource locking | Atomic lock acquisition and renewal |
| 9 | Adjustments | Credit notes, refunds and reversals |
| 10 | Counters | Shifts and reconciliation |
| 11 | Reporting | Reports and exports |
| 12 | Audit and hardening | Concurrency, access and regression tests |

Do not build all screens before the database and transaction rules are validated.

Implement each module as a complete vertical slice:

```
Database Migration
      ↓
Model and Relationships
      ↓
Form Request
      ↓
Policy / Authorization
      ↓
Service
      ↓
Controller
      ↓
Blade View
      ↓
Feature and Unit Tests
```

---

# 15. Implementation Checklist

## Database

- [ ]  All tables have appropriate primary keys.
- [ ]  Foreign keys are defined.
- [ ]  Unique constraints are defined.
- [ ]  Important search columns are indexed.
- [ ]  Hospital scope is enforced.
- [ ]  Financial columns use DECIMAL.
- [ ]  Posted records preserve snapshots.
- [ ]  Audit records are protected.
- [ ]  Resource locking is atomic.
- [ ]  Idempotency is implemented.

## Backend

- [ ]  Authorization policies exist.
- [ ]  Form Requests validate input.
- [ ]  Financial calculations are centralized.
- [ ]  Transactions are used for posting.
- [ ]  Deadlocks are handled with bounded retry.
- [ ]  Email is queued.
- [ ]  Resource locks can renew and expire.
- [ ]  Posted records cannot be silently edited.

## UI

- [ ]  Navigation is permission-aware.
- [ ]  Branch and desk context is visible.
- [ ]  Forms have clear validation.
- [ ]  Draft and posted states are distinguishable.
- [ ]  Resource locks are visible.
- [ ]  Financial summaries are readable.
- [ ]  Print layouts are usable.
- [ ]  Tables support practical search and filters.
- [ ]  Important operations require confirmation.

## Testing

- [ ]  Hospital isolation tests.
- [ ]  Branch and desk scope tests.
- [ ]  Role authorization tests.
- [ ]  Duplicate invoice posting tests.
- [ ]  Payment allocation tests.
- [ ]  Resource locking concurrency tests.
- [ ]  Draft ownership tests.
- [ ]  Refund and reversal tests.
- [ ]  Report reconciliation tests.

---

# 16. Decisions Still Requiring Confirmation

The following details should not be invented during implementation:

1. Final patient UHID format.
2. Tariff precedence when multiple rates match.
3. Room-charge cutoff and rounding.
4. Discount approval thresholds.
5. Package cancellation and replacement behaviour.
6. Payer credit approval rules.
7. Tax classification and actual rates.
8. Invoice and receipt numbering formats.
9. Final print layouts.
10. Exact Branch Administrator mapping to the fixed roles.
11. Exact resource-lock renewal heartbeat and maximum lifetime.
12. Final bulk employee import columns.
13. Exact handling of drafts belonging to deactivated or soft-deleted employees.

Where a decision is not confirmed, implement a configuration or clearly documented placeholder only when that is safe. Do not invent a business rule that affects money, patient access or resource allocation.

---

# 17. Final Engineering Principles

The following principles govern all P0 implementation work:

- A patient is not an encounter.
- An encounter is not an invoice.
- An invoice is not a receipt.
- A receipt is not automatically an allocation.
- A deposit is not revenue.
- A payer allocation is not cash collection.
- A resource lock is not a confirmed allocation.
- A draft is not a posted transaction.
- A reversal does not erase the original transaction.
- A hidden UI action does not replace backend authorization.

**The goal is not merely to build screens that look like hospital software. The goal is to build a system where every patient, resource, invoice, payment and correction has a valid state, a clear relationship and an auditable history.**