

# Presco Hospital Billing
## Database Foundation & User Management Schema

**Document Version:** 1.0  
**Product Version:** P0 – MVP  
**Technology Stack:** Laravel, MySQL (InnoDB)  
**Status:** Design baseline approved; migration implementation pending review.

---

## 1. Purpose

This document defines the initial database foundation for the Presco Hospital Billing application.

It covers:

- Hospital and branch structure.
- Department and desk management.
- Employee accounts and location assignments.
- Role-based access control (RBAC).
- Account activation.
- Email OTP verification and recovery.
- Device sessions and refresh-token management.
- Email delivery tracking.
- Security and activity auditing.

The objective is to establish a consistent database structure so backend development and database migration work can proceed in parallel.

## 2. Database Design Principles

1. Use MySQL with the InnoDB storage engine.
2. Use `BIGINT UNSIGNED` auto-increment primary keys.
3. Use foreign keys to maintain referential integrity.
4. Use unique constraints for business identifiers.
5. Use soft deletion where historical records must be retained.
6. Never physically delete records that are referenced by historical transactions.
7. Store passwords, activation PINs, OTPs and refresh tokens securely hashed.
8. Use transactions for operations involving multiple related tables.
9. Store monetary values using `DECIMAL`, not floating-point types.
10. Maintain audit records for sensitive operations.

---

## 3. Database Tables Overview

The approved design baseline contains 16 tables.

| No. | Table | Responsibility |
|---:|---|---|
| 1 | `hospitals` | Hospital master |
| 2 | `users` | Employee accounts |
| 3 | `branches` | Hospital branches |
| 4 | `departments` | Branch departments |
| 5 | `desks` | Branch desks/counters |
| 6 | `employee_branches` | Employee branch assignments |
| 7 | `employee_desks` | Employee desk assignments |
| 8 | `roles` | Predefined system roles |
| 9 | `user_roles` | Employee role assignments |
| 10 | `permissions` | System permissions |
| 11 | `role_permissions` | Role-permission mapping |
| 12 | `account_activation_pins` | Employee activation PINs |
| 13 | `email_otps` | Recovery OTPs |
| 14 | `user_sessions` | Device sessions and refresh tokens |
| 15 | `email_delivery_logs` | Email delivery tracking |
| 16 | `audit_logs` | Security and activity auditing |

---

## 4. Organization Structure

### 4.1 `hospitals`

Stores independent hospital organizations.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `code` | VARCHAR(30) | UNIQUE, NOT NULL |
| `name` | VARCHAR(150) | NOT NULL |
| `address` | TEXT | NOT NULL |
| `contact_number` | VARCHAR(20) | NULL |
| `contact_email` | VARCHAR(255) | NULL |
| `status` | VARCHAR(20) | DEFAULT `active` |
| `created_at` | TIMESTAMP | Laravel timestamp |
| `updated_at` | TIMESTAMP | Laravel timestamp |

**Rules:**

- Hospital code must be unique.
- Hospitals can be activated or deactivated.
- Hospital records must not be physically deleted while dependent records exist.

### 4.2 `branches`

Stores branches belonging to hospitals.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `hospital_id` | BIGINT UNSIGNED | FK → `hospitals.id`, NOT NULL |
| `code` | VARCHAR(30) | NOT NULL |
| `name` | VARCHAR(150) | NOT NULL |
| `bed_capacity` | INT UNSIGNED | NOT NULL, DEFAULT `0` |
| `status` | VARCHAR(20) | DEFAULT `active` |
| `created_at` | TIMESTAMP | Laravel timestamp |
| `updated_at` | TIMESTAMP | Laravel timestamp |

**Constraints:**

- `UNIQUE(hospital_id, code)`
- Each branch belongs to exactly one hospital.
- Branch deactivation must not remove historical transactions.

### 4.3 `departments`

Stores departments separately under each branch.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `branch_id` | BIGINT UNSIGNED | FK → `branches.id`, NOT NULL |
| `code` | VARCHAR(30) | NOT NULL |
| `name` | VARCHAR(150) | NOT NULL |
| `specialty` | VARCHAR(150) | NULL |
| `status` | VARCHAR(20) | DEFAULT `active` |
| `created_at` | TIMESTAMP | Laravel timestamp |
| `updated_at` | TIMESTAMP | Laravel timestamp |

