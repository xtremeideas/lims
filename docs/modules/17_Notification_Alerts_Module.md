# Notification & Alerts Module
## Detailed Requirements Document

**Version:** 1.0
**Module:** Notification & Alerts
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
The Notification & Alerts Module provides a centralized infrastructure for delivering notifications and alerts across all LIMS modules. It supports multiple delivery channels (Email, SMS, In-App, WhatsApp), template management, user preferences, and delivery tracking.

### 1.2 Scope
This module covers:
- Notification template management
- Multi-channel delivery (Email, SMS, In-App, WhatsApp)
- User notification preferences
- Notification scheduling and queuing
- Delivery tracking and retry logic
- System alerts and escalations
- Notification history and audit

### 1.3 Key Features
- Centralized notification engine for all modules
- Configurable templates with variable substitution
- Multi-channel delivery with fallback
- User-level preference management
- Retry on delivery failure
- Notification history and read tracking
- Bulk notification support
- Scheduled and immediate notifications
- Escalation rules for unacknowledged alerts

---

## 2. Functional Requirements

### 2.1 Notification Template Management

#### 2.1.1 Template Definition
**FR-NA-001**: System shall maintain notification templates:
- **Template ID**: Auto-generated unique identifier
- **Template Code**: Unique code (e.g., NOTIF-CALIB-DUE)
- **Template Name**: Descriptive name
- **Event Type**: Triggering event (e.g., calibration_due, oos_detected, approval_required)
- **Module**: Source module (Equipment, Test, QC, etc.)
- **Channel**: Delivery channel (Email, SMS, In-App, WhatsApp)
- **Priority**: Low, Normal, High, Critical
- **Subject Template**: For Email channel (supports variables)
- **Body Template**: Notification body (supports variables)
- **Variables**: List of supported variables with descriptions
- **Status**: Active, Inactive
- **Language**: Supported language code

#### 2.1.2 Template Variables
**FR-NA-002**: System shall support template variables:
- Variables wrapped in double curly braces: `{{variable_name}}`
- **Common Variables**: `{{user_name}}`, `{{date}}`, `{{time}}`, `{{lab_name}}`
- **Module-Specific Variables**: `{{sample_id}}`, `{{test_name}}`, `{{equipment_name}}`, etc.
- Variable validation on template save
- Preview with sample data

#### 2.1.3 Multi-Language Templates
**FR-NA-003**: System shall support templates in multiple languages:
- One template per channel per language per event
- Fallback to English if preferred language template not found
- Integration with Multi-Language module

### 2.2 Notification Channels

#### 2.2.1 Email Notifications
**FR-NA-004**: System shall send Email notifications:
- SMTP server configuration (host, port, username, password, TLS)
- Support HTML and plain text email bodies
- Attachment support (reports, certificates)
- CC and BCC support
- From address and display name configuration
- Email bounce handling

#### 2.2.2 SMS Notifications
**FR-NA-005**: System shall send SMS notifications:
- SMS gateway configuration (API endpoint, API key)
- Support major Indian gateways (Twilio, MSG91, Kaleyra, etc.)
- Character limit enforcement (160 chars per SMS)
- DND (Do Not Disturb) compliance
- Short URL generation for long links

#### 2.2.3 In-App Notifications
**FR-NA-006**: System shall support in-app notifications:
- Real-time notification bell icon in UI header
- Notification count badge
- Notification dropdown list
- Mark as read / Mark all as read
- Click-through to relevant screen
- Notification persistence until dismissed

#### 2.2.4 WhatsApp Notifications (Optional)
**FR-NA-007**: System shall support WhatsApp Business API notifications:
- WhatsApp Business API configuration
- Template message support (pre-approved by Meta)
- Media attachments (PDF reports)
- Delivery status tracking

### 2.3 Notification Events

#### 2.3.1 System-Wide Events
**FR-NA-008**: System shall support the following notification events:

**Sample Management Events:**
| Event Code | Description | Default Recipients |
|-----------|-------------|-------------------|
| SAMPLE_RECEIVED | New sample registered | Lab Manager, Assigned Technician |
| SAMPLE_READY | Sample ready for testing | Assigned Technician |
| SAMPLE_OVERDUE | Sample TAT exceeded | Lab Manager, Quality Manager |
| SAMPLE_DISPATCHED | Sample dispatched | Customer (Party) |
| SAMPLE_ARCHIVED | Sample archived | Lab Manager |

**Test Management Events:**
| Event Code | Description | Default Recipients |
|-----------|-------------|-------------------|
| TEST_ASSIGNED | Test assigned to technician | Technician |
| TEST_RESULT_SUBMITTED | Results submitted for review | Reviewer |
| TEST_APPROVED | Results approved | Technician, Lab Manager |
| TEST_REJECTED | Results rejected | Technician |
| TEST_OOS | OOS result detected | Quality Manager, Lab Manager |
| TEST_OVERDUE | Test past expected date | Lab Manager |

**Equipment Events:**
| Event Code | Description | Default Recipients |
|-----------|-------------|-------------------|
| CALIB_DUE_SOON | Calibration due in X days | Lab Manager, Quality Manager |
| CALIB_DUE_TODAY | Calibration due today | Lab Manager, Quality Manager |
| CALIB_OVERDUE | Calibration overdue | Lab Manager, Quality Manager, Admin |
| EQUIP_STATUS_CHANGED | Equipment status changed | Lab Manager |
| MAINTENANCE_DUE | Maintenance due | Lab Manager |

**Quality Control Events:**
| Event Code | Description | Default Recipients |
|-----------|-------------|-------------------|
| QC_FAILED | QC sample failed | Quality Manager |
| OOS_INVESTIGATION_OPEN | OOS investigation initiated | Quality Manager |
| CAPA_DUE | CAPA due date approaching | Responsible Person, Quality Manager |
| CAPA_OVERDUE | CAPA past due date | Quality Manager, Admin |

**Billing Events:**
| Event Code | Description | Default Recipients |
|-----------|-------------|-------------------|
| INVOICE_GENERATED | Invoice generated | Party, Billing Staff |
| PAYMENT_RECEIVED | Payment recorded | Party, Billing Staff |
| PAYMENT_DUE | Payment due date approaching | Party, Billing Staff |
| PAYMENT_OVERDUE | Payment overdue | Party, Billing Staff, Manager |
| CREDIT_LIMIT_ALERT | 80% credit limit reached | Billing Staff, Manager |
| CREDIT_LIMIT_EXCEEDED | Credit limit exceeded | Billing Staff, Manager |

**Reagent Events:**
| Event Code | Description | Default Recipients |
|-----------|-------------|-------------------|
| REAGENT_LOW_STOCK | Stock below minimum level | Lab Manager |
| REAGENT_EXPIRING | Reagent expiring in X days | Lab Manager |
| REAGENT_EXPIRED | Reagent expired | Lab Manager |

**User Events:**
| Event Code | Description | Default Recipients |
|-----------|-------------|-------------------|
| USER_WELCOME | New user account created | New User |
| PASSWORD_RESET | Password reset requested | User |
| PASSWORD_EXPIRY | Password expiring soon | User |
| LOGIN_FAILED | Multiple failed login attempts | User, Admin |
| ACCOUNT_LOCKED | Account locked | User, Admin |

**NABL/Compliance Events:**
| Event Code | Description | Default Recipients |
|-----------|-------------|-------------------|
| NABL_CERT_EXPIRING | NABL certificate expiring | Quality Manager, Admin |
| NABL_CERT_EXPIRED | NABL certificate expired | Quality Manager, Admin |
| DOCUMENT_REVIEW_DUE | Document review due | Document Owner |

### 2.4 User Notification Preferences

#### 2.4.1 Preference Configuration
**FR-NA-009**: Users shall configure their notification preferences:
- Enable/disable notifications per event type
- Select delivery channel(s) per event type
- Set quiet hours (no notifications during certain times)
- Set notification frequency (immediate, daily digest, weekly digest)
- Mobile push notification preference (if mobile app available)

