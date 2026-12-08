Run a full ticketing service desk with web UI, email, and data tables

https://n8nworkflows.xyz/workflows/run-a-full-ticketing-service-desk-with-web-ui--email--and-data-tables-22984


# Run a full ticketing service desk with web UI, email, and data tables

### 1. Workflow Overview

This workflow acts as a complete, lightweight ticketing service desk and REST API entirely contained within n8n. It is designed to support customer service operations by offering an interactive web user interface, secure authentication, full ticket lifecycle management (creation, listing, lookup, updating, messaging), administrative user controls, email dispatch capabilities, and a scheduled SLA monitoring mechanism.

The workflow logic is grouped into the following functional blocks:
- **1.1 Demo UI & Static Serving:** Serves the browser-based dashboard interface via a GET webhook.
- **1.2 Authentication:** Handles user logins, password verification, and session token generation/validation.
- **1.3 Ticket Management (CRUD):** Manages ticket creation, listing, individual retrieval, and updates via authenticated POST, GET, and PATCH webhooks.
- **1.4 Message Management:** Handles adding and listing threaded comments/messages on specific tickets.
- **1.5 Administration:** Provides admin-only user management endpoints for upserting and listing user accounts.
- **1.6 Notifications & SLA Monitoring:** Triggers automated SLA evaluation jobs on a schedule and manages secure outgoing email alerts.

---

### 2. Block-by-Block Analysis

#### 2.1 Demo UI & Static Serving
- **Overview:** Serves the frontend single-page application (SPA) HTML interface to users navigating to the base webhook endpoint.
- **Nodes Involved:** `Ticketing Demo UI Webhook`, `Render Ticketing Demo UI`, `Respond Ticketing Demo UI`.
- **Node Details:**
  - `Ticketing Demo UI Webhook`: Webhook (v2.1). Accepts GET requests on path `ticketing` with CORS allowed origins (`*`).
  - `Render Ticketing Demo UI`: Code (v2.2). Emits a self-contained HTML/CSS/JS payload string configured to communicate with the workflow's API endpoints.
  - `Respond Ticketing Demo UI`: Respond to Webhook (v1.5). Returns an HTTP 200 response with `Content-Type: text/html; charset=utf-8` and `Cache-Control: no-store`.

#### 2.2 Authentication
- **Overview:** Validates user credentials against stored database records, issues secure time-limited session tokens, and authenticates subsequent API requests using Bearer tokens.
- **Nodes Involved:** `Ticket Login Webhook`, `Normalize Login Request`, `Read Login User`, `Verify Username and Password`, `Credentials Valid?`, `Save Login Session`, `Build Login Success Response`, `Respond Login Success`, `Build Login Failure Response`, `Respond Login Failure` (plus duplicated session verification sub-chains across various API routes).
- **Node Details:**
  - `Ticket Login Webhook`: Webhook (v2.1). POST request on `ticketing/auth/login`.
  - `Normalize Login Request`: Code (v2.2). Sanitizes input payload for username and password fields.
  - `Read Login User`: Data Table (v1.1). Queries `ticketing_ticket_users` matching the provided username.
  - `Verify Username and Password`: Code (v2.2). Computes a hash of the input password and checks it against stored credentials and user status.
  - `Credentials Valid?`: If (v2.2). Branches execution based on successful authentication (`={{ $json.auth }}`).
  - `Save Login Session`: Data Table (v1.1). Upserts session tokens into `ticketing_ticket_sessions`.
  - `Build Login Success Response` / `Respond Login Success`: Formats an HTTP 200 payload containing the bearer token and user metadata.

