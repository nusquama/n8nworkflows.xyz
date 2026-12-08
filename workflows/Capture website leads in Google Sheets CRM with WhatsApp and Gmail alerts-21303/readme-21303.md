Capture website leads in Google Sheets CRM with WhatsApp and Gmail alerts

https://n8nworkflows.xyz/workflows/capture-website-leads-in-google-sheets-crm-with-whatsapp-and-gmail-alerts-21303


# Capture website leads in Google Sheets CRM with WhatsApp and Gmail alerts

### 1. Workflow Overview

This workflow is designed to automate lead capture from website form submissions, manage data validation and normalization, store valid entries in a Google Sheets CRM, and distribute instant alerts to a sales team via WhatsApp. It includes resilient retry mechanisms and a comprehensive error-handling system that escalates failures via Gmail with an operational WhatsApp fallback.

The system logic is divided into five operational blocks:
- **1.1 Input Reception & Configuration:** Receives HTTP POST payloads from website form endpoints and loads environment/config parameters.
- **1.2 Validation, Normalization & Routing:** Validates required schemas, normalizes phone numbers and names, detects hidden honeypot spam fields, and routes submissions conditionally (Spam, Invalid, Valid, or Unexpected failure).
- **1.3 CRM Persistence & Retry Loop:** Appends valid lead records into a Google Sheets CRM with a custom exponential backoff loop to manage temporary API outages, responding with HTTP 200 or 202 (degraded mode) accordingly.
- **1.4 Multi-Recipient WhatsApp Alerting:** Constructs formatted lead notification messages, fans them out across multiple sales targets independently, manages delivery retries, and updates the CRM status upon successful dispatch.
- **1.5 Automated Error Handling & Escalation:** Listens for execution failures or critical escalation nodes, standardizes incident metadata, dispatches primary HTML alerts via Gmail, and executes an emergency WhatsApp escalation if email delivery fails.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** Establishes the entry point for incoming website form data and initializes configuration parameters utilized downstream for validation and alert distribution.
- **Nodes Involved:** `Lead Form Webhook`, `Config`.
- **Node Details:**
  - **Lead Form Webhook**
    - *Type and Technical Role:* `n8n-nodes-base.webhook`. Acts as a public HTTP POST endpoint (`/lead-capture`) configured to use an explicit response node (`responseMode = 'responseNode'`).
    - *Configuration Choices:* Method set to `POST`, path set to `lead-capture`.
    - *Key Expressions or Variables:* None.
    - *Input/Output Connections:* Input: None (Trigger). Output: Connects to `Config`.
    - *Version-Specific Requirements:* Version 2.
    - *Edge Cases/Failure Types:* Network timeouts, malformed headers, or excessive payload sizes.
  - **Config**
    - *Type and Technical Role:* `n8n-nodes-base.set`. Stores static operational parameters.
    - *Configuration Choices:* Manual assignment mode.
    - *Key Expressions or Variables:* Defines `sales_whatsapp_numbers` (comma-separated string), `default_country_code`, `crm_url`, and `max_attempts` (numeric value set to 3).
    - *Input/Output Connections:* Input: `Lead Form Webhook`. Output: Connects to `Validate & Normalize Lead`.
    - *Version-Specific Requirements:* Version 3.4.
    - *Edge Cases/Failure Types:* Empty or misformatted configuration strings.

#### 2.2 Validation, Normalization & Routing
- **Overview:** Cleans form inputs, parses international phone numbers, checks for hidden spam vectors (honeypots), and directs traffic depending on validation health.
- **Nodes Involved:** `Validate & Normalize Lead`, `Route Submission`, `Respond 200 · Spam Ignored`, `Respond 400 · Invalid Lead`, `Respond 500 · Validation Crashed`, `Escalate · Validation Crashed`.
- **Node Details:**
  - **Validate & Normalize Lead**
    - *Type and Technical Role:* `n8n-nodes-base.set`. Executes an inline JavaScript block to normalize raw fields and construct a comprehensive validation contract object (`result`).
    - *Configuration Choices:* Manual mode.
    - *Key Expressions or Variables:* Uses `$('Lead Form Webhook').first().json.body` and `$('Config').first().json`. Sanitizes phone numbers by stripping non-digit characters, replacing leading zeros with the default country code, and extracts UTM tracking parameters. Computes unique identifiers (`LEAD-YYYYMMDD-HHMMSS-[Execution ID]`).
    - *Input/Output Connections:* Input: `Config`. Output: Connects to `Route Submission`.
    - *Version-Specific Requirements:* Version 3.4.
    - *Edge Cases/Failure Types:* Unhandled JavaScript exceptions within the IIFE (handled via expression nullification resulting in the fallback route).
  - **Route Submission**
    - *Type and Technical Role:* `n8n-nodes-base.switch`. Evaluates the `result` object properties (`is_spam`, `valid`) to branch execution.
    - *Configuration Choices:* Three explicit conditional rules (`Spam`, `Invalid`, `Valid`) and a fallback output (`Unexpected`).
    - *Key Expressions or Variables:* `={{ $json.result?.is_spam === true }}`, `={{ $json.result?.valid === false }}`, `={{ $json.result?.valid === true }}`.
    - *Input/Output Connections:* Input: `Validate & Normalize Lead`. Outputs: `Respond 200 · Spam Ignored`, `Respond 400 · Invalid Lead`, `Append Lead to CRM`, `Respond 500 · Validation Crashed`.
    - *Version-Specific Requirements:* Version 3.2.
    - *Edge Cases/Failure Types:* Schema property mismatch.
  - **Respond 200 · Spam Ignored**
    - *Type and Technical Role:* `n8n-nodes-base.respondToWebhook`. Returns a standard success payload to bots without saving data.
    - *Configuration Choices:* HTTP 200 status code, JSON response body (`{ status: 'received' }`).
    - *Input/Output Connections:* Input: `Route Submission` (Spam). Output: None (Terminal).
    - *Version-Specific Requirements:* Version 1.1.
  - **Respond 400 · Invalid Lead**
    - *Type and Technical Role:* `n8n-nodes-base.respondToWebhook`. Returns a client validation error payload containing specific field failure details.
    - *Configuration Choices:* HTTP 400 status code, JSON response mapping `$json.result.errors`.
    - *Input/Output Connections:* Input: `Route Submission` (Invalid). Output: None (Terminal).
    - *Version-Specific Requirements:* Version 1.1.
  - **Respond 500 · Validation Crashed**
    - *Type and Technical Role:* `n8n-nodes-base.respondToWebhook`. Returns a sanitized generic internal server error.
    - *Configuration Choices:* HTTP 500 status code.
    - *Input/Output Connections:* Input: `Route Submission` (Unexpected). Output: Connects to `Escalate · Validation Crashed`.
    - *Version-Specific Requirements:* Version 1.1.
  - **Escalate · Validation Crashed**
    - *Type and Technical Role:* `n8n-nodes-base.stopAndError`. Forces execution termination with a formatted critical string to trigger the error handler.
    - *Configuration Choices:* Custom error message template string prefixed with `[CRITICAL]`.
    - *Input/Output Connections:* Input: `Respond 500 · Validation Crashed`. Output: None (Triggers Error Workflow).
    - *Version-Specific Requirements:* Version 1.
  
