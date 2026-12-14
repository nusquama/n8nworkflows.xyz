Track Google AI Overview and AI Mode citations with DataForSEO and Sheets

https://n8nworkflows.xyz/workflows/track-google-ai-overview-and-ai-mode-citations-with-dataforseo-and-sheets-22753


# Track Google AI Overview and AI Mode citations with DataForSEO and Sheets

### 1. Workflow Overview

This workflow is designed for SEO teams and agencies to track search engine visibility for AI-generated search features. It periodically queries Google search results via the DataForSEO API to check if target keywords trigger an **AI Overview** or an **AI Mode** answer, records whether a specified target domain is cited within those answers, and aggregates the results into a Google Sheet for daily logging and week-over-week trend analysis.

The architecture is divided into four sequential functional blocks:
- **1.1 Input Reception & Configuration:** Initializes execution via a daily schedule trigger, defines global configuration variables, reads tracked keywords from a Google Sheet, and cleans/deduplicates the keyword dataset.
- **1.2 AI Data Fetching:** Interrogates live Google search results concurrently via DataForSEO for both standard SERPs (with asynchronous AI Overviews loaded) and dedicated AI Mode responses.
- **1.3 Daily Logging:** Analyzes the fetched payloads to check for the presence of AI features, extracts citation references (including nested sub-elements), verifies domain inclusion, and performs an upsert operation into a daily log sheet.
- **1.4 Trend Calculation:** Reads the entire daily history back into memory, computes Monday-based weekly trigger and citation rates, and updates a trend reporting sheet.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** Initializes the run sequence, sets up project-level variables, extracts raw keyword entries from external storage, and filters out formatting anomalies or duplicate terms.
- **Nodes Involved:** 
  - `Run daily`
  - `Config`
  - `Read keywords`
  - `Clean keyword list`

- **Node Details:**
  - **Run daily**
    - *Type & Role:* `n8n-nodes-base.scheduleTrigger` (Trigger Node)
    - *Configuration:* Configured to fire daily at 07:00 UTC.
    - *Input/Output:* No inputs; outputs execution flow to the `Config` node.
    - *Edge Cases:* Missed triggers if n8n instance is offline.
  - **Config**
    - *Type & Role:* `n8n-nodes-base.set` (Parameter Initialization)
    - *Configuration:* Establishes global parameters: `sheet_url`, `input_tab` (“Keywords”), `keyword_column` (“Keyword”), `log_tab` (“Daily log”), `trend_tab` (“Weekly trend”), `target_domain`, `location_name`, and `language_name`.
    - *Key Expressions:* Holds static configuration strings used downstream via `$('Config').first().json.*`.
    - *Input/Output:* Input from `Run daily`; output to `Read keywords`.
    - *Edge Cases:* Unpopulated or invalid URL/domain strings will cause downstream validation exceptions.
  - **Read keywords**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Data Extraction)
    - *Configuration:* Reads rows from the sheet configured in `sheet_url` under the worksheet name specified by `input_tab`. Set to execute once (`executeOnce: true`).
    - *Credentials:* `Google Sheets account` (OAuth2).
    - *Input/Output:* Input from `Config`; output to `Clean keyword list`.
    - *Edge Cases:* API rate limits, permission errors, or missing worksheets.
  - **Clean keyword list**
    - *Type & Role:* `n8n-nodes-base.code` (Data Transformation)
    - *Configuration:* JavaScript execution block that extracts target columns case-insensitively, trims whitespace, collapses inner whitespace, deduplicates using a `Set`, validates that keywords exist, and ensures `target_domain` is defined.
    - *Key Expressions:* `$input.all()`, `$('Config').first().json`.
    - *Input/Output:* Input from `Read keywords`; outputs a list of clean items `{ json: { keyword } }`.
    - *Edge Cases:* Throws an explicit error if the keyword list is empty or the target domain is missing.

#### 2.2 AI Data Fetching
- **Overview:** Iterates through the sanitized keyword list to invoke live third-party search endpoints sequentially, retrieving standard SERP data with async AI overviews enabled, followed by dedicated AI Mode serp data.
- **Nodes Involved:**
  - `Get Google SERP with AI Overview`
  - `Get Google AI Mode answer`

