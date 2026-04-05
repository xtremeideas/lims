# Reagent & Chemical Inventory Module
## Detailed Requirements Document

**Version:** 1.0
**Module:** Reagent & Chemical Inventory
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
The Reagent & Chemical Inventory Module manages the complete lifecycle of laboratory reagents and chemicals — from procurement and receipt to consumption and disposal. It ensures reagent traceability, lot tracking, expiry management, and links reagent consumption to individual test results. This is a critical requirement for NABL (ISO/IEC 17025:2017) compliance.

### 1.2 Scope
This module covers:
- Reagent/chemical master data
- Inventory receipt (purchase/procurement)
- Lot/batch tracking
- Stock management (in/out/balance)
- Expiry date tracking and alerts
- Reagent-to-test mapping
- Consumption recording per test
- Certificate of Analysis (COA) management
- MSDS (Material Safety Data Sheet) storage
- Minimum stock alerts and reorder management
- Disposal tracking

### 1.3 Key Features
- Complete reagent master with chemical properties
- Lot/batch-level traceability to test results
- Expiry date management with alerts
- COA and MSDS document storage
- Automatic consumption tracking from test execution
- Minimum stock level alerts
- Reagent preparation (dilution/standard preparation) tracking
- Vendor management for reagents
- Hazardous chemical compliance tracking

### 1.4 Regulatory Context
- **ISO/IEC 17025:2017 Clause 6.4**: Reagents and consumables
- Reagent lot used in testing must be recorded against each test result
- Expired reagents must not be used for testing
- COA verification for reference materials

---

## 2. Functional Requirements

### 2.1 Reagent Master Management

#### 2.1.1 Reagent Basic Information
**FR-RI-001**: System shall maintain reagent master with:

**Identification:**
- **Reagent ID**: Auto-generated unique identifier
- **Reagent Code**: Unique code (e.g., RGT-001)
- **Reagent Name**: Common name
- **IUPAC Name**: Scientific name
- **CAS Number**: Chemical Abstracts Service number
- **Chemical Formula**: Molecular formula
- **Molecular Weight**: Molecular weight (g/mol)
- **Category**: Reagent, Standard, Indicator, Solvent, Buffer, Reference Material, Consumable

**Grade & Specifications:**
- **Grade**: AR (Analytical Reagent), LR (Laboratory Reagent), GR (Guaranteed Reagent), HPLC, Spectroscopic, ACS, etc.
- **Purity**: Minimum purity (%)
- **Assay Range**: Acceptable assay range
- **Specification**: Specification reference (BIS, USP, IP, etc.)
- **Description**: Detailed description

**Physical Properties:**
- **Physical State**: Solid, Liquid, Gas
- **Color**: Typical color
- **Odor**: Typical odor
- **Boiling Point**: If applicable
- **Melting Point**: If applicable

**Safety Information:**
- **Hazard Class**: Flammable, Corrosive, Toxic, Oxidizer, etc.
- **GHS Pictograms**: Globally Harmonized System symbols
- **H-Statements**: Hazard statements
- **P-Statements**: Precautionary statements
- **MSDS File**: Upload Material Safety Data Sheet

**Storage & Handling:**
- **Storage Conditions**: Temperature, light sensitivity, humidity
- **Shelf Life (days)**: Default shelf life
- **Storage Location Type**: Normal, Refrigerator, Freezer, Flammable Cabinet, Acid Cabinet

**Inventory Control:**
- **Unit of Measurement**: g, kg, ml, L, pieces
- **Minimum Stock Level**: Alert threshold
- **Reorder Level**: When to reorder
- **Preferred Vendor**: Default vendor

#### 2.1.2 Reagent-Test Mapping
**FR-RI-002**: System shall map reagents to tests:
- Link reagent(s) to test(s) where they are used
- Specify quantity per test (for consumption calculation)
- Mark as mandatory or optional
- Support multiple reagents per test
- Support same reagent in multiple tests

