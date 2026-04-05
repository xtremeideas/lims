# Customer Self-Service Portal Module
## Detailed Requirements Document

**Version:** 1.0
**Module:** Customer Self-Service Portal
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
The Customer Self-Service Portal provides laboratory customers (parties) with a web-based interface to submit sample requests, track sample and test progress in real-time, download approved reports and invoices, view outstanding payments, and communicate with the laboratory. It eliminates manual status updates and improves customer experience.

### 1.2 Scope
- Customer registration and authentication
- Online sample submission requests
- Real-time sample and test status tracking
- Report and certificate download
- Invoice viewing and payment history
- Online payment gateway integration
- Communication and feedback
- Customer account management

### 1.3 Key Features
- Separate portal URL from internal LIMS
- Customer-specific login and data isolation
- Real-time tracking without exposing internal data
- Secure report and invoice download
- Service request submission
- Two-way messaging with lab
- Mobile-friendly design

---

## 2. Functional Requirements

### 2.1 Customer Authentication

#### 2.1.1 Customer Login
**FR-CP-001**: Portal shall support customer authentication:
- Login with email and password
- Password reset via email
- Remember Me option
- Captcha for security
- Account lockout after failed attempts
- Session timeout (configurable)

#### 2.1.2 Customer Registration
**FR-CP-002**: Portal shall allow customer self-registration:
- Company name, contact details, email
- GSTIN entry with validation
- Address details
- Registration subject to lab approval (or auto-approve)
- Verification email on registration
- Link to existing party account (if already a customer)

#### 2.1.3 Multi-User Support
**FR-CP-003**: Portal shall support multiple users per company:
- Primary admin user manages other users
- Can add/remove users from same company
- Different permission levels (view-only, can-submit)

### 2.2 Sample Submission Requests

#### 2.2.1 Online Sample Request
**FR-CP-004**: Customer shall submit sample requests online:
- Company details (auto-filled from account)
- Number of samples
- Sample name/description
- Sample type
- Required tests (select from published test catalog)
- Special instructions
- Preferred report delivery date
- Upload supporting documents (if any)

#### 2.2.2 Request Tracking
**FR-CP-005**: Customer shall track their requests:
- Request reference number
- Request status: Submitted, Accepted, Rejected, Converted to Sample
- Lab comments/response
- Estimated dates

#### 2.2.3 Test Catalog (Public)
**FR-CP-006**: Portal shall display published test catalog:
- Active tests available for customers
- Test name, method, parameters
- Indicative turnaround time
- Pricing (if configured for public display)
- NABL accreditation badge (for accredited tests)

### 2.3 Sample Tracking

#### 2.3.1 My Samples
**FR-CP-007**: Customer shall view their samples:
- Sample ID, name, received date
- Current status
- Expected completion date
- Assigned tests and their status
- Progress percentage

#### 2.3.2 Real-Time Status
**FR-CP-008**: Customer shall see real-time test progress:
- Tests assigned
- Tests in progress
- Tests completed (pending approval)
- Results approved
- Report ready

#### 2.3.3 Status Timeline
**FR-CP-009**: Customer shall see status timeline:
- Visual progress bar
- Key milestones: Received → Testing → Results Ready → Report Issued
- Dates for completed milestones
- Estimated dates for pending milestones

### 2.4 Report Download

#### 2.4.1 Report Access
**FR-CP-010**: Customer shall access approved reports:
- Only approved/issued reports accessible
- Download PDF report
- Reports watermarked as "Issued to: [Customer Name]"
- Report validity shown (for accredited tests)

#### 2.4.2 Report History
**FR-CP-011**: Customer shall view report history:
- All reports for their samples
- Filter by date, sample, status
- Re-download any previously issued report
- Report amendment history

### 2.5 Invoice & Payment

#### 2.5.1 Invoice Viewing
**FR-CP-012**: Customer shall view invoices:
- All invoices for their account
- Invoice details (items, amounts, taxes)
- Download invoice PDF
- Payment status

#### 2.5.2 Payment History
**FR-CP-013**: Customer shall view payment history:
- All payments recorded
- Payment receipts (download)
- Outstanding amount
- Credit notes applied

