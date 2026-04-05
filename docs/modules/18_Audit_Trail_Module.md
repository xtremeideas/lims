# Audit Trail Module
## Detailed Requirements Document

**Version:** 1.0
**Module:** Audit Trail
**Last Updated:** 2026-04-05

---

## Table of Contents

1. [Overview](#1-overview)
2. [Functional Requirements](#2-functional-requirements)
3. [User Stories](#3-user-stories)
4. [Data Model](#4-data-model)
5. [User Interface Requirements](#5-user-interface-requirements)
6. [Business Rules](#6-business-rules)
7. [Workflows](#7-workflows)
8. [Integration Points](#8-integration-points)
9. [Reports](#9-reports)
10. [Error Handling](#10-error-handling)
11. [Security Requirements](#11-security-requirements)
12. [Performance Requirements](#12-performance-requirements)

---

## 1. Overview

### 1.1 Purpose
The Audit Trail Module provides a centralized, tamper-proof record of all critical actions performed in the LIMS. It is essential for NABL accreditation (ISO/IEC 17025:2017), regulatory compliance, and internal governance. All data creation, modification, deletion, login/logout, and approval events are captured with complete before/after values.

### 1.2 Scope
This module covers:
- Centralized audit logging for all modules
- Before/after value capture for all data changes
- User action tracking (login, logout, data access)
- Tamper detection via cryptographic checksums
- Audit log viewer with search and filtering
- Audit log export for regulatory submission
- Data retention and archiving

### 1.3 Key Features
- Automatic audit logging via application framework interceptors
- Complete before/after value storage for every change
- Cryptographic hash chain for tamper detection
- Role-based audit log access
- Advanced search and filtering
- Regulatory-compliant export (PDF, Excel)
- Configurable retention period
- No-delete policy for audit records

### 1.4 Regulatory Context
The Audit Trail module directly supports the following regulatory requirements:
- **ISO/IEC 17025:2017 Clause 8.4**: Control of documented information
- **ISO/IEC 17025:2017 Clause 8.9**: Complaints
- **21 CFR Part 11**: Electronic records and electronic signatures
- **ALCOA+ Principles**: Attributable, Legible, Contemporaneous, Original, Accurate, Complete, Consistent, Enduring, Available

---

## 2. Functional Requirements

### 2.1 Audit Event Capture

#### 2.1.1 Event Types
**FR-AT-001**: System shall capture the following event types:

**Authentication Events:**
- USER_LOGIN: Successful login
- USER_LOGOUT: User logout
- LOGIN_FAILED: Failed login attempt
- PASSWORD_CHANGED: Password changed
- ACCOUNT_LOCKED: Account locked
- ACCOUNT_UNLOCKED: Account unlocked
- SESSION_EXPIRED: Session timeout

**Data Events:**
- RECORD_CREATED: New record created
- RECORD_UPDATED: Record modified
- RECORD_DELETED: Record deleted (soft delete)
- RECORD_VIEWED: Sensitive record accessed (configurable)

**Workflow Events:**
- RESULT_SUBMITTED: Test result submitted for review
- RESULT_APPROVED: Test result approved
- RESULT_REJECTED: Test result rejected
- SAMPLE_STATUS_CHANGED: Sample status changed
- TEST_ASSIGNED: Test assigned to technician
- INVOICE_GENERATED: Invoice created
- PAYMENT_RECORDED: Payment recorded

**System Events:**
- CONFIG_CHANGED: System configuration changed
- RULE_ACTIVATED: Business rule activated
- USER_ROLE_CHANGED: User role assignment changed
- PERMISSION_CHANGED: Permission changed

**Export Events:**
- REPORT_GENERATED: Report generated
- DATA_EXPORTED: Data exported to file
- AUDIT_LOG_EXPORTED: Audit log exported

#### 2.1.2 Captured Data Fields
**FR-AT-002**: Each audit record shall capture:
- **Audit ID**: Auto-generated sequential identifier
- **Timestamp**: Exact date and time (with timezone)
- **Event Type**: Category of event
- **Module**: Source module name
- **Entity Type**: Database table/entity name
- **Entity ID**: Primary key of affected record
- **Entity Label**: Human-readable identifier (e.g., sample number)
- **Action Description**: Human-readable action description
- **Field Name**: Specific field changed (for RECORD_UPDATED)
- **Old Value**: Value before change (for updates/deletes)
- **New Value**: Value after change (for creates/updates)
- **Change Data**: Full JSON diff for bulk changes
- **User ID**: User who performed action
- **User Name**: Username (stored, not referenced — for historical accuracy)
- **User IP Address**: IP of request
- **User Agent**: Browser/client information
- **Session ID**: Active session identifier
- **Request ID**: Unique request identifier for correlation
- **Remarks**: Optional additional context
- **Checksum**: SHA-256 hash of record for tamper detection
- **Previous Checksum**: Hash of previous record (hash chain)

#### 2.1.3 Module Coverage
**FR-AT-003**: Audit trail shall cover all modules:

| Module | Events Captured |
|--------|----------------|
| Sample Management | All CRUD + status changes |
| Test Management | All CRUD + assignment + result submission/approval |
| Equipment & Calibration | All CRUD + calibration records + status changes |
| User & Role Management | All user + role + permission changes + logins |
| Party Management | All CRUD + status changes |
| Billing & Invoicing | Invoice creation + payment + cancellation |
| Quality Control | OOS investigation + CAPA lifecycle |
| NABL Compliance | Certificate + scope changes |
| Dynamic Rules Engine | Rule creation + modification + activation |
| Reagent Inventory | Stock movements + expiry updates |
| System Configuration | Any setting changes |

### 2.2 Audit Log Search & View

#### 2.2.1 Search Capabilities
**FR-AT-004**: System shall support audit log search by:
- Date/time range
- User (username, name)
- Module
- Entity type and ID
- Event type
- IP address
- Keyword in action description

#### 2.2.2 Advanced Filtering
**FR-AT-005**: System shall support advanced filters:
- Combine multiple criteria (AND logic)
- Save filter as named preset
- Recent searches history
- Export filtered results

#### 2.2.3 Record Timeline View
**FR-AT-006**: System shall show full history for a specific record:
- Given entity type + entity ID
- Show all audit events in chronological order
- Show complete change history with before/after values
- Show who made each change
- Accessible from any master form

### 2.3 Tamper Detection

#### 2.3.1 Hash Chain
**FR-AT-007**: System shall implement cryptographic hash chain:
- Each audit record hashed with SHA-256
- Hash includes: record data + previous record's hash
- Broken chain indicates tamper attempt
- Verification tool available for administrators

#### 2.3.2 Verification
**FR-AT-008**: System shall provide audit integrity verification:
- Verify complete audit log integrity
- Identify specific records where chain is broken
- Log verification results
- Alert administrator on integrity breach

### 2.4 Audit Log Retention

#### 2.4.1 Retention Policy
**FR-AT-009**: System shall enforce retention policy:
- Minimum retention: 5 years (configurable per regulatory requirement)
- Audit records cannot be deleted (only archived)
- Archival moves records to separate archive table
- Archived records still searchable

#### 2.4.2 Archive Process
**FR-AT-010**: System shall archive old audit records:
- Scheduled archival job (monthly)
- Move records older than retention period to archive
- Generate archive summary report
- Maintain archive access for audit/regulatory purposes

---

## 3. User Stories

### US-AT-001: View Record History
**As a** Lab Manager
**I want to** see the complete change history of a sample
**So that** I can understand who changed what and when

**Acceptance Criteria:**
- All changes to the sample are visible in chronological order
- Before and after values are clearly shown
- User who made each change is identified
- Accessible from the sample detail screen

### US-AT-002: Search Audit Logs
**As a** Quality Manager
**I want to** search audit logs for a specific user's actions in a date range
**So that** I can review compliance during an audit

**Acceptance Criteria:**
- Filter by user, date range, module
- Results show complete action details
- Can export filtered results to PDF/Excel
- Response within 5 seconds for any search

### US-AT-003: Verify Audit Integrity
**As an** Administrator
**I want to** verify the integrity of the audit trail
**So that** I can confirm no tampering has occurred

**Acceptance Criteria:**
- Verification tool available
- Shows pass/fail for integrity check
- Identifies any broken chain records
- Generates verification certificate

### US-AT-004: View Login History
**As an** Administrator
**I want to** view login and logout events for all users
**So that** I can monitor for unauthorized access

**Acceptance Criteria:**
- All login/logout/failed-login events visible
- IP address and user agent shown
- Can filter by user, date, IP
- Failed login patterns flagged

---

## 4. Data Model

### 4.1 Audit Trail Table
```sql
CREATE TABLE audit_trail (
    audit_id BIGSERIAL PRIMARY KEY,
    event_type VARCHAR(50) NOT NULL,
    module VARCHAR(50) NOT NULL,
    entity_type VARCHAR(50),
    entity_id BIGINT,
    entity_label VARCHAR(200),           -- human-readable ID (e.g., sample number)
    action_description VARCHAR(500) NOT NULL,
    field_name VARCHAR(100),             -- specific field changed
    old_value TEXT,
    new_value TEXT,
    change_data JSON,                    -- full diff for complex changes
    user_id BIGINT,                      -- nullable for system actions
    user_name VARCHAR(100),              -- stored directly (not FK) for historical accuracy
    user_ip VARCHAR(50),
    user_agent TEXT,
    session_id VARCHAR(255),
    request_id VARCHAR(100),
    remarks TEXT,
    checksum VARCHAR(64) NOT NULL,       -- SHA-256 hash of this record
    previous_checksum VARCHAR(64),       -- SHA-256 of previous record (hash chain)
    created_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- No UPDATE or DELETE allowed on this table (enforced at application layer + DB trigger)
CREATE INDEX idx_audit_event_type ON audit_trail(event_type);
CREATE INDEX idx_audit_module ON audit_trail(module);
CREATE INDEX idx_audit_entity ON audit_trail(entity_type, entity_id);
CREATE INDEX idx_audit_user ON audit_trail(user_id);
CREATE INDEX idx_audit_date ON audit_trail(created_date);
CREATE INDEX idx_audit_session ON audit_trail(session_id);
```

### 4.2 Audit Archive Table
```sql
CREATE TABLE audit_trail_archive (
    LIKE audit_trail INCLUDING ALL
);
-- Same structure as audit_trail, for records moved after retention period

CREATE INDEX idx_audit_archive_entity ON audit_trail_archive(entity_type, entity_id);
CREATE INDEX idx_audit_archive_user ON audit_trail_archive(user_id);
CREATE INDEX idx_audit_archive_date ON audit_trail_archive(created_date);
```

### 4.3 Audit Verification Log Table
```sql
CREATE TABLE audit_verification_log (
    verification_id BIGSERIAL PRIMARY KEY,
    verified_by BIGINT REFERENCES users(user_id),
    verification_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    records_verified BIGINT,
    integrity_status VARCHAR(20),       -- Passed, Failed
    broken_records BIGINT DEFAULT 0,
    first_broken_audit_id BIGINT,
    verification_duration_ms INTEGER,
    remarks TEXT
);
```

### 4.4 Audit Configuration Table
```sql
CREATE TABLE audit_configuration (
    config_id BIGSERIAL PRIMARY KEY,
    module VARCHAR(50) NOT NULL,
    entity_type VARCHAR(50),
    event_type VARCHAR(50) NOT NULL,
    is_enabled BOOLEAN DEFAULT TRUE,
    capture_read_access BOOLEAN DEFAULT FALSE,  -- for sensitive entities
    retention_years INTEGER DEFAULT 5,
    modified_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    UNIQUE(module, entity_type, event_type)
);
```

### 4.5 Preventing Deletion via DB Trigger
```sql
-- Prevent deletion of audit records at database level
CREATE OR REPLACE FUNCTION prevent_audit_delete()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Audit trail records cannot be deleted';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_prevent_audit_delete
    BEFORE DELETE ON audit_trail
    FOR EACH ROW EXECUTE FUNCTION prevent_audit_delete();

CREATE TRIGGER trg_prevent_audit_update
    BEFORE UPDATE ON audit_trail
    FOR EACH ROW EXECUTE FUNCTION prevent_audit_delete();
```

---

## 5. User Interface Requirements

### 5.1 Audit Log Viewer Screen

**Filters (collapsible panel):**
- Date/Time Range (from/to)
- Module (multi-select dropdown)
- Event Type (multi-select dropdown)
- User (searchable dropdown)
- Entity Type + Entity ID
- IP Address
- Keyword search

**List Columns:**
- Date/Time
- Event Type (badge)
- Module
- Entity (type + label)
- Action Description
- User
- IP Address
- Actions (View Details)

**Actions:**
- Search / Reset Filters
- Export to Excel
- Export to PDF
- Save Filter Preset
- Verify Integrity (Admin only)

### 5.2 Audit Record Detail Screen

**Sections:**
- Event Information: Type, timestamp, module, description
- User Information: Name, ID, IP, user agent, session
- Entity Information: Type, ID, label
- Change Details: Field name, old value, new value (side-by-side diff)
- Full Change Data: JSON diff view (expandable)
- Integrity: Checksum, previous checksum, chain status

### 5.3 Record Timeline View (Embedded in other modules)

**Trigger:** "View History" button on any master/transaction form

**Layout:**
- Timeline (vertical, newest first)
- Each entry: Date/time, event, user, brief description
- Click entry to expand full details
- "View in Audit Log" link

### 5.4 Audit Integrity Verification Screen (Admin)

**Actions:**
- Start Verification: Run integrity check
- Progress bar during verification
- Results: Pass/Fail, Records checked, Broken records
- Download Verification Certificate (PDF)

---

## 6. Business Rules

### BR-AT-001: Immutability
- Audit records can never be modified or deleted
- Enforced at application layer AND database trigger level
- Any attempt to modify is itself logged as a security event

### BR-AT-002: Completeness
- Every state-changing operation must generate an audit record
- Audit record created in same database transaction as the change
- If audit record cannot be created, the original operation is rolled back

### BR-AT-003: Before/After Values
- For every field changed in an UPDATE, store old and new values
- For CREATE events, store new values only (old = null)
- For DELETE events, store old values only (new = null)
- Sensitive fields (passwords, API keys) stored as "[REDACTED]"

### BR-AT-004: Hash Chain Integrity
- Each new record's checksum incorporates previous record's checksum
- Any gap in the chain is detectable
- Verification run must be scheduled monthly (minimum)

### BR-AT-005: System Actions
- Background jobs and automated processes also log audit events
- System user ID used for automated actions
- Source process identified in remarks

### BR-AT-006: Retention
- Minimum 5-year retention (or as per applicable regulation)
- Archival does not reduce searchability
- Records can never be permanently deleted

---

## 7. Workflows

### 7.1 Audit Record Creation Workflow
```
1. User/System performs an action (Create/Update/Delete/Login/etc.)
2. Application interceptor captures:
   - Event type
   - Module and entity details
   - Before values (for update/delete)
   - After values (for create/update)
   - User context (ID, name, IP, session)
3. Build audit record object
4. Calculate SHA-256 checksum:
   - Hash = SHA256(audit_id + event_type + entity_id + old_value + new_value + user_id + timestamp + previous_checksum)
5. Insert audit record in same transaction as the original operation
6. If insert fails: rollback entire transaction
7. Return success to caller
```

### 7.2 Integrity Verification Workflow
```
1. Administrator initiates verification
2. System fetches all audit records ordered by audit_id
3. For each record:
   a. Recalculate expected checksum from record data
   b. Compare with stored checksum
   c. Verify previous_checksum matches previous record's checksum
   d. If mismatch: mark as broken, log broken record ID
4. Generate verification report
5. If any broken records found: alert administrator
6. Store verification result in audit_verification_log
7. Generate verification certificate PDF
```

### 7.3 Archival Workflow
```
1. Scheduled monthly job runs on 1st of month
2. Identify records older than retention period
3. Copy records to audit_trail_archive table
4. Verify copy is complete and accurate
5. Generate archival summary report
6. Update audit_configuration with archive date
7. Notify administrator of archival completion
```

---

## 8. Integration Points

### 8.1 All LIMS Modules
- All modules use Audit Service API to log events
- Application-level interceptors auto-capture CRUD events
- No module implements its own audit logging

### 8.2 User & Role Management
- Capture user ID, name, session for every event
- Authentication events logged directly
- User role changes captured

### 8.3 System Configuration
- Retention period configured via System Configuration module
- Audit configuration (which events to capture) maintained here

---

## 9. Reports

### 9.1 Audit Summary Report
**Purpose**: Summary of activity in a period
**Filters**: Date range, Module, User
**Columns**: Module, Event Type, Count, Unique Users
**Export**: Excel, PDF

### 9.2 User Activity Report
**Purpose**: All actions by specific user(s)
**Filters**: User, Date range, Event Type
**Columns**: Date/Time, Event, Module, Entity, Action, IP
**Export**: Excel, PDF

### 9.3 Data Change Report
**Purpose**: All changes to specific records
**Filters**: Module, Entity Type, Entity ID, Date range
**Columns**: Date/Time, Field, Old Value, New Value, Changed By
**Export**: Excel, PDF

### 9.4 Login History Report
**Purpose**: Authentication activity report
**Filters**: User, Date range, Status (success/failed)
**Columns**: Date/Time, User, IP, Status, User Agent
**Export**: Excel, PDF

### 9.5 Audit Integrity Report
**Purpose**: Verification results
**Filters**: Date range
**Columns**: Verification Date, Records Checked, Passed, Failed, Broken Records
**Export**: PDF (with digital certificate)

---

## 10. Error Handling

### 10.1 Audit Write Failure
- If audit record cannot be written: rollback original operation
- Log error to application log (separate from audit trail)
- Alert administrator immediately
- Do not allow operation to proceed without audit record

### 10.2 Verification Errors
- If verification job fails mid-way: log partial results
- Resume from last verified record on next run
- Alert administrator of incomplete verification

---

## 11. Security Requirements

### 11.1 Access Control
- Audit log viewing: Restricted to Quality Manager, Lab Manager, Administrator
- Integrity verification: Administrator only
- Audit configuration: Administrator only
- Audit export: Quality Manager, Administrator
- No user can view their own audit trail without authorization

### 11.2 Data Protection
- Audit records cannot be modified or deleted (DB trigger enforced)
- Sensitive data (passwords, keys) stored as [REDACTED]
- Audit database user has INSERT-ONLY permission on audit_trail table
- Separate database role for audit table with no UPDATE/DELETE

### 11.3 Tamper Evidence
- Hash chain detects any modification at database level
- Monthly integrity verification scheduled and mandatory
- Broken chain alerts escalated to system administrator

---

## 12. Performance Requirements

### 12.1 Response Time
- Audit record insert: < 50ms (async insertion acceptable for non-critical)
- Audit log search: < 3 seconds for any filtered query
- Record timeline view: < 2 seconds
- Integrity verification: May take minutes for large datasets (background job)

### 12.2 Storage
- Estimate 1 KB per audit record average
- 1 million records = ~1 GB
- Partition audit table by month for performance
- Index strategy: cover common search patterns (user+date, entity+date)

### 12.3 Partitioning Strategy
```sql
-- Partition audit_trail by month for performance
CREATE TABLE audit_trail (
    ...
    created_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) PARTITION BY RANGE (created_date);

-- Monthly partitions created automatically via cron job
CREATE TABLE audit_trail_2026_04 PARTITION OF audit_trail
    FOR VALUES FROM ('2026-04-01') TO ('2026-05-01');
```

---

**End of Document**
