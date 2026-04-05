# Personnel Competency Management Module
## Detailed Requirements Document

**Version:** 1.0
**Module:** Personnel Competency Management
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
The Personnel Competency Management Module tracks the qualifications, training, certifications, and demonstrated competency of all laboratory personnel. It enforces ISO/IEC 17025:2017 Clause 6.2 requirements by ensuring that only authorized and competent personnel perform specific tests and laboratory activities. It provides a living competency matrix, training scheduler, and certificate expiry management.

### 1.2 Scope
- Personnel qualification profiles
- Training plan management (internal and external training)
- Training records with attendance and assessment
- Competency assessments and sign-off
- Competency matrix (personnel vs. test authorization)
- Certification and license tracking with expiry alerts
- Test authorization management (who can perform which tests)
- Competency gap analysis
- Integration with test assignment (prevent unauthorized test performance)

### 1.3 Key Features
- Centralized personnel qualification database
- Configurable competency assessment types
- Competency matrix with drill-down per user and per test
- Training calendar and scheduler
- Certificate expiry alerts
- Test authorization gating (block assignment to unauthorized user)
- Competency gap report
- Role-based training plans
- Witness/supervisor sign-off on competency demonstrations

### 1.4 Regulatory Context
- **ISO/IEC 17025:2017 Clause 6.2**: Competency requirements
  - Personnel must be competent to perform specific activities
  - Competency must be monitored and evaluated
  - Training programs must be in place
  - Personnel records must be maintained
- **ISO 9001:2015 Clause 7.2**: Competence

---

## 2. Functional Requirements

### 2.1 Personnel Qualification Profile

#### 2.1.1 Personnel Master
**FR-PCM-001**: System shall maintain personnel qualification profiles:
- **User Reference**: Link to system user account
- **Employee ID**: Internal employee/staff ID
- **Designation / Job Title**: Current designation
- **Department**: Assigned department
- **Date of Joining**: Employment start date
- **Education Qualifications**: Degree, field, institution, year
  - Multiple entries (UG, PG, PhD, Diploma, Certificate)
- **Professional Memberships**: Membership body, ID, valid date
- **Work Experience**: Prior experience entries (organization, role, duration)
- **Languages Known**: For multi-lingual report signing
- **Authorized Signatory for Reports**: Yes/No
- **Photo**: Staff photograph
- **Employment Status**: Active, On Leave, Resigned, Terminated

#### 2.1.2 Qualification Documents
**FR-PCM-002**: System shall store qualification documents:
- Upload degree certificates, diplomas, professional certifications
- Document type, issue date, issuing authority
- Expiry date (for periodic certifications)
- Verification status (Verified / Unverified)
- Verified by and verified date

### 2.2 Training Management

#### 2.2.1 Training Plan
**FR-PCM-003**: System shall manage training plans:
- **Plan Name**: Descriptive name
- **Training Type**: Induction, On-the-Job, External, Refresher, Safety, Quality, Technical
- **Target Role/Group**: Which roles or specific personnel
- **Training Frequency**: One-time, Annual, Bi-annual, As-needed
- **Required for Test Authorization**: Yes/No
- **Description / Objectives**: Learning outcomes
- **Duration (hours)**: Expected training duration
- **Assessment Required**: Yes/No
- **Passing Score (%)**: Minimum score to pass
- **Valid For (months)**: Duration before refresher needed

#### 2.2.2 Training Sessions
**FR-PCM-004**: System shall schedule training sessions:
- Linked to training plan
- Session date and time
- Trainer / Instructor (internal user or external name)
- Venue / Mode: Classroom, On-the-Job, Online, External
- Maximum Participants
- Enrolled participants
- Status: Scheduled, In Progress, Completed, Cancelled

#### 2.2.3 Training Records
**FR-PCM-005**: System shall record training completion:
- Personnel attended
- Attendance status: Present, Absent, Excused
- Assessment score (if applicable)
- Pass / Fail outcome
- Certificate issued: Yes/No
- Certificate number and expiry date
- Trainer remarks
- Completion date

### 2.3 Competency Assessment

