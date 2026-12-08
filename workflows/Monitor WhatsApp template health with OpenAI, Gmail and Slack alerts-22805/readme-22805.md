Monitor WhatsApp template health with OpenAI, Gmail and Slack alerts

https://n8nworkflows.xyz/workflows/monitor-whatsapp-template-health-with-openai--gmail-and-slack-alerts-22805


# Monitor WhatsApp template health with OpenAI, Gmail and Slack alerts

### 1. Workflow Overview

This workflow automates the daily health monitoring of WhatsApp Cloud API phone numbers and message templates using the Meta Graph API. It is designed for businesses relying on WhatsApp Business Accounts (WABA) to prevent communication disruptions by detecting quality degradation, blocked or rejected templates, and messaging limit changes. 

The execution divides into discrete logical blocks:
- **1.1 Input Reception & Configuration Validation:** Triggers either via a daily schedule or manual execution, initializes global configuration variables, and validates that mandatory identifiers are present before execution proceeds.
- **1.2 Phone Number & Template Data Retrieval:** Parses comma-separated phone numbers, invokes a sub-workflow instance for each number to evaluate individual health metrics, and queries paginated message templates from Meta.
- **1.3 Snapshot Compilation & Error Logging:** Consolidates all metrics into a structured health snapshot and optionally logs graph API errors to a designated Google Sheets tab.
- **1.4 State Comparison & AI Review:** Compares current health metrics against the previous run's baseline stored in static data, isolates newly introduced issues, and leverages an OpenAI LangChain agent to analyze and suggest rewrites for newly rejected templates.
- **1.5 Alert Dispatch & State Persistence:** Generates structured HTML emails and optional Slack notifications based on event severity, updates the baseline state, and logs health metrics to Google Sheets.
- **1.6 Sub-Workflow Execution Block:** Handles individual phone number status evaluation and catches downstream graph API failures when invoked recursively.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Input Reception & Configuration Validation
- **Overview:** Initializes the daily health check pipeline via schedule or manual input, establishes configuration defaults, and ensures required credentials/identifiers are configured before making API requests.
- **Nodes Involved:** 
  - `Every Morning at 8`
  - `Run Health Check Now`
  - `Set Health Check Settings`
  - `If Settings Filled In`
  - `Stop Until Settings Filled`
- **Node Details:**
  - **Every Morning at 8**
    - *Type/Role:* `n8n-nodes-base.scheduleTrigger` (Trigger)
    - *Configuration:* Triggers execution every day at hour 8.
    - *Connections:* Output connects to `Set Health Check Settings`.
    - *Edge Cases:* Server timezone differences may alter execution timing.
  - **Run Health Check Now**
    - *Type/Role:* `n8n-nodes-base.manualTrigger` (Trigger)
    - *Configuration:* Manual user invocation.
    - *Connections:* Output connects to `Set Health Check Settings`.
  - **Set Health Check Settings**
    - *Type/Role:* `n8n-nodes-base.set` (Data Transformation)
    - *Configuration:* Sets global parameter assignments (`business_name`, `phone_number_ids`, `waba_id`, `alert_email`, `graph_version`, toggles for AI rewrites, Slack alerts, Google Sheets logging, etc.).
    - *Key Expressions:* Holds configuration strings defaulting to placeholder values like `YOUR_PHONE_NUMBER_ID`.
    - *Connections:* Input from triggers; output connects to `If Settings Filled In`.
    - *Edge Cases:* Failure to replace placeholder values causes subsequent validation stops.
  - **If Settings Filled In**
    - *Type/Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration:* Validates that `phone_number_ids` and `waba_id` do not start with `YOUR_` and that `alert_email` contains an `@` sign.
    - *Connections:* Input from `Set Health Check Settings`. True branch connects to `List Phone Numbers`; false branch connects to `Stop Until Settings Filled`.
  - **Stop Until Settings Filled**
    - *Type/Role:* `n8n-nodes-base.stopAndError` (Error Handling)
    - *Configuration:* Halts execution and throws an explicit error message prompting the user to populate missing settings.
    - *Connections:* Input from `If Settings Filled In` (false branch).

---

#### Block 1.2: Phone Number & Template Data Retrieval
- **Overview:** Extracts individual phone number IDs from configuration, executes parallel sub-workflow checks for each, and fetches all message templates from the Meta Graph API using pagination.
- **Nodes Involved:**
  - `List Phone Numbers`
  - `Check Each Number`
  - `Fetch Message Templates`
  - `Describe Template API Error`
