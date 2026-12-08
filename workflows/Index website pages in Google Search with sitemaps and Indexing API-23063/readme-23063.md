Index website pages in Google Search with sitemaps and Indexing API

https://n8nworkflows.xyz/workflows/index-website-pages-in-google-search-with-sitemaps-and-indexing-api-23063


# Index website pages in Google Search with sitemaps and Indexing API

### 1. Workflow Overview

This workflow automates the process of checking website sitemaps and submitting new or updated page URLs to the Google Indexing API. Its primary objective is to notify Google when website content is published or modified, reducing manual SEO overhead and ensuring rapid discovery of fresh content.

The logic is grouped into five functional blocks:
- **1.1 Input Reception & Configuration:** Triggers the workflow either on a daily schedule or manually, and sets up environmental variables (target sitemap, time window, and rate limits).
- **1.2 Sitemap Ingestion & Parsing:** Fetches the root sitemap, discovers child sitemaps, downloads and parses them, and extracts/sorts individual page URLs based on their last modified dates.
- **1.3 Iteration & Metadata Check:** Loops through the extracted URLs one by one, querying the Google Indexing API to check the existing indexing status and last notification metadata for each page.
- **1.4 Evaluation & Submission Logic:** Evaluates whether a page needs submission based on status codes (e.g., 404 for never submitted, or 200 with a newer `lastmod` timestamp) and dispatches `URL_UPDATED` requests.
- **1.5 Flow Control, Rate Limiting & Error Handling:** Manages daily quotas (HTTP 429), handles unexpected API errors (HTTP 401/403), implements a delay loop between requests, and stops execution safely when limits are reached.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Configuration
- **Overview:** Initiates the workflow processing either via a cron-style schedule or manual execution, and defines configuration parameters such as the target sitemap URL, lookback window, and batch limits.
- **Nodes Involved:** `Daily at 06:05`, `Run manually`, `Config`
- **Node Details:**
  - `Daily at 06:05`
    - *Type and role:* Schedule Trigger node that runs the workflow automatically every day at 06:05 AM.
    - *Configuration:* Cron rule configured for daily execution at hour 6, minute 5.
    - *Inputs/Outputs:* Input: None (trigger). Output: Triggers `Config`.
    - *Edge cases:* System time zone configuration on the n8n host.
  - `Run manually`
    - *Type and role:* Manual Trigger node to allow on-demand testing or manual execution.
    - *Configuration:* Default settings (no parameters).
    - *Inputs/Outputs:* Input: None (trigger). Output: Triggers `Config`.
  - `Config`
    - *Type and role:* Set node that injects baseline workflow variables into the data stream.
    - *Configuration:* Defines variables `sitemap_url` (string, default `https://example.com/sitemap.xml`), `days_back` (number, default `30`), and `max_urls_per_run` (number, default `300`).
    - *Inputs/Outputs:* Input: Connected from `Daily at 06:05` or `Run manually`. Output: Connected to `Fetch root sitemap`.
    - *Edge cases:* Invalid sitemap URL strings or improperly typed numerical parameters.
  - Sticky Note Reference: ⚠️ Edit before running. Set `sitemap_url` to your sitemap. `days_back`: 0 = all pages. `max_urls_per_run` limits API checks per run.

---

