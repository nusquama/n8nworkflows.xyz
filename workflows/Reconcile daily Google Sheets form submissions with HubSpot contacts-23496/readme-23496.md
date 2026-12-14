Reconcile daily Google Sheets form submissions with HubSpot contacts

https://n8nworkflows.xyz/workflows/reconcile-daily-google-sheets-form-submissions-with-hubspot-contacts-23496


# Reconcile daily Google Sheets form submissions with HubSpot contacts

### 1. Workflow Overview

This automated workflow provides a daily data reconciliation check between Google Sheets form submissions and HubSpot contacts. Its primary purpose is to catch dropped records or silent sync failures where a form submission succeeds in the source sheet but fails to write to the CRM destination. 

The execution logic is divided into the following functional blocks:
- **1.1 Trigger and Configuration**: Initializes the schedule at 08:00 daily and establishes the environment parameters, field mappings, and alert thresholds.
- **1.2 Source Data Retrieval and Filtering**: Pulls yesterday's raw form submissions from Google Sheets and filters them based on date windows and unique identifiers.
- **1.3 Destination Data Retrieval and Normalization**: Fetches recently created or updated contacts from HubSpot and normalizes them into a comparable schema.
- **1.4 Dataset Comparison**: Evaluates source and destination datasets using a stable ID to categorize records into missing, matched, different, or extra.
- **1.5 Aggregation and Notifications**: Compiles a comprehensive status report and dispatches alerts via Email, Slack (optional), and an HTTP heartbeat endpoint (optional).

---

### 2. Block-by-Block Analysis

#### 2.1 Trigger and Configuration
- **Overview:** Initializes the workflow schedule every morning and supplies global configuration variables for field names, lookback windows, and alert routing.
- **Nodes Involved:** 
  - `Every Morning`
  - `Reconciliation Config`

- **Node Details:**
  - **Every Morning**
    - *Type and Technical Role:* Schedule Trigger (`n8n-nodes-base.scheduleTrigger`)
    - *Configuration Choices:* Set to trigger every 1 day at 08:00 AM.
    - *Input/Output:* No inputs; outputs to `Reconciliation Config`.
    - *Edge Cases:* Ensure n8n timezone settings match local operational requirements so that "yesterday" calculates correctly.
  - **Reconciliation Config**
    - *Type and Technical Role:* Set Node (`n8n-nodes-base.set`)
    - *Configuration Choices:* Defines static variables including `sourceIdField` (email), `sourceDateField` (submitted_at), `destIdField` (email), `destDateField` (createdate), `daysBack` (1), sample limits, and notification toggles.
    - *Input/Output:* Input from `Every Morning`; outputs to `Get Form Submissions` and `Get Recent HubSpot Contacts`.
    - *Edge Cases:* Blank email destination fields or unconfigured Slack channels will suppress specific notification branches.

---

#### 2.2 Source Data Retrieval and Filtering
- **Overview:** Fetches form submission rows from Google Sheets and uses custom JavaScript to filter, deduplicate, and isolate records matching the target date window.
- **Nodes Involved:**
  - `Get Form Submissions`
  - `Keep Yesterday's Source Rows`

- **Node Details:**
  - **Get Form Submissions**
    - *Type and Technical Role:* Google Sheets Node (`n8n-nodes-base.googleSheets`)
    - *Configuration Choices:* Reads rows from `Sheet1` of document `REPLACE_SPREADSHEET_ID` using OAuth2 authentication. Configured with error handling (`onError: continueRegularOutput`) and `alwaysOutputData: true`.
    - *Input/Output:* Input from `Reconciliation Config`; outputs to `Keep Yesterday's Source Rows`.
    - *Edge Cases:* Authentication expiration, invalid Spreadsheet ID, or missing header rows will trigger fetch errors handled downstream.
  - **Keep Yesterday's Source Rows**
    - *Type and Technical Role:* Code Node (`n8n-nodes-base.code`)
    - *Configuration Choices:* JavaScript parsing logic to validate timestamps against the configured lookback window (`windowStart` to `windowEnd`), normalize IDs to lowercase, deduplicate records, and output structured row objects or placeholders.
    - *Input/Output:* Input from `Get Form Submissions`; outputs to `Compare Records` (Input A).
    - *Edge Cases:* Unparsable date strings or missing ID fields are caught, counted, and logged in metadata (`__meta`) without crashing the workflow.