- **Node Details:**
  - **List Phone Numbers**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Splits comma-separated phone number IDs into discrete items.
    - *Key Expressions:* `const s = $('Set Health Check Settings').first().json; ...`
    - *Connections:* Input from `If Settings Filled In`; output connects to `Check Each Number`.
  - **Check Each Number**
    - *Type/Role:* `n8n-nodes-base.executeWorkflow` (Sub-Workflow Execution)
    - *Configuration:* Runs the current workflow iteratively (`mode: "each"`) passing `phone_number_id` and `graph_version` as inputs.
    - *Connections:* Input from `List Phone Numbers`; output connects to `Fetch Message Templates`.
    - *Edge Cases:* Sub-workflow timeout or recursion issues if misconfigured.
  - **Fetch Message Templates**
    - *Type/Role:* `n8n-nodes-base.httpRequest` (API Request)
    - *Configuration:* Queries Meta Graph API endpoint for message templates with pagination support (max 20 pages limit). Uses predefined WhatsApp API credentials.
    - *Key Expressions:* `='https://graph.facebook.com/' + $('Set Health Check Settings').first().json.graph_version + '/' + $('Set Health Check Settings').first().json.waba_id + '/message_templates'`
    - *Connections:* Input from `Check Each Number`. Main output connects to `Build Health Snapshot`; error output connects to `Describe Template API Error`.
    - *Edge Cases:* Rate limiting or invalid access tokens.
  - **Describe Template API Error**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Translates failed HTTP request structures into clean diagnostic error objects with corrective guidance.
    - *Connections:* Input from `Fetch Message Templates` (error output); output connects to `Build Health Snapshot`.

---

#### Block 1.3: Snapshot Compilation & Error Logging
- **Overview:** Aggregates phone number health metrics and message template listings into a single snapshot dataset, tracking API errors and conditionally logging them to Google Sheets.
- **Nodes Involved:**
  - `Build Health Snapshot`
  - `If API Errors Logged`
  - `Split API Errors`
  - `Append Errors to Sheets`
- **Node Details:**
  - **Build Health Snapshot**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Merges individual phone checks and template arrays, detects quality alerts, statuses, and naming discrepancies.
    - *Connections:* Input from `Check Each Number` / `Fetch Message Templates` / `Describe Template API Error`. Output splits to `If API Errors Logged` and `Compare With Last Check`.
  - **If API Errors Logged**
    - *Type/Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration:* Checks if `api_errors.length > 0` and `log_errors_to_sheet` is set to true.
    - *Connections:* Input from `Build Health Snapshot`. True output connects to `Split API Errors`.
  - **Split API Errors**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Flattens aggregated API errors into individual rows ready for spreadsheet insertion.
    - *Connections:* Input from `If API Errors Logged`; output connects to `Append Errors to Sheets`.
  - **Append Errors to Sheets**
    - *Type/Role:* `n8n-nodes-base.googleSheets` (Integration)
    - *Configuration:* Appends rows to the specified Google Sheets errors tab using URL reference.
    - *Connections:* Input from `Split API Errors`.

---

#### Block 1.4: State Comparison & AI Review
- **Overview:** Compares current health snapshot against static historical data to isolate new issues, resolved items, or tier changes, and utilizes an OpenAI agent to suggest content rewrites for newly rejected templates.
- **Nodes Involved:**
  - `Compare With Last Check`
  - `If Anything to Report`
  - `Nothing New to Report`
  - `Add Fix Steps`
  - `If New Rejected Templates`
  - `List Rejected Templates`
  - `Template Rewrite Agent`
  - `OpenAI Chat Model`
  - `Fetch Template from Meta`
  - `Parse Rewrite Suggestion`
  - `Attach Rewrite Suggestions`
