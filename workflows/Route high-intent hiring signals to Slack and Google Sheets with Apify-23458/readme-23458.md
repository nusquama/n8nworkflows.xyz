Route high-intent hiring signals to Slack and Google Sheets with Apify

https://n8nworkflows.xyz/workflows/route-high-intent-hiring-signals-to-slack-and-google-sheets-with-apify-23458


# Route high-intent hiring signals to Slack and Google Sheets with Apify

### 1. Workflow Overview

This workflow automates the detection of high-intent B2B buying signals from job postings across Greenhouse, Ashby, and Lever. Operating on a daily schedule (or via manual execution), it scans target corporate career pages, deduplicates previously seen jobs, extracts budget
 data, enriches active accounts with DNS MX verification and direct executive contacts, notifies Slack for high-budget roles, and syncs all qualified accounts into a Google Sheets CRM.

The workflow logic is categorized into the following functional blocks:
- **1.1 Input Reception & Configuration:** Initializes execution via schedule or manual trigger and defines global operational parameters (keyword filters, budget thresholds, Slack channels).
- **1.2 ATS Signal Extraction & Deduplication:** Queries Apify to extract live job postings, handles error alerts, groups openings by company domain, and filters out previously alerted job URLs using workflow static data.
- **1.3 Decision-Maker Enrichment & CRM Sync:** Evaluates if new signals exist, runs an enrichment scraper for validated domains, filters for MX-verified emails, checks compensation thresholds to route high-budget alerts to Slack, and upserts account details into Google Sheets.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Input Reception & Configuration
- **Overview:** Initializes the workflow execution on a daily cadence or manual request, and passes configuration parameters required for downstream filtering and routing.
- **Nodes Involved:** 
  - `Daily Morning Trigger`
  - `Manual Test Trigger`
  - `1. Workflow Config (Target Signal)`
- **Node Details:**
  - **Daily Morning Trigger**
    - Type: `n8n-nodes-base.scheduleTrigger` (v1.2)
    - Role: Fires execution automatically once per day.
    - Configuration: Interval set to 1 day.
    - Inputs: None | Outputs: Main connection to `1. Workflow Config (Target Signal)`.
  - **Manual Test Trigger**
    - Type: `n8n-nodes-base.manualTrigger` (v1.1)
    - Role: Allows manual execution for testing and debugging.
    - Configuration: Default.
    - Inputs: None | Outputs: Main connection to `1. Workflow Config (Target Signal)`.
  - **1. Workflow Config (Target Signal)**
    - Type: `n8n-nodes-base.set` (v3.4)
    - Role: Sets static configuration variables consumed by downstream nodes.
    - Configuration: Assigns `keywordFilter` ("Security"), `highBudgetUsdThreshold` (180000), and `slackChannel` ("#outbound-signals").
    - Inputs: `Daily Morning Trigger`, `Manual Test Trigger` | Outputs: Main connection to `2. Scan Greenhouse, Ashby & Lever (vesper26)`.

#### Block 1.2: ATS Signal Extraction & Deduplication
- **Overview:** Fetches job postings across multiple ATS platforms via Apify, handles API errors, and processes raw items to aggregate salaries, roles, and unique buying signals while deduplicating alerts.
- **Nodes Involved:**
  - `2. Scan Greenhouse, Ashby & Lever (vesper26)`
  - `Alert Admin on ATS Error`
  - `3. Group Signals & Deduplicate Jobs`
  - `4. Any New Buying Signals?`
  - `No New Hiring Signals`