#### 2.2 Sitemap Ingestion & Parsing
- **Overview:** Fetches the root sitemap, parses its XML structure, identifies and pulls child sitemaps, parses individual URLs, filters them by date, and orders them by newest modification time.
- **Nodes Involved:** `Fetch root sitemap`, `Parse root sitemap`, `List child sitemaps`, `Fetch each sitemap`, `Parse each sitemap`, `Extract page URLs`
- **Node Details:**
  - `Fetch root sitemap`
    - *Type and role:* HTTP Request node that downloads the root sitemap XML.
    - *Configuration:* Uses the expression `={{ $json.sitemap_url }}` for the target URL.
    - *Inputs/Outputs:* Input: `Config`. Output: `Parse root sitemap`.
    - *Edge cases:* Network timeouts, DNS resolution errors, or HTTP 404/500 from the target server.
  - `Parse root sitemap`
    - *Type and role:* XML node that converts the raw XML response into structured JSON.
    - *Configuration:* Options set to `explicitArray: false`.
    - *Inputs/Outputs:* Input: `Fetch root sitemap`. Output: `List child sitemaps`.
    - *Edge cases:* Malformed XML payloads causing parsing exceptions.
  - `List child sitemaps`
    - *Type and role:* Code node (JavaScript) that inspects the parsed root sitemap.
    - *Configuration:* Evaluates whether the document contains `<sitemapindex>` or a single `<urlset>`, outputting an array of child sitemap URLs or fallback paths.
    - *Key expressions/variables:* Reads `$('Config').first().json.sitemap_url`.
    - *Inputs/Outputs:* Input: `Parse root sitemap`. Output: `Fetch each sitemap`.
    - *Edge cases:* Unsupported sitemap formats (e.g., `.xml.gz`) or empty sitemap indexes throwing custom errors.
  - `Fetch each sitemap`
    - *Type and role:* HTTP Request node that fetches content-specific sitemaps in batches.
    - *Configuration:* Uses the expression `={{ $json.sitemap_url }}` with batching options enabled (`batchSize: 1`, `batchInterval: 200ms`).
    - *Inputs/Outputs:* Input: `List child sitemaps`. Output: `Parse each sitemap`.
    - *Edge cases:* Rate-limiting by the target website when fetching multiple child sitemaps.
  - `Parse each sitemap`
    - *Type and role:* XML node that parses each child sitemap XML file into JSON.
    - *Configuration:* Options set to `explicitArray: false`.
    - *Inputs/Outputs:* Input: `Fetch each sitemap`. Output: `Extract page URLs`.
    - *Edge cases:* Malformed child sitemap XML structures.
  - `Extract page URLs`
    - *Type and role:* Code node (JavaScript) that flattens, filters, deduplicates, and sorts page entries.
    - *Configuration:* Filters items older than `days_back`, removes duplicate `loc` values, sorts by `lastmod` (newest first), and slices the array based on `max_urls_per_run`.
    - *Key expressions/variables:* Reads `days_back` and `max_urls_per_run` from the `Config` node.
    - *Inputs/Outputs:* Input: `Parse each sitemap`. Output: `Loop over URLs`.
    - *Edge cases:* Missing `lastmod` fields (pages are retained by default to ensure coverage).
  - Sticky Note Reference: 1. Collect page URLs. Reads the sitemap index (or a single sitemap), parses each child sitemap and returns one item per page with `loc` and `lastmod`, newest first.

---

#### 2.3 Iteration & Metadata Check
- **Overview:** Iterates through the filtered page URLs sequentially and queries the Google Indexing API metadata endpoint to check the last notification status for each URL.
- **Nodes Involved:** `Loop over URLs`, `Get indexing metadata`
- **Node Details:**
  - `Loop over URLs`
    - *Type and role:* Split In Batches node that processes URLs one at a time.
    - *Configuration:* Default loop configuration.
    - *Inputs/Outputs:* Input: `Extract page URLs` and `Pause between API calls`. Output: Branch 0 (Loop finished/empty), Branch 1 (Next item to process).
    - *Edge cases:* Infinite loops if feedback connections are misconfigured.
  - `Get indexing metadata`
    - *Type and role:* HTTP Request node that checks URL status against the Google Indexing API.
    - *Configuration:* GET request to `https://indexing.googleapis.com/v3/urlNotifications/metadata?url=...` with Google OAuth2 authentication. Configured with `neverError: true` and `fullResponse: true` to capture non-2xx status codes without failing the workflow.
    - *Key expressions/variables:* Uses `encodeURIComponent($json.loc)` for URL parameter encoding.
    - *Inputs/Outputs:* Input: `Loop over URLs`. Output: `Route by indexing status`.
    - *Credentials Required:* Google OAuth2 API (`googleOAuth2Api`) with scope `https://www.googleapis.com/auth/indexing`.
    - *Edge cases:* Authentication token expiration, network drops, or missing Search Console owner privileges.
  - Sticky Note Reference: 2. Check and submit each URL. Submits a URL only if Google was never notified (404) or `lastmod` is newer than the last notification. A 1-second pause keeps calls under the per-minute limit.

