Send weekly Xero and QuickBooks churn review alerts to Slack

https://n8nworkflows.xyz/workflows/send-weekly-xero-and-quickbooks-churn-review-alerts-to-slack-23368


# Send weekly Xero and QuickBooks churn review alerts to Slack

### 1. Workflow Overview

This workflow is an automated cross-ecosystem intelligence engine designed for B2B SaaS growth teams, ERP partners, and RevOps engineers. Its primary purpose is to scrape, filter, analyze, and route negative (1–3 star) churn reviews across four major accounting and ERP marketplaces—**Xero**, **QuickBooks**, **Zoho Marketplace**, and **Oracle NetSuite SuiteApp**—turning public customer complaints into actionable sales and outreach signals.

The logic is divided into the following functional blocks:
- **1.1 Schedule & Configuration:** Triggers the pipeline weekly and establishes global control parameters such as item limits, review thresholds, and regional filters.
- **1.2 Parallel Marketplace Ingestion:** Executes concurrent HTTP requests to Apify actors to pull raw review datasets from the four target ecosystems.
- **1.3 Normalization & Actionability Filtering:** Merges the disparate data feeds into a unified schema, filters out empty reviews, and eliminates previously processed items to prevent duplicate alerts.
- **1.4 AI Triage & Enrichment:** Leverages an OpenAI language model paired with a structured output parser to categorize churn urgency, identify root pain points, score switching intent, and draft consultative outreach angles.
- **1.5 Priority Routing & CRM Logging:** Evaluates the AI-generated urgency tier to dispatch immediate real-time alerts and CRM logs for high-intent signals while batching lower-priority signals into a weekly digest.

---

### 2. Block-by-Block Analysis

#### 2.1 Schedule & Configuration
This block initiates the weekly automated sequence and defines runtime variables.

- **Every Monday at 08:00**
  - **Type & Technical Role:** `ScheduleTrigger` (Version 1.2). Fires the workflow automatically every Monday at 8:00 AM.
  - **Configuration Choices:** Configured with a weekly interval rule (`weeksInterval: 1`, `triggerAtDay: 1`, `triggerAtHour: 8`).
  - **Key Expressions / Variables:** None.
  - **Input / Output:** Input: None (Trigger). Output: Single execution tick passed to configuration.
  - **Version Requirements:** Version 1.2 or higher.
  - **Edge Cases & Failure Types:** Missed runs due to n8n instance downtime (mitigated by n8n execution recovery settings).

- **Set Target Filters & Thresholds**
  - **Type & Technical Role:** `Set` (Version 3.4). Establishes numerical and string parameters used by downstream scraping nodes.
  - **Configuration Choices:** Assigns static variables for pagination and targeting.
  - **Key Expressions / Variables:** 
    - `maxItemsPerStore`: `20`
    - `maxReviewsPerApp`: `6`
    - `xeroRegion`: `"us"`
    - `quickbooksLocale`: `"en-us"`
    - `netsuiteKeyword`: `"edi"`
  - **Input / Output:** Input: Schedule Trigger. Output: Data object containing configuration variables.
  - **Version Requirements:** Version 3.4.
  - **Edge Cases & Failure Types:** Incorrect data types passed downstream if manually altered.

#### 2.2 Parallel Marketplace Ingestion
This block queries four distinct marketplace scrapers concurrently using Apify actors.

- **Fetch Xero App Store Churn**
  - **Type & Technical Role:** `HttpRequest` (Version 4.2). Calls the Apify API synchronously to extract Xero churn reviews.
  - **Configuration Choices:** POST method to Apify endpoint with a 120,000ms timeout. Uses Generic Header Authentication.
  - **Key Expressions / Variables:** JSON body pulls configuration dynamically: `region: "{{ $json.xeroRegion }}"`, `maxReviewsPerApp: {{ $json.maxReviewsPerApp }}`, `maxItems: {{ $json.maxItemsPerStore }}`.
  - **Input / Output:** Input: Configuration parameters. Output: JSON array of raw Xero reviews.
  - **Credentials:** Requires an Apify API Bearer Header credential (`YOUR_APIFY_HEADER_CREDENTIAL_ID`).
  - **Edge Cases & Failure Types:** API rate limits, Apify actor timeouts, or invalid bearer tokens resulting in 401/403 errors.