#### 2.3 CRM Persistence & Retry Loop
- **Overview:** Writes valid lead payloads to Google Sheets and manages error recovery using a custom backoff and retry-counting loop.
- **Nodes Involved:** `Append Lead to CRM`, `Respond 200 · Lead Captured`, `CRM Retry · Count Attempt`, `CRM Retry · Attempts Left?`, `CRM Retry · Backoff`, `Flag CRM Failure`, `Respond 202 · Accepted (CRM Degraded)`.
- **Node Details:**
  - **Append Lead to CRM**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets`. Appends a new row to the target Google Sheet.
    - *Configuration Choices:* Operation: `append`, sheet name: `Leads`, document ID reference, cell format: `RAW`. Error handling set to continue on error output (`onError: continueErrorOutput`).
    - *Key Expressions or Variables:* Maps columns explicitly to `Validate & Normalize Lead` properties (Name, Email, Phone, Company, Message, Source, UTM variables, Lead ID, and initial `Alert Status` set to `PENDING`).
    - *Input/OutputConnections:* Input: `Route Submission` (Valid) and `CRM Retry · Backoff`. Outputs: `Respond 200 · Lead Captured` (Success) and `CRM Retry · Count Attempt` (Error output).
    - *Version-Specific Requirements:* Version 4.5.
    - *Edge Cases/Failure Types:* Rate limiting, invalid document ID, or network timeouts.
  - **Respond 200 · Lead Captured**
    - *Type and Technical Role:* `n8n-nodes-base.respondToWebhook`. Responds to the caller indicating successful CRM persistence.
    - *Configuration Choices:* HTTP 200 status code.
    - *Input/Output Connections:* Input: `Append Lead to CRM`. Output: Connects to `Build WhatsApp Alert`.
    - *Version-Specific Requirements:* Version 1.1.
  - **CRM Retry · Count Attempt**
    - *Type and Technical Role:* `n8n-nodes-base.set`. Increments the tracking property `_crm_attempt`.
    - *Configuration Choices:* Manual mode, includes other input fields.
    - *KeyExpressions or Variables:* `={{ ($json._crm_attempt ?? 1) + 1 }}`.
    - *Input/Output Connections:* Input: `Append Lead to CRM` (Error output). Output: Connects to `CRM Retry · Attempts Left?`.
    - *Version-Specific Requirements:* Version 3.4.
  - **CRM Retry · Attempts Left?**
    - *Type and Technical Role:* `n8n-nodes-base.if`. Evaluates if the current attempt number is within the `max_attempts` threshold.
    - *Configuration Choices:* Strict type validation.
    - *Key Expressions or Variables:* `={{ $json._crm_attempt <= $('Config').first().json.max_attempts }}`.
    - *Input/Output Connections:* Input: `CRM Retry · Count Attempt`. Outputs: `CRM Retry · Backoff` (True) and `Flag CRM Failure` (False).
    - *Version-Specific Requirements:* Version 2.2.
  - **CRM Retry · Backoff**
    - *Type and Technical Role:* `n8n-nodes-base.wait`. Pauses execution execution time based on an exponential progression.
    - *Configuration Choices:* Unit: seconds.
    - *Key Expressions or Variables:* `={{ Math.pow(2, $json._crm_attempt - 1) }}`.
    - *Input/Output Connections:* Input: `CRM Retry Attempts Left?` (True). Output: Connects to `Append Lead to CRM`.
    - *Version-Specific Requirements:* Version 1.1.
  - **Flag CRM Failure**
    - *Type and Technical Role:* `n8n-nodes-base.set`. Marks state variables indicating CRM write failure after retries are exhausted.
    - *Configuration Choices:* Manual mode. Assigns `crm_saved = false`.
    - *Input/Output Connections:* Input: `CRM Retry · Attempts Left?` (False). Output: Connects to `Respond 202 · Accepted (CRM Degraded)`.
    - *Version-Specific Requirements:* Version 3.4.
  - **Respond 202 · Accepted (CRM Degraded)**
    - *Type and Technical Role:* `n8n-nodes-base.respondToWebhook`. Returns a 202 HTTP status when the CRM write fails, ensuring the visitor is not exposed to an error while processing continues.
    - *Configuration Choices:* HTTP 202 status code.
    - *Input/Output Connections:* Input: `Flag CRM Failure`. Output: Connects to `Build WhatsApp Alert`.
    - *Version-Specific Requirements:* Version 1.1.

#### 2.4 Multi-Recipient WhatsApp Alerting
- **Overview:** Formats lead data into an informational message, distributes it across multiple recipient numbers, handles independent retry loops for failed sends, and updates the CRM once delivery succeeds.
- **Nodes Involved:** `Build WhatsApp Alert`, `Any Recipients?`, `Escalate · No Recipients`, `One Item per Recipient`, `Send WhatsApp Alert`, `WA Retry · Count Attempt`, `WA Retry · Attempts Left?`, `WA Retry · Backoff`, `Escalate · WhatsApp Failed`, `CRM Saved?`, `Mark Alert Sent in CRM`, `Escalate · CRM Write Failed`.
- **Node Details:**
  - **Build WhatsApp Alert**
    - *Type and Technical Role:* `n8n-nodes-base.set`. Generates the target recipient array and formats the Markdown message string.
    - *Configuration Choices:* Manual mode.
    - *Key Expressions or Variables:* Parses `sales_whatsapp_numbers` into an array of validated numbers, and evaluates whether `crm_saved` is true or false to adjust alert warnings accordingly.
    - *Input/Output Connections:* Inputs: `Respond 200 · Lead Captured` and `Respond 202 · Accepted (CRM Degraded)`. Output: Connects to `Any Recipients?`.
    - *Version-Specific Requirements:* Version 3.4.
  - **Any Recipients?**
    - *Type and Technical Role:* `n8n-nodes-base.if`. Verifies if at least one valid recipient exists in the configuration array.
    - *Configuration Choices:* Strict validation.
    - *Key Expressions or Variables:* `={{ $json.recipients.length > 0 }}`.
    - *Input/Output Connections:* Input: `Build WhatsApp Alert`. Outputs: `One Item per Recipient` (True) and `Escalate · No Recipients` (False).
    - *Version-Specific Requirements:* Version 2.2.
  - **Escalate · No Recipients**
    - *Type and Technical Role:* `n8n-nodes-base.stopAndError`. Terminates execution if no valid phone numbers are configured.
    - *Configuration Choices:* Critical error message string.
    - *Input/Output Connections:* Input: `Any Recipients?` (False). Output: None (Triggers Error Workflow).
    - *Version-Specific Requirements:* Version 1.
  - **One Item per Recipient**
    - *Type and Technical Role:* `n8n-nodes-base.splitOut`. Fans out the recipient array into individual items to isolate failure handling per target.
    - *Configuration Choices:* Splits `recipients` field with destination field name `recipient`.
    - *Input/Output Connections:* Input: `Any Recipients?` (True). Output: Connects to `Send WhatsApp Alert`.
    - *Version-Specific Requirements:* Version 1.
  - **Send WhatsApp Alert**
    - *Type and Technical Role:* `n8n-nodes-base.whatsApp`. Dispatches the text message via WhatsApp Cloud API.
    - *Configuration Choices:* Operation: `send`, `onError: continueErrorOutput`.
    - *Key Expressions or Variables:* Uses `{{ $json.message }}` and recipient mapping `{{ $json.recipient }}`.
    - *Input/Output Connections:* Inputs: `One Item per Recipient` and `WA Retry · Backoff`. Outputs: `CRM Saved?` (Success) and `WA Retry · Count Attempt` (Error output).
    - *Version-Specific Requirements:* Version 1.
  - **WA Retry · Count Attempt**
    - *Type and Technical Role:* `n8n-nodes-base.set`. Increments the `_wa_attempt` counter.
    - *Configuration Choices:* Manual mode, includes other fields.
    - *Key Expressions or Variables:* `={{ ($json._wa_attempt ?? 1) + 1 }}`.
    - *Input/Output Connections:* Input: `Send WhatsApp Alert` (Error output). Output: Connects to `WA Retry · Attempts Left?`.
    - *Version-Specific Requirements:* Version 3.4.
  - **WA Retry · Attempts Left?**
    - *Type and Technical Role:* `n8n-nodes-base.if`. Checks if WhatsApp retry attempts are within the configured maximum.
    - *Configuration Choices:* Strict validation.
    - *Key Expressions or Variables:* `={{ $json._wa_attempt <= $('Config').first().json.max_attempts }}`.
    - *Input/Output Connections:* Input: `WA Retry · Count Attempt`. Outputs: `WA Retry · Backoff` (True) and `Escalate · WhatsApp Failed` (False).
    - *Version-Specific Requirements:* Version 2.2.
  - **WA Retry · Backoff**
    - *Type and Technical Role:* `n8n-nodes-base.wait`. Applies exponential backoff for failed WhatsApp transmissions.
    - *Configuration Choices:* Unit: seconds.
    - *Key Expressions or Variables:* `={{ Math.pow(2, $json._wa_attempt - 1) }}`.
    - *Input/Output Connections:* Input: `WA Retry · Attempts Left?` (True). Output: Connects to `Send WhatsApp Alert`.
    - *Version-Specific Requirements:* Version 1.1.
  - **Escalate · WhatsApp Failed**
    - *Type and Technical Role:* `n8n-nodes-base.stopAndError`. Triggers a critical workflow failure when a WhatsApp recipient payload completely exhausts delivery retries.
    - *Configuration Choices:* Detailed error message payload.
    - *Input/Output Connections:* Input: `WA Retry · Attempts Left?` (False). Output: None (Triggers Error Workflow).
    - *Version-Specific Requirements:* Version 1.
  - **CRM Saved?**
    - *Type and Technical Role:* `n8n-nodes-base.if`. Verifies whether the CRM write succeeded earlier in the lifecycle.
    - *Configuration Choices:* Strict validation.
    - *Key Expressions or Variables:* `={{ $('Build WhatsApp Alert').first().json.crm_saved === true }}`.
    - *Input/Output Connections:* Input: `Send WhatsApp Alert` (Success). Outputs: `Mark Alert Sent in CRM` (True) and `Escalate · CRM Write Failed` (False).
    - *Version-Specific Requirements:* Version 2.2.
  - **Mark Alert Sent in CRM**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets`. Updates the CRM record status to SENT once WhatsApp notifications complete.
    - *Configuration Choices:* Operation: `update`, sheet name: `Leads`, matching column: `Lead ID`, cell format: `RAW`, `executeOnce: true`, `retryOnFail: true`, max tries: 3.
    - *Key Expressions or Variables:* Updates fields `Alert Status` to `SENT` and `Alerted At` to current ISO timestamp.
    - *Input/Output Connections:* Input: `CRM Saved?` (True). Output: None (Terminal).
    - *Version-Specific Requirements:* Version 4.5.
  - **Escalate · CRM Write Failed**
    - *Type and Technical Role:* `n8n-nodes-base.stopAndError`. Raises an error if notifications succeeded but the CRM database record remains missing/degraded.
    - *Configuration Choices:* `executeOnce: true`.
    - *Input/Output Connections:* Input: `CRM Saved?` (False). Output: None (Triggers Error Workflow).
    - *Version-Specific Requirements:* Version 1.

