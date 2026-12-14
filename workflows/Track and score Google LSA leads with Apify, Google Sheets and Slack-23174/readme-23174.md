Track and score Google LSA leads with Apify, Google Sheets and Slack

https://n8nworkflows.xyz/workflows/track-and-score-google-lsa-leads-with-apify--google-sheets-and-slack-23174


# Track and score Google LSA leads with Apify, Google Sheets and Slack

### 1. Workflow Overview

This workflow automates the weekly collection, auditing, scoring, and routing of Google Local Services Ads (LSA) advertisers. Designed primarily for agencies targeting US home-service businesses, it retrieves local ads via Apify, compares them against historical records stored in Google Sheets to identify new or modified listings, audits eligible websites for technical and lead-capture gaps, leverages OpenAI for qualitative fit analysis, and dispatches high-value leads to Gmail and Slack.

The workflow logic is categorized into the following logical blocks:
- **1.1 Input Reception & Configuration Validation:** Triggers the workflow weekly or manually, initializes campaign and agency parameters, and validates required variables.
- **1.2 LSA Discovery & Dataset Extraction:** Executes the Apify Google Local Services Ads actor, validates search execution, and fetches raw provider records.
- **1.3 Historical Comparison & State Detection:** Reads existing data from Google Sheets, assigns stable business keys (`lsaCid`, `phone`, or `domain`), and flags listings as `NEW`, `CHANGED`, `RETURNED`, `ACTIVE`, or `MISSING`.
- **1.4 Batch Website Auditing:** Groups eligible websites into structured batches and runs the Apify Local Lead Audit actor.
- **1.5 Rule-Based Scoring & Sheet Upsert:** Evaluates audit gaps, reviews, and ratings to calculate an initial rule score, classifying leads and upserting data into the History and Leads tabs.
- **1.6 AI Qualification & Routing:** Selects qualified leads for advanced AI evaluation via OpenAI, validates the output schema, routes leads based on their tier, and handles automated Gmail drafting and Slack digest notifications.

---

### 2. Block-by-Block Analysis

#### 1.1 Input Reception & Configuration Validation
- **Overview:** Initiates the workflow either via a weekly schedule or manual execution, initializes all target campaign settings, and validates configuration parameters before incurring paid API calls.
- **Nodes Involved:** `Every Monday at 8am`, `When Run Manually`, `Set Campaign Settings`, `Validate Campaign Settings`, `If Settings Are Valid`, `Stop on Invalid Settings`.
- **Node Details:**
  - **Every Monday at 8am**
    - *Type & Role:* Schedule Trigger. Fires every Monday at 08:00.
    - *Configuration:* Weekly interval, Monday at 08:00.
    - *Connections:* Input to `Set Campaign Settings`.
  - **When Run Manually**
    - *Type & Role:* Manual Trigger. Allows on-demand execution.
    - *Configuration:* Default.
    - *Connections:* Input to `Set Campaign Settings`.
  - **Set Campaign Settings**
    - *Type & Role:* Set (Parameters). Establishes environment variables such as services, locations, sheet URL, thresholds, and Slack channels.
    - *Configuration:* Custom variable assignments (services, locations, budget caps, thresholds).
    - *Connections:* Input from triggers; output to `Validate Campaign Settings`.
  - **Validate Campaign Settings**
    - *Type & Role:* Code (JavaScript). Validates configuration completeness (e.g., checks for placeholder Sheet URLs, missing trades, or incorrect threshold ranges).
    - *Configuration:* Custom JS validation returning a boolean `valid` flag and `errorText`.
    - *Connections:* Input from `Set Campaign Settings`; output to `If Settings Are Valid`.
  - **If Settings Are Valid**
    - *Type & Role:* If. Evaluates whether configuration parameters passed validation.
    - *Configuration:* Checks `={{ $json.valid }}`.
    - *Connections:* True branch to `Find LSA Advertisers`; False branch to `Stop on Invalid Settings`.
  - **Stop on Invalid Settings**
    - *Type & Role:* Stop and Error. Halts execution if configuration parameters are invalid.
    - *Configuration:* Error message using `errorText`.
    - *Connections:* Input from `If Settings Are Valid`.

