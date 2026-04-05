# API & Integration Framework Module
## Detailed Requirements Document

**Version:** 1.0
**Module:** API & Integration Framework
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
The API & Integration Framework Module provides the infrastructure for exposing LIMS data and functionality to external systems via a secure REST API, and for consuming data from external instruments, ERP systems, customer portals, and government portals. It standardizes authentication, rate limiting, versioning, webhook delivery, and integration logging — enabling the LIMS to act as the central data hub of the laboratory ecosystem.

### 1.2 Scope
- REST API design and endpoint management
- API client (consumer) registration and management
- JWT-based API authentication and authorization
- API key management
- API rate limiting and throttling
- API versioning strategy
- Outbound webhook configuration and delivery
- Inbound data ingestion (instruments, sensors, external systems)
- Integration connector management (GST, E-Way Bill, Payment Gateways, SMS, Email)
- API usage logging and monitoring
- Developer documentation and API explorer

### 1.3 Key Features
- Secure REST API with JWT + API key authentication
- Fine-grained scope-based authorization (read/write per resource)
- API versioning (v1, v2) with deprecation management
- Outbound webhooks for LIMS events (sample registered, report issued, etc.)
- Inbound connectors for laboratory instruments (LIMS-to-instrument bridge)
- Integration health monitoring dashboard
- API usage analytics (calls per client, endpoint, time)
- Rate limiting per client
- Automatic retry for failed webhook deliveries
- Full request/response logging for audit

### 1.4 Integration Landscape
The LIMS integrates with:

| External System | Direction | Purpose |
|---|---|---|
| Laboratory Instruments | Inbound | Import test results directly |
| GST E-Invoice Portal | Outbound | Submit e-invoices |
| GST E-Way Bill Portal | Outbound | Generate e-way bills |
| Payment Gateways (Razorpay/PayU) | Bidirectional | Online payment initiation + webhook |
| SMS Gateway (MSG91/Twilio) | Outbound | Deliver SMS notifications |
| Email (SMTP) | Outbound | Deliver email notifications |
| WhatsApp Business API | Outbound | Deliver WhatsApp messages |
| Exchange Rate API | Inbound | Fetch live currency rates |
| Customer ERP Systems | Bidirectional | Order and report data exchange |
| Environmental Sensors (IoT) | Inbound | Live environmental monitoring data |
| NABL Portal | Outbound | Accreditation data submission |

---

## 2. Functional Requirements

### 2.1 API Client Management

#### 2.1.1 API Client Registration
**FR-API-001**: System shall manage API client applications:
- **Client Name**: Application name
- **Client Type**: Internal (LIMS modules), External (customer system, instrument), Portal (self-service portal)
- **Description**: Purpose of the API client
- **Owner / Contact**: Responsible person for this client
- **Allowed Scopes**: Which resources and operations are permitted
- **IP Whitelist**: Restrict API access to specific IPs (optional)
- **Rate Limit**: Requests per minute / hour / day (overrides global default)
- **Status**: Active, Suspended, Revoked
- **Expiry Date**: Optional client expiry

#### 2.1.2 API Key Management
**FR-API-002**: System shall generate and manage API keys:
- Generate cryptographically secure API key on client creation
- API key displayed only once at creation (not stored in plain text)
- Key rotation: Generate new key (old key invalidated after configurable grace period)
- Multiple keys per client (for zero-downtime rotation)
- Key prefix visible for identification (e.g., `lims_live_xxxx...`)
- Revoke individual keys without affecting the client

### 2.2 Authentication & Authorization

#### 2.2.1 JWT Authentication
**FR-API-003**: System shall support JWT-based authentication:
- Client authenticates with API key → receives short-lived JWT access token (default: 1 hour)
- JWT contains: client_id, scopes, issued_at, expires_at, lab_id
- Refresh token support (optional, configurable per client)
- All API endpoints validate JWT on every request
- Token revocation list for immediately invalidating compromised tokens

#### 2.2.2 Scope-Based Authorization
**FR-API-004**: System shall enforce scope-based access control:

| Scope | Resource | Operations |
|---|---|---|
| `samples:read` | Samples | GET |
| `samples:write` | Samples | POST, PUT |
| `tests:read` | Test assignments, results | GET |
| `tests:write` | Test results | POST, PUT |
| `reports:read` | Approved reports | GET |
| `invoices:read` | Invoices | GET |
| `invoices:write` | Invoices | POST, PUT |
| `payments:read` | Payments | GET |
| `parties:read` | Party/customer data | GET |
| `parties:write` | Party data | POST, PUT |
| `instruments:write` | Result import from instruments | POST |
| `webhooks:manage` | Webhook configuration | GET, POST, PUT, DELETE |
| `admin` | Full access | All |

#### 2.2.3 User-Context API Access
**FR-API-005**: System shall support user-delegated access:
- Internal modules use user session JWT (not API key)
- API key access acts as a service account with defined scopes
- No mixing of user sessions with API key authentication

### 2.3 REST API Design

#### 2.3.1 API Standards
**FR-API-006**: API shall follow REST conventions:
- Base URL: `https://api.lab.com/v1/`
- JSON request and response bodies
- HTTP verbs: GET (read), POST (create), PUT (update), DELETE (remove)
- HTTP status codes: 200 (OK), 201 (Created), 400 (Bad Request), 401 (Unauthorized), 403 (Forbidden), 404 (Not Found), 422 (Validation Error), 429 (Rate Limit), 500 (Server Error)
- Pagination: Cursor-based or offset-based with `page`, `per_page`, `total` in response
- Filtering: Query parameters (e.g., `?status=active&from_date=2026-01-01`)
- Sorting: `?sort=created_date&order=desc`
- Field selection: `?fields=sample_id,sample_number,status`

#### 2.3.2 Core API Endpoints
**FR-API-007**: System shall expose the following resource groups:

**Samples:**
- `GET /v1/samples` — List samples (with filters)
- `GET /v1/samples/{id}` — Sample detail
- `POST /v1/samples` — Create sample
- `GET /v1/samples/{id}/tests` — Tests for a sample
- `GET /v1/samples/{id}/reports` — Reports for a sample

**Test Results:**
- `GET /v1/test-results/{id}` — Get test result
- `POST /v1/test-results` — Submit result (instrument import)
- `PUT /v1/test-results/{id}` — Update result

**Reports:**
- `GET /v1/reports` — List approved reports
- `GET /v1/reports/{id}` — Report detail
- `GET /v1/reports/{id}/download` — Download PDF (signed URL redirect)

**Invoices:**
- `GET /v1/invoices` — List invoices
- `GET /v1/invoices/{id}` — Invoice detail
- `POST /v1/invoices/{id}/payments` — Record payment

**Parties:**
- `GET /v1/parties` — List parties
- `GET /v1/parties/{id}` — Party detail

**Environmental Data:**
- `POST /v1/environmental/records` — Submit sensor reading

**Webhooks:**
- `GET /v1/webhooks` — List configured webhooks
- `POST /v1/webhooks` — Create webhook
- `PUT /v1/webhooks/{id}` — Update webhook
- `DELETE /v1/webhooks/{id}` — Remove webhook

#### 2.3.3 API Versioning
**FR-API-008**: System shall support API versioning:
- Version in URL path: `/v1/`, `/v2/`
- Current supported versions: v1
- Deprecation notice: 6 months before a version is sunset
- `X-API-Deprecated: true` header on deprecated endpoints
- `X-Sunset-Date` header shows last day of support
- Both versions run simultaneously during transition period

### 2.4 Rate Limiting

#### 2.4.1 Rate Limit Configuration
**FR-API-009**: System shall enforce rate limits:
- Global defaults (configurable per client):
  - Standard client: 60 requests/minute, 1,000/hour, 10,000/day
  - Premium client: 300 requests/minute, 5,000/hour, 50,000/day
  - Instrument client: 600 requests/minute (high-frequency data push)
- Rate limit headers in every response:
  - `X-RateLimit-Limit`: Total allowed
  - `X-RateLimit-Remaining`: Remaining in window
  - `X-RateLimit-Reset`: Unix timestamp of window reset
- HTTP 429 with `Retry-After` header when limit exceeded