### 2.2 Inventory Receipt (Stock In)

#### 2.2.1 Receipt Entry
**FR-RI-003**: System shall record reagent receipts:
- **Receipt ID**: Auto-generated
- **Receipt Number**: Unique receipt reference (e.g., REC-001)
- **Receipt Date**: Date of receipt
- **Reagent**: Link to reagent master
- **Vendor**: Supplier name and details
- **Purchase Order Number**: PO reference (optional)
- **Invoice Number**: Vendor invoice reference
- **Batch/Lot Number**: Manufacturer's batch/lot
- **Manufacturing Date**: Date of manufacture
- **Expiry Date**: Expiry/best before date
- **Quantity Received**: Amount received
- **Unit**: Unit of measurement
- **Pack Size**: Individual pack size
- **Number of Packs**: Number of packs received
- **Unit Cost**: Cost per unit
- **Total Cost**: Total cost
- **Storage Location**: Where stored
- **COA File**: Upload Certificate of Analysis
- **Remarks**: Additional notes

#### 2.2.2 COA Verification
**FR-RI-004**: System shall support COA verification:
- Upload COA document (PDF/image)
- Record key COA parameters:
  - Certificate number
  - Assay value
  - Test method used
  - Issuing authority
  - Date of analysis
- Flag if assay is outside specification
- COA verification sign-off by authorized user
- COA verification status: Pending, Verified, Rejected

#### 2.2.3 Quarantine for New Batches
**FR-RI-005**: System shall support quarantine of new receipts:
- New receipt optionally placed in Quarantine status
- Quarantined reagent cannot be issued for testing
- Quarantine released after COA verification
- Quarantine bypass for emergency (with authorization)

### 2.3 Stock Management

#### 2.3.1 Stock Balance
**FR-RI-006**: System shall track stock balance:
- Current quantity on hand (per batch)
- Total available quantity (sum across batches, excluding expired)
- Quantity on quarantine
- Reserved quantity (allocated to pending tests)
- Available quantity = Total - Reserved - Quarantine

#### 2.3.2 Stock Issuance
**FR-RI-007**: System shall record stock issuance:
- Issue to test assignment (automatic via consumption recording)
- Manual issue for preparation or other purposes
- FEFO (First Expired, First Out) issuance strategy
- Issue reference (test assignment ID or reason)
- Issued by (user)
- Batch number issued from

#### 2.3.3 Stock Adjustment
**FR-RI-008**: System shall support stock adjustments:
- Positive adjustment (stock found, correction)
- Negative adjustment (breakage, spillage, loss)
- Adjustment reason (mandatory)
- Authorization required for large adjustments
- Audit trail for all adjustments

#### 2.3.4 Stock Transfer
**FR-RI-009**: System shall support stock transfer:
- Transfer between storage locations
- Transfer from quarantine to available
- Transfer to disposal
- Transfer between lab sections

### 2.4 Expiry Management

#### 2.4.1 Expiry Tracking
**FR-RI-010**: System shall track expiry:
- Track expiry date per batch
- Auto-expire batches on expiry date
- Expired reagents cannot be issued
- Expired reagent count displayed in dashboard

#### 2.4.2 Expiry Alerts
**FR-RI-011**: System shall send expiry alerts:
- **Expiring Soon**: Alert X days before expiry (configurable, e.g., 30, 15, 7 days)
- **Expiring Today**: Alert on expiry date
- **Expired**: Alert for already expired reagents
- Integration with Notification module

#### 2.4.3 Extended Shelf Life
**FR-RI-012**: System shall support shelf life extension:
- Authorized user can extend expiry date
- Extension reason mandatory
- Maximum extension period configurable
- Audit trail for all extensions
- Re-testing may be required before extension (configurable)

### 2.5 Reagent Consumption Tracking

#### 2.5.1 Automatic Consumption
**FR-RI-013**: System shall automatically record reagent consumption:
- When test results are submitted, system checks reagent-test mapping
- Prompt technician to select batch used (if multiple batches available)
- Record quantity consumed (from mapping or manual entry)
- Update stock balance immediately