- **Node Details:**
  - **Compare With Last Check**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Compares current issue keys against workflow static data (`whatsappHealthV2`) to categorize new issues, resolved issues, and tier modifications.
    - *Connections:* Input from `Build Health Snapshot`; output connects to `If Anything to Report`.
  - **If Anything to Report**
    - *Type/Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration:* Evaluates whether reporting conditions are met (`report` boolean).
    - *Connections:* Input from `Compare With Last Check`. True output connects to `Add Fix Steps`; false output connects to `Nothing New to Report`.
  - **Nothing New to Report**
    - *Type/Role:* `n8n-nodes-base.noOp` (Flow Control)
    - *Configuration:* Pass-through node when no updates require alerting.
    - *Connections:* Input from `If Anything to Report`; output connects to `Remember This Check`.
  - **Add Fix Steps**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Enriches issues with predefined troubleshooting text based on issue categories.
    - *Connections:* Input from `If Anything to Report`; output connects to `If New Rejected Templates`.
  - **If New Rejected Templates**
    - *Type/Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration:* Checks if there are newly rejected templates with valid template IDs and if `ai_rewrite_suggestions` is enabled.
    - *Connections:* Input from `Add Fix Steps`. True output connects to `List Rejected Templates`; false output connects to `Build Alert Message`.
  - **List Rejected Templates**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Filters newly rejected templates for AI analysis.
    - *Connections:* Input from `If New Rejected Templates`; output connects to `Template Rewrite Agent`.
  - **Template Rewrite Agent**
    - *Type/Role:* `@n8n/n8n-nodes-langchain.agent` (AI / LangChain)
    - *Configuration:* Autonomous agent utilizing a system message to read templates via graph tools and propose optimized body texts and valid categories.
    - *Connections:* Inputs from `List Rejected Templates`, `OpenAI Chat Model`, `Fetch Template from Meta`, `Parse Rewrite Suggestion`. Outputs connect to `Attach Rewrite Suggestions`.
  - **OpenAI Chat Model**
    - *Type/Role:* `@n8n/n8n-nodes-langchain.lmChatOpenAi` (AI Model)
    - *Configuration:* Uses `gpt-4o-mini` with temperature set to `0.2`.
    - *Connections:* Connects as language model input to `Template Rewrite Agent`.
  - **Fetch Template from Meta**
    - *Type/Role:* `n8n-nodes-base.httpRequestTool` (AI Tool)
    - *Configuration:* Exposes Meta Graph API template-fetching capabilities as a tool for the LangChain agent.
    - *Connections:* Connects as an AI tool to `Template Rewrite Agent`.
  - **Parse Rewrite Suggestion**
    - *Type/Role:* `@n8n/n8n-nodes-langchain.outputParserStructured` (AI Output Parser)
    - *Configuration:* Enforces strict JSON schema validation containing `suggested_body`, `suggested_category`, and `why`.
    - *Connections:* Connects as an output parser to `Template Rewrite Agent`.
  - **Attach Rewrite Suggestions**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Validates agent output metrics and appends valid suggestions to the corresponding report items.
    - *Connections:* Input from `Template Rewrite Agent`; output connects to `Build Alert Message`.

---

#### Block 1.5: Alert Dispatch & State Persistence
- **Overview:** Compiles final alert messages, routes them by severity, dispatches emails and Slack notifications, updates workflow static baseline data, and logs health data to Google Sheets.
- **Nodes Involved:**
  - `Build Alert Message`
  - `Route by Severity`
  - `If Slack Alerts On`
  - `Post Critical Alert to Slack`
  - `Send Alert Email`
  - `Stop When Alert Email Fails`
  - `Remember This Check`
  - `If Health Log On`
  - `Prepare Health Log Rows`
  - `Append Health Log to Sheets`
