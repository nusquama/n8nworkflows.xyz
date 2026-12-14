Find high-churn WordPress plugins with Apify and log leads in Google Sheets

https://n8nworkflows.xyz/workflows/find-high-churn-wordpress-plugins-with-apify-and-log-leads-in-google-sheets-22981


# Find high-churn WordPress plugins with Apify and log leads in Google Sheets

### 1. Workflow Overview

This workflow automates the daily extraction and analysis of WordPress.org plugin data and 1-star user reviews using Apify, and synchronizes the enriched lead records into Google Sheets. It is designed for B2B sales teams, RevOps professionals, and market researchers looking to identify high-churn plugins, unhappy customers, or specific integration opportunities within the WordPress ecosystem.

The workflow logic is divided into the following sequential blocks:
- **1.1 Schedule & Configuration:** Triggers the automation on a daily schedule and defines the target parameters and Apify actor inputs.
- **1.2 Data Extraction & Filtering:** Executes the Apify scraper via an HTTP request and filters out invalid or empty records.
- **1.3 Enrichment & Export:** Appends metadata to the scraped records and logs them into Google Sheets.

---

### 2. Block-by-Block Analysis

#### 2.1 Schedule & Configuration
- **Overview:** This block establishes the execution schedule and initializes the targeting configuration for the Apify scraper.
- **Nodes Involved:** 
  - `Daily Morning Trigger`
  - `1. Configure Target Parameters`

##### Node Details: Daily Morning Trigger
- **Type & Technical Role:** `n8n-nodes-base.scheduleTrigger` (v1.2) - Initiates the workflow automatically on a fixed time interval.
- **Configuration Choices:** Configured to run every day at 8:00 AM (`daysInterval: 1`, `triggerAtHour: 8`).
- **Input/Output Connections:** No inputs; outputs to `1. Configure Target Parameters`.
- **Edge Cases / Potential Failures:** Missed executions if the n8n instance is offline at the scheduled hour.

##### Node Details: 1. Configure Target Parameters
- **Type & Technical Role:** `n8n-nodes-base.set` (v3.4) - Sets workflow variables and payload strings for the downstream HTTP request.
- **Configuration Choices:** Defines two string variables: `actor_slug` (`storeintel~wordpress-plugin-directory-scraper`) and `actor_input_json` (containing target slugs like `woocommerce` and `elementor`, review scraping flags, max reviews, and a 1-star rating filter).
- **Input/Output Connections:** Input from `Daily Morning Trigger`; output to `2. Run StoreIntel Scraper (wordpress-plugin-directory-scraper)`.

---

#### 2.2 Data Extraction & Filtering
- **Overview:** This block communicates with the Apify API to execute the actor synchronously, retrieves the dataset items, and validates the output records.
- **Nodes Involved:**
  - `2. Run StoreIntel Scraper (wordpress-plugin-directory-scraper)`
  - `3. Filter Valid B2B Records`

##### Node Details: 2. Run StoreIntel Scraper (wordpress-plugin-directory-scraper)
- **Type & Technical Role:** `n8n-nodes-base.httpRequest` (v4.2) - Executes an external API call to run the Apify actor and fetch dataset results.
- **Configuration Choices:** Uses a POST request to `https://api.apify.com/v2/acts/{{ $json.actor_slug }}/run-sync-get-dataset-items` with a 3-minute timeout (`180000ms`). Passes the JSON body from the previous node and sets an HTTP Header Authorization token.
- **Key Expressions:** URL dynamically uses `{{ $json.actor_slug }}`; body evaluates `{{ $json.actor_input_json }}`.
- **Input/Output Connections:** Input from `1. Configure Target Parameters`; output to `3. Filter Valid B2B Records`.
- **Credentials Required:** `httpHeaderAuth` (`Apify API Bearer Token`).
- **Edge Cases / Potential Failures:** API timeouts on large datasets, rate-limiting by Apify, or invalid Bearer tokens resulting in 401 Unauthorized errors.

