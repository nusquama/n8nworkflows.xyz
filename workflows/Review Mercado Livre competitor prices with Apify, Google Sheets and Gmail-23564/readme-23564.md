Review Mercado Livre competitor prices with Apify, Google Sheets and Gmail

https://n8nworkflows.xyz/workflows/review-mercado-livre-competitor-prices-with-apify--google-sheets-and-gmail-23564


# Review Mercado Livre competitor prices with Apify, Google Sheets and Gmail

### 1. Workflow Overview

This workflow automates a daily competitive pricing analysis for Mercado Livre (Brazil) sellers. Its primary purpose is to compare competitor listing prices against the user's defined pricing thresholds, evaluate strategic adjustments, log historical data, and dispatch actionable alerts. 

The process executes daily at 7:00 AM (America/Sao_Paulo timezone) and is organized into four main functional blocks:

- **1.1 Initialization & Input Retrieval:** Triggers on a daily schedule, establishes global operational parameters (limits, pricing rules, email targets), and reads the target watchlist items from Google Sheets.
- **1.2 Validation & Batch Data Collection:** Validates watchlist items (handling duplicates, malformed values, and run limits), flags skipped rows, aggregates search terms into a single batch request, and queries the Apify Mercado Livre Scraper Actor.
- **1.3 Algorithmic Pricing Evaluation:** Processes raw scraped listings, filters out sponsored items, the seller's own products, and items matching exclusion keywords. It then evaluates competitive metrics (cheapest comparable listing, median, second cheapest) and assigns pricing decisions (`review price`, `below your floor`, `check matching`, or `hold`).
- **1.4 Persistence & Notification:** Updates the main Watchlist sheet, logs daily performance snapshots, queues items requiring attention into a review list, and compiles/sends an HTML summary email via Gmail if significant decision changes occur.

---

### 2. Block-by-Block Analysis

#### Block 1.1: Initialization & Input Retrieval

