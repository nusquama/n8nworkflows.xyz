Enrich and route B2B leads with Google Sheets, Apify, Slack and Gmail

https://n8nworkflows.xyz/workflows/enrich-and-route-b2b-leads-with-google-sheets--apify--slack-and-gmail-23647


# Enrich and route B2B leads with Google Sheets, Apify, Slack and Gmail

### 1. Workflow Overview

The **B2B Company to Domain, LinkedIn, Email & WhatsApp Lead Enrichment Pipeline** automates the end-to-end process of pulling raw B2B company inputs, enriching them via an external Apify actor, tiering the leads based on data quality, logging results into Google Sheets, and routing sales notifications via Slack and Gmail.

The workflow logic is divided into four distinct functional blocks:
- **1.1 Input Reception & Deduplication:** Handles scheduled or manual triggers, pulls raw records from Google Sheets, and normalizes/deduplicates inputs into a structured batch.
- **1.2 Enrichment & Separation:** Calls the Apify actor via a pure HTTP request to fetch company domains, social profiles, and contact points, then splits successful results from unresolved/invalid entries.
- **1.3 Quality Scoring & Data Persistence:** Scores enriched leads into tiers (`HOT`, `WARM`, `RESEARCH`), formats notification summaries, logs unresolved leads into an audit tab, and saves successful leads to the primary Google Sheets repository.
- **1.4 Sales Routing & Notifications:** Evaluates lead tiers via a conditional switch node to route high-value leads to priority Slack channels and Gmail, while routing secondary leads to the general pipeline channel.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Input Reception & Deduplication
- **Overview:** Initiates the workflow either on a daily schedule or manually, reads raw data from a Google Sheets document, and prepares a deduplicated payload for batch processing.
- **Nodes Involved:** 
  - `Daily Morning Enrichment`
  - `Manual Enrichment Trigger`
  - `Read Raw Companies from Sheet`
  - `Deduplicate & Batch Company Inputs`

- **Node Details:**
  - **Daily Morning Enrichment**
    - *Type & Role:* `n8n-nodes-base.scheduleTrigger` (v1.2) - Triggers the workflow daily at 08:00 AM.
    - *Configuration:* Interval set to 1 day, trigger hour 8.
    - *Connections:* Output connects to `Read Raw Companies from Sheet`.
    - *Failure Types:* None typical for scheduled triggers.
  - **Manual Enrichment Trigger**
    - *Type & Role:* `n8n-nodes-base.manualTrigger` (v1) - Allows manual execution of the workflow.
    - *Configuration:* Default manual trigger.
    - *Connections:* Output connects to `Read Raw Companies from Sheet`.
    - *Failure Types:* None.
  - **Read Raw Companies from Sheet**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (v4.5) - Reads rows from the "Input" sheet tab.
    - *Configuration:* Operation: Read/Get, Sheet Name: `Input`, Document ID requires user configuration.
    - *Connections:* Input from triggers, output connects to `Deduplicate & Batch Company Inputs`.
    - *Credentials:* Google Sheets OAuth2.
    - *Failure Types:* Authentication expiration, missing spreadsheet ID, or deleted sheet tabs.
  - **Deduplicate & Batch Company Inputs**
    - *Type & Role:* `n8n-nodes-base.code` (v2) - Normalizes, trims, and deduplicates company names, domains, or emails.
    - *Configuration:* JavaScript execution using `$input.all()`. Falls back to default values (`Stripe`, `Linear`, `canva.com`) if the input is empty.
    - *Key Expressions:* Iterates over sheet rows to construct a unique array of inputs with predefined parameters (`enrichContactPages: true`, `minConfidence: 'medium'`, `concurrency: 6`).
    - *Connections:* Input from Google Sheets, output connects to `Enrich Companies via Apify`.
    - *Failure Types:* JavaScript runtime errors if input data structure is malformed.

---

#### Block 1.2: Enrichment & Separation
- **Overview:** Submits the deduplicated batch of company inputs to an external Apify actor via an HTTP request, retrieves enriched company metrics, and splits the dataset into successfully enriched leads versus unresolved records.
- **Nodes Involved:** 
  - `Enrich Companies via Apify`
  - `Split Enriched vs Unresolved`

