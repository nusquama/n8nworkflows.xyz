Watch output anomalies in workflows with data tables and Slack alerts

https://n8nworkflows.xyz/workflows/watch-output-anomalies-in-workflows-with-data-tables-and-slack-alerts-23479


# Watch output anomalies in workflows with data tables and Slack alerts

### 1. Workflow Overview

This workflow functions as an automated observability watchdog designed to detect silent failures, unexpected drops in output volume, and data integrity anomalies in other n8n workflows. While workflows can terminate successfully with a green execution status, they may fail to output data or process significantly fewer items than expected.

The operational logic is organized into seven functional blocks:
- **1.1 Input Reception & Configuration:** Ingests execution receipts via Webhook POST requests or triggers evaluation hourly via a Schedule trigger, tagging the entry point and merging global configuration settings.
- **1.2 Store a Receipt:** Validates incoming receipt payloads (`workflowKey`, `runId`, `itemsIn`, `itemsOut`, `itemsRejected`), records them in an n8n Data Table, and issues appropriate HTTP responses (200, 400, or 500).
- **1.3 Read History and Judge:** Reads historical receipts and findings from Data Tables and processes an evaluation algorithm using cadence, hard floors, trailing medians, and item conservation checks.
- **1.4 Record New Findings:** Identifies new anomalies, filters out previously sent findings, and queues them for persistence in the findings Data Table.
- **1.5 Send and Mark Sent:** Consolidates pending findings into a single structured message, dispatches it to a Slack channel, and updates the status of successfully delivered findings in the Data Table.
- **1.6 Answer the Caller:** Returns an explicit JSON report if the check was initiated via an on-demand webhook request, or completes silently for scheduled runs.
- **1.7 Error Alerting:** Catches table read/write failures, invalid configuration schemas, or partial update errors, and routes an emergency notification to Slack.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** Acts as the dual entry point for the workflow. It standardizes triggers coming either from an on-demand webhook call or an hourly schedule, injects execution metadata, and loads the central operational settings.
- **Nodes Involved:** `Watchdog Webhook`, `Hourly Check Schedule`, `Mark Webhook Entry`, `Mark Scheduled Entry`, `Settings`, `Receipt or Check`.
- **Node Details:**
  - `Watchdog Webhook` (`n8n-nodes-base.webhook`):
    - *Role:* Ingests external POST requests (either receipts or manual check commands).
    - *Configuration:* Path set to `output-watchdog`, HTTP method `POST`, response mode handled by downstream response nodes.
    - *Inputs/Outputs:* Input: HTTP Request. Output: `Mark Webhook Entry`.
  - `Hourly Check Schedule` (`n8n-nodes-base.scheduleTrigger`):
    - *Role:* Triggers an automated watchdog audit every hour.
    - *Configuration:* Interval set to `1` hour.
    - *Inputs/Outputs:* Input: None. Output: `Mark Scheduled Entry`.
  - `Mark Webhook Entry` (`n8n-nodes-base.set`):
    - *Role:* Evaluates webhook payloads to determine whether the incoming action is a check request or a receipt submission.
    - *Expressions:* Sets `entry` to `check_webhook` if `$json.body.action === 'check'`, otherwise defaults to `receipt`.
    - *Inputs/Outputs:* Input: `Watchdog Webhook`. Output: `Settings`.
  - `Mark Scheduled Entry` (`n8n-nodes-base.set`):
    - *Role:* Assigns a distinct execution tag for time-based triggers.
    - *Expressions:* Sets `entry` explicitly to `check_schedule`.
    - *Inputs/Outputs:* Input: `Hourly Check Schedule`. Output: `Settings`.
  - `Settings` (`n8n-nodes-base.set`):
    - *Role:* Defines centralized operational variables (table names, Slack channels, thresholds, defaults, and workflow-specific evaluation parameters).
    - *Configuration:* Establishes table names (`watchdog_receipts`, `watchdog_findings`), Slack alert destination (`automation-alerts`), baseline parameters, and a JSON string config for watched workflows.
    - *Inputs/Outputs:* Input: `Mark Webhook Entry` or `Mark Scheduled Entry`. Output: `Receipt or Check`.
  - `Receipt or Check` (`n8n-nodes-base.switch`):
    - *Role:* Branches execution flow depending on whether the task is processing a workflow receipt or performing an audit check.
    - *Configuration:* Routes based on whether `$json.entry` equals `receipt` or starts with `check`.
    - *Inputs/Outputs:* Input: `Settings`. Output 0: `Read Receipt Fields`; Output 1: `Read Receipts`.

