Send weekly client reports from Google Sheets with Gemini and Gmail approvals

https://n8nworkflows.xyz/workflows/send-weekly-client-reports-from-google-sheets-with-gemini-and-gmail-approvals-23550


# Send weekly client reports from Google Sheets with Gemini and Gmail approvals

### 1. Workflow Overview

This workflow automates the generation and delivery of weekly client performance reports. It pulls active client configurations and historical marketing metrics from Google Sheets, calculates period-over-period performance changes, uses Google Gemini to draft an accompanying narrative, routes the complete draft through a mandatory human approval step via Gmail, and writes the status updates back to Google Sheets before executing final email delivery.

The logic is grouped into six functional blocks:
- **1.1 Triggers and Configuration:** Entry points (manual or scheduled) and template initialization.
- **1.2 Client Selection & Idempotency:** Reads active clients from Google Sheets, determines reporting date ranges, and checks existing statuses to skip processed reports.
- **1.3 Data Ingestion & Validation:** Pulls weekly context and ads data for current and comparison periods, normalizes the structure, and performs strict data validation.
- **1.4 KPI Calculation & AI Summarization:** Computes week-over-week metric deltas, formats verified facts, and generates/validates a strict JSON summary using Google Gemini.
- **1.5 Human Review & Approval Routing:** Formats internal review materials, sends an interactive approval request via Gmail, and routes the response (Approved, Rejected, or Timeout).
- **1.6 Delivery & Status Logging:** Handles outbound client delivery, verifies message transmission, and writes terminal execution statuses (`SENT`, `REJECTED`, `APPROVAL_TIMEOUT`, `DATA_ERROR`) to Google Sheets.

---

### 2. Block-by-Block Analysis

#### 1.1 Triggers and Configuration
- **Overview:** Sets up workflow inputs (manual or weekly schedule), initializes template variables, and validates environment configurations.
- **Nodes Involved:** `Try Demo`, `Every Tuesday at 09:00`, `Configure Report Template`, `Validate Report Configuration`, `Demo Mode?`
- **Node Details:**
  - **Try Demo**
    - Type: `n8n-nodes-base.manualTrigger`
    - Role: Entry point for manual executions.
    - Connections: Output to `Configure Report Template`.
  - **Every Tuesday at 09:00**
    - Type: `n8n-nodes-base.scheduleTrigger`
    - Role: Automated weekly cron entry point (Tuesdays at 09:00, disabled by default).
    - Connections: Output to `Configure Report Template`.
  - **Configure Report Template**
    - Type: `n8n-nodes-base.set`
    - Role: Establishes global template parameters (`test_mode`, `spreadsheet_id`, `sender_name`, `run_started_at`).
    - Connections: Input from triggers, output to `Validate Report Configuration`.
  - **Validate Report Configuration**
    - Type: `n8n-nodes-base.code`
    - Role: Validates core settings and ensures live mode parameters are provided.
    - Connections: Input from `Configure Report Template`, output to `Demo Mode?`.
  - **Demo Mode?**
    - Type: `n8n-nodes-base.if`
    - Role: Branches execution between demo mode (fictional mock data) and live mode (Google Sheets).
    - Connections: Input from `Validate Report Configuration`, outputs to `Load Demo Dataset` (true) and `Get Active Clients from Sheet` (false).

#### 1.2 Client Selection & Idempotency
- **Overview:** Fetches client rosters from Google Sheets, filters for active accounts, calculates reporting periods, and checks idempotency status to prevent duplicate runs.
- **Nodes Involved:** `Get Active Clients from Sheet`, `Filter Active Clients`, `Process Clients One at a Time`, `Calculate Reporting Period`, `Build Report Key`, `Check Reports`, `Classify Report State`, `Terminal Report?`, `Skip Client`, `Loop Done`
- **Node Details:**
  - **Get Active Clients from Sheet**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Reads client configurations from the "Clients" tab.
    - Connections: Input from `Demo Mode?`, output to `Filter Active Clients`.
  - **Filter Active Clients**
    - Type: `n8n-nodes-base.code`
    - Role: Filters raw client rows to retain only active entries (`active === true`).
    - Connections: Input from `Get Active Clients from Sheet`, output to `Process Clients One at a Time`.
  - **Process Clients One at a Time**
    - Type: `n8n-nodes-base.splitInBatches`
    - Role: Iterates through client records sequentially (batch size 1).
    - Connections: Input from `Filter Active Clients` and `Skip Client`, outputs to `Calculate Reporting Period` (loop) and `Loop Done` (done).
  - **Calculate Reporting Period**
    - Type: `n8n-nodes-base.code`
    - Role: Determines start and end dates for the current reporting window and previous comparison window.
    - Connections: Input from `Process Clients One at a Time`, output to `Build Report Key`.
  - **Build Report Key**
    - Type: `n8n-nodes-base.set`
    - Role: Generates a unique string identifier (`client_id:period_start:period_end`).
    - Connections: Input from `Calculate Reporting Period`, output to `Check Reports`.
  - **Check Reports**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Queries the "Reports" tab to see if a record for the current report key already exists.
    - Connections: Input from `Build Report Key`, output to `Classify Report State`.
  - **Classify Report State**
    - Type: `n8n-nodes-base.code`
    - Role: Evaluates whether an existing report entry was found and extracts its status.
    - Connections: Input from `Check Reports`, output to `Terminal Report?`.
  - **Terminal Report?**
    - Type: `n8n-nodes-base.if`
    - Role: Checks if the report status is in a terminal or active state (`SENT`, `SENDING`, `APPROVED`, `PENDING_APPROVAL`, `REJECTED`, `APPROVAL_TIMEOUT`).
    - Connections: Input from `Classify Report State`, outputs to `Skip Client` (true) and `Load Weekly Context` (false).
  - **Skip Client**
    - Type: `n8n-nodes-base.noOp`
    - Role: Acts as a bypass node for clients whose reports have already been processed.
    - Connections: Input from `Terminal Report?`, output back to `Process Clients One at a Time`.
  - **Loop Done**
    - Type: `n8n-nodes-base.noOp`
    - Role: Termination point when all client batches are complete.
    - Connections: Input from `Process Clients One at a Time`.