**Constraint:** `UNIQUE(branch_id, code)`

Each department belongs to one branch.

### 4.4 `desks`

Stores desks or counters within a branch.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `branch_id` | BIGINT UNSIGNED | FK → `branches.id`, NOT NULL |
| `code` | VARCHAR(30) | NOT NULL |
| `name` | VARCHAR(150) | NOT NULL |
| `status` | VARCHAR(20) | DEFAULT `active` |
| `created_at` | TIMESTAMP | Laravel timestamp |
| `updated_at` | TIMESTAMP | Laravel timestamp |

**Constraint:** `UNIQUE(branch_id, code)`

Desk access is assigned independently to employees. A branch assignment does not automatically grant access to all desks.

---

## 5. Employee Management

### 5.1 `users`

Stores employee accounts.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `hospital_id` | BIGINT UNSIGNED | FK → `hospitals.id`, NOT NULL |
| `employee_id` | VARCHAR(50) | NOT NULL |
| `username` | VARCHAR(150) | UNIQUE, NOT NULL |
| `name` | VARCHAR(150) | NOT NULL |
| `email` | VARCHAR(255) | NOT NULL |
| `mobile_number` | VARCHAR(20) | NULL |
| `password` | VARCHAR(255) | NULL until activation |
| `status` | VARCHAR(30) | NOT NULL |
| `email_verified_at` | TIMESTAMP | NULL |
| `created_by` | BIGINT UNSIGNED | FK → `users.id`, NULL |
| `created_at` | TIMESTAMP | Laravel timestamp |
| `updated_at` | TIMESTAMP | Laravel timestamp |
| `deleted_at` | TIMESTAMP | NULL, soft deletion |

**Unique constraints:**

```sql
UNIQUE (hospital_id, employee_id);
UNIQUE (username);
UNIQUE (hospital_id, email);
UNIQUE (hospital_id, mobile_number);
```

MySQL permits multiple `NULL` values in a unique index, allowing employees to have no mobile number.

**Employee account rules:**

- Each employee belongs to exactly one hospital.
- Employee ID is alphanumeric.
- Employee ID may be manually entered or auto-generated by an authorized administrator.
- Username format: `{HOSPITAL_CODE}-EMP{EMPLOYEE_ID}`.
- Username is immutable after creation.
- Employee email is unique within the hospital.
- Mobile number is optional and unique within the hospital when supplied.
- Deactivation immediately denies authentication and revokes refresh sessions.
- Soft deletion preserves historical records.
- Deleted employee IDs and usernames must not be reused.

### 5.2 `employee_branches`

Maps employees to the branches they are authorized to access.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `user_id` | BIGINT UNSIGNED | FK → `users.id`, NOT NULL |
| `branch_id` | BIGINT UNSIGNED | FK → `branches.id`, NOT NULL |
| `created_at` | TIMESTAMP | NOT NULL |

**Constraint:**

```sql
UNIQUE (user_id, branch_id);
```

An employee can access multiple branches within their hospital.

### 5.3 `employee_desks`

Maps employees to explicitly authorized desks.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `user_id` | BIGINT UNSIGNED | FK → `users.id`, NOT NULL |
| `desk_id` | BIGINT UNSIGNED | FK → `desks.id`, NOT NULL |
| `created_at` | TIMESTAMP | NOT NULL |

**Constraint:**

```sql
UNIQUE (user_id, desk_id);
```

**Important integrity rules:**

- The employee and desk must belong to the same hospital.
- The employee must have access to the desk's branch.
- Branch membership alone does not grant desk access.

---

## 6. Role-Based Access Control (RBAC)

### 6.1 `roles`

Stores predefined employee roles.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `name` | VARCHAR(100) | NOT NULL |
| `slug` | VARCHAR(100) | UNIQUE, NOT NULL |
| `description` | VARCHAR(255) | NULL |
| `created_at` | TIMESTAMP | Laravel timestamp |
| `updated_at` | TIMESTAMP | Laravel timestamp |

**Predefined roles:**