- **Overview:** Sets up the execution context by triggering on a daily schedule, assigning global workflow variables (such as rate limits, pricing steps, and sheet URLs), and loading the raw product watchlist from Google Sheets.
- **Nodes Involved:** `Every day at 7`, `Settings`, `Read Watchlist`
- **Node Details:**
  - **Every day at 7**
    - *Type and Technical Role:* `n8n-nodes-base.scheduleTrigger` (Trigger Node)
    - *Configuration Choices:* Configured to fire daily at hour 7 in the `America/Sao_Paulo` timezone.
    - *Key Expressions or Variables:* None.
    - *Input/Output Connections:* Output connects to the `Settings` node.
    - *Edge Cases/Failures:* Missed executions if n8n instance is offline during the scheduled hour.
  - **Settings**
    - *Type and Technical Role:* `n8n-nodes-base.set` (Data Transformation / Parameter Definition Node)
    - *Configuration Choices:* Establishes global configuration parameters including `sheetUrl`, `email`, `listingsPerSearch` (20), `condition` (new), `exactMatch` (true), `maxSearches` (10), `defaultPriceStep` (1), `alertDropPct` (5), and `myListingIds`.
    - *Key Expressions or Variables:* Static string and number assignments.
    - *Input/Output Connections:* Input from `Every day at 7`; output connects to `Read Watchlist`.
    - *Edge Cases/Failures:* Missing required fields (e.g., blank sheet URL or invalid email format).
  - **Read Watchlist**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` (Integration Node)
    - *Configuration Choices:* Reads rows from the sheet name `Watchlist` utilizing the dynamic document ID derived from the `Settings` node.
    - *Key Expressions/Variables:* `={{ $('Settings').first().json.sheetUrl }}`
    - *Input/Output Connections:* Input from `Settings`; output connects to `Clean watchlist`.
    - *Credentials:* Google Sheets OAuth2 API.
    - *Edge Cases/Failures:* API rate limits, missing spreadsheet tabs, or invalid authorization credentials.

---

#### Block 1.2: Validation & Batch Data Collection

- **Overview:** Validates incoming watchlist rows by parsing localized Brazilian price formats, filtering out empty entries, detecting duplicates, checking per-run limits, and batch-querying the external scraping actor via Apify.
- **Nodes Involved:** `Clean watchlist`, `Valid row?`, `Flag skipped rows`, `All searches`, `Collect listings on Apify`
- **Node Details:**
  - **Clean watchlist**
    - *Type and Technical Role:* `n8n-nodes-base.code` (JavaScript Execution Node)
    - *Configuration Choices:* Iterates through all input items, parses Brazilian currency strings (e.g., `R$ 1.299,90`), verifies minimum pricing rules, enforces `maxSearches` thresholds, and annotates items with internal validation flags (`_valid`, `_key`, `_my`, `_floor`, `_step`).
    - *Key Expressions or Variables:* Accesses global settings via `$('Settings').first().json`.
    - *Input/Output Connections:* Input from `Read Watchlist`; output connects to `Valid row?`.
    - *Edge Cases/Failures:* Malformed numeric strings that fail regex parsing logic.
  - **Valid row?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Conditional Router Node)
    - *Configuration Choices:* Evaluates whether the internal boolean flag `_valid` is true.
    - *Key Expressions or Variables:* `={{ $json._valid }}`
    - *Input/Output Connections:* Input from `Clean watchlist`; True branch connects to `All searches`, False branch connects to `Flag skipped rows`.
  - **Flag skipped rows**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` (Integration Node)
    - *Configuration Choices:* Updates specific row errors (`Status`, `LastAttempt`) in the `Watchlist` sheet based on `row_number` matching.
    - *Key Expressions/Variables:* `={{ $json.Status }}`, `={{ $json.row_number }}`, `={{ $json.LastAttempt }}`, Sheet URL expression.
    - *Input/Output Connections:* Input from `Valid row?` (False branch).
    - *Credentials:* Google Sheets OAuth2 API.
    - *Edge Cases/Failures:* Write conflicts or sheet mismatch errors.
  - **All searches**
    - *Type and Technical Role:* `n8n-nodes-base.code` (JavaScript Execution Node)
    - *Configuration Choices:* Extracts and deduplicates search terms from all valid rows to construct a single consolidated batch array.
    - *Key Expressions/Variables:* Uses standard JavaScript `Set` and map operations over `$input.all()`.
    - *Input/Output Connections:* Input from `Valid row?` (True branch); output connects to `Collect listings on Apify`.
  - **Collect listings on Apify**
    - *Type and Technical Role:* `n8n-nodes-base.httpRequest` (External API Integration Node)
    - *Configuration Choices:* Performs an HTTP POST request to the Apify API (`run-sync-get-dataset-items`) with a 300-second timeout. Configured to continue regular execution output on error (`onError: continueRegularOutput`).
    - *Key Expressions/Variables:* 
      - URL: `https://api.apify.com/v2/acts/scrapewise~mercadolivre-scraper/run-sync-get-dataset-items?timeout=300`
      - Body JSON: `={{ JSON.stringify({ searchTerms: $json.terms, maxItems: $('Settings').first().json.listingsPerSearch, condition: $('Settings').first().json.condition, skipSponsored: true, sortBy: 'relevance' }) }}`
    - *Input/Output Connections:* Input from `All searches`; output connects to `Decide per product`.
    - *Credentials:* Generic HTTP Header Authentication (Authorization: `Bearer <APIFY_TOKEN>`).
    - *Edge Cases/Failures:* API timeouts, insufficient Apify account credits, or malformed request payloads.

---

#### Block 1.3: Algorithmic Pricing Evaluation