#### 1.3 Data Ingestion & Validation
- **Overview:** Pulls contextual work notes and campaign metrics for both current and comparison periods from Google Sheets, unifies the data schema, and validates data integrity.
- **Nodes Involved:** `Load Weekly Context`, `Attach Context`, `Load Current Ads`, `Attach Current Ads`, `Load Previous Ads`, `Normalize Dataset`, `Validate Dataset`, `Dataset Valid?`, `Demo Error?`, `Return Demo Error`, `Load Demo Dataset`
- **Node Details:**
  - **Load Weekly Context**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Reads corresponding project context, blockers, and notes from the "Weekly Context" tab.
    - Connections: Input from `Terminal Report?`, output to `Attach Context`.
  - **Attach Context**
    - Type: `n8n-nodes-base.code`
    - Role: Appends context data to the main state object.
    - Connections: Input from `Load Weekly Context`, output to `Load Current Ads`.
  - **Load Current Ads**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Reads performance metrics for the active reporting period from the "Ads Data" tab.
    - Connections: Input from `Attach Context`, output to `Attach Current Ads`.
  - **Attach Current Ads**
    - Type: `n8n-nodes-base.code`
    - Role: Attaches current ad metrics to the state payload.
    - Connections: Input from `Load Current Ads`, output to `Load Previous Ads`.
  - **Load Previous Ads**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Reads performance metrics for the prior comparison period from the "Ads Data" tab.
    - Connections: Input from `Attach Current Ads`, output to `Normalize Dataset`.
  - **Normalize Dataset**
    - Type: `n8n-nodes-base.code`
    - Role: Unifies live data or mock demo payloads into a standardized schema.
    - Connections: Input from `Load Previous Ads` or `Load Demo Dataset`, output to `Validate Dataset`.
  - **Load Demo Dataset**
    - Type: `n8n-nodes-base.code`
    - Role: Provides hardcoded mock dataset when running in demo mode.
    - Connections: Input from `Demo Mode?`, output to `Normalize Dataset`.
  - **Validate Dataset**
    - Type: `n8n-nodes-base.code`
    - Role: Executes checks on date ranges, numeric bounds, schema consistency, and business logic.
    - Connections: Input from `Normalize Dataset`, output to `Dataset Valid?`.
  - **Dataset Valid?**
    - Type: `n8n-nodes-base.if`
    - Role: Branches based on whether dataset validation passed successfully.
    - Connections: Input from `Validate Dataset`, outputs to `Calculate KPI Changes` (true) and `Demo Error?` (false).
  - **Demo Error?**
    - Type: `n8n-nodes-base.if`
    - Role: Verifies if validation failed while running in demo mode.
    - Connections: Input from `Dataset Valid?` (false), outputs to `Return Demo Error` (true) and `Prepare DATA_ERROR` (false).
  - **Return Demo Error**
    - Type: `n8n-nodes-base.code`
    - Role: Formats validation error output for demo executions.
    - Connections: Input from `Demo Error?`.

