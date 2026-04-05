# Dashboard Module
## Detailed Requirements Document

**Version:** 1.0
**Module:** Dashboard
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
The Dashboard Module provides role-specific, real-time visual summaries of the LIMS operations. Each user role sees a tailored dashboard with relevant KPIs, alerts, pending actions, and trend charts — enabling quick decisions and operational oversight without navigating individual modules.

### 1.2 Scope
This module covers:
- Role-based dashboard views
- KPI widgets and counters
- Pending action queues
- Alert summaries
- Trend charts and graphs
- Quick-action shortcuts
- Widget customization
- Auto-refresh capability

### 1.3 Key Features
- Role-based widget visibility
- Real-time data refresh
- Configurable widget layout (drag-and-drop)
- Drill-down navigation from any widget
- Date range selection for trend widgets
- Export dashboard snapshot
- Mobile-responsive layout
- Color-coded status indicators

---

## 2. Functional Requirements

### 2.1 Role-Based Dashboards

#### 2.1.1 Lab Manager Dashboard
**FR-DB-001**: Lab Manager dashboard shall include:

**Operations Summary:**
- Samples Received Today
- Samples In Progress
- Tests Pending
- Tests Completed Today
- Tests Overdue (TAT exceeded)
- OOS Results (open)

**Quality Alerts:**
- Calibration Due (count, click to list)
- QC Failures Today
- Open CAPAs
- Open OOS Investigations

**Revenue Summary:**
- Revenue This Month
- Outstanding Amount
- Invoices Generated Today

**Quick Actions:**
- Register New Sample
- Assign Tests
- View Overdue Tests
- View OOS Results

#### 2.1.2 Technician Dashboard
**FR-DB-002**: Technician dashboard shall include:

**My Work Queue:**
- My Pending Tests (count + list)
- My In-Progress Tests
- My Tests Due Today
- My Tests Overdue
- Submitted for Review (awaiting)

**My Performance:**
- Tests Completed This Week
- Average TAT This Month
- OOS Rate (My Tests)

**Equipment Status:**
- Equipment I commonly use (calibration status)

**Quick Actions:**
- Start Test
- Enter Results
- View My Schedule

#### 2.1.3 Quality Manager Dashboard
**FR-DB-003**: Quality Manager dashboard shall include:

**Quality Metrics:**
- QC Pass Rate (%) — This Month
- OOS Rate (%) — This Month
- Retest Rate (%) — This Month
- On-Time Delivery Rate (%)

**Open Items:**
- Open OOS Investigations
- Open CAPAs (overdue + total)
- QC Failures (last 7 days)
- Documents for Review

**Compliance:**
- Calibration Overdue Count
- NABL Certificate Days to Expiry
- Audit Actions Pending

**Trend Charts:**
- OOS Trend (last 12 months)
- QC Pass Rate Trend
- CAPA Closure Time Trend

#### 2.1.4 Billing Staff Dashboard
**FR-DB-004**: Billing Staff dashboard shall include:

**Today's Activity:**
- Invoices Generated Today
- Payments Received Today
- Credit Notes Issued

**Outstanding Summary:**
- Total Outstanding Amount
- Overdue (> 30 days) Amount
- Overdue (> 60 days) Amount
- Credit Limit Alerts

**Monthly Financial:**
- Revenue This Month vs Last Month
- Collection This Month
- Pending Invoice Count

**Quick Actions:**
- Generate Invoice
- Record Payment
- View Outstanding

#### 2.1.5 Administrator Dashboard
**FR-DB-005**: Administrator dashboard shall include:

**System Health:**
- Active Users (currently logged in)
- Failed Login Attempts (today)
- Notification Delivery Rate
- Pending Notifications in Queue

**Activity Summary:**
- Total Logins Today
- Records Created Today
- Reports Generated Today

**System Alerts:**
- Low Disk Space (if applicable)
- Queue Backlog Alert
- Integration Errors

### 2.2 Widget Types

#### 2.2.1 Counter Widget
**FR-DB-006**: Numeric count with label, color-coded by threshold:
- Green: Normal
- Yellow: Warning
- Red: Critical
- Click-through to filtered list

#### 2.2.2 Summary Card Widget
**FR-DB-007**: Multi-value summary card:
- Title
- Primary value (large)
- Secondary values (smaller)
- Trend indicator (up/down arrow vs previous period)

#### 2.2.3 Pie/Donut Chart Widget
**FR-DB-008**: Distribution chart:
- Configurable categories
- Click on segment to drill down
- Legend with counts/percentages