#### 2.3.1 Competency Assessment Types
**FR-PCM-006**: System shall support competency assessment types:
- **Written Examination**: Online or offline, recorded score
- **Practical Demonstration**: Observed performance, supervisor sign-off
- **Proficiency Testing (PT)**: External PT scheme participation and result
- **Direct Observation**: Supervisor observes routine work
- **Peer Review**: Reviewed by experienced colleague
- **Portfolio Review**: Review of completed work records

#### 2.3.2 Competency Assessment Records
**FR-PCM-007**: System shall record competency assessments:
- Assessment type
- Assessor (supervisor / reviewer)
- Assessment date
- Tests / Activities covered
- Outcome: Competent, Not Yet Competent, Requires Supervision
- Evidence: Attached files, observations, notes
- Valid Until date
- Re-assessment date (if Not Yet Competent)

#### 2.3.3 Competency Sign-Off
**FR-PCM-008**: System shall support supervisor sign-off:
- Supervisor electronically signs competency confirmation
- Sign-off linked to specific test(s) or activity categories
- Digital signature or PIN-based confirmation
- System timestamps sign-off
- Sign-off appears on competency matrix

### 2.4 Competency Matrix

#### 2.4.1 Test Authorization
**FR-PCM-009**: System shall maintain test authorization matrix:
- Which personnel are authorized to perform which tests
- Authorization levels:
  - **Trainee**: Performing under supervision
  - **Competent**: Independently authorized
  - **Senior/Trainer**: Can supervise and train others
- Authorization date
- Authorized by (supervisor / quality manager)
- Expiry date (if authorization needs renewal)
- Evidence reference (training record / assessment record)

#### 2.4.2 Competency Matrix View
**FR-PCM-010**: System shall display competency matrix:
- Grid view: Personnel (rows) × Tests (columns)
- Cell values: Authorized / Trainee / Not Authorized / Expired
- Color coding: Green (Authorized), Yellow (Expiring Soon), Red (Expired/Not Authorized)
- Filter by department, test category, personnel
- Export matrix to Excel/PDF

### 2.5 Certification Tracking

#### 2.5.1 Certifications and Licenses
**FR-PCM-011**: System shall track professional certifications:
- Certification name (e.g., ISO Lead Auditor, PChem, First Aid)
- Issuing authority
- Certificate number
- Issue date and expiry date
- Renewal requirements
- Days to expiry counter
- Alert configuration: Alert before expiry (configurable days)

#### 2.5.2 Certification Alerts
**FR-PCM-012**: System shall send expiry alerts:
- Alert to personnel X days before expiry (configurable: 30, 60, 90 days)
- Alert to Quality Manager / Admin
- Escalation if not renewed before expiry
- Certificate marked as Expired after expiry date

### 2.6 Gap Analysis

#### 2.6.1 Competency Gaps
**FR-PCM-013**: System shall identify competency gaps:
- Compare required competencies (per role/department) vs. actual
- Show missing training, incomplete assessments, expired authorizations
- Highlight personnel with no current competency for assigned tests
- Generate gap closure action plan suggestions

---

## 3. User Stories

### US-PCM-001: Onboard New Staff
**As a** Quality Manager
**I want to** create a qualification profile for a new analyst
**So that** their training and competency progress is tracked from day one

**Acceptance Criteria:**
- Profile created with education and experience details
- Initial training plan assigned based on role
- System tracks their training completion
- Cannot perform tests until training completed and competency assessed

### US-PCM-002: Authorize User for a Test
**As a** Quality Manager
**I want to** authorize an analyst to perform a specific test after training
**So that** they can be assigned that test in the system

**Acceptance Criteria:**
- Open competency matrix for the analyst
- Select test(s) to authorize
- Record supporting evidence (training record / assessment)
- After authorization: test assignments to this user are permitted
- Competency matrix updated immediately

### US-PCM-003: View My Competency Status
**As a** Technician
**I want to** see my own training status and upcoming renewals
**So that** I can plan for refresher training proactively

**Acceptance Criteria:**
- Can see list of tests I'm authorized to perform
- Can see training pending for me
- Expiring certifications shown with countdown
- Can view my full training history

### US-PCM-004: Prevent Unauthorized Test Assignment
**As the** System
**I want to** prevent assigning a test to an unauthorized user
**So that** only qualified personnel perform accredited tests