---

#### 2.2 Store a Receipt
- **Overview:** Validates structural integrity and data types of incoming workflow execution receipts, persists valid entries into the receipts Data Table, and handles error states via HTTP response codes and failure alerts.
- **Nodes Involved:** `Read Receipt Fields`, `Receipt Valid`, `Reply 400 Bad Receipt`, `Save Receipt`, `Check Receipt Write`, `Receipt Stored`, `Reply 200 Receipt Stored`, `Reply 500 Receipt Not Stored`.
- **Node Details:**
  - `Read Receipt Fields` (`n8n-nodes-base.code`):
    - *Role:* Sanitizes and validates payload attributes (`workflowKey`, `runId`, `itemsIn`, `itemsOut`, `itemsRejected`).
    - *Expressions:* JavaScript logic validating non-empty strings and whole number invariants.
    - *Inputs/Outputs:* Input: `Receipt or Check`. Output: `Receipt Valid`.
    - *Edge Cases:* Missing mandatory fields or negative item counts populate a `problems` array and flag the receipt as invalid.
  - `Receipt Valid` (`n8n-nodes-base.if`):
    - *Role:* Checks validation boolean status.
    - *Configuration:* Verifies `={{ $json.valid }}` evaluates to true.
    - *Inputs/Outputs:* Input: `Read Receipt Fields`. True output: `Save Receipt`. False output: `Reply 400 Bad Receipt`.
  - `Reply 400 Bad Receipt` (`n8n-nodes-base.respondToWebhook`):
    - *Role:* Rejects malformed receipts.
    - *Configuration:* HTTP Response Code `400`, JSON body returns validation error messages.
    - *Inputs/Outputs:* Input: `Receipt Valid` (False). Output: Terminal node.
  - `Save Receipt` (`n8n-nodes-base.dataTable`):
    - *Role:* Inserts the verified receipt record into the target data table.
    - *Configuration:* Resource: Row, Operation: Insert, Table Name: `={{ $json.receiptsTable }}`, Error handling: Continue regular output.
    - *Inputs/Outputs:* Input: `Receipt Valid` (True). Output: `Check Receipt Write`.
    - *Edge Cases:* Database connection failures or missing tables return error rows.
  - `Check Receipt Write` (`n8n-nodes-base.code`):
    - *Role:* Confirms whether the row was successfully committed to the database.
    - *Inputs/Outputs:* Input: `Save Receipt`. Output: `Receipt Stored`.
  - `Receipt Stored` (`n8n-nodes-base.if`):
    - *Role:* Evaluates write success.
    - *Configuration:* Verifies `$json.stored` equals true.
    - *Inputs/Outputs:* Input: `Check Receipt Write`. True output: `Reply 200 Receipt Stored`. False output: `Reply 500 Receipt Not Stored`.
  - `Reply 200 Receipt Stored` (`n8n-nodes-base.respondToWebhook`):
    - *Role:* Acknowledges successful receipt ingestion to the calling workflow.
    - *Configuration:* HTTP Response Code `200`.
    - *Inputs/Outputs:* Input: `Receipt Stored` (True). Output: Terminal node.
  - `Reply 500 Receipt Not Stored` (`n8n-nodes-base.respondToWebhook`):
    - *Role:* Returns a server error if database write confirmation fails.
    - *Configuration:* HTTP Response Code `500`.
    - *Inputs/Outputs:* Input: `Receipt Stored` (False). Output: `Describe Failed Step`.

---

