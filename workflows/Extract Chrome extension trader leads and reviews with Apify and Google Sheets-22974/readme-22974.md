Extract Chrome extension trader leads and reviews with Apify and Google Sheets

https://n8nworkflows.xyz/workflows/extract-chrome-extension-trader-leads-and-reviews-with-apify-and-google-sheets-22974


# Extract Chrome extension trader leads and reviews with Apify and Google Sheets

### 1. Workflow Overview

This workflow automates the extraction, enrichment, and storage of Chrome extension data—including developer trader support emails, manifest permissions, user reviews, and metadata—using the Apify StoreIntel Chrome Web Store Scraper. 

The primary purpose is to supply B2B sales teams, growth operators, and market researchers with qualified leads and product intelligence extracted directly from the Chrome Web Store.

The workflow logic is divided into three distinct functional blocks:
- **1.1 Trigger and Input Initialization:** Initiates the process on a daily schedule and defines the target extensions and Apify scraping parameters.
- **1.2 Execution and Data Filtering:** Executes the scraper synchronously via the Apify API and filters the raw output to retain only valid records (`record_type` present).
- **1.3 Enrichment and Export:** Adds metadata (source, actor URL, and sync timestamp) to the records and appends or updates them in a specified Google Sheets document.

---

### 2. Block-by-Block Analysis

#### 2.1 Trigger and Input Initialization
- **Overview:** Sets up a routine schedule to run the automation daily and prepares the target configuration payload required by the Apify scraper.
- **Nodes Involved:** 
  - `Daily Morning Trigger` (Schedule Trigger)
  - `1. Configure Target Parameters` (Set / Edit Fields)
- **Node Details:**
  - **Daily Morning Trigger**
    - *Type and Technical Role:* `n8n-nodes-base.scheduleTrigger` (v1.2) - Initiates workflow execution based on a time interval.
    - *Configuration:* Configured to trigger daily at 8:00 AM (`daysInterval: 1`, `triggerAtHour: 8`).
    - *Input/Output:* No inputs; outputs a single execution trigger to `1. Configure Target Parameters`.
    - *Edge Cases/Failures:* Missed executions if the n8n instance is offline at the scheduled hour.
  - **1. Configure Target Parameters**
    - *Type and Technical Role:* `n8n-nodes-base.set` (v3.4) - Assigns static configuration variables for downstream API calls.
    - *Configuration:* Defines `actor_slug` as `storeintel~chrome-web-store-scraper` and creates a JSON string `actor_input_json` containing target extension URLs/IDs and scraping flags (`scrapeExtensionProfiles`, `scrapeReviews`, `maxReviewsPerExtension`).
    - *Input/Output:* Input from `Daily Morning Trigger`; outputs to `2. Run StoreIntel Scraper`.
    - *Edge Cases/Failures:* Malformed JSON string in `actor_input_json` will cause downstream HTTP execution errors.

#### 2.2 Execution and Data Filtering
- **Overview:** Calls the Apify API synchronously to run the scraper actor, retrieves dataset items, and removes empty or malformed records.
- **Nodes Involved:**
  - `2. Run StoreIntel Scraper (chrome-web-store-scraper)` (HTTP Request)
  - `3. Filter Valid B2B Records` (Filter)
- **Node Details:**
  - **2. Run StoreIntel Scraper (chrome-web-store-scraper)**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (v4.2) - Communicates with the external Apify API using a POST request.
    - *Configuration:* Sends a POST request to `https://api.apify.com/v2/acts/{{ $json.actor_slug }}/run-sync-get-dataset-items` with a 180-second timeout. Uses generic HTTP Header Authentication (`Authorization: Bearer <token>`) and passes `actor_input_json` as the request body.
    - *Input/Output:* Input from `1. Configure Target Parameters`; outputs scraped dataset items to `3. Filter Valid B2B Records`.
    - *Edge Cases/Failures:* Authentication errors due to expired Apify tokens, rate limiting, or execution timeouts if scraping large volumes of reviews.
  - **3. Filter Valid B2B Records**
    - *Type and Technical Role:* `n8n-nodes-base.filter` (v2.2) - Evaluates incoming items against conditional rules to drop invalid records.
    - *Configuration:* Checks that `{{ $json.record_type }}` is not empty (`notEmpty` operation with loose type validation).
    - *Input/Output:* Input from the Apify HTTP request; outputs filtered records to `4. Enrich & Map CRM Lead Fields`.
    - *Edge Cases/Failures:* If the actor schema changes and `record_type` is renamed, all records will be filtered out.