#### 2.4.2 Role-Based Defaults
**FR-NA-010**: System shall have role-based default preferences:
- Each role has default notification subscriptions
- Users can override role defaults
- Administrators can lock certain notifications (mandatory)

### 2.5 Notification Queue & Delivery

#### 2.5.1 Queue Management
**FR-NA-011**: System shall maintain a notification queue:
- All notifications enter queue before delivery
- Priority-based processing (Critical first)
- Scheduled notifications queued for future delivery
- Failed deliveries queued for retry

#### 2.5.2 Retry Logic
**FR-NA-012**: System shall retry failed notifications:
- Configurable retry count (default: 3)
- Exponential backoff between retries (1 min, 5 min, 15 min)
- Max retry attempts before marking as permanently failed
- Alert administrator on permanent failure

#### 2.5.3 Bulk Notifications
**FR-NA-013**: System shall support bulk notifications:
- Send same notification to multiple recipients
- Batch processing to avoid gateway rate limits
- Progress tracking for bulk sends

### 2.6 Notification History & Tracking

#### 2.6.1 Delivery Tracking
**FR-NA-014**: System shall track notification delivery:
- Sent timestamp
- Delivery status (Pending, Sent, Delivered, Failed, Read)
- Delivery error details
- Channel-specific delivery receipts (email open, SMS delivery)

#### 2.6.2 In-App Notification Management
**FR-NA-015**: Users shall manage in-app notifications:
- View all notifications
- Mark individual as read
- Mark all as read
- Delete notifications
- Filter by module/type/date
- Pagination for notification history

### 2.7 Escalation Rules

#### 2.7.1 Escalation Configuration
**FR-NA-016**: System shall support escalation rules:
- If notification not acknowledged within X hours, escalate
- Escalation recipient (higher authority)
- Maximum escalation levels
- Escalation channel (may differ from original)
- Per-event-type escalation rules

---

## 3. User Stories

### US-NA-001: Receive Calibration Alert
**As a** Lab Manager
**I want to** receive an alert when equipment calibration is due
**So that** I can schedule calibration in time

**Acceptance Criteria:**
- Alert sent 7 days before due date (configurable)
- Alert sent again on due date
- Alert sent for overdue calibration daily
- Alert delivered via configured channels (Email + In-App)

### US-NA-002: Configure My Preferences
**As a** Technician
**I want to** configure which notifications I receive
**So that** I only get relevant alerts

**Acceptance Criteria:**
- Can enable/disable per event type
- Can select delivery channels
- Can set quiet hours
- Preferences saved and applied immediately

### US-NA-003: View Notification History
**As a** User
**I want to** view my notification history
**So that** I can see what alerts were sent to me

**Acceptance Criteria:**
- All past notifications visible
- Filter by date, type, status
- Mark as read capability
- Links to relevant records

### US-NA-004: Manage Notification Templates
**As an** Administrator
**I want to** manage notification templates
**So that** notifications have correct content

**Acceptance Criteria:**
- Can create/edit/delete templates
- Can preview with sample data
- Can test send to a test recipient
- Can activate/deactivate templates

---

## 4. Data Model

### 4.1 Notification Templates Table
```sql
CREATE TABLE notification_templates (
    template_id BIGSERIAL PRIMARY KEY,
    template_code VARCHAR(50) UNIQUE NOT NULL,
    template_name VARCHAR(200) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    module VARCHAR(50),
    channel VARCHAR(20) NOT NULL,       -- email, sms, in_app, whatsapp
    priority VARCHAR(10) DEFAULT 'Normal', -- Low, Normal, High, Critical
    language_code VARCHAR(10) DEFAULT 'en',
    subject_template TEXT,              -- for email
    body_template TEXT NOT NULL,
    variables JSON,                     -- [{name, description, example}]
    is_mandatory BOOLEAN DEFAULT FALSE, -- cannot be disabled by users
    status VARCHAR(20) DEFAULT 'Active',
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_notif_templates_event ON notification_templates(event_type);
CREATE INDEX idx_notif_templates_channel ON notification_templates(channel);
CREATE INDEX idx_notif_templates_module ON notification_templates(module);
```