1. Hospital Administrator
2. Branch Administrator
3. Registration / Front Desk
4. Billing Executive
5. Cashier
6. Billing Supervisor
7. Insurance / Corporate Desk
8. Accounts / Finance
9. Auditor / Read Only

### 6.2 `user_roles`

Maps employees to their assigned roles.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `user_id` | BIGINT UNSIGNED | FK → `users.id`, NOT NULL |
| `role_id` | BIGINT UNSIGNED | FK → `roles.id`, NOT NULL |
| `is_primary` | BOOLEAN | DEFAULT `false` |
| `created_at` | TIMESTAMP | NOT NULL |

**Constraint:**

```sql
UNIQUE (user_id, role_id);
```

**Rules:**

- Every employee must have exactly one primary role.
- An employee may have additional approved roles.
- Effective permissions are combined from assigned roles.
- Roles do not automatically grant branch or desk access.

### 6.3 `permissions`

Stores individual system permissions.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `name` | VARCHAR(100) | NOT NULL |
| `slug` | VARCHAR(150) | UNIQUE, NOT NULL |
| `description` | VARCHAR(255) | NULL |
| `created_at` | TIMESTAMP | Laravel timestamp |
| `updated_at` | TIMESTAMP | Laravel timestamp |

Illustrative permission slugs:

- `patient.create`
- `patient.view`
- `invoice.create`
- `invoice.cancel`
- `payment.collect`
- `refund.process`
- `report.view`
- `user.manage`

The complete permission catalogue should be derived from the approved P0 workflows.

### 6.4 `role_permissions`

Maps permissions to roles.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `role_id` | BIGINT UNSIGNED | FK → `roles.id`, NOT NULL |
| `permission_id` | BIGINT UNSIGNED | FK → `permissions.id`, NOT NULL |
| `created_at` | TIMESTAMP | NOT NULL |

**Constraint:**

```sql
UNIQUE (role_id, permission_id);
```

---

## 7. Account Activation and Recovery

### 7.1 `account_activation_pins`

Stores hashed activation PIN records.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `user_id` | BIGINT UNSIGNED | FK → `users.id`, NOT NULL |
| `pin_hash` | VARCHAR(255) | NOT NULL |
| `expires_at` | TIMESTAMP | NOT NULL |
| `used_at` | TIMESTAMP | NULL |
| `created_at` | TIMESTAMP | NOT NULL |

**Rules:**

- Activation PIN is 8-character alphanumeric.
- PIN expires after six hours.
- Only the hash is stored.
- PIN is single-use.
- Successful activation invalidates the PIN.
- Regeneration invalidates the previous active PIN.
- Failed attempts and request frequency must be rate-limited.

### 7.2 `email_otps`

Stores OTP records for account recovery.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `user_id` | BIGINT UNSIGNED | FK → `users.id`, NOT NULL |
| `otp_hash` | VARCHAR(255) | NOT NULL |
| `purpose` | VARCHAR(40) | NOT NULL |
| `expires_at` | TIMESTAMP | NOT NULL |
| `used_at` | TIMESTAMP | NULL |
| `attempts` | SMALLINT UNSIGNED | DEFAULT `0` |
| `created_at` | TIMESTAMP | NOT NULL |

**Purpose values:**

- `password_recovery`
- `device_recovery`

**Rules:**

- OTPs are stored as hashes.
- OTPs are single-use and time-limited.
- Expired or used OTPs must be rejected.
- Failed verification attempts must be limited.
- A new OTP invalidates the previous active OTP for the same user and purpose.

---

## 8. Device Sessions and Authentication

### 8.1 `user_sessions`

Stores employee device sessions and refresh-token information.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `user_id` | BIGINT UNSIGNED | FK → `users.id`, NOT NULL |
| `refresh_token_hash` | VARCHAR(255) | NOT NULL |
| `device_name` | VARCHAR(150) | NULL |
| `ip_address` | VARCHAR(45) | NULL |
| `user_agent` | TEXT | NULL |
| `expires_at` | TIMESTAMP | NOT NULL |
| `last_used_at` | TIMESTAMP | NULL |
| `revoked_at` | TIMESTAMP | NULL |
| `created_at` | TIMESTAMP | NOT NULL |
| `updated_at` | TIMESTAMP | NOT NULL |

