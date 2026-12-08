Audit website SEO, llms.txt, and trends gaps with Apify, OpenAI and Gmail

https://n8nworkflows.xyz/workflows/audit-website-seo--llms-txt--and-trends-gaps-with-apify--openai-and-gmail-22887


# Audit website SEO, llms.txt, and trends gaps with Apify, OpenAI and Gmail

### 1. Workflow Overview

This workflow automates comprehensive SEO, technical, and AI readiness audits for websites listed in Google Sheets. It executes every 6 hours or upon manual trigger, processing websites in controlled batches while preventing overlapping executions through status locking. The system evaluates sites across four key pillars: Technical SEO, AI search readiness (`/llms.txt` and crawler rules), security and DMARC posture, and Google Trends search coverage gaps. Websites failing to meet performance thresholds receive an AI-generated remediation brief tailored to their CMS, alongside a draft email prepared in Gmail and all findings synchronized back to Google Sheets.

The logical execution is grouped into the following functional blocks:
- **1.1 Input Reception & Configuration:** Initializes execution triggers and establishes global strategy parameters, audit limits, and sender configurations.
- **1.2 Queue Management & Concurrency Lock:** Reads the master Google Sheet, filters pending or stale domains based on a 7-day TTL, and locks active batches as "Auditing".
- **1.3 Primary Crawl & Keyword Extraction:** Executes the Apify Broken Link Checker and `/llms.txt` Auditor, handles unreachable domains, and automatically derives seed keywords from root page titles if none are explicitly provided.
- **1.4 Parallel Enrichment & Market Trends:** Evaluates target domains concurrently using Apify tech stack/DNS enrichers and Google Trends breakout query scrapers, merging the resulting data streams.
- **1.5 Health Scoring & Content-Gap Analysis:** Computes a deterministic 0–100 score across four pillars and compares Google Trends breakout queries against sitemap URLs to surface content gaps.
- **1.6 AI Remediation & Gmail Drafting:** Routes low-scoring websites to OpenAI (`gpt-4o-mini`) to generate CMS-specific redirect patches, crawler rules, and content briefs, appending a ready-to-deploy `/llms.txt` file and creating a Gmail draft.
- **1.7 Persistence & Results Synchronization:** Updates Google Sheets with all 38 audit columns, scores, tech stacks, and tracking statuses.

---

### 2. Block-by-Block Analysis

---

#### Block 1.1: Input Reception & Configuration
- **Overview:** Establishes the execution entry point (manual or scheduled) and centralizes configuration rules, score thresholds, and batch parameters.
- **Nodes Involved:** `Start Audit Manually`, `Run Every 6 Hours`, `Set Audit Strategy Config`
- **Node Details:**
  - **Start Audit Manually**
    - *Type & Role:* `n8n-nodes-base.manualTrigger` — Provides a manual execution trigger.
    - *Configuration:* Default settings.
    - *Input/Output:* Output connects to `Set Audit Strategy Config`.
    - *Edge Cases:* None.
  - **Run Every 6 Hours**
    - *Type & Role:* `n8n-nodes-base.scheduleTrigger` — Automates execution on a 6-hour interval.
    - *Configuration:* Interval set to every 6 hours.
    - *Input/Output:* Output connects to `Set Audit Strategy Config`.
    - *Edge Cases:* None.
  - **Set Audit Strategy Config**
    - *Type & Role:* `n8n-nodes-base.set` — Centralizes configuration variables for downstream nodes.
    - *Configuration:* Assigns variables including `senderName`, `projectOwnerEmail`, `reportGoal`, `optOutFooter`, `defaultGeo` (US), `maxPagesPerSite` (5), `maxLinksPerSite` (150), `fixScoreThreshold` (80), `criticalScoreThreshold` (60), `batchSize` (5), `reAuditAfterDays` (7), and `maxRetries` (3).
    - *Input/Output:* Inputs from triggers; output connects to `Read Websites from Sheets`.
    - *Edge Cases:* If `senderName` remains set to `YOUR_NAME_OR_TEAM`, OpenAI and Gmail draft creation steps are bypassed.

---