**Acceptance Criteria:**
- When assigning a test in Sample Management, only authorized users shown
- If authorization has expired, user not shown or flagged
- Warning shown if user is at Trainee level (requires supervision)
- Override possible only by Quality Manager with documented justification

---

## 4. Data Model

### 4.1 Personnel Profiles Table
```sql
CREATE TABLE personnel_profiles (
    profile_id BIGSERIAL PRIMARY KEY,
    user_id BIGINT UNIQUE REFERENCES users(user_id),
    employee_id VARCHAR(50) UNIQUE,
    designation VARCHAR(200),
    department VARCHAR(100),
    date_of_joining DATE,
    employment_status VARCHAR(20) DEFAULT 'Active',  -- Active, OnLeave, Resigned, Terminated
    is_authorized_signatory BOOLEAN DEFAULT FALSE,
    languages VARCHAR[],
    photo_path VARCHAR(500),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_personnel_user ON personnel_profiles(user_id);
CREATE INDEX idx_personnel_employee ON personnel_profiles(employee_id);
```

### 4.2 Personnel Qualifications Table
```sql
CREATE TABLE personnel_qualifications (
    qualification_id BIGSERIAL PRIMARY KEY,
    profile_id BIGINT REFERENCES personnel_profiles(profile_id),
    qualification_type VARCHAR(50) NOT NULL,  -- Education, Professional, Experience, Membership
    title VARCHAR(300) NOT NULL,              -- Degree name, certification title, role
    institution VARCHAR(300),
    field_of_study VARCHAR(200),
    year_obtained INTEGER,
    expiry_date DATE,
    credential_id VARCHAR(100),              -- Certificate/license number
    document_path VARCHAR(500),
    verification_status VARCHAR(20) DEFAULT 'Unverified',  -- Verified, Unverified
    verified_by BIGINT REFERENCES users(user_id),
    verified_date TIMESTAMP,
    notes TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_personnel_qual_profile ON personnel_qualifications(profile_id);
CREATE INDEX idx_personnel_qual_expiry ON personnel_qualifications(expiry_date);
```

### 4.3 Training Plans Table
```sql
CREATE TABLE training_plans (
    plan_id BIGSERIAL PRIMARY KEY,
    plan_code VARCHAR(50) UNIQUE NOT NULL,
    plan_name VARCHAR(300) NOT NULL,
    training_type VARCHAR(50) NOT NULL,       -- Induction, OJT, External, Refresher, Safety, Quality, Technical
    description TEXT,
    objectives TEXT,
    duration_hours DECIMAL(5,1),
    target_roles VARCHAR[],                   -- Role codes this plan applies to
    frequency VARCHAR(20) DEFAULT 'OneTime',  -- OneTime, Annual, Biannual, AsNeeded
    valid_for_months INTEGER,                 -- 0 = permanent
    assessment_required BOOLEAN DEFAULT FALSE,
    passing_score DECIMAL(5,2),
    required_for_test_auth BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);
```

### 4.4 Training Sessions Table
```sql
CREATE TABLE training_sessions (
    session_id BIGSERIAL PRIMARY KEY,
    plan_id BIGINT REFERENCES training_plans(plan_id),
    session_date DATE NOT NULL,
    start_time TIME,
    end_time TIME,
    trainer_user_id BIGINT REFERENCES users(user_id),  -- Internal trainer
    trainer_external_name VARCHAR(200),                 -- External trainer name
    venue VARCHAR(200),
    mode VARCHAR(30) DEFAULT 'Classroom',               -- Classroom, OJT, Online, External
    max_participants INTEGER,
    status VARCHAR(20) DEFAULT 'Scheduled',             -- Scheduled, InProgress, Completed, Cancelled
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_training_sessions_plan ON training_sessions(plan_id);
CREATE INDEX idx_training_sessions_date ON training_sessions(session_date);
```