- **Node Details:**
  - **Build Alert Message**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Generates formatted HTML email payloads, Slack summary text, and determines global alert severity (`critical`, `warning`, `info`).
    - *Connections:* Inputs from `If New Rejected Templates` / `Attach Rewrite Suggestions`; output connects to `Route by Severity`.
  - **Route by Severity**
    - *Type/Role:* `n8n-nodes-base.switch` (Flow Control)
    - *Configuration:* Routes execution based on severity matching (`critical`, `warning`, `info`).
    - *Connections:* Input from `Build Alert Message`. Outputs connect to `If Slack Alerts On` and `Send Alert Email`.
  - **If Slack Alerts On**
    - *Type/Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration:* Checks if `slack_alerts` is enabled.
    - *Connections:* Input from `Route by Severity`; output connects to `Post Critical Alert to Slack`.
  - **Post Critical Alert to Slack**
    - *Type/Role:* `n8n-nodes-base.slack` (Integration)
    - *Configuration:* Posts alert text to the configured Slack channel.
    - *Connections:* Input from `If Slack Alerts On`.
  - **Send Alert Email**
    - *Type/Role:* `n8n-nodes-base.gmail` (Integration)
    - *Configuration:* Sends HTML-formatted alert emails via Gmail to the designated recipient.
    - *Connections:* Input from `Route by Severity`. Success branch connects to `Remember This Check`; error branch connects to `Stop When Alert Email Fails`.
    - *Edge Cases:* Invalid Gmail credentials or recipient rejection halts baseline saving to prevent missing issue states.
  - **Stop When Alert Email Fails**
    - *Type/Role:* `n8n-nodes-base.stopAndError` (Error Handling)
    - *Configuration:* Aborts execution if email delivery fails, ensuring baseline state preservation.
    - *Connections:* Input from `Send Alert Email` (error output).
  - **Remember This Check**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Persists current check state into workflow static data (`$getWorkflowStaticData('global')`).
    - *Connections:* Inputs from `Send Alert Email` and `Nothing New to Report`; output connects to `If Health Log On`.
  - **If Health Log On**
    - *Type/Role:* `n8n-nodes-base.if` (Flow Control)
    - *Configuration:* Checks if `log_to_sheet` is enabled.
    - *Connections:* Input from `Remember This Check`. True output connects to `Prepare Health Log Rows`.
  - **Prepare Health Log Rows**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Structures individual phone metrics and API errors into log rows.
    - *Connections:* Input from `If Health Log On`; output connects to `Append Health Log to Sheets`.
  - **Append Health Log to Sheets**
    - *Type/Role:* `n8n-nodes-base.googleSheets` (Integration)
    - *Configuration:* Appends health rows to the specified Google Sheets health log tab.
    - *Connections:* Input from `Prepare Health Log Rows`.

---

#### Block 1.6: Sub-Workflow Execution Block
- **Overview:** Serves as the entry point when invoked recursively by the main workflow to evaluate individual phone number statuses via Meta Graph API.
- **Nodes Involved:**
  - `When Called for One Number`
  - `Fetch Phone Number Status`
  - `Shape Number Result`
  - `Describe Phone API Error`
- **Node Details:**
  - **When Called for One Number**
    - *Type/Role:* `n8n-nodes-base.executeWorkflowTrigger` (Trigger)
    - *Configuration:* Accepts workflow inputs (`phone_number_id`, `graph_version`).
    - *Connections:* Output connects to `Fetch Phone Number Status`.
  - **Fetch Phone Number Status**
    - *Type/Role:* `n8n-nodes-base.httpRequest` (API Request)
    - *Configuration:* Queries Meta Graph API for specific phone number fields (`display_phone_number`, `verified_name`, `quality_rating`, `messaging_limit_tier`, `name_status`, `status`, `throughput`). Uses predefined WhatsApp API credentials.
    - *Key Expressions:* `='https://graph.facebook.com/' + $json.graph_version + '/' + $json.phone_number_id`
    - *Connections:* Input from `When Called for One Number`. Main output connects to `Shape Number Result`; error output connects to `Describe Phone API Error`.
  - **Shape Number Result**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Formats successful API responses into standard phone health objects.
    - *Connections:* Input from `Fetch Phone Number Status`.
  - **Describe Phone API Error**
    - *Type/Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* Converts phone query HTTP errors into structured api_error payloads.
    - *Connections:* Input from `Fetch Phone Number Status` (error output).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview | n8n-nodes-base.stickyNote | Documentation note | None | None | ## WhatsApp number and template health check<br><br>### How it works<br>1. Every morning a sub-workflow reads each number's quality rating, status, messaging limit and display name.<br>2. Every message template in the account is read too, across all pages.<br>3. The result is compared with the last check, so only new problems, fixed problems and limit changes are reported.<br>4. For a newly rejected template, an AI agent reads it from the Graph API and suggests a rewrite; nothing in your account changes.<br>5. Alerts go out by Gmail, critical ones optionally to Slack, and failed API calls arrive with the fix.<br><br>### Setup steps<br>- [ ] Add a WhatsApp credential (permanent System User token) to the 3 Graph API nodes.<br>- [ ] Add Gmail and OpenAI credentials.<br>- [ ] Fill in the YOUR_ values in Set Health Check Settings; separate phone number ids with commas.<br>- [ ] Activate. Manual runs do not save the comparison baseline.<br><br>### Customization<br>Watch only some templates, or turn on a daily summary, Slack, an Errors tab or a Health log tab. The WhatsApp FAQ bot with human handoff: https://lexang.gumroad.com/l/ecvlr |
