# Document Management System Module
## Detailed Requirements Document

**Version:** 1.0
**Module:** Document Management System (DMS)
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
The Document Management System (DMS) Module provides centralized storage, versioning, access control, and lifecycle management for all laboratory documents including SOPs, test methods, calibration certificates, NABL certificates, customer agreements, quality manuals, and technical records. It ensures compliance with ISO/IEC 17025:2017 documentation requirements.

### 1.2 Scope
- Document storage and retrieval
- Document versioning and history
- Document approval workflow
- Document access control
- Expiry and review date tracking
- Document linking to lab entities (tests, equipment, samples)
- Full-text search
- Document templates
- Electronic document distribution

### 1.3 Key Features
- Centralized repository for all lab documents
- Version control with complete change history
- Configurable approval workflow
- Expiry alerts and review reminders
- Role-based access control per document category
- Full-text search across document metadata
- Linking documents to tests, equipment, and other entities
- Document templates for SOPs and forms
- Audit trail for all document actions

### 1.4 Regulatory Context
- **ISO/IEC 17025:2017 Clause 8.4**: Control of documented information
  - Documents must be reviewed and approved before use
  - Documents must be identified, formatted, and revision-controlled
  - Obsolete documents must be retained for knowledge purposes
- **ISO 9001:2015 Clause 7.5**: Documented information

---

## 2. Functional Requirements

### 2.1 Document Master

#### 2.1.1 Document Basic Information
**FR-DMS-001**: System shall maintain document master with:
- **Document ID**: Auto-generated unique identifier
- **Document Number**: Unique document number (e.g., SOP-LAB-001)
- **Document Title**: Full descriptive title
- **Document Type**: SOP, Work Instruction, Policy, Form, Certificate, Test Method, Agreement, Quality Manual, Technical Record, Other
- **Category**: Quality, Technical, Administrative, Safety, Regulatory
- **Department**: Owning department
- **Document Owner**: Responsible person
- **Description**: Brief description of document purpose
- **Tags**: Free-form tags for searching
- **Language**: Document language
- **Status**: Draft, Under Review, Approved, Obsolete, Archived
- **Revision Number**: Current revision (e.g., Rev 0, Rev 1, Rev A)
- **Effective Date**: Date from which document is effective
- **Review Date**: Next scheduled review date
- **Expiry Date**: If applicable (for certificates, agreements)

#### 2.1.2 Document File Management
**FR-DMS-002**: System shall manage document files:
- Upload document file (PDF, Word, Excel, Image)
- Generate PDF rendition for non-PDF documents
- Secure file storage with access control
- File integrity verification (checksum)
- Maximum file size per System Configuration

#### 2.1.3 Document Linking
**FR-DMS-003**: System shall link documents to LIMS entities:
- **Test**: Link SOP/method documents to test master
- **Equipment**: Link calibration certificates, maintenance records, manuals
- **NABL Certificate**: Link to NABL compliance module
- **Party**: Link customer agreements, NDAs
- **Reagent**: Link COA, MSDS to reagent inventory
- **General**: No specific entity link (quality manual, policies)

### 2.2 Document Versioning

#### 2.2.1 Version Control
**FR-DMS-004**: System shall version documents:
- Each revision creates a new version record
- Old versions retained and accessible
- Current version clearly marked
- Version comparison (side-by-side or diff view)
- Version rollback (create new version from old)
- Version notes (what changed)

#### 2.2.2 Revision Types
**FR-DMS-005**: System shall support revision types:
- **Major Revision**: Significant content changes (Rev 1 → Rev 2)
- **Minor Revision**: Minor corrections or additions (Rev 1.0 → Rev 1.1)
- **Administrative Revision**: Non-content changes (formatting, typos) — no re-approval required

### 2.3 Document Approval Workflow

#### 2.3.1 Approval Process
**FR-DMS-006**: System shall support document approval workflow:
- **Author**: Creates/uploads document (Draft status)
- **Reviewer**: Reviews document for technical accuracy
- **Approver**: Gives final approval (authorized signatory)
- Multi-level approval supported (configurable per document type)