#### 2.3 Read History and Judge
- **Overview:** Retrieves historical receipts and prior evaluation findings from storage, then executes a programmatic audit across all monitored workflows to identify silence, output drops, floor violations, and item conservation mismatches.
- **Nodes Involved:** `Read Receipts`, `Pack Receipts`, `Read Findings`, `Evaluate Findings`, `Reads and Settings OK`.
- **Node Details:**
  - `Read Receipts` (`n8n-nodes-base.dataTable`):
    - *Role:* Fetches all rows from the receipts data table.
    - *Configuration:* Resource: Row, Operation: Get, Return All: True, Table Name: `={{ $json.receiptsTable }}`, Error handling: Continue regular output.
    - *Inputs/Outputs:* Input: `Receipt or Check`. Output: `Pack Receipts`.
  - `Pack Receipts` (`n8n-nodes-base.code`):
    - *Role:* Aggregates raw data table records and constructs an evaluation input payload.
    - *Inputs/Outputs:* Input: `Read Receipts`. Output: `Read Findings`.
  - `Read Findings` (`n8n-nodes-base.dataTable`):
    - *Role:* Retrieves existing records from the findings data table to prevent duplicate notifications.
    - *Configuration:* Resource: Row, Operation: Get, Return All: True, Table Name: `={{ $json.findingsTable }}`, Error handling: Continue regular output.
    - *Inputs/Outputs:* Input: `Pack Receipts`. Output: `Evaluate Findings`.
  - `Evaluate Findings` (`n8n-nodes-base.code`):
    - *Role:* Core evaluation engine. Computes workflow cadence baselines, analyzes trailing medians, enforces hard output floors, and validates item conservation (`itemsIn === itemsOut + itemsRejected`).
    - *Inputs/Outputs:* Input: `Read Findings`. Output: `Reads and Settings OK`.
    - *Edge Cases:* Unparsable JSON in `watchedWorkflows` settings or data table read errors generate failure reports.
  - `Reads and Settings OK` (`n8n-nodes-base.if`):
    - *Role:* Validates that historical data reads and configuration parsing succeeded.
    - *Configuration:* Verifies `={{ $json.readsOk }}` is true.
    - *Inputs/Outputs:* Input: `Evaluate Findings`. True output: `Any Findings to Send`. False output: `Describe Failed Step`.

---

#### 2.4 Record New Findings
- **Overview:** Formats newly discovered anomalies, filters out items that have already been marked as sent, and prepares records for persistence in the findings table.
- **Nodes Involved:** `Any Findings to Send`, `Expand New Findings`, `Has New Findings`, `Save New Finding`, `Check Findings Saved`.
- **Node Details:**
  - `Any Findings to Send` (`n8n-nodes-base.if`):
    - *Role:* Checks whether any findings require notification.
    - *Configuration:* Verifies `={{ $json.toSend.length }}` > 0.
    - *Inputs/Outputs:* Input: `Reads and Settings OK`. True output: `Expand New Findings`. False output: `Build Check Result`.
  - `Expand New Findings` (`n8n-nodes-base.code`):
    - *Role:* Flattens new findings arrays into individual items for database insertion.
    - *Inputs/Outputs:* Input: `Any Findings to Send`. Output: `Has New Findings`.
  - `Has New Findings` (`n8n-nodes-base.if`):
    - *Role:* Confirms whether batch insertion is required.
    - *Configuration:* Verifies `skipInsert` is false.
    - *Inputs/Outputs:* Input: `Expand New Findings`. True output: `Save New Finding`. False output: `Check Findings Saved`.
  - `Save New Finding` (`n8n-nodes-base.dataTable`):
    - *Role:* Inserts new finding records with an `unsent` status into the data table.
    - *Configuration:* Resource: Row, Operation: Insert, Table Name: `={{ $json.findingsTable }}`, Error handling: Continue regular output.
    - *Inputs/Outputs:* Input: `Has New Findings`. Output: `Check Findings Saved`.
  - `Check Findings Saved` (`n8n-nodes-base.code`):
    - *Role:* Verifies insertion results and constructs the consolidated alert message payload for Slack.
    - *Inputs/Outputs:* Input: `Save New Finding` (or `Has New Findings` bypass). Output: `Post Findings to Slack`.

---

