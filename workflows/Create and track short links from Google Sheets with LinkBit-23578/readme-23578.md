Create and track short links from Google Sheets with LinkBit

https://n8nworkflows.xyz/workflows/create-and-track-short-links-from-google-sheets-with-linkbit-23578


# Create and track short links from Google Sheets with LinkBit

### 1. Workflow Overview

This workflow automates the creation and performance tracking of short links using Google Sheets and the LinkBit API. It operates via two independent execution branches: a high-frequency link creation routine and a weekly reporting routine.

The logic is divided into the following functional blocks:
- **1.1 Input Reception & Short Link Creation:** Runs every 15 minutes to inspect a Google Sheets document, filters for new rows containing destination URLs without existing short links, registers them with LinkBit using optional UTM parameters, and writes the generated short URLs and IDs back to the sheet.
- **1.2 Weekly Analytics & Reporting:** Runs every Monday at 09:00 to read all tracked links from the Google Sheets document, fetches 7-day click statistics from the LinkBit API for each item, updates the sheet with the latest counts, and compiles an aggregate performance summary.

---

### 2. Block-by-Block Analysis

#### 2.1 Input Reception & Short Link Creation

##### Overview
This block runs periodically every 15 minutes to identify un-shortened URLs within a Google Sheets document, generates tracked short links through the LinkBit API, and updates the originating spreadsheet rows.

##### Nodes Involved
- `Every 15 minutes` (Schedule Trigger)
- `Get rows` (Google Sheets)
- `Only rows without a short link` (Filter)
- `Create short link` (HTTP Request)
- `Created OK` (Filter)
- `Write short link to sheet` (Google Sheets)

---

##### Node Details

- **Every 15 minutes**
  - **Type & Technical Role:** `n8n-nodes-base.scheduleTrigger` — Initiates the workflow execution cycle on a recurring time interval.
  - **Configuration:** Configured to trigger every 15 minutes.
  - **Key Expressions:** None.
  - **Connections:** Output connects to `Get rows`.
  - **Version Requirements:** v1.2
  - **Edge Cases & Failures:** None; standard operational trigger.
  - **Sub-workflow Reference:** None.

- **Get rows**
  - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Reads all rows from a designated Google Sheets document.
  - **Configuration:** Uses the list mode to target the spreadsheet named `"Your spreadsheet"` and the sheet tab named `"Links"`.
  - **Key Expressions:** None.
  - **Connections:** Input from `Every 15 minutes`; output connects to `Only rows without a short link`.
  - **Version Requirements:** v4.5
  - **Edge Cases & Failures:** Authentication failures, missing sheet names, or rate limits from the Google Sheets API.
  - **Sub-workflow Reference:** None.

- **Only rows without a short link**
  - **Type & Technical Role:** `n8n-nodes-base.filter` — Filters incoming rows to isolate items requiring processing.
  - **Configuration:** Evaluates conditions using loose type validation with an `AND` combinator.
  - **Key Expressions:** 
    - Left value: `={{ $json.destination }}` (Condition: Not Empty)
    - Left value: `={{ $json.short_url }}` (Condition: Empty)
  - **Connections:** Input from `Get rows`; output connects to `Create short link`.
  - **Version Requirements:** v2.2
  - **Edge Cases & Failures:** Expression errors if column headers do not match expected schemas.
  - **Sub-workflow Reference:** None.

- **Create short link**
  - **Type & Technical Role:** `n8n-nodes-base.httpRequest` — Communicates with the external LinkBit API to provision short links.
  - **Configuration:** Executes a `POST` request to `https://linkbit.live/api/v1/links` using generic HTTP Header Authentication (`x-api-key`). Error handling is set to continue regular output (`onError: continueRegularOutput`).
  - **Key Expressions:** 
    Constructs a JSON body mapping destination URLs, optional custom slugs, notes, and UTM parameters:
    ```json
    ={
      "destination": {{ JSON.stringify($json.destination) }},
      "slug": {{ $json.slug ? JSON.stringify($json.slug) : "null" }},
      "note": {{ $json.note ? JSON.stringify($json.note) : "null" }},
      "utm_source": {{ $json.utm_source ? JSON.stringify($json.utm_source) : "null" }},
      "utm_medium": {{ $json.utm_medium ? JSON.stringify($json.utm_medium) : "null" }},
      "utm_campaign": {{ $json.utm_campaign ? JSON.stringify($json.utm_campaign) : "null" }}
    }
    ```
  - **Connections:** Input from `Only rows without a short link`; output connects to `Created OK`.
  - **Version Requirements:** v4.2
  - **Edge Cases & Failures:** Invalid API keys, malformed destination URLs, duplicated slugs causing API rejection (mitigated by `continueRegularOutput`).
  - **Sub-workflow Reference:** None.

