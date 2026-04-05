# System Configuration Module
## Detailed Requirements Document

**Version:** 1.0
**Module:** System Configuration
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
The System Configuration Module provides a centralized interface for configuring all system-wide settings, number sequences, integration credentials, working hours, and operational parameters. It eliminates hardcoded values and enables the system to be customized for each laboratory without code changes.

### 1.2 Scope
- Lab profile and branding
- Number sequence management (auto-numbering)
- Email and SMS channel configuration
- Working hours and holiday calendar
- Password policy
- Session management
- File upload settings
- Integration API credentials
- Approval workflow settings
- Data retention policies
- System backup settings

---

## 2. Functional Requirements

### 2.1 Lab Profile

**FR-SC-001**: System shall maintain lab profile:
- **Lab Name**: Official laboratory name
- **Short Name**: Abbreviated name (for reports)
- **Lab Code**: Short code
- **Address**: Complete address (Line 1, 2, City, State, Pincode)
- **Phone**: Primary phone
- **Fax**: Fax number
- **Email**: Official email
- **Website**: Website URL
- **Logo**: Upload lab logo (PNG/JPG, max 2MB)
- **Lab GSTIN**: GST registration number
- **Lab PAN**: PAN number
- **Lab TAN**: TAN number (for TDS)
- **Signatory Name**: Authorized signatory for reports
- **Signatory Designation**: Signatory title
- **Signatory Signature**: Upload signature image

### 2.2 Number Sequences

**FR-SC-002**: System shall manage auto-numbering for all entities:

| Entity | Default Format | Example |
|--------|---------------|---------|
| Sample ID | SMP-{YYYY}-{SEQ:5} | SMP-2026-00001 |
| Test Assignment | ASN-{YYYY}-{SEQ:5} | ASN-2026-00001 |
| Test Report | RPT-{YYYY}-{SEQ:5} | RPT-2026-00001 |
| Invoice (Final) | INV-{YYYY}-{SEQ:5} | INV-2026-00001 |
| Proforma Invoice | PRO-{YYYY}-{SEQ:5} | PRO-2026-00001 |
| Payment | PAY-{YYYY}-{SEQ:5} | PAY-2026-00001 |
| Credit Note | CN-{YYYY}-{SEQ:5} | CN-2026-00001 |
| Party Code | PRT-{SEQ:4} | PRT-0001 |
| Equipment Code | EQ-{SEQ:4} | EQ-0001 |
| Reagent Code | RGT-{SEQ:3} | RGT-001 |
| CAPA Number | CAPA-{YYYY}-{SEQ:4} | CAPA-2026-0001 |
| E-Way Bill Ref | EWB-{YYYY}-{SEQ:5} | EWB-2026-00001 |

**Format tokens:**
- `{YYYY}`: 4-digit year
- `{YY}`: 2-digit year
- `{MM}`: 2-digit month
- `{DD}`: 2-digit day
- `{SEQ:N}`: Sequential number padded to N digits
- Reset frequency: Never, Monthly, Yearly

### 2.3 Authentication & Security Settings

**FR-SC-003**: System shall configure authentication:
- **Password Minimum Length**: 6–20 characters
- **Password Complexity**: Require uppercase, lowercase, numbers, special chars (toggle each)
- **Password Expiry Days**: 0 (never) to 365
- **Password History Count**: 0–10 (prevent reuse)
- **Max Failed Login Attempts**: 3–10 (before lockout)
- **Account Lockout Duration (minutes)**: 5–1440
- **Session Timeout (minutes)**: 15–480
- **Allow Multiple Sessions**: Yes/No
- **2FA Required**: Yes/No (if MFA module available)
- **IP Whitelist**: Optional list of allowed IPs

### 2.4 Working Hours & Holiday Calendar

**FR-SC-004**: System shall configure working schedule:
- **Working Days**: Select working days (Mon–Sun checkboxes)
- **Working Hours**: Start time – End time
- **Lunch Break**: Optional break period
- **TAT Calculation**: Business hours only / Calendar hours

**FR-SC-005**: System shall maintain holiday calendar:
- Holiday Date
- Holiday Name
- Holiday Type: Public, Company, Optional
- Recurring: Yes/No (for annually recurring holidays)
- TAT calculation excludes holidays

### 2.5 File Upload Settings

**FR-SC-006**: System shall configure file upload:
- **Max File Size (MB)**: Per file upload limit
- **Allowed File Types**: Per upload context (documents, images, certificates)
- **Storage Type**: Local Disk / Amazon S3 / MinIO / Azure Blob
- **Storage Path / Bucket**: Storage destination
- **File Retention Days**: Auto-delete old temp files

### 2.6 Email Configuration