#### 2.5 Send and Mark Sent
- **Overview:** Dispatches aggregated alerts to the configured Slack channel, verifies delivery confirmation, and marks successfully processed findings as `sent` in the data table.
- **Nodes Involved:** `Post Findings to Slack`, `Check Slack Result`, `Slack Delivered`, `Mark Finding Sent`, `Check Marked Sent`, `Marked Sent OK`.
- **Node Details:**
  - `Post Findings to Slack` (`n8n-nodes-base.slack`):
    - *Role:* Posts the consolidated alert message to the target channel.
    - *Configuration:* Resource: Message, Operation: Post, Channel: `={{ $json.slackAlertChannel }}`, Text: `={{ $json.alertText }}`, Error handling: Continue regular output.
    - *Inputs/Outputs:* Input: `Check Findings Saved`. Output: `Check Slack Result`.
    - *Edge Cases:* API authentication failures or invalid channel configurations return error payloads.
  - `Check Slack Result` (`n8n-nodes-base.code`):
    - *Role:* Parses the Slack API response to verify successful delivery.
    - *Inputs/Outputs:* Input: `Post Findings to Slack`. Output: `Slack Delivered`.
  - `Slack Delivered` (`n8n-nodes-base.if`):
    - *Role:* Checks whether Slack confirmed message delivery.
    - *Configuration:* Verifies `={{ $json.delivered }}` is true.
    - *Inputs/Outputs:* Input: `Check Slack Result`. True output: `Mark Finding Sent`. False output: `Build Check Result`.
  - `Mark Finding Sent` (`n8n-nodes-base.dataTable`):
    - *Role:* Updates delivered findings in the data table, setting status to `sent` and updating the timestamp.
    - *Configuration:* Resource: Row, Operation: Update, Match Type: All conditions (`findingKey` equals value), Table Name: `={{ $json.findingsTable }}`, Error handling: Continue regular output.
    - *Inputs/Outputs:* Input: `Slack Delivered` (True). Output: `Check Marked Sent`.
  - `Check Marked Sent` (`n8n-nodes-base.code`):
    - *Role:* Verifies that all expected records were successfully updated in the database.
    - *Inputs/Outputs:* Input: `Mark Finding Sent`. Output: `Marked Sent OK`.
  - `Marked Sent OK` (`n8n-nodes-base.if`):
    - *Role:* Checks for database update anomalies.
    - *Configuration:* Verifies `markFailed` is false.
    - *Inputs/Outputs:* Input: `Check Marked Sent`. True output: `Build Check Result`. False output: `Describe Failed Step`.

---

#### 2.6 Answer the Caller
- **Overview:** Packages execution summaries and returns appropriate HTTP responses for webhook-initiated runs, while allowing scheduled runs to conclude silently.
- **Nodes Involved:** `Build Check Result`, `Route Check Result`, `Reply 200 Check Result`, `Reply 500 Check Failed`.
- **Node Details:**
  - `Build Check Result` (`n8n-nodes-base.code`):
    - *Role:* Assembles the final audit report object.
    - *Inputs/Outputs:* Input: `Marked Sent OK` (or bypass nodes). Output: `Route Check Result`.
  - `Route Check Result` (`n8n-nodes-base.switch`):
    - *Role:* Directs execution based on the entry mode and HTTP status code.
    - *Configuration:* Routes to `Reply 200 Check Result` if webhook entry with status 200, `Reply 500 Check Failed` if webhook entry with status 500, or the fallback for scheduled runs.
    - *Inputs/Outputs:* Input: `Build Check Result`. Outputs: Webhook 200 reply, Webhook 500 reply, or Scheduled execution (no reply).
  - `Reply 200 Check Result` (`n8n-nodes-base.respondToWebhook`):
    - *Role:* Returns successful check results to the webhook caller.
    - *Configuration:* Response Code `200`, JSON body equals `={{ $json.reply }}`.
    - *Inputs/Outputs:* Input: `Route Check Result`. Output: Terminal node.
  - `Reply 500 Check Failed` (`n8n-nodes-base.respondToWebhook`):
    - *Role:* Returns a failure status report to the webhook caller.
    - *Configuration:* Response Code `500`, JSON body equals `={{ $json.reply }}`.
    - *Inputs/Outputs:* Input: `Route Check Result`. Output: Terminal node.

---