#### 2.5 Automated Error Handling & Escalation
- **Overview:** Catches unhandled exceptions or deliberate escalations across production runs, constructs structured incident payloads, and executes multi-channel alerts.
- **Nodes Involved:** `On Workflow Error`, `Alert Settings`, `Build Incident Report`, `Email Alert`, `Fallback · WhatsApp Ops`.
- **Node Details:**
  - **On Workflow Error**
    - *Type and Technical Role:* `n8n-nodes-base.errorTrigger`. Initiates execution when any production run encounters an unhandled exception or explicit stop node.
    - *Configuration Choices:* Standard error trigger setup.
    - *Input/Output Connections:* Input: None (Trigger). Output: Connects to `Alert Settings`.
    - *Version-Specific Requirements:* Version 1.
  - **Alert Settings**
    - *Type and Technical Role:* `n8n-nodes-base.set`. Sets destination channels for operational incidents.
    - *Configuration Choices:* Manual mode.
    - *Key Expressions or Variables:* Defines `alert_email_to` and `ops_whatsapp_number`.
    - *Input/Output Connections:* Input: `On Workflow Error`. Output: Connects to `Build Incident Report`.
    - *Version-Specific Requirements:* Version 3.4.
  - **Build Incident Report**
    - *Type and Technical Role:* `n8n-nodes-base.set`. Normalizes divergent schema formats between execution errors and trigger validation alerts.
    - *Configuration Choices:* Manual mode.
    - *Key Expressions or Variables:* Determines severity tags (`CRITICAL`, `WARNING`, `ERROR`) based on error message patterns, extracts failed node names, error descriptions, execution URLs, and editor paths.
    - *Input/Output Connections:* Input: `Alert Settings`. Output: Connects to `Email Alert`.
    - *Version-Specific Requirements:* Version 3.4.
  - **Email Alert**
    - *Type and Technical Role:* `n8n-nodes-base.gmail`. Sends an HTML-formatted incident email report.
    - *Configuration Choices:* Operation: `send`, retry configuration set to 3 tries with a 5-second interval (`retryOnFail: true`, max tries: 3), `onError: continueErrorOutput`.
    - *Key Expressions or Variables:* Uses `alert_email_to`, dynamically injects styling based on severity, and includes links to execution URLs.
    - *Input/Output Connections:* Input: `Build Incident Report`. Outputs: None (Success) and `Fallback · WhatsApp Ops` (Error output).
    - *Version-Specific Requirements:* Version 2.1.
  - **Fallback · WhatsApp Ops**
    - *Type and Technical Role:* `n8n-nodes-base.whatsApp`. Acts as a secondary alert channel if primary email notification fails.
    - *Configuration Choices:* Operation: `send`, retry configuration set to 3 tries.
    - *Key Expressions or Variables:* Sends truncated summary error strings to `ops_whatsapp_number`.
    - *Input/Output Connections:* Input: `Email Alert` (Error output). Output: None (Terminal).
    - *Version-Specific Requirements:* Version 1.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sticky Note** | `n8n-nodes-base.stickyNote` | Documentation and architecture guide covering overall setup and workflow design. | None | None | ## Capture website leads → Google Sheets CRM → instant WhatsApp alert<br>Turn every form submission into a CRM row and ping your sales team on WhatsApp within seconds, before the lead goes cold.<br><br>### How it works<br>1. A **Webhook** receives the form (JSON or form-urlencoded).<br>2. **Validate & Normalize Lead** cleans the data, converts phones to international format (`0812…` → `62812…`) and catches bots with a hidden honeypot field.<br>3. Valid leads are appended to Google Sheets and the form gets `200`. Invalid ones get `400` with per-field errors.<br>4. Every sales number gets a WhatsApp alert, then the row is marked `Alert Status = SENT`.<br>5. Failed Sheets and WhatsApp calls are retried with backoff. If the CRM stays down, sales are still alerted, so the lead is never lost.<br>6. The **built-in error handler** (bottom) emails you any failure, with a WhatsApp fallback.<br><br>### Setup steps (~15 min)<br>1. Create a Google Sheet tab `Leads` with these headers in row 1: Lead ID, Submitted At, Name, Email, Phone, Company, Message, Source, UTM Source, UTM Campaign, Status, Alert Status, Alerted At.<br>2. Add **Google Sheets**, **WhatsApp Business Cloud** and **Gmail** credentials.<br>3. Select your spreadsheet in both Sheets nodes and your sender number in both WhatsApp nodes.<br>4. Edit **Config** (sales numbers, country code, CRM link) and **Alert Settings** (your email, ops WhatsApp number).<br>5. Activate, then point your form at `https://<your-n8n>/webhook/lead-capture`.<br><br>**Form fields:** `name`*, `email`*, `phone`, `company`, `message`, `source`, `utm_source`, `utm_campaign`, hidden `website` (honeypot, must stay empty). |