---

#### 2.3 Destination Data Retrieval and Normalization
- **Overview:** Queries HubSpot for recently updated or created contacts and normalizes the payload into a uniform schema for comparison.
- **Nodes Involved:**
  - `Get Recent HubSpot Contacts`
  - `Normalize Destination Records`

- **Node Details:**
  - **Get Recent HubSpot Contacts**
    - *Type and Technical Role:* HubSpot Node (`n8n-nodes-base.hubspot`)
    - *Configuration Choices:* Retrieves contacts via private app token (`appToken`), requesting properties including email, firstname, lastname, createdate, and lastmodifieddate. Configured with `alwaysOutputData: true` and `onError: continueRegularOutput`.
    - *Input/Output:* Input from `Reconciliation Config`; outputs to `Normalize Destination Records`.
    - *Edge Cases:* API rate limits, invalid App Tokens, or network timeouts.
  - **Normalize Destination Records**
    - *Type and Technical Role:* Code Node (`n8n-nodes-base.code`)
    - *Configuration Choices:* Parses raw HubSpot output, maps destination properties to standard keys, validates dates against the target window, deduplicates by record ID, and injects metadata.
    - *Input/Output:* Input from `Get Recent HubSpot Contacts`; outputs to `Compare Records` (Input B).
    - *Edge Cases:* Missing IDs or unparsable destination dates are filtered into metadata counters. Emits placeholder items if the dataset is empty.

---

#### 2.4 Dataset Comparison
- **Overview:** Compares source and destination datasets on a stable identifier (`recordId`) and routes the output into distinct categorical branches.
- **Nodes Involved:**
  - `Compare Records`
  - `Tag Missing in Destination`
  - `Tag Matched`
  - `Tag Different`
  - `Tag Extra in Destination`
  - `Collect Comparison Results`

- **Node Details:**
  - **Compare Records**
    - *Type and Technical Role:* Compare Datasets Node (`n8n-nodes-base.compareDatasets`)
    - *Configuration Choices:* Merges by `recordId`, resolves matching to include both inputs, skips metadata fields during comparison, and enables fuzzy comparison.
    - *Input/Output:* Inputs from `Keep Yesterday's Source Rows` (Input A) and `Normalize Destination Records` (Input B); outputs to four tagging nodes.
  - **Tag Missing in Destination**
    - *Type and Technical Role:* Set Node (`n8n-nodes-base.set`)
    - *Configuration Choices:* Assigns `recordStatus` = `missing_in_destination`.
    - *Input/Output:* Input from output branch 1 of `Compare Records`; outputs to `Collect Comparison Results`.
  - **Tag Matched**
    - *Type and Technical Role:* Set Node (`n8n-nodes-base.set`)
    - *Configuration Choices:* Assigns `recordStatus` = `matched`.
    - *Input/Output:* Input from output branch 2 of `Compare Records`; outputs to `Collect Comparison Results`.
  - **Tag Different**
    - *Type and Technical Role:* Set Node (`n8n-nodes-base.set`)
    - *Configuration Choices:* Assigns `recordStatus` = `different` with expression handling for fallback keys.
    - *Input/Output:* Input from output branch 3 of `Compare Records`; outputs to `Collect Comparison Results`.
  - **Tag Extra in Destination**
    - *Type and Technical Role:* Set Node (`n8n-nodes-base.set`)
    - *Configuration Choices:* Assigns `recordStatus` = `extra_in_destination`.
    - *Input/Output:* Input from output branch 4 of `Compare Records`; outputs to `Collect Comparison Results`.
  - **Collect Comparison Results**
    - *Type and Technical Role:* Merge Node (`n8n-nodes-base.merge`)
    - *Configuration Choices:* Append mode with 4 input streams combined into a single unified output stream.
    - *Input/Output:* Inputs from all four Tag nodes; outputs to `Build Daily Summary`.

---