#### 2.7 Error Alerting
- **Overview:** Captures critical system faults (such as database read/write errors or partial update failures) and dispatches an emergency notification to the administrator Slack channel.
- **Nodes Involved:** `Describe Failed Step`, `Alert Slack Failed Step`, `Report Failed Check`.
- **Node Details:**
  - `Describe Failed Step` (`n8n-nodes-base.code`):
    - *Role:* Compiles error context, failed step names, and remediation guidance.
    - *Inputs/Outputs:* Input: Error routing from preceding check nodes. Output: `Alert Slack Failed Step`.
  - `Alert Slack Failed Step` (`n8n-nodes-base.slack`):
    - *Role:* Dispatches system failure alerts to Slack.
    - *Configuration:* Resource: Message, Operation: Post, Channel: `={{ $json.alertChannel }}`, Text: `={{ $json.alertText }}`, Error handling: Continue regular output.
    - *Inputs/Outputs:* Input: `Describe Failed Step`. Output: `Report Failed Check`.
  - `Report Failed Check` (`n8n-nodes-base.code`):
    - *Role:* Finalizes execution state after a failure notification attempt.
    - *Inputs/Outputs:* Input: `Alert Slack Failed Step`. Output: `Build Check Result`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview Note | `n8n-nodes-base.stickyNote` | Documents workflow design, architecture, setup instructions, and limits. | None | None | ## Output receipts and watchdog... |