| **Sticky Note 2** | `n8n-nodes-base.stickyNote` | Documentation for input processing, validation logic, and routing branches. | None | None | ### ① Receive · validate · route<br>One Set node validates the whole payload (no IF chain per field). It returns `{ valid, is_spam, errors, lead }`.<br>- **Spam** gets a normal-looking 200 so bots learn nothing.<br>- **Invalid** gets 400 with per-field `details`.<br>- **Unexpected** means the validator expression itself crashed (n8n turns expression errors into `null`). Returns 500 and escalates, so the problem never stays silent.<br><br>**Test:**<br>```<br>curl -X POST https://<your-n8n>/webhook/lead-capture \<br> -H "Content-Type: application/json" \<br> -d '{"name":"Budi Santoso","email":"budi@example.com","phone":"0812-3456-7890","company":"PT Maju","message":"Need a demo"}'<br>``` |
| **Sticky Note 3** | `n8n-nodes-base.stickyNote` | Documentation detailing the CRM retry-loop mechanism and degraded fallback state. | None | None | ### ② Save to CRM, with an explicit retry loop<br>Google Sheets **does not honour node-level *Retry On Fail* when an error output is enabled**: the node captures the error internally, so n8n never sees a failure to retry. The loop below does the retrying instead:<br>`error → Count Attempt → Attempts Left? → Backoff (2 s, 4 s) → try again`<br><br>After `max_attempts` the lead is **not dropped**:<br>→ form gets **202 Accepted**<br>→ sales still get the WhatsApp alert with *"NOT saved to CRM"*<br>→ the built-in error handler emails you a `[CRITICAL]` alert with the full lead. |
| **Sticky Note 4** | `n8n-nodes-base.stickyNote` | Documentation explaining fan-out WhatsApp alerts, delivery status tracking, and rules. | None | None | ### ③ Alert sales on WhatsApp<br>One item per sales number, so each recipient succeeds or fails independently. Failed recipients go through the same retry-loop pattern (WhatsApp also ignores node-level retry when an error output is on), and only those numbers are retried.<br><br>Outcomes:<br>- all sent + CRM saved → `Alert Status = SENT`<br>- a number still failing → `[CRITICAL]` alert names the number and the lead<br>- CRM had failed earlier → `[CRITICAL]` alert asks ops to add the lead manually<br>- no valid numbers in Config → `[CRITICAL]` alert<br><br>**WhatsApp 24-hour rule:** the Cloud API delivers free-text messages only to numbers that messaged your business number in the last 24 h. For always-on alerts, create an approved template and switch the node to *Send Template*. |
| **Lead Form Webhook** | `n8n-nodes-base.webhook` | Public endpoint for website form submissions. | None | Config | Public endpoint for the website form. responseMode = 'Using Respond to Webhook node', so every branch below must end in a Respond node. |
| **Config** | `n8n-nodes-base.set` | Configuration store for sales numbers, country codes, CRM links, and max attempts. | Lead Form Webhook | Validate & Normalize Lead | EDIT ME. sales_whatsapp_numbers: comma-separated, international format, no '+'. max_attempts: total tries per write (1 = no retry). |
| **Validate & Normalize Lead** | `n8n-nodes-base.set` | JavaScript-based schema validator and input data normalizer. | Config | Route Submission | Schema validator in ONE expression. Output contract: result.valid, result.is_spam, result.errors{field: message}, result.lead{...normalized fields}. |
| **Route Submission** | `n8n-nodes-base.switch` | Condition router directing traffic based on spam, validity status, or validator crashes. | Validate & Normalize Lead | Respond 200 · Spam Ignored,<br>Respond 400 · Invalid Lead,<br>Append Lead to CRM,<br>Respond 500 · Validation Crashed | |
| **Respond 200 · Spam Ignored** | `n8n-nodes-base.respondToWebhook` | Returns a success response to spam submissions without saving or alerting. | Route Submission | None | Looks like success on purpose. Nothing is stored and nobody is alerted. |
| **Respond 400 · Invalid Lead** | `n8n-nodes-base.respondToWebhook` | Returns a 400 validation error response containing per-field details. | Route Submission | None | Caller's fault → 4xx. 'details' maps field → message so the form can show inline errors. |
| **Respond 500 · Validation Crashed** | `n8n-nodes-base.respondToWebhook` | Returns a 500 internal server error response when validation logic fails unexpectedly. | Route Submission | Escalate · Validation Crashed | Our fault → 5xx. Sanitised message only. Internals go to the ops alert, not to the visitor. |
| **Escalate · Validation Crashed** | `n8n-nodes-base.stopAndError` | Raises a critical workflow exception when validator expression execution fails. | Respond 500 · Validation Crashed | None | Fails the execution on purpose → triggers the built-in error handler at the bottom. |
| **Append Lead to CRM** | `n8n-nodes-base.googleSheets` | Appends valid lead rows into the Google Sheets CRM. | Route Submission | Respond 200 · Lead Captured,<br>CRM Retry · Count Attempt | Values come from 'Validate & Normalize Lead' by name, so the node works the same on the first try and on retries from the loop. cellFormat RAW keeps phone numbers as text. |
| **CRM Retry · Count Attempt** | `n8n-nodes-base.set` | Increments the retry counter variable for CRM write operations. | Append Lead to CRM | CRM Retry · Attempts Left? | Attempt counter travels on the item. First failure → 2. |
| **CRM Retry · Attempts Left?** | `n8n-nodes-base.if` | Evaluates whether maximum CRM write attempts have been exhausted. | CRM Retry · Count Attempt | CRM Retry · Backoff,<br>Flag CRM Failure | true → wait and retry. false → give up on the CRM and switch to the degraded path. |
| **CRM Retry · Backoff** | `n8n-nodes-base.wait` | Implements exponential backoff delays between CRM write retries. | CRM Retry · Attempts Left? | Append Lead to CRM | Exponential backoff: 2 s before attempt 2, 4 s before attempt 3. |
| **Flag CRM Failure** | `n8n-nodes-base.set` | Sets workflow state to degraded mode when CRM persistence fails. | CRM Retry · Attempts Left? | Respond 202 · Accepted (CRM Degraded) | Marks the degraded path so the WhatsApp message and the final check know the CRM write failed. |
| **Respond 202 · Accepted (CRM Degraded)** | `n8n-nodes-base.respondToWebhook` | Returns a 202 accepted response to the form caller despite CRM persistence failure. | Flag CRM Failure | Build WhatsApp Alert | The visitor's submission was received (and goes to sales on WhatsApp), so we do not show them an error. |
| **Respond 200 · Lead Captured** | `n8n-nodes-base.respondToWebhook` | Returns a 200 success response to the form caller once CRM persistence completes. | Append Lead to CRM | Build WhatsApp Alert | Respond as soon as the lead is safe in the CRM. WhatsApp alerting continues after the response. |
| **Build WhatsApp Alert** | `n8n-nodes-base.set` | Prepares recipient arrays and formats the sales notification message. | Respond 200 · Lead Captured,<br>Respond 202 · Accepted (CRM Degraded) | Any Recipients? | Reached from two mutually exclusive paths (CRM ok / CRM degraded). crm_saved is false only when 'Flag CRM Failure' ran. |
| **Any Recipients?** | `n8n-nodes-base.if` | Verifies that valid recipient targets exist in the configuration. | Build WhatsApp Alert | One Item per Recipient,<br>Escalate · No Recipients | Guards against an empty/garbled Config value, which would otherwise mean 'nobody was alerted' with a green execution. |
| **Escalate · No Recipients** | `n8n-nodes-base.stopAndError` | Terminates execution if no valid sales WhatsApp numbers are configured. | Any Recipients? | None | |
| **One Item per Recipient** | `n8n-nodes-base.splitOut` | Fans out the recipient list into individual items for independent processing. | Any Recipients? | Send WhatsApp Alert | Fan-out: each sales number becomes its own item, so failures are isolated per recipient. |
| **Send WhatsApp Alert** | `n8n-nodes-base.whatsApp` | Dispatches WhatsApp alert messages to sales recipients via Cloud API. | One Item per Recipient | CRM Saved?,<br>WA Retry · Count Attempt | Pick 'Sender Phone Number' from the list after adding the WhatsApp credential. Failed recipients leave through the red error output into the retry loop. |
| **WA Retry · Count Attempt** | `n8n-nodes-base.set` | Increments the retry attempt counter for WhatsApp delivery failures. | Send WhatsApp Alert | WA Retry · Attempts Left? | |
| **WA Retry · Attempts Left?** | `n8n-nodes-base.if` | Evaluates if WhatsApp retry attempts remain within limits. | WA Retry · Count Attempt | WA Retry · Backoff,<br>Escalate · WhatsApp Failed | |
| **WA Retry · Backoff** | `n8n-nodes-base.wait` | Implements exponential backoff delays between WhatsApp message delivery retries. | WA Retry · Attempts Left? | Send WhatsApp Alert | |
| **Escalate · WhatsApp Failed** | `n8n-nodes-base.stopAndError` | Raises a critical workflow exception when a WhatsApp recipient alert fails permanently. | WA Retry · Attempts Left? | None | |
| **CRM Saved?** | `n8n-nodes-base.if` | Checks whether the CRM write operation completed successfully before final update. | Send WhatsApp Alert | Mark Alert Sent in CRM,<br>Escalate · CRM Write Failed | Alert delivered. Now close the loop in the CRM, or escalate if the CRM write had failed. |
| **Mark Alert Sent in CRM** | `n8n-nodes-base.googleSheets` | Updates the CRM record status to SENT and sets the alert timestamp. | CRM Saved? | None | Runs once even with several recipients (Execute Once). Default onError → if it still fails after retries, the built-in error handler is notified. |
| **Escalate · CRM Write Failed** | `n8n-nodes-base.stopAndError` | Raises an error if notifications succeeded but the CRM database write failed. | CRM Saved? | None | |
| **Sticky Note 5** | `n8n-nodes-base.stickyNote` | Documentation covering the built-in error handler and fallback email/WhatsApp ops logic. | None | None | ### ⚠️ Built-in error handler<br>This section runs **automatically** whenever a production execution of this workflow fails: an unexpected crash, an exhausted retry, or a deliberate `[CRITICAL]` / `[WARNING]` escalation from one of the *Escalate ·* nodes above.<br><br>- No extra setup is needed. Leave *Settings → Error workflow* empty, and n8n uses this Error Trigger.<br>- **Email Alert** (Gmail, 3 retries) sends an incident email with links to the failed execution and the editor. Swap it for Outlook or SMTP if you prefer.<br>- If the email fails → **Fallback · WhatsApp Ops** sends a short alert to the ops number in *Alert Settings*. If that fails too, this error run shows as *failed* in the Executions list.<br>- Severity comes from the message tag: `[CRITICAL]` = act now, `[WARNING]` = auto-recovered, no tag = unexpected `ERROR`.<br>- Manual test runs do not trigger it. To preview the alert, run **On Workflow Error** on its own; it emits sample data. |
| **On Workflow Error** | `n8n-nodes-base.errorTrigger` | Triggers error handling workflow execution upon production workflow failures. | None | Alert Settings | Internal error workflow: n8n starts here when any production execution of THIS workflow fails (and Settings → Error workflow is empty). |
| **Alert Settings** | `n8n-nodes-base.set` | Stores operational escalation contacts including recipient email and ops WhatsApp. | On Workflow Error | Build Incident Report | EDIT ME. Who gets incident alerts. Comma-separate multiple emails. |
| **Build Incident Report** | `n8n-nodes-base.set` | Standardizes error metadata across different execution failure states. | Alert Settings | Email Alert | Normalises the Error Trigger payload (execution errors and trigger errors have different shapes) into one incident record. |
| **Email Alert** | `n8n-nodes-base.gmail` | Dispatches HTML-formatted incident email reports via Gmail. | Build Incident Report | None,<br>Fallback · WhatsApp Ops | Primary alert. Email is independent of every service this workflow monitors, so an outage of those services cannot silence the alert. Retries 3× / 5 s, then the fallback runs. |
| **Fallback · WhatsApp Ops** | `n8n-nodes-base.whatsApp` | Sends an emergency operational WhatsApp alert if email delivery fails. | Email Alert | None | Only runs when the email alert failed after 3 tries. Reuses this workflow's WhatsApp credential; pick the same sender number as the main WhatsApp node. |