#### Block 1.2: Queue Management & Concurrency Lock
- **Overview:** Reads the master Google Sheet, filters out locked or recently audited rows, selects a bounded batch, and updates their status to "Auditing" to prevent parallel collisions.
- **Nodes Involved:** `Read Websites from Sheets`, `Batch Pending and Stale Websites`, `Lock Batch as Auditing in Sheets`
- **Node Details:**
  - **Read Websites from Sheets**
    - *Type & Role:* `n8n-nodes-base.googleSheets` — Retrieves website rows from the target spreadsheet tab.
    - *Configuration:* Reads from document `SEO & AI Search Audit Pipeline`, sheet `Websites`.
    - *Input/Output:* Input from `Set Audit Strategy Config`; output connects to `Batch Pending and Stale Websites`.
    - *Credentials:* Google Sheets OAuth2.
    - *Edge Cases:* API rate limits or invalid document references will cause execution failure.
  - **Batch Pending and Stale Websites**
    - *Type & Role:* `n8n-nodes-base.code` — JavaScript snippet implementing queue prioritization, TTL expiration checks (7 days), retry bounding, and batch sizing.
    - *Configuration:* Reads configuration variables and filters row items into a processing queue.
    - *Input/Output:* Input from Google Sheets; output connects to `Lock Batch as Auditing in Sheets`.
    - *Edge Cases:* Empty input lists terminate execution gracefully.
  - **Lock Batch as Auditing in Sheets**
    - *Type & Role:* `n8n-nodes-base.googleSheets` — Updates the selected batch status in Google Sheets to "Auditing".
    - *Configuration:* Operation set to `appendOrUpdate`, matching on column `Website`.
    - *Input/Output:* Input from batch code node; output connects to `Crawl Broken Links and Sitemaps`.
    - *Credentials:* Google Sheets OAuth2.
    - *Edge Cases:* Concurrent sheet modifications may result in conflict errors if write permissions fail.

---

#### Block 1.3: Primary Crawl & Keyword Extraction
- **Overview:** Executes the Apify broken link, sitemap, and AI bot crawler, handles errors or unreachable states, and extracts seed topics if target keywords are missing.
- **Nodes Involved:** `Crawl Broken Links and Sitemaps`, `Reconcile Crawl and Seed Keywords`, `If Website Is Reachable`, `Save Retry Status to Sheets`
- **Node Details:**
  - **Crawl Broken Links and Sitemaps**
    - *Type & Role:* `n8n-nodes-base.httpRequest` — Invokes the Apify Actor `xenikii/broken-link-sitemap-llms-txt-auditor`.
    - *Configuration:* POST request with a 290-second timeout, `maxPagesPerSite`, `maxLinksPerSite`, and options for external link checking, sitemap extraction, and `/llms.txt` generation.
    - *Input/Output:* Input from concurrency lock; output connects to `Reconcile Crawl and Seed Keywords`.
    - *Credentials:* HTTP Header Auth (`Authorization: Bearer YOUR_APIFY_API_TOKEN`).
    - *Edge Cases:* Timeouts or actor failures are caught via `onError: continueRegularOutput` with retry logic enabled (max 2 tries).
  - **Reconcile Crawl and Seed Keywords**
    - *Type & Role:* `n8n-nodes-base.code` — JavaScript snippet reconciling crawler results against metadata and deriving seed keywords from root page titles or H1 headers when blank.
    - *Configuration:* Evaluates reachability and computes retry counts.
    - *Input/Output:* Input from Apify crawl; output connects to `If Website Is Reachable`.
    - *Edge Cases:* Malformed crawler payloads default to fallback domain parsing.
  - **If Website Is Reachable**
    - *Type & Role:* `n8n-nodes-base.if` — Routes reachable websites forward or diverts unreachable domains to retry tracking.
    - *Configuration:* Condition checks `{{ $json.isReachable }}` equals `true`.
    - *Input/Output:* Input from reconciliation code; true branch connects to parallel enrichment nodes (`Enrich CMS Stack and DMARC`, `Fetch Google Trends Breakouts`), false branch connects to `Save Retry Status to Sheets`.
    - *Edge Cases:* None.
  - **Save Retry Status to Sheets**
    - *Type & Role:* `n8n-nodes-base.googleSheets` — Writes unreachable or failed retry states back to Google Sheets.
    - *Configuration:* Operation set to `appendOrUpdate`, matching on `Website`.
    - *Input/Output:* Input from false branch of `If Website Is Reachable`.
    - *Credentials:* Google Sheets OAuth2.
    - *Edge Cases:* Sheet update failures.

---