### 2.5 Outbound Webhooks

#### 2.5.1 Webhook Configuration
**FR-API-010**: System shall support outbound webhook delivery:
- **Endpoint URL**: Target HTTPS URL
- **Events**: Which LIMS events trigger the webhook
- **Secret**: HMAC signing secret for payload verification
- **Active**: Enable/Disable per webhook
- **Headers**: Custom HTTP headers to include
- **Retry Policy**: Number of retries, backoff interval
- **Timeout**: Per-request timeout

#### 2.5.2 Webhook Events
**FR-API-011**: System shall support the following webhook event types:

| Event | Trigger |
|---|---|
| `sample.created` | New sample registered |
| `sample.status_changed` | Sample status updated |
| `test.result_entered` | Test result submitted |
| `test.result_approved` | Test result approved |
| `report.issued` | Report approved and issued |
| `invoice.created` | Invoice generated |
| `invoice.paid` | Payment received for invoice |
| `portal.request_submitted` | Customer portal sample request |
| `excursion.detected` | Environmental excursion triggered |

#### 2.5.3 Webhook Delivery
**FR-API-012**: System shall manage webhook delivery reliably:
- Payload: JSON with event type, timestamp, resource ID, resource snapshot
- Signed with HMAC-SHA256 using configured secret (`X-LIMS-Signature` header)
- Delivery attempt logged (success/failure, HTTP status, response body)
- Retry on failure: Exponential backoff (1min, 5min, 30min, 2hr, 24hr)
- After max retries: Webhook marked as failed, admin notified
- Manual re-trigger of failed deliveries
- Webhook delivery history visible per webhook configuration

### 2.6 Instrument Integration (Inbound)

#### 2.6.1 Instrument Connector
**FR-API-013**: System shall support laboratory instrument result import:
- Instruments push results to LIMS via REST API (`POST /v1/test-results`)
- Or LIMS polls instrument's data export endpoint
- Instrument identified by API key (pre-registered instrument client)
- Result mapped to test assignment via: Sample ID + Test Code + Instrument ID
- Unmapped results queued for manual matching
- Supported result formats: JSON (primary), CSV (via adapter), HL7 (via adapter)

#### 2.6.2 Instrument Result Mapping
**FR-API-014**: System shall map instrument results to LIMS parameters:
- Instrument sends: `instrument_sample_id`, `test_code`, `parameter_code`, `result_value`, `unit`, `timestamp`
- System maps to: `sample_id`, `test_assignment_id`, `parameter_id`
- Mapping rules configured per instrument in admin panel
- Unmapped: Create pending review record for manual matching

### 2.7 Integration Connectors

#### 2.7.1 Managed Connectors
**FR-API-015**: System shall manage named integration connectors:
- Each external system = one connector configuration
- Connector stores: endpoint URL, credentials (encrypted), connection type, polling interval
- Connector status: Active, Error, Disabled
- Test connection button
- Last successful connection timestamp
- Error log per connector

#### 2.7.2 Connector Types
**FR-API-016**: System shall support the following connector types:

| Connector | Type | Purpose |
|---|---|---|
| GST E-Invoice | Outbound REST | Submit IRN generation requests |
| GST E-Way Bill | Outbound REST | Generate e-way bills |
| Razorpay | Bidirectional | Payment initiation + webhook receipt |
| PayU | Bidirectional | Payment initiation + webhook receipt |
| MSG91 | Outbound REST | SMS delivery |
| Twilio | Outbound REST | SMS + WhatsApp |
| Exchange Rate API | Inbound REST | Fetch live FX rates |
| SMTP | Outbound | Email delivery |
| WhatsApp Business | Outbound REST | WhatsApp messages |
| Custom Instrument | Inbound REST | Lab instrument result push |

### 2.8 API Documentation

#### 2.8.1 API Explorer
**FR-API-017**: System shall provide in-built API documentation:
- OpenAPI 3.0 specification auto-generated
- Interactive Swagger UI for endpoint exploration
- Authentication token injection in UI
- Request/response examples per endpoint
- Schema documentation for all objects
- Accessible at: `https://api.lab.com/docs`

---

## 3. User Stories