- **Fetch QuickBooks App Store Churn**
  - **Type & Technical Role:** `HttpRequest` (Version 4.2). Calls the Apify API synchronously to extract QuickBooks churn reviews.
  - **Configuration Choices:** POST method to QuickBooks Apify actor with a 120,000ms timeout and Header Authentication.
  - **Key Expressions / Variables:** `locale: "{{ $json.quickbooksLocale }}"`, `maxReviewsPerApp: {{ $json.maxReviewsPerApp }}`.
  - **Input / Output:** Input: Configuration parameters. Output: JSON array of raw QuickBooks reviews.
  - **Credentials:** Apify API Bearer Header (`YOUR_APIFY_HEADER_CREDENTIAL_ID`).
  - **Edge Cases & Failure Types:** Network latency, actor failure, or schema changes from the source marketplace.

- **Fetch Zoho Marketplace Churn**
  - **Type & Technical Role:** `HttpRequest` (Version 4.2). Calls the Apify API synchronously for Zoho Marketplace churn reviews.
  - **Configuration Choices:** POST method targeting Zoho books and CRM products with a 120,000ms timeout.
  - **Key Expressions / Variables:** `products: ["books", "crm"]`, `maxItems: {{ $json.maxItemsPerStore }}`.
  - **Input / Output:** Input: Configuration parameters. Output: JSON array of raw Zoho reviews.
  - **Credentials:** Apify API Bearer Header (`YOUR_APIFY_HEADER_CREDENTIAL_ID`).
  - **Edge Cases & Failure Types:** Authentication failures or empty actor response payloads.

- **Fetch NetSuite SuiteApp ERP Churn**
  - **Type & Technical Role:** `HttpRequest` (Version 4.2). Calls the Apify API synchronously for NetSuite SuiteApp directory reviews.
  - **Configuration Choices:** POST method targeting NetSuite keyword search with a 120,000ms timeout.
  - **Key Expressions / Variables:** `searchQuery: "{{ $json.netsuiteKeyword }}"`.
  - **Input / Output:** Input: Configuration parameters. Output: JSON array of raw NetSuite reviews.
  - **Credentials:** Apify API Bearer Header (`YOUR_APIFY_HEADER_CREDENTIAL_ID`).
  - **Edge Cases & Failure Types:** Unhandled search queries yielding no datasets.

#### 2.3 Normalization & Actionability Filtering
Consolidates raw data, cleans inconsistent schemas, drops empty entries, and filters out previously processed reviews.

- **Merge All 4 Ecosystems**
  - **Type & Technical Role:** `Merge` (Version 3). Combines items from all four HTTP request nodes using an append mode across 4 inputs.
  - **Configuration Choices:** Append mode, 4 inputs.
  - **Input / Output:** Inputs: Outputs from Xero, QuickBooks, Zoho, and NetSuite HTTP requests. Output: Combined list of raw review items.
  - **Edge Cases & Failure Types:** Mismatched index alignments if inputs fail asynchronously.

- **Normalize Unified Churn Schema**
  - **Type & Technical Role:** `Code` (Version 2). Executes JavaScript to standardize disparate JSON schemas into a unified RevOps structure.
  - **Configuration Choices:** JavaScript map operation mapping fields such as `ecosystem`, `segment`, `appName`, `rating`, `reviewText`, and generating a unique `dedupeKey`.
  - **Key Expressions / Variables:** Uses JavaScript runtime to parse marketplace URLs and detect ecosystem types.
  - **Input / Output:** Input: Merged raw review items. Output: Standardized review objects with a `dedupeKey`.
  - **Edge Cases & Failure Types:** JavaScript runtime exceptions due to unexpected null/undefined properties in source payloads.