### 4.2 Notification Queue Table
```sql
CREATE TABLE notification_queue (
    notification_id BIGSERIAL PRIMARY KEY,
    template_id BIGINT REFERENCES notification_templates(template_id),
    channel VARCHAR(20) NOT NULL,
    priority VARCHAR(10) DEFAULT 'Normal',
    recipient_user_id BIGINT REFERENCES users(user_id),
    recipient_address VARCHAR(200),     -- email address or phone number
    subject TEXT,
    body TEXT NOT NULL,
    variables_data JSON,                -- actual values used in rendering
    status VARCHAR(20) DEFAULT 'Pending', -- Pending, Processing, Sent, Delivered, Failed, Cancelled
    scheduled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    sent_at TIMESTAMP,
    delivered_at TIMESTAMP,
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,
    next_retry_at TIMESTAMP,
    error_message TEXT,
    source_module VARCHAR(50),
    source_event VARCHAR(100),
    source_id BIGINT,                   -- ID of the triggering record
    batch_id VARCHAR(50),               -- for bulk sends
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_notif_queue_status ON notification_queue(status);
CREATE INDEX idx_notif_queue_scheduled ON notification_queue(scheduled_at);
CREATE INDEX idx_notif_queue_recipient ON notification_queue(recipient_user_id);
CREATE INDEX idx_notif_queue_source ON notification_queue(source_module, source_event, source_id);
CREATE INDEX idx_notif_queue_batch ON notification_queue(batch_id);
```

### 4.3 In-App Notifications Table
```sql
CREATE TABLE inapp_notifications (
    inapp_id BIGSERIAL PRIMARY KEY,
    notification_id BIGINT REFERENCES notification_queue(notification_id),
    user_id BIGINT REFERENCES users(user_id) NOT NULL,
    title VARCHAR(200) NOT NULL,
    message TEXT NOT NULL,
    icon VARCHAR(50),                   -- icon class name
    link_url VARCHAR(500),              -- deep link to relevant screen
    link_label VARCHAR(100),
    is_read BOOLEAN DEFAULT FALSE,
    read_at TIMESTAMP,
    is_dismissed BOOLEAN DEFAULT FALSE,
    dismissed_at TIMESTAMP,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_inapp_user ON inapp_notifications(user_id);
CREATE INDEX idx_inapp_unread ON inapp_notifications(user_id, is_read);
CREATE INDEX idx_inapp_date ON inapp_notifications(created_date);
```

### 4.4 Notification Preferences Table
```sql
CREATE TABLE notification_preferences (
    preference_id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(user_id) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    channel_email BOOLEAN DEFAULT TRUE,
    channel_sms BOOLEAN DEFAULT FALSE,
    channel_in_app BOOLEAN DEFAULT TRUE,
    channel_whatsapp BOOLEAN DEFAULT FALSE,
    frequency VARCHAR(20) DEFAULT 'immediate', -- immediate, daily_digest, weekly_digest
    is_active BOOLEAN DEFAULT TRUE,
    modified_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, event_type)
);

CREATE INDEX idx_notif_prefs_user ON notification_preferences(user_id);
CREATE INDEX idx_notif_prefs_event ON notification_preferences(event_type);
```

### 4.5 Notification Preferences - Quiet Hours
```sql
CREATE TABLE notification_quiet_hours (
    quiet_id BIGSERIAL PRIMARY KEY,
    user_id BIGINT REFERENCES users(user_id) NOT NULL,
    day_of_week INTEGER,                -- 0=Sunday, 1=Monday ... 6=Saturday, NULL=all days
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_quiet_hours_user ON notification_quiet_hours(user_id);
```

### 4.6 Escalation Rules Table
```sql
CREATE TABLE notification_escalations (
    escalation_id BIGSERIAL PRIMARY KEY,
    event_type VARCHAR(100) NOT NULL,
    escalation_level INTEGER NOT NULL,  -- 1, 2, 3
    delay_hours INTEGER NOT NULL,       -- escalate after N hours if unacknowledged
    escalate_to_role_id BIGINT REFERENCES roles(role_id),
    escalate_to_user_id BIGINT REFERENCES users(user_id),
    channel VARCHAR(20),
    is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_escalations_event ON notification_escalations(event_type);
```