- **Node Details:**
  - **2. Scan Greenhouse, Ashby & Lever (vesper26)**
    - Type: `n8n-nodes-base.httpRequest` (v4.2)
    - Role: Calls the Apify actor to scrape targeted ATS platforms.
    - Configuration: POST request to Apify API (`vesper26~ats-hiring-signal-scraper`), timeout 120s, uses generic HTTP Header Auth. Body dynamically serializes target companies and keywords using `={{ JSON.stringify(...) }}` referencing `keywordFilter`.
    - Error Handling: `onError: continueErrorOutput` routes execution to the error alert node upon failure.
    - Inputs: `1. Workflow Config (Target Signal)` | Outputs: Main (success) to `3. Group Signals & Deduplicate Jobs`, Error output to `Alert Admin on ATS Error`.
    - Potential Failure: Apify authentication failure or actor timeout.
  - **Alert Admin on ATS Error**
    - Type: `n8n-nodes-base.slack` (v2.2)
    - Role: Notifies administrators in Slack if the ATS scraping step fails.
    - Configuration: Posts a warning message to the channel specified in `slackChannel`, displaying the error message.
    - Inputs: Error output of `2. Scan Greenhouse, Ashby & Lever (vesper26)`.
  - **3. Group Signals & Deduplicate Jobs**
    - Type: `n8n-nodes-base.code` (v2.0)
    - Role: Normalizes incoming job items, filters by buying signals, checks workflow static data for seen URLs, and groups metrics by company domain.
    - Configuration: JavaScript snippet interacting with `$getWorkflowStaticData('global')` to maintain up to 1,000 recently seen job URLs.
    - Inputs: `2. Scan Greenhouse, Ashby & Lever (vesper26)` | Outputs: Main connection to `4. Any New Buying Signals?`.
  - **4. Any New Buying Signals?**
    - Type: `n8n-nodes-base.if` (v2.2)
    - Role: Controls flow continuity based on whether new domains with signals were found.
    - Configuration: Evaluates `={{ $json.domains.length }}` > 0.
    - Inputs: `3. Group Signals & Deduplicate Jobs` | Outputs: True branch to `5. Enrich Decision-Maker Contacts (vesper26)`, False branch to `No New Hiring Signals`.
  - **No New Hiring Signals**
    - Type: `n8n-nodes-base.noOp` (v1.0)
    - Role: Terminates workflow execution gracefully when no new signals are present.
    - Inputs: False branch of `4. Any New Buying Signals?`.

#### Block 1.3: Decision-Maker Enrichment & CRM Sync
- **Overview:** Enriches qualified domains with verified MX records and executive contact details, evaluates salary thresholds for Slack notifications, and upserts all records into Google Sheets.
- **Nodes Involved:**
  - `5. Enrich Decision-Maker Contacts (vesper26)`
  - `6. Merge Hiring Budget + Contacts`
  - `7. High-Budget Role? (>= $180k)`
  - `8a. Notify Outbound Channel (Slack)`
  - `8b. Upsert Account to CRM Sheet`