- **Node Details:**
  - **Get Google SERP with AI Overview**
    - *Type & Role:* `n8n-nodes-dataforseo.dataForSeoSerpApi` (External API Integration)
    - *Configuration:* Operation set to `get-live-google-organic-serp-advanced`. Configured with `depth: 10`, `load_async_ai_overview: true`, keyword mapping, and dynamic location/language parameters. Error handling is set to `continueRegularOutput`.
    - *Credentials:* `DataForSEO account` (API Login/Password).
    - *Input/Output:* Input from `Clean keyword list`; output to `Get Google AI Mode answer`.
    - *Edge Cases:* Network timeouts, invalid credentials, or DataForSEO API status errors (handled downstream by parser logic via `onError: continueRegularOutput`).
  - **Get Google AI Mode answer**
    - *Type & Role:* `n8n-nodes-dataforseo.dataForSeoSerpApi` (External API Integration)
    - *Configuration:* Operation set to `get-live-google-ai-mode-serp-advanced`. Maps keywords using item indexing against the clean keyword list (`$itemIndex`) and utilizes language/location rules. Error handling set to `continueRegularOutput`.
    - *Credentials:* `DataForSEO account` (API Login/Password).
    - *Input/Output:* Input from `Get Google SERP with AI Overview`; output to `Check presence and citations`.
    - *Edge Cases:* API downtime, rate limits, or empty task payloads.

#### 2.3 Daily Logging
- **Overview:** Evaluates raw JSON API payloads, recursively extracts all reference domains and URLs (including nested sub-elements), performs domain normalization to verify matches against the target domain, and upserts a row per keyword and date into the daily tracking log.
- **Nodes Involved:**
  - `Check presence and citations`
  - `Save daily log`

- **Node Details:**
  - **Check presence and citations**
    - *Type & Role:* `n8n-nodes-base.code` (Data Parsing & Aggregation)
    - *Configuration:* Custom script matching DataForSEO responses against the target domain. Collects and deduplicates citations (`ai_overview_reference`), truncates reference strings if they exceed 45,000 characters to respect cell size limits, and flags API warnings.
    - *Key Expressions:* `$now.toFormat('yyyy-MM-dd')`, `$('Get Google SERP with AI Overview')`, `$input.all()`.
    - *Input/Output:* Input from `Get Google AI Mode answer`; output to `Save daily log`.
    - *Edge Cases:* Throws a fatal error if all API requests fail across both endpoints.
  - **Save daily log**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Data Upsert)
    - *Configuration:* Operation set to `appendOrUpdate`. Maps columns automatically using `check_id` as the matching column to update existing daily rows instead of creating duplicates.
    - *Credentials:* `Google Sheets account` (OAuth2).
    - *Input/Output:* Input from `Check presence and citations`; output to `Read daily log`.
    - *Edge Cases:* Sheet lockups, mismatched column schemas, or unauthorized access.

#### 2.4 Trend Calculation
- **Overview:** Reads the historical contents of the daily log worksheet, groups checks by Monday-based ISO calendar weeks, calculates percentage-based trigger and citation rates for both AI Overview and AI Mode features, and writes the summarized metrics to a weekly trend tracking sheet.
- **Nodes Involved:**
  - `Read daily log`
  - `Calculate weekly trend`
  - `Save weekly trend`

- **Node Details:**
  - **Read daily log**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Data Extraction)
    - *Configuration:* Reads all rows from the worksheet designated by `log_tab`. Set to execute once (`executeOnce: true`).
    - *Credentials:* `Google Sheets account` (OAuth2).
    - *Input/Output:* Input from `Save daily log`; output to `Calculate weekly trend`.
    - *Edge Cases:* Empty logs or improperly formatted date values in rows.
  - **Calculate weekly trend**
    - *Type & Role:* `n8n-nodes-base.code` (Aggregation & Math)
    - *Configuration:* JavaScript processing block that parses dates and booleans (handling Google Sheets text conversions for `TRUE`/`FALSE`), determines Monday-based week boundaries, filters records matching the target domain and location, and calculates round-off percentages.
    - *Key Expressions:* `$input.all()`, `$now.toFormat('yyyy-MM-dd')`.
    - *Input/Output:* Input from `Read daily log`; output to `Save weekly trend`.
    - *Edge Cases:* Returns empty array if no valid checks match filtering criteria.
  - **Save weekly trend**
    - *Type & Role:* `n8n-nodes-base.googleSheets` (Data Upsert)
    - *Configuration:* Operation set to `appendOrUpdate`. Matches rows dynamically using `week_start` as the unique key.
    - *Credentials:* `Google Sheets account` (OAuth2).
    - *Input/Output:* Input from `Calculate weekly trend`; output none (Terminal node).
    - *Edge Cases:* Schema mismatches or write permission errors.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Overview** | `stickyNote` | Documentation placeholder outlining scope, workflow architecture, setup guidelines, and metric behavior. | None | None | Tracks daily whether your keywords trigger a Google AI Overview or an AI Mode answer and whether your domain is cited, using the DataForSEO SERP API... |