#### 2.5 Aggregation and Notifications
- **Overview:** Compiles reconciliation metrics into a structured summary report and distributes alerts across email, Slack, and monitoring webhooks.
- **Nodes Involved:**
  - `Build Daily Summary`
  - `Send Daily Email`
  - `Slack Enabled?`
  - `Send Slack Summary`
  - `Heartbeat Enabled?`
  - `Send Heartbeat Ping`

- **Node Details:**
  - **Build Daily Summary**
    - *Type and Technical Role:* Code Node (`n8n-nodes-base.code`)
    - *Configuration Choices:* Aggregates bucketed results, calculates record counts and error states, formats multi-line summary text for emails and Slack payloads, and establishes status flags (`ok`, `gap`, `error`).
    - *Input/Output:* Input from `Collect Comparison Results`; outputs to `Send Daily Email`, `Slack Enabled?`, and `Heartbeat Enabled?`.
  - **Send Daily Email**
    - *Type and Technical Role:* Send Email (SMTP) Node (`n8n-nodes-base.emailSend`)
    - *Configuration Choices:* Sends plain text email using configured SMTP credentials, pulling recipient/sender addresses from `Reconciliation Config`.
    - *Input/Output:* Input from `Build Daily Summary`.
    - *Edge Cases:* SMTP authentication failures or invalid email formats.
  - **Slack Enabled?**
    - *Type and Technical Role:* IF Node (`n8n-nodes-base.if`)
    - *Configuration Choices:* Evaluates whether `sendSlack` equals `true`.
    - *Input/Output:* Input from `Build Daily Summary`; outputs to `Send Slack Summary`.
  - **Send Slack Summary**
    - *Type and Technical Role:* Slack Node (`n8n-nodes-base.slack`)
    - *Configuration Choices:* Posts formatted status messages to a specified Slack channel ID using Slack API credentials.
    - *Input/Output:* Input from `Slack Enabled?`.
    - *Edge Cases:* Invalid channel IDs or expired Slack tokens.
  - **Heartbeat Enabled?**
    - *Type and Technical Role:* IF Node (`n8n-nodes-base.if`)
    - *Configuration Choices:* Evaluates whether `heartbeatUrl` is not empty.
    - *Input/Output:* Input from `Build Daily Summary`; outputs to `Send Heartbeat Ping`.
  - **Send Heartbeat Ping**
    - *Type and Technical Role:* HTTP Request Node (`n8n-nodes-base.httpRequest`)
    - *Configuration Choices:* Performs a GET request to the heartbeat URL with query parameters encoding status, date, and record counts. Configured with a 15-second timeout and `neverError: true`.
    - *Input/Output:* Input from `Heartbeat Enabled?`.
    - *Edge Cases:* Unreachable endpoints or timeout errors (mitigated by error suppression settings).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Every Morning | scheduleTrigger | Triggers workflow daily at 08:00 AM | None | Reconciliation Config | |