#### 2.5.3 Online Payment (Optional)
**FR-CP-014**: Portal shall support online payment:
- Payment gateway integration (Razorpay, PayU, CCAvenue)
- Pay outstanding invoices online
- Payment confirmation and receipt
- Auto-update payment in LIMS

### 2.6 Communication

#### 2.6.1 Messaging
**FR-CP-015**: Customer shall communicate with lab:
- Send message to lab (linked to sample/invoice)
- View message history
- Receive replies from lab
- Email notification on new message

#### 2.6.2 Feedback
**FR-CP-016**: Customer shall submit feedback:
- Rating (1–5 stars)
- Written feedback
- Feedback per sample/report or general
- Lab notified of new feedback

#### 2.6.3 Service Requests
**FR-CP-017**: Customer shall submit service requests:
- Request types: Retest, Amendment, Complaint, Enquiry
- Description of request
- Linked to sample/report
- Track request status
- Lab responds with resolution

### 2.7 Account Management

#### 2.7.1 Profile Management
**FR-CP-018**: Customer shall manage their profile:
- Update contact information
- Change password
- Update billing address
- Manage notification preferences
- Manage portal users

#### 2.7.2 Dashboard
**FR-CP-019**: Customer portal shall have a dashboard:
- Samples in progress (count + list)
- Reports ready for download (count)
- Outstanding invoices (amount)
- Unread messages
- Recent activity

---

## 3. User Stories

### US-CP-001: Submit Sample Request
**As a** Customer
**I want to** submit a sample testing request online
**So that** I don't need to call or email the lab

**Acceptance Criteria:**
- Request form easy to fill
- Can select required tests from catalog
- Reference number provided immediately
- Lab notified and can accept/reject

### US-CP-002: Track My Sample
**As a** Customer
**I want to** see the status of my sample in real-time
**So that** I know when results will be ready

**Acceptance Criteria:**
- Login shows my samples list
- Status updated in real-time as tests progress
- Expected completion date shown
- Can see which tests are pending vs complete

### US-CP-003: Download Report
**As a** Customer
**I want to** download my test report when it's ready
**So that** I get it immediately without calling

**Acceptance Criteria:**
- Email notification when report is ready
- Login to portal, download PDF immediately
- Can re-download anytime
- NABL accreditation visible on report

### US-CP-004: Pay Invoice Online
**As a** Customer
**I want to** pay my outstanding invoice online
**So that** I don't need to visit or transfer manually

**Acceptance Criteria:**
- See outstanding invoices
- Click Pay → payment gateway
- Payment confirmation received
- Receipt downloadable

---

## 4. Data Model

### 4.1 Portal Users Table
```sql
CREATE TABLE portal_users (
    portal_user_id BIGSERIAL PRIMARY KEY,
    party_id BIGINT REFERENCES parties(party_id),
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(200) NOT NULL,
    phone VARCHAR(20),
    designation VARCHAR(100),
    is_primary_admin BOOLEAN DEFAULT FALSE,
    can_submit_samples BOOLEAN DEFAULT TRUE,
    can_view_invoices BOOLEAN DEFAULT TRUE,
    can_make_payments BOOLEAN DEFAULT FALSE,
    status VARCHAR(20) DEFAULT 'Active',
    email_verified BOOLEAN DEFAULT FALSE,
    verification_token VARCHAR(255),
    last_login_date TIMESTAMP,
    failed_login_attempts INTEGER DEFAULT 0,
    account_locked_until TIMESTAMP,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_portal_users_email ON portal_users(email);
CREATE INDEX idx_portal_users_party ON portal_users(party_id);
```

