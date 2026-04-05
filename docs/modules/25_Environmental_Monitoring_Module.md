# Environmental Monitoring Module
## Detailed Requirements Document

**Version:** 1.0
**Module:** Environmental Monitoring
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
The Environmental Monitoring Module tracks and records laboratory environmental conditions — including temperature, humidity, pressure, CO₂ levels, and particle counts — for all controlled laboratory areas and storage facilities. It ensures that testing and storage environments remain within specified limits, provides real-time alerts on excursions, and maintains compliant records for NABL accreditation and ISO/IEC 17025:2017 audit purposes.

### 1.2 Scope
- Laboratory area and location master
- Environmental parameter configuration per area
- Manual environmental condition recording
- Automated sensor/instrument data integration (IoT)
- Acceptable limit (specification) management
- Excursion detection and alerting
- Corrective action recording for excursions
- Environmental condition trend charts
- Linkage of environmental records to test assignments and samples
- Audit-ready environmental logs

### 1.3 Key Features
- Multi-area monitoring (labs, cold rooms, incubators, storage)
- Manual and automated (sensor) data entry
- Configurable acceptable limits per area and time period
- Instant excursion alerts via notification module
- Excursion log with corrective action tracking
- Trend charts (temperature/humidity over time)
- Daily, weekly, and monthly environmental summary reports
- Integration with test results (flag results if environment was out of spec)
- Storage condition monitoring for reagent and sample storage

### 1.4 Regulatory Context
- **ISO/IEC 17025:2017 Clause 6.3**: Facilities and environmental conditions
  - Environmental conditions that affect test results must be monitored and controlled
  - Activities must be stopped when conditions are compromised
  - Records of environmental conditions must be maintained
- **ISO 9001:2015 Clause 7.1.4**: Environment for the operation of processes
- **WHO Good Laboratory Practice (GLP)**: Environmental monitoring records

---

## 2. Functional Requirements

### 2.1 Location Master

#### 2.1.1 Monitoring Locations
**FR-EM-001**: System shall maintain monitoring location master:
- **Location Code**: Unique identifier (e.g., LAB-01, CR-01)
- **Location Name**: Descriptive name (e.g., Chemistry Lab, Cold Room 1)
- **Location Type**: Laboratory, Cold Room, Incubator, Storage Area, Clean Room, Office
- **Building / Floor**: Physical location details
- **Responsible Person**: Who is responsible for monitoring this area
- **Monitoring Frequency**: How often conditions must be recorded (e.g., twice daily)
- **Is Active**: Whether monitoring is currently active
- **Sensor Enabled**: Whether automated sensor integration is configured

#### 2.1.2 Environmental Parameters per Location
**FR-EM-002**: System shall configure monitored parameters per location:
- **Parameter Name**: Temperature, Relative Humidity, Barometric Pressure, CO₂, Particle Count, etc.
- **Unit of Measure**: °C, °F, %, hPa, ppm, counts/m³
- **Minimum Acceptable Value**: Lower spec limit
- **Maximum Acceptable Value**: Upper spec limit
- **Warning Threshold (Low)**: Warn before minimum breach
- **Warning Threshold (High)**: Warn before maximum breach
- **Critical Alert Threshold (Low/High)**: For immediate critical notification
- **Is Mandatory**: Whether this parameter must be recorded each session

### 2.2 Environmental Condition Recording

#### 2.2.1 Manual Recording
**FR-EM-003**: System shall support manual environmental condition entry:
- Select monitoring location
- Recording date and time
- Recorded by (logged-in user)
- Parameter values (one field per configured parameter)
- Instrument used (e.g., thermohygrometer, barometer)
- General observations / remarks
- Batch entry: Record all parameters for a location in one session

#### 2.2.2 Automated Sensor Integration
**FR-EM-004**: System shall receive data from IoT sensors/instruments:
- Accept data via REST API push (sensor → LIMS)
- Accept data via periodic pull (LIMS polls instrument API)
- Support common protocols: HTTP/HTTPS JSON, Modbus TCP (via adapter)
- Map sensor ID to location and parameter in system
- Auto-create environmental records from incoming sensor data
- Sensor data timestamped at source (not server receipt time)
- Flag records as "Manual" vs. "Automated"