### US-API-001: Connect Customer ERP to LIMS
**As an** IT Administrator
**I want to** create an API client for our customer's ERP system
**So that** they can automatically receive test report data

**Acceptance Criteria:**
- Create API client with `reports:read` and `samples:read` scope only
- Generate API key — displayed once
- Customer's ERP can authenticate and pull approved report data
- All API calls logged and auditable
- Rate limit prevents abuse

### US-API-002: Import Instrument Results Automatically
**As a** Lab IT Administrator
**I want to** connect our spectrophotometer to LIMS via API
**So that** results are imported without manual re-entry

**Acceptance Criteria:**
- Instrument registered as API client with `instruments:write` scope
- Instrument pushes results after each test run
- Results mapped to correct test assignment in LIMS
- Unmapped results appear in review queue
- Mapping errors do not affect manual test workflow

### US-API-003: Notify Customer ERP on Report Issuance
**As an** Integration Administrator
**I want to** configure a webhook to fire when a report is issued
**So that** the customer's ERP is instantly notified

**Acceptance Criteria:**
- Configure webhook with `report.issued` event
- Webhook fires within 30 seconds of report issuance
- Payload includes report ID, sample ID, customer ID, report URL
- Failed deliveries retried automatically
- Delivery history visible in admin

### US-API-004: Monitor Integration Health
**As an** IT Administrator
**I want to** see the health status of all integration connectors
**So that** I can proactively fix broken connections

**Acceptance Criteria:**
- Dashboard shows all connectors with status (green/red)
- Last successful call timestamp per connector
- Error message for failing connectors
- Alert sent when connector fails for > 30 minutes

---

## 4. Data Model

### 4.1 API Clients Table
```sql
CREATE TABLE api_clients (
    client_id BIGSERIAL PRIMARY KEY,
    client_name VARCHAR(200) NOT NULL,
    client_code VARCHAR(50) UNIQUE NOT NULL,
    client_type VARCHAR(30) NOT NULL,           -- Internal, External, Portal, Instrument
    description TEXT,
    owner_user_id BIGINT REFERENCES users(user_id),
    contact_email VARCHAR(100),
    allowed_scopes VARCHAR[] NOT NULL,          -- ['samples:read', 'reports:read']
    ip_whitelist VARCHAR[],                     -- Empty = all IPs allowed
    rate_limit_per_minute INTEGER DEFAULT 60,
    rate_limit_per_hour INTEGER DEFAULT 1000,
    rate_limit_per_day INTEGER DEFAULT 10000,
    status VARCHAR(20) DEFAULT 'Active',        -- Active, Suspended, Revoked
    expiry_date DATE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_api_clients_code ON api_clients(client_code);
CREATE INDEX idx_api_clients_status ON api_clients(status);
```

### 4.2 API Keys Table
```sql
CREATE TABLE api_keys (
    key_id BIGSERIAL PRIMARY KEY,
    client_id BIGINT REFERENCES api_clients(client_id),
    key_prefix VARCHAR(20) NOT NULL,            -- First 8 chars, shown in UI
    key_hash VARCHAR(64) NOT NULL,              -- SHA-256 hash of full key (never stored plain)
    label VARCHAR(100),                         -- e.g., "Production Key", "Rotation Key"
    status VARCHAR(20) DEFAULT 'Active',        -- Active, Revoked
    last_used_at TIMESTAMP,
    expires_at TIMESTAMP,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    revoked_date TIMESTAMP,
    revoked_by BIGINT REFERENCES users(user_id),
    revocation_reason TEXT
);

CREATE INDEX idx_api_keys_client ON api_keys(client_id);
CREATE INDEX idx_api_keys_prefix ON api_keys(key_prefix);
CREATE INDEX idx_api_keys_hash ON api_keys(key_hash);
```