### 4.7 Channel Configuration Table
```sql
CREATE TABLE notification_channels (
    channel_id BIGSERIAL PRIMARY KEY,
    channel_type VARCHAR(20) UNIQUE NOT NULL, -- email, sms, whatsapp
    is_enabled BOOLEAN DEFAULT TRUE,
    config JSON NOT NULL,               -- channel-specific config (SMTP, API keys, etc.)
    modified_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id)
);
```

---

## 5. User Interface Requirements

### 5.1 In-App Notification Bell

**Location:** Top navigation bar, right side

**Features:**
- Bell icon with unread count badge
- Click to open notification dropdown
- Dropdown shows last 10 notifications
- Each notification shows: icon, message, time ago, read/unread indicator
- "View All" link to full notification center
- "Mark All Read" button

### 5.2 Notification Center Screen

**Filters:**
- Date range
- Module / Event Type
- Status (Read, Unread)
- Channel
- Priority

**List View Columns:**
- Icon (module indicator)
- Message (truncated)
- Source Module
- Date/Time
- Status (Read/Unread badge)
- Actions (Mark Read, View Details, Delete)

**Actions:**
- Mark as Read
- Mark All as Read
- Delete
- View Source Record (deep link)

### 5.3 Notification Preferences Screen

**Layout:**
- Grouped by module/event category
- Toggle per channel per event type
- Quick toggle "Enable All" / "Disable All"
- Quiet hours configuration section

**Actions:**
- Save Preferences
- Reset to Defaults
- Test Notification (send test to self)

### 5.4 Template Management Screen (Admin)

**Layout:**
- Template list with filters (Module, Channel, Status)
- Template editor with variable highlighting
- Preview panel with sample data
- Test send button

**Actions:**
- New Template: Create template
- Edit: Edit template
- Test Send: Send test notification
- Activate/Deactivate: Change status
- Clone: Copy template for new channel/language

### 5.5 Notification Channel Configuration Screen (Admin)

**Tabs:**
1. **Email**: SMTP settings, from address, test connection
2. **SMS**: Gateway selection, API configuration, test SMS
3. **WhatsApp**: API credentials, approved templates
4. **In-App**: Retention period, max notifications

---

## 6. Business Rules

### BR-NA-001: Template Required
- No notification can be sent without an active template
- If template not found for user's language, use English
- Mandatory notifications cannot be disabled by users

### BR-NA-002: Channel Priority
- If a channel fails, attempt fallback channel if configured
- Critical notifications must be delivered via at least one channel
- In-App is always attempted regardless of other channel failures

### BR-NA-003: Quiet Hours
- No notifications sent during user's configured quiet hours
- Exception: Critical priority notifications bypass quiet hours
- Notifications generated during quiet hours are queued and delivered after quiet period

### BR-NA-004: Retry Policy
- Failed notifications retry up to 3 times with exponential backoff
- After max retries, status marked as permanently failed
- Administrator alerted for critical notifications that permanently fail

### BR-NA-005: Duplicate Prevention
- Same notification not sent twice to same recipient within 1 hour (configurable)
- Exception: Different channels are allowed for same notification

### BR-NA-006: Escalation
- Escalation only applies to Critical priority notifications
- Escalation triggered if unread/unacknowledged after configured delay
- Maximum 3 escalation levels

---

## 7. Workflows

### 7.1 Notification Send Workflow
```
1. Source module triggers notification event
2. System identifies event type
3. System fetches applicable templates:
   - Find active template for event + channel + user language
   - If not found, fallback to English template
4. System checks recipient notification preferences:
   - If event disabled by user, skip channel
   - If in quiet hours, queue for later
5. System renders template with actual variables
6. System creates notification_queue record
7. Background job processes queue:
   - Check priority (Critical first)
   - Attempt delivery via channel
   - If Email: send via SMTP
   - If SMS: call SMS gateway API
   - If In-App: create inapp_notifications record
   - If WhatsApp: call WhatsApp Business API
8. Update delivery status in queue
9. If delivery failed: schedule retry
10. If all retries exhausted: mark as failed, alert admin (if critical)
```