#### 2.3 Enrichment and Export
- **Overview:** Adds tracking metadata to each record and syncs the finalized dataset to Google Sheets.
- **Nodes Involved:**
  - `4. Enrich & Map CRM Lead Fields` (Set / Edit Fields)
  - `5. Save Enriched Leads to Google Sheets` (Google Sheets)
- **Node Details:**
  - **4. Enrich & Map CRM Lead Fields**
    - *Type and Technical Role:* `n8n-nodes-base.set` (v3.4) - Appends new metadata fields while retaining all original item fields (`includeOtherFields: true`).
    - *Configuration:* Adds `enrichment_source` (`storeintel/chrome-web-store-scraper`), `apify_actor_url` (`https://apify.com/storeintel/chrome-web-store-scraper`), and `synced_to_crm_at` (`{{ $now.toISO() }}`).
    - *Input/Output:* Input from `3. Filter Valid B2B Records`; outputs enriched records to `5. Save Enriched Leads to Google Sheets`.
    - *Edge Cases/Failures:* Expression evaluation issues if `$now` is unavailable.
  - **5. Save Enriched Leads to Google Sheets**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` (v4.5) - Integrates with Google Sheets to create, update, or append spreadsheet rows.
    - *Configuration:* Operates in `appendOrUpdate` mode targeting document ID `YOUR_GOOGLE_SHEET_ID` and sheet name/list `gid=0` (Leads). Uses automatic column mapping.
    - *Credentials:* Requires Google Sheets OAuth2 credentials.
    - *Input/Output:* Input from `4. Enrich & Map CRM Lead Fields`. Terminal node.
    - *Edge Cases/Failures:* API quota limits, missing spreadsheet permissions, or mismatched column schemas.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Daily Morning Trigger` | `scheduleTrigger` | Triggers the workflow daily at 8:00 AM. | None | `1. Configure Target Parameters` | |
| `1. Configure Target Parameters` | `set` | Sets actor slug and scraping parameters. | `Daily Morning Trigger` | `2. Run StoreIntel Scraper (chrome-web-store-scraper)` | ## Step 1: Configuration & Apify Credentials<br><br>1. Create a free account or sign in at [Apify Store — StoreIntel Labs](https://apify.com/storeintel/chrome-web-store-scraper).<br>2. Copy your personal API Token from **Apify Console → Settings → Integrations**.<br>3. In the **2. Run StoreIntel Scraper** node, configure the **Header Auth** credential (`Name: Authorization`, `Value: Bearer YOUR_APIFY_TOKEN`).<br>4. Customize the target URLs, slugs, or search keywords in **1. Configure Target Parameters**. |
| `2. Run StoreIntel Scraper (chrome-web-store-scraper)` | `httpRequest` | Calls Apify API to run scraper and get dataset. | `1. Configure Target Parameters` | `3. Filter Valid B2B Records` | ## Step 1: Configuration & Apify Credentials<br><br>1. Create a free account or sign in at [Apify Store — StoreIntel Labs](https://apify.com/storeintel/chrome-web-store-scraper).<br>2. Copy your personal API Token from **Apify Console → Settings → Integrations**.<br>3. In the **2. Run StoreIntel Scraper** node, configure the **Header Auth** credential (`Name: Authorization`, `Value: Bearer YOUR_APIFY_TOKEN`).<br>4. Customize the target URLs, slugs, or search keywords in **1. Configure Target Parameters**. |
| `3. Filter Valid B2B Records` | `filter` | Filters out items lacking a record type. | `2. Run StoreIntel Scraper (chrome-web-store-scraper)` | `4. Enrich & Map CRM Lead Fields` | ## Step 2: Lead Qualification & Export<br><br>- **Filter Qualified B2B Leads:** Automatically removes empty or incomplete records before writing to your CRM.<br>- **Map CRM & Outreach Fields:** Normalizes fields into a clean table schema.<br>- **Append to Google Sheets:** Connect your Google Sheets OAuth2 credential and select your destination spreadsheet (or swap this node for HubSpot, Pipedrive, Instantly, or Slack). |
| `4. Enrich & Map CRM Lead Fields` | `set` | Adds source metadata and sync timestamp. | `3. Filter Valid B2B Records` | `5. Save Enriched Leads to Google Sheets` | ## Step 2: Lead Qualification & Export<br><br>- **Filter Qualified B2B Leads:** Automatically removes empty or incomplete records before writing to your CRM.<br>- **Map CRM & Outreach Fields:** Normalizes fields into a clean table schema.<br>- **Append to Google Sheets:** Connect your Google Sheets OAuth2 credential and select your destination spreadsheet (or swap this node for HubSpot, Pipedrive, Instantly, or Slack). |
| `5. Save Enriched Leads to Google Sheets` | `googleSheets` | Appends or updates enriched leads in Sheets. | `4. Enrich & Map CRM Lead Fields` | None | ## Step 2: Lead Qualification & Export<br><br>- **Filter Qualified B2B Leads:** Automatically removes empty or incomplete records before writing to your CRM.<br>- **Map CRM & Outreach Fields:** Normalizes fields into a clean table schema.<br>- **Append to Google Sheets:** Connect your Google Sheets OAuth2 credential and select your destination spreadsheet (or swap this node for HubSpot, Pipedrive, Instantly, or Slack). |