| Section: Start the daily check | n8n-nodes-base.stickyNote | Visual section grouping | None | None | ## Start the daily check<br><br>Runs every morning at 8, or now from the manual trigger. |
| Section: Check settings, read numbers | n8n-nodes-base.stickyNote | Visual section grouping | None | None | ## Check settings, read numbers<br><br>Each number goes through the sub-workflow, then all templates are read once. |
| Section: Sub-workflow checks one number | n8n-nodes-base.stickyNote | Visual section grouping | None | None | ## Sub-workflow checks one number<br><br>Reads quality, status, limit and name, and turns a Graph API error into a fix. |
| Section: Snapshot and log API errors | n8n-nodes-base.stickyNote | Visual section grouping | None | None | ## Snapshot and log API errors<br><br>With log_errors_to_sheet on, each failed Graph API call becomes an Errors row. |
| Section: Compare with the last check | n8n-nodes-base.stickyNote | Visual section grouping | None | None | ## Compare with the last check<br><br>Only new problems, fixed problems and limit changes go on to the alert. |
| Section: AI rewrite for rejected templates | n8n-nodes-base.stickyNote | Visual section grouping | None | None | ## AI rewrite for rejected templates<br><br>Suggestions are kept only if the agent read the template and the result is valid. |
| Section: Alert by severity | n8n-nodes-base.stickyNote | Visual section grouping | None | None | ## Alert by severity<br><br>Critical alerts also go to Slack, and a failed email stops the run. |
| Section: Save baseline and health log | n8n-nodes-base.stickyNote | Visual section grouping | None | None | ## Save baseline and health log<br><br>The baseline is saved only after the email went out. |
| Warning: Edit before activating | n8n-nodes-base.stickyNote | Warning note | None | None | ## Edit before activating<br><br>Replace the YOUR_ values; waba_id is the Business Account ID, not the app ID. |
| Every Morning at 8 | n8n-nodes-base.scheduleTrigger | Daily schedule trigger | None | Set Health Check Settings | Start the daily check |
| Run Health Check Now | n8n-nodes-base.manualTrigger | Manual execution trigger | None | Set Health Check Settings | Start the daily check |
| Set Health Check Settings | n8n-nodes-base.set | Global configuration setup | Every Morning at 8, Run Health Check Now | If Settings Filled In | Check settings, read numbers |
| If Settings Filled In | n8n-nodes-base.if | Configuration validation | Set Health Check Settings | List Phone Numbers, Stop Until Settings Filled | Check settings, read numbers |
| Stop Until Settings Filled | n8n-nodes-base.stopAndError | Execution abort on missing config | If Settings Filled In | None | Check settings, read numbers |
| List Phone Numbers | n8n-nodes-base.code | Phone ID array parser | If Settings Filled In | Check Each Number | Check settings, read numbers |
| Check Each Number | n8n-nodes-base.executeWorkflow | Iterative sub-workflow invoker | List Phone Numbers | Fetch Message Templates | Check settings, read numbers |
| Fetch Message Templates | n8n-nodes-base.httpRequest | Meta Graph API template query | Check Each Number | Build Health Snapshot, Describe Template API Error | Check settings, read numbers |
| Describe Template API Error | n8n-nodes-base.code | API error formatter | Fetch Message Templates | Build Health Snapshot | Snapshot and log API errors |
| Build Health Snapshot | n8n-nodes-base.code | Snapshot compilation | Check Each Number, Fetch Message Templates, Describe Template API Error | If API Errors Logged, Compare With Last Check | Snapshot and log API errors |
| If API Errors Logged | n8n-nodes-base.if | Conditional error logging check | Build Health Snapshot | Split API Errors | Snapshot and log API errors |
| Split API Errors | n8n-nodes-base.code | Row preparation for sheet | If API Errors Logged | Append Errors to Sheets | Snapshot and log API errors |
| Append Errors to Sheets | n8n-nodes-base.googleSheets | Google Sheets error logger | Split API Errors | None | Snapshot and log API errors |
| Compare With Last Check | n8n-nodes-base.code | State delta comparison | Build Health Snapshot | If Anything to Report | Compare with the last check |
| If Anything to Report | n8n-nodes-base.if | Conditional reporting check | Compare With Last Check | Add Fix Steps, Nothing New to Report | Compare with the last check |
| Nothing New to Report | n8n-nodes-base.noOp | Pass-through for empty reports | If Anything to Report | Remember This Check | Compare with the last check |
| Add Fix Steps | n8n-nodes-base.code | Issue remediation enrichment | If Anything to Report | If New Rejected Templates | Compare with the last check |
| If New Rejected Templates | n8n-nodes-base.if | Conditional AI trigger check | Add Fix Steps | List Rejected Templates, Build Alert Message | AI rewrite for rejected templates |
| List Rejected Templates | n8n-nodes-base.code | Rejected template filter | If New Rejected Templates | Template Rewrite Agent | AI rewrite for rejected templates |
| Template Rewrite Agent | @n8n/n8n-nodes-langchain.agent | LangChain AI rewrite agent | List Rejected Templates, OpenAI Chat Model, Fetch Template from Meta, Parse Rewrite Suggestion | Attach Rewrite Suggestions | AI rewrite for rejected templates |
| OpenAI Chat Model | @n8n/n8n-nodes-langchain.lmChatOpenAi | GPT-4o-mini LLM provider | None | Template Rewrite Agent | AI rewrite for rejected templates |
| Fetch Template from Meta | n8n-nodes-base.httpRequestTool | Tool for retrieving template details | None | Template Rewrite Agent | AI rewrite for rejected templates |
| Parse Rewrite Suggestion | @n8n/n8n-nodes-langchain.outputParserStructured | JSON structure validator | None | Template Rewrite Agent | AI rewrite for rejected templates |
| Attach Rewrite Suggestions | n8n-nodes-base.code | Suggestion attachment & validation | Template Rewrite Agent | Build Alert Message | AI rewrite for rejected templates |
| Build Alert Message | n8n-nodes-base.code | HTML email and Slack payload builder | If New Rejected Templates, Attach Rewrite Suggestions | Route by Severity | Alert by severity |
| Route by Severity | n8n-nodes-base.switch | Severity router | Build Alert Message | If Slack Alerts On, Send Alert Email | Alert by severity |
| If Slack Alerts On | n8n-nodes-base.if | Conditional Slack posting check | Route by Severity | Post Critical Alert to Slack | Alert by severity |
| Post Critical Alert to Slack | n8n-nodes-base.slack | Slack alert dispatcher | If Slack Alerts On | None | Alert by severity |
| Send Alert Email | n8n-nodes-base.gmail | Gmail alert dispatcher | Route by Severity | Remember This Check, Stop When Alert Email Fails | Alert by severity |
| Stop When Alert Email Fails | n8n-nodes-base.stopAndError | Abort execution on email failure | Send Alert Email | None | Alert by severity |
| Remember This Check | n8n-nodes-base.code | Static baseline data persistence | Send Alert Email, Nothing New to Report | If Health Log On | Save baseline and health log |
| If Health Log On | n8n-nodes-base.if | Conditional health log check | Remember This Check | Prepare Health Log Rows | Save baseline and health log |
| Prepare Health Log Rows | n8n-nodes-base.code | Health log row builder | If Health Log On | Append Health Log to Sheets | Save baseline and health log |
| Append Health Log to Sheets | n8n-nodes-base.googleSheets | Google Sheets health logger | Prepare Health Log Rows | None | Save baseline and health log |
| When Called for One Number | n8n-nodes-base.executeWorkflowTrigger | Sub-workflow trigger | None | Fetch Phone Number Status | Sub-workflow checks one number |
| Fetch Phone Number Status | n8n-nodes-base.httpRequest | Meta Graph API phone status query | When Called for One Number | Shape Number Result, Describe Phone API Error | Sub-workflow checks one number |
| Shape Number Result | n8n-nodes-base.code | Phone result formatting | Fetch Phone Number Status | None | Sub-workflow checks one number |
| Describe Phone API Error | n8n-nodes-base.code | Phone API error formatting | Fetch Phone Number Status | None | Sub-workflow checks one number |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Triggers:** Add a **Schedule Trigger** node (`Every Morning at 8`) configured for daily execution at 8:00 AM, and a **Manual Trigger** node (`Run Health Check Now`).
2. **Add Settings Node:** Create a **Set** node (`Set Health Check Settings`) and assign the following parameters:
   - `business_name`: "Your business"
   - `phone_number_ids`: "YOUR_PHONE_NUMBER_ID"
   - `waba_id`: "YOUR_WHATSAPP_BUSINESS_ACCOUNT_ID"
   - `alert_email`: "YOUR_ALERT_EMAIL"
   - `graph_version`: "v23.0"
   - `watched_templates`: ""
   - `send_daily_summary`: `false`
   - `ai_rewrite_suggestions`: `true`
   - `slack_alerts`: `false`
   - `slack_channel`: "#whatsapp-alerts"
   - `sheet_url`: "YOUR_GOOGLE_SHEET_URL"
   - `log_errors_to_sheet`: `false`
   - `errors_tab`: "Errors"
   - `log_to_sheet`: `false`
   - `health_log_tab`: "Health log"