#### 2.3.2 Workflow States
```
Draft → Under Review → Approved → [Obsolete / Archived]
                    ↓ (rejected)
                  Draft (with comments)
```

#### 2.3.3 Approval Actions
- **Submit for Review**: Author submits draft
- **Approve Review**: Reviewer approves for final approval
- **Reject Review**: Reviewer returns with comments
- **Approve**: Approver gives final approval
- **Reject**: Approver returns with comments
- **Obsolete**: Mark document as no longer in use
- **Archive**: Archive (retain for reference)

### 2.4 Document Search

#### 2.4.1 Metadata Search
**FR-DMS-007**: System shall support search by:
- Document number / title
- Document type / category
- Tags
- Status
- Owner
- Department
- Linked entity (test, equipment, etc.)
- Effective date / review date range

#### 2.4.2 Full-Text Search
**FR-DMS-008**: System shall support full-text search:
- Search across document titles and descriptions
- Search within document content (indexed PDFs)
- Relevance ranking
- Search highlighting

### 2.5 Document Distribution

#### 2.5.1 Distribution Control
**FR-DMS-009**: System shall manage document distribution:
- Distribution list per document
- Notify recipients on new version approval
- Controlled copies tracking
- Uncontrolled copy watermark
- Acknowledgment tracking (user confirms they have read)

#### 2.5.2 Obsolete Document Handling
**FR-DMS-010**: System shall handle obsolete documents:
- Mark as Obsolete when superseded
- Obsolete documents retained but clearly marked
- Cannot be accessed as "current" version
- Printed copies must be surrendered (process note, not system-enforced)

---

## 3. User Stories

### US-DMS-001: Upload New SOP
**As a** Quality Manager
**I want to** upload a new SOP and route it for approval
**So that** technicians have access to the approved procedure

**Acceptance Criteria:**
- SOP uploaded and numbered automatically
- Reviewer and approver notified
- After approval: status = Approved, accessible to relevant users
- Linked to applicable tests

### US-DMS-002: Find Document
**As a** Technician
**I want to** quickly find the SOP for a specific test
**So that** I can follow the correct procedure

**Acceptance Criteria:**
- Search by test name finds linked SOP
- Can also search by document number or keyword
- Only approved documents returned in search
- Can view/download immediately

### US-DMS-003: Review Expiring Documents
**As a** Quality Manager
**I want to** get alerts for documents due for review
**So that** documents remain current and valid

**Acceptance Criteria:**
- Alert sent 30 days before review date
- Dashboard shows documents due for review
- Can initiate revision directly from alert
- Review date updated on new revision approval

---

## 4. Data Model

### 4.1 Documents Table
```sql
CREATE TABLE documents (
    document_id BIGSERIAL PRIMARY KEY,
    document_number VARCHAR(50) UNIQUE NOT NULL,
    document_title VARCHAR(500) NOT NULL,
    document_type VARCHAR(50) NOT NULL,
    category VARCHAR(50),
    department VARCHAR(100),
    owner_user_id BIGINT REFERENCES users(user_id),
    description TEXT,
    tags TEXT[],
    language_code VARCHAR(10) DEFAULT 'en',
    status VARCHAR(20) DEFAULT 'Draft',
    current_version_id BIGINT,          -- FK set after first version created
    effective_date DATE,
    review_date DATE,
    expiry_date DATE,
    linked_entity_type VARCHAR(50),     -- test, equipment, nabl, party, reagent
    linked_entity_id BIGINT,
    access_level VARCHAR(20) DEFAULT 'Internal', -- Public, Internal, Restricted, Confidential
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_documents_number ON documents(document_number);
CREATE INDEX idx_documents_type ON documents(document_type);
CREATE INDEX idx_documents_status ON documents(status);
CREATE INDEX idx_documents_linked ON documents(linked_entity_type, linked_entity_id);
CREATE INDEX idx_documents_review ON documents(review_date);
```