### 4.2 Portal Sample Requests Table
```sql
CREATE TABLE portal_sample_requests (
    request_id BIGSERIAL PRIMARY KEY,
    request_number VARCHAR(50) UNIQUE NOT NULL,
    portal_user_id BIGINT REFERENCES portal_users(portal_user_id),
    party_id BIGINT REFERENCES parties(party_id),
    sample_name TEXT,
    sample_type VARCHAR(100),
    number_of_samples INTEGER,
    required_tests JSON,                 -- [{test_id, test_name}]
    special_instructions TEXT,
    preferred_completion_date DATE,
    supporting_document_path VARCHAR(500),
    status VARCHAR(20) DEFAULT 'Submitted', -- Submitted, Accepted, Rejected, Converted
    lab_response TEXT,
    converted_sample_id BIGINT REFERENCES samples(sample_id),
    submitted_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    responded_date TIMESTAMP,
    responded_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_portal_requests_party ON portal_sample_requests(party_id);
CREATE INDEX idx_portal_requests_status ON portal_sample_requests(status);
```

### 4.3 Portal Messages Table
```sql
CREATE TABLE portal_messages (
    message_id BIGSERIAL PRIMARY KEY,
    thread_id BIGINT,                    -- group messages in thread
    party_id BIGINT REFERENCES parties(party_id),
    sender_type VARCHAR(10) NOT NULL,    -- customer, lab
    sender_portal_user_id BIGINT REFERENCES portal_users(portal_user_id),
    sender_user_id BIGINT REFERENCES users(user_id),
    message_text TEXT NOT NULL,
    linked_entity_type VARCHAR(20),      -- sample, invoice, report, general
    linked_entity_id BIGINT,
    is_read BOOLEAN DEFAULT FALSE,
    read_at TIMESTAMP,
    attachment_path VARCHAR(500),
    sent_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_portal_messages_party ON portal_messages(party_id);
CREATE INDEX idx_portal_messages_thread ON portal_messages(thread_id);
```