#### 2.2.4 Line/Bar Chart Widget
**FR-DB-009**: Time-series trend chart:
- Configurable date range (7d, 30d, 90d, 12m)
- Multiple series support
- Hover tooltip with values

#### 2.2.5 List Widget
**FR-DB-010**: Compact list of recent items:
- Configurable item count (5-20)
- Each row: icon, label, value, status badge
- Click row to navigate to record
- "View All" link

#### 2.2.6 Calendar Widget
**FR-DB-011**: Calendar view of upcoming events:
- Calibration due dates
- Sample expected completion dates
- CAPA due dates
- Click date to view details

#### 2.2.7 Alert Banner Widget
**FR-DB-012**: Prominent alert display:
- Critical alerts shown at top
- Dismiss individual alerts
- Click to navigate to source

### 2.3 Widget Customization

#### 2.3.1 Layout Customization
**FR-DB-013**: Users shall customize their dashboard:
- Add/remove widgets
- Resize widgets (small, medium, large)
- Reorder widgets (drag-and-drop)
- Reset to role defaults
- Save layout per user

#### 2.3.2 Widget Configuration
**FR-DB-014**: Users shall configure individual widgets:
- Date range (where applicable)
- Threshold values for color coding
- Chart type selection
- Item count for list widgets

### 2.4 Real-Time Updates

#### 2.4.1 Auto-Refresh
**FR-DB-015**: Dashboard shall auto-refresh:
- Configurable refresh interval (30s, 1m, 5m, off)
- Visual indicator of last refresh time
- Manual refresh button
- Real-time via WebSocket for critical counters (optional)

---

## 3. User Stories

### US-DB-001: Lab Manager Overview
**As a** Lab Manager
**I want to** see my lab's operational status at a glance
**So that** I can make quick decisions

**Acceptance Criteria:**
- All key metrics visible on one screen
- No need to navigate to individual modules for overview
- Overdue and critical items highlighted in red
- Drill-down to details available from each widget

### US-DB-002: Technician Work Queue
**As a** Technician
**I want to** see my pending tests immediately on login
**So that** I know what to work on

**Acceptance Criteria:**
- My test queue visible prominently
- Priority and due dates shown
- Can start working directly from dashboard
- Overdue items highlighted

### US-DB-003: Customize My Dashboard
**As a** User
**I want to** rearrange and configure my dashboard widgets
**So that** the most relevant information is prominent

**Acceptance Criteria:**
- Can drag and drop widgets
- Changes saved automatically
- Can reset to defaults
- Widget settings persist across sessions

---

## 4. Data Model

### 4.1 Dashboard Widget Definitions Table
```sql
CREATE TABLE dashboard_widgets (
    widget_id BIGSERIAL PRIMARY KEY,
    widget_code VARCHAR(50) UNIQUE NOT NULL,
    widget_name VARCHAR(200) NOT NULL,
    widget_type VARCHAR(30) NOT NULL,  -- counter, summary_card, pie_chart, line_chart, list, calendar, alert_banner
    data_source VARCHAR(200),          -- API endpoint or SQL query reference
    default_config JSON,               -- default configuration
    available_roles VARCHAR[],         -- which roles can see this widget
    is_system_widget BOOLEAN DEFAULT TRUE,
    description TEXT,
    is_active BOOLEAN DEFAULT TRUE
);
```

### 4.2 User Dashboard Layouts Table
```sql
CREATE TABLE user_dashboard_layouts (
    layout_id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(user_id) NOT NULL,
    widget_id BIGINT REFERENCES dashboard_widgets(widget_id) NOT NULL,
    position_x INTEGER DEFAULT 0,
    position_y INTEGER DEFAULT 0,
    width INTEGER DEFAULT 2,           -- grid columns (1-4)
    height INTEGER DEFAULT 1,          -- grid rows (1-3)
    custom_config JSON,                -- user-specific config overrides
    is_visible BOOLEAN DEFAULT TRUE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP,
    UNIQUE(user_id, widget_id)
);

CREATE INDEX idx_dashboard_layouts_user ON user_dashboard_layouts(user_id);
```

### 4.3 Dashboard KPI Cache Table
```sql
CREATE TABLE dashboard_kpi_cache (
    cache_id BIGSERIAL PRIMARY KEY,
    kpi_key VARCHAR(100) NOT NULL,
    user_id BIGINT REFERENCES users(user_id),  -- NULL for global KPIs
    kpi_value JSON NOT NULL,
    computed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    valid_until TIMESTAMP,
    UNIQUE(kpi_key, user_id)
);

CREATE INDEX idx_kpi_cache_key ON dashboard_kpi_cache(kpi_key);
CREATE INDEX idx_kpi_cache_user ON dashboard_kpi_cache(user_id);
```

