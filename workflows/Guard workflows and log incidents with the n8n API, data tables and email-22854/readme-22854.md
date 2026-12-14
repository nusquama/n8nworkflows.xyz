Guard workflows and log incidents with the n8n API, data tables and email

https://n8nworkflows.xyz/workflows/guard-workflows-and-log-incidents-with-the-n8n-api--data-tables-and-email-22854


# Guard workflows and log incidents with the n8n API, data tables and email

### 1. Workflow Overview

This workflow acts as an administrative safety net for an n8n instance by performing two primary tasks: logging and alerting on runtime workflow failures, and taking content-based snapshots/fingerprints of workflows to detect silent corruption or damaging edits.

The logic is grouped into the following functional blocks:
- **1.1 Input Reception & Routing:** Captures events from three distinct triggers (Error Trigger, Schedule Trigger, and a Webhook), configures global settings (email addresses), and inspects the payload to route execution down either the Incident path or the Snapshot/Guard path.
- **1.2 Incident Handling (Dead-Letter Log & Alert):** Extracts crucial failure details from failed workflow executions, saves them into an n8n Data Table (`workflow_incidents`), and dispatches an alert via SMTP email.
- **1.3 Snapshot, Fingerprinting & Comparison:** Fetches all workflows via the n8n API, generates content-based hashes while ignoring positions and timestamps, retrieves previous fingerprints from a Data Table (`workflow_fingerprints`), and compares current states against previous versions to spot structural loss or encoding corruption.
- **1.4 Version Storage & Reporting:** Decides whether to persist safe structural updates as new versions (`workflow_versions`) and update the latest fingerprints, evaluates system health, sends warning/error email notifications, and responds to webhook callers with appropriate HTTP codes (such as `409 Conflict` to halt automated deployments on failure).

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Input Reception & Routing

- **Overview:** Receives events from error triggers, nightly schedules, or webhooks, merges them with global recipient settings, and determines whether the workflow should process an incident or run a fingerprint/guard check.
- **Nodes Involved:** 
  - `When another workflow fails`
  - `Every night at 3`
  - `Before or after an edit`
  - `Settings`
  - `What happened?`
  - `Is an incident?`

- **Node Details:**
  - **When another workflow fails**
    - *Type and Technical Role:* `n8n-nodes-base.errorTrigger`. Catches unhandled errors from any designated workflow.
    - *Configuration Choices:* Standard error trigger configuration with no custom parameters.
    - *Key Expressions/Variables:* Outputs execution metadata, workflow details, and error messages.
    - *Input/Output:* No inputs; outputs to `Settings`.
    - *Edge Cases/Failures:* Will not fire if the parent workflow lacks this instance set as its error handler.
  - **Every night at 3**
    - *Type and Technical Role:* `n8n-nodes-base.scheduleTrigger`. Executes the snapshot and comparison job nightly.
    - *Configuration Choices:* Interval rule set to trigger at hour `3`.
    - *Key Expressions/Variables:* None.
    - *Input/Output:* No inputs; outputs to `Settings`.
  - **Before or after an edit**
    - *Type and Technical Role:* `n8n-nodes-base.webhook`. Exposes an HTTP POST endpoint for external scripts before or after modifying a workflow via the n8n API.
    - *Configuration Choices:* Path set to `workflow-guard`, response mode set via response node, authentication enabled using Header Auth.
    - *Key Expressions/Variables:* Expects JSON body parameters (`action`, `workflowId`).
    - *Input/Output:* No inputs; outputs to `Settings`.
    - *Edge Cases/Failures:* Requires valid Header Auth credentials or calls will be rejected with 401/403.
  - **Settings**
    - *Type and Technical Role:* `n8n-nodes-base.set`. Defines global alert recipient and sender variables.
    - *Configuration Choices:* Creates assignments for `alertTo` and `alertFrom` string fields while retaining other incoming fields.
    - *Key Expressions/Variables:* Empty string defaults for `alertTo` and `alertFrom` (must be configured by the user).
    - *Input/Output:* Inputs from any of the three triggers; outputs to `What happened?`.
  - **What happened?**
    - *Type and Technical Role:* `n8n-nodes-base.code`. JavaScript node that inspects the incoming payload structure to determine the route.
    - *Configuration Choices:* Custom JS checking for `execution`/`workflow`, `body.action`, or defaulting to nightly execution.
    - *Key Expressions/Variables:* Reads `$input.first().json`.
    - *Input/Output:* Input from `Settings`; outputs to `Is an incident?`.
  - **Is an incident?**
    - *Type and Technical Role:* `n8n-nodes-base.if`. Conditional router based on the routing flag.
    - *Configuration Choices:* Compares `{{ $json.route }}` against `incident`.
    - *Key Expressions/Variables:* `={{ $json.route }}`
    - *Input/Output:* Input from `What happened?`; outputs True branch to `Shape the incident` and False branch to `Get all workflows`.