#### 1.4 KPI Calculation & AI Summarization
- **Overview:** Computes week-over-week metric changes, packages verified facts, and uses Google Gemini to generate and validate a strictly formatted JSON text summary.
- **Nodes Involved:** `Calculate KPI Changes`, `Build Verified Facts`, `Use Demo Draft?`, `Mock AI Draft`, `Generate AI Draft`, `Validate AI Output`, `AI Output Valid?`
- **Node Details:**
  - **Calculate KPI Changes**
    - Type: `n8n-nodes-base.code`
    - Role: Computes absolute and percentage changes for spend, conversions, clicks, and conversion rates.
    - Connections: Input from `Dataset Valid?`, output to `Build Verified Facts`.
  - **Build Verified Facts**
    - Type: `n8n-nodes-base.code`
    - Role: Compiles verified metrics and contextual notes into a clean object ready for AI consumption.
    - Connections: Input from `Calculate KPI Changes`, output to `Use Demo Draft?`.
  - **Use Demo Draft?**
    - Type: `n8n-nodes-base.if`
    - Role: Checks if test mode is active to bypass external API calls to Gemini.
    - Connections: Input from `Build Verified Facts`, outputs to `Mock AI Draft` (true) and `Generate AI Draft` (false).
  - **Mock AI Draft**
    - Type: `n8n-nodes-base.code`
    - Role: Returns a pre-configured mock AI response for demo executions.
    - Connections: Input from `Use Demo Draft?`, output to `Validate AI Output`.
  - **Generate AI Draft**
    - Type: `@n8n/n8n-nodes-langchain.googleGemini`
    - Role: Calls Google Gemini to draft a short narrative summary based strictly on provided facts.
    - Configuration: Uses model `models/gemini-3.6-flash`, temperature `0.2`, JSON output mode.
    - Connections: Input from `Use Demo Draft?`, output to `Validate AI Output`.
  - **Validate AI Output**
    - Type: `n8n-nodes-base.code`
    - Role: Validates that the AI response is valid JSON, contains no numbers, and respects word limits.
    - Connections: Inputs from `Mock AI Draft` or `Generate AI Draft`, output to `AI Output Valid?`.
  - **AI Output Valid?**
    - Type: `n8n-nodes-base.if`
    - Role: Evaluates whether the generated AI draft passed validation rules.
    - Connections: Input from `Validate AI Output`, outputs to `Format Internal Review` (true) and `Demo Error?` (false).

#### 1.5 Human Review & Approval Routing
- **Overview:** Formats review materials into HTML, generates preview screens for demo runs or sends an interactive approval request via Gmail, and normalizes the reviewer's decision.
- **Nodes Involved:** `Format Internal Review`, `Demo Preview?`, `Return Demo Preview`, `Prepare Pending Approval Log`, `Write PENDING_APPROVAL`, `Request Human Approval`, `Normalize Approval Decision`, `Route Approval`
- **Node Details:**
  - **Format Internal Review**
    - Type: `n8n-nodes-base.code`
    - Role: Constructs the HTML body for the review email and the final client report table.
    - Connections: Input from `AI Output Valid?`, output to `Demo Preview?`.
  - **Demo Preview?**
    - Type: `n8n-nodes-base.if`
    - Role: Checks if test mode is active to return a preview instead of dispatching real emails.
    - Connections: Input from `Format Internal Review`, outputs to `Return Demo Preview` (true) and `Prepare Pending Approval Log` (false).
  - **Return Demo Preview**
    - Type: `n8n-nodes-base.code`
    - Role: Outputs an execution preview for demo runs.
    - Connections: Input from `Demo Preview?`.
  - **Prepare Pending Approval Log**
    - Type: `n8n-nodes-base.code`
    - Role: Formats payload to log a `PENDING_APPROVAL` status in Google Sheets.
    - Connections: Input from `Demo Preview?`, output to `Write PENDING_APPROVAL`.
  - **Write PENDING_APPROVAL**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Appends or updates the report status to `PENDING_APPROVAL` in the "Reports" tab.
    - Connections: Input from `Prepare Pending Approval Log`, output to `Request Human Approval`.
  - **Request Human Approval**
    - Type: `n8n-nodes-base.gmail`
    - Role: Sends an interactive approval email via Gmail (`sendAndWait` operation with a 24-hour timeout window).
    - Connections: Input from `Write PENDING_APPROVAL`, output to `Normalize Approval Decision`.
  - **Normalize Approval Decision**
    - Type: `n8n-nodes-base.code`
    - Role: Normalizes the review response into `approved`, `rejected`, or `timeout` states.
    - Connections: Input from `Request Human Approval`, output to `Route Approval`.
  - **Route Approval**
    - Type: `n8n-nodes-base.switch`
    - Role: Routes workflow execution based on the reviewer's decision.
    - Connections: Input from `Normalize Approval Decision`, outputs to `Prepare SENDING` (approved), `Prepare REJECTED` (rejected), and `Prepare APPROVAL_TIMEOUT` (timeout / fallback).