#### 2.3 Ticket Management (CRUD)
- **Overview:** Exposes endpoints to create, list, retrieve, and patch tickets while verifying authorization headers against active sessions and writing audit logs.
- **Nodes Involved:** `Create Ticket Webhook`, `List Tickets Webhook`, `Get Ticket Webhook`, `Update Ticket Webhook`, and their respective authorization readers, verifiers, data table operations, and auditors.
- **Node Details:**
  - `Create Ticket Webhook`: Webhook (v2.1). Accepts POST requests on `ticketing/tickets`.
  - `Prepare New Ticket`: Code (v2.2). Generates unique ticket IDs (`HT-...`), sets default statuses to `open`, and stamps creation dates.
  - `Save Ticket`: Data Table (v1.1). Writes ticket payloads to `ticketing_tickets`.
  - `Prepare Ticket Audit` / `Save Ticket Audit`: Code and Data Table nodes that log initial ticket creation events into `ticketing_ticket_audit`.
  - `List Tickets Webhook` / `Get Ticket Webhook` / `Update Ticket Webhook`: Webhooks handling GET (`ticketing/tickets`, `ticketing/tickets/:ticket_id`) and PATCH (`ticketing/tickets/:ticket_id`) requests.

#### 2.4 Message Management
- **Overview:** Allows users to append comments or internal notes to tickets and retrieve threaded message history.
- **Nodes Involved:** `Add Message Webhook`, `List Ticket Messages Webhook`, `Prepare Ticket Message`, `Save Ticket Message`, `Prepare Message Audit`, `Save Message Audit`, `Build Message Response`, `Respond Message Added`, `Read Ticket Messages`, `Build Messages Response`, `Respond Ticket Messages`.
- **Node Details:**
  - `Add Message Webhook`: Webhook (v2.1). POST requests on `ticketing/tickets/:ticket_id/messages`.
  - `Prepare Ticket Message`: Code (v2.2). Generates unique message IDs (`MSG-...`), assigns sender roles, and timestamps entries.
  - `Save Ticket Message`: Data Table (v1.1). Stores messages in `ticketing_ticket_messages`.
  - `List Ticket Messages Webhook`: Webhook (v2.1). GET requests on `ticketing/tickets/:ticket_id/messages`.

#### 2.5 Administration
- **Overview:** Provides restricted endpoints allowing administrators to list existing accounts and upsert user profiles or team agents.
- **Nodes Involved:** `Admin User Save Webhook`, `Admin Users List Webhook`, `Prepare Admin User`, `Upsert Ticket User`, `Read Ticket Users`, and associated authorization blocks.
- **Node Details:**
  - `Admin User Save Webhook`: Webhook (v2.1). POST requests on `ticketing/admin/users`.
  - `Prepare Admin User`: Code (v2.2). Hashes passwords and validates user roles (`admin`, `agent`, `requester`) and status fields.
  - `Upsert Ticket User`: Data Table (v1.1). Updates or inserts user entries into `ticketing_ticket_users` matched by username.