- **Keep Actionable 1-3 Star Reviews**
  - **Type & Technical Role:** `Filter` (Version 2). Retains only reviews with ratings of 3 stars or lower that contain non-empty review text.
  - **Configuration Choices:** `AND` combinator checking rating $\le 3$ and review text not empty.
  - **Input / Output:** Input: Normalized reviews. Output: Filtered actionable review list.
  - **Edge Cases & Failure Types:** Over-filtering if rating fields parse as strings instead of numbers.

- **Deduplicate Seen Reviews**
  - **Type & Technical Role:** `RemoveDuplicates` (Version 1.1). Prevents duplicate alerts across weekly executions.
  - **Configuration Choices:** Operates on items seen in previous executions using `dedupeValue` set to `={{ $json.dedupeKey }}`.
  - **Input / Output:** Input: Filtered reviews. Output: Unique unseen reviews for the current execution.
  - **Edge Cases & Failure Types:** Execution history clearing in n8n can cause historical reviews to re-trigger.

#### 2.4 AI Triage & Enrichment
Analyzes review content using an LLM and structures the output for downstream routing.

- **AI Churn Urgency & Outreach Classifier**
  - **Type & Technical Role:** `@n8n/n8n-nodes-langchain.chainLlm` (Version 1.4). Core LangChain node running a prompt-based classification chain.
  - **Configuration Choices:** Defines classification rules (`CRITICAL`, `HIGH`, `LOW`) and mandates concise outreach angles. Connected to an OpenAI chat model and output parser.
  - **Key Expressions / Variables:** Injects review properties (`ecosystem`, `appName`, `rating`, `reviewText`, etc.) into the prompt template.
  - **Input / Output:** Input: Unique unseen reviews. Output: AI analysis wrapped in a structured JSON schema.
  - **Edge Cases & Failure Types:** LLM timeouts, API quota exhaustion, or malformed JSON responses from the model.

- **OpenAI Chat Model**
  - **Type & Technical Role:** `@n8n/n8n-nodes-langchain.lmChatOpenAi` (Version 1.2). Provides the underlying language model for the LLM chain.
  - **Configuration Choices:** Model: `gpt-4o-mini`, Temperature: `0.1`.
  - **Credentials:** OpenAI API Account credential (`YOUR_OPENAI_CREDENTIAL_ID`).
  - **Edge Cases & Failure Types:** Invalid API key or insufficient account balance.

- **Structured Triage Output Parser**
  - **Type & Technical Role:** `@n8n/n8n-nodes-langchain.outputParserStructured` (Version 1.2). Enforces a strict JSON schema on the LLM output.
  - **Configuration Choices:** Schema enforces fields: `urgencyTier` (string), `painCategory` (string), `switchingIntentScore` (number), `summaryOneLine` (string), and `outreachAngle` (string).
  - **Input / Output:** Output linked to the AI Churn Urgency & Outreach Classifier.

- **Build Enriched RevOps Lead**
  - **Type & Technical Role:** `Set` (Version 3.4). Merges original review data with AI-generated triage fields into a final enriched payload.
  - **Configuration Choices:** Field mapping pulling values from both the source deduplication node and the LLM output (`$json.output`).
  - **Input / Output:** Input: Structured AI output. Output: Fully enriched lead object.

#### 2.5 Priority Routing & CRM Logging
Evaluates urgency tiers to trigger immediate alerts or queue digests.

- **Is Critical or High Intent?**
  - **Type & Technical Role:** `If` (Version 2). Routes leads based on their urgency classification.
  - **Configuration Choices:** Evaluates if `urgencyTier` equals `CRITICAL` or `HIGH` using an `OR` combinator.
  - **Input / Output:** Input: Enriched lead. Output: True branch (Critical/High) or False branch (Low/Medium).