#### 1.2 LSA Discovery & Dataset Extraction
- **Overview:** Executes the Apify Google Local Services Ads Scraper actor to gather advertiser data for configured locations and trades, verifies job success, and extracts raw dataset items.
- **Nodes Involved:** `Find LSA Advertisers`, `If LSA Run Succeeded`, `Stop on Failed LSA Search`, `Fetch LSA Dataset Items`, `Collect LSA Provider Rows`.
- **Node Details:**
  - **Find LSA Advertisers**
    - *Type & Role:* Apify Community Node. Runs the `latentlark/google-local-services-ads` actor.
    - *Configuration:* Uses Apify API credentials, passes `services`, `locations`, `maxProviders`, and budget limits via custom JSON body.
    - *Connections:* Input from `If Settings Are Valid`; output to `If LSA Run Succeeded`.
  - **If LSA Run Succeeded**
    - *Type & Role:* If. Confirms actor execution status.
    - *Configuration:* Evaluates `={{ $json.status }}` equals `SUCCEEDED`.
    - *Connections:* True branch to `Fetch LSA Dataset Items`; False branch to `Stop on Failed LSA Search`.
  - **Stop on Failed LSA Search**
    - *Type & Role:* Stop and Error. Terminates execution if the Apify run fails.
    - *Configuration:* Dynamic error message extraction.
    - *Connections:* Input from `If LSA Run Succeeded`.
  - **Fetch LSA Dataset Items**
    - *Type & Role:* Apify Community Node. Retrieves dataset rows generated by the scraper.
    - *Configuration:* Uses dataset ID from the previous run, sets dynamic item limits.
    - *Connections:* Input from `If LSA Run Succeeded`; output to `Collect LSA Provider Rows`.
  - **Collect LSA Provider Rows**
    - *Type & Role:* Code (JavaScript). Normalizes provider payloads and isolates error rows or metadata.
    - *Configuration:* JS script parsing raw dataset arrays into structured provider listings.
    - *Connections:* Input from `Fetch LSA Dataset Items`; output to `Read History from Sheets`.

#### 1.3 Historical Comparison & State Detection
- **Overview:** Retrieves existing tracking data from the Google Sheets History tab, assigns stable business keys to current listings, and compares states to detect changes or missing entities.
- **Nodes Involved:** `Read History from Sheets`, `Detect New and Changed Advertisers`.
- **Node Details:**
  - **Read History from Sheets**
    - *Type & Role:* Google Sheets. Pulls historical advertiser records from the designated sheet tab.
    - *Configuration:* Uses Google Sheets OAuth2, dynamic sheet tab name based on settings.
    - *Connections:* Input from `Collect LSA Provider Rows`; output to `Detect New and Changed Advertisers`.
  - **Detect New and Changed Advertisers**
    - *Type & Role:* Code (JavaScript). Generates stable business keys (`lsaCid`, phone suffix, or sanitized domain), compares current metrics against history, and flags statuses (`NEW`, `CHANGED`, `RETURNED`, `ACTIVE`, `MISSING`).
    - *Configuration:* Custom script managing differential analysis.
    - *Connections:* Input from `Read History from Sheets`; output to `Plan Website Audit Batches`.