3. **Configure Validation:** Add an **If** node (`If Settings Filled In`) to verify that `phone_number_ids` and `waba_id` do not start with `YOUR_` and that `alert_email` contains an `@`. Connect the false branch to a **Stop and Error** node (`Stop Until Settings Filled`).
4. **Parse Phone IDs:** Connect the true branch of the validation `If` node to a **Code** node (`List Phone Numbers`) to split comma-separated phone IDs into individual items.
5. **Set Up Sub-Workflow & Template Retrieval:** 
   - Add an **Execute Workflow** node (`Check Each Number`) configured in "each" mode with workflow ID pointing to the current workflow (`={{ $workflow.id }}`), mapping `phone_number_id` and `graph_version`.
   - Add an **HTTP Request** node (`Fetch Message Templates`) pointing to `https://graph.facebook.com/{{...}}/message_templates` with pagination enabled (max 20 pages). Configure predefined `whatsAppApi` credentials. Connect error output to a **Code** node (`Describe Template API Error`).
6. **Compile Snapshot & Error Logs:**
   - Add a **Code** node (`Build Health Snapshot`) to aggregate numbers and templates.
   - Add an **If** node (`If API Errors Logged`) checking `api_errors.length > 0` and `log_errors_to_sheet === true`. Connect to a **Code** node (`Split API Errors`) and a **Google Sheets** node (`Append Errors to Sheets`).