| Reconciliation Config | set | Defines global variables and configuration parameters | Every Morning | Get Form Submissions, Get Recent HubSpot Contacts | ## Configure the window and field names<br>All values you change live here: ID and date columns, the lookback window, alert addresses, and the optional heartbeat URL. |
| Get Form Submissions | googleSheets | Reads form submission records from Google Sheet | Reconciliation Config | Keep Yesterday's Source Rows | ## Fetch yesterday's source IDs<br>Reads every sheet row, then keeps those whose date column falls on yesterday in the workflow timezone. Swap this node for an HTTP Request if your source is an API.<br><br>Replace `REPLACE_SPREADSHEET_ID` and pick the sheet tab before you run this. Attach Google Sheets, HubSpot, and SMTP credentials first. n8n will not activate a workflow with an empty credential slot. |
| Keep Yesterday's Source Rows | code | Filters, deduplicates, and validates source rows | Get Form Submissions | Compare Records | ## Fetch yesterday's source IDs<br>Reads every sheet row, then keeps those whose date column falls on yesterday in the workflow timezone. Swap this node for an HTTP Request if your source is an API. |
| Get Recent HubSpot Contacts | hubspot | Retrieves recently created or updated contacts | Reconciliation Config | Normalize Destination Records | ## Fetch destination IDs<br>Loads recently created or updated HubSpot contacts, then keeps those dated from the start of yesterday onward so late writes still match.<br><br>Replace `REPLACE_SPREADSHEET_ID` and pick the sheet tab before you run this. Attach Google Sheets, HubSpot, and SMTP credentials first. n8n will not activate a workflow with an empty credential slot. |
| Normalize Destination Records | code | Normalizes and validates HubSpot contact records | Get Recent HubSpot Contacts | Compare Records | ## Fetch destination IDs<br>Loads recently created or updated HubSpot contacts, then keeps those dated from the start of yesterday onward so late writes still match. |
| Compare Records | compareDatasets | Compares source and destination records on ID | Keep Yesterday's Source Rows, Normalize Destination Records | Tag Missing in Destination, Tag Matched, Tag Different, Tag Extra in Destination | ## Compare on a stable ID<br>Input A is the source, input B the destination. Outputs are missing, matched, different, and extra. An empty side still emits a placeholder so the summary always runs. |
| Tag Missing in Destination | set | Tags records missing in the destination | Compare Records | Collect Comparison Results | ## Compare on a stable ID<br>Input A is the source, input B the destination. Outputs are missing, matched, different, and extra. An empty side still emits a placeholder so the summary always runs. |
| Tag Matched | set | Tags successfully matched records | Compare Records | Collect Comparison Results | ## Compare on a stable ID<br>Input A is the source, input B the destination. Outputs are missing, matched, different, and extra. An empty side still emits a placeholder so the summary always runs. |
| Tag Different | set | Tags records with value discrepancies | Compare Records | Collect Comparison Results | ## Compare on a stable ID<br>Input A is the source, input B the destination. Outputs are missing, matched, different, and extra. An empty side still emits a placeholder so the summary always runs. |
| Tag Extra in Destination | set | Tags records existing only in destination | Compare Records | Collect Comparison Results | ## Compare on a stable ID<br>Input A is the source, input B the destination. Outputs are missing, matched, different, and extra. An empty side still emits a placeholder so the summary always runs. |
| Collect Comparison Results | merge | Combines all comparison outcome streams | Tag Missing in Destination, Tag Matched, Tag Different, Tag Extra in Destination | Build Daily Summary | |
| Build Daily Summary | code | Aggregates results and formats notifications | Collect Comparison Results | Send Daily Email, Slack Enabled?, Heartbeat Enabled? | ## Always send a summary<br>Email goes out even when the gap is 0 missing. Slack and the heartbeat request are optional and skipped when disabled or left blank. |
| Send Daily Email | emailSend | Dispatches reconciliation report via SMTP email | Build Daily Summary | None | ## Always send a summary<br>Email goes out even when the gap is 0 missing. Slack and the heartbeat request are optional and skipped when disabled or left blank. |
| Slack Enabled? | if | Checks if Slack notification is enabled | Build Daily Summary | Send Slack Summary | ## Always send a summary<br>Email goes out even when the gap is 0 missing. Slack and the heartbeat request are optional and skipped when disabled or left blank. |
| Send Slack Summary | slack | Sends reconciliation summary to Slack channel | Slack Enabled? | None | ## Always send a summary<br>Email goes out even when the gap is 0 missing. Slack and the heartbeat request are optional and skipped when disabled or left blank. |
| Heartbeat Enabled? | if | Checks if heartbeat URL is configured | Build Daily Summary | Send Heartbeat Ping | ## Always send a summary<br>Email goes out even when the gap is 0 missing. Slack and the heartbeat request are optional and skipped when disabled or left blank. |
| Send Heartbeat Ping | httpRequest | Sends monitoring ping to external heartbeat URL | Heartbeat Enabled? | None | ## Always send a summary<br>Email goes out even when the gap is 0 missing. Slack and the heartbeat request are optional and skipped when disabled or left blank. |

---

### 4. Reproducing the Workflow from Scratch

Follow these sequential steps to rebuild the workflow in n8n manually:

1. **Create the Schedule Trigger Node**:
   - Add a **Schedule Trigger** node named `Every Morning`.
   - Set interval configuration to trigger every `1` day at `08:00`.