- **Overview:** Evaluates raw competitor listings against the user's watchlist rules. It filters out excluded keywords and own items, determines the cheapest comparable listing, calculates statistical indicators (median, second lowest), and assigns actionable pricing decisions.
- **Nodes Involved:** `Decide per product`
- **Node Details:**
  - **Decide per product**
    - *Type and Technical Role:* `n8n-nodes-base.code` (JavaScript Execution Node)
    - *Configuration Choices:* Contains complex logic to parse product items, normalize search keywords, compute medians, evaluate drop percentages against previous records (`alertDropPct`), and determine decision categories (`review price`, `below your floor`, `check matching`, `hold`).
    - *Key Expressions/Variables:* Accesses `$('Clean watchlist').all()` and `$('Settings').first().json`.
    - *Input/Output Connections:* Input from `Collect listings on Apify`; outputs fan out concurrently to `Update Watchlist`, `Save daily snapshot`, and `New decision?`.
    - *Edge Cases/Failures:* Empty result arrays from scraper errors, throwing fallback status flags while preserving historical snapshots.

---

#### Block 1.4: Persistence & Notification

- **Overview:** Persists evaluation results back to the master Watchlist sheet, appends historical daily logs, queues items requiring operational intervention, and generates/sends an HTML summary email via Gmail.
- **Nodes Involved:** `Update Watchlist`, `Save daily snapshot`, `New decision?`, `Add to Review queue`, `Build email`, `Send email`
- **Node Details:**
  - **Update Watchlist**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` (Integration Node)
    - *Configuration Choices:* Updates individual watchlist rows with current scraped metrics (`Lowest`, `Median`, `Reason`, `Decision`, `SuggestedPrice`, etc.) using `row_number` as the matching column.
    - *Key Expressions/Variables:* Mapped fields from `$json` attributes; Sheet URL expression from settings.
    - *Input/Output Connections:* Input from `Decide per product`.
    - *Credentials:* Google Sheets OAuth2 API.
  - **Save daily snapshot**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` (Integration Node)
    - *Configuration Choices:* Appends or updates rows in the `Price log` sheet using `LogKey` as the unique matching column.
    - *Key Expressions/Variables:* Mapped fields from `$json` attributes.
    - *Input/Output Connections:* Input from `Decide per product`.
    - *Credentials:* Google Sheets OAuth2 API.
  - **New decision?**
    - *Type and Technical Role:* `n8n-nodes-base.if` (Conditional Router Node)
    - *Configuration Choices:* Checks whether the item's `Notify` boolean flag is set to true.
    - *Key Expressions/Variables:* `={{ $json.Notify }}`
    - *Input/Output Connections:* Input from `Decide per product`; True branch connects to both `Add to Review queue` and `Build email`, False branch terminates.
  - **Add to Review queue**
    - *Type and Technical Role:* `n8n-nodes-base.googleSheets` (Integration Node)
    - *Configuration Choices:* Appends or updates rows in the `Review queue` sheet using `LogKey` as the matching column.
    - *Key Expressions/Variables:* Mapped fields from `$json`.
    - *Input/Output Connections:* Input from `New decision?` (True branch).
    - *Credentials:* Google Sheets OAuth2 API.
  - **Build email**
    - *Type and Technical Role:* `n8n-nodes-base.code` (JavaScript Execution Node)
    - *Configuration Choices:* Aggregates all actionable review items into a formatted HTML table payload and constructs a dynamic subject line.
    - *Key Expressions/Variables:* Iterates over `$input.all()`.
    - *Input/Output Connections:* Input from `New decision?` (True branch); output connects to `Send email`.
  - **Send email**
    - *Type and Technical Role:* `n8n-nodes-base.gmail` (Integration Node)
    - *Configuration Choices:* Sends an HTML email message using the email address defined in global settings. Configured with `appendAttribution: false` and HTML body type.
    - *Key Expressions/Variables:* 
      - Send To: `={{ $('Settings').first().json.email }}`
      - Subject: `={{ $json.subject }}`
      - Message: `={{ $json.html }}`
    - *Input/Output Connections:* Input from `Build email`.
    - *Credentials:* Gmail OAuth2 API.
    - *Edge Cases/Failures:* Invalid recipient format, Gmail API quota limits, or revoked OAuth tokens.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Read me | n8n-nodes-base.stickyNote | Workflow documentation & reference guide | None | None | Daily Mercado Livre pricing review for sellers... [Mercado Livre Scraper](https://apify.com/scrapewise/mercadolivre-scraper) Actor by Scrapewise Data... |
| Every day at 7 | n8n-nodes-base.scheduleTrigger | Triggers workflow execution daily at 07:00 AM | None | Settings | |
| Settings | n8n-nodes-base.set | Defines global configuration variables and limits | Every day at 7 | Read Watchlist | |
| Read Watchlist | n8n-nodes-base.googleSheets | Retrieves tracking items from the Watchlist tab | Settings | Clean watchlist | |
| Clean watchlist | n8n-nodes-base.code | Validates pricing formats and removes duplicates | Read Watchlist | Valid row? | ### 1. Validate the watchlist<br>Watchlist: `Search`, `MyPrice`, `MinAllowedPrice`, `PriceStep`, `Exclude`, `MyListingIds`. Bad or duplicate rows get a Status and are not checked. |
| Valid row? | n8n-nodes-base.if | Splits workflow execution based on row validity | Clean watchlist | All searches, Flag skipped rows | ### 1. Validate the watchlist<br>Watchlist: `Search`, `MyPrice`, `MinAllowedPrice`, `PriceStep`, `Exclude`, `MyListingIds`. Bad or duplicate rows get a Status and are not checked. |
| Flag skipped rows | n8n-nodes-base.googleSheets | Updates sheet with error logs for invalid rows | Valid row? | None | ### 1. Validate the watchlist<br>Watchlist: `Search`, `MyPrice`, `MinAllowedPrice`, `PriceStep`, `Exclude`, `MyListingIds`. Bad or duplicate rows get a Status and are not checked. |
| All searches | n8n-nodes-base.code | Consolidates and deduplicates search terms | Valid row? | Collect listings on Apify | ### 2. Collect and decide<br>One run for all searches. Your own listings, look-alikes (`Exclude`) and repeated listings are left out. |
| Collect listings on Apify | n8n-nodes-base.httpRequest | Fetches scraped competitor listings via Apify API | All searches | Decide per product | ### 2. Collect and decide<br>One run for all searches. Your own listings, look-alikes (`Exclude`) and repeated listings are left out. |
| Decide per product | n8n-nodes-base.code | Evaluates pricing metrics and assigns decisions | Collect listings on Apify | Update Watchlist, Save daily snapshot, New decision? | ### 3. Save and alert<br>Watchlist row by row number; one Price log line and one Review queue line per product per day (re-runs overwrite). Email only for new decisions. |
| Update Watchlist | n8n-nodes-base.googleSheets | Updates product performance metrics in Watchlist | Decide per product | None | ### 3. Save and alert<br>Watchlist row by row number; one Price log line and one Review queue line per product per day (re-runs overwrite). Email only for new decisions. |
| Save daily snapshot | n8n-nodes-base.googleSheets | Records daily historical snapshot in Price log tab | Decide per product | None | ### 3. Save and alert<br>Watchlist row by row number; one Price log line and one Review queue line per product per day (re-runs overwrite). Email only for new decisions. |
| New decision? | n8n-nodes-base.if | Filters items requiring user notification | Decide per product | Add to Review queue, Build email | ### 3. Save and alert<br>Watchlist row by row number; one Price log line and one Review queue line per product per day (re-runs overwrite). Email only for new decisions. |
| Add to Review queue | n8n-nodes-base.googleSheets | Upserts actionable items into Review queue tab | New decision? | None | Sheet columns<br>**Price log**: `LogKey`, `Date`, `Search`, `MyPrice`, `MinAllowedPrice`, `Lowest`, `SecondLowest`, `Median`, `Listings`, `Decision`, `SuggestedPrice`, `LowestItemId`, `Status`<br><br>**Review queue**: `LogKey`, `Date`, `Search`, `Decision`, `MyPrice`, `MinAllowedPrice`, `Lowest`, `SuggestedPrice`, `Reason`, `LowestLink`, `Done` |
| Build email | n8n-nodes-base.code | Compiles HTML notification body for summary email | New decision? | Send email | Sheet columns<br>**Price log**: `LogKey`, `Date`, `Search`, `MyPrice`, `MinAllowedPrice`, `Lowest`, `SecondLowest`, `Median`, `Listings`, `Decision`, `SuggestedPrice`, `LowestItemId`, `Status`<br><br>**Review queue**: `LogKey`, `Date`, `Search`, `Decision`, `MyPrice`, `MinAllowedPrice`, `Lowest`, `SuggestedPrice`, `Reason`, `LowestLink`, `Done` |
| Send email | n8n-nodes-base.gmail | Sends pricing review summary via Gmail API | Build email | None | Sheet columns<br>**Price log**: `LogKey`, `Date`, `Search`, `MyPrice`, `MinAllowedPrice`, `Lowest`, `SecondLowest`, `Median`, `Listings`, `Decision`, `SuggestedPrice`, `LowestItemId`, `Status`<br><br>**Review queue**: `LogKey`, `Date`, `Search`, `Decision`, `MyPrice`, `MinAllowedPrice`, `Lowest`, `SuggestedPrice`, `Reason`, `LowestLink`, `Done` |
| Validate | n8n-nodes-base.stickyNote | Section visual anchor | None | None | ### 1. Validate the watchlist<br>Watchlist: `Search`, `MyPrice`, `MinAllowedPrice`, `PriceStep`, `Exclude`, `MyListingIds`. Bad or duplicate rows get a Status and are not checked. |
| Collect | n8n-nodes-base.stickyNote | Section visual anchor | None | None | ### 2. Collect and decide<br>One run for all searches. Your own listings, look-alikes (`Exclude`) and repeated listings are left out. |
| Columns | n8n-nodes-base.stickyNote | Section visual anchor | None | None | Sheet columns<br>**Price log**: `LogKey`, `Date`, `Search`, `MyPrice`, `MinAllowedPrice`, `Lowest`, `SecondLowest`, `Median`, `Listings`, `Decision`, `SuggestedPrice`, `LowestItemId`, `Status`<br><br>**Review queue**: `LogKey`, `Date`, `Search`, `Decision`, `MyPrice`, `MinAllowedPrice`, `Lowest`, `SuggestedPrice`, `Reason`, `LowestLink`, `Done` |
| Save | n8n-nodes-base.stickyNote | Section visual anchor | None | None | ### 3. Save and alert<br>Watchlist row by row number; one Price log line and one Review queue line per product per day (re-runs overwrite). Email only for new decisions. |

---

### 4. Reproducing the Workflow from Scratch

Follow these step-by-step instructions to rebuild the workflow manually inside n8n:

1. **Create the Trigger Node:**
   - Add a **Schedule Trigger** node (`n8n-nodes-base.scheduleTrigger`).
   - Name it `Every day at 7`.
   - Configure the rule interval to trigger daily at hour `7`. Set the workflow timezone to `America/Sao_Paulo` in workflow settings.

2. **Configure Global Settings:**
   - Add a **Set** node (`n8n-nodes-base.set`) named `Settings`.
   - Connect `Every day at 7` to `Settings`.
   - Add string/number assignments: `sheetUrl` (URL to your Google Sheet), `email` (recipient email address), `listingsPerSearch` (20), `condition` (`new`), `exactMatch` (`true`), `maxSearches` (10), `defaultPriceStep` (1), `alertDropPct` (5), and `myListingIds` (empty string or comma-separated IDs).

3. **Read the Google Sheet Watchlist:**
   - Add a **Google Sheets** node (`n8n-nodes-base.googleSheets`) named `Read Watchlist`.
   - Connect `Settings` to `Read Watchlist`.
   - Set operation to `Get Many` (or default read), select sheet name `Watchlist`, and bind Document ID to expression `={{ $('Settings').first().json.sheetUrl }}`.
   - Configure Google Sheets OAuth2 credentials.

4. **Validate and Clean Watchlist Data:**
   - Add a **Code** node (`n8n-nodes-base.code`) named `Clean watchlist`.
   - Connect `Read Watchlist` to `Clean watchlist`.
   - Insert JavaScript code to parse Brazilian price strings, check duplicates, validate floors vs prices, and assign internal validation flags (`_valid`, `_key`, `_my`, `_floor`, `_step`).

5. **Route Valid vs. Invalid Rows:**
   - Add an **If** node (`n8n-nodes-base.if`) named `Valid row?`.
   - Connect `Clean watchlist` to `Valid row?`.
   - Set condition expression: left value `={{ $json._valid }}`, operator `true`.
   - **False Branch:** Connect to a **Google Sheets** node named `Flag skipped rows` (operation: `Update`, sheet: `Watchlist`, matching column: `row_number`, mapping fields: `row_number`, `Status`, `LastAttempt`).
   - **True Branch:** Connect to a **Code** node named `All searches`.

6. **Prepare Batch Search Payload:**
   - In the `All searches` **Code** node, insert logic to extract and deduplicate search terms from valid rows into a single array.
   - Connect output to an **HTTP Request** node named `Collect listings on Apify`.

7. **Configure Apify HTTP Request:**
   - Configure `Collect listings on Apify` (`n8n-nodes-base.httpRequest`):
     - Method: `POST`
     - URL: `https://api.apify.com/v2/acts/scrapewise~mercadolivre-scraper/run-sync-get-dataset-items?timeout=300`
     - Authentication: Generic Credential Type -> HTTP Header Auth (`Authorization: Bearer <YOUR_APIFY_TOKEN>`).
     - Options: Timeout set to `320000` ms, `onError` set to `Continue Regular Output`.
     - Body: JSON payload stringified with `searchTerms`, `maxItems`, `condition`, `skipSponsored: true`, and `sortBy: 'relevance'`.
   - Connect output to a **Code** node named `Decide per product`.

8. **Evaluate Product Pricing Decisions:**
   - In `Decide per product` (`n8n-nodes-base.code`), add logic to filter scraped items against exclusion keywords and owner listing IDs, calculate medians, and determine pricing decisions (`review price`, `below your floor`, `check matching`, `hold`).
   - Connect output branches to three separate destinations:
     - Branch 1: **Google Sheets** (`Update Watchlist`) - Operation `Update`, matching on `row_number`.
     - Branch 2: **Google Sheets** (`Save daily snapshot`) - Operation `Append or Update`, target sheet `Price log`, matching on `LogKey`.
     - Branch 3: **If** node (`New decision?`) - Condition `={{ $json.Notify }}` set to true.

9. **Configure Alerting and Notifications:**
   - **True Branch of `New decision?`:**
     - Connect to a **Google Sheets** node (`Add to Review queue`) - Operation `Append or Update`, target sheet `Review queue`, matching on `LogKey`.
     - Connect to a **Code** node (`Build email`) to compile HTML tables from input rows.
     - Connect `Build email` to a **Gmail** node (`Send email`) (`n8n-nodes-base.gmail`):
       - Send To: `={{ $('Settings').first().json.email }}`
       - Subject: `={{ $json.subject }}`
       - Message: `={{ $json.html }}`
       - Email Type: `HTML`
       - Credentials: Gmail OAuth2 API.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Mercado Livre Scraper Actor | [Apify Actor Page](https://apify.com/scrapewise/mercadolivre-scraper) |
| Creator & Maintainer Credit | Built and maintained by Scrapewise Data (prices reflect a sample of organic listings in BRL; workflow provides suggestions only and never modifies live listings). |