### Authentication configuration

| Parameter | Configuration |
|---|---|
| Access token lifetime | 15 minutes |
| Refresh token lifetime | 7 days |
| Refresh token storage | Secure hash |
| Refresh token rotation | Required |
| Refresh token reuse detection | Required |
| Logout | Revoke session |
| Active device sessions | One per employee |

**Rules:**

1. Refresh tokens must never be stored in plaintext.
2. Refreshing a session rotates the refresh token.
3. The previous refresh token must be invalidated.
4. Reuse of an invalidated refresh token must trigger security handling.
5. A new login must not silently replace an existing active session.
6. The employee must explicitly confirm termination of the previous session.
7. Deactivation and password reset revoke existing sessions.
8. Revoked sessions must not be restored through reactivation.

---

## 9. Email Delivery Tracking

### 9.1 `email_delivery_logs`

Tracks delivery of activation and recovery emails.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `user_id` | BIGINT UNSIGNED | FK → `users.id`, NULL |
| `recipient_email` | VARCHAR(255) | NOT NULL |
| `email_type` | VARCHAR(50) | NOT NULL |
| `status` | VARCHAR(30) | NOT NULL |
| `attempt_count` | SMALLINT UNSIGNED | DEFAULT `0` |
| `last_error` | TEXT | NULL |
| `sent_at` | TIMESTAMP | NULL |
| `created_at` | TIMESTAMP | NOT NULL |
| `updated_at` | TIMESTAMP | NOT NULL |

**Status values:**

- `pending`
- `processing`
- `sent`
- `failed`
- `retry_pending`

**Rules:**

- Failed email deliveries can be retried.
- Retrying an email must not regenerate the activation PIN or OTP.
- Email logs must never store passwords, plaintext PINs, OTPs or raw tokens.
- Delivery status must be updated as the background job progresses.

---

## 10. Audit and Security Logging

### 10.1 `audit_logs`

Records important employee and security activities.

| Column | Type | Constraints |
|---|---|---|
| `id` | BIGINT UNSIGNED | PK, AUTO_INCREMENT |
| `user_id` | BIGINT UNSIGNED | FK → `users.id`, NULL |
| `action` | VARCHAR(100) | NOT NULL |
| `entity_type` | VARCHAR(100) | NULL |
| `entity_id` | BIGINT UNSIGNED | NULL |
| `description` | TEXT | NULL |
| `ip_address` | VARCHAR(45) | NULL |
| `created_at` | TIMESTAMP | NOT NULL |

**Example actions:**

- `user.created`
- `user.updated`
- `user.deactivated`
- `user.reactivated`
- `user.deleted`
- `role.assigned`
- `login.success`
- `login.failed`
- `session.revoked`
- `password.reset`
- `activation.pin.generated`

**Rules:**

- Audit records are append-only.
- Sensitive credentials must never be logged.
- Historical audit records must be retained.
- `user_id` may be NULL for system-generated actions or unavailable actors.

---

## 11. Entity Relationship Diagram

```mermaid
erDiagram
    HOSPITALS ||--o{ USERS : employs
    HOSPITALS ||--o{ BRANCHES : contains

    BRANCHES ||--o{ DEPARTMENTS : contains
    BRANCHES ||--o{ DESKS : contains

    USERS ||--o{ EMPLOYEE_BRANCHES : assigned
    BRANCHES ||--o{ EMPLOYEE_BRANCHES : accessible

    USERS ||--o{ EMPLOYEE_DESKS : assigned
    DESKS ||--o{ EMPLOYEE_DESKS : accessible

    USERS ||--o{ USER_ROLES : receives
    ROLES ||--o{ USER_ROLES : assigned

    ROLES ||--o{ ROLE_PERMISSIONS : grants
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : included

    USERS ||--o{ ACCOUNT_ACTIVATION_PINS : receives
    USERS ||--o{ EMAIL_OTPS : receives
    USERS ||--o{ USER_SESSIONS : owns

    USERS o|--o{ EMAIL_DELIVERY_LOGS : associated
    USERS o|--o{ AUDIT_LOGS : performs
    USERS o|--o{ USERS : creates
```