#### 1.4 Batch Website Auditing
- **Overview:** Segregates websites into optimized batches grouped by domain to prevent duplicate audits, iterating through batches to execute the Local Lead Audit actor.
- **Nodes Involved:** `Plan Website Audit Batches`, `Loop Over Audit Batches`, `If Batch Has Sites to Audit`, `Audit Batch Websites`, `Skip Audit for Empty Batch`.
- **Node Details:**
  - **Plan Website Audit Batches**
    - *Type & Role:* Code (JavaScript). Chunks websites into configured batch sizes (`auditBatchSize`), maintaining domain grouping integrity.
    - *Configuration:* Custom batching logic.
    - *Connections:* Input from `Detect New and Changed Advertisers`; output to `Loop Over Audit Batches`.
  - **Loop Over Audit Batches**
    - *Type & Role:* Split In Batches. Iterates through the generated batches sequentially.
    - *Configuration:* Default loop parameters.
    - *Connections:* Loop input from `Plan Website Audit Batches` and `Return Batch to Loop`; output to `If Batch Has Sites to Audit` and `Select Leads for AI Scoring`.
  - **If Batch Has Sites to Audit**
    - *Type & Role:* If. Determines whether the current batch contains URLs requiring an external audit.
    - *Configuration:* Evaluates `={{ Number($json.auditCount) > 0 }}`.
    - *Connections:* True branch to `Audit Batch Websites`; False branch to `Skip Audit for Empty Batch`.
  - **Audit Batch Websites**
    - *Type & Role:* Apify Community Node. Executes the `latentlark/local-lead-audit` actor on the batch domains.
    - *Configuration:* Passes batch websites, timeout limits, and cost guardrails.
    - *Connections:* Input from `If Batch Has Sites to Audit`; output to `Score and Qualify Leads`.
  - **Skip Audit for Empty Batch**
    - *Type & Role:* No-Op (Dummy Node). Passes execution flow when a batch requires no auditing.
    - *Configuration:* None.
    - *Connections:* Input from `If Batch Has Sites to Audit`; output to `Score and Qualify Leads`.

#### 1.5 Rule-Based Scoring & Sheet Upsert
- **Overview:** Evaluates audit findings and LSA metrics to assign rule-based priority scores, categorizes leads, and upserts progress into the History and Leads tabs for each batch.
- **Nodes Involved:** `Score and Qualify Leads`, `If Batch Has Rows to Save`, `Prepare History Rows`, `Upsert History in Sheets`, `Prepare Leads Rows`, `Upsert Leads in Sheets`, `Return Batch to Loop`.
- **Node Details:**
  - **Score and Qualify Leads**
    - *Type & Role:* Code (JavaScript). Calculates prospect scores using audit problem metrics, LSA reviews, ratings, and business age, assigning priority tiers (`High`, `Medium`, `Low`, `No Website`).
    - *Configuration:* Custom scoring algorithm.
    - *Connections:* Input from `Audit Batch Websites` or `Skip Audit for Empty Batch`; output to `If Batch Has Rows to Save`.
  - **If Batch Has Rows to Save**
    - *Type & Role:* If. Checks if the processed batch contains rows with valid business keys.
    - *Configuration:* Checks non-empty `businessKey`.
    - *Connections:* True branch to `Prepare History Rows`; False/Loop branch back to `Loop Over Audit Batches`.
  - **Prepare History Rows**
    - *Type & Role:* Code (JavaScript). Formulates clean data structures for the History sheet tab.
    - *Configuration:* Field extraction mapping.
    - *Connections:* Input from `If Batch Has Rows to Save`; output to `Upsert History in Sheets`.
  - **Upsert History in Sheets**
    - *Type & Role:* Google Sheets. Appends or updates records in the History tab based on `businessKey`.
    - *Configuration:* Uses `appendOrUpdate` operation matched on `businessKey`.
    - *Connections:* Input from `Prepare History Rows`; output to `Prepare Leads Rows`.
  - **Prepare Leads Rows**
    - *Type & Role:* Code (JavaScript). Formulates qualified lead records for the Leads sheet tab.
    - *Configuration:* Field filtering.
    - *Connections:* Input from `Upsert History in Sheets`; output to `Upsert Leads in Sheets`.
  - **Upsert Leads in Sheets**
    - *Type & Role:* Google Sheets. Appends or updates records in the Leads tab.
    - *Configuration:* Uses `appendOrUpdate` operation matched on `businessKey`.
    - *Connections:* Input from `Prepare Leads Rows`; output to `Return Batch to Loop`.
  - **Return Batch to Loop**
    - *Type & Role:* Code (JavaScript). Feeds processed rows back to coordinate batch completion loops.
    - *Configuration:* Data passthrough.
    - *Connections:* Input from `Upsert Leads in Sheets`; output to `Loop Over Audit Batches`.