---

### 4. Reproducing the Workflow from Scratch

#### Step 1: Create the Primary Webhook and Configuration Nodes
1. Create a **Webhook** node (`n8n-nodes-base.webhook`):
   - Set **HTTP Method** to `POST`.
   - Set **Path** to `lead-capture`.
   - Set **Response Mode** to `Using Respond to Webhook node`.
2. Connect the Webhook to a **Set** node named `Config` (`n8n-nodes-base.set`):
   - Add string assignment `sales_whatsapp_numbers` with value `6281234567890,6289876543210`.
   - Add string assignment `default_country_code` with value `62`.
   - Add string assignment `crm_url` with value `https://docs.google.com/spreadsheets/d/REPLACE_WITH_SPREADSHEET_ID/edit`.
   - Add number assignment `max_attempts` with value `3`.

#### Step 2: Build Validation, Normalization, and Routing Logic
1. Create a **Set** node named `Validate & Normalize Lead` (`n8n-nodes-base.set`):
   - Add an assignment with name `result` (type: object) using the inline JavaScript IIFE provided in the source workflow to extract request bodies, parse honeypot spam fields, normalize international phone numbers, validate email regex patterns, and generate unique lead IDs (`LEAD-YYYYMMDD-HHMMSS-[Execution ID]`).