#### 2.2.3 Recording Sessions
**FR-EM-005**: System shall track recording sessions:
- Each manual recording event = one session (one location, one timestamp)
- Session tracks: all parameters recorded, who recorded, when
- Missed sessions tracked and flagged (if expected frequency not met)
- Overdue recording alert when monitoring session is missed

### 2.3 Excursion Management

#### 2.3.1 Excursion Detection
**FR-EM-006**: System shall auto-detect excursions:
- On each parameter value saved (manual or automated), compare to limits
- If value < min limit OR value > max limit → create excursion record
- If value in warning range → create warning record
- If value in critical range → create critical excursion record
- Multiple simultaneous parameter excursions = one excursion event (grouped)

#### 2.3.2 Excursion Records
**FR-EM-007**: System shall record excursion events:
- Location and parameter(s) affected
- Excursion start time (when value went out of spec)
- Excursion end time (when value returned to spec)
- Maximum deviation from limit
- Severity: Warning, Minor, Major, Critical
- Excursion duration (auto-calculated)
- Alert notifications sent (log of who was notified)

#### 2.3.3 Corrective Actions for Excursions
**FR-EM-008**: System shall record corrective actions:
- Linked to excursion record
- Immediate action taken (e.g., repaired HVAC, moved samples)
- Root cause identified
- Corrective measure applied
- Recorded by and date
- Resolution confirmed by (supervisor sign-off)
- Impact assessment: Were any samples/tests affected?
- Affected samples list (manual selection from active samples in that area)
- Status: Open, In Progress, Resolved

#### 2.3.4 Excursion Impact on Tests
**FR-EM-009**: System shall flag tests affected by environmental excursions:
- Link active test assignments in excursion location to excursion record
- Flag affected test results with "Environmental Excursion" warning
- Quality Manager notified of flagged test results
- Reviewer must assess impact before approving flagged result

### 2.4 Monitoring Schedule

#### 2.4.1 Monitoring Calendar
**FR-EM-010**: System shall manage monitoring schedules:
- Expected recording times per location (e.g., 9:00 AM and 4:00 PM)
- Alert if recording missed beyond configured grace period (e.g., 30 minutes)
- Visual calendar showing recorded vs. missed sessions
- Responsible person receives reminder at scheduled time

#### 2.4.2 Missed Recording Tracking
**FR-EM-011**: System shall track and report missed recordings:
- Missed session = no recording within window + grace period
- Missed sessions logged automatically
- Count of missed sessions per location per period
- Persistent alert until session recorded or officially excused

---

## 3. User Stories

### US-EM-001: Record Daily Lab Temperature
**As a** Technician
**I want to** record the lab temperature and humidity at the start of my shift
**So that** I comply with monitoring requirements

**Acceptance Criteria:**
- Quick entry form for selected location
- All required parameters shown
- Value out of range triggers immediate visible warning
- Record saves within 2 seconds
- Daily schedule shows entry as completed

### US-EM-002: Respond to Excursion Alert
**As a** Quality Manager
**I want to** be notified immediately when a cold room temperature exceeds the limit
**So that** I can take action before sample integrity is compromised

**Acceptance Criteria:**
- Alert sent via SMS/email/in-app within 1 minute of detection
- Alert includes: location, parameter, current value, limit, duration
- Can acknowledge alert and record corrective action from alert link
- Affected samples automatically identified and flagged

### US-EM-003: View Environmental Trend
**As a** Lab Manager
**I want to** see temperature trends for the last 30 days for each lab area
**So that** I can identify equipment performance issues

**Acceptance Criteria:**
- Line chart showing parameter values over time
- Limit lines shown on chart (min/max)
- Excursion periods highlighted in red
- Can export chart as image or data as Excel

### US-EM-004: Generate Monthly Environmental Report
**As a** Quality Manager
**I want to** generate a monthly environmental monitoring summary
**So that** I can include it in my internal quality review

**Acceptance Criteria:**
- Report covers all active monitoring locations
- Shows min, max, average per parameter per location
- Lists all excursions with resolution status
- Shows missed monitoring sessions count
- Exportable as PDF

---

## 4. Data Model