---

#### 2.4 Evaluation & Submission Logic
- **Overview:** Evaluates the API response status from the metadata check, compares modification timestamps when a notification exists, and submits an update request to Google if needed.
- **Nodes Involved:** `Route by indexing status`, `Updated since last notification?`, `Submit URL to Google`, `Route submit result`
- **Node Details:**
  - `Route by indexing status`
    - *Type and role:* Switch node that branches workflow execution based on the HTTP status code of the metadata check.
    - *Configuration:* Rules route based on `{{ $json.statusCode }}`:
      - Output 0 ("Notified before"): Status equals `200`
      - Output 1 ("Never submitted"): Status equals `404`
      - Output 2 ("Quota reached"): Status equals `429`
      - Fallback ("API error"): Any other status code.
    - *Inputs/Outputs:* Input: `Get indexing metadata`. Output: Routes to `Updated since last notification?`, `Submit URL to Google`, `Daily quota reached`, or `Stop on API error`.
  - `Updated since last notification?`
    - *Type and role:* If node that determines whether a previously notified page has been updated since the last Google notification.
    - *Configuration:* Evaluates if `lastmod` from the sitemap is newer than `notifyTime` returned in the API body. Defaults to `true` if `latestUpdate` is missing.
    - *Key expressions/variables:* Compares JavaScript timestamps extracted from `$('Loop over URLs').item.json.lastmod` and `$json.body.latestUpdate.notifyTime`.
    - *Inputs/Outputs:* Input: `Route by indexing status` ("Notified before"). Output: True branch connects to `Submit URL to Google`; False branch connects to `Pause between API calls`.
  - `Submit URL to Google`
    - *Type and role:* HTTP Request node that publishes a URL update notification to Google.
    - *Configuration:* POST request to `https://indexing.googleapis.com/v3/urlNotifications:publish` with Google OAuth2 authentication. Sends JSON body containing `url` and `type: "URL_UPDATED"`. Configured with `neverError: true` and `fullResponse: true`.
    - *Key expressions/variables:* Uses `{{ $('Loop over URLs').item.json.loc }}`.
    - *Inputs/Outputs:* Input: `Route by indexing status` ("Never submitted") or `Updated since last notification?` (True). Output: `Route submit result`.
    - *Credentials Required:* Google OAuth2 API (`googleOAuth2Api`).
    - *Edge cases:* Quota limits exceeded during submission.
  - `Route submit result`
    - *Type and role:* Switch node that inspects the status code of the submission request.
    - *Configuration:* Rules route based on `{{ $json.statusCode }}`:
      - Output 0 ("Submitted"): Status less than `300`
      - Output 1 ("Quota reached"): Status equals `429`
      - Fallback ("API error"): Any other status code.
    - *Inputs/Outputs:* Input: `Submit URL to Google`. Output: Connects to `Pause between API calls`, `Daily quota reached`, or `Stop on API error`.

---