#### 1.6 AI Qualification & Routing
- **Overview:** Filters qualified leads for qualitative LLM assessment via OpenAI, validates parsed JSON schemas, updates sheet records with AI scores, and routes high-priority leads to Gmail and Slack.
- **Nodes Involved:** `Select Leads for AI Scoring`, `If Leads Need AI Scoring`, `Skip AI Without New Leads`, `Score Lead Fit with AI`, `Call OpenAI Chat Model`, `Parse AI Score JSON`, `Validate AI Scores`, `Prepare AI Score Rows`, `Upsert AI Scores in Leads`, `Prepare AI History Rows`, `Upsert AI Status in History`, `Route Leads by AI Tier`, `If Gmail Drafts Are Enabled`, `Create Gmail Opener Draft`, `Build High Lead Slack Alert`, `If Slack Alert Is Ready`, `Post High Leads to Slack`, `Skip Slack Alert`, `Prepare Nurture Rows`, `Upsert Nurture Leads in Sheets`, `Keep Low Fit Leads Logged`.
- **Node Details:**
  - **Select Leads for AI Scoring**
    - *Type & Role:* Code (JavaScript). Selects new or modified qualified leads up to the run limit (`aiMaxLeadsPerRun`).
    - *Configuration:* Sorting and capping logic.
    - *Connections:* Input from `Loop Over Audit Batches`; output to `If Leads Need AI Scoring`.
  - **If Leads Need AI Scoring**
    - *Type & Role:* If. Evaluates whether any candidates require AI evaluation.
    - *Configuration:* Checks `={{ $json.needsAi }}`.
    - *Connections:* True branch to `Score Lead Fit with AI`; False branch to `Skip AI Without New Leads`.
  - **Skip AI Without New Leads**
    - *Type & Role:* No-Op. Skips AI processing when no candidates are identified.
    - *Configuration:* None.
    - *Connections:* Input from `If Leads Need AI Scoring`.
  - **Score Lead Fit with AI**
    - *Type & Role:* LangChain Advanced AI Chain. Queries the LLM with structured lead context.
    - *Configuration:* Uses OpenAI chat model, prompt template, batch settings.
    - *Connections:* Input from `If Leads Need AI Scoring`; language model linked to `Call OpenAI Chat Model`; output parser linked to `Parse AI Score JSON`; output to `Validate AI Scores`.
  - **Call OpenAI Chat Model**
    - *Type & Role:* LangChain Chat Model (OpenAI). Provides the underlying LLM instance.
    - *Configuration:* References dynamic model name from campaign settings.
    - *Connections:* Linked to `Score Lead Fit with AI`.
  - **Parse AI Score JSON**
    - *Type & Role:* LangChain Structured Output Parser. Parses and auto-fixes LLM responses into required schemas.
    - *Configuration:* JSON schema defining fields (`fitScore`, `urgency`, `tier`, `reasoning`, `outreachAngle`, `opener`, `riskFlags`).
    - *Connections:* Linked to `Score Lead Fit with AI`.
  - **Validate AI Scores**
    - *Type & Role:* Code (JavaScript). Validates AI response integrity, falling back to rule scores if formatting errors or anomalies occur.
    - *Configuration:* Rule-based validation script.
    - *Connections:* Input from `Score Lead Fit with AI`; output to `Prepare AI Score Rows` and `Route Leads by AI Tier`.
  - **Prepare AI Score Rows** & **Upsert AI Scores in Leads**
    - *Type & Role:* Code & Google Sheets. Prepares and updates AI scoring fields in the Leads tab.
    - *Configuration:* Mapping on `businessKey`.
    - *Connections:* Input from `Validate AI Scores`; output to `Prepare AI History Rows`.
  - **Prepare AI History Rows** & **Upsert AI Status in History**
    - *Type & Role:* Code & Google Sheets. Logs AI timestamps and evaluation markers in the History tab.
    - *Configuration:* Mapping on `businessKey`.
    - *Connections:* Input from `Upsert AI Scores in Leads`.
  - **Route Leads by AI Tier**
    - *Type & Role:* Switch. Diverts execution based on AI tier (`High`, `Medium`, `Low`).
    - *Configuration:* String matching rules on `aiTier`.
    - *Connections:* Input from `Validate AI Scores`; outputs branch to Gmail/Slack (`High`), Nurture (`Medium`), or Logging (`Low`).
  - **If Gmail Drafts Are Enabled** & **Create Gmail Opener Draft**
    - *Type & Role:* If & Gmail. Drafts personalized outreach emails in Gmail for High-tier leads without sending them.
    - *Configuration:* Uses Gmail OAuth2, draft resource, dynamic recipient and template message.
    - *Connections:* Input from `Route Leads by AI Tier`; output to `Build High Lead Slack Alert`.
  - **Build High Lead Slack Alert**, **If Slack Alert Is Ready**, **Post High Leads to Slack**, **Skip Slack Alert**
    - *Type & Role:* Code, If, Slack, No-Op. Compiles a weekly markdown digest of High-tier leads and posts it to Slack if enabled.
    - *Configuration:* Slack channel configuration via chat API.
    - *Connections:* Input from Gmail integration or direct switch; output to Slack or No-Op skip node.
  - **Prepare Nurture Rows** & **Upsert Nurture Leads in Sheets**
    - *Type & Role:* Code & Google Sheets. Formats and upserts Medium-tier leads into the Nurture tab with scheduled revisit intervals.
    - *Configuration:* Sheet upsert operation.
    - *Connections:* Input from `Route Leads by AI Tier`.
  - **Keep Low Fit Leads Logged**
    - *Type & Role:* No-Op. Terminates branch execution for low-fit leads that require no further active processing.
    - *Configuration:* None.
    - *Connections:* Input from `Route Leads by AI Tier`.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sticky Note | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Score new Google LSA advertisers with AI and route hot leads to Gmail, Slack and Sheets... |