### 4.4 Portal Feedback Table
```sql
CREATE TABLE portal_feedback (
    feedback_id BIGSERIAL PRIMARY KEY,
    party_id BIGINT REFERENCES parties(party_id),
    portal_user_id BIGINT REFERENCES portal_users(portal_user_id),
    rating INTEGER CHECK (rating BETWEEN 1 AND 5),
    feedback_text TEXT,
    feedback_type VARCHAR(50),           -- General, Sample, Report, Service
    linked_entity_type VARCHAR(20),
    linked_entity_id BIGINT,
    is_reviewed BOOLEAN DEFAULT FALSE,
    reviewed_by BIGINT REFERENCES users(user_id),
    lab_response TEXT,
    submitted_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4.5 Online Payments Table
```sql
CREATE TABLE portal_payments (
    portal_payment_id BIGSERIAL PRIMARY KEY,
    party_id BIGINT REFERENCES parties(party_id),
    portal_user_id BIGINT REFERENCES portal_users(portal_user_id),
    invoice_id BIGINT REFERENCES invoices(invoice_id),
    amount DECIMAL(12,2) NOT NULL,
    currency_code VARCHAR(10) DEFAULT 'INR',
    gateway VARCHAR(50),                 -- Razorpay, PayU, CCAvenue
    gateway_order_id VARCHAR(200),
    gateway_payment_id VARCHAR(200),
    gateway_signature VARCHAR(500),
    status VARCHAR(20) DEFAULT 'Initiated', -- Initiated, Success, Failed, Refunded
    payment_date TIMESTAMP,
    failure_reason TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_portal_payments_party ON portal_payments(party_id);
CREATE INDEX idx_portal_payments_invoice ON portal_payments(invoice_id);
```

---

## 5. User Interface Requirements

### 5.1 Portal Design Principles
- Clean, simple design (non-technical customers)
- Mobile-first responsive layout
- Lab branding (logo, colors)
- Simple navigation (5 main sections max)

### 5.2 Customer Dashboard Screen

**Summary Cards:**
- Samples In Progress
- Reports Ready
- Outstanding Amount
- Unread Messages

**Quick Access:**
- Submit New Request
- Download Latest Report
- Pay Outstanding

**Recent Activity Feed:**
- Sample status changes
- New reports available
- Invoice generated
- Message received

### 5.3 Sample Tracking Screen

**Filters:** Date range, Status

**Sample Card:**
- Sample ID, name
- Status badge (color-coded)
- Progress bar
- Tests: 3/5 completed
- Expected date
- Action buttons: View Details, Download Report (if ready)

### 5.4 Report Download Screen

**List of Reports:**
- Sample ID, name
- Report number
- Issue date
- NABL status
- Download button (PDF)

### 5.5 Invoice Screen

**Outstanding Invoice Summary (top)**

**Invoice List:**
- Invoice number, date, amount
- Payment status badge
- Download invoice PDF
- Pay Now button (if online payment enabled)

---

## 6. Business Rules

### BR-CP-001: Data Isolation
- Customer can only see their own samples, reports, and invoices
- No cross-party data visibility
- Portal users tied to specific party account

### BR-CP-002: Report Access Control
- Only approved and issued reports accessible
- Draft and in-progress results never exposed to customer
- Report watermarked with customer name and download date

### BR-CP-003: Online Sample Request
- Lab must accept/reject request before sample is registered
- Accepted request generates notification to lab staff
- Customer cannot directly create a sample in the system

### BR-CP-004: Communication
- All messages logged and visible to lab staff
- Response time target configurable (SLA)
- Overdue responses trigger internal alert

---

## 7. Workflows

### 7.1 Sample Request Workflow
```
1. Customer fills online request form
2. System generates request number
3. Customer receives confirmation email
4. Lab Manager notified of new request
5. Lab Manager reviews and accepts/rejects:
   a. Accepted: Sample registered in LIMS from request, customer notified
   b. Rejected: Customer notified with reason
6. Customer tracks sample from portal
```

### 7.2 Report Availability Workflow
```
1. Lab approves test results
2. Lab generates report
3. System marks report as available in portal
4. Customer receives email notification
5. Customer logs in to portal
6. Downloads report PDF
7. Download logged in audit trail
```

---

## 8. Integration Points

### 8.1 Sample Management Module
- Read sample and test status for customer display
- Convert portal request to sample (via lab action)

### 8.2 Report Generation Module
- Serve approved report PDFs to portal
- Watermark reports with customer information

### 8.3 Billing Module
- Display customer invoices (read-only)
- Link online payments to invoice records

### 8.4 Notification Module
- Send portal notifications via email/SMS
- Report ready, invoice generated, message received

### 8.5 Payment Gateway
- Integrate with Razorpay/PayU for online payments
- Webhook for payment confirmation

---

## 9. Reports

### 9.1 Portal Usage Report
**Purpose**: Track portal adoption and activity
**Filters**: Date range, Party
**Columns**: Party, Active Users, Logins, Requests Submitted, Reports Downloaded, Messages
**Export**: Excel, PDF

### 9.2 Sample Request Report
**Purpose**: Online request tracking
**Filters**: Date range, Status
**Columns**: Request Number, Party, Date, Tests Requested, Status, Converted
**Export**: Excel, PDF

### 9.3 Online Payment Report
**Purpose**: Online payment tracking
**Filters**: Date range, Gateway, Status
**Columns**: Date, Party, Invoice, Amount, Gateway, Status
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Authentication Errors
- Invalid credentials: Generic "Invalid email or password" (no user enumeration)
- Account locked: Show lockout message with duration

### 10.2 Payment Errors
- Gateway failure: Show retry option
- Payment failed: Show reason, allow retry
- Double payment: Detect and prevent

---

## 11. Security Requirements

### 11.1 Portal Security
- Portal hosted on separate subdomain (e.g., portal.lab.com)
- HTTPS mandatory (TLS 1.2+)
- CSRF protection on all forms
- Rate limiting on login and API endpoints
- Session tokens rotated on each login

### 11.2 Data Protection
- Customer can only access their own party's data
- Row-level security enforced at API level
- Report files served via signed temporary URLs (expire in 1 hour)
- No direct file system access

### 11.3 Payment Security
- Payment gateway handles card data (PCI DSS compliant)
- LIMS never stores card information
- Gateway webhook signature verified

---

## 12. Performance Requirements

### 12.1 Response Time
- Dashboard load: < 2 seconds
- Sample list: < 2 seconds
- Report download initiation: < 1 second
- Message send: < 1 second

### 12.2 Scalability
- Support 500+ concurrent portal users
- CDN for static assets
- Report files cached by signed URL

---

**End of Document**