#### 2.6 Notifications & SLA Monitoring
- **Overview:** Executes periodic background checks on SLAs and handles outbound email notifications via SMTP.
- **Nodes Involved:** `SLA Monitor Schedule`, `Run SLA Monitor`, `Ticket Email Webhook`, `Send Ticket Email`.
- **Node Details:**
  - `SLA Monitor Schedule`: Schedule Trigger (v1.4). Triggers every 15 minutes.
  - `Run SLA Monitor`: HTTP Request (v4.5). Calls the external or internal job endpoint (`/jobs/sla`) using HTTP Header Authentication.
  - `Ticket Email Webhook`: Webhook (v2.1). Secure webhook on `ticketing-email-secure` protected by Header Authentication.
  - `Send Ticket Email`: Email Send (v2.1). Dispatches emails via configured SMTP credentials.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Add Message Webhook | n8n-nodes-base.webhook | Endpoint for adding messages | None | Auth g7hi - Read Authorization | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Prepare Ticket Message | n8n-nodes-base.code | Generates message metadata | Auth g7hi - Authorized? | Save Ticket Message | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Save Ticket Message | n8n-nodes-base.dataTable | Stores message in database | Prepare Ticket Message | Prepare Message Audit | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Build Message Response | n8n-nodes-base.code | Formats success payload | Save Message Audit | Respond Message Added | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Respond Message Added | n8n-nodes-base.respondToWebhook | HTTP 201 response | Build Message Response | None | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Prepare Message Audit | n8n-nodes-base.code | Prepares audit record | Save Ticket Message | Save Message Audit | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Save Message Audit | n8n-nodes-base.dataTable | Writes audit record | Prepare Message Audit | Build Message Response | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Auth g7hi - Read Authorization | n8n-nodes-base.code | Extracts Bearer token | Add Message Webhook | Auth g7hi - Read Session | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Auth g7hi - Read Session | n8n-nodes-base.dataTable | Queries active sessions | Auth g7hi - Read Authorization | Auth g7hi - Verify Session | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Auth g7hi - Verify Session | n8n-nodes-base.code | Validates token expiry | Auth g7hi - Read Session | Auth g7hi - Authorized? | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Auth g7hi - Authorized? | n8n-nodes-base.if | Branching based on auth | Auth g7hi - Verify Session | Prepare Ticket Message, Auth g7hi - Unauthorized Response | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Auth g7hi - Unauthorized Response | n8n-nodes-base.code | Formats 401 error | Auth g7hi - Authorized? | Auth g7hi - Respond Unauthorized | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Auth g7hi - Respond Unauthorized | n8n-nodes-base.respondToWebhook | HTTP 401 response | Auth g7hi - Unauthorized Response | None | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Annotation 1 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 06 - Message API: Add Message<br><br>Adds a message to an existing ticket and records an audit event. |