### 4.1 Monitoring Locations Table
```sql
CREATE TABLE monitoring_locations (
    location_id BIGSERIAL PRIMARY KEY,
    location_code VARCHAR(20) UNIQUE NOT NULL,
    location_name VARCHAR(200) NOT NULL,
    location_type VARCHAR(50) NOT NULL,        -- Laboratory, ColdRoom, Incubator, Storage, CleanRoom, Office
    building VARCHAR(100),
    floor_level VARCHAR(50),
    responsible_user_id BIGINT REFERENCES users(user_id),
    monitoring_frequency VARCHAR(50),          -- Once Daily, Twice Daily, Continuous, Hourly
    expected_times JSON,                       -- ["09:00", "16:00"]
    grace_period_minutes INTEGER DEFAULT 30,   -- Grace period before session is "missed"
    sensor_enabled BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_monitoring_locations_code ON monitoring_locations(location_code);
```

### 4.2 Environmental Parameters Table
```sql
CREATE TABLE env_parameters (
    param_id BIGSERIAL PRIMARY KEY,
    location_id BIGINT REFERENCES monitoring_locations(location_id),
    parameter_name VARCHAR(100) NOT NULL,      -- Temperature, Humidity, Pressure, CO2, ParticleCount
    unit_of_measure VARCHAR(20) NOT NULL,      -- °C, %, hPa, ppm
    min_limit DECIMAL(12,4),
    max_limit DECIMAL(12,4),
    warning_low DECIMAL(12,4),
    warning_high DECIMAL(12,4),
    critical_low DECIMAL(12,4),
    critical_high DECIMAL(12,4),
    is_mandatory BOOLEAN DEFAULT TRUE,
    display_order INTEGER DEFAULT 1,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_env_params_location ON env_parameters(location_id);
```

### 4.3 Environmental Sensors Table
```sql
CREATE TABLE env_sensors (
    sensor_id BIGSERIAL PRIMARY KEY,
    sensor_code VARCHAR(50) UNIQUE NOT NULL,   -- Device/sensor identifier from manufacturer
    sensor_name VARCHAR(200),
    location_id BIGINT REFERENCES monitoring_locations(location_id),
    param_id BIGINT REFERENCES env_parameters(param_id),
    manufacturer VARCHAR(100),
    model VARCHAR(100),
    calibration_due_date DATE,
    integration_type VARCHAR(20) DEFAULT 'Push', -- Push, Pull
    api_endpoint VARCHAR(500),
    api_key_encrypted TEXT,
    poll_interval_seconds INTEGER DEFAULT 300,  -- For Pull type
    last_data_received TIMESTAMP,
    status VARCHAR(20) DEFAULT 'Active',        -- Active, Inactive, Error
    is_active BOOLEAN DEFAULT TRUE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_env_sensors_location ON env_sensors(location_id);
```

### 4.4 Environmental Records Table
```sql
CREATE TABLE env_records (
    record_id BIGSERIAL PRIMARY KEY,
    location_id BIGINT REFERENCES monitoring_locations(location_id),
    session_id BIGINT,                          -- Groups records from same recording session
    param_id BIGINT REFERENCES env_parameters(param_id),
    recorded_value DECIMAL(12,4) NOT NULL,
    unit_of_measure VARCHAR(20),
    recorded_at TIMESTAMP NOT NULL,             -- Actual measurement time
    entry_type VARCHAR(10) DEFAULT 'Manual',    -- Manual, Automated
    sensor_id BIGINT REFERENCES env_sensors(sensor_id),
    instrument_description VARCHAR(200),        -- For manual: instrument used
    recorded_by BIGINT REFERENCES users(user_id),
    is_within_limits BOOLEAN,                   -- Auto-computed on insert
    deviation_from_limit DECIMAL(12,4),         -- Positive = above max, Negative = below min
    excursion_id BIGINT,                        -- FK to env_excursions (set if excursion)
    remarks TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_env_records_location ON env_records(location_id);
CREATE INDEX idx_env_records_time ON env_records(recorded_at);
CREATE INDEX idx_env_records_session ON env_records(session_id);
CREATE INDEX idx_env_records_param ON env_records(param_id);
CREATE INDEX idx_env_records_excursion ON env_records(excursion_id);
```