- **Send High-Intent Slack Alert**
  - **Type & Technical Role:** `Slack` (Version 2.2). Posts an immediate formatted alert to a dedicated Slack channel.
  - **Configuration Choices:** Message text formats the urgency, ecosystem, app name, pain category, reviewer, suggested angle, and listing URL. Targets channel ID `YOUR_SLACK_CHANNEL_ID`.
  - **Credentials:** Slack Workspace Token credential (`YOUR_SLACK_CREDENTIAL_ID`).
  - **Edge Cases & Failure Types:** Invalid channel IDs or missing bot scopes (e.g., `chat:write`).

- **Append Qualified Lead to Google Sheets**
  - **Type & Technical Role:** `GoogleSheets` (Version 4.5). Logs qualified leads into a CRM spreadsheet.
  - **Configuration Choices:** Operation: `append`, Document ID: `YOUR_GOOGLE_SHEET_ID`, Sheet Name: `Churn_Leads`, Mapping Mode: Auto-map input data.
  - **Credentials:** Google Sheets OAuth2 API (`YOUR_GOOGLE_SHEETS_CREDENTIAL_ID`).
  - **Edge Cases & Failure Types:** Sheet or tab name mismatches, permission revoked on Google account.

- **Batch Lower-Priority Signals**
  - **Type & Technical Role:** `Aggregate` (Version 1). Collects all low/medium urgency items into a single array.
  - **Configuration Choices:** Aggregate all item data into destination field `digestItems`.
  - **Input / Output:** Input: Low-urgency reviews. Output: Single batched array item.

- **Post Weekly Churn Digest to Slack**
  - **Type & Technical Role:** `Slack` (Version 2.2). Posts a summary digest of lower-priority signals to a digest channel.
  - **Configuration Choices:** Uses `{{ $json.digestItems.length }}` to report total captured items. Targets channel ID `YOUR_SLACK_DIGEST_CHANNEL_ID`.
  - **Credentials:** Slack Workspace Token (`YOUR_SLACK_CREDENTIAL_ID`).
  - **Edge Cases & Failure Types:** Empty digest arrays if execution volume is zero (unless handled by execution flow).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Overview & Architecture | `n8n-nodes-base.stickyNote` | Documents cross-ecosystem accounting & ERP churn intelligence architecture. | None | None | Cross-Ecosystem Accounting & ERP Churn Intelligence... |