---

## 12. Migration Dependency Order

Create migrations in dependency order to avoid foreign-key errors.

| Order | Tables |
|---:|---|
| 1 | `hospitals` |
| 2 | `roles`, `permissions` |
| 3 | `branches` |
| 4 | `users` |
| 5 | `departments`, `desks` |
| 6 | `employee_branches`, `employee_desks` |
| 7 | `user_roles`, `role_permissions` |
| 8 | `account_activation_pins`, `email_otps` |
| 9 | `user_sessions` |
| 10 | `email_delivery_logs`, `audit_logs` |

**Important:** Laravel's default `users` migration must be adapted rather than creating a second `users` table. Review the default password reset and session tables separately; they do not replace the custom OTP and refresh-token structures defined here.

---

## 13. Integrity and Implementation Review Items

The following items require explicit technical handling during migration and backend implementation.

### 13.1 Cross-hospital assignments

Foreign keys on `employee_branches` and `employee_desks` alone do not guarantee that an employee and their assigned location belong to the same hospital.

Implementation must validate:

- `users.hospital_id` matches the branch's hospital.
- `users.hospital_id` matches the desk's branch hospital.
- The employee has an assignment to the branch before receiving desk access.

If database-level enforcement is required, evaluate composite foreign keys and supporting unique indexes.

### 13.2 Primary role enforcement

The `user_roles` table requires exactly one primary role per employee.

A normal unique constraint on `(user_id, role_id)` does not guarantee one primary role.

Use transactional role assignment and an appropriate MySQL enforcement strategy. Ensure role changes cannot leave an employee with zero or multiple primary roles.

### 13.3 Refresh-token rotation

Rotation and reuse detection require careful transaction handling. Define how previously rotated token hashes are retained or otherwise recognized so reuse can be detected.

### 13.4 Email delivery attempts

The current `email_delivery_logs` baseline contains an attempt counter and last error. If individual historical delivery attempts must be independently auditable, evaluate a separate delivery-attempt table before finalizing implementation.

### 13.5 Account activation and OTP rate limits

The current activation PIN design does not include an explicit attempt counter. Rate limiting must be implemented and its persistence strategy finalized before production use.

### 13.6 Status values

Use consistent application constants or PHP enums for status fields and validate permitted values. Avoid inconsistent status strings across modules.

### 13.7 Deletion behavior

Use restrictive foreign-key behavior for important historical relationships. Avoid cascading deletion of users, hospitals, branches or other master records that may be referenced by transactions or audit records.

---

## 14. Laravel Implementation Notes

- Use Laravel migrations for schema creation.
- Use Eloquent models and relationships.
- Use database transactions for multi-table operations.
- Use Laravel validation for incoming data.
- Use secure password hashing.
- Never commit `.env` files or credentials.
- Keep migrations reversible wherever practical.
- Add indexes for frequently queried foreign keys and lookup fields.
- Seed predefined roles and permissions through database seeders.
- Do not seed real employee accounts or production credentials.

### Suggested model relationships

| Model | Relationship |
|---|---|
| Hospital | Has many Users |
| Hospital | Has many Branches |
| Branch | Belongs to Hospital |
| Branch | Has many Departments |
| Branch | Has many Desks |
| User | Belongs to Hospital |
| User | Belongs to many Branches |
| User | Belongs to many Desks |
| User | Belongs to many Roles |
| Role | Belongs to many Users |
| Role | Belongs to many Permissions |
| Permission | Belongs to many Roles |
| User | Has many UserSessions |
| User | Has many AuditLogs |

---

## 15. Approval and Scope

This document records the database design decisions approved during the P0 database foundation discussion.

The 16 tables form the current approved logical baseline.

The following are still implementation responsibilities and should be validated before merging migrations:

- Cross-hospital assignment enforcement.
- Exactly-one-primary-role enforcement.
- Refresh-token reuse detection.
- Persistent rate-limit handling.
- Detailed email delivery attempt history, if required.

This document does not claim that migrations have already been implemented or tested.

**Next development activity:** Implement and review Laravel migrations against this design before applying them to a shared or production database.