### 4.3 API Request Log Table
```sql
CREATE TABLE api_request_log (
    log_id BIGSERIAL PRIMARY KEY,
    client_id BIGINT REFERENCES api_clients(client_id),
    key_id BIGINT REFERENCES api_keys(key_id),
    request_id VARCHAR(36) NOT NULL,            -- UUID per request
    http_method VARCHAR(10) NOT NULL,
    endpoint_path VARCHAR(500) NOT NULL,
    api_version VARCHAR(10),
    request_ip VARCHAR(45),
    request_headers JSON,
    query_params JSON,
    request_body_size INTEGER,
    response_status INTEGER,
    response_time_ms INTEGER,
    response_body_size INTEGER,
    error_code VARCHAR(50),
    error_message TEXT,
    requested_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) PARTITION BY RANGE (requested_at);

-- Monthly partitions
CREATE TABLE api_request_log_2026_04 PARTITION OF api_request_log
    FOR VALUES FROM ('2026-04-01') TO ('2026-05-01');

CREATE INDEX idx_api_log_client ON api_request_log(client_id, requested_at);
CREATE INDEX idx_api_log_endpoint ON api_request_log(endpoint_path, requested_at);
CREATE INDEX idx_api_log_status ON api_request_log(response_status, requested_at);
```

### 4.4 Webhook Configurations Table
```sql
CREATE TABLE webhook_configurations (
    webhook_id BIGSERIAL PRIMARY KEY,
    client_id BIGINT REFERENCES api_clients(client_id),
    webhook_name VARCHAR(200) NOT NULL,
    endpoint_url VARCHAR(1000) NOT NULL,
    events VARCHAR[] NOT NULL,                  -- ['report.issued', 'invoice.created']
    secret_hash VARCHAR(64),                    -- Hash of signing secret
    custom_headers JSON,                        -- Additional headers to include
    timeout_seconds INTEGER DEFAULT 30,
    max_retries INTEGER DEFAULT 5,
    retry_backoff_seconds INTEGER[] DEFAULT '{60,300,1800,7200,86400}',
    is_active BOOLEAN DEFAULT TRUE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id),
    modified_date TIMESTAMP
);

CREATE INDEX idx_webhooks_client ON webhook_configurations(client_id);
CREATE INDEX idx_webhooks_active ON webhook_configurations(is_active);
```

### 4.5 Webhook Delivery Log Table
```sql
CREATE TABLE webhook_delivery_log (
    delivery_id BIGSERIAL PRIMARY KEY,
    webhook_id BIGINT REFERENCES webhook_configurations(webhook_id),
    event_type VARCHAR(100) NOT NULL,
    event_id VARCHAR(36) NOT NULL,              -- UUID per event
    payload JSON NOT NULL,
    attempt_number INTEGER DEFAULT 1,
    status VARCHAR(20) DEFAULT 'Pending',       -- Pending, Success, Failed, Retrying
    http_status INTEGER,
    response_body TEXT,
    response_time_ms INTEGER,
    error_message TEXT,
    next_retry_at TIMESTAMP,
    delivered_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_webhook_delivery_webhook ON webhook_delivery_log(webhook_id);
CREATE INDEX idx_webhook_delivery_event ON webhook_delivery_log(event_type, created_at);
CREATE INDEX idx_webhook_delivery_status ON webhook_delivery_log(status, next_retry_at);
```

### 4.6 Integration Connectors Table
```sql
CREATE TABLE integration_connectors (
    connector_id BIGSERIAL PRIMARY KEY,
    connector_name VARCHAR(100) NOT NULL,
    connector_type VARCHAR(50) NOT NULL,        -- GST_EInvoice, GST_EWayBill, Razorpay, PayU, MSG91, SMTP, etc.
    environment VARCHAR(20) DEFAULT 'Production', -- Sandbox, Production
    endpoint_url VARCHAR(500),
    username VARCHAR(200),
    password_encrypted TEXT,
    api_key_encrypted TEXT,
    token_encrypted TEXT,
    extra_config JSON,                          -- Connector-specific params
    polling_interval_seconds INTEGER,           -- For inbound pull connectors
    connection_timeout_seconds INTEGER DEFAULT 30,
    status VARCHAR(20) DEFAULT 'Active',        -- Active, Error, Disabled
    last_success_at TIMESTAMP,
    last_error_at TIMESTAMP,
    last_error_message TEXT,
    consecutive_failures INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_date TIMESTAMP,
    modified_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_connectors_type ON integration_connectors(connector_type);
CREATE INDEX idx_connectors_status ON integration_connectors(status);
```