| Step 1 - Ingestion Setup | `n8n-nodes-base.stickyNote` | Documents parallel 4-marketplace ingestion setup requirements. | None | None | 1. Parallel 4-Marketplace Ingestion... |
| Step 2 - Deduplication & AI | `n8n-nodes-base.stickyNote` | Documents cross-run deduplication and AI triage instructions. | None | None | 2. Cross-Run Deduplication & AI Triage... |
| Step 3 - Slack & CRM Setup | `n8n-nodes-base.stickyNote` | Documents priority routing and CRM configuration instructions. | None | None | 3. Priority Routing & CRM Logging... |
| Every Monday at 08:00 | `n8n-nodes-base.scheduleTrigger` | Triggers the workflow every Monday at 8:00 AM. | None | Set Target Filters & Thresholds | |
| Set Target Filters & Thresholds | `n8n-nodes-base.set` | Sets global configuration variables and thresholds. | Every Monday at 08:00 | Fetch Xero, QuickBooks, Zoho, NetSuite HTTP Nodes | |
| Fetch Xero App Store Churn | `n8n-nodes-base.httpRequest` | Fetches Xero churn reviews via Apify. | Set Target Filters & Thresholds | Merge All 4 Ecosystems | |
| Fetch QuickBooks App Store Churn | `n8n-nodes-base.httpRequest` | Fetches QuickBooks churn reviews via Apify. | Set Target Filters & Thresholds | Merge All 4 Ecosystems | |
| Fetch Zoho Marketplace Churn | `n8n-nodes-base.httpRequest` | Fetches Zoho churn reviews via Apify. | Set Target Filters & Thresholds | Merge All 4 Ecosystems | |
| Fetch NetSuite SuiteApp ERP Churn | `n8n-nodes-base.httpRequest` | Fetches NetSuite churn reviews via Apify. | Set Target Filters & Thresholds | Merge All 4 Ecosystems | |
| Merge All 4 Ecosystems | `n8n-nodes-base.merge` | Merges review data streams from all four ecosystems. | All 4 HTTP Request Nodes | Normalize Unified Churn Schema | |
| Normalize Unified Churn Schema | `n8n-nodes-base.code` | Standardizes review objects into a unified schema with dedupe keys. | Merge All 4 Ecosystems | Keep Actionable 1-3 Star Reviews | |
| Keep Actionable 1-3 Star Reviews | `n8n-nodes-base.filter` | Filters for 1-3 star reviews with non-empty text. | Normalize Unified Churn Schema | Deduplicate Seen Reviews | |
| Deduplicate Seen Reviews | `n8n-nodes-base.removeDuplicates` | Filters out reviews processed in previous executions. | Keep Actionable 1-3 Star Reviews | AI Churn Urgency & Outreach Classifier | 2. Cross-Run Deduplication & AI Triage... |
| AI Churn Urgency & Outreach Classifier | `@n8n/n8n-nodes-langchain.chainLlm` | Classifies review urgency and drafts outreach using OpenAI. | Deduplicate Seen Reviews, OpenAI Chat Model, Structured Triage Output Parser | Build Enriched RevOps Lead | |
| OpenAI Chat Model | `@n8n/n8n-nodes-langchain.lmChatOpenAi` | Provides the LLM backend (GPT-4o-mini) for classification. | None | AI Churn Urgency & Outreach Classifier | 2. Cross-Run Deduplication & AI Triage... |
| Structured Triage Output Parser | `@n8n/n8n-nodes-langchain.outputParserStructured` | Enforces a strict JSON schema on the LLM output. | None | AI Churn Urgency & Outreach Classifier | |
| Build Enriched RevOps Lead | `n8n-nodes-base.set` | Combines raw review metadata with AI analysis fields. | AI Churn Urgency & Outreach Classifier | Is Critical or High Intent? | |
| Is Critical or High Intent? | `n8n-nodes-base.if` | Routes leads based on criticality and switching intent. | Build Enriched RevOps Lead | Send High-Intent Slack Alert, Append Qualified Lead to Google Sheets, Batch Lower-Priority Signals | |
| Send High-Intent Slack Alert | `n8n-nodes-base.slack` | Posts high-intent alerts to a Slack channel. | Is Critical or High Intent? | None | 3. Priority Routing & CRM Logging... |
| Append Qualified Lead to Google Sheets | `n8n-nodes-base.googleSheets` | Logs qualified leads into a Google Sheets CRM. | Is Critical or High Intent? | None | 3. Priority Routing & CRM Logging... |
| Batch Lower-Priority Signals | `n8n-nodes-base.aggregate` | Aggregates low/medium urgency reviews into a single list. | Is Critical or High Intent? | Post Weekly Churn Digest to Slack | |
| Post Weekly Churn Digest to Slack | `n8n-nodes-base.slack` | Posts the weekly summary digest to a Slack digest channel. | Batch Lower-Priority Signals | None | 3. Priority Routing & CRM Logging... |

---

### 4. Reproducing the Workflow from Scratch