### 4.5 Training Records Table
```sql
CREATE TABLE training_records (
    record_id BIGSERIAL PRIMARY KEY,
    session_id BIGINT REFERENCES training_sessions(session_id),
    plan_id BIGINT REFERENCES training_plans(plan_id),
    profile_id BIGINT REFERENCES personnel_profiles(profile_id),
    attendance_status VARCHAR(20) DEFAULT 'Present',    -- Present, Absent, Excused
    assessment_score DECIMAL(5,2),
    pass_fail VARCHAR(10),                              -- Pass, Fail, NA
    certificate_issued BOOLEAN DEFAULT FALSE,
    certificate_number VARCHAR(100),
    certificate_expiry DATE,
    trainer_remarks TEXT,
    completion_date DATE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_training_records_profile ON training_records(profile_id);
CREATE INDEX idx_training_records_session ON training_records(session_id);
CREATE INDEX idx_training_records_cert_expiry ON training_records(certificate_expiry);
```

### 4.6 Competency Assessments Table
```sql
CREATE TABLE competency_assessments (
    assessment_id BIGSERIAL PRIMARY KEY,
    profile_id BIGINT REFERENCES personnel_profiles(profile_id),
    assessment_type VARCHAR(50) NOT NULL,               -- Written, Practical, PT, Observation, PeerReview, Portfolio
    assessor_user_id BIGINT REFERENCES users(user_id),
    assessment_date DATE NOT NULL,
    tests_covered JSON,                                 -- [{test_id, test_name}]
    activity_description TEXT,
    outcome VARCHAR(30) NOT NULL,                       -- Competent, NotYetCompetent, RequireSupervision
    evidence_document_path VARCHAR(500),
    observations TEXT,
    valid_until DATE,
    reassessment_date DATE,
    assessor_signature_hash VARCHAR(64),                -- Digital sign hash
    signed_date TIMESTAMP,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_comp_assessments_profile ON competency_assessments(profile_id);
CREATE INDEX idx_comp_assessments_date ON competency_assessments(assessment_date);
CREATE INDEX idx_comp_assessments_valid ON competency_assessments(valid_until);
```

### 4.7 Test Authorizations Table
```sql
CREATE TABLE test_authorizations (
    authorization_id BIGSERIAL PRIMARY KEY,
    profile_id BIGINT REFERENCES personnel_profiles(profile_id),
    user_id BIGINT REFERENCES users(user_id),
    test_id BIGINT REFERENCES tests(test_id),
    authorization_level VARCHAR(20) NOT NULL,           -- Trainee, Competent, Senior
    authorized_by BIGINT REFERENCES users(user_id),
    authorization_date DATE NOT NULL,
    expiry_date DATE,
    evidence_type VARCHAR(50),                          -- TrainingRecord, Assessment, ExternalCert, Experience
    evidence_id BIGINT,                                 -- FK to training_records or competency_assessments
    remarks TEXT,
    status VARCHAR(20) DEFAULT 'Active',                -- Active, Expired, Revoked
    revoked_by BIGINT REFERENCES users(user_id),
    revoked_date TIMESTAMP,
    revocation_reason TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_test_auth_user ON test_authorizations(user_id);
CREATE INDEX idx_test_auth_test ON test_authorizations(test_id);
CREATE INDEX idx_test_auth_status ON test_authorizations(status);
CREATE INDEX idx_test_auth_expiry ON test_authorizations(expiry_date);
CREATE UNIQUE INDEX idx_test_auth_unique ON test_authorizations(profile_id, test_id)
    WHERE status = 'Active';
```

### 4.8 Certifications Tracking Table
```sql
CREATE TABLE personnel_certifications (
    cert_id BIGSERIAL PRIMARY KEY,
    profile_id BIGINT REFERENCES personnel_profiles(profile_id),
    certification_name VARCHAR(300) NOT NULL,
    issuing_authority VARCHAR(300),
    certificate_number VARCHAR(100),
    issue_date DATE NOT NULL,
    expiry_date DATE,
    renewal_requirements TEXT,
    document_path VARCHAR(500),
    alert_days_before INTEGER DEFAULT 30,               -- Alert X days before expiry
    status VARCHAR(20) DEFAULT 'Valid',                 -- Valid, Expiring, Expired, Revoked
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_personnel_certs_profile ON personnel_certifications(profile_id);
CREATE INDEX idx_personnel_certs_expiry ON personnel_certifications(expiry_date);
CREATE INDEX idx_personnel_certs_status ON personnel_certifications(status);
```

---

## 5. User Interface Requirements

### 5.1 Personnel Directory Screen

**Search/Filter Bar:**
- Search by name, employee ID, designation, department
- Filter: Employment Status, Department