7. **State Comparison & AI Rewrite Pipeline:**
   - Add a **Code** node (`Compare With Last Check`) comparing current metrics against workflow static data (`whatsappHealthV2`).
   - Add an **If** node (`If Anything to Report`) routing to an **NoOp** node (`Nothing New to Report`) or a **Code** node (`Add Fix Steps`).
   - Add an **If** node (`If New Rejected Templates`) checking for rejected templates and AI toggle enabled.
   - Set up the LangChain AI agent: Create an **Advanced AI Agent** node (`Template Rewrite Agent`), link an **OpenAI Chat Model** node (`gpt-4o-mini`), an **HTTP Request Tool** (`Fetch Template from Meta` pointing to Graph API template endpoint), and a **Structured Output Parser** (`Parse Rewrite Suggestion` with schema for `suggested_body`, `suggested_category`, and `why`).
   - Connect agent output to a **Code** node (`Attach Rewrite Suggestions`).
8. **Alerting & Persistence:**
   - Add a **Code** node (`Build Alert Message`) to generate HTML emails and Slack texts.
   - Add a **Switch** node (`Route by Severity`) routing by `critical`, `warning`, and `info`.
   - Add a **Slack** node (`Post Critical Alert to Slack`) and a **Gmail** node (`Send Alert Email`). Connect Gmail error output to a **Stop and Error** node (`Stop When Alert Email Fails`).
   - Add a **Code** node (`Remember This Check`) to update static global state.
   - Add an **If** node (`If Health Log On`), a **Code** node (`Prepare Health Log Rows`), and a **Google Sheets** node (`Append Health Log to Sheets`).
9. **Sub-Workflow Entry Setup:**
   - Create an **Execute Workflow Trigger** (`When Called for One Number`) receiving inputs `phone_number_id` and `graph_version`.
   - Connect to an **HTTP Request** node (`Fetch Phone Number Status`) querying `https://graph.facebook.com/{{$json.graph_version}}/{{$json.phone_number_id}}` with `whatsAppApi` credentials. Handle success via a **Code** node (`Shape Number Result`) and errors via a **Code** node (`Describe Phone API Error`).

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| WhatsApp FAQ bot with human handoff template | [Gumroad Link](https://lexang.gumroad.com/l/ecvlr) |