**FR-SC-007**: System shall configure email:
- **SMTP Host**: Server hostname
- **SMTP Port**: Port number (587, 465, 25)
- **Encryption**: None, TLS, SSL
- **Username**: SMTP authentication username
- **Password**: SMTP password (stored encrypted)
- **From Email**: Sender email address
- **From Name**: Sender display name
- **Reply-To**: Reply-to address
- **Test Connection**: Test SMTP connectivity button
- **Send Test Email**: Send test email to admin

### 2.7 SMS Gateway Configuration

**FR-SC-008**: System shall configure SMS gateway:
- **Gateway Provider**: Twilio, MSG91, Kaleyra, Custom
- **API Endpoint**: Gateway URL (for custom)
- **API Key / Auth Token**: Credentials (stored encrypted)
- **Sender ID**: SMS sender ID
- **DND Check**: Enable DND compliance check (Yes/No)
- **Test SMS**: Send test SMS to configured number

### 2.8 Integration Settings

**FR-SC-009**: System shall configure external integrations:
- **GST E-Invoice API**: Username, password, API URL (sandbox/production)
- **E-Way Bill API**: Credentials, API URL
- **Exchange Rate API**: API provider, API key, update frequency
- **WhatsApp Business API**: Business Account ID, token

### 2.9 Approval Workflow Settings

**FR-SC-010**: System shall configure approval defaults:
- **Test Result Approval Levels**: 1 (Reviewer only) / 2 (Reviewer + Approver)
- **Invoice Approval Required**: Yes/No
- **Rate Card Approval Required**: Yes/No
- **Discount Approval Threshold**: Amount above which discount needs approval
- **Disposal Authorization Required**: Yes/No

### 2.10 Data Retention Settings

**FR-SC-011**: System shall configure data retention:
- **Audit Log Retention (years)**: Minimum 5, default 7
- **Notification History Retention (days)**: 30–365
- **Report Files Retention (days)**: 30–3650
- **Sample Photo Retention (days)**: 30–3650
- **Session Log Retention (days)**: 30–365

### 2.11 TAT (Turnaround Time) Settings

**FR-SC-012**: System shall configure TAT:
- **Default TAT (days)**: System default for new tests
- **TAT Calculation Method**: Business days / Calendar days
- **Overdue Alert Threshold (hours before due)**: When to flag as "at risk"
- **Escalation Hours After Overdue**: When to escalate

---

## 3. User Stories

### US-SC-001: Configure Lab Profile
**As an** Administrator
**I want to** set up the lab's profile and branding
**So that** all reports and invoices show correct information

**Acceptance Criteria:**
- Logo appears on all generated PDFs
- Lab name, address, GSTIN on all invoices
- Signatory name and signature on test reports

### US-SC-002: Set Number Formats
**As an** Administrator
**I want to** customize the format for sample IDs and invoice numbers
**So that** they match our existing numbering convention

**Acceptance Criteria:**
- Format template configurable
- Preview shows example
- Current sequence shown and editable
- Changes apply to new records only

### US-SC-003: Configure Holidays
**As an** Administrator
**I want to** enter the lab's holiday list
**So that** TAT calculations exclude holidays

**Acceptance Criteria:**
- Can add/edit/delete holidays
- Recurring holidays supported
- TAT calculation respects configured holidays
- Can import from Excel

---

## 4. Data Model

### 4.1 System Settings Table
```sql
CREATE TABLE system_settings (
    setting_id BIGSERIAL PRIMARY KEY,
    category VARCHAR(50) NOT NULL,      -- lab_profile, security, email, sms, etc.
    setting_key VARCHAR(100) NOT NULL,
    setting_value TEXT,
    setting_type VARCHAR(20) NOT NULL,  -- string, integer, boolean, json, encrypted, file_path
    display_label VARCHAR(200),
    description TEXT,
    is_editable BOOLEAN DEFAULT TRUE,
    validation_regex VARCHAR(500),
    default_value TEXT,
    modified_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    UNIQUE(category, setting_key)
);

CREATE INDEX idx_system_settings_category ON system_settings(category);
CREATE INDEX idx_system_settings_key ON system_settings(category, setting_key);
```