#### Block 1.4: Parallel Enrichment & Market Trends
- **Overview:** Evaluates reachable domains concurrently to detect tech stacks, hosting providers, DNS/DMARC posture, and Google Trends breakout queries, then merges the streams.
- **Nodes Involved:** `Enrich CMS Stack and DMARC`, `Fetch Google Trends Breakouts`, `Merge Tech Stack and Trends`
- **Node Details:**
  - **Enrich CMS Stack and DMARC**
    - *Type & Role:* `n8n-nodes-base.httpRequest` — Invokes the Apify Actor `xenikii/company-domain-tech-stack-enricher`.
    - *Configuration:* POST request with a 290-second timeout, extracting technologies, contact emails, DNS, SPF, and DMARC data.
    - *Input/Output:* Input from reachable branch; output connects to `Merge Tech Stack and Trends` (Input 0).
    - *Credentials:* HTTP Header Auth (`Authorization: Bearer YOUR_APIFY_API_TOKEN`).
    - *Edge Cases:* Handled via `onError: continueRegularOutput` and retry settings.
  - **Fetch Google Trends Breakouts**
    - *Type & Role:* `n8n-nodes-base.httpRequest` — Invokes the Apify Actor `xenikii/google-trends-scraper`.
    - *Configuration:* POST request in explore mode using seed keywords, geographic filters, and 12-month timeframes.
    - *Input/Output:* Input from reachable branch; output connects to `Merge Tech Stack and Trends` (Input 1).
    - *Credentials:* HTTP Header Auth (`Authorization: Bearer YOUR_APIFY_API_TOKEN`).
    - *Edge Cases:* Handled via `onError: continueRegularOutput`.
  - **Merge Tech Stack and Trends**
    - *Type & Role:* `n8n-nodes-base.merge` — Combines parallel enrichment and trends data streams.
    - *Configuration:* Mode set to `append`.
    - *Input/Output:* Inputs from both Apify enrichment nodes; output connects to `Score Health and Sitemap Gaps`.
    - *Edge Cases:* Asynchronous stream arrival timing handled by n8n merge execution rules.

---

#### Block 1.5: Health Scoring & Content-Gap Analysis
- **Overview:** Computes a deterministic 0–100 health score across four pillars (Technical SEO, AI Search, Security/DMARC, Trend Coverage) and compares Google Trends breakout queries against sitemap URLs.
- **Nodes Involved:** `Score Health and Sitemap Gaps`, `If Score Below Fix Threshold`
- **Node Details:**
  - **Score Health and Sitemap Gaps**
    - *Type & Role:* `n8n-nodes-base.code` — JavaScript scoring engine calculating pillar points, detecting CMS platforms, evaluating broken link counts, selecting primary contact emails, and formatting output properties across 38 columns.
    - *Configuration:* Uses configurable score thresholds and evaluation logic.
    - *Input/Output:* Input from `Merge Tech Stack and Trends`; output connects to `If Score Below Fix Threshold`.
    - *Edge Cases:* Missing metric properties default to safe numerical fallbacks.
  - **If Score Below Fix Threshold**
    - *Type & Role:* `n8n-nodes-base.if` — Determines whether a site requires remediation briefs and draft creation.
    - *Configuration:* Evaluates `{{ $json._canDraftReport }}` equals `true`.
    - *Input/Output:* Input from scoring code; true branch connects to `Draft CMS Fix Plan with OpenAI`, false branch connects directly to `Update Audit Results in Sheets`.
    - *Edge Cases:* None.

---