| Sticky Note1 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Start weekly or on demand... |
| Sticky Note2 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Validate settings first... |
| Sticky Note3 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Search LSA advertisers... |
| Sticky Note4 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Load advertiser rows... |
| Sticky Note5 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Compare with History tab... |
| Sticky Note6 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Plan audit batches... |
| Sticky Note7 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Audit websites per batch... |
| Sticky Note8 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Score and qualify leads... |
| Sticky Note9 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Save each batch to Sheets... |
| Sticky Note11 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Stop on setup or search errors... |
| Every Monday at 8am | n8n-nodes-base.scheduleTrigger | Triggers workflow weekly | None | Set Campaign Settings | |
| When Run Manually | n8n-nodes-base.manualTrigger | Triggers workflow on-demand | None | Set Campaign Settings | |
| Set Campaign Settings | n8n-nodes-base.set | Sets configuration variables | Every Monday at 8am, When Run Manually | Validate Campaign Settings | |
| Validate Campaign Settings | n8n-nodes-base.code | Validates configuration parameters | Set Campaign Settings | If Settings Are Valid | |
| If Settings Are Valid | n8n-nodes-base.if | Checks configuration validity | Validate Campaign Settings | Find LSA Advertisers, Stop on Invalid Settings | |
| Find LSA Advertisers | @apify/n8n-nodes-apify.apify | Runs LSA scraper actor | If Settings Are Valid | If LSA Run Succeeded | |
| If LSA Run Succeeded | n8n-nodes-base.if | Validates LSA run success | Find LSA Advertisers | Fetch LSA Dataset Items, Stop on Failed LSA Search | |
| Fetch LSA Dataset Items | @apify/n8n-nodes-apify.apify | Fetches Apify dataset items | If LSA Run Succeeded | Collect LSA Provider Rows | |
| Collect LSA Provider Rows | n8n-nodes-base.code | Normalizes raw provider data | Fetch LSA Dataset Items | Read History from Sheets | |
| Read History from Sheets | n8n-nodes-base.googleSheets | Reads historical sheet records | Collect LSA Provider Rows | Detect New and Changed Advertisers | |
| Detect New and Changed Advertisers | n8n-nodes-base.code | Diffs current data with history | Read History from Sheets | Plan Website Audit Batches | |
| Plan Website Audit Batches | n8n-nodes-base.code | Chunks audit targets into batches | Detect New and Changed Advertisers | Loop Over Audit Batches | |
| Loop Over Audit Batches | n8n-nodes-base.splitInBatches | Iterates audit batches | Plan Website Audit Batches, Return Batch to Loop | If Batch Has Sites to Audit, Select Leads for AI Scoring | |
| If Batch Has Sites to Audit | n8n-nodes-base.if | Checks if batch needs website audits | Loop Over Audit Batches | Audit Batch Websites, Skip Audit for Empty Batch | |
| Audit Batch Websites | @apify/n8n-nodes-apify.apify | Runs Local Lead Audit actor | If Batch Has Sites to Audit | Score and Qualify Leads | |
| Skip Audit for Empty Batch | n8n-nodes-base.noOp | Passes flow for empty audits | If Batch Has Sites to Audit | Score and Qualify Leads | |
| Score and Qualify Leads | n8n-nodes-base.code | Computes rule-based prospect scores | Audit Batch Websites, Skip Audit for Empty Batch | If Batch Has Rows to Save | |
| If Batch Has Rows to Save | n8n-nodes-base.if | Checks if batch has valid rows | Score and Qualify Leads | Prepare History Rows, Loop Over Audit Batches | |
| Prepare History Rows | n8n-nodes-base.code | Formats rows for History tab | If Batch Has Rows to Save | Upsert History in Sheets | |
| Upsert History in Sheets | n8n-nodes-base.googleSheets | Upserts records in History tab | Prepare History Rows | Prepare Leads Rows | |
| Prepare Leads Rows | n8n-nodes-base.code | Formats rows for Leads tab | Upsert History in Sheets | Upsert Leads in Sheets | |
| Upsert Leads in Sheets | n8n-nodes-base.googleSheets | Upserts records in Leads tab | Prepare Leads Rows | Return Batch to Loop | |
| Return Batch to Loop | n8n-nodes-base.code | Feeds batch rows back to loop | Upsert Leads in Sheets | Loop Over Audit Batches | |
| Stop on Invalid Settings | n8n-nodes-base.stopAndError | Terminates invalid runs | If Settings Are Valid | None | |
| Stop on Failed LSA Search | n8n-nodes-base.stopAndError | Terminates failed searches | If LSA Run Succeeded | None | |
| Select Leads for AI Scoring | n8n-nodes-base.code | Selects candidates for AI evaluation | Loop Over Audit Batches | If Leads Need AI Scoring | |
| If Leads Need AI Scoring | n8n-nodes-base.if | Checks if AI scoring is needed | Select Leads for AI Scoring | Score Lead Fit with AI, Skip AI Without New Leads | |
| Skip AI Without New Leads | n8n-nodes-base.noOp | Passes flow when AI is skipped | If Leads Need AI Scoring | None | |
| Score Lead Fit with AI | @n8n/n8n-nodes-langchain.chainLlm | Evaluates leads using OpenAI | If Leads Need AI Scoring, Call OpenAI Chat Model | Validate AI Scores | |
| Call OpenAI Chat Model | @n8n/n8n-nodes-langchain.lmChatOpenAi | Provides LLM instance | None | Score Lead Fit with AI, Parse AI Score JSON | |
| Parse AI Score JSON | @n8n/n8n-nodes-langchain.outputParserStructured | Parses and validates JSON output | Call OpenAI Chat Model | Score Lead Fit with AI | |
| Validate AI Scores | n8n-nodes-base.code | Validates AI score output | Score Lead Fit with AI | Prepare AI Score Rows, Route Leads by AI Tier | |
| Prepare AI Score Rows | n8n-nodes-base.code | Prepares AI fields for Leads tab | Validate AI Scores | Upsert AI Scores in Leads | |
| Upsert AI Scores in Sheets | n8n-nodes-base.googleSheets | Updates AI scores in Leads tab | Prepare AI Score Rows | Prepare AI History Rows | |
| Prepare AI History Rows | n8n-nodes-base.code | Prepares AI history update | Upsert AI Scores in Sheets | Upsert AI Status in History | |
| Upsert AI Status in History | n8n-nodes-base.googleSheets | Updates AI status in History tab | Prepare AI History Rows | None | |
| Route Leads by AI Tier | n8n-nodes-base.switch | Routes leads by AI tier | Validate AI Scores | If Gmail Drafts Are Enabled, Prepare Nurture Rows, Keep Low Fit Leads Logged | |
| If Gmail Drafts Are Enabled | n8n-nodes-base.if | Checks Gmail draft setting | Route Leads by AI Tier | Create Gmail Opener Draft, Build High Lead Slack Alert | |
| Create Gmail Opener Draft | n8n-nodes-base.gmail | Drafts outreach email in Gmail | If Gmail Drafts Are Enabled | Build High Lead Slack Alert | |
| Build High Lead Slack Alert | n8n-nodes-base.code | Compiles Slack alert message | Create Gmail Opener Draft, If Gmail Drafts Are Enabled | If Slack Alert Is Ready | |
| If Slack Alert Is Ready | n8n-nodes-base.if | Checks Slack alert conditions | Build High Lead Slack Alert | Post High Leads to Slack, Skip Slack Alert | |
| Post High Leads to Slack | n8n-nodes-base.slack | Posts notification to Slack | If Slack Alert Is Ready | None | |
| Skip Slack Alert | n8n-nodes-base.noOp | Skips Slack notification | If Slack Alert Is Ready | None | |
| Prepare Nurture Rows | n8n-nodes-base.code | Formats medium-fit nurture rows | Route Leads by AI Tier | Upsert Nurture Leads in Sheets | |
| Upsert Nurture Leads in Sheets | n8n-nodes-base.googleSheets | Upserts nurture leads | Prepare Nurture Rows | None | |
| Keep Low Fit Leads Logged | n8n-nodes-base.noOp | Terminates low-fit branch | Route Leads by AI Tier | None | |
| Sticky Note12 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Pick leads worth an AI call... |
| Sticky Note13 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Score each lead with AI... |
| Sticky Note14 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Validate and route AI output... |
| Sticky Note15 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Write AI scores back... |
| Sticky Note16 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Act on High fit leads... |
| Sticky Note17 | n8n-nodes-base.stickyNote | Documentation & metadata note | None | None | ## Nurture Medium and log Low leads... |