**List View Columns:**
- Employee ID
- Name
- Designation
- Department
- Authorized Tests (count)
- Certifications Expiring (count, red if any)
- Actions: View Profile, Edit, Competency Matrix

### 5.2 Personnel Profile Screen

**Header:**
- Photo, name, designation, department, employee ID
- Employment status badge

**Tabs:**
1. **Qualifications**: Education, experience, professional memberships
2. **Training**: Training records, pending training, upcoming sessions
3. **Competency Assessments**: Assessment history with outcomes
4. **Test Authorizations**: Tests authorized, level, expiry
5. **Certifications**: Professional certifications with expiry tracking
6. **Documents**: Uploaded qualification documents

### 5.3 Competency Matrix Screen

**Layout:**
- Row selector: All Personnel / Department / Individual
- Column selector: All Tests / Test Category / Parameter Group
- Grid display with color-coded cells:
  - Green: Competent (Active)
  - Blue: Trainee (Under Supervision)
  - Yellow: Expiring within 30 days
  - Red: Expired
  - Gray: Not Authorized
- Cell tooltip: Authorization date, authorized by, evidence reference
- Actions per cell: Authorize, View Details, Revoke

**Toolbar:**
- Export Matrix (Excel/PDF)
- Filter by: Department, Test Category
- Show: All / Authorized Only / Gaps Only

### 5.4 Training Schedule Screen

**Calendar View:**
- Month/week calendar
- Scheduled sessions shown as events
- Color by training type

**List View:**
- Session date, plan name, trainer, venue, mode, enrolled count, status
- Actions: View, Edit, Cancel, Mark Attendance

### 5.5 Training Session Attendance Screen

**Layout:**
- Session details header (plan, date, trainer)
- Participant list with checkboxes
- Assessment score entry (per participant)
- Pass/Fail auto-calculated from passing score
- Certificate issue toggle
- Bulk save

---

## 6. Business Rules

### BR-PCM-001: Test Assignment Authorization
- Technician can only be assigned a test if they have Active + Competent authorization for that test
- Trainee authorization requires supervisor co-sign on test result
- Expired authorization prevents new assignments (existing in-progress not affected)
- Quality Manager can grant emergency override with documented justification

### BR-PCM-002: Competency Evidence Required
- Test authorization requires at minimum one of: training record (Pass), competency assessment (Competent), or external certification
- Authorization cannot be granted without evidence reference
- System enforces this at data entry

### BR-PCM-003: Certification Expiry
- Certification status auto-updates to Expired when expiry_date < today
- Expired certification revokes any test authorizations linked to it (if configured)
- Alert sent to personnel and quality manager before expiry

### BR-PCM-004: Competency Assessment Validity
- Assessments have a valid_until date
- After valid_until, authorization status becomes Expiring
- Reassessment required before authorization renewal

### BR-PCM-005: Signatory Authorization
- Only users with is_authorized_signatory = TRUE in personnel profile can sign test reports
- Signatory must have Active competency in the relevant test parameter

---

## 7. Workflows

### 7.1 New Staff Competency Onboarding Workflow
```
1. HR / Lab Manager creates personnel profile
2. System assigns default training plans based on role
3. Training sessions scheduled and staff enrolled
4. Staff attends training, attendance recorded
5. Assessment conducted and scored
6. If Pass: Training record marked complete
7. Quality Manager reviews evidence
8. Quality Manager grants test authorization:
   - Selects test(s), authorization level
   - Links evidence
   - Signs off electronically
9. Test authorizations become Active
10. Staff can now be assigned those tests
```

### 7.2 Authorization Expiry and Renewal Workflow
```
1. System monitors test_authorizations.expiry_date daily
2. 30 days before expiry: Alert to personnel + Quality Manager
3. Personnel undergoes refresher training / re-assessment
4. Quality Manager reviews new evidence
5. Existing authorization updated (new expiry set) OR
   Old authorization revoked and new authorization created
6. If expiry date passes without renewal:
   - Status → Expired
   - Personnel removed from authorized user list for that test
   - Pending assignments flagged for reassignment
```