---

#### Block 1.2: Incident Handling

- **Overview:** Transforms raw error payloads into structured incident reports, writes them to a dead-letter log table, and sends an email notification.
- **Nodes Involved:**
  - `Shape the incident`
  - `Store dead letter`
  - `Alert by email`

- **Node Details:**
  - **Shape the incident**
    - *Type and Technical Role:* `n8n-nodes-base.code`. Normalizes error attributes into a compact summary object.
    - *Configuration Choices:* Custom JS functions (`shapeIncident`) mapping workflow IDs, execution IDs, failed nodes, messages, and execution URLs.
    - *Key Expressions/Variables:* Reads settings and error details.
    - *Input/Output:* Input from `Is an incident?` (True); outputs to `Store dead letter`.
  - **Store dead letter**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable`. Inserts failure records into an n8n Data Table.
    - *Configuration Choices:* Resource: row, Operation: insert, Data Table: `workflow_incidents`. Configured with `onError: continueRegularOutput`.
    - *Key Expressions/Variables:* Maps fields (`at`, `url`, `mode`, `message`, `workflow`, `failedNode`, `workflowId`, `description`, `executionId`).
    - *Input/Output:* Input from `Shape the incident`; outputs to `Alert by email`.
    - *Edge Cases/Failures:* Data table insert errors are caught gracefully (`continueRegularOutput`), ensuring the email alert is still sent if the table is unavailable.
  - **Alert by email**
    - *Type and Technical Role:* `n8n-nodes-base.emailSend`. Sends an SMTP email alert containing failure specifics.
    - *Configuration Choices:* Plain text format, dynamic subject line and body construction referencing upstream data.
    - *Key Expressions/Variables:* Uses `{{ $('Shape the incident').first().json.alertTo }}` and inline JavaScript expressions to build the message body.
    - *Input/Output:* Input from `Store dead letter`; no subsequent nodes.
    - *Edge Cases/Failures:* Requires valid SMTP credentials.

---

#### Block 1.3: Snapshot, Fingerprinting & Comparison

- **Overview:** Fetches workflows from the n8n API, generates content-based cryptographic hashes and anomaly metrics, retrieves past fingerprints from storage, and evaluates differences.
- **Nodes Involved:**
  - `Get all workflows`
  - `Fingerprint workflows`
  - `Latest fingerprints`
  - `Compare with last version`

- **Node Details:**
  - **Get all workflows**
    - *Type and Technical Role:* `n8n-nodes-base.n8n`. Interacts with the local n8n instance API to retrieve workflows.
    - *Configuration Choices:* Resource: workflow, Operation: getAll, Return All: true.
    - *Key Expressions/Variables:* None.
    - *Input/Output:* Input from `Is an incident?` (False); outputs to `Fingerprint workflows`.
    - *Edge Cases/Failures:* Requires valid n8n API credentials/key with permissions to read workflows.
  - **Fingerprint workflows**
    - *Type and Technical Role:* `n8n-nodes-base.code`. Computes custom content hashes (cyrb53) and counts non-ASCII characters, replacement characters (U+FFFD), question marks, and node quantities while stripping non-content properties like positions and timestamps.
    - *Configuration Choices:* Custom JS processing arrays of workflows.
    - *Key Expressions/Variables:* Reads `$input.all()` and `What happened?`.
    - *Input/Output:* Input from `Get all workflows`; outputs to `Latest fingerprints`.
  - **Latest fingerprints**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable`. Retrieves existing records from the fingerprint reference table.
    - *Configuration Choices:* Resource: row, Operation: get, Return All: true, Data Table: `workflow_fingerprints`. `executeOnce: true`, `alwaysOutputData: true`.
    - *Key Expressions/Variables:* None.
    - *Input/Output:* Input from `Fingerprint workflows`; outputs to `Compare with last version`.
  - **Compare with last version**
    - *Type and Technical Role:* `n8n-nodes-base.code`. Compares current workflow fingerprints against previously stored state, identifying changes, missing workflows, decoding errors, and unexpected node removals.
    - *Configuration Choices:* Custom JS comparison logic (`compare` and `diff` functions).
    - *Key Expressions/Variables:* Accesses `Fingerprint workflows`, `Latest fingerprints`, and trigger actions.
    - *Input/Output:* Input from `Latest fingerprints`; outputs to `Store a new version?` and `Report`.