| Note: Receive and Configure | `n8n-nodes-base.stickyNote` | Outlines the entry and configuration logic block. | None | None | ### 1. Receive and configure... |
| Note: Store a Receipt | `n8n-nodes-base.stickyNote` | Outlines receipt validation and storage logic. | None | None | ### 2. Store a receipt... |
| Note: Read History and Judge | `n8n-nodes-base.stickyNote` | Outlines receipt history reading and auditing logic. | None | None | ### 3. Read the history and judge it... |
| Note: Record New Findings | `n8n-nodes-base.stickyNote` | Outlines persistence logic for new anomalies. | None | None | ### 4. Record new findings... |
| Note: Send and Mark Sent | `n8n-nodes-base.stickyNote` | Outlines Slack alert dispatch and status update logic. | None | None | ### 5. Send the alert and mark it sent... |
| Note: Answer the Caller | `n8n-nodes-base.stickyNote` | Outlines response handling for webhooks versus schedules. | None | None | ### 6. Answer the caller... |
| Note: Alert When a Step Fails | `n8n-nodes-base.stickyNote` | Outlines emergency notification logic for system faults. | None | None | ### 7. Alert when a step fails... |
| Watchdog Webhook | `n8n-nodes-base.webhook` | Ingests receipts or manual audit trigger requests. | None | Mark Webhook Entry | ### 1. Receive and configure... |
| Hourly Check Schedule | `n8n-nodes-base.scheduleTrigger` | Triggers periodic health checks every hour. | None | Mark Scheduled Entry | ### 1. Receive and configure... |
| Mark Webhook Entry | `n8n-nodes-base.set` | Determines webhook action type (`check` vs `receipt`). | Watchdog Webhook | Settings | ### 1. Receive and configure... |
| Mark Scheduled Entry | `n8n-nodes-base.set` | Assigns scheduled run entry type. | Hourly Check Schedule | Settings | ### 1. Receive and configure... |
| Settings | `n8n-nodes-base.set` | Configures tables, channels, and thresholds. | Mark Webhook Entry, Mark Scheduled Entry | Receipt or Check | ### 1. Receive and configure... |
| Receipt or Check | `n8n-nodes-base.switch` | Routes execution based on entry type. | Settings | Read Receipt Fields, Read Receipts | ### 1. Receive and configure... |
| Read Receipt Fields | `n8n-nodes-base.code` | Validates and sanitizes incoming receipt data. | Receipt or Check | Receipt Valid | ### 2. Store a receipt... |
| Receipt Valid | `n8n-nodes-base.if` | Evaluates receipt validation status. | Read Receipt Fields | Save Receipt, Reply 400 Bad Receipt | ### 2. Store a receipt... |
| Reply 400 Bad Receipt | `n8n-nodes-base.respondToWebhook` | Responds with HTTP 400 for invalid receipts. | Receipt Valid | None | ### 2. Store a receipt... |
| Save Receipt | `n8n-nodes-base.dataTable` | Inserts valid receipts into the Data Table. | Receipt Valid | Check Receipt Write | ### 2. Store a receipt... |
| Check Receipt Write | `n8n-nodes-base.code` | Confirms receipt database persistence. | Save Receipt | Receipt Stored | ### 2. Store a receipt... |
| Receipt Stored | `n8n-nodes-base.if` | Evaluates whether receipt persistence succeeded. | Check Receipt Write | Reply 200 Receipt Stored, Reply 500 Receipt Not Stored | ### 2. Store a receipt... |
| Reply 200 Receipt Stored | `n8n-nodes-base.respondToWebhook` | Returns HTTP 200 upon successful storage. | Receipt Stored | None | ### 2. Store a receipt... |
| Reply 500 Receipt Not Stored | `n8n-nodes-base.respondToWebhook` | Returns HTTP 500 if receipt storage fails. | Receipt Stored | Describe Failed Step | ### 2. Store a receipt... |
| Read Receipts | `n8n-nodes-base.dataTable` | Reads all records from the receipts Data Table. | Receipt or Check | Pack Receipts | ### 3. Read the history and judge it... |
| Pack Receipts | `n8n-nodes-base.code` | Prepares receipt history for evaluation. | Read Receipts | Read Findings | ### 3. Read the history and judge it... |
| Read Findings | `n8n-nodes-base.dataTable` | Reads historical findings from the Data Table. | Pack Receipts | Evaluate Findings | ### 3. Read the history and judge it... |
| Evaluate Findings | `n8n-nodes-base.code` | Audits workflows for silence, floors, medians, and conservation. | Read Findings | Reads and Settings OK | ### 3. Read the history and judge it... |
| Reads and Settings OK | `n8n-nodes-base.if` | Verifies data reads and settings integrity. | Evaluate Findings | Any Findings to Send, Describe Failed Step | ### 3. Read the history and judge it... |
| Any Findings to Send | `n8n-nodes-base.if` | Checks if any findings require processing. | Reads and Settings OK | Expand New Findings, Build Check Result | ### 4. Record new findings... |
| Expand New Findings | `n8n-nodes-base.code` | Flattens new findings for batch insertion. | Any Findings to Send | Has New Findings | ### 4. Record new findings... |
| Has New Findings | `n8n-nodes-base.if` | Determines if new findings need saving. | Expand New Findings | Save New Finding, Check Findings Saved | ### 4. Record new findings... |
| Save New Finding | `n8n-nodes-base.dataTable` | Inserts new findings with `unsent` status. | Has New Findings | Check Findings Saved | ### 4. Record new findings... |
| Check Findings Saved | `n8n-nodes-base.code` | Prepares Slack alert message text. | Save New Finding, Has New Findings | Post Findings to Slack | ### 4. Record new findings... |
| Post Findings to Slack | `n8n-nodes-base.slack` | Dispatches findings notification to Slack. | Check Findings Saved | Check Slack Result | ### 5. Send the alert and mark it sent... |
| Check Slack Result | `n8n-nodes-base.code` | Parses Slack delivery response status. | Post Findings to Slack | Slack Delivered | ### 5. Send the alert and mark it sent... |
| Slack Delivered | `n8n-nodes-base.if` | Verifies successful Slack transmission. | Check Slack Result | Mark Finding Sent, Build Check Result | ### 5. Send the alert and mark it sent... |
| Mark Finding Sent | `n8n-nodes-base.dataTable` | Updates finding status to `sent` in database. | Slack Delivered | Check Marked Sent | ### 5. Send the alert and mark it sent... |
| Check Marked Sent | `n8n-nodes-base.code` | Verifies database update counts. | Mark Finding Sent | Marked Sent OK | ### 5. Send the alert and mark it sent... |
| Marked Sent OK | `n8n-nodes-base.if` | Evaluates whether all records were updated. | Check Marked Sent | Build Check Result, Describe Failed Step | ### 5. Send the alert and mark it sent... |
| Build Check Result | `n8n-nodes-base.code` | Assembles final execution report structure. | Marked Sent OK, Slack Delivered, Any Findings to Send, Report Failed Check | Route Check Result | ### 6. Answer the caller... |
| Route Check Result | `n8n-nodes-base.switch` | Routes final response based on entry mode. | Build Check Result | Reply 200 Check Result, Reply 500 Check Failed, [Scheduled run] | ### 6. Answer the caller... |
| Reply 200 Check Result | `n8n-nodes-base.respondToWebhook` | Returns HTTP 200 JSON report to webhook caller. | Route Check Result | None | ### 6. Answer the caller... |
| Reply 500 Check Failed | `n8n-nodes-base.respondToWebhook` | Returns HTTP 500 JSON error report to webhook caller. | Route Check Result | None | ### 6. Answer the caller... |
| Describe Failed Step | `n8n-nodes-base.code` | Formats system failure notification details. | Reply 500 Receipt Not Stored, Reads and Settings OK, Marked Sent OK | Alert Slack Failed Step | ### 7. Alert when a step fails... |
| Alert Slack Failed Step | `n8n-nodes-base.slack` | Posts critical failure alert to Slack. | Describe Failed Step | Report Failed Check | ### 7. Alert when a step fails... |
| Report Failed Check | `n8n-nodes-base.code` | Finalizes error reporting state. | Alert Slack Failed Step | Build Check Result | ### 7. Alert when a step fails... |