| **Section – Load** | `stickyNote` | Visual grouping element demarcating the keyword loading segment. | None | None | ## Load keywords<br>Reads your tracked keywords, and removes duplicates. Every keyword in the list is checked on each run. |
| **Section – Fetch** | `stickyNote` | Visual grouping element highlighting the SERP and AI Mode check execution block. | None | None | ## Check Google AI answers<br>One live SERP request (AI Overview) and one AI Mode request per keyword. |
| **Section – Log** | `stickyNote` | Visual grouping element defining the daily persistence logic. | None | None | ## Log daily presence<br>Flags whether each AI answer appeared and cited your domain, then upserts one row per keyword and day. |
| **Section – Trend** | `stickyNote` | Visual grouping element covering the week-over-week analytical transformation stage. | None | None | ## Calculate weekly trend<br>Reads the full log and saves weekly trigger and citation rates for charting. |
| **Warning – Set sheet URL and domain** | `stickyNote` | Configuration alert advising users to configure required sheet parameters prior to first execution. | None | None | ### Set your sheet and domain<br>Paste the URL of your copy of the example sheet into `sheet_url` and your site into `target_domain` before the first run. |
| **Run daily** | `scheduleTrigger` | Triggers the workflow execution on a routine daily cadence. | None | Config | |
| **Config** | `set` | Establishes configuration variables (sheet URL, target domain, location, language). | Run daily | Read keywords | |
| **Read keywords** | `googleSheets` | Fetches keyword entries from the input worksheet. | Config | Clean keyword list | |
| **Clean keyword list** | `code` | Cleans, normalizes, and deduplicates the imported keyword array. | Read keywords | Get Google SERP with AI Overview | |
| **Get Google SERP with AI Overview** | `dataForSeoSerpApi` | Fetches advanced Google organic SERP data with asynchronous AI Overviews loaded. | Clean keyword list | Get Google AI Mode answer | |
| **Get Google AI Mode answer** | `dataForSeoSerpApi` | Fetches Google AI Mode serp answer payloads for specified keywords. | Get Google SERP with AI Overview | Check presence and citations | |
| **Check presence and citations** | `code` | Evaluates API payloads, extracts references, checks domain citations, and formats log rows. | Get Google AI Mode answer | Save daily log | |
| **Save daily log** | `googleSheets` | Appends or updates daily status rows using `check_id` as the conflict key. | Check presence and citations | Read daily log | |
| **Read daily log** | `googleSheets` | Retrieves the entire historical log dataset from Google Sheets. | Save daily log | Calculate weekly trend | |
| **Calculate weekly trend** | `code` | Groups historical entries into Monday-based weeks and computes trigger/citation rates. | Read daily log | Save weekly trend | |
| **Save weekly trend** | `googleSheets` | Appends or updates weekly calculated trends using `week_start` as the unique key. | Calculate weekly trend | None | |

---

### 4. Reproducing the Workflow from Scratch

To rebuild this workflow manually in n8n, follow these sequential instructions:

1. **Create the Trigger Node:**
   - Add a **Schedule Trigger** (`n8n-nodes-base.scheduleTrigger`) named `Run daily`.
   - Set the trigger rule interval to execute at hour `7` daily.

2. **Add the Configuration Node:**
   - Add a **Set** (`n8n-nodes-base.set`) node named `Config`.
   - Configure string assignments:
     - `sheet_url`: Your Google Sheets document URL (e.g., `https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit`).
     - `input_tab`: `Keywords`
     - `keyword_column`: `Keyword`
     - `log_tab`: `Daily log`
     - `trend_tab`: `Weekly trend`
     - `target_domain`: Your target domain (e.g., `dataforseo.com`, without protocol or `www`).
     - `location_name`: `United States`
     - `language_name`: `English`
   - *Connection:* Connect `Run daily` $\rightarrow$ `Config`.

3. **Read Keywords:**
   - Add a **Google Sheets** (`n8n-nodes-base.googleSheets`) node named `Read keywords`.
   - Set **Document ID** to expression: `={{ $('Config').first().json.sheet_url }}`.
   - Set **Sheet Name** to expression: `={{ $('Config').first().json.input_tab }}`.
   - Set **Execute Once** option to `true`.
   - Configure credentials using a valid **Google Sheets account** OAuth2 credential.
   - *Connection:* Connect `Config` $\rightarrow$ `Read keywords`.

4. **Clean and Deduplicate Keywords:**
   - Add a **Code** (`n8n-nodes-base.code`) node named `Clean keyword list`.
   - Paste the JavaScript block designed to read the configuration, search for the target column case-insensitively, clean strings, deduplicate items using a `Set`, validate contents, and return an array of items structured as `{ json: { keyword } }`.
   - *Connection:* Connect `Read keywords` $\rightarrow$ `Clean keyword list`.