- **Created OK**
  - **Type & Technical Role:** `n8n-nodes-base.filter` — Validates that the HTTP request successfully returned a short URL.
  - **Configuration:** Uses loose type validation.
  - **Key Expressions:** 
    - Left value: `={{ $json.shortUrl }}` (Condition: Not Empty)
  - **Connections:** Input from `Create short link`; output connects to `Write short link to sheet`.
  - **Version Requirements:** v2.2
  - **Edge Cases & Failures:** Filters out failed requests gracefully when the API fails to return a `shortUrl`.
  - **Sub-workflow Reference:** None.

- **Write short link to sheet**
  - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Updates the target spreadsheet with data returned by the API.
  - **Configuration:** Operation set to `update`. Matches rows by `row_number` and maps `short_url` and `link_id`.
  - **Key Expressions:**
    - `row_number`: `={{ $('Only rows without a short link').item.json.row_number }}`
    - `short_url`: `={{ $json.shortUrl }}`
    - `link_id`: `={{ $json.id }}`
  - **Connections:** Input from `Created OK`; no downstream output.
  - **Version Requirements:** v4.5
  - **Edge Cases & Failures:** Mismatched row numbers or spreadsheet permission errors.
  - **Sub-workflow Reference:** None.

---

#### 2.2 Weekly Analytics & Reporting

##### Overview
This block executes weekly on Mondays to fetch click metrics for all active links, update the tracking sheet, and format a summary report for downstream notifications.

##### Nodes Involved
- `Every Monday 09:00` (Schedule Trigger)
- `Get tracked links` (Google Sheets)
- `Only rows with a link id` (Filter)
- `Get clicks, last 7 days` (HTTP Request)
- `Merge stats with row` (Set / Edit Fields)
- `Write clicks to sheet` (Google Sheets)
- `Build weekly summary` (Code)
- `Send the summary (replace me)` (No-Op)

---

##### Node Details

- **Every Monday 09:00**
  - **Type & Technical Role:** `n8n-nodes-base.scheduleTrigger` — Triggers the analytics pipeline on a weekly schedule.
  - **Configuration:** Configured to run every week on Monday at 09:00 local time.
  - **Key Expressions:** None.
  - **Connections:** Output connects to `Get tracked links`.
  - **Version Requirements:** v1.2
  - **Edge Cases & Failures:** None.
  - **Sub-workflow Reference:** None.

- **Get tracked links**
  - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Retrieves all entries from the tracking spreadsheet.
  - **Configuration:** Targets the spreadsheet named `"Your spreadsheet"` and sheet tab `"Links"`.
  - **Key Expressions:** None.
  - **Connections:** Input from `Every Monday 09:00`; output connects to `Only rows with a link id`.
  - **Version Requirements:** v4.5
  - **Edge Cases & Failures:** Network timeout or API throttling.
  - **Sub-workflow Reference:** None.

- **Only rows with a link id**
  - **Type & Technical Role:** `n8n-nodes-base.filter` — Ensures analytics are requested only for links that have been successfully registered (having a valid `link_id`).
  - **Configuration:** Evaluates conditions using loose type validation.
  - **Key Expressions:**
    - Left value: `={{ $json.link_id }}` (Condition: Not Empty)
  - **Connections:** Input from `Get tracked links`; output connects to `Get clicks, last 7 days`.
  - **Version Requirements:** v2.2
  - **Edge Cases & Failures:** Empty datasets if no rows contain link identifiers.
  - **Sub-workflow Reference:** None.