#### 2.5 Flow Control, Rate Limiting & Error Handling
- **Overview:** Manages pacing between API requests, handles daily quota limits gracefully without failing, and halts execution on critical authentication or API errors.
- **Nodes Involved:** `Pause between API calls`, `Daily quota reached`, `Stop on API error`
- **Node Details:**
  - `Pause between API calls`
    - *Type and role:* Wait node that introduces a delay to prevent exceeding rate limits.
    - *Configuration:* Unit set to seconds, amount set to `1`.
    - *Inputs/Outputs:* Input: `Route submit result` ("Submitted") or `Updated since last notification?` (False). Output: Loops back to `Loop over URLs`.
  - `Daily quota reached`
    - *Type and role:* No-Op node serving as a clean termination point when API daily limits are hit.
    - *Configuration:* No operational parameters.
    - *Inputs/Outputs:* Input: `Route by indexing status` ("Quota reached") or `Route submit result` ("Quota reached"). Output: None (ends execution cleanly).
  - `Stop on API error`
    - *Type and role:* Stop and Error node that halts workflow execution when unhandled API errors occur.
    - *Configuration:* Custom error message combining status codes, URL details, and troubleshooting hints.
    - *Key expressions/variables:* Uses `={{ 'Google Indexing API returned ' + $json.statusCode + ' for ' + $('Loop over URLs').item.json.loc + '. 401/403: check the credential scope and that the account is an Owner in Search Console. Details: ' + JSON.stringify($json.body) }}`.
    - *Inputs/Outputs:* Input: `Route by indexing status` (Fallback) or `Route submit result` (Fallback). Output: None (halts execution).
  - Sticky Note References:
    - 2. Check and submit each URL. Submits a URL only if Google was never notified (404) or `lastmod` is newer than the last notification. A 1-second pause keeps calls under the per-minute limit.
    - 3. Stop conditions. 429 = quota reached: the run ends without error and continues next time. Other errors (e.g. 403 = not an Owner in Search Console) stop the run.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Overview` | `n8n-nodes-base.stickyNote` | High-level documentation and setup instructions. | None | None | ## Submit new and updated sitemap URLs to Google Indexing API<br><br>**Who it's for:** site owners and SEOs who want Google notified when pages are published or updated, without submitting URLs by hand.<br><br>### How it works<br>1. Runs daily at 06:05 (or manually) and reads the sitemap set in **Config**. Works with a sitemap index or a single sitemap.<br>2. Collects every page URL with its `lastmod`, removes duplicates, keeps pages changed in the last `days_back` days and sorts them newest first.<br>3. For each URL it asks the Indexing API when Google was last notified. It submits the URL as `URL_UPDATED` only if it was never submitted or `lastmod` is newer than the last notification.<br>4. When the daily quota is reached the run ends cleanly; the remaining URLs are picked up on the next run. Any other API error stops the run with a clear message.<br><br>### Setup<br>1. In Google Cloud, enable the **Web Search Indexing API**.<br>2. Create a **Google OAuth2 API** credential in n8n with the scope `https://www.googleapis.com/auth/indexing` and select it in **Get indexing metadata** and **Submit URL to Google**.<br>3. Add the same Google account as an **Owner** of the site's property in Google Search Console.<br>4. Edit **Config**, run the workflow manually once, then activate it.<br><br>### Customization<br>- Change the schedule in **Daily at 06:05**.<br>- Connect a Slack or email node to **Daily quota reached** to get notified.<br><br>### Limitations<br>- Default quota: 200 submissions per day per Google Cloud project.<br>- Google officially supports this API only for pages with JobPosting or BroadcastEvent (livestream) structured data.<br>- Nested sitemap indexes and `.xml.gz` sitemaps are not supported. |