### 4.2 Number Sequences Table
```sql
CREATE TABLE number_sequences (
    sequence_id BIGSERIAL PRIMARY KEY,
    sequence_name VARCHAR(50) UNIQUE NOT NULL,
    entity_type VARCHAR(50),
    prefix VARCHAR(20),
    suffix VARCHAR(20),
    format_pattern VARCHAR(100) NOT NULL, -- e.g., {PREFIX}-{YYYY}-{SEQ:5}
    current_value BIGINT DEFAULT 0,
    increment_by INTEGER DEFAULT 1,
    reset_frequency VARCHAR(20) DEFAULT 'yearly', -- never, monthly, yearly
    last_reset_date DATE,
    last_reset_value BIGINT DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    modified_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.3 Holiday Calendar Table
```sql
CREATE TABLE holiday_calendar (
    holiday_id BIGSERIAL PRIMARY KEY,
    holiday_date DATE NOT NULL,
    holiday_name VARCHAR(200) NOT NULL,
    holiday_type VARCHAR(20) DEFAULT 'Public', -- Public, Company, Optional
    is_recurring BOOLEAN DEFAULT FALSE,  -- annually recurring
    state_code VARCHAR(2),               -- state-specific holiday (NULL = all states)
    is_active BOOLEAN DEFAULT TRUE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_holiday_date ON holiday_calendar(holiday_date);
```

### 4.4 Working Hours Table
```sql
CREATE TABLE working_hours (
    hours_id BIGSERIAL PRIMARY KEY,
    day_of_week INTEGER NOT NULL,        -- 0=Sunday through 6=Saturday
    is_working_day BOOLEAN DEFAULT TRUE,
    start_time TIME,
    end_time TIME,
    break_start TIME,
    break_end TIME
);
```

---

## 5. User Interface Requirements

### 5.1 System Configuration Screen

**Navigation:** Left sidebar with sections:
1. Lab Profile
2. Number Sequences
3. Security & Authentication
4. Working Hours & Holidays
5. Email Configuration
6. SMS Configuration
7. Integrations
8. File Storage
9. Approval Workflows
10. Data Retention
11. TAT Settings

**Each section:**
- Form-based settings
- Save button per section
- Change history (last modified by / date)
- Restore defaults button

### 5.2 Number Sequences Screen

**Layout:**
- Table of all sequences
- Columns: Entity, Format Pattern, Current Value, Reset Frequency, Last Reset
- Edit button per row
- Test/Preview button shows sample output

### 5.3 Holiday Calendar Screen

**Layout:**
- Year selector (default: current year)
- Calendar view with holidays highlighted
- List view below calendar
- Add Holiday button
- Import from Excel button

---

## 6. Business Rules

### BR-SC-001: Settings Protection
- System settings changes are fully audited
- Critical settings (GSTIN, number sequences) require confirmation
- Some settings cannot be changed after first transaction (e.g., base currency, GSTIN)

### BR-SC-002: Number Sequence Integrity
- Number sequences are auto-incremented atomically (no duplicates)
- Current value can be manually advanced but not reversed
- Sequence reset only applies to new records in new period

### BR-SC-003: Sensitive Data
- Passwords, API keys, tokens stored AES-256 encrypted
- Never returned in plain text via API
- Displayed as masked (***) in UI

---

## 7. Workflows

### 7.1 Settings Change Workflow
```
1. Administrator navigates to settings section
2. Modifies one or more settings
3. For critical settings: Shows confirmation dialog with warning
4. Administrator confirms
5. System validates setting values
6. System saves settings
7. System creates audit record (old value → new value)
8. System applies changes immediately (or on next system restart for cached settings)
9. Shows success confirmation
```

### 7.2 Number Generation Workflow
```
1. Application requests next number for entity type
2. System locks sequence row (SELECT FOR UPDATE)
3. Checks if reset is needed (yearly/monthly):
   - If new year/month: reset current_value to 0, update last_reset_date
4. Increment current_value by increment_by
5. Render format pattern with tokens replaced
6. Release lock
7. Return generated number
```

---

## 8. Integration Points

### 8.1 All Modules
- All modules read settings from this module
- Settings cached in memory for performance (invalidated on change)

### 8.2 Notification Module
- Email and SMS configuration used by notification module
- SMTP credentials provided here

### 8.3 Report Generation Module
- Lab profile (name, logo, address, signatory) used in all PDFs

### 8.4 Billing Module
- Lab GSTIN from settings used in all invoices
- Invoice number format from number sequences

---

## 9. Reports

### 9.1 Settings Change Audit Report
**Purpose**: Track all configuration changes
**Filters**: Date range, Category, Setting Key
**Columns**: Date, Category, Setting, Old Value, New Value, Changed By
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Invalid Settings
- Validate all inputs before saving
- Show field-level error messages
- Prevent save with invalid values

### 10.2 Integration Test Failures
- SMTP test failure: Show server response error
- SMS test failure: Show API error message
- Suggest common fixes (port, TLS, credentials)

---

## 11. Security Requirements

### 11.1 Access Control
- Only System Administrator can access System Configuration
- All changes audited with before/after values
- Encrypted fields never returned via API or logs

### 11.2 Encrypted Storage
- API keys, passwords, tokens: AES-256 encrypted in database
- Encryption key stored in environment variable (not in database)

---

## 12. Performance Requirements

### 12.1 Response Time
- Settings read: < 50ms (from cache)
- Settings save: < 1 second
- Number generation: < 100ms (atomic)

### 12.2 Caching
- Settings cached in application memory for 5 minutes
- Cache invalidated on any settings change
- Number sequences use database-level locking (no cache)

---

**End of Document**