#### 1.6 Delivery & Status Logging
- **Overview:** Handles email transmission to clients via Gmail, verifies message IDs, and records terminal status outcomes (`SENT`, `REJECTED`, `APPROVAL_TIMEOUT`, `DATA_ERROR`) back to Google Sheets.
- **Nodes Involved:** `Prepare SENDING`, `Write SENDING`, `Restore Approved Report`, `Send Client Email`, `Verify Gmail Send`, `Prepare SENT`, `Prepare REJECTED`, `Prepare APPROVAL_TIMEOUT`, `Prepare DATA_ERROR`, `Write Final Report Status`
- **Node Details:**
  - **Prepare SENDING**
    - Type: `n8n-nodes-base.code`
    - Role: Formats payload to log `SENDING` status before dispatching the email.
    - Connections: Input from `Route Approval`, output to `Write SENDING`.
  - **Write SENDING**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Updates the report row status to `SENDING` in Google Sheets.
    - Connections: Input from `Prepare SENDING`, output to `Restore Approved Report`.
  - **Restore Approved Report**
    - Type: `n8n-nodes-base.code`
    - Role: Restores original variables needed for client email dispatch.
    - Connections: Input from `Write SENDING`, output to `Send Client Email`.
  - **Send Client Email**
    - Type: `n8n-nodes-base.gmail`
    - Role: Sends the final HTML report email to the client recipient via Gmail.
    - Connections: Input from `Restore Approved Report`, output to `Verify Gmail Send`.
  - **Verify Gmail Send**
    - Type: `n8n-nodes-base.code`
    - Role: Validates that the Gmail response contains a valid message ID (`id`).
    - Connections: Input from `Send Client Email`, output to `Prepare SENT`.
  - **Prepare SENT**
    - Type: `n8n-nodes-base.code`
    - Role: Formats final success payload with a `SENT` status and message ID.
    - Connections: Input from `Verify Gmail Send`, output to `Write Final Report Status`.
  - **Prepare REJECTED**
    - Type: `n8n-nodes-base.code`
    - Role: Formats payload for rejected reviews (`REJECTED` status).
    - Connections: Input from `Route Approval`, output to `Write Final Report Status`.
  - **Prepare APPROVAL_TIMEOUT**
    - Type: `n8n-nodes-base.code`
    - Role: Formats payload when the approval window expires (`APPROVAL_TIMEOUT` status).
    - Connections: Input from `Route Approval`, output to `Write Final Report Status`.
  - **Prepare DATA_ERROR**
    - Type: `n8n-nodes-base.code`
    - Role: Formats payload when data validation or AI checks fail (`DATA_ERROR` status).
    - Connections: Input from `Demo Error?` or fallback, output to `Write Final Report Status`.
  - **Write Final Report Status**
    - Type: `n8n-nodes-base.googleSheets`
    - Role: Writes the final terminal status (`SENT`, `REJECTED`, `APPROVAL_TIMEOUT`, or `DATA_ERROR`) to the "Reports" tab in Google Sheets.
    - Connections: Inputs from `Prepare SENT`, `Prepare REJECTED`, `Prepare APPROVAL_TIMEOUT`, and `Prepare DATA_ERROR`; output loops back to `Process Clients One at a Time`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Prepare DATA_ERROR | n8n-nodes-base.code | Format data error status log | Demo Error? | Write Final Report Status | ## Send and recover<br>Record SENDING before Gmail. No automatic Gmail retries. Verify its message ID before SENT. Interrupted PENDING_APPROVAL or SENDING rows stay protected: inspect executions and Gmail before resetting. Follow the recovery guide. |