### 4.2 Document Versions Table
```sql
CREATE TABLE document_versions (
    version_id BIGSERIAL PRIMARY KEY,
    document_id BIGINT REFERENCES documents(document_id),
    revision_number VARCHAR(20) NOT NULL,    -- Rev 0, Rev 1, v1.0, etc.
    revision_type VARCHAR(20),               -- Major, Minor, Administrative
    file_path VARCHAR(500) NOT NULL,
    file_name VARCHAR(200),
    file_size BIGINT,
    mime_type VARCHAR(100),
    checksum VARCHAR(64),
    change_summary TEXT,
    status VARCHAR(20) DEFAULT 'Draft',
    reviewed_by BIGINT REFERENCES users(user_id),
    reviewed_date TIMESTAMP,
    approved_by BIGINT REFERENCES users(user_id),
    approved_date TIMESTAMP,
    rejection_reason TEXT,
    is_current BOOLEAN DEFAULT FALSE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_doc_versions_document ON document_versions(document_id);
CREATE INDEX idx_doc_versions_status ON document_versions(status);
CREATE INDEX idx_doc_versions_current ON document_versions(document_id, is_current);
```

### 4.3 Document Distribution Table
```sql
CREATE TABLE document_distribution (
    distribution_id BIGSERIAL PRIMARY KEY,
    document_id BIGINT REFERENCES documents(document_id),
    user_id BIGINT REFERENCES users(user_id),
    role_id BIGINT REFERENCES roles(role_id),     -- role-based distribution
    is_acknowledged BOOLEAN DEFAULT FALSE,
    acknowledged_date TIMESTAMP,
    copy_type VARCHAR(20) DEFAULT 'Controlled',   -- Controlled, Uncontrolled
    distributed_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_doc_distribution_document ON document_distribution(document_id);
CREATE INDEX idx_doc_distribution_user ON document_distribution(user_id);
```

### 4.4 Document Access Permissions Table
```sql
CREATE TABLE document_access (
    access_id BIGSERIAL PRIMARY KEY,
    document_id BIGINT REFERENCES documents(document_id),
    role_id BIGINT REFERENCES roles(role_id),
    can_view BOOLEAN DEFAULT TRUE,
    can_download BOOLEAN DEFAULT TRUE,
    can_edit BOOLEAN DEFAULT FALSE,
    can_approve BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_doc_access_document ON document_access(document_id);
CREATE INDEX idx_doc_access_role ON document_access(role_id);
```

---

## 5. User Interface Requirements

### 5.1 Document Repository Screen

**Search/Filter Bar:**
- Global search (title, number, tags)
- Filters: Type, Category, Status, Department, Owner, Review Due

**List View Columns:**
- Document Number
- Title
- Type
- Revision
- Status (badge)
- Review Date (highlight if overdue)
- Owner
- Actions (View, Download, Edit, New Revision)

**Folder/Category Tree (left sidebar):**
- Browse by Type or Category
- Show document count per folder

### 5.2 Document Detail Screen

**Tabs:**
1. **Details**: All metadata fields
2. **Versions**: Version history with download links
3. **Approvals**: Approval workflow status and history
4. **Distribution**: Who has this document
5. **Linked To**: Linked tests, equipment, etc.
6. **Access**: Who can access this document

**Actions:**
- View/Download Current Version
- Create New Revision
- Submit for Review/Approval
- Approve/Reject (for reviewers/approvers)
- Obsolete / Archive

### 5.3 Document Upload Screen

**Layout:**
- Document type selection
- File upload (drag and drop)
- Metadata form
- Entity linking section
- Distribution list selection
- Submit for approval toggle

---

## 6. Business Rules

### BR-DMS-001: Approval Required
- Documents must be approved before they are effective
- Only approved documents accessible as "current" documents
- Draft and Under Review documents visible only to author/reviewers