#### 2.5.2 Manual Consumption
**FR-RI-014**: System shall allow manual consumption recording:
- For preparations, method development, QC
- Reason for consumption
- Test assignment link (if applicable)
- Batch selection
- Quantity consumed

#### 2.5.3 Consumption History
**FR-RI-015**: System shall maintain consumption history:
- Per reagent: all consumption events
- Per test assignment: all reagents consumed
- Per batch: full traceability from receipt to consumption
- Searchable consumption log

### 2.6 Reagent Preparation Tracking

#### 2.6.1 Solution Preparation
**FR-RI-016**: System shall track solution preparation:
- **Preparation ID**: Auto-generated
- **Preparation Code**: Unique code
- **Preparation Name**: Name (e.g., 0.1N H2SO4)
- **Parent Reagent(s)**: Source reagents used
- **Batch Numbers Used**: Source batches
- **Prepared By**: Technician
- **Preparation Date**: Date
- **Expiry Date**: Prepared solution expiry
- **Quantity Prepared**: Volume/weight
- **Preparation Method**: SOP reference
- **Verification**: Verification test results (if applicable)
- **Status**: Active, Expired, Discarded

### 2.7 Disposal Management

#### 2.7.1 Disposal Recording
**FR-RI-017**: System shall track reagent disposal:
- Disposal date
- Reagent and batch
- Quantity disposed
- Disposal method (incineration, chemical neutralization, drain with dilution, etc.)
- Disposal reason (expired, contaminated, excess, etc.)
- Disposed by (user)
- Authorization (for hazardous chemicals)
- Disposal document/certificate (upload)

---

## 3. User Stories

### US-RI-001: Receive New Reagent
**As a** Lab Manager
**I want to** record receipt of a new reagent batch
**So that** it is available for use in testing

**Acceptance Criteria:**
- All batch details recorded
- COA uploaded
- Expiry date set
- Stock balance updated
- Initial status: Available (or Quarantine if configured)

### US-RI-002: Track Reagent in Test
**As a** Technician
**I want to** record which reagent batch I used for a test
**So that** there is complete traceability from sample to reagent lot

**Acceptance Criteria:**
- Prompted to select batch during result entry
- FEFO batch suggested automatically
- Expired batches not available for selection
- Consumption recorded automatically
- Test result linked to batch

### US-RI-003: Get Low Stock Alert
**As a** Lab Manager
**I want to** receive alerts when reagent stock is low
**So that** I can reorder before running out

**Acceptance Criteria:**
- Alert when stock falls below minimum level
- Alert shows current stock vs minimum level
- Reorder suggestion included
- Alert sent via email and in-app

### US-RI-004: Check Expiring Reagents
**As a** Lab Manager
**I want to** see which reagents are expiring soon
**So that** I can plan usage or disposal

**Acceptance Criteria:**
- Dashboard widget showing expiring reagents (next 30 days)
- Separate list for already expired reagents
- Can filter by reagent, location, date
- Export option available

---

## 4. Data Model