5. **Fetch Google SERP with AI Overview:**
   - Add a **DataForSEO** (`n8n-nodes-dataforseo.dataForSeoSerpApi`) node named `Get Google SERP with AI Overview`.
   - Set **Operation** to `get-live-google-organic-serp-advanced`.
   - Set **Keyword** to expression: `={{ $json.keyword }}`.
   - Set **Depth** to `10`.
   - Set **Load Async AI Overview** to `true`.
   - Set **Location Name** and **Language Name** expressions referencing `$('Config').first().json`.
   - Set node error handling parameter `onError` to `continueRegularOutput`.
   - Configure credentials using your **DataForSEO account** credentials (API login/password).
   - *Connection:* Connect `Clean keyword list` $\rightarrow$ `Get Google SERP with AI Overview`.

6. **Fetch Google AI Mode Answer:**
   - Add a **DataForSEO** (`n8n-nodes-dataforseo.dataForSeoSerpApi`) node named `Get Google AI Mode answer`.
   - Set **Operation** to `get-live-google-ai-mode-serp-advanced`.
   - Set **Keyword** to expression: `={{ $('Clean keyword list').all()[$itemIndex].json.keyword }}`.
   - Set **Location Name** and **Language Name AI** expressions referencing the configuration.
   - Set node error handling parameter `onError` to `continueRegularOutput`.
   - Reuse your **DataForSEO account** credentials.
   - *Connection:* Connect `Get Google SERP with AI Overview` $\rightarrow$ `Get Google AI Mode answer`.

7. **Check Presence and Citations:**
   - Add a **Code** (`n8n-nodes-base.code`) node named `Check presence and citations`.
   - Insert the parsing script that evaluates SERP and AI Mode responses, recursively collects reference metadata, normalizes domain strings, truncates reference blocks if larger than 45k characters, and constructs daily metrics payload rows containing `check_id`, `date`, `keyword`, `target_domain`, `location`, presence flags, references, and citation flags.
   - *Connection:* Connect `Get Google AI Mode answer` $\rightarrow$ `Check presence and citations`.

8. **Save Daily Log:**
   - Add a **Google Sheets** (`n8n-nodes-base.googleSheets`) node named `Save daily log`.
   - Set **Operation** to `appendOrUpdate`.
   - Set **Document ID** and **Sheet Name** expressions to pull from `Config` (`log_tab`).
   - Define **Matching Columns** as `check_id`.
   - Use your **Google Sheets account** credentials.
   - *Connection:* Connect `Check presence and citations` $\rightarrow$ `Save daily log`.

9. **Read Daily Log:**
   - Add a **Google Sheets** (`n8n-nodes-base.googleSheets`) node named `Read daily log`.
   - Set **Document ID** and **Sheet Name** expressions to pull from `Config` (`log_tab`).
   - Set **Execute Once** option to `true`.
   - Use your **Google Sheets account** credentials.
   - *Connection:* Connect `Save daily log` $\rightarrow$ `Read daily log`.

10. **Calculate Weekly Trend:**
    - Add a **Code** (`n8n-nodes-base.code`) node named `Calculate weekly trend`.
    - Insert the analytical script that converts sheet boolean and date representations, identifies Monday-based week periods via UTC adjustments, filters items against target constraints, and computes percentage-based trigger and citation ratios.
    - *Connection:* Connect `Read daily log` $\rightarrow$ `Calculate weekly trend`.

11. **Save Weekly Trend:**
    - Add a **Google Sheets** (`n8n-nodes-base.googleSheets`) node named `Save weekly trend`.
    - Set **Operation** to `appendOrUpdate`.
    - Set **Document ID** and **Sheet Name** expressions to pull from `Config` (`trend_tab`).
    - Define **Matching Columns** as `week_start`.
    - Use your **Google Sheets account** credentials.
    - *Connection:* Connect `Calculate weekly trend` (Terminal Node).

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Example Google Sheet template | [Google Sheets Copy Link](https://docs.google.com/spreadsheets/d/1TPfBWh5G95FDIY0nD6CvfiP02s1241Hb9CBeA1_6yJY/copy) |
| DataForSEO API Access credentials management | [DataForSEO API Access](https://app.dataforseo.com/api-access) |
| Supported Google SERP location reference codes | [DataForSEO SERP Locations](https://docs.dataforseo.com/v3/serp/google/locations/) |
| Supported AI Mode language codes | [DataForSEO AI Mode Languages](https://docs.dataforseo.com/v3/serp/google/ai_mode/languages/) |