### 4.5 Environmental Excursions Table
```sql
CREATE TABLE env_excursions (
    excursion_id BIGSERIAL PRIMARY KEY,
    location_id BIGINT REFERENCES monitoring_locations(location_id),
    excursion_start TIMESTAMP NOT NULL,
    excursion_end TIMESTAMP,                    -- NULL if ongoing
    duration_minutes INTEGER,                   -- Auto-computed when closed
    parameters_affected JSON,                   -- [{param_id, param_name, min_value, max_value, limit_min, limit_max}]
    severity VARCHAR(20) NOT NULL,              -- Warning, Minor, Major, Critical
    status VARCHAR(20) DEFAULT 'Open',          -- Open, InProgress, Resolved
    notifications_sent JSON,                    -- Log of who was alerted
    affected_sample_ids BIGINT[],               -- Samples in this location during excursion
    affected_test_ids BIGINT[],                 -- Test assignments affected
    impact_assessed BOOLEAN DEFAULT FALSE,
    impact_description TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_env_excursions_location ON env_excursions(location_id);
CREATE INDEX idx_env_excursions_start ON env_excursions(excursion_start);
CREATE INDEX idx_env_excursions_status ON env_excursions(status);
```

### 4.6 Excursion Corrective Actions Table
```sql
CREATE TABLE excursion_corrective_actions (
    action_id BIGSERIAL PRIMARY KEY,
    excursion_id BIGINT REFERENCES env_excursions(excursion_id),
    immediate_action TEXT,
    root_cause TEXT,
    corrective_measure TEXT,
    preventive_measure TEXT,
    action_taken_by BIGINT REFERENCES users(user_id),
    action_taken_date TIMESTAMP,
    resolved_by BIGINT REFERENCES users(user_id),
    resolved_date TIMESTAMP,
    resolution_remarks TEXT,
    status VARCHAR(20) DEFAULT 'Open',          -- Open, InProgress, Resolved
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_excursion_ca_excursion ON excursion_corrective_actions(excursion_id);
```

### 4.7 Monitoring Sessions Log Table
```sql
CREATE TABLE monitoring_sessions (
    session_id BIGSERIAL PRIMARY KEY,
    location_id BIGINT REFERENCES monitoring_locations(location_id),
    expected_time TIMESTAMP,                    -- The scheduled time for this session
    actual_time TIMESTAMP,                      -- When it was actually recorded
    status VARCHAR(20) DEFAULT 'Pending',       -- Pending, Recorded, Missed, Excused
    recorded_by BIGINT REFERENCES users(user_id),
    excuse_reason TEXT,
    excused_by BIGINT REFERENCES users(user_id),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_monitoring_sessions_location ON monitoring_sessions(location_id);
CREATE INDEX idx_monitoring_sessions_expected ON monitoring_sessions(expected_time);
CREATE INDEX idx_monitoring_sessions_status ON monitoring_sessions(status);
```

---

## 5. User Interface Requirements

### 5.1 Environmental Monitoring Dashboard

**Summary Cards (top row):**
- Locations Monitored (active count)
- Open Excursions (red if > 0)
- Missed Sessions Today
- Sensors Online / Offline

**Location Grid:**
- Card per active location
- Current values for each parameter (live/latest)
- Color-coded: Green (within limits), Yellow (warning), Red (excursion)
- Last recorded time
- Quick record button

**Excursion Alert Panel (if open excursions):**
- List of open excursions with location, parameter, duration, severity
- Click to view details and record corrective action

### 5.2 Record Environmental Conditions Screen

**Layout:**
- Location selector (dropdown)
- Recording date/time (auto-filled, editable)
- Instrument used (optional free text)
- Parameter entry table:
  - Parameter name
  - Unit
  - Value entry (numeric input)
  - Min/Max limits shown as reference
  - Real-time color feedback (green/yellow/red as user types)
- Remarks / observations (text area)
- Submit button

**Post-Submit:**
- If all within limits: Success confirmation
- If any excursion detected: Excursion dialog shown immediately with severity and required action prompt

### 5.3 Trend Chart Screen

**Controls:**
- Location selector
- Parameter multi-select
- Date range picker
- Aggregate: Raw / Hourly Average / Daily Average