---

### 4. Reproducing the Workflow from Scratch

To recreate this workflow manually in n8n, follow these sequential steps:

1. **Create Data Tables:**
   - Create two Data Tables in n8n:
     - `watchdog_receipts`: Columns: `workflowKey` (text), `runId` (text), `itemsIn` (number), `itemsOut` (number), `itemsRejected` (number), `receivedAt` (date). Do not use reserved column names like `id`, `createdAt`, or `updatedAt`.
     - `watchdog_findings`: Columns: `findingKey` (text), `workflowKey` (text), `kind` (text), `message` (text), `status` (text), `foundAt` (date), `sentAt` (date).

2. **Add Triggers and Entry Nodes:**
   - **Node 1 (`Watchdog Webhook`):** Type `n8n-nodes-base.webhook`. Set path to `output-watchdog`, method `POST`, response mode to `Response node`.
   - **Node 2 (`Hourly Check Schedule`):** Type `n8n-nodes-base.scheduleTrigger`. Set interval to `1` hour.
   - **Node 3 (`Mark Webhook Entry`):** Type `n8n-nodes-base.set`. Add assignment `entry` = `={{ $json.body && $json.body.action === 'check' ? 'check_webhook' : 'receipt' }}`. Connect `Watchdog Webhook` output here.
   - **Node 4 (`Mark Scheduled Entry`):** Type `n8n-nodes-base.set`. Add assignment `entry` = `check_schedule`. Connect `Hourly Check Schedule` output here.

3. **Configure Central Settings & Routing:**
   - **Node 5 (`Settings`):** Type `n8n-nodes-base.set`. Define fields: `receiptsTable` (`watchdog_receipts`), `findingsTable` (`watchdog_findings`), `slackAlertChannel` (`automation-alerts`), `watchedWorkflows` (JSON string containing defaults and workflow overrides), `baselineReceipts` (`14`), `minBaseline` (`3`), `silenceFactor` (`2`), `lookbackHours` (`24`), `alertWindowHours` (`24`), `allowTestFixtures` (`false`). Connect both `Mark Webhook Entry` and `Mark Scheduled Entry` to this node.
   - **Node 6 (`Receipt or Check`):** Type `n8n-nodes-base.switch`. Add rules matching `={{ $json.entry }}` equal to `receipt` (Output 0) or starting with `check` (Output 1). Connect `Settings` output here.

4. **Build Receipt Ingestion Branch (Output 0):**
   - **Node 7 (`Read Receipt Fields`):** Type `n8n-nodes-base.code`. Insert JS logic to validate payload fields and determine validity.
   - **Node 8 (`Receipt Valid`):** Type `n8n-nodes-base.if`. Check `={{ $json.valid }}` is true.
   - **Node 9 (`Reply 400 Bad Receipt`):** Type `n8n-nodes-base.respondToWebhook`. Response code `400`, JSON body `={{ { status: 'rejected', problems: $json.problems } }}`. Connect to `Receipt Valid` false branch.
   - **Node 10 (`Save Receipt`):** Type `n8n-nodes-base.dataTable`. Resource: Row, Operation: Insert, Table Name: `={{ $json.receiptsTable }}`, Error handling: Continue regular output. Connect to `Receipt Valid` true branch.
   - **Node 11 (`Check Receipt Write`):** Type `n8n-nodes-base.code`. Check if table returned the written row.
   - **Node 12 (`Receipt Stored`):** Type `n8n-nodes-base.if`. Verify `={{ $json.stored }}` is true.
   - **Node 13 (`Reply 200 Receipt Stored`):** Type `n8n-nodes-base.respondToWebhook`. Response code `200`. Connect to true branch.
   - **Node 14 (`Reply 500 Receipt Not Stored`):** Type `n8n-nodes-base.respondToWebhook`. Response code `500`. Connect to false branch.