### 7.2 Escalation Workflow
```
1. Scheduled job runs every 15 minutes
2. Finds Critical notifications older than escalation delay
3. Checks if notification has been read/acknowledged
4. If not acknowledged:
   - Identify escalation recipient (based on escalation rules)
   - Create new notification for escalation recipient
   - Mark original as escalated
5. Log escalation action
```

### 7.3 Daily Digest Workflow
```
1. Scheduled job runs at configured time (e.g., 8 AM)
2. Collect all pending digest notifications for user
3. Group by module/event type
4. Render digest email template
5. Send single digest email
6. Mark individual notifications as included in digest
```

---

## 8. Integration Points

### 8.1 All LIMS Modules
- Each module calls Notification Service API to trigger events
- Notification Service handles template rendering and delivery
- No module implements its own notification logic

### 8.2 Email Module (SMTP)
- Configure SMTP server
- Send HTML emails
- Handle bounce/delivery receipts

### 8.3 SMS Gateway
- Integrate with configured SMS gateway
- Send SMS messages
- Track delivery status

### 8.4 Multi-Language Module
- Fetch templates in user's preferred language
- Language fallback chain

### 8.5 User & Role Management
- Get user contact details (email, phone)
- Get role-based default preferences
- Check user active status before sending

---

## 9. Reports

### 9.1 Notification Delivery Report
**Purpose**: Track notification delivery rates
**Filters**: Date range, Channel, Event Type, Status
**Columns**: Event Type, Channel, Total Sent, Delivered, Failed, Delivery Rate %
**Export**: Excel, PDF

### 9.2 User Notification Activity
**Purpose**: Per-user notification history
**Filters**: User, Date range, Event Type
**Columns**: Date, Event, Channel, Status, Read Time
**Export**: Excel, PDF

### 9.3 Failed Notifications Report
**Purpose**: Identify delivery failures for follow-up
**Filters**: Date range, Channel, Priority
**Columns**: Date, Recipient, Event, Channel, Error, Retry Count
**Export**: Excel, PDF

### 9.4 Escalation Report
**Purpose**: Track escalated alerts
**Filters**: Date range, Event Type
**Columns**: Event, Original Recipient, Escalated To, Delay, Status
**Export**: Excel, PDF

---

## 10. Error Handling

### 10.1 Channel Errors
- SMTP connection failure: Retry, log error, alert admin
- SMS gateway error: Log API response, retry
- WhatsApp API error: Log, retry with exponential backoff
- Template rendering error: Log, skip notification, alert admin

### 10.2 Data Errors
- Missing recipient email/phone: Log warning, attempt other channels
- Invalid template variable: Use empty string, log warning
- Template not found: Use generic message or skip

---

## 11. Security Requirements

### 11.1 API Key Protection
- SMS gateway API keys stored encrypted
- WhatsApp API credentials encrypted
- SMTP passwords encrypted at rest
- Keys never exposed in logs or UI

### 11.2 Personal Data
- Notification content may contain PII — stored securely
- Notification history purged per retention policy
- Access to other users' notifications restricted

### 11.3 Access Control
- Only administrators can manage templates and channel config
- Users can only view and manage their own notifications
- Notification audit log protected from modification

---

## 12. Performance Requirements

### 12.1 Response Time
- In-app notification delivery: Real-time (< 1 second via WebSocket/polling)
- Email delivery: < 30 seconds after trigger
- SMS delivery: < 60 seconds after trigger
- Notification preference save: < 1 second

### 12.2 Throughput
- Support 1,000+ notifications per hour
- Bulk notification batch processing: 500 recipients per batch
- Queue processing: Run every 30 seconds

### 12.3 Scalability
- Notification queue table supports millions of records
- Archive old notifications (> 90 days) to history table
- Horizontal scaling of notification worker processes

---

**End of Document**