### 7.3 Competency Gap Closure Workflow
```
1. System computes gap: Required tests for role vs. authorized tests
2. Gap report generated per personnel
3. Quality Manager reviews gap report
4. Training plan assigned to close specific gaps
5. Training sessions scheduled and completed
6. Competency assessed and signed off
7. Test authorization granted
8. Gap report refreshed — gap closed
```

---

## 8. Integration Points

### 8.1 Test Management Module
- Retrieve test list for authorization mapping
- Provide authorized user list per test for assignment filtering

### 8.2 Sample Management / Test Assignment Module
- Validate user authorization at test assignment time
- Return authorization level (Competent / Trainee) to trigger supervision workflow
- Prevent assignment if authorization expired

### 8.3 User & Role Management Module
- Read user list and roles for personnel profile linking
- Role-based training plan auto-assignment

### 8.4 Report Generation Module
- Validate authorized signatory status before allowing report sign-off
- Include signatory credentials in report header

### 8.5 Notification Module
- Certification expiry alerts
- Training session reminders
- Competency reassessment due alerts

### 8.6 Document Management Module
- Store qualification documents and competency evidence in DMS
- Link DMS document IDs to qualification and assessment records

### 8.7 Audit Trail Module
- Log all authorization grants, revocations, and assessment records

---

## 9. Reports

### 9.1 Competency Matrix Report
**Purpose**: Full competency status of all personnel vs. all tests
**Filters**: Department, Test Category, Authorization Level, Status
**Format**: Grid / Matrix
**Export**: Excel, PDF

### 9.2 Training Completion Report
**Purpose**: Training attendance and pass/fail status
**Filters**: Date range, Training Type, Department, Personnel
**Columns**: Personnel, Training Plan, Session Date, Attendance, Score, Pass/Fail, Certificate Expiry
**Export**: Excel, PDF

### 9.3 Certification Expiry Report
**Purpose**: Upcoming and expired certifications
**Filters**: Days to expiry, Department, Certification Type
**Columns**: Personnel, Certification, Issuing Authority, Expiry Date, Days Remaining, Status
**Export**: Excel, PDF

### 9.4 Competency Gap Report
**Purpose**: Identify personnel not authorized for tests required by their role
**Filters**: Department, Role, Test Category
**Columns**: Personnel, Role, Required Tests (count), Authorized Tests (count), Gap Tests (list)
**Export**: Excel, PDF

### 9.5 Test Authorization History Report
**Purpose**: Audit trail for test authorization changes
**Filters**: Date range, Personnel, Test, Action
**Columns**: Date, Personnel, Test, Action (Authorized/Revoked/Expired), By, Evidence
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Authorization Errors
- Unauthorized test assignment attempt: Block with message "User [Name] is not authorized for [Test Name]. Please select an authorized technician."
- Expired authorization: "User [Name]'s authorization for [Test Name] expired on [Date]. Reassignment required."

### 10.2 Evidence Validation
- Missing evidence on authorization: "Authorization requires evidence. Please link a training record or competency assessment."
- Expired certificate as evidence: "Certificate [Number] has expired. Cannot use as current authorization evidence."

### 10.3 Duplicate Authorization
- Active authorization already exists for same user + test: "Active authorization already exists. Update existing or revoke before creating new."

---

## 11. Security Requirements

### 11.1 Access Control
- All personnel profiles visible to Quality Manager and Admin
- Individual personnel can view and print their own profile only
- Test authorizations can only be granted/revoked by Quality Manager or Lab Manager
- Training records created by trainer or admin only

### 11.2 Electronic Sign-Off
- Competency sign-off requires authenticated user action (password confirmation)
- Sign-off timestamped and linked to user session
- Sign-off records immutable once created
- Any changes to existing authorizations create new records (not overwrite)

### 11.3 Audit Trail
- All create/update/delete operations on authorization records logged
- Before and after values captured for authorization changes

---

## 12. Performance Requirements

### 12.1 Response Time
- Competency matrix load (full grid): < 3 seconds
- Test authorization check (during assignment): < 200ms
- Personnel profile load: < 1 second
- Training records list: < 2 seconds

### 12.2 Data Volume
- Support 500+ personnel profiles
- Support 1,000+ test authorizations
- Training records: 10,000+ records over system lifetime
- Competency matrix: Up to 500 personnel × 200 tests

---

**End of Document**