---

## 5. User Interface Requirements

### 5.1 Dashboard Layout

**Header Bar:**
- Welcome message with user name and role
- Current date and time
- Refresh indicator and manual refresh button
- Auto-refresh toggle and interval selector

**Alert Banner (top):**
- Shown only if critical alerts exist
- Red background, dismissible
- Links to critical items

**Widget Grid:**
- Responsive grid layout (4 columns on desktop, 2 on tablet, 1 on mobile)
- Drag-and-drop enabled
- Add Widget button (+ icon) in corner

**Footer:**
- Lab name
- Last data refresh time

### 5.2 Widget Designs

**Counter Widget:**
```
┌─────────────────────┐
│  📋 SAMPLES TODAY   │
│                     │
│        42           │
│                     │
│  ▲ 8 from yesterday │
└─────────────────────┘
```

**List Widget:**
```
┌──────────────────────────────┐
│  ⏰ OVERDUE TESTS            │
├──────────────────────────────┤
│  SMP-001 | pH Test  | 2d ago │
│  SMP-003 | COD Test | 1d ago │
│  SMP-007 | TDS Test | 3h ago │
│                              │
│  [ View All 12 Overdue ]     │
└──────────────────────────────┘
```

### 5.3 Drill-Down Navigation
- Every counter/number is clickable
- Opens relevant list screen with pre-applied filters
- Breadcrumb shows "From Dashboard"
- Back button returns to dashboard

---

## 6. Business Rules

### BR-DB-001: Role Visibility
- Users only see widgets appropriate for their role
- Administrator sees all widgets from all roles
- Custom role widgets based on assigned permissions

### BR-DB-002: Data Freshness
- KPIs cached for maximum 5 minutes
- Critical alerts (overdue, calibration) refreshed every 2 minutes
- Manual refresh forces immediate recalculation

### BR-DB-003: Threshold Colors
- Each counter widget has configurable thresholds
- Green → Yellow → Red as values increase (for problems)
- Defaults defined per widget type
- Administrators can set organization-wide thresholds

---

## 7. Workflows

### 7.1 Dashboard Load Workflow
```
1. User logs in / navigates to dashboard
2. System identifies user's role
3. System loads user's saved layout (or role default)
4. For each visible widget:
   a. Check KPI cache (valid_until > now)
   b. If cache valid: use cached value
   c. If cache expired: compute from source data, update cache
5. Render all widgets with data
6. Start auto-refresh timer (if configured)
7. Open WebSocket for real-time critical alerts (if applicable)
```

### 7.2 Widget Drill-Down Workflow
```
1. User clicks on counter or list item
2. System identifies target module and filter criteria
3. Navigate to target screen with filters pre-applied
4. Target screen shows filtered results
5. Breadcrumb shows "← Dashboard"
```

---

## 8. Integration Points

### 8.1 All LIMS Modules
- Dashboard queries data from all modules
- No data stored in dashboard module (read-only aggregation)
- Each module exposes KPI API endpoints

### 8.2 Notification Module
- Display unread in-app notifications count
- Show recent notifications in notification bell

### 8.3 User & Role Management
- Determine role-based widget visibility
- Load user preferences

---

## 9. Reports

### 9.1 Dashboard Snapshot Export
**Purpose**: Export current dashboard state as PDF
**Format**: PDF (visual representation of all widgets)
**Action**: Print / Download button on dashboard

---

## 10. Error Handling

### 10.1 Widget Data Errors
- If data source fails: Show "Data unavailable" with retry button
- Show last available value with stale data indicator
- Individual widget errors don't crash entire dashboard

### 10.2 Permissions Errors
- If user loses permission mid-session: Widget shows "Access Denied"
- Dashboard reloads on next visit without the widget

---

## 11. Security Requirements

### 11.1 Data Access
- Dashboard data subject to same RBAC as underlying modules
- User can only see data their role permits
- KPI cache partitioned by user role — no cross-role data leakage

---

## 12. Performance Requirements

### 12.1 Response Time
- Initial dashboard load: < 3 seconds
- Auto-refresh: < 2 seconds
- Widget drill-down navigation: < 1 second
- KPI cache computation: < 5 seconds (background)

### 12.2 Concurrency
- Support 50+ simultaneous users viewing dashboards
- KPI cache prevents N+1 database queries
- Shared cache for global KPIs, per-user cache for personalized KPIs

---

**End of Document**