- **Node Details:**
  - **Enrich Companies via Apify**
    - *Type & Role:* `n8n-nodes-base.httpRequest` (v4.2) - Calls the Apify actor synchronous endpoint (`run-sync-get-dataset-items`).
    - *Configuration:* Method: `POST`, URL: `https://api.apify.com/v2/acts/maitreya_buddha~b2b-company-domain-linkedin-enricher/run-sync-get-dataset-items`, Timeout: 180,000ms. Query parameter `memory` set to `256`. Request body sent as JSON stringified payload.
    - *Credentials:* Generic Credential Type (`httpHeaderAuth`) with header `Authorization: Bearer <token>`.
    - *Connections:* Input from Code node, output connects to `Split Enriched vs Unresolved`.
    - *Failure Types:* API rate limits, invalid bearer token, timeout on large batches, or Apify service unavailability.
  - **Split Enriched vs Unresolved**
    - *Type & Role:* `n8n-nodes-base.if` (v2.2) - Evaluates whether each item was successfully enriched.
    - *Configuration:* Condition checks if `{{ $json.status }}` equals `enriched`.
    - *Connections:* Input from Apify HTTP request. True branch connects to `Score Lead Quality & Format`; False branch connects to `Log Unresolved Leads ($0)`.
    - *Failure Types:* Expression evaluation failures if the Apify response schema changes.

---

#### Block 1.3: Quality Scoring & Data Persistence
- **Overview:** Evaluates data confidence and contact availability to categorize leads into tiers, persists unresolved leads to an audit log, and saves enriched leads to the primary Google Sheets storage.
- **Nodes Involved:** 
  - `Log Unresolved Leads ($0)`
  - `Score Lead Quality & Format`
  - `Save Enriched Leads to Sheet`

- **Node Details:**
  - **Log Unresolved Leads ($0)**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (v4.5) - Appends unresolved or invalid records to an audit log.
    - *Configuration:* Operation: `append`, Sheet Name: `Unresolved`. Mapped fields: `input`, `status`, `inputType`, `enrichedAt`.
    - *Credentials:* Google Sheets OAuth2.
    - *Connections:* Input from the false branch of `Split Enriched vs Unresolved`.
  - **Score Lead Quality & Format**
    - *Type & Role:* `n8n-nodes-base.code` (v2) - Applies business logic to categorize leads into `HOT`, `WARM`, or `RESEARCH` tiers and formats text snippets for messaging platforms.
    - *Configuration:* JavaScript execution evaluating email safety (MX validity, quarantine status), direct contact availability, and confidence flags.
    - *Key Expressions:* Generates `leadTier`, `slackSummary`, `emailSubject`, and `emailBody` properties.
    - *Connections:* Input from the true branch of `Split Enriched vs Unresolved`. Outputs connect to both `Save Enriched Leads to Sheet` and `Route by Lead Tier`.
  - **Save Enriched Leads to Sheet**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (v4.5) - Appends fully enriched and scored lead data to the main tracking sheet.
    - *Configuration:* Operation: `append`, Sheet Name: `Enriched`. Mapped fields include `input`, `leadTier`, `confidence`, `domain`, `websiteUrl`, `pageTitle`, `linkedinUrl`, `primaryEmail`, `primaryWhatsapp`, `primaryPhone`, `xUrl`, `githubUrl`, and `enrichedAt`.
    - *Credentials:* Google Sheets OAuth2.
    - *Connections:* Input from `Score Lead Quality & Format`.

---

#### Block 1.4: Sales Routing & Notifications
- **Overview:** Inspects the lead tier assignment and dispatches prioritized notifications via Slack channels and Gmail.
- **Nodes Involved:** 
  - `Route by Lead Tier`
  - `Alert Sales Slack (Hot Leads)`
  - `Notify Account Exec via Gmail`
  - `Post Pipeline Lead to Slack`