**Chart:**
- Line chart with parameter values over time
- Horizontal reference lines for min limit, max limit, warning high, warning low
- Excursion periods shaded in red
- Hover tooltip: date/time, value, limit info
- Export: PNG image, Excel data

### 5.4 Excursion Management Screen

**Filter Bar:**
- Date range, Location, Severity, Status

**List View Columns:**
- Excursion ID
- Location
- Parameters Affected
- Start Date/Time
- Duration
- Severity badge
- Status badge
- Affected Samples (count)
- Actions: View, Record Corrective Action

**Excursion Detail Screen:**
- Excursion summary (location, parameters, values, limits)
- Timeline of values during excursion (mini chart)
- Affected samples and tests list
- Corrective action form / existing corrective actions
- Resolution sign-off

### 5.5 Location Configuration Screen

**Location List:**
- All monitoring locations with active status
- Add / Edit / Deactivate buttons

**Location Edit Screen:**
- Basic details tab: Name, type, building, responsible person, frequency
- Parameters tab: Grid of parameters with limit configuration
- Sensors tab: Linked sensors with status
- Schedule tab: Expected recording times

---

## 6. Business Rules

### BR-EM-001: Excursion Alert Timeliness
- Warning excursion: Alert within 5 minutes to responsible person
- Major excursion: Immediate alert to responsible person + Quality Manager
- Critical excursion: Immediate alert to responsible person + Quality Manager + Lab Manager (SMS + In-App)

### BR-EM-002: Test Result Flagging
- Any test result recorded during a Major/Critical excursion in the same location is automatically flagged
- Flagged results require impact assessment comment from Quality Manager before approval
- Minor and Warning excursions: Flag is advisory only, does not block approval

### BR-EM-003: Missed Recording
- If expected recording window passes (expected time + grace period) without entry, session is "Missed"
- Missed session triggers alert to responsible person
- Missed sessions cannot be back-filled beyond configurable cut-off (default: 24 hours)
- Back-fills beyond cut-off require Quality Manager approval and reason

### BR-EM-004: Sensor Data Validation
- Sensor records with values outside sensor operating range rejected and flagged as invalid
- Sensor offline for > configurable threshold triggers "Sensor Offline" alert
- Sensor calibration due date tracked — overdue sensor data flagged

### BR-EM-005: Excursion Resolution
- Open excursions must be resolved before end of day (configurable)
- Unresolved excursions escalate to Lab Manager
- Corrective action records required for all Major and Critical excursions

---

## 7. Workflows

### 7.1 Manual Recording Workflow
```
1. Technician selects location and opens recording form
2. Enters parameter values (temperature, humidity, etc.)
3. System validates each value against configured limits in real-time
4. Technician submits form
5. System creates env_records entries
6. System checks each value:
   a. Within limits: Record saved, session marked Recorded
   b. Warning range: Save, warning indicator, advisory alert
   c. Excursion (out of limit): Save, create env_excursion record
      - Set severity based on deviation and parameter criticality
      - Send notifications per BR-EM-001
      - Identify and flag affected tests (BR-EM-002)
      - Prompt technician for immediate corrective action
7. Session marked Recorded in monitoring_sessions
```

### 7.2 Automated Sensor Data Workflow
```
1. Sensor pushes data to LIMS API (or LIMS polls sensor API)
2. System identifies sensor → location + parameter mapping
3. Data timestamped at sensor source time
4. Value recorded in env_records as "Automated"
5. Same excursion detection logic applied as manual recording
6. Excursion records and alerts created if out of spec
7. Consecutive out-of-spec readings extend excursion duration
8. When value returns to within limits: excursion_end timestamp set
```

### 7.3 Excursion Resolution Workflow
```
1. Quality Manager receives excursion alert
2. Investigates cause (HVAC failure, door left open, power issue, etc.)
3. Takes immediate corrective action (repair, move samples, restart equipment)
4. Records corrective action in system
5. System links affected samples and test assignments
6. Impact assessment recorded
7. For Major/Critical: Determine if retesting required
8. Resolution confirmed and excursion closed
9. CAPA initiated if recurring issue (manual link to CAPA module)
```

---

## 8. Integration Points