#### Block 1.6: AI Remediation & Gmail Drafting
- **Overview:** Generates CMS-specific remediation briefs and crawler configurations using OpenAI, appends generated `/llms.txt` files, and creates Gmail drafts when valid contact emails exist.
- **Nodes Involved:** `Draft CMS Fix Plan with OpenAI`, `Attach Fix Plan and Llms Txt`, `If Valid Contact Email Exists`, `Create Fix Report Draft in Gmail`, `Confirm Gmail Draft Status`
- **Node Details:**
  - **Draft CMS Fix Plan with OpenAI**
    - *Type & Role:* `@n8n/n8n-nodes-langchain.openAi` — Interacts with OpenAI (`gpt-4o-mini`) to generate technical remediation briefs.
    - *Configuration:* System and user prompts specifying technical SEO architect persona, structured output constraints, and CMS-specific instructions. Temperature set to 0.25.
    - *Input/Output:* Input from true branch of score check; output connects to `Attach Fix Plan and Llms Txt`.
    - *Credentials:* OpenAI API.
    - *Edge Cases:* API errors or rate limits handled via `onError: continueRegularOutput`.
  - **Attach Fix Plan and Llms Txt**
    - *Type & Role:* `n8n-nodes-base.code` — JavaScript snippet parsing OpenAI output, extracting email subjects and body text, appending generated `/llms.txt` code previews and opt-out footers.
    - *Configuration:* String manipulation and payload assembly.
    - *Input/Output:* Input from OpenAI; output connects to `If Valid Contact Email Exists`.
    - *Edge Cases:* Malformed AI output handled with fallback subject/body generation.
  - **If Valid Contact Email Exists**
    - *Type & Role:* `n8n-nodes-base.if` — Validates recipient email presence and status before creating a Gmail draft.
    - *Configuration:* Condition checks valid primary contact email, report body presence, and `Alert_Status === 'New'`.
    - *Input/Output:* Input from attach code; true branch connects to `Create Fix Report Draft in Gmail`, false branch connects to `Update Audit Results in Sheets`.
    - *Edge Cases:* Missing recipient addresses bypass drafting.
  - **Create Fix Report Draft in Gmail**
    - *Type & Role:* `n8n-nodes-base.gmail` — Creates a Gmail draft containing the remediation report.
    - *Configuration:* Resource set to `draft`, using dynamic expressions for recipient, subject, and message body.
    - *Input/Output:* Input from true branch of email check; output connects to `Confirm Gmail Draft Status`.
    - *Credentials:* Gmail OAuth2.
    - *Edge Cases:* Authentication expiration or API errors caught via `onError: continueRegularOutput`.
  - **Confirm Gmail Draft Status**
    - *Type & Role:* `n8n-nodes-base.code` — Confirms successful draft creation and updates alert status flags (`Drafted`).
    - *Configuration:* Validates draft ID presence in Gmail response.
    - *Input/Output:* Input from Gmail; output connects to `Update Audit Results in Sheets`.
    - *Edge Cases:* Missing draft IDs revert status to `New`.

---

#### Block 1.7: Results Synchronization
- **Overview:** Synchronizes all audit scores, metrics, tech stacks, tracking statuses, and AI report payloads back to the master Google Sheet.
- **Nodes Involved:** `Update Audit Results in Sheets`
- **Node Details:**
  - **Update Audit Results in Sheets**
    - *Type & Role:* `n8n-nodes-base.googleSheets` — Writes processed audit records back to Google Sheets.
    - *Configuration:* Operation set to `appendOrUpdate`, matching on column `Website`.
    - *Input/Output:* Multiple incoming connections from previous validation, scoring, and drafting branches; terminal node.
    - *Credentials:* Google Sheets OAuth2.
    - *Edge Cases:* Spreadsheet write conflicts or network timeouts.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Start Audit Manually | `n8n-nodes-base.manualTrigger` | Provides a manual execution trigger. | None | Set Audit Strategy Config | Trigger and configure audit |