##### Node Details: 3. Filter Valid B2B Records
- **Type & Technical Role:** `n8n-nodes-base.filter` (v2.2) - Filters incoming dataset items to ensure data quality before CRM insertion.
- **Configuration Choices:** Checks that the `record_type` field is not empty.
- **Key Expressions:** Left value: `={{ $json.record_type }}`, Operator: `notEmpty`.
- **Input/Output Connections:** Input from `2. Run StoreIntel Scraper (wordpress-plugin-directory-scraper)`; output to `4. Enrich & Map CRM Lead Fields`.

---

#### 2.3 Enrichment & Export
- **Overview:** Adds tracking metadata to each record and saves the finalized dataset to a Google Sheets document.
- **Nodes Involved:**
  - `4. Enrich & Map CRM Lead Fields`
  - `5. Save Enriched Leads to Google Sheets`

##### Node Details: 4. Enrich & Map CRM Lead Fields
- **Type & Technical Role:** `n8n-nodes-base.set` (v3.4) - Appends custom metadata fields while retaining all original scraped data (`includeOtherFields: true`).
- **Configuration Choices:** Assigns `enrichment_source`, `apify_actor_url`, and `synced_to_crm_at` timestamp.
- **Key Expressions:** `synced_to_crm_at` evaluates `={{ $now.toISO() }}`.
- **Input/Output Connections:** Input from `3. Filter Valid B2B Records`; output to `5. Save Enriched Leads to Google Sheets`.

##### Node Details: 5. Save Enriched Leads to Google Sheets
- **Type & Technical Role:** `n8n-nodes-base.googleSheets` (v4.5) - Appends or updates rows inside a Google Spreadsheet.
- **Configuration Choices:** Operation set to `appendOrUpdate` using automatic column mapping (`autoMapInputData`). Destination sheet is targeted via Sheet ID and Worksheet GID.
- **Input/Output Connections:** Input from `4. Enrich & Map CRM Lead Fields`; no downstream outputs.
- **Credentials Required:** Google Sheets OAuth2 credentials.
- **Edge Cases / Potential Failures:** Invalid Sheet ID, permission issues on the target Google Drive account, or schema mismatches.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Daily Morning Trigger` | `scheduleTrigger` | Triggers the workflow daily at 8:00 AM. | None | `1. Configure Target Parameters` | |
| `1. Configure Target Parameters` | `set` | Defines Apify actor slug and scraper input payload. | `Daily Morning Trigger` | `2. Run StoreIntel Scraper` | ## Find WordPress & WooCommerce Plugins with High Active Installs & 1-Star Churn Reviews<br><br>**Actor:** [WordPress Plugin Directory Scraper](https://apify.com/storeintel/wordpress-plugin-directory-scraper)<br><br>Query official WordPress.org Plugin API for active installs, support resolution rates, compatibility, and 1-star user reviews. |
| `2. Run StoreIntel Scraper (wordpress-plugin-directory-scraper)` | `httpRequest` | Calls Apify API to run scraper and return dataset items. | `1. Configure Target Parameters` | `3. Filter Valid B2B Records` | ## Find WordPress & WooCommerce Plugins with High Active Installs & 1-Star Churn Reviews<br><br>**Actor:** [WordPress Plugin Directory Scraper](https://apify.com/storeintel/wordpress-plugin-directory-scraper)<br><br>Query official WordPress.org Plugin API for active installs, support resolution rates, compatibility, and 1-star user reviews. |
| `3. Filter Valid B2B Records` | `filter` | Removes items lacking a valid `record_type`. | `2. Run StoreIntel Scraper` | `4. Enrich & Map CRM Lead Fields` | ## Step 2: Lead Qualification & Export<br><br>- **Filter Qualified B2B Leads:** Automatically removes empty or incomplete records before writing to your CRM.<br>- **Map CRM & Outreach Fields:** Normalizes fields into a clean table schema.<br>- **Append to Google Sheets:** Connect your Google Sheets OAuth2 credential and select your destination spreadsheet. |
| `4. Enrich & Map CRM Lead Fields` | `set` | Adds source metadata and current ISO timestamp. | `3. Filter Valid B2B Records` | `5. Save Enriched Leads to Google Sheets` | ## Step 2: Lead Qualification & Export<br><br>- **Filter Qualified B2B Leads:** Automatically removes empty or incomplete records before writing to your CRM.<br>- **Map CRM & Outreach Fields:** Normalizes fields into a clean table schema.<br>- **Append to Google Sheets:** Connect your Google Sheets OAuth2 credential and select your destination spreadsheet. |
| `5. Save Enriched Leads to Google Sheets` | `googleSheets` | Appends or updates enriched leads in Google Sheets. | `4. Enrich & Map CRM Lead Fields` | None | ## Step 2: Lead Qualification & Export<br><br>- **Filter Qualified B2B Leads:** Automatically removes empty or incomplete records before writing to your CRM.<br>- **Map CRM & Outreach Fields:** Normalizes fields into a clean table schema.<br>- **Append to Google Sheets:** Connect your Google Sheets OAuth2 credential and select your destination spreadsheet. |

---

### 4. Reproducing the Workflow from Scratch

1. **Create a new workflow** in n8n.
2. **Add a Schedule Trigger node** (`Daily Morning Trigger`):
   - Set interval to **Days**, frequency to `1`, and hour to `8`.
3. **Add a Set node** (`1. Configure Target Parameters`):
   - Connect `Daily Morning Trigger` to this node.
   - Add string assignment `actor_slug`: `storeintel~wordpress-plugin-directory-scraper`.
   - Add string assignment `actor_input_json`: `{"pluginSlugsOrUrls": ["woocommerce", "elementor"], "scrapePluginProfiles": true, "scrapeReviews": true, "maxReviewsPerPlugin": 25, "reviewRatingFilter": 1}`.
4. **Add an HTTP Request node** (`2. Run StoreIntel Scraper (wordpress-plugin-directory-scraper)`):
   - Connect `1. Configure Target Parameters` to this node.
   - Set **Method** to `POST`.
   - Set **URL** to `https://api.apify.com/v2/acts/{{ $json.actor_slug }}/run-sync-get-dataset-items`.
   - Set **Authentication** to **Generic Credential Type** -> **HTTP Header Auth**.
   - Configure Header Auth credential with `Name: Authorization`, `Value: Bearer YOUR_APIFY_TOKEN`.
   - Add header: `Content-Type: application/json`.
   - Set **Body** to JSON and value to `={{ $json.actor_input_json }}`.
   - Under Options, set **Timeout** to `180000`.