---

### 4. Reproducing the Workflow from Scratch

To rebuild this workflow manually in n8n, follow these sequential steps:

1. **Triggers and Configuration Setup:**
   - Create a **Schedule Trigger** (`Every Monday at 8am`) configured for weekly execution on Mondays at 08:00.
   - Create a **Manual Trigger** (`When Run Manually`).
   - Create a **Set** node (`Set Campaign Settings`) and define required string/number variables including `services`, `locations`, `sheetUrl`, `campaignKey`, `slackChannel`, `agencyOffer`, `senderName`, budget limits (`maxTotalChargeUsd`), and scoring thresholds.
   - Connect both triggers to `Set Campaign Settings`.

2. **Validation Layer:**
   - Add a **Code** node (`Validate Campaign Settings`) to ingest settings, split comma/newline lists, check URL validity, and return a validation object containing `valid` and `errorText`.
   - Add an **If** node (`If Settings Are Valid`) checking `={{ $json.valid }}`.
   - Add a **Stop and Error** node (`Stop on Invalid Settings`) connected to the false branch of the validation If node.

3. **LSA Scraping and Extraction:**
   - Add an **Apify** node (`Find LSA Advertisers`) using actor ID `jZUJTQ7mtDidMPcAr` (Google Local Services Ads Scraper). Configure Apify API credentials, pass service/location parameters via custom body, and enable `waitForFinish`.
   - Add an **If** node (`If LSA Run Succeeded`) checking `={{ $json.status }} === "SUCCEEDED"`.
   - Add a **Stop and Error** node (`Stop on Failed LSA Search`) for failed LSA runs.
   - Add an **Apify** node (`Fetch LSA Dataset Items`) to retrieve items from `={{ $json.defaultDatasetId }}`.
   - Add a **Code** node (`Collect LSA Provider Rows`) to parse raw provider rows and filter non-provider error responses.