| Run Every 6 Hours | `n8n-nodes-base.scheduleTrigger` | Automates execution on a 6-hour interval. | None | Set Audit Strategy Config | Trigger and configure audit |
| Set Audit Strategy Config | `n8n-nodes-base.set` | Centralizes configuration variables. | Start Audit Manually, Run Every 6 Hours | Read Websites from Sheets | Trigger and configure audit |
| Read Websites from Sheets | `n8n-nodes-base.googleSheets` | Retrieves website rows from the spreadsheet. | Set Audit Strategy Config | Batch Pending and Stale Websites | Queue and lock websites in Sheets |
| Batch Pending and Stale Websites | `n8n-nodes-base.code` | Filters and prioritizes pending or stale rows. | Read Websites from Sheets | Lock Batch as Auditing in Sheets | Queue and lock websites in Sheets |
| Lock Batch as Auditing in Sheets | `n8n-nodes-base.googleSheets` | Locks active batch status in Google Sheets. | Batch Pending and Stale Websites | Crawl Broken Links and Sitemaps | Queue and lock websites in Sheets |
| Crawl Broken Links and Sitemaps | `n8n-nodes-base.httpRequest` | Invokes Apify broken link and sitemap crawler. | Lock Batch as Auditing in Sheets | Reconcile Crawl and Seed Keywords | Crawl broken links and llms.txt |
| Reconcile Crawl and Seed Keywords | `n8n-nodes-base.code` | Reconciles crawl results and derives keywords. | Crawl Broken Links and Sitemaps | If Website Is Reachable | Crawl broken links and llms.txt |
| If Website Is Reachable | `n8n-nodes-base.if` | Routes reachable sites or logs unreachable retries. | Reconcile Crawl and Seed Keywords | Enrich CMS Stack and DMARC, Fetch Google Trends Breakouts, Save Retry Status to Sheets | Crawl broken links and llms.txt |
| Save Retry Status to Sheets | `n8n-nodes-base.googleSheets` | Logs unreachable retry states in Sheets. | If Website Is Reachable | None | Crawl broken links and llms.txt |
| Enrich CMS Stack and DMARC | `n8n-nodes-base.httpRequest` | Invokes Apify tech stack and DMARC enricher. | If Website Is Reachable | Merge Tech Stack and Trends | Enrich tech stack and Google Trends |
| Fetch Google Trends Breakouts | `n8n-nodes-base.httpRequest` | Invokes Apify Google Trends scraper. | If Website Is Reachable | Merge Tech Stack and Trends | Enrich tech stack and Google Trends |
| Merge Tech Stack and Trends | `n8n-nodes-base.merge` | Merges tech stack and trends data streams. | Enrich CMS Stack and DMARC, Fetch Google Trends Breakouts | Score Health and Sitemap Gaps | Enrich tech stack and Google Trends |
| Score Health and Sitemap Gaps | `n8n-nodes-base.code` | Computes 4-pillar health scores and content gaps. | Merge Tech Stack and Trends | If Score Below Fix Threshold | Score health and sitemap trend gaps |
| If Score Below Fix Threshold | `n8n-nodes-base.if` | Routes low-scoring sites for AI remediation. | Score Health and Sitemap Gaps | Draft CMS Fix Plan with OpenAI, Update Audit Results in Sheets | Score health and sitemap trend gaps |
| Draft CMS Fix Plan with OpenAI | `@n8n/n8n-nodes-langchain.openAi` | Generates technical remediation brief with OpenAI. | If Score Below Fix Threshold | Attach Fix Plan and Llms Txt | Draft CMS fix plan with OpenAI |
| Attach Fix Plan and Llms Txt | `n8n-nodes-base.code` | Parses AI output and attaches `/llms.txt` code. | Draft CMS Fix Plan with OpenAI | If Valid Contact Email Exists | Draft CMS fix plan with OpenAI |
| If Valid Contact Email Exists | `n8n-nodes-base.if` | Validates recipient email before drafting. | Attach Fix Plan and Llms Txt | Create Fix Report Draft in Gmail, Update Audit Results in Sheets | Create Gmail draft and sync Sheets |
| Create Fix Report Draft in Gmail | `n8n-nodes-base.gmail` | Creates Gmail remediation draft. | If Valid Contact Email Exists | Confirm Gmail Draft Status | Create Gmail draft and sync Sheets |
| Confirm Gmail Draft Status | `n8n-nodes-base.code` | Confirms draft creation and sets status flags. | Create Fix Report Draft in Gmail | Update Audit Results in Sheets | Create Gmail draft and sync Sheets |
| Update Audit Results in Sheets | `n8n-nodes-base.googleSheets` | Synchronizes all audit metrics back to Sheets. | If Score Below Fix Threshold, If Valid Contact Email Exists, Confirm Gmail Draft Status | None | Create Gmail draft and sync Sheets |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually in n8n:

1. **Setup Triggers & Configuration:**
   - Create a **Manual Trigger** node (`Start Audit Manually`).
   - Create a **Schedule Trigger** node (`Run Every 6 Hours`) configured with an interval of `6` hours.
   - Create a **Set** node (`Set Audit Strategy Config`). Add string assignments for `senderName` (`YOUR_NAME_OR_TEAM`), `projectOwnerEmail` (`""`), `reportGoal`, `optOutFooter`, `defaultGeo` (`US`), and number assignments for `maxPagesPerSite` (`5`), `maxLinksPerSite` (`150`), `fixScoreThreshold` (`80`), `criticalScoreThreshold` (`60`), `batchSize` (`5`), `reAuditAfterDays` (`7`), and `maxRetries` (`3`). Connect both triggers to this node.

2. **Setup Google Sheets Queue Integration:**
   - Create a **Google Sheets** node (`Read Websites from Sheets`). Connect your Google Sheets OAuth2 credential. Select document `SEO & AI Search Audit Pipeline` and sheet `Websites`. Connect input from `Set Audit Strategy Config`.
   - Create a **Code** node (`Batch Pending and Stale Websites`). Paste the JavaScript logic for batch filtering, TTL expiration (7 days), and status locking. Connect input from `Read Websites from Sheets`.
   - Create a **Google Sheets** node (`Lock Batch as Auditing in Sheets`). Set operation to `appendOrUpdate`, matching on `Website`. Connect input from batch code node.