2. Connect `Validate & Normalize Lead` to a **Switch** node named `Route Submission` (`n8n-nodes-base.switch`):
   - Rule 1 (Spam): `={{ $json.result?.is_spam === true }}` (Output: Spam).
   - Rule 2 (Invalid): `={{ $json.result?.valid === false }}` (Output: Invalid).
   - Rule 3 (Valid): `={{ $json.result?.valid === true }}` (Output: Valid).
   - Fallback Output: Set to `Unexpected`.
3. Create Webhook Response nodes (`n8n-nodes-base.respondToWebhook`):
   - **Respond 200 · Spam Ignored**: Status Code `200`, JSON body `{ status: 'received' }`. Connected to Route Spam output.
   - **Respond 400 · Invalid Lead**: Status Code `400`, JSON body returning error type and details mapping `$json.result.errors`. Connected to Route Invalid output.
   - **Respond 500 · Validation Crashed**: Status Code `500`, JSON body returning sanitized internal error message. Connected to Route Unexpected output.
4. Create a **Stop and Error** node named `Escalate · Validation Crashed` (`n8n-nodes-base.stopAndError`):
   - Set the error message to include `[CRITICAL]` and raw webhook payload data. Connect it as the output of `Respond 500 · Validation Crashed`.

#### Step 3: Implement CRM Persistence and Retry Loop
1. Create a **Google Sheets** node named `Append Lead to CRM` (`n8n-nodes-base.googleSheets`):
   - Set **Operation** to `Append`.
   - Connect **Credentials** to your Google Sheets OAuth2 account.
   - Set **Document ID** to your spreadsheet ID and **Sheet Name** to `Leads`.
   - Map columns explicitly (`Lead ID`, `Submitted At`, `Name`, `Email`, `Phone`, `Company`, `Message`, `Source`, `UTM Source`, `UTM Campaign`, `Status` = `New`, `Alert Status` = `PENDING`, `Alerted At` = empty).
   - Set **Cell Format** to `RAW`.
   - Enable `onError: continueErrorOutput`.
   - Connect input from `Route Submission` (Valid).