---

#### Block 1.4: Version Storage & Reporting

- **Overview:** Persists valid updates and new workflow versions to storage tables, aggregates warning and error metrics, dispatches reporting emails, and replies to webhook callers with appropriate HTTP response statuses.
- **Nodes Involved:**
  - `Store a new version?`
  - `Save version`
  - `Update latest fingerprint`
  - `Report`
  - `Problems found?`
  - `Alert: suspicious change`
  - `Called by a script?`
  - `Answer the script`

- **Node Details:**
  - **Store a new version?**
    - *Type and Technical Role:* `n8n-nodes-base.if`. Evaluates whether a workflow change is safe to store as a new version.
    - *Configuration Choices:* Condition checks if `{{ $json.store }}` evaluates to true.
    - *Key Expressions/Variables:* `={{ $json.store }}`
    - *Input/Output:* Input from `Compare with last version`; outputs True branch to `Save version` and `Update latest fingerprint`.
  - **Save version**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable`. Inserts a new backup record into the workflow versions history table.
    - *Configuration Choices:* Resource: row, Operation: insert, Data Table: `workflow_versions`.
    - *Key Expressions/Variables:* Maps hash, JSON payload, name, node count, savedAt timestamp, non-ASCII count, workflowId, replacement count, and question marks.
    - *Input/Output:* Input from `Store a new version?`; no subsequent nodes.
  - **Update latest fingerprint**
    - *Type and Technical Role:* `n8n-nodes-base.dataTable`. Upserts the latest fingerprint record for tracking subsequent edits.
    - *Configuration Choices:* Resource: row, Operation: upsert, Data Table: `workflow_fingerprints`, matching column `workflowId`.
    - *Key Expressions/Variables:* Maps fingerprint metrics and workflow IDs.
    - *Input/Output:* Input from `Store a new version?`; no subsequent nodes.
  - **Report**
    - *Type and Technical Role:* `n8n-nodes-base.code`. Aggregates analysis results into a structured status report object.
    - *Configuration Choices:* Custom JS building summary strings, determining overall status (`ok`, `warning`, `error`), and assigning HTTP status codes (`200` or `409`).
    - *Key Expressions/Variables:* Reads all items from `Compare with last version` and `Settings`.
    - *Input/Output:* Input from `Compare with last version`; outputs to `Problems found?` and `Called by a script?`.
  - **Problems found?**
    - *Type and Technical Role:* `n8n-nodes-base.if`. Determines if warnings or errors occurred during the check.
    - *Configuration Choices:* Condition checks if `{{ $json.status }}` is not equal to `ok`.
    - *Key Expressions/Variables:* `={{ $json.status }}`
    - *Input/Output:* Input from `Report`; outputs True branch to `Alert: suspicious change`.
  - **Alert: suspicious change**
    - *Type and Technical Role:* `n8n-nodes-base.emailSend`. Emails summary and detail logs of detected anomalies.
    - *Configuration Choices:* Plain text email format.
    - *Key Expressions/Variables:* Uses `{{ $json.summary }}`, `{{ $json.details }}`, `{{ $json.alertTo }}`, `{{ $json.alertFrom }}`.
    - *Input/Output:* Input from `Problems found?`; no subsequent nodes.
  - **Called by a script?**
    - *Type and Technical Role:* `n8n-nodes-base.if`. Checks if the execution was triggered by the API webhook guard route.
    - *Configuration Choices:* Condition checks if `{{ $json.route }}` equals `guard`.
    - *Key Expressions/Variables:* `={{ $json.route }}`
    - *Input/Output:* Input from `Report`; outputs True branch to `Answer the script`.
  - **Answer the script**
    - *Type and Technical Role:* `n8n-nodes-base.respondToWebhook`. Returns JSON status and HTTP code to the calling deployment script.
    - *Configuration Choices:* Respond with JSON, response body containing status, summary, and details, response code mapped to `{{ $json.httpCode }}` (200 or 409).
    - *Key Expressions/Variables:* `={{ $json.httpCode }}`
    - *Input/Output:* Input from `Called by a script?`; no subsequent nodes.
    - *Edge Cases/Failures:* Returning HTTP 409 allows automated CI/CD or deployment scripts to immediately catch corruption and halt execution.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Note: Overview | `stickyNote` | Documentation explaining purpose, workflow setup, and usage. | None | None | ## n8n safety net: error alerts with a dead-letter log, and a snapshot before every edit<br><br>### How it works<br>Two jobs in one workflow. **Incidents**: set this workflow as the error workflow of your other workflows. Each failure is stored in a data table, then emailed with the workflow, the failed node, the message and a link to the execution. If the table is down, the email still leaves. **Snapshots**: every night, and on demand before and after you edit a workflow through the API, each workflow gets a fingerprint (content hash, node count, non-ASCII characters, U+FFFD, question marks). A changed workflow is stored as a new version. If an edit flattened accents into "?", introduced U+FFFD or removed nodes, you get an email, and the script that called the webhook gets HTTP 409.<br><br>### Setup<br>1. Create three data tables: `workflow_incidents`, `workflow_versions`, `workflow_fingerprints` (columns in the note below).<br>2. Credentials: **n8n API** (an API key of this instance), **SMTP**, and **Header Auth** for the webhook.<br>3. Fill **Settings** (recipient, sender), activate, then pick this workflow as "Error workflow" in the settings of each workflow to protect.<br>4. Before an edit by API: POST `{"action":"before","workflowId":"..."}` to the webhook; after it: `{"action":"after", ...}`. Stop if the answer is 409.<br><br>### Customization<br>Store versions in Git or Drive instead of a data table for disaster recovery. Add Slack next to the email. |
| Note: Data tables note | `stickyNote` | Lists expected data table schemas. | None | None | ### Data tables<br>`workflow_incidents`: workflowId, workflow, executionId, failedNode, message, description, mode, url, at.<br>`workflow_versions`: workflowId, name, hash, nodes, nonAscii, replacement, questionMarks, savedAt, json.<br>`workflow_fingerprints`: same columns as versions, without json. Numbers: nodes, nonAscii, replacement, questionMarks. |
| Note: Route | `stickyNote` | Explains trigger routing logic. | None | None | ## Route<br>Three triggers share the settings. An Error Trigger payload goes to the incident branch; the schedule and the webhook go to the snapshot branch. |
| Note: Incident | `stickyNote` | Notes resilient incident logging and emailing behavior. | None | None | ## Incident<br>Stored first (continue on error), then emailed. A broken log never hides an alert. |
| Note: Snapshot and compare | `stickyNote` | Explains content fingerprinting rules. | None | None | ## Snapshot and compare<br>Fingerprints ignore positions, so opening the editor is not a change. A damaged version is never stored as the new reference. |
| Note: Report | `stickyNote` | Explains alerting and webhook response behavior. | None | None | ## Report<br>Email on any error or warning. The webhook caller gets 200, or 409 with the details: stop your deploy there. |
| Note: Webhook note | `stickyNote` | Documents webhook authentication and expected body. | None | None | ### Protect the webhook<br>Header Auth credential required. Body: {"action":"before" or "after","workflowId":"<id>"}. The answer is JSON: status, summary, details. |
| When another workflow fails | `errorTrigger` | Catches unhandled workflow failures. | None | Settings | |
| Every night at 3 | `scheduleTrigger` | Triggers nightly workflow snapshots. | None | Settings | |
| Before or after an edit | `webhook` | Webhook endpoint for pre/post-edit API checks. | None | Settings | |
| Settings | `set` | Defines recipient and sender email parameters. | When another workflow fails, Every night at 3, Before or after an edit | What happened? | |
| What happened? | `code` | Inspects incoming payload to determine the execution route. | Settings | Is an incident? | |
|
 Is an incident? | `if` | Branches execution between incident and snapshot paths. | What happened? | Shape the incident, Get all workflows | |
| Shape the incident | `code` | Normalizes incident error data. | Is an incident? | Store dead letter | |
| Store dead letter | `dataTable` | Inserts incident logs into dead-letter data table. | Shape the incident | Alert by email | |
| Alert by email | `emailSend` | Sends email notification for workflow failures. | Store dead letter | None | |
| Get all workflows | `n8n` | Fetches all workflows from the n8n API. | Is an incident? | Fingerprint workflows | |
| Fingerprint workflows | `code` | Computes content hashes and anomaly metrics for workflows. | Get all workflows | Latest fingerprints | |
| Latest fingerprints | `dataTable` | Retrieves existing workflow fingerprints from storage. | Fingerprint workflows | Compare with last version | |
| Compare with last version | `code` | Compares current fingerprints with previous versions to detect anomalies. | Latest fingerprints | Store a new version?, Report | |
| Store a new version? | `if` | Determines whether to save workflow updates as new versions. | Compare with last version | Save version, Update latest fingerprint | |
| Save version | `dataTable` | Saves new workflow version payload to history table. | Store a new version? | None | |
| Update latest fingerprint | `dataTable` | Upserts latest fingerprint reference. | Store a new version? | None | |
| Report | `code` | Summarizes verification results and assigns HTTP status codes. | Compare with last version | Problems found?, Called by a script? | |
| Problems found? | `if` | Checks if verification discovered errors or warnings. | Report | Alert: suspicious change | |
| Alert: suspicious change | `emailSend` | Sends summary email for detected workflow anomalies. | Problems found? | None | |
| Called by a script? | `if` | Checks if execution was invoked via the webhook guard. | Report | Answer the script | |
| Answer the script | `respondToWebhook` | Returns HTTP 200 or 409 JSON response to webhook callers. | Called by a script? | None | |

---

### 4. Reproducing the Workflow from Scratch

To rebuild this workflow manually in n8n, execute the following steps:

1. **Create Prerequisite Data Tables:**
   - Create three n8n Data Tables named exactly:
     - `workflow_incidents` (Columns: `workflowId`, `workflow`, `executionId`, `failedNode`, `message`, `description`, `mode`, `url`, `at`)
     - `workflow_versions` (Columns: `workflowId`, `name`, `hash`, `nodes`, `nonAscii`, `replacement`, `questionMarks`, `savedAt`, `json`)
     - `workflow_fingerprints` (Columns: `workflowId`, `name`, `hash`, `nodes`, `nonAscii`, `replacement`, `questionMarks`, `savedAt`)

2. **Set up Triggers:**
   - **Error Trigger:** Add an **Error Trigger** node named `When another workflow fails`.
   - **Schedule Trigger:** Add a **Schedule Trigger** node named `Every night at 3`. Set the trigger rule interval hour to `3`.
   - **Webhook:** Add a **Webhook** node named `Before or after an edit`. Set Method to `POST`, Path to `workflow-guard`, Authentication to `Header Auth`, and Response Mode to `Response Node`.

3. **Configure Routing & Settings:**
   - Add a **Set** (Edit Fields) node named `Settings`. Add string assignments for `alertTo` (set your recipient email) and `alertFrom` (set your sender email). Enable "Include Other Fields".
   - Connect all three triggers (`When another workflow fails`, `Every night at 3`, `Before or after an edit`) to `Settings`.
   - Add a **Code** node named `What happened?`. Connect `Settings` to it. Insert JavaScript logic to inspect `$input.first().json` for execution/workflow properties vs body actions and return a route property (`incident`, `guard`, or `nightly`).
   - Add an **If** node named `Is an incident?`. Connect `What happened?` to it. Set condition: `{{ $json.route }}` equals `incident`.

4. **Build the Incident Branch (True Branch of `Is an incident?`):**
   - Add a **Code** node named `Shape the incident`. Insert the JavaScript helper functions (`shapeIncident`, `cyrb53`, `contentOf`, `fingerprintWorkflow`, `diff`, `compare`, `report`) and return the shaped error object along with `alertTo` and `alertFrom`.
   - Add a **Data Table** node named `Store dead letter`. Set Resource to `Row`, Operation to `Insert`, Data Table to `workflow_incidents`. Map all schema columns to the corresponding `$json` fields. In node settings, set "On Error" to `Continue Regular Output`.
   - Add an **Email Send** (Send Email) node named `Alert by email`. Configure SMTP credentials, plain text format, recipient `{{ $('Shape the incident').first().json.alertTo }}` and sender `{{ $('Shape the incident').first().json.alertFrom }}`. Set dynamic expressions for subject and body referencing the upstream incident data. Connect `Store dead letter` to it.

5. **Build the Snapshot & Comparison Branch (False Branch of `Is an incident?`):**
   - Add an **n8n** node named `Get all workflows`. Configure Resource to `Workflow`, Operation to `Get All`, and Return All to `true`. Connect the False output of `Is an incident?` to this node. Requires n8n API credentials.
   - Add a **Code** node named `Fingerprint workflows`. Connect `Get all workflows` to it. Insert the fingerprinting script to process all incoming workflow JSONs into hashed content fingerprints, omitting node coordinates and timestamps.
   - Add a **Data Table** node named `Latest fingerprints`. Set Resource to `Row`, Operation to `Get`, Return All to `true`, Data Table to `workflow_fingerprints`. Enable `Execute Once` and `Always Output Data`. Connect `Fingerprint workflows` to it.
   - Add a **Code** node named `Compare with last version`. Connect `Latest fingerprints` to it. Insert the comparison logic evaluating differences between current fingerprints and previous storage records.

6. **Build Version Storage & Reporting Logic:**
   - Add an **If** node named `Store a new version?`. Connect `Compare with last version` to it. Condition: `{{ $json.store }}` is true.
   - Add a **Data Table** node named `Save version`. Set Resource to `Row`, Operation to `Insert`, Data Table to `workflow_versions`, mapping all version columns including the full workflow `json`. Connect True output of `Store a new version?` to it.
   - Add a **Data Table** node named `Update latest fingerprint`. Set Resource to `Row`, Operation to `Upsert`, Data Table to `workflow_fingerprints`, matching column `workflowId`. Map fingerprint metrics. Connect True output of `Store a new version?` to it.
   - Add a **Code** node named `Report`. Connect `Compare with last version` to it. Aggregate results, determine overall status (`ok`, `warning`, `error`), and assign an HTTP code (`200` or `409`).
   - Add an **If** node named `Problems found?`. Connect `Report` to it. Condition: `{{ $json.status }}` not equal `ok`.
   - Add an **Email Send** node named `Alert: suspicious change`. Configure SMTP credentials to email warnings/errors using `$json.summary` and `$json.details`. Connect True output of `Problems found?` to it.
   - Add an **If** node named `Called by a script?`. Connect `Report` to it. Condition: `{{ $json.route }}` equals `guard`.
   - Add a **Respond to Webhook** node named `Answer the script`. Set Respond With to `JSON`, Response Body to `{{ JSON.stringify({ status: $json.status, summary: $json.summary, details: $json.details }) }}`, and Response Code to `{{ $json.httpCode }}`. Connect True output of `Called by a script?` to it.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| n8n safety net workflow combining dead-letter error logging, automated email alerts, and API-based workflow snapshot fingerprinting to detect damaging edits or data corruption. | Tested on n8n self-hosted instance (Version 2.47.7). |