### BR-DMS-002: Version Immutability
- Approved document versions cannot be modified
- Any change requires creating a new revision
- All versions retained permanently

### BR-DMS-003: Expiry Enforcement
- Expired documents (expired_date < today) automatically marked as expired
- Expired documents still viewable but prominently flagged
- Test results using expired document reference are flagged

### BR-DMS-004: Review Schedule
- Review date alert sent 30 days before due (configurable)
- Overdue review documents shown in compliance dashboard
- Document owner responsible for initiating review

---

## 7. Workflows

### 7.1 Document Upload and Approval Workflow
```
1. Author uploads document file
2. Fills metadata (type, title, owner, effective date, review date)
3. Links to entities if applicable
4. Sets distribution list
5. Submits for review (Draft → Under Review)
6. Reviewer notified
7. Reviewer reviews document:
   a. If approved: passes to approver
   b. If rejected: returns to author with comments (Under Review → Draft)
8. Approver notified
9. Approver approves:
   - Status → Approved
   - Effective date set
   - Previous version (if any) → Superseded
   - Distribution list notified
10. Approver rejects: returns with comments
11. Audit trail created for all steps
```

### 7.2 New Revision Workflow
```
1. User creates new revision from existing document
2. System copies current version metadata
3. User uploads new file and updates change summary
4. System assigns new revision number (auto-increment)
5. New revision follows same approval workflow
6. On approval of new revision:
   - Old current version marked as Superseded
   - New version becomes current
   - review_date reset for next period
   - Distribution list notified of new revision
```

---

## 8. Integration Points

### 8.1 Test Management Module
- Link SOPs and test method documents to test master
- Show document status in test details
- Warn if linked SOP is expired

### 8.2 Equipment & Calibration Module
- Link calibration certificates to equipment
- Link user manuals and maintenance SOPs
- Equipment screen shows linked documents

### 8.3 Notification Module
- Review due alerts
- Approval request notifications
- Distribution notifications on new version

### 8.4 Audit Trail Module
- All document actions logged in audit trail

---

## 9. Reports

### 9.1 Document Registry Report
**Purpose**: Complete list of all documents
**Filters**: Type, Category, Status, Department
**Columns**: Document Number, Title, Type, Revision, Status, Owner, Review Date
**Export**: Excel, PDF

### 9.2 Documents Due for Review Report
**Purpose**: Upcoming and overdue reviews
**Filters**: Date range, Department, Type
**Columns**: Document, Owner, Review Date, Days Overdue
**Export**: Excel, PDF

### 9.3 Obsolete Documents Report
**Purpose**: Track superseded/obsolete documents
**Filters**: Date range, Type
**Columns**: Document, Last Revision, Obsoleted Date, Reason
**Export**: Excel, PDF

### 9.4 Document Acknowledgment Report
**Purpose**: Track who has acknowledged receipt
**Filters**: Document, Date range
**Columns**: User, Department, Acknowledged Date, Status
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Upload Errors
- File too large: Show size limit, reject upload
- Invalid file type: Show allowed types, reject
- Duplicate document number: Prompt to create new version

### 10.2 Workflow Errors
- Cannot approve own document: Show error
- Cannot approve without review (if 2-level required): Show error

---

## 11. Security Requirements

### 11.1 Access Control
- Document access based on access_level and role permissions
- Confidential documents: Only explicitly authorized roles
- Document files served via authenticated API (no direct file URLs)

### 11.2 File Security
- Files stored outside web-accessible directory
- Served via API with authentication check
- Checksum verification on each download

---

## 12. Performance Requirements

### 12.1 Response Time
- Document search: < 2 seconds
- Document upload: < 5 seconds (for files up to 20MB)
- Document download: < 3 seconds
- Version history: < 1 second

### 12.2 Storage
- Support 100,000+ documents
- Total storage: configurable (local or cloud)
- Search index updated within 30 seconds of upload

---

**End of Document**