5. **Build Watchdog Audit Branch (Output 1):**
   - **Node 15 (`Read Receipts`):** Type `n8n-nodes-base.dataTable`. Resource: Row, Operation: Get, Return All: True, Table Name: `={{ $json.receiptsTable }}`, Error handling: Continue regular output. Connect to `Receipt or Check` Output 1.
   - **Node 16 (`Pack Receipts`):** Type `n8n-nodes-base.code`. Aggregate receipts and prepare context.
   - **Node 17 (`Read Findings`):** Type `n8n-nodes-base.dataTable`. Resource: Row, Operation: Get, Return All: True, Table Name: `={{ $json.findingsTable }}`, Error handling: Continue regular output.
   - **Node 18 (`Evaluate Findings`):** Type `n8n-nodes-base.code`. Execute the audit algorithm (cadence, floors, medians, conservation).
   - **Node 19 (`Reads and Settings OK`):** Type `n8n-nodes-base.if`. Check `={{ $json.readsOk }}` is true.
   - **Node 20 (`Any Findings to Send`):** Type `n8n-nodes-base.if`. Check `={{ $json.toSend.length }}` > 0.
   - **Node 21 (`Expand New Findings`):** Type `n8n-nodes-base.code`. Flatten new findings array.
   - **Node 22 (`Has New Findings`):** Type `n8n-nodes-base.if`. Check `skipInsert` is false.
   - **Node 23 (`Save New Finding`):** Type `n8n-nodes-base.dataTable`. Resource: Row, Operation: Insert, Table Name: `={{ $json.findingsTable }}`, Error handling: Continue regular output.
   - **Node 24 (`Check Findings Saved`):** Type `n8n-nodes-base.code`. Build Slack notification text.
   - **Node 25 (`Post Findings to Slack`):** Type `n8n-nodes-base.slack`. Resource: Message, Operation: Post, Channel: `={{ $json.slackAlertChannel }}`, Text: `={{ $json.alertText }}`, Error handling: Continue regular output. Requires valid Slack OAuth2 credentials.
   - **Node 26 (`Check Slack Result`):** Type `n8n-nodes-base.code`. Parse Slack response.
   - **Node 27 (`Slack Delivered`):** Type `n8n-nodes-base.if`. Check `={{ $json.delivered }}` is true.
   - **Node 28 (`Mark Finding Sent`):** Type `n8n-nodes-base.dataTable`. Resource: Row, Operation: Update, Match Type: All conditions (`findingKey` = `={{ $json.findingKey }}`), Update fields: `status` = `sent`, `sentAt` = `={{ $now.toISO() }}`, Table Name: `={{ $json.findingsTable }}`, Error handling: Continue regular output.
   - **Node 29 (`Check Marked Sent`):** Type `n8n-nodes-base.code`. Verify update counts.
   - **Node 30 (`Marked Sent OK`):** Type `n8n-nodes-base.if`. Check `markFailed` is false.

6. **Build Response & Error Handling Nodes:**
   - **Node 31 (`Build Check Result`):** Type `n8n-nodes-base.code`. Assemble final audit report payload.
   - **Node 32 (`Route Check Result`):** Type `n8n-nodes-base.switch`. Route based on `entry` and `httpStatus`.
   - **Node 33 (`Reply 200 Check Result`):** Type `n8n-nodes-base.respondToWebhook`. Response code `200`, JSON body `={{ $json.reply }}`.
   - **Node 34 (`Reply 500 Check Failed`):** Type `n8n-nodes-base.respondToWebhook`. Response code `500`, JSON body `={{ $json.reply }}`.
   - **Nodes 35–37 (`Describe Failed Step`, `Alert Slack Failed Step`, `Report Failed Check`):** Type code and Slack nodes to handle system errors, post emergency alerts to `automation-alerts`, and route back to `Build Check Result`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Tested successfully across 20 live scenarios against a test Slack workspace. | Integration testing context |
| Requires an n8n version supporting Data Tables (tested on version 2.35.5 or higher). | Technical platform requirement |
| Public webhook URL requires securing via header authentication in production environments. | Security consideration |