4. **Historical Diffing & Batching:**
   - Add a **Google Sheets** node (`Read History from Sheets`) using OAuth2 credentials to load existing records from the History tab.
   - Add a **Code** node (`Detect New and Changed Advertisers`) to generate stable business keys (`lsaCid`, phone, domain) and flag changes (`NEW`, `CHANGED`, `RETURNED`, `ACTIVE`, `MISSING`).
   - Add a **Code** node (`Plan Website Audit Batches`) to group domains and chunk records into batches based on `auditBatchSize`.
   - Add a **Split In Batches** node (`Loop Over Audit Batches`) to iterate over the batches.

5. **Batch Auditing & Scoring:**
   - Add an **If** node (`If Batch Has Sites to Audit`) checking `={{ Number($json.auditCount) > 0 }}`.
   - Add an **Apify** node (`Audit Batch Websites`) using actor ID `TpefHTd6MyZKdcwOS` (Local Lead Audit) for the true branch, passing websites and business names.
   - Add a **No-Op** node (`Skip Audit for Empty Batch`) for the false branch.
   - Add a **Code** node (`Score and Qualify Leads`) converging both branches to calculate initial rule scores, problem metrics, and priority tiers.
   - Add an **If** node (`If Batch Has Rows to Save`) to check valid business keys.

