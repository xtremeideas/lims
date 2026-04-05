# LIMS - Gap Analysis & Final Functional Document

**Version:** 1.0  
**Date:** 2026-04-05  
**Status:** Final  
**Prepared By:** Rajendra Sethi

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Current State Assessment](#2-current-state-assessment)
3. [Gap Analysis](#3-gap-analysis)
4. [Missing Modules & Capabilities](#4-missing-modules--capabilities)
5. [Cross-Module Integration Gaps](#5-cross-module-integration-gaps)
6. [Data Model Gaps](#6-data-model-gaps)
7. [Non-Functional Requirements Gaps](#7-non-functional-requirements-gaps)
8. [UI/UX Gaps](#8-uiux-gaps)
9. [Security & Compliance Gaps](#9-security--compliance-gaps)
10. [Consolidated Module Summary](#10-consolidated-module-summary)
11. [Recommended Enhancements](#11-recommended-enhancements)
12. [Revised Implementation Roadmap](#12-revised-implementation-roadmap)
13. [Risk Assessment](#13-risk-assessment)
14. [Appendix: Gap Tracker](#appendix-gap-tracker)

---

## 1. Executive Summary

### 1.1 Purpose
This document provides a comprehensive gap analysis of the LIMS (Laboratory Information Management System) design, identifying functional gaps, missing capabilities, integration issues, and non-functional requirement deficiencies. It consolidates findings into a final functional specification to guide development.

### 1.2 Scope of Analysis
- **16 documented modules** reviewed in detail
- **36 HTML mockups** (Phase 1 + Phase 2) evaluated
- **0 source code files** — no implementation started
- Cross-module integration points analyzed
- Industry-standard LIMS benchmarking applied

### 1.3 Key Findings Summary

| Category | Items Found | Critical | High | Medium | Low |
|----------|:-----------:|:--------:|:----:|:------:|:---:|
| Missing Modules | 10 | 3 | 4 | 2 | 1 |
| Cross-Module Gaps | 12 | 2 | 5 | 4 | 1 |
| Data Model Gaps | 15 | 3 | 6 | 4 | 2 |
| Non-Functional Gaps | 14 | 4 | 5 | 3 | 2 |
| UI/UX Gaps | 8 | 1 | 3 | 3 | 1 |
| Security Gaps | 7 | 3 | 2 | 1 | 1 |
| **Total** | **66** | **16** | **25** | **17** | **8** |

---

## 2. Current State Assessment

### 2.1 Documentation Status

| Module | Req Doc | Data Model | Workflows | UI Spec | Mockup | Status |
|--------|:-------:|:----------:|:---------:|:-------:|:------:|--------|
| Sample Management | ✅ | ✅ | ✅ | ✅ | ✅ | Complete |
| Test Management | ✅ | ✅ | ✅ | ✅ | ✅ | Complete |
| Dynamic Rules Engine | ✅ | ✅ | ✅ | ✅ | ✅ | Complete |
| Equipment & Calibration | ✅ | ✅ | ✅ | ✅ | ✅ | Complete |
| User & Role Management | ✅ | ✅ | ✅ | ✅ | ✅ | Complete |
| Party/Customer Management | ✅ | ✅ | ✅ | ✅ | ✅ | Complete |
| Pricing & Discount | ✅ | ✅ | ✅ | ✅ | ✅ | Complete |
| Billing & Invoicing | ✅ | ✅ | ✅ | ✅ | ✅ | Complete |
| GST Management | ✅ | ✅ | ✅ | ✅ | ❌ | Missing Mockup |
| TDS Management | ✅ | ✅ | ✅ | ✅ | ❌ | Missing Mockup |
| E-Way Bill | ✅ | ✅ | ✅ | ✅ | ❌ | Missing Mockup |
| Multi-Currency | ✅ | ✅ | ✅ | ✅ | ❌ | Missing Mockup |
| Multi-Language | ✅ | ✅ | ✅ | ✅ | ❌ | Missing Mockup |
| Report Generation | ✅ | ✅ | ✅ | ✅ | ✅ Partial | Partial Mockup |
| Quality Control | ✅ | ✅ | ✅ | ✅ | ❌ | Missing Mockup |
| NABL Compliance | ✅ | ✅ | ✅ | ✅ | ❌ | Missing Mockup |

### 2.2 Implementation Status
- **Source Code:** No implementation started (empty `src/` directory)
- **Database:** No schemas deployed
- **APIs:** No API endpoints defined
- **Testing:** No test cases written

### 2.3 What's Well Covered
1. **Core lab workflow** — Sample → Test → Result → Approval → Report is fully specified
2. **Indian tax compliance** — GST, TDS, E-Way Bill modules are detailed
3. **Dynamic Rules Engine** — Well-designed with versioning, templates, testing
4. **Data models** — All 16 modules have SQL schema definitions
5. **NABL compliance** — Certificate, scope, and audit requirements addressed
6. **Billing chain** — Complete billing flow from pricing to payment to outstanding

---

## 3. Gap Analysis

### 3.1 GAP-001: Notification & Alerts Module (CRITICAL)

**Current State:** Notifications referenced in 10+ modules but no centralized module exists.

**What's Missing:**
- No notification template system
- No notification channel configuration (Email, SMS, WhatsApp, In-App, Push)
- No notification preferences per user/role
- No notification queue/retry mechanism
- No notification history/log
- No bulk notification capability
- No notification scheduling

**Impact:** Every module that says "send notification" or "send alert" has no implementation target. Calibration alerts, payment reminders, OOS notifications, approval notifications — all lack delivery infrastructure.

**Recommended Data Model:**
```sql
-- Notification Templates
CREATE TABLE notification_templates (
    template_id BIGSERIAL PRIMARY KEY,
    template_code VARCHAR(50) UNIQUE NOT NULL,
    template_name VARCHAR(200) NOT NULL,
    event_type VARCHAR(100) NOT NULL,  -- calibration_due, oos_detected, approval_required
    channel VARCHAR(20) NOT NULL,       -- email, sms, in_app, whatsapp
    subject_template TEXT,
    body_template TEXT NOT NULL,
    variables JSON,                     -- {{sample_id}}, {{test_name}}, etc.
    is_active BOOLEAN DEFAULT TRUE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Notification Queue
CREATE TABLE notification_queue (
    notification_id BIGSERIAL PRIMARY KEY,
    template_id BIGINT REFERENCES notification_templates(template_id),
    channel VARCHAR(20) NOT NULL,
    recipient_user_id BIGINT REFERENCES users(user_id),
    recipient_address VARCHAR(200),     -- email/phone
    subject TEXT,
    body TEXT NOT NULL,
    variables_data JSON,
    status VARCHAR(20) DEFAULT 'Pending', -- Pending, Sent, Failed, Cancelled
    priority VARCHAR(10) DEFAULT 'Normal',
    scheduled_at TIMESTAMP,
    sent_at TIMESTAMP,
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,
    error_message TEXT,
    source_module VARCHAR(50),
    source_event VARCHAR(100),
    source_id BIGINT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Notification Preferences
CREATE TABLE notification_preferences (
    preference_id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(user_id),
    event_type VARCHAR(100) NOT NULL,
    channel_email BOOLEAN DEFAULT TRUE,
    channel_sms BOOLEAN DEFAULT FALSE,
    channel_in_app BOOLEAN DEFAULT TRUE,
    channel_whatsapp BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE
);

-- Notification Log
CREATE TABLE notification_log (
    log_id BIGSERIAL PRIMARY KEY,
    notification_id BIGINT REFERENCES notification_queue(notification_id),
    status VARCHAR(20),
    response_data TEXT,
    logged_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Priority:** CRITICAL — Must be in Phase 1

---

### 3.2 GAP-002: Audit Trail Module (CRITICAL)

**Current State:** NABL module mentions audit trail requirements. Individual modules mention "create audit log" but no centralized audit framework exists.

**What's Missing:**
- No centralized audit log table
- No standardized audit event types
- No before/after value capture mechanism
- No audit log viewer UI
- No audit log retention policy
- No audit log export for regulatory submission
- No tamper-proof audit mechanism (required for ISO 17025)

**Recommended Data Model:**
```sql
CREATE TABLE audit_trail (
    audit_id BIGSERIAL PRIMARY KEY,
    event_type VARCHAR(50) NOT NULL,     -- CREATE, UPDATE, DELETE, LOGIN, APPROVE, REJECT
    module VARCHAR(50) NOT NULL,         -- sample, test, result, equipment, etc.
    entity_type VARCHAR(50) NOT NULL,    -- table name
    entity_id BIGINT NOT NULL,           -- record ID
    action VARCHAR(100) NOT NULL,        -- human-readable action description
    field_name VARCHAR(100),             -- field that changed
    old_value TEXT,                       -- before value
    new_value TEXT,                       -- after value
    change_data JSON,                    -- full diff as JSON for bulk changes
    user_id BIGINT REFERENCES users(user_id),
    user_name VARCHAR(100),
    user_ip VARCHAR(50),
    session_id VARCHAR(255),
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    checksum VARCHAR(64)                 -- SHA-256 hash for tamper detection
);

CREATE INDEX idx_audit_trail_module ON audit_trail(module);
CREATE INDEX idx_audit_trail_entity ON audit_trail(entity_type, entity_id);
CREATE INDEX idx_audit_trail_user ON audit_trail(user_id);
CREATE INDEX idx_audit_trail_date ON audit_trail(created_date);
CREATE INDEX idx_audit_trail_event ON audit_trail(event_type);
```

**Priority:** CRITICAL — Required for NABL/ISO 17025 compliance

---

### 3.3 GAP-003: Reagent & Chemical Inventory Module (CRITICAL)

**Current State:** Test Management mentions "Required Reagents" as a field but no inventory module exists. Result Entry has "Reagents Used" but no source to track.

**What's Missing:**
- No reagent master (name, grade, CAS number, hazard class)
- No inventory tracking (stock in, stock out, current stock)
- No expiry date management for chemicals
- No lot/batch tracking for traceability
- No minimum stock alerts
- No reagent-to-test linkage for consumption tracking
- No Certificate of Analysis (COA) for reagents
- No vendor management for reagents
- No Material Safety Data Sheet (MSDS) storage
- No consumption reports

**Recommended Data Model:**
```sql
CREATE TABLE reagent_master (
    reagent_id BIGSERIAL PRIMARY KEY,
    reagent_code VARCHAR(50) UNIQUE NOT NULL,
    reagent_name VARCHAR(200) NOT NULL,
    cas_number VARCHAR(20),
    chemical_formula VARCHAR(100),
    grade VARCHAR(50),                   -- AR, LR, GR, Spectroscopic, etc.
    hazard_class VARCHAR(50),
    unit_of_measurement VARCHAR(20),     -- ml, g, kg, L
    minimum_stock DECIMAL(10,2),
    reorder_level DECIMAL(10,2),
    storage_conditions TEXT,
    shelf_life_days INTEGER,
    msds_file_path VARCHAR(500),
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE TABLE reagent_inventory (
    inventory_id BIGSERIAL PRIMARY KEY,
    reagent_id BIGINT REFERENCES reagent_master(reagent_id),
    batch_number VARCHAR(100),
    lot_number VARCHAR(100),
    vendor_name VARCHAR(200),
    coa_file_path VARCHAR(500),          -- Certificate of Analysis
    quantity_received DECIMAL(10,3),
    quantity_remaining DECIMAL(10,3),
    unit VARCHAR(20),
    received_date DATE NOT NULL,
    expiry_date DATE,
    manufacture_date DATE,
    location VARCHAR(200),
    status VARCHAR(20) DEFAULT 'Available', -- Available, Expired, Exhausted, Quarantine
    received_by BIGINT REFERENCES users(user_id),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE reagent_consumption (
    consumption_id BIGSERIAL PRIMARY KEY,
    inventory_id BIGINT REFERENCES reagent_inventory(inventory_id),
    test_assignment_id BIGINT REFERENCES test_assignments(assignment_id),
    quantity_used DECIMAL(10,3),
    unit VARCHAR(20),
    used_by BIGINT REFERENCES users(user_id),
    used_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    remarks TEXT
);

CREATE TABLE reagent_test_mapping (
    mapping_id BIGSERIAL PRIMARY KEY,
    reagent_id BIGINT REFERENCES reagent_master(reagent_id),
    test_id BIGINT REFERENCES tests(test_id),
    quantity_per_test DECIMAL(10,3),
    unit VARCHAR(20),
    is_mandatory BOOLEAN DEFAULT TRUE
);
```

**Priority:** CRITICAL — Reagent traceability is a NABL/ISO 17025 requirement

---

### 3.4 GAP-004: Dashboard Module (HIGH)

**Current State:** A mockup `index.html` exists but no requirements document for the dashboard.

**What's Missing:**
- No dashboard requirements specification
- No role-based dashboard definitions (Lab Manager sees different widgets than Technician)
- No KPI definitions
- No real-time data refresh mechanism
- No configurable widgets
- No drill-down from dashboard to details

**Required Dashboard Views:**

| Role | Key Widgets |
|------|-------------|
| Lab Manager | Samples Today, Pending Tests, TAT Compliance, Revenue, OOS Count, Calibration Due |
| Technician | My Assigned Tests, Pending Results, Priority Tests, Equipment Status |
| Quality Manager | OOS Investigations, Open CAPAs, QC Pass Rate, Compliance Score |
| Billing Staff | Pending Invoices, Outstanding Amount, Payments Today, Credit Alerts |
| Admin | Active Users, System Health, Login Activity, Audit Summary |

**Priority:** HIGH

---

### 3.5 GAP-005: System Configuration Module (HIGH)

**Current State:** No centralized system configuration management.

**What's Missing:**
- No system settings table (lab name, address, logo, timezone, date format)
- No configurable number formats (Sample ID format, Invoice format, etc.)
- No email server configuration (SMTP settings)
- No SMS gateway configuration
- No file upload settings (max size, allowed types, storage path)
- No session timeout configuration
- No business day/working hours configuration
- No holiday calendar
- No configurable approval levels
- No default values configuration

**Recommended Data Model:**
```sql
CREATE TABLE system_settings (
    setting_id BIGSERIAL PRIMARY KEY,
    setting_category VARCHAR(50) NOT NULL,
    setting_key VARCHAR(100) UNIQUE NOT NULL,
    setting_value TEXT,
    setting_type VARCHAR(20),            -- string, number, boolean, json, file
    description TEXT,
    is_editable BOOLEAN DEFAULT TRUE,
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id)
);

CREATE TABLE number_sequences (
    sequence_id BIGSERIAL PRIMARY KEY,
    sequence_name VARCHAR(50) UNIQUE NOT NULL,   -- sample_id, invoice_number, etc.
    prefix VARCHAR(20),
    suffix VARCHAR(20),
    current_value BIGINT DEFAULT 0,
    increment_by INTEGER DEFAULT 1,
    pad_length INTEGER DEFAULT 5,
    reset_frequency VARCHAR(20),         -- yearly, monthly, never
    last_reset_date DATE,
    format_pattern VARCHAR(100)          -- e.g., {PREFIX}-{YYYY}-{SEQ}
);

CREATE TABLE holiday_calendar (
    holiday_id BIGSERIAL PRIMARY KEY,
    holiday_date DATE NOT NULL,
    holiday_name VARCHAR(200),
    holiday_type VARCHAR(50),            -- public, company, optional
    is_active BOOLEAN DEFAULT TRUE
);
```

**Priority:** HIGH

---

### 3.6 GAP-006: Document Management System (HIGH)

**Current State:** Documents (certificates, COA, method docs, SOP) are handled per-module with simple file path storage.

**What's Missing:**
- No centralized document management
- No document versioning
- No document approval workflow
- No document access control (who can view which documents)
- No document categories/tags
- No full-text search across documents
- No document expiry tracking (SOPs, certificates)
- No document review scheduling
- No digital signature support
- No document template management

**Recommended Data Model:**
```sql
CREATE TABLE documents (
    document_id BIGSERIAL PRIMARY KEY,
    document_code VARCHAR(50) UNIQUE NOT NULL,
    document_title VARCHAR(500) NOT NULL,
    document_type VARCHAR(50) NOT NULL,  -- SOP, Certificate, Report, Policy, etc.
    category VARCHAR(100),
    file_path VARCHAR(500) NOT NULL,
    file_name VARCHAR(200),
    file_size BIGINT,
    mime_type VARCHAR(100),
    version VARCHAR(20) DEFAULT '1.0',
    status VARCHAR(20) DEFAULT 'Draft',  -- Draft, Under Review, Approved, Expired, Archived
    effective_date DATE,
    expiry_date DATE,
    review_date DATE,
    approved_by BIGINT REFERENCES users(user_id),
    approved_date TIMESTAMP,
    linked_module VARCHAR(50),
    linked_entity_type VARCHAR(50),
    linked_entity_id BIGINT,
    tags TEXT[],
    access_level VARCHAR(20) DEFAULT 'Internal', -- Public, Internal, Restricted, Confidential
    checksum VARCHAR(64),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE TABLE document_versions (
    version_id BIGSERIAL PRIMARY KEY,
    document_id BIGINT REFERENCES documents(document_id),
    version_number VARCHAR(20) NOT NULL,
    file_path VARCHAR(500) NOT NULL,
    change_summary TEXT,
    created_by BIGINT REFERENCES users(user_id),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Priority:** HIGH

---

### 3.7 GAP-007: Customer Self-Service Portal (HIGH)

**Current State:** No customer-facing portal mentioned in any module.

**What's Missing:**
- No customer login/registration
- No online sample submission request
- No real-time sample/test status tracking for customers
- No online report download
- No online invoice viewing and payment
- No customer communication/messaging
- No customer feedback/complaint system
- No customer analytics (their test history, spending)

**Priority:** HIGH — Significant competitive differentiator

---

### 3.8 GAP-008: Personnel Competency Management (MEDIUM)

**Current State:** NABL module references "Personnel Competency" tracking. User module only tracks basic account info.

**What's Missing:**
- No staff qualification tracking
- No training records management
- No competency assessment tracking
- No competency matrix (which user is qualified for which test)
- No training schedule/reminders
- No certificate/qualification expiry tracking
- No competency-based test assignment validation

**Recommended Data Model:**
```sql
CREATE TABLE user_qualifications (
    qualification_id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(user_id),
    qualification_type VARCHAR(50),      -- Education, Certification, Training
    qualification_name VARCHAR(200) NOT NULL,
    institution VARCHAR(200),
    certificate_number VARCHAR(100),
    obtained_date DATE,
    expiry_date DATE,
    document_path VARCHAR(500),
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_competencies (
    competency_id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(user_id),
    test_id BIGINT REFERENCES tests(test_id),
    competency_level VARCHAR(20),        -- Trainee, Competent, Expert
    assessed_by BIGINT REFERENCES users(user_id),
    assessed_date DATE,
    valid_until DATE,
    remarks TEXT,
    status VARCHAR(20) DEFAULT 'Active'
);

CREATE TABLE training_records (
    training_id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(user_id),
    training_name VARCHAR(200) NOT NULL,
    training_type VARCHAR(50),           -- Internal, External, On-the-job
    trainer VARCHAR(200),
    training_date DATE,
    completion_date DATE,
    hours DECIMAL(5,1),
    assessment_score DECIMAL(5,2),
    certificate_path VARCHAR(500),
    status VARCHAR(20) DEFAULT 'Completed',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Priority:** MEDIUM — Required for full NABL compliance

---

### 3.9 GAP-009: Environmental Monitoring (MEDIUM)

**Current State:** Sample storage mentions temperature/humidity monitoring. No dedicated environmental monitoring for lab spaces.

**What's Missing:**
- No lab environment monitoring (temperature, humidity, pressure)
- No environmental condition logging
- No excursion alerts when conditions go out of range
- No environmental condition linking to test validity
- No clean room monitoring (if applicable)
- No environmental data visualization/trends

**Priority:** MEDIUM

---

### 3.10 GAP-010: API & Integration Framework (LOW)

**Current State:** E-Invoice, E-Way Bill, exchange rates mention API integrations but no API framework documented.

**What's Missing:**
- No REST API specification for the LIMS itself
- No API authentication strategy (JWT, OAuth2)
- No API versioning strategy
- No rate limiting
- No API documentation (Swagger/OpenAPI)
- No webhook support for external integrations
- No integration with common instruments (HPLC, GC, etc.)
- No HL7/ASTM protocol support for instrument interfacing

**Priority:** LOW for initial launch, HIGH for scale

---

## 4. Missing Modules & Capabilities

### 4.1 Summary of Missing Modules

| # | Module | Priority | Phase | Effort |
|---|--------|----------|-------|--------|
| 1 | Notification & Alerts | CRITICAL | Phase 1 | 3 weeks |
| 2 | Audit Trail | CRITICAL | Phase 1 | 2 weeks |
| 3 | Reagent & Chemical Inventory | CRITICAL | Phase 1 | 4 weeks |
| 4 | Dashboard | HIGH | Phase 1 | 2 weeks |
| 5 | System Configuration | HIGH | Phase 1 | 2 weeks |
| 6 | Document Management | HIGH | Phase 2 | 3 weeks |
| 7 | Customer Portal | HIGH | Phase 3 | 6 weeks |
| 8 | Personnel Competency | MEDIUM | Phase 2 | 2 weeks |
| 9 | Environmental Monitoring | MEDIUM | Phase 3 | 3 weeks |
| 10 | API Framework | LOW | Phase 1 (foundation) | 2 weeks |

### 4.2 Missing Features in Existing Modules

#### Sample Management Module — Missing Features
| # | Feature | Priority | Description |
|---|---------|----------|-------------|
| 1 | Sample Splitting/Aliquoting | HIGH | Split parent sample into sub-samples for parallel testing |
| 2 | Sample Return to Customer | MEDIUM | Track return of unused sample portions |
| 3 | Sample Image Capture | MEDIUM | Photo capture via camera/mobile for sample condition |
| 4 | Sample Due Date Escalation | HIGH | Auto-escalation when TAT is at risk |
| 5 | Batch/Lot Tracking | HIGH | Group samples by customer batch/lot for traceability |
| 6 | Sample Label Printing | HIGH | Label templates and printer integration |
| 7 | Walk-in Sample Registration | MEDIUM | Simplified form for walk-in customers |

#### Test Management Module — Missing Features
| # | Feature | Priority | Description |
|---|---------|----------|-------------|
| 1 | Worksheet/Batch Grouping | HIGH | Group multiple test assignments into worksheets for efficient execution |
| 2 | Test Method Versioning | HIGH | Track test method revisions over time |
| 3 | Inter-Laboratory Comparison (ILC/PT) | HIGH | Proficiency Testing tracking per NABL |
| 4 | Subcontracting/Outsourcing | HIGH | Send tests to external labs, track and integrate results |
| 5 | Amendment After Approval | MEDIUM | Controlled amendment of approved results with justification |
| 6 | Electronic Signatures | HIGH | 21 CFR Part 11 compliant e-signatures for approvals |
| 7 | Result History Comparison | MEDIUM | Compare current results with historical data for same sample type |

#### Equipment & Calibration Module — Missing Features
| # | Feature | Priority | Description |
|---|---------|----------|-------------|
| 1 | Equipment Booking/Reservation | MEDIUM | Reserve equipment for specific time slots |
| 2 | Equipment Qualification (IQ/OQ/PQ) | HIGH | Installation, Operational, Performance Qualification tracking |
| 3 | Equipment Downtime Tracking | MEDIUM | Track and report equipment downtime |
| 4 | Preventive Maintenance Scheduling | HIGH | Automated PM scheduling with SOP integration |

#### Billing & Invoicing Module — Missing Features
| # | Feature | Priority | Description |
|---|---------|----------|-------------|
| 1 | Advance Payment/Deposit Handling | HIGH | Accept and track advance payments before testing |
| 2 | Partial Invoicing | MEDIUM | Invoice for completed tests while others are pending |
| 3 | Recurring Invoicing | MEDIUM | Auto-generate monthly invoices for regular customers |
| 4 | Debit Note Generation | MEDIUM | Issue debit notes for undercharging |
| 5 | Bank Reconciliation | HIGH | Match bank statements with recorded payments |
| 6 | Receipt Voucher Generation | MEDIUM | Generate receipt vouchers for payments |

#### User & Role Management — Missing Features
| # | Feature | Priority | Description |
|---|---------|----------|-------------|
| 1 | LDAP/Active Directory Integration | MEDIUM | SSO with corporate directory |
| 2 | Multi-Factor Authentication (MFA) | HIGH | OTP via SMS/Email/Authenticator app |
| 3 | IP Whitelisting | LOW | Restrict access from specific IPs |
| 4 | User Activity Monitoring | HIGH | Real-time monitoring of user actions |
| 5 | Data Masking for Sensitive Fields | MEDIUM | Mask PAN, GSTIN for non-authorized users |

---

## 5. Cross-Module Integration Gaps

### 5.1 Integration Gap Matrix

| # | Gap | Modules Affected | Priority | Description |
|---|-----|-----------------|----------|-------------|
| 1 | No Sample Dispatch Module | Sample Mgmt, E-Way Bill, Billing | CRITICAL | E-Way Bill references `sample_dispatch` table but no dispatch workflow exists in Sample Management |
| 2 | No unified notification dispatch | All modules | CRITICAL | 10+ modules generate notifications but no delivery infrastructure |
| 3 | Sample-to-Invoice linkage incomplete | Sample, Test, Billing | HIGH | No clear mechanism to determine "all tests complete, generate invoice" |
| 4 | Equipment-to-Result traceability gap | Equipment, Test, NABL | HIGH | Results reference equipment but no validation that equipment was calibrated at time of test |
| 5 | Rules Engine-to-QC integration undefined | Rules Engine, QC | HIGH | Rules can flag OOS but the bridge to QC investigation is not detailed |
| 6 | Multi-Language coverage incomplete | Multi-Language, All | MEDIUM | Test parameters, rule messages, error messages not covered in translation scope |
| 7 | Pricing-to-Test Package duplication | Pricing, Test Mgmt | MEDIUM | `test_packages` table defined in both Test and Pricing modules with different schemas |
| 8 | TDS threshold cumulative calculation | TDS, Billing | HIGH | Cumulative threshold check needs fiscal year tracking across all invoices |
| 9 | Credit limit real-time enforcement | Party, Billing | HIGH | No real-time lock mechanism; race condition possible with concurrent invoicing |
| 10 | Report data aggregation undefined | Report Generation, All | MEDIUM | Report module lists report types but no data query specifications |
| 11 | QC-to-Test linking weak | QC, Test Mgmt | MEDIUM | QC sample results don't link back to the batch of regular samples they validate |
| 12 | NABL scope auto-validation missing | NABL, Report Gen | MEDIUM | Report generation should auto-check scope validity before adding NABL logo — logic not specified |

### 5.2 Sample Dispatch — Missing Sub-Module

The E-Way Bill module references `sample_dispatch(dispatch_id)` but no dispatch table or workflow exists.

**Required Additions to Sample Management:**
```sql
CREATE TABLE sample_dispatch (
    dispatch_id BIGSERIAL PRIMARY KEY,
    dispatch_number VARCHAR(50) UNIQUE NOT NULL,
    dispatch_date TIMESTAMP NOT NULL,
    party_id BIGINT REFERENCES parties(party_id),
    dispatch_type VARCHAR(20),           -- Courier, Hand Delivery, Self-Pickup, Transporter
    courier_name VARCHAR(200),
    tracking_number VARCHAR(100),
    dispatch_address TEXT,
    dispatch_contact VARCHAR(100),
    dispatch_phone VARCHAR(20),
    total_samples INTEGER,
    total_weight DECIMAL(10,3),
    weight_unit VARCHAR(10),
    invoice_id BIGINT REFERENCES invoices(invoice_id),
    ewaybill_number VARCHAR(50),
    remarks TEXT,
    status VARCHAR(20) DEFAULT 'Dispatched', -- Dispatched, In Transit, Delivered, Returned
    dispatched_by BIGINT REFERENCES users(user_id),
    received_by VARCHAR(200),
    received_date TIMESTAMP,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE sample_dispatch_items (
    item_id BIGSERIAL PRIMARY KEY,
    dispatch_id BIGINT REFERENCES sample_dispatch(dispatch_id),
    sample_id BIGINT REFERENCES samples(sample_id),
    report_included BOOLEAN DEFAULT TRUE,
    remarks TEXT
);
```

---

## 6. Data Model Gaps

### 6.1 Missing Tables Across Modules

| # | Table/Entity | Module | Priority | Description |
|---|-------------|--------|----------|-------------|
| 1 | `audit_trail` | System | CRITICAL | Centralized audit log (see GAP-002) |
| 2 | `notification_*` tables | System | CRITICAL | Notification infrastructure (see GAP-001) |
| 3 | `reagent_*` tables | New Module | CRITICAL | Reagent inventory (see GAP-003) |
| 4 | `sample_dispatch` + items | Sample Mgmt | CRITICAL | Dispatch tracking (see 5.2) |
| 5 | `system_settings` | System | HIGH | Centralized config (see GAP-005) |
| 6 | `number_sequences` | System | HIGH | Auto-number generation |
| 7 | `documents` + versions | System | HIGH | Centralized DMS (see GAP-006) |
| 8 | `user_qualifications` | User Mgmt | MEDIUM | Staff qualifications |
| 9 | `user_competencies` | User Mgmt | MEDIUM | Test competency mapping |
| 10 | `training_records` | User Mgmt | MEDIUM | Training tracking |
| 11 | `bank_accounts` | Billing | HIGH | Referenced in payments but never defined |
| 12 | `sample_sub_samples` | Sample Mgmt | HIGH | Sample splitting/aliquoting |
| 13 | `worksheets` | Test Mgmt | HIGH | Batch test grouping |
| 14 | `subcontracted_tests` | Test Mgmt | HIGH | Outsourced test tracking |
| 15 | `electronic_signatures` | System | HIGH | E-signature records |

### 6.2 Schema Issues in Existing Tables

| # | Table | Issue | Priority |
|---|-------|-------|----------|
| 1 | `samples` | Not fully defined — only field list, no complete CREATE TABLE | HIGH |
| 2 | `test_packages` | Defined in both Test Mgmt and Pricing modules with different columns | MEDIUM |
| 3 | `invoices.credit_note_id` | References `credit_notes` but credit_notes table may not exist at invoice creation time — circular dependency | MEDIUM |
| 4 | `test_results.equipment_used` | Single equipment reference — many tests use multiple instruments | MEDIUM |
| 5 | `parties` | No `address_id` for multiple addresses — addresses are flattened into main table | LOW |
| 6 | `exchange_rates` | FK references `currencies(currency_code)` but index is on PK, not code | LOW |
| 7 | `payments.bank_account_id` | References `bank_accounts` table that is never defined | HIGH |

### 6.3 Missing Bank Accounts Table
```sql
CREATE TABLE bank_accounts (
    account_id BIGSERIAL PRIMARY KEY,
    account_name VARCHAR(200) NOT NULL,
    bank_name VARCHAR(200) NOT NULL,
    branch VARCHAR(200),
    account_number VARCHAR(50) NOT NULL,
    ifsc_code VARCHAR(11),
    account_type VARCHAR(20),            -- Current, Savings
    is_default BOOLEAN DEFAULT FALSE,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
```

---

## 7. Non-Functional Requirements Gaps

### 7.1 Architecture & Infrastructure

| # | Gap | Priority | Description |
|---|-----|----------|-------------|
| 1 | No technology stack decision | CRITICAL | No mention of backend framework (Java/Spring, Node.js, Python/Django, etc.), frontend framework (React, Angular, Vue), or database choice (PostgreSQL assumed from SQL syntax) |
| 2 | No deployment architecture | CRITICAL | No cloud/on-premise decision, no container strategy, no CI/CD plan |
| 3 | No API architecture | HIGH | REST vs GraphQL, API versioning, authentication strategy not defined |
| 4 | No caching strategy | MEDIUM | No Redis/cache layer for frequently accessed data (rates, rules, translations) |
| 5 | No file storage strategy | HIGH | Documents, certificates, reports reference file paths but no storage architecture (local disk, S3, MinIO) |

### 7.2 Performance & Scalability

| # | Gap | Priority | Description |
|---|-----|----------|-------------|
| 1 | No load/stress test requirements | HIGH | Individual module performance targets exist but no system-level performance criteria |
| 2 | No concurrent user target | HIGH | No mention of expected concurrent users, daily transactions, or data volume projections |
| 3 | No database optimization strategy | MEDIUM | Indexes defined per module but no cross-module query optimization, no partitioning strategy |
| 4 | No background job framework | HIGH | Calibration alerts, report scheduling, auto-archival need a job scheduler — not specified |

### 7.3 Operational Requirements

| # | Gap | Priority | Description |
|---|-----|----------|-------------|
| 1 | No backup & recovery plan | CRITICAL | No database backup strategy, no recovery point objective (RPO), no recovery time objective (RTO) |
| 2 | No data migration strategy | HIGH | No plan for migrating from existing systems (Excel, legacy LIMS) |
| 3 | No monitoring & alerting | HIGH | No application monitoring, no health checks, no performance dashboards |
| 4 | No logging strategy | MEDIUM | No application logging framework defined |
| 5 | No disaster recovery plan | HIGH | No failover strategy |

### 7.4 Testing Strategy

| # | Gap | Priority | Description |
|---|-----|----------|-------------|
| 1 | No test strategy document | HIGH | No unit test, integration test, E2E test approach defined |
| 2 | No test data management | MEDIUM | No strategy for generating/managing test data |
| 3 | No UAT plan | HIGH | Phase 6 mentions UAT but no UAT plan, scenarios, or acceptance criteria |

---

## 8. UI/UX Gaps

### 8.1 Mockup Coverage Gaps

| # | Module | Mockup Status | Gap |
|---|--------|:-------------:|-----|
| 1 | GST Management | ❌ No mockup | GST configuration, tax calculation display, E-Invoice screens |
| 2 | TDS Management | ❌ No mockup | TDS config, certificate generation, payment entry screens |
| 3 | E-Way Bill | ❌ No mockup | E-Way Bill generation, tracking, transporter management screens |
| 4 | Multi-Currency | ❌ No mockup | Currency master, exchange rate entry, conversion display |
| 5 | Multi-Language | ❌ No mockup | Language selector, translation management screens |
| 6 | Quality Control | ❌ No mockup | QC entry, control charts, OOS investigation, CAPA screens |
| 7 | NABL Compliance | ❌ No mockup | Certificate upload, scope management, compliance dashboard |
| 8 | Reports | ✅ Partial | Only dashboard-level; individual report screens not mocked |

### 8.2 UX Concerns

| # | Issue | Priority | Description |
|---|-------|----------|-------------|
| 1 | No mobile/tablet responsive design spec | HIGH | Lab technicians often use tablets; no mobile-first approach |
| 2 | No accessibility requirements (WCAG) | MEDIUM | No mention of accessibility compliance |
| 3 | No offline mode capability | MEDIUM | No offline data entry for field sample collection |
| 4 | No keyboard shortcut specification | LOW | Power users need keyboard shortcuts for data entry efficiency |
| 5 | No barcode scanner integration UX | HIGH | Barcode scanning mentioned but no UX flow for scanner interaction |
| 6 | No print optimization | MEDIUM | No print-specific stylesheets for reports and labels |

---

## 9. Security & Compliance Gaps

### 9.1 Security Gaps

| # | Gap | Priority | Description |
|---|-----|----------|-------------|
| 1 | No data encryption at rest specification | CRITICAL | Mentions "encrypted" for some fields but no encryption strategy (AES-256, column-level vs disk-level) |
| 2 | No data encryption in transit | CRITICAL | No TLS/SSL requirement specified |
| 3 | No OWASP compliance checklist | HIGH | No mention of SQL injection prevention, XSS protection, CSRF tokens |
| 4 | No data retention policy | HIGH | How long to keep samples, results, audit logs, invoices — not defined |
| 5 | No PII/sensitive data classification | MEDIUM | PAN, GSTIN, email, phone — no data classification matrix |
| 6 | No penetration testing requirement | MEDIUM | No security testing strategy |
| 7 | No GDPR/data privacy consideration | LOW | If international customers exist, data privacy regulations apply |

### 9.2 Regulatory Compliance Gaps

| # | Gap | Priority | Description |
|---|-----|----------|-------------|
| 1 | **ISO/IEC 17025:2017 mapping incomplete** | CRITICAL | NABL module covers certificate display but many ISO 17025 clauses not mapped (impartiality, confidentiality, method validation, estimation of uncertainty) |
| 2 | **21 CFR Part 11 not addressed** | HIGH | If pharma clients: electronic records, electronic signatures, audit trail requirements |
| 3 | **GLP (Good Laboratory Practice) not addressed** | MEDIUM | No GLP-specific controls for applicable test categories |
| 4 | **Data integrity ALCOA+ not mapped** | HIGH | Attributable, Legible, Contemporaneous, Original, Accurate — not explicitly addressed |

---

## 10. Consolidated Module Summary

### 10.1 Final Module List (Existing + New)

| # | Module | Type | Phase | Priority |
|---|--------|------|-------|----------|
| **Core Modules** |
| 1 | Sample Management (+ Dispatch, Splitting) | Existing + Enhanced | 1 | CRITICAL |
| 2 | Test Management (+ Worksheets, Subcontracting) | Existing + Enhanced | 1 | CRITICAL |
| 3 | Dynamic Rules Engine | Existing | 1 | CRITICAL |
| 4 | Equipment & Calibration (+ Qualification) | Existing + Enhanced | 1 | CRITICAL |
| 5 | User & Role Management (+ MFA, E-Signatures) | Existing + Enhanced | 1 | CRITICAL |
| **New Core Modules** |
| 6 | Notification & Alerts | **NEW** | 1 | CRITICAL |
| 7 | Audit Trail | **NEW** | 1 | CRITICAL |
| 8 | Reagent & Chemical Inventory | **NEW** | 1 | CRITICAL |
| 9 | System Configuration | **NEW** | 1 | HIGH |
| 10 | Dashboard | **NEW** | 1 | HIGH |
| **Customer & Billing** |
| 11 | Party/Customer Management | Existing | 2 | HIGH |
| 12 | Pricing & Discount | Existing | 2 | HIGH |
| 13 | Billing & Invoicing (+ Advance, Bank Recon) | Existing + Enhanced | 2 | HIGH |
| **Compliance & Quality** |
| 14 | Quality Control (+ ILC/PT) | Existing + Enhanced | 2 | HIGH |
| 15 | NABL Compliance (+ ISO 17025 mapping) | Existing + Enhanced | 2 | HIGH |
| 16 | Personnel Competency | **NEW** | 2 | MEDIUM |
| 17 | Document Management System | **NEW** | 2 | HIGH |
| **Tax & Compliance** |
| 18 | GST Management | Existing | 3 | MEDIUM |
| 19 | TDS Management | Existing | 3 | MEDIUM |
| 20 | E-Way Bill | Existing | 3 | MEDIUM |
| **Internationalization & Reporting** |
| 21 | Multi-Currency | Existing | 3 | MEDIUM |
| 22 | Multi-Language | Existing | 3 | MEDIUM |
| 23 | Report Generation | Existing | 3 | HIGH |
| **Advanced** |
| 24 | Customer Self-Service Portal | **NEW** | 4 | HIGH |
| 25 | Environmental Monitoring | **NEW** | 4 | MEDIUM |
| 26 | API & Integration Framework | **NEW** | 1 (foundation) | HIGH |

### 10.2 Module Dependency Map

```
                    ┌─────────────────┐
                    │ System Config   │
                    │ Audit Trail     │
                    │ Notifications   │
                    │ API Framework   │
                    └───────┬─────────┘
                            │ (Foundation Layer - All modules depend on these)
          ┌─────────────────┼─────────────────────────┐
          │                 │                          │
    ┌─────┴─────┐    ┌─────┴──────┐          ┌───────┴───────┐
    │  User &   │    │  Document  │          │   Dashboard   │
    │  Role     │    │  Mgmt      │          │               │
    │  Mgmt     │    └────────────┘          └───────────────┘
    └─────┬─────┘
          │
    ┌─────┴──────────────────────────────────────────────┐
    │                                                     │
    │  ┌──────────┐  ┌───────────┐  ┌──────────────────┐ │
    │  │ Sample   │→ │   Test    │→ │  Dynamic Rules   │ │
    │  │ Mgmt     │  │   Mgmt   │  │  Engine          │ │
    │  └────┬─────┘  └─────┬─────┘  └──────────────────┘ │
    │       │              │                               │
    │  ┌────┴─────┐  ┌─────┴──────┐  ┌──────────────────┐│
    │  │ Reagent  │  │ Equipment  │  │ Quality Control  ││
    │  │ Inventory│  │ & Calib    │  │ & NABL           ││
    │  └──────────┘  └────────────┘  └──────────────────┘│
    │                                                     │
    │  ┌──────────┐  ┌───────────┐  ┌──────────────────┐ │
    │  │ Party    │→ │ Pricing & │→ │ Billing &        │ │
    │  │ Mgmt     │  │ Discount  │  │ Invoicing        │ │
    │  └──────────┘  └───────────┘  └────────┬─────────┘ │
    │                                         │           │
    │  ┌──────────┐  ┌───────────┐  ┌────────┴─────────┐│
    │  │ GST      │  │ TDS       │  │ E-Way Bill       ││
    │  │ Mgmt     │  │ Mgmt      │  │                  ││
    │  └──────────┘  └───────────┘  └──────────────────┘│
    │                                                    │
    │  ┌──────────┐  ┌───────────┐  ┌──────────────────┐│
    │  │ Multi-   │  │ Multi-    │  │ Report           ││
    │  │ Currency │  │ Language  │  │ Generation       ││
    │  └──────────┘  └───────────┘  └──────────────────┘│
    │                                                    │
    │  ┌──────────┐  ┌───────────┐                      │
    │  │Personnel │  │ Customer  │                      │
    │  │Competency│  │ Portal    │                      │
    │  └──────────┘  └───────────┘                      │
    └────────────────────────────────────────────────────┘
```

---

## 11. Recommended Enhancements

### 11.1 Priority 1 — Must Have Before Phase 1 Development

| # | Enhancement | Action |
|---|-------------|--------|
| 1 | Finalize Technology Stack | Decide backend, frontend, database, cache, file storage, hosting |
| 2 | Create Notification Module spec | Full requirements document with data model |
| 3 | Create Audit Trail Module spec | Full requirements document with tamper-proof design |
| 4 | Create Reagent Inventory Module spec | Full requirements document |
| 5 | Define API Architecture | REST API design standards, authentication, documentation approach |
| 6 | Create System Configuration spec | Settings, number sequences, holiday calendar |
| 7 | Add Sample Dispatch sub-module | Add dispatch workflow to Sample Management |
| 8 | Define bank_accounts table | Required by Billing module payments |
| 9 | Create Dashboard requirements | Role-based dashboard specs |
| 10 | Define Deployment Architecture | Dev/staging/production environments, CI/CD pipeline |

### 11.2 Priority 2 — Must Have Before Phase 2 Development

| # | Enhancement | Action |
|---|-------------|--------|
| 1 | Create Document Management spec | Centralized DMS requirements |
| 2 | Create Personnel Competency spec | Qualifications, competency matrix, training |
| 3 | Add Worksheet/Batch grouping to Test Mgmt | Group test assignments for efficient execution |
| 4 | Add Subcontracting to Test Mgmt | External lab test outsourcing workflow |
| 5 | Add ILC/Proficiency Testing to QC | Inter-lab comparison tracking |
| 6 | Map ISO 17025:2017 clauses | Full clause-by-clause mapping to system features |
| 7 | Create Phase 3-5 mockups | GST, TDS, E-Way Bill, Multi-Currency, Multi-Language, QC, NABL |
| 8 | Define data migration strategy | Import from Excel/legacy systems |
| 9 | Create test strategy document | Unit, integration, E2E, UAT approach |
| 10 | Add advance payment handling to Billing | Deposit and prepayment tracking |

### 11.3 Priority 3 — Nice to Have

| # | Enhancement | Action |
|---|-------------|--------|
| 1 | Customer Self-Service Portal | Separate web portal for customers |
| 2 | Environmental Monitoring | Lab environment tracking |
| 3 | Mobile App | Native/hybrid mobile app for technicians |
| 4 | AI/ML Integration | Predictive TAT, anomaly detection, trend analysis |
| 5 | Barcode/RFID Integration | Hardware integration specification |

---

## 12. Revised Implementation Roadmap

### 12.1 Phase 1: Foundation + Core (Months 1-4)

**Month 1: Foundation**
- Technology stack setup
- Database schema deployment
- API framework setup
- System Configuration module
- Audit Trail module
- Notification framework (basic)
- CI/CD pipeline

**Month 2-3: Core Lab Operations**
- User & Role Management (with MFA)
- Sample Management (with dispatch, labels)
- Equipment & Calibration
- Reagent & Chemical Inventory
- Dashboard (basic)

**Month 4: Testing & Rules**
- Test Management (with worksheets)
- Dynamic Rules Engine (Phase 1: basic engine)
- Result Entry & Approval
- Integration testing

### 12.2 Phase 2: Customer & Billing + Quality (Months 5-7)

**Month 5: Customer & Pricing**
- Party/Customer Management
- Pricing & Discount Management
- Personnel Competency

**Month 6: Billing & Finance**
- Billing & Invoicing
- Payment Management
- Credit Note Management
- Document Management System

**Month 7: Quality & Compliance**
- Quality Control (QC, OOS, CAPA)
- NABL Compliance
- Report Generation (basic reports)

### 12.3 Phase 3: Tax & Internationalization (Months 8-9)

**Month 8: Tax Compliance**
- GST Management + E-Invoice
- TDS Management
- E-Way Bill

**Month 9: Internationalization**
- Multi-Currency
- Multi-Language
- Advanced Report Generation

### 12.4 Phase 4: Advanced Features (Months 10-11)

**Month 10: Portals & Integration**
- Customer Self-Service Portal
- Dynamic Rules Engine (Phase 2: visual builder)
- Instrument Integration framework

**Month 11: Polish & Advanced**
- Environmental Monitoring
- Advanced analytics & dashboards
- Performance optimization

### 12.5 Phase 5: Testing & Deployment (Month 12)

- System Integration Testing
- User Acceptance Testing
- Security audit & penetration testing
- Data migration from existing systems
- User training
- Production deployment
- Post-go-live support

---

## 13. Risk Assessment

| # | Risk | Probability | Impact | Mitigation |
|---|------|:-----------:|:------:|------------|
| 1 | Scope creep from 16→26 modules | High | High | Strict phase gating; MVP first for each module |
| 2 | No tech stack decision delays start | High | Critical | Decide within 1 week; recommend Spring Boot + React + PostgreSQL |
| 3 | NABL compliance gaps found late | Medium | High | Engage NABL consultant in Phase 1; ISO 17025 mapping early |
| 4 | Integration complexity between 26 modules | Medium | High | API-first architecture; well-defined interfaces |
| 5 | Data migration from legacy systems fails | Medium | Medium | Start data audit early; build import tools in Phase 1 |
| 6 | Performance issues at scale | Low | High | Load testing from Phase 2; database optimization plan |
| 7 | Regulatory changes (GST rules, tax rates) | Medium | Medium | Dynamic configuration for tax rules; no hardcoding |
| 8 | User adoption resistance | Medium | Medium | Involve lab staff in UAT; iterative UI feedback |

---

## Appendix: Gap Tracker

### A.1 Complete Gap Registry

| Gap ID | Category | Description | Priority | Status | Target Phase |
|--------|----------|-------------|----------|--------|:------------:|
| GAP-001 | Missing Module | Notification & Alerts Module | CRITICAL | Open | 1 |
| GAP-002 | Missing Module | Audit Trail Module | CRITICAL | Open | 1 |
| GAP-003 | Missing Module | Reagent & Chemical Inventory | CRITICAL | Open | 1 |
| GAP-004 | Missing Module | Dashboard Module | HIGH | Open | 1 |
| GAP-005 | Missing Module | System Configuration Module | HIGH | Open | 1 |
| GAP-006 | Missing Module | Document Management System | HIGH | Open | 2 |
| GAP-007 | Missing Module | Customer Self-Service Portal | HIGH | Open | 4 |
| GAP-008 | Missing Module | Personnel Competency Management | MEDIUM | Open | 2 |
| GAP-009 | Missing Module | Environmental Monitoring | MEDIUM | Open | 4 |
| GAP-010 | Missing Module | API & Integration Framework | HIGH | Open | 1 |
| GAP-011 | Integration | Sample Dispatch sub-module missing | CRITICAL | Open | 1 |
| GAP-012 | Integration | Notification delivery infrastructure | CRITICAL | Open | 1 |
| GAP-013 | Integration | Sample-to-Invoice auto-trigger | HIGH | Open | 2 |
| GAP-014 | Integration | Equipment calibration-at-time-of-test validation | HIGH | Open | 1 |
| GAP-015 | Integration | Rules Engine to QC investigation bridge | HIGH | Open | 2 |
| GAP-016 | Integration | Multi-Language translation scope incomplete | MEDIUM | Open | 3 |
| GAP-017 | Integration | test_packages table duplication | MEDIUM | Open | 1 |
| GAP-018 | Integration | TDS cumulative threshold fiscal year tracking | HIGH | Open | 3 |
| GAP-019 | Integration | Credit limit race condition | HIGH | Open | 2 |
| GAP-020 | Integration | Report data query specifications | MEDIUM | Open | 3 |
| GAP-021 | Integration | QC-to-sample-batch linking | MEDIUM | Open | 2 |
| GAP-022 | Integration | NABL scope auto-validation in reports | MEDIUM | Open | 2 |
| GAP-023 | Data Model | samples table incomplete | HIGH | Open | 1 |
| GAP-024 | Data Model | bank_accounts table undefined | HIGH | Open | 2 |
| GAP-025 | Data Model | invoices.credit_note_id circular dependency | MEDIUM | Open | 2 |
| GAP-026 | Data Model | Single equipment per result | MEDIUM | Open | 1 |
| GAP-027 | Data Model | Party addresses not normalized | LOW | Open | 2 |
| GAP-028 | Data Model | exchange_rates FK on non-indexed column | LOW | Open | 3 |
| GAP-029 | Feature | Sample splitting/aliquoting | HIGH | Open | 1 |
| GAP-030 | Feature | Test method versioning | HIGH | Open | 1 |
| GAP-031 | Feature | Subcontracting/outsourcing tests | HIGH | Open | 2 |
| GAP-032 | Feature | Electronic signatures | HIGH | Open | 1 |
| GAP-033 | Feature | Worksheet/batch grouping | HIGH | Open | 1 |
| GAP-034 | Feature | ILC/Proficiency Testing | HIGH | Open | 2 |
| GAP-035 | Feature | Advance payment handling | HIGH | Open | 2 |
| GAP-036 | Feature | Bank reconciliation | HIGH | Open | 2 |
| GAP-037 | Feature | Multi-Factor Authentication | HIGH | Open | 1 |
| GAP-038 | Feature | Sample label printing | HIGH | Open | 1 |
| GAP-039 | Feature | Sample due date escalation | HIGH | Open | 1 |
| GAP-040 | Feature | Equipment qualification (IQ/OQ/PQ) | HIGH | Open | 1 |
| GAP-041 | NFR | Technology stack not decided | CRITICAL | Open | 1 |
| GAP-042 | NFR | Deployment architecture not defined | CRITICAL | Open | 1 |
| GAP-043 | NFR | API architecture not defined | HIGH | Open | 1 |
| GAP-044 | NFR | Backup & recovery plan missing | CRITICAL | Open | 1 |
| GAP-045 | NFR | Data migration strategy missing | HIGH | Open | 1 |
| GAP-046 | NFR | Monitoring & alerting not defined | HIGH | Open | 1 |
| GAP-047 | NFR | No concurrent user/volume targets | HIGH | Open | 1 |
| GAP-048 | NFR | Background job framework not specified | HIGH | Open | 1 |
| GAP-049 | NFR | File storage strategy not defined | HIGH | Open | 1 |
| GAP-050 | NFR | Caching strategy not defined | MEDIUM | Open | 1 |
| GAP-051 | NFR | Test strategy document missing | HIGH | Open | 1 |
| GAP-052 | NFR | UAT plan not defined | HIGH | Open | 2 |
| GAP-053 | NFR | Logging strategy not defined | MEDIUM | Open | 1 |
| GAP-054 | NFR | Disaster recovery plan missing | HIGH | Open | 1 |
| GAP-055 | Security | Data encryption at rest not specified | CRITICAL | Open | 1 |
| GAP-056 | Security | Data encryption in transit not specified | CRITICAL | Open | 1 |
| GAP-057 | Security | OWASP compliance not addressed | HIGH | Open | 1 |
| GAP-058 | Security | Data retention policy missing | HIGH | Open | 1 |
| GAP-059 | Security | PII data classification missing | MEDIUM | Open | 1 |
| GAP-060 | Security | Penetration testing not planned | MEDIUM | Open | 5 |
| GAP-061 | Compliance | ISO 17025:2017 clause mapping incomplete | CRITICAL | Open | 2 |
| GAP-062 | Compliance | 21 CFR Part 11 not addressed | HIGH | Open | 2 |
| GAP-063 | Compliance | Data integrity ALCOA+ not mapped | HIGH | Open | 1 |
| GAP-064 | UI/UX | 8 modules missing mockups | HIGH | Open | 2-3 |
| GAP-065 | UI/UX | No mobile/tablet responsive design spec | HIGH | Open | 1 |
| GAP-066 | UI/UX | Barcode scanner UX not defined | HIGH | Open | 1 |

---

**Document Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-04-05 | Rajendra Sethi | Initial gap analysis and functional document |

---

**End of Document**