### 4.1 Reagent Master Table
```sql
CREATE TABLE reagent_master (
    reagent_id BIGSERIAL PRIMARY KEY,
    reagent_code VARCHAR(50) UNIQUE NOT NULL,
    reagent_name VARCHAR(200) NOT NULL,
    iupac_name VARCHAR(200),
    cas_number VARCHAR(20),
    chemical_formula VARCHAR(100),
    molecular_weight DECIMAL(10,4),
    category VARCHAR(50) NOT NULL,      -- Reagent, Standard, Indicator, Solvent, Buffer, Reference Material, Consumable
    grade VARCHAR(50),                  -- AR, LR, GR, HPLC, etc.
    purity_min DECIMAL(5,2),
    assay_min DECIMAL(5,2),
    assay_max DECIMAL(5,2),
    specification_reference VARCHAR(200),
    description TEXT,
    physical_state VARCHAR(20),
    color VARCHAR(50),
    hazard_class VARCHAR(100),
    storage_conditions TEXT,
    storage_location_type VARCHAR(50),  -- Normal, Refrigerator, Freezer, Flammable, Acid
    shelf_life_days INTEGER,
    unit_of_measurement VARCHAR(20) NOT NULL,
    minimum_stock DECIMAL(10,3),
    reorder_level DECIMAL(10,3),
    msds_file_path VARCHAR(500),
    preferred_vendor_id BIGINT,
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_reagent_code ON reagent_master(reagent_code);
CREATE INDEX idx_reagent_name ON reagent_master(reagent_name);
CREATE INDEX idx_reagent_cas ON reagent_master(cas_number);
CREATE INDEX idx_reagent_category ON reagent_master(category);
```

### 4.2 Reagent Inventory (Stock) Table
```sql
CREATE TABLE reagent_inventory (
    inventory_id BIGSERIAL PRIMARY KEY,
    receipt_number VARCHAR(50) UNIQUE NOT NULL,
    reagent_id BIGINT REFERENCES reagent_master(reagent_id) NOT NULL,
    vendor_name VARCHAR(200),
    vendor_id BIGINT,
    purchase_order_number VARCHAR(100),
    invoice_number VARCHAR(100),
    batch_number VARCHAR(100) NOT NULL,
    lot_number VARCHAR(100),
    manufacturing_date DATE,
    expiry_date DATE,
    quantity_received DECIMAL(10,3) NOT NULL,
    quantity_remaining DECIMAL(10,3) NOT NULL,
    unit VARCHAR(20) NOT NULL,
    pack_size DECIMAL(10,3),
    number_of_packs INTEGER,
    unit_cost DECIMAL(10,2),
    total_cost DECIMAL(12,2),
    storage_location VARCHAR(200),
    coa_file_path VARCHAR(500),
    coa_verified BOOLEAN DEFAULT FALSE,
    coa_verified_by BIGINT REFERENCES users(user_id),
    coa_verified_date TIMESTAMP,
    status VARCHAR(20) DEFAULT 'Available', -- Quarantine, Available, Expired, Exhausted, Disposed
    remarks TEXT,
    received_date DATE NOT NULL,
    received_by BIGINT REFERENCES users(user_id),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_reagent_inv_reagent ON reagent_inventory(reagent_id);
CREATE INDEX idx_reagent_inv_batch ON reagent_inventory(batch_number);
CREATE INDEX idx_reagent_inv_expiry ON reagent_inventory(expiry_date);
CREATE INDEX idx_reagent_inv_status ON reagent_inventory(status);
```

### 4.3 Reagent Transactions Table
```sql
CREATE TABLE reagent_transactions (
    transaction_id BIGSERIAL PRIMARY KEY,
    transaction_type VARCHAR(20) NOT NULL, -- Receipt, Issue, Adjustment, Transfer, Disposal, Preparation
    inventory_id BIGINT REFERENCES reagent_inventory(inventory_id),
    reagent_id BIGINT REFERENCES reagent_master(reagent_id),
    quantity DECIMAL(10,3) NOT NULL,
    unit VARCHAR(20),
    direction VARCHAR(5) NOT NULL,       -- IN, OUT
    balance_after DECIMAL(10,3),
    reference_type VARCHAR(50),          -- test_assignment, preparation, manual, disposal
    reference_id BIGINT,
    adjustment_reason VARCHAR(200),
    performed_by BIGINT REFERENCES users(user_id),
    transaction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    remarks TEXT
);

CREATE INDEX idx_reagent_txn_inventory ON reagent_transactions(inventory_id);
CREATE INDEX idx_reagent_txn_type ON reagent_transactions(transaction_type);
CREATE INDEX idx_reagent_txn_reference ON reagent_transactions(reference_type, reference_id);
CREATE INDEX idx_reagent_txn_date ON reagent_transactions(transaction_date);
```