5. **Add a Filter node** (`3. Filter Valid B2B Records`):
   - Connect `2. Run StoreIntel Scraper...` to this node.
   - Set condition: Left Value `={{ $json.record_type }}`, Operator `Is Not Empty`.
6. **Add a Set node** (`4. Enrich & Map CRM Lead Fields`):
   - Connect `3. Filter Valid B2B Records` to this node.
   - Enable **Include Other Fields**.
   - Add assignments:
     - `enrichment_source` = `storeintel/wordpress-plugin-directory-scraper`
     - `apify_actor_url` = `https://apify.com/storeintel/wordpress-plugin-directory-scraper`
     - `synced_to_crm_at` = `={{ $now.toISO() }}`
7. **Add a Google Sheets node** (`5. Save Enriched Leads to Google Sheets`):
   - Connect `4. Enrich & Map CRM Lead Fields` to this node.
   - Configure **Google Sheets OAuth2** credentials.
   - Set **Operation** to `Append or Update`.
   - Define your **Document ID** and select the destination sheet (e.g., `Leads`).
   - Set **Mapping Mode** to `Auto Map Input Data`.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| WordPress Plugin Directory Scraper | [Apify Actor Link](https://apify.com/storeintel/wordpress-plugin-directory-scraper) |
| WooCommerce & WordPress Plugin Active Installs & Developer Leads Scraper | [Apify Actor Link](https://apify.com/storeintel/woocommerce-plugin-active-installs-leads-scraper) |
| WordPress Plugin 1-Star Reviews & Competitor Churn Scraper | [Apify Actor Link](https://apify.com/storeintel/wordpress-plugin-1-star-reviews-churn-scraper) |
| Abandoned WordPress Plugins & Unresolved Support Threads Finder | [Apify Actor Link](https://apify.com/storeintel/wordpress-abandoned-plugin-unresolved-support-finder) |
| Powered by StoreIntel Labs on Apify Store | [StoreIntel Labs](https://apify.com/storeintel/wordpress-plugin-directory-scraper) |