2. Create success response **Respond 200 · Lead Captured** (`n8n-nodes-base.respondToWebhook`):
   - Status Code `200`, returning lead ID confirmation. Connect input to the success output of `Append Lead to CRM`.
3. Build the CRM Retry Loop:
   - **CRM Retry · Count Attempt** (`n8n-nodes-base.set`): Increments `_crm_attempt`. Connect input to the error output of `Append Lead to CRM`.
   - **CRM Retry · Attempts Left?** (`n8n-nodes-base.if`): Condition `={{ $json._crm_attempt <= $('Config').first().json.max_attempts }}`. Connect input to `CRM Retry · Count Attempt`.
   - **CRM Retry · Backoff** (`n8n-nodes-base.wait`): Unit: seconds, amount `={{ Math.pow(2, $json._crm_attempt - 1) }}`. Connect True output of attempts check to backoff, and loop backoff output into `Append Lead to CRM`.
   - **Flag CRM Failure** (`n8n-nodes-base.set`): Sets `crm_saved = false` and `crm_attempts`. Connect False output of attempts check here.
   - **Respond 202 · Accepted (CRM Degraded)** (`n8n-nodes-base.respondToWebhook`): Status Code `202`. Connect input from `Flag CRM Failure`.

#### Step 4: Configure Multi-Recipient WhatsApp Alerting
1. Create a **Set** node named `Build WhatsApp Alert` (`n8n-nodes-base.set`):
   - Inputs connected from both `Respond 200 · Lead Captured` and `Respond 202 · Accepted (CRM Degraded)`.
   - Assigns `lead_id`, `crm_saved` status, parsed recipient array from `sales_whatsapp_numbers`, and constructs the formatted Markdown message body.