### 4.7 Instrument Mapping Table
```sql
CREATE TABLE instrument_result_mappings (
    mapping_id BIGSERIAL PRIMARY KEY,
    client_id BIGINT REFERENCES api_clients(client_id),    -- Instrument API client
    instrument_test_code VARCHAR(100) NOT NULL,            -- Test code used by instrument
    instrument_param_code VARCHAR(100),                    -- Parameter code from instrument
    lims_test_id BIGINT REFERENCES tests(test_id),
    lims_parameter_id BIGINT REFERENCES test_parameters(parameter_id),
    unit_conversion_factor DECIMAL(10,6) DEFAULT 1.0,      -- Multiply to convert units
    is_active BOOLEAN DEFAULT TRUE,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by BIGINT REFERENCES users(user_id)
);

CREATE INDEX idx_instrument_mapping_client ON instrument_result_mappings(client_id);
CREATE UNIQUE INDEX idx_instrument_mapping_unique ON instrument_result_mappings(client_id, instrument_test_code, instrument_param_code);
```

---

## 5. User Interface Requirements

### 5.1 Integration Dashboard

**Summary Cards:**
- Active API Clients (count)
- API Calls Today (count)
- Failed Webhook Deliveries (last 24h, red if > 0)
- Integration Connector Errors (count, red if > 0)

**Connector Health Grid:**
- Card per connector: Name, type, status (green/red), last success time
- Error tooltip on red connectors

**Recent API Activity:**
- Top 10 recent API calls (client, endpoint, status, response time)
- Bar chart: Calls per hour (last 24h)

### 5.2 API Client Management Screen

**List View:**
- Client name, type, scopes count, rate limit, status, created date
- Actions: View, Edit, Manage Keys, Suspend, Revoke

**Client Detail Screen:**

**Tabs:**
1. **Details**: Client info, scopes, rate limits
2. **API Keys**: Key list (prefix visible, full key hidden), create new, revoke
3. **Webhooks**: Configured webhooks for this client
4. **Usage**: API call stats (calls/day chart, top endpoints, error rate)
5. **Request Log**: Searchable log of recent API requests

### 5.3 Webhook Configuration Screen

**List View:**
- Webhook name, endpoint URL (truncated), events (count), status, last delivery
- Actions: Edit, Test, View Deliveries, Disable, Delete

**Webhook Edit Form:**
- Name, endpoint URL, events (multi-select checkboxes), secret, custom headers, timeout, retry policy

**Webhook Delivery History Screen:**
- Delivery list: Event, attempt #, status, HTTP code, timestamp
- Expandable row: Full request payload + response
- Manual re-trigger button for failed deliveries

### 5.4 Instrument Mapping Screen

**Layout:**
- Instrument client selector
- Mapping table: Instrument Test Code | Instrument Param Code | LIMS Test | LIMS Parameter | Unit Factor
- Add / Edit / Delete per row
- Test mapping: Simulate incoming payload and show how it maps

### 5.5 API Request Log Screen

**Filters:**
- Client, date range, HTTP method, endpoint, status code, min response time

**Log Table:**
- Request ID, client, method, endpoint, status, response time, timestamp
- Expandable row: Headers, query params, response

**Export:** CSV, Excel

---

## 6. Business Rules

### BR-API-001: API Key Security
- Full API key shown only once at generation — not retrievable later
- API keys stored as SHA-256 hashes only
- Compromised keys must be revoked and rotated — cannot be un-revoked
- Old key remains valid for configurable grace period (default: 24 hours) during rotation

### BR-API-002: Scope Enforcement
- API requests are validated against client's allowed_scopes on every call
- Attempt to access out-of-scope resource returns HTTP 403
- Scope elevation (adding new scopes) requires admin action and is audited

### BR-API-003: Rate Limiting
- Rate limit counters maintained per client, per time window
- Exceeded limit returns HTTP 429 — no partial processing
- Rate limit events logged; repeated abuse triggers admin alert and optional auto-suspension

### BR-API-004: Webhook Reliability
- Webhook delivery considered successful only on HTTP 2xx response within timeout
- Failed deliveries retried per configured backoff schedule
- After max retries exhausted: event marked as permanently failed, admin notified
- Webhooks must use HTTPS — HTTP endpoint URLs rejected at configuration time

### BR-API-005: Instrument Data Integrity
- Instrument results submitted via API treated as external input — subject to same validation as manual entry
- Reference range checks applied
- Instrument result cannot skip review/approval workflow
- Unmapped instrument results quarantined in review queue — never auto-accepted

### BR-API-006: Data Isolation
- API clients scoped to their party's data (for external clients)
- Internal clients (service accounts) may have broader access as configured
- Cross-party data access is never allowed even with `admin` scope for external clients

---

## 7. Workflows

### 7.1 API Client Onboarding Workflow
```
1. Admin creates API client (name, type, scopes, rate limit)
2. System generates client_code
3. Admin generates API key:
   - System generates secure random key
   - Displays full key ONCE to admin
   - Stores only hash + prefix
4. Admin shares key securely with external party
5. External party authenticates: POST /v1/auth/token with API key
6. System validates key (hash match), checks client status
7. System issues JWT access token (1 hour validity)
8. External party uses JWT for subsequent API calls
9. JWT validated on every call (signature + expiry + scopes)
```

### 7.2 Webhook Event Delivery Workflow
```
1. LIMS event occurs (e.g., report issued)
2. Event system identifies matching webhook subscriptions
3. For each matching webhook:
   a. Build JSON payload with event data
   b. Sign payload with HMAC-SHA256 using webhook secret
   c. Queue delivery job
4. Delivery job executes:
   a. POST to webhook endpoint URL with payload + signature header
   b. Wait for response (up to timeout)
   c. If 2xx: Mark delivery as Success, log response
   d. If non-2xx or timeout: Mark as Failed
5. On failure:
   a. Schedule retry based on backoff schedule
   b. Increment attempt counter
   c. If max retries reached: Mark permanently failed, alert admin
6. Admin can manually re-trigger any failed delivery
```

### 7.3 Instrument Result Import Workflow
```
1. Instrument completes analysis
2. Instrument pushes result to: POST /v1/test-results
   Payload: {instrument_sample_id, test_code, parameter_code, result_value, unit, timestamp}
3. LIMS validates API key and scope (instruments:write)
4. LIMS looks up instrument_result_mappings for this client + test_code + parameter_code
5. If mapping found:
   a. Identify sample_id and test_assignment_id
   b. Apply unit conversion if needed
   c. Create test result record (status: Pending Review)
   d. Link instrument's result to test assignment parameter
   e. Return 201 Created with result_id
6. If no mapping found:
   a. Create unmatched_instrument_results record
   b. Return 202 Accepted (queued for review)
   c. Notify lab staff of unmapped result
7. Lab staff review imported result (same workflow as manual entry)
```

---

## 8. Integration Points

### 8.1 All LIMS Modules (Data Provider)
- Each module exposes internal services consumed by the API layer
- API layer is a thin adapter — no business logic duplicated in API layer
- Module events trigger webhook dispatch via event bus

### 8.2 Sample Management Module
- Expose sample CRUD and status via API
- Receive instrument results and link to test assignments

### 8.3 Report Generation Module
- Expose approved report list and signed download URLs
- `report.issued` event triggers webhook

### 8.4 Billing Module
- Expose invoices and payments
- `invoice.created` and `invoice.paid` webhook events

### 8.5 Notification Module
- Consume integration connectors for SMS, Email, WhatsApp delivery
- API framework manages connector health

### 8.6 GST Module
- Use GST E-Invoice and E-Way Bill connectors for government portal submission

### 8.7 Environmental Monitoring Module
- Accept sensor data via `POST /v1/environmental/records`
- Sensor devices act as API clients with limited scope

### 8.8 Customer Self-Service Portal
- Portal backend authenticates as internal API client
- Uses API layer for all data operations (portal has no direct DB access)

### 8.9 Audit Trail Module
- All API requests logged
- Authentication events (token issued, key created, key revoked) logged

---

## 9. Reports

### 9.1 API Usage Report
**Purpose**: Track API consumption by client and endpoint
**Filters**: Date range, Client, Endpoint, HTTP Method, Status Code
**Columns**: Client, Endpoint, Method, Total Calls, Success Rate, Avg Response Time, Error Count
**Export**: Excel, PDF

### 9.2 Webhook Delivery Report
**Purpose**: Monitor webhook reliability
**Filters**: Date range, Webhook, Event Type, Status
**Columns**: Webhook, Event, Attempts, Status, Last Attempt, Delivery Time
**Export**: Excel, PDF

### 9.3 Integration Connector Health Report
**Purpose**: Historical health of external integrations
**Filters**: Date range, Connector
**Columns**: Connector, Date, Calls, Successes, Failures, Avg Response Time
**Export**: Excel, PDF

### 9.4 Failed API Requests Report
**Purpose**: Identify and debug API errors
**Filters**: Date range, Client, Error Code, Endpoint
**Columns**: Timestamp, Client, Endpoint, Status Code, Error, Request ID
**Export**: CSV, Excel

---

## 10. Error Handling

### 10.1 Authentication Errors
- Invalid API key: HTTP 401, `{"error": "invalid_api_key"}`
- Expired JWT: HTTP 401, `{"error": "token_expired"}` — client should re-authenticate
- Suspended client: HTTP 401, `{"error": "client_suspended"}`
- IP not whitelisted: HTTP 403, `{"error": "ip_not_allowed"}`

### 10.2 Authorization Errors
- Missing scope: HTTP 403, `{"error": "insufficient_scope", "required": "reports:read"}`
- Cross-party data access attempt: HTTP 403, `{"error": "access_denied"}`

### 10.3 Rate Limit Errors
- HTTP 429, `{"error": "rate_limit_exceeded", "retry_after": 45}`
- `Retry-After` header included

### 10.4 Validation Errors
- HTTP 422, structured error with field-level details:
```json
{
  "error": "validation_failed",
  "errors": [
    {"field": "result_value", "message": "Must be a number"},
    {"field": "test_code", "message": "Test code not found"}
  ]
}
```

### 10.5 Server Errors
- HTTP 500 with unique `request_id` for tracing
- Internal details never exposed in response
- Error logged with full context for debugging

---

## 11. Security Requirements

### 11.1 Transport Security
- HTTPS mandatory for all API endpoints (TLS 1.2+)
- HSTS header enforced
- Certificate pinning recommended for critical integrations
- HTTP requests redirected to HTTPS or rejected

### 11.2 API Key Security
- Keys generated with cryptographically secure random source (256-bit entropy)
- Stored as SHA-256 hash only — plain text never persisted
- Keys transmitted over HTTPS only
- Compromised keys revocable immediately

### 11.3 JWT Security
- Signed with RS256 (asymmetric) — private key on server, public key distributable
- Short expiry (1 hour default)
- Issued tokens contain: `jti` (unique token ID) for revocation support
- Token revocation list checked on each request

### 11.4 Webhook Security
- All webhook endpoints must use HTTPS
- Payload signed with HMAC-SHA256
- Receiver must verify signature before processing
- Secret rotation supported

### 11.5 Request Logging
- All API requests logged including IP, headers, response status
- Logs retained per data retention policy (default: 1 year)
- Log access restricted to System Administrator

---

## 12. Performance Requirements

### 12.1 Response Time
- Read endpoints (GET): < 300ms (P95)
- Write endpoints (POST/PUT): < 500ms (P95)
- Authentication (token issue): < 200ms
- Report download initiation: < 1 second

### 12.2 Throughput
- Sustain 500 API requests/second across all clients
- Webhook delivery queue: process 1,000 events/minute
- Instrument data ingestion: handle bursts of 200 records/second

### 12.3 Availability
- API uptime target: 99.9% (< 8.7 hours downtime/year)
- Rate limit counters: Redis-backed for sub-millisecond access
- Request log: Partitioned table for write performance

### 12.4 Log Retention
- API request logs: Retained 12 months online, archived thereafter
- Webhook delivery logs: Retained 6 months
- Authentication event logs: Retained 2 years (security requirement)

---

**End of Document**