### 4.4 Reagent-Test Mapping Table
```sql
CREATE TABLE reagent_test_mapping (
    mapping_id BIGSERIAL PRIMARY KEY,
    reagent_id BIGINT REFERENCES reagent_master(reagent_id) NOT NULL,
    test_id BIGINT REFERENCES tests(test_id) NOT NULL,
    quantity_per_test DECIMAL(10,4),
    unit VARCHAR(20),
    is_mandatory BOOLEAN DEFAULT TRUE,
    notes TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    UNIQUE(reagent_id, test_id)
);

CREATE INDEX idx_reagent_test_map_reagent ON reagent_test_mapping(reagent_id);
CREATE INDEX idx_reagent_test_map_test ON reagent_test_mapping(test_id);
```

### 4.5 Test Reagent Usage Table (per test execution)
```sql
CREATE TABLE test_reagent_usage (
    usage_id BIGSERIAL PRIMARY KEY,
    assignment_id BIGINT REFERENCES test_assignments(assignment_id),
    reagent_id BIGINT REFERENCES reagent_master(reagent_id),
    inventory_id BIGINT REFERENCES reagent_inventory(inventory_id),
    batch_number VARCHAR(100),
    quantity_used DECIMAL(10,4),
    unit VARCHAR(20),
    used_by BIGINT REFERENCES users(user_id),
    used_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    remarks TEXT
);

CREATE INDEX idx_test_reagent_usage_assignment ON test_reagent_usage(assignment_id);
CREATE INDEX idx_test_reagent_usage_reagent ON test_reagent_usage(reagent_id);
CREATE INDEX idx_test_reagent_usage_inventory ON test_reagent_usage(inventory_id);
```

### 4.6 Reagent Preparations Table
```sql
CREATE TABLE reagent_preparations (
    preparation_id BIGSERIAL PRIMARY KEY,
    preparation_code VARCHAR(50) UNIQUE NOT NULL,
    preparation_name VARCHAR(200) NOT NULL,
    parent_reagent_id BIGINT REFERENCES reagent_master(reagent_id),
    sop_reference VARCHAR(100),
    quantity_prepared DECIMAL(10,3),
    unit VARCHAR(20),
    concentration VARCHAR(50),
    expiry_date DATE,
    prepared_by BIGINT REFERENCES users(user_id),
    preparation_date DATE NOT NULL,
    storage_location VARCHAR(200),
    status VARCHAR(20) DEFAULT 'Active',
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE preparation_source_materials (
    source_id BIGSERIAL PRIMARY KEY,
    preparation_id BIGINT REFERENCES reagent_preparations(preparation_id),
    inventory_id BIGINT REFERENCES reagent_inventory(inventory_id),
    quantity_used DECIMAL(10,4),
    unit VARCHAR(20)
);
```