### 8.1 Notification Module
- Excursion alerts (email, SMS, in-app) per severity routing rules
- Missed recording session alerts
- Sensor offline alerts
- Certification/calibration due alerts for sensors

### 8.2 Sample Management Module
- Read active sample locations to determine samples in excursion area
- Flag sample records linked to active excursion

### 8.3 Test Management / Test Assignment Module
- Flag in-progress test assignments in excursion location
- Block result approval for flagged tests without impact assessment

### 8.4 Equipment & Calibration Module
- Track calibration dates for environmental monitoring instruments and sensors
- Flag environmental readings from out-of-calibration instruments

### 8.5 CAPA Module
- Create CAPA from recurring or critical excursions
- Link excursion records to CAPA

### 8.6 Audit Trail Module
- Log all environmental record creation, excursion creation, corrective actions

---

## 9. Reports

### 9.1 Daily Environmental Monitoring Report
**Purpose**: Summary of all location readings for a single day
**Filters**: Date, Location
**Columns**: Location, Parameter, Min Recorded, Max Recorded, Average, Excursions, Missed Sessions
**Export**: Excel, PDF

### 9.2 Monthly Environmental Summary Report
**Purpose**: Monthly compliance summary for all locations
**Filters**: Month, Year, Location
**Columns**: Location, Parameter, Min, Max, Average, % Within Limits, Excursion Count, Missed Sessions
**Format**: Table + Trend charts
**Export**: PDF (audit-ready)

### 9.3 Excursion Log Report
**Purpose**: List of all environmental excursions with resolution details
**Filters**: Date range, Location, Severity, Status
**Columns**: Excursion ID, Location, Parameters, Start, End, Duration, Severity, Corrective Action, Resolved By
**Export**: Excel, PDF

### 9.4 Missed Recording Report
**Purpose**: Track monitoring compliance
**Filters**: Date range, Location, Responsible Person
**Columns**: Location, Date, Expected Time, Status (Missed/Excused), Excuse Reason
**Export**: Excel, PDF

### 9.5 Environmental Trend Report
**Purpose**: Data trend analysis for a location/parameter
**Filters**: Location, Parameter, Date range
**Output**: Line chart + tabular data
**Export**: Excel (data), PNG (chart)

---

## 10. Error Handling

### 10.1 Invalid Sensor Data
- Value outside sensor operating range: Reject and mark record as Invalid
- Sensor communication timeout: Log error, trigger Sensor Offline alert
- Duplicate timestamp from sensor: Reject with duplicate detection

### 10.2 Backdated Recording
- Backdated entries beyond configurable cut-off (default 24 hours): Require justification
- Backdated entries highlighted in reports as "Backdated"
- Very old backdated entries (> 7 days): Require Quality Manager approval

### 10.3 Excursion Without Corrective Action
- Reminder sent if excursion open for > configured hours without corrective action
- Unresolved excursions shown prominently in dashboard with aging

---

## 11. Security Requirements

### 11.1 Access Control
- All laboratory staff can record environmental conditions for their assigned location
- Quality Manager and Lab Manager can view all locations
- Sensor API endpoint protected with API key authentication
- Excursion resolution requires Quality Manager or Lab Manager role

### 11.2 Data Immutability
- Submitted environmental records cannot be deleted or modified
- Corrections create new records with reference to original and reason
- All corrections logged in audit trail

### 11.3 Sensor API Security
- Sensor API uses HTTPS only
- API keys stored encrypted in sensor configuration
- Rate limiting on sensor API endpoints (prevent data flooding)

---

## 12. Performance Requirements

### 12.1 Response Time
- Environmental record save: < 1 second
- Trend chart load (30-day data): < 3 seconds
- Excursion detection and alert trigger: < 60 seconds from value recording
- Dashboard location grid load: < 2 seconds

### 12.2 Data Volume
- Support continuous sensor data: up to 10,000 records per day per location
- Retain raw sensor data for configurable period (default 3 years)
- Archive older data while retaining summary records permanently
- Trend chart queries optimized with time-series indexes

### 12.3 Sensor Throughput
- Accept up to 100 simultaneous sensor data push requests
- Sensor pull jobs run as background tasks (non-blocking)
- Missed session detection job runs every 15 minutes

---

**End of Document**