- **Get clicks, last 7 days**
  - **Type & Technical Role:** `n8n-nodes-base.httpRequest` — Queries the LinkBit API for historical click statistics.
  - **Configuration:** Executes a `GET` request using generic HTTP Header Authentication (`x-api-key`). Error handling is set to continue regular output (`onError: continueRegularOutput`).
  - **Key Expressions:**
    - URL: `=https://linkbit.live/api/v1/links/{{ $json.link_id }}/stats?from={{ $now.minus({ days: 7 }).toFormat('yyyy-LL-dd') }}`
  - **Connections:** Input from `Only rows with a link id`; output connects to `Merge stats with row`.
  - **Version Requirements:** v4.2
  - **Edge Cases & Failures:** API errors or rate limiting for large batches of links.
  - **Sub-workflow Reference:** None.

- **Merge stats with row**
  - **Type & Technical Role:** `n8n-nodes-base.set` — Consolidates API response metrics and contextual row information into a unified data structure.
  - **Configuration:** Assigns explicit fields for database update and summary compilation.
  - **Key Expressions:**
    - `row_number`: `={{ $('Only rows with a link id').item.json.row_number }}`
    - `short_url`: `={{ $('Only rows with a link id').item.json.short_url }}`
    - `clicks_7d`: `={{ $json.clicks || 0 }}`
    - `checked_at`: `={{ $now.toFormat('yyyy-LL-dd') }}`
  - **Connections:** Input from `Get clicks, last 7 days`; outputs connect to both `Write clicks to sheet` and `Build weekly summary`.
  - **Version Requirements:** v3.4
  - **Edge Cases & Failures:** Missing properties if the HTTP request returns an error payload.
  - **Sub-workflow Reference:** None.

- **Write clicks to sheet**
  - **Type & Technical Role:** `n8n-nodes-base.googleSheets` — Persists weekly click metrics back into the spreadsheet.
  - **Configuration:** Operation set to `update`. Matches rows by `row_number` and updates `clicks_7d` and `checked_at`.
  - **Key Expressions:**
    - `row_number`: `={{ $json.row_number }}`
    - `clicks_7d`: `={{ $json.clicks_7d }}`
    - `checked_at`: `={{ $json.checked_at }}`
  - **Connections:** Input from `Merge stats with row`; no downstream output.
  - **Version Requirements:** v4.5
  - **Edge Cases & Failures:** Spreadsheet write limits or mismatched row mapping.
  - **Sub-workflow Reference:** None.

- **Build weekly summary**
  - **Type & Technical Role:** `n8n-nodes-base.code` — Executes custom JavaScript to process click records, calculate totals, isolate top-performing links, and format a readable report string.
  - **Configuration:** JavaScript runtime processing input arrays.
  - **Key Expressions:** Internal JS code logic aggregating click counts and compiling a formatted text summary object containing `total_clicks`, `links`, and `summary`.
  - **Connections:** Input from `Merge stats with row`; output connects to `Send the summary (replace me)`.
  - **Version Requirements:** v2
  - **Edge Cases & Failures:** Type conversion exceptions if click numbers are non-numeric.
  - **Sub-workflow Reference:** None.

- **Send the summary (replace me)**
  - **Type & Technical Role:** `n8n-nodes-base.noOp` — Acts as a placeholder terminal node for workflow output.
  - **Configuration:** Standard dummy node.
  - **Key Expressions:** None.
  - **Connections:** Input from `Build weekly summary`; no downstream output.
  - **Version Requirements:** v1
  - **Edge Cases & Failures:** None; requires manual replacement with a messaging or email node in production.
  - **Sub-workflow Reference:** None.

---

### 3. Summary Table