2. **Configure Global Variables**:
   - Add a **Set** node named `Reconciliation Config`.
   - Create string assignments for `sourceIdField` (`email`), `sourceDateField` (`submitted_at`), `sourceLabelField` (`email`), `destIdField` (`email`), `destDateField` (`createdate`), `destLabelField` (`email`), `alertEmailTo`, `alertEmailFrom`, `slackChannelId`, and `heartbeatUrl`.
   - Create number assignments for `daysBack` (`1`) and `sampleLimit` (`20`).
   - Create boolean assignments for `destIncludeThroughNow` (`true`) and `sendSlack` (`false`).
   - Connect `Every Morning` to `Reconciliation Config`.

3. **Set Up Source Data Retrieval**:
   - Add a **Google Sheets** node named `Get Form Submissions`.
   - Set resource to `Sheet`, operation to `read`, document ID to `REPLACE_SPREADSHEET_ID`, and sheet name to `Sheet1`. Enable `alwaysOutputData` and `onError: continueRegularOutput`.
   - Configure Google Sheets OAuth2 credentials.
   - Add a **Code** node named `Keep Yesterday's Source Rows`. Paste the JavaScript filtering and normalization logic for source rows.
   - Connect `Reconciliation Config` to `Get Form Submissions`, and `Get Form Submissions` to `Keep Yesterday's Source Rows`.

4. **Set Up Destination Data Retrieval**:
   - Add a **HubSpot** node named `Get Recent HubSpot Contacts`.
   - Set resource to `Contact`, operation to `Get Recently Created Updated`, and enable `returnAll`. Request properties: `email`, `firstname`, `lastname`, `createdate`, `lastmodifieddate`. Enable `alwaysOutputData` and `onError: continueRegularOutput`.
   - Configure HubSpot App Token credentials.
   - Add a **Code** node named `Normalize Destination Records`. Paste the JavaScript parsing and filtering logic for HubSpot data.
   - Connect `Reconciliation Config` to `Get Recent HubSpot Contacts`, and `Get Recent HubSpot Contacts` to `Normalize Destination Records`.

5. **Configure Dataset Comparison**:
   - Add a **Compare Datasets** node named `Compare Records`.
   - Merge by fields: `recordId` (Input A) and `recordId` (Input B). Set resolution to `includeBoth` and enable fuzzy comparison. Skip fields: `occurredAt,source,rowNumber,hubspotId,__placeholder,__meta`.
   - Connect `Keep Yesterday's Source Rows` to Input A and `Normalize Destination Records` to Input B of `Compare Records`.

6. **Create Tagging and Aggregation Branches**:
   - Add four **Set** nodes connected to the respective outputs of `Compare Records`:
     - `Tag Missing in Destination`: assign `recordStatus` = `missing_in_destination`.
     - `Tag Matched`: assign `recordStatus` = `matched`.
     - `Tag Different`: assign `recordStatus` = `different`.
     - `Tag Extra in Destination`: assign `recordStatus` = `extra_in_destination`.
   - Add a **Merge** node named `Collect Comparison Results` in `append` mode with `4` inputs. Connect all four Tag nodes into this merge node.
   - Add a **Code** node named `Build Daily Summary` to aggregate metrics and generate notification payloads. Connect `Collect Comparison Results` to this node.

7. **Configure Notification Outputs**:
   - Add a **Send Email** node named `Send Daily Email`. Configure SMTP credentials, setting `To` and `From` expressions from configuration variables and body/subject from the summary node.
   - Add an **IF** node named `Slack Enabled?` checking `sendSlack === true`.
   - Add a **Slack** node named `Send Slack Summary` connected to the true branch of `Slack Enabled?`. Configure Slack API credentials and channel ID.
   - Add an **IF** node named `Heartbeat Enabled?` checking `heartbeatUrl` is not empty.
   - Add an **HTTP Request** node named `Send Heartbeat Ping` connected to the true branch of `Heartbeat Enabled?`. Set method to `GET`, URL to the heartbeat variable, and attach query parameters for counts and status with timeout options and `neverError: true`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Detailed explanation of the record comparison pattern | [LeadPulseOps Blog](https://leadpulseops.com/blog/n8n-missing-records-compare-counts) |