### 4.7 Reagent Disposal Table
```sql
CREATE TABLE reagent_disposals (
    disposal_id BIGSERIAL PRIMARY KEY,
    disposal_date DATE NOT NULL,
    inventory_id BIGINT REFERENCES reagent_inventory(inventory_id),
    quantity_disposed DECIMAL(10,3) NOT NULL,
    unit VARCHAR(20),
    disposal_reason VARCHAR(200) NOT NULL,
    disposal_method VARCHAR(100),        -- Incineration, Neutralization, Drain, etc.
    authorized_by BIGINT REFERENCES users(user_id),
    disposed_by BIGINT REFERENCES users(user_id),
    disposal_document_path VARCHAR(500),
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 5. User Interface Requirements

### 5.1 Reagent Master Screen

**Tabs:**
1. **Basic Information**: Code, name, CAS, category, grade
2. **Chemical Properties**: Formula, physical state, hazard class
3. **Storage**: Storage conditions, location type, shelf life
4. **Inventory Control**: Min stock, reorder level, UOM
5. **Documents**: MSDS upload, COA templates
6. **Tests**: Linked tests with quantity per test
7. **Inventory History**: All receipts and transactions

**Actions:**
- Save: Save reagent
- View Stock: View current stock summary
- Receive Stock: Quick receipt entry
- View History: Full transaction history

### 5.2 Reagent Receipt Screen

**Layout:**
- Reagent selection (searchable)
- Vendor details
- Batch/Lot information
- Quantity and cost details
- Storage location
- COA upload section
- COA verification section

**Actions:**
- Save Receipt
- Save & Verify COA
- Place in Quarantine
- Print Receipt Label

### 5.3 Stock Overview Screen

**Dashboard Widgets:**
- Total Reagents
- Low Stock Count (click to list)
- Expiring in 30 days (click to list)
- Already Expired (click to list)
- Quarantine Count

**List View:**
- Reagent Code, Name, Category
- Total Stock, Unit
- Expiring Soon (badge)
- Low Stock (badge)
- Status
- Actions (View, Receive, Issue)

**Filters:**
- Category
- Storage Location
- Status (Active, Low Stock, Expiring, Expired)
- Search by name/code/CAS

### 5.4 Reagent Consumption Entry (in Result Entry screen)

**Pop-up/Inline Section:**
- Auto-shows required reagents for the test
- For each reagent:
  - Reagent name (read-only)
  - Batch selector (dropdown, shows batch + expiry, FEFO order)
  - Quantity used (pre-filled from mapping, editable)
- Save automatically on result submit

### 5.5 Expiry Management Screen

**Tabs:**
1. **Expiring Soon**: Configurable date range filter
2. **Expired**: All expired batches
3. **Extended**: Batches with extended expiry

**Actions per batch:**
- Extend Expiry (authorized users)
- Mark for Disposal
- View COA

---

## 6. Business Rules

### BR-RI-001: Expired Reagent Restriction
- Expired reagents cannot be selected for test execution
- Expired status auto-assigned when expiry date passes (scheduled job)
- If reagent expires mid-test: warn technician, require supervisor approval

### BR-RI-002: FEFO Stock Issuance
- First Expired, First Out (FEFO) is default issuance strategy
- Batch with earliest expiry date suggested first
- Technician can override with justification

### BR-RI-003: Minimum Stock Alert
- Alert triggered when quantity_remaining falls below minimum_stock
- Alert sent daily while stock remains below minimum
- Reorder suggestion included in alert

### BR-RI-004: COA Requirement
- Reference Materials must have COA verified before use
- COA verification by authorized user only
- Test results using unverified COA flagged with warning

### BR-RI-005: Lot Traceability
- Every test result must reference the reagent batch used
- Traceability: Test Result → Test Assignment → Reagent Usage → Batch → Receipt → Vendor

### BR-RI-006: Disposal Authorization
- Disposal of hazardous chemicals requires Lab Manager approval
- Disposal record cannot be deleted
- Disposal certificate must be filed

---

## 7. Workflows

### 7.1 Reagent Receipt Workflow
```
1. Lab Manager clicks "New Receipt"
2. Selects reagent from master
3. Enters batch, vendor, dates, quantity, cost
4. Uploads COA document
5. Selects storage location
6. System validates:
   - Expiry date is in future
   - Batch number not duplicate for same reagent
7. System saves receipt
8. System creates inventory record (status: Quarantine or Available)
9. System updates stock balance
10. If status = Available: Notify relevant users
11. If stock was below minimum: Remove low-stock alert
12. Create audit record
```

### 7.2 Test Reagent Consumption Workflow
```
1. Technician submits test results
2. System checks reagent-test mapping for this test
3. For each mapped reagent:
   a. System identifies available batches (FEFO order)
   b. Technician selects batch (or confirms suggested batch)
   c. Technician confirms quantity (or enters actual used)
4. System validates:
   - Selected batch is not expired
   - Sufficient quantity available