| Prepare Pending Approval Log | n8n-nodes-base.code | Format pending approval log | Demo Preview? | Write PENDING_APPROVAL | ## Review the complete report<br>Demo returns a preview only. Live mode stores the exact subject and body, then asks the reviewer to approve the entire email. Rejection or timeout sends nothing. Each approval can delay later clients. |
| Write PENDING_APPROVAL | n8n-nodes-base.googleSheets | Log pending approval to sheet | Prepare Pending Approval Log | Request Human Approval | ## Review the complete report<br>Demo returns a preview only. Live mode stores the exact subject and body, then asks the reviewer to approve the entire email. Rejection or timeout sends nothing. Each approval can delay later clients. |
| Every Tuesday at 09:00 | n8n-nodes-base.scheduleTrigger | Scheduled weekly trigger | None | Configure Report Template | ## Demo and configuration<br>Default demo mode uses fictional data and makes no external calls. Configure spreadsheet ID and sender name before live mode. Keep the schedule disabled until controlled testing passes. |
| Calculate Reporting Period | n8n-nodes-base.code | Determine date ranges | Process Clients One at a Time | Build Report Key | ## Select clients and periods<br>Read active clients. An optional ISO period_end overrides the previous completed Monday–Sunday week in the client timezone. Skip protected report states. Single execution only; Sheets is not an atomic lock. |
| Build Report Key | n8n-nodes-base.set | Build unique report identifier | Calculate Reporting Period | Check Reports | ## Select clients and periods<br>Read active clients. An optional ISO period_end overrides the previous completed Monday–Sunday week in the client timezone. Skip protected report states. Single execution only; Sheets is not an atomic lock. |
| Check Reports | n8n-nodes-base.googleSheets | Check existing report status | Build Report Key | Classify Report State | ## Select clients and periods<br>Read active clients. An optional ISO period_end overrides the previous completed Monday–Sunday week in the client timezone. Skip protected report states. Single execution only; Sheets is not an atomic lock. |
| Terminal Report? | n8n-nodes-base.if | Check if report is terminal | Classify Report State | Skip Client, Load Weekly Context | ## Select clients and periods<br>Read active clients. An optional ISO period_end overrides the previous completed Monday–Sunday week in the client timezone. Skip protected report states. Single execution only; Sheets is not an atomic lock. |
| Load Weekly Context | n8n-nodes-base.googleSheets | Load weekly notes and context | Terminal Report? | Attach Context | ## Join and validate<br>Match context and Ads Data by client and exact period. Enter source=sheet. Use numeric metrics, fraction conversion rates and semicolon-separated work notes. Missing or inconsistent data becomes DATA_ERROR. |
| Normalize Dataset | n8n-nodes-base.code | Unify dataset schema | Load Previous Ads, Load Demo Dataset | Validate Dataset | ## Join and validate<br>Match context and Ads Data by client and exact period. Enter source=sheet. Use numeric metrics, fraction conversion rates and semicolon-separated work notes. Missing or inconsistent data becomes DATA_ERROR. |
| Validate Dataset | n8n-nodes-base.code | Run data validation checks | Normalize Dataset | Dataset Valid? | ## Join and validate<br>Match context and Ads Data by client and exact period. Enter source=sheet. Use numeric metrics, fraction conversion rates and semicolon-separated work notes. Missing or inconsistent data becomes DATA_ERROR. |
| Dataset Valid? | n8n-nodes-base.if | Branch on data validity | Validate Dataset | Calculate KPI Changes, Demo Error? | ## Join and validate<br>Match context and Ads Data by client and exact period. Enter source=sheet. Use numeric metrics, fraction conversion rates and semicolon-separated work notes. Missing or inconsistent data becomes DATA_ERROR. |
| Calculate KPI Changes | n8n-nodes-base.code | Compute week-over-week deltas | Dataset Valid? | Build Verified Facts | ## Calculate and draft<br>Code calculates KPI changes. Gemini writes a short summary without numbers. Malformed or numeric summaries are rejected. The deterministic table preserves metric meanings. Human review remains necessary for prose accuracy. |
| Build Verified Facts | n8n-nodes-base.code | Package verified metrics & facts | Calculate KPI Changes | Use Demo Draft? | ## Calculate and draft<br>Code calculates KPI changes. Gemini writes a short summary without numbers. Malformed or numeric summaries are rejected. The deterministic table preserves metric meanings. Human review remains necessary for prose accuracy. |
| Generate AI Draft | @n8n/n8n-nodes-langchain.googleGemini | Generate AI narrative summary | Use Demo Draft? | Validate AI Output | ## Calculate and draft<br>Code calculates KPI changes. Gemini writes a short summary without numbers. Malformed or numeric summaries are rejected. The deterministic table preserves metric meanings. Human review remains necessary for prose accuracy. |
| Validate AI Output | n8n-nodes-base.code | Validate AI output format | Mock AI Draft, Generate AI Draft | AI Output Valid? | ## Calculate and draft<br>Code calculates KPI changes. Gemini writes a short summary without numbers. Malformed or numeric summaries are rejected. The deterministic table preserves metric meanings. Human review remains necessary for prose accuracy. |
| Format Internal Review | n8n-nodes-base.code | Format HTML review email | AI Output Valid? | Demo Preview? | ## Review the complete report<br>Demo returns a preview only. Live mode stores the exact subject and body, then asks the reviewer to approve the entire email. Rejection or timeout sends nothing. Each approval can delay later clients. |
| Request Human Approval | n8n-nodes-base.gmail | Send interactive approval email | Write PENDING_APPROVAL | Normalize Approval Decision | ## Review the complete report<br>Demo returns a preview only. Live mode stores the exact subject and body, then asks the reviewer to approve the entire email. Rejection or timeout sends nothing. Each approval can delay later clients. |
| Send Client Email | n8n-nodes-base.gmail | Send final client report email | Restore Approved Report | Verify Gmail Send | ## Send and recover<br>Record SENDING before Gmail. No automatic Gmail retries. Verify its message ID before SENT. Interrupted PENDING_APPROVAL or SENDING rows stay protected: inspect executions and Gmail before resetting. Follow the recovery guide. |
| Prepare REJECTED | n8n-nodes-base.code | Format rejected status log | Route Approval | Write Final Report Status | ## Send and recover<br>Record SENDING before Gmail. No automatic Gmail retries. Verify its message ID before SENT. Interrupted PENDING_APPROVAL or SENDING rows stay protected: inspect executions and Gmail before resetting. Follow the recovery guide. |
| Write Final Report Status | n8n-nodes-base.googleSheets | Write terminal report status | Prepare DATA_ERROR, Prepare REJECTED, Prepare APPROVAL_TIMEOUT, Prepare SENT | Process Clients One at a Time | ## Send and recover<br>Record SENDING before Gmail. No automatic Gmail retries. Verify its message ID before SENT. Interrupted PENDING_APPROVAL or SENDING rows stay protected: inspect executions and Gmail before resetting. Follow the recovery guide. |
| Route Approval | n8n-nodes-base.switch | Route reviewer decision | Normalize Approval Decision | Prepare SENDING, Prepare REJECTED, Prepare APPROVAL_TIMEOUT | ## Review the complete report<br>Demo returns a preview only. Live mode stores the exact subject and body, then asks the reviewer to approve the entire email. Rejection or timeout sends nothing. Each approval can delay later clients. |
| Prepare APPROVAL_TIMEOUT | n8n-nodes-base.code | Format timeout status log | Route Approval | Write Final Report Status | ## Send and recover<br>Record SENDING before Gmail. No automatic Gmail retries. Verify its message ID before SENT. Interrupted PENDING_APPROVAL or SENDING rows stay protected: inspect executions and Gmail before resetting. Follow the recovery guide. |
| Filter Active Clients | n8n-nodes-base.code | Filter active client accounts | Get Active Clients from Sheet | Process Clients One at a Time | ## Select clients and periods<br>Read active clients. An optional ISO period_end overrides the previous completed Monday–Sunday week in the client timezone. Skip protected report states. Single execution only; Sheets is not an atomic lock. |
| Get Active Clients from Sheet | n8n-nodes-base.googleSheets | Read clients sheet | Demo Mode? | Filter Active Clients | ## Select clients and periods<br>Read active clients. An optional ISO period_end overrides the previous completed Monday–Sunday week in the client timezone. Skip protected report states. Single execution only; Sheets is not an atomic lock. |
| Process Clients One at a Time | n8n-nodes-base.splitInBatches | Iterate clients sequentially | Filter Active Clients, Skip Client, Write Final Report Status | Calculate Reporting Period, Loop Done | ## Select clients and periods<br>Read active clients. An optional ISO period_end overrides the previous completed Monday–Sunday week in the client timezone. Skip protected report states. Single execution only; Sheets is not an atomic lock. |
| Classify Report State | n8n-nodes-base.code | Extract existing report status | Check Reports | Terminal Report? | ## Select clients and periods<br>Read active clients. An optional ISO period_end overrides the previous completed Monday–Sunday week in the client timezone. Skip protected report states. Single execution only; Sheets is not an atomic lock. |
| Skip Client | n8n-nodes-base.noOp | Bypass node for processed clients | Terminal Report? | Process Clients One at a Time | ## Select clients and periods<br>Read active clients. An optional ISO period_end overrides the previous completed Monday–Sunday week in the client timezone. Skip protected report states. Single execution only; Sheets is not an atomic lock. |
| Load Current Ads | n8n-nodes-base.googleSheets | Load current period ads data | Attach Context | Attach Current Ads | ## Join and validate<br>Match context and Ads Data by client and exact period. Enter source=sheet. Use numeric metrics, fraction conversion rates and semicolon-separated work notes. Missing or inconsistent data becomes DATA_ERROR. |
| Attach Context | n8n-nodes-base.code | Attach context to state | Load Weekly Context | Load Current Ads | ## Join and validate<br>Match context and Ads Data by client and exact period. Enter source=sheet. Use numeric metrics, fraction conversion rates and semicolon-separated work notes. Missing or inconsistent data becomes DATA_ERROR. |
| Attach Current Ads | n8n-nodes-base.code | Attach current ads to state | Load Current Ads | Load Previous Ads | ## Join and validate<br>Match context and Ads Data by client and exact period. Enter source=sheet. Use numeric metrics, fraction conversion rates and semicolon-separated work notes. Missing or inconsistent data becomes DATA_ERROR. |
| Load Previous Ads | n8n-nodes-base.googleSheets | Load previous period ads data | Attach Current Ads | Normalize Dataset | ## Join and validate<br>Match context and Ads Data by client and exact period. Enter source=sheet. Use numeric metrics, fraction conversion rates and semicolon-separated work notes. Missing or inconsistent data becomes DATA_ERROR. |
| AI Output Valid? | n8n-nodes-base.if | Verify AI output validity | Validate AI Output | Format Internal Review, Demo Error? | ## Calculate and draft<br>Code calculates KPI changes. Gemini writes a short summary without numbers. Malformed or numeric summaries are rejected. The deterministic table preserves metric meanings. Human review remains necessary for prose accuracy. |
| Normalize Approval Decision | n8n-nodes-base.code | Normalize reviewer approval state | Request Human Approval | Route Approval | ## Review the complete report<br>Demo returns a preview only. Live mode stores the exact subject and body, then asks the reviewer to approve the entire email. Rejection or timeout sends nothing. Each approval can delay later clients. |
| Prepare SENT | n8n-nodes-base.code | Format sent status log | Verify Gmail Send | Write Final Report Status | ## Send and recover<br>Record SENDING before Gmail. No automatic Gmail retries. Verify its message ID before SENT. Interrupted PENDING_APPROVAL or SENDING rows stay protected: inspect executions and Gmail before resetting. Follow the recovery guide. |
| Loop Done | n8n-nodes-base.noOp | Termination point for client loop | Process Clients One at a Time | None | ## Select clients and periods<br>Read active clients. An optional ISO period_end overrides the previous completed Monday–Sunday week in the client timezone. Skip protected report states. Single execution only; Sheets is not an atomic lock. |
| Try Demo | n8n-nodes-base.manualTrigger | Manual demo execution trigger | None | Configure Report Template | ## Demo and configuration<br>Default demo mode uses fictional data and makes no external calls. Configure spreadsheet ID and sender name before live mode. Keep the schedule disabled until controlled testing passes. |
| Configure Report Template | n8n-nodes-base.set | Set global template parameters | Try Demo, Every Tuesday at 09:00 | Validate Report Configuration | ## Demo and configuration<br>Default demo mode uses fictional data and makes no external calls. Configure spreadsheet ID and sender name before live mode. Keep the schedule disabled until controlled testing passes. |
| Demo Mode? | n8n-nodes-base.if | Check if test mode is enabled | Validate Report Configuration | Load Demo Dataset, Get Active Clients from Sheet | ## Demo and configuration<br>Default demo mode uses fictional data and makes no external calls. Configure spreadsheet ID and sender name before live mode. Keep the schedule disabled until controlled testing passes. |
| Load Demo Dataset | n8n-nodes-base.code | Load mock data for demo | Demo Mode? | Normalize Dataset | ## Demo and configuration<br>Default demo mode uses fictional data and makes no external calls. Configure spreadsheet ID and sender name before live mode. Keep the schedule disabled until controlled testing passes. |
| Use Demo Draft? | n8n-nodes-base.if | Bypass Gemini in demo mode | Build Verified Facts | Mock AI Draft, Generate AI Draft | ## Calculate and draft<br>Code calculates KPI changes. Gemini writes a short summary without numbers. Malformed or numeric summaries are rejected. The deterministic table preserves metric meanings. Human review remains necessary for prose accuracy. |
| Mock AI Draft | n8n-nodes-base.code | Return mock AI draft in test mode | Use Demo Draft? | Validate AI Output | ## Calculate and draft<br>Code calculates KPI changes. Gemini writes a short summary without numbers. Malformed or numeric summaries are rejected. The deterministic table preserves metric meanings. Human review remains necessary for prose accuracy. |
| Demo Preview? | n8n-nodes-base.if | Return preview in test mode | Format Internal Review | Return Demo Preview, Prepare Pending Approval Log | ## Review the complete report<br>Demo returns a preview only. Live mode stores the exact subject and body, then asks the reviewer to approve the entire email. Rejection or timeout sends nothing. Each approval can delay later clients. |
| Return Demo Preview | n8n-nodes-base.code | Output demo preview object | Demo Preview? | None | ## Review the complete report<br>Demo returns a preview only. Live mode stores the exact subject and body, then asks the reviewer to approve the entire email. Rejection or timeout sends nothing. Each approval can delay later clients. |
| Prepare SENDING | n8n-nodes-base.code | Format sending status log | Route Approval | Write SENDING | ## Send and recover<br>Record SENDING before Gmail. No automatic Gmail retries. Verify its message ID before SENT. Interrupted PENDING_APPROVAL or SENDING rows stay protected: inspect executions and Gmail before resetting. Follow the recovery guide. |
| Write SENDING | n8n-nodes-base.googleSheets | Log sending status to sheet | Prepare SENDING | Restore Approved Report | ## Send and recover<br>Record SENDING before Gmail. No automatic Gmail retries. Verify its message ID before SENT. Interrupted PENDING_APPROVAL or SENDING rows stay protected: inspect executions and Gmail before resetting. Follow the recovery guide. |
| Restore Approved Report | n8n-nodes-base.code | Restore variables for email send | Write SENDING | Send Client Email | ## Send and recover<br>Record SENDING before Gmail. No automatic Gmail retries. Verify its message ID before SENT. Interrupted PENDING_APPROVAL or SENDING rows stay protected: inspect executions and Gmail before resetting. Follow the recovery guide. |
| Verify Gmail Send | n8n-nodes-base.code | Verify outbound Gmail message ID | Send Client Email | Prepare SENT | ## Send and recover<br>Record SENDING before Gmail. No automatic Gmail retries. Verify its message ID before SENT. Interrupted PENDING_APPROVAL or SENDING rows stay protected: inspect executions and Gmail before resetting. Follow the recovery guide. |
| Demo Error? | n8n-nodes-base.if | Check error state in demo mode | Dataset Valid?, AI Output Valid? | Return Demo Error, Prepare DATA_ERROR | ## Join and validate<br>Match context and Ads Data by client and exact period. Enter source=sheet. Use numeric metrics, fraction conversion rates and semicolon-separated work notes. Missing or inconsistent data becomes DATA_ERROR. |
| Return Demo Error | n8n-nodes-base.code | Format demo error output | Demo Error? | None | ## Join and validate<br>Match context and Ads Data by client and exact period. Enter source=sheet. Use numeric metrics, fraction conversion rates and semicolon-separated work notes. Missing or inconsistent data becomes DATA_ERROR. |
| Validate Report Configuration | n8n-nodes-base.code | Validate configuration parameters | Configure Report Template | Demo Mode? | ## Demo and configuration<br>Default demo mode uses fictional data and makes no external calls. Configure spreadsheet ID and sender name before live mode. Keep the schedule disabled until controlled testing passes. |