- **Node Details:**
  - **Route by Lead Tier**
    - *Type & Role:* `n8n-nodes-base.switch` (v3.2) - Routes items based on the computed `leadTier` property.
    - *Configuration:* Rules check if `{{ $json.leadTier }}` equals `HOT` (Output 0), `WARM` (Output 1), or `RESEARCH` (Output 2). Fallback output is set to none.
    - *Connections:* Input from `Score Lead Quality & Format`. Output 0 connects to Slack hot leads and Gmail; Outputs 1 and 2 connect to the general pipeline Slack node.
  - **Alert Sales Slack (Hot Leads)**
    - *Type & Role:* `n8n-nodes-base.slack` (v2.2) - Posts high-priority lead alerts to a dedicated sales channel.
    - *Configuration:* Select: `channel`, Channel Name: `sales-hot-leads`, Message text: `={{ $json.slackSummary }}`.
    - *Credentials:* Slack OAuth2.
    - *Connections:* Input from Output 0 of the Switch node.
    - *Failure Types:* Invalid channel name, missing bot scopes, or workspace authorization revocation.
  - **Notify Account Exec via Gmail**
    - *Type & Role:* `n8n-nodes-base.gmail` (v2.1) - Sends email alerts for hot leads to account executives.
    - *Configuration:* Email Type: `text`, Subject: `={{ $json.emailSubject || '' }}`, Message: `={{ $json.emailBody || '' }}`.
    - *Credentials:* Gmail OAuth2.
    - *Connections:* Input from Output 0 of the Switch node.
    - *Failure Types:* Quota limits, invalid recipient configurations, or OAuth revocation.
  - **Post Pipeline Lead to Slack**
    - *Type & Role:* `n8n-nodes-base.slack` (v2.2) - Posts standard pipeline leads to the general review channel.
    - *Configuration:* Select: `channel`, Channel Name: `sales-pipeline`, Message text: `={{ $json.slackSummary }}`.
    - *Credentials:* Slack OAuth2.
    - *Connections:* Input from Outputs 1 and 2 of the Switch node.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Daily Morning Enrichment | scheduleTrigger | Triggers the workflow daily at 08:00 AM | None | Read Raw Companies from Sheet | B2B Lead Enrichment & Tiered Sales Routing Pipeline (3-in-1 Pure HTTP) |
| Manual Enrichment Trigger | manualTrigger | Allows manual execution of the enrichment pipeline | None | Read Raw Companies from Sheet | B2B Lead Enrichment & Tiered Sales Routing Pipeline (3-in-1 Pure HTTP) |
| Read Raw Companies from Sheet | googleSheets | Reads company inputs from the Google Sheets Input tab | Daily Morning Enrichment, Manual Enrichment Trigger | Deduplicate & Batch Company Inputs | 1. Lead List Input (Google Sheets -> Deduplicated Batch) |
| Deduplicate & Batch Company Inputs | code | Normalizes and deduplicates raw sheet inputs into a batch | Read Raw Companies from Sheet | Enrich Companies via Apify | 1. Lead List Input (Google Sheets -> Deduplicated Batch) |
| Enrich Companies via Apify | httpRequest | Calls the Apify actor to enrich company records | Deduplicate & Batch Company Inputs | Split Enriched vs Unresolved | 2. 3-in-1 Enricher & Enriched vs Unresolved Split |
| Split Enriched vs Unresolved | if | Separates successful enrichments from unresolved records | Enrich Companies via Apify | Score Lead Quality & Format, Log Unresolved Leads ($0) | 2. 3-in-1 Enricher & Enriched vs Unresolved Split |
| Log Unresolved Leads ($0) | googleSheets | Appends unresolved records to the audit log sheet tab | Split Enriched vs Unresolved | None | 2. 3-in-1 Enricher & Enriched vs Unresolved Split |
| Score Lead Quality & Format | code | Scores leads into tiers and formats messaging templates | Split Enriched vs Unresolved | Save Enriched Leads to Sheet, Route by Lead Tier | 3. Lead Tiering, Sheet Sync & Sales Routing |
| Save Enriched Leads to Sheet | googleSheets | Appends enriched lead data to the Enriched sheet tab | Score Lead Quality & Format | None | 3. Lead Tiering, Sheet Sync & Sales Routing |
| Route by Lead Tier | switch | Routes leads based on their tier (`HOT`, `WARM`, `RESEARCH`) | Score Lead Quality & Format | Alert Sales Slack (Hot Leads), Notify Account Exec via Gmail, Post Pipeline Lead to Slack | 3. Lead Tiering, Sheet Sync & Sales Routing |
| Alert Sales Slack (Hot Leads) | slack | Posts HOT lead alerts to `#sales-hot-leads` | Route by Lead Tier | None | 3. Lead Tiering, Sheet Sync & Sales Routing |
| Notify Account Exec via Gmail | gmail | Sends email notifications for HOT leads | Route by Lead Tier | None | 3. Lead Tiering, Sheet Sync & Sales Routing |
| Post Pipeline Lead to Slack | slack | Posts WARM and RESEARCH leads to `#sales-pipeline` | Route by Lead Tier | None | 3. Lead Tiering, Sheet Sync & Sales Routing |