3. **Setup Apify Crawler & Reconciliation:**
   - Create an **HTTP Request** node (`Crawl Broken Links and Sitemaps`). Set method to `POST`, URL to `https://api.apify.com/v2/acts/xenikii~broken-link-sitemap-llms-txt-auditor/run-sync-get-dataset-items`, timeout to `290000ms`, and attach generic HTTP Header Auth credential (`Authorization: Bearer YOUR_APIFY_API_TOKEN`). Configure JSON body with pagination and auditing parameters.
   - Create a **Code** node (`Reconcile Crawl and Seed Keywords`) to process crawler payloads and derive seed keywords.
   - Create an **If** node (`If Website Is Reachable`) evaluating `{{ $json.isReachable }}` equals `true`.
   - Create a **Google Sheets** node (`Save Retry Status to Sheets`) with operation `appendOrUpdate` matching on `Website` for the false branch.

4. **Setup Parallel Enrichment & Merging:**
   - Create an **HTTP Request** node (`Enrich CMS Stack and DMARC`) using Apify Actor `xenikii~company-domain-tech-stack-enricher` with HTTP Header Auth.
   - Create an **HTTP Request** node (`Fetch Google Trends Breakouts`) using Apify Actor `xenikii~google-trends-scraper` with HTTP Header Auth.
   - Create a **Merge** node (`Merge Tech Stack and Trends`) set to `append` mode, connecting both Apify HTTP Request nodes as inputs.

5. **Setup Health Scoring & AI Remediation:**
   - Create a **Code** node (`Score Health and Sitemap Gaps`) to compute pillar scores (0–100), evaluate sitemap gaps, and format properties.
   - Create an **If** node (`If Score Below Fix Threshold`) checking `{{ $json._canDraftReport }}` equals `true`.
   - Create an **OpenAI** node (`Draft CMS Fix Plan with OpenAI`). Connect your OpenAI API credential, select model `gpt-4o-mini`, set temperature to `0.25`, and configure system/user prompt messages.
   - Create a **Code** node (`Attach Fix Plan and Llms Txt`) to parse AI output, format subjects, and append `/llms.txt` previews.

6. **Setup Gmail Drafting & Final Synchronization:**
   - Create an **If** node (`If Valid Contact Email Exists`) validating recipient addresses and draft status.
   - Create a **Gmail** node (`Create Fix Report Draft in Gmail`). Connect Gmail OAuth2 credential, set resource to `draft`, and configure recipient, subject, and message expressions.
   - Create a **Code** node (`Confirm Gmail Draft Status`) to verify draft creation success.
   - Create a **Google Sheets** node (`Update Audit Results in Sheets`) with operation `appendOrUpdate` matching on `Website` as the terminal synchronization point.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Apify Actor: Broken Link Checker, Sitemap & AI SEO (llms.txt) Auditor | https://apify.com/xenikii/broken-link-sitemap-llms-txt-auditor |
| Apify Actor: Company Domain, Tech Stack & MX/DNS Enricher | https://apify.com/xenikii/company-domain-tech-stack-enricher |
| Apify Actor: Google Trends API, Breakout Keywords & Comparison Scraper | https://apify.com/xenikii/google-trends-scraper |
| Google Sheet Template Header Row Setup | A1:AL1 via Data -> Split text to columns using: Website,Target_Keyword,Geo,Owner_Email,Domain,Final_URL,Status,Retry_Count,Health_Tier,Overall_Health_Score,Tech_SEO_Score,AI_Search_Score,Security_DMARC_Score,Trend_Coverage_Score,Score_Breakdown,Pages_Audited,Links_Checked,Broken_Links_Count,Bot_Protected_Links,Broken_Links_Top5,Sitemap_Found,Sitemap_URLs_Count,Llms_Txt_Published,Blocked_AI_Bots,OnPage_Issues,CMS_Platform,Tech_Stack,Hosting_And_DNS,Email_And_DMARC,Search_Trend_Direction,Uncovered_Breakout_Queries,Semantic_Knowledge_Topics,Primary_Contact_Email,Alert_Status,Generated_Llms_Txt,AI_Report_Subject,AI_Report_Body,Last_Audited_At |