---

### 4. Reproducing the Workflow from Scratch

#### Step 1: Initialize Triggers and Configuration
1. Create a **Manual Trigger** (`Try Demo`) and a **Schedule Trigger** (`Every Tuesday at 09:00`, set interval to every Tuesday at 09:00, disabled by default).
2. Add a **Set** node (`Configure Report Template`) connected to both triggers. Configure assignments:
   - `test_mode` (Boolean): `true`
   - `spreadsheet_id` (String): `YOUR_SPREADSHEET_ID`
   - `sender_name` (String): `Your reporting team`
   - `run_started_at` (String): `={{ $now.toISO() }}`
3. Add a **Code** node (`Validate Report Configuration`) to validate `test_mode`, `spreadsheet_id`, and `sender_name`.
4. Add an **If** node (`Demo Mode?`) checking `{{ $json.test_mode }}`.

#### Step 2: Client Iteration and Idempotency
1. Connect the false output of `Demo Mode?` to a **Google Sheets** node (`Get Active Clients from Sheet`). Configure resource: `sheet`, operation: `read`, range `A1:J1001`, sheet name `Clients`.
2. Connect to a **Code** node (`Filter Active Clients`) to filter items where `active === true`.
3. Connect to a **Split In Batches** node (`Process Clients One at a Time`) with batch size `1`.
4. Connect the loop output to a **Code** node (`Calculate Reporting Period`) to establish reporting start/end dates.
5. Connect to a **Set** node (`Build Report Key`) assigning `report_key` as `={{ $json.client_id + ':' + $json.period_start + ':' + $json.period_end }}`.
6. Connect to a **Google Sheets** node (`Check Reports`) to read existing records from the `Reports` sheet matching `report_key`.
7. Connect to a **Code** node (`Classify Report State`) and an **If** node (`Terminal Report?`) to check if the report status is terminal. If true, route to a **NoOp** node (`Skip Client`) looping back to `Process Clients One at a Time`.