5. System records consumption:
   - Creates test_reagent_usage record
   - Creates reagent_transaction (OUT)
   - Reduces inventory quantity_remaining
6. If stock falls below minimum: Trigger low-stock notification
7. Create audit records
```

### 7.3 Expiry Check Workflow (Scheduled Daily)
```
1. System runs scheduled job at midnight
2. Query all batches with expiry_date = today
3. Update status to 'Expired'
4. Trigger expiry notification to Lab Manager
5. Query batches expiring in 7, 15, 30 days
6. Send expiry-soon alerts (deduplication — once per threshold)
7. Log batch count in system log
```

---

## 8. Integration Points

### 8.1 Test Management Module
- Reagent-test mapping drives consumption prompts during result entry
- Reagent batch linked to test result for traceability
- Expired reagent warning during test assignment

### 8.2 Notification Module
- Low stock alerts
- Expiry alerts
- COA verification reminders

### 8.3 Audit Trail Module
- All stock movements, adjustments, and disposals logged

### 8.4 Equipment & Calibration Module
- Reference materials have calibration requirements (shared with equipment)

### 8.5 Procurement/Vendor Module (Future)
- Raise purchase requests for low-stock reagents
- Track vendor performance

---

## 9. Reports

### 9.1 Reagent Stock Report
**Purpose**: Current stock levels
**Filters**: Category, Storage Location, Status
**Columns**: Reagent Code, Name, Grade, Stock, Unit, Min Stock, Batches, Nearest Expiry
**Export**: Excel, PDF

### 9.2 Reagent Expiry Report
**Purpose**: Expiry status
**Filters**: Date range, Category
**Columns**: Reagent, Batch, Expiry Date, Quantity, Status
**Export**: Excel, PDF

### 9.3 Reagent Consumption Report
**Purpose**: Consumption analysis
**Filters**: Date range, Reagent, Test
**Columns**: Date, Reagent, Batch, Test, Assignment, Quantity Used, Used By
**Export**: Excel, PDF

### 9.4 Reagent Traceability Report
**Purpose**: Full traceability for a batch
**Filters**: Reagent, Batch Number
**Columns**: Receipt → All Tests where batch used → Results
**Export**: Excel, PDF

### 9.5 Reagent Cost Report
**Purpose**: Reagent cost analysis
**Filters**: Date range, Category, Vendor
**Columns**: Reagent, Received Qty, Cost, Consumption, Cost per Test
**Export**: Excel, PDF

### 9.6 Low Stock & Reorder Report
**Purpose**: Procurement planning
**Filters**: Category, Storage Location
**Columns**: Reagent, Current Stock, Min Level, Reorder Level, Preferred Vendor
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Stock Validation
- Negative stock not allowed: Prevent issue if quantity exceeds available
- Expired batch selection: Block with error message
- Missing batch selection during result entry: Warn but allow override with reason

### 10.2 Receipt Errors
- Duplicate batch number: Warning (same vendor + reagent + batch)
- Expiry date in past: Block receipt of already-expired material
- COA not uploaded for reference material: Warning, flag status

---

## 11. Security Requirements

### 11.1 Access Control
- Reagent Master: Lab Manager (create/edit), Technician (view)
- Stock Receipt: Lab Manager, Store Keeper
- Consumption Recording: Technician (during result entry)
- Disposal: Lab Manager (entry), Quality Manager (authorization)
- Reports: All authorized users

### 11.2 Data Integrity
- Stock adjustments require reason and are fully audited
- Disposal records cannot be deleted
- COA documents stored securely with version tracking

---

## 12. Performance Requirements

### 12.1 Response Time
- Stock balance lookup: < 1 second
- Batch selection dropdown: < 1 second
- Receipt save: < 2 seconds
- Stock report generation: < 5 seconds

### 12.2 Scalability
- Support 1,000+ reagent masters
- Support 10,000+ inventory batches
- Support 100,000+ transaction records
- Efficient batch lookup with proper indexing

---

**End of Document**