6. **Sheet Persistence (Batch Loop):**
   - Add a **Code** node (`Prepare History Rows`) followed by a **Google Sheets** node (`Upsert History in Sheets`) using `appendOrUpdate` matched on `businessKey`.
   - Add a **Code** node (`Prepare Leads Rows`) followed by a **Google Sheets** node (`Upsert Leads in Sheets`) using `appendOrUpdate` matched on `businessKey`.
   - Add a **Code** node (`Return Batch to Loop`) to feed processed rows back into `Loop Over Audit Batches`.

7. **AI Scoring & Evaluation:**
   - Add a **Code** node (`Select Leads for AI Scoring`) after the loop completes to filter candidates for AI evaluation.
   - Add an **If** node (`If Leads Need AI Scoring`) checking `={{ $json.needsAi }}`. Add a **No-Op** node (`Skip AI Without New Leads`) for the false branch.
   - Add an **Advanced AI Chain** node (`Score Lead Fit with AI`) connected to an **OpenAI Chat Model** node (`Call OpenAI Chat Model`) and a **Structured Output Parser** node (`Parse AI Score JSON`) enforcing the required JSON schema.
   - Add a **Code** node (`Validate AI Scores`) to check schema integrity and apply fallback rules if necessary.

8. **AI Persistence & Routing:**
   - Add a **Code** node (`Prepare AI Score Rows`) and a **Google Sheets** node (`Upsert AI Scores in Leads`) to update AI metrics in the Leads tab.
   - Add a **Code** node (`Prepare AI History Rows`) and a **Google Sheets** node (`Upsert AI Status in History`) to update tracking in the History tab.
   - Add a **Switch** node (`Route Leads by AI Tier`) branching on `aiTier` (`High`, `Medium`, `Low`).

9. **Action & Notification Layer:**
   - For the **High** branch:
     - Add an **If** node (`If Gmail Drafts Are Enabled`) and a **Gmail** node (`Create Gmail Opener Draft`) to generate personal drafts.
     - Add a **Code** node (`Build High Lead Slack Alert`), an **If** node (`If Slack Alert Is Ready`), and a **Slack** node (`Post High Leads to Slack`) to post the weekly digest. Add a **No-Op** (`Skip Slack Alert`).
   - For the **Medium** branch:
     - Add a **Code** node (`Prepare Nurture Rows`) and a **Google Sheets** node (`Upsert Nurture Leads in Sheets`) targeting the Nurture tab.
   - For the **Low** branch:
     - Add a **No-Op** node (`Keep Low Fit Leads Logged`).

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Verified Community Node Requirement | Requires installing `@apify/n8n-nodes-apify` in the n8n instance for Apify actors. |
| Google Sheets Template Requirements | Requires History, Leads, and Nurture tabs with `businessKey` initialized in cell A1 of each tab. |
| Cost & Rate Limit Estimates | Apify LSA scraper and Local Lead Audit incur usage costs; default settings cap AI usage to 25 leads per run to manage LLM expenses. |