#### Step 3: Data Ingestion and Validation
1. If not terminal, connect to a **Google Sheets** node (`Load Weekly Context`) reading from the `Weekly Context` sheet matching `client_id`, `period_start`, and `period_end`.
2. Connect to a **Code** node (`Attach Context`), then a **Google Sheets** node (`Load Current Ads`) reading from the `Ads Data` sheet for `CURRENT` period type.
3. Attach current ads via a **Code** node (`Attach Current Ads`), then read previous ads via **Google Sheets** (`Load Previous Ads`) for `PREVIOUS` period type.
4. For demo mode, connect true output of `Demo Mode?` to a **Code** node (`Load Demo Dataset`).
5. Connect both live data and demo dataset paths to a **Code** node (`Normalize Dataset`), followed by a **Code** node (`Validate Dataset`) and an **If** node (`Dataset Valid?`).
6. If dataset is invalid, route to an **If** node (`Demo Error?`). In test mode, output via **Code** (`Return Demo Error`); otherwise, prepare `DATA_ERROR`.

#### Step 4: KPI Calculation and AI Summarization
1. If dataset is valid, connect to a **Code** node (`Calculate KPI Changes`), then a **Code** node (`Build Verified Facts`).
2. Connect to an **If** node (`Use Demo Draft?`) checking `{{ $('Normalize Dataset').item.json.test_mode }}`.
3. If true, route to a **Code** node (`Mock AI Draft`). If false, route to a **Google Gemini** node (`Generate AI Draft`) using model `models/gemini-3.6-flash`, temperature `0.2`, JSON output enabled.
4. Connect both AI paths to a **Code** node (`Validate AI Output`), followed by an **If** node (`AI Output Valid?`). Route invalid outputs to `Demo Error?`.