| `Note: edit Config` | `n8n-nodes-base.stickyNote` | Configuration reminder note. | None | None | ## ⚠️ Edit before running<br>Set `sitemap_url` to your sitemap. `days_back`: 0 = all pages. `max_urls_per_run` limits API checks per run. |
| `Note: collect URLs` | `n8n-nodes-base.stickyNote` | Section header note for sitemap ingestion. | None | None | ## 1. Collect page URLs<br>Reads the sitemap index (or a single sitemap), parses each child sitemap and returns one item per page with `loc` and `lastmod`, newest first. |
| `Note: check and submit` | `n8n-nodes-base.stickyNote` | Section header note for URL processing. | None | None | ## 2. Check and submit each URL<br>Submits a URL only if Google was never notified (404) or `lastmod` is newer than the last notification. A 1-second pause keeps calls under the per-minute limit. |
| `Note: stop conditions` | `n8n-nodes-base.stickyNote` | Section header note for error handling and limits. | None | None | ## 3. Stop conditions<br>429 = quota reached: the run ends without error and continues next time. Other errors (e.g. 403 = not an Owner in Search Console) stop the run. |
| `Daily at 06:05` | `n8n-nodes-base.scheduleTrigger` | Triggers workflow daily at 06:05 AM. | None | `Config` | |
| `Run manually` | `n8n-nodes-base.manualTrigger` | Triggers workflow on-demand. | None | `Config` | |
| `Config` | `n8n-nodes-base.set` | Sets workflow configuration variables. | `Daily at 06:05`, `Run manually` | `Fetch root sitemap` | ## ⚠️ Edit before running<br>Set `sitemap_url` to your sitemap. `days_back`: 0 = all pages. `max_urls_per_run` limits API checks per run. |
| `Fetch root sitemap` | `n8n-nodes-base.httpRequest` | Downloads the root sitemap XML. | `Config` | `Parse root sitemap` | ## 1. Collect page URLs<br>Reads the sitemap index (or a single sitemap), parses each child sitemap and returns one item per page with `loc` and `lastmod`, newest first. |
| `Parse root sitemap` | `n8n-nodes-base.xml` | Parses root sitemap XML into JSON. | `Fetch root sitemap` | `List child sitemaps` | ## 1. Collect page URLs<br>Reads the sitemap index (or a single sitemap), parses each child sitemap and returns one item per page with `loc` and `lastmod`, newest first. |
| `List child sitemaps` | `n8n-nodes-base.code` | Extracts child sitemap URLs from parsed index. | `Parse root sitemap` | `Fetch each sitemap` | ## 1. Collect page URLs<br>Reads the sitemap index (or a single sitemap), parses each child sitemap and returns one item per page with `loc` and `lastmod`, newest first. |
| `Fetch each sitemap` | `n8n-nodes-base.httpRequest` | Fetches individual content sitemaps in batches. | `List child sitemaps` | `Parse each sitemap` | ## 1. Collect page URLs<br>Reads the sitemap index (or a single sitemap), parses each child sitemap and returns one item per page with `loc` and `lastmod`, newest first. |
| `Parse each sitemap` | `n8n-nodes-base.xml` | Parses child sitemap XML files into JSON. | `Fetch each sitemap` | `Extract page URLs` | ## 1. Collect page URLs<br>Reads the sitemap index (or a single sitemap), parses each child sitemap and returns one item per page with `loc` and `lastmod`, newest first. |
| `Extract page URLs` | `n8n-nodes-base.code` | Flattens, filters, deduplicates, and sorts URLs. | `Parse each sitemap` | `Loop over URLs` | ## 1. Collect page URLs<br>Reads the sitemap index (or a single sitemap), parses each child sitemap and returns one item per page with `loc` and `lastmod`, newest first. |
| `Loop over URLs` | `n8n-nodes-base.splitInBatches` | Iterates over page URLs sequentially. | `Extract page URLs`, `Pause between API calls` | `Get indexing metadata` (Loop active) | ## 2. Check and submit each URL<br>Submits a URL only if Google was never notified (404) or `lastmod` is newer than the last notification. A 1-second pause keeps calls under the per-minute limit. |
| `Get indexing metadata` | `n8n-nodes-base.httpRequest` | Queries Google Indexing API metadata for a URL. | `Loop over URLs` | `Route by indexing status` | ## 2. Check and submit each URL<br>Submits a URL only if Google was never notified (404) or `lastmod` is newer than the last notification. A 1-second pause keeps calls under the per-minute limit. |
| `Route by indexing status` | `n8n-nodes-base.switch` | Routes execution based on metadata API status code. | `Get indexing metadata` | `Updated since last notification?`, `Submit URL to Google`, `Daily quota reached`, `Stop on API error` | ## 2. Check and submit each URL<br>Submits a URL only if Google was never notified (404) or `lastmod` is newer than the last notification. A 1-second pause keeps calls under the per-minute limit. |
| `Updated since last notification?` | `n8n-nodes-base.if` | Checks if page modification postdates last notification. | `Route by indexing status` | `Submit URL to Google`, `Pause between API calls` | ## 2. Check and submit each URL<br>Submits a URL only if Google was never notified (404) or `lastmod` is newer than the last notification. A 1-second pause keeps calls under the per-minute limit. |
| `Submit URL to Google` | `n8n-nodes-base.httpRequest` | Submits `URL_UPDATED` request to Google Indexing API. | `Route by indexing status`, `Updated since last notification?` | `Route submit result` | ## 2. Check and submit each URL<br>Submits a URL only if Google was never notified (404) or `lastmod` is newer than the last notification. A 1-second pause keeps calls under the per-minute limit. |
| `Route submit result` | `n8n-nodes-base.switch` | Routes execution based on submission response status. | `Submit URL to Google` | `Pause between API calls`, `Daily quota reached`, `Stop on API error` | ## 2. Check and submit each URL<br>Submits a URL only if Google was never notified (404) or `lastmod` is newer than the last notification. A 1-second pause keeps calls under the per-minute limit. |
| `Pause between API calls` | `n8n-nodes-base.wait` | Introduces a 1-second delay between requests. | `Route submit result`, `Updated since last notification?` | `Loop over URLs` | ## 2. Check and submit each URL<br>Submits a URL only if Google was never notified (404) or `lastmod` is newer than the last notification. A 1-second pause keeps calls under the per-minute limit. |
| `Daily quota reached` | `n8n-nodes-base.noOp` | Clean exit point when daily API quota is exhausted. | `Route by indexing status`, `Route submit result` | None | ## 3. Stop conditions<br>429 = quota reached: the run ends without error and continues next time. Other errors (e.g. 403 = not an Owner in Search Console) stop the run. |
| `Stop on API error` | `n8n-nodes-base.stopAndError` | Halts execution on unexpected API failures. | `Route by indexing status`, `Route submit result` | None | ## 3. Stop conditions<br>429 = quota reached: the run ends without error and continues next time. Other errors (e.g. 403 = not an Owner in Search Console) stop the run. |