1. **Create the Trigger Node:** Add a **Schedule Trigger** node. Set the interval to weekly, triggered on Mondays at 08:00 AM.
2. **Add Configuration:** Create a **Set** node. Configure assignments for numerical parameters (`maxItemsPerStore` = 20, `maxReviewsPerApp` = 6) and string parameters (`xeroRegion` = "us", `quickbooksLocale` = "en-us", `netsuiteKeyword` = "edi"). Connect the Schedule Trigger to this node.
3. **Configure Ingestion HTTP Requests:**
   - Create four **HTTP Request** nodes connected to the Set node:
     - **Fetch Xero App Store Churn:** POST to `https://api.apify.com/v2/acts/signalgridhq~xero-app-marketplace-scraper/run-sync-get-dataset-items?format=json&clean=true`. Configure Header Auth (`Authorization: Bearer YOUR_APIFY_API_TOKEN`). Set JSON body referencing `{{ $json.xeroRegion }}` and item limits.
     - **Fetch QuickBooks App Store Churn:** POST to `https://api.apify.com/v2/acts/signalgridhq~quickbooks-app-marketplace-scraper/run-sync-get-dataset-items?format=json&clean=true`. Configure Header Auth and JSON body referencing `{{ $json.quickbooksLocale }}`.
     - **Fetch Zoho Marketplace Churn:** POST to `https://api.apify.com/v2/acts/signalgridhq~zoho-marketplace-scraper/run-sync-get-dataset-items?format=json&clean=true`. Configure Header Auth and JSON body with products array `["books", "crm"]`.
     - **Fetch NetSuite SuiteApp ERP Churn:** POST to `https://api.apify.com/v2/acts/signalgridhq~netsuite-suiteapp-directory-scraper/run-sync-get-dataset-items?format=json&clean=true`. Configure Header Auth and JSON body referencing `{{ $json.netsuiteKeyword }}`.
4. **Merge Streams:** Add a **Merge** node set to `append` mode with 4 inputs. Connect all four HTTP Request nodes into inputs 0 through 3.
5. **Normalize Schema:** Add a **Code** node. Insert JavaScript logic to standardize fields (`ecosystem`, `segment`, `appName`, `rating`, `reviewText`, `dedupeKey`). Connect the Merge node output here.
6. **Filter Reviews:** Add a **Filter** node to check that `rating` $\le 3$ and `reviewText` is not empty. Connect the Code node output.
7. **Deduplicate:** Add a **Remove Duplicates** node. Set operation to remove items seen in previous executions using `dedupeValue` = `={{ $json.dedupeKey }}`. Connect the Filter node output.
8. **Setup AI Triage Chain:**
   - Add an **AI Churn Urgency & Outreach Classifier** (Advanced AI Chain node).
   - Add an **OpenAI Chat Model** sub-node, set model to `gpt-4o-mini`, temperature to `0.1`, and configure your OpenAI API credential. Connect it to the AI node.
   - Add a **Structured Triage Output Parser** sub-node. Configure its JSON schema example with keys `urgencyTier`, `painCategory`, `switchingIntentScore`, `summaryOneLine`, and `outreachAngle`. Connect it to the AI node.
   - Connect the Deduplicate node output to the AI Churn Urgency & Outreach Classifier input.
9. **Enrich Lead Data:** Add a **Set** node to map AI output fields (`urgencyTier`, `painCategory`, `switchingIntentScore`, `summaryOneLine`, `outreachAngle`) alongside original review metadata. Connect the AI node output.
10. **Add Routing Logic:** Add an **If** node. Configure conditions to check if `urgencyTier` equals `CRITICAL` or `HIGH`. Connect the enriched Set node output.
11. **Configure High-Intent Handlers (True Branch):**
    - Add a **Slack** node (`Send High-Intent Slack Alert`). Connect your Slack credential and set the destination channel ID (`YOUR_SLACK_CHANNEL_ID`).
    - Add a **Google Sheets** node (`Append Qualified Lead to Google Sheets`). Configure operation to `append`, document ID (`YOUR_GOOGLE_SHEET_ID`), and sheet name `Churn_Leads`. Connect your Google Sheets OAuth2 credential.
12. **Configure Low-Intent Handlers (False Branch):**
    - Add an **Aggregate** node (`Batch Lower-Priority Signals`) set to aggregate all item data into `digestItems`.
    - Add a **Slack** node (`Post Weekly Churn Digest to Slack`). Connect your Slack credential, set destination channel ID (`YOUR_SLACK_DIGEST_CHANNEL_ID`), and reference `{{ $json.digestItems.length }}` in the message text.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Cross-Ecosystem Accounting & ERP Churn Intelligence | Target audience: B2B SaaS growth teams, ERP implementation partners, and RevOps engineers. |
| Apify Platform Setup | Requires an Apify account and Personal API Token configured via HTTP Header Auth (`Authorization: Bearer YOUR_APIFY_API_TOKEN`). |