#### Step 5: Human Review and Approval Routing
1. If AI output is valid, connect to a **Code** node (`Format Internal Review`) to build email templates.
2. Connect to an **If** node (`Demo Preview?`) checking `{{ $json.test_mode }}`. In test mode, return preview via **Code** (`Return Demo Preview`).
3. In live mode, connect to a **Code** node (`Prepare Pending Approval Log`), then a **Google Sheets** node (`Write PENDING_APPROVAL`) appending `PENDING_APPROVAL` status.
4. Connect to a **Gmail** node (`Request Human Approval`) using the `sendAndWait` operation with approval type `double` (Approve/Reject) and a 24-hour timeout.
5. Connect to a **Code** node (`Normalize Approval Decision`), followed by a **Switch** node (`Route Approval`) routing to `approved`, `rejected`, or `timeout`.

#### Step 6: Delivery and Status Logging
1. For approved reviews, connect to a **Code** node (`Prepare SENDING`), a **Google Sheets** node (`Write SENDING`), a **Code** node (`Restore Approved Report`), and a **Gmail** node (`Send Client Email`) to deliver the final report.
2. Verify the Gmail response ID via a **Code** node (`Verify Gmail Send`), format success via **Code** (`Prepare SENT`), and log via **Google Sheets** (`Write Final Report Status`).
3. For rejected or timeout routes, connect via **Code** (`Prepare REJECTED` or `Prepare APPROVAL_TIMEOUT`) directly to `Write Final Report Status`.
4. Loop `Write Final Report Status` back to `Process Clients One at a Time` to process the next client.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Sequential batch processing for clients | Designed for small client batches (tested up to 10 clients per run) to prevent Google Sheets rate limits and handle sequential approvals. |
| Fictional demo dataset included | Run `Try Demo` first to test the complete logic without needing external credentials or live spreadsheets. |
| Credentials required | Requires Google Sheets OAuth2, Google Gemini API, and Gmail OAuth2 credentials configured in n8n. |