---

### 4. Reproducing the Workflow from Scratch

Follow these numbered steps to recreate the workflow manually in n8n:

1. **Create Triggers and Configuration:**
   - Add a **Schedule Trigger** node named `Daily at 06:05`. Set rule interval to days, trigger at hour `6`, minute `5`.
   - Add a **Manual Trigger** node named `Run manually`.
   - Add a **Set** node named `Config`. Configure assignments:
     - `sitemap_url` (String): `https://example.com/sitemap.xml`
     - `days_back` (Number): `30`
     - `max_urls_per_run` (Number): `300`
   - Connect both `Daily at 06:05` and `Run manually` to `Config`.

2. **Build Sitemap Ingestion Nodes:**
   - Add an **HTTP Request** node named `Fetch root sitemap`. Set URL to `={{ $json.sitemap_url }}`. Connect `Config` to this node.
   - Add an **XML** node named `Parse root sitemap`. Set options `explicitArray` to `false`. Connect `Fetch root sitemap` here.
   - Add a **Code** node named `List child sitemaps` using JavaScript to extract child sitemap URLs or fall back to the root URL. Connect `Parse root sitemap` here.
   - Add an **HTTP Request** node named `Fetch each sitemap`. Set URL to `={{ $json.sitemap_url }}`. Configure batching options (`batchSize: 1`, `batchInterval: 200`). Connect `List child sitemaps` here.
   - Add an **XML** node named `Parse each sitemap`. Set options `explicitArray` to `false`. Connect `Fetch each sitemap` here.
   - Add a **Code** node named `Extract page URLs` using JavaScript to filter by `days_back`, deduplicate URLs, sort by `lastmod` (newest first), and apply `max_urls_per_run`. Connect `Parse each sitemap` here.

3. **Build Iteration and Metadata Check Nodes:**
   - Add a **Split In Batches** node named `Loop over URLs`. Connect `Extract page URLs` to its input.
   - Add an **HTTP Request** node named `Get indexing metadata`. Set method to GET, URL to `=https://indexing.googleapis.com/v3/urlNotifications/metadata?url={{ encodeURIComponent($json.loc) }}`. Set authentication to Predefined Credential Type -> Google OAuth2 API (`googleOAuth2Api`). In response options, enable `neverError` and `fullResponse`. Connect the loop output (branch 1) of `Loop over URLs` to this node.

4. **Build Evaluation and Submission Nodes:**
   - Add a **Switch** node named `Route by indexing status`. Configure rules based on `{{ $json.statusCode }}`:
     - Output 0: equals `200` ("Notified before")
     - Output 1: equals `404` ("Never submitted")
     - Output 2: equals `429` ("Quota reached")
     - Fallback: "API error"
     - Connect `Get indexing metadata` to this switch.
   - Add an **If** node named `Updated since last notification?`. Configure condition to check if sitemap `lastmod` is newer than `notifyTime`. Connect Switch output 0 to this node.
   - Add an **HTTP Request** node named `Submit URL to Google`. Set method to POST, URL to `https://indexing.googleapis.com/v3/urlNotifications:publish`. Set authentication to Google OAuth2 API (`googleOAuth2Api`). Enable `sendBody`, and add body parameters: `url` (`={{ $('Loop over URLs').item.json.loc }}`) and `type` (`URL_UPDATED`). Enable `neverError` and `fullResponse`. Connect Switch output 1 and the True output of `Updated since last notification?` to this node.
   - Add a **Switch** node named `Route submit result`. Configure rules based on `{{ $json.statusCode }}`:
     - Output 0: less than `300` ("Submitted")
     - Output 1: equals `429` ("Quota reached")
     - Fallback: "API error"
     - Connect `Submit URL to Google` to this switch.

5. **Build Flow Control and Error Handling Nodes:**
   - Add a **Wait** node named `Pause between API calls`. Set unit to seconds, amount to `1`. Connect Switch output 0 of `Route submit result` and the False output of `Updated since last notification?` to this node. Connect the output of this Wait node back to `Loop over URLs` to continue the loop.
   - Add a **No-Op** node named `Daily quota reached`. Connect Switch output 2 of `Route by indexing status` and Switch output 1 of `Route submit result` to this node.
   - Add a **Stop and Error** node named `Stop on API error`. Configure error message expression: `={{ 'Google Indexing API returned ' + $json.statusCode + ' for ' + $('Loop over URLs').item.json.loc + '. 401/403: check the credential scope and that the account is an Owner in Search Console. Details: ' + JSON.stringify($json.body) }}`. Connect fallback outputs of `Route by indexing status` and `Route submit result` to this node.

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| Enable Web Search Indexing API in Google Cloud | Required prerequisite for API access |
| Configure Google OAuth2 credential with scope `https://www.googleapis.com/auth/indexing` | Required for authentication on `Get indexing metadata` and `Submit URL to Google` nodes |
| Add the Google account as an Owner in Google Search Console | Required to prevent HTTP 403 authorization errors |
| Default quota: 200 submissions per day per Google Cloud project | Operational limit |
| Google officially supports this API only for pages with JobPosting or BroadcastEvent structured data | Platform constraint |