- **Node Details:**
  - **5. Enrich Decision-Maker Contacts (vesper26)**
    - Type: `n8n-nodes-base.httpRequest` (v4.2)
    - Role: Executes the Apify B2B contact scraper for domains with active buying signals.
    - Configuration: POST request to Apify API (`vesper26~b2b-verified-contact-scraper`), timeout 120s, uses generic HTTP Header Auth. Passes domain list via JSON body.
    - Inputs: True branch of `4. Any New Buying Signals?` | Outputs: Main connection to `6. Merge Hiring Budget + Contacts`.
  - **6. Merge Hiring Budget + Contacts**
    - Type: `n8n-nodes-base.code` (v2.0)
    - Role: Merges scraped executive contact data with the previously aggregated hiring budgets and role counts, filtering for valid MX records.
    - Configuration: JavaScript snippet matching domains and sanitizing contact fields.
    - Inputs: `5. Enrich Decision-Maker Contacts (vesper26)` | Outputs: Main connection to `7. High-Budget Role? (>= $180k)`.
  - **7. High-Budget Role? (>= $180k)**
    - Type: `n8n-nodes-base.if` (v2.2)
    - Role: Determines if an account's maximum salary meets or exceeds the high-budget outreach threshold.
    - Configuration: Compares `={{ $json.maxSalaryUsd }}` against `={{ $('1. Workflow Config (Target Signal)').item.json.highBudgetUsdThreshold }}` using operator `gte`.
    - Inputs: `6. Merge Hiring Budget + Contacts` | Outputs: True branch to `8a. Notify Outbound Channel (Slack)`, False branch directly to `8b. Upsert Account to CRM Sheet`.
  - **8a. Notify Outbound Channel (Slack)**
    - Type: `n8n-nodes-base.slack` (v2.2)
    - Role: Sends a formatted high-priority alert to Slack for high-budget roles.
    - Configuration: Posts formatted Markdown message containing company name, open roles count, max salary, buying signals, verified contact, and job URL.
    - Inputs: True branch of `7. High-Budget Role? (>= $180k)` | Outputs: Main connection to `8b. Upsert Account to CRM Sheet`.
  - **8b. Upsert Account to CRM Sheet**
    - Type: `n8n-nodes-base.googleSheets` (v4.5)
    - Role: Inserts or updates account records in Google Sheets based on the domain column.
    - Configuration: Operation set to `appendOrUpdate`, matching on column `domain`, using sheet name `HiringSignals` and document ID `REPLACE_WITH_GOOGLE_SHEET_ID`. Uses Google OAuth2 credentials.
    - Inputs: False branch of `7. High-Budget Role? (>= $180k)`, and `8a. Notify Outbound Channel (Slack)` | Outputs: None (terminal node).

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Daily Morning Trigger | scheduleTrigger | Fires workflow execution daily | None | 1. Workflow Config (Target Signal) | Multi-ATS Hiring Buying Signals -> Executive Outreach & CRM Sync<br>**What this template automates:**<br>1. Queries Greenhouse, Ashby, and Lever career boards (`vesper26/ats-hiring-signal-scraper`) for roles signaling new budget (`security_compliance_spend`, `ai_data_stack_investment`, `gtm_sales_scaling`).<br>2. Deduplicates previously alerted jobs and aggregates open-role counts + normalized USD salary bands by company domain.<br>3. Enriches active hiring accounts with live DNS MX verification and C-suite/VP emails (`vesper26/b2b-verified-contact-scraper`).<br>4. Scores buying intent, alerts Slack for high-budget accounts (`$180k+` roles or multiple open signals), and upserts clean rows into Google Sheets.<br><br>**1-Minute Setup:**<br>1. Create an **HTTP Header Auth** credential (`Name`: `Authorization`, `Value`: `Bearer <YOUR_APIFY_API_TOKEN>`) on nodes `2` and `5`.<br>2. Edit `1. Workflow Config` with your target companies and keyword filter. |
| Manual Test Trigger | manualTrigger | Initiates manual workflow execution | None | 1. Workflow Config (Target Signal) | Multi-ATS Hiring Buying Signals -> Executive Outreach & CRM Sync<br>**What this template automates:**<br>1. Queries Greenhouse, Ashby, and Lever career boards (`vesper26/ats-hiring-signal-scraper`) for roles signaling new budget (`security_compliance_spend`, `ai_data_stack_investment`, `gtm_sales_scaling`).<br>2. Deduplicates previously alerted jobs and aggregates open-role counts + normalized USD salary bands by company domain.<br>3. Enriches active hiring accounts with live DNS MX verification and C-suite/VP emails (`vesper26/b2b-verified-contact-scraper`).<br>4. Scores buying intent, alerts Slack for high-budget accounts (`$180k+` roles or multiple open signals), and upserts clean rows into Google Sheets.<br><br>**1-Minute Setup:**<br>1. Create an **HTTP Header Auth** credential (`Name`: `Authorization`, `Value`: `Bearer <YOUR_APIFY_API_TOKEN>`) on nodes `2` and `5`.<br>2. Edit `1. Workflow Config` with your target companies and keyword filter. |
| 1. Workflow Config (Target Signal) | set | Sets global configuration variables | Daily Morning Trigger, Manual Test Trigger | 2. Scan Greenhouse, Ashby & Lever (vesper26) | Multi-ATS Hiring Buying Signals -> Executive Outreach & CRM Sync<br>**What this template automates:**<br>1. Queries Greenhouse, Ashby, and Lever career boards (`vesper26/ats-hiring-signal-scraper`) for roles signaling new budget (`security_compliance_spend`, `ai_data_stack_investment`, `gtm_sales_scaling`).<br>2. Deduplicates previously alerted jobs and aggregates open-role counts + normalized USD salary bands by company domain.<br>3. Enriches active hiring accounts with live DNS MX verification and C-suite/VP emails (`vesper26/b2b-verified-contact-scraper`).<br>4. Scores buying intent, alerts Slack for high-budget accounts (`$180k+` roles or multiple open signals), and upserts clean rows into Google Sheets.<br><br>**1-Minute Setup:**<br>1. Create an **HTTP Header Auth** credential (`Name`: `Authorization`, `Value`: `Bearer <YOUR_APIFY_API_TOKEN>`) on nodes `2` and `5`.<br>2. Edit `1. Workflow Config` with your target companies and keyword filter. |
| 2. Scan Greenhouse, Ashby & Lever (vesper26) | httpRequest | Scrapes ATS job boards via Apify | 1. Workflow Config (Target Signal) | 3. Group Signals & Deduplicate Jobs, Alert Admin on ATS Error | Stage 1: ATS Signal Extraction & Deduplication<br>Fetches Greenhouse, Ashby, and Lever roles, filters out jobs already seen on earlier runs, and extracts domains with active B2B buying signals. |
| Alert Admin on ATS Error | slack | Sends error alerts to Slack | 2. Scan Greenhouse, Ashby & Lever (vesper26) | None | |
| 3. Group Signals & Deduplicate Jobs | code | Groups signals and deduplicates seen jobs | 2. Scan Greenhouse, Ashby & Lever (vesper26) | 4. Any New Buying Signals? | Stage 1: ATS Signal Extraction & Deduplication<br>Fetches Greenhouse, Ashby, and Lever roles, filters out jobs already seen on earlier runs, and extracts domains with active B2B buying signals. |
| 4. Any New Buying Signals? | if | Checks if any new domains were found | 3. Group Signals & Deduplicate Jobs | 5. Enrich Decision-Maker Contacts (vesper26), No New Hiring Signals | Stage 1: ATS Signal Extraction & Deduplication<br>Fetches Greenhouse, Ashby, and Lever roles, filters out jobs already seen on earlier runs, and extracts domains with active B2B buying signals. |
| No New Hiring Signals | noOp | Terminates execution when no new signals exist | 4. Any New Buying Signals? | None | Stage 1: ATS Signal Extraction & Deduplication<br>Fetches Greenhouse, Ashby, and Lever roles, filters out jobs already seen on earlier runs, and extracts domains with active B2B buying signals. |
| 5. Enrich Decision-Maker Contacts (vesper26) | httpRequest | Scrapes verified MX contacts via Apify | 4. Any New Buying Signals? | 6. Merge Hiring Budget + Contacts | Stage 2: Decision-Maker Enrichment, Scoring & Delivery<br>Enriches corporate MX + executive emails, merges hiring context, routes high-budget accounts to Slack, and logs all accounts to Google Sheets. |
| 6. Merge Hiring Budget + Contacts | code | Merges hiring metrics with contact data | 5. Enrich Decision-Maker Contacts (vesper26) | 7. High-Budget Role? (>= $180k) | Stage 2: Decision-Maker Enrichment, Scoring & Delivery<br>Enriches corporate MX + executive emails, merges hiring context, routes high-budget accounts to Slack, and logs all accounts to Google Sheets. |
| 7. High-Budget Role? (>= $180k) | if | Evaluates salary against threshold | 6. Merge Hiring Budget + Contacts | 8a. Notify Outbound Channel (Slack), 8b. Upsert Account to CRM Sheet | Stage 2: Decision-Maker Enrichment, Scoring & Delivery<br>Enriches corporate MX + executive emails, merges hiring context, routes high-budget accounts to Slack, and logs all accounts to Google Sheets. |
| 8a. Notify Outbound Channel (Slack) | slack | Sends high-budget alert to Slack | 7. High-Budget Role? (>= $180k) | 8b. Upsert Account to CRM Sheet | Stage 2: Decision-Maker Enrichment, Scoring & Delivery<br>Enriches corporate MX + executive emails, merges hiring context, routes high-budget accounts to Slack, and logs all accounts to Google Sheets. |
| 8b. Upsert Account to CRM Sheet | googleSheets | Upserts account data into Google Sheets | 7. High-Budget Role? (>= $180k), 8a. Notify Outbound Channel (Slack) | None | Stage 2: Decision-Maker Enrichment, Scoring & Delivery<br>Enriches corporate MX + executive emails, merges hiring context, routes high-budget accounts to Slack, and logs all accounts to Google Sheets. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create Triggers & Configuration:**
   - Add a **Schedule Trigger** (`Daily Morning Trigger`) set to run every 1 day.
   - Add a **Manual Trigger** (`Manual Test Trigger`).
   - Add a **Set** node (`1. Workflow Config (Target Signal)`). Configure assignments: `keywordFilter` (string: "Security"), `highBudgetUsdThreshold` (number: 180000), `slackChannel` (string: "#outbound-signals"). Connect both triggers to this node.