2. Create an **If** node named `Any Recipients?` (`n8n-nodes-base.if`):
   - Condition: `={{ $json.recipients.length > 0 }}`. Connect input from `Build WhatsApp Alert`.
   - Connect False output to a **Stop and Error** node named `Escalate · No Recipients`.
3. Create a **Split Out** node named `One Item per Recipient` (`n8n-nodes-base.splitOut`):
   - Field to split out: `recipients`, destination field name: `recipient`. Connect input from True output of `Any Recipients?`.
4. Create a **WhatsApp** node named `Send WhatsApp Alert` (`n8n-nodes-base.whatsApp`):
   - Connect **Credentials** to WhatsApp Business Cloud account.
   - Set **Operation** to `Send`, configure **Phone Number ID**, set recipient phone number to `={{ $json.recipient }}`, and message text to `={{ $json.message }}`.
   - Enable `onError: continueErrorOutput`. Connect input from `One Item per Recipient`.
5. Build the WhatsApp Retry Loop:
   - **WA Retry · Count Attempt** (`n8n-nodes-base.set`): Increments `_wa_attempt`. Connect input to the error output of `Send WhatsApp Alert`.
   - **WA Retry · Attempts Left?** (`n8n-nodes-base.if`): Condition `={{ $json._wa_attempt <= $('Config').first().json.max_attempts }}`.
   - **WA Retry · Backoff** (`n8n-nodes-base.wait`): Exponential backoff expression. Connect True output back to `Send WhatsApp Alert`.
   - **Escalate · WhatsApp Failed** (`n8n-nodes-base.stopAndError`): Connect False output of attempts check.
6. Finalize CRM Record Status:
   - **CRM Saved?** (`n8n-nodes-base.if`): Condition `={{ $('Build WhatsApp Alert').first().json.crm_saved === true }}`. Connect input from success output of `Send WhatsApp Alert`.
   - **Mark Alert Sent in CRM** (`n8n-nodes-base.googleSheets`): Operation `Update`, matching on `Lead ID`, updating `Alert Status` to `SENT` and `Alerted At` to ISO timestamp. Set `executeOnce: true`, `retryOnFail: true`, max tries: 3. Connect True output of `CRM Saved?`.
   - **Escalate · CRM Write Failed** (`n8n-nodes-base.stopAndError`): Connect False output of `CRM Saved?`.

#### Step 5: Implement Automated Error Handling & Escalation
1. Create an **Error Trigger** node named `On Workflow Error` (`n8n-nodes-base.errorTrigger`). Leave workflow settings for error workflow empty so this triggers automatically.
2. Connect `On Workflow Error` to a **Set** node named `Alert Settings` (`n8n-nodes-base.set`):
   - Assign `alert_email_to` (string) and `ops_whatsapp_number` (string).
3. Create a **Set** node named `Build Incident Report` (`n8n-nodes-base.set`):
   - Normalizes incident metadata, extracts severity (`CRITICAL`, `WARNING`, `ERROR`), failed node names, error descriptions, and execution links. Connect input from `Alert Settings`.
4. Create a **Gmail** node named `Email Alert` (`n8n-nodes-base.gmail`):
   - Connect **Credentials** to Gmail OAuth2 account.
   - Set **Operation** to `Send`, configure recipient to `alert_email_to`, subject and HTML message body templates reflecting incident details.
   - Enable `retryOnFail: true` (3 retries, 5s interval) and `onError: continueErrorOutput`. Connect input from `Build Incident Report`.
5. Create a **WhatsApp** node named `Fallback · WhatsApp Ops` (`n8n-nodes-base.whatsApp`):
   - Reuses WhatsApp credentials, sets operation to `Send`, recipient to `ops_whatsapp_number`, and sends a truncated summary text of the incident. Connect input to the error output of `Email Alert`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| **WhatsApp 24-Hour Messaging Rule** | The WhatsApp Cloud API permits free-text messages only to numbers that have messaged your business number within the last 24 hours. For guaranteed continuous alerting, configure an approved Meta message template and switch the WhatsApp nodes to template sending mode. |
| **Google Sheets CRM Schema Requirements** | The target spreadsheet must contain a tab named `Leads` with row 1 headers strictly matching: `Lead ID`, `Submitted At`, `Name`, `Email`, `Phone`, `Company`, `Message`, `Source`, `UTM Source`, `UTM Campaign`, `Status`, `Alert Status`, `Alerted At`. |
| **Error Workflow Architecture** | This workflow includes an integrated error handler powered by an `Error Trigger` node. Ensure workflow settings leave the external error workflow selector empty so internal fallback routines process execution exceptions properly. |