---

### 4. Reproducing the Workflow from Scratch

Follow these steps to manually recreate the workflow in n8n:

1. **Create Trigger Nodes:**
   - Add a **Schedule Trigger** (`Daily Morning Enrichment`) and set it to run daily at hour 8.
   - Add a **Manual Trigger** (`Manual Enrichment Trigger`) for on-demand execution.

2. **Add Input Reading Node:**
   - Add a **Google Sheets** node named `Read Raw Companies from Sheet`.
   - Connect both triggers to this node.
   - Set operation to read records from sheet name `Input`. Configure your Google Sheets OAuth2 credentials and provide the target Spreadsheet ID.

3. **Add Batch Processing Code Node:**
   - Add a **Code** node named `Deduplicate & Batch Company Inputs`.
   - Connect `Read Raw Companies from Sheet` to this node.
   - Paste the JavaScript snippet that extracts, cleans, and deduplicates fields (`company`, `domain`, `email`) into a structured array with parameters (`enrichContactPages: true`, `minConfidence: 'medium'`, `concurrency: 6`).

4. **Add Apify HTTP Request Node:**
   - Add an **HTTP Request** node named `Enrich Companies via Apify`.
   - Connect the Code node output to this node.
   - Set Method to `POST`, URL to `https://api.apify.com/v2/acts/maitreya_buddha~b2b-company-domain-linkedin-enricher/run-sync-get-dataset-items`, and timeout to `180000`.
   - Configure a Generic Header Auth credential with name `Authorization` and value `Bearer <your_apify_token>`. Add query parameter `memory` with value `256`.
   - Set body specification to JSON and map the payload using expressions from the previous node.

5. **Add Splitter If Node:**
   - Add an **If** node named `Split Enriched vs Unresolved`.
   - Connect the Apify HTTP node output to it.
   - Set the condition to check if `{{ $json.status }}` equals `enriched`.

6. **Configure Unresolved Branch:**
   - Add a **Google Sheets** node named `Log Unresolved Leads ($0)`.
   - Connect the `false` output of the If node to this node.
   - Set operation to `append`, sheet name to `Unresolved`, and map fields (`input`, `status`, `inputType`, `enrichedAt`). Use the same Google Sheets OAuth credential.

7. **Add Lead Scoring Code Node:**
   - Add a **Code** node named `Score Lead Quality & Format`.
   - Connect the `true` output of the If node to this node.
   - Paste the scoring script that evaluates contact availability, confidence, and safety flags to assign `HOT`, `WARM`, or `RESEARCH` tiers and constructs Slack/email text properties.

8. **Add Persistence and Routing Nodes:**
   - Add a **Google Sheets** node named `Save Enriched Leads to Sheet`.
   - Connect the Score node to it. Set operation to `append`, sheet name to `Enriched`, and map all enriched data fields.
   - Add a **Switch** node named `Route by Lead Tier`. Connect the Score node to it. Configure three rules matching `HOT`, `WARM`, and `RESEARCH` values of `{{ $json.leadTier }}`.

9. **Configure Notification Nodes:**
   - Add a **Slack** node named `Alert Sales Slack (Hot Leads)`. Connect it to Output 0 (`HOT`) of the Switch node. Set action to post message to channel `sales-hot-leads` using `={{ $json.slackSummary }}`. Configure Slack OAuth2 credentials.
   - Add a **Gmail** node named `Notify Account Exec via Gmail`. Connect it to Output 0 (`HOT`) of the Switch node. Set subject and body expressions (`={{ $json.emailSubject }}` and `={{ $json.emailBody }}`). Configure Gmail OAuth2 credentials.
   - Add a **Slack** node named `Post Pipeline Lead to Slack`. Connect it to Outputs 1 (`WARM`) and 2 (`RESEARCH`) of the Switch node. Set action to post message to channel `sales-pipeline` using `={{ $json.slackSummary }}`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Apify Actor Documentation & Free Tier ($5/mo free credit, pure HTTP, zero proxies) | https://apify.com/maitreya_buddha/b2b-company-domain-linkedin-enricher |
| Zero-Login Live Checker (Preview output before creating an API token) | https://wonderpick.github.io/apify-b2b-ecom-automation-kit/tools/b2b-company-enricher.html |
| Open-Source Automation Kit & Sample CSVs (MIT) | https://github.com/wonderpick/apify-b2b-ecom-automation-kit |