2. **Setup ATS Signal Extraction:**
   - Add an **HTTP Request** node (`2. Scan Greenhouse, Ashby & Lever (vesper26)`). 
     - Method: `POST`, URL: `https://api.apify.com/v2/acts/vesper26~ats-hiring-signal-scraper/run-sync-get-dataset-items`
     - Authentication: Generic Credential Type -> HTTP Header Auth (Name: `Authorization`, Value: `Bearer <YOUR_APIFY_API_TOKEN>`).
     - Body Type: JSON. Set body to `={{ JSON.stringify({ targets: [ { platform: 'greenhouse', slug: 'anthropic', domain: 'anthropic.com' }, { platform: 'ashby', slug: 'linear', domain: 'linear.app' }, { platform: 'lever', slug: 'palantir', domain: 'palantir.com' } ], keyword: $json.keywordFilter, remoteOnly: false, maxPerCompany: 25 }) }}`.
     - Settings: Set error output handling to continue on error (`onError: continueErrorOutput`).
   - Add a **Slack** node (`Alert Admin on ATS Error`). Connect the error output of node 2 to this node. Configure channel selection by expression referencing `slackChannel` and set a warning message text.

3. **Deduplication & Grouping Logic:**
   - Add a **Code** node (`3. Group Signals & Deduplicate Jobs`). Connect the main output of node 2 here. Insert JavaScript code to pull workflow static data, filter by `b2bBuyingSignals`, deduplicate job URLs, aggregate metrics by domain, and return account summaries.
   - Add an **If** node (`4. Any New Buying Signals?`). Condition: `={{ $json.domains.length }}` > `0`. Connect node 3 output here.
   - Add a **No-Op** node (`No New Hiring Signals`). Connect the false branch of node 4 here.