---

### 4. Reproducing the Workflow from Scratch

1. **Create a Schedule Trigger Node:**
   - Type: `Schedule Trigger`
   - Name: `Daily Morning Trigger`
   - Configuration: Set trigger interval to `Days`, frequency `1`, hour `8`.
2. **Create a Set Node for Parameters:**
   - Type: `Edit Fields (Set)`
   - Name: `1. Configure Target Parameters`
   - Configuration: Add string assignments:
     - `actor_slug`: `storeintel~chrome-web-store-scraper`
     - `actor_input_json`: `{"extensionUrlsOrIds": ["https://chromewebstore.google.com/detail/loom-screen-recorder-sc/liecbddmkiiihnedobmlmillhodjkdmb"], "scrapeExtensionProfiles": true, "scrapeReviews": true, "maxReviewsPerExtension": 25}`
   - Connect `Daily Morning Trigger` output to this node.
3. **Create an HTTP Request Node for Apify:**
   - Type: `HTTP Request`
   - Name: `2. Run StoreIntel Scraper (chrome-web-store-scraper)`
   - Configuration:
     - Method: `POST`
     - URL: `=https://api.apify.com/v2/acts/{{ $json.actor_slug }}/run-sync-get-dataset-items`
     - Authentication: Generic Credential Type -> Header Auth (`Authorization: Bearer YOUR_APIFY_TOKEN`)
     - Headers: `Content-Type: application/json`
     - Body: Send Body (`JSON`), value `={{ $json.actor_input_json }}`
     - Options: Timeout set to `180000` ms.
   - Connect `1. Configure Target Parameters` output to this node.
4. **Create a Filter Node:**
   - Type: `Filter`
   - Name: `3. Filter Valid B2B Records`
   - Configuration:
     - Condition Type: String, Operation: `notEmpty`
     - Left Value: `={{ $json.record_type }}`
     - Right Value: *(Leave empty)*
   - Connect `2. Run StoreIntel Scraper` output to this node.
5. **Create an Enrichment Set Node:**
   - Type: `Edit Fields (Set)`
   - Name: `4. Enrich & Map CRM Lead Fields`
   - Configuration:
     - Enable `Include Other Fields`
     - Add assignments:
       - `enrichment_source`: `storeintel/chrome-web-store-scraper` (String)
       - `apify_actor_url`: `https://apify.com/storeintel/chrome-web-store-scraper` (String)
       - `synced_to_crm_at`: `={{ $now.toISO() }}` (String)
   - Connect `3. Filter Valid B2B Records` output to this node.
6. **Create a Google Sheets Node:**
   - Type: `Google Sheets`
   - Name: `5. Save Enriched Leads to Google Sheets`
   - Configuration:
     - Operation: `Append or Update`
     - Document ID: Enter your target Google Sheet ID (`YOUR_GOOGLE_SHEET_ID`)
     - Sheet Name: Select list mode, destination sheet name/gid (e.g., `gid=0` / `Leads`)
     - Credential: Connect Google Sheets OAuth2.
   - Connect `4. Enrich & Map CRM Lead Fields` output to this node.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| **Workflow Overview & Use Case Sticky Note** | Explains the target audience (B2B sales agencies, RevOps teams, market researchers) and links to the main [Chrome Web Store Scraper](https://apify.com/storeintel/chrome-web-store-scraper). |
| **Pre-Built Specialized Apify Tasks** | Links to [Chrome Extension Developer Email, Trader Address & SaaS Leads Scraper](https://apify.com/storeintel/chrome-extension-developer-email-trader-lead-scraper), [Chrome Extension User Reviews, Bug Reports & Churn Leads Scraper](https://apify.com/storeintel/chrome-extension-reviews-bug-churn-scraper), and [Chrome Extension Manifest V3 Permissions & Security Auditor](https://apify.com/storeintel/chrome-extension-manifest-permissions-security-auditor). |
| **Setup Instructions Sticky Note** | Outlines instructions for retrieving personal API tokens from **Apify Console → Settings → Integrations** and configuring the HTTP Header Auth credential. |