| Admin User Save Webhook | n8n-nodes-base.webhook | Endpoint for saving users | None | Auth admin-save - Read Authorization | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Auth admin-save - Read Authorization | n8n-nodes-base.code | Extracts Bearer token | Admin User Save Webhook | Auth admin-save - Read Session | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Auth admin-save - Read Session | n8n-nodes-base.dataTable | Queries session table | Auth admin-save - Read Authorization | Auth admin-save - Verify Admin | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Auth admin-save - Verify Admin | n8n-nodes-base.code | Checks admin role | Auth admin-save - Read Session | Admin Save Authorized? | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Admin Save Authorized? | n8n-nodes-base.if | Branching based on admin check | Auth admin-save - Verify Admin | Prepare Admin User, Admin Save Unauthorized | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Prepare Admin User | n8n-nodes-base.code | Hashes password & validates | Admin Save Authorized? | Valid User? | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Valid User? | n8n-nodes-base.if | Branching based on user validity | Prepare Admin User | Upsert Ticket User, Invalid Admin User | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Upsert Ticket User | n8n-nodes-base.dataTable | Saves user to database | Valid User? | Build Admin User Response | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Build Admin User Response | n8n-nodes-base.code | Formats success response | Upsert Ticket User | Respond Admin User Saved | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Respond Admin User Saved | n8n-nodes-base.respondToWebhook | HTTP 201 response | Build Admin User Response | None | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Invalid Admin User | n8n-nodes-base.code | Formats validation error | Valid User? | Respond Invalid Admin User | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Respond Invalid Admin User | n8n-nodes-base.respondToWebhook | HTTP 400 response | Invalid Admin User | None | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Admin Save Unauthorized | n8n-nodes-base.code | Formats 403 error | Admin Save Authorized? | Respond Admin Save Unauthorized | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Respond Admin Save Unauthorized | n8n-nodes-base.respondToWebhook | HTTP 403 response | Admin Save Unauthorized | None | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Annotation 2 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 09 - Admin API: Save User<br><br><br>Creates or updates a ticket user or support agent.<br><br> |
| Admin Users List Webhook | n8n-nodes-base.webhook | Endpoint for listing users | None | Auth admin-list - Read Authorization | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Auth admin-list - Read Authorization | n8n-nodes-base.code | Extracts Bearer token | Admin Users List Webhook | Auth admin-list - Read Session | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Auth admin-list - Read Session | n8n-nodes-base.dataTable | Queries session table | Auth admin-list - Read Authorization | Auth admin-list - Verify Admin | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Auth admin-list - Verify Admin | n8n-nodes-base.code | Checks admin role | Auth admin-list - Read Session | Admin Authorized? | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Admin Authorized? | n8n-nodes-base.if | Branching based on admin check | Auth admin-list - Verify Admin | Read Ticket Users, Admin Users Unauthorized | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Read Ticket Users | n8n-nodes-base.dataTable | Fetches all users | Admin Authorized? | Build Users Response | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Build Users Response | n8n-nodes-base.code | Formats user list payload | Read Ticket Users | Respond Admin Users | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Respond Admin Users | n8n-nodes-base.respondToWebhook | HTTP 200 response | Build Users Response | None | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Admin Users Unauthorized | n8n-nodes-base.code | Formats 403 error | Admin Authorized? | Respond Admin Users Unauthorized | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Respond Admin Users Unauthorized | n8n-nodes-base.respondToWebhook | HTTP 403 response | Admin Users Unauthorized | None | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Annotation 3 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 08 - Admin API: List Users<br><br>Lists all ticket users and support agents.<br><br> |
| Create Ticket Webhook | n8n-nodes-base.webhook | Endpoint for creating tickets | None | Auth Pu7u - Read Authorization | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Prepare New Ticket | n8n-nodes-base.code | Generates ticket record | Auth Pu7u - Authorized? | Save Ticket | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Save Ticket | n8n-nodes-base.dataTable | Saves ticket to database | Prepare New Ticket | Prepare Ticket Audit | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Build Create Response | n8n-nodes-base.code | Formats success payload | Save Ticket Audit | Respond Ticket Created | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Respond Ticket Created | n8n-nodes-base.respondToWebhook | HTTP 201 response | Build Create Response | None | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Prepare Ticket Audit | n8n-nodes-base.code | Prepares creation audit | Save Ticket | Save Ticket Audit | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Save Ticket Audit | n8n-nodes-base.dataTable | Writes audit record | Prepare Ticket Audit | Build Create Response | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Auth Pu7u - Read Authorization | n8n-nodes-base.code | Extracts Bearer token | Create Ticket Webhook | Auth Pu7u - Read Session | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Auth Pu7u - Read Session | n8n-nodes-base.dataTable | Queries session table | Auth Pu7u - Read Authorization | Auth Pu7u - Verify Session | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Auth Pu7u - Verify Session | n8n-nodes-base.code | Validates session token | Auth Pu7u - Read Session | Auth Pu7u - Authorized? | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Auth Pu7u - Authorized? | n8n-nodes-base.if | Branching based on auth | Auth Pu7u - Verify Session | Prepare New Ticket, Auth Pu7u - Unauthorized Response | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Auth Pu7u - Unauthorized Response | n8n-nodes-base.code | Formats 401 error | Auth Pu7u - Authorized? | Auth Pu7u - Respond Unauthorized | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Auth Pu7u - Respond Unauthorized | n8n-nodes-base.respondToWebhook | HTTP 401 response | Auth Pu7u - Unauthorized Response | None | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Annotation 4 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 02 - Ticket API: Create Ticket<br>:<br>Creates a new ticket and records an audit event. |
| Ticketing Demo UI Webhook | n8n-nodes-base.webhook | Endpoint serving web UI | None | Render Ticketing Demo UI | ## 10 - Demo UI: Ticketing Dashboard<br><br>Serves the browser-based ticketing dashboard. |
| Render Ticketing Demo UI | n8n-nodes-base.code | Generates HTML/JS frontend | Ticketing Demo UI Webhook | Respond Ticketing Demo UI | ## 10 - Demo UI: Ticketing Dashboard<br><br>Serves the browser-based ticketing dashboard. |
| Respond Ticketing Demo UI | n8n-nodes-base.respondToWebhook | HTTP 200 HTML response | Render Ticketing Demo UI | None | ## 10 - Demo UI: Ticketing Dashboard<br><br>Serves the browser-based ticketing dashboard. |
| Annotation 5 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 10 - Demo UI: Ticketing Dashboard<br><br>Serves the browser-based ticketing dashboard. |
| Ticket Email Webhook | n8n-nodes-base.webhook | Secure email trigger | None | Send Ticket Email | ## 11 - Notifications: Send Ticket Email<br><br>Sends ticket-related email notifications.<br><br><br><br><br><br><br><br>1. Select an SMTP credential.<br>2. Set the sender address.<br>3. Configure the recipient, subject, and message fields.<br>4. Test the email webhook with a sample request.<br>5. Keep credentials private and never include them in exported workflow JSON. |
| Send Ticket Email | n8n-nodes-base.emailSend | Sends email via SMTP | Ticket Email Webhook | None | ## 11 - Notifications: Send Ticket Email<br><br>Sends ticket-related email notifications.<br><br><br><br><br><br><br><br>1. Select an SMTP credential.<br>2. Set the sender address.<br>3. Configure the recipient, subject, and message fields.<br>4. Test the email webhook with a sample request.<br>5. Keep credentials private and never include them in exported workflow JSON. |
| Annotation 6 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 11 - Notifications: Send Ticket Email<br><br>Sends ticket-related email notifications.<br><br><br><br><br><br><br><br>1. Select an SMTP credential.<br>2. Set the sender address.<br>3. Configure the recipient, subject, and message fields.<br>4. Test the email webhook with a sample request.<br>5. Keep credentials private and never include them in exported workflow JSON. |
| Get Ticket Webhook | n8n-nodes-base.webhook | Endpoint for single ticket | None | Auth Ww0j - Read Authorization | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| Read Ticket | n8n-nodes-base.dataTable | Fetches specific ticket | Auth Ww0j - Authorized? | Build Ticket Detail Response | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| Build Ticket Detail Response | n8n-nodes-base.code | Formats ticket response | Read Ticket | Respond Ticket Detail | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| Respond Ticket Detail | n8n-nodes-base.respondToWebhook | HTTP 200 response | Build Ticket Detail Response | None | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| Auth Ww0j - Read Authorization | n8n-nodes-base.code | Extracts Bearer token | Get Ticket Webhook | Auth Ww0j - Read Session | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| Auth Ww0j - Read Session | n8n-nodes-base.dataTable | Queries session table | Auth Ww0j - Read Authorization | Auth Ww0j - Verify Session | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| Auth Ww0j - Verify Session | n8n-nodes-base.code | Validates session token | Auth Ww0j - Read Session | Auth Ww0j - Authorized? | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| Auth Ww0j - Authorized? | n8n-nodes-base.if | Branching based on auth | Auth Ww0j - Verify Session | Read Ticket, Auth Ww0j - Unauthorized Response | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| Auth Ww0j - Unauthorized Response | n8n-nodes-base.code | Formats 401 error | Auth Ww0j - Authorized? | Auth Ww0j - Respond Unauthorized | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| Auth Ww0j - Respond Unauthorized | n8n-nodes-base.respondToWebhook | HTTP 401 response | Auth Ww0j - Unauthorized Response | None | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| Annotation 7 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 04 - Ticket API: Get Ticket<br><br>Retrieves one ticket by its ticket ID.<br><br> |
| List Ticket Messages Webhook | n8n-nodes-base.webhook | Endpoint for listing messages | None | Auth 4pZo - Read Authorization | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| Read Ticket Messages | n8n-nodes-base.dataTable | Fetches messages | Auth 4pZo - Authorized? | Build Messages Response | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| Build Messages Response | n8n-nodes-base.code | Formats message list | Read Ticket Messages | Respond Ticket Messages | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| Respond Ticket Messages | n8n-nodes-base.respondToWebhook | HTTP 200 response | Build Messages Response | None | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| Auth 4pZo - Read Authorization | n8n-nodes-base.code | Extracts Bearer token | List Ticket Messages Webhook | Auth 4pZo - Read Session | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| Auth 4pZo - Read Session | n8n-nodes-base.dataTable | Queries session table | Auth 4pZo - Read Authorization | Auth 4pZo - Verify Session | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| Auth 4pZo - Verify Session | n8n-nodes-base.code | Validates session token | Auth 4pZo - Read Session | Auth 4pZo - Authorized? | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| Auth 4pZo - Authorized? | n8n-nodes-base.if | Branching based on auth | Auth 4pZo - Verify Session | Read Ticket Messages, Auth 4pZo - Unauthorized Response | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| Auth 4pZo - Unauthorized Response | n8n-nodes-base.code | Formats 401 error | Auth 4pZo - Authorized? | Auth 4pZo - Respond Unauthorized | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| Auth 4pZo - Respond Unauthorized | n8n-nodes-base.respondToWebhook | HTTP 401 response | Auth 4pZo - Unauthorized Response | None | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| Annotation 8 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 07 - Message API: List Messages<br><br>Returns all messages for a specific ticket.<br><br> |
| List Tickets Webhook | n8n-nodes-base.webhook | Endpoint for ticket list | None | Auth Pogo - Read Authorization | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Read Tickets | n8n-nodes-base.dataTable | Fetches all tickets | Auth Pogo - Authorized? | Build Ticket List Response | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Build Ticket List Response | n8n-nodes-base.code | Formats ticket list | Read Tickets | Respond Ticket List | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Respond Ticket List | n8n-nodes-base.respondToWebhook | HTTP 200 response | Build Ticket List Response | None | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Auth Pogo - Read Authorization | n8n-nodes-base.code | Extracts Bearer token | List Tickets Webhook | Auth Pogo - Read Session | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Auth Pogo - Read Session | n8n-nodes-base.dataTable | Queries session table | Auth Pogo - Read Authorization | Auth Pogo - Verify Session | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Auth Pogo - Verify Session | n8n-nodes-base.code | Validates session token | Auth Pogo - Read Session | Auth Pogo - Authorized? | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Auth Pogo - Authorized? | n8n-nodes-base.if | Branching based on auth | Auth Pogo - Verify Session | Read Tickets, Auth Pogo - Unauthorized Response | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Auth Pogo - Unauthorized Response | n8n-nodes-base.code | Formats 401 error | Auth Pogo - Authorized? | Auth Pogo - Respond Unauthorized | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Auth Pogo - Respond Unauthorized | n8n-nodes-base.respondToWebhook | HTTP 401 response | Auth Pogo - Unauthorized Response | None | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Annotation 9 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 03 - Ticket API: List Tickets<br><br>Returns the available ticket records. |
| Ticket Login Webhook | n8n-nodes-base.webhook | Endpoint for user login | None | Normalize Login Request | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| Normalize Login Request | n8n-nodes-base.code | Parses login payload | Ticket Login Webhook | Read Login User | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| Read Login User | n8n-nodes-base.dataTable | Fetches user record | Normalize Login Request | Verify Username and Password | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| Verify Username and Password | n8n-nodes-base.code | Verifies credentials | Read Login User | Credentials Valid? | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| Credentials Valid? | n8n-nodes-base.if | Branching based on login | Verify Username and Password | Save Login Session, Build Login Failure Response | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| Save Login Session | n8n-nodes-base.dataTable | Stores session token | Credentials Valid? | Build Login Success Response | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| Build Login Success Response | n8n-nodes-base.code | Formats success token | Save Login Session | Respond Login Success | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| Respond Login Success | n8n-nodes-base.respondToWebhook | HTTP 200 response | Build Login Success Response | None | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| Build Login Failure Response | n8n-nodes-base.code | Formats login error | Credentials Valid? | Respond Login Failure | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| Respond Login Failure | n8n-nodes-base.respondToWebhook | HTTP 401 response | Build Login Failure Response | None | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| Annotation 10 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 01 - Authentication: User Login<br><br>Validates user credentials and creates a time-limited session. |
| SLA Monitor Schedule | n8n-nodes-base.scheduleTrigger | Triggers SLA check every 15m | None | Run SLA Monitor | ## 12 - SLA Monitor: Scheduled Check<br><br>Runs the SLA monitoring job on a fixed schedule. |
| Run SLA Monitor | n8n-nodes-base.httpRequest | Calls SLA job endpoint | SLA Monitor Schedule | None | ## 12 - SLA Monitor: Scheduled Check<br><br>Runs the SLA monitoring job on a fixed schedule. |
| Update Ticket Webhook | n8n-nodes-base.webhook | Endpoint for ticket updates | None | Auth shux - Read Authorization | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Prepare Ticket Update | n8n-nodes-base.code | Prepares update payload | Auth shux - Authorized? | Update Ticket Row | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Update Ticket Row | n8n-nodes-base.dataTable | Updates ticket record | Prepare Ticket Update | Prepare Update Audit | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Build Update Response | n8n-nodes-base.code | Formats update response | Save Update Audit | Respond Ticket Updated | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Respond Ticket Updated | n8n-nodes-base.respondToWebhook | HTTP 200 response | Build Update Response | None | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Prepare Update Audit | n8n-nodes-base.code | Prepares update audit | Update Ticket Row | Save Update Audit | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Save Update Audit | n8n-nodes-base.dataTable | Writes update audit | Prepare Update Audit | Build Update Response | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Auth shux - Read Authorization | n8n-nodes-base.code | Extracts Bearer token | Update Ticket Webhook | Auth shux - Read Session | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Auth shux - Read Session | n8n-nodes-base.dataTable | Queries session table | Auth shux - Read Authorization | Auth shux - Verify Session | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Auth shux - Verify Session | n8n-nodes-base.code | Validates session token | Auth shux - Read Session | Auth shux - Authorized? | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Auth shux - Authorized? | n8n-nodes-base.if | Branching based on auth | Auth shux - Verify Session | Prepare Ticket Update, Auth shux - Unauthorized Response | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Auth shux - Unauthorized Response | n8n-nodes-base.code | Formats 401 error | Auth shux - Authorized? | Auth shux - Respond Unauthorized | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Auth shux - Respond Unauthorized | n8n-nodes-base.respondToWebhook | HTTP 401 response | Auth shux - Unauthorized Response | None | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Annotation 12 | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 05 - Ticket API: Update Ticket<br><br>Updates ticket status, priority, assignee, tags, and category.<br><br> |
| Sticky Note2 | n8n-nodes-base.stickyNote | Data Table Schema info | None | None | ## Data Table Schema<br><br><br>The workflow uses five CSV table templates. Download the files from the shared Google Drive folder:<br><br>https://drive.google.com/drive/folders/1UY14yUlsv--bqpu0O_9RW71U2-pSbKiN?usp=sharing<br><br>Included files:<br>- ticketing_tickets.csv<br>- ticketing_ticket_messages.csv<br>- ticketing_ticket_audit.csv<br>- ticketing_ticket_sessions.csv<br>- ticketing_ticket_users.csv<br><br>Import the files into your preferred data table or database provider and keep the column names unchanged. The templates contain headers only and no sample or personal data. |
| Sticky Note3 | n8n-nodes-base.stickyNote | Setup and overview info | None | None | ### HOW IT WORKS<br><br>This workflow provides a modular ticketing service desk. It exposes webhook endpoints for user login, ticket creation, ticket listing, ticket lookup, ticket updates, ticket messages, and administrator user management. It also serves a browser-based demo interface, sends optional ticket email notifications, and runs a scheduled SLA check. Data is stored in five n8n Data Tables for tickets, messages, audit events, sessions, and users.<br><br>### HOW TO SETUP<br><br>Import the workflow into a fresh n8n workflow. Create the five Data Tables with the exact names and columns shown in the Data Table Schema note. Download the CSV templates from the public link included in that note. Replace the YOUR_API_HOST placeholder in the demo UI and SLA request with your own webhook base URL. Configure authentication where required. If email notifications are needed, select your SMTP credential and configure the Email Send node after import. Test login, ticket creation, ticket retrieval, updates, messages, admin access, the demo UI, email delivery, and the scheduled SLA request before activation. Keep credentials out of exported JSON.<br><br>### CUSTOMIZATION<br><br>Adjust ticket fields, categories, priorities, statuses, roles, SLA intervals, and notification content for your support process. Add backend endpoints for reporting, attachments, or password recovery if those features are enabled in the demo UI. |
| Annotation | n8n-nodes-base.stickyNote | Visual grouping note | None | None | ## 12 - SLA Monitor: Scheduled Check<br><br>Runs the SLA monitoring job on a fixed schedule. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Data Tables:** Create five n8n Data Tables with the exact names: `ticketing_tickets`, `ticketing_ticket_messages`, `ticketing_ticket_audit`, `ticketing_ticket_users`, and `ticketing_ticket_sessions`. Ensure schema columns match the field mappings described in the workflow nodes (e.g., `ticket_id`, `session_token`, `user_id`, `message_id`, `audit_id`).
2. **Add Initial Admin User:** Insert an initial admin user row into `ticketing_ticket_users` (e.g., username `admin`, appropriate password hash, role `admin`, and status `active`).
3. **Configure Webhook Endpoints:** Create Webhook nodes for each required route:
   - `GET /ticketing` (UI rendering)
   - `POST /ticketing/auth/login` (Authentication)
   - `POST /ticketing/tickets` and `GET /ticketing/tickets` (Ticket Creation and Listing)
   - `GET /ticketing/tickets/:ticket_id` and `PATCH /ticketing/tickets/:ticket_id` (Ticket Lookup and Updates)
   - `POST /ticketing/tickets/:ticket_id/messages` and `GET /ticketing/tickets/:ticket_id/messages` (Messaging)
   - `POST /ticketing/admin/users` and `GET /ticketing/admin/users` (User Management)
   - `POST /ticketing-email-secure` (Secure Email Trigger)
4. **Build Authorization Sub-chains:** For all protected endpoints, attach a Code node to extract the Bearer token from the `Authorization` header, query `ticketing_ticket_sessions`, evaluate token validity in a subsequent Code node, and branch using an If node to either proceed with execution or return an HTTP 401/403 response.
5. **Implement Core Logic Nodes:** Add Code nodes to format payloads, generate unique identifiers (`HT-...`, `MSG-...`, `AUD-...`, `HTS-...`), and manage data table operations (`get`, `upsert`, `update`).
6. **Set Up Scheduled SLA & Email Notifications:**
   - Create a Schedule Trigger set to run every 15 minutes, connected to an HTTP Request node pointing to `/jobs/sla` using Header Authentication.
   - Configure the Email Send node with valid SMTP credentials and connect it to the `ticketing-email-secure` webhook.
7. **Configure Demo UI:** Update the `Render Ticketing Demo UI` code node to replace all `YOUR_API_HOST` placeholders with your actual n8n webhook base URL.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| CSV Table Templates for Data Tables | [Google Drive Templates Folder](https://drive.google.com/drive/folders/1UY14yUlsv--bqpu0O_9RW71U2-pSbKiN?usp=sharing) |