4. **Enrichment & Merging:**
   - Add an **HTTP Request** node (`5. Enrich Decision-Maker Contacts (vesper26)`). Connect the true branch of node 4 here.
     - Method: `POST`, URL: `https://api.apify.com/v2/acts/vesper26~b2b-verified-contact-scraper/run-sync-get-dataset-items`
     - Authentication: Generic Credential Type -> HTTP Header Auth (`Authorization: Bearer <TOKEN>`).
     - Body: `={{ JSON.stringify({ domains: $json.domains, maxSubpages: 4, generateExecutivePermutations: true }) }}`.
   - Add a **Code** node (`6. Merge Hiring Budget + Contacts`). Connect node 5 output here. Insert JavaScript code to join hiring signal metrics with verified MX contacts and output sanitized account objects.

5. **Filtering, Notifications & CRM Sync:**
   - Add an **If** node (`7. High-Budget Role? (>= $180k)`). Condition: `={{ $json.maxSalaryUsd }}` `>=` `={{ $('1. Workflow Config (Target Signal)').item.json.highBudgetUsdThreshold }}`. Connect node 6 output here.
   - Add a **Slack** node (`8a. Notify Outbound Channel (Slack)`). Connect the true branch of node 7 here. Configure channel name using expression and format the Markdown alert text with salary and contact details.
   - Add a **Google Sheets** node (`8b. Upsert Account to CRM Sheet`). Connect both the false branch of node 7 and the output of node 8a to this node.
     - Operation: `appendOrUpdate`.
     - Matching Columns: `domain`.
     - Sheet Name: `HiringSignals`.
     - Document ID: Provide your target Google Sheet document ID (`REPLACE_WITH_GOOGLE_SHEET_ID`).
     - Authentication: Google Sheets OAuth2.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Apify Actors used: `vesper26/ats-hiring-signal-scraper` and `vesper26/b2b-verified-contact-scraper` | External Data Enrichment & Scraper Actors |
| Requires HTTP Header Auth credentials configured for Apify API access | Authentication Setup |
| Requires Slack OAuth2 / Bot credentials and Google Sheets OAuth2 credentials | Platform Integrations |