| Node Name | Node Type | Functional Role | Input Node(s) | Output Node(s) | Sticky Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Overview** | `n8n-nodes-base.stickyNote` | Documentation & Setup Guide | None | None | ## Short links and weekly click reports from a Google Sheet<br>Keep your campaign URLs in a spreadsheet. Every 15 minutes the workflow turns new rows into tagged LinkBit short links and writes `short_url` and `link_id` back into the row. Every Monday it reads the click count of each link for the last 7 days, updates the sheet and builds a short report.<br><br>**Who it is for:** marketers and small teams who plan links in a sheet and want clean UTM tags plus click counts without opening a dashboard.<br><br>### Setup (5 minutes)<br>1. Make a Google Sheet with a tab called **Links** and these headers in row 1: `destination`, `slug`, `note`, `utm_source`, `utm_medium`, `utm_campaign`, `short_url`, `link_id`, `clicks_7d`, `checked_at`.<br>2. Fill `destination` (and optionally `slug`, `note`, UTM columns). Leave `short_url` empty.<br>3. Sign in at [linkbit.live](https://linkbit.live) → **API Keys** → create a key. The Free plan includes the API.<br>4. In n8n create a **Header Auth** credential: Name `x-api-key`, Value your `slk_...` key. Select it in **Create short link** and **Get clicks, last 7 days**.<br>5. Connect **Google Sheets OAuth2** on the four Sheets nodes and pick your spreadsheet and the Links tab.<br>6. Activate the workflow.<br><br>### Customize<br>Change the schedules, add UTM columns, or replace the last node with Slack, Email or Telegram to send `summary`. Free allows 100 new links a day; Pro and Business allow more.<br><br>Docs: [linkbit.live/docs](https://linkbit.live/docs) |
| **1. Create short links** | `n8n-nodes-base.stickyNote` | Block Section Label | None | None | ### 1. Create short links<br>New rows without a `short_url` are shortened with their UTM tags. Failed rows (bad URL, slug taken) are skipped and picked up again on the next run. |
| **2. Weekly click report** | `n8n-nodes-base.stickyNote` | Block Section Label | None | None | ### 2. Weekly click report<br>Every Monday: read the last 7 days of clicks for each link, update `clicks_7d`, and build a summary. Swap the last node for Slack or Email. |
| **Every 15 minutes** | `n8n-nodes-base.scheduleTrigger` | Triggers link creation | None | Get rows | |
| **Get rows** | `n8n-nodes-base.googleSheets` | Reads rows from Google Sheets | Every 15 minutes | Only rows without a short link | Select your Google Sheets credential, spreadsheet and the Links tab. |
| **Only rows without a short link** | `n8n-nodes-base.filter` | Filters for un-shortened rows | Get rows | Create short link | |
| **Create short link** | `n8n-nodes-base.httpRequest` | Calls LinkBit API to create short link | Only rows without a short link | Created OK | Select your LinkBit Header Auth credential (x-api-key). |
| **Created OK** | `n8n-nodes-base.filter` | Validates successful short link creation | Create short link | Write short link to sheet | |
| **Write short link to sheet** | `n8n-nodes-base.googleSheets` | Writes short URL and ID back to sheet | Created OK | None | Writes short_url and link_id back to the same row. |
| **Every Monday 09:00** | `n8n-nodes-base.scheduleTrigger` | Triggers weekly reporting | None | Get tracked links | |
| **Get tracked links** | `n8n-nodes-base.googleSheets` | Reads tracked rows for reporting | Every Monday 09:00 | Only rows with a link id | Select your Google Sheets credential, spreadsheet and the Links tab. |
| **Only rows with a link id** | `n8n-nodes-base.filter` | Filters rows containing valid link IDs | Get tracked links | Get clicks, last 7 days | |
| **Get clicks, last 7 days** | `n8n-nodes-base.httpRequest` | Fetches 7-day click stats from API | Only rows with a link id | Merge stats with row | Select your LinkBit Header Auth credential (x-api-key). |
| **Merge stats with row** | `n8n-nodes-base.set` | Consolidates click stats with row data | Get clicks, last 7 days | Write clicks to sheet, Build weekly summary | |
| **Write clicks to sheet** | `n8n-nodes-base.googleSheets` | Updates click counts and check dates | Merge stats with row | None | Updates clicks_7d and checked_at on each row. |
| **Build weekly summary** | `n8n-nodes-base.code` | Compiles aggregate click statistics | Merge stats with row | Send the summary (replace me) | |
| **Send the summary (replace me)** | `n8n-nodes-base.noOp` | Placeholder for notification output | Build weekly summary | None | Replace with Slack, Gmail or Telegram and send {{ $json.summary }}. |

---

### 4. Reproducing the Workflow from Scratch

Follow these manual steps to rebuild the workflow:

1. **Create Credentials:**
   - **Header Auth:** Name the credential `x-api-key` and provide your LinkBit API key (`slk_...`).
   - **Google Sheets OAuth2:** Authenticate and authorize access to your Google account.

2. **Setup the Google Sheet:**
   - Create a spreadsheet and name a tab **Links**.
   - Add the following exact column headers in row 1: `destination`, `slug`, `note`, `utm_source`, `utm_medium`, `utm_campaign`, `short_url`, `link_id`, `clicks_7d`, `checked_at`.

3. **Build Branch 1 (Link Creation Pipeline):**
   - **Step 3.1:** Add a **Schedule Trigger** node (`Every 15 minutes`) and set its interval to every 15 minutes.
   - **Step 3.2:** Add a **Google Sheets** node (`Get rows`). Select your credential, pick your spreadsheet, and select the `"Links"` sheet.
   - **Step 3.3:** Add a **Filter** node (`Only rows without a short link`). Configure conditions: `destination` (Not Empty) AND `short_url` (Empty). Connect `Get rows` to this node.
   - **Step 3.4:** Add an **HTTP Request** node (`Create short link`). Set method to `POST`, URL to `https://linkbit.live/api/v1/links`, authentication to Generic Credential Type (`x-api-key`), and set error handling (`onError`) to **Continue Regular Output**. Populate the JSON body using expressions mapping `destination`, `slug`, `note`, and UTM parameters. Connect `Only rows without a short link` to this node.
   - **Step 3.5:** Add a **Filter** node (`Created OK`). Set condition: `shortUrl` (Not Empty). Connect `Create short link` to this node.
   - **Step 3.6:** Add a **Google Sheets** node (`Write short link to sheet`). Set operation to `update`, matching column to `row_number`, and map `row_number`, `short_url` (`={{ $json.id }}` / `={{ $json.shortUrl }}`). Connect `Created OK` to this node.

4. **Build Branch 2 (Weekly Reporting Pipeline):**
   - **Step 4.1:** Add a **Schedule Trigger** node (`Every Monday 09:00`). Configure it to trigger weekly on Mondays at 09:00.
   - **Step 4.2:** Add a **Google Sheets** node (`Get tracked links`). Configure it to read from the `"Links"` sheet. Connect `Every Monday 09:00` to this node.
   - **Step 4.3:** Add a **Filter** node (`Only rows with a link id`). Set condition: `link_id` (Not Empty). Connect `Get tracked links` to this node.
   - **Step 4.4:** Add an **HTTP Request** node (`Get clicks, last 7 days`). Set method to `GET`, URL to `=https://linkbit.live/api/v1/links/{{ $json.link_id }}/stats?from={{ $now.minus({ days: 7 }).toFormat('yyyy-LL-dd') }}`, authentication to Generic Credential Type (`x-api-key`), and set error handling (`onError`) to **Continue Regular Output**. Connect `Only rows with a link id` to this node.
   - **Step 4.5:** Add a **Set** (Edit Fields) node (`Merge stats with row`). Assign fields: `row_number`, `short_url`, `clicks_7d` (`={{ $json.clicks || 0 }}`), and `checked_at` (`={{ $now.toFormat('yyyy-LL-dd') }}`). Connect `Get clicks, last 7 days` to this node.
   - **Step 4.6:** Add a **Google Sheets** node (`Write clicks to sheet`). Set operation to `update`, matching column to `row_number`, and map `clicks_7d` and `checked_at`. Connect `Merge stats with row` to this node.
   - **Step 4.7:** Add a **Code** node (`Build weekly summary`). Insert JavaScript to sort rows by click counts, compute total clicks, and construct the `summary` output string. Connect `Merge stats with row` to this node.
   - **Step 4.8:** Add a **No-Op** node (`Send the summary (replace me)`). Connect `Build weekly summary` to this node (replace this node with your preferred notification integration such as Slack, Telegram, or Gmail).

---

### 5. General Notes & Resources

| Note Content | Context or Link |
| :--- | :--- |
| LinkBit API Documentation | [linkbit.live/docs](https://linkbit.live/docs) |
| LinkBit Portal & API Key Generation | [